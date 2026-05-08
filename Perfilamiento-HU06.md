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

### Live View

**Duración de la sesión:** misma sesión continua de 14.53 segundos — la
navegación al detalle ocurre a partir de t=6.98s.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                        | Significado                                                                       |
|-----------------|----------------------------------------|-----------------------------------------------------------------------------------|
| t=6.98s — 7.08s | CPU session event                      | Inflado del Fragment de detalle del coleccionista                                 |
| t=7.11s — 7.16s | CPU pico                               | Deserialización JSON del endpoint `/collectors/{id}` + carga de secciones        |
| t=7.42s — 7.64s | RenderThread x4                        | **Cuatro eventos de GPU rendering** — layout complejo del detalle en construcción |
| t=10.32s        | CPU session event                      | Inicio de carga de álbumes y performers favoritos del coleccionista               |
| t=10.43s — 10.52s | RenderThread x2, CPU pico + cierre   | Renderizado completo de todas las secciones del detalle                           |
| t=11.63s        | RenderThread x2                        | Regreso al listado — re-renderizado del Fragment del listado                      |

#### Threads relevantes — fase HU06

| Thread                  | Rol                                                                              |
|-------------------------|----------------------------------------------------------------------------------|
| `om.misw.vinilos`       | Hilo principal — inflado del Fragment de detalle                                 |
| `RenderThread`          | Muy activo — 6 eventos entre t=7.42s y t=11.63s para el layout complejo del detalle |
| `Jit thread pool`       | JIT compilando el código del Fragment de detalle por primera vez                 |

**Dato clave:** al igual que en HU04, el Samsung **no genera un `pool-2-thread`
ni `glide-source-thread` adicionales** para HU06. El fetch del detalle del
coleccionista y sus álbumes se ejecuta en los `Runtime workers` del pool
de coroutines existente, reutilizando los threads ya activos. Esto es más
eficiente que el Xiaomi, que generaba un `pool-2-thread` nuevo.

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                                      |
|---------------------|--------------------------------------------------------------------------------------------|
| t=7.11s — t=7.16s   | Deserialización JSON del detalle + inflado del Fragment con tres secciones                 |
| t=10.46s — t=10.52s | Renderizado final de todas las secciones: álbumes, performers favoritos, comentarios       |

---

### Memory (Java/Kotlin Allocations)

#### Resumen de allocations — fase HU06 (t=7s a t=12.97s)

| Métrica                   | Valor |
|---------------------------|-------|
| Allocations registradas   | 75    |
| Deallocations registradas | ~73   |
| Objetos netos retenidos   | ~2    |

**75 allocations para HU06** frente a 48 del Xiaomi — el Samsung genera
más allocations por el mayor número de componentes Material y animaciones
del firmware, pero libera casi todas (73 deallocations). Solo 2 objetos
retenidos — consistente con el patrón Samsung observado en HU02 y HU04.

#### Cronología de allocations — HU06

| Segundo | Allocations | Fase                                                                                         |
|---------|-------------|----------------------------------------------------------------------------------------------|
| t=7s    | 45          | Transición al detalle — `AudioFxHelper`, `AnimatorSet`, `KeyframeSet`, `ProgressBar`         |
| t=8s    | 16          | HU06 inflando — `CollectorAlbum`, `ShadowRenderer`, `CheckableGroup`, `LinearSystem`         |
| t=9s    | 11          | Secciones del detalle — `ChipDrawable`, `DiffUtil`, `ItemAlbumBinding`, `HeaderBehavior`     |
| t=10s   | 3           | Finalización — coroutines completadas, `CollectorAdapter.DiffCallback`                       |

---

### Conclusión HU06

- **Tiempo de navegación al detalle:** transición iniciada en t=6.98s con
  carga completa en t=10.52s. Tiempo efectivo de carga del detalle: **~3.54
  segundos** — frente a ~3.74 segundos del Xiaomi, una mejora de **0.2
  segundos**.
- **RenderThread con 6 eventos entre t=7.42s y t=11.63s** — el layout del
  detalle del coleccionista es el más complejo de la app (tres secciones +
  AppBar colapsable + Chips + ConstraintLayout), lo que genera la mayor
  actividad de GPU rendering de todos los análisis de HU06.
- **Sin `pool-2-thread` creado** — el Samsung reutiliza el pool de coroutines
  existente para el fetch del detalle y el fetch paralelo de álbumes,
  evitando overhead de creación de threads. Comportamiento más eficiente
  que el Xiaomi.
- **`CollectorAlbum` allocado en t=7.97s** — el modelo de datos anidado
  confirma que el endpoint `/collectors/{id}` devuelve los álbumes embebidos
  correctamente y el `CollectorDetailViewModel` los procesa sin necesidad
  del fallback de fetch paralelo en este caso.
- **`CollectorAdapter.Companion.DiffCallback.1`** allocado en t=10.05s —
  confirma que el `CollectorAdapter` usa un `DiffCallback` como companion
  object, implementación correcta de Clean Code para la actualización
  diferencial del listado al regresar de HU06.
- **`ChipDrawable` y `ShadowRenderer`** — el Samsung renderiza los Chips
  de performers favoritos con sombras Material, añadiendo profundidad visual
  pero con un overhead de GPU mayor.
- **Solo 2 objetos netos retenidos** — consistente con el patrón Samsung
  en todas las HU analizadas.
- **Sin memory leaks ni ANR detectados** en toda la sesión de HU06.

---