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

### Vistas estáticas
- /, /contacto, /legal, /privacidad

### Vistas dinámicas
- /solicitudes -> listado con filtros (estado, fecha, cliente, empleado), paginado.
- /solicitudes/{id} -> detalle + timeline de estados
- /empleados -> listado (solo Admin)
- /clientes/{id}/vehiculos -> historial del cliente

### Usuario particular / taller

    Pantalla Inicio (estática/dinámica: resumen solicitudes recientes)

    Registro / Login (estática)

    Perfil (dinámica, CRUD parcialmente: editar perfil)

    Crear solicitud de recogida (dinámica — form para datos vehículo, fotos, dirección, fecha/hora preferida)

    Historial de solicitudes (dinámica — lista con estados)

    Detalle de solicitud (dinámica — seguimiento, chat/observaciones, recibos)

    Localización y seguimiento (dinámica — ver estado y posición del empleado en ruta)

    Notificaciones (dinámica — push)


### Empleado / Conductor

    Login (dinámica)

    Lista de asignaciones (dinámica)

    Detalle de asignación (dinámica — información del vehículo, dirección, instrucciones)

    Mapa / Navegación a la ubicación (dinámica — integra Google Maps / Mapbox)

    Estado de la tarea (acciones CRUD en la asignación: aceptar/rechazar/iniciar/terminar/registrar incidentes)

    Registro de fotos y firmas al recoger/entregar (uploads -> almacenamiento)

### Administrador (panel web)

    Dashboard (dinámica — KPIs: solicitudes pendientes, empleados activos, tiempos medios)

    Gestión usuarios/roles (CRUD)

    Gestión empleados (CRUD)

    Gestión talleres (CRUD)

    Lista de solicitudes (dinámica) con filtros (estado, fecha, taller, vehículo, asignado)

    Vista de detalle de solicitud (dinámica) con historial de cambios

    Asignación manual/automática a empleados (dinámica)

    Logs / Auditoría (dinámica)

    Configuración de tarifas y franjas horarias (CRUD)
