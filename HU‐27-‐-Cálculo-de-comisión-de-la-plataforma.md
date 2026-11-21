### HU-27 — Cálculo de comisión de la plataforma
*(RF-21)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-27 |
| **Usuario** | Sistema / Administrador |
| **Nombre historia** | Cálculo de comisión de la plataforma |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Pendiente |
 
**Descripción:**
Como plataforma quiero calcular automáticamente la comisión correspondiente a cada reserva confirmada y pagada para poder identificar por separado el ingreso de la plataforma y el del parqueadero.
 
**Validación:**
- La comisión se calcula para cada reserva confirmada y pagada, usando el porcentaje o valor definido para el proyecto.
- El ingreso del parqueadero y la comisión de la plataforma quedan identificados por separado.
**Implementación actual:** No hay cálculo de comisión. Se necesita definir el porcentaje y guardar por separado el ingreso del parqueadero y la comisión.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Depende de que la reserva esté confirmada y pagada (HU-08); el porcentaje/valor de comisión es un parámetro negociable del negocio, no un valor fijo en código.