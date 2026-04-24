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