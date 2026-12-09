# Sportmatch — Backend

Proyecto académico de una plataforma para organizar actividades deportivas y conectar jugadores. Backend REST desarrollado con Java y Spring Boot.

## Tecnologías

- Java 17, Spring Boot y Maven
- Spring Data JPA y PostgreSQL
- Autenticación JWT
- Swagger / OpenAPI
- Integración con Open-Meteo

## Funcionalidades

- Gestión de usuarios y jugadores.
- Organización de actividades deportivas y participación.
- Reportes y auditoría.
- Consulta de información meteorológica.

## Ejecución local

Requisitos: JDK 17 y una base de datos PostgreSQL local. Crear una base de datos vacía y configurar variables de entorno en PowerShell (reemplazar los valores de ejemplo):

```powershell
$env:DB_URL = 'jdbc:postgresql://localhost:5432/sportmatch'
$env:DB_USER = 'usuario_local'
$env:DB_PASSWORD = 'contraseña_local'
$env:JWT_SECRET = 'TU_SECRETO_SEGURO_COMPATIBLE_CON_JWT'
.\mvnw.cmd spring-boot:run
```

En Linux/macOS, definir las mismas variables con `export` y ejecutar `./mvnw spring-boot:run`.

Documentación de la API: `http://localhost:8080/swagger-ui.html`.

## Seguridad

No publicar contraseñas, tokens, secretos JWT ni datos reales. Configurar los valores de forma local. Esta copia contiene solo el backend, sin los archivos de base de datos ni el frontend del proyecto original.
