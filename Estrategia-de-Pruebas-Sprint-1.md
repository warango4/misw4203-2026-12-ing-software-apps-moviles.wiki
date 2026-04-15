# Estrategia de Pruebas — Sprint 1

## 1. Objetivo

Verificar el correcto funcionamiento de las historias de usuario HU01 y HU02
mediante pruebas E2E automatizadas con Espresso y pruebas manuales sobre
dispositivos y emuladores Android.

---

## 2. Alcance

| HU   | Nombre                                    | Tipo de prueba         |
|------|-------------------------------------------|------------------------|
| HU01 | Consultar catálogo de álbumes             | E2E automatizada + manual |
| HU02 | Consultar información detallada de un álbum | E2E automatizada + manual |

---

## 3. Tipos de prueba

### 3.1 Pruebas E2E automatizadas — Espresso

Simulan las interacciones reales del usuario sobre la aplicación instalada en
el emulador o dispositivo. Verifican flujos completos de navegación y
visualización de datos.

**Herramienta:** Espresso (androidx.test.espresso)  
**Ubicación en el repositorio:** `app/src/androidTest/java/com/misw/vinilos/`  
**Versión mínima Android:** API 24 (Android 7.0)

### 3.2 Pruebas manuales

Complementan las pruebas automatizadas verificando aspectos visuales,
usabilidad y comportamiento en condiciones de red real.

**Dispositivos utilizados:**
- Emulador Android Studio
- Dispositivo físico

---

## 4. Inventario de casos de prueba

### HU01: Consultar catálogo de álbumes

| ID    | Descripción                                                    | Precondición                  | Resultado esperado                                      | Tipo      |
|-------|----------------------------------------------------------------|-------------------------------|----------------------------------------------------------|-----------|
| TC001 | Acceder al catálogo desde la pantalla principal                | App iniciada en MainActivity  | Se muestra la pantalla del catálogo de álbumes           | Automatizada |
| TC002 | El View de álbumes es visible en pantalla                     | Catálogo cargado              | El componente rvAlbums es visible                        | Automatizada |
| TC003 | El catálogo contiene al menos un álbum                        | Conexión al backend activa    | RecyclerView tiene mínimo 1 ítem                         | Automatizada |
| TC004 | Cada ítem muestra carátula, nombre y género del álbum          | Catálogo cargado              | Los tres campos son visibles en cada elemento            | Manual    |
| TC005 | Click en un álbum navega a la pantalla de detalle              | Catálogo con ítems cargados   | Se abre AlbumDetailFragment con el álbum seleccionado    | Automatizada |


### HU02: Consultar información detallada de un álbum

| ID    | Descripción                                                    | Precondición                      | Resultado esperado                                              | Tipo      |
|-------|----------------------------------------------------------------|-----------------------------------|-----------------------------------------------------------------|-----------|
| TC006 | El detalle muestra la carátula del álbum                       | Detalle cargado                   | ImageView de portada es visible y no está vacío                 | Automatizada |
| TC007 | El detalle muestra el nombre del álbum                         | Detalle cargado                   | TextView con nombre del álbum es visible                        | Automatizada |
| TC008 | El detalle muestra fecha de lanzamiento                        | Detalle cargado                   | TextView con releaseDate es visible                             | Automatizada |
| TC009 | El detalle muestra descripción del álbum                       | Detalle cargado                   | TextView con description es visible                             | Automatizada |
| TC010 | El detalle muestra género y sello discográfico                  | Detalle cargado                   | TextViews de genre y recordLabel son visibles                   | Automatizada |
| TC011 | El detalle muestra listado de tracks con nombre y duración     | Álbum con tracks en el backend    | RecyclerView de tracks visible con al menos 1 ítem              | Automatizada |
| TC012 | El botón de regresar vuelve al catálogo de álbumes             | Estando en pantalla de detalle    | Se navega de regreso a AlbumListFragment                        | Automatizada |
| TC013 | La app no genera errores con álbumes sin tracks                | Álbum sin tracks en el backend    | La sección de tracks muestra lista vacía sin crashear           | Manual    |

---

## 5. Scripts de prueba Espresso

Los casos de prueba automatizados están implementados en:

app/src/androidTest/java/com/misw/vinilos/

### AlbumListTest.kt — HU01

```kotlin

```

### AlbumDetailTest.kt — HU02

```kotlin
```

---

## 6. Criterios de aceptación de las pruebas

- Todos los casos automatizados deben ejecutarse sin errores en el emulador
  con API 24 o superior.
- Ninguna prueba debe generar un crash o ANR durante la ejecución.
- Los casos manuales deben ejecutarse en al menos un dispositivo físico o
  emulador antes de la entrega del sprint.

---

## 7. Reporte de defectos

Los defectos encontrados durante la ejecución de las pruebas se registran como
issues en GitHub con la etiqueta `bug`.

> _Agregar enlace a los issues de defectos encontrados aquí_

---

## 8. Resultados de ejecución

> _Agregar captura o reporte de la ejecución de las pruebas en Espresso aquí_