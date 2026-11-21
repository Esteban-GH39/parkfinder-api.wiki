<!-- BORRADOR: completar fecha y hora de cada daily, y ajustar lo que cada uno realmente hizo ese día. -->
## Daily 5. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-29](HU-29) | Esteban Giron | Dejé lista y probada la billetera de punta a punta: saldo, recarga, movimientos y pago de una reserva con saldo. | Ninguno | Abrir el PR hacia `developBase` y `develop` y **cerrar HU-29**. |
| [HU-30](HU-30) | Esteban Giron | Dejé el reembolso al cancelar una reserva, con el aviso del valor devuelto en la app. | Ninguno | Abrir el PR y **cerrar HU-30**. |
| [HU-28](HU-28) | Esteban Giron | Revisé qué hay de control de acceso: el rol se asigna y se valida en el servidor al registrar la cuenta, y la app muestra un panel distinto por rol. | No hay token ni verificación del rol en cada petición. Quedó sin hacer en este sprint. | Dejar HU-28 como parcial y proponer el diseño con token (JWT) para el siguiente sprint. |
| [HU-31](HU-31) / [HU-32](HU-32) | Esteban Giron | Además dejé el perfil de cliente y de administrador y la ruta desde mi ubicación hasta el parqueadero. | Ninguno | Abrir los PR de ambas. |
| [HU-14](HU-14) / [HU-15](HU-15) / [HU-26](HU-26) | Javier Niño | Las notificaciones no se alcanzaron a implementar. Lo que existe es que el panel del dueño se refresca solo (HU-22), pero no hay aviso activo. | Falta decidir el canal de notificación (push, correo o mensaje) y construir un servicio que compartan las tres historias. | Dejar HU-14 y HU-15 como pendientes y HU-26 como parcial, con lo que falta anotado. |
| [HU-27](HU-27) | Dylan Martinez | No se alcanzó a implementar el cálculo de comisión. | Nadie ha definido el porcentaje de la comisión. | Dejar HU-27 como pendiente. Preparar la review y la retrospectiva. |
 
---
 
## Daily 4. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-30](HU-30) | Esteban Giron | Al cancelar una reserva confirmada, el costo vuelve al saldo en la misma transacción: no puede quedar una reserva cancelada sin su devolución. Se puede apagar con `parkfinder.reserva.reembolsar-al-cancelar`, y la respuesta trae la cabecera `X-Reembolso` con el valor devuelto. Dejé 3 tests. | Ninguno | Mostrar el aviso del reembolso en la app y terminar el botón de cancelar en "Mis reservas". |
| [HU-29](HU-29) | Esteban Giron | Hice la pantalla de la billetera (saldo, montos rápidos, recarga y movimientos) y la opción "Mi saldo" en la pantalla de pago. Dejé 4 tests de la pantalla. | Ninguno | Probar la recarga y el pago con saldo desde la app. |
| [HU-32](HU-32) | Esteban Giron | Empecé la pantalla de la ruta: mapa de OpenStreetMap, mi ubicación y la mejor ruta en carro con OSRM. | Los parqueaderos no tienen coordenadas, así que ubico la dirección con Nominatim. | Terminar la pantalla y el botón "Cómo llegar" en el detalle. |
 
---
 
## Daily 3. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-29](HU-29) | Esteban Giron | Agregué el medio de pago `SALDO`: no pide datos, no pasa por la pasarela y descuenta de la billetera dentro de la transacción del pago. Con saldo insuficiente responde 409 y no cuenta como intento rechazado. Dejé 2 tests. | Al reutilizar la validación y la pasarela de `pagos`, `billetera` y `pagos` quedaron dependiendo una de la otra. | Dejar anotada la dependencia circular para la retrospectiva y seguir con el reembolso (HU-30). |
| [HU-31](HU-31) | Esteban Giron | Hice `GET` y `PUT /clientes/{id}` y `PUT /clientes/{id}/contrasena` (pide la contraseña actual). Para los dueños también se ve y se edita el teléfono. Dejé 4 tests. | Ninguno | Hacer la pantalla de perfil. |
| [HU-14](HU-14) | Javier Niño | Revisé qué se necesita para las notificaciones de la reserva. | No hay ningún mecanismo de notificaciones en el proyecto. | Decidir el canal con el equipo. |
 
---
 
## Daily 2. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-29](HU-29) | Esteban Giron | Hice el backend de la billetera: `GET /billetera/{clienteId}`, sus `/movimientos` y `POST /{clienteId}/recargas`, con recarga mínima de $5.000 y máxima de $500.000. El saldo se modifica con bloqueo de la fila para que dos pagos a la vez no lean el mismo saldo. Dejé 8 tests. | Ninguno | Hacer el pago con saldo. |
| [HU-27](HU-27) | Dylan Martinez | Revisé la HU de comisión. | El porcentaje de comisión lo tiene que definir el negocio y nadie lo ha definido. | Preguntarle al equipo cuál es el porcentaje antes de programar. |
 
---
 
## Daily 1. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-29](HU-29) | Esteban Giron | Revisé la HU nueva y diseñé las tablas `BILLETERAS` (saldo por cliente) y `BILLETERA_MOVIMIENTOS` (recargas, pagos y reembolsos). Decidí guardar los valores en pesos enteros. | Ninguno | Empezar el backend de la billetera. |
| [HU-28](HU-28) | Esteban Giron | Revisé la HU de control de acceso junto con el resto del sprint. | Ninguno | Priorizar la billetera, que es una historia nueva, y dejar HU-28 para el final. |
| [HU-14](HU-14) / [HU-15](HU-15) / [HU-26](HU-26) | Javier Niño | Revisé las tres HU de notificaciones y alertas. | Ninguno | Acordar con el equipo un solo servicio de mensajería que compartan las tres. |
| [HU-27](HU-27) | Dylan Martinez | Revisé la HU del cálculo de comisión. | Ninguno | Aclarar el porcentaje de la comisión. |
 