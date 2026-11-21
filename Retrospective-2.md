# Retrospectiva 2

## Retrospectiva Scrum: Sprint 2

**Fecha:** 28 de Octubre, 2026
**Facilitador:** Giovanny Niño
**Equipo:** ParkFinder

---

## Resumen del Sprint

**Objetivo del Sprint (Sprint Goal):** Desarrollar la reservación de cupos y búsqueda de parqueaderos cercanos, junto con la gestión manual de ocupación de los parqueaderos desde el rol de administrador. Utilizando la base técnica estructura de proyecto, conexión a la BD y flujo de ramas, sobre la cual se esta construyendo el sistema de ParkFinder.

**Historias de usuario trabajadas:**
- **HU-03** — Búsqueda de parqueaderos cercanos
- **HU-21** — Gestión manual de ocupación y disponibilidad.
- **HU-06** — Reserva de un cupo con retención temporal. 


**Métricas Clave:**
- Puntos de historia comprometidos: 21 (HU-03: 5, HU-06: 8, HU-21: 8)
- Puntos de historia terminados: 20 (HU-03, HU-06, HU-21 completadas, pendiente la integración a la rama principal)
- Velocidad del equipo: 20 puntos

---

## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)

### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)

- **Definición clara de las historias de usuario:** trabajar sobre HU-03, HU-06 y HU-21 permitió que el equipo tuviera claridad sobre las funcionalidades que debía desarrollar durante el sprint.
- **Trabajo enfocado en funcionalidades prioritarias:** el equipo logró avanzar en la búsqueda de parqueaderos, la reserva de cupos y la gestión de ocupación y disponibilidad, cubriendo funcionalidades importantes para el funcionamiento de ParkFinder.
- **Desarrollo de las historias de usuario de principio a fin:** las tres historias comprometidas fueron desarrolladas y se consideran completadas, alcanzando 20 de los 21 puntos de historia comprometidos.
- **Uso de una base técnica previamente establecida:** contar con la estructura del proyecto, la conexión a la base de datos y el flujo de ramas permitió que el equipo pudiera concentrarse principalmente en la implementación de las nuevas funcionalidades.

### 2. ¿Qué nos frenó o detuvo? (Anclas)

- **Necesidad de mejorar la coordinación durante la integración:** desarrollar las historias de manera independiente facilita el avance, pero al momento de integrar los cambios es necesario contar con una coordinación adecuada para evitar conflictos y garantizar que las funcionalidades trabajen correctamente en conjunto.
- **Validación conjunta de las funcionalidades:** algunas funcionalidades pueden funcionar correctamente de manera individual, pero requieren una revisión integrada para comprobar que el flujo completo de ParkFinder se comporte como se espera.
- **Tiempo destinado a pruebas y validación: ** aunque los cambios se integraron correctamente en develop y el proyecto compiló, fue necesario dedicar tiempo adicional a validar que las funcionalidades desarrolladas respondieran correctamente a los escenarios planteados en las historias de usuario.
-** Ajustes durante el desarrollo:** algunas decisiones de implementación tuvieron que revisarse o ajustarse a medida que avanzaba el desarrollo, lo que pudo generar pequeños retrasos frente a la planificación inicial.




### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)

- **Riesgo de considerar una HU terminada antes de su integración:** debido a que las historias desarrolladas están relacionadas, existe el riesgo de que un cambio realizado en una funcionalidad afecte el comportamiento esperado de otra.
- **Riesgo de inconsistencias entre funcionalidades:** debido a que las historias desarrolladas están relacionadas, existe el riesgo de que un cambio realizado en una funcionalidad afecte el comportamiento esperado de otra.
- **Riesgo de reducir el tiempo para pruebas:**si el desarrollo consume la mayor parte del sprint, puede quedar menos tiempo disponible para realizar pruebas funcionales, correcciones y validaciones antes del cierre.


---

## Ideas de Mejora (Brainstorming)

- **[Idea 1]** → Establecer una revisión conjunta antes de integrar cada HU a la rama principal, verificando que la funcionalidad cumpla con sus criterios de aceptación.
- **[Idea 2]** → Realizar pruebas de integración de las funcionalidades de búsqueda, reserva y gestión de disponibilidad para comprobar que los diferentes componentes trabajen correctamente entre sí.
- **[Idea 3]** → Mantener una comunicación constante entre los integrantes cuando una historia dependa de cambios realizados por otro miembro del equipo.
- **[Idea 4]** → Reservar una parte del tiempo del sprint para integración, pruebas y corrección de posibles conflictos, evitando que estas actividades queden pendientes al cierre.
- **[Idea 5]** → Realizar una revisión técnica breve entre compañeros antes de cerrar una HU, con el objetivo de detectar posibles errores o inconsistencias.
- **[Idea 6]** → Evitar agregar cambios de alcance durante el sprint sin discutir previamente su impacto en las historias comprometidas.

---

## Plan de Acción (Action Items)

| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Integrar las HU-03, HU-06 y HU-21 a la rama principal | Todo el equipo | Las tres historias quedan integradas sin conflictos y disponibles en la rama principal |
| 2 | 	Definir que una HU solo se considere completamente terminada después de su integración y validación | Todo el equipo | La definición de terminado incluye desarrollo, integración y pruebas |
| 3 | Cambiar `hibernate-orm.schema-management.strategy` de `drop-and-create` a `update` en `application.yml` | Javier  | Confirmado que los datos persisten entre reinicios de Quarkus |
| 4 | Redactar guía corta de setup de entorno (Java, VS Code, emulador Android, adb reverse) | Esteban | Guía publicada en el wiki, probada por al menos un compañero |

---

## Notas y Conclusiones del Equipo
El Sprint 2 tuvo un resultado positivo, ya que se completaron las tres historias de usuario comprometidas: HU-03, HU-06 y HU-21. El equipo alcanzó 20 de los 21 puntos de historia, demostrando un buen nivel de cumplimiento del objetivo planteado.

**Cierre:** La retrospectiva permitió identificar que el equipo está avanzando adecuadamente en la construcción de las funcionalidades de ParkFinder, pero debe fortalecer el proceso de integración y validación para asegurar que el trabajo desarrollado individualmente se convierta efectivamente en una funcionalidad estable del producto.

---

## Preguntas obligatorias

**¿Qué hicimos bien?**

Completamos las tres historias de usuario planteadas para el sprint (backend y frontend): búsqueda de parqueaderos cercanos, gestión de ocupación y disponibilidad, y reserva de cupos. Alcanzamos 20 de los 21 puntos de historia comprometidos y mantuvimos el trabajo enfocado en funcionalidades importantes para ParkFinder.

**¿Qué no hicimos tan bien?**

No coordinamos con suficiente anticipación los momentos en los que una historia de usuario dependía de los avances o decisiones tomadas en otra HU desarrollada por un compañero. En algunos casos, fue necesario esperar a que determinada funcionalidad estuviera disponible para poder continuar con el desarrollo de la propia historia, lo que generó pequeños retrasos y ajustes en la planificación del trabajo.

**¿Qué debemos mantener?**

Debemos mantener la distribución clara de las historias de usuario, el trabajo enfocado en los objetivos del sprint y la colaboración entre los integrantes para desarrollar las funcionalidades prioritarias del sistema.

**¿Qué debemos evitar?**

Debemos evitar dejar la integración y las pruebas para el final del sprint. También debemos evitar considerar una historia completamente terminada únicamente porque su desarrollo individual está finalizado; es necesario integrarla y verificar su funcionamiento dentro del producto.













