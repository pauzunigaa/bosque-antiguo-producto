# Bosque Antiguo | Microservicio de productos

Rama `crud-productos` del proyecto académico. Requisitos: Java 17 y una base de datos MySQL configurada.

### Configuración segura de la base de datos

Este servicio utiliza MySQL. La conexión se configura fuera del repositorio mediante estas variables de entorno obligatorias:

| Variable | Valor que debes proporcionar |
| --- | --- |
| `DB_URL` | Por ejemplo, `jdbc:mysql://localhost:3306/nombre_base` para una base local. |
| `DB_USERNAME` | Usuario de la base de datos con los permisos necesarios. |
| `DB_PASSWORD` | Contraseña vigente de ese usuario. |

En IntelliJ IDEA abre **Run → Edit Configurations**, selecciona la aplicación Spring Boot y agrega las tres variables en **Environment variables**. No compartas ni versiones una configuración de ejecución que incluya secretos. También puedes definirlas en el entorno del sistema o de tu plataforma de despliegue. Las variables `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD` de Spring Boot pueden sobrescribir directamente estas propiedades.

Una vez configurada la conexión, inicia el servicio con `./mvnw spring-boot:run` (Linux/macOS) o `.\mvnw.cmd spring-boot:run` (Windows). Si utilizas un archivo `.env`, recuerda que Spring Boot no lo carga automáticamente: configúralo mediante tu IDE o gestor de entorno.

No publiques contraseñas, archivos locales de configuración ni archivos de Wallet. Si una credencial se compartió anteriormente, revócala o rótala en la base de datos.
