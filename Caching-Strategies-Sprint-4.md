# Auth & Network
In this case we implemented a lightweight caching strategy for Auth using local storage to persist the user's session state. While no temporary cache is used for network requests, the application relies on persistent storage to maintain access when connectivity is lost.

# Header Global
None. The current Flutter and kotlin rooms implementation does not use cashing strategies.

# Bookings
Bookings List — Cache Then Network
The bookings list uses a two-phase load strategy. On screen open, the app immediately reads and displays the last known bookings from the local SQLite database, giving the user instant feedback with zero perceived latency. In parallel, a network request fetches the current bookings from the backend. On success, the local database is updated and the UI refreshes. Both the local read and the local write are wrapped in non-fatal error handling — a cache failure never blocks the user from seeing data.

# Navigation paths
Flutter — LRU Cache (In-Memory + Persistent)
The navigation path feature uses an LRU (Least Recently Used) cache with a capacity of 10 routes, backed by a local SQLite table for persistence across app restarts. When the user queries a route that was previously fetched, the result is returned instantly from the in-memory LRU without any network call. The LRU order is persisted to the local database after every query and every history navigation, so on the next app launch the cache is restored in the correct eviction order and the most recently queried route is displayed immediately.

This strategy was chosen to avoid redundant network calls for repeated route queries within a session and across sessions, while bounding memory usage with the eviction policy.

Kotlin — LRU Cache (In-Memory + DataStore Persistence)
The navigation feature implements a least recently used caching strategy with a capacity of 10 routes, utilizing a linked hash map structure to manage in-memory access and eviction. This memory-based cache is backed by a persistent key-value store that saves a serialized snapshot of the entire navigation state—including the cached routes, the path history, and the current history index—whenever the state changes. When a user requests a route, the system first queries the in-memory structure; if the data is present, it is returned instantly and its access order is updated. If the route is not found, it is fetched from the network and added to the cache, triggering the eviction of the oldest entry if the maximum capacity has been reached.

This persistence mechanism ensures that both the cached routes and the user's navigation history are fully restored when the app restarts. By serializing the state into a JSON format and saving it to local storage, the application avoids redundant network calls for previously calculated paths and preserves the user's exact position within their navigation history. This strategy was chosen to provide a seamless, responsive experience that maintains continuity across sessions while strictly bounding memory usage through a defined eviction policy.

# Rooms
Search Results Paging Cache — Flutter
The Flutter rooms search flow uses a bounded in-memory cache for the last successful search only. After page 1 is fetched successfully from the backend, the app stores that page in memory and then silently prefetches pages 2 and 3 in the background. The cached pages are indexed by page number and reused only for that same last successful search snapshot.

Search Results Paging Cache — Kotlin
The Kotlin rooms search flow uses a bounded in-memory snapshot cache for the last successful search only. After page 1 is fetched successfully from backend, it stores page 1 in memory and silently prefetches pages 2 and 3 in background. Cached pages are indexed by page number and reused only for that same last successful search snapshot.

This is a SparseArray-style cache in the sense that it stores a small sparse subset of integer-indexed result pages (BOTH):
page 1
page 2
page 3

It is not LRU, because it does not keep multiple historical searches and does not evict by recency. It is not persistent storage either. It lives only in memory during the current app session.

Behavior summary: (BOTH)
Cache is created only after a successful page-1 search response.
Pages 2 and 3 are prefetched in the background.
Prefetch failures are silent and never block the UI.
A new successful search replaces the old cached snapshot entirely.
Only the first 3 pages are eligible for offline fallback.

Home Search Parameters Cache — Flutter
The Flutter home search form also keeps a memory-only snapshot of the user’s current search parameters so that reopening the home screen restores the latest values instead of resetting them immediately to defaults.

This is implemented as an ArrayMap-style cache because it stores a small fixed set of named key-value parameters:
room input text
selected utilities
selected date
since time
until time
close-to-me toggle

If no cached snapshot exists yet, the home screen falls back to its built-in defaults:
empty room text
no selected utilities
today
current time
current time + 90 minutes
close to me = false

This cache is also memory-only and tied to the current Flutter app session.

Home Search Parameters Cache — Kotlin
Kotlin home search also keeps a memory-only snapshot of the latest search configuration so reopening home can restore prior inputs instead of always hard-resetting immediately.

This is implemented as an ArrayMap-style cache because it stores a small fixed set of named key-value parameters:
room input text (classroom)
selected utilities (utilityDisplayNames)
selected date
since time
until time

If no cached snapshot exists yet, the home screen falls back to its built-in defaults that are the same as in Flutter:

This cache is also memory-only and tied to the current Flutter app session.

# Favorites
Favorites — Flutter
The current Flutter favorites implementation does not use a dedicated cache layer for favorites retrieval. Instead, it relies on local SQLite persistence for room snapshots and pending mutations, which supports optimistic UI updates and eventual synchronization.

Favorites — Kotlin
The current Kotlin favorites implementation does not use a network-only favorites flow. Instead, it relies on local Room persistence for favorite room snapshots and pending mutations, which supports optimistic UI updates and eventual synchronization.

# Schedule
When the application fetches automated room recommendations based on a user's specific schedule (their free time blocks), the caching layer must be incredibly fast but highly sensitive to state changes. In this case three main strategies are used:

Persistent Key-Value Caching: Recommendations are stored in a local persistent database (SQLite/Drift for Flutter, Room/SQLite for Kotlin). The key is a composite string of the targetDate (e.g., "2026-04-25"), allowing fast retrieval of previously fetched results even when offline.

Fast Retrieval & Fallback: When the user navigates or requests recommendations, the app retrieves results from local storage instantly if available. If the device is online, it fetches fresh data from the backend and updates the cache. If offline, it falls back to the cached result and informs the user that availability may have changed.

Aggressive Invalidation (The Dependency Rule): The most critical rule for this cache is dependency invalidation. Because recommendations are strictly tied to the user's availability, any modification to the user's schedule (add, edit, or delete) must invalidate the recommendation cache. This ensures outdated availability data is not reused after schedule changes.