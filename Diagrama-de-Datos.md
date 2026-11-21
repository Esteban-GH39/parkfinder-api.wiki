# Modelo de datos
 
Diagrama entidad-relación de la base de datos de ParkFinder (PostgreSQL en Neon).
 
```mermaid
erDiagram
    ADMIN ||--o| CLIENTES : "adminId"
    ADMIN ||--o{ PARQUEADEROS : "fk_parqueadero_admin"
    CLIENTES ||--o{ RESERVAS : "clienteId"
    PARQUEADEROS ||--o{ RESERVAS : "parqueaderoId"
    RESERVAS ||--o{ PAGOS : "reservaId"
    RESERVAS ||--o| COMPROBANTE : "reservaId"
    CLIENTES ||--o{ COMPROBANTE : "fk_comprobante_cliente"
    PARQUEADEROS ||--o{ COMPROBANTE : "fk_comprobante_parqueadero"
    PARQUEADEROS ||--o{ ESTADIAS : "parqueaderoId"
    RESERVAS |o--o| ESTADIAS : "reservaId opcional"
    CLIENTES ||--o{ CALIFICACIONES : "clienteId"
    PARQUEADEROS ||--o{ CALIFICACIONES : "parqueaderoId"
    PARQUEADEROS ||--o{ HISTORIAL_CAMBIOS : "parqueaderoId"
    CLIENTES ||--o| BILLETERAS : "clienteId"
    CLIENTES ||--o{ BILLETERA_MOVIMIENTOS : "clienteId"
    RESERVAS |o--o{ BILLETERA_MOVIMIENTOS : "reservaId opcional"
 
    ADMIN {
        bigint id PK
        varchar nombre
        bigint telefono
        bigint cedula
        boolean estado
        date fecharegistro
    }
    CLIENTES {
        bigint id PK
        varchar nombre
        varchar correo UK
        varchar contrasenaHash
        varchar rol "CLIENTE o ADMIN"
        int adminId FK "solo rol ADMIN"
    }
    PARQUEADEROS {
        bigint id PK
        int fk_parqueadero_admin FK
        varchar nombre
        varchar direccion
        varchar zona
        varchar nombrePropietario
        int capacidadTotal
        int cuposDisponibles
        int capacidadMotos
        int cuposMotos
        time horaInicio
        time horaFin
        double tarifaHora
        double tarifaDia
        double tarifaNoche
        double tarifaHoraMoto
        double tarifaDiaMoto
        double tarifaNocheMoto
    }
    HISTORIAL_CAMBIOS {
        bigint id PK
        bigint parqueaderoId FK
        varchar campo
        varchar valorAnterior
        varchar valorNuevo
        timestamp fecha
    }
    RESERVAS {
        bigint id PK
        bigint clienteId FK
        bigint parqueaderoId FK
        int cantidad "carros"
        int cantidadMotos
        varchar estado "RETENIDA CONFIRMADA EXPIRADA CANCELADA"
        timestamp fechaHoraLlegada
        timestamp creadaEn
        timestamp expiraEn
        timestamp validadaEn
    }
    PAGOS {
        bigint id PK
        bigint reservaId FK
        varchar medioPago "TARJETA PSE NEQUI SALDO"
        double monto
        varchar estado
        varchar referencia
        varchar detalle
        varchar mensaje
        timestamp creadoEn
    }
    COMPROBANTE {
        bigint id PK
        bigint reservaId FK
        bigint fk_comprobante_cliente FK
        bigint fk_comprobante_parqueadero FK
        date fechaGenerado
        double valorPago
        varchar medioPago
        varchar estadoTransaccion
    }
    ESTADIAS {
        bigint id PK
        bigint parqueaderoId FK
        bigint reservaId FK "null si ingresó sin reserva"
        varchar placa
        varchar tipoVehiculo
        timestamp ingresoEn
        timestamp salidaEn
        bigint minutos
        double valorCobrado
    }
    CALIFICACIONES {
        bigint id PK
        bigint clienteId FK
        bigint parqueaderoId FK
        int estrellas "1 a 5"
        varchar comentario
        timestamp creadaEn
    }
    BILLETERAS {
        bigint id PK
        bigint clienteId FK "único"
        bigint saldo "pesos"
    }
    BILLETERA_MOVIMIENTOS {
        bigint id PK
        bigint clienteId FK
        bigint reservaId FK "null en recargas"
        varchar tipo "RECARGA PAGO_RESERVA REEMBOLSO"
        bigint monto "con signo"
        bigint saldoPosterior
        varchar referencia
        varchar detalle
        timestamp creadoEn
    }
```
 
## Tablas
 
| Tabla | Qué guarda | Módulo |
|---|---|---|
| `ADMIN` | Datos del dueño (teléfono y cédula). Se crea y consulta con SQL nativo, no tiene entidad JPA | `clientes` |
| `CLIENTES` | Cuentas de ambos roles; `rol` distingue cliente de administrador | `clientes` |
| `PARQUEADEROS` | Catálogo con tarifas, horario y cupos de carro y moto | `parqueaderos` |
| `HISTORIAL_CAMBIOS` | Un registro por cada campo del parqueadero que se edita | `parqueaderos` |
| `RESERVAS` | Reservas con su ciclo de vida y el código de validación | `reservas` |
| `PAGOS` | Cada intento de pago de una reserva, aprobado o rechazado | `pagos` |
| `COMPROBANTE` | Comprobante de la reserva pagada | `comprobante` |
| `ESTADIAS` | Ingreso y salida de cada vehículo, con placa y cobro | `estadias` |
| `CALIFICACIONES` | Estrellas y comentario; una por cliente y parqueadero | `calificaciones` |
| `BILLETERAS` | Saldo actual de cada cliente | `billetera` |
| `BILLETERA_MOVIMIENTOS` | Extracto: recargas, pagos con saldo y reembolsos | `billetera` |
 
## Notas
 
- **Solo `COMPROBANTE` tiene claves foráneas declaradas** (hacia `CLIENTES` y `PARQUEADEROS`). Las demás relaciones del diagrama son lógicas: se guardan como ids sin restricción en la base, así que la integridad la cuida el código.
- Los valores de la billetera van en **pesos enteros**. Los demás valores monetarios usan `double`.
- `BILLETERAS` y `BILLETERA_MOVIMIENTOS` son nuevas con la HU-29 y las crea Hibernate al arrancar (`strategy: update`).
- `CALIFICACIONES` tiene una restricción de unicidad para que un cliente califique una sola vez cada parqueadero.
 