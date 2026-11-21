# Retrospectiva 4
 
## Retrospectiva Scrum: Sprint 4
 
**Fecha:** 8 de Noviembre, 2026
**Facilitador:** Javier Niño
**Equipo:** ParkFinder
 
---
 
## Resumen del Sprint
 
**Objetivo del Sprint (Sprint Goal):** Darle al dueño del parqueadero las herramientas para operar su negocio (reservas en tiempo real, estados, historial, ingresos y control de vehículos) y al cliente su historial y calificaciones.
 
**Historias de usuario trabajadas:**
- **HU-12** — Historial de reservas del cliente (Parcial)
- **HU-13** — Calificación y comentarios del parqueadero
- **HU-22** — Visualización de reservas en tiempo real (administrador)
- **HU-23** — Gestión del estado de las reservas
- **HU-24** — Historial de reservas e ingresos
- **HU-33** — Ingreso, cobro y salida de vehículos con placa (nueva)
**Métricas Clave:**
- Puntos de historia comprometidos: 30 (Esteban: 11, Javier: 8, Dylan: 11)
- Puntos de historia terminados: 27 (HU-12 quedó parcial)
- Velocidad del equipo: 27 puntos
---
 
## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
 
- **Carga repartida entre los tres:** 11 / 8 / 11 puntos, con cada uno a cargo de un frente distinto (historial y calificaciones, ingreso y cobro, reservas del dueño).
- **Reutilización de lo ya construido:** reservas, pagos y tarifas de sprints anteriores sirvieron de base para el historial, los ingresos y el cobro por placa.
- **Valor visible para el dueño:** el sistema ya cubre la operación diaria, no solo la reserva del cliente.
### 2. ¿Qué nos frenó o detuvo? (Anclas)
 
- **Historia nueva grande (HU-33, 8 puntos):** apareció durante el sprint y entró sin retirar otra historia.
- **Historial de cliente incompleto:** HU-12 necesita el valor y el estado "Cancelada", datos que dependen de pagos y cancelaciones del Sprint 3.
- **Mucha dependencia de datos de otros módulos:** historial, ingresos y estados de reservas leen la misma información y requieren coordinación.
### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
 
- **Cobro y salida con placa:** un error en el cálculo de tiempo o tarifa afecta dinero real del dueño.
- **Inconsistencia entre reserva y vehículo físico:** una reserva pagada y un vehículo que ingresa sin reserva deben convivir sin descuadrar los cupos.
- **Control de acceso aún pendiente:** el dueño solo debería ver sus reservas e ingresos, y eso depende de HU-28 (Sprint 5).
---
 
## Ideas de Mejora (Brainstorming)
 
- **[Idea 1]** → Cuando surja una historia nueva grande, decidir en el momento qué historia sale del sprint.
- **[Idea 2]** → Pruebas con casos límite del cobro (cambio de hora a noche, cambio de día, tiempo cero).
- **[Idea 3]** → Terminar HU-12 con los datos de valor y estado "Cancelada" al inicio del Sprint 5.
- **[Idea 4]** → Priorizar HU-28 al inicio del Sprint 5 para cerrar el riesgo de acceso entre dueños.
---
 
## Plan de Acción (Action Items)
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Completar HU-12: mostrar valor y estado "Cancelada" | Esteban | Historial muestra ambos datos con prueba manual |
| 2 | Pruebas con casos límite del cobro por tarifas | Javier | Tests automatizados para hora, día y noche |
| 3 | Verificar que cada admin solo vea sus datos (reservas, ingresos y vehículos) | Dylan | Prueba con dos administradores distintos |
| 4 | Revisión cruzada de HU-33 | Esteban / Dylan | Al menos un revisor distinto del autor |
 
---
 
## Notas y Conclusiones del Equipo
 
**Cierre:** La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables.
 
---
 
## Preguntas obligatorias
 
**¿Qué hicimos bien?**
Repartimos la carga entre los tres, reutilizamos módulos previos y entregamos las herramientas de gestión del dueño, incluida una historia nueva muy relevante.
 
**¿Qué no hicimos tan bien?**
Dejamos HU-12 parcial y aceptamos HU-33 sin sacar otra historia del sprint.
 
**¿Qué debemos mantener?**
La distribución de puntos entre los tres integrantes y la reutilización de lo ya construido.
 
**¿Qué debemos evitar?**
Agregar historias grandes a mitad de sprint sin ajustar el alcance, y dejar datos del historial para después.
 