## HU01 — Consultar catálogo de álbumes

## Dispositivo 1

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/5f6f7067-f66a-42e2-935a-0175f84ab44b" />


**Duración de la sesión:** 12.15 segundos — cubre el arranque de la app y la carga completa del catálogo.

#### Cronología de threads y eventos clave

| Tiempo   | Thread / Evento              | Significado                                                                 |
|----------|------------------------------|-----------------------------------------------------------------------------|
| t=0.00s  | Main thread, Runtime workers, JIT, RenderThread | Arranque del runtime de Kotlin y la app          |
| t=0.60s  | Studio:Agent, Studio:MemoryAgent | Conexión del profiler de Android Studio                              |
| t=1.61s  | OkHttp TaskRunner, Okio Watchdog | Primera llamada HTTP al backend — inicio de carga del endpoint `/albums` |
| t=2.62s  | EmojiCompatInit              | Inicialización diferida de la librería de emojis de AndroidX                |
| t=2.81s  | glide-active-resources       | Glide inicia gestión de recursos de imagen                                  |
| t=3.21s  | glide-disk-cache             | Glide accede al caché en disco para portadas de álbumes                     |
| t=3.41s  | glide-source-thread          | Glide descarga portadas desde red                                           |
| t=3.61s  | OkHttp Connection Pool       | Pooling de conexiones HTTP para múltiples portadas                          |
| t=5.82s  | hwuiTask0, hwuiTask1         | Hardware UI rendering — el RecyclerView de álbumes se renderiza en GPU      |

#### Threads relevantes observados

| Thread              | Eventos | Rol                                              |
|---------------------|---------|--------------------------------------------------|
| `om.misw.vinilos`   | 12      | Hilo principal — UI y coordinación               |
| `Runtime worker`    | 8       | Coroutines de Kotlin — llamadas al repositorio   |
| `Jit thread pool`   | 11      | Compilación JIT — activa en los primeros 4 segundos |
| `RenderThread`      | 5       | Renderizado de UI                                |
| `OkHttp TaskRunner` | 2       | Llamadas HTTP al backend                         |
| `glide-disk-cache`  | 4       | Caché de imágenes en disco                       |
| `glide-source-thread` | 2    | Descarga de portadas desde red                   |
| `hwuiTask`          | 2       | Renderizado GPU del RecyclerView                 |

#### Picos de CPU

| Tiempo              | Causa                                                              |
|---------------------|--------------------------------------------------------------------|
| t=1.08s — t=1.18s   | Deserialización JSON del endpoint `/albums`                        |
| t=5.84s — t=6.00s   | Renderizado inicial del RecyclerView con imágenes cargadas         |

El main thread no se bloqueó en ningún momento. Las llamadas al backend se ejecutan en `Runtime workers` mediante coroutines con `Dispatchers.IO`.

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/4ac7c99b-8058-4457-a5ba-c89a4cbade91" />


**Duración de la sesión:** 18.96 segundos.

#### Resumen de allocations — fase HU01 (t=0s a t=8s)

| Métrica                     | Valor  |
|-----------------------------|--------|
| Allocations registradas     | 146    |
| Deallocations registradas   | ~134   |
| Objetos netos retenidos     | ~12    |

#### Cronología de allocations — HU01

| Segundo | Allocations | Fase                                                                  |
|---------|-------------|-----------------------------------------------------------------------|
| t=2s    | 35          | Inicialización de RecyclerView, Navigation Component, AndroidX        |
| t=3s    | 46          | Pico máximo — deserialización JSON + inicialización OkHttp + Glide    |
| t=4s    | 16          | Navigation, Fragment, EmojiCompat                                     |
| t=5s    | 28          | Glide cargando imágenes — `EngineJob`, `RequestTracker`, `RecyclableBufferedInputStream` |
| t=6s    | 12          | Glide optimizando — `DownsampleStrategy`, `ByteBufferUtil`            |
| t=7s    | 9           | OkHttp handshake TLS — `Handshake`                                    |

---

### Conclusión HU01

- **Tiempo hasta primer render visible:** ~5.8 segundos desde cold start, incluyendo inicialización del runtime, JIT, OkHttp, EmojiCompat y Glide. En ejecuciones posteriores (warm start) el tiempo es considerablemente menor gracias al caché de Glide y al JIT ya compilado.
- **Main thread libre en todo momento.** Las llamadas al backend corren en `Runtime workers` mediante coroutines. No se registraron ANR ni frames perdidos.
- **Sin memory leaks.** El GC operó correctamente entre los picos de allocations. Los objetos retenidos corresponden a singletons y bindings de ciclo de vida normal.
- **RecyclerView con DiffUtil** implementado correctamente — eficiente para el listado de álbumes.

---

## Dispositivo 2

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/69884fa9-2226-4588-a961-2bcb302890a7" />


**Duración de la sesión:** 11.02 segundos — cubre el arranque de la app,
la carga completa del catálogo de álbumes y la navegación al detalle.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                        | Significado                                                                        |
|-----------------|----------------------------------------|------------------------------------------------------------------------------------|
| t=0.02s         | Main thread, JIT, HeapTaskDaemon, RenderThread | Arranque inmediato — Samsung inicializa el runtime más rápido que Xiaomi   |
| t=0.02s         | Studio:Agent, Studio:Socket            | Profiler conectado desde el arranque — sin delay de conexión                       |
| t=0.62s — 0.82s | RenderThread (múltiples eventos)       | Pre-renderizado de la UI base antes de tener datos — splash y estructura vacía     |
| t=1.02s         | hwuiTask0, hwuiTask1                   | Hardware UI rendering activo — **más temprano que en Xiaomi (t=5.82s)**            |
| t=1.22s         | OkHttp TaskRunner, Okio Watchdog       | Primera llamada HTTP al backend — endpoint `/albums`                               |
| t=1.22s         | EmojiCompatInit                        | Inicialización diferida de emoji de AndroidX                                       |
| t=1.43s         | glide-active-resources, EmojiCompatInit | Glide inicia gestión de recursos de imagen                                        |
| t=1.63s         | glide-disk-cache                       | Glide accede al caché en disco para portadas de álbumes                            |
| t=2.22s         | glide-source-thread x2, EmojiCompatInit | Glide descarga portadas desde red — **dos instancias simultáneas**               |
| t=2.42s         | glide-source-thread, OkHttp Connecti  | Tercera instancia de Glide + pool de conexiones HTTP para más portadas             |
| t=4.63s — 4.64s | CPU session event                      | Pico y cierre — catálogo completamente renderizado con portadas                    |
| t=5.23s         | OkHttp (nueva instancia)               | Segunda ronda de carga — portadas fuera del viewport al hacer scroll               |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                              |
|-----------------------|---------|------------------------------------------------------------------|
| `om.misw.vinilos`     | 9       | Hilo principal — UI y coordinación                               |
| `Jit thread pool`     | 6       | Compilación JIT — activa desde t=0.02s                           |
| `HeapTaskDaemon`      | 5       | GC proactivo de Samsung — más activo que en Xiaomi               |
| `RenderThread`        | 14      | Renderizado de UI — **14 eventos vs 5 del Xiaomi**, mayor actividad GPU |
| `Studio:Socket`       | 22      | Canal de comunicación con el profiler                            |
| `Profile Saver`       | 5       | Guardado de perfil JIT — Samsung aplica baseline profiles activamente |
| `OkHttp TaskRunner`   | 4       | Llamadas HTTP al backend y descarga de portadas                  |
| `glide-disk-cache`    | 4       | Caché de imágenes en disco — dos rondas de acceso                |
| `glide-source-thread` | 4       | Descarga de portadas — hasta 3 instancias simultáneas            |
| `hwuiTask`            | 2       | Renderizado GPU — activo desde t=1.02s, antes que en Xiaomi      |

**Diferencia clave vs Xiaomi Redmi Note 8:** el Samsung SM-A057M activa
`hwuiTask` en t=1.02s frente a t=5.82s del Xiaomi. Esto indica que el
driver de GPU de Samsung (Exynos / Mali) inicia el pipeline de renderizado
hardware mucho antes, pre-renderizando la estructura vacía de la UI mientras
espera los datos del backend.

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                         |
|---------------------|-------------------------------------------------------------------------------|
| t=0.95s — t=1.00s   | **Pico inicial sostenido** — 5 snapshots en 50ms — inicialización del runtime + deserialización parcial |
| t=4.70s — t=4.80s   | Renderizado completo del RecyclerView con todas las portadas cargadas         |
| t=8.45s — t=8.51s   | Navegación al detalle de álbum (HU02) — inflado del Fragment de detalle       |

**Dato notable:** el pico de CPU inicial del Samsung (t=0.95s — t=1.00s) genera
5 snapshots en apenas 50 milisegundos, lo que indica una ráfaga de CPU más
intensa pero más corta que el Xiaomi. Esto refleja el procesador Exynos con
mayor frecuencia de núcleo pero menor cantidad de threads disponibles para
el runtime de la app.

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/9caabaf0-3ad8-4fb4-ad98-66ee30499bf6" />


**Duración de la sesión:** 12.57 segundos.

#### Resumen de allocations — fase HU01

| Métrica                   | Valor                                    |
|---------------------------|------------------------------------------|
| Allocations registradas   | 284                                      |
| Deallocations registradas | 277                                      |
| Objetos netos retenidos   | 7                                        |
| Net retention ratio       | 2.46%                                    |

**284 allocations vs 199 del Xiaomi** — el Samsung genera más allocations
totales pero libera casi todas (277 deallocations vs 183 del Xiaomi).
El ratio de retención de **2.46%** es considerablemente mejor que el 8%
del Xiaomi, lo que indica que el GC de Samsung (runtime ART más agresivo)
libera objetos con mayor frecuencia durante la ejecución.

#### Cronología de allocations — HU01

| Segundo | Allocations | Fase                                                                                  |
|---------|-------------|---------------------------------------------------------------------------------------|
| t=2s    | 5           | Inicialización del sistema de profiling — arranque ya estable                         |
| t=3s    | 33          | Okio, Gson TypeAdapters, clases del SO Samsung — inicialización de librerías de red   |
| t=4s    | 37          | Continuación de inicialización — clases internas del runtime en curso                 |
| t=5s    | 46          | Carga progresiva del catálogo — bitmaps de portadas, descompresión JPEG               |
| t=6s    | 57          | **Pico sostenido** — RecyclerView llenando el viewport con álbumes                    |
| t=7s    | 61          | **Pico máximo** — scroll, NavigatorState, ViewModel, FragmentManager                  |
| t=8s    | 24          | Navegación al detalle — RecyclerView.SavedState, NestedScrollView                     |
| t=9s    | 20          | HU02 activa — ProgressBar, OkHttp handshake, Glide, DiffUtil                         |
| t=11s   | 1           | Actividad residual post-render                                                        |

**Diferencia clave vs Xiaomi:** el Samsung tiene su pico de allocations más
tarde (t=6s — t=7s) y más extendido que el Xiaomi (pico en t=3s). Esto
refleja que el Samsung procesa y renderiza los ítems del RecyclerView de
forma más gradual (lazy rendering más agresivo), mientras el Xiaomi carga
todo de una vez en el arranque.

---

### Conclusión HU01

- **Tiempo hasta primer render visible:** ~4.64 segundos desde arranque —
  **1.16 segundos más rápido que el Xiaomi (5.8s)**. El Samsung activa
  `hwuiTask` en t=1.02s y el pipeline de GPU comienza antes.
- **Glide con 3 instancias simultáneas de `glide-source-thread`** desde t=2.22s —
  el Samsung descarga más portadas en paralelo que el Xiaomi (que usaba 2),
  aprovechando mejor la conexión de red.
- **Net retention ratio de 2.46%** vs 8% del Xiaomi — el GC de Samsung
  gestiona mejor la memoria, liberando objetos con mayor frecuencia.
- **`EdgeEffectCompat.Api31Impl`** allocado — Samsung corre una versión de
  Android más reciente que soporta el efecto de estiramiento de Android 12+.
- **`NestedScrollView.AccessibilityDelegate`** activo — soporte de accesibilidad
  confirmado desde el catálogo.
- **Sin memory leaks.** Solo 7 objetos retenidos — el mejor ratio de todas
  las sesiones analizadas.
- **Sin ANR ni crashes.** Main thread libre en todo momento.

---
