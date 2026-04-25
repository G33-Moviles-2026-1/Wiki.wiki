# Caching Strategies:

When the application fetches automated room recommendations based on a user's specific schedule (their free time blocks), the caching layer must be incredibly fast but highly sensitive to state changes. In this case three main strategies are used: 
- In-Memory Key-Value Caching: Recommendations are stored in an ephemeral, in-memory Map structure (e.g., Map<String, List<RoomSearchItemOut>>). The key is a composite string of the targetDate and the user's computed freeTimeSlot (e.g., "2026-04-25_11:00-12:20").

- Fast Retrieval & Exclusions: When the user swipes or navigates back and forth, the app instantly pulls from this memory cache instead of hitting the network. The cache must also respect the exclude_ids list to ensure users don't see rejected rooms when pulling from memory.

- Aggressive Invalidation (The Dependency Rule): The most critical rule for this cache is dependency invalidation. Because recommendations are strictly tied to the user's availability, any modification to the user's schedule (add, edit, or delete) must instantly wipe the recommendation cache. If a user adds a class at 11:00 AM, the previous recommendations for that 11:00 AM slot become entirely invalid and must be forcibly evicted.

# Eventual Connectivity Scenarios:

| Title | Offline-First Schedule Editing and Synchronization |
| :--- | :--- |
| Event description | The user edits, adds, or deletes classes from their schedule while the device is completely offline. |
| System response | The application immediately updates the local schedule file cache to reflect the user actions and displays the updated schedule. Simultaneously, the specific sync actions are logged into a persistent database queue. Upon network restoration, the sync manager pushes the queued mutation actions to the backend sequentially, resolves any duplicate ids, and finally fetches the authoritative schedule to ensure synchronization with backend. |
| Possible antipatterns | • 4.6: The user creates a new manual class offline, but it disappears into the void because the app failed to write it to the JSON cache.<br>• 5.2: The app fails to upload the pending class when internet is restored but stays completely silent, leaving the user unaware their schedule is out of sync.<br>• 7: A class deletion fails while offline, and the class becomes permanently locked and undeletable even after the user reconnects to the internet.<br>• 8.1: Adding a class offline sometimes safely queues the action, but other times simply throws a network exception randomly.<br>• 9: The user taps the save button multiple times offline, queuing redundant classes that all duplicate on the backend upon reconnection. |
| Caching and retrieving strategy | 5 |
| Storage type | Kotlin: 1.b, 1.d |
| Stored data type | Kotlin: JSON formatted class payloads and action type strings |

# Local Storage:

To guarantee a seamless offline experience and prevent data loss, UI freezing, or duplicate entries, the architecture utilizes a **Dual-Storage Approach**. This splits the responsibility between reading data for the UI and writing data for the server.

## 1. The Read-Optimized Snapshot (The UI Cache)
This layer acts as the immediate source of truth for the user interface, enabling Optimistic UI updates.

* **Storage Type:** File System (JSON) or Android `DataStore`.
* **Data Format:** Serialized JSON representation of the user's complete schedule.
* **Primary Purpose:** To provide immediate visual feedback. When a user adds or deletes a class offline, the app rewrites this file instantly. The UI observes this file and renders the changes in milliseconds.
* **Antipatterns Prevented:** * *4.6 (Data Void):* The class doesn't disappear; it is safely written to the local file.
    * *8.1 (Random Exceptions):* The UI doesn't rely on network calls to render, eliminating timeout crashes.

## 2. The Write-Optimized Action Queue (The Event Ledger)
This layer acts as a secure, persistent ledger of every mutation the user makes while offline. 

* **Storage Type:** SQLite Database (via Android `Room` library).
* **Data Format:** Relational table (`OfflineAction`).
* **Primary Purpose:** To securely log intent and guarantee delivery. Every action (Create, Update, Delete) is saved as an individual row.
* **Entity Structure:**
    * `id`: Locally generated UUID (crucial for idempotency).
    * `action_type`: `CREATE`, `UPDATE`, or `DELETE`.
    * `payload`: The JSON string of the specific class modified.
    * `timestamp`: Epoch time to ensure actions are replayed in the exact order they occurred.
    * `status`: `PENDING`, `SYNCING`, or `FAILED`.
* **Antipatterns Prevented:**
    * *9 (Redundant Duplicates):* If a user taps "Save" 5 times offline, the database performs an `UPSERT` using the same UUID. Only one action is queued.

## The Recovery Protocol (Sync Manager)
When the OS detects that internet connectivity has been restored, a background service (like Android `WorkManager`) executes the reconciliation process:

1.  **Sequential Execution:** It reads the `OfflineAction` table, ordered strictly by `timestamp`.
2.  **Queue Flushing:** It attempts to push each payload to the backend API sequentially. 
3.  **Graceful Degradation:** * If an upload fails due to server error, the item remains `PENDING` in the database, and the user is subtly notified. *(Prevents Antipattern 5.2 - Silent Failure)*
    * If a deletion fails, the status reverts, allowing the user to try again later. *(Prevents Antipattern 7 - Permanent Lock)*
4.  **Authoritative Override:** Once the SQLite queue is completely empty, the app makes one final `GET` request to the backend. It takes this fresh, authoritative schedule and overwrites the Read-Optimized JSON file, guaranteeing 100% alignment between the phone and the cloud.