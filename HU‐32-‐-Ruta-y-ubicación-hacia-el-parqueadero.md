### HU-32 — Ruta y ubicación hacia el parqueadero
*(Nueva — RF-25)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-32 |
| **Usuario** | Cliente |
| **Nombre historia** | Ruta y ubicación hacia el parqueadero |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 6 |
| **Programador responsable** | Esteban |
| **Estado** | Hecha |
 
**Descripción:**
Como cliente quiero ver cómo llegar desde mi ubicación actual hasta el parqueadero para llegar a tiempo a mi reserva.
 
**Validación:**
- La app pide permiso de ubicación y obtiene la posición GPS del cliente.
- Desde el detalle del parqueadero se muestra la ruta hasta su ubicación (servicio de rutas OSRM; direcciones con Nominatim cuando no hay coordenadas).
- Si no hay permiso o no se obtiene la ruta, el sistema lo informa y ofrece abrir el mapa externo.
**Implementación actual:** Hecha. Es la base para completar la búsqueda por distancia de HU-03.