## HU07 — Crear un álbum

## Dispositivo 1

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/45668aee-bd0d-4ed5-8eac-e26c17ed0de5" />


**Duración de la sesión:** 89.83 segundos — cubre el arranque en el catálogo
de álbumes, la navegación al formulario de creación, el llenado de todos los
campos (nombre, portada, género, sello, descripción, fecha), la selección del
género con el dropdown Material, el envío del POST y el regreso exitoso al
catálogo con el nuevo álbum visible.

#### Cronología de threads y eventos clave

| Tiempo            | Thread / Evento                                             | Significado                                                                    |
|-------------------|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| t=0.01s           | Main thread, Runtime workers, JIT                           | Arranque del runtime Kotlin                                                    |
| t=0.05s           | Studio:Agent, RenderThread                                  | Profiler conectado + renderizado inicial                                       |
| t=0.07s           | OkHttp x3, glide-active, glide-disk-cache, glide-source x2  | Llamadas HTTP al catálogo + descarga de portadas simultáneas                   |
| t=0.83s — 0.85s   | CPU session event (4 snapshots en 20ms)                     | Pico de arranque — deserialización JSON del catálogo                           |
| t=3.02s — 3.22s   | glide-source x2                                             | Segunda tanda de descarga de portadas al hacer scroll                          |
| t=6.79s — 7.33s   | CPU session event                                           | Inflado del `CreateAlbumFragment` — formulario comenzando a renderizarse       |
| t=6.83s           | hwuiTask x2                                                 | Hardware UI rendering activo — formulario comenzando a renderizarse en GPU     |
| t=2.77s — 3.26s   | CPU session events (múltiples)                              | Llenado activo de campos — input del teclado procesado                         |
| t=58.41s          | OkHttp (nueva instancia)                                    | Petición HTTP del POST `/albums` iniciada                                      |
| t=70.22s — 70.31s | CPU session event                                           | POST completado — respuesta del backend procesada                              |
| t=70.63s          | pool-2-thread, glide-source x2                              | **Coroutine del POST completada** + Glide recargando catálogo con nuevo álbum  |
| t=89.41s — 89.47s | CPU session event (6 snapshots en 60ms)                     | Regreso al catálogo + DiffUtil actualizando el listado                         |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                                    |
|-----------------------|---------|------------------------------------------------------------------------|
| `om.misw.vinilos`     | 51      | Hilo principal — UI, validación del formulario                         |
| `Runtime worker`      | 8       | Coroutines de Kotlin — fetch del catálogo y POST del nuevo álbum       |
| `Jit thread pool`     | 23      | Compilación JIT del código del formulario al cargarse por primera vez  |
| `Binder`              | 11      | Comunicación IPC con el sistema Android                                |
| `RenderThread`        | 23      | Renderizado del formulario y del catálogo                              |
| `hwuiTask`            | 2       | GPU rendering activo desde t=6.83s                                     |
| `OkHttp TaskRunner`   | 4       | Llamadas HTTP: GET catálogo + POST álbum                               |
| `glide-source-thread` | 10      | **10 instancias** — descarga de portadas en múltiples rondas           |
| `pool-2-thread`       | 1       | Coroutine del POST `/albums` — aparece en t=70.63s al completarse      |

**`pool-2-thread` en t=70.63s** — la coroutine del `CreateAlbumViewModel`
que ejecuta el POST es explícitamente visible como un nuevo thread, confirmando
que el envío asíncrono funciona correctamente y no bloquea el hilo principal.

#### Picos de CPU

| Tiempo              | Causa                                                                         |
|---------------------|-------------------------------------------------------------------------------|
| t=0.83s — t=0.85s   | Arranque — deserialización JSON del catálogo (4 snapshots en 20ms)            |
| t=6.79s — t=7.33s   | Inflado del `CreateAlbumFragment`                                             |
| t=70.22s — t=70.31s | POST completado + procesamiento de la respuesta 201 del backend               |
| t=89.41s — t=89.47s | Regreso al catálogo + renderizado con nuevo álbum (6 snapshots en 60ms)       |

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/179990e2-9bde-441d-99a5-66ee8ed131ac" />


**Duración de la sesión:** 98.35 segundos.

#### Resumen de allocations — fase HU07

| Métrica                   | Valor  |
|---------------------------|--------|
| Allocations registradas   | 418    |
| Deallocations registradas | 379    |
| Objetos netos retenidos   | 39     |
| Net retention ratio       | 9.3%   |

#### Cronología de allocations — HU07

| Segundo     | Allocations | Fase                                                                                   |
|-------------|-------------|----------------------------------------------------------------------------------------|
| t=2s        | 23          | Inicialización del sistema Android — clases de seguridad y red                        |
| t=3s        | 50          | **Pico inicial** — Gson TypeAdapters, OkHttp, TLS (`OpenSSLX509CertificateFactory`)   |
| t=4s        | 46          | `ShapePath`, Glide, Material components del formulario                                |
| t=5s — 6s   | 17–11       | `CreateAlbumFragment` cargando — `DropdownMenuEndIconDelegate`, `MaterialButtonHelper` |
| t=9s — 11s  | 6–6         | `CreateAlbumFragment` activo, `TextAppearanceConfig`, `FragmentAnim`                  |
| t=14s — 16s | 5–4         | `IIntResultCallback` — teclado virtual interactuando con campos                       |
| t=41s       | 5           | `DatePicker.ValidationCallback` — interacción con el selector de fecha                |
| t=44s       | 45          | **Pico máximo previo al POST** — `Animation`, `CollapsingTextHelper`, Material UI     |
| t=45s       | 24          | Continuación — `CompletionInfo`, validaciones finales del formulario                  |
| t=71s — 72s | 5–5         | **POST ejecutado** — `Boxing`, `JsonWriter`, `okhttp3.Cache.Entry`                    |
| t=73s       | 14          | Respuesta procesada — `RecyclerView.RecycledViewPool`, `DiffUtil.Callback`, Glide     |
| t=74s       | 4           | Catálogo actualizado — `DiffUtil.Callback`, `GlideExecutor`, `FactoryPools`           |

#### Clases clave allocadas en HU07 — Dispositivo 1

| Clase                                                                 | Tiempo   | Significado                                                                  |
|-----------------------------------------------------------------------|----------|------------------------------------------------------------------------------|
| `com.android.org.conscrypt.OpenSSLX509CertificateFactory`             | t=5.79s  | Validación del certificado TLS del backend al iniciar OkHttp                 |
| `com.google.android.material.shape.ShapePath`                         | t=6.40s  | Forma de los campos del formulario (bordes redondeados Material)             |
| `com.misw.vinilos.ui.createalbum.CreateAlbumFragment`                 | t=9.13s  | Fragment del formulario de creación instanciado en memoria                   |
| `com.google.android.material.resources.TextAppearanceConfig`          | t=9.72s  | Configuración tipográfica de los labels de los campos                        |
| `com.google.android.material.textfield.DropdownMenuEndIconDelegate`   | t=10.16s | Icono del dropdown de género musical                                         |
| `com.google.android.material.button.MaterialButtonHelper`             | t=10.70s | Botones Guardar y Cancelar del formulario                                    |
| `androidx.fragment.app.FragmentAnim`                                  | t=11.15s | Animación de entrada del Fragment del formulario                             |
| `android.widget.DatePicker.ValidationCallback`                        | t=41.58s | Validación del campo de fecha de lanzamiento del álbum                       |
| `android.view.animation.Animation`                                    | t=44.82s | Animaciones de los componentes Material durante el llenado                   |
| `com.google.android.material.internal.CollapsingTextHelper`           | t=45.51s | Helper del texto colapsable en los `TextInputLayout`                         |
| `kotlin.coroutines.jvm.internal.Boxing`                               | t=71.76s | Coroutine del `CreateAlbumViewModel` ejecutando el POST asíncrono            |
| `com.google.gson.stream.JsonWriter`                                   | t=71.90s | Gson serializando el body del POST `/albums`                                 |
| `okhttp3.Cache.Entry`                                                 | t=71.99s | OkHttp cacheando la respuesta 201 del backend                                |
| `com.android.org.conscrypt.NativeCrypto`                              | t=72.18s | Criptografía nativa para la conexión TLS al backend                          |
| `com.google.android.material.textfield.TextInputLayout.SavedState.1`  | t=72.80s | Estado guardado del formulario al finalizar                                  |
| `okhttp3.Cache.RealCacheRequest.1`                                    | t=73.52s | OkHttp cacheando la nueva versión del catálogo con el álbum creado           |
| `androidx.recyclerview.widget.DiffUtil.Callback`                      | t=74.24s | DiffUtil actualizando el RecyclerView del catálogo con el nuevo álbum        |

---

### Conclusión HU07

- **Tiempo hasta formulario visible:** ~7.33 segundos — hwuiTask activo desde t=6.83s.
- **`CreateAlbumFragment` allocado en t=9.13s** — el Fragment se instancia
  correctamente y permanece en memoria durante toda la sesión de llenado.
- **10 instancias de `glide-source-thread`** — el dispositivo descarga portadas
  en múltiples rondas, incluyendo la recarga tras la creación exitosa del álbum.
- **`pool-2-thread` en t=70.63s** confirma que el POST asíncrono al endpoint
  `/albums` se ejecutó en un thread separado sin bloquear el hilo principal.
- **`JsonWriter` en t=71.90s** — Gson serializó el objeto `AlbumRequest`
  correctamente antes de enviarlo via OkHttp.
- **`DiffUtil.Callback` en t=74.24s** — el catálogo se actualizó de forma
  diferencial tras recibir la confirmación del backend.
- **Sin memory leaks ni ANR.** Los 39 objetos retenidos corresponden al
  estado del formulario activo durante el llenado.

---

## Dispositivo 2

### Live View

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/ca6d6c2a-fac6-45e1-bb2e-0e1258608bc1" />


**Duración de la sesión:** 43.42 segundos — cubre el arranque en el catálogo
de álbumes, la navegación al formulario de creación, el llenado de todos los
campos, la validación de URL de portada, la selección del género con el
dropdown Material, el envío del POST y el regreso exitoso al catálogo con
el nuevo álbum visible.

#### Cronología de threads y eventos clave

| Tiempo            | Thread / Evento                          | Significado                                                                         |
|-------------------|------------------------------------------|-------------------------------------------------------------------------------------|
| t=0.01s           | Main thread, JIT, HeapTaskDaemon         | Arranque del runtime Samsung                                                        |
| t=0.70s           | Studio:Agent, RenderThread, hwuiTask x2  | Profiler conectado + GPU rendering activo desde el inicio                           |
| t=0.70s           | OkHttp x2, Okio Watchdog                 | Primeras llamadas HTTP — carga del catálogo antes de navegar al formulario          |
| t=0.71s           | glide-active, glide-disk-cache, glide-source x2 | Glide cargando portadas del catálogo                                         |
| t=1.64s — 1.97s   | CPU session event (5 snapshots en 330ms) | Pico denso — deserialización JSON del catálogo + inflado del formulario            |
| t=2.18s           | CPU estabilización                       | Formulario `CreateAlbumFragment` completamente visible                              |
| t=3.75s — 3.84s   | CPU session event                        | Primer campo interactuado — teclado virtual desplegado                             |
| t=11.20s — 12.47s | CPU session event (múltiples)            | Llenado activo de campos — `RemoteInputConnectionImpl` procesando input            |
| t=14.30s — 14.66s | CPU session event (8 snapshots en 360ms) | Pico sostenido — apertura del dropdown de género                                   |
| t=40.04s — 40.07s | CPU session event + estabilización       | POST `/albums` completado — regreso al catálogo con nuevo álbum                    |
| t=40.37s          | glide-source x2, OkHttp                  | Glide recargando portadas del catálogo actualizado                                  |

#### Threads relevantes observados

| Thread                | Eventos | Rol                                                                    |
|-----------------------|---------|------------------------------------------------------------------------|
| `om.misw.vinilos`     | 47      | Hilo principal — UI, validación del formulario y coordinación          |
| `Jit thread pool`     | 23      | Compilación JIT del código del formulario al cargarse por primera vez  |
| `RenderThread`        | 37      | **37 eventos** — el mayor de todos los análisis del proyecto; refleja la complejidad del formulario con múltiples `TextInputLayout`, `MaterialAutoCompleteTextView` y animaciones de validación |
| `hwuiTask`            | 4       | GPU rendering del formulario activo desde t=0.70s                      |
| `Studio:Socket`       | 17      | Canal de comunicación con el profiler                                  |
| `OkHttp TaskRunner`   | 4       | Llamadas HTTP: GET catálogo + POST creación de álbum                   |
| `glide-source-thread` | 4       | Descarga de portadas — catálogo inicial + recarga post-creación        |
| `Thread-`             | 4       | Threads auxiliares del firmware Samsung                                |

**RenderThread con 37 eventos** es el valor más alto de todos los análisis
del proyecto. El formulario contiene 6 `TextInputLayout`, 1
`MaterialAutoCompleteTextView`, 1 `DatePicker` y 2 `MaterialButton`,
generando una carga de composición GPU considerablemente mayor que cualquier
pantalla de consulta.

#### Picos de CPU

| Tiempo              | Causa                                                                          |
|---------------------|--------------------------------------------------------------------------------|
| t=1.64s — t=1.97s   | Deserialización JSON del catálogo + inflado del `CreateAlbumFragment`          |
| t=14.30s — t=14.66s | Apertura del dropdown de género — 8 snapshots en 360ms                        |
| t=40.04s — t=40.07s | POST exitoso + NavigationComponent regresando al catálogo + `DiffUtil`        |

---

### Memory (Java/Kotlin Allocations)

<img width="852" height="301" alt="image" src="https://github.com/user-attachments/assets/f91c8c32-c527-4c1c-a7b6-1ec7279cbe21" />


**Duración de la sesión:** 109.58 segundos — la sesión más larga del proyecto,
capturando el flujo completo: carga del formulario, llenado campo por campo
con teclado virtual, selección de género, selección de fecha, validación,
envío y confirmación.

#### Resumen de allocations — fase HU07

| Métrica                   | Valor  |
|---------------------------|--------|
| Allocations registradas   | 837    |
| Deallocations registradas | 755    |
| Objetos netos retenidos   | 82     |
| Net retention ratio       | 9.8%   |

**837 allocations vs 418 del Dispositivo 1** — el Samsung genera más
allocations por el mayor número de componentes del firmware Samsung
(`RemoteInputConnectionImpl`, `SemBaseInputConnectionUtil`,
`InputMethodManager`), pero la lógica de negocio es idéntica. El ratio de
9.8% es consistente con el 9.3% del Dispositivo 1 para esta misma HU.
No se detectaron memory leaks.

#### Cronología de allocations — HU07

| Segundo       | Allocations | Fase                                                                                  |
|---------------|-------------|---------------------------------------------------------------------------------------|
| t=3s          | 17          | Inicialización del sistema Samsung — clases ICU, seguridad de red                    |
| t=4s          | 48          | **Pico inicial** — OkHttp + Gson TypeAdapters + `ListAdapter` del catálogo + Glide   |
| t=5s          | 33          | Carga del catálogo + TLS (`OpenSSLX509CertificateFactory`)                            |
| t=6s — 9s     | 36–26       | Navegación al formulario — `CreateAlbumFragment`, `TextInputLayout` x6 inflados      |
| t=10s         | 23          | `MaterialAutoCompleteTextView`, `MaterialButtonHelper`, `DropdownMenuEndIconDelegate` |
| t=11s         | 14          | `RemoteInputConnectionImpl` — teclado virtual conectado al primer campo              |
| t=12s         | 20          | `InsetsAnimationControlImpl` — animación del teclado subiendo y bajando              |
| t=13s — 21s   | 1–4         | Llenado pausado de campos — allocations mínimas por caracter tecleado                |
| t=22s — 28s   | 4–6         | `RemoteInputConnectionImpl` activo — llenado de campos de texto                      |
| t=29s         | 6           | `DatePicker.ValidationCallback` — interacción con el selector de fecha               |
| t=30s — 34s   | 16–35       | **Segundo pico** — `Fragment`, `NavigationBarItemView`, `ValueAnimator`              |
| t=50s         | 3           | `CreateAlbumFragment` activo + `TextInputLayout` guardando estado                    |
| t=83s — 84s   | 41–53       | **Pico máximo** — POST completado: `okhttp3.Cache.RealCacheRequest`, `DiffUtil.Callback`, Glide recargando |
| t=105s — 106s | 7–10        | `TextInputLayout.SavedState` + `MaterialCardViewHelper` + `DiffUtil.Callback`        |

#### Clases clave allocadas en HU07 — Dispositivo 2

| Clase                                                                   | Tiempo    | Significado                                                                  |
|-------------------------------------------------------------------------|-----------|------------------------------------------------------------------------------|
| `androidx.recyclerview.widget.ListAdapter`                              | t=3.99s   | Adapter del catálogo inicializado antes de navegar al formulario             |
| `com.google.android.material.textfield.DropdownMenuEndIconDelegate`     | t=9.88s   | Componente del dropdown de género (`MaterialAutoCompleteTextView`)           |
| `com.google.android.material.textfield.MaterialAutoCompleteTextView.1`  | t=10.22s  | Campo de selección de género musical con opciones predefinidas               |
| `com.google.android.material.button.MaterialButtonHelper`               | t=10.54s  | Botones Guardar y Cancelar del formulario                                    |
| `android.widget.ProgressBar.CircleAnimationCallback`                    | t=10.94s  | ProgressBar circular durante el envío del formulario                         |
| `android.view.inputmethod.RemoteInputConnectionImpl`                    | t=11.93s  | Conexión del teclado virtual con los campos de texto del formulario          |
| `android.view.InsetsAnimationControlImpl`                               | t=12.12s  | Animación del inset del teclado al aparecer y desaparecer                    |
| `android.view.inputmethod.SemBaseInputConnectionUtil`                   | t=12.28s  | Implementación Samsung del input del teclado                                 |
| `android.widget.DatePicker.ValidationCallback`                          | t=29.15s  | Validación del campo de fecha de lanzamiento del álbum                       |
| `com.misw.vinilos.ui.createalbum.CreateAlbumFragment`                   | t=50.27s  | Fragment del formulario — persistente durante toda la sesión de llenado      |
| `com.google.android.material.textfield.TextInputLayout`                 | t=50.83s  | Layout contenedor de los campos con validación visual                        |
| `android.view.inputmethod.InputMethodManager`                           | t=45.80s  | Gestor del teclado virtual — Samsung lo instancia explícitamente             |
| `kotlin.coroutines.jvm.internal.Boxing`                                 | t=104.31s | Coroutine del `CreateAlbumViewModel` ejecutando el POST asíncrono            |
| `okio.ByteString.Companion`                                             | t=104.41s | Okio serializando el body del POST `/albums`                                 |
| `okhttp3.Cache.RealCacheRequest.1`                                      | t=105.98s | OkHttp cacheando la respuesta 201 del backend                                |
| `okhttp3.internal.http1.Http1ExchangeCodec.AbstractSource`              | t=106.02s | OkHttp procesando el stream de respuesta del POST                            |
| `androidx.recyclerview.widget.DiffUtil.Callback`                        | t=106.37s | DiffUtil actualizando el catálogo con el nuevo álbum creado                  |
| `com.samsung.android.knox.custom.CustomDeviceManagerProxy`              | t=104.84s | Clase exclusiva Samsung — inicializada durante el POST de red                |

---

### Conclusión HU07

- **Tiempo hasta formulario visible:** ~2.18 segundos — hwuiTask activo desde t=0.70s, **5.15 segundos más rápido que el Dispositivo 1**.
- **RenderThread con 37 eventos** — la pantalla de creación de álbum es la
  más compleja de renderizar en todo el proyecto, con 6 campos de texto con
  validación, dropdown animado y selector de fecha.
- **CPU sostenido en t=14.30s — 14.66s** — la apertura del dropdown de género
  genera 8 snapshots en 360ms, la ráfaga de CPU más intensa del formulario.
- **`RemoteInputConnectionImpl`** activo desde t=11.93s hasta t=45.80s —
  el teclado virtual estuvo conectado más de 30 segundos, confirmando que
  el flujo de llenado fue completo.
- **POST confirmado:** `kotlin.coroutines.jvm.internal.Boxing` en t=104.31s
  y `okhttp3.Cache.RealCacheRequest.1` en t=105.98s confirman que el POST
  al endpoint `/albums` se ejecutó y la respuesta fue procesada y cacheada.
- **`DiffUtil.Callback`** en t=106.37s — el catálogo se actualizó con el
  nuevo álbum de forma diferencial.
- **Sin memory leaks ni ANR.** Los 82 objetos retenidos corresponden al
  estado del formulario activo durante el llenado.
