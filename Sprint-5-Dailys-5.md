## Daily 3. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU028](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-28) / [HU029](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-29) | Esteban Giron | Dejó funcionando el token (JWT) con verificación del rol en cada endpoint y la billetera de saldo (recarga, movimientos y pago con saldo) | Ninguno | **Cerrar HU-28 y HU-29** y apoyar a Javier y Dylan con las notificaciones y la comisión |
| [HU014](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-14) / [HU026](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-26) / [HU030](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-30) | Javier Niño | Terminó el reembolso al saldo al cancelar una reserva. Avanzó la notificación al administrador, pero hoy solo se refresca el panel | Las notificaciones de estado aún no están implementadas y falta definir el canal de notificación activa | **Cerrar HU-30**; definir el canal e implementar HU-14 y completar HU-26 |
| [HU015](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-15) / [HU027](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-27) | Dylan Martinez | Preparó el modelo para registrar la comisión por reserva pagada y revisó las alertas de disponibilidad | Falta definir el porcentaje de comisión de la plataforma | Acordar el porcentaje e implementar HU-27; luego HU-15 reutilizando el canal de notificaciones |
 
---
 
## Daily 2. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU028](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-28) / [HU029](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-29) | Esteban Giron | Avanzó el control de acceso por rol y la billetera (recarga y movimientos) | Ninguno | Terminar el pago con saldo y exponer el saldo para el reembolso de Javier |
| [HU030](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-30) / [HU026](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-26) | Javier Niño | Avanzó el reembolso al cancelar y la notificación de nuevas reservas | HU-30 necesita la billetera de HU-29 | Integrar el reembolso con el saldo e iniciar HU-14 |
| [HU027](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-27) | Dylan Martinez | Revisó dónde se calcula el valor de la reserva para aplicar la comisión | Falta definir el porcentaje | Acordar el porcentaje con el equipo |
 
---
 
## Daily 1. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU028](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-28) | Esteban Giron | Planeó el sprint y priorizó HU-28 por ser la base de seguridad del sistema | Ninguno | Implementar JWT y verificar el rol en cada endpoint |
| [HU014](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-14) | Javier Niño | Revisó los eventos de reserva que generan notificación (confirmación, cancelación y vencimiento) | Ninguno | Empezar con HU-26 y HU-30 |
| [HU015](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-15) | Dylan Martinez | Revisó la disponibilidad y el flujo de pago para ubicar las alertas y la comisión | Ninguno | Preparar HU-27 y HU-15 |
 