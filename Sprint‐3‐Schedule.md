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

The offline local storage strategies are applied when a user modifies their schedule, such as adding or deleting a class, while their device has no internet connection. In this situation, the application must immediately update the screen so the user sees their changes, while also securely saving those actions to be sent to the server once the connection is restored.To handle this smoothly, the schedule feature uses two main storage strategies:

- The first strategy is a local JSON file cache. This file stores a complete, serialized copy of the user's current schedule. When the user makes a change offline, the app instantly overwrites this JSON file. The user interface constantly reads from this file, meaning the screen updates immediately without needing to wait for a network response. This prevents the app from freezing or losing the newly added class while offline.

- The second strategy is a local database queue, typically built with SQLite. Instead of storing the whole schedule, this database acts as a ledger that records each specific action the user takes. Every time a class is added or deleted offline, a new row is created containing the action type, the class details, and a timestamp. When the device regains internet access, a background process reads this database queue sequentially and sends each action to the server. Once the queue is fully synced, the app downloads the final, authoritative schedule from the server and updates the JSON file cache to ensure everything is perfectly aligned.