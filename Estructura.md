# 📂 Estructura del Proyecto

## Organización por capas

### `com.helpdesk`

| Archivo | Descripción |
|---------|-------------|
| `HelpDeskApplication.java` | Punto de entrada de Spring Boot |

---

## 1. domain — Núcleo de negocio (sin frameworks)

**Regla:** Ninguna clase en esta carpeta importa Spring, JPA o Lombok.

### 1.1 entity — Entidades con lógica de dominio

| Clase | Responsabilidad |
|-------|-----------------|
| `Incidencia.java` | Ciclo de vida del ticket: crear, asignar, resolver, cerrar |
| `Usuario.java` | Autenticación, roles, permisos |
| `Rol.java` | Conjunto de permisos por tipo de usuario |
| `Asignacion.java` | Vínculo entre incidencia y técnico |
| `AcuerdoServicio.java` | SLAs: tiempos de respuesta y resolución |
| `Notificacion.java` | Email pendiente/enviado/fallido |
| `HistorialEstado.java` | Auditoría de cada cambio de estado |
| `Comentario.java` | Notas técnicas o visibles para cliente |

### 1.2 valueobject — Objetos de valor inmutables

| Clase | Uso |
|-------|-----|
| `Email.java` | Validación de formato de correo |
| `Prioridad.java` | Wrapper con reglas sobre `NivelPrioridad` |

### 1.3 event — Eventos de dominio (inmutables)

| Clase | Disparado cuando... |
|-------|---------------------|
| `TicketCreadoEvent.java` | Un cliente crea una incidencia |
| `EstadoCambiadoEvent.java` | Alguien cambia el estado de un ticket |
| `TicketAsignadoEvent.java` | Se asigna un técnico |
| `TicketResueltoEvent.java` | El técnico marca la solución |
| `SlaVioladoEvent.java` | El ticket supera el tiempo límite |

### 1.4 repository — Puertos (interfaces puras)

| Interfaz | Operaciones principales |
|----------|------------------------|
| `IncidenciaRepository.java` | Guardar, buscar por estado, listar por cliente/técnico |
| `UsuarioRepository.java` | Guardar, buscar por email, listar por rol |
| `AsignacionRepository.java` | Guardar, buscar activa por incidencia |
| `AcuerdoServicioRepository.java` | Guardar, buscar activo por prioridad |
| `ComentarioRepository.java` | Guardar, listar por incidencia |
| `HistorialEstadoRepository.java` | Guardar, listar ordenado por fecha |
| `NotificacionRepository.java` | Guardar, listar pendientes |

### 1.5 service — Servicios de dominio

| Clase | Lógica que no pertenece a una sola entidad |
|-------|-------------------------------------------|
| `AsignacionService.java` | Elegir técnico automáticamente (round-robin) |
| `SlaService.java` | Calcular fechas límite, verificar horario hábil |

### 1.6 enums — Tipos enumerados

| Enum | Valores |
|------|---------|
| `EstadoIncidencia.java` | `ABIERTO`, `ASIGNADO`, `EN_PROGRESO`, `RESUELTO`, `CERRADO` |
| `NivelPrioridad.java` | `BAJA`, `MEDIA`, `ALTA`, `CRITICA` (con tiempos SLA) |
| `RolUsuario.java` | `CLIENTE`, `TECNICO`, `ADMINISTRADOR` (con permisos) |
| `TipoNotificacion.java` | `CREACION_TICKET`, `ASIGNACION`, `CAMBIO_ESTADO`, `RESOLUCION`, `SLA_VIOLADO` |

---

## 2. application — Orquestación de casos de uso

### 2.1 dto — Objetos de transferencia

#### request (entrada, validados con Jakarta Validation)

| DTO | Campos principales |
|-----|-------------------|
| `CrearIncidenciaRequestDTO.java` | titulo, descripcion, prioridad |
| `AsignarTicketRequestDTO.java` | tecnicoId, motivo |
| `ResolverTicketRequestDTO.java` | solucion |
| `LoginRequestDTO.java` | email, password |
| `RegistroRequestDTO.java` | nombre, email, password, telefono |

#### response (salida)

| DTO | Qué devuelve |
|-----|-------------|
| `IncidenciaResponseDTO.java` | Datos completos de un ticket |
| `IncidenciaSummaryDTO.java` | Vista resumida para listados |
| `UsuarioResponseDTO.java` | Datos de usuario (sin password) |
| `JwtResponseDTO.java` | Token, tipo, expiración |
| `DashboardMetricsDTO.java` | Métricas para el panel de admin |

### 2.2 command — Intenciones de cambio (CQRS)

| Command | Acción |
|---------|--------|
| `CrearIncidenciaCommand.java` | Crear un ticket nuevo |
| `AsignarTicketCommand.java` | Asignar técnico a ticket |
| `ResolverTicketCommand.java` | Marcar ticket como resuelto |
| `CerrarTicketCommand.java` | Cerrar ticket |
| `CrearUsuarioCommand.java` | Crear usuario desde admin |

### 2.3 usecase — Casos de uso por actor

| Caso de uso | Actor |
|-------------|-------|
| `IncidenciaUseCase.java` | Cliente, Técnico, Admin |
| `AutenticacionUseCase.java` | Todos (login, registro, refresh) |
| `UsuarioUseCase.java` | Admin (gestión de usuarios) |
| `ComentarioUseCase.java` | Técnico, Cliente |
| `ReporteUseCase.java` | Admin (dashboard y métricas) |

### 2.4 service — Servicios de aplicación

| Clase | Tarea |
|-------|-------|
| `NotificacionApplicationService.java` | Orquestar envío de emails tras eventos |
| `IncidenciaQueryService.java` | Consultas optimizadas para lectura |

---

## 3. infrastructure — Adaptadores tecnológicos

**Regla:** Implementa las interfaces del dominio con tecnología concreta.

### 3.1 persistence — JPA + Spring Data

| Subpaquete | Contenido |
|------------|-----------|
| `entity/` | Entidades JPA con `@Entity`, `@Table`, `@Id` |
| `repository/` | Implementaciones de los puertos del dominio |
| `mapper/` | MapStruct: convierte JPA Entity ↔ Domain Entity |

### 3.2 notification — Adaptador SMTP

| Clase | Función |
|-------|---------|
| `SmtpNotificationAdapter.java` | Enviar emails reales vía Spring Mail |
| `EmailTemplateService.java` | Generar HTML/texto para cada tipo de notificación |

### 3.3 event — Publicador de eventos

| Clase | Función |
|-------|---------|
| `SpringEventPublisher.java` | Implementa `DomainEventPublisher` del dominio |
| `TicketEventListener.java` | Escucha eventos y crea notificaciones |
| `SlaEventListener.java` | Escucha violaciones de SLA y alerta a admin |

### 3.4 security — JWT y filtros

| Clase | Función |
|-------|---------|
| `JwtTokenProvider.java` | Generar y validar tokens JWT |
| `JwtAuthenticationFilter.java` | Interceptar cada request y validar token |
| `UserDetailsServiceImpl.java` | Cargar usuario desde base de datos |
| `CustomUserDetails.java` | Adaptar `Usuario` a `UserDetails` de Spring |

### 3.5 config — Beans de Spring

| Clase | Qué configura |
|-------|---------------|
| `SecurityConfig.java` | Filtros, autorización por roles, CORS |
| `AsyncConfig.java` | Pool de hilos para notificaciones asíncronas |
| `MailConfig.java` | Servidor SMTP |

---

## 4. presentation — API REST

| Subpaquete | Contenido |
|------------|-----------|
| `controller/` | `@RestController` con endpoints HTTP |
| `filter/` | Filtros adicionales (logging, tracing) |
| `exception/` | `@ControllerAdvice` + manejadores globales de error |


---

## Principios aplicados en cada capa

| Principio | Dónde se ve |
|-----------|-------------|
| **Inversión de dependencias** | Dominio define `IncidenciaRepository`; infraestructura implementa `JpaIncidenciaRepositoryAdapter` |
| **Tell, Don't Ask** | `incidencia.resolver(solucion)` en vez de `if (incidencia.getEstado() == ABIERTO)` |
| **Inmutabilidad** | `TicketCreadoEvent` no tiene setters; se construye una sola vez |
| **CQRS** | `CrearIncidenciaCommand` modifica; `IncidenciaQueryService` solo lee |
| **Event-Driven** | `EstadoCambiadoEvent` desacopla la notificación del cambio de estado |