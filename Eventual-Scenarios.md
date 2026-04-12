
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

| Title | Network Falling Back to Cache for User Session (Cookies) |
| :--- | :--- |
| Event description | The user opens the application or attempts to navigate the app while the device has no active internet connection, or the backend server is temporarily unreachable. |
| System response | When the app initializes, it attempts to validate the session by making a network request. If the "Network" layer fails due to lack of connectivity, it falls back to the Cache, retrieves the saved session cookie, and allows the user to access the app. Once the network is restored, subsequent requests will hit the server to ensure the session hasn't expired. |
| Possible antipatterns | • Blind Cache Overwrite: Updating the local cache with empty data when a network request fails or returns an empty cookie list.<br>• Infinite Trust: Trusting the locally cached cookie indefinitely without ever validating it with the server when the connection returns.<br>• Premature Logout: Assuming a failed network request means "unauthorized" and instantly clearing the session. |
| Caching and retrieving strategy | Network falling back to cache. The app intercepts incoming cookies from successful network responses and saves them. For outgoing requests, it loads them from the cache to attach to the HTTP headers. On startup, it relies on the cached token to maintain the "logged in" state if network validation times out. |
| Storage type | App Preferences (implemented via Android Preferences DataStore). The cache is also loaded into Cache RAM during runtime for immediate, non-blocking retrieval. |
| Stored data type | Non-Relational Data / Key-value pairs (the session cookie saved as a formatted string). |

# Reunión (Borrar apenas se pueda) :
Búsqueda de salones (Se guarde la query y se mande cuando se recupera conexión) (Cesar y Roa)

Sign In, Login y 3 pantallas de Schedule (Daniel y Mateo)

Eventos de analítica [Near By and Schedule](se mandan apenas se recupera conexion) (Juanes y Gabriel)
