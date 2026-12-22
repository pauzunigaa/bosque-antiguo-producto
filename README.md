# Bosque Antiguo | Microservicio de productos

> Backend REST para gestionar el catálogo, las categorías y el inventario de un sistema de comercio electrónico. Proyecto académico colaborativo de Duoc UC.

![Java 17](https://img.shields.io/badge/Java-17-42638F?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-JDBC-BA3333?style=flat-square)
![REST](https://img.shields.io/badge/API-REST-42638F?style=flat-square)

## Descripción

Durante mi formación como Analista Programador participé en el desarrollo de Bosque Antiguo, un comercio electrónico organizado en microservicios. Mi aporte se centró en el dominio de productos. En este repositorio se encuentra el servicio que concentra la lógica de productos, categorías e inventario y expone una API REST para ser consumida desde el frontend u otros servicios.

## Funcionalidades del microservicio

- Crear, listar, consultar y actualizar productos.
- Filtrar productos disponibles y modificar su disponibilidad.
- Desactivar productos mediante eliminación lógica.
- Crear, consultar, actualizar y eliminar categorías.
- Consultar y actualizar inventario, y reducir el stock de un producto.
- Documentación de operaciones de productos y categorías mediante anotaciones OpenAPI.
- Dependencias de seguridad para autenticación JWT y control de acceso.

## Arquitectura

```mermaid
flowchart LR
  A["Frontend React / otros clientes"] --> B["Controladores REST"]
  B --> C["Servicios: lógica de negocio"]
  C --> D["Repositorios Spring Data JPA"]
  D --> E["Base de datos Oracle"]
  F["Configuración y seguridad"] -.-> B
```

El código separa responsabilidades en los paquetes `controller`, `service`, `repository`, `model`, `config` y `exception`.

## Stack tecnológico

| Capa | Tecnología |
| --- | --- |
| Lenguaje | Java 17 |
| Framework | Spring Boot 3.3.5 |
| API | Spring Web (REST) |
| Persistencia | Spring Data JPA, driver Oracle JDBC |
| Seguridad | Spring Security, JJWT |
| Documentación | Springdoc OpenAPI 2.2.0 |
| Herramientas | Maven Wrapper, Lombok |
| Pruebas | Spring Boot Starter Test |

## Endpoints

### Productos

| Método | Ruta | Operación |
| --- | --- | --- |
| GET | `/api/v1/products` | Listar productos; admite `?disponibles=true` |
| GET | `/api/v1/products/{id}` | Consultar por identificador |
| POST | `/api/v1/products` | Crear producto |
| PUT | `/api/v1/products/{id}` | Actualizar producto |
| PATCH | `/api/v1/products/{id}/disponibilidad` | Modificar disponibilidad |
| DELETE | `/api/v1/products/{id}` | Desactivar producto |
| PUT | `/api/v1/products/{id}/reducir-stock?cantidad=1` | Reducir stock |

### Categorías e inventario

| Método | Ruta | Operación |
| --- | --- | --- |
| GET | `/api/v1/categories` | Listar categorías |
| GET | `/api/v1/categories/{id}` | Consultar categoría |
| POST | `/api/v1/categories` | Crear categoría |
| PUT | `/api/v1/categories/{id}` | Actualizar categoría |
| DELETE | `/api/v1/categories/{id}` | Eliminar categoría |
| GET | `/api/v1/stock` | Consultar inventario |
| PUT | `/api/v1/stock/{productoId}` | Actualizar stock del producto |

Las rutas corresponden a los controladores del repositorio. Los permisos y datos requeridos dependen de la configuración de seguridad y de los modelos del proyecto.

## Ejecutar en local

**Requisitos:** JDK 17, Git y acceso autorizado a una base de datos Oracle compatible con la configuración del servicio. El repositorio incluye Maven Wrapper.

```bash
git clone https://github.com/pauzunigaa/bosque-antiguo-producto.git
cd bosque-antiguo-producto
```

### Configuración de la base de datos

El servicio utiliza Oracle. Para mantener la configuración de acceso separada del código, la conexión se define mediante estas variables de entorno:

| Variable | Valor que debes proporcionar |
| --- | --- |
| `DB_URL` | URL JDBC de Oracle de tu instancia; si usa Wallet, mantenlo fuera del repositorio. |
| `DB_USERNAME` | Usuario de la base de datos con los permisos necesarios. |
| `DB_PASSWORD` | Contraseña vigente de ese usuario. |

En IntelliJ IDEA abre **Run → Edit Configurations**, selecciona la aplicación Spring Boot y agrega las tres variables en **Environment variables**. No compartas ni versiones una configuración de ejecución que incluya secretos. También puedes definirlas en el entorno del sistema o de tu plataforma de despliegue. Las variables `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD` de Spring Boot pueden sobrescribir directamente estas propiedades.

Spring Boot no carga automáticamente archivos `.env`; las variables deben definirse en el entorno o mediante la configuración de ejecución del IDE.

Las credenciales, los tokens y los archivos Wallet deben mantenerse fuera del control de versiones. Si una credencial fue expuesta anteriormente, debe rotarse o revocarse.

Linux/macOS:

```bash
./mvnw spring-boot:run
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

El frontend de desarrollo utiliza `http://localhost:8080/api/v1` por defecto; verificar el puerto configurado. En el entorno local se puede consultar Swagger UI si Springdoc se encuentra habilitado y la configuración de seguridad permite el acceso.

### Compilación y pruebas

```bash
./mvnw clean test
./mvnw clean package
```

En Windows, usar `.\mvnw.cmd` en lugar de `./mvnw`. Las pruebas pueden requerir una base de datos o configuración de prueba.

## Repositorios relacionados

- [Frontend React](https://github.com/pauzunigaa/bosque-antiguo-react)
- [Repositorio del proyecto Bosque Antiguo](https://github.com/pauzunigaa/bosque-antiguo)

## Mi participación

Trabajé principalmente en el microservicio de productos durante el desarrollo colaborativo de Bosque Antiguo. Este proyecto me permitió aplicar Java y Spring Boot, estructurar una API REST y conectar la lógica de negocio con Oracle. Las funcionalidades descritas corresponden al alcance del servicio desarrollado en equipo.

[Ver el caso de estudio en mi portafolio](https://paulina-zuniga.vercel.app/proyectos/bosque-antiguo/).

<!-- Sugerencia de documentación: una vez obtenidas capturas reales y autorizadas,
subir docs/images/swagger.png y docs/images/architecture.png y enlazarlas aquí.
No incluir credenciales, hosts privados ni datos de clientes. -->

