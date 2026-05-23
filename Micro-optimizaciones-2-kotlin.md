# Escenarios de prueba — Micro-optimizaciones

> **Restricción:** Solo se usa **Android Studio Profiler** (versión moderna basada en tareas). No se usan Network Inspector, Layout Inspector, Database Inspector, Logcat ni `adb` como herramientas de medición.

---

## Tareas disponibles en Android Studio Profiler

| Tarea | Para qué sirve |
|---|---|
| **View Live Telemetry** | Vista en vivo de CPU, memoria y energía. Útil para "screenshot del antes/después" general y comparar picos. |
| **Capture System Activities (System Trace)** | Traza Perfetto del sistema. Muestra hilos, frames (jank), secciones de Compose si se habilita *Composition Tracing*, secciones de Room, llamadas de red (vía atrace) y trabajo en dispatchers IO. **Es la tarea más versátil.** |
| **Find CPU Hotspots — Java/Kotlin Method Recording** | Instrumentación exacta de métodos. Mide tiempo y nº de invocaciones por método. Útil para contar llamadas a DAOs, `find {}`, `checkHealthWithRetries`, etc. |
| **Find CPU Hotspots — Callstack Sample** | Sampling de callstacks. Menos preciso pero más liviano. Para identificar funciones que consumen CPU en ráfagas de reconexión. |
| **Track Memory Consumption — Java/Kotlin Allocations** | Registra allocations en el heap durante la sesión. Útil para medir el costo de `clearAll + insertAll`, parseo de JSON masivo y mapeo DTO→Entity. |
| **Track Memory Consumption — Native Allocations** | No se usa en estos escenarios (la app es Kotlin puro). |
| **Analyze Memory Usage — Heap Dump** | Snapshot del heap en un momento. Para confirmar que no hay retención de listas/entities tras refresh. |

### Configuración previa (una sola vez)

1. **Habilitar Composition Tracing** para ver recomposiciones dentro de System Trace:
   ```kotlin
   // app/build.gradle.kts
   dependencies {
       implementation("androidx.compose.runtime:runtime-tracing:1.0.0-beta01")
   }
   ```
   Con esto, en la traza de Perfetto aparecen secciones por cada funcion @Composable invocada (necesario para los escenarios 2 y 4).

2. **App Debuggable** (ya visible en la imagen del Profiler).

3. **Build variant: debug** con `isMinifyEnabled = false` para que los nombres de metodos sean legibles en las trazas.

### Metodologia

- Correr cada escenario **3 veces** con el mismo dataset y la misma cuenta.
- Reportar la **mediana** de las 3 corridas.
- Para comparar ramas: grabar baseline en `beforeMicropt`, hacer checkout a `microopt` (o equivalente) y repetir.

---

## Escenario 1 — Reconnect storm: multiples refreshes simultaneos

**Archivos:** `NetworkMonitor.kt:73-115`, `SyncManager.kt:34`, `BookingsViewModel`, `FriendsViewModel`, `NotificationsViewModel`, `FavoritesViewModel`, `AccountViewModel`.

**Problema:** Una sola transicion online -> offline -> online dispara refresh completo de schedule + bookings + friends + notifications + favorites en paralelo, causando picos de CPU/red sin accion del usuario.

### Tareas del Profiler a usar
- **System Trace** (principal) -> ver paralelismo de hilos, secciones de red y trabajo en `Dispatchers.IO`.
- **Find CPU Hotspots — Java/Kotlin Method Recording** -> contar nro de invocaciones de `refreshBookings`, `refreshAll`, `syncEntireScheduleFromBackend`, `flushQueue`.
- **View Live Telemetry** -> screenshot del pico de CPU/energia durante la rafaga.

### Setup
- Usuario logueado con bookings, friends, favoritos y notificaciones cargados.
- App en pantalla principal con todos los ViewModels activos.

### Pasos
1. En Profiler, seleccionar el proceso `com.example.andespace`.
2. Iniciar tarea **Method Recording**.
3. En el dispositivo, activar/desactivar Wi-Fi **5 veces seguidas** con ~1 s entre toggles (modo avion sirve igual).
4. Esperar 10 s a que se estabilice la UI.
5. Detener la grabacion.
6. Repetir con **System Trace** capturando el mismo intervalo.
7. Repetir con **Live Telemetry** abierto para capturar screenshot del pico.

### Metricas

| Metrica | Tarea Profiler | Como leerla | Baseline | Optimizado | Delta% |
|---|---|---|---|---|---|
| Nro de invocaciones de `BookingRepository.refreshBookings` | Method Recording -> buscar metodo | Columna "Count" | | | |
| Nro de invocaciones de `FriendsRepository.refreshAllParallel` | Method Recording | Columna "Count" | | | |
| Nro de invocaciones de `ScheduleRepository.syncEntireScheduleFromBackend` | Method Recording | Columna "Count" | | | |
| Pico de CPU (%) durante la rafaga | Live Telemetry | Valor maximo del grafico | | | |
| Duracion de la rafaga (desde primera hasta ultima seccion IO) | System Trace | Seleccion entre marcadores | | | |
| Hilos IO activos en paralelo durante la rafaga | System Trace | Contar bandas activas en threads IO | | | |

### Criterio de exito
- `refreshBookings` invocado **1 vez** por rafaga de toggles, no 5.
- Pico de CPU reducido >= 40 %.
- Duracion total de la rafaga <= 50 % del baseline.

---

## Escenario 2 — Booking sync: O(n^2) + full table wipe

**Archivos:** `BookingRepository.kt:61-103`, `BookingsViewModel`, pantalla de bookings.

**Problema:** Para `n` bookings se hacen hasta `n*m` comparaciones para detectar duplicados; luego `clearAll()` + dos `insertAll()` invalidan el Flow de Room completo y Compose trata toda la lista como nueva aunque solo haya cambiado una fila.

### Tareas del Profiler a usar
- **Find CPU Hotspots — Java/Kotlin Method Recording** -> medir tiempo total de `refreshBookings`, nro de invocaciones de `List.find` dentro del loop y de `BookingDao.clearAll/insertAll`.
- **Track Memory Consumption — Java/Kotlin Allocations** -> cuantificar allocations de `BookingEntity`/`BookingDto` durante el refresh.
- **System Trace** (con Composition Tracing habilitado) -> contar recomposiciones de la pantalla de bookings tras cambiar 1 booking.

### Setup
- **2 bookings** en backend para el usuario. (1 completed, 1 active)

### Pasos
1. Abrir pantalla de bookings.
2. Iniciar **Method Recording**.
3. Ejecutar `refreshBookings()` (pull-to-refresh).
4. Detener grabacion. Anotar tiempo y conteos.
5. Iniciar **Java/Kotlin Allocations**.
6. Repetir el refresh. Detener y anotar bytes/objetos asignados.
7. Iniciar **System Trace**.
8. Ejecutar otro `refreshBookings()`.
9. Detener traza. En el panel de Compose, contar secciones de recomposicion de `BookingCard`/contenedor de la lista.

### Metricas

| Metrica | Tarea | Como leerla | Baseline | Optimizado | Delta% |
|---|---|---|---|---|---|
| Tiempo total de `refreshBookings` con 50 items (ms) | Method Recording | "Wall Time" del metodo | | | |
| Nro de invocaciones de `List.find` dentro de `refreshBookings` | Method Recording | Count del metodo `find` filtrado | ~250 (50*5) | ~55 (n+m) | |
| Nro de invocaciones de `BookingDao.clearAll` + `insertAll` por refresh | Method Recording | Count | clearAll=1, insertAll=2 | upsert minimal | |
| Bytes asignados durante 1 refresh | Java/Kotlin Allocations | "Total Allocations Size" del intervalo | | | |
| Objetos `BookingEntity` creados por refresh | Java/Kotlin Allocations | Filtrar clase, ver count | | | |
| Recomposiciones tras cambiar 1 booking | System Trace + Composition Tracing | Contar secciones `BookingCard` | ~50 | 1 | |

### Variantes
- Repetir con **200 bookings** para amplificar el efecto O(n^2) (la diferencia en Method Recording sera mas visible).

### Criterio de exito
- Tiempo de `refreshBookings` con 200 items reducido >= 50 %.
- Bytes asignados reducidos >= 60 % al evitar `clearAll + insertAll`.
- Recomposiciones <= numero de filas realmente modificadas.

---

## Escenario 3 — Friends: 4 queries DB + refresh duplicado por mutacion

**Archivos:** `FriendsRepository.kt:56-72` (`loadLocalSnapshot()`), `FriendsRepository.kt:158-247` (accept/send), `FriendsViewModel.refreshAll()`.

**Problema:** Cada `loadLocalSnapshot()` hace 4 queries separadas a `cached_friends`. `refreshAll()` la llama 2 veces por ciclo. Acciones como accept/send disparan `refreshAllParallel()` (3 network calls) sin necesidad cuando el cache ya es correcto.

### Tareas del Profiler a usar
- **Find CPU Hotspots — Java/Kotlin Method Recording** -> contar invocaciones de `FriendsDao.getFriendsByRole`, `loadLocalSnapshot`, `refreshAllParallel`.

### Setup
- Usuario con 2 amigos.

### Pasos
1. Cerrar la app por completo (kill). (Se trababa el profiler entonces se opto por tener la aplicacion abierta en la HomePage)
2. Abrir Profiler -> iniciar **Method Recording**.
3. Abrir la app y navegar a Friends.
4. Cerrar y volver a abrir Friends 3 veces mas sin tocar nada.
5. Detener grabacion. Anotar conteos.

### Metricas

| Metrica | Tarea | Como leerla | Baseline | Optimizado | Delta% |
|---|---|---|---|---|---|
| Invocaciones de `FriendsDao.getFriendsByRole` por apertura de Friends | Method Recording | Count | 4 | 1 | |
| Invocaciones de `loadLocalSnapshot` por ciclo de `refreshAll` | Method Recording | Count | 2 | 1 | |

### Criterio de exito
- `getFriendsByRole` invocado **1 vez** por snapshot, no 4.
- Mutaciones (accept/send/delete) no disparan `refreshAllParallel` salvo en pull-to-refresh, apertura o reconexion.
- Latencia desde tap a UI actualizada reducida >= 50 % (medible en System Trace).

---

## Escenario 4 — Lista de resultados: items sin keys estables en LazyColumn

**Archivos:** `ResultsScreen.kt:148`, `ResultsViewModel`, `RoomCard`, `FavoritesViewModel`.

**Problema:** `itemsIndexed(rooms)` sin `key = { room.id }` hace que Compose no pueda identificar que item cambio. Al togglear 1 favorito o paginar, recompone mas filas de las necesarias.

### Tareas del Profiler a usar
- **System Trace** con **Composition Tracing** habilitado (configuracion previa) -> contar recomposiciones de `RoomCard` y detectar jank frames.
- **Find CPU Hotspots — Java/Kotlin Method Recording** -> tiempo gastado dentro de `RoomCard` composable.

### Setup
- Busqueda que retorne >=30 rooms con paginacion (>=3 paginas).

### Pasos
1. Abrir Profiler -> iniciar **System Trace** (con Composition Tracing activo).
2. En el dispositivo, hacer scroll completo de la primera pagina (top -> bottom -> top).
3. Marcar como favorito **el room #5 unicamente**.
4. Navegar a la pagina 2 y luego regresar a la pagina 1.
5. Detener la traza.
6. En el visor de Perfetto/System Trace:
   - Buscar la seccion de **Janky Frames** (banda de Choreographer) -> contar frames > 16 ms.
   - En la pista de Compose, contar secciones de `RoomCard` durante cada accion (toggle favorito, cambio de pagina).

### Metricas

| Metrica | Tarea | Como leerla | Baseline | Optimizado | Delta% |
|---|---|---|---|---|---|
| Recomposiciones de `RoomCard` al toggle de 1 favorito | System Trace + Composition Tracing | Contar secciones `RoomCard` en el intervalo | ~ items visibles | 1 | |
| Recomposiciones al cambiar de pagina (datos repetidos) | System Trace | Igual | Todos | Solo los nuevos | |
| Jank frames durante scroll de 30 items | System Trace | Banda "Janky Frames" / "Frame Lifecycle" | | | |
| Tiempo wall total dentro de `RoomCard` durante 1 scroll completo | Method Recording | "Wall Time" agregado del composable | | | |

### Criterio de exito
- Toggle de 1 favorito -> **1** recomposicion de `RoomCard` (no n).
- 0 jank frames durante scroll lineal a velocidad media.
- Tiempo agregado en `RoomCard` reducido >= 30 % en paginacion.

---

## Tabla de resultados consolidada

Completar tras correr todos los escenarios en ambas ramas (`beforeMicropt` vs `microopt`).

| Esc. | Metrica principal | Tarea Profiler | Rama `beforeMicropt` | Rama `microopt` | Mejora (Delta%) |
|---|---|---|---|---|---|
| 1 | Invocaciones `refreshBookings` por reconexion | Method Recording | | | |
| 1 | Pico CPU (%) | Live Telemetry | | | |
| 2 | Tiempo `refreshBookings` x 50 items (ms) | Method Recording | | | |
| 2 | Bytes asignados por refresh | Java/Kotlin Allocations | | | |
| 2 | Recomposiciones al cambiar 1 booking | System Trace + Composition Tracing | | | |
| 3 | Invocaciones `getFriendsByRole` por snapshot | Method Recording | | | |
| 3 | Tiempo tap "Aceptar" -> UI actualizada (ms) | System Trace | | | |
| 4 | Recomposiciones al togglear 1 favorito | System Trace + Composition Tracing | | | |
| 4 | Jank frames en scroll | System Trace | | | |
| 5 | Duracion worst-case del job de ping (s) | System Trace | | | |
| 5 | Pings tras API success reciente | Method Recording | | | |

## Evidencia a adjuntar por escenario

- [ ] Captura del Method Recording mostrando los metodos relevantes y sus counts.
- [ ] Captura del System Trace con el intervalo de interes marcado.
- [ ] Captura de Live Telemetry mostrando picos antes/despues.
- [ ] Captura del panel de Composition Tracing dentro del System Trace (escenarios 2 y 4).
- [ ] Captura del panel de Java/Kotlin Allocations con el filtro de clase aplicado (escenario 2).
