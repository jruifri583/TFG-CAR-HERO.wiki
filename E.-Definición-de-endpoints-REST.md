### E.1 Rutas Públicas

| Método | Endpoint | Controlador | Descripción |
|---|---|---|---|
| `POST` | `/api/register` | `AuthController@register` | Registro de nuevo usuario (rol Cliente por defecto) |
| `POST` | `/api/login` | `AuthController@login` | Autenticación con email/contraseña → devuelve token |
| `POST` | `/api/auth/google` | `GoogleController@loginWithGoogle` | Autenticación con Google OAuth 2.0 |
| `POST` | `/api/contacto` | `ContactController@store` | Envío de mensaje de contacto (con validación Turnstile) |

### E.2 Rutas Protegidas (`auth:sanctum`)

#### Perfil y Sesión

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/me` | Obtener datos del usuario autenticado |
| `PUT` | `/api/me` | Actualizar perfil del usuario autenticado |
| `POST` | `/api/me/imagen` | Subir/actualizar imagen de perfil |
| `POST` | `/api/logout` | Cerrar sesión (eliminar todos los tokens) |

#### Usuarios (Solo Administrador — middleware `rol:administrador`)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/users` | Listar usuarios con filtros |
| `POST` | `/api/users` | Crear usuario |
| `GET` | `/api/users/{id}` | Ver detalle de usuario |
| `PUT` | `/api/users/{id}` | Actualizar usuario |
| `DELETE` | `/api/users/{id}` | Eliminar usuario |
| `POST` | `/api/users/{id}/imagen` | Subir imagen de usuario |

#### Mensajes de Contacto (Solo Administrador)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/mensajes` | Listar mensajes de contacto |
| `DELETE` | `/api/mensajes/{id}` | Eliminar mensaje |
| `PATCH` | `/api/mensajes/{id}/leido` | Marcar como leído |
| `POST` | `/api/mensajes/{id}/responder` | Responder al remitente por email |

#### Vehículos (Protegido por `VehiculoPolicy`)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/vehiculos` | Listar vehículos (filtrado por visibilidad del rol) |
| `POST` | `/api/vehiculos` | Crear vehículo |
| `GET` | `/api/vehiculos/{id}` | Ver detalle |
| `PUT` | `/api/vehiculos/{id}` | Actualizar vehículo |
| `DELETE` | `/api/vehiculos/{id}` | Eliminar vehículo |
| `POST` | `/api/vehiculos/{id}/imagen` | Subir imagen |

#### Solicitudes (Protegido por `SolicitudPolicy`)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/solicitudes` | Listar solicitudes (filtrado por visibilidad, búsqueda, ordenación y paginación) |
| `GET` | `/api/solicitudes/meta` | Obtener datos de formulario (estados, resoluciones, empleados) |
| `POST` | `/api/solicitudes` | Crear solicitud |
| `GET` | `/api/solicitudes/{id}` | Ver detalle completo con relaciones |
| `PUT` | `/api/solicitudes/{id}` | Actualizar solicitud (avanzar estado, asignar empleado, etc.) |
| `POST` | `/api/solicitudes/{id}/cancelar` | Cancelar solicitud (cliente o admin) |

#### Pagos (Protegido por `PagoPolicy`)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/pagos` | Listar pagos |
| `POST` | `/api/pagos` | Registrar pago vinculado a solicitud |
| `GET` | `/api/pagos/{id}` | Ver detalle |
| `PUT` | `/api/pagos/{id}` | Actualizar estado de pago |

#### Historial y Dashboard

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/historiales` | Listar registros de historial |
| `GET` | `/api/contadores` | Contadores del dashboard |
| `GET` | `/api/dashboard/solicitudes-por-estado` | Gráfico circular: solicitudes agrupadas por estado |
| `GET` | `/api/dashboard/solicitudes-por-mes` | Gráfico de barras: solicitudes por mes del año actual |
| `GET` | `/api/dashboard/solicitudes-recientes` | Últimas 3 solicitudes pendientes sin asignar |
| `GET` | `/api/dashboard/solicitudes-actualizadas` | Últimas 3 solicitudes actualizadas recientemente |
