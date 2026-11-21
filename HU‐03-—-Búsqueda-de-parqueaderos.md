### HU-03 — Búsqueda de parqueaderos
*(RF-02)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-03 |
| **Usuario** | Cliente |
| **Nombre historia** | Búsqueda de parqueaderos |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 3 |
| **Programador responsable** | Esteban |
| **Estado** | 🟡 Parcial |
 
**Descripción:**
Como cliente quiero buscar parqueaderos por zona, dirección o mi ubicación GPS actual para encontrar opciones cercanas antes de reservar.
 
**Validación:**
- El sistema acepta como criterio de búsqueda una zona, una dirección o la ubicación GPS actual.
- Los resultados se muestran en lista y/o mapa.
- Los resultados quedan ordenados por distancia respecto al punto de búsqueda.
- Si no hay resultados, el sistema lo informa explícitamente.
**Implementación actual:** Búsqueda por zona (parcial, sin distinguir mayúsculas) con chips de zonas (`GET /parqueaderos?zona=` y `/parqueaderos/zonas`). **Falta:** buscar por dirección y ordenar la lista por distancia con la ubicación GPS. El GPS hoy se usa para calcular la ruta hacia el parqueadero (HU-32).
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
 
Ligeramente grande por combinar 3 criterios de búsqueda y 2 formatos de resultado; puede dividirse por sub-tarea técnica en el sprint si el equipo lo requiere, sin afectar el resto de historias.