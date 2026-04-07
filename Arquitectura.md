# 🏗️ Arquitectura y Diseño

El sistema sigue:
- Arquitectura en capas
- Separación de responsabilidades
- Principios de escalabilidad

---

## 📌 Diagrama de Contexto

Incluye:
- Usuarios (Cliente, Técnico, Admin)
- Sistemas externos (LDAP, SMTP)

---

## 🗄️ Modelo Entidad-Relación

Entidades principales:
- Usuario
- Ticket
- Categoría
- Comentario

Relaciones:
- Usuario → crea → Tickets
- Ticket → pertenece → Categoría
- Ticket → tiene → Comentarios

---

## 🧩 Diagrama de Clases

Capas del backend:

- Controller
- Service
- Repository
- Model
- DTO

---

## 🔄 Estados del Ticket

Restricciones:
- Solo técnicos → "En Progreso"
- Solo técnicos/admin → "Cerrar"