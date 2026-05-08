## Dispositivo 1 

## HU02 — Consultar información detallada de un álbum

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



---