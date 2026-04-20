#### Validaciones implementadas

| Campo | Capa | Regla aplicada |
|---|---|---|
| **Email** | Backend (Laravel) + Frontend (Zod) | Formato RFC válido · Unicidad en tabla `users` (`unique:users,email`) |
| **Contraseña** | Backend (`UpdatePerfilRequest`) + Frontend (Zod) | Mínimo **8 caracteres**, al menos una mayúscula, una minúscula, un número y un símbolo |
| **Matrícula del vehículo** | Backend (`StoreVehiculoRequest`) | Unicidad en tabla `vehiculos` · Longitud máxima controlada |
| **VIN del vehículo** | Backend (`StoreVehiculoRequest`) | Unicidad en tabla `vehiculos` |
| **Coordenadas GPS** | Backend (`StoreSolicitudRequest`) | `latitud` y `longitud` como `numeric` con rangos válidos (`-90/90` y `-180/180`) |
| **Transiciones de estado** | Backend (`SolicitudService`) | Solo se permiten avances al estado siguiente en orden definido por `EstadoSlug::orden()`; se bloquean saltos y retrocesos |
| **Formularios generales** | Backend (Form Requests) | Todos los endpoints de escritura pasan por clases `StoreXRequest` / `UpdateXRequest` con reglas estrictas y mensajes de error localizados |

#### Mecanismos de seguridad activos

| Mecanismo | Implementación real en el proyecto |
|---|---|
| **Autenticación por token** | **Laravel Sanctum** — Personal Access Tokens con expiración a **720 minutos (12h)** configurada en `config/sanctum.php`. No se usa JWT. |
| **HTTPS obligatorio en producción** | Certificados **Let's Encrypt** gestionados y renovados automáticamente por **Certbot** en el entorno AWS EC2 |
| **Protección anti-spam** | **Cloudflare Turnstile** con verificación server-side del token en el endpoint público `/api/contacto`. Desactivado automáticamente si no hay claves reales (entorno de desarrollo) |
| **Sanitización de inputs** | **Eloquent ORM** usa *prepared statements* internamente, eliminando el riesgo de SQL Injection en todas las consultas |
| **Cifrado de contraseñas** | `Hash::make()` de Laravel (bcrypt por defecto) en el registro y actualización de contraseña. El campo `password` está en `$hidden` del modelo `User` y nunca se serializa en JSON |
| **Autorización por recurso** | **Laravel Policies** (`SolicitudPolicy`, `VehiculoPolicy`, `PagoPolicy`, `UserPolicy`, `HistorialPolicy`) con método `before()` que concede acceso total al administrador |
| **Autorización de rutas** | `RolAdminMiddleware` verifica el slug del rol antes de pasar la petición al controlador |
| **Protección CORS** | `config/cors.php` limita los orígenes a `FRONTEND_URL`; `supports_credentials: true` para tokens en cabecera |
| **Ocultación de campos sensibles** | `$hidden = ['password', 'remember_token']` en el modelo `User` |