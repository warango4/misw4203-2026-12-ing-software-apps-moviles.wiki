## Dispositivo 1 

## HU04 — Consultar información detallada de un artista

### Live View

**Duración de la sesión:** misma sesión continua de 15.16 segundos — la
navegación al detalle ocurre a partir de t=12.25s.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                        | Significado                                                                  |
|-----------------|----------------------------------------|------------------------------------------------------------------------------|
| t=8.83s — 8.93s | CPU session event                      | Pico previo — carga parcial del detalle mientras se navega                   |
| t=9.25s         | glide-source-thread (nueva instancia)  | Glide cargando imagen del artista seleccionado en resolución completa        |
| t=10.65s        | `PerformerDetailViewModel.Companion`   | ViewModel del detalle de artista instanciado                                 |
| t=11.87s — 11.98s | CPU session event (3 entradas)       | Pico sostenido — carga completa del detalle: biografía, imagen y álbumes asociados |
| t=12.25s        | OkHttp x2, pool-2-thread              | **Dos llamadas HTTP simultáneas** para datos del artista y sus álbumes asociados |
| t=12.01s — 12.09s | CPU pico final                      | Renderizado del Fragment de detalle completo en pantalla                     |

#### Threads relevantes — fase HU04

| Thread                      | Rol                                                                        |
|-----------------------------|----------------------------------------------------------------------------|
| `om.misw.vinilos`           | Hilo principal — inflado del Fragment de detalle                           |
| `pool-2-thread`             | Coroutine de carga del detalle del artista (`/musicians/{id}` o `/bands/{id}`) |
| `OkHttp TaskRunner` x2      | Llamadas HTTP simultáneas — artista + álbumes asociados                    |
| `glide-source-thread`       | Descarga de imagen del artista en resolución completa para la pantalla de detalle |

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                        |
|---------------------|------------------------------------------------------------------------------|
| t=8.83s — t=8.93s   | Inicio de navegación al detalle — inflado inicial del Fragment               |
| t=12.01s — t=12.09s | Deserialización JSON del endpoint de detalle + renderizado del layout completo |

---

### Memory (Java/Kotlin Allocations)

#### Resumen de allocations — fase HU04 (t=10s a t=17.44s)

| Métrica                   | Valor |
|---------------------------|-------|
| Allocations registradas   | 47    |
| Deallocations registradas | ~44   |
| Objetos netos retenidos   | ~3    |

Overhead mínimo de memoria para la pantalla de detalle. Reutiliza toda la
infraestructura ya inicializada en HU03 (OkHttp, Glide, coroutines).

#### Cronología de allocations — HU04

| Segundo | Allocations | Fase                                                                         |
|---------|-------------|------------------------------------------------------------------------------|
| t=10s   | 7           | `NestedScrollView`, `PerformerDetailViewModel.Companion`, accesibilidad       |
| t=11s   | 5           | Glide re-inicializando `RequestManagerRetriever`, TLS handshake (`AbstractSessionContext`) |
| t=12s   | 1           | `DdmServer` — canal de debug DDM                                             |
| t=13s   | 1           | `MaterialAppBar.HeaderBehavior` — barra superior del detalle                 |
| t=14s   | 27          | **Regreso al listado** — `NavController`, coroutines, `DiffUtil`, Glide      |
| t=15s   | 2           | `DiffUtil.Callback` — actualización diferencial del listado de artistas       |

#### Clases clave allocadas en HU04

| Clase                                                              | Tiempo    | Significado                                                          |
|--------------------------------------------------------------------|-----------|----------------------------------------------------------------------|
| `androidx.core.widget.NestedScrollView.AccessibilityDelegate`      | t=10.22s  | Scroll con accesibilidad habilitada para la pantalla de detalle      |
| `com.misw.vinilos.ui.performers.PerformerDetailViewModel.Companion` | t=10.65s | ViewModel del detalle de artista instanciado por primera vez         |
| `okio.AsyncTimeout.Companion`                                      | t=10.77s  | Timeout de red para la petición al endpoint de detalle               |
| `androidx.core.widget.NestedScrollView`                            | t=10.84s  | Contenedor de scroll de la pantalla de detalle                       |
| `com.bumptech.glide.manager.RequestManagerRetriever`               | t=11.09s  | Glide re-inicializando el gestor de peticiones para el detalle       |
| `com.android.org.conscrypt.AbstractSessionContext`                 | t=11.18s  | TLS session context para la conexión HTTPS al backend                |
| `com.google.android.material.appbar.HeaderBehavior`                | t=13.48s  | Comportamiento de la barra de navegación del detalle                 |
| `kotlin.collections.SetsKt__SetsJVMKt`                            | t=14.37s  | Procesamiento de la colección de álbumes del artista                 |
| `com.bumptech.glide.manager.LifecycleLifecycle`                    | t=14.44s  | Glide vinculado al ciclo de vida al regresar al listado              |
| `androidx.navigation.NavController`                                | t=14.70s  | Navigation Component gestionando el back stack al regresar           |
| `kotlinx.coroutines.JobKt__JobKt`                                  | t=14.76s  | Coroutine re-lanzada al volver al listado de artistas                |
| `androidx.recyclerview.widget.DiffUtil.Callback`                   | t=14.99s  | Actualización diferencial del RecyclerView de artistas               |

---

### Conclusión HU04

- **Tiempo de navegación al detalle:** la transición desde el tap hasta el
  primer pico de CPU es de ~0.1 segundos (t=8.83s), con carga completa del
  detalle en t=12.25s. El tiempo efectivo de carga del detalle desde la
  navegación es **~3.4 segundos**, justificado por la necesidad de hacer una
  nueva llamada HTTP al backend para obtener los álbumes asociados al artista.
- **Overhead de memoria mínimo:** solo 47 allocations adicionales para HU04
  frente a 161 de la fase HU03, reutilizando eficientemente la infraestructura
  ya inicializada.
- **`PerformerDetailViewModel.Companion`** se instancia correctamente en
  t=10.65s, confirmando que el ViewModel sigue el patrón de factory y ciclo
  de vida de AndroidX.
- **`NestedScrollView` con `AccessibilityDelegate`** indica que la pantalla
  de detalle tiene soporte de accesibilidad activado, positivo para los
  criterios de evaluación del Sprint 3.
- **Regreso al listado (t=14s):** 27 allocations — `NavController`,
  coroutines y `DiffUtil` se re-inicializan correctamente. El RecyclerView
  del listado se actualiza de forma diferencial sin redibujar todos los ítems.
- **Sin memory leaks ni ANR detectados** en toda la sesión de HU04.

---

## Dispositivo 2



---
