# Auth & Network
The local storage strategies for network and synchronization are applied when the application needs to maintain user access, monitor internet connectivity, and securely record analytics events during unstable or entirely offline network conditions. In these situations, the app must seamlessly preserve the user's login state, gracefully pause failing network requests, and ensure that tracked user actions are not lost into the void. To handle this effectively, the network and synchronization system uses two main storage strategies.

The first strategy relies on a lightweight key-value preference store. This strategy is used to persist the user's authenticated session locally and track the current network state using simple boolean variables. When a user opens the app without an internet connection, the system instantly reads the saved session from this fast storage to grant immediate access, rather than falsely assuming the user is unauthorized and forcing a logout. Additionally, by storing the network state, the app can instantly detect when it is offline, halting outgoing network requests and displaying a non-intrusive offline banner.

The second strategy utilizes a local persistent database to act as an opportunistic queue for analytics. When a user navigates the app while offline, their tracked actions cannot be sent to the server. Instead of dropping this data, the app intercepts the events and saves them as JSON formatted payloads alongside their timestamps as individual rows in this database. Once the device regains internet access, a background sync manager reads this queue and sequentially uploads the events to the server. Sending them sequentially prevents massive network spikes that could slow down the app, and once successfully uploaded, the local records are pruned to free up disk space.

# Header Global
Flutter:
Stores the theme preference locally in Flutter Preferences so the selected theme persists across app restarts for both authenticated users and guests.
The value is persisted as a key-value preference

Storage type:
Flutter: Preferences

Stored data type:
theme_preference (String containing the saved AppThemePreference enum name: AUTOMATIC, SYSTEM, LIGHT or DARK)

Kotlin:
Stores the theme preference locally in DataStore Preferences (outside Room/business SQLite tables). The current Kotlin theme implementation does not use result caching or eventual-connectivity behavior. The value is persisted as a key-value preference (theme_mode) and read on app/ViewModel startup to restore AUTOMATIC, SYSTEM, LIGHT, or DARK. Storage type: Android: Preferences (DataStore) Stored data type: theme_mode (String containing the ThemeMode enum name)

# Bookings
Flutter and Kotlin:
Stores the user's active bookings locally to support offline display and optimistic deletes. Populated on every successful network fetch and cleared on logout.

| Column | Type | Description |
| :--- | :--- | :--- |
| id | TEXT (PK) | Booking UUID from backend |
| roomId | TEXT | Room identifier |
| date | DATETIME | Booking date |
| createdAt | DATETIME | Creation timestamp |
| startTime | TEXT | Slot start time (HH:mm) |
| endTime | TEXT | Slot end time (HH:mm) |
| purpose | TEXT | Booking purpose enum value |
| status | TEXT | Booking status (e.g. active) |

Lifecycle: Written after every successful network fetch. Rows deleted individually on confirmed delete (online) or optimistically on offline delete. Entire table cleared on user logout.

# Navigation paths
Flutter - Navigation Paths SQLite Table
Stores up to 10 previously fetched routes in LRU order to restore the in-memory cache across app restarts. Fully replaced on every cache write.

| Column | Type | Description |
| :--- | :--- | :--- |
| cacheKey | TEXT (PK) | "originRoom\|destRoom" composite key |
| originText | TEXT | Origin room identifier |
| destText | TEXT | Destination room identifier |
| stepsJson | TEXT | JSON-encoded list of step strings |
| totalTimeSeconds | INTEGER | Estimated travel time in seconds |
| accessedAt | INTEGER | Epoch ms — defines LRU eviction order on reload |

Lifecycle: Fully replaced (delete all + insert all) after every successful route query and after every history navigation. Loaded once on navigation screen open to restore the in-memory LRU cache and display the last queried route.

Kotlin — Navigation State DataStore
Stores a serialized snapshot of the complete navigation state in a persistent key-value store, ensuring the LRU cache and path history are preserved across app restarts.

| Column | Type | Description |
| :--- | :--- | :--- |
| cacheKey | STRING | Normalized composite key ("ORIGIN|DESTINATION") used for lookups |
| origin| STRING | Name or identifier of the starting point |
| destination | STRING| Name or identifier of the destination point |
| steps | ARRAY (STRING) | List of specific text instructions for the path |
| totalTimeSeconds | INTEGER | Total estimated travel time in seconds |
| lastAccessedAt | lastAccessedAt | Epoch ms timestamp used to define the LRU eviction order |

Lifecycle: This structure is part of the NavigationSnapshot and is persisted to the local key-value store whenever a new route is fetched or an existing one is accessed. On app launch, these entries are loaded into the in-memory cache, ensuring that previously queried paths are available immediately and in the correct priority order.

# Rooms
Both:
None.
The current Flutter and kotlin rooms implementation does not use persistent local storage for room search results or home search parameters. Both the search-results cache and the home-parameters cache are memory-only and are discarded when the app process/provider container is destroyed.

# Favorites
Flutter:
Stores favorite room snapshots locally in SQLite so the favorites list can be rendered from persisted data, and stores pending add/remove mutations in a second SQLite table so offline favorite actions can be retried later by the Flutter repository sync path. Room snapshots also preserve utility information and other room metadata for favorites list rendering and pre-seeded room detail navigation.

Table: favoriteRoomsTable

| Column | Type | Description |
| :--- | :--- | :--- |
| roomId | TEXT (PK) | Unique room identifier |
| buildingCode | TEXT | Building code used for display and room-detail seeding |
| buildingName | TEXT nullable | Human-readable building name |
| roomNumber | TEXT | Room number portion of the room identifier |
| capacity | INTEGER | Cached room capacity |
| reliability | REAL | Cached reliability score |
| utilitiesJson | TEXT | JSON-encoded array of utility identifiers |
| syncState | TEXT | Local sync status (clean, pending_add, pending_remove) |
| lastError | TEXT nullable | Last synchronization error message for this row |
| savedAt | DATETIME | Timestamp of initial local persistence |
| updatedAt | DATETIME | Timestamp of the latest local update |

Lifecycle: Upserted after successful favorites loads and also during optimistic add flows. Existing rows are marked pending_remove on optimistic delete, excluded from the visible favorites list while pending, and hard-deleted after a successful remove sync. Clean rows not present in the server response are deleted during favorites refresh reconciliation.

Table: favoriteMutationsTable

| Column | Type | Description |
| :--- | :--- | :--- |
| opId | TEXT (PK) | Unique mutation operation id |
| roomId | TEXT | Room affected by the mutation |
| operation | TEXT | Pending operation type (add or remove) |
| attemptCount | INTEGER | Number of sync attempts made for this mutation |
| lastError | TEXT nullable | Last sync error returned for this mutation |
| createdAt | DATETIME | Mutation creation time |
| updatedAt | DATETIME | Last mutation update time |

Lifecycle: Inserted whenever Flutter records an optimistic add or remove that still needs backend synchronization. Mutation rows are deleted after successful sync, updated with attemptCount + 1 and lastError on failed sync attempts, and may be cleared immediately if a pending add is undone locally before ever reaching the backend.

Kotlin:
Stores favorite room snapshots locally in Room (SQLite) so the favorites list can be rendered from persisted data, and stores pending add/remove mutations in a shared Room sync table so offline favorite actions can be retried later by the favorites repository sync path. Favorite snapshots preserve room metadata and utilities for favorites list rendering and room-detail navigation.

Table: favorite_rooms

| Column | Type | Description |
| :--- | :--- | :--- |
| id | INTEGER (PK, autogen) | Internal local row id |
| userKey | TEXT | User/session scope key for favorites partitioning |
| roomId | TEXT | Unique room identifier per user scope (with userKey, unique index) |
| name | TEXT nullable | Room display name |
| building | TEXT nullable | Human-readable building name |
| buildingCode | TEXT nullable | Building code used for display/detail |
| capacity | INTEGER nullable | Cached room capacity |
| utilitiesJson | TEXT | JSON-encoded array of utility identifiers |

Lifecycle: Inserted on optimistic add and on successful favorites refresh persistence. Deleted on optimistic remove. During refresh persistence, Kotlin clears all favorites for the current userKey and inserts the new merged set saved by the repository.

Table: pending_sync_actions

| Column | Type | Description |
| :--- | :--- | :--- |
| id | INTEGER (PK, autogen) | Internal queued action id |
| actionType | TEXT | Pending action type (ADD_FAVORITE or DELETE_FAVORITE) |
| payload | TEXT | Serialized request payload (ADD) or roomId (DELETE) |
| localClassId | TEXT nullable | Mutation key (userKey::roomId) used to coalesce latest intent |

Lifecycle: Inserted whenever Kotlin records an optimistic add/remove that still needs backend synchronization (offline or request failure). Before insert, existing favorite actions for the same mutation key are deleted, so only the latest pending intent remains. Queued rows are deleted after successful sync; if sync fails due to connectivity/server issues, they remain pending for later retries. Invalid queued actions are dropped defensively during sync processing.

# Schedule
The offline local storage strategies are applied when a user modifies their schedule, such as adding or deleting a class, while their device has no internet connection. In this situation, the application must immediately update the screen so the user sees their changes, while also securely saving those actions to be sent to the server once the connection is restored. To handle this smoothly, the schedule feature uses two main storage strategies:

The first strategy is a local persistent database (SQLite/Drift for Flutter, Room/SQLite for Kotlin). This database stores a complete representation of the user's current schedule. When the user makes a change offline, the app instantly updates this local storage. The user interface reads directly from this database, meaning the screen updates immediately without needing to wait for a network response.

The second strategy is a local database queue. Instead of storing the whole schedule again, this queue acts as a ledger that records each specific action the user takes. Every time a class is added or deleted offline, a new row is created containing the action type, the class details, and a timestamp. When the device regains internet access, a background process reads this database queue sequentially and sends each action to the server. Once the queue is fully synced, the app fetches the final, authoritative schedule from the server and updates the local database to ensure everything is perfectly aligned.