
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
| Storage type | 1.e |
| Stored data type | Key-value pairs <string, string> |


| Title | Network falling back to cache for Weekly Schedule Triad |
| :--- | :--- |
| Event description | The user navigates the schedule offline. The system relies on a local cache containing strictly the current, previous, and next weeks, which is proactively populated in the background immediately after the user creates or uploads a schedule. |
| System response | The app serves the requested week from the triad cache if available. Because the app silently syncs the triad upon upload, newly created schedules are instantly available offline. If the user requests a week outside this cached window, the displays the No Connection placeholder instead of falling back to incorrect dates. |
| Possible antipatterns | • 4.5: Failing to proactively pre-warm the cache after an upload leaving the user with an empty screen if they lose connection shortly after.<br>• 8.1: Using fuzzy logic to return a different cached week when the requested week is not found instead of strictly returning null.<br>• 5.4: Displaying an empty list or generic error instead of the informative No Connection placeholder when a specific week is missing. |
| Caching and retrieving strategy | 3 |
| Storage type | 1.e |
| Stored data type | Key-value pairs <string, string> |
