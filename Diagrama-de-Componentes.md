# Diagrama de componentes
 
ParkFinder tiene dos piezas propias: la **app móvil** (Flutter) y la **API REST** (Quarkus), más la base de datos en la nube y algunos servicios públicos de mapas.
 
```mermaid
flowchart LR
    subgraph MOVIL["App móvil · Flutter"]
        direction TB
        PCLI["Pantallas del cliente<br/>registro · login · búsqueda · detalle · reservar<br/>pago · mis reservas · billetera · calificar"]
        PADM["Pantallas del administrador<br/>panel · registrar y editar parqueadero · cupos<br/>ingreso y salida · código de reserva<br/>historial e ingresos · opiniones"]
        PPER["Perfil<br/>cliente y administrador"]
        SERV["Servicios HTTP<br/>auth · parqueadero · reserva · pago · billetera<br/>perfil · estadía · historial · calificación · comprobante"]
        SES["SesionService<br/>id · rol · adminId"]
        MAPA["Mapa y ruta<br/>RutaScreen · flutter_map<br/>RutaService · UbicacionService"]
        PCLI --> SERV
        PADM --> SERV
        PPER --> SERV
        PCLI --> SES
        PADM --> SES
        PCLI --> MAPA
    end
 
    subgraph API["API REST · Quarkus · prefijo /kick"]
        direction TB
        AUTH["auth<br/>login"]
        CLI["clientes<br/>cuentas y perfil"]
        PARQ["parqueaderos<br/>catálogo · tarifas · cupos"]
        RES["reservas<br/>reservar · cancelar · validar código"]
        JOB["LiberacionReservasJob<br/>cada 30 s"]
        PAG["pagos<br/>pasarela simulada"]
        BIL["billetera<br/>saldo · recargas · movimientos"]
        COMP["comprobante"]
        EST["estadias<br/>ingreso · cobro · salida"]
        CAL["calificaciones"]
        HIS["historial<br/>reservas e ingresos del dueño"]
        COM["common<br/>respuesta y errores comunes<br/>usado por todos los módulos"]
 
        AUTH --> CLI
        BIL --> CLI
        CAL --> CLI
        CAL --> PARQ
        COMP --> CLI
        COMP --> PARQ
        EST --> PARQ
        EST --> RES
        RES --> CLI
        RES --> PARQ
        RES --> COMP
        RES --> BIL
        PAG --> RES
        PAG --> COMP
        PAG --> BIL
        BIL -. "ciclo: MedioPago, PasarelaPago, ValidadorMedioPago" .-> PAG
        HIS --> RES
        HIS --> PAG
        HIS --> EST
        HIS --> COMP
        HIS --> PARQ
        HIS --> CLI
        JOB --> RES
    end
 
    DB[("Neon<br/>PostgreSQL")]
    OSRM["OSRM<br/>cálculo de la ruta"]
    NOM["Nominatim<br/>dirección a coordenadas"]
    OSM["OpenStreetMap<br/>teselas del mapa"]
    GMAPS["Google Maps<br/>navegación paso a paso"]
 
    SERV -->|"REST JSON"| API
    API -->|"JDBC · Hibernate Panache"| DB
    MAPA --> OSRM
    MAPA --> NOM
    MAPA --> OSM
    MAPA -.->|"url_launcher"| GMAPS
```
 
## Módulos de la API
 
Cada módulo está organizado por capas: `aplicacion` (servicios), `dominio` (modelo, repositorios y excepciones) e `infraestructura` (recursos REST, DTO y persistencia).
 
| Módulo | Responsabilidad | Historias |
|---|---|---|
| `auth` | Inicio de sesión de cliente y administrador | HU-02, HU-17 |
| `clientes` | Registro de cuentas, perfil y cambio de contraseña | HU-01, HU-16, HU-31 |
| `parqueaderos` | Catálogo, búsqueda, detalle, tarifas, cupos y trazabilidad de cambios | HU-03, 04, 05, 18, 19, 20, 21, 25 |
| `reservas` | Reservar con retención, cancelar (con reembolso), validar el código, liberar las retenciones vencidas | HU-06, 08, 10, 11, 12, 22, 23 |
| `pagos` | Pago con la pasarela simulada (tarjeta, PSE, Nequi) o con saldo | HU-07, 08 |
| `comprobante` | Comprobante de la reserva pagada | HU-09 |
| `billetera` | Saldo, recargas y movimientos | HU-29, 30 |
| `estadias` | Ingreso, cobro y salida de vehículos con placa | HU-21, 23, 33 |
| `calificaciones` | Calificación y comentarios de los parqueaderos | HU-13 |
| `historial` | Reservas e ingresos del administrador por día, semana o mes | HU-24 |
| `common` | Formato de respuesta y manejo de errores compartidos | Transversal |
 
## Servicios externos
 
| Servicio | Quién lo usa | Para qué |
|---|---|---|
| Neon (PostgreSQL) | API | Base de datos compartida del equipo |
| OSRM público | App | Calcular la mejor ruta en carro |
| Nominatim | App | Ubicar un parqueadero por su dirección |
| OpenStreetMap | App | Dibujar el mapa |
| Google Maps | App (abre la app externa) | Navegación paso a paso |
 
## Deuda técnica conocida
 
Hay una **dependencia circular entre módulos**: `billetera` usa clases de `pagos` (`MedioPago`, `PasarelaPago`, `ValidadorMedioPago`) y `pagos` usa `BilleteraServicio` para el pago con saldo. Con `reservas` (que llama a `billetera` para reembolsar) el ciclo es `reservas → billetera → pagos → reservas`. No impide que funcione, pero conviene romperlo moviendo esas tres clases a un módulo compartido.
 
OSRM y Nominatim son servidores públicos de demostración: sirven para desarrollo, no para producción.
 