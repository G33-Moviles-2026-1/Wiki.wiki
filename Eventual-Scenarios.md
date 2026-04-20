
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