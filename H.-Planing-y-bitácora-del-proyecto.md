#### 🔍 Fase 1 — Análisis y Anteproyecto

| Sprint | Fechas | Tareas |
|---|---|---|
| **Sprint 1** | 12/12/2025 – 26/12/2025 | Definición del proyecto · Análisis del problema · Definición de objetivos generales y específicos · Identificación de usuarios (Cliente, Administrador, Empleado) |
| **Sprint 2** | 27/12/2025 – 10/01/2026 | Creación del anteproyecto · Análisis y elección del stack tecnológico · Definición de requisitos funcionales y no funcionales · Finalización del anteproyecto |

> El principal reto fue delimitar correctamente el alcance de cada rol (especialmente empleado vs. administrador) y evaluar el stack tecnológico, valorando alternativas como **Next.js** o **Symfony** antes de decantarse por **React + Vite** y **Laravel**.

---

#### 🎨 Fase 2 — Diseño del Sistema

| Sprint | Fechas | Tareas |
|---|---|---|
| **Sprint 3** | 11/01/2026 – 25/01/2026 | Diseño UI/UX en alta fidelidad en **Figma**: wireframes, vistas, prototipos interactivos y flujo de navegación |
| **Sprint 4** | 26/01/2026 – 09/02/2026 | Diseño de la arquitectura del sistema · Diseño del modelo de base de datos · Definición de endpoints REST |

> El mayor reto fue diseñar vistas útiles para tres perfiles distintos sin multiplicar pantallas, optando por **vistas condicionales por rol**. En base de datos, se modelaron los estados como tabla desacoplada en lugar de `ENUM` para facilitar extensiones futuras sin migraciones.

---

#### ⚙️ Fase 3 — Desarrollo Backend

| Sprint | Fechas | Tareas |
|---|---|---|
| **Sprint 5** | 10/02/2026 – 24/02/2026 | Preparación del entorno backend en local · Configuración de **Laravel** · Orquestación con **Docker Compose** (Laravel + MySQL) · Estructura base del proyecto |
| **Sprint 6** | 25/02/2026 – 10/03/2026 | Autenticación y roles · Implementación de **Laravel Sanctum** · Gestión de usuarios y roles · Endpoints de autenticación y Google OAuth |
| **Sprint 7** | 11/03/2026 – 25/03/2026 | Lógica principal del negocio · Gestión de solicitudes · Máquina de estados · Asignación de empleados · Servicios de dominio |

> El Sprint 5 requirió configurar CORS desde el primer día para la comunicación entre contenedores Docker. El Sprint 6 abordó la unificación de cuentas en el flujo de **Google OAuth** (mismo email, distinto método). El Sprint 7 fue el más exigente: implementar la **máquina de estados** con precondiciones y resolver dos bugs críticos de concurrencia (empleado con doble servicio activo y vehículo con dos solicitudes simultáneas) mediante eventos Eloquent.

---

#### 🖥️ Fase 4 — Desarrollo Frontend

| Sprint | Fechas | Tareas |
|---|---|---|
| **Sprint 8** | 26/03/2026 – 09/04/2026 | Preparación del entorno frontend · Configuración de **React + Vite + TypeScript** · Routing y estructura base · Integración con la API backend |
| **Sprint 9** | 10/04/2026 – 24/04/2026 | Implementación de vistas principales · Vistas de Cliente y Administrador · Formularios y validaciones con **React Hook Form + Zod** |
| **Sprint 10** | 25/04/2026 – 09/05/2026 | Refinamiento UI y experiencia de usuario · Aplicación del diseño de Figma · Manejo de errores · Optimización de la experiencia de usuario |

> Se implementó `ProtectedRoute` como guardia de doble nivel (autenticación + rol). En el Sprint 9 se resolvió el comportamiento intrusivo del widget de **Turnstile** en desarrollo mediante detección automática de entorno. El Sprint 10 corrigió inconsistencias responsive detectadas al aplicar el diseño de Figma sobre los componentes reales.

---

#### ✅ Fase 5 — Pruebas y Cierre

| Sprint | Fechas | Tareas |
|---|---|---|
| **Sprint 11** | 10/05/2026 – 24/05/2026 | Pruebas funcionales · Corrección de errores · Ajustes finales y despliegue en producción (AWS EC2) |
| **Sprint 12** | 25/05/2026 – 29/05/2026 | Redacción de conclusiones · Preparación de la memoria final · Preparación de la defensa |

> El despliegue en **AWS EC2** fue la mayor complejidad operativa: configurar **PHP-FPM + Nginx + Queue Worker** bajo Supervisor en un único contenedor y coordinar los volúmenes compartidos de **Certbot** con Nginx para la gestión autónoma de certificados SSL.