## 1. Reconnect (many refreshes at once)

### Where
`NetworkMonitor.kt` publishes isOnline; `SyncManager.kt` listens and on every online transition runs `flushQueue()`, then `scheduleRepository.syncEntireScheduleFromBackend()` and `bookingRepository.refreshBookings()`. Separately, `BookingsViewModel`, `FriendsViewModel`, `NotificationsViewModel`, `FavoritesViewModel`, and `AccountViewModel` each collect `NetworkMonitor.isOnline` and trigger their own refresh when the flag becomes true.

### Design
Introduce a single reconnect coordinator (or extend `SyncManager`) with a short debounce (e.g. 300–500 ms), a `Mutex` so only one “online recovery” runs at a time, and `distinctUntilChanged()` on connectivity before collectors fire network work. `ViewModel`s should either subscribe to a shared “sync completed” event or skip their own full refresh if `SyncManager` already refreshed that domain.

### Why it's a problem
One Wi‑Fi blip can cause many HTTP calls and DB writes in parallel (schedule full sync + bookings + friends + notifications + favorites). That spikes CPU, battery, and main-thread pressure from parsing JSON and updating `Room`, often without the user doing anything.

## 2. Booking sync: full table wipe + O(n²) duplicate matching

### Where
`BookingRepository.refreshBookings()` — nested pendingCreates × remoteBookings.find { ... }, then `bookingDao.clearAll()`, two `insertAll()` calls. `BookingsViewModel` also observes `repository.bookings` `Flow`, so every refresh rebuilds the list and recomposes the bookings UI.

### Design
Build a `HashSet` of keys (roomId, date, startTime prefix, endTime prefix) from remote bookings for O(n) duplicate detection. Replace `clearAll()` + bulk insert with upsert by id and delete only rows missing from server (keep PENDING_CREATE / PENDING_DELETE in `SQL`). Move PENDING_DELETE filter into `BookingDao` query instead of `.filter` in the `Flow` mapper.

### Why it's a problem
For n bookings you do O(n²) comparisons, then delete and re-insert every row, which invalidates `Room`’s `Flow`, triggers DTO mapping for the full list, and forces `Compose` to treat the whole list as new even when one booking changed.

## 3. Friends snapshot: four DB queries + redundant full refresh

### Where
`FriendsRepository.loadLocalSnapshot()` — four `getFriendsByRole()` calls plus `filterVisibleSuggestions()`. `FriendsViewModel.refreshAll()` calls `loadLocalSnapshot()` twice per cycle; actions like accept/send often call `applyLocalSnapshot()` and `refreshAll()` (extra network + DB).

### Design
One `DAO` query: `SELECT * FROM cached_friends WHERE userKey = :userKey`, partition into roles in memory once. After local-only mutations (accept, send, delete), update `FriendsUiState` from the in-memory change or a single `loadLocalSnapshot()`; call `refreshAllParallel()` only on screen open, pull-to-refresh, or after reconnect debounce. Optionally expose `Flow` from `Room` so the UI does not manually reload.

### Why it's a problem
Opening or updating friends does 4× disk reads and often 3× network round-trips for one tap. On a slow device that feels like lag; it also keeps the IO dispatcher busy for no user-visible benefit when cache is already correct.

## 4. Results list: Compose items without stable keys

### Where
`ResultsScreen.kt` — `LazyColumn` uses `itemsIndexed(rooms)` without `key = { ... }`. Pagination updates rooms in `ResultsViewModel`; favorite toggles may change `favoriteIds` and recompose cards.

### Design
Use `items(rooms, key = { it.id }) { room -> ... }` (or `itemsIndexed` with `key = { _, room -> room.id }`). Keep `RoomCard` parameters stable; consider `remember(room.id)` for heavy sub-composables.

### Why it's a problem
Without keys, `Compose` cannot match old items to new ones when the list changes. It may recompose or relayout more rows than necessary, wasting CPU on scroll and page changes even when data is mostly the same.

## 5. NetworkMonitor health ping + duplicate “online” work

### Where
`NetworkMonitor.checkHealthWithRetries()` — up to 3 HTTP GETs with delays after `onAvailable` / `onCapabilitiesChanged`. Successful API calls can also call `reportNetworkSuccess()`, but ping still runs independently. Every true on `isOnline` retriggers all collectors in §1.

### Design
Use HEAD or a tiny `/health` endpoint with 1–2 s timeouts; skip ping if a recent API call succeeded (timestamp last success). Debounce publishing `isOnline = true` until one check passes. Coalesce `pingJob` so overlapping callbacks do not start parallel jobs.

### Why it's a problem
OS “has internet” ≠ your backend reachable; the ping is correct but expensive when repeated on flaky networks. Combined with §1, each failed-then-success cycle multiplies network and CPU cost without user action.