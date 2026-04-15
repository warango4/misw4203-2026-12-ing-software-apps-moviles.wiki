## Objetivo del Sprint

Implementar HU01 y HU02: catalogo de albumes y detalle de album.

## Fechas

- **Inicio:** 13-Abril-2026
- **Fin:** 26-Abril-2026 (domingo 11:59 PM hora Colombia)

## Reuniones del Equipo

### Semana 3: [Grabacion Semana 3](REEMPLAZAR_CON_LINK_REAL)

### Semana 4: [Grabacion Semana 4](REEMPLAZAR_CON_LINK_REAL)

---

## Retrospectiva del Inception

> _Agregar texto de retrospectiva aquí_

---

## Estrategia de Pruebas

- [Estrategia de Pruebas — Sprint 1](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Estrategia-de-Pruebas-Sprint-1)

### Enfoque

Las pruebas del Sprint 1 se enfocan en pruebas E2E manuales y automatizadas
sobre las historias de usuario HU01 y HU02, implementadas con Espresso.

### Tipos de prueba

| Tipo             | Herramienta | Alcance               |
|------------------|-------------|-----------------------|
| E2E automatizada | Espresso    | HU01, HU02            |
| Manual           | Dispositivo / Emulador | HU01, HU02 |

### Inventario de casos de prueba

#### HU01 — Consultar catálogo de álbumes

| ID    | Descripcion                                              | Resultado esperado                              |
|-------|----------------------------------------------------------|-------------------------------------------------|
| TC001 | Acceder al catálogo desde la pantalla principal          | Se muestra el listado de álbumes                |
| TC002 | El listado muestra carátula, nombre y género de cada álbum | Cada ítem contiene los tres campos visibles   |
| TC003 | Click en un álbum navega al detalle                      | Se abre la pantalla de detalle del álbum        |
| TC004 | El listado tiene al menos un elemento                    | RecyclerView con mínimo 1 ítem                  |

#### HU02 — Consultar información detallada de un álbum

| ID    | Descripcion                                              | Resultado esperado                              |
|-------|----------------------------------------------------------|-------------------------------------------------|
| TC005 | Acceder al detalle desde el catálogo                     | Se muestra la pantalla de detalle               |
| TC006 | El detalle muestra carátula, nombre, fecha, descripción, género y sello | Todos los campos son visibles      |
| TC007 | El detalle muestra el listado de tracks con nombre y duración | Sección de tracks visible con datos        |
| TC008 | El botón de regresar vuelve al catálogo de álbumes       | Se navega de regreso al listado                 |

### Reporte de defectos

> _Agregar issues de defectos encontrados aquí — enlazar a los issues de GitHub_

---

## Diseño Arquitectónico

### Descripción general

La aplicación implementa el patrón **MVVM** (Model-View-ViewModel) con las
capas **Repository** y **Service Adapter**.

Las capas son:

- **UI** — Fragments y Activities. Observan LiveData del ViewModel. Sin lógica
  de negocio.
- **ViewModel** — Expone estado a la UI mediante LiveData. Llama al Repository
  usando coroutines.
- **Repository** — Única fuente de verdad. Decide si los datos vienen de red o
  caché local.
- **Network / Service Adapter** — Implementa las llamadas HTTP al backend
  usando Retrofit.
- **Model** — Clases de datos Kotlin que representan las entidades del dominio.

### Stack tecnológico

| Componente        | Tecnología                          |
|-------------------|-------------------------------------|
| Lenguaje          | Kotlin                              |
| Arquitectura      | MVVM + Repository + Service Adapter |
| Asincronismo      | Kotlin Coroutines                   |
| Navegación        | Jetpack Navigation Component        |
| Pruebas E2E       | Espresso                            |
| Pruebas unitarias | JUnit 4 + Robolectric               |
| Backend           | https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com/albums |

### Diagrama de paquetes

<img width="800" alt="Diagrama de Paquetes" src="https://github.com/user-attachments/assets/05fd1ed5-a4af-43c4-8073-d6911590fdd1" />

<br><br>


### Diagrama de componentes

> _Agregar imagen del diagrama de componentes aquí_

### Diagrama de clases — HU01 y HU02

<img width="800" alt="Diagrama de Clases" src="https://github.com/user-attachments/assets/e3377d4d-db10-4f8c-b82f-8c7900f031fb" />

<br><br>


El diagrama incluye las siguientes clases implementadas para el Sprint 1:

**Modelos de dominio (`data.models`):**

| Clase          | Atributos principales                                                                 |
|----------------|---------------------------------------------------------------------------------------|
| `Album`        | id: Int, name: String, cover: String, genre: String, description: String?, recordLabel: String?, releaseDate: String?, tracks: List\<Track\>?, performers: List\<Performer\>?, comments: List\<Comment\>? |
| `Track`        | id: Int, name: String, duration: String                                               |
| `Performer`    | id: Int, name: String, image: String, description: String, birthDate: String?, creationDate: String?, albums: List\<Album\>?, musicians: List\<Performer\>?, performerPrizes: List\<PerformerPrize\>? |
| `Comment`      | id: Int, description: String, rating: Int                                             |
| `PerformerPrize` | id: Int, premiationDate: String, prize: Prize                                       |
| `Prize`        | id: Int, name: String, description: String, organization: String                      |
| `Collector`    | id: Int, name: String, telephone: String, email: String                               |

---

## Historias de Usuario implementadas en Sprint 1

### HU01 — Consultar catálogo de álbumes

**Endpoint:** `GET /albums`  
**Descripción:** Lista todos los álbumes disponibles mostrando carátula, nombre
y género musical.

**Request:**
```bash
curl -X GET "https://back-vynils-heroku.herokuapp.com/albums" \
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
curl -X GET "https://back-vynils-heroku.herokuapp.com/albums/100" \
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

## APK

> _Agregar enlace al APK aquí_

