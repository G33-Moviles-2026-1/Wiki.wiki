# Caching Strategies

* Gabriel: Network-first with in-memory page cache. Each page of results returned by the backend is stored in an in-memory map keyed by page number so it can be reused when paging or shown when the request fails and the search parameters are unchanged.

# Local Storage Strategies

* Gabriel: DataStore Preferences. The app uses DataStore Preferences with a single JSON blob (via Gson) because it is enough to persist the room list in a simple, stable way across sessions without a relational database.

# Eventual Conectivity Strategies

* Gabriel: Memory Queue. Events that cannot be sent are held in an in-memory queue and retried when the system reports that a network with Internet is available through a NetworkCallback.