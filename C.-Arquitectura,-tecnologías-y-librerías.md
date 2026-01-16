### Arquitectura general
El sistema se basa en una arquitectura desacoplada SPA + API REST, separando claramente la lógica de presentación, negocio y persistencia de datos.
### Frontend (SPA) ↔ REST API (Laravel) ↔ MySQL

- Frontend (SPA): gestiona la interfaz de usuario y la interacción con el sistema.

- Backend (API REST): expone endpoints para la gestión de usuarios, solicitudes de revisión, asignaciones y estados del vehículo.

- Base de datos: almacena de forma persistente la información del sistema.

Esta arquitectura permite:

Escalabilidad del sistema

Mantenimiento independiente de frontend y backend

Posible ampliación futura a aplicaciones móviles


### Autenticación y seguridad

- La autenticación se realiza mediante JWT (JSON Web Tokens) gestionados por la API.

- El backend emite un token tras un inicio de sesión válido.

- El token se almacena de forma segura en el cliente (cookies httpOnly o secure storage)

Cada petición protegida incluye el token para la validación del usuario

Este enfoque elimina el uso de sesiones tradicionales y facilita el control de acceso por roles:

Cliente

Administrador

Empleado

### Despliegue y entorno

El proyecto utiliza Docker Compose para definir y ejecutar el entorno de desarrollo local, garantizando consistencia entre los distintos servicios y facilitando la puesta en marcha del sistema. Cada servicio cuenta con su Dockerfile independiente para la construcción de contenedores.

El entorno contenerizado está compuesto por los siguientes servicios:
- Backend: API REST desarrollada con Laravel

- Frontend: aplicación SPA desarrollada con React utilizando Vite

- Base de datos: MySQL

### Stack tecnológico
- Frontend: se desarrolla como una SPA utilizando React junto con Vite como herramienta de desarrollo y build.
  - Estilos: TailwindCSS
  - Gestión de datos remotos: React Query
  - Enrutado: react-router-DOM

Esta combinación permite una experiencia de usuario fluida y una base de código mantenible.

- Backend: se implementa como una API REST utilizando Laravel (versión 10+) sobre PHP 8.1 o superior.
  - Auth: JWT (tymon/jwt-auth)
  - ORM: Eloquent
  - Tests: PHPUnit 

Laravel proporciona una estructura robusta, segura y ampliamente utilizada en entornos profesionales.

- Base de datos: Se utiliza MySQL 8 como sistema gestor de base de datos relacional.
  - Modelo relacional claro.
  - Integración directa con Eloquent.
  - Alta compatibilidad en entornos cloud.

La arquitectura del sistema permite desacoplar completamente la interfaz de usuario de la lógica de negocio, facilitando el mantenimiento y futuras ampliaciones del sistema.
┌────────────────────┐
│      Usuario       │
│  (Navegador Web)   │
└─────────┬──────────┘
          │ HTTP / JSON
          ▼
┌────────────────────┐
│     Frontend       │
│  (Interfaz Web)    │
└─────────┬──────────┘
          │ API REST
          ▼
┌────────────────────┐
│     Backend        │
│   Laravel (API)    │
│ - Controladores    │
│ - Servicios        │
│ - Eloquent ORM     │
└─────────┬──────────┘
          │ SQL
          ▼
┌────────────────────┐
│   Base de Datos    │
│      MySQL         │
└────────────────────┘


### Librerias y herramientas
- Gestión de estado: Zustand. Utilizado para gestionar el estado global de la aplicación (usuario autenticado, rol, sesión), ofreciendo una solución ligera y sencilla.

- Fetching de datos: Reat Query + Axios. Permite gestionar peticiones HTTP, cacheo, reintentos automáticos y estados de carga y error.

- UI Componentes: ShadCN + Tailwind. Proporciona componentes accesibles y altamente personalizables, manteniendo control total sobre el diseño.

- Conditional styling: CLSX. Facilita la asignación dinámica de clases CSS en función del estado del componente.

- Formularios
  - Lectura de inputs: Controlled forms con useState. Permiten un control explícito del estado de los formularios.
  - Validaciones: Zod. Utilizado para la validación de datos en el cliente.
  - Errores: useState + zod. Manejo de errores de validación mediante estado local y esquemas de validación.

- Búsquedas y filtros: useSearchParams. Ideal para filtrar por estados (pendiente / asignado / finalizado...), historial de revisiones y URLs compartibles.



















