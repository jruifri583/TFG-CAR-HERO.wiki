### Explicación textual

roles: define los tipos de usuario (admin, cliente, empleado, usuario).

usuarios: tabla principal con todos los usuarios; referencia a roles.

vehiculos: vehículos registrados por usuarios (clientes).

peticiones: solicitudes de recogida, con referencia al cliente y al empleado asignado.

registros_itv: registro de ITV vinculado a cada solicitud.

pagos: tabla que gestiona los pagos vinculada a las solicitudes.



┌──────────────┐
│    roles     │
├──────────────┤
│ id (PK)      │
│ nombre       │
└──────┬───────┘
       │ 1
       │
       │ N
┌──────▼────────────┐
│     usuarios      │
├───────────────────┤
│ id (PK)           │
│ email             │
│ password          │
│ nombre            │
│ apellidos         │
│ nif               │
│ telefono          │
│ direccion         │
│ imagen            │
│ activo            │
│ rol_id (FK)       │
└──────┬────────────┘
       │ 1
       │
       │ N
┌──────▼────────────┐
│    vehiculos      │
├───────────────────┤
│ id (PK)           │
│ matricula         │
│ vin               │
│ imagen            │
│ marca             │
│ modelo            │
│ antiguedad        │
│ kilometros        │
│ fecha_ultima_itv  │
│ usuario_id (FK)   │
└──────┬────────────┘
       │ 1
       │
       │ N
┌──────▼────────────┐
│   solicitudes     │
├───────────────────┤
│ id (PK)           │
│ direccion_recogida│
│ latitud           │
│ longitud          │
│ estado_servicio   │
│ resolucion_itv    │
│ fecha_programada  │
│ hora_recogida     │
│ hora_itv          │
│ hora_entrega      │
│ precio            │
│ notas             │
│ cliente_id (FK)   │
│ empleado_id (FK)  │
│ vehiculo_id (FK)  │
└──────┬────────────┘
       │ 1
       │
       │ 1
┌──────▼────────────┐
│  registros_itv    │
├───────────────────┤
│ id (PK)           │
│ fecha_itv         │
│ resultado         │
│ observaciones     │
│ solicitud_id (FK) │
└───────────────────┘

┌───────────────────┐
│      pagos        │
├───────────────────┤
│ id (PK)           │
│ importe           │
│ metodo_pago       │
│ estado            │
│ solicitud_id (FK) │
└───────────────────┘






