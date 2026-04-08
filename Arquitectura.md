# 🏗️ Arquitectura y Diseño

El sistema sigue:
- Arquitectura en capas
- Separación de responsabilidades
- Principios de escalabilidad

---

## 📌 Diagrama de Contexto
<img width="551" height="399" alt="diagramaDeContexto drawio" src="https://github.com/user-attachments/assets/3424e2f8-27e7-4a2f-8290-54726473a15b" />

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


![DiagramaClasesV2](https://github.com/user-attachments/assets/3baca762-3889-4309-b245-054d37b9646a)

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