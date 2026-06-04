# 🏗️ Arquitectura y Diseño

## Patrón: Arquitectura Hexagonal (Ports & Adapters)

El sistema está diseñado para que la **lógica de negocio** sea independiente de frameworks, bases de datos y protocolos de transporte.


## Reglas de la arquitectura

| Regla | Descripción |
|-------|-------------|
| **Dominio puro** | No importa Spring, JPA, ni HTTP. POJOs con lógica de negocio. |
| **Inversión de dependencias** | La infraestructura implementa interfaces del dominio, no al revés. |
| **CQRS** | Commands (escritura) y Queries (lectura) separados. |
| **Event-Driven** | Eventos de dominio desacoplan notificaciones de la lógica principal. |

## Flujo de estados de incidencia

| Estado | Descripción | Actor que transiciona |
|--------|-------------|----------------------|
| **ABIERTO** | Ticket recién creado, sin técnico | Cliente / Sistema |
| **ASIGNADO** | Asignado a un técnico | Admin / Sistema (auto) |
| **EN PROGRESO** | Técnico trabajando en el ticket | Técnico |
| **RESUELTO** | Técnico propone solución | Técnico |
| **CERRADO** | Cliente confirma o cierra por SLA | Cliente / Sistema |

## Niveles de prioridad y SLAs

| Prioridad | Respuesta | Resolución |
|-----------|-----------|------------|
| BAJA | 24 horas | 5 días hábiles |
| MEDIA | 8 horas | 2 días hábiles |
| ALTA | 2 horas | 8 horas |
| CRÍTICA | 30 minutos | 4 horas |

- Cálculo en **horas hábiles** (L-V, 8am-6pm)
- Si se vence el SLA → evento `SlaVioladoEvent` → notificación a Admin

## Diagramas del proyecto

El proyecto incluye 5 vistas arquitectónicas:

1. **Vista de Contexto** — Actores y flujos externos
2. **Vista Funcional (Hexagonal)** — Capas y adaptadores
3. **Vista Lógica (Clases)** — Entidades, enums, relaciones
4. **Vista de Desarrollo** — Paquetes y dependencias entre capas
5. **Vista de Despliegue** — Servidor cloud, Docker, PostgreSQL, SMTP
📄 PÁGINA: Características

---

## 📌 Diagrama de Contexto
<
<img width="893" height="510" alt="Vista de Contexto (HelpDesk )jpg" src="https://github.com/user-attachments/assets/620fd3ef-e8bd-4346-9ccd-e53392e8fbd2" />
>



---

## Vista Funcional (Hexagonal)

<img width="768" height="558" alt="Vista Funcional(HelpDesk(" src="https://github.com/user-attachments/assets/df988e05-57db-4d2b-8ee1-76422db405cf" />



## 🧩 Vista Logica


<img width="1280" height="1042" alt="VistaLogica-(HelpDesk)" src="https://github.com/user-attachments/assets/f3152e7c-7e6c-457b-92cc-c64ffb398e5f" />

---

## 🔄 Vista de desarrollo

<img width="2465" height="3159" alt="vistaDesarrollo(HelpDesk)" src="https://github.com/user-attachments/assets/9e326c50-2ac5-4705-a7ab-86c5931c313f" />


## Diagrama de despliegue

<img width="768" height="551" alt="DiagramaDespliegue(helpDesk)" src="https://github.com/user-attachments/assets/c72148d8-37df-4c35-8fd3-9fe80da42607" />
