### HU-21 — Gestión manual de ocupación y disponibilidad
*(RF-15)*
 
| Campo | Valor |
|---|---|
| **Número** | HU-21 |
| **Usuario** | Administrador |
| **Nombre historia** | Gestión manual de ocupación y disponibilidad |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Alto |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 2 |
| **Programador responsable** | Javier |
| **Estado** | Hecha |
 
**Descripción:**
Como administrador quiero actualizar manualmente la cantidad de puestos ocupados de mi parqueadero para que la disponibilidad mostrada a los clientes sea correcta.
 
**Validación:**
- El sistema valida que la ocupación manual registrada no supere la capacidad total configurada.
- La disponibilidad final se calcula combinando ocupación manual, reservas confirmadas, cancelaciones y cupos temporalmente retenidos.
**Implementación actual:** El dueño ajusta cupos y registra ingresos y salidas de vehículos (`/estadias`), y la disponibilidad combina ocupación manual, reservas, cancelaciones y retenciones.
 
**INVEST:**
 
| I | N | V | E | S | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
 
Riesgo y tamaño altos por combinar cuatro fuentes de datos en un solo cálculo de disponibilidad; candidata a dividirse en sub-tareas técnicas (validación de capacidad vs. cálculo agregado) sin afectar otras historias.