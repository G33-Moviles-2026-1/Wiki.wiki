# Before reading Eventual Connectivity Scenarios:
* Please check the [List of Connectivity Antipatterns](https://github.com/G33-Moviles-2026-1/Wiki/wiki/List-Connectivity-Antipatterns) numeration while reading the connectivity scenarios
* Please take into account the Caching Retrieving Strategy Options while reading the connectivity scenarios:
> 1. Cache, falling back to network
> 2. Network only
> 3. Network falling back to cache
> 4. Cached on network response
> 5. Cache then network
> 6. Generic fallback
* Please take into account the Storage Options while reading the connectivity scenarios:

> | 1. Android  | 2. Flutter |
> |-------|-----|
> | a. Shared Preferences | a. SQLite |
> | b. Room   | b. Cache Manager |
> | c. SQLite | c. Preferences |
> | d. Files | d. Other |
> | e. Other | NA | 

# Auth & Network

| Title | Cache then Network for User Session (Cookies) |
| :--- | :--- |
| Event description | The user opens the application or attempts to navigate the app while the device has no active internet connection, or the backend server is temporarily unreachable. |
| System response | When the app initializes, it instantly retrieves the saved session state from local storage to allow immediate access. In the background, it attempts to validate the session by making a network request. If the network fails due to a lack of connectivity, the app maintains the cached authentication state. Once the network is restored, subsequent requests validate if the session has expired. |
| Possible antipatterns | 3.3: Assuming a network drop means "unauthorized" and showing a session expired error.<br>4.3: Instantly clearing the cache and blocking access to logged-in features just because the validation request failed.<br>5.4: Trusting the cached session indefinitely without ever notifying the user that the background network validation is failing. |
| Caching and retrieving strategy | 5 |
| Storage type | Kotlin: 1.a \| Flutter: 2.c |
| Stored data type | Kotlin: Key-value pairs <string, string> \| Flutter: Key-value pairs <string, string> |

| Title | Offline Network State Monitoring and Request Halting |
| :--- | :--- |
| Event description | A user attempts to trigger an action requiring a network request while the device is offline, or the connection drops during operation. |
| System response | The application detects the offline state via the network supervisor and displays a persistent offline banner above the bottom navigation bar. Subsequent outgoing network requests are halted or immediately discarded to prevent timeouts, while the supervisor continuously monitors for the connection to be restored. |
| Possible antipatterns | 1.1: The app crashes entirely when trying to halt network requests or update the offline UI state.<br>1.2: The app UI freezes for several seconds while the network supervisor attempts to intercept and cancel an ongoing request before recovering.<br>2: Showing a persistent loading spinner in the center of the screen instead of a non-intrusive offline banner when requests are halted.<br>3.1: Displaying a generic toast saying "An error occurred" instead of clearly stating that the app is offline and requests are paused.<br>5.4: Halting the network requests silently and showing an empty screen without displaying the offline banner to explain why nothing is loading. |
| Caching and retrieving strategy | 2 |
| Storage type | Kotlin: 1.e \| Flutter: 2.d |
| Stored data type | Kotlin: Boolean network state variables \| Flutter: Boolean network state variables |

| Title | Opportunistic Analytics Event Queueing |
| :--- | :--- |
| Event description | The user navigates the app or performs tracked actions while the device lacks an active internet connection. |
| System response | Analytics events are instantly intercepted and saved into a local persistent database queue instead of attempting a failed network call. When the background sync manager detects a restored connection, it sequentially flushes the queue and sends all stored analytics payloads to the backend while pruning old records to manage disk space. |
| Possible antipatterns | 4.6: Losing the analytics payload completely because the app drops the event instead of saving it to the local database queue.<br>5.2: Failing to flush the queue when internet returns but leaving no internal trace or log that the background upload failed.<br>5.3: Successfully uploading the analytics queue but failing to clear the local database because the success response was not handled.<br>9: Firing hundreds of queued analytics requests simultaneously the second the internet connects, causing a massive network spike that slows down the app. |
| Caching and retrieving strategy | 2 |
| Storage type | Kotlin: 1.b \| Flutter: 2.a |
| Stored data type | Kotlin: JSON formatted payload strings and timestamps \| Flutter: JSON formatted payload strings and timestamps |

# Header Global
None. The current Flutter and kotlin rooms implementation does not use eventual connectivity.

# Bookings

| Title | Offline-First Bookings List Loading |
| :--- | :--- |
| Event description | The user opens the bookings tab while the device is offline or the backend is unreachable. |
| System response | The application immediately loads and displays the last known bookings from the local SQLite cache, giving the user instant visual feedback. In the background, it attempts a network refresh. If the network call fails due to lack of connectivity, the cached list remains visible and no error disrupts the UI. The cache write failure is also non-fatal — if saving to the local database fails after a successful network refresh, the fresh data is still shown to the user. |
| Possible antipatterns | 4.6: Showing a blank bookings list because the app discarded the local cache before the network call completed.<br>5.4: Displaying an empty screen with no message when the network fails and no local cache exists yet.<br>2: Showing a stuck loading spinner if the network request hangs indefinitely instead of falling back to the cache.<br>3.3: Showing "No bookings found" when the user actually has bookings but the device is offline and the local cache was not read. |
| Caching and retrieving strategy | 5 Cache then network |
| Storage type | Flutter: SQLite / Android: SQLite |
| Stored data type | Flutter: Booking records (id, roomId, date, startTime, endTime, purpose, status) / Android: (id, roomId, date, startTime, endTime, purpose, status) |

| Title | Offline Create Booking with Eventual Sync |
| :--- | :--- |
| Event description | The user attempts to create a room booking while the device has no active internet connection. |
| System response | The application attempts the network request. When it detects a connectivity failure (no response from server), instead of showing an error, it enqueues the create action into an in-memory pending action queue. The user is immediately informed via a long-duration snackbar that the booking is queued and not yet confirmed, and that closing the app before connectivity is restored will discard the action. The create booking screen closes. When the connectivity monitor detects the connection is restored, the queue is flushed and the action executes against the backend. The result (success or mapped error) is shown to the user via an app-wide dialog. |
| Possible antipatterns | 4.6: The booking disappears entirely because the app threw an error and did not enqueue the action.<br>5.2: The queue flushes but fails silently — the user never learns whether the booking was confirmed or rejected.<br>5.3: The booking syncs successfully on reconnect but no confirmation is shown to the user.<br>9: The user taps "Book" multiple times while offline, queuing duplicate create actions that all fire on reconnect and create multiple overlapping bookings.<br>8.1: On some offline attempts the app queues the action, on others it throws a raw network exception, depending on timing. |
| Caching and retrieving strategy | 2 Network only |
| Storage type | Flutter: Other / Android: SQLite |
| Stored data type | Flutter: Booking request payload (roomId, date, startTime, endTime, purpose) / Android: (roomId, date, startTime, endTime, purpose) |

| Title | Offline Delete Booking with Eventual Sync |
| :--- | :--- |
| Event description | The user attempts to delete an existing booking while the device has no active internet connection. |
| System response | The application attempts the network delete request. On connectivity failure, it applies an optimistic local update: the booking is removed from the local SQLite cache and from the displayed list immediately, so the UI reflects the intended action. The delete action is enqueued into the in-memory pending action queue. The user is informed via a long-duration snackbar that the deletion is pending and not yet confirmed, and that closing the app will discard the queued action. When connectivity is restored, the queue flushes and the delete request is sent to the backend. The result is shown via an app-wide dialog. If the sync fails, the error is mapped to a user-friendly message and shown in the dialog. |
| Possible antipatterns | 4.6: The booking stays visible in the list after the offline attempt because the app did not apply the optimistic local removal.<br>5.2: The delete action flushes silently on reconnect — the user never learns if the deletion succeeded or failed.<br>7: The booking is removed from the local UI but the network sync never fires on reconnect, leaving the booking still active on the server permanently.<br>8.1: On some offline delete attempts the app removes the booking locally and queues; on others it throws a generic error with no local change, depending on timing.<br>3.3: Displaying "An error occurred" instead of informing the user that the delete is queued and awaiting connectivity. |
| Caching and retrieving strategy | 2 Network only |
| Storage type | Flutter: SQLite & Other / Android: SQLite |
| Stored data type | Flutter: Booking ID string (local removal) + delete action reference (in-memory queue) / Android: "TODO" |

# Navigation paths
None.

# Rooms

| Title | Offline Homepage Search Fallback |
| :--- | :--- |
| Event description | The user submits a room search from the Flutter home screen while the device has no internet connection or the backend is unreachable. |
| System response | Flutter: The application first attempts the normal network search. If the request fails due to connectivity and a cached snapshot of the last successful search exists, the app navigates to results, shows cached page 1, and informs the user that cached results from the previous search are being displayed. If no cached search snapshot exists, the app navigates to a dedicated No Internet screen instead of showing results.<br><br>Kotlin: The application first attempts the normal network search. If the request fails due to connectivity and a cached snapshot of the last successful search exists, the app navigates to results, shows cached page 1, and informs the user that cached results from the previous search are being displayed. If no cached search snapshot exists, the app still navigates to results and shows an offline placeholder/message indicating that internet is required, instead of rendering normal result cards. |
| Possible antipatterns | 4.6: The previously available search results disappear completely because the app ignores the in-memory fallback.<br>5.4: The app shows an empty results state or stays on home with no explanation when the request fails and no cache is available.<br>3.2: A raw network/Dio exception is shown instead of a user-friendly offline explanation.<br>8.1: The same offline home search sometimes opens cached results and other times fails silently under identical conditions. |
| Caching and retrieving strategy | 4, 6 - Cached on network response and Generic Fallback |
| Storage type | Both: Other |
| Stored data type | Flutter: In-memory room search snapshot (base query + cached result pages 1–3) ,Kotlin: In-memory room search snapshot (last successful query context + cached result pages 1-3) |

| Title | Offline Paging Fallback for Cached Results |
| :--- | :--- |
| Event description | The user is already viewing room search results in Flutter, loses connectivity, and continues paginating through the result set. |
| System response | Flutter: If the user requests page 1, 2, or 3 and that page is present in the in-memory cached snapshot of the last successful search, the application shows the cached page and informs the user that cached results are being displayed. If the user attempts to navigate to page 4 or beyond while offline, the application does not fabricate more pages and instead redirects the user to the dedicated No Internet screen.<br><br>Kotlin: If the user requests page 1, 2, or 3 and that page is present in the in-memory cached snapshot of the last successful search, the application shows the cached page and informs the user that cached results are being displayed. If the user attempts to navigate to page 4 or beyond while offline, the application does not fabricate additional pages and instead shows an offline-required message/placeholder for that navigation attempt.|
| Possible antipatterns | 4.6: Cached pages are discarded and the results screen becomes blank after connectivity is lost.<br>5.5: The user reaches the cache boundary but receives no indication that internet is required to continue.<br>3.3: The app says there are “no more rooms” when the real problem is lack of connectivity beyond the cached page window.<br>8.2: Repeated offline page navigation produces inconsistent transitions between cached pages and failure screens. |
| Caching and retrieving strategy | 4, 6 - Cached on network response and Generic Fallback |
| Storage type | Both: Other |
| Stored data type | Flutter: In-memory cached room result pages indexed by page number (1, 2, 3), Kotlin: Kotlin: In-memory cached room result pages indexed by page number (1, 2, 3)|

# Favorites

| Title | Offline Add/Remove Favorite from Results Screen |
| :--- | :--- |
| Event description | The user taps the favorite icon on a room card in the results screen while the device has no active internet connection or the backend is temporarily unreachable. |
| System response | Flutter: The application applies the favorite change optimistically in Flutter local state and persists the mutation in local SQLite. If the room was not previously a favorite, a room snapshot is stored locally with syncState = pending_add and an add mutation row is inserted. If the room was already a favorite, the local row is marked pending_remove and a remove mutation row is inserted. A background sync attempt is triggered immediately; if it still fails, the mutation remains pending and is retried the next time favorites are loaded or another sync-triggering favorites action occurs.<br><br>Kotlin: The application applies the favorite change optimistically in Kotlin local state and persists the mutation in local Room. If the room was not previously a favorite, a favorite snapshot is stored locally and an add mutation is queued. If the room was already a favorite, the local row is removed and a delete mutation is queued. A background sync attempt is triggered immediately; if it still fails, the mutation remains pending and is retried when connectivity returns, when favorites are opened, or when another sync-triggering favorites action occurs. |
| Possible antipatterns | 4.6: The favorite change is lost because the app waits for the backend and discards the user action offline.<br>5.2: The sync failure happens silently and the pending mutation is never retried.<br>8.1: Tapping the same favorite icon offline sometimes updates the UI optimistically and other times leaves the icon unchanged.<br>3.2: A raw Dio/network exception is shown instead of preserving the optimistic local state. |
| Caching and retrieving strategy | 2 - Network only|
| Storage type | Flutter: SQLite, Kotlin: Room|
| Stored data type | Flutter: Favorite room snapshot (roomId, buildingCode, buildingName, roomNumber, capacity, reliability, utilities, syncState, savedAt, updatedAt, lastError) + favorite mutation (opId, roomId, operation, attemptCount, lastError, createdAt, updatedAt)<br><br>Kotlin: Favorite room snapshot (userKey, roomId, name, building, buildingCode, capacity, utilitiesJson) + pending favorite mutation (id, actionType=ADD_FAVORITE/DELETE_FAVORITE, payload, localClassId=userKey::roomId)|

| Title | Offline Add/Remove Favorite from Room Detail |
| :--- | :--- |
| Event description | The user taps the favorite action from the room detail screen while there is no internet connection or the backend cannot be reached. |
| System response | Flutter: The application follows the same Flutter favorites mutation flow used in results: it writes the favorite snapshot locally, marks the row as pending_add or pending_remove, inserts the corresponding mutation row, and immediately reflects the change in local favorite state. A background sync attempt is launched right away. If that attempt fails because connectivity is still unavailable, the mutation is kept in SQLite and retried later when the favorites repository sync path runs again.<br><br>Kotlin: The application follows the same Kotlin favorites mutation flow used in results: it writes the favorite snapshot locally, queues the corresponding add or delete mutation, and immediately reflects the change in local favorite state. A background sync attempt is launched right away. If that attempt fails because connectivity is still unavailable, the mutation is kept in Room and retried later when the favorites sync path runs again after reconnection or other sync triggers. |
| Possible antipatterns | 4.6: The heart icon changes back after tap because the app depends entirely on immediate server confirmation.<br>5.4: The action fails offline but the UI remains silent, leaving the user unsure whether the room was saved or removed.<br>8.2: Repeating the same tap sequence offline produces inconsistent local states in detail versus results.<br>7: The room stays permanently stuck in a pending state because the retry path is never re-entered after connectivity returns. |
| Caching and retrieving strategy | 2 - Network only |
| Storage type | Flutter: SQLite, Kotlin: Room |
| Stored data type | Flutter: Favorite room snapshot (roomId, buildingCode, buildingName, roomNumber, capacity, reliability, utilities, syncState, savedAt, updatedAt, lastError) + favorite mutation (opId, roomId, operation, attemptCount, lastError, createdAt, updatedAt)<br><br>Kotlin: Favorite room snapshot (userKey, roomId, name, building, buildingCode, capacity, utilitiesJson) + pending favorite mutation (id, actionType=ADD_FAVORITE/DELETE_FAVORITE, payload, localClassId=userKey::roomId) |

| Title | Offline Remove Favorite from Favorites Screen with Undo |
| :--- | :--- |
| Event description | The user removes a room from the favorites screen while offline, and optionally taps Undo from the snackbar before it disappears. |
| System response | Flutter: The application removes the room from the visible Flutter favorites list immediately by marking it pending_remove, then shows a snackbar with an Undo action. If the user does nothing, the room remains hidden from the visible favorites list and the pending remove stays stored locally until the next sync attempt. If the user taps Undo before the snackbar expires, the room is restored to the list immediately and the notifier issues the inverse local mutation so the room returns to the saved favorites state in Flutter. The background sync attempt remains best-effort: if connectivity is still unavailable, pending mutations stay in SQLite until later synchronization.<br><br>Kotlin: The application removes the room from the visible Kotlin favorites list immediately, then shows a snackbar with an Undo action. If the user does nothing, the room remains hidden from the visible favorites list and the pending remove stays stored locally until the next sync attempt. If the user taps Undo before the snackbar expires, the room is restored to the list immediately and the app issues the inverse local mutation so the room returns to the saved favorites state in Kotlin. The background sync attempt remains best-effort: if connectivity is still unavailable, pending mutations stay in Room until later synchronization. |
| Possible antipatterns | 4.6: The room disappears from favorites with no way to restore it locally.<br>5.5: The app removes the room but never tells the user that undo is available.<br>8.1: Sometimes the removed room can be undone and other times it cannot, under the same offline conditions.<br>3.3: The app reports “No favorites found” without clarifying that the room is only hidden pending sync/removal. |
| Caching and retrieving strategy | 2 - Network only |
| Storage type | Flutter: SQLite |
| Stored data type | Flutter: Favorite room snapshot (roomId, buildingCode, buildingName, roomNumber, capacity, reliability, utilities, syncState, savedAt, updatedAt, lastError) + favorite mutation (opId, roomId, operation, attemptCount, lastError, createdAt, updatedAt) + transient snackbar undo UI state<br><br>Kotlin: Favorite room snapshot (userKey, roomId, name, building, buildingCode, capacity, utilitiesJson) + pending favorite mutation (id, actionType=ADD_FAVORITE/DELETE_FAVORITE, payload, localClassId=userKey::roomId) |

# Schedule

| Title | Offline-First Schedule Editing and Synchronization |
| :--- | :--- |
| Event description | The user edits, adds, or deletes classes from their schedule while the device is completely offline. |
| System response | The application immediately updates the local schedule stored in the database to reflect the user actions and displays the updated schedule. Simultaneously, the specific sync actions are logged into a persistent database queue. Upon network restoration, the sync manager pushes the queued mutation actions to the backend sequentially, resolves any duplicate ids, and finally fetches the authoritative schedule to ensure synchronization with backend. |
| Possible antipatterns | 4.6: The user creates a new manual class offline, but it disappears into the void because the app failed to persist it locally.<br>5.2: The app fails to upload the pending class when internet is restored but stays completely silent, leaving the user unaware their schedule is out of sync.<br>7: A class deletion fails while offline, and the class becomes permanently locked and undeletable even after the user reconnects to the internet.<br>8.1: Adding a class offline sometimes safely queues the action, but other times simply throws a network exception randomly.<br>9: The user taps the save button multiple times offline, queuing redundant classes that all duplicate on the backend upon reconnection. |
| Caching and retrieving strategy | 5 |
| Storage type | Kotlin: 1.b, 1.d \| Flutter: 2.a |
| Stored data type | Kotlin: JSON formatted class payloads and action type strings \| Flutter: Structured schedule data and queued mutation payloads |