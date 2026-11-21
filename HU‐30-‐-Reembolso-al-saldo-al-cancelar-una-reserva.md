### HU-30 — Reembolso al saldo al cancelar una reserva
*(Nueva — RF-23 y RF-08)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-30 |
| **Usuario** | Cliente |
| **Nombre historia** | Reembolso al saldo al cancelar una reserva |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero que al cancelar una reserva confirmada el valor pagado vuelva a mi billetera para recuperar mi dinero sin trámites.
 
**Validación:**
- Al cancelar dentro del tiempo permitido, el costo de la reserva se acredita al saldo en la misma transacción.
- La respuesta de cancelación trae la cabecera `X-Reembolso` con los pesos devueltos y la app se lo muestra al cliente.
- El reembolso se puede desactivar con `parkfinder.reserva.reembolsar-al-cancelar`.
- No puede quedar una reserva cancelada sin su devolución, ni al revés.
**Implementación actual:** Hecha.