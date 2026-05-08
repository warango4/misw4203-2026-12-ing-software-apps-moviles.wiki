## Dispositivo 1 

## HU06 — Consultar información detallada de un coleccionista

### Live View

**Duración de la sesión:** misma sesión continua de 14.44 segundos — la
navegación al detalle ocurre a partir de t=8.37s.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                        | Significado                                                                       |
|-----------------|----------------------------------------|-----------------------------------------------------------------------------------|
| t=7.52s — 7.68s | CPU session event                      | Pico previo — inicio de transición al detalle del coleccionista                   |
| t=7.97s         | hwuiTask0, hwuiTask1                   | Renderizado GPU de la animación de transición entre Fragments                     |
| t=8.36s         | OkHttp TaskRunner (nueva instancia)    | Llamada HTTP al endpoint `/collectors/{id}` — carga del detalle                   |
| t=8.37s         | pool-2-thread                          | **Primera coroutine** — fetch del detalle del coleccionista                       |
| t=11.76s        | CPU session event                      | Inicio de carga de secciones del detalle (comentarios, álbumes, performers)       |
| t=12.02s — 12.05s | CPU session event + pico             | Renderizado completo del detalle con todas sus secciones visibles                 |
| t=12.10s        | CPU estabilización                     | UI del detalle estable — todos los datos cargados                                 |
| t=12.19s        | pool-2-thread (segunda instancia)      | **Segunda coroutine** — fetch paralelo de álbumes del coleccionista               |

#### Threads relevantes — fase HU06

| Thread                  | Rol                                                                              |
|-------------------------|----------------------------------------------------------------------------------|
| `om.misw.vinilos`       | Hilo principal — inflado del Fragment de detalle                                 |
| `pool-2-thread` x2      | **Dos coroutines separadas** — detalle del coleccionista + álbumes en paralelo   |
| `OkHttp TaskRunner`     | Llamada HTTP al endpoint `/collectors/{id}`                                      |
| `hwuiTask`              | Renderizado GPU de la transición y del layout complejo del detalle               |

**Dato clave:** la aparición de **dos instancias de `pool-2-thread`** en
t=8.37s y t=12.19s, junto con la clase
`CollectorDetailViewModel.fetchCollector.1.albumDetails.1.1` en las
allocations, confirma que el `CollectorDetailViewModel` ejecuta el fetch
paralelo de álbumes implementado con `coroutineScope + async + awaitAll`,
reduciendo el tiempo de carga de los álbumes asociados al coleccionista
de `N × latencia` a `≈ 1 × latencia`.

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                                     |
|---------------------|-------------------------------------------------------------------------------------------|
| t=7.52s — t=7.68s   | Transición al Fragment de detalle — inflado del layout complejo                           |
| t=12.05s — t=12.10s | Deserialización completa del detalle + renderizado de secciones (álbumes, performers, comentarios) |

---

### Memory (Java/Kotlin Allocations)

#### Resumen de allocations — fase HU06 (t=8s a t=15.53s)

| Métrica                   | Valor |
|---------------------------|-------|
| Allocations registradas   | 48    |
| Deallocations registradas | ~44   |
| Objetos netos retenidos   | ~4    |

Overhead de memoria mínimo para una pantalla de detalle con tres secciones
(álbumes, performers favoritos, comentarios).

#### Cronología de allocations — HU06

| Segundo | Allocations | Fase                                                                                        |
|---------|-----------|---------------------------------------------------------------------------------------------|
| t=8s    | 1         | Actividad residual de HU05                                                                  |
| t=9s    | 8         | Inflado del Fragment de detalle — `NestedScrollView`, `Toolbar`, `retrofit2.ParameterHandler` |
| t=10s   | 24        | **Pico** — carga de datos del coleccionista + fetch paralelo de álbumes + Material components |
| t=11s   | 4         | `DiffUtil.Callback`, `RecyclerView.ItemAnimator` — actualización de secciones               |
| t=12s   | 2         | `MaterialAppBar.HeaderBehavior` — barra colapsable del detalle                              |
| t=13s   | 8         | Regreso al listado — `CollectorsFragment` re-instanciado, coroutines re-lanzadas            |

#### Clases clave allocadas en HU06

| Clase                                                                              | Tiempo    | Significado                                                                   |
|------------------------------------------------------------------------------------|-----------|-------------------------------------------------------------------------------|
| `retrofit2.ParameterHandler.2`                                                     | t=9.53s   | Retrofit construyendo la petición al endpoint `/collectors/{id}`              |
| `androidx.core.widget.NestedScrollView`                                            | t=9.65s   | Contenedor de scroll del detalle — soporta múltiples secciones                |
| `androidx.appcompat.widget.Toolbar`                                                | t=9.91s   | Toolbar del Fragment de detalle con nombre del coleccionista                  |
| `kotlin.text.StringsKt___StringsKt.asIterable..inlined.Iterable.1`                | t=9.99s   | Kotlin procesando cadenas del nombre del coleccionista para mostrar la inicial |
| `com.google.android.material.animation.MotionSpec`                                 | t=10.37s  | Animación Material de entrada al detalle                                      |
| `com.google.android.material.chip.Chip`                                            | t=10.39s  | Chips de performers favoritos del coleccionista                               |
| `androidx.core.widget.CompoundButtonCompat`                                        | t=10.50s  | Componentes de la sección de preferencias del coleccionista                   |
| `com.misw.vinilos.ui.collectors.CollectorDetailViewModel.fetchCollector.1.albumDetails.1.1` | t=10.59s | **Lambda del fetch paralelo de álbumes** — `async` dentro de `coroutineScope` |
| `com.google.android.material.internal.FlowLayout`                                  | t=10.68s  | Layout fluido para la sección de performers favoritos                         |
| `androidx.recyclerview.widget.DiffUtil.Callback`                                   | t=10.92s  | DiffUtil actualizando los RecyclerViews de álbumes y comentarios              |
| `androidx.recyclerview.widget.RecyclerView.ItemAnimator`                           | t=11.04s  | Animación de inserción de ítems en las secciones del detalle                  |
| `com.google.android.material.appbar.HeaderBehavior`                                | t=12.32s  | Barra colapsable con foto/avatar del coleccionista                            |
| `kotlinx.coroutines.JobKt__JobKt`                                                  | t=13.23s  | Coroutine re-lanzada al regresar al listado de coleccionistas                 |
| `android.widget.ProgressBar`                                                       | t=13.29s  | ProgressBar del listado re-instanciado al regresar a HU05                    |
| `com.misw.vinilos.ui.collectors.CollectorsFragment`                                | t=13.35s  | Fragment del listado re-instanciado al regresar desde el detalle              |

---

### Conclusión HU06

- **Tiempo de navegación al detalle:** ~0.85 segundos desde el tap hasta la
  primera llamada HTTP (t=7.52s a t=8.36s), con carga completa del detalle
  en t=12.10s. El tiempo efectivo de carga es **~3.74 segundos**, justificado
  por la complejidad de la pantalla: tres secciones con datos independientes
  (álbumes, performers favoritos, comentarios).
- **Fetch paralelo de álbumes confirmado:** la clase
  `CollectorDetailViewModel.fetchCollector.1.albumDetails.1.1` allocada en
  t=10.59s es la lambda interna del `async` dentro del `coroutineScope`,
  confirmando que el fetch paralelo de álbumes del coleccionista está activo
  y funcionando. Las dos instancias de `pool-2-thread` en t=8.37s y t=12.19s
  son la evidencia a nivel de thread.
- **Layout más complejo que HU02 y HU04:** la pantalla de detalle del
  coleccionista usa `NestedScrollView`, `FlowLayout`, `Chip` (performers
  favoritos), `MaterialAppBar` colapsable y tres `RecyclerView` anidados.
  Esto explica el mayor número de allocations de Material components (10.37s
  a 10.68s) respecto a las pantallas de detalle anteriores.
- **`kotlin.text.StringsKt___StringsKt.asIterable`** allocado en t=9.99s —
  el código que extrae la inicial del nombre del coleccionista para el avatar
  circular funciona correctamente como string operation ligera.
- **Regreso al listado (t=13s):** `ProgressBar` y `CollectorsFragment`
  se re-instancian correctamente. El `ProgressBar` se muestra brevemente
  mientras las coroutines re-cargan el listado, comportamiento esperado.
- **Sin memory leaks ni ANR detectados** en toda la sesión de HU06.

---



## Dispositivo 2



---