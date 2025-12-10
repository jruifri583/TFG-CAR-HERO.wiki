### Funcionalidades principales
- Registro / Login con validación.
- Roles: Admin, Cliente, Empleado, Usuario.
- Creación de solicitudes de recogida por Cliente (dirección GPS/geo).
- Listado y filtros de solicitudes (por estado, fecha, cliente, empleado).
- Asignación de empleados por Admin (sugerencia por proximidad).
- Seguimiento del estado: Pendiente -> Asignado -> En recogida -> En ITV -> Retornando -> Finalizado.
- Gestión CRUD para: usuarios, clientes, empleados, solicitudes, vehículos, historial ITV.
- Notificaciones (email / push) sobre estado.
- Paginación y filtros en listados.

### Mapeo de roles y vistas
- **Admin**
  - Vistas: Dashboard, Gestión usuarios, Gestión empleados, Solicitudes (todo), Asignar empleados, Reportes.
  - Acciones: CRUD en casi todas las entidades, asignación, gestión de roles.
- **Cliente**
  - Vistas: Crear solicitud de recogida, Mis solicitudes, Historial de vehículos, Perfil.
  - Acciones: Crear/editar solicitud antes de asignación, ver estado, valorar servicio.
- **Empleado**
  - Vistas: Mis asignaciones, Detalle de tarea (dirección, cliente, vehículo), Marcar estado (recogido, en ITV, devuelto).
  - Acciones: Actualizar estado, ver ruta/ubicación.
- **Usuario** (rol genérico o visitante autenticado)
  - Vistas: Información pública, perfil limitado.

### Vistas estáticas
- Home, Contacto, Términos y condiciones, Política de privacidad, Sobre Car-Hero.

### Vistas dinámicas (ejemplos)
- Listado solicitudes (filtrable/paginado), historial vehículos por cliente, reportes.

### CRUD
- Usuarios, Clientes, Empleados, Vehículos, Solicitudes, ITVRecords.
