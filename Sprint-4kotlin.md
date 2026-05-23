## 1. Reconnect (many refreshes at once)



### Where
NetworkMonitor.kt publishes isOnline; SyncManager.kt listens and on every online transition runs flushQueue(), then scheduleRepository.syncEntireScheduleFromBackend() and bookingRepository.refreshBookings(). Separately, BookingsViewModel, FriendsViewModel, NotificationsViewModel, FavoritesViewModel, and AccountViewModel each collect NetworkMonitor.isOnline and trigger their own refresh when the flag becomes true.

<img width="838" height="267" alt="image" src="https://github.com/user-attachments/assets/4bb22c11-389d-463e-bda9-b0a64d2af5ac" />
<img width="1022" height="458" alt="image" src="https://github.com/user-attachments/assets/3d7ddf0f-9aa7-47da-ad8d-d6150fb6f41d" />
<img width="906" height="230" alt="image" src="https://github.com/user-attachments/assets/b626a3f2-c5f0-4f97-b9a2-8c4b5cd3a098" />

<img width="1212" height="506" alt="image" src="https://github.com/user-attachments/assets/86dbae72-83f8-4b8d-b122-093aaf9b6735" />

### Design
Introduce a single reconnect coordinator (or extend SyncManager) with a short debounce (e.g. 300–500 ms), a Mutex so only one “online recovery” runs at a time, and distinctUntilChanged() on connectivity before collectors fire network work. ViewModels should either subscribe to a shared “sync completed” event or skip their own full refresh if SyncManager already refreshed that domain.

<img width="590" height="675" alt="image" src="https://github.com/user-attachments/assets/a0e95b46-7f9f-4b49-b9a8-37cce867c9a3" />
<img width="549" height="196" alt="image" src="https://github.com/user-attachments/assets/beb5908e-9cd7-4174-869c-f08ce7da6f5d" />
<img width="597" height="170" alt="image" src="https://github.com/user-attachments/assets/a1aece77-31ba-48f5-ae6a-84f688841f0d" />
<img width="681" height="202" alt="image" src="https://github.com/user-attachments/assets/7ec3d0b5-6e98-40b0-b914-89b01af16052" />


### Why it's a problem
One Wi‑Fi blip can cause many HTTP calls and DB writes in parallel (schedule full sync + bookings + friends + notifications + favorites). That spikes CPU, battery, and main-thread pressure from parsing JSON and updating Room, often without the user doing anything.

<img width="1219" height="715" alt="image" src="https://github.com/user-attachments/assets/ab2d747d-2b61-40b9-9229-9213fb24a992" />


## 2. Booking sync: full table wipe + O(n²) duplicate matching

### Where
BookingRepository.refreshBookings()  nested pendingCreates × remoteBookings.find { ... }, then bookingDao.clearAll(), two insertAll() calls. BookingsViewModel also observes repository.bookings Flow, so every refresh rebuilds the list and recomposes the bookings UI.

<img width="1017" height="204" alt="image" src="https://github.com/user-attachments/assets/3a76540f-82e3-47ec-8e37-6f7aae2f9d2f" />
<img width="1014" height="488" alt="image" src="https://github.com/user-attachments/assets/240291c1-8315-4a84-a41a-66ebb1d46b3f" />
<img width="1018" height="335" alt="image" src="https://github.com/user-attachments/assets/d3abf9b6-1109-4476-95cf-3be310063805" />

<img width="1400" height="569" alt="image" src="https://github.com/user-attachments/assets/570e1fd7-42b7-4072-bc13-7077026082e1" />


### Design
Build a HashSet of keys (roomId, date, startTime prefix, endTime prefix) from remote bookings for O(n) duplicate detection. Replace clearAll() + bulk insert with upsert by id and delete only rows missing from server (keep PENDING_CREATE / PENDING_DELETE in SQL). Move PENDING_DELETE filter into BookingDao query instead of .filter in the Flow mapper.

<img width="955" height="268" alt="image" src="https://github.com/user-attachments/assets/6a3f9b02-9c53-4e71-93d6-782bfaca851f" />
<img width="861" height="153" alt="image" src="https://github.com/user-attachments/assets/fb6f8217-ad4b-4ae6-ac0c-b39642de8985" />
<img width="802" height="667" alt="image" src="https://github.com/user-attachments/assets/486a5819-f8c3-4e71-a484-f5e6ebb92b19" />

### Why it's a problem
For n bookings you do O(n²) comparisons, then delete and re-insert every row, which invalidates Room’s Flow, triggers DTO mapping for the full list, and forces Compose to treat the whole list as new even when one booking changed.

<img width="1406" height="635" alt="image" src="https://github.com/user-attachments/assets/d9e9a23c-ca9c-4f8a-81af-97ab896de74f" />


## 3. Friends snapshot: four DB queries + redundant full refresh

### Where
FriendsRepository.loadLocalSnapshot()  four getFriendsByRole() calls plus filterVisibleSuggestions(). FriendsViewModel.refreshAll() calls loadLocalSnapshot() twice per cycle; actions like accept/send often call applyLocalSnapshot() and refreshAll() (extra network + DB).

<img width="1051" height="584" alt="image" src="https://github.com/user-attachments/assets/491ecd53-8115-4832-9d9e-37c1ed0112c3" />
<img width="1035" height="309" alt="image" src="https://github.com/user-attachments/assets/e57be642-822b-4be2-8f76-25539cf8134e" />
<img width="1029" height="436" alt="image" src="https://github.com/user-attachments/assets/87dfdf61-d116-4f02-877b-d1a6a1562ef9" />
<img width="1223" height="809" alt="image" src="https://github.com/user-attachments/assets/9241d952-15fb-4318-a0e2-6873f924316d" />


### Design
One DAO query: SELECT * FROM cached_friends WHERE userKey = :userKey, partition into roles in memory once. After local-only mutations (accept, send, delete), update FriendsUiState from the in-memory change or a single loadLocalSnapshot(); call refreshAllParallel() only on screen open, pull-to-refresh, or after reconnect debounce. Optionally expose Flow from Room so the UI does not manually reload.

<img width="860" height="577" alt="image" src="https://github.com/user-attachments/assets/23837025-5144-4bbf-b7ba-180a7f4b8a66" />
<img width="669" height="266" alt="image" src="https://github.com/user-attachments/assets/3184e59f-881e-42de-b70c-33ed0966e951" />
<img width="654" height="534" alt="image" src="https://github.com/user-attachments/assets/1ccd9fdb-0f65-447d-90e9-2d09c625a88a" />

### Why it's a problem
Opening or updating friends does 4× disk reads and often 3× network round-trips for one tap. On a slow device that feels like lag; it also keeps the IO dispatcher busy for no user-visible benefit when cache is already correct.

<img width="1220" height="824" alt="image" src="https://github.com/user-attachments/assets/18fa31c5-e9f7-4a6f-89a2-172c706ea08f" />


## 4. Results list: Compose items without stable keys

### Where
ResultsScreen.kt  LazyColumn uses itemsIndexed(rooms) without key = { ... }. Pagination updates rooms in ResultsViewModel; favorite toggles may change favoriteIds and recompose cards.

<img width="1021" height="471" alt="image" src="https://github.com/user-attachments/assets/098a54c4-e88e-48e0-8187-126a35d53c89" />
<img width="1225" height="770" alt="image" src="https://github.com/user-attachments/assets/62077424-5276-46fe-9b2d-d12ed97f1b30" />


### Design
Use items(rooms, key = { it.id }) { room -> ... } (or itemsIndexed with key = { _, room -> room.id }). Keep RoomCard parameters stable; consider remember(room.id) for heavy sub-composables.

<img width="971" height="463" alt="image" src="https://github.com/user-attachments/assets/56892411-7e58-4e88-aaeb-590beebb0f66" />


### Why it's a problem
Without keys, Compose cannot match old items to new ones when the list changes. It may recompose or relayout more rows than necessary, wasting CPU on scroll and page changes even when data is mostly the same.
<img width="1220" height="828" alt="image" src="https://github.com/user-attachments/assets/07d8706b-687d-475f-a75f-18adb2a18d01" />


## 5. NetworkMonitor health ping + duplicate “online” work

### Where
NetworkMonitor.checkHealthWithRetries()  up to 3 HTTP GETs with delays after onAvailable / onCapabilitiesChanged. Successful API calls can also call reportNetworkSuccess(), but ping still runs independently. Every true on isOnline retriggers all collectors in §1.

<img width="729" height="657" alt="image" src="https://github.com/user-attachments/assets/9f7bb69c-8fe4-422b-a8f5-015474a0597f" />

### Design
Use HEAD or a tiny /health endpoint with 1–2 s timeouts; skip ping if a recent API call succeeded (timestamp last success). Debounce publishing isOnline = true until one check passes. Coalesce pingJob so overlapping callbacks do not start parallel jobs.

<img width="724" height="707" alt="image" src="https://github.com/user-attachments/assets/25c92be8-53b3-40b4-b18c-165672414732" />
<img width="613" height="479" alt="image" src="https://github.com/user-attachments/assets/4296746d-69e1-493e-a46f-6832029af7e1" />

### Why it's a problem
OS “has internet” ≠ your backend reachable; the ping is correct but expensive when repeated on flaky networks. Combined with §1, each failed-then-success cycle multiplies network and CPU cost without user action.
