## Dispositivo 1 

## HU03 — Consultar el listado de artistas

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/2cfbc54d-0b59-4b21-954d-5a0a11a92524" />


**Duración de la sesión:** 15.16 segundos — cubre el arranque desde la pestaña
de artistas, la carga del listado unificado de músicos y bandas, y la
navegación al detalle de un artista.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento              | Significado                                                                      |
|-----------------|------------------------------|----------------------------------------------------------------------------------|
| t=0.00s         | Main thread, Runtime workers, JIT, RenderThread | Arranque del runtime de Kotlin y la app                  |
| t=0.62s         | Studio:Agent, Studio:MemoryAgent | Conexión del profiler de Android Studio                                      |
| t=1.02s         | Sampling Profil              | Inicio del muestreo de CPU por el profiler                                       |
| t=1.22s         | OkHttp TaskRunner x2, Okio Watchdog | **Dos instancias simultáneas de OkHttp** — llamadas paralelas a `/musicians` y `/bands` |
| t=2.22s         | EmojiCompatInit              | Inicialización diferida de la librería de emojis de AndroidX                     |
| t=2.42s         | glide-active-resources       | Glide inicia gestión de recursos de imagen para fotos de artistas                |
| t=2.82s         | glide-disk-cache             | Glide accede al caché en disco para fotos de artistas                            |
| t=3.03s — 3.22s | glide-source-thread x2       | Glide descarga fotos de músicos y bandas desde red simultáneamente               |
| t=3.04s         | OkHttp Connection Pool       | Pooling de conexiones HTTP para múltiples imágenes                               |
| t=5.22s — 5.32s | CPU session event            | Pico y cierre de actividad CPU — listado de artistas completamente renderizado    |
| t=6.44s         | OkHttp (nueva instancia)     | Segunda ronda de carga de imágenes — artistas fuera del viewport inicial         |
| t=6.45s         | glide-source-thread x2       | Glide descargando más fotos al hacer scroll en el listado                        |
| t=6.64s         | hwuiTask0, hwuiTask1         | Hardware UI rendering — RecyclerView de artistas renderizado en GPU              |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                          |
|-----------------------|---------|--------------------------------------------------------------|
| `om.misw.vinilos`     | 14      | Hilo principal — UI y coordinación                           |
| `Runtime worker`      | 8       | Coroutines de Kotlin — fetch paralelo de músicos y bandas    |
| `Jit thread pool`     | 9       | Compilación JIT activa en los primeros 4 segundos            |
| `RenderThread`        | 3       | Renderizado de UI                                            |
| `OkHttp TaskRunner`   | 5       | **Dos llamadas HTTP simultáneas** al backend                 |
| `Okio Watchdog`       | 2       | Supervisión de timeouts de red                               |
| `glide-active`        | 1       | Gestión de recursos de imagen en memoria                     |
| `glide-disk-cache`    | 2       | Caché de imágenes en disco                                   |
| `glide-source-thread` | 6       | Descarga de fotos de artistas — múltiples instancias activas |
| `hwuiTask`            | 2       | Renderizado GPU del RecyclerView de artistas                 |

**Dato clave:** la aparición de dos instancias simultáneas de `OkHttp TaskRunner`
desde t=1.22s confirma que el `PerformerRepository` ejecuta las llamadas a
`/musicians` y `/bands` en paralelo mediante `coroutineScope + async + awaitAll`,
tal como está implementado en el código. Esto reduce el tiempo de carga del
listado a `≈ max(t_musicians, t_bands)` en lugar de `t_musicians + t_bands`.

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                    |
|---------------------|--------------------------------------------------------------------------|
| t=0.77s — t=0.80s   | Pico inicial — deserialización simultánea de JSON de `/musicians` y `/bands` |
| t=5.44s — t=5.53s   | Renderizado completo del RecyclerView con imágenes de artistas cargadas  |
| t=8.83s — t=8.93s   | Navegación al detalle de artista — inflado del Fragment de detalle       |

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/4f576ed0-82c3-4df0-bac8-1c674a9090a9" />

**Duración de la sesión:** 17.44 segundos.

#### Resumen de allocations — fase HU03 (t=0s a t=11s)

| Métrica                   | Valor  |
|---------------------------|--------|
| Allocations registradas   | 208    |
| Deallocations registradas | 193    |
| Objetos netos retenidos   | 15     |
| Net retention ratio       | 7.2%   |

Un ratio de retención del 7.2% es saludable. Los 15 objetos retenidos
corresponden a singletons, bindings y observers activos mientras el
Fragment de listado está visible.

#### Cronología de allocations — HU03

| Segundo | Allocations | Fase                                                                              |
|---------|-------------|-----------------------------------------------------------------------------------|
| t=1s    | 6           | Inicialización del sistema de profiling                                           |
| t=2s    | 31          | Gson desserializando respuestas JSON de músicos y bandas                          |
| t=3s    | 37          | **Pico máximo** — unificación de listas + inicialización de Glide para imágenes  |
| t=4s    | 21          | `DiffUtil.DiffResult`, `EngineJobListener`, Glide configurando decoders de bitmap |
| t=5s    | 24          | Glide procesando y optimizando fotos de artistas                                  |
| t=6s    | 11          | Glide cargando segunda tanda de imágenes al hacer scroll, `GlideException`        |
| t=7s    | 20          | Animaciones de transición al detalle — `FragmentAnim`, `ProfileInstaller`         |
| t=8s    | 15          | TLS handshake — `OpenSSLECPublicKey`, `NativeCrypto`, `Http1xStream`              |

---

### Conclusión HU03

- **Tiempo hasta primer render visible:** ~6.6 segundos desde arranque, incluyendo
  las dos llamadas paralelas al backend, la unificación de listas y la carga
  de imágenes con Glide.
- **Fetch paralelo confirmado:** dos instancias de `OkHttp TaskRunner` activas
  simultáneamente desde t=1.22s demuestran que el patrón `coroutineScope + async + awaitAll`
  funciona correctamente para combinar músicos y bandas sin bloquear el hilo principal.
- **Glide activo en múltiples rondas:** la primera tanda de imágenes se carga
  entre t=2.42s y t=6s; una segunda ronda se activa en t=6.44s al hacer scroll,
  lo que indica lazy loading correcto del RecyclerView.
- **Sin memory leaks.** 15 objetos retenidos — ciclo de vida normal del Fragment.
- **Sin ANR ni crashes.** Main thread libre en todo momento.

---

## Dispositivo 2

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/7b073f50-261e-407d-b92e-62be4b737b6e" />


**Duración de la sesión:** 11.73 segundos — cubre el arranque desde la
pestaña de artistas, la carga del listado unificado de músicos y bandas,
y la navegación al detalle de un artista.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                        | Significado                                                                         |
|-----------------|----------------------------------------|-------------------------------------------------------------------------------------|
| t=0.01s         | Main thread, Signal Catcher            | Arranque del proceso — Samsung inicializa el runtime más rápido que el Xiaomi       |
| t=0.03s         | JIT, HeapTaskDaemon, RenderThread      | JIT y GC activos desde el inicio — optimización agresiva del runtime Samsung        |
| t=0.04s         | hwuiTask0, hwuiTask1                   | **Hardware UI rendering activo desde t=0.04s** — el más temprano de todos los análisis realizados |
| t=0.04s         | Studio:Agent, Studio:Socket            | Profiler conectado sin delay desde el arranque                                      |
| t=0.21s         | OkHttp TaskRunner x2, Okio Watchdog   | **Llamadas HTTP paralelas a `/musicians` y `/bands` en t=0.21s** — el inicio de red más rápido registrado |
| t=0.41s         | EmojiCompatInit, glide-active          | Inicialización de emoji y Glide casi simultáneas — Samsung pre-carga recursos       |
| t=0.81s         | glide-disk-cache                       | Glide accede al caché en disco para fotos de artistas                               |
| t=1.01s         | glide-source-thread x4, OkHttp Connecti | **Cuatro instancias simultáneas de glide-source** — descarga masiva de fotos       |
| t=1.21s         | Thread- x6, EmojiCompatInit           | Threads auxiliares del sistema Samsung activos durante la carga                     |
| t=2.76s — 2.80s | CPU session event (3 entradas)         | Pico sostenido y cierre — listado de artistas completamente renderizado             |
| t=3.10s         | OkHttp (nueva instancia)               | Segunda ronda de carga HTTP — artistas fuera del viewport al hacer scroll           |
| t=3.49s — 3.91s | glide-source-thread x4                 | Segunda tanda de descarga de fotos — 4 instancias simultáneas de Glide             |
| t=6.73s         | glide-source-thread                    | Tercera ronda de Glide — fotos de artistas cargadas al seguir haciendo scroll       |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                                    |
|-----------------------|---------|------------------------------------------------------------------------|
| `om.misw.vinilos`     | 12      | Hilo principal — UI y coordinación                                     |
| `Jit thread pool`     | 10      | Compilación JIT — más activa que en Xiaomi (9 eventos) y desde t=0.03s |
| `HeapTaskDaemon`      | 3       | GC proactivo de Samsung                                                |
| `RenderThread`        | 1       | Renderizado de UI — hwuiTask toma el relevo casi inmediatamente        |
| `hwuiTask`            | 2       | **Activo desde t=0.04s** — el inicio más temprano de GPU rendering registrado |
| `Studio:Socket`       | 19      | Canal de comunicación con el profiler                                  |
| `OkHttp TaskRunner`   | 3       | Dos llamadas paralelas + una adicional para scroll                     |
| `Okio Watchdog`       | 2       | Supervisión de timeouts de red                                         |
| `glide-active`        | 1       | Gestión de recursos de imagen en memoria                               |
| `glide-disk-cache`    | 2       | Caché en disco — dos rondas de acceso                                  |
| `glide-source-thread` | 8       | **8 instancias** — el mayor número de threads Glide de todos los análisis |
| `Thread-`             | 6       | Threads auxiliares del firmware Samsung                                |

**Dato más destacado de todo el análisis:** el Samsung inicia las llamadas HTTP
paralelas a `/musicians` y `/bands` en **t=0.21s**, frente a t=1.22s del Xiaomi.
Esto representa **1.01 segundos de ventaja** en el inicio de la carga de datos,
directamente atribuible al mayor rendimiento del procesador Samsung Exynos.

**Segundo dato destacado:** 8 instancias de `glide-source-thread` en tres rondas
(t=1.01s, t=3.49s, t=6.73s) frente a 6 del Xiaomi — el Samsung descarga
más fotos en paralelo y en más rondas, aprovechando mejor el ancho de banda
disponible.

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                           |
|---------------------|---------------------------------------------------------------------------------|
| t=1.17s — t=1.18s   | **Pico inicial denso** — 5 snapshots en 10ms — deserialización simultánea de JSON de `/musicians` y `/bands` |
| t=2.84s — t=2.91s   | Renderizado completo del RecyclerView de artistas con todas las fotos cargadas  |
| t=6.22s — t=6.26s   | Navegación al detalle de artista — inflado del Fragment de detalle              |
| t=8.93s — t=8.97s   | Regreso al listado — re-inicialización del Fragment y coroutines                |

**5 snapshots de CPU en apenas 10ms en t=1.17s** — la ráfaga de CPU más intensa
de todos los análisis. Esto confirma que el Exynos ejecuta la deserialización
paralela de dos JSONes de forma más agresiva que el Snapdragon del Xiaomi.

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/2ce46f7c-2fd9-4a8d-a90b-1da6adf9bbc5" />


**Duración de la sesión:** 13.72 segundos.

#### Resumen de allocations — fase HU03

| Métrica                   | Valor                                       |
|---------------------------|---------------------------------------------|
| Allocations registradas   | 301                                         |
| Deallocations registradas | 291                                         |
| Objetos netos retenidos   | 10                                          |
| Net retention ratio       | 3.32%                                       |

**301 allocations vs 208 del Xiaomi** en HU03 — el Samsung genera más
allocations pero libera casi todas (291 vs 193 del Xiaomi). El ratio de
3.32% confirma el GC más agresivo de Samsung frente al 7.2% del Xiaomi.

#### Cronología de allocations — HU03

| Segundo | Allocations | Fase                                                                                  |
|---------|--------------|---------------------------------------------------------------------------------------|
| t=2s    | 12           | Inicialización del sistema Samsung — clases de ICU, ContentCapture, seguridad de red  |
| t=3s    | 44           | Okio, Gson TypeAdapters — librerías de red y serialización inicializadas              |
| t=4s    | 54           | Carga progresiva del listado — bitmaps de fotos de artistas en proceso               |
| t=5s    | 59           | **Pico** — RecyclerView llenando el viewport con tarjetas de artistas                |
| t=6s    | 48           | Scroll en el listado — segunda tanda de fotos + animaciones de transición             |
| t=7s    | 42           | `ViewFlinger`, `AnimatorSet`, `KeyframeSet` — animaciones de scroll y transición      |
| t=8s    | 12           | Navegación al detalle — `FragmentAnim`, `ShapeableImageView`, `ProfileInstaller`      |
| t=9s    | 19           | HU04 activa — TLS handshake, `NestedScrollView`, Retrofit, Glide                     |
| t=10s   | 9            | Carga completa del detalle — `HeaderBehavior`, `NavController`, coroutines            |
| t=11s   | 2            | Actividad residual post-render                                                        |

---

### Conclusión HU03

- **Tiempo hasta primer render visible:** ~2.84 segundos desde arranque —
  **el más rápido de todos los dispositivos analizados** y **3.76 segundos
  más rápido que el Xiaomi (6.6s)**. El inicio de OkHttp en t=0.21s y
  hwuiTask en t=0.04s son los factores determinantes.
- **Fetch paralelo confirmado con mayor rendimiento:** dos instancias de
  OkHttp desde t=0.21s ejecutan `/musicians` y `/bands` en paralelo.
  El Samsung completa esta operación 1 segundo antes que el Xiaomi.
- **8 instancias de `glide-source-thread`** en tres rondas — mayor
  paralelismo en la descarga de fotos de artistas que cualquier otro
  dispositivo analizado.
- **`com.samsung.android.media.AudioFxHelper`** — clase exclusiva del
  firmware Samsung allocada al navegar al detalle, sin equivalente en Xiaomi.
  No representa un problema de rendimiento pero confirma que el firmware
  Samsung agrega capas adicionales al ciclo de vida de la navegación.
- **Sin memory leaks.** 10 objetos retenidos — ratio de 3.32%.
- **Sin ANR ni crashes.**

---
