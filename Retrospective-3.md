# Retrospectiva 3
 
## Retrospectiva Scrum: Sprint 3
 
**Fecha:** 26 de Octubre, 2026
**Facilitador:** Dylan Martinez
**Equipo:** ParkFinder
 
---
 
## Resumen del Sprint
 
**Objetivo del Sprint (Sprint Goal):** Permitir que el cliente reserve un cupo, lo pague, reciba su comprobante y pueda cancelar, y que el sistema libere automáticamente las reservas que no se pagan.
 
**Historias de usuario trabajadas:**
- **HU-06** — Reserva de un cupo con retención temporal
- **HU-07** — Pago mediante pasarela simulada
- **HU-08** — Confirmación de reserva según resultado del pago
- **HU-09** — Generación de comprobante de reserva
- **HU-10** — Cancelación de reserva
- **HU-11** — Liberación automática de reservas no pagadas
**Métricas Clave:**
- Puntos de historia comprometidos: 29 (Esteban: 10, Javier: 11, Dylan: 8)
- Puntos de historia terminados: 29
- Velocidad del equipo: 29 puntos
---
 
## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
 
- **Flujo crítico repartido en tres:** reserva (Javier), pago y confirmación (Esteban) y cancelación y liberación (Dylan) avanzaron en paralelo una vez definidos los estados de la reserva.
- **Cumplimiento total del compromiso:** se entregaron los 29 puntos.
- **Base estable del Sprint 2:** la disponibilidad y la ocupación ya estaban resueltas, por lo que la reserva pudo apoyarse en ellas.
### 2. ¿Qué nos frenó o detuvo? (Anclas)
 
- **Dependencia secuencial:** HU-07, HU-08 y HU-11 necesitaban el modelo y los estados de HU-06, así que el inicio de esas historias dependió de Javier.
- **Integración entre tres personas:** al repartir el flujo, probar la cadena completa exigió coordinación extra.
- **Reglas de tiempo difíciles de probar:** la retención temporal y la liberación automática obligan a esperar o simular el paso del tiempo para validarlas.
### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
 
- **Condiciones de carrera:** dos clientes podrían reservar el último cupo a la vez si la retención no es atómica.
- **Pasarela simulada:** el comportamiento real de una pasarela (rechazos, demoras, doble cobro) puede diferir del simulado.
- **Estados de reserva desalineados:** si cada historia interpreta distinto los estados (retenida, pagada, cancelada, vencida), se generan inconsistencias.
---
 
## Ideas de Mejora (Brainstorming)
 
- **[Idea 1]** → Compartir el modelo de estados de la reserva el primer día del sprint, para que las historias dependientes arranquen sin esperar.
- **[Idea 2]** → Documentar en el wiki el flujo de reserva, pago y liberación, con sus estados.
- **[Idea 3]** → Agregar pruebas de concurrencia al último cupo y pruebas con tiempos configurables para la liberación.
- **[Idea 4]** → Hacer una prueba de punta a punta del flujo entre los tres antes de cerrar el sprint.
---
 
## Plan de Acción (Action Items)
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Documentar el diagrama de estados de la reserva (retenida, pagada, cancelada, vencida) | Javier | Diagrama publicado en el wiki |
| 2 | Pruebas de concurrencia sobre el último cupo | Dylan | Test automatizado que falla si hay doble reserva |
| 3 | Prueba de punta a punta del flujo reserva → pago → comprobante → cancelación | Esteban | Escenario documentado y ejecutado sin errores |
| 4 | Hacer configurable el tiempo de retención para poder probarlo | Javier | Variable de configuración documentada |
 
---
 
## Notas y Conclusiones del Equipo
 
**Cierre:** La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables.
 
---
 
## Preguntas obligatorias
 
**¿Qué hicimos bien?**
Entregamos el flujo completo de reserva y pago repartido entre los tres, cumpliendo el 100% de los puntos comprometidos.
 
**¿Qué no hicimos tan bien?**
Compartimos tarde los estados de la reserva, lo que retrasó el arranque de las historias dependientes.
 
**¿Qué debemos mantener?**
La claridad en el orden de las dependencias y el uso de una pasarela simulada para avanzar sin bloquearnos.
 
**¿Qué debemos evitar?**
Dejar que historias encadenadas esperen un modelo que no se ha compartido con el resto del equipo.
 