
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

| Title | Informative Feedback on Transient Network Failure |
| :--- | :--- |
| Event description | The user attempts an action that requires a network connection (e.g., uploading a manual class, creating a booking, or applying a search filter) while offline, or the device passively loses its connection. |
| System response | The system intercepts the network exception, aborts the action without crashing, preserves the user's current UI state, and displays a dismissible Snackbar alerting the user of the failure (e.g., "No internet connection. Viewing stored information."). The system continues to monitor the network state in the background and, upon detecting that the connection has been restored, displays a positive Snackbar notification (e.g., "Connection established.") to indicate that online actions can resume. |
| Possible antipatterns | • 5.1: Failing silently, which causes the user to repeatedly tap buttons because they assume the app didn't register their input.<br>• 6.1: Using an intrusive, blocking modal dialog that interrupts the user and prevents them from reading the cached data already on the screen.<br>• 1.2: Allowing the application to crash completely due to an unhandled `UnknownHostException` or server timeout. |
| Caching and retrieving strategy | 6 |

| Title | Cache then Network for User Session (Cookies) |
| :--- | :--- |
| Event description | The user opens the application or attempts to navigate the app while the device has no active internet connection, or the backend server is temporarily unreachable. |
| System response | When the app initializes, it instantly retrieves the saved session cookie from the cache to allow immediate access. In the background, it attempts to validate the session by making a network request. If the network fails due to a lack of connectivity, the app maintains the cached state of authentication. Once the network is restored, subsequent requests validate if the session has expired. |
| Possible antipatterns | • 3.3: Assuming a network drop means "unauthorized" and showing a session expired error.<br>• 4.3: Instantly clearing the cache and blocking access to logged-in features just because the validation request failed.<br>• 5.4: Trusting the cached cookie indefinitely without ever notifying the user that the background network validation is failing. |
| Caching and retrieving strategy | 5 |
| Storage type | 1.e |
| Stored data type | Key-value pairs <string, string> |


| Title | Network falling back to cache for Weekly Schedule |
| :--- | :--- |
| Event description | The user navigates the schedule offline. |
| System response | The app serves the requested week from the cache if available, it relies on a local cache containing strictly the current, previous, and next weeks. Because the app silently syncs upon upload, newly created schedules are instantly available offline. If the user requests a week outside this cached window, the app displays the No Connection placeholder instead of falling back to incorrect dates. |
| Possible antipatterns | • 4.5: Failing to proactively pre-warm the cache after an upload leaving the user with an empty screen if they lose connection shortly after.<br>• 8.1: Using fuzzy logic to return a different cached week when the requested week is not found instead of strictly returning null.<br>• 5.4: Displaying an empty list or generic error instead of the informative No Connection placeholder when a specific week is missing. |
| Caching and retrieving strategy | 3 and 6 |
| Storage type | 1.e |
| Stored data type | Key-value pairs <string, string> |
