# Bosque Antiguo - Microservicio de Productos 

Microservicio backend desarrollado en **Java** (Spring Boot) para gestionar el **módulo de productos** del proyecto *Bosque Antiguo*.

Este servicio normalmente se encarga de:
- Crear / listar / actualizar productos
- (Opcional) Manejo de categorías
- (Opcional) Desactivación lógica de productos (soft delete)
- Exponer endpoints REST para que el **Frontend Web** y/o la **App móvil** consuman la información

> Repo: `pauzunigaa/bosque-antiguo-producto` (rama `main`)

---

## Tecnologías

- **Java** (Spring Boot)
- **Maven** (incluye wrapper `mvnw` / `mvnw.cmd`)
- Estructura estándar Spring Boot en carpeta `src/`

*(Si usas Oracle/MySQL/Mongo, Swagger, JPA, Lombok, etc., agrégalos aquí.)*

---

## Rol dentro del proyecto Bosque Antiguo

Este microservicio es parte del ecosistema de *Bosque Antiguo* y expone una API REST que consumen:
- Frontend (React/Vite)
- App móvil (Kotlin/Jetpack Compose)

---

## Requisitos previos

- **Java 17+** (recomendado si tu ecosistema está en Java moderno)
- **Maven** (opcional, porque viene Maven Wrapper)
- Variables/credenciales de base de datos (según tu configuración)

---

## Configuración

Busca tu configuración en:

- `src/main/resources/application.properties` **o**
- `src/main/resources/application.yml`

### Variables típicas (ejemplo)

> Ajusta esto a tu motor real (Oracle/MySQL/etc.) y a tus credenciales.

```properties
server.port=8080

spring.datasource.url=jdbc:...
spring.datasource.username=...
spring.datasource.password=...

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
