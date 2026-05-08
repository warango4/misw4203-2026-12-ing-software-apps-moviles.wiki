## Dispositivo 1 

## HU05 — Consultar listado de coleccionistas

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/8cd6fae3-e044-464e-86e9-cd1771f496d7" />


**Duración de la sesión:** 14.44 segundos — cubre el arranque desde la pestaña
de coleccionistas, la carga del listado y la navegación al detalle de un
coleccionista.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                  | Significado                                                                  |
|-----------------|----------------------------------|------------------------------------------------------------------------------|
| t=0.01s         | Main thread, Runtime workers     | Arranque del runtime de Kotlin y la app                                      |
| t=0.94s         | JIT, HeapTaskDaemon, Binder, RenderThread | Inicialización completa del runtime Android                        |
| t=0.96s         | Studio:Agent, Studio:MemoryAgent | Conexión del profiler de Android Studio                                      |
| t=1.55s         | OkHttp TaskRunner, Okio Watchdog | Primera llamada HTTP al backend — endpoint `/collectors`                     |
| t=1.55s         | Sampling Profil                  | Inicio del muestreo de CPU por el profiler                                   |
| t=2.76s         | EmojiCompatInit, glide-active    | Inicialización diferida de emoji y Glide — inicio de carga de avatares       |
| t=3.16s         | glide-disk-cache                 | Glide accede al caché en disco para imágenes de coleccionistas                |
| t=3.36s         | glide-source-thread, OkHttp Connecti | Glide descarga imágenes desde red + pool de conexiones HTTP              |
| t=3.54s — 3.56s | CPU session event                | Pico y cierre — listado de coleccionistas completamente renderizado           |
| t=3.56s         | glide-source-thread              | Segunda instancia de Glide — carga de avatares restantes del listado         |
| t=7.97s         | hwuiTask0, hwuiTask1             | Hardware UI rendering — RecyclerView de coleccionistas renderizado en GPU    |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                             |
|-----------------------|---------|-----------------------------------------------------------------|
| `om.misw.vinilos`     | 14      | Hilo principal — UI y coordinación                              |
| `Runtime worker`      | 8       | Coroutines de Kotlin — fetch del listado de coleccionistas      |
| `Jit thread pool`     | 6       | Compilación JIT activa en los primeros 2 segundos               |
| `RenderThread`        | 11      | Renderizado de UI — más activo que en HU03, scroll intenso      |
| `OkHttp TaskRunner`   | 3       | Llamada HTTP al endpoint `/collectors`                          |
| `Okio Watchdog`       | 2       | Supervisión de timeouts de red                                  |
| `glide-active`        | 1       | Gestión de recursos de imagen en memoria                        |
| `glide-disk-cache`    | 2       | Caché de imágenes en disco                                      |
| `glide-source-thread` | 2       | Descarga de imágenes de coleccionistas desde red                |
| `hwuiTask`            | 2       | Renderizado GPU del RecyclerView                                |

**Dato clave:** `RenderThread` tiene 11 eventos frente a 3 de HU03, lo que
indica mayor actividad de renderizado — el listado de coleccionistas tiene
un layout de tarjetas más complejo (`MaterialCardView` + `RippleDrawable`)
que genera más trabajo de composición en GPU.

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                        |
|---------------------|------------------------------------------------------------------------------|
| t=1.08s — t=1.10s   | Pico inicial — deserialización JSON del endpoint `/collectors`               |
| t=3.71s — t=3.85s   | Renderizado completo del RecyclerView con tarjetas de coleccionistas         |
| t=7.52s — t=7.68s   | Transición de navegación hacia el detalle del coleccionista                  |

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/75a8685c-16b2-466c-b82c-69b49caf2a7a" />


**Duración de la sesión:** 15.53 segundos.

#### Resumen de allocations — fase HU05 (t=0s a t=8s)

| Métrica                   | Valor |
|---------------------------|-------|
| Allocations registradas   | 181   |
| Deallocations registradas | 166   |
| Objetos netos retenidos   | 15    |
| Net retention ratio       | 8.3%  |

Ratio de retención saludable. Los 15 objetos retenidos corresponden a
bindings, observers de LiveData y el `CollectorsFragment` activo en memoria.

#### Cronología de allocations — HU05

| Segundo | Allocations | Fase                                                                              |
|---------|-------------|-----------------------------------------------------------------------------------|
| t=1s    | 7           | Inicialización del sistema de profiling y clases del SO                           |
| t=2s    | 37          | `SafeIterableMap` (LiveData), EmojiCompat, inicio de carga del JSON              |
| t=3s    | 42          | **Pico máximo** — OkHttp procesando respuesta + Glide iniciando carga de avatares |
| t=4s    | 22          | Glide configurando decoders, `MaterialCardView`, `RippleDrawable`, layout de texto |
| t=5s    | 13          | Glide optimizando bitmaps de avatares, SSL context, `CollectorsFragment` activo   |
| t=6s    | 11          | `CollectorsFragment`, `CollectorRepository`, `CollectorAlbum`, transiciones       |
| t=7s    | 2           | `ProfileInstaller.DiagnosticsCallback` — baseline profile                         |
| t=8s    | 1           | Actividad residual post-render                                                    |

---

### Conclusión HU05

- **Tiempo hasta primer render visible:** ~7.97 segundos desde arranque,
  incluyendo inicialización del runtime, JIT, OkHttp, EmojiCompat y Glide.
  El tiempo más alto respecto a HU01 y HU03 se explica por el layout más
  complejo de las tarjetas (`MaterialCardView` + `RippleDrawable`) y por la
  mayor actividad de `RenderThread` (11 eventos vs 3 de HU03).
- **`SafeIterableMap` allocado en t=2.12s** confirma que el LiveData del
  `CollectorsViewModel` registra correctamente sus observers desde el inicio
  del Fragment.
- **`CollectorAlbum` allocado en t=6.48s** indica que el modelo de datos
  anidado del detalle del coleccionista se pre-instancia durante la carga
  del listado, preparando la navegación a HU06.
- **Glide con `ConnectivityMonitor`** activo — supervisa la red y reintenta
  cargas de imagen si la conexión se interrumpe.
- **Sin memory leaks.** 15 objetos retenidos — ciclo de vida normal del Fragment.
- **Sin ANR ni crashes.** Main thread libre en todo momento.

---

## Dispositivo 2

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/f1df0283-b968-46fe-bb0c-bcdfd72b81a7" />


**Duración de la sesión:** 14.53 segundos — cubre el arranque desde la
pestaña de coleccionistas, la carga del listado y la navegación al detalle
de un coleccionista.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                        | Significado                                                                         |
|-----------------|----------------------------------------|-------------------------------------------------------------------------------------|
| t=0.01s         | Main thread, Signal Catcher, JIT       | Arranque inmediato del runtime Samsung                                              |
| t=0.02s         | HeapTaskDaemon, FinalizerDaemon x3, Studio:Agent | GC proactivo Samsung activo desde el inicio                              |
| t=0.03s         | RenderThread, hwuiTask0, hwuiTask1     | **GPU rendering activo en t=0.03s** — el inicio más temprano de todos los análisis  |
| t=0.21s         | OkHttp TaskRunner, Okio Watchdog       | Primera llamada HTTP al backend — endpoint `/collectors` en t=0.21s               |
| t=0.41s         | EmojiCompatInit, glide-active          | Emoji y Glide inicializados simultáneamente                                         |
| t=0.61s         | RenderThread, glide-disk-cache         | Pre-renderizado de la UI + Glide accede al caché en disco para avatares             |
| t=0.81s — 0.83s | RenderThread, glide-disk-cache, glide-source, EmojiCompatInit | Glide descarga avatares + EmojiCompat finaliza   |
| t=1.01s         | OkHttp Connecti, Studio:CmdHdler      | Pool de conexiones HTTP activo + canal de comandos del profiler                     |
| t=3.84s — 3.93s | CPU session event                      | Pico y cierre — listado de coleccionistas completamente renderizado                 |
| t=4.06s         | CPU estabilización                     | UI del listado estable — todos los datos y avatares cargados                        |
| t=7.42s — 7.64s | RenderThread x4                        | **Cuatro eventos de RenderThread** — transición animada al detalle del coleccionista |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                               |
|-----------------------|---------|-------------------------------------------------------------------|
| `om.misw.vinilos`     | 11      | Hilo principal — UI y coordinación                                |
| `Jit thread pool`     | 6       | Compilación JIT desde t=0.01s                                     |
| `FinalizerDaemon`     | 3       | GC finalizador — Samsung ejecuta finalización más frecuentemente  |
| `RenderThread`        | 12      | **12 eventos** — el más activo de todos los análisis de HU05      |
| `hwuiTask`            | 2       | GPU rendering activo desde t=0.03s                                |
| `Studio:Socket`       | 25      | **25 eventos** — canal de profiler más activo de todos los análisis |
| `Studio:MemoryAgent`  | 5       | Agente de memoria con monitoreo intensivo                         |
| `OkHttp TaskRunner`   | 2       | Llamada HTTP al endpoint `/collectors`                            |
| `glide-disk-cache`    | 2       | Caché en disco para avatares de coleccionistas                    |
| `glide-source-thread` | 1       | Descarga de avatar desde red — solo uno (caché efectivo)          |

**Dato clave:** `glide-source-thread` solo aparece **1 vez** en t=0.82s,
frente a 2 del Xiaomi. Esto indica que el Samsung tiene la mayoría de los
avatares de coleccionistas en caché desde sesiones anteriores, y solo
necesita descargar uno desde red.

**RenderThread con 12 eventos** es el valor más alto de todos los análisis
de HU05. Esto refleja que el layout de las tarjetas de coleccionistas
(`MaterialCardView` + `RippleDrawable` + avatares) genera mayor actividad
de composición en la GPU del Samsung (Mali).

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                          |
|---------------------|--------------------------------------------------------------------------------|
| t=0.96s — t=0.97s   | **Pico denso** — 5 snapshots en 10ms — deserialización JSON de `/collectors` + renderizado inicial |
| t=3.98s — t=4.06s   | Renderizado completo del RecyclerView de coleccionistas con avatares           |
| t=7.11s — t=7.16s   | Transición animada al detalle del coleccionista — inflado del Fragment         |
| t=10.46s — t=10.52s | Regreso al listado — re-inicialización del Fragment y coroutines               |

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/c6f190fb-1016-4bd9-b722-67b205356408" />


**Duración de la sesión:** 12.97 segundos.

#### Resumen de allocations — fase HU05 (t=0s a t=7s)

| Métrica                   | Valor                                     |
|---------------------------|-------------------------------------------|
| Allocations registradas   | 290                                       |
| Deallocations registradas | 282                                       |
| Objetos netos retenidos   | 8                                         |
| Net retention ratio       | 2.76%                                     |

**290 allocations vs 181 del Xiaomi** — el Samsung genera más allocations
pero libera casi todas (282 vs 166 del Xiaomi). Ratio de **2.76%** frente
al 8.3% del Xiaomi — GC Samsung significativamente más agresivo.

#### Cronología de allocations — HU05

| Segundo | Allocations | Fase                                                                                  |
|---------|--------------|---------------------------------------------------------------------------------------|
| t=2s    | 8            | Inicialización del sistema Samsung — clases ICU, ContentCapture, seguridad de red    |
| t=3s    | 39           | Okio, Gson TypeAdapters — librerías de red y serialización                           |
| t=4s    | 58           | Carga progresiva — bitmaps de avatares, MaterialCardView, RippleDrawable             |
| t=5s    | 67           | **Pico máximo** — RecyclerView llenando viewport + animaciones de tarjetas           |
| t=6s    | 43           | Scroll en el listado — segunda tanda + transiciones                                   |
| t=7s    | 45           | `AudioFxHelper`, `ViewUtilsBase`, `AnimatorSet`, `KeyframeSet` — animación al detalle |
| t=8s    | 16           | HU06 — `CollectorAlbum`, `FragmentAnim`, `ShadowRenderer`, `CheckableGroup`          |
| t=9s    | 11           | HU06 activa — `ChipDrawable`, `DiffUtil`, `ItemAlbumBinding`, `HeaderBehavior`       |
| t=10s   | 3            | Finalización — coroutines, `CollectorAdapter.DiffCallback`                           |

---

### Conclusión HU05

- **Tiempo hasta primer render visible:** ~3.98 segundos desde arranque —
  **el más rápido de todos los análisis de HU05** y **4 segundos más rápido
  que el Xiaomi (7.97s)**. El inicio de OkHttp en t=0.21s y hwuiTask en
  t=0.03s son los factores determinantes.
- **`glide-source-thread` solo 1 vez** — el Samsung tiene la mayoría de
  avatares en caché, demostrando que el caché LRU de Glide es efectivo
  entre sesiones. El Xiaomi necesitó 2 descargas desde red.
- **`CollectorAlbum` allocado en t=7.97s** — el modelo de datos anidado
  del detalle se instancia durante la transición al detalle, preparando
  la carga de HU06 antes de que el Fragment esté visible.
- **RenderThread con 12 eventos** — mayor actividad GPU que en Xiaomi (11),
  refleja el driver Mali del Samsung procesando las animaciones de las
  tarjetas con mayor granularidad de frames.
- **`dalvik.system.VMRuntime`** allocado durante la transición — Samsung
  accede al runtime de la VM para optimizaciones durante la animación,
  comportamiento no observado en Xiaomi.
- **Sin memory leaks.** 8 objetos retenidos — ratio de 2.76%.
- **Sin ANR ni crashes.**

---