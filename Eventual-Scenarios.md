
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
# Reunión (Borrar apenas se pueda) :
Búsqueda de salones (Se guarde la query y se mande cuando se recupera conexión) (Cesar y Roa)

Sign In, Login y 3 pantallas de Schedule (Daniel y Mateo)

Eventos de analítica [Near By and Schedule](se mandan apenas se recupera conexion) (Juanes y Gabriel)
