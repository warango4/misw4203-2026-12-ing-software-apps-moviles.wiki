# Estrategia de Pruebas — Sprint 3

## 1. Objetivo

Verificar el correcto funcionamiento de las historias de usuario HU07 y HU08
mediante pruebas E2E automatizadas con Espresso y pruebas manuales sobre
dispositivos y emuladores Android.

Referenciar [archivo](https://uniandes-my.sharepoint.com/:w:/g/personal/w_arangoc_uniandes_edu_co/IQBkK3_4auKkTICmOpQo-hTdAdNjsDiuFMQgSYGoIKiR1r4?e=lkd4Q6) con estrategia de pruebas detallada para más información

---

## 2. Alcance

| HU   | Nombre                      | Tipo de prueba                                              |
|------|-----------------------------|-------------------------------------------------------------|
| HU07 | Crear un álbum              | E2E automatizada + manual + monkey + pruebas de exploración |
| HU08 | Asociar tracks con un álbum | E2E automatizada + manual + monkey + pruebas de exploración |

---

## 3. Tipos de prueba

### 3.1 Pruebas E2E automatizadas — Espresso

Simulan las interacciones reales del usuario sobre la aplicación instalada en
el emulador o dispositivo. Verifican flujos completos de navegación y
visualización de datos.

- **Herramienta:** Espresso (androidx.test.espresso)
- **Ubicación en el repositorio:** `app/src/androidTest/java/com/misw/vinilos/`
- **Versión mínima Android:** API 21 (Android 5.0 Lollipop)
- **Versión máxima Android:** API 34 (Android 14)

### 3.2 Pruebas manuales

Complementan las pruebas automatizadas verificando aspectos visuales,
usabilidad y comportamiento en condiciones de red real.

**Dispositivos utilizados:**
- Emulador Android Studio
- Dispositivo físico

---

## 4. Criterios de aceptación de las pruebas

- Todos los casos automatizados deben ejecutarse sin errores en el emulador
  con API mayor o igual a 21 y menor o igual a 34.
- Ninguna prueba debe generar un crash o ANR durante la ejecución.
- Los casos manuales deben ejecutarse en al menos un dispositivo físico o
  emulador antes de la entrega del sprint.

---

## 5. Análisis de Resultados

---

### 5.1. Resumen

<p align="justify">
La ejecución de la suite de pruebas de la Iteración 3 muestra resultados sólidos frente a los cuatro objetivos planteados. OB01 se cumple satisfactoriamente: se implementaron 39 escenarios E2E cubriendo las 8 historias de usuario del sprint, y el 100% de ellos pasa sin ningún fallo en el dispositivo emulador (Pixel 8a, Android 14, API 34), superando tanto el umbral de 30 escenarios como el de 85% de cobertura sobre los escenarios planteados. OB02 se cumple satisfactoriamente: las 8 HUs cuentan con al menos una prueba unitaria, los 108 casos pasan al 100%, y la cobertura JaCoCo sobre instrucciones alcanzó el 96%, superando con amplio margen el umbral del 80%; la cobertura de ramas se situó en 71%, con el paquete <code>ui.albumdetail</code> como área de menor cobertura (0% de ramas). OB03 se cumple satisfactoriamente: no se registró ningún defecto ni crash en ninguna de las 8 funcionalidades implementadas. OB04 se cumple con una observación: el Monkey completó 5 ejecuciones acumulando 31.100 eventos sin ningún crash ni ANR, y la exploración automatizada con Firebase Robo Test recorrió 6 de las 8 pantallas sin interrupciones; las pantallas de creación de álbum (HU07) y asociación de tracks (HU08) no fueron alcanzadas por el Robo al requerir un flujo autenticado de coleccionista que la herramienta no resolvió automáticamente. Como actividad complementaria se realizó una auditoría de accesibilidad con Android Lint (análisis estático en tiempo de compilación) y Android Accessibility Scanner (análisis dinámico sobre 24 capturas de sesión en el mismo emulador); la auditoría identificó 16 hallazgos en 6 categorías, siendo los más críticos la ausencia de texto expuesto en las tarjetas del catálogo de álbumes (HU01), las listas de artistas (HU03) y coleccionistas (HU05) (que impiden a un usuario de TalkBack distinguir un ítem de otro), la falta de etiqueta accesible en los dropdowns del formulario Crear Álbum (HU07), y el contraste de texto insuficiente en los campos de los formularios de HU07 y HU08. En general, la aplicación es funcionalmente estable y con alta cobertura tanto en su lógica de negocio como en sus flujos de usuario; los pendientes de seguimiento son ampliar la cobertura de ramas en <code>ui.albumdetail</code>, repetir las pruebas Monkey con conectividad activa, cubrir HU07 y HU08 en la exploración automatizada mediante un script de Robo que pueda seleccionar correctamente el rol coleccionista para poder acceder a los formularios, y resolver los hallazgos de accesibilidad de severidad Alta antes de la siguiente iteración.
</p>

---

### 5.2. Resultados por Objetivo

#### OB01 — Pruebas E2E con Espresso

| Métrica                                 | Valor Obtenido | Umbral Esperado | ¿Cumple? |
|-----------------------------------------|----------------|-----------------|----------|
| Escenarios E2E implementados            | 39             | ≥ 30            | Sí       |
| Escenarios E2E pasando                  | 39 (100%)      | 100%            | Sí       |
| Escenarios E2E fallando                 | 0              | 0               | Sí       |
| Cobertura sobre escenarios planteados   | 100%           | ≥ 85%           | Sí       |
| Tiempo de ejecución de la suite E2E     | 3m 4s          | < 5 min         | Sí       |

#### OB02 — Pruebas Unitarias

| Métrica                                       | Valor Obtenido          | Umbral Esperado | ¿Cumple? |
|-----------------------------------------------|-------------------------|-----------------|----------|
| Cobertura de instrucciones (JaCoCo)           | 96% (1456 / 1506)       | ≥ 80%           | Sí       |
| HUs con al menos un caso unitario             | 8 / 8                   | 8 / 8           | Sí       |
| Total de pruebas unitarias pasando            | 108 / 108 (100%)        | 100%            | Sí       |

> ¹ Medición restringida a la lógica de negocio. Se excluyen del cómputo data classes, Fragments, Adapters e infraestructura de red, ya que no contienen lógica testeable.

#### OB03 — Gestión de Defectos

| Métrica                                    | Valor Obtenido | Umbral Esperado  | ¿Cumple? |
|--------------------------------------------|----------------|------------------|----------|
| Total de defectos reportados en GitHub     | 0              | —                | Sí       |
| Defectos críticos (crashes / excepciones)  | 0              | 0 al cierre      | Sí       |
| Defectos de severidad Alta                 | 0              | —                | Sí       |
| Defectos de severidad Media / Baja         | 0              | —                | Sí       |
| Defectos resueltos al cierre               | N/D            | 100% críticos    | Sí       |

#### OB04 — Pruebas Monkey y Exploración Automatizada

| Métrica                                            | Valor Obtenido                                     | Umbral Esperado | ¿Cumple? |
|----------------------------------------------------|----------------------------------------------------|-----------------|----------|
| Ejecuciones Monkey completadas                     | 5                                                  | ≥ 1             | Sí       |
| Crashes detectados por Monkey                      | 0                                                  | 0 al cierre     | Sí       |
| ANR detectados por Monkey                          | 0                                                  | 0 al cierre     | Sí       |
| Ejecuciones Exploración completadas                | 1 (Firebase Robo Test)                             | ≥ 1             | Sí       |
| Pantallas recorridas por Exploración               | 6 / 8 HUs (HU07 y HU08 no alcanzadas)             | 8 / 8 HUs       | No       |
| Crashes detectados por Exploración                 | 0                                                  | 0 al cierre     | Sí       |

---

### 5.3. Resultados por Historia de Usuario

| HU   | Descripción                         | E2E Pasando / Total | Unitaria | Monkey / Exploración  | Defectos encontrados |
|------|-------------------------------------|---------------------|----------|-----------------------|----------------------|
| HU01 | Consultar catálogo de álbumes       | 4 / 4               | Sí       | Monkey (5/5) · Robo   | Ninguno              |
| HU02 | Consultar detalle de álbum          | 5 / 5               | Sí       | Monkey (5/5) · Robo   | Ninguno              |
| HU03 | Consultar listado de artistas       | 4 / 4               | Sí       | Monkey (5/5) · Robo   | Ninguno              |
| HU04 | Consultar detalle de artista        | 5 / 5               | Sí       | Monkey (5/5) · Robo   | Ninguno              |
| HU05 | Consultar listado de coleccionistas | 6 / 6               | Sí       | Monkey (5/5) · Robo   | Ninguno              |
| HU06 | Consultar detalle de coleccionista  | 6 / 6               | Sí       | Monkey (5/5) · Robo   | Ninguno              |
| HU07 | Crear un álbum                      | 3 / 3               | Sí       | Monkey (5/5)          | Ninguno              |
| HU08 | Asociar tracks con un álbum         | 3 / 3               | Sí       | Monkey (5/5)          | Ninguno              |

---

### 5.4. Registro de Defectos

> No se registraron defectos durante la ejecución de la suite de pruebas de la Iteración 3. La tabla se mantiene como plantilla para futuras iteraciones.

| ID | Issue GitHub | HU Afectada | Severidad | Descripción breve     | Estado | API del dispositivo |
|----|--------------|-------------|-----------|----------------------|--------|---------------------|
| —  | —            | —           | —         | Sin defectos reportados | —   | —                   |

---

### 5.5. Resultados Monkey Testing

**Herramienta:** ADB UI/Application Exerciser Monkey — **Paquete:** `com.misw.vinilos`

#### Resumen de ejecuciones

| Prueba       | Eventos | Flags especiales                                                                                  | Tiempo (ms) | Resultado  |
|--------------|--------:|---------------------------------------------------------------------------------------------------|------------:|------------|
| prueba1      | 1.000   | Ninguno                                                                                           | 5.062       | Completada |
| prueba2      | 100     | Ninguno                                                                                           | 469         | Completada |
| prueba3      | 10.000  | `--ignore-crashes`                                                                                | 30.873      | Completada |
| prueba4      | 10.000  | Ninguno                                                                                           | 25.211      | Completada |
| prueba5      | 10.000  | `--ignore-crashes` `--ignore-timeouts` `--ignore-security-exceptions` `--ignore-native-crashes` `--throttle 200` | 19.062 | Completada |
| **Total**    | **31.100** |                                                                                                |             | **0 crashes · 0 ANR** |

#### Eventos descartados (Dropped)

| Prueba  | Keys | Pointers | Trackballs | Flips ¹ | Rotations |
|---------|:----:|:--------:|:----------:|:-------:|:---------:|
| prueba1 | 0    | 0        | 0          | 1       | 0         |
| prueba2 | 0    | 0        | 0          | 0       | 0         |
| prueba3 | 0    | 0        | 0          | 33      | 0         |
| prueba4 | 0    | 0        | 0          | 17      | 0         |
| prueba5 | 0    | 0        | 0          | 27      | 0         |

> ¹ Los flips descartados corresponden al error `java.io.FileNotFoundException: /dev/input/event0: open failed: EACCES` al intentar simular apertura/cierre del teclado físico. Es una restricción del SO (permisos insuficientes del proceso Monkey), **no un fallo de la aplicación**.

#### Hallazgos principales

1. **Sin crashes ni ANR:** ninguna de las 5 pruebas registró un crash ni un evento Application Not Responding. La app superó exitosamente 10.000 eventos consecutivos en tres ejecuciones distintas.

2. **Errores de inyección de flip de teclado (recurrentes, no críticos):** el intento de simular apertura/cierre del teclado físico falló en pruebas con más de 1.000 eventos por restricción de permisos del SO. No representa un riesgo para la estabilidad de Vinilos.

3. **Intents rechazados correctamente:** el sistema rechazó los intentos de abrir apps externas fuera del scope (Chrome, YouTube Music, marcador, contactos), confirmando que el aislamiento del paquete `com.misw.vinilos` funcionó correctamente.

4. **Sin actividad de red:** todas las estadísticas de red muestran 0 ms en mobile y WiFi. Las pruebas se ejecutaron sin conectividad activa; se recomienda repetir con red para evaluar el comportamiento bajo carga aleatoria de UI con respuestas API reales.

---

### 5.6. Resultados Exploración Automatizada (Firebase Robo Test)

**Build:** `web-build_20260515_sp2m` — **Dispositivo:** Google Pixel 5 (`redfin`) · Android 11 · SDK 30 · Portrait · en_US

#### Métricas de rendimiento

| Métrica              | Resultado                                                          | Observación                                                                                 |
|----------------------|--------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Tiempo de inicio (TTID) | **845 ms**                                                      | Dentro de umbrales normales                                                                 |
| Uso de CPU           | Picos de hasta 10–12%, sin valores sostenidos altos               | Comportamiento normal para interacciones de UI activas                                      |
| Memoria RAM          | Crecimiento de ~50 KiB → ~200 KiB en 5 min, seguido de caída abrupta | Posible ciclo de GC tardío o leak que se libera al cerrar un componente; requiere revisión |
| Actividad de red     | 0 ms en toda la sesión                                            | El Robo no alcanzó pantallas con carga de datos, o los datos estaban en caché              |
| Crashes detectados   | **0**                                                             | App navegable sin interrupciones                                                            |

#### Flujo explorado (timeline)

| Tiempo | Evento                                                       |
|--------|--------------------------------------------------------------|
| 0:08   | Se inició la actividad principal                             |
| 0:11   | Se presionó un elemento — `CollectorsFragment`               |
| 0:14   | Se presionó un elemento — `PerformerListFragment`            |
| 0:16   | Se presionó un elemento — `CollectorsFragment`               |
| 0:18   | Se presionó un elemento — `action_role`                      |
| 0:20   | Se presionó un elemento — `actionCollector` (parcialmente visible) |

#### Pantallas recorridas — [Robo sitemap](https://uniandes-my.sharepoint.com/:i:/g/personal/w_arangoc_uniandes_edu_co/IQCaxbTmoh0jQ7QCA_ZICIXSAUhXQwzvaIT1ujqWuMEWxbU?e=EZA8uN)

<p align="justify">
El grafo de navegación generado por el Robo Test muestra recorrido de las siguientes pantallas: actividad principal, catálogo de álbumes, detalle de álbum, listado de artistas, detalle de artista, listado de coleccionistas, detalle de coleccionista y pantalla de selección de rol. Las pantallas de creación de álbum (AddAlbumFragment) y asociación de tracks (AddTrackFragment) <strong>no fueron alcanzadas</strong> por el Robo en esta sesión, ya que requieren un flujo de selección de rol como coleccionista que el Robo no completó automáticamente.
</p>

#### Hallazgos principales

1. **Sin crashes:** la app arrancó correctamente y fue completamente navegable sin interrupciones durante los ~6 minutos de sesión.

2. **Crecimiento sostenido de memoria:** la tendencia continua de RAM de 50 KiB a 200 KiB con caída brusca al minuto 5 merece revisión. Se recomienda analizar el logcat en busca de warnings de `onTrimMemory` o heap dumps asociados.

3. **Pantallas no alcanzadas:** AddAlbumFragment y AddTrackFragment (HU07 y HU08) no aparecen en el sitemap. Estas pantallas requieren flujo de selección de rol como coleccionista, lo que el Robo no resolvió automáticamente. Para cubrirlas, se requiere un script de Robo que intercepte el dropdown de roles y seleccione el de coleccionista (validado a través de pruebas E2E).

4. **Sin tráfico de red:** la ausencia de actividad de red sugiere que el Robo no llegó a pantallas con carga remota, o que los datos se sirvieron desde caché local. Confirmar revisando el logcat.

---

### 5.7. Análisis de Accesibilidad

---

#### 5.7.1. Resumen de accesibilidad

La auditoría combinada identificó 16 hallazgos únicos agrupados en 6 categorías. Ningún hallazgo impide el arranque de la app ni produce un crash, pero varios bloquean o degradan significativamente la navegación con TalkBack en 5 de las 8 HUs. Los problemas más críticos son la ausencia de texto expuesto en las tarjetas del catálogo de álbumes (HU01) y el uso de descripciones idénticas en todos los ítems de las listas (HU01, HU03, HU04, HU05), que impiden que un usuario de lector de pantalla distinga un elemento de otro. Los problemas de contraste afectan los formularios de HU07 y HU08 y el texto de duración en HU02.

---

#### 5.7.2. Hallazgos

##### Categoría A — Etiquetas de accesibilidad ausentes o incorrectas *(severidad: Alta)*

| ID | HU | Vista / Componente | Descripción del hallazgo | Fuente |
|---|---|---|---|---|
| A-01 | HU01 | Tarjetas del catálogo de álbumes | Todas las tarjetas tienen la misma descripción anunciable: `"Ver detalle del álbum"`. Con 8 tarjetas visibles simultáneamente, TalkBack las anuncia de forma idéntica y el usuario no puede distinguirlas. | Scanner (reports 1, 7, 18, 22) |
| A-02 | HU01 | Tarjetas del catálogo de álbumes | El nombre del álbum y el género visibles en cada tarjeta no están expuestos como texto accesible (`Unexposed Text`). TalkBack no lee "Buscando América", "Salsa", "A Day at the Races", etc. | Scanner (reports 1, 7, 18, 22) |
| A-03 | HU03 | Ítems de la lista de artistas | Todas las filas tienen la misma descripción: `"Ver detalle del artista"`. El nombre del artista y el conteo de álbumes no se exponen. | Scanner (reports 19, 23) |
| A-04 | HU04 | Ítems de álbumes en el detalle del artista | Misma descripción duplicada `"Ver detalle del álbum"`. El nombre del álbum y el género no se exponen. | Scanner (report 20) |
| A-05 | HU05 | Ítems de la lista de coleccionistas | Todas las filas tienen la misma descripción: `"Ver detalle del coleccionista"`. Los nombres de coleccionistas ("Jaime Monsalve", "Manolo Bellon") no se exponen. | Scanner (reports 21, 24) |
| A-06 | HU07 | `actvAlbumGenre` · `actvAlbumRecordLabel` | `AutoCompleteTextView` sin `android:hint` propio. El `android:hint` está en el `TextInputLayout` padre y Lint no lo propaga al hijo. TalkBack anuncia los dropdowns sin nombre. | Android Lint |
| A-07 | Sistémica | Tab "Albums" · Tab "Collectors" en la barra de navegación | El texto de los tabs se duplica (una vez en la etiqueta de texto, otra en la descripción del ícono). TalkBack anuncia `"Albums"` y `"Collectors"` dos veces por elemento. | Scanner (reports 1, 7, 18, 20, 21) |

##### Categoría B — Contraste de texto insuficiente *(severidad: Media)*

| ID | HU | Vista | Ratio actual | Ratio requerido | Descripción |
|---|---|---|---|---|---|
| B-01 | HU07 | `etAlbumName` | 3.56 | ≥ 4.50 | Texto hint/placeholder del campo Nombre en el formulario Crear Álbum. |
| B-02 | HU07 | `etAlbumCover` | 3.56 | ≥ 4.50 | Texto hint/placeholder del campo URL de portada. |
| B-03 | HU07 | `etAlbumReleaseDate` | 3.38–3.56 | ≥ 4.50 | Texto hint/placeholder del campo Fecha de lanzamiento. |
| B-04 | HU07 | `etAlbumDescription` | 3.56 | ≥ 4.50 | Texto hint/placeholder del campo Descripción. |
| B-05 | HU08 | `etTrackName` | 3.56 | ≥ 4.50 | Texto hint/placeholder del campo Nombre del track. |
| B-06 | HU08 | `etTrackDuration` | 3.56 | ≥ 4.50 | Texto hint/placeholder del campo Duración del track. |
| B-07 | HU02 | `trackDuration` | 4.36 | ≥ 4.50 | Texto de duración de cada track en la pantalla de detalle de álbum. Ratio marginalmente inferior al umbral. |

**Causa raíz común (B-01 a B-06):** el color `@color/vin_on_surface` aplicado al `android:textColor` de los campos tiene un contraste de ~3.56:1 sobre el fondo `@color/vin_bg` (#0F1012). El tema oscuro de la app usa tonos de gris que no alcanzan el umbral WCAG AA de 4.50:1 para texto normal.

##### Categoría C — Contraste de imagen insuficiente *(severidad: Baja)*

| ID | HU | Vista | Ratio actual | Ratio requerido | Descripción |
|---|---|---|---|---|---|
| C-01 | HU01, HU02 | `ivAlbumCover` | 1.09 | ≥ 3.00 | Imagen de portada del álbum cuando no ha cargado aún o muestra placeholder. Primer plano estimado #0F1012 sobre fondo #181A1F. |
| C-02 | Sistémica | `navigation_bar_item_icon_view` (×2) | 2.54–2.67 | ≥ 3.00 | Íconos de la barra de navegación inferior (Albums, Artists, Collectors) en estado inactivo. Color estimado #5C5E60 sobre fondo #181A1F. Presente en todas las pantallas. |

##### Categoría D — Objetivos táctiles demasiado pequeños *(severidad: Media — componente del sistema)*

| ID | HU | Componente | Tamaño actual | Tamaño requerido | Descripción |
|---|---|---|---|---|---|
| D-01 | HU07 | Celdas de días en `DatePickerDialog` | 35 × 40 dp | ≥ 48 × 48 dp | Cada celda del calendario nativo de Android tiene un objetivo táctil inferior al mínimo recomendado. |
| D-02 | HU07 | `date_picker_header_year` | altura 35 dp | ≥ 48 dp | Cabecera del año en `DatePickerDialog`. |
| D-03 | HU07 | `date_picker_header_date` | altura 40 dp | ≥ 48 dp | Cabecera de la fecha seleccionada en `DatePickerDialog`. |

> **Nota:** D-01 a D-03 corresponden al `DatePickerDialog` del sistema Android (componente nativo, no personalizable desde la app). No es posible corregir el tamaño de los objetivos táctiles sin reemplazar el componente por un selector de fecha personalizado.

##### Categoría E — Tipo de componente no soportado *(severidad: Baja — componente del sistema)*

| ID | HU | Componente | Descripción |
|---|---|---|---|
| E-01 | HU07 | `day_picker_view_pager` (`ViewPager` interno del `DatePickerDialog`) | El tipo `com.android.internal.widget.ViewPager` puede no ser resoluble por servicios de accesibilidad. Las fechas del `month_view` no se exponen como texto accesible. Limitación del componente del sistema. |

---

#### 5.7.3. Cobertura de accesibilidad por HU

| HU | Pantalla | Hallazgos | Severidad máx. | TalkBack usable |
|---|---|---|---|---|
| HU01 | Catálogo de álbumes | A-01, A-02, A-07, C-01, C-02 | Alta | Degradado — ítems indistinguibles |
| HU02 | Detalle de álbum | B-07, C-02 | Media | Usable con limitación menor |
| HU03 | Listado de artistas | A-03, C-02 | Alta | Degradado — ítems indistinguibles |
| HU04 | Detalle de artista | A-04, A-07, C-02 | Alta | Degradado — álbumes indistinguibles |
| HU05 | Listado de coleccionistas | A-05, A-07, C-02 | Alta | Degradado — ítems indistinguibles |
| HU06 | Detalle de coleccionista | C-02 | Baja | Usable |
| HU07 | Crear álbum | A-06, B-01, B-02, B-03, B-04, C-02, D-01, D-02, D-03, E-01 | Alta | Degradado — dropdowns sin nombre, bajo contraste |
| HU08 | Asociar track | B-05, B-06, C-02 | Media | Usable con limitación de contraste |

---

#### 5.7.4. Correcciones Recomendadas

##### Corrección 1 — Etiquetas descriptivas en ítems de lista (A-01, A-03, A-04, A-05)

El `contentDescription` de cada tarjeta/fila debe incluir el texto visible. La solución estándar en Android es construir la descripción dinámicamente en el Adapter al vincular cada ítem:

```kotlin
// AlbumAdapter — ejemplo para tarjetas de catálogo
holder.itemView.contentDescription =
    "${album.name}, ${album.genre}, Ver detalle del álbum"

// PerformerAdapter — ejemplo para filas de artistas
holder.itemView.contentDescription =
    "${performer.name}, ${performer.albums.size} álbumes, Ver detalle del artista"

// CollectorAdapter — ejemplo para filas de coleccionistas
holder.itemView.contentDescription =
    "${collector.name}, Ver detalle del coleccionista"
```

##### Corrección 2 — Texto expuesto en álbumes del detalle de artista (A-02, A-04)

Las tarjetas de álbumes reutilizadas dentro de `PerformerDetailFragment` necesitan el mismo tratamiento: construir `contentDescription` con nombre y género.

##### Corrección 3 — Etiqueta de accesibilidad en dropdowns de Crear Álbum (A-06)

Agregar `android:hint` directamente a cada `AutoCompleteTextView` en `fragment_create_album.xml`. `TextInputLayout` suprime visualmente el hint del hijo; el atributo sirve exclusivamente para TalkBack:

```xml
<AutoCompleteTextView
    android:id="@+id/actvAlbumGenre"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="@string/create_album_genre"
    android:inputType="none"
    android:textColor="@color/vin_on_surface" />

<AutoCompleteTextView
    android:id="@+id/actvAlbumRecordLabel"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="@string/create_album_record_label"
    android:inputType="none"
    android:textColor="@color/vin_on_surface" />
```

##### Corrección 4 — Contraste de texto en campos de formulario (B-01 a B-07)

Aumentar la luminosidad del color de placeholder/hint en el tema oscuro. El color actual `@color/vin_on_surface` (#6A6B6C) necesita acercarse a #8A8B8C o superior para alcanzar el ratio 4.50:1 sobre el fondo #0F1012. Verificar con una herramienta de contraste de color antes de confirmar el valor definitivo.

##### Corrección 5 — Contraste de íconos en la barra de navegación (C-02)

El color de los íconos inactivos (#5C5E60) sobre el fondo de la barra (#181A1F) resulta en 2.67:1. Para cumplir el umbral de 3.00:1, el color inactivo debe aclararse a al menos #636567. Esto aplica al estado inactivo; el estado activo (íconos resaltados con el color naranja de la marca) ya cumple el umbral.

##### Corrección 6 — Date Picker (D-01 a D-03, E-01)

Las limitaciones del `DatePickerDialog` del sistema no son corregibles sin reemplazarlo. Para iteraciones futuras, considerar migrar a `MaterialDatePicker` de la librería Material Components, que ofrece mejor soporte de accesibilidad y tamaños de objetivo táctil ajustables.

---

### 5.7. Evidencias de Ejecución

> Los reportes no se versionan en el repositorio. Usar los comandos indicados para regenerarlos localmente.

| Tipo de Prueba              | Herramienta                  | Comando de ejecución                                              | Artefacto generado                                                              |
|-----------------------------|------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Pruebas unitarias           | JUnit + Robolectric          | `./gradlew test`                                                  | `build/reports/tests/testDebugUnitTest/index.html`           |
| Pruebas E2E                 | Espresso                     | `./gradlew connectedAndroidTest`                                  | Reporte en consola / CI                                                 |
| Cobertura de código         | JaCoCo                       | `./gradlew jacocoUnitTestReport`                                  | `build/reports/jacoco/jacocoUnitTestReport/html/index.html`  |
| Pruebas de rendimiento      | JMeter                       | `jmeter -t jmeter/vinilos_api_performance.jmx`                   | `jmeter/results/vinilos_results.jtl`                         |
| Monkey Testing              | ADB Monkey                   | `adb shell monkey -p com.misw.vinilos -v <N>`                    | Log en consola (5 ejecuciones, 31.100 eventos)                      |
| Exploración Automatizada    | Firebase Test Lab Robo Test  | Firebase Console / `gcloud firebase test android run`            | Video · Logcat · Sitemap PNG (`web-build_20260515_sp2m`)             |
| Pruebas exploratorias       | Manual (capturas)            | N/A — ejecución manual                                            | Capturas adjuntas en el issue correspondiente                         |
| Análisis de accesibilidad   | Android Accessibility Scanner | Ejecución manual de la aplicación por cada pantalla | [Capturas de pantalla](https://uniandes-my.sharepoint.com/:f:/g/personal/w_arangoc_uniandes_edu_co/IgDlg812HRHzQ60tIieJn8BKAVYLgJJPXrml5XmdLo2fMIQ?e=etZFxz)                         |

---

### 5.8. Lecciones Aprendidas y Recomendaciones

**¿Qué funcionó bien en la estrategia de pruebas?**

<p align="justify">
Se implementaron pruebas unitarias, de integración y E2E para las 8 historias de usuario del sprint, validando que todas las funcionalidades se comportan de la manera esperada. Los 39 escenarios E2E pasaron al 100% sin ningún fallo, y no se detectó ningún crash ni excepción no controlada en las funcionalidades cubiertas. La cobertura JaCoCo sobre instrucciones alcanzó el 96%, superando con amplio margen el umbral del 80%. Un logro destacado de esta iteración fue la migración completa de las pruebas E2E a <code>IdlingResource</code> con un interceptor de OkHttp, eliminando los <code>Thread.sleep</code> fijos que hacían los tests lentos y frágiles ante variaciones en el tiempo de respuesta del backend; los tests ahora bloquean la ejecución solo el tiempo estrictamente necesario. Las pruebas Monkey completaron 5 ejecuciones acumulando 31.100 eventos sin ningún crash ni ANR, confirmando la resiliencia de la app ante interacciones aleatorias. La combinación de Android Lint y Android Accessibility Scanner como herramientas complementarias de accesibilidad también resultó efectiva: Lint detectó en tiempo de compilación la ausencia de etiquetas accesibles en los dropdowns de Crear Álbum (HU07), mientras que el Scanner identificó en tiempo de ejecución problemas imposibles de detectar estáticamente, como el contraste real de los colores renderizados y la falta de exposición del texto visible de las tarjetas de álbumes, artistas y coleccionistas al árbol de accesibilidad.
</p>

**¿Qué dificultades se encontraron durante la ejecución?**

<p align="justify">
La compatibilidad entre la versión de Espresso y el nivel de API de Android representó un obstáculo significativo. Fue necesario iterar sobre distintas combinaciones hasta encontrar una configuración estable: Espresso 3.5.1 con API 34. Esta restricción limita la ejecución de las pruebas E2E a emuladores o dispositivos con dicho nivel de API, lo que puede afectar la reproducibilidad en entornos con versiones diferentes.
</p>

<p align="justify">
Adicionalmente, tanto el Monkey como el Robo Test no lograron cubrir HU07 (crear álbum) y HU08 (asociar tracks), ya que estas funcionalidades requieren que el usuario seleccione el rol de coleccionista antes de acceder a ellas. El Monkey genera eventos táctiles aleatorios sin capacidad de razonar sobre flujos de autenticación, y el Robo Test tampoco completó el cambio de rol de forma autónoma; en ambos casos, la herramienta nunca alcanzó los formularios protegidos.
</p>

<p align="justify">
En el análisis de accesibilidad, los hallazgos más críticos —texto no expuesto en tarjetas de lista e ítems con descripciones duplicadas— no fueron detectados por ninguna suite de prueba automatizada previa, ya que los tests E2E y unitarios validan comportamiento funcional pero no inspeccionan el árbol de accesibilidad ni los <code>contentDescription</code> de las vistas. Esto evidencia un punto ciego estructural: la corrección funcional no garantiza la corrección de accesibilidad.
</p>

**¿Qué ajustaríamos para la siguiente iteración?**

<p align="justify">
En los tests E2E de HU08 se debe agregar una llamada de limpieza al final de cada ejecución (teardown) para eliminar el álbum creado durante el setup, evitando la acumulación de datos de prueba en el backend. Adicionalmente, para cubrir HU07 y HU08 en la exploración automatizada, se recomienda configurar un script de Robo con las acciones de cambio de rol. No obstante, se incluyeron pruebas E2E que validan estos flujos y demuestran la correctitud de las funcionalidades. Por último, se recomienda repetir las pruebas Monkey con conectividad de red activa para evaluar el comportamiento de la app bajo carga aleatoria de UI con respuestas API reales.
</p>

<p align="justify">
En cuanto a accesibilidad, se proponen tres ajustes para la siguiente iteración: primero, resolver los hallazgos de severidad Alta antes del cierre (etiquetas descriptivas en los Adapters de álbumes, artistas y coleccionistas, y <code>android:hint</code> en los dropdowns de Crear Álbum), ya que afectan directamente la navegación con TalkBack en 5 de las 8 pantallas; segundo, incorporar la verificación de accesibilidad a la definición de hecho de cada historia de usuario, incluyendo la revisión de <code>contentDescription</code> como criterio de aceptación en historias que introduzcan nuevas listas o formularios; tercero, agregar la categoría <code>Accessibility</code> al perfil de Lint en <code>lint.xml</code> para que los warnings de etiquetas faltantes bloqueen la build en CI antes de llegar a revisión.
</p>

---

### 5.9. Adjuntos de pruebas de ejecución Sprint 3

<img width="1042" height="844" alt="image" src="https://github.com/user-attachments/assets/8c8b10b9-8df8-48c2-9d56-bbedddff7cfc" />

<img width="942" height="1288" alt="image" src="https://github.com/user-attachments/assets/afb1fa00-2a8f-4f78-82bc-5bc090602eb7" />

<img width="1309" height="1018" alt="image" src="https://github.com/user-attachments/assets/1f4d900c-5d31-440f-b0d9-ce7355c9a87c" />

<img width="1068" height="229" alt="image" src="https://github.com/user-attachments/assets/f978b641-9b2f-41d2-b8da-a289d0824636" />

---

### 5.10. Archivos adicionales de evidencia

- [Video de la prueba](https://storage.cloud.google.com/test-lab-9cxmtjw6ah0hz-mqic7fz09yk3k/web-build_20260515_sp2m/redfin-30-en_US-portrait/video.mp4)
- [Logcat](https://uniandes-my.sharepoint.com/:t:/g/personal/w_arangoc_uniandes_edu_co/IQAMVgES_ShXTL9lQ3EVGK5mATyuoAvN1599e9BUi85Jmuo?e=h5FXqx)
- [Resultados de análisis de accesbilidad - Android Accessibility Scanner](https://uniandes-my.sharepoint.com/:f:/g/personal/w_arangoc_uniandes_edu_co/IgDlg812HRHzQ60tIieJn8BKAVYLgJJPXrml5XmdLo2fMIQ?e=etZFxz)
- [Resultado de Android Linter](https://uniandes-my.sharepoint.com/:i:/g/personal/w_arangoc_uniandes_edu_co/IQBN_wrL27ObRqn6Q3O9JookAXc6CcfVH8FzmJ3DupQUif0?e=aEarQK)