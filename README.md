# BookingGrass
# 🏟️ SportSpace SaaS (BookingGrass)
> **Plataforma de Gestión de Complejos Deportivos Multi-Inquilino con Capacidades Offline-First**

![Banner del Proyecto](link-a-tu-imagen-banner.png)
## 🚀 Visión General
Solución B2B diseñada para digitalizar la operación de centros deportivos. A diferencia de las herramientas tradicionales, este SaaS resuelve problemas críticos de **concurrencia en reservas** y **continuidad operativa** en zonas con internet inestable mediante una arquitectura PWA robusta.

**Estado:** 🟢 En Desarrollo (MVP Funcional)

## 🛠️ Stack Tecnológico
| Capa | Tecnologías |
|------|-------------|
| **Frontend** | React, Next.js, TypeScript, TailwindCSS |
| **Estado & Sync** | TanStack Query (React Query), PWA Service Workers |
| **Backend** | NestJS (Arquitectura Modular), Node.js |
| **Base de Datos** | PostgreSQL, Prisma ORM |
| **Infraestructura** | Docker, Vercel/AWS |

## 🏛️ Arquitectura y Desafíos Técnicos

### 1. Motor de Reservas & Concurrencia (Optimistic Locking)
Uno de los mayores retos fue evitar el "Double-Booking" (dos usuarios reservando la misma hora simultáneamente).
- **Solución:** Implementé un mecanismo de bloqueo optimista en la base de datos.
- **Resultado:** Integridad de datos garantizada al 100% incluso bajo alta carga de peticiones concurrentes.

### 2. Experiencia Offline-First (PWA)
Los complejos deportivos suelen tener conectividad WiFi deficiente en las canchas.
- **Solución:** Uso de **TanStack Query** con persistencia local y *Service Workers*. La aplicación permite al administrador gestionar reservas sin internet; los datos se sincronizan automáticamente ("background sync") al recuperar la conexión.

### 3. Arquitectura Multi-Tenant
- Diseño de base de datos con aislamiento lógico de inquilinos (Tenants), permitiendo que múltiples complejos deportivos usen la plataforma con total seguridad y privacidad de datos.

## 📸 Galería de Funcionalidades
| Calendario de Reservas | Gestión de Caja (POS) |
|------------------------|-----------------------|
| ![Booking](url-img)    | ![POS](url-img)       |

---
### 👤 Autor
**Luis Chirinos Apaza** - Ingeniero de Software Full Stack
[LinkedIn](https://linkedin.com/in/lcsltech) | [Email](mailto:)
