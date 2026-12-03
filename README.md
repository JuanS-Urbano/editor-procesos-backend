# Editor de procesos · Backend

API REST para un **sistema de gestión de procesos de negocio multiempresa**: cada organización se registra, administra sus usuarios y roles, y modela sus procesos con actividades, arcos y gateways (notación inspirada en BPMN).

> Proyecto académico en equipo — Pontificia Universidad Javeriana, 2026.
> Frontend: [editor-procesos-frontend](https://github.com/JuanS-Urbano/editor-procesos-frontend)

## Funcionalidades

- **Multiempresa con aislamiento de datos:** los procesos pertenecen a la empresa, no al usuario; cada consulta valida que el usuario tenga acceso.
- **Autenticación JWT** con Spring Security y roles (administrador, editor, solo lectura).
- **Modelado de procesos:** pools, lanes, actividades, arcos y gateways (exclusivos, paralelos e inclusivos), con roles funcionales por lane.
- **Trazabilidad:** historial de cambios, estados (borrador / publicado) y eliminación lógica.
- Mensajería entre procesos, notificaciones y métricas.

## Tecnologías

| Área | Herramientas |
|---|---|
| Backend | Java 21 · Spring Boot 3.3 · Spring Data JPA · Spring Security · JJWT · ModelMapper · Lombok |
| Base de datos | PostgreSQL |
| Calidad | JUnit 5 · Mockito · JaCoCo · SonarQube |
| Rendimiento | Apache JMeter (smoke, carga y estrés) · colección de Postman |
| Despliegue | Docker (build multi-etapa) · Kubernetes (MicroK8s) · GitHub Actions · GHCR |

## Arquitectura

```
controller/   → 14 controladores REST bajo /api/v1 (auth, empresas, usuarios, pools, procesos,
                actividades, arcos, gateways, roles-proceso, mensajes, notificaciones, métricas…)
service/      → interfaces + impl/ con las reglas de negocio y validación de permisos
repository/   → Spring Data JPA con consultas JPQL para visibilidad por empresa y filtros
model/entity/ → core (Empresa, Usuario), process (Pool, Proceso, Lane, RolProceso), bpmn (Actividad, Arco, Gateway)
config/       → SecurityConfig, JwtAuthFilter, JwtService, CORS, DataSeeder
exception/    → GlobalExceptionHandler con respuestas JSON uniformes
```

## Cómo ejecutarlo

Requisitos: Java 21 y una base PostgreSQL.

```bash
# 1. Variables de entorno (ver .env.example)
export DB_URL=jdbc:postgresql://localhost:5432/editorprocesos
export DB_USERNAME=postgres
export DB_PASSWORD=tu_clave
export JWT_SECRET=$(openssl rand -base64 48)

# 2. Ejecutar
./mvnw spring-boot:run          # API en http://localhost:8080

# 3. Pruebas unitarias
./mvnw test                     # los tests @SpringBootTest también necesitan las variables anteriores
```

Con Docker:

```bash
docker build -t editor-procesos-backend .
docker run -p 8080:8080 --env-file .env editor-procesos-backend
```

## Despliegue

Cada push a `main` construye la imagen, la publica en GitHub Container Registry y la despliega en un clúster MicroK8s (`k8s/deployment.yaml`). Las credenciales se leen de un Secret de Kubernetes que el workflow crea a partir de los GitHub Secrets `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` y `JWT_SECRET`.

## Mi aporte

Trabajé principalmente en la **capa de servicios y reglas de negocio** (validación de permisos por empresa, pools, procesos, actividades y mensajería), en las **entidades JPA**, en la **configuración de seguridad**, en el **manejo global de errores**, en la mayor parte de las **pruebas unitarias** y en la mejora de calidad con **SonarQube**.

## Equipo

Juan Sebastián Urbano · Pardo250 · Khamarhack · Julio César Useche Llanos
