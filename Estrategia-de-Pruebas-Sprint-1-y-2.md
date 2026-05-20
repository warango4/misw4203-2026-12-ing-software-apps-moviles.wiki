# Estrategia de Pruebas — Sprint 1 y 2

## 1. Objetivo

Verificar el correcto funcionamiento de las historias de usuario HU01 a HU06
mediante pruebas E2E automatizadas con Espresso y pruebas manuales sobre
dispositivos y emuladores Android.

Referenciar [archivo](https://uniandes-my.sharepoint.com/:w:/g/personal/js_vegag1_uniandes_edu_co/IQBHXdC_1CniSK3nIsjEJPY4Ae7fJqak4qw6HTaKNY7iY6g?e=2xoW5y) con estrategia de pruebas detallada para más información

---

## 2. Alcance

| HU   | Nombre                                              | Tipo de prueba            |
|------|-----------------------------------------------------|---------------------------|
| HU01 | Consultar catálogo de álbumes                       | E2E automatizada + manual |
| HU02 | Consultar información detallada de un álbum         | E2E automatizada + manual |
| HU03 | Consultar listado de artistas                       | E2E automatizada + manual |
| HU04 | Consultar información detallada de un artista       | E2E automatizada + manual |
| HU05 | Consultar listado de coleccionistas                 | E2E automatizada + manual |
| HU06 | Consultar la información detallada de coleccionista | E2E automatizada + manual |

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

### 5.1. Resumen Ejecutivo

<p align="justify">
La ejecución de la suite de pruebas de la Iteración 2 muestra resultados sólidos frente a los tres objetivos planteados. OB01 se cumple satisfactoriamente: se implementaron 33 escenarios E2E cubriendo las 6 historias de usuario del sprint, y el 100% de ellos pasa en un tiempo dentro del umbral de 5 minutos. OB02 se cumple satisfactoriamente: las 6 HUs implementadas cuentan con al menos una prueba unitaria, las pruebas unitarias pasan al 100%, y la cobertura JaCoCo sobre la lógica de negocio alcanzó el 99%, superando el umbral del 80%. OB03 se cumple satisfactoriamente: no se registraron defectos críticos (crashes o excepciones no controladas) en ninguna de las funcionalidades implementadas. El veredicto general es que la aplicación es funcionalmente estable y con alta cobertura en su lógica de negocio; el único pendiente antes de la entrega final es completar el desarrollo de las funcionalidades y escenarios para HU07 y HU08.
</p>

---

### 5.2. Resultados por Objetivo

#### OB01 — Pruebas E2E con Espresso

| Métrica                               | Valor Obtenido | Umbral Esperado | ¿Cumple? |
|---------------------------------------|----------------|-----------------|----------|
| Escenarios E2E implementados          | 33             | ≥ 30            | Sí       |
| Escenarios E2E pasando                | 33 (100%)      | 100%            | Sí       |
| Escenarios E2E fallando               | 0              | 0               | Sí       |
| Cobertura sobre escenarios planteados | 100% (33/33)   | ≥ 85%           | Sí       |
| Tiempo de ejecución de la suite E2E   | 3 m 03 s       | < 5 min         | Sí       |

#### OB02 — Pruebas Unitarias

| Métrica                                | Valor Obtenido   | Umbral Esperado | ¿Cumple? |
|----------------------------------------|------------------|-----------------|----------|
| Cobertura de pruebas unitarias (%)     | 99% ¹            | ≥ 80%           | Sí       |
| HUs con al menos un caso unitario      | 6 / 8            | 8 / 8           | Parcial  |
| Total de pruebas unitarias pasando     | 78 (100%)        | 100%            | Sí       |

> ¹ Medición restringida a la lógica de negocio. Se excluyen del cómputo data classes, Fragments, Adapters e infraestructura de red, ya que no contienen lógica testeable.

#### OB03 — Gestión de Defectos

| Métrica                                    | Valor Obtenido | Umbral Esperado | ¿Cumple? |
|--------------------------------------------|----------------|-----------------|----------|
| Total de defectos reportados en GitHub     | 0              | —               | Sí       |
| Defectos críticos (crashes / excepciones)  | 0              | 0 al cierre     | Sí       |
| Defectos de severidad Alta                 | 0              | —               | Sí       |
| Defectos de severidad Media / Baja         | 0              | —               | Sí       |
| Defectos resueltos al cierre               | N/D            | 100% críticos   | Sí       |

---

### 5.3. Resultados por Historia de Usuario

| HU   | Descripción                         | E2E Pasando / Total | Unitaria | Defectos encontrados |
|------|-------------------------------------|---------------------|----------|----------------------|
| HU01 | Consultar catálogo de álbumes       | 4 / 4               | Sí       | Ninguno              |
| HU02 | Consultar detalle de álbum          | 5 / 5               | Sí       | Ninguno              |
| HU03 | Consultar listado de artistas       | 4 / 4               | Sí       | Ninguno              |
| HU04 | Consultar detalle de artista        | 5 / 5               | Sí       | Ninguno              |
| HU05 | Consultar listado de coleccionistas | 6 / 6               | Sí       | Ninguno              |
| HU06 | Consultar detalle de coleccionista  | 6 / 6               | Sí       | Ninguno              |
| HU07 | Crear un álbum                      | N/D                 | No       | N/D                  |
| HU08 | Asociar tracks con un álbum         | N/D                 | No       | N/D                  |

---

### 5.4. Registro de Defectos

> No se registraron defectos durante la ejecución de la suite de pruebas de la Iteración 2. La tabla se mantiene como plantilla para futuras iteraciones.

| ID | Issue GitHub | HU Afectada | Severidad | Descripción breve       | Estado | API del dispositivo |
|----|--------------|-------------|-----------|-------------------------|--------|---------------------|
| —  | —            | —           | —         | Sin defectos reportados | —      | —                   |

---

### 5.5. Evidencias de Ejecución

> Los reportes no se versionan en el repositorio. Usar los comandos indicados para regenerarlos localmente.

| Tipo de Prueba                  | Herramienta         | Comando de ejecución                              | Artefacto generado                                                         |
|---------------------------------|---------------------|---------------------------------------------------|----------------------------------------------------------------------------|
| Pruebas unitarias e integración | JUnit + Robolectric | `./gradlew test`                                  | `build/reports/tests/testDebugUnitTest/index.html`                         |
| Pruebas E2E                     | Espresso            | `./gradlew connectedAndroidTest`                  | Reporte en consola / CI                                                    |
| Cobertura de código             | JaCoCo              | `./gradlew jacocoUnitTestReport`                  | `build/reports/jacoco/jacocoUnitTestReport/html/index.html`                |
| Pruebas de rendimiento          | JMeter              | `jmeter -t jmeter/vinilos_api_performance.jmx`   | `jmeter/results/vinilos_results.jtl`                                       |
| Pruebas exploratorias           | Manual (capturas)   | N/A — ejecución manual                            | Capturas adjuntas en el issue correspondiente                              |

---

### 5.6. Lecciones Aprendidas y Recomendaciones

**¿Qué funcionó bien en la estrategia de pruebas?**

<p align="justify">
Se implementaron pruebas unitarias, de integración y E2E para todas las historias de usuario desarrolladas en el sprint, validando que las funcionalidades se comportan de la manera esperada. La ejecución de la suite E2E alcanzó un 100% de escenarios pasando sin ningún fallo, y no se detectó ningún crash ni excepción no controlada en las funcionalidades cubiertas. El tiempo de ejecución de la suite Espresso (3 m 03 s) se mantuvo dentro del umbral establecido. Adicionalmente, la tarea <code>jacocoUnitTestReport</code> fue configurada para medir cobertura sobre la lógica de negocio (ViewModels y Repositories), alcanzando así un 99% de coverage en estos archivos.
</p>

**¿Qué dificultades se encontraron durante la ejecución?**

<p align="justify">
La compatibilidad entre la versión de Espresso y el nivel de API de Android representó un obstáculo significativo. Fue necesario iterar sobre distintas combinaciones hasta encontrar una configuración estable: Espresso 3.5.1 con API 34. Esta restricción limita la ejecución de las pruebas E2E a emuladores o dispositivos con dicho nivel de API, lo que puede afectar la reproducibilidad en entornos con versiones diferentes.
</p>

**¿Qué ajustaríamos para la siguiente iteración?**

<p align="justify">
Se deben completar los escenarios E2E para HU07 y HU08 con el objetivo de cubrir la totalidad de las historias del MVP. Adicionalmente, los tests E2E actuales usan <code>Thread.sleep()</code> para esperar la carga de datos, lo que los hace innecesariamente lentos y frágiles ante variaciones en el tiempo de respuesta; en la siguiente iteración se debe migrar a mecanismos de sincronización propios de Espresso como <code>IdlingResource</code>, que bloquean la ejecución solo el tiempo necesario y eliminan las esperas fijas.
</p>

---

### 5.7. Adjuntos de pruebas de ejecución Sprint 1

<img width="1167" height="299" alt="image" src="https://github.com/user-attachments/assets/0ce4df86-26e4-4471-9f1a-f9be76f5e4de" />

<img width="1373" height="879" alt="image" src="https://github.com/user-attachments/assets/527041ec-7ec7-4281-a5f4-8bab586bce0e" />

<img width="1122" height="443" alt="image" src="https://github.com/user-attachments/assets/a3bedc58-8791-44c4-bd69-17073ac88477" />

---

### 5.8. Adjuntos de pruebas de ejecución Sprint 2

<img width="1167" height="879" alt="image" src="https://github.com/user-attachments/assets/c3da4a82-56b6-4275-807b-0de55058bc68" />

<img width="1167" height="879" alt="image" src="https://github.com/user-attachments/assets/6bb2e70a-1844-4569-b571-7564792d818d" />

<img width="1167" height="879" alt="image" src="https://github.com/user-attachments/assets/ae808c07-5c74-4526-8ed1-7a84ce350e89" />