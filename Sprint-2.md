## Objetivo del Sprint

Implementar HU03, HU04, HU05 y HU06: listado de artistas, detalle de artista,
listado de coleccionistas y detalle de coleccionista. Al finalizar este sprint
se acumulan 6 historias de usuario implementadas.

## Fechas

- **Inicio:** 27-Abril-2026
- **Fin:** 10-Mayo-2026 (domingo 11:59 PM hora Colombia)

## Reuniones del Equipo

### Semana 5: [Grabacion Semana 5](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQAN4dPG8QIzQK7w_AquNkmvATW5SNf5nUZY4ZiFHWk-Q0w?e=e4IQsr&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

### Semana 6: [Grabacion Semana 6](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQB3cIZE_zDST7YxkM1QqQZyAQhOl0xb4HE8BeCfBrpONCs?e=SBbJ5K&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

---

## Retrospectiva del Sprint 1

### Link: [Retrospectiva Sprint 1](https://miro.com/app/board/uXjVHb0-ebI=/)

---

## Velocidad del Sprint 1

### Gráfica de velocidad

<img width="1034" height="519" alt="image" src="https://github.com/user-attachments/assets/b066a3e7-af1a-4ed4-84d3-f2d24da49cb0" />

### Reflexión sobre la estimación

<p align="justify">
Durante el Sprint 2 se planearon dos historias de usuario (HU01 y HU02), cada una con diferentes actividades distribuidas entre los integrantes del equipo. En general, la ejecución fue exitosa, ya que las tareas se completaron de acuerdo con lo planificado y la distribución del trabajo permitió avanzar de manera anticipada en gran parte de las historias HU03 y HU04.
</p>

<p align="justify">
En cuanto a desviaciones, se identificó una ligera diferencia entre los mockups definidos inicialmente y la interfaz finalmente implementada. Sin embargo, esta variación no tuvo un impacto significativo en la funcionalidad ni en la experiencia del usuario, ya que la similitud alcanzada fue suficientemente alta. Por esta razón, el equipo decidió continuar sin realizar ajustes adicionales en este aspecto.
</p>

<p align="justify">
Como acciones de mejora, se acordó mantener la estrategia actual de planeación y distribución de tareas, dado que ha demostrado ser efectiva. Adicionalmente, se propone continuar adelantando trabajo de sprints futuros cuando la capacidad del equipo lo permita, con el fin de optimizar tiempos y reducir riesgos en entregas posteriores.
</p>

---

## Estrategia de Pruebas

- [Estrategia de Pruebas — Sprint 1 y 2](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Estrategia-de-Pruebas-Sprint-1-y-2)

---

## Diseño Arquitectónico

### Descripción general

La aplicación implementa el patrón **MVVM** (Model-View-ViewModel) con las
capas **Repository** y **Service Adapter**.

Las capas son:

- **UI**: Fragments y Activities. Observan LiveData del ViewModel. Sin lógica
  de negocio.
- **ViewModel**: Expone estado a la UI mediante LiveData. Llama al Repository
  usando coroutines.
- **Repository**: Única fuente de verdad. Decide si los datos vienen de red o
  caché local.
- **Network / Service Adapter**: Implementa las llamadas HTTP al backend
  usando Retrofit.
- **Model**: Clases de datos Kotlin que representan las entidades del dominio.

### Stack tecnológico

| Componente        | Tecnología                          |
|-------------------|-------------------------------------|
| Lenguaje          | Kotlin                              |
| Arquitectura      | MVVM + Repository + Service Adapter |
| Asincronismo      | Kotlin Coroutines                   |
| Navegación        | Jetpack Navigation Component        |
| Pruebas E2E       | Espresso                            |
| Pruebas unitarias | JUnit 4 + Robolectric               |
| Backend           | https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com |

### Diagrama de paquetes

<img width="800" alt="Diagrama de Paquetes" src="https://github.com/user-attachments/assets/05fd1ed5-a4af-43c4-8073-d6911590fdd1" />
<br><br>

### Diagrama de componentes

<img width="800" height="580" alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/db986601-9a0c-48e8-82b3-8c80cfec8ec6" />
<br><br>

### Diagrama de clases — HU01 a HU06

<img width="800" alt="Diagrama de Clases" src="https://github.com/user-attachments/assets/e3377d4d-db10-4f8c-b82f-8c7900f031fb" />
<br><br>

El diagrama incluye las siguientes clases implementadas para los Sprints 1 y 2:

**Modelos de dominio (`data.models`):**

| Clase            | Atributos principales                                                                                                                                                                                     |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Album`          | id: Int, name: String, cover: String, genre: String, description: String?, recordLabel: String?, releaseDate: String?, tracks: List\<Track\>?, performers: List\<Performer\>?, comments: List\<Comment\>? |
| `Track`          | id: Int, name: String, duration: String                                                                                                                                                                   |
| `Performer`      | id: Int, name: String, image: String, description: String, birthDate: String?, creationDate: String?, albums: List\<Album\>?, musicians: List\<Performer\>?, performerPrizes: List\<PerformerPrize\>?     |
| `Comment`        | id: Int, description: String, rating: Int                                                                                                                                                                 |
| `PerformerPrize` | id: Int, premiationDate: String, prize: Prize                                                                                                                                                             |
| `Prize`          | id: Int, name: String, description: String, organization: String                                                                                                                                          |
| `Collector`      | id: Int, name: String, telephone: String, email: String                                                                                                                                                   |
| `CollectorAlbum` | id: Int, price: Int, status: String, album: Album                                                                                                                                                         |
| `CollectorDetail`| id: Int, name: String, telephone: String, email: String, collectorAlbums: List\<CollectorAlbum\>?, favoritePerformers: List\<Performer\>?, comments: List\<Comment\>?                                     |

---

## Micro-optimizaciones

### Herramientas utilizadas

| Herramienta      | Uso                                              |
|------------------|--------------------------------------------------|
| Android Lint     | Detección de código ineficiente y advertencias   |
| Android Profiler | Análisis de CPU, memoria y red en tiempo real    |

### Optimizaciones aplicadas

### Micro-optimización de caché HTTP

| Categoría | Detalle |
|---|---|
| **Problema** | El backend de Vinilos no envía cabeceras `Cache-Control`, por lo que OkHttp descarta cada respuesta sin guardarla. Cada navegación entre pantallas genera una petición de red completa aunque los datos no hayan cambiado. |
| **Solución 1 — `CacheControlInterceptor`** | Intercepta respuestas GET exitosas y agrega `public, max-age=60` si el servidor no trajo `Cache-Control`, forzando a OkHttp a persistir la respuesta en disco. |
| **Solución 2 — `OkHttpClient` con caché en disco** | Configura un `Cache` de 10 MB en disco. Sin esto, la cabecera inyectada por el interceptor no tiene efecto. |
| **TTL de 60 segundos** | Corto a propósito para minimizar el riesgo de mostrar datos desactualizados. |
| **Solo GET idempotentes** | POST/PUT/DELETE no se tocan para no interferir con mutaciones. |
| **`CacheControlInterceptor.kt`** | Clase nueva — interceptor que inyecta `Cache-Control` en respuestas GET sin cabecera. |
| **`VinilosServiceAdapter.kt`** | Agrega `OkHttpClient` con caché de disco de 10 MB y el interceptor. |
| **`ui/*/Fragment.kt`** | Actualización de llamadas a `createApiService(requireContext())` para pasar el contexto necesario. |

### Uso de coroutines para evitar ANRs

### Micro-optimización: fetch paralelo de álbumes en detalle de coleccionista

| Categoría | Detalle |
|---|---|
| **Problema** | `CollectorDetailViewModel.fetchCollector()` resolvía los álbumes de un coleccionista de forma **secuencial** en la ruta de fallback (cuando el backend no embebe los objetos `album`). Con N álbumes el tiempo de carga era `t₁ + t₂ + … + tₙ`, uno tras otro. |
| **Solución** | Reemplazar el `mapNotNull { albumRepository.getAlbum(id) }` secuencial por `coroutineScope { map { async { … } }.awaitAll().filterNotNull() }`, lanzando todas las peticiones simultáneamente y esperando la más lenta. |
| **Impacto** | El tiempo de carga pasa de `N × latencia` a `≈ 1 × latencia` (la del álbum más lento). Con 5 álbumes a 300 ms cada uno: de 1 500 ms a ~300 ms. |
| **Patrón de referencia** | El mismo mecanismo `coroutineScope + async + awaitAll` ya estaba establecido en `PerformerRepository.kt:13-17` para obtener músicos y bandas en paralelo. El cambio es consistente con la arquitectura existente. |
| **Manejo de fallos parciales** | El `try/catch` se mantiene **dentro** de cada `async`, por lo que un álbum fallido devuelve `null` y se filtra sin cancelar los demás ni propagar el error al padre. |
| **`CollectorDetailViewModel.kt`** | Único archivo modificado. Se añaden los imports `async`, `awaitAll` y `coroutineScope`. Sin cambios en repositorios, fragments ni contratos de LiveData. |

#### Fragmento del cambio

```kotlin
// ANTES — secuencial: cada getAlbum() espera al anterior
val albumDetails = albumIds.mapNotNull { id ->
    try {
        albumRepository.getAlbum(id)
    } catch (e: Exception) {
        Log.w(TAG, "fetchCollector albumFetchFailure albumId=$id message=${e.message}")
        null
    }
}

// DESPUÉS — paralelo: todas las peticiones se lanzan a la vez
val albumDetails = coroutineScope {
    albumIds.map { id ->
        async {
            try {
                albumRepository.getAlbum(id)
            } catch (e: Exception) {
                Log.w(TAG, "fetchCollector albumFetchFailure albumId=$id message=${e.message}")
                null
            }
        }
    }.awaitAll().filterNotNull()
}
```

---

## Reporte de Perfilamiento

Perfilamiento realizado con Android Profiler sobre las 6 historias de usuario
implementadas en dispositivos físicos.

### Dispositivos utilizados

| Dispositivo | Version Android | API Level |
|-------------|-----------------|-----------|
| _Agregar_   | _Agregar_       | _Agregar_ |
| _Agregar_   | _Agregar_       | _Agregar_ |
| _Agregar_   | _Agregar_       | _Agregar_ |

### Resultados por historia de usuario

#### HU01 — Catálogo de álbumes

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


#### HU02 — Detalle de álbum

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

#### HU03 — Listado de artistas

> _Agregar captura del profiler y métricas_

#### HU04 — Detalle de artista

> _Agregar captura del profiler y métricas_

#### HU05 — Listado de coleccionistas

> _Agregar captura del profiler y métricas_

#### HU06 — Detalle de coleccionista

> _Agregar captura del profiler y métricas_

---

## Historias de Usuario implementadas en Sprint 2

### HU03 — Consultar el listado de artistas

**Endpoints:** `GET /musicians` y `GET /bands`  
**Descripción:** Retorna el listado unificado de músicos y bandas. La app
consume ambos endpoints y los combina en un único listado de performers.

**Request — Músicos:**
```bash
curl -X GET "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/musicians" \
     -H "Accept: application/json"
```

**Response — Músicos:**
```json
[
  {
    "id": 100,
    "name": "Rubén Blades Bellido de Luna",
    "image": "https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/Ruben_Blades_by_Gage_Skidmore.jpg/800px-Ruben_Blades_by_Gage_Skidmore.jpg",
    "description": "Es un cantante, compositor, músico, actor, abogado y político panameño.",
    "birthDate": "1948-07-16T00:00:00.000Z"
  }
]
```

**Request — Bandas:**
```bash
curl -X GET "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/bands" \
     -H "Accept: application/json"
```

**Response — Bandas:**
```json
[
  {
    "id": 1,
    "name": "Rubén Blades y Seis del Solar",
    "image": "https://i.pinimg.com/564x/aa/54/37/aa5437bc5b4fe3339e4f318b7c784861.jpg",
    "description": "Grupo musical conformado por Rubén Blades y músicos de jazz y salsa.",
    "creationDate": "1984-01-01T00:00:00.000Z"
  }
]
```

**Diferencia entre músico y banda:**

| Campo          | Musician        | Band            |
|----------------|-----------------|-----------------|
| `id`           | Int             | Int             |
| `name`         | String          | String          |
| `image`        | String (URL)    | String (URL)    |
| `description`  | String          | String          |
| `birthDate`    | String ISO 8601 | No existe       |
| `creationDate` | No existe       | String ISO 8601 |

---

### HU04 — Consultar información detallada de un artista

**Endpoints:** `GET /musicians/{id}` y `GET /bands/{id}`  
**Descripción:** Retorna el detalle completo del artista incluyendo sus álbumes
asociados y premios. El endpoint a consumir depende del tipo de performer
(músico o banda), determinado desde el listado de HU03.

**Request — Detalle de músico:**
```bash
curl -X GET "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/musicians/100" \
     -H "Accept: application/json"
```

**Response — Detalle de músico:**
```json
{
  "id": 100,
  "name": "Rubén Blades Bellido de Luna",
  "image": "https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/Ruben_Blades_by_Gage_Skidmore.jpg/800px-Ruben_Blades_by_Gage_Skidmore.jpg",
  "description": "Es un cantante, compositor, músico, actor, abogado y político panameño.",
  "birthDate": "1948-07-16T00:00:00.000Z",
  "albums": [
    {
      "id": 100,
      "name": "Buscando América",
      "cover": "https://i.pinimg.com/564x/aa/5f/ed/aa5fed7fac61cc8f41d1e79db917a7cd.jpg",
      "releaseDate": "1984-08-01T00:00:00.000Z",
      "description": "Buscando América es el primer álbum de la banda de Rubén Blades...",
      "genre": "Salsa",
      "recordLabel": "Elektra"
    }
  ],
  "performerPrizes": [
    {
      "id": 1,
      "premiationDate": "1985-03-01T00:00:00.000Z",
      "prize": {
        "id": 1,
        "name": "Grammy Latino",
        "description": "Premio de la Academia Latina de la Grabación",
        "organization": "Latin Recording Academy"
      }
    }
  ]
}
```

**Request — Detalle de banda:**
```bash
curl -X GET "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/bands/1" \
     -H "Accept: application/json"
```

**Response — Detalle de banda:**
```json
{
  "id": 1,
  "name": "Rubén Blades y Seis del Solar",
  "image": "https://i.pinimg.com/564x/aa/54/37/aa5437bc5b4fe3339e4f318b7c784861.jpg",
  "description": "Grupo musical conformado por Rubén Blades y músicos de jazz y salsa.",
  "creationDate": "1984-01-01T00:00:00.000Z",
  "albums": [
    {
      "id": 100,
      "name": "Buscando América",
      "cover": "https://i.pinimg.com/564x/aa/5f/ed/aa5fed7fac61cc8f41d1e79db917a7cd.jpg",
      "releaseDate": "1984-08-01T00:00:00.000Z",
      "description": "Buscando América es el primer álbum de la banda de Rubén Blades...",
      "genre": "Salsa",
      "recordLabel": "Elektra"
    }
  ],
  "musicians": [
    {
      "id": 100,
      "name": "Rubén Blades Bellido de Luna",
      "image": "https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/Ruben_Blades_by_Gage_Skidmore.jpg/800px-Ruben_Blades_by_Gage_Skidmore.jpg",
      "description": "Cantante y compositor panameño.",
      "birthDate": "1948-07-16T00:00:00.000Z"
    }
  ],
  "performerPrizes": [
    {
      "id": 2,
      "premiationDate": "1986-03-01T00:00:00.000Z",
      "prize": {
        "id": 1,
        "name": "Grammy Latino",
        "description": "Premio de la Academia Latina de la Grabación",
        "organization": "Latin Recording Academy"
      }
    }
  ]
}
```

**Diferencia entre detalle de músico y banda:**

| Campo             | Musician        | Band            |
|-------------------|-----------------|-----------------|
| `birthDate`       | String ISO 8601 | No existe       |
| `creationDate`    | No existe       | String ISO 8601 |
| `albums`          | Si              | Si              |
| `performerPrizes` | Si              | Si              |
| `musicians`       | No existe       | Si              |

---

### HU05 — Consultar listado de coleccionistas

**Endpoint:** `GET /collectors`  
**Descripción:** Retorna el listado de coleccionistas mostrando nombre,
teléfono y correo de cada uno.

**Request:**
```bash
curl -X GET "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/collectors" \
     -H "Accept: application/json"
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "Manolo Bellon",
    "telephone": "3502457896",
    "email": "manollo@caracol.com.co"
  },
  {
    "id": 2,
    "name": "Jaime Monsalve",
    "telephone": "3012357936",
    "email": "jaime.monsalve@minmusicacol.com.co"
  }
]
```

---

### HU06 — Consultar información detallada de un coleccionista

**Endpoint:** `GET /collectors/{id}`  
**Descripción:** Retorna el detalle completo del coleccionista incluyendo sus
álbumes asociados, performers favoritos y comentarios.

**Request:**
```bash
curl -X GET "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/collectors/1" \
     -H "Accept: application/json"
```

**Response:**
```json
{
  "id": 1,
  "name": "Manolo Bellon",
  "telephone": "3502457896",
  "email": "manollo@caracol.com.co",
  "collectorAlbums": [
    {
      "id": 1,
      "price": 10,
      "status": "Activo",
      "album": {
        "id": 100,
        "name": "Buscando América",
        "cover": "https://i.pinimg.com/564x/aa/5f/ed/aa5fed7fac61cc8f41d1e79db917a7cd.jpg",
        "releaseDate": "1984-08-01T00:00:00.000Z",
        "description": "Buscando América es el primer álbum de la banda de Rubén Blades...",
        "genre": "Salsa",
        "recordLabel": "Elektra"
      }
    }
  ],
  "favoritePerformers": [
    {
      "id": 100,
      "name": "Rubén Blades Bellido de Luna",
      "image": "https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/Ruben_Blades_by_Gage_Skidmore.jpg/800px-Ruben_Blades_by_Gage_Skidmore.jpg",
      "description": "Es un cantante, compositor, músico, actor, abogado y político panameño.",
      "birthDate": "1948-07-16T00:00:00.000Z"
    }
  ],
  "comments": [
    {
      "id": 1,
      "description": "El mejor álbum de salsa de todos los tiempos",
      "rating": 5
    }
  ]
}
```
---

## APK

> [Link APK](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/blob/main/app-debug.apk)