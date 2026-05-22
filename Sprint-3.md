## Objetivo del Sprint

Implementar HU07 y HU08: creación de álbum y asociación de tracks a un álbum.
Al finalizar este sprint se acumulan 8 historias de usuario implementadas,
completando el MVP de la aplicación Vinilos.

## Fechas

- **Inicio:** 11-Mayo-2026
- **Fin:** 24-Mayo-2026 (domingo 11:59 PM hora Colombia)

## Reuniones del Equipo

### Semana 7: [Grabacion Semana 7](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQAr72hqWntJT4L498jitNv6AWUUfPnjgIV1BeEDN2NrKVw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=hHmvxj)

### Semana 8: [Grabacion Semana 8](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQBT7qTf9wDcR5aTneqXNJwpAcAzms2IKZ0e2vvr03rWeTI?e=SK9mXj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

---

## Retrospectiva del Sprint 2

### Link: [Retrospectiva Sprint 2](https://miro.com/app/board/uXjVHUnG1SM=/)

---

## Velocidad del Sprint 2

### Gráfica de velocidad

<img width="1027" height="603" alt="image" src="https://github.com/user-attachments/assets/95214444-08f1-4368-9045-c0e8e89a69ef" />

### Reflexión sobre la estimación

<p align="justify">
Durante el Sprint 2 se planearon tres historias de usuario (HU03, HU04 y HU05), cada una con diferentes actividades distribuidas entre los integrantes del equipo. En general, la ejecución fue exitosa, ya que todas las tareas definidas se completaron de acuerdo con lo planificado. Además, la adecuada organización y distribución del trabajo permitió adelantar y completar en su totalidad la HU06, la cual estaba contemplada inicialmente para el siguiente sprint.
</p>

<p align="justify">
En cuanto a desviaciones, no se presentaron diferencias significativas entre lo planeado y lo ejecutado. Por el contrario, el equipo logró optimizar el tiempo disponible y avanzar en actividades futuras, especialmente en procesos relacionados con la identificación de ANRs, análisis de crashes y perfilamiento de la aplicación, los cuales se realizaron de manera eficiente y dentro de los objetivos establecidos.
</p>

<p align="justify">
Como acciones de mejora para el Sprint 3, se acordó mantener la estrategia actual de planeación y distribución de tareas, dado que ha demostrado ser efectiva para el cumplimiento de los objetivos. Adicionalmente, se propone continuar aprovechando la capacidad disponible del equipo para adelantar trabajo de iteraciones futuras cuando sea posible, con el fin de optimizar tiempos, reducir riesgos y fortalecer la estabilidad y rendimiento de la aplicación.
</p>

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

<img width="800" height="700" alt="Diagrama de Paquetes" src="https://github.com/user-attachments/assets/1784971e-e80f-4121-9d01-02dd114d5829" />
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

#### Micro-optimización: invalidación de caché HTTP tras mutaciones

| Categoría | Detalle |
|---|---|
| **Problema** | Al crear un álbum (POST `/albums`) o añadir un track (POST `/albums/{id}/tracks`), el caché HTTP de GET `/albums` seguía vigente 60 segundos. El usuario podía volver a la lista inmediatamente después y ver datos desactualizados porque OkHttp servía la respuesta cacheada. |
| **Solución 1 — `invalidateCache()` en `VinilosServiceAdapter`** | Se guardó una referencia al `Cache` de OkHttp en el `object` singleton y se expuso el método `invalidateCache()`, que llama a `Cache.evictAll()` para borrar todas las entradas. |
| **Solución 2 — lambda `onMutationSuccess` en `AlbumRepository`** | El repositorio recibe un lambda `onMutationSuccess: () -> Unit = {}` en su constructor. Lo ejecuta inmediatamente después de cada POST exitoso (`createAlbum`, `addTrack`), desencadenando la limpieza del caché. |
| **Solo tras éxito** | La invalidación ocurre únicamente si el servidor respondió con éxito. Un error de red o HTTP no limpia el caché innecesariamente. |
| **`VinilosServiceAdapter.kt`** | Agrega campo `httpCache` y método `fun invalidateCache()`. |
| **`AlbumRepository.kt`** | Constructor extendido con `onMutationSuccess`; llamada agregada en `createAlbum` y `addTrack`. |
| **`CreateAlbumFragment.kt` · `AddTrackFragment.kt`** | Pasan `VinilosServiceAdapter::invalidateCache` al construir el repositorio. |

---

#### Micro-optimización: `SingleLiveEvent` para errores y éxito

| Categoría | Detalle |
|---|---|
| **Problema** | `_albumCreated` y `_error` eran `MutableLiveData` estándar. Al rotar el dispositivo, el Fragment se re-suscribía y recibía el último valor emitido, causando que el mismo Toast de error o éxito apareciera de nuevo, o que `findNavController().popBackStack()` se llamara una segunda vez. |
| **Solución — `SingleLiveEvent<T>`** | Clase nueva que extiende `MutableLiveData<T>` y usa un `AtomicBoolean` pendiente. El valor se entrega exactamente una vez: el primer observer que llame a `compareAndSet(true, false)` lo consume; los observers posteriores (por rotación) no reciben nada. |
| **`isLoading` no cambia** | El estado de carga sigue siendo `MutableLiveData<Boolean>` porque re-emitirlo en cada suscripción es correcto: el botón y la barra de progreso deben reflejar el estado actual, no ignorarlo. |
| **`util/SingleLiveEvent.kt`** | Clase nueva en el paquete `com.misw.vinilos.util`. |
| **`CreateAlbumViewModel.kt` · `AddTrackViewModel.kt`** | `_albumCreated`, `_trackAdded` y `_error` cambian de `MutableLiveData` a `SingleLiveEvent`. |

---

#### Micro-optimización: `HttpErrorMapper` — mensajes de error amigables

| Categoría | Detalle |
|---|---|
| **Problema** | Los ViewModels publicaban `e.message` directamente. Retrofit expone texto técnico como `"HTTP 400 "` (sin descripción), `"Unable to resolve host..."` o `"timeout"` — mensajes que el usuario final no puede interpretar ni actuar sobre ellos. |
| **Solución — `HttpErrorMapper.toUserMessage(e)`** | Objeto singleton con una función que examina el tipo de excepción y el código HTTP y devuelve un mensaje en español orientado al usuario: 400 → datos inválidos, 404 → recurso no encontrado, 500/503 → error de servidor, `UnknownHostException`/`ConnectException` → sin conexión, `SocketTimeoutException` → solicitud tardó demasiado, cualquier otro → error inesperado. |
| **Sin dependencia de `Context`** | Los mensajes están en el mapper, no en recursos de strings, para no acoplar el ViewModel a Android. Esto facilita el testing unitario sin Robolectric. |
| **`util/HttpErrorMapper.kt`** | Clase nueva en el paquete `com.misw.vinilos.util`. |
| **`CreateAlbumViewModel.kt` · `AddTrackViewModel.kt`** | Reemplazan `_error.value = e.message` por `_error.value = HttpErrorMapper.toUserMessage(e)`. |
| **`CreateAlbumViewModelTest.kt` · `AddTrackViewModelTest.kt`** | Se actualiza el valor esperado en los tests de error: de `"sin conexión"` a `"Ocurrió un error inesperado."`, reflejando que `IllegalStateException` cae en la rama `else` del mapper. |

---

#### Micro-optimización: validación de URL en el campo cover

| Categoría | Detalle |
|---|---|
| **Problema** | El campo `etAlbumCover` solo verificaba que no estuviera vacío. Texto como `"foto"` o `"portada"` pasaba la validación local pero el servidor lo rechazaba con un error HTTP opaco, sin ningún feedback claro al usuario sobre qué campo era incorrecto. |
| **Solución** | `validateForm()` verifica que la URL comience con `http://` o `https://` antes de habilitar el envío. El error se muestra directamente en `tilAlbumCover.error` con el mensaje `"La URL debe comenzar con http:// o https://"`. |
| **Solo validación de prefijo** | No se usa `Patterns.WEB_URL` ni parseo completo de URI para no rechazar URLs válidas pero no convencionales (puertos, rutas con parámetros, etc.). El servidor es la fuente de verdad para la validez del recurso. |
| **`CreateAlbumFragment.kt`** | La rama `else` de la validación del cover se subdivide en: vacío → campo obligatorio, sin prefijo http(s) → URL inválida, correcto → limpia el error. |
| **`strings.xml`** | Agrega el recurso `create_album_cover_invalid_url`. |

### Uso de coroutines para evitar ANRs

<p align="justify">
Todas las llamadas al backend se ejecutan en <code>Dispatchers.IO</code> mediante
<code>viewModelScope.launch</code>, garantizando que el hilo principal nunca se bloquea.
Para HU07 y HU08, las operaciones POST siguen el mismo patrón:
</p>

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

<p align="justify">
Perfilamiento realizado con Android Profiler sobre las 8 historias de usuario
implementadas en dispositivos físicos.
</p>

### Dispositivos utilizados

| Dispositivo                    | Version Android | API Level |
|--------------------------------|-----------------|-----------|
| Xiaomi Redmi Note 8            | Android 10      | API 29    |
| Samsung SM-A057M (Galaxy A05s) | Android 14      | API 34    |
| Emulador Android Studio        | Android 7.0     | API 24    |

### Resultados por historia de usuario

#### HU01 — Catálogo de álbumes

- [Perfilamiento-HU01](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Perfilamiento-HU01)

#### HU02 — Detalle de álbum

- [Perfilamiento-HU02](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Perfilamiento-HU02)

#### HU03 — Listado de artistas

- [Perfilamiento-HU03](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Perfilamiento-HU03)

#### HU04 — Detalle de artista

- [Perfilamiento-HU04](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Perfilamiento-HU04)

#### HU05 — Listado de coleccionistas

- [Perfilamiento-HU05](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Perfilamiento-HU05)

#### HU06 — Detalle de coleccionista

- [Perfilamiento-HU06](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Perfilamiento-HU06)

#### HU07 — Crear un álbum

- [Perfilamiento-HU07](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Perfilamiento-HU07)

#### HU08 — Asociar tracks con un álbum

- [Perfilamiento-HU08](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Perfilamiento-HU08)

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

| Campo         | Tipo            | Obligatorio | Descripcion                  |
|---------------|-----------------|:-----------:|------------------------------|
| `name`        | String          | Si          | Nombre del álbum             |
| `cover`       | String          | Si          | URL de la imagen de portada  |
| `releaseDate` | String ISO 8601 | Si          | Fecha de lanzamiento         |
| `description` | String          | Si          | Descripción del álbum        |
| `genre`       | String          | Si          | Género musical               |
| `recordLabel` | String          | Si          | Sello discográfico           |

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