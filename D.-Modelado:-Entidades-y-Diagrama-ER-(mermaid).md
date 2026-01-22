### Explicación textual

roles: define los tipos de usuario (admin, cliente, empleado, usuario).

usuarios: tabla principal con todos los usuarios; referencia a roles.

vehiculos: vehículos registrados por usuarios (clientes y administradores).

peticiones: solicitudes de recogida, con referencia al cliente y al empleado asignado.

registros_itv: registro de ITV vinculado a cada solicitud.

pagos: tabla que gestiona los pagos vinculada a las solicitudes.

### Diagrama ER


   <img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/ce9f256c-4d17-409a-9881-9affbf2aebd9" />

erDiagram
    %% --- Tablas Maestras y de Estado ---
    roles {
        INT id PK
        VARCHAR(50) nombre "UNIQUE"
    }
    estados {
        INT id PK
        VARCHAR(30) codigo "UNIQUE"
        VARCHAR(50) nombre
        INT orden
    }
    resoluciones {
        INT id PK
        VARCHAR(30) codigo "UNIQUE"
        VARCHAR(50) nombre
    }
    metodos_pago {
        INT id PK
        VARCHAR(50) nombre "UNIQUE"
    }
    estados_pago {
        INT id PK
        VARCHAR(50) nombre "UNIQUE"
    }

    %% --- Tablas Principales ---
    usuarios {
        INT id PK
        VARCHAR(150) email "UNIQUE"
        VARCHAR(255) password
        VARCHAR(150) nombre
        VARCHAR(250) apellidos
        VARCHAR(20) nif
        VARCHAR(50) telefono
        VARCHAR(255) direccion
        VARCHAR(255) imagen
        INT rol_id FK "Default: 3"
        BOOLEAN activo "Default: TRUE"
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }
    vehiculos {
        INT id PK
        INT usuario_id FK
        VARCHAR(20) matricula "UNIQUE"
        VARCHAR(20) vin "UNIQUE"
        VARCHAR(255) imagen
        VARCHAR(100) marca
        VARCHAR(100) modelo
        YEAR antiguedad
        INT kilometros
        DATE fecha_ultima_itv
    }

    %% --- Tablas Transaccionales ---
    solicitudes {
        INT id PK
        INT cliente_id FK "Nullable"
        INT vehiculo_id FK
        INT empleado_id FK "Nullable"
        VARCHAR(255) direccion_recogida
        DECIMAL(10,7) latitud "Nullable"
        DECIMAL(10,7) longitud "Nullable"
        INT estado_id FK
        INT resolucion_id FK
        DATETIME fecha_programada
        DATETIME hora_recogida
        DATETIME hora_itv
        DATETIME hora_entrega
        DECIMAL(10,2) precio "Nullable"
        TEXT notas "Nullable"
    }
    registros_itv {
        INT id PK
        INT solicitud_id FK
        DATE fecha_itv
        INT resolucion_id FK
        TEXT observaciones "Nullable"
    }
    pagos {
        INT id PK
        INT solicitud_id FK
        DECIMAL(10,2) importe
        INT metodo_pago_id FK "Nullable"
        INT estado_pago_id FK "Default: 1"
    }

    %% --- Relaciones ---
    roles ||--o{ usuarios : "define permisos de"
    usuarios ||--o{ vehiculos : "es propietario de"
    
    usuarios ||--o{ solicitudes : "cliente solicita"
    usuarios ||--o| solicitudes : "empleado gestiona"
    vehiculos ||--o{ solicitudes : "es objeto de"
    
    estados ||--o{ solicitudes : "estado actual de"
    resoluciones ||--o{ solicitudes : "resultado global de"
    
    solicitudes ||--|{ registros_itv : "genera detalle técnico"
    resoluciones ||--o{ registros_itv : "resultado técnico en"
    
    solicitudes ||--o{ pagos : "genera cobro"
    metodos_pago ||--o{ pagos : "utilizado en"
    estados_pago ||--o{ pagos : "situación del"