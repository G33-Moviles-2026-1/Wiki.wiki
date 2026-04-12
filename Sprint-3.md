# Local Storage:

Datos de los salones favoritos (Toca implementar favoritos). (Juanes y Gabriel)

Horario del Usuario. (Mateo y Daniel)

Bookings Activos del Usuario. (Cesar y Roa)



# [Eventual Conectivity Scenarios](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Eventual%E2%80%90Scenarios)

Búsqueda de salones (Se guarde la query y se mande cuando se recupera conexión) (Cesar y Roa)

Sign In, Login y 3 pantallas de Schedule (Daniel y Mateo)

Eventos de analítica [Near By and Schedule](se mandan apenas se recupera conexion) (Juanes y Gabriel)

## User Session Eventual Connectivity 

| Attribute | Details |
| :--- | :--- |
| Title | Network Falling Back to Cache for User Session (Cookies) |
| Event description | The user opens the application or attempts to navigate the app while the device has no active internet connection, or the backend server is temporarily unreachable. |
| System response | When the app initializes, it attempts to validate the session by making a network request. If the "Network" layer fails due to lack of connectivity, it falls back to the Cache, retrieves the saved session cookie, and allows the user to access the app. Once the network is restored, subsequent requests will hit the server to ensure the session hasn't expired. |
| Possible antipatterns | • Blind Cache Overwrite: Updating the local cache with empty data when a network request fails or returns an empty cookie list.<br>• Infinite Trust: Trusting the locally cached cookie indefinitely without ever validating it with the server when the connection returns.<br>• Premature Logout: Assuming a failed network request means "unauthorized" and instantly clearing the session. |
| Caching and retrieving strategy | Network falling back to cache. The app intercepts incoming cookies from successful network responses and saves them. For outgoing requests, it loads them from the cache to attach to the HTTP headers. On startup, it relies on the cached token to maintain the "logged in" state if network validation times out. |
| Storage type | App Preferences (implemented via Android Preferences DataStore). The cache is also loaded into Cache RAM during runtime for immediate, non-blocking retrieval. |
| Stored data type | Non-Relational Data / Key-value pairs (the session cookie saved as a formatted string). |

# Caching:

Instrucciones de navegación que escoge el usuario de los últimos 2 salones. (Cesar y Roa)

Guardar los últimos resultados de buscar salones (Paginación). (Gabriel y Juanes)

Guardar el detalle de los salones. Guardar el Usuario. Guardar los Ultimos Resultados Schedule Based Recomendation (Mateo y Daniel)

# Cosas a Implementar y su razón:

Favoritos (Pantalla) -> BQ tipo 4 (Cuales son los salones mas favoritos entre todos los estudiantes?) (Gabriel y Juanes se la tienen que pelear)

User Based Recomendations (Filtro) -> BQ tipo 2 & Smart Feature. (Daniel y Mateo)

Near me + instrucciones de navegación -> BQ tipo 2 + Instrucciones de navegación. Cesar y Roa

# Revisar:
- Implementar Report Room
- Implemetar Google Calender
- Implementar las BQ's del otro subgrupo

# BQs:

Cesar: type 2: Given a location and a room what is the path to get to that room?

Juanes:

Daniel: type 2: What are the recommended empty rooms for an specific user?

Roa: type 2: Given a location and a room what is the path to get to that room?

Mateo: type 2: What are the recommended empty rooms for an specific user?

Gabriel: What are the most favorited rooms by the users?*

# [Kotlin Deliverable](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Kotlin-Deliverable)