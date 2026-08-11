# Enunciado del proyecto

## Ficha técnica

| Ítem | Detalle |
|---|---|
| **Código** | GitHub |
| **Flujo de trabajo** | Git Flow |
| **Marco de trabajo** | SCRUM |
| **Historias de usuario** | Aplicar INVEST |
| **Backend** | Quarkus |
| **Front end** | Flutter |
| **Documentación** | GitHub |
| **Comunicación asincrónica** | Kafka / RabbitMQ |
| **IDE** | El que guste |

---

## Descripción

Buscar parqueadero disponible en una zona determinada es un proceso ineficiente: no existe visibilidad en tiempo real de los cupos disponibles, y llegar a un lugar sin garantía de puesto es una situación común en zonas de alta demanda (centros comerciales, zonas empresariales, centros históricos).

ParkFinder es una plataforma móvil que centraliza la oferta de parqueaderos de una ciudad. Los administradores de parqueaderos publican su ubicación, tarifas y disponibilidad de cupos; los clientes buscan parqueaderos por zona, reservan un puesto con anticipación y pagan a través de una pasarela de pago simulada, que constituye el modelo de ingreso del proyecto (comisión por reserva).

El parqueadero, por su parte, cuenta con un perfil administrativo donde actualiza en tiempo real cuántos puestos tiene ocupados y disponibles, y visualiza las reservas entrantes generadas desde la app.

## Implementación técnica del proyecto

El código fuente se gestiona en **GitHub**, distribuido en dos repositorios independientes: uno para el frontend (Flutter) y otro para el backend (Quarkus), conectados mediante un contrato de API y versionado correlacionado entre ambos.

El flujo de trabajo del equipo sigue **Git Flow**, con ramas `main`, `develop`, `feature/*`, `release/*` y `hotfix/*`, lo que permite mantener el código en producción siempre estable mientras se desarrollan nuevas funcionalidades en paralelo.

El desarrollo se organiza bajo el marco de trabajo **SCRUM**, con el trabajo dividido en sprints, reuniones diarias (Daily's) documentadas en el wiki, y un backlog priorizado que guía cada entrega.

Las **historias de usuario** del proyecto se redactan aplicando el criterio **INVEST** (Independientes, Negociables, Valiosas, Estimables, Chicas y Testeables), garantizando que cada una pueda desarrollarse y validarse de forma autónoma dentro de un sprint.

El **backend** se construye con **Quarkus**, dividido en microservicios , cada uno con una responsabilidad clara dentro del dominio del negocio.

El **frontend** se desarrolla en **Flutter**, permitiendo una única base de código para la app móvil que consumen tanto clientes como administradores de parqueaderos.

Toda la **documentación** del proyecto (Modelo Conceptual, Requerimientos, Casos de Uso, Historias de Usuario, Backlog, Diagramas UML) se centraliza en el **Wiki de GitHub** del repositorio backend, como fuente única de verdad para todo el equipo.

La **comunicación asincrónica** entre microservicios se resuelve con **Kafka** y **RabbitMQ**: Kafka actúa como bus de eventos de dominio (`reserva-creada`, `pago-confirmado`, `puesto-liberado`) para mantener la disponibilidad de cupos actualizada en tiempo real, mientras que RabbitMQ maneja colas de trabajo diferido, como la expiración automática de reservas no pagadas y el procesamiento asíncrono de la pasarela de pago simulada.

En cuanto al **IDE**, cada integrante del equipo es libre de usar la herramienta de su preferencia (VS Code, IntelliJ, Android Studio, etc.), siempre que el resultado sea compatible con la estructura del proyecto y las convenciones acordadas por el equipo.