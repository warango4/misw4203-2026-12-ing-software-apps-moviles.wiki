## Objetivo del Sprint

Implementar HU01 y HU02: catalogo de albumes y detalle de album.

## Fechas

- **Inicio:** 13-Abril-2026
- **Fin:** 26-Abril-2026 (domingo 11:59 PM hora Colombia)

## Reuniones del Equipo

### Semana 3: [Grabacion Semana 3](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQCMv-iDc1xTQb9JN_0McVdHAQp8O8rbTeEMpQkhjF3yV2Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=1dDi1W)

### Semana 4: [Grabacion Semana 4](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQD88qysan-YTqFiITvnKOUYAUVhOZTsIfEf1QbsfhJw-g8?e=2HbqVX&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

---

## Retrospectiva del Inception

### Link: [Retrospectiva](https://uniandes-my.sharepoint.com/:b:/g/personal/w_arangoc_uniandes_edu_co/IQCTaB7ifCbzQKDbPABQp5DmATdQT0cHzkeJ9Q3rChulyQ4?e=eL8viQ)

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

<img width="790" height="621" alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/db986601-9a0c-48e8-82b3-8c80cfec8ec6" />
<br><br>

### Diagrama de clases — HU01 y HU02

<img width="800" alt="Diagrama de Clases" src="https://github.com/user-attachments/assets/e3377d4d-db10-4f8c-b82f-8c7900f031fb" />
<br><br>

El diagrama incluye las siguientes clases implementadas para el Sprint 1:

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

---

## Historias de Usuario implementadas en Sprint 1

### HU01 — Consultar catálogo de álbumes

**Endpoint:** `GET /albums`  
**Descripción:** Lista todos los álbumes disponibles mostrando carátula, nombre
y género musical.

**Request:**
```bash
curl -X GET "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/albums" \
     -H "Accept: application/json"
```

**Response:**
```json
[
  {
    "id": 100,
    "name": "Buscando América",
    "cover": "https://i.pinimg.com/564x/aa/5f/ed/aa5fed7fac61cc8f41d1e79db917a7cd.jpg",
    "releaseDate": "1984-08-01T00:00:00.000Z",
    "description": "Buscando América es el primer álbum de la banda de Rubén Blades...",
    "genre": "Salsa",
    "recordLabel": "Elektra"
  }
]
```

---

### HU02 — Consultar información detallada de un álbum

**Endpoint:** `GET /albums/{id}`  
**Descripción:** Retorna el detalle completo del álbum incluyendo tracks,
performers y comentarios.

**Request:**
```bash
curl -X GET "https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/albums/100" \
     -H "Accept: application/json"
```

**Response:**
```json
{
  "id": 100,
  "name": "Buscando América",
  "cover": "https://i.pinimg.com/564x/...",
  "releaseDate": "1984-08-01T00:00:00.000Z",
  "description": "Buscando América es el primer álbum de la banda de Rubén Blades...",
  "genre": "Salsa",
  "recordLabel": "Elektra",
  "tracks": [
    {
      "id": 101,
      "name": "Decisiones",
      "duration": "5:05"
    }
  ],
  "performers": [
    {
      "id": 100,
      "name": "Rubén Blades Bellido de Luna",
      "image": "https://upload.wikimedia.org/...",
      "description": "Es un cantante, compositor, músico, actor...",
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

| Campo          | Musician         | Band             |
|----------------|------------------|------------------|
| `id`           | Int              | Int              |
| `name`         | String           | String           |
| `image`        | String (URL)     | String (URL)     |
| `description`  | String           | String           |
| `birthDate`    | String ISO 8601  | No existe        |
| `creationDate` | No existe        | String ISO 8601  |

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

| Campo              | Musician        | Band            |
|--------------------|-----------------|-----------------|
| `birthDate`        | String ISO 8601 | No existe       |
| `creationDate`     | No existe       | String ISO 8601 |
| `albums`           | Si              | Si              |
| `performerPrizes`  | Si              | Si              |
| `musicians`        | No existe       | Si              |

---

## APK

> [Link APK](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/blob/main/app-debug.apk)