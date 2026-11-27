# Hola, soy Emiliano Grimaldi 👋

### Desarrollador Fullstack Junior | Python (FastAPI) • Node.js • React • TypeScript

Estudiante en etapa final de la **Tecnicatura Universitaria en Programación en la UTN** (a 1 materia de recibirme), con experiencia práctica en el diseño, arquitectura y desarrollo de aplicaciones web fullstack de extremo a extremo. Especializado en APIs RESTful asíncronas, persistencia transaccional en bases de datos relacionales e interfaces reactivas con React y TypeScript estricto.

- 🔭 **Enfoque actual:** Arquitectura limpia en capas, patrones de diseño (*Unit of Work*, *Repository*), seguridad basada en JWT/HttpOnly y desarrollo frontend moderno.
- 🛒 **Experiencia de dominio:** Plataformas e-commerce transaccionales, gestión de inventario, control de estados y paneles administrativos con métricas en tiempo real.
- 💼 **Disponibilidad:** 100% remoto | Jornada flexible o full-time.
- 📍 **Ubicación:** Quilmes, Buenos Aires, Argentina.

---

## 🚀 Proyectos Destacados

### 🍔 [Food Store – Sistema de Gestión y Pedidos de Comida (TPI UTN)](https://foodstore-web.onrender.com/)
> Plataforma web fullstack de comercio electrónico gastronómico orientada al consumidor final y a la administración integral del negocio (catálogo, inventario, rubros, métricas y usuarios).

- **Deploy en vivo:** [foodstore-web.onrender.com](https://foodstore-web.onrender.com/)
- **Repositorio:** [github.com/EmilianoGrimaldi/food-store-tpi](https://github.com/EmilianoGrimaldi/food-store-tpi)
- **Video Demostrativo:** [Ver demo en YouTube](https://youtu.be/8q-tpc_XRos)
- **Backend & Arquitectura:** API REST asíncrona en **Python** con **FastAPI** y **SQLModel/SQLAlchemy** (compatible con SQLite y PostgreSQL), estructurada en capas desacopladas (*Routers*, *Domain Services*, *Unit of Work* y `BaseRepository[T]`) con inyección de dependencias.
- **Transacciones & Reglas de Negocio:** Patrón *Unit of Work* mediante *context managers* para garantizar transacciones ACID atómicas y máquina de estados finitos de pedidos (`PENDIENTE` → `EN_PREPARACION` → `ENTREGADO` / `CANCELADO`) con descuento y restitución automática de stock.
- **Seguridad:** Autenticación y control de acceso basado en roles (**RBAC**) mediante tokens **JWT** almacenados en cookies `HttpOnly` (`SameSite=Lax`) y hashing con **
