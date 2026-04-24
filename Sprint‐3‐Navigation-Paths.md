## Feature Description

The navigation paths feature allows users to find a walking route between any two rooms on campus. The user enters an origin room and a destination room (or selects a destination directly from a room detail screen), taps "Show me the way", and receives a numbered list of step-by-step directions along with an estimated travel time. The origin can also be determined automatically by locating the nearest campus node to the device's GPS position. Previously queried routes are cached so repeated queries are answered instantly without a network call. Users can navigate backwards and forwards through their query history within the session and across app restarts.

## Caching Strategies:

### Flutter — LRU Cache (In-Memory + Persistent)

The navigation path feature uses an LRU (Least Recently Used) cache with a capacity of 10 routes, backed by a local SQLite table for persistence across app restarts. When the user queries a route that was previously fetched, the result is returned instantly from the in-memory LRU without any network call. The LRU order is persisted to the local database after every query and every history navigation, so on the next app launch the cache is restored in the correct eviction order and the most recently queried route is displayed immediately.

This strategy was chosen to avoid redundant network calls for repeated route queries within a session and across sessions, while bounding memory usage with the eviction policy.

## Local Storage:

### Flutter - Navigation Paths SQLite Table

Stores up to 10 previously fetched routes in LRU order to restore the in-memory cache across app restarts. Fully replaced on every cache write.

| Column | Type | Description |
| :--- | :--- | :--- |
| cacheKey | TEXT (PK) | "originRoom\|destRoom" composite key |
| originText | TEXT | Origin room identifier |
| destText | TEXT | Destination room identifier |
| stepsJson | TEXT | JSON-encoded list of step strings |
| totalTimeSeconds | INTEGER | Estimated travel time in seconds |
| accessedAt | INTEGER | Epoch ms — defines LRU eviction order on reload |

**Lifecycle:** Fully replaced (delete all + insert all) after every successful route query and after every history navigation. Loaded once on navigation screen open to restore the in-memory LRU cache and display the last queried route.