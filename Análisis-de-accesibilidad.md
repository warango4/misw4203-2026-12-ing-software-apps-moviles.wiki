### Análisis de Accesibilidad

---

#### Resumen de accesibilidad

La auditoría combinada identificó 16 hallazgos únicos agrupados en 6 categorías. Ningún hallazgo impide el arranque de la app ni produce un crash, pero varios bloquean o degradan significativamente la navegación con TalkBack en 5 de las 8 HUs. Los problemas más críticos son la ausencia de texto expuesto en las tarjetas del catálogo de álbumes (HU01) y el uso de descripciones idénticas en todos los ítems de las listas (HU01, HU03, HU04, HU05), que impiden que un usuario de lector de pantalla distinga un elemento de otro. Los problemas de contraste afectan los formularios de HU07 y HU08 y el texto de duración en HU02.

---

#### Hallazgos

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

#### Cobertura de accesibilidad por HU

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

#### Correcciones Recomendadas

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
