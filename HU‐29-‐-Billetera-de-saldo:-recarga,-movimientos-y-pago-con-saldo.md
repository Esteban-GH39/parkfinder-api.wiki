### HU-29 — Billetera de saldo: recarga, movimientos y pago con saldo
*(Nueva — RF-23)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-29 |
| **Usuario** | Cliente |
| **Nombre historia** | Billetera de saldo: recarga, movimientos y pago con saldo |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero tener una billetera con saldo que pueda recargar y usar para pagar mis reservas para no tener que ingresar los datos del medio de pago cada vez.
 
**Validación:**
- El cliente consulta su saldo y su lista de movimientos (`GET /billetera/{clienteId}` y `/movimientos`).
- El cliente recarga saldo con un medio de pago de la pasarela simulada (`POST /billetera/{clienteId}/recargas`), con monto mínimo y máximo configurables.
- El saldo se puede elegir como medio de pago de una reserva; si no alcanza, el pago se rechaza y la reserva sigue pendiente.
- Cada recarga y cada pago quedan registrados como movimiento.
**Implementación actual:** Hecha. Pantalla `BilleteraScreen`; el medio de pago SALDO no pide datos y solo sirve para pagar reservas, no para recargar.