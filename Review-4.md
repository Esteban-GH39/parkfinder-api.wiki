<!-- BORRADOR: completar el enlace del video y ajustar las conclusiones. -->
# Sprint 4 - Review 4
 
## Objetivos del Sprint
- Implementación HU-12 / HU-13 / HU-22 / HU-23 / HU-24 / HU-33.
- Que el dueño pueda ver sus reservas en tiempo real, validar el código del cliente y registrar el ingreso, el cobro y la salida de cada vehículo.
- Que el dueño consulte sus ingresos y que el cliente vea su historial y califique el parqueadero.
## Resultado del Sprint
- Puntos comprometidos: 30. Puntos terminados: 27 (HU-12 quedó parcial).
- Pruebas de backend: estadías 23 (cálculo del cobro 12, servicio 11), historial de ingresos 10, reservas del dueño 2 e historial del cliente 2.
- Pruebas de las pantallas: código de reserva 17, historial e ingresos 5, salida de vehículos 4 y mis reservas 3.
## Lo que se mostró en la review
- Panel del dueño que muestra las reservas nuevas sin recargar.
- Validación del código de la reserva y registro del ingreso con la placa.
- Cobro de la estadía y registro de la salida.
- Historial e ingresos por día, semana y mes.
- Pantalla "Mis reservas" del cliente con sus filtros.
- Calificación de un parqueadero después de la salida del vehículo.
## Video de la Review
Puedes ver la grabación completa aquí: [Sprint 4 Review - YouTube](ENLACE_PENDIENTE)
 
## Conclusiones
- Se cumplieron los objetivos principales: el recorrido completo del dueño (reserva, ingreso, cobro, salida) y de la calificación del cliente funciona.
- HU-12 quedó parcial: falta mostrar el valor de cada reserva y distinguir las canceladas de las vencidas.
- HU-33 no estaba en el análisis inicial. Se agregó durante el desarrollo y resultó ser requisito de HU-23 y HU-13.
- El panel en tiempo real se resolvió con una consulta cada 5 s y no con websockets.
- Las calificaciones quedaron sin tests automatizados del backend.
- Los endpoints del dueño (`/reservas/admin/{adminId}`, `/historial/admin/{adminId}`) no verifican que quien pregunta sea ese dueño (HU-28).
 