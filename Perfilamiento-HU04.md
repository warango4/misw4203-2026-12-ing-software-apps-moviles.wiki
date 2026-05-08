## HU04 — Consultar información detallada de un artista

## Dispositivo 1 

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

### Live View

**Duración de la sesión:** misma sesión continua de 11.73 segundos — la
navegación al detalle ocurre a partir de t=6.16s.

#### Cronología de threads y eventos clave

| Tiempo          | Thread / Evento                        | Significado                                                                       |
|-----------------|----------------------------------------|-----------------------------------------------------------------------------------|
| t=6.16s — 6.20s | CPU session event                      | Inflado del Fragment de detalle del artista                                       |
| t=6.22s — 6.26s | CPU pico                               | Deserialización JSON del endpoint `/musicians/{id}` o `/bands/{id}`               |
| t=6.73s         | glide-source-thread (nueva instancia)  | Glide cargando la foto del artista en resolución completa para el detalle         |
| t=8.79s — 8.88s | CPU session event                      | Carga de álbumes asociados al artista + renderizado de la sección de álbumes      |
| t=8.93s — 8.97s | CPU pico + cierre                      | Detalle completamente renderizado — álbumes, biografía e imagen visibles          |

#### Threads relevantes — fase HU04

| Thread                  | Rol                                                                              |
|-------------------------|----------------------------------------------------------------------------------|
| `om.misw.vinilos`       | Hilo principal — inflado del Fragment de detalle                                 |
| `glide-source-thread`   | Descarga de la foto del artista en resolución completa desde red                 |
| `Jit thread pool`       | JIT compilando el código del Fragment de detalle por primera vez                 |

**Dato clave:** a diferencia del Xiaomi, el Samsung **no genera un `pool-2-thread`**
explícito para el fetch del detalle. El `om.misw.vinilos` (main thread) delega
la coroutine a los `Runtime workers` ya existentes en el pool de coroutines de
Kotlin, sin necesidad de crear un nuevo thread. Esto es más eficiente en
términos de overhead de creación de threads.

#### Picos de CPU (Kind=602)

| Tiempo              | Causa                                                                             |
|---------------------|-----------------------------------------------------------------------------------|
| t=6.22s — t=6.26s   | Deserialización JSON del detalle del artista + inflado del Fragment               |
| t=8.93s — t=8.97s   | Renderizado final del detalle con todos los álbumes asociados cargados            |

---

### Memory (Java/Kotlin Allocations)

#### Resumen de allocations — fase HU04 (t=8s a t=13.72s)

| Métrica                   | Valor |
|---------------------------|-------|
| Allocations registradas   | 64    |
| Deallocations registradas | ~62   |
| Objetos netos retenidos   | ~2    |

Overhead mínimo. Solo 2 objetos netos retenidos — idéntico al resultado
de HU02 en Samsung, el mejor de todos los análisis.

#### Cronología de allocations — HU04

| Segundo | Allocations | Fase                                                                              |
|---------|-------------|-----------------------------------------------------------------------------------|
| t=8s    | 12          | Transición al detalle — `FragmentAnim`, `ShapeableImageView`, `ProfileInstaller`  |
| t=9s    | 19          | HU04 activa — TLS, `NestedScrollView`, Retrofit, Glide, `EdgeEffect`             |
| t=10s   | 9           | Carga completa — `HeaderBehavior`, `NavController`, coroutines                    |
| t=11s   | 2           | Actividad residual — `DiffUtil.Callback`                                          |

---

### Conclusión HU04

- **Tiempo de navegación al detalle:** transición iniciada en t=6.16s con
  carga completa en t=8.97s. Tiempo efectivo de carga del detalle: **~2.81
  segundos** — frente a ~3.4 segundos del Xiaomi, una mejora de **0.59
  segundos**.
- **Sin `pool-2-thread` creado** — el Samsung reutiliza los `Runtime workers`
  del pool de coroutines existente para el fetch del detalle, evitando el
  overhead de creación de un nuevo thread. Este es un comportamiento más
  eficiente que el Xiaomi.
- **`ShapeableImageView`** allocado — la foto del artista usa imagen redondeada
  con `ShapeableImageView` de Material Design, lo que añade una transformación
  de bitmap adicional gestionada por Glide.
- **`NetworkSecurityConfig` y `OpenSSLX509CertificateFactory`** — Samsung
  aplica su propia capa de validación de certificados TLS adicional a la del
  estándar Android, lo que explica el mayor número de clases de seguridad
  observadas respecto al Xiaomi.
- **`DiffUtil.Callback`** en t=10.96s — el RecyclerView de álbumes asociados
  al artista usa diff diferencial correcto, evitando redibujos innecesarios.
- **Solo 2 objetos netos retenidos** — idéntico al resultado de HU02 en
  Samsung, confirmando consistencia en la gestión de memoria del dispositivo.
- **Sin memory leaks ni ANR detectados** en toda la sesión de HU04.

---
