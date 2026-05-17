# Estrategia de Pruebas — Sprint 3

## 1. Objetivo

Verificar el correcto funcionamiento de las historias de usuario HU07 y HU08
mediante pruebas E2E automatizadas con Espresso y pruebas manuales sobre
dispositivos y emuladores Android.

Referenciar [archivo](https://uniandes-my.sharepoint.com/:w:/g/personal/w_arangoc_uniandes_edu_co/IQBkK3_4auKkTICmOpQo-hTdAdNjsDiuFMQgSYGoIKiR1r4?e=d6Kpqd) con estrategia de pruebas detallada para más información



---

## 2. Alcance

| HU   | Nombre                      | Tipo de prueba            |
|------|-----------------------------|---------------------------|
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

### 5.1. Resumen Ejecutivo

TBD

---

### 5.2. Resultados por Objetivo

#### OB01 — Pruebas E2E con Espresso

| Métrica | Valor Obtenido | Umbral Esperado | ¿Cumple? |
|---|---|---|---|
| Escenarios E2E implementados | 33 | ≥ 30 | Sí |
| Escenarios E2E pasando | 30 (100%) | 100% | Sí |
| Escenarios E2E fallando | 0 | 0 | Sí |
| Cobertura sobre escenarios planteados | 100% (33/30) | ≥ 85% | Sí |
| Tiempo de ejecución de la suite E2E | 3 m 03 s | < 5 min | Sí |

#### OB02 — Pruebas Unitarias

| Métrica | Valor Obtenido | Umbral Esperado | ¿Cumple? |
|---|---|---|---|
| Cobertura de pruebas unitarias (%) | 99% ¹ | ≥ 80% | Sí |
| HUs con al menos un caso unitario | 6 / 8 | 8 / 8 | Parcial |
| Total de pruebas unitarias pasando | 78 (100%) | 100% | Sí |

> ¹ Medición restringida a la lógica de negocio. Se excluyen del cómputo data classes, Fragments, Adapters e infraestructura de red, ya que no contienen lógica testeable.

#### OB03 — Gestión de Defectos

| Métrica | Valor Obtenido | Umbral Esperado | ¿Cumple? |
|---|---|---|---|
| Total de defectos reportados en GitHub | 0 | — | Sí |
| Defectos críticos (crashes / excepciones) | 0 | 0 al cierre | Sí |
| Defectos de severidad Alta | 0 | — | Sí |
| Defectos de severidad Media / Baja | 0 | — | Sí |
| Defectos resueltos al cierre | N/D | 100% críticos | Sí |

---

### 5.3. Resultados por Historia de Usuario

| HU   | Descripción                              | E2E Pasando / Total | Unitaria | Defectos encontrados |
|------|------------------------------------------|---------------------|----------|----------------------|
| HU01 | Consultar catálogo de álbumes            | 4 / 4               | Sí       | Ninguno              |
| HU02 | Consultar detalle de álbum               | 5 / 5               | Sí       | Ninguno              |
| HU03 | Consultar listado de artistas            | 4 / 4               | Sí       | Ninguno              |
| HU04 | Consultar detalle de artista             | 5 / 5               | Sí       | Ninguno              |
| HU05 | Consultar listado de coleccionistas      | 6 / 6               | Sí       | Ninguno              |
| HU06 | Consultar detalle de coleccionista       | 6 / 6               | Sí       | Ninguno              |
| HU07 | Crear un álbum                           | N/D                 | No       | N/D                  |
| HU08 | Asociar tracks con un álbum              | N/D                 | No       | N/D                  |

---

### 5.4. Registro de Defectos

> No se registraron defectos durante la ejecución de la suite de pruebas de la Iteración 2. La tabla se mantiene como plantilla para futuras iteraciones.

| ID | Issue GitHub | HU Afectada | Severidad | Descripción breve | Estado | API del dispositivo |
|---|---|---|---|---|---|---|
| — | — | — | — | Sin defectos reportados | — | — |

---

### 5.5. Evidencias de Ejecución

> Los reportes no se versionan en el repositorio. Usar los comandos indicados para regenerarlos localmente.

| Tipo de Prueba | Herramienta | Comando de ejecución | Artefacto generado |
|---|---|---|---|
| Pruebas unitarias e integración | JUnit + Robolectric | `./gradlew test` | `build/reports/tests/testDebugUnitTest/index.html` |
| Pruebas E2E | Espresso | `./gradlew connectedAndroidTest` | Reporte en consola / CI |
| Cobertura de código | JaCoCo | `./gradlew jacocoUnitTestReport` | `build/reports/jacoco/jacocoUnitTestReport/html/index.html` |
| Pruebas de rendimiento | JMeter | `jmeter -t jmeter/vinilos_api_performance.jmx` | `jmeter/results/vinilos_results.jtl` |
| Pruebas exploratorias | Manual (capturas) | N/A — ejecución manual | Capturas adjuntas en el issue correspondiente |

---

### 5.6. Lecciones Aprendidas y Recomendaciones

**¿Qué funcionó bien en la estrategia de pruebas?**

TBD

**¿Qué dificultades se encontraron durante la ejecución?**

La compatibilidad entre la versión de Espresso y el nivel de API de Android representó un obstáculo significativo. Fue necesario iterar sobre distintas combinaciones hasta encontrar una configuración estable: Espresso 3.5.1 con API 34. Esta restricción limita la ejecución de las pruebas E2E a emuladores o dispositivos con dicho nivel de API, lo que puede afectar la reproducibilidad en entornos con versiones diferentes.

**¿Qué ajustaríamos para la siguiente iteración?**

TBD

---

### 5.7. Adjuntos de pruebas de ejecución Sprint 3

TBD

--- 


