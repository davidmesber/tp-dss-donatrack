# Arquitectura

La solución está dividida en **3 servicios independientes** que siguen el patrón **Backend-for-Frontend (BFF)** y se comunican internamente mediante **gRPC** (Protocol Buffers):

* **`bff-usuario`** *(Puerto HTTP `7080`)*: Punto de entrada único para los usuarios. Se encarga de la presentación (Javalin + Handlebars), el manejo de sesiones/autenticación y la orquestación de datos consumiendo ambos microservicios a través de clientes gRPC (*Stubs*).
* **`microservicio-donacion`** *(gRPC `7072` / API `7070`)*: Servidor gRPC con la lógica de negocio y persistencia de donantes, donaciones, bienes, necesidades, beneficiarios y rankings de asignación.
* **`microservicio-logistica`** *(gRPC `7073` / API `7071`)*: Servidor gRPC encargado de la gestión de camiones, choferes, rutas, entregas y seguimiento GPS.
* **`shared`**: Módulo común que contiene los contratos `.proto` (`contrato-donacion.proto` y `contrato-logistica.proto`), utilidades de entorno y excepciones compartidas.

## Tecnologías principales

* **Backend:** Java 21, Maven, Javalin, gRPC / Protocol Buffers, JPA (Hibernate)
* **Frontend (SSR):** Handlebars, HTML, CSS, JavaScript
* **Otras integraciones:** Cron jobs de planificación/matchmaking, importación de CSV y mapas con Leaflet.
