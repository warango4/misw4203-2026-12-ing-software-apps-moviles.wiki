# Vinilos - Aplicacion Movil Android

Proyecto desarrollado para **The Software Design Company (TSDC)** como parte del curso de la maestría MISO de la Universidad de los Andes.

---

## Conformacion de equipo

**Nombre del equipo:** Los mejores

| Apellidos           | Nombres        | Email Uniandes                | Usuario GitHub  |
|---------------------|----------------|-------------------------------|-----------------|
| Arango Chavarria    | Wendy Maria    | w.arangoc@uniandes.edu.co     | warango4        |
| Echeverry Bohorquez | Andres Felipe  | a.echeverryb@uniandes.edu.co  | afecheverryb10  |
| Vega Guarin         | Juan Sebastian | js.vega1@uniandes.edu.co      | jsebasvegag     |
| Urian Villamil      | Julio Cesar    | j.urianv@uniandes.edu.co      | jurianvilla     |

---

## Franja de reunion

**Dia:** Lunes  
**Hora:** 6:00 PM (UTC-5, hora Colombia)  
**Duracion:** Máximo una hora, salvo que la situación requiera mayor dedicación  
**Canal de Reunión:** Microsoft Teams  
**Canal de Contacto:** Slack

---

## Reglas de trabajo en equipo

| Regla | Categoría          | Descripción |
|-------|--------------------|-------------|
| R1    | Puntualidad        | En caso de ser necesario, nos reuniremos los martes a las 7 PM para revisar las actividades de la semana, identificar las tareas que deben realizarse para la entrega correspondiente y distribuirlas entre los integrantes del grupo. La duración de cada sesión será de máximo una hora, excepto en aquellos casos en los que la situación requiera una mayor dedicación. |
| R2    | Comunicación       | Vamos a utilizar Slack como canal principal de comunicación para un contacto rápido y ágil del trabajo en grupo. |
| R3    | Calidad de trabajo | Llevar el control de las tareas e issues mediante el dashboard de GitHub. |
| R4    | Colaboración       | Cuando se trate de tareas de código y surjan dudas sobre la funcionalidad que se está desarrollando, se deberá comunicar al equipo para que otro integrante pueda brindar apoyo y así avanzar en el desarrollo. |
| R5    | Calidad de trabajo | Para integrar nuevas funcionalidades (features), se debe crear un Pull Request (PR). Con el fin de asegurar la calidad del código, el PR debe ser revisado por al menos un integrante del equipo antes de realizar el merge. |

### Metodologia

<p align="justify">
El equipo tendrá una sesión semanal los días martes a las 6:00 p. m. (hora COL). En este espacio se revisarán los temas de la semana, se aclararán dudas y se asignarán tareas de acuerdo con la prioridad y la afinidad con el perfil de cada integrante. Esto permitirá evitar cuellos de botella y optimizar el uso del tiempo. La comunicación se gestionará a través de Slack, donde se compartirán avances y se reportarán bloqueos de manera oportuna, con el fin de prevenir imprevistos que puedan afectar la entrega de las tareas.
</p>

---

## Stack Tecnológico

| Componente              | Tecnología / Versión                                                    |
|-------------------------|-------------------------------------------------------------------------|
| Lenguaje                | Kotlin 2.2.10                                                           |
| Arquitectura            | MVVM + Repository + Service Adapter                                     |
| Android Gradle Plugin   | 9.1.1                                                                   |
| Min SDK                 | API 21 (Android 5.0 Lollipop)                                           |
| Target / Compile SDK    | API 34 (Android 14)                                                     |
| Asincronismo            | Kotlin Coroutines                                                       |
| Navegación              | Jetpack Navigation Component 2.6.0                                      |
| Red                     | Retrofit 2 + Gson Converter                                             |
| Carga de imágenes       | Glide                                                                   |
| UI                      | Material Components 1.10.0                                              |
| Layouts                 | ConstraintLayout 2.1.4                                                  |
| Pruebas E2E             | Espresso 3.6.1                                                          |
| Pruebas unitarias       | JUnit 4.13.2 + Robolectric                                              |
| Cobertura               | JaCoCo                                                                  |
| Backend                 | https://vinyls-backend-miso-01cdf4b5b598.herokuapp.com                  |

---

## Secciones del proyecto

- [Inception](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Inception)
- [Sprint 1](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Sprint-1)
- [Sprint 2](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Sprint-2)
- [Sprint 3](https://github.com/warango4/misw4203-2026-12-ing-software-apps-moviles/wiki/Sprint-3)

---

## Repositorio Backend de referencia

https://github.com/TheSoftwareDesignLab/BackVynils

**Tecnología backend:** NestJS + TypeScript + TypeORM + Docker