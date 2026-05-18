## Objetivo del Sprint

Implementar HU07 y HU08: creación de álbum y asociación de tracks a un álbum.
Al finalizar este sprint se acumulan 8 historias de usuario implementadas,
completando el MVP de la aplicación Vinilos.

## Fechas

- **Inicio:** 11-Mayo-2026
- **Fin:** 24-Mayo-2026 (domingo 11:59 PM hora Colombia)

## Reuniones del Equipo

### Semana 7: [Grabacion Semana 7](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQAr72hqWntJT4L498jitNv6AWUUfPnjgIV1BeEDN2NrKVw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=hHmvxj)

### Semana 8: [Grabacion Semana 8](REEMPLAZAR_CON_LINK_REAL)

---

## Retrospectiva del Sprint 2

### Link: [Retrospectiva Sprint 2](https://miro.com/app/board/uXjVHUnG1SM=/)

---

## Velocidad del Sprint 2

### Gráfica de velocidad

<img width="1027" height="603" alt="image" src="https://github.com/user-attachments/assets/95214444-08f1-4368-9045-c0e8e89a69ef" />

### Reflexión sobre la estimación

Durante el Sprint 2 se planearon tres historias de usuario (HU03, HU04 y HU05), cada una con diferentes actividades distribuidas entre los integrantes del equipo. En general, la ejecución fue exitosa, ya que todas las tareas definidas se completaron de acuerdo con lo planificado. Además, la adecuada organización y distribución del trabajo permitió adelantar y completar en su totalidad la HU06, la cual estaba contemplada inicialmente para el siguiente sprint.

En cuanto a desviaciones, no se presentaron diferencias significativas entre lo planeado y lo ejecutado. Por el contrario, el equipo logró optimizar el tiempo disponible y avanzar en actividades futuras, especialmente en procesos relacionados con la identificación de ANRs, análisis de crashes y perfilamiento de la aplicación, los cuales se realizaron de manera eficiente y dentro de los objetivos establecidos.

Como acciones de mejora para el Sprint 3, se acordó mantener la estrategia actual de planeación y distribución de tareas, dado que ha demostrado ser efectiva para el cumplimiento de los objetivos. Adicionalmente, se propone continuar aprovechando la capacidad disponible del equipo para adelantar trabajo de iteraciones futuras cuando sea posible, con el fin de optimizar tiempos, reducir riesgos y fortalecer la estabilidad y rendimiento de la aplicación.

---

## Estrategia de Pruebas

- [Estrategia de Pruebas — Sprint 3](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Estrategia-de-Pruebas-Sprint-3)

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

<img width="800" height="700" alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/1784971e-e80f-4121-9d01-02dd114d5829" />
<br><br>


### Diagrama de componentes

<img width="800" height="580" alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/db986601-9a0c-48e8-82b3-8c80cfec8ec6" />
<br><br>

### Diagrama de clases — HU01 a HU08

<img width="800" alt="Diagrama de Clases" src="https://github.com/user-attachments/assets/e3377d4d-db10-4f8c-b82f-8c7900f031fb" />
<br><br>

El diagrama incluye las siguientes clases implementadas para los Sprints 1, 2 y 3:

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
| `AlbumRequest`   | name: String, cover: String, releaseDate: String, description: String, genre: String, recordLabel: String                                                                                                 |
| `TrackRequest`   | name: String, duration: String                                                                                                                                                                            |

---

## Micro-optimizaciones

### Herramientas utilizadas

| Herramienta      | Uso                                              |
|------------------|--------------------------------------------------|
| Android Lint     | Detección de código ineficiente y advertencias   |
| Android Profiler | Análisis de CPU, memoria y red en tiempo real    |

### Optimizaciones aplicadas

> _Agregar detalle de las micro-optimizaciones realizadas en el Sprint 3,
> por ejemplo: optimizaciones en el formulario de creación de álbum,
> validaciones eficientes en el ViewModel, manejo de estados de carga y error_

### Uso de coroutines para evitar ANRs

Todas las llamadas al backend se ejecutan en `Dispatchers.IO` mediante
`viewModelScope.launch`, garantizando que el hilo principal nunca se bloquea.
Para HU07 y HU08, las operaciones POST siguen el mismo patrón:

```kotlin
fun createAlbum(albumRequest: AlbumRequest) {
    viewModelScope.launch {
        _loading.value = true
        try {
            repository.createAlbum(albumRequest)
            _success.value = true
        } catch (e: Exception) {
            _error.value = e.message
        } finally {
            _loading.value = false
        }
    }
}
```

### Análisis de accesibilidad

> _Agregar reporte del análisis de accesibilidad realizado con TalkBack y
> el AccessibilityScanner de Google sobre las 8 historias de usuario_

---

## Reporte de Perfilamiento

Perfilamiento realizado con Android Profiler sobre las 8 historias de usuario
implementadas en dispositivos físicos.

### Dispositivos utilizados

| Dispositivo | Version Android | API Level |
|-------------|-----------------|-----------|
| _Agregar_   | _Agregar_       | _Agregar_ |
| _Agregar_   | _Agregar_       | _Agregar_ |
| _Agregar_   | _Agregar_       | _Agregar_ |

### Resultados por historia de usuario

#### HU01 — Catálogo de álbumes

> _Agregar captura del profiler y métricas_

#### HU02 — Detalle de álbum

> _Agregar captura del profiler y métricas_

#### HU03 — Listado de artistas

> _Agregar captura del profiler y métricas_

#### HU04 — Detalle de artista

> _Agregar captura del profiler y métricas_

#### HU05 — Listado de coleccionistas

> _Agregar captura del profiler y métricas_

#### HU06 — Detalle de coleccionista

> _Agregar captura del profiler y métricas_

#### HU07 — Crear un álbum

> _Agregar captura del profiler y métricas_

#### HU08 — Asociar tracks con un álbum

> _Agregar captura del profiler y métricas_

---

## Historias de Usuario implementadas en Sprint 3

### HU07 — Crear un álbum

**Endpoint:** `POST /albums`  
**Descripción:** Permite al coleccionista crear un nuevo álbum en el catálogo
enviando los datos del formulario al backend.

**Request:**
```bash
curl -X POST "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/albums" \
     -H "Accept: application/json" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Nuevo álbum",
       "cover": "https://example.com/cover.jpg",
       "releaseDate": "2024-01-01T00:00:00.000Z",
       "description": "Descripción del álbum",
       "genre": "Rock",
       "recordLabel": "Sony Music"
     }'
```

**Response — HTTP 201:**
```json
{
  "id": 200,
  "name": "Nuevo álbum",
  "cover": "https://example.com/cover.jpg",
  "releaseDate": "2024-01-01T00:00:00.000Z",
  "description": "Descripción del álbum",
  "genre": "Rock",
  "recordLabel": "Sony Music",
  "tracks": [],
  "performers": [],
  "comments": []
}
```

**Campos del body (request):**

| Campo         | Tipo   | Obligatorio | Descripcion                        |
|---------------|--------|:-----------:|------------------------------------|
| `name`        | String | Si          | Nombre del álbum                   |
| `cover`       | String | Si          | URL de la imagen de portada        |
| `releaseDate` | String ISO 8601 | Si | Fecha de lanzamiento          |
| `description` | String | Si          | Descripción del álbum              |
| `genre`       | String | Si          | Género musical                     |
| `recordLabel` | String | Si          | Sello discográfico                 |

---

### HU08 — Asociar tracks con un álbum

**Endpoint:** `POST /albums/{id}/tracks`  
**Descripción:** Permite al coleccionista agregar un nuevo track a un álbum
existente identificado por su id.

**Request:**
```bash
curl -X POST "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/albums/100/tracks" \
     -H "Accept: application/json" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Nueva canción",
       "duration": "4:32"
     }'
```

**Response — HTTP 201:**
```json
{
  "id": 300,
  "name": "Nueva canción",
  "duration": "4:32"
}
```

**Campos del body (request):**

| Campo      | Tipo   | Obligatorio | Descripcion                        |
|------------|--------|:-----------:|------------------------------------|
| `name`     | String | Si          | Nombre del track                   |
| `duration` | String | Si          | Duración en formato `"m:ss"`       |

---

## APK

> [Link APK](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/blob/main/app-debug.apk)