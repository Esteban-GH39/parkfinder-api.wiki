## Daily 3. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU007](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-07) / [HU008](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-08) | Esteban Giron | Terminó la pasarela de pago simulada y la confirmación de la reserva según el resultado del pago | Ninguno | Abrir los PR y **cerrar HU-07 y HU-08** |
| [HU006](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-06) / [HU009](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-09) | Javier Niño | Dejó estable la reserva con retención temporal y generó el comprobante de reserva | Ninguno | Atender comentarios de los PR y **cerrar HU-06 y HU-09** |
| [HU010](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-10) / [HU011](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-11) | Dylan Martinez | Terminó la cancelación de reservas y la liberación automática de las no pagadas | Ninguno | Probar el flujo completo entre los tres y **cerrar HU-10 y HU-11** |
 
---
 
## Daily 2. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU007](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-07) / [HU008](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-08) | Esteban Giron | Avanzó la pasarela simulada y la confirmación según el resultado del pago | La confirmación necesita que la retención de HU-06 esté estable | Integrar con la reserva de Javier |
| [HU006](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-06) / [HU009](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-09) | Javier Niño | Cerró la reserva con retención temporal | Ninguno | Iniciar el comprobante de reserva (HU-09) |
| [HU010](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-10) / [HU011](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-11) | Dylan Martinez | Avanzó la cancelación y la tarea que libera reservas vencidas | La liberación necesita el estado de la reserva definido por HU-06 | Terminar la liberación automática con el tiempo de retención |
 
---
 
## Daily 1. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU007](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-07) | Esteban Giron | Planeó el sprint y definió la interfaz de la pasarela simulada | Ninguno | Implementar la pasarela de pago simulada |
| [HU006](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-06) | Javier Niño | Definió el modelo de reserva, sus estados y el tiempo de retención | Las historias del flujo dependen de HU-06; hay que compartir pronto los estados con los demás | Compartir el modelo de reserva e implementar la retención temporal |
| [HU010](https://github.com/Esteban-GH39/parkfinder-api/wiki/HU-10) | Dylan Martinez | Revisó cómo se libera un cupo al cancelar o vencer una reserva | Ninguno | Implementar la cancelación de reservas |