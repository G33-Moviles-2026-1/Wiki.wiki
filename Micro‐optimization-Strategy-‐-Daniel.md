# Schedule Rebuild Reduction

## Feature optimized

The optimized feature was the **Schedule** flow:

1. Import schedule using an ICS file.
2. Open the weekly schedule.
3. Add a manual class.
4. Confirm the class.
5. Return to the weekly schedule.

## Profiling tool

The app was profiled using **Flutter DevTools** in **debbug mode**:

```bash
flutter run
```

DevTools sections used:

- Performance Page
- Flutter Frames
- Trace widget builds
- Rebuild Stats

---

## Before optimization

Flutter DevTools detected UI jank during the Schedule flow. In the selected frame, the Build phase was the longest UI phase.

<img width="1484" height="945" alt="image" src="https://github.com/user-attachments/assets/63b4f5d7-f47b-4191-9bd1-b5ff889c43f2" />

The main rebuild problem was detected in the weekly calendar widgets:

| Widget / Component | Before |
|---|---:|
| `ClassTile` | 95 rebuilds |
| `Card` inside `ClassTile` | 95 rebuilds |
| `Container` inside `ClassTile` | 95 rebuilds |
| `IconButton` inside `ClassTile` | 95 rebuilds |
| `DayColumn` | 48 rebuilds |
| `FilterChip` in Add Class flow | 48 rebuilds |

<img width="1483" height="810" alt="image" src="https://github.com/user-attachments/assets/4ad97bef-b381-41dc-84ac-fe0498a6e788" />

## Problem detected

The weekly schedule UI was rebuilding too many widgets when the schedule changed.  
The old implementation also generated schedule columns inside the `build` method and created `DayColumn` / `ClassTile` widgets without stable keys.

<img width="1197" height="821" alt="image" src="https://github.com/user-attachments/assets/476c3021-66b1-486d-b346-4cb7f9838889" />
<img width="1187" height="774" alt="image" src="https://github.com/user-attachments/assets/f68480dc-9d0b-4313-86c1-b3fa4b8b1f87" />

<img width="907" height="132" alt="image" src="https://github.com/user-attachments/assets/942eb856-eaac-412e-8d7d-8cb30cd21558" />

<img width="938" height="912" alt="image" src="https://github.com/user-attachments/assets/121c7e47-a94d-4316-8562-65e28f268b14" />

---

## Optimization implemented

The optimization focused on reducing unnecessary rebuilds in the Schedule UI.

Implemented changes:

- Added stable `ValueKey`s to schedule tiles.
- Used class id when available.
- Added fallback keys using stable occurrence data.
- Added keys to day columns.
- Used Riverpod `select` so widgets listen only to the state they need.
- Added `const` constructors/widgets where possible.
- Preserved the same user-facing behavior.

<img width="935" height="590" alt="image" src="https://github.com/user-attachments/assets/a8153be4-6e27-4385-9923-5674b37e8377" />

<img width="946" height="566" alt="image" src="https://github.com/user-attachments/assets/4be9d599-d20c-42c6-ae9e-6dcce75da37b" />

---

## After optimization

The same flow was measured again after the changes.

| Metric | Before | After |
|---|---:|---:|
| `ClassTile` rebuilds | 95 | 44 |
| `Card` inside `ClassTile` | 95 | 44 |
| `Container` inside `ClassTile` | 95 | 44 |
| `IconButton` inside `ClassTile` | 95 | 44 |
| `Text` inside `ClassTile` | 95 | 53 |

<img width="934" height="431" alt="image" src="https://github.com/user-attachments/assets/ede02a21-50e6-4cd8-abb3-fbe8dbc0323b" />
<img width="942" height="615" alt="image" src="https://github.com/user-attachments/assets/28ed3f3b-fff4-4119-9375-257c9d322722" />


DevTools still detected some jank after the optimization, but it was more related to Raster/Paint work. The Build-related rebuild issue was reduced.

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/466fca0b-bf7d-43df-aab4-68c0f85d33c6" />

---

## Result

The main improvement was reducing `ClassTile` rebuilds:

```txt
Before: 95 rebuilds
After:  44 rebuilds
```

This is approximately a **53.7% reduction**:

```txt
(95 - 44) / 95 = 53.7%
```

## Conclusion

This micro-optimization improved the Schedule feature by reducing unnecessary widget rebuilds in the weekly calendar flow. The feature behavior stayed the same, but the UI now performs less Build work when importing schedules and adding manual classes.
