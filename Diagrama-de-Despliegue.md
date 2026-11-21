# Diagrama de despliegue
 
Así corre ParkFinder hoy: la API se ejecuta en el equipo de cada desarrollador y se conecta a una base de datos PostgreSQL compartida en Neon. La app Flutter corre en un emulador o teléfono Android y llega a la API por `localhost`, gracias a `adb reverse`.
 
```mermaid
flowchart LR
    subgraph PC["Equipo del desarrollador · Windows"]
        direction TB
        subgraph MOV["Emulador o teléfono Android"]
            APP["App ParkFinder · Flutter<br/>API_URL = http://localhost:8860/kick"]
        end
        subgraph JVM["JVM · Quarkus"]
            API["API REST ParkFinder<br/>puerto 8860 · prefijo /kick<br/>Swagger UI habilitado"]
            JOB["LiberacionReservasJob<br/>cada 30 s"]
            LOG[("logs/parkfinder.log<br/>rota a 5 MB")]
        end
        ENV["Variables de entorno<br/>DB_URL · DB_USER · DB_PASSWORD · PORT"]
    end
 
    subgraph NUBE["Nube"]
        DB[("Neon · PostgreSQL<br/>tablas creadas por Hibernate<br/>strategy: update")]
    end
 
    subgraph WEB["Servicios públicos en internet"]
        OSM["tile.openstreetmap.org<br/>mapa"]
        OSRM["router.project-osrm.org<br/>rutas"]
        NOM["nominatim.openstreetmap.org<br/>direcciones"]
        GM["Google Maps<br/>app o web externa"]
    end
 
    APP -->|"HTTP · JSON<br/>adb reverse tcp:8860 tcp:8860"| API
    ENV -.->|"configura"| API
    API --- JOB
    API --> LOG
    API -->|"JDBC · TLS"| DB
    APP -->|"HTTPS"| OSM
    APP -->|"HTTPS"| OSRM
    APP -->|"HTTPS"| NOM
    APP -.->|"url_launcher"| GM
```
 
## Nodos y artefactos
 
| Nodo | Artefacto | Detalle |
|---|---|---|
| Emulador o teléfono Android | App Flutter | La URL del backend se cambia al compilar con `--dart-define=API_URL=...`; por defecto es `http://localhost:8860/kick` |
| JVM del desarrollador | API Quarkus (`parkfinder-api`) | Escucha en `0.0.0.0:${PORT:8860}`, con todos los endpoints bajo `/kick`. Swagger UI está habilitado (`quarkus.swagger-ui.path: /swager-ui`) |
| JVM del desarrollador | `LiberacionReservasJob` | Libera cada 30 s las reservas retenidas cuyo plazo de pago venció |
| Neon | PostgreSQL | Una sola base compartida. La tabla `admin` se maneja con consultas nativas; las demás las crea Hibernate |
| Internet | OpenStreetMap, OSRM, Nominatim | La app los consulta directamente, sin pasar por la API |
 
## Configuración por variables de entorno
 
| Variable | Para qué |
|---|---|
| `DB_URL` | URL JDBC de la base en Neon |
| `DB_USER` | Usuario de la base |
| `DB_PASSWORD` | Contraseña de la base (no se sube al repositorio) |
| `PORT` | Puerto de la API (8860 si no se define) |
 
## Cómo se levanta
 
1. Definir las variables de entorno de la tabla anterior.
2. Arrancar la API con `./mvnw quarkus:dev`.
3. Con el emulador Android abierto, ejecutar `adb reverse tcp:8860 tcp:8860`.
4. Arrancar la app con `flutter run`.
## Lo que todavía no existe
 
- **No hay despliegue en un servidor.** El proyecto trae `Dockerfile.jvm` y otros generados por Quarkus en `src/main/docker`, pero nadie los ha usado para publicar la API.
- **No hay HTTPS entre la app y la API**: en desarrollo viaja en HTTP por `localhost`.
- **CORS está abierto a cualquier origen** (`origins: "/.*/"`) y los endpoints no exigen token (ver HU-28).
 