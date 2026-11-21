<!-- BORRADOR: completar fecha y facilitador, y ajustar lo que el equipo realmente dijo en la retrospectiva. -->
# Retrospectiva
 
## Retrospectiva Scrum: Sprint 4
 
**Fecha:** __ de ________, 2026
**Facilitador:** (completar)
**Equipo:** ParkFinder
 
---
 
## Resumen del Sprint
 
**Objetivo del Sprint (Sprint Goal):** Que el dueño del parqueadero pueda ver sus reservas en tiempo real, validar el código del cliente y registrar el ingreso, el cobro y la salida de cada vehículo, y consultar sus ingresos, y que el cliente vea su historial de reservas y califique el parqueadero.
 
**Historias de usuario trabajadas:**
- **HU-12** — Historial de reservas del cliente (Parcialmente)
- **HU-13** — Calificación y comentarios del parqueadero
- **HU-22** — Visualización de reservas en tiempo real (admin)
- **HU-23** — Gestión del estado de las reservas
- **HU-24** — Historial de reservas e ingresos (admin)
- **HU-33** — Ingreso, cobro y salida de vehículos con placa
**Métricas Clave:**
- Puntos de historia comprometidos: 30 (HU-12: 3, HU-13: 3, HU-22: 8, HU-23: 3, HU-24: 5, HU-33: 8)
- Puntos de historia terminados: 27 (HU-12 quedó parcial: falta mostrar el valor de cada reserva y distinguir las canceladas)
- Velocidad del equipo: 27 puntos
---
 
## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
 
- **El recorrido del dueño quedó completo:** reserva, validación del código, ingreso con placa, cobro, salida y, después, calificación del cliente funcionan de punta a punta.
- **Pruebas sobre las reglas de dinero:** el cálculo del cobro por hora, día y noche quedó con 12 casos de prueba y las estadías con 11, además de 10 del historial de ingresos.
- **Dependencias dichas en voz alta desde el primer daily:** se acordó que HU-33 iba antes que HU-23 y HU-13, y eso evitó trabajo rehecho.
- **Trabajo repartido entre los tres:** Esteban 9 puntos, Dylan 8 y Javier 13.
- **Pantallas con pruebas:** la del código de reserva quedó con 17 tests.
### 2. ¿Qué nos frenó o detuvo? (Anclas)
 
- **HU-33 no estaba en el análisis inicial:** se agregó durante el desarrollo, pesa 8 puntos y resultó ser requisito de HU-23 (ingreso por reserva) y de HU-13 (calificar solo con salida registrada).
- **HU-12 quedó incompleta:** la tarjeta de la reserva no muestra el valor y las canceladas aparecen como vencidas.
- **Calificaciones sin tests del backend:** HU-13 se entregó sin pruebas automatizadas.
- **Carga desigual:** Javier cargó 13 de los 30 puntos, 8 de ellos en una sola historia.
- **El panel en tiempo real tiene retraso de hasta 5 s:** se eligió consultar cada 5 s en vez de websockets por simplicidad.
### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
 
- **Endpoints del dueño sin autenticación:** cualquiera que conozca el id de un administrador puede consultar sus reservas e ingresos (`/reservas/admin/{adminId}`, `/historial/admin/{adminId}`). Es el riesgo de HU-28, y ahora afecta datos de negocio.
- **Carga sobre la base compartida:** cada panel de dueño abierto consulta Neon cada 5 s, y con varios dueños la carga crece sin control.
- **Dinero como `double` en ingresos y cobros:** al sumar muchos valores pueden aparecer diferencias de redondeo.
- **Estado de la reserva inconsistente entre pantallas:** una reserva cancelada se muestra como vencida, lo que confunde a quien revisa su historial.
---
 
## Ideas de Mejora (Brainstorming)
 
- **[Idea 1]** → Cuando aparezca una historia nueva que bloquea a otras, reordenar el sprint ese mismo día y avisarlo en el daily.
- **[Idea 2]** → Cerrar HU-12: mostrar el valor de cada reserva y el estado "Cancelada".
- **[Idea 3]** → Escribir los tests del backend de calificaciones.
- **[Idea 4]** → Repartir las historias grandes (8 puntos) en dos personas.
- **[Idea 5]** → Aumentar el intervalo de consulta del panel o pasar a websockets cuando haya varios dueños.
- **[Idea 6]** → Hacer HU-28 antes de seguir agregando endpoints con datos del negocio.
---
 
## Plan de Acción (Action Items)
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Mostrar el valor de cada reserva y el estado "Cancelada" en "Mis reservas" | Esteban | HU-12 completa y probada con una reserva cancelada |
| 2 | Escribir los tests del backend de calificaciones | Esteban | Tests de calificar, repetir calificación y calificar sin salida registrada |
| 3 | Revisar el consumo del panel en tiempo real contra Neon | Dylan | Medición de consultas por minuto con 1 y con 5 paneles abiertos |
| 4 | Definir la política para historias nuevas a mitad de sprint | Todo el equipo | Regla escrita: qué se saca del sprint cuando entra una historia de 8 puntos |
| 5 | Evaluar `BigDecimal` o pesos enteros para ingresos y cobros | Javier | Propuesta revisada por el equipo |
| 6 | Priorizar HU-28 para el siguiente sprint | Esteban | HU-28 en el primer lugar del backlog del Sprint 5 |
 
---
 
## Notas y Conclusiones del Equipo
 
**Cierre:** La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables.
 
---
 
## Preguntas obligatorias
 
**¿Qué hicimos bien?**
Dejamos funcionando el recorrido completo del dueño y de la calificación, probamos las reglas de cobro con casos concretos, y nombramos las dependencias entre historias desde el primer daily.
 
**¿Qué no hicimos tan bien?**
Una historia grande y no prevista (HU-33) entró a mitad de sprint, HU-12 quedó incompleta y las calificaciones se entregaron sin tests del backend.
 
**¿Qué debemos mantener?**
Hablar de las dependencias entre historias en los dailies, y probar con casos concretos todo lo que toque dinero.
 
**¿Qué debemos evitar?**
Entregar historias sin pruebas, dejar que una persona cargue una historia de 8 puntos sin apoyo, y seguir agregando datos del negocio detrás de endpoints que no verifican quién pregunta.
 