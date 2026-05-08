## Dispositivo 1 

## HU01 — Consultar catálogo de álbumes

### Live View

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



---
