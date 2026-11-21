# Dailys Sprint 5
 
## Daily 5. Fecha: 22/11/2026 - Hora: 7:00 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU028](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9028-%E2%80%90-Control-de-acceso-y-permisos-por-rol) / [HU029](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9029-%E2%80%90-Billetera-de-saldo%3A-recarga%2C-movimientos-y-pago-con-saldo) | Esteban Giron | HU-28 y HU-29 quedaron funcionando con pruebas | Ninguno | **Cerrar HU-28 y HU-29** y apoyar a Javier y Dylan con las notificaciones y la comisión |
| [HU014](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9014-%E2%80%90-Notificaciones-de-estado-de-la-reserva) / [HU026](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9026-%E2%80%90-Notificación-de-nuevas-reservas-al-administrador) / [HU030](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9030-%E2%80%90-Reembolso-al-saldo-al-cancelar-una-reserva) | Javier Niño | Cerró HU-30. HU-26 sigue parcial (solo refresca el panel) y HU-14 está pendiente | Falta el canal de notificación activa | **Cerrar HU-30**; implementar HU-14 y completar HU-26 con el canal elegido |
| [HU015](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9015-%E2%80%90-Alertas-de-disponibilidad-por-zona-o-parqueadero) / [HU027](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9027-%E2%80%90-Cálculo-de-comisión-de-la-plataforma) | Dylan Martinez | Sin avances cerrados en HU-27 y HU-15 | Falta definir el porcentaje de comisión y el canal de notificaciones | Acordar el porcentaje, implementar HU-27 y luego HU-15 |
 
---
 
## Daily 4. Fecha: 19/11/2026 - Hora: 7:00 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU028](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9028-%E2%80%90-Control-de-acceso-y-permisos-por-rol) / [HU029](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9029-%E2%80%90-Billetera-de-saldo%3A-recarga%2C-movimientos-y-pago-con-saldo) | Esteban Giron | Terminó la billetera con recarga, movimientos y pago con saldo, y expuso el saldo para el reembolso | Ninguno | Pruebas de consistencia de saldo y abrir los PR |
| [HU014](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9014-%E2%80%90-Notificaciones-de-estado-de-la-reserva) / [HU026](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9026-%E2%80%90-Notificación-de-nuevas-reservas-al-administrador) / [HU030](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9030-%E2%80%90-Reembolso-al-saldo-al-cancelar-una-reserva) | Javier Niño | Terminó el reembolso al saldo al cancelar una reserva | Las notificaciones de estado (HU-14) aún no están implementadas | Abrir el PR de HU-30 y elegir el canal para HU-14 |
| [HU015](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9015-%E2%80%90-Alertas-de-disponibilidad-por-zona-o-parqueadero) / [HU027](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9027-%E2%80%90-Cálculo-de-comisión-de-la-plataforma) | Dylan Martinez | Revisó cómo reutilizar el canal de notificaciones para las alertas de disponibilidad | Sin el porcentaje de comisión y sin el canal, HU-15 y HU-27 no avanzan | Acordar ambos puntos con el equipo y retomar HU-27 y HU-15 |
 
---
 
## Daily 3. Fecha: 16/11/2026 - Hora: 7:00 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU028](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9028-%E2%80%90-Control-de-acceso-y-permisos-por-rol) / [HU029](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9029-%E2%80%90-Billetera-de-saldo%3A-recarga%2C-movimientos-y-pago-con-saldo) | Esteban Giron | Terminó HU-28: cada endpoint verifica el rol. Inició la billetera (recarga y movimientos) | Ninguno | Terminar la billetera y el pago con saldo |
| [HU014](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9014-%E2%80%90-Notificaciones-de-estado-de-la-reserva) / [HU026](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9026-%E2%80%90-Notificación-de-nuevas-reservas-al-administrador) / [HU030](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9030-%E2%80%90-Reembolso-al-saldo-al-cancelar-una-reserva) | Javier Niño | Avanzó HU-26, pero hoy solo se refresca el panel y no hay aviso activo | Falta decidir el canal de notificación activa (push o correo) | Proponer un canal al equipo e integrar el reembolso con el saldo |
| [HU015](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9015-%E2%80%90-Alertas-de-disponibilidad-por-zona-o-parqueadero) / [HU027](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9027-%E2%80%90-Cálculo-de-comisión-de-la-plataforma) | Dylan Martinez | Revisó cómo se calcularía la comisión por reserva pagada | Sigue pendiente el porcentaje | Definir el porcentaje y avanzar HU-27 |
 
---
 
## Daily 2. Fecha: 12/11/2026 - Hora: 7:00 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU028](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9028-%E2%80%90-Control-de-acceso-y-permisos-por-rol) / [HU029](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9029-%E2%80%90-Billetera-de-saldo%3A-recarga%2C-movimientos-y-pago-con-saldo) | Esteban Giron | Implementó el JWT y avanzó la verificación del rol en los endpoints | Ninguno | Aplicar la verificación de rol a todos los endpoints |
| [HU014](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9014-%E2%80%90-Notificaciones-de-estado-de-la-reserva) / [HU026](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9026-%E2%80%90-Notificación-de-nuevas-reservas-al-administrador) / [HU030](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9030-%E2%80%90-Reembolso-al-saldo-al-cancelar-una-reserva) | Javier Niño | Avanzó la notificación de nuevas reservas al administrador y el reembolso al cancelar | El reembolso necesita la billetera de saldo (HU-29) | Seguir con HU-26 mientras Esteban termina la billetera |
| [HU015](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9015-%E2%80%90-Alertas-de-disponibilidad-por-zona-o-parqueadero) / [HU027](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9027-%E2%80%90-Cálculo-de-comisión-de-la-plataforma) | Dylan Martinez | Preparó el modelo para registrar la comisión por reserva pagada | El porcentaje de comisión sigue sin definirse | Pedir la decisión al equipo y no avanzar el cálculo sin ella |
 
---
 
## Daily 1. Fecha: 09/11/2026 - Hora: 7:00 p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU028](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9028-%E2%80%90-Control-de-acceso-y-permisos-por-rol) / [HU029](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9029-%E2%80%90-Billetera-de-saldo%3A-recarga%2C-movimientos-y-pago-con-saldo) | Esteban Giron | Planeó el sprint y priorizó HU-28 por ser la base de seguridad del sistema | Ninguno | Implementar el token (JWT) y la verificación del rol |
| [HU014](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9014-%E2%80%90-Notificaciones-de-estado-de-la-reserva) / [HU026](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9026-%E2%80%90-Notificación-de-nuevas-reservas-al-administrador) / [HU030](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9030-%E2%80%90-Reembolso-al-saldo-al-cancelar-una-reserva) | Javier Niño | Revisó los eventos de la reserva que generan notificación (confirmación, cancelación y vencimiento) | Ninguno | Empezar con HU-26 y HU-30 |
| [HU015](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9015-%E2%80%90-Alertas-de-disponibilidad-por-zona-o-parqueadero) / [HU027](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU%E2%80%9027-%E2%80%90-Cálculo-de-comisión-de-la-plataforma) | Dylan Martinez | Revisó dónde se calcula el valor de la reserva para aplicar la comisión | Falta definir el porcentaje de comisión de la plataforma | Acordar el porcentaje con el equipo y preparar HU-27 