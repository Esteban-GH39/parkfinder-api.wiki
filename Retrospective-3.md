<!-- BORRADOR: completar fecha y facilitador, y ajustar lo que el equipo realmente dijo en la retrospectiva. -->
# Retrospectiva
 
## Retrospectiva Scrum: Sprint 3
 
**Fecha:** __ de ________, 2026
**Facilitador:** (completar)
**Equipo:** ParkFinder
 
---
 
## Resumen del Sprint
 
**Objetivo del Sprint (Sprint Goal):** Que un cliente pueda reservar un cupo, pagarlo con la pasarela simulada, recibir su comprobante y cancelar la reserva, y que los cupos de las reservas que no se pagan se liberen automáticamente.
 
**Historias de usuario trabajadas:**
- **HU-06** — Reserva de un cupo con retención temporal
- **HU-07** — Pago mediante pasarela simulada
- **HU-08** — Confirmación de reserva según resultado del pago
- **HU-09** — Generación de comprobante de reserva
- **HU-10** — Cancelación de reserva
- **HU-11** — Liberación automática de reservas no pagadas
**Métricas Clave:**
- Puntos de historia comprometidos: 29 (HU-06: 8, HU-07: 5, HU-08: 5, HU-09: 3, HU-10: 3, HU-11: 5)
- Puntos de historia terminados: 29 (las seis historias completas)
- Velocidad del equipo: 29 puntos
---
 
## Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
 
- **Una clase de tests por historia:** `ReservaServicioHu06Test`, `PagoServicioHu07Test`, `PagoServicioHu08Test`, `ReservaServicioHu10Test` y `LiberacionReservasJobHu11Test` permiten ver de un vistazo qué cubre cada HU.
- **Valores de negocio como parámetros y no fijos en el código:** la retención, los intentos de pago, el plazo de cancelación, la frecuencia de liberación y el costo de la reserva se cambian por configuración.
- **Pasarela detrás de una interfaz:** `PasarelaPago` aísla la simulada, y la regla de la tarjeta terminada en 0000 permitió probar el rechazo sin depender de nada externo.
- **Decisiones tomadas a tiempo:** qué hacer con una retención vencida se resolvió en el sprint anterior con la liberación automática, y no apareció como bloqueo.
### 2. ¿Qué nos frenó o detuvo? (Anclas)
 
- **Las seis historias eran de una sola persona:** los 29 puntos del sprint estaban asignados a Dylan. Esteban y Javier solo pudieron apoyar con la pantalla de pago y con pendientes del sprint anterior.
- **Historias encadenadas que no se pueden paralelizar:** pago, confirmación y comprobante dependen del resultado de la anterior, así que no hubo manera de repartirlas.
- **El backlog no reflejó lo que ya estaba hecho:** HU-06 venía avanzada desde el Sprint 2 según los dailies, pero figuraba como trabajo del Sprint 3, lo que hace confusas las métricas de ambos sprints.
- **Comprobante sin tests propios:** HU-09 se probó a mano.
- **Cancelar no devuelve el dinero:** HU-10 solo libera el cupo, porque todavía no hay dónde reembolsar.
- **Parqueaderos sin coordenadas:** HU-03 quedó parcial y la ruta o la búsqueda por distancia no se pueden construir sin latitud y longitud.
### 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
 
- **Endpoints sin autenticación:** `/reservas`, `/pagos` y `/comprobante` confían en el `clienteId` que viene en la petición. Con reservas y pagos de por medio, cualquiera que conozca un id podría actuar por otro (HU-28 sigue pendiente).
- **Concurrencia sobre el último cupo:** dos clientes reservando a la vez el último cupo es el caso más delicado de HU-06, y los tests actuales son unitarios, sin una prueba de concurrencia real.
- **El job de liberación en varias instancias:** si algún día se despliega más de una instancia de la API, el job correría duplicado en cada una.
- **Dinero como `double`:** los valores monetarios usan decimales binarios, con riesgo de errores de redondeo cuando haya sumas y comisiones.
- **Solo hay pasarela simulada:** no hay ninguna prueba contra una pasarela real.
---
 
## Ideas de Mejora (Brainstorming)
 
- **[Idea 1]** → Repartir desde la planificación las historias encadenadas entre dos personas (backend y frontend) en lugar de dárselas todas a una.
- **[Idea 2]** → Actualizar el backlog el mismo día en que una HU se adelanta o se mueve de sprint.
- **[Idea 3]** → Escribir los tests del comprobante y una prueba de concurrencia para el último cupo.
- **[Idea 4]** → Adelantar HU-28 (token y verificación del rol) antes de seguir agregando funcionalidad con dinero.
- **[Idea 5]** → Evaluar usar `BigDecimal` o pesos enteros para los valores monetarios.
- **[Idea 6]** → Agregar latitud y longitud al registro de parqueaderos para habilitar la búsqueda por distancia.
---
 
## Plan de Acción (Action Items)
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
|---|---|---|---|
| 1 | Escribir los tests automatizados del comprobante (HU-09) | Dylan | Tests que cubran comprobante con pago aprobado y sin pago aprobado |
| 2 | Hacer una prueba de concurrencia de dos reservas sobre el último cupo | Dylan | Solo una de las dos reservas queda retenida |
| 3 | Repartir las historias encadenadas del siguiente sprint entre dos personas | Todo el equipo | Cada HU del sprint con un responsable y un apoyo definidos en la planificación |
| 4 | Actualizar el backlog cuando una HU se adelanta o cambia de sprint | Esteban | Backlog y dailies coinciden en el sprint de cada HU |
| 5 | Proponer el diseño de token y roles para HU-28 | Esteban | Documento corto con la propuesta, revisado por el equipo |
| 6 | Agregar latitud y longitud al modelo de parqueaderos | Javier | Campos en el registro, la edición y la consulta del parqueadero |
 
---
 
## Notas y Conclusiones del Equipo
 
**Cierre:** La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables.
 
---
 
## Preguntas obligatorias
 
**¿Qué hicimos bien?**
Cerramos las seis historias del flujo de reserva y pago con pruebas por historia, dejamos los límites del negocio como parámetros configurables y aislamos la pasarela detrás de una interfaz.
 
**¿Qué no hicimos tan bien?**
Concentramos todas las historias del sprint en una sola persona, no actualizamos el backlog cuando una HU se adelantó, y dejamos el comprobante sin tests propios.
 
**¿Qué debemos mantener?**
Una clase de tests por historia, los parámetros configurables y el trabajo detrás de interfaces para poder cambiar piezas simuladas por reales.
 
**¿Qué debemos evitar?**
Asignar a una sola persona todo un sprint de historias encadenadas, exponer dinero y reservas sin verificar quién es el usuario, y dejar sin pruebas piezas que otras historias van a usar.
 