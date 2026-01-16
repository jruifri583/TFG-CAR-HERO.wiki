### Explicación textual

roles: define los tipos de usuario (admin, cliente, empleado, usuario).

usuarios: tabla principal con todos los usuarios; referencia a roles.

vehiculos: vehículos registrados por usuarios (clientes).

peticiones: solicitudes de recogida, con referencia al cliente y al empleado asignado.

registros_itv: registro de ITV vinculado a cada solicitud.

pagos: tabla que gestiona los pagos vinculada a las solicitudes.


erDiagram
    ROLES ||--o{ USUARIOS : " "
    USUARIOS ||--o{ VEHICULOS : "posee"
    VEHICULOS ||--o{ SOLICITUDES : "vincula"
    USUARIOS ||--o{ SOLICITUDES : "cliente/staff"
    SOLICITUDES ||--|| REGISTROS_ITV : "resultado"
    SOLICITUDES ||--|| PAGOS : "factura"

    ROLES {
        int id PK
        string nombre
    }
    USUARIOS {
        int id PK
        string email
        int rol_id FK
    }
    VEHICULOS {
        int id PK
        string matricula
        int usuario_id FK
    }
    SOLICITUDES {
        int id PK
        int cliente_id FK
        int empleado_id FK
        int vehiculo_id FK
    }
    REGISTROS_ITV {
        int id PK
        int solicitud_id FK
    }
    PAGOS {
        int id PK
        int solicitud_id FK
    }

    ROLES {
        int id PK
        string nombre
    }

    USUARIOS {
        int id PK
        string email
        string password
        string nombre
        string apellidos
        string nif
        string telefono
        string direccion
        string imagen
        boolean activo
        int rol_id FK
    }

    VEHICULOS {
        int id PK
        string matricula
        string vin
        string imagen
        string marca
        string modelo
        int antiguedad
        int kilometros
        date fecha_ultima_itv
        int usuario_id FK
    }

    SOLICITUDES {
        int id PK
        string direccion_recogida
        float latitud
        float longitud
        string estado_servicio
        string resolucion_itv
        datetime fecha_programada
        datetime hora_recogida
        datetime hora_itv
        datetime hora_entrega
        decimal precio
        text notas
        int cliente_id FK
        int empleado_id FK
        int vehiculo_id FK
    }

    REGISTROS_ITV {
        int id PK
        date fecha_itv
        string resultado
        text observaciones
        int solicitud_id FK
    }

    PAGOS {
        int id PK
        decimal importe
        string metodo_pago
        string estado
        int solicitud_id FK
    }


