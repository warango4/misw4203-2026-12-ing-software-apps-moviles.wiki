# Estrategia de Pruebas — Sprint 1

## 1. Objetivo

Verificar el correcto funcionamiento de las historias de usuario HU01 y HU02
mediante pruebas E2E automatizadas con Espresso y pruebas manuales sobre
dispositivos y emuladores Android.

Referenciar [archivo](https://uniandes-my.sharepoint.com/:w:/g/personal/w_arangoc_uniandes_edu_co/IQD-47vT-9cCS5qa9Ed_YsFEAXvbQabDiHGMlqWzAtTtehU?e=70dw5G) con estrategia de pruebas detallada para más información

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

## 4. Criterios de aceptación de las pruebas

- Todos los casos automatizados deben ejecutarse sin errores en el emulador
  con API mayor o igual a 24 y menor o igual a 34.
- Ninguna prueba debe generar un crash o ANR durante la ejecución.
- Los casos manuales deben ejecutarse en al menos un dispositivo físico o
  emulador antes de la entrega del sprint.

---

## 5. Reporte de defectos

Los defectos encontrados durante la ejecución de las pruebas se registran como
issues en GitHub con la etiqueta `bug`.
