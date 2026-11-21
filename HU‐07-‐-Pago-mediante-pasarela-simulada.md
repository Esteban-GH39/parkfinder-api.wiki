### HU-07 — Pago mediante pasarela simulada
*(RF-06)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-07 |
| **Usuario** | Cliente |
| **Nombre historia** | Pago mediante pasarela simulada |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 4 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero pagar el valor de mi reserva a través de una pasarela de pago simulada para completar el proceso sin usar dinero real.
 
**Validación:**
- El cliente puede seleccionar un medio de pago e ingresar los datos requeridos.
- La pasarela valida la información ingresada.
- La pasarela retorna un resultado de pago aprobado o rechazado.
- No se realiza ninguna transacción bancaria real.
**Implementación actual:** Pasarela simulada con tarjeta, PSE y Nequi, y además pago con saldo de la billetera (HU-29). Aprueba o rechaza sin transacciones reales.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Componente aislado (mock de pasarela), se puede desarrollar y probar con datos de prueba definidos de antemano (aprobado/rechazado).