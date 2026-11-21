<!-- BORRADOR: completar el enlace del video y ajustar las conclusiones. -->
# Sprint 5 - Review 5
 
## Objetivos del Sprint
- Implementación HU-14 / HU-15 / HU-26 / HU-27 / HU-28 / HU-29 / HU-30.
- Que el cliente tenga una billetera para recargar y pagar sus reservas con saldo, y que recupere el dinero al cancelar.
- Cerrar los pendientes de seguridad, notificaciones y comisión.
## Resultado del Sprint
- Puntos comprometidos: 31. Puntos terminados: 8 (HU-29: 5 y HU-30: 3).
- Quedaron parciales HU-26 (3 puntos) y HU-28 (5 puntos), y sin implementar HU-14, HU-15 y HU-27 (15 puntos).
- Además se construyeron el perfil de cliente y de administrador (HU-31) y la ruta hasta el parqueadero (HU-32), que el backlog ubicaba en sprints anteriores: 8 puntos más.
- Pruebas: billetera 8, pago con saldo 2, reembolso al cancelar 3 y perfil 4 en el backend; pantalla de billetera 4, ruta 7 y cancelación de reservas 5 en la app.
## Lo que se mostró en la review
- Recarga de la billetera con tarjeta, PSE y Nequi, con el saldo y los movimientos.
- Pago de una reserva con saldo, y el mensaje cuando el saldo no alcanza.
- Cancelación de una reserva con el aviso del valor devuelto al saldo.
- Perfil del cliente y del administrador, con el cambio de contraseña.
- Mapa con la mejor ruta hasta el parqueadero y botón para navegar en Google Maps.
## Video de la Review
Puedes ver la grabación completa aquí: [Sprint 5 Review - YouTube](ENLACE_PENDIENTE)
 
## Conclusiones
- Se cumplió el objetivo de la billetera (HU-29 y HU-30). No se cumplieron los de seguridad, notificaciones y comisión.
- El sprint estaba sobrecargado: llevaba 31 puntos con cinco historias que venían pendientes de sprints anteriores, más historias nuevas.
- HU-28 sigue parcial: el rol se valida al registrar la cuenta, pero no hay token ni verificación en cada petición. Con la billetera, cualquiera que conozca un `clienteId` podría recargar o pagar con el saldo de otro.
- HU-14, HU-15 y HU-26 necesitan un servicio de notificaciones que todavía no existe, y HU-27 necesita que el negocio defina el porcentaje de comisión.
- La ruta usa los servidores públicos de OSRM y Nominatim, que sirven para desarrollo pero no para producción.
- El plan tenía 5 sprints, por lo que no hay un siguiente sprint para las historias que quedaron pendientes.
 