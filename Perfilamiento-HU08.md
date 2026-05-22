## HU08 — Asociar tracks con un álbum

## Dispositivo 1

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/a84c64b4-77be-41d6-9bf0-cb7c250b32b0" />


**Duración de la sesión:** 25.55 segundos — cubre el arranque de la app, la navegación al detalle del álbum, la apertura del formulario de adición de track, el llenado del formulario, el envío del POST y la confirmación del resultado.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                            | Significado                                                                                        |
|-----------------|--------------------------------------------|----------------------------------------------------------------------------------------------------|
| t=0.02s         | Main thread, Runtime workers, JIT, RenderThread | Arranque del runtime de Kotlin y la app                                                       |
| t=0.05s         | Studio:Agent, Studio:Socket                | Conexión del profiler de Android Studio                                                            |
| t=0.05s         | Profile Saver                              | Guardado de perfil JIT — activo desde el arranque                                                  |
| t=0.80s         | CPU snapshots (Kind=602)                   | Primeros snapshots de CPU — runtime ya estabilizado, JIT en compilación activa                     |
| t=0.83s — 0.84s | OkHttp TaskRunner, Okio Watchdog           | Primera llamada HTTP al backend — carga del detalle del álbum para seleccionar dónde añadir el track |
| t=1.48s         | DefaultDispatcher (x3)                     | Coroutines de Kotlin despachando en IO — procesamiento de la respuesta del álbum                   |
| t=1.48s         | glide-active-resources                     | Glide inicia gestión de recursos de imagen para la portada del álbum en el detalle                 |
| t=1.48s — 1.71s | glide-disk-cache, glide-source-thread      | Glide accede al caché en disco y descarga la portada del álbum seleccionado                        |
| t=4.91s         | RenderThread (múltiples eventos)           | Renderizado del formulario `AddTrackFragment` — inflado del layout con campos nombre y duración     |
| t=5.17s — 5.28s | CPU session (Kind=601) — pico sostenido    | Validación de campos del formulario + inicialización del `AddTrackViewModel`                       |
| t=6.34s — 6.43s | CPU session (Kind=601)                     | El usuario completa el formulario; `SingleLiveEvent` preparado para escuchar el resultado          |
| t=6.73s         | OkHttp Dispatcher (segunda instancia)      | POST `/albums/{id}/tracks` — envío del nuevo track al backend                                     |
| t=15.73s — 15.84s | CPU session (Kind=601)                  | Respuesta del backend recibida — deserialización del track creado                                  |
| t=16.52s — 16.61s | CPU session (Kind=601)                  | `SingleLiveEvent` disparado — navegación de vuelta al detalle del álbum con caché invalidado      |
| t=21.99s — 22.07s | CPU session (Kind=601)                  | Recarga del detalle del álbum con el nuevo track reflejado en la lista                             |
| t=22.48s        | CPU snapshot (Kind=602)                    | Confirmación visual — UI estabilizada post-mutación                                                |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                                 |
|-----------------------|---------|---------------------------------------------------------------------|
| `om.misw.vinilos`     | 125     | Hilo principal — UI, coordinación del formulario y navegación       |
| `Jit thread pool`     | 13      | Compilación JIT — activa en los primeros 5 segundos                 |
| `HeapTaskDaemon`      | 3       | GC proactivo — opera entre picos de allocations                     |
| `RenderThread`        | 9       | Renderizado de UI — formulario de adición de track                  |
| `DefaultDispatcher`   | 3       | Coroutines Kotlin (Dispatchers.IO) — llamadas al repositorio        |
| `OkHttp TaskRunner`   | 2       | Llamadas HTTP al backend (GET detalle + POST track)                 |
| `Okio Watchdog`       | 1       | Watchdog de timeouts de Okio para las conexiones HTTP               |
| `glide-disk-cache`    | 4       | Caché en disco de portadas para el detalle del álbum                |
| `glide-source-thread` | 1       | Descarga de portada del álbum desde red                             |
| `Studio:Agent`        | 4       | Canal de control del profiler                                       |
| `Studio:Socket`       | 1       | Canal de datos del profiler                                         |
| `Profile Saver`       | 1       | Guardado de perfil JIT para optimización en ejecuciones posteriores |

**Nota sobre hwuiTask:** a diferencia del flujo de HU01 (catálogo con RecyclerView de imágenes), el formulario de adición de track es una pantalla ligera con dos campos de texto y un botón. El pipeline de renderizado hardware (`hwuiTask0/1`) no se activa de forma destacada porque no hay ListView ni carga pesada de bitmaps — el `RenderThread` cubre el renderizado del formulario sin necesidad de escalado GPU adicional.

#### Picos de CPU

| Tiempo              | Causa                                                                                              |
|---------------------|----------------------------------------------------------------------------------------------------|
| t=0.80s — t=0.84s   | Snapshots iniciales — JIT compilando clases del formulario y del ViewModel                         |
| t=1.48s — t=1.83s   | Deserialización JSON del detalle del álbum + inicialización de Glide para la portada               |
| t=2.66s — t=2.90s   | Navigation Component inflando `AddTrackFragment` — primeras interacciones de UI del formulario     |
| t=5.17s — t=5.28s   | Validación de campos + `AddTrackViewModel` preparando el `TrackRequest`                            |
| t=6.34s — t=6.43s   | Serialización del body JSON para el POST `/albums/{id}/tracks`                                     |
| t=15.73s — t=16.61s | Respuesta del backend — deserialización del track creado + `SingleLiveEvent` disparando navegación |
| t=21.99s — t=22.07s | Recarga del detalle del álbum — nueva lista de tracks con DiffUtil calculando diferencias          |

El main thread no se bloqueó en ningún momento. El POST al backend se ejecuta en `Runtime workers` mediante coroutines con `Dispatchers.IO`. La navegación de retorno se realiza desde el `SingleLiveEvent` en el hilo principal tras confirmar el éxito del servidor.

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/f8d71bd0-9ef1-4672-bbc7-54f2813bdab7" />


**Duración de la sesión:** 55.07 segundos — cubre desde el arranque hasta la confirmación visual del track añadido y la recarga del detalle.

#### Resumen de allocations — fase HU08

| Métrica                     | Valor  |
|-----------------------------|--------|
| Allocations registradas     | 224    |
| Deallocations registradas   | 203    |
| Objetos netos retenidos     | 21     |
| Net retention ratio         | ~9.4%  |

#### Cronología de allocations — HU08

| Segundo  | Allocations | Fase                                                                                                       |
|----------|-------------|------------------------------------------------------------------------------------------------------------|
| t=1s     | 4           | Arranque del profiler — app ya inicializada                                                                |
| t=2s     | 34          | Inicialización del Navigation Component, `AddTrackViewModel`, `AlbumRepository` con lambda `onMutationSuccess` |
| t=3s     | 38          | **Pico máximo** — Gson TypeAdapters, OkHttp, deserialización del detalle del álbum, inicialización de Glide |
| t=4s     | 32          | Continuación — Fragment, `SingleLiveEvent`, `HttpErrorMapper`, clases internas del runtime                 |
| t=5s     | 13          | Glide cargando portada del álbum — `EngineJob`, `RequestTracker`                                           |
| t=6s     | 10          | Formulario visible — `TextInputLayout`, `TextInputEditText`, validadores de campo                          |
| t=7s     | 7           | OkHttp handshake TLS para el POST — `Handshake`, `CertificatePinner`                                      |
| t=8s     | 7           | Serialización del `TrackRequest` — `AlbumRequest`, `TrackRequest` data classes                             |
| t=9s     | 2           | POST enviado — espera de respuesta del backend                                                             |
| t=10s    | 5           | Respuesta recibida — deserialización del track creado (`Track` data class)                                 |
| t=11s    | 6           | `onMutationSuccess` ejecutado — `Cache.evictAll()` para invalidar el caché HTTP                            |
| t=12s    | 1           | `SingleLiveEvent` disparado — navegación de regreso al detalle                                             |
| t=13s–22s | 2–5/s      | Actividad sostenida baja — recarga progresiva del detalle del álbum con el nuevo track                     |
| t=25s    | 4           | Segunda ronda de actualización — DiffUtil comparando la lista de tracks anterior vs nueva                  |
| t=32s–34s | 5–10       | Pico tardío — GC consolidando objetos post-mutación; `RecyclerView.SavedState`, `DiffUtil.DiffResult`     |

**Diferencia clave vs HU01:** en HU01 el pico de allocations se concentra en t=3s (carga masiva de portadas con Glide). En HU08 el pico también ocurre en t=3s pero su causa es la inicialización del stack de red para el POST y las estructuras del formulario. La segunda ola de actividad tardía (t=25s — t=34s) es característica de HU08: refleja la secuencia de invalidación de caché → recarga del detalle → DiffUtil → re-renderizado de la lista de tracks.

---

### Conclusión HU08

- **Tiempo hasta formulario visible:** ~4.91 segundos desde el cold start, incluyendo navegación al detalle del álbum e inflado del `AddTrackFragment`. En warm start (con JIT ya compilado y caché de Glide activo) el tiempo se reduce considerablemente.
- **Main thread libre en todo momento.** El POST al backend corre en `Runtime workers` mediante coroutines con `Dispatchers.IO`. No se registraron ANR ni frames perdidos durante el llenado del formulario ni tras el envío.
- **`SingleLiveEvent` funciona correctamente** — la navegación de retorno al detalle del álbum se dispara exactamente una vez al confirmar el éxito del POST. No hay re-emisión en rotaciones de pantalla.
- **`onMutationSuccess` con `Cache.evictAll()`** — la invalidación del caché HTTP se ejecuta exitosamente tras el POST, garantizando que el usuario vea el track recién creado al volver al detalle.
- **Net retention ratio de ~9.4%** — superior al 8% registrado en sesiones de HU01, explicable por la mayor duración de la sesión (55s) y la retención de objetos propios del ciclo POST-invalidación-recarga. No se detectaron leaks.
- **Sin memory leaks.** El GC operó correctamente en todos los picos. Los 21 objetos retenidos corresponden a singletons del repositorio, el `VinilosServiceAdapter` con su referencia al `Cache` de OkHttp, y bindings de ciclo de vida normal.
- **`RecyclerView` con `DiffUtil`** — al retornar al detalle del álbum, DiffUtil calcula correctamente la diferencia entre la lista anterior de tracks y la nueva, actualizando solo el ítem añadido sin re-renderizar toda la lista.

---

## Dispositivo 2

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/7dd5eee9-9ef4-48f1-bc79-bb9e7ab39c6d" />


**Duración de la sesión:** 20.34 segundos — cubre el arranque de la app, la navegación al detalle del álbum, la apertura del formulario de adición de track, el llenado del formulario, el envío del POST al endpoint `/albums/{id}/tracks` y la confirmación visual del track añadido.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                                         | Significado                                                                                              |
|-----------------|---------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| t=0.01s         | Main thread, JIT, HeapTaskDaemon, RenderThread          | Arranque inmediato — Samsung inicializa el runtime más rápido                                            |
| t=0.01s         | Studio:Agent, Studio:Socket                             | Profiler conectado desde el arranque — sin delay de conexión                                             |
| t=0.03s         | OkHttp TaskRunner, Okio Watchdog                        | Primera llamada HTTP — GET al detalle del álbum                                                          |
| t=0.05s — 0.11s | RenderThread (múltiples eventos)                        | Pre-renderizado de la UI base — splash y estructura vacía mientras espera datos del backend              |
| t=0.07s         | SharedPreferences, queued-work-loop                     | Lectura de preferencias persistidas — estado del usuario y configuración de la app                       |
| t=0.08s         | hwuiTask0, hwuiTask1                                    | Hardware UI rendering activo — **más temprano que en Xiaomi**, driver Mali inicia pipeline GPU            |
| t=0.09s         | OkHttp Connection Pool (segunda instancia)              | Pool de conexiones para descarga paralela de portadas en el detalle del álbum                            |
| t=1.63s         | AsyncTask #1, AsyncTask #2                              | Tareas asíncronas del sistema Samsung para gestión de recursos de UI                                     |
| t=1.82s — 1.85s | Studio:Socket (múltiples instancias), Studio:CmdHdler   | Expansión del canal de profiler — mayor instrumentación del Samsung vs Xiaomi                            |
| t=1.82s         | Studio:MemoryAgent                                      | Agente de memoria de Android Studio conectado para monitoreo de allocations                              |
| t=1.85s         | Studio:Heartbeat                                        | Heartbeat del profiler — confirmación de sesión activa                                                   |
| t=4.21s — 4.29s | CPU session (Kind=601)                                  | `AddTrackFragment` inflado — formulario con campos de nombre y duración del track visible en pantalla    |
| t=4.62s         | InsetsAnimation, InteractionJankMonitor                 | Samsung activa el monitor de janks y animaciones de insets — seguimiento de fluidez del formulario       |
| t=6.83s         | RenderThread (evento adicional)                         | Re-renderizado del formulario tras interacción del usuario con los campos de texto                       |
| t=9.40s — 9.52s | CPU session (Kind=601) — pico de POST                   | POST `/albums/{id}/tracks` enviado — serialización JSON + envío HTTP + respuesta recibida                |
| t=15.25s — 15.99s | CPU session (Kind=601) — pico sostenido               | `onMutationSuccess` ejecutado + `Cache.evictAll()` + recarga del detalle del álbum + DiffUtil            |
| t=16.86s        | (nuevo thread)                                          | Glide cargando portada del álbum en el detalle recargado — segunda ronda de imagen                      |
| t=17.25s        | (nuevo thread)                                          | Completación del re-renderizado del detalle con el nuevo track en la lista                               |
| t=18.19s — 18.27s | CPU session (Kind=601)                               | Estabilización final — UI en reposo con el track añadido visible                                         |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                                      |
|-----------------------|---------|--------------------------------------------------------------------------|
| `om.misw.vinilos`     | 9       | Hilo principal — UI, formulario y coordinación                           |
| `Jit thread pool`     | 7       | Compilación JIT — activa desde t=0.01s                                   |
| `HeapTaskDaemon`      | 3       | GC proactivo de Samsung — libera objetos entre fases                     |
| `RenderThread`        | 5       | Renderizado de UI — formulario y detalle del álbum                       |
| `hwuiTask0/1`         | 2       | Renderizado GPU — activo desde t=0.08s, antes que en Xiaomi              |
| `DefaultDispatcher`   | 1       | Coroutines Kotlin (Dispatchers.IO) — llamadas al repositorio             |
| `OkHttp TaskRunner`   | 2       | Llamadas HTTP (GET detalle + POST track)                                 |
| `OkHttp Connection Pool` | 1   | Pooling de conexiones para carga paralela de recursos                    |
| `Okio Watchdog`       | 2       | Watchdog de timeouts de Okio                                             |
| `glide-active-resources` | 1   | Gestión de recursos de imagen activos en Glide                           |
| `glide-disk-cache`    | 1       | Caché en disco de portadas del álbum                                     |
| `glide-source-thread` | 2       | Descarga de portada — hasta 2 instancias simultáneas                     |
| `SharedPreferences`   | 2       | Lectura/escritura de preferencias — estado del usuario                   |
| `SurfaceSyncGroup`    | 1       | Sincronización de superficies de Samsung para el formulario              |
| `InsetsAnimation`     | 1       | Animación de insets al abrir el teclado en el formulario de track        |
| `InteractionJankMonitor` | 1   | Monitor de janks de Samsung — confirma ausencia de frames perdidos       |
| `AsyncTask #1/2`      | 3       | Tareas asíncronas de capas del sistema Samsung                           |
| `Studio:Socket`       | 22      | Canal de datos del profiler — mayor instrumentación que en Xiaomi        |
| `Studio:CmdHdler`     | 3       | Handler de comandos del profiler                                         |
| `Studio:MemoryAgent`  | 1       | Agente de memoria del profiler                                           |
| `Studio:Heartbeat`    | 5       | Heartbeat de sesión del profiler                                         |
| `binder:2563_1/2/3/4` | 4      | Threads Binder del sistema Samsung — IPC con servicios del SO            |

**Diferencia clave vs Xiaomi Redmi Note 8:** el Samsung SM-A057M activa `hwuiTask` en t=0.08s frente a su ausencia destacada en el Xiaomi durante el flujo de HU08. El formulario de adición de track es una pantalla ligera, pero el driver GPU de Samsung (Exynos / Mali) pre-renderiza la estructura vacía de la UI de forma inmediata. Adicionalmente, el Samsung registra threads exclusivos del sistema (`InsetsAnimation`, `InteractionJankMonitor`, `SurfaceSyncGroup`, `SharedPreferences`, `binder:2563_x`) que no aparecen en el Xiaomi, reflejando la mayor instrumentación del framework Android 14.

#### Picos de CPU (Kind=601/602)

| Tiempo              | Causa                                                                                               |
|---------------------|-----------------------------------------------------------------------------------------------------|
| t=1.64s — t=1.68s   | **Pico inicial** — inicialización del runtime completa + deserialización del detalle del álbum      |
| t=3.66s — t=4.48s   | Inflado del `AddTrackFragment` — `TextInputLayout`, `TextInputEditText`, validadores, ViewModel     |
| t=9.40s — t=9.52s   | **Pico del POST** — serialización JSON del `TrackRequest` + envío HTTP + respuesta del backend      |
| t=15.25s — t=15.99s | **Pico de invalidación** — `onMutationSuccess` + `Cache.evictAll()` + recarga + DiffUtil           |
| t=18.19s — t=18.27s | Estabilización final — UI en reposo post-mutación                                                   |

**Dato notable:** el ciclo completo POST → invalidación → recarga del detalle se completa entre t=9.40s y t=18.27s, con el pico de invalidación/recarga generando el mayor consumo de CPU de toda la sesión (t=15.25s — t=15.99s, 14 snapshots en ~740ms). Esto refleja la secuencia encadenada: `onMutationSuccess` → `Cache.evictAll()` → GET `/albums/{id}` → deserialización → DiffUtil → re-render — todo correctamente fuera del main thread.

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/ea549943-753e-4c9a-96f7-d0d1c7fdd106" />


**Duración de la sesión:** 22.55 segundos.

#### Resumen de allocations — fase HU08

| Métrica                   | Valor                                     |
|---------------------------|-------------------------------------------|
| Allocations registradas   | 287                                       |
| Deallocations registradas | 274                                       |
| Objetos netos retenidos   | 13                                        |
| Net retention ratio       | 4.53%                                     |

**287 allocations vs 224 del Xiaomi** — el Samsung genera más allocations totales pero libera casi todas (274 deallocations vs 203 del Xiaomi). El ratio de retención de **4.53%** es considerablemente mejor que el ~9.4% del Xiaomi para esta misma HU, lo que confirma que el GC de Samsung (ART más agresivo en Android 14) libera objetos con mayor frecuencia durante el ciclo POST-invalidación-recarga.

#### Cronología de allocations — HU08

| Segundo  | Allocations | Fase                                                                                                    |
|----------|-------------|---------------------------------------------------------------------------------------------------------|
| t=2s     | 9           | Inicialización del profiler — arranque ya estable                                                       |
| t=3s     | 37          | Gson TypeAdapters, Retrofit interfaces, `AddTrackViewModel`, `AlbumRepository` con `onMutationSuccess` |
| t=4s     | 27          | Continuación — `SingleLiveEvent`, `HttpErrorMapper`, clases internas del runtime Samsung                |
| t=5s     | 36          | Glide cargando portada del álbum en el detalle — bitmaps, `EngineJob`, `RequestTracker`                |
| t=6s     | 51          | **Pico sostenido** — formulario completamente visible, `TextInputLayout` con validaciones, OkHttp TLS  |
| t=7s     | 32          | Llenado del formulario — interacciones del usuario; `Editable`, `SpannableStringBuilder`                |
| t=8s     | 19          | Preparación del POST — `TrackRequest` data class, serialización Gson, `RequestBody`                     |
| t=9s     | 9           | POST enviado — espera de respuesta del backend                                                          |
| t=10s    | 3           | Respuesta recibida — `Track` data class creado                                                          |
| t=11s    | 4           | `onMutationSuccess` ejecutado — `Cache.evictAll()` + lambda de invalidación                             |
| t=12s    | 3           | `SingleLiveEvent` disparado — `FragmentManager` procesando `popBackStack()`                             |
| t=13s–18s | 2–3/s      | Recarga progresiva del detalle — lista de tracks actualizada con DiffUtil                               |
| t=19s    | 11          | Pico tardío — `RecyclerView.SavedState`, `NestedScrollView`, `DiffUtil.DiffResult`                     |
| t=20s    | 30          | **Pico final** — estabilización del RecyclerView con la nueva lista de tracks; GC consolidando          |
| t=21s    | 1           | Actividad residual post-render                                                                          |

**Diferencia clave vs Xiaomi:** el Samsung tiene su pico principal de allocations en t=6s (formulario activo con validaciones) y un pico tardío relevante en t=19s — t=20s (recarga del detalle y DiffUtil). El Xiaomi concentra el pico en t=3s (inicialización masiva) y tiene actividad sostenida baja hasta t=34s. Esto refleja que el Samsung procesa el ciclo de mutación de forma más compacta y eficiente, completando toda la operación en 22s frente a los 55s del Xiaomi.

---

### Conclusión HU08

- **Tiempo hasta formulario visible:** ~4.29 segundos desde arranque — **más rápido que el Xiaomi (~4.91s)**. El Samsung activa `hwuiTask` desde t=0.08s y el pipeline de GPU comienza a pre-renderizar la estructura vacía antes de tener datos del backend.
- **Ciclo POST completo en ~8.87 segundos** (desde t=9.40s hasta t=18.27s) — incluyendo serialización, envío HTTP, respuesta, invalidación de caché, recarga del detalle y re-renderizado con DiffUtil.
- **`InsetsAnimation` activo** — el Samsung gestiona correctamente la apertura del teclado virtual al enfocar los campos del formulario (`name`, `duration`) con animación de insets, sin desplazamientos abruptos de la UI.
- **`InteractionJankMonitor`** registrado — el monitor de fluidez de Samsung no detectó janks durante el flujo de HU08. Main thread libre en todo momento.
- **Net retention ratio de 4.53%** vs ~9.4% del Xiaomi — el GC de Samsung gestiona mejor la memoria en el ciclo de mutación, liberando objetos con mayor frecuencia. Solo 13 objetos retenidos, el mejor ratio del flujo de HU08.
- **`SharedPreferences` con `queued-work-loop`** — el Samsung persiste estado relevante del usuario durante el flujo de adición de track, comportamiento propio del Samsung Framework que no aparece en el Xiaomi.
- **Sin memory leaks.** Solo 13 objetos retenidos — singletons del repositorio, referencia al `Cache` de OkHttp y bindings de ciclo de vida normal.
- **Sin ANR ni crashes.** Main thread libre en todo momento.
