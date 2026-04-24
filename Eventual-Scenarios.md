
# Before reading Eventual Connectivity Scenarios:
* Please check the [List of Connectivity Antipatterns](https://github.com/G33-Moviles-2026-1/Wiki/wiki/List-Connectivity-Antipatterns) numeration while reading the connectivity scenarios
* Please take into account the Caching Retrieving Strategy Options while reading the connectivity scenarios:
> 1. Cache, falling back to network
> 2. Network only
> 3. Network falling back to cache
> 4. Cached on network response
> 5. Cache then network
> 6. Generic fallback
* Remember the Storage Options numeration while reading the connectivity scenarios:

> | 1. Android  | 2. Flutter |
> |-------|-----|
> | a. Shared Preferences | a. SQLite |
> | b. Room   | b. Cache Manager |
> | c. SQLite | c. Other |
> | d. Files | NA |
> | e. Other | NA | 

# Managed Eventual Connectivity Scenarios:

| Title | Cache then Network for User Session (Cookies) |
| :--- | :--- |
| Event description | The user opens the application or attempts to navigate the app while the device has no active internet connection, or the backend server is temporarily unreachable. |
| System response | When the app initializes, it instantly retrieves the saved session cookie from the cache to allow immediate access. In the background, it attempts to validate the session by making a network request. If the network fails due to a lack of connectivity, the app maintains the cached state of authentication. Once the network is restored, subsequent requests validate if the session has expired. |
| Possible antipatterns | • 3.3: Assuming a network drop means "unauthorized" and showing a session expired error.<br>• 4.3: Instantly clearing the cache and blocking access to logged-in features just because the validation request failed.<br>• 5.4: Trusting the cached cookie indefinitely without ever notifying the user that the background network validation is failing. |
| Caching and retrieving strategy | 5 |
| Storage type | Kotlin: 1.a |
| Stored data type | Kotlin: Key-value pairs <string, string> |

| Title | Offline Network State Monitoring and Request Halting |
| :--- | :--- |
| Event description | A user attempts to trigger an action requiring a network request while the device is offline, or the connection drops during operation. |
| System response | The application detects the offline state via the network supervisor and displays a persistent offline banner above the bottom navigation bar. Subsequent outgoing network requests are halted or immediately discarded to prevent timeouts, while the supervisor continuously monitors for the connection to be restored. |
| Possible antipatterns | • 1.1: The app crashes entirely when trying to halt network requests or update the offline UI state.<br>• 1.2: The app UI freezes for several seconds while the network supervisor attempts to intercept and cancel an ongoing request before recovering.<br>• 2: Showing a persistent loading spinner in the center of the screen instead of a non-intrusive offline banner when requests are halted.<br>• 3.1: Displaying a generic toast saying "An error occurred" instead of clearly stating that the app is offline and requests are paused.<br>• 5.4: Halting the network requests silently and showing an empty screen without displaying the offline banner to explain why nothing is loading. |
| Caching and retrieving strategy | 2 |
| Storage type | Kotlin: 1.e |
| Stored data type | Kotlin: Boolean network state variables |

<br>

| Title | Opportunistic Analytics Event Queueing |
| :--- | :--- |
| Event description | The user navigates the app or performs tracked actions while the device lacks an active internet connection. |
| System response | Analytics events are instantly intercepted and saved into a local persistent database queue instead of attempting a failed network call. When the background sync manager detects a restored connection, it sequentially flushes the queue and sends all stored analytics payloads to the backend while pruning old records to manage disk space. |
| Possible antipatterns | • 4.6: Losing the analytics payload completely because the app drops the event instead of saving it to the local database queue.<br>• 5.2: Failing to flush the queue when internet returns but leaving no internal trace or log that the background upload failed.<br>• 5.3: Successfully uploading the analytics queue but failing to clear the local database because the success response was not handled.<br>• 9: Firing hundreds of queued analytics requests simultaneously the second the internet connects, causing a massive network spike that slows down the app. |
| Caching and retrieving strategy | 2 |
| Storage type | Kotlin: 1.b |
| Stored data type | Kotlin: JSON formatted payload strings and timestamps |

<br>

| Title | Offline-First Schedule Editing and Synchronization |
| :--- | :--- |
| Event description | The user edits, adds, or deletes classes from their schedule while the device is completely offline. |
| System response | The application immediately updates the local schedule file cache to reflect the user actions and displays the updated schedule. Simultaneously, the specific sync actions are logged into a persistent database queue. Upon network restoration, the sync manager pushes the queued mutation actions to the backend sequentially, resolves any duplicate ids, and finally fetches the authoritative schedule to ensure synchronization with backend. |
| Possible antipatterns | • 4.6: The user creates a new manual class offline, but it disappears into the void because the app failed to write it to the JSON cache.<br>• 5.2: The app fails to upload the pending class when internet is restored but stays completely silent, leaving the user unaware their schedule is out of sync.<br>• 7: A class deletion fails while offline, and the class becomes permanently locked and undeletable even after the user reconnects to the internet.<br>• 8.1: Adding a class offline sometimes safely queues the action, but other times simply throws a network exception randomly.<br>• 9: The user taps the save button multiple times offline, queuing redundant classes that all duplicate on the backend upon reconnection. |
| Caching and retrieving strategy | 5 |
| Storage type | Kotlin: 1.b, 1.d |
| Stored data type | Kotlin: JSON formatted class payloads and action type strings |

<br>

| Title | Offline-First Bookings List Loading |
| :--- | :--- |
| Event description | The user opens the bookings tab while the device is offline or the backend is unreachable. |
| System response | The application immediately loads and displays the last known bookings from the local SQLite cache, giving the user instant visual feedback. In the background, it attempts a network refresh. If the network call fails due to lack of connectivity, the cached list remains visible and no error disrupts the UI. The cache write failure is also non-fatal — if saving to the local database fails after a successful network refresh, the fresh data is still shown to the user. |
| Possible antipatterns | • 4.6: Showing a blank bookings list because the app discarded the local cache before the network call completed.<br>• 5.4: Displaying an empty screen with no message when the network fails and no local cache exists yet.<br>• 2: Showing a stuck loading spinner if the network request hangs indefinitely instead of falling back to the cache.<br>• 3.3: Showing "No bookings found" when the user actually has bookings but the device is offline and the local cache was not read. |
| Caching and retrieving strategy | 5 |
| Storage type | Flutter: 2.a / Android: 1.b |
| Stored data type | Flutter: Booking records (id, roomId, date, startTime, endTime, purpose, status) / Android: Booking records (id, roomId, date, startTime, endTime, purpose, status) |

<br>

| Title | Offline Create Booking with Eventual Sync |
| :--- | :--- |
| Event description | The user attempts to create a room booking while the device has no active internet connection. |
| System response | The application attempts the network request. When it detects a connectivity failure (no response from server), instead of showing an error, it enqueues the create action into an in-memory pending action queue. The user is immediately informed via a long-duration snackbar that the booking is queued and not yet confirmed, and that closing the app before connectivity is restored will discard the action. The create booking screen closes. When the connectivity monitor detects the connection is restored, the queue is flushed and the action executes against the backend. The result (success or mapped error) is shown to the user via an app-wide dialog. |
| Possible antipatterns | • 4.6: The booking disappears entirely because the app threw an error and did not enqueue the action.<br>• 5.2: The queue flushes but fails silently — the user never learns whether the booking was confirmed or rejected.<br>• 5.3: The booking syncs successfully on reconnect but no confirmation is shown to the user.<br>• 9: The user taps "Book" multiple times while offline, queuing duplicate create actions that all fire on reconnect and create multiple overlapping bookings.<br>• 8.1: On some offline attempts the app queues the action, on others it throws a raw network exception, depending on timing. |
| Caching and retrieving strategy | 2 |
| Storage type | Flutter: 2.c / Android: 1.e (in-memory queue only — intentionally not persisted across app restarts) |
| Stored data type | Flutter: Booking request payload (roomId, date, startTime, endTime, purpose) / Android: Booking request payload (roomId, date, startTime, endTime, purpose) |

<br>

| Title | Offline Delete Booking with Eventual Sync |
| :--- | :--- |
| Event description | The user attempts to delete an existing booking while the device has no active internet connection. |
| System response | The application attempts the network delete request. On connectivity failure, it applies an optimistic local update: the booking is removed from the local SQLite cache and from the displayed list immediately, so the UI reflects the intended action. The delete action is enqueued into the in-memory pending action queue. The user is informed via a long-duration snackbar that the deletion is pending and not yet confirmed, and that closing the app will discard the queued action. When connectivity is restored, the queue flushes and the delete request is sent to the backend. The result is shown via an app-wide dialog. If the sync fails, the error is mapped to a user-friendly message and shown in the dialog. |
| Possible antipatterns | • 4.6: The booking stays visible in the list after the offline attempt because the app did not apply the optimistic local removal.<br>• 5.2: The delete action flushes silently on reconnect — the user never learns if the deletion succeeded or failed.<br>• 7: The booking is removed from the local UI but the network sync never fires on reconnect, leaving the booking still active on the server permanently.<br>• 8.1: On some offline delete attempts the app removes the booking locally and queues; on others it throws a generic error with no local change, depending on timing.<br>• 3.3: Displaying "An error occurred" instead of informing the user that the delete is queued and awaiting connectivity. |
| Caching and retrieving strategy | 2 |
| Storage type | Flutter: 2.a + 2.c / Android: 1.b + 1.e (SQLite for optimistic removal, in-memory queue for the pending action) |
| Stored data type | Flutter: Booking ID string (local removal) + delete action reference (in-memory queue) / Android: Booking ID string (local removal) + delete action reference (in-memory queue) |