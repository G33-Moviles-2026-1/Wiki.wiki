# Multi-threading & Concurrency Strategies

## 1. `async` / `await` — Non-blocking API Calls

**Protocol:** `Future<T>`, `async`/`await` keywords

**Where:** All use cases, repositories, notifiers, and widget event handlers.

**Reason:** Every network request suspends the current function at each `await`, returning control to the event loop so the UI keeps rendering at 60fps. Without it, a 300ms API call would freeze the UI for 300ms, dropping ~18 frames and showing a stuck loading indicator.

---

## 2. `compute()` — One-shot Background Isolate

**Protocol:** `compute(function, argument)` — Flutter wrapper over `Isolate.run()`

**Where:** Room availability parsing in the rooms data layer.

**Reason:** JSON parsing of structured objects (slots, time ranges, availability state) is CPU-bound work. Running it on the main isolate blocks rendering for the duration of the parse. `compute()` sends the raw JSON to a background isolate, parses there, and returns the domain entity to the main isolate — main thread stays free throughout.

---

## 3. `Future.microtask()` — Deferred Async Init from Sync Context

**Protocol:** `Future.microtask(callback)`

**Where:** `PathNotifier.build()`, bookings notifier load.

**Reason:** Riverpod's `build()` must return state synchronously. To kick off async work (SQLite read, network call) without blocking the first frame, the work is scheduled into the microtask queue. Microtasks run after the current event loop turn completes but before the next frame, giving zero-delay first render with async work starting immediately after.

---

## 4. Two-phase Async Load — Cache Then Network

**Protocol:** Sequential `await` calls with independent `try`/`catch` per phase.

**Where:** Bookings list, navigation path cache restore on screen open.

**Reason:** Two operations run in sequence — first read local SQLite (instant), emit state so the user sees data immediately; then fetch from network, emit updated state. Each phase is independently non-fatal. User sees data in under 16ms regardless of network conditions.

---

## 5. `Stream.periodic` + `asyncMap` — Continuous Background Polling

**Protocol:** `Stream.periodic(interval).asyncMap(asyncCallback)`

**Where:** `ConnectivityRecoveryService` — fires DNS lookup every 3 seconds.

**Reason:** Platform connectivity APIs report network interface state, not real internet reachability. A DNS lookup to a known hostname is the only reliable reachability check. `asyncMap` ensures ticks do not stack if a lookup takes longer than the interval. Stream runs for the app lifetime with no manual polling loop.

---

## 6. Sequential Async Queue Flush — Eventual Connectivity

**Protocol:** `while` loop with `await` per action, subscribed to recovery `Stream`.

**Where:** `ConnectivityQueueService`, triggered on connectivity recovery.

**Reason:** On recovery, each pending action executes sequentially. Sequential (not parallel) execution prevents race conditions between related actions. Connectivity failure stops the flush and re-enqueues at the front for the next recovery. Server errors are discarded and reported to the user via event stream.

---

## 7. `addPostFrameCallback` — Post-render Async Trigger

**Protocol:** `WidgetsBinding.instance.addPostFrameCallback(callback)`

**Where:** Room detail body `initState()` — triggers availability load.

**Reason:** Async state mutations cannot safely fire during `initState()` because the widget tree is not yet fully built and `ref` is not ready. Deferring to the first frame callback guarantees the widget is mounted and Riverpod state can be safely mutated.

---

## 8. `ref.listen` — Reactive Async Side Effects

**Protocol:** Riverpod `ref.listen(provider, callback)`

**Where:** App-wide sync result dialog, create booking screen, my bookings screen.

**Reason:** Decouples async background work (queue flush, network result) from UI reactions (show dialog, pop screen, show snackbar). The notifier emits state; the widget reacts. No polling, no shared mutable UI references in the business logic layer.

---

## Summary

| Strategy | Protocol | Purpose |
| :--- | :--- | :--- |
| Non-blocking API calls | `async`/`await` | Suspend function without blocking UI thread |
| Off-thread JSON parsing | `compute()` | CPU-bound work off main isolate |
| Async init from sync context | `Future.microtask()` | Kick off async work from synchronous `build()` |
| Two-phase cache + network | Sequential `await` with isolated `try`/`catch` | Instant cached UI then background refresh |
| Connectivity polling | `Stream.periodic` + `asyncMap` | Non-stacking continuous reachability check |
| Offline queue flush | `await` loop on recovery stream | Order-preserving sequential action replay |
| Post-render async trigger | `addPostFrameCallback` | Safe async start after widget tree built |
| Reactive side effects | `ref.listen` | UI reaction to async state without polling |