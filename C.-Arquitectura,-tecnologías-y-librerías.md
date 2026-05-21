## C.1 Arquitectura / Tecnología

El sistema emplea un stack moderno separado en cliente, servidor y contenedores, posibilitando despliegues ágiles y una separación de responsabilidades clara.

### Diagrama de Arquitectura

```mermaid
graph TB
    subgraph Cliente ["🖥️ Frontend — Puerto 5173"]
        REACT["React 18 + TypeScript"]
        VITE["Vite 7"]
        TW["Tailwind CSS 4"]
        SHADCN["shadcn/ui + Radix UI"]
        RHF["React Hook Form + Zod"]
        AXIOS["Axios (Interceptor Bearer)"]
        RRD["React Router DOM"]
        RECHARTS["Recharts"]
    end

    subgraph Servidor ["⚙️ Backend — Puerto 8000"]
        LARAVEL["Laravel 12 (PHP 8.2)"]
        SANCTUM["Laravel Sanctum 4"]
        ELOQUENT["Eloquent ORM"]
        POLICIES["Policies + Middleware"]
        RESEND["Resend (Email API)"]
        QUEUES["Laravel Queues"]
    end

    subgraph Datos ["🗄️ Base de Datos — Puerto 3306"]
        MYSQL["MySQL 8.0"]
    end

    subgraph Admin ["🔧 Administración — Puerto 8081"]
        PMA["phpMyAdmin"]
    end

    REACT --> AXIOS
    AXIOS -->|"REST API + Bearer Token"| LARAVEL
    LARAVEL --> SANCTUM
    LARAVEL --> ELOQUENT
    ELOQUENT --> MYSQL
    PMA --> MYSQL
    LARAVEL --> RESEND
```

### C.2 Stack Tecnológico

#### Frontend

| Tecnología | Versión | Propósito |
|---|---|---|
| **React** | 18.3 | Librería UI declarativa basada en componentes |
| **TypeScript** | 5.9 | Tipado estático fuerte sobre JavaScript |
| **Vite** | 7.2 | Bundler y servidor de desarrollo ultrarrápido con HMR |
| **Tailwind CSS** | 4.1 | Framework CSS utility-first para estilización |
| **shadcn/ui** + **Radix UI** | Latest | Componentes accesibles y altamente personalizables |
| **Lucide React** | 0.562 | Librería de iconografía SVG |
| **React Router DOM** | 7.12 | Enrutamiento declarativo con rutas anidadas y protegidas |
| **React Hook Form** | 7.71 | Gestión de formularios con mínimas renderizaciones |
| **Zod** | 4.3 | Validación de esquemas TypeScript-first |
| **Recharts** | 3.8 | Gráficos interactivos y compositivos (dashboard) |
| **Axios** | 1.13 | Cliente HTTP con interceptores para el Bearer Token |
| **Sonner** | 2.0 | Sistema de notificaciones toast |
| **date-fns** | 4.1 | Utilidades de formateo de fechas |
| **@react-oauth/google** | 0.13 | Integración OAuth 2.0 con Google |
| **@marsidev/react-turnstile** | 1.5 | Widget de Cloudflare Turnstile (CAPTCHA anti-spam) |

#### Backend

| Tecnología | Versión | Propósito |
|---|---|---|
| **Laravel** | 12.x | Framework PHP MVC para API RESTful |
| **PHP** | 8.2 | Lenguaje de servidor con enums y typed properties |
| **Laravel Sanctum** | 4.3 | Autenticación ligera basada en tokens de acceso personal |
| **Eloquent ORM** | Incluido | Mapeo objeto-relacional con relaciones, scopes y eventos |
| **Resend** | 1.3 | API de envío de emails transaccionales |
| **Laravel Queues** | Incluido | Procesamiento asíncrono de tareas en segundo plano |
| **Google API Client** | 2.15 | Verificación de tokens de Google OAuth en servidor |
| **Laravel Socialite** | 5.24 | Abstracción de autenticación social |

#### Infraestructura

| Tecnología | Propósito |
|---|---|
| **Docker** | Contenedorización de cada servicio |
| **Docker Compose** | Orquestación multi-contenedor |
| **MySQL 8.0** | Motor de base de datos relacional |
| **phpMyAdmin** | Interfaz web de administración de la BD |

### C.3 Autenticación y Seguridad

El sistema implementa un modelo de seguridad multi-capa que protege tanto el acceso a la API como la navegación en el frontend.

#### Flujo de Autenticación

```mermaid
sequenceDiagram
    participant C as Cliente (React)
    participant A as API (Laravel)
    participant S as Sanctum
    participant DB as MySQL

    C->>A: POST /api/login {email, password}
    A->>DB: Verificar credenciales (Hash::check)
    DB-->>A: Usuario válido
    A->>S: Crear Personal Access Token
    S-->>A: plainTextToken
    A-->>C: {user, token}
    C->>C: Almacenar token en localStorage

    Note over C,A: Peticiones posteriores

    C->>A: GET /api/solicitudes (Authorization: Bearer {token})
    A->>S: Verificar token (auth:sanctum)
    S->>DB: Buscar en personal_access_tokens
    DB-->>S: Token válido + user_id
    S-->>A: Usuario autenticado
    A->>A: Evaluar Policy/Middleware
    A-->>C: Respuesta JSON
```

#### Capas de seguridad

| Capa | Mecanismo | Implementación |
|---|---|---|
| **Autenticación** | Tokens de acceso personal | **Laravel Sanctum** con expiración a **720 min (12h)** configurada en `config/sanctum.php` |
| **Política de Contraseñas** | Validación de robustez | Enmascaramiento de complejidad (mín. 8 caracteres, mayúsculas, minúsculas, números y símbolos) tanto en **Zod (Frontend)** como en **Laravel Rules (Backend)** |
| **Autorización de rutas API** | Middleware de rol | `RolAdminMiddleware` verifica el slug del rol del usuario antes de pasar la petición al controlador |
| **Autorización de recursos** | Policies | `SolicitudPolicy`, `VehiculoPolicy`, `PagoPolicy`, `UserPolicy`, `HistorialPolicy` con método `before()` que concede acceso total al administrador |
| **Protección de vistas** | Route Guards | Componente `ProtectedRoute` en React que verifica rol en el contexto de autenticación y redirige a `/login` o `/dashboard` según corresponda |
| **Validación de datos** | Form Requests | `StoreSolicitudRequest`, `StoreUserRequest`, `StoreVehiculoRequest`, etc. con reglas de validación estrictas en el servidor |
| **Protección CORS** | Configuración explícita | `config/cors.php` limita los orígenes permitidos a `FRONTEND_URL` con `supports_credentials: true` |
| **Anti-spam** | Cloudflare Turnstile | Verificación server-side del token CAPTCHA en el endpoint público de contacto con **detección inteligente de configuración** (desactivado automáticamente si no hay claves reales para facilitar el desarrollo) |
| **Cifrado** | SSL / TLS | Certificados gratuitos de **Let's Encrypt** gestionados y renovados automáticamente mediante **Certbot** en el entorno de producción |
| **OAuth externo** | Google API Client | Verificación del `id_token` de Google directamente contra los servidores de Google en el backend |
| **Ocultación de datos** | Hidden attributes | El campo `password` se excluye automáticamente de toda serialización JSON del modelo `User` |
| **Interceptor HTTP** | Axios interceptor | Inyección automática del `Bearer Token` en cada petición saliente del frontend |

#### Expiración del Token

Se ha configurado deliberadamente la caducidad del token a **720 minutos (12 horas)** en `config/sanctum.php`. Esta decisión técnica protege el sistema ante posibles extravíos de dispositivos del personal, pero mantiene la usabilidad al no requerir re-autenticación durante un turno laboral completo.

#### Matriz de Permisos por Rol

| Recurso | Cliente | Empleado | Administrador |
|---|:---:|:---:|:---:|
| Ver Dashboard | ✅ (filtrado) | ✅ (filtrado) | ✅ (global) |
| Gestionar Usuarios | ❌ | ❌ | ✅ |
| Ver/Crear Vehículos | ✅ (propios) | ❌ | ✅ (todos) |
| Crear Solicitudes | ✅ | ❌ | ✅ |
| Ver Solicitudes | ✅ (propias) | ✅ (asignadas) | ✅ (todas) |
| Avanzar Estado Solicitud | ❌ | ✅ (asignadas) | ✅ |
| Cancelar Solicitud | ✅ (propias, no expiradas) | ❌ | ✅ |
| Gestionar Pagos | ❌ | ✅ | ✅ |
| Ver Historial | ✅ (propio) | ✅ (asignado) | ✅ (global) |
| Gestionar Mensajes | ❌ | ❌ | ✅ |

### C.4 Infraestructura y Despliegue en AWS

Para garantizar que **CAR-HERO** funcione de manera estable, segura y escalable en producción, se ha optado por una arquitectura basada en contenedores **Docker** desplegada sobre una instancia en la nube de **Amazon Web Services (AWS)**.
A continuación se detalla el diseño de la infraestructura, los contenedores utilizados y los pasos para realizar el despliegue.
#### 1. Diseño de la Infraestructura en AWS
El despliegue se realiza sobre una instancia **AWS EC2 (Elastic Compute Cloud)** (habitualmente una instancia de la capa gratuita como `t2.micro` o `t3.micro` con Ubuntu Server).
*   **Grupo de Seguridad (Security Group):** Se han configurado reglas de entrada específicas para permitir únicamente el tráfico necesario:
    *   **Puerto 80 (HTTP):** Para redirigir automáticamente las peticiones web no seguras a HTTPS.
    *   **Puerto 443 (HTTPS):** Canal seguro y encriptado principal para el acceso de los usuarios y las peticiones de la API.
    *   **Puerto 22 (SSH):** Para la administración y mantenimiento del servidor de forma remota.
---
#### 2. Arquitectura de Contenedores (Docker Compose de Producción)
Para aislar y coordinar los servicios en producción, se utiliza el archivo [docker-compose.prod.yml](file:///c:/Users/david/Documents/TFG-CAR-HERO/docker-compose.prod.yml) que levanta los siguientes contenedores interconectados bajo una red interna puente (`carhero_network`):
1.  **`frontend` (carhero_frontend):**
    *   **Tecnología:** React + Vite, empaquetado en un servidor web **Nginx**.
    *   **Función:** Sirve los archivos estáticos optimizados de la interfaz de usuario en los puertos estándar `80` y `443`.
    *   **Seguridad:** Monta los volúmenes del certificado SSL de Let's Encrypt para asegurar la conexión HTTPS.
2.  **`backend` (carhero_backend):**
    *   **Tecnología:** Laravel (PHP-FPM) + Nginx interno.
    *   **Función:** Ejecuta la lógica de negocio y expone los endpoints REST. Se comunica internamente con la base de datos y la cola de tareas (Queue Worker).
3.  **`db` (carhero_mysql):**
    *   **Tecnología:** MySQL 8.0.
    *   **Función:** Almacenamiento persistente de datos. No expone puertos al exterior por seguridad; solo es accesible desde el contenedor `backend` en la red interna.
4.  **`certbot` (carhero_certbot):**
    *   **Tecnología:** Certbot (Let's Encrypt).
    *   **Función:** Tarea en segundo plano encargada de solicitar y renovar de forma automática los certificados SSL cada 12 horas.
---
#### 3. Proceso de Despliegue en el Servidor EC2
Una vez configurada la instancia de AWS EC2 y habiéndose conectado por SSH, el flujo de despliegue consiste en los siguientes pasos:
#### Paso 1: Clonar el proyecto e instalar dependencias de Docker
Instalar Docker y Docker Compose en la máquina virtual y clonar el repositorio:
```bash
git clone <URL-del-repositorio> TFG-CAR-HERO
cd TFG-CAR-HERO
#### 4. Configurar las variables de entorno de producción
Configurar adecuadamente variables críticas como APP_KEY, APP_URL, MYSQL_ROOT_PASSWORD, credenciales de Resend para correos, e integraciones externas (Google Client ID, Turnstile Site Key).
#### 5. Construir e iniciar los contenedores
Construir las imágenes optimizadas para producción e iniciar los servicios
#### 6. Generación inicial del certificado SSL
Ejecutar Certbot para obtener el certificado SSL seguro para el dominio configurado. Nginx recargará la configuración una vez generado para empezar a servir bajo https://.















