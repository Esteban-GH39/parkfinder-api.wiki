<!-- BORRADOR: completar el enlace del video y ajustar las conclusiones. -->
# Sprint 3 - Review 3
 
## Objetivos del Sprint
- Implementación HU-06 / HU-07 / HU-08 / HU-09 / HU-10 / HU-11.
- Que un cliente pueda reservar un cupo, pagar con la pasarela simulada, recibir su comprobante y cancelar.
- Que los cupos de reservas no pagadas se liberen solos.
## Resultado del Sprint
- Puntos comprometidos: 29. Puntos terminados: 29.
- Las seis historias quedaron hechas y probadas, con 34 tests de backend (HU-06: 15, HU-07: 12, HU-08: 3, HU-10: 2, HU-11: 2) y pruebas de las pantallas de reserva (4) y de pago (8).
## Lo que se mostró en la review
- Reserva de un cupo con retención de 10 minutos y aviso cuando no hay cupo.
- Pago con tarjeta, PSE y Nequi, con un caso aprobado y uno rechazado (tarjeta terminada en 0000).
- Confirmación de la reserva con pago aprobado y cancelación tras 3 pagos rechazados.
- Comprobante de la reserva pagada.
- Cancelación de una reserva confirmada dentro y fuera del tiempo límite.
- Liberación automática de una reserva retenida que no se pagó.
## Video de la Review
Puedes ver la grabación completa aquí: [Sprint 3 Review - YouTube](ENLACE_PENDIENTE)
 
## Conclusiones
- Se cumplieron los objetivos del sprint: el flujo completo de reserva y pago funciona de punta a punta.
- Los tiempos y límites (retención, intentos de pago, plazo de cancelación, frecuencia de liberación) quedaron como parámetros configurables.
- El comprobante (HU-09) quedó sin tests automatizados propios.
- Al cancelar solo se libera el cupo: el dinero no se devuelve todavía.
- Los endpoints siguen confiando en el `clienteId` que llega en la petición, sin verificar quién es el usuario (HU-28).
 