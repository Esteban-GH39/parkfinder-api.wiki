<!-- BORRADOR: completar fecha y hora de cada daily, y ajustar lo que cada uno realmente hizo ese día. -->
## Daily 5. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-12](HU-12) | Esteban Giron | Terminé la pantalla "Mis reservas", separada de la búsqueda, con los filtros Por pagar, Confirmadas y Pasadas y el botón Pagar. | Todavía no muestra el valor de cada reserva, y las canceladas salen como vencidas. | Dejar HU-12 como parcial, anotar lo que falta y abrir el PR hacia `developBase`. |
| [HU-13](HU-13) | Esteban Giron | Terminé la calificación de 1 a 5 y el comentario opcional. Solo permite calificar a quien tiene una estadía con la salida registrada, una vez por parqueadero. El promedio y los comentarios se ven en el detalle. | No hay tests automatizados del backend de calificaciones. | Abrir el PR, atender los comentarios y **cerrar HU-13**. Escribir los tests de calificaciones si queda tiempo. |
| [HU-22](HU-22) | Dylan Martinez | El panel del dueño se actualiza solo cada 5 s y muestra las reservas nuevas sin recargar. Probé con reservas hechas desde otra cuenta. | Ninguno | Abrir el PR hacia `developBase` y **cerrar HU-22**. |
| [HU-24](HU-24) | Javier Niño | Terminé la pantalla "Historial e ingresos" con el filtro por día, semana y mes y el total del periodo. | Ninguno | Abrir el PR y **cerrar HU-24**. |
| [HU-33](HU-33) | Javier Niño | Terminé las pantallas de ingreso y de salida de vehículos con campo de placa. Probé el recorrido completo: ingreso, cobro y salida. | Ninguno | Abrir el PR, atender los comentarios y **cerrar HU-33**. Preparar la review. |
 
---
 
## Daily 4. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-23](HU-23) | Esteban Giron | Hice la pantalla donde el dueño escribe el código de la reserva, lo valida y registra el ingreso del vehículo. Dejé 17 tests de la pantalla. | Ninguno | Conectar el registro de la salida, que completa la reserva. |
| [HU-13](HU-13) | Esteban Giron | Con la salida ya registrada por HU-33, terminé el permiso para calificar (`/calificaciones/permiso`) y empecé la pantalla de calificar. | Ninguno | Terminar la pantalla y mostrar el promedio en el detalle. |
| [HU-22](HU-22) | Dylan Martinez | Empecé la actualización automática del panel del dueño con una consulta cada 5 s. | Ninguno | Probarla con reservas nuevas y terminarla. |
| [HU-24](HU-24) | Javier Niño | Empecé la pantalla de historial e ingresos conectada al endpoint con el filtro de periodo. | Ninguno | Terminar la pantalla y sus tests. |
 
---
 
## Daily 3. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-33](HU-33) | Javier Niño | Terminé el cobro (`POST /estadias/cobro`) y la salida (`POST /estadias/salida`), con el listado de vehículos activos por parqueadero. Dejé 12 tests del cálculo del cobro y 11 de las estadías. | Ninguno | Hacer las pantallas de ingreso y salida con campo de placa. |
| [HU-24](HU-24) | Javier Niño | Terminé `GET /historial/admin/{adminId}`: reservas e ingresos filtrados por día, semana o mes, con el total del periodo. Dejé 10 tests. | Ninguno | Empezar la pantalla del historial. |
| [HU-13](HU-13) | Esteban Giron | Dejé hecho el backend de calificaciones: valores de 1 a 5, comentario opcional y una sola calificación por cliente y parqueadero. | Para saber si el cliente "completó una reserva" necesito la salida registrada, que viene de HU-33. | Esperar la salida de HU-33 para validar el permiso de calificar. |
| [HU-12](HU-12) | Esteban Giron | Terminé los endpoints del historial del cliente: todas, pendientes y confirmadas. | Ninguno | Hacer la pantalla "Mis reservas". |
 
---
 
## Daily 2. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-33](HU-33) | Javier Niño | Hice los endpoints de ingreso, directo (`/estadias/ingreso`) y por reserva con código (`/estadias/ingreso-reserva`), y el cálculo del cobro por hora, día y noche. La noche se configura (`parkfinder.cobro.noche-inicio` y `noche-fin`, de 18:00 a 06:00). | Ninguno | Terminar el cobro y la salida. |
| [HU-23](HU-23) | Esteban Giron | Hice `POST /reservas/{id}/validar`, que valida el código de la reserva del parqueadero del dueño. | Registrar el ingreso por reserva depende de HU-33. | Avanzar la pantalla del dueño mientras HU-33 deja listo el ingreso. |
| [HU-22](HU-22) | Dylan Martinez | Hice `GET /reservas/admin/{adminId}`, con las reservas de los parqueaderos del dueño. | Ninguno | Hacer la actualización automática del panel. |
 
---
 
## Daily 1. Fecha: __/__/2026 - Hora: _:__ p.m.
 
**Invitados:** -
**Asistentes:** (Developers) Esteban Giron / Javier Niño / Dylan Martinez
 
| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|----|--------------|----------------|--------------------------|-------------------|
| [HU-33](HU-33) | Javier Niño | Revisé la HU nueva y definí la tabla `ESTADIAS`: placa, tipo de vehículo, ingreso, salida, minutos y valor cobrado, con índices para buscar por placa y por parqueadero. | Ninguno | Empezar los endpoints de ingreso. |
| [HU-22](HU-22) | Dylan Martinez | Revisé la HU y comparé websockets con una consulta periódica para el panel en tiempo real. | Hay que decidir entre websockets y consulta periódica. | Usar consulta cada 5 s, que es más simple, y empezar el endpoint de reservas del dueño. |
| [HU-12](HU-12) | Esteban Giron | Revisé las HU del sprint y su orden: HU-33 antes que HU-23 y HU-13. | Ninguno | Empezar HU-12 y HU-23. |
 