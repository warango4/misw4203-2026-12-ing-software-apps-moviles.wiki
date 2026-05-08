## Dispositivo 1 

## HU03 — Consultar el listado de artistas

### Live View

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

#### Clases clave allocadas en HU03

| Clase                                                              | Tiempo   | Significado                                                  |
|--------------------------------------------------------------------|----------|--------------------------------------------------------------|
| `com.google.gson.FieldAttributes`                                  | t=2.19s  | Gson desserializando campos de músicos y bandas desde JSON   |
| `androidx.recyclerview.widget.DiffUtil.DiffResult`                 | t=4.62s  | Diff calculado para el listado unificado de artistas         |
| `com.bumptech.glide.load.engine.EngineJobListener`                 | t=4.78s  | Glide monitoreando carga de cada foto de artista             |
| `com.bumptech.glide.load.engine.executor.GlideExecutor.DefaultPriorityThreadFactory` | t=4.87s | Glide creando executor de descarga prioritaria |
| `com.bumptech.glide.load.resource.bitmap.ParcelFileDescriptorBitmapDecoder` | t=4.95s | Glide decodificando bitmaps de fotos de artistas |
| `com.bumptech.glide.manager.RequestTracker`                        | t=5.03s  | Glide gestionando peticiones de imagen activas               |
| `com.google.android.material.card.MaterialCardView`                | t=5.12s  | Cards del listado de artistas infladas en el RecyclerView    |
| `android.text.Layout.Directions`                                   | t=5.26s  | Renderizado de texto de nombres de artistas en la UI         |
| `com.bumptech.glide.load.engine.GlideException.IndentedAppendable` | t=6.51s | Glide manejando posibles fallos en carga de imágenes         |
| `androidx.recyclerview.widget.RecyclerView.SavedState.1`           | t=6.88s  | Estado del RecyclerView guardado antes de navegar al detalle |
| `androidx.fragment.app.FragmentAnim`                               | t=7.12s  | Animación de transición al Fragment de detalle               |
| `com.android.org.conscrypt.OpenSSLECPublicKey`                     | t=8.09s  | TLS handshake para petición HTTPS al backend                 |
| `com.android.okhttp.internal.http.Http1xStream`                    | t=8.52s  | Streaming de respuesta HTTP para detalle de artista          |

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



---

