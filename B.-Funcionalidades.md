## 4. Funcionalidades

La plataforma cubre todos los requisitos del ciclo de vida del servicio basándose en un sistema de **Roles (Cliente, Empleado, Administrador)**.

### 4.1 Vistas Estáticas (Públicas)

| Pantalla | Fichero | Descripción |
|---|---|---|
| Landing / Contacto | `Contacto.tsx` | Formulario público de contacto con protección anti-spam **Cloudflare Turnstile**. Envía el mensaje por email vía **Resend** y lo persiste en base de datos. |
| Login | `Login.tsx` | Inicio de sesión con email/contraseña o **Google OAuth 2.0** |
| Registro | `Register.tsx` | Auto-registro de nuevos clientes con validación de campos |

### 4.2 Vistas Dinámicas (Protegidas)

| Pantalla | Fichero | Roles | Descripción |
|---|---|---|---|
| Dashboard | `Dashboard.tsx` | Todos | Panel de control con contadores interactivos, gráficos de solicitudes por estado y por mes (**Recharts**), alertas de ITV próximas y solicitudes recientes |
| Perfil | `Perfil.tsx` | Todos | Configuración de datos personales (nombre, apellidos, NIF, teléfono, dirección, ciudad, código postal), cambio de contraseña y subida de imagen de perfil. Permite al cliente crear vehículos y solicitudes desde su propio perfil |
| Detalle Solicitud | `SolicitudDetail.tsx` | Todos | Vista completa de una solicitud con: mapa de ubicación geolocalizada, tracker circular de progreso de estados, formularios de edición condicional por rol, acciones para avanzar el flujo, cancelar servicio, asignar empleado y registrar pagos |
| Detalle Vehículo | `VehiculoDetail.tsx` | Admin, Cliente | Ficha técnica del vehículo con historial de ITVs asociadas |

### 4.3 Vistas CRUD de Mantenimiento (Tablas Dinámicas)

| Módulo | Fichero | Roles con acceso | Funcionalidades |
|---|---|---|---|
| Usuarios | `Users.tsx` + `NuevoUser.tsx` | Admin | Altas, bajas, modificaciones, asignación de roles, activación/desactivación y gestión de imagen |
| Vehículos | `Vehiculos.tsx` + `NuevoVehiculo.tsx` | Admin, Cliente | Gestión del garaje: matrícula, VIN, marca, modelo, año, kilómetros, fecha última ITV e imagen |
| Solicitudes | `Solicitudes.tsx` + `NuevaSolicitud.tsx` | Todos | Central de reservas con búsqueda, ordenación, paginación y filtros por estado |
| Pagos | `Pagos.tsx` + `NuevoPago.tsx` | Admin | Historial transaccional: importe, método de pago (efectivo, tarjeta, transferencia) y estado de pago |
| Historial | `Historial.tsx` | Todos | Bitácora de auditoría: fecha ITV, resolución (favorable/desfavorable) y notas |
| Mensajes | `Mensajes.tsx` | Admin | Buzón de contacto con lectura, marcado como leído y respuesta directa al email del remitente |