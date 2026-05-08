## HU02 — Consultar información detallada de un álbum

## Dispositivo 1

### Live View

**Duración de la sesión:** misma sesión continua de 12.15 segundos — la navegación al detalle ocurre a partir de t=9.83s.

#### Cronología de threads y eventos clave

| Tiempo   | Thread / Evento                        | Significado                                                        |
|----------|----------------------------------------|--------------------------------------------------------------------|
| t=9.37s  | Main thread + Jit thread pool          | Pico de CPU — navegación al detalle de álbum iniciada              |
| t=9.41s  | Main thread                            | Fragment de detalle inflado y ViewModel iniciado                   |
| t=9.83s  | pool-2-thread                          | Thread auxiliar — carga de datos del detalle via coroutine         |
| t=9.83s  | glide-source-thread (nueva instancia)  | Glide cargando imagen de portada en resolución completa para el detalle |

#### Threads relevantes — fase HU02

| Thread               | Rol                                                                 |
|----------------------|---------------------------------------------------------------------|
| `om.misw.vinilos`    | Hilo principal — inflado del Fragment de detalle                    |
| `pool-2-thread`      | Coroutine de carga del detalle del álbum (`/albums/{id}`)           |
| `glide-source-thread`| Descarga de portada en resolución completa                          |
| `Jit thread pool`    | Compilación JIT del código del Fragment de detalle                  |

#### Picos de CPU

| Tiempo              | Causa                                                              |
|---------------------|--------------------------------------------------------------------|
| t=9.37s — t=9.41s   | Deserialización JSON del endpoint `/albums/{id}` + inflado del Fragment |

---

### Memory (Java/Kotlin Allocations)

#### Resumen de allocations — fase HU02 (t=9s a t=18.96s)

| Métrica                     | Valor |
|-----------------------------|-------|
| Allocations registradas     | 53    |
| Deallocations registradas   | ~49   |
| Objetos netos retenidos     | ~4    |

#### Cronología de allocations — HU02

| Segundo | Allocations | Fase                                                                        |
|---------|-------------|-----------------------------------------------------------------------------|
| t=9s    | 4           | Navegación al detalle — `FragmentNavigator`, `RecyclerView.SavedState`      |
| t=10s   | 9           | HU02 activa — `TrackDiffCallback`, `ItemTrackBinding`                       |
| t=13s   | 3           | Regreso al catálogo — inicio de re-binding                                  |
| t=14s   | 34          | `FragmentAlbumListBinding`, coroutines re-iniciadas para refrescar el catálogo |
| t=15s   | 3           | `DiffUtil.Callback` — diff diferencial del RecyclerView al regresar a HU01  |

---

### Conclusión HU02

- **Tiempo de navegación al detalle:** ~0.06 segundos desde el tap hasta el pico de CPU (t=9.37s vs t=9.83s), lo que indica una transición fluida sin bloqueo del hilo principal.
- **Overhead de memoria mínimo:** solo 53 allocations adicionales para toda la fase de HU02, frente a las 146 de HU01. El detalle reutiliza la infraestructura ya inicializada (OkHttp, Glide, coroutines).
- **`TrackDiffCallback` e `ItemTrackBinding`** se instancian y liberan correctamente dentro del ciclo de vida del Fragment. No se detectaron retenciones anómalas.
- **Regreso a HU01 (t=14s):** las 34 allocations son esperadas — el Fragment de listado se re-crea y las coroutines se re-lanzan conforme al ciclo de vida de AndroidX. `DiffUtil` garantiza que solo los ítems modificados se redibujen.
- **Sin memory leaks ni ANR detectados** en toda la sesión de HU02.

---

## Dispositivo 2

### Live View

**Duración de la sesión:** misma sesión continua de 11.02 segundos — la
navegación al detalle ocurre a partir de t=8.31s.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                        | Significado                                                                        |
|-----------------|----------------------------------------|------------------------------------------------------------------------------------|
| t=8.31s         | CPU session event (inicio)             | Inicio de navegación al detalle — Fragment de detalle comenzando a inflar          |
| t=8.37s         | CPU session event                      | Layout del detalle en proceso de medición y posicionamiento                        |
| t=8.40s — 8.51s | CPU session event + pico               | Render completo del detalle — portada en resolución completa + tracks              |
| t=8.44s         | RenderThread (nueva instancia)         | RenderThread re-activado para la pantalla de detalle                               |
| t=8.64s         | RenderThread x2, glide-disk-cache      | Glide accediendo al caché en disco para la portada en alta resolución              |
| t=8.84s         | glide-disk-cache (segunda ronda)       | Glide cargando imagen del performer asociado al álbum                              |
| t=8.85s         | glide-source-thread                    | Glide descargando desde red la imagen del performer                                |

#### Threads relevantes — fase HU02

| Thread                  | Rol                                                                              |
|-------------------------|----------------------------------------------------------------------------------|
| `om.misw.vinilos`       | Hilo principal — inflado del Fragment de detalle                                 |
| `RenderThread`          | Re-activado para el layout complejo del detalle                                  |
| `glide-disk-cache`      | Dos rondas — portada del álbum + imagen del performer                            |
| `glide-source-thread`   | Descarga de la imagen del performer desde red (no estaba en caché)               |

**Dato clave:** en HU02, Glide usa **caché en disco** para la portada del álbum
(ya descargada en HU01) pero necesita ir a **red** para la imagen del performer,
que aparece por primera vez en la pantalla de detalle. Esto confirma que el
caché LRU de Glide funciona correctamente.

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                             |
|---------------------|-----------------------------------------------------------------------------------|
| t=8.31s — t=8.40s   | Inflado del Fragment de detalle + deserialización JSON del endpoint `/albums/{id}` |
| t=8.45s — t=8.51s   | Renderizado completo del detalle con portada, tracks y performers                 |

---

### Memory (Java/Kotlin Allocations)

#### Resumen de allocations — fase HU02 (t=8s a t=12.57s)

| Métrica                   | Valor |
|---------------------------|-------|
| Allocations registradas   | 45    |
| Deallocations registradas | ~43   |
| Objetos netos retenidos   | ~2    |

Overhead de memoria mínimo. Solo 2 objetos retenidos al final de HU02 —
el mejor resultado de todas las sesiones analizadas en cualquier dispositivo.

#### Cronología de allocations — HU02

| Segundo | Allocations | Fase                                                                              |
|---------|-------------|-----------------------------------------------------------------------------------|
| t=8s    | 24          | Continuación de HU01 + inicio de HU02 — RecyclerView.SavedState, NestedScrollView |
| t=9s    | 20          | HU02 activa — OkHttp handshake TLS, Glide transformaciones, DiffUtil, coroutines  |
| t=11s   | 1           | Actividad residual                                                                 |

---

### Conclusión HU02

- **Tiempo de navegación al detalle:** ~0.1 segundos desde el tap hasta el
  primer pico de CPU (t=8.31s vs t=8.40s), con carga completa del detalle
  en t=8.51s. El tiempo efectivo de carga del detalle es **~0.2 segundos** —
  **significativamente más rápido que el Xiaomi (~0.46s)**.
- **Glide usa caché en disco para la portada** (ya descargada en HU01) y
  solo va a red para la imagen del performer. Esto demuestra que el caché
  LRU de Glide reduce el tiempo de carga en pantallas de detalle.
- **`NestedScrollView` con `Api21Impl` y `Api31Impl`** — el Samsung corre
  Android 12+ y usa las implementaciones más recientes del scroll, incluyendo
  el efecto de estiramiento (overscroll) nativo.
- **`ShapeAppearanceModel.Builder`** allocado — la portada tiene bordes
  redondeados con Material Design 3, aplicado vía Glide transformation.
- **`HeaderBehavior`** allocado — la pantalla de detalle usa `CollapsingToolbarLayout`
  con la portada como imagen de encabezado colapsable, lo que añade complejidad
  de layout pero mejora la experiencia visual.
- **Solo 2 objetos netos retenidos** al final de HU02 — mejor resultado de
  retención de memoria de todo el análisis multi-dispositivo.
- **Sin memory leaks ni ANR detectados** en toda la sesión de HU02.

---