<!-- BORRADOR: completar fecha y hora de cada daily, y ajustar lo que cada uno realmente hizo ese día. -->
## Daily 5. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-10](HU-10) | Dylan Martinez | Terminé la cancelación de la reserva confirmada. Solo se permite hasta N minutos antes de la llegada (`parkfinder.reserva.cancelacion-minutos-antes`, 60 por defecto): antes del límite la reserva se cancela y el cupo se libera, y después se rechaza con un mensaje. Completé los tests de los dos casos. | Ninguno | Abrir el PR hacia `developBase`, atender los comentarios y **cerrar HU-10**. |
| [HU-11](HU-11) | Dylan Martinez | Quedó el job `LiberacionReservasJob`, que cada 30 s (`parkfinder.reserva.liberacion-cada`) cancela las reservas retenidas cuyo plazo de pago venció y devuelve el cupo. Si una ejecución todavía no terminó, la siguiente se salta para no pisarse. Probé la liberación con reservas vencidas y vigentes. | Ninguno | Abrir el PR hacia `developBase` y `develop` y **cerrar HU-11**. Probar de punta a punta reservar, no pagar y esperar la liberación. Preparar la review. |
| [HU-07](HU-07) | Javier Niño | Apoyé a Dylan con la pantalla de pago: ajusté los formularios de tarjeta, PSE y Nequi y sus validaciones en el frontend. | Ninguno | Revisar el PR de HU-07 y los tests de la pantalla de pago. |
 
---
 
## Daily 4. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-08](HU-08) | Dylan Martinez | Terminé la confirmación según el resultado del pago. Con pago aprobado la reserva pasa a confirmada. Con pago rechazado sigue retenida y se cuenta el intento; al llegar a 3 intentos (`parkfinder.pago.max-intentos`) la reserva queda cancelada y el cupo se libera. Escribí los tests de los tres caminos. | Ninguno | Abrir el PR de HU-08. Empezar HU-10. |
| [HU-09](HU-09) | Dylan Martinez | Terminé el comprobante. Se genera solo cuando el pago fue aprobado y se consulta con `GET /comprobante/{id}`. Incluye reserva, parqueadero, fecha, valor, medio de pago y estado de la transacción. | Quedaron sin tests automatizados propios: probé el comprobante a mano con pagos aprobados. | Escribir los tests del comprobante si queda tiempo después de HU-10. |
| [HU-10](HU-10) | Dylan Martinez | Empecé la cancelación de reservas confirmadas. Al cancelar solo se libera el cupo: el reembolso del dinero queda fuera de este sprint porque todavía no hay dónde devolverlo. | Falta definir el tiempo límite para cancelar. Lo dejé como parámetro configurable. | Terminar la regla del tiempo límite y sus tests. |
 
---
 
## Daily 3. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-07](HU-07) | Dylan Martinez | Terminé el pago con la pasarela simulada. Acepta tarjeta, PSE y Nequi, valida el formato de los datos de cada medio y devuelve aprobado o rechazado. Para poder probar el rechazo, una tarjeta que termina en 0000 lo rechaza. Dejé 12 tests del backend. | Ninguno | Abrir el PR hacia `developBase`. Empezar HU-08 sobre el resultado del pago. |
| [HU-08](HU-08) | Dylan Martinez | Empecé la lógica de confirmación: la reserva solo se confirma si la pasarela aprueba. | ¿Qué pasa cuando se agotan los intentos de pago? | Decidir con el equipo y programarlo: tras 3 rechazos la reserva queda cancelada y se libera el cupo. |
| [HU-07](HU-07) | Javier Niño | Conecté la pantalla de pago con el backend y probé aprobado y rechazado desde la app. | Ninguno | Completar los tests de la pantalla de pago. |
 
---
 
## Daily 2. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-07](HU-07) | Dylan Martinez | Definí la pasarela detrás de una interfaz (`PasarelaPago`) para que la simulada se pueda cambiar por una real sin tocar el resto. Empecé los datos que pide cada medio y las validaciones. | Falta definir cuánto cuesta una reserva. | Dejar el costo como parámetro configurable (`parkfinder.pago.costo-reserva`) y terminar las validaciones y el pago. |
| [HU-07](HU-07) | Javier Niño | Empecé a apoyar con la pantalla de pago: selector de medio y formularios de tarjeta, PSE y Nequi. | Ninguno | Conectar la pantalla con el backend cuando el pago esté listo. |
| [HU-03](HU-03) | Esteban Giron | Cerré la búsqueda por zona. La búsqueda por dirección y el orden por distancia siguen pendientes porque necesitan coordenadas de los parqueaderos, que todavía no existen. | Faltan latitud y longitud en `parqueaderos`. | Dejar HU-03 como parcial y avisar al equipo qué le falta. |
 
---
 
## Daily 1. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-06](HU-06) | Dylan Martinez | La reserva con retención temporal ya venía avanzada del sprint anterior. Atendí los comentarios del PR y quedó integrada en `developBase`. Revisé las HU del sprint y su orden: pago, confirmación, comprobante, cancelación y liberación. | Ninguno | Empezar HU-07 (pago con la pasarela simulada). |
| [HU-21](HU-21) | Javier Niño | Integré la ocupación manual en `developBase` y verifiqué que la disponibilidad descuenta las reservas retenidas. | Ninguno | Apoyar a Dylan con la pantalla de pago de HU-07. |
| [HU-03](HU-03) | Esteban Giron | Revisé lo que falta de la búsqueda de parqueaderos. | Ninguno | Cerrar la búsqueda por zona y dejar documentado lo pendiente. |
 