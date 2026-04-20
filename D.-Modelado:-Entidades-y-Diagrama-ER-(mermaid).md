### Explicación textual

roles: define los tipos de usuario (administrador, cliente, empleado). Vinculado a la tabla usuarios

usuarios: tabla principal con todos los usuarios; referencia a roles.
vinculado
vehículos: vehículos registrados por usuarios (clientes y administradores). Vinculados a la tabla usuarios

solicitudes: solicitudes de recogida, con referencia al cliente y al empleado asignado, al estado de la solicitud, la resolución de la ITV , la forma de pago y el estado de este.

estado: tabla que contiene los estados de la solicitud (pendiente,en_recogida,en_itv,retornando)

historial: historico de solicitudes vinculado a cada solicitud.

pagos: tabla que gestiona los pagos vinculada a las solicitudes.

estados_pago: gestiona si el pago esta pagado o no. vinculado a la tabla pagos

metodos_pago: tabla que gestiona la forma de pago del servicio(efectivo,tarjeta,transferencia). Vinculado a la tabla pagos

resoluciones: tabla que contiene los veredictos obtenidos en las inspecciones de la ITV (favorable,desfavorable). Vinculado a la tabla solicitudes y historial

### Diagrama ER
![Diagrama ER](https://raw.githubusercontent.com/jruifri583/TFG-CAR-HERO/main/er_diagram_carhero.png)


erDiagram
    ROLES {
        int id PK
        string slug UK
        string nombre
    }
    USERS {
        int id PK
        string email UK
        string password
        string nombre
        string apellidos
        string nif
        string telefono
        string direccion
        string ciudad
        string codigo_postal
        string imagen
        int rol_id FK
        boolean activo
    }
    VEHICULOS {
        int id PK
        int user_id FK
        string matricula UK
        string vin UK
        string marca
        string modelo
        int año
        int kilometros
        date fecha_ultima_itv
        string imagen
    }
    ESTADOS {
        int id PK
        string slug UK
        string nombre
    }
    RESOLUCIONES {
        int id PK
        string slug UK
        string nombre
    }
    SOLICITUDES {
        int id PK
        int user_cliente_id FK
        int user_empleado_id FK
        int vehiculo_id FK
        int estado_id FK
        int resolucion_id FK
        string direccion
        decimal latitud
        decimal longitud
        date fecha_programada
        decimal importe_cobro
        text notas
    }
    METODOS_PAGO {
        int id PK
        string slug UK
        string nombre
    }
    ESTADOS_PAGO {
        int id PK
        string slug UK
        string nombre
    }
    PAGOS {
        int id PK
        int solicitud_id FK UK
        decimal importe
        int metodo_pago_id FK
        int estado_pago_id FK
    }
    HISTORIALES {
        int id PK
        int solicitud_id FK UK
        date fecha_itv
        int resolucion_id FK
        text notas
    }
    MENSAJES_CONTACTO {
        int id PK
        string nombre
        string email
        string mensaje
        text respuesta
    }

    %% --- Relaciones ---
    ROLES ||--o{ USERS : "define permisos de"
    USERS ||--o{ VEHICULOS : "es propietario de"
    
    USERS ||--o{ SOLICITUDES : "cliente solicita"
    USERS ||--o{ SOLICITUDES : "empleado gestiona"
    VEHICULOS ||--o{ SOLICITUDES : "es objeto de"
    
    ESTADOS ||--o{ SOLICITUDES : "estado actual de"
    RESOLUCIONES ||--o{ SOLICITUDES : "resultado global de"
    
    SOLICITUDES ||--|| HISTORIALES : "genera detalle técnico (1:1)"
    RESOLUCIONES ||--o{ HISTORIALES : "resultado técnico en"
    
    SOLICITUDES ||--|| PAGOS : "genera cobro (1:1)"
    METODOS_PAGO ||--o{ PAGOS : "utilizado en"
    ESTADOS_PAGO ||--o{ PAGOS : "situación del"



    