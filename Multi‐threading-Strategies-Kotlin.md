- Kotlin Coroutines as the core async model
The project uses coroutines for almost all concurrent work (network calls, DB I/O, background sync, UI state updates).

- viewModelScope for lifecycle-aware concurrency
UI-related async work runs in ViewModels with viewModelScope.launch, so jobs are canceled automatically when the ViewModel is cleared.

- Dispatchers.IO for blocking I/O work
Repository operations that hit network or Room are explicitly moved to Dispatchers.IO (for example in favorites sync/repository paths), keeping the main thread responsive.

- StateFlow-based reactive UI updates
MutableStateFlow/StateFlow are used to publish state from ViewModels to Compose UI in a thread-safe reactive way.

- Flow collection for continuous background observation
The app collects flows (e.g., connectivity and preferences) to react to changes over time without blocking UI.

- Serialized critical sections with Mutex
Favorites pending-sync processing uses a coroutine Mutex to prevent concurrent sync loops from racing and duplicating/conflicting operations.

- Room + suspend DAO methods
Database calls are suspend functions, integrated with coroutines so DB operations happen off main thread.

- Fire-and-forget background tasks for prefetch/sync
Some non-critical tasks (like results prefetch and retry sync triggers) run asynchronously and fail silently by design when appropriate for UX continuity.

- WorkManager for Persistent Background Tasks The project uses WorkManager (e.g., in BookingRepository) to handle synchronization tasks that must complete even if the app is closed or the device restarts. It uses network constraints to ensure sync only happens when the device is online.

- SupervisorJob for Isolated Failure Handling Infrastructure components like NetworkMonitor, ScheduleRepository, and SyncManager use SupervisorJob in their custom coroutine scopes. This prevents a failure in one background operation from canceling all other concurrent tasks in the same scope.

- Serialized Critical Sections with Mutex Beyond favorites, the NavigationRepository uses a Mutex (stateMutex.withLock) to synchronize access to the navigation history and cache. This prevents race conditions when the user navigates quickly or when state restoration overlaps with new route queries.

- Custom Long-Lived Coroutine Scopes Several repositories and services define their own CoroutineScope (usually combined with Dispatchers.IO and SupervisorJob). This allows background processes like network monitoring or data pre-fetching to live independently of any specific screen or ViewModel lifecycle.

- Reactive State Update via immediate Dispatchers While often implicit, the project relies on Dispatchers.Main.immediate through StateFlow updates to ensure that UI state changes are reflected instantly in Compose without waiting for the next frame if they are already on the main thread.

- Concurrency-Safe Snapshot Persistence The navigation system serializes its entire state into a JSON snapshot. This operation is moved to Dispatchers.IO to ensure that heavy serialization and disk writing do not block the UI or the repository's main logic flow.