# [List of all Features Implemented (Sprint 2 and Sprint 3)](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Implemented-Features-Sprint-3)

# Implemented BQs (Sprint 3 only)
| Type of Question | Question | Assignee Flutter | Assignee Kotlin |
| :--- | :--- | :--- | :--- |
| **Type 2** | Given a location and a room, what is the path to get to that room? | Cesar | Roa |
| **Type 2** | What are the most suitable rooms for a specific user, based on its favorites rooms, bookings history and uploaded schedule? | Daniel | Mateo |
| **Type 1** | What are the most favorited rooms by the users? | — | Gabriel |
| — | *Pending Assignment* | Juanes | — |


# [Auth](http://github.com/G33-Moviles-2026-1/Wiki/wiki/Sprint-3%E2%80%90Auth)
# [Bookings](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Sprint3%E2%80%90Bookings#eventual-connectivity-scenarios)
# [Navigation/Paths](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Sprint%E2%80%903%E2%80%90Navigation-Paths)
# [Rooms](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Sprint3%E2%80%90Rooms)
# [Favorites](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Sprint-3%E2%80%90Favorites)
# [Schedule](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Sprint%E2%80%903%E2%80%90Schedule)

# [Eventual Conectivity Strategies](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Eventual-Scenarios)

# Local Storage Strategies
* Gabriel: DataStore Preferences. The app uses DataStore Preferences with a single JSON blob (via Gson) because it is enough to persist the room list in a simple, stable way across sessions without a relational database.
*Datos de los salones favoritos (Toca implementar favoritos). (Juanes y Gabriel)
* Horario del Usuario. (Mateo y Daniel)
* Bookings Activos del Usuario. (Cesar y Roa)


# Multi-threading Strategies

# Caching Strategies

* Instrucciones de navegación que escoge el usuario pide. (Cesar y Roa)

* Guardar los últimos resultados de buscar salones (Paginación). (Gabriel y Juanes)

* Guardar el detalle de los salones. Guardar el Usuario. Guardar los Ultimos Resultados Schedule Based Recomendation (Mateo y Daniel)

* Gabriel: Network-first with in-memory page cache. Each page of results returned by the backend is stored in an in-memory map keyed by page number so it can be reused when paging or shown when the request fails and the search parameters are unchanged.

[SPRINT 3 Strategies for Schedule and Authentication](https://github.com/G33-Moviles-2026-1/Wiki/wiki/SPRINT-3-STRATEGIES-%E2%80%90-Schedule-and-Auth)
