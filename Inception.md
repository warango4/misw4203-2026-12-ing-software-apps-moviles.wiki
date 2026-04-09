# Backlog de Producto y Diseño UX/UI

## Criterios de estimacion (Story Points - escala Fibonacci)

| Puntos | Descripcion                              |
|--------|------------------------------------------|
| 1      | Tarea sin complejidad                    |
| 2      | Tarea simple con bajo riesgo             |
| 3      | Tarea de complejidad media               |
| 5      | Tarea compleja                           |
| 8      | Tarea de alta complejidad o con riesgo tecnico |

---

## Reuniones del Equipo

**Reunión de Equipo:** Lunes, el equipo tiene disponibilidad los lunes para revision y sincronizacion del avance semanal, adicionalmente a la sesion fija los martes a las 6:00 PM (hora Colombia, UTC-5) a traves de Microsoft Teams.

### Semana 1: [Grabacion Semana 1](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQCGXZVpQ2FXQaSMNZy7KYtjAWYMX-n-SXOlBYpWWd5yI9Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=fdM77h)

### Semana 2: [Grabacion Semana 2](https://uniandes-my.sharepoint.com/:v:/g/personal/w_arangoc_uniandes_edu_co/IQA8-bvtVdBzR6BemKEPmS6JARmeMwsh6Epn_vkYDE1G5UA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=cpOmpL)

---

## Backlog de Producto

Las historias HU01 a HU06 corresponden a funcionalidades de consulta sobre el catálogo de álbumes, artistas y coleccionistas, y el backend ya provee los endpoints necesarios para su implementacion.

Las historias HU07 y HU08 corresponden a operaciones de escritura (creación y asociación de datos) que requieren verificación previa del estado de los endpoints en el backend.

### Resumen del Backlog

| HU        | Nombre                                                 | Story Points | Iteracion | Tipo de actor     |
|-----------|--------------------------------------------------------|:------------:|-----------|-------------------|
| HU01      | Consultar catalogo de albumes                          | 5            | Sprint 1  | Usuario visitante |
| HU02      | Consultar la informacion detallada de un album         | 5            | Sprint 1  | Usuario visitante |
| HU03      | Consultar el listado de artistas                       | 5            | Sprint 2  | Usuario visitante |
| HU04      | Consultar la informacion detallada de un artista       | 5            | Sprint 2  | Usuario visitante |
| HU05      | Consultar listado de coleccionistas                    | 5            | Sprint 2  | Usuario visitante |
| HU06      | Consultar la informacion detallada de un coleccionista | 5            | Sprint 3  | Usuario visitante |
| HU07      | Crear un album                                         | 8            | Sprint 3  | Coleccionista     |
| HU08      | Asociar tracks con un album                            | 5            | Sprint 3  | Coleccionista     |
| **Total** |                                                        | **43**       |           |                   |

### Distribucion por Sprint

| Sprint   | HUs incluidas    | Total acumulado HUs |
|----------|------------------|:-------------------:|
| Sprint 1 | HU01, HU02       | 2 HUs               |
| Sprint 2 | HU03, HU04, HU05 | 5 HUs               |
| Sprint 3 | HU06, HU07, HU08 | 8 HUs               |

---

## Detalle de Historias de Usuario

### HU01 - Consultar catálogo de álbumes

**Como** usuario visitante **quiero** navegar el catálogo de los álbumes **para** escoger los que más me interesan.

**Story Points:** 5  
**Iteracion:** Sprint 1

#### Criterios de aceptacion

- Desde la pantalla inicial debo tener un botón para acceder al catálogo de álbumes.
- El catálogo debe mostrar la carátula del álbum, su nombre y el género musical.
- Al hacer click en cada álbum se debe ir a la página de detalle del álbum (HU02).

#### Tareas

| #  | Tarea                                                                          | Responsable      |
|----|--------------------------------------------------------------------------------|------------------|
| T1 | Actualizar / definir documento arquitectura que incluya el catálogo de álbumes | Wendy Arango     |
| T2 | Crear botón en la pantalla inicial para ir al catálogo de álbumes              | Sebastian Vega   |
| T3 | Crear listado de álbumes en Android / consumir servicio del backend            | Julio Urian      |
| T4 | Crear componente álbum con los valores definidos (carátula, nombre, género)    | Andres Echeverry |
| T5 | Navegar desde el componente álbum a la pantalla con el detalle del mismo       | Andres Echeverry |
| T6 | Revisión / implementación de elementos de interfaz de usuario                  | Wendy Arango     |
| T7 | Pruebas manuales de la funcionalidad                                           | Sebastian Vega   |
| T8 | Casos de prueba en Espresso                                                    | Julio Urian      |

---

### HU02 - Consultar la información detallada de un álbum

**Como** usuario visitante **quiero** ver el detalle de un álbum **para** ampliar la información sobre él.

**Story Points:** 5  
**Iteracion:** Sprint 1

#### Criterios de aceptacion

- Desde el catálogo de álbumes puedo acceder al detalle de un álbum.
- El detalle debe mostrar: carátula, nombre, fecha de lanzamiento, descripción, género y sello discográfico.
- El detalle debe mostrar el listado de tracks del álbum con su nombre y duración.
- El usuario debe poder navegar nuevamente al listado de álbumes.

#### Tareas

| #  | Tarea                                                                             | Responsable      |
|----|-----------------------------------------------------------------------------------|------------------|
| T1 | Actualizar / definir documento arquitectura que incluya el detalle del álbum      | Sebastian Vega   |
| T2 | Crear pantalla de detalle del álbum en Android                                    | Wendy Arango     |
| T3 | Consumir servicio del backend para obtener la información detallada del álbum     | Andres Echeverry |
| T4 | Mostrar los campos del álbum: carátula, nombre, fecha, descripción, género, sello | Andres Echeverry |
| T5 | Mostrar el listado de tracks del álbum con nombre y duración                      | Sebastian Vega   |
| T6 | Revisión / implementación de elementos de interfaz de usuario                     | Wendy Arango     |
| T7 | Pruebas manuales de la funcionalidad                                              | Julio Urian      |
| T8 | Casos de prueba en Espresso                                                       | Julio Urian      |

---

### HU03 - Consultar el listado de artistas

**Como** usuario visitante **quiero** ver el listado de artistas **para** escoger los que más me interesan.

**Story Points:** 5  
**Iteracion:** Sprint 2

#### Criterios de aceptacion

- Desde la pantalla inicial debo tener un botón para acceder al listado de artistas.
- El listado debe mostrar el nombre del artista, su imagen y el número de álbums que tiene.
- Al hacer click en cada artista se debe ir a la página de detalle del artista.

#### Tareas

| #  | Tarea                                                                          | Responsable      |
|----|--------------------------------------------------------------------------------|------------------|
| T1 | Actualizar / definir documento arquitectura que incluya el listado de artistas | Andres Echeverry |
| T2 | Crear botón en la pantalla inicial para ir al listado de artistas              | Sebastian Vega   |
| T3 | Crear listado de artistas en Android / consumir servicio del backend           | Wendy Arango     |
| T4 | Crear componente artista con los valores definidos                             | Julio Urian      |
| T5 | Navegar desde el componente artista a la pantalla con el detalle del mismo     | Julio Urian      |
| T6 | Revisión / implementación de elementos de interfaz de usuario                  | Andres Echeverry |
| T7 | Pruebas manuales de la funcionalidad                                           | Sebastian Vega   |
| T8 | Casos de prueba en Espresso                                                    | Wendy Arango     |

---

### HU04 - Consultar la información detallada de un artista

**Como** usuario visitante **quiero** ver el detalle de un artista **para** ampliar la información sobre él.

**Story Points:** 5  
**Iteracion:** Sprint 2

#### Criterios de aceptacion

- Desde el listado de artistas (HU03), puedo navegar a esta página.
- Los campos del artista que se deben visualizar en la pantalla son: nombre, descripción, imagen y álbums asociados a ese artista en particular.
- El usuario debe poder navegar nuevamente al listado de artistas.
- El usuario puede navegar a un álbum específico del artista que está visualizando.

#### Tareas

| #  | Tarea                                                                          | Responsable      |
|----|--------------------------------------------------------------------------------|------------------|
| T1 | Actualizar / definir documento arquitectura que incluya el detalle de artista  | Julio Urian      |
| T2 | Crear pantalla de artista / consumir servicio del backend                      | Sebastian Vega   |
| T3 | Desplegar información del artista                                              | Wendy Arango     |
| T4 | Navegar a cada álbum específico asociado al artista                            | Wendy Arango     |
| T5 | Implementar navegación de regreso al listado de artistas                       | Julio Urian      |
| T6 | Revisión / implementación de elementos de interfaz de usuario                  | Julio Urian      |
| T7 | Pruebas manuales de la funcionalidad                                           | Andres Echeverry |
| T8 | Casos de prueba en Espresso                                                    | Andres Echeverry |

---

### HU05 - Consultar listado de coleccionistas

**Como** usuario visitante **quiero** ver el listado de coleccionistas **para** seleccionar el que más me interese.

**Story Points:** 5  
**Iteración:** Sprint 2

#### Criterios de aceptación

- Desde la pantalla inicial debo tener un botón para acceder al listado de coleccionistas.
- El listado debe mostrar el nombre del coleccionista, su teléfono y su correo.
- Al hacer click en cada coleccionista se debe ir a la página de detalle del mismo.

#### Tareas

| #  | Tarea                                                                                        | Responsable      |
|----|----------------------------------------------------------------------------------------------|------------------|
| T1 | Actualizar / definir documento arquitectura que incluya el listado de coleccionistas         | Julio Urian      |
| T2 | Crear botón en la pantalla inicial para ir al listado de coleccionistas                      | Wendy Arango     |
| T3 | Crear listado de coleccionistas / consumir servicio del backend                              | Andres Echeverry |
| T4 | Crear componente coleccionista con los valores definidos (nombre, teléfono y correo)         | Sebastian Vega   |
| T5 | Navegar desde el componente coleccionista a la pantalla con el detalle del mismo             | Sebastian Vega   |
| T6 | Revisión / implementación de elementos de interfaz de usuario                                | Andres Echeverry |
| T7 | Pruebas manuales de la funcionalidad                                                         | Julio Urian      |
| T8 | Casos de prueba para listado y navegación a detalle                                          | Wendy Arango     |

---

### HU06 - Consultar la información detallada de un coleccionista

**Como** usuario visitante **quiero** ver el detalle de un coleccionista **para** conocer sus gustos musicales.

**Story Points:** 5  
**Iteración:** Sprint 3

#### Criterios de aceptación

- Desde el listado de coleccionistas, al hacer click en un elemento, debo acceder al detalle del coleccionista.
- El detalle debe mostrar como mínimo nombre, teléfono y correo.
- El detalle debe mostrar secciones de comentarios, performers favoritos y álbumes si están disponibles.
- Debe existir opción para volver desde el detalle al listado.

#### Tareas

| #  | Tarea                                                                                        | Responsable      |
|----|----------------------------------------------------------------------------------------------|------------------|
| T1 | Actualizar / definir documento arquitectura que incluya el detalle de coleccionista          | Andres Echeverry |
| T2 | Crear pantalla de detalle de coleccionista                                                   | Wendy Arango     |
| T3 | Consumir servicio backend correspondiente desde la pantalla de detalle                       | Wendy Arango     |
| T4 | Crear componentes de detalle para datos principales del coleccionista                        | Julio Urian      |
| T5 | Implementar secciones para comentarios, performers favoritos y álbumes (si aplica)           | Sebastian Vega   |
| T6 | Implementar navegación de regreso del detalle al listado                                     | Julio Urian      |
| T7 | Revisión / implementación de elementos de interfaz de usuario                                | Andres Echeverry |
| T8 | Pruebas manuales del flujo listado → detalle → listado                                       | Sebastian Vega   |
| T9 | Casos de prueba para detalle y retorno al listado                                            | Sebastian Vega   |

---

### HU07 - Crear un álbum

**Como** coleccionista **quiero** agregar un álbum al listado.

**Story Points:** 8  
**Iteracion:** Sprint 3

#### Criterios de aceptacion

- El coleccionista puede ingresar los datos del álbum desde un formulario en la app.
- Los campos obligatorios son: nombre, género, sello discográfico, descripción, fecha de lanzamiento y URL de la portada.
- Al guardar exitosamente, el nuevo álbum aparece en el catálogo (HU01).
- Si la petición falla, se muestra un mensaje de error al usuario.
- Los campos vacíos u obligatorios sin llenar muestran validación visual antes de enviar.

#### Tareas

| #  | Tarea                                                                               | Responsable      |
|----|-------------------------------------------------------------------------------------|------------------|
| T1 | Actualizar / definir documento de arquitectura que incluya la creacion de albumes   | Julio Urian      |
| T2 | Añadir navegacion desde el botón + en la pantalla del catálogo de álbumes           | Andres Echeverry |
| T3 | Crear vista del formulario de crear álbum (Activity)                                | Andres Echeverry |
| T4 | Agregar lógica y validaciones del formulario de crear álbum                         | Sebastian Vega   |
| T5 | Crear servicio de registro de un álbum / consumir endpoint POST /albums del backend | Sebastian Vega   |
| T6 | Crear ventanas de error y éxito en el registro                                      | Wendy Arango     |
| T7 | Añadir navegacion para volver a la pantalla del catálogo de álbumes                 | Andres Echeverry |
| T8 | Pruebas manuales de la funcionalidad                                                | Julio Urian      |
| T9 | Casos de prueba E2E en Espresso                                                     | Sebastian Vega   |

---

### HU08 - Asociar tracks con un álbum

**Como** coleccionista **quiero** agregar tracks a un álbum **para** actualizar el catálogo.

**Story Points:** 5  
**Iteracion:** Sprint 3

#### Criterios de aceptacion

- Desde el detalle de un álbum (HU02), el coleccionista puede agregar un nuevo track.
- Los campos del track son: nombre, duración y URL del recurso de audio.
- Al guardar exitosamente, el track aparece en el listado de tracks del álbum.
- Si la petición falla, se muestra un mensaje de error al usuario.
- Los campos vacíos u obligatorios sin llenar muestran validación visual antes de enviar.

#### Tareas

| #  | Tarea                                                                                        | Responsable      |
|----|----------------------------------------------------------------------------------------------|------------------|
| T1 | Actualizar / definir documento de arquitectura que incluya la asociacion de tracks a albumes | Sebastian Vega   |
| T2 | Añadir navegacion desde el botón + en la pantalla de detalle del álbum                       | Julio Urian      |
| T3 | Crear vista del formulario de asociar track a un álbum (Activity)                            | Andres Echeverry |
| T4 | Agregar lógica y validaciones del formulario de asociar track                                | Sebastian Vega   |
| T5 | Crear servicio de asociacion de track / consumir endpoint POST /albums/:id/tracks            | Wendy Arango     |
| T6 | Crear ventanas de error y éxito en la asociación                                             | Andres Echeverry |
| T7 | Añadir navegacion para volver a la pantalla de detalle del álbum                             | Julio Urian      |
| T8 | Pruebas manuales de la funcionalidad                                                         | Sebastian Vega   |
| T9 | Casos de prueba E2E en Espresso                                                              | Wendy Arango     |

---

## Diseño UX/UI

El prototipo navegable de media fidelidad (wireframe) incluye las pantallas, componentes gráficos y transiciones que soportan las 8 historias de usuario.

**Enlace al prototipo:** [Prototipo Navegable](https://project-vinyls-music-catalog-502.magicpatterns.app/)

**Enlace Figma:** [Prototipo Figma](https://www.figma.com/design/FiJR92Blp8mzpRqQaPYIUG/Vinyls-music-catalog?node-id=0-1&p=f)


### Pantallas incluidas en el prototipo

| HU   | Pantalla(s)                                                     |
|------|-----------------------------------------------------------------|
| HU01 | Pantalla principal — Catálogo de álbumes                        |
| HU02 | Detalle de álbum (portada, descripción, tracks, performers)     |
| HU03 | Listado de artistas                                             |
| HU04 | Detalle de artista (foto, descripción, álbumes asociados)       |
| HU05 | Listado de coleccionistas                                       |
| HU06 | Detalle de coleccionista (datos, álbumes y artistas favoritos)  |
| HU07 | Formulario de creación de álbum (campos + validación)           |
| HU08 | Formulario de asociación de track a álbum (campos + validación) |

### Capturas del prototipo

A continuación se presentan capturas de las pantallas principales del prototipo como respaldo de referencia visual:

> **HU01 — Catálogo de álbumes**  
<img width="274" height="571" alt="image" src="https://github.com/user-attachments/assets/7f5183a1-daa4-49ce-9f0c-d3ea3877a567" />


> **HU02 — Detalle de álbum**  
<img width="274" height="571" alt="image" src="https://github.com/user-attachments/assets/81d861b4-9716-46a4-899c-67068c5e5bdc" />


> **HU03 — Listado de artistas**  
<img width="274" height="571" alt="image" src="https://github.com/user-attachments/assets/3f642df0-f12c-43e8-8381-df596b79ef0c" />

> **HU04 — Detalle de artista**  
<img width="274" height="571" alt="image" src="https://github.com/user-attachments/assets/c74addf4-67d8-4751-9364-ef568e47bccb" />

> **HU05 — Listado de coleccionistas**  
<img width="274" height="571" alt="image" src="https://github.com/user-attachments/assets/2df926c6-bdd3-44bc-99bc-b221ca8c5d25" />

> **HU06 — Detalle de coleccionista**  
<img width="274" height="571" alt="image" src="https://github.com/user-attachments/assets/ee9f4500-9f0a-4f89-bcce-63bce2f1515f" />


> **HU07 — Formulario crear álbum**  
<img width="274" height="571" alt="image" src="https://github.com/user-attachments/assets/5cb03c4b-5e90-435d-aee7-93b68a117264" />

> **HU08 — Formulario asociar track**  
<img width="274" height="571" alt="image" src="https://github.com/user-attachments/assets/5583c563-9d0c-4511-837c-0678e1f53f84" />