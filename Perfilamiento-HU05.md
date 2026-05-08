## Dispositivo 1 

## HU05 — Consultar listado de coleccionistas

### Live View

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

#### Clases clave allocadas en HU05

| Clase                                                              | Tiempo   | Significado                                                         |
|--------------------------------------------------------------------|----------|---------------------------------------------------------------------|
| `androidx.arch.core.internal.SafeIterableMap`                      | t=2.12s  | LiveData del ViewModel gestionando observers del listado            |
| `okhttp3.Cookie.Companion`                                         | t=3.91s  | OkHttp gestionando cookies de sesión HTTPS                          |
| `com.google.android.material.appbar.HeaderBehavior.FlingRunnable`  | t=4.05s  | Comportamiento de fling en la AppBar del listado                    |
| `com.bumptech.glide.ModelTypes`                                    | t=4.25s  | Glide inicializando tipos de modelo para URLs de avatares           |
| `com.bumptech.glide.load.engine.EngineJobListener`                 | t=4.35s  | Glide monitoreando carga de cada avatar de coleccionista            |
| `com.bumptech.glide.manager.ConnectivityMonitor.ConnectivityListener` | t=4.40s | Glide monitoreando conectividad para reintentos automáticos      |
| `com.google.android.material.card.MaterialCardView`                | t=4.63s  | Cards del listado de coleccionistas infladas en el RecyclerView     |
| `android.graphics.drawable.RippleDrawable`                         | t=4.57s  | Efecto ripple táctil en las tarjetas de coleccionistas              |
| `com.bumptech.glide.load.engine.EngineJob.EngineResourceFactory`   | t=4.98s  | Glide construyendo recursos bitmap para avatares                    |
| `com.bumptech.glide.disklrucache.DiskLruCache.DiskLruCacheThreadFactory` | t=5.13s | Glide gestionando el caché LRU en disco para avatares         |
| `javax.net.ssl.SSLContext`                                         | t=5.41s  | Contexto SSL para conexiones HTTPS seguras al backend               |
| `com.misw.vinilos.ui.collectors.CollectorsFragment`                | t=5.61s  | Fragment del listado de coleccionistas instanciado en memoria       |
| `com.misw.vinilos.data.repository.CollectorRepository.getCollector.1` | t=6.34s | Coroutine del repositorio cargando el listado de coleccionistas  |
| `com.misw.vinilos.data.models.CollectorAlbum`                      | t=6.48s  | Modelo de dominio `CollectorAlbum` instanciado desde la respuesta   |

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



---