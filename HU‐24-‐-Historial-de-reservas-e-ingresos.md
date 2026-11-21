### HU-24 — Historial de reservas e ingresos
*(RF-18)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-24 |
| **Usuario** | Administrador |
| **Nombre historia** | Historial de reservas e ingresos |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Dylan |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero consultar el historial de reservas recibidas y el total de ingresos generados por día, semana o mes para usarlos como base del modelo de comisión de la plataforma.
 
**Validación:**
- El administrador puede filtrar el historial de reservas por día, semana o mes.
- El sistema muestra el total de ingresos generados en el periodo consultado.
**Implementación actual:** `GET /historial/admin/{id}` con reservas e ingresos filtrables por día, semana o mes, y pantalla "Historial e ingresos".
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia de reporte, negociable en los rangos de fecha exactos a soportar; testeable comparando el total calculado contra reservas de prueba conocidas.