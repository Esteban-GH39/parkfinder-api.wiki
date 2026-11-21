### HU-05 — Consulta del detalle del parqueadero
*(RF-04)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-05 |
| **Usuario** | Cliente |
| **Nombre historia** | Consulta del detalle del parqueadero |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 3 |
| **Iteración asignada** | 3 |
| **Programador responsable** | Javier |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero ver el detalle completo de un parqueadero (nombre, dirección, mapa, tarifas, horario, capacidad, disponibilidad, calificación y comentarios) para decidir si reservo en él.
 
**Validación:**
- El detalle muestra nombre, dirección exacta, ubicación en mapa, tarifas por hora y/o día, horario, capacidad, disponibilidad, calificación promedio y comentarios.
- Si el parqueadero no tiene opiniones registradas, el sistema informa explícitamente que no hay calificaciones aún.
**Implementación actual:** `GET /parqueaderos/{id}/detalle` y pantalla de detalle: tarifas, horario, capacidad, disponibilidad, mapa/ruta, promedio y comentarios; avisa cuando no hay calificaciones.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
Historia autocontenida de solo lectura, con criterios de aceptación verificables por checklist de campos mostrados.