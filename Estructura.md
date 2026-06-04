# 📂 Estructura del proyecto
com.helpdesk
├── HelpDeskApplication.java
│
├── domain                          ← Núcleo de negocio (sin frameworks)
│   ├── entity                      ← Entidades con lógica de dominio
│   │   ├── Incidencia.java
│   │   ├── Usuario.java
│   │   ├── Rol.java
│   │   ├── Asignacion.java
│   │   ├── AcuerdoServicio.java
│   │   ├── Notificacion.java
│   │   ├── HistorialEstado.java
│   │   └── Comentario.java
│   ├── valueobject                 ← Objetos de valor inmutables
│   │   ├── Email.java
│   │   └── Prioridad.java
│   ├── event                       ← Eventos de dominio
│   │   ├── TicketCreadoEvent.java
│   │   ├── EstadoCambiadoEvent.java
│   │   ├── TicketAsignadoEvent.java
│   │   ├── TicketResueltoEvent.java
│   │   └── SlaVioladoEvent.java
│   ├── repository                  ← Puertos (interfaces puras)
│   │   ├── IncidenciaRepository.java
│   │   ├── UsuarioRepository.java
│   │   └── ...
│   ├── service                     ← Servicios de dominio
│   │   ├── AsignacionService.java
│   │   └── SlaService.java
│   └── enums
│       ├── EstadoIncidencia.java
│       ├── NivelPrioridad.java
│       ├── RolUsuario.java
│       └── TipoNotificacion.java
│
├── application                     ← Orquestación de casos de uso
│   ├── dto
│   │   ├── request                 ← DTOs de entrada (validados)
│   │   └── response                ← DTOs de salida
│   ├── command                     ← Intenciones de cambio (CQRS)
│   ├── usecase                     ← Casos de uso por actor
│   └── service                     ← Servicios de aplicación
│
├── infrastructure                  ← Adaptadores tecnológicos
│   ├── persistence                 ← JPA + Spring Data
│   │   ├── entity                  ← Entidades JPA (@Entity)
│   │   ├── repository              ← Implementaciones de puertos
│   │   └── mapper                  ← MapStruct (JPA ↔ Domain)
│   ├── notification                ← Adaptador SMTP
│   ├── event                       ← Publicador Spring Events
│   ├── security                    ← JWT, filtros, UserDetails
│   └── config                      ← Beans de Spring
│
└── presentation                    ← API REST
├── controller                  ← @RestController
├── filter                      ← JWT Filter
└── exception                   ← @ControllerAdvice + handlers