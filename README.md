# Bosque Antiguo | Microservicio de productos

> Backend REST para gestionar el catálogo, las categorías y el inventario de un sistema de comercio electrónico. Proyecto académico colaborativo de Duoc UC.

![Java 17](https://img.shields.io/badge/Java-17-42638F?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-JDBC-BA3333?style=flat-square)
![REST](https://img.shields.io/badge/API-REST-42638F?style=flat-square)

## Descripción

Este repositorio forma parte de Bosque Antiguo, un proyecto de comercio electrónico organizado en microservicios. El servicio concentra la lógica de productos, categorías y stock, exponiendo una API REST consumible desde aplicaciones cliente.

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

### Configuración segura de la base de datos

Este servicio utiliza Oracle. La conexión se configura fuera del repositorio mediante estas variables de entorno obligatorias:

| Variable | Valor que debes proporcionar |
| --- | --- |
| `DB_URL` | URL JDBC de Oracle de tu instancia; si usa Wallet, mantenlo fuera del repositorio. |
| `DB_USERNAME` | Usuario de la base de datos con los permisos necesarios. |
| `DB_PASSWORD` | Contraseña vigente de ese usuario. |

En IntelliJ IDEA abre **Run → Edit Configurations**, selecciona la aplicación Spring Boot y agrega las tres variables en **Environment variables**. No compartas ni versiones una configuración de ejecución que incluya secretos. También puedes definirlas en el entorno del sistema o de tu plataforma de despliegue. Las variables `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD` de Spring Boot pueden sobrescribir directamente estas propiedades.

Una vez configurada la conexión, inicia el servicio con `./mvnw spring-boot:run` (Linux/macOS) o `.\mvnw.cmd spring-boot:run` (Windows). Si utilizas un archivo `.env`, recuerda que Spring Boot no lo carga automáticamente: configúralo mediante tu IDE o gestor de entorno.

No publiques contraseñas, archivos locales de configuración ni archivos de Wallet. Si una credencial se compartió anteriormente, revócala o rótala en la base de datos.

**No versionar credenciales, tokens ni archivos de wallet.**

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

## Contexto profesional

Proyecto desarrollado en equipo durante la formación de Analista Programador. Participación de Paulina Zúñiga en Bosque Antiguo, con foco en desarrollo web y el dominio de productos. Las funcionalidades y dependencias descritas representan el alcance técnico del microservicio colaborativo, no una atribución exclusiva de su implementación.

<!-- Sugerencia de documentación: una vez obtenidas capturas reales y autorizadas,
subir docs/images/swagger.png y docs/images/architecture.png y enlazarlas aquí.
No incluir credenciales, hosts privados ni datos de clientes. -->

