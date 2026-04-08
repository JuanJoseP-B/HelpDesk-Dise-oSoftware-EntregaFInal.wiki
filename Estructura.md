## 📂 Estructura del Proyecto

El repositorio sigue un enfoque de monorepositorio, separando claramente el cliente del servidor:

* ☕ **`backend/`** *(Java + Spring Boot)*
    * ⚙️ **`src/main/java/.../config/`**: Configuraciones (Seguridad, LDAP, CORS).
    * 🚦 **`src/main/java/.../controllers/`**: Endpoints de la API REST.
    * 📦 **`src/main/java/.../models/`**: Entidades de BD y clases del Patrón State.
    * 🗄️ **`src/main/java/.../repositories/`**: Interfaces JPA para PostgreSQL.
    * 🧠 **`src/main/java/.../services/`**: Lógica de negocio principal.
* 💻 **`frontend/`** *(TypeScript)*
    * 🧱 **`src/components/`**: Componentes visuales reutilizables.
    * 📄 **`src/pages/`**: Vistas de la aplicación (Dashboard, Login).
    * 🌐 **`src/services/`**: Peticiones HTTP hacia el backend.
    * 🏷️ **`src/types/`**: Interfaces y tipado estricto.
* 📚 **`docs/`**: Almacenamiento de diagramas UML y recursos visuales.
* 📖 **`README.md`**: Punto de entrada a la documentación.