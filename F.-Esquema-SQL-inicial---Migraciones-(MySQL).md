
```sql
-- TABLA: roles
-- Diferencia: añadido 'slug' usado en Policies y Middleware (antes solo 'nombre')
CREATE TABLE roles (
    id      INT AUTO_INCREMENT PRIMARY KEY,
    slug    VARCHAR(50) UNIQUE NOT NULL,   -- 'administrador', 'empleado', 'cliente'
    nombre  VARCHAR(50) NOT NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP
);

-- TABLA: users (antes 'usuarios')
-- Diferencias: añadidos 'ciudad' y 'codigo_postal' para geolocalización del cliente
CREATE TABLE users (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    email         VARCHAR(150) UNIQUE NOT NULL,
    password      VARCHAR(255) NOT NULL,
    nombre        VARCHAR(150) NULL,
    apellidos     VARCHAR(250) NULL,
    nif           VARCHAR(20)  NULL,
    telefono      VARCHAR(50)  NULL,
    direccion     VARCHAR(255) NULL,
    ciudad        VARCHAR(100) NULL,
    codigo_postal VARCHAR(10)  NULL,
    imagen        VARCHAR(255) NULL,
    rol_id        INT NOT NULL DEFAULT 3,
    activo        BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP, updated_at TIMESTAMP,
    FOREIGN KEY (rol_id) REFERENCES roles(id)
);

-- TABLA: vehiculos
-- Diferencias: 'user_id' (antes 'usuario_id'), 'año INT' (antes 'antiguedad YEAR')
CREATE TABLE vehiculos (
    id               INT AUTO_INCREMENT PRIMARY KEY,
    user_id          INT NOT NULL,
    matricula        VARCHAR(20) UNIQUE NOT NULL,
    vin              VARCHAR(20) UNIQUE NOT NULL,
    marca            VARCHAR(100) NULL,
    modelo           VARCHAR(100) NULL,
    año              INT NULL,
    kilometros       INT NULL,
    fecha_ultima_itv DATE NULL,
    imagen           VARCHAR(255) NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- TABLA: estados
-- Diferencias: 'slug' en lugar de 'codigo'; el orden lo gestiona EstadoSlug::orden() en PHP
-- Valores: pendiente · asignado · en_recogida · en_itv · retornando · finalizado · cancelado
CREATE TABLE estados (
    id     INT AUTO_INCREMENT PRIMARY KEY,
    slug   VARCHAR(50) UNIQUE NOT NULL,
    nombre VARCHAR(50) NOT NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP
);

-- TABLA: resoluciones
-- Diferencias: 'slug' en lugar de 'codigo'. Valores: pendiente · favorable · desfavorable
CREATE TABLE resoluciones (
    id     INT AUTO_INCREMENT PRIMARY KEY,
    slug   VARCHAR(50) UNIQUE NOT NULL,
    nombre VARCHAR(50) NOT NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP
);

-- TABLA: solicitudes
-- Diferencias: 'user_cliente_id'/'user_empleado_id' (antes 'cliente_id'/'empleado_id'),
--              'direccion' (antes 'direccion_recogida'), 'importe_cobro' (antes 'precio'),
--              'fecha_programada DATE' (antes DATETIME)
CREATE TABLE solicitudes (
    id                INT AUTO_INCREMENT PRIMARY KEY,
    user_cliente_id   INT NULL,
    user_empleado_id  INT NULL,
    vehiculo_id       INT NOT NULL,
    estado_id         INT NOT NULL,
    resolucion_id     INT NOT NULL,
    direccion         VARCHAR(255) NOT NULL,
    latitud           DECIMAL(10,7) NULL,
    longitud          DECIMAL(10,7) NULL,
    fecha_programada  DATE NULL,
    hora_recogida     DATETIME NULL,
    hora_itv          DATETIME NULL,
    hora_entrega      DATETIME NULL,
    importe_cobro     DECIMAL(10,2) NULL,
    notas             TEXT NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP,
    FOREIGN KEY (user_cliente_id)  REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (user_empleado_id) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (vehiculo_id)      REFERENCES vehiculos(id) ON DELETE CASCADE,
    FOREIGN KEY (estado_id)        REFERENCES estados(id),
    FOREIGN KEY (resolucion_id)    REFERENCES resoluciones(id)
);

-- TABLA: metodos_pago
-- Diferencias: añadido 'slug'. Valores: efectivo · tarjeta · transferencia
CREATE TABLE metodos_pago (
    id     INT AUTO_INCREMENT PRIMARY KEY,
    slug   VARCHAR(50) UNIQUE NOT NULL,
    nombre VARCHAR(50) NOT NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP
);

-- TABLA: estados_pago
-- Diferencias: añadido 'slug'. Valores: pendiente · pagado
CREATE TABLE estados_pago (
    id     INT AUTO_INCREMENT PRIMARY KEY,
    slug   VARCHAR(50) UNIQUE NOT NULL,
    nombre VARCHAR(50) NOT NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP
);

-- TABLA: pagos (relación 1:1 con solicitudes)
CREATE TABLE pagos (
    id              INT AUTO_INCREMENT PRIMARY KEY,
    solicitud_id    INT UNIQUE NOT NULL,
    importe         DECIMAL(10,2) NOT NULL,
    metodo_pago_id  INT NULL,
    estado_pago_id  INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP, updated_at TIMESTAMP,
    FOREIGN KEY (solicitud_id)   REFERENCES solicitudes(id) ON DELETE CASCADE,
    FOREIGN KEY (metodo_pago_id) REFERENCES metodos_pago(id),
    FOREIGN KEY (estado_pago_id) REFERENCES estados_pago(id)
);

-- TABLA: historiales (relación 1:1 con solicitudes — se genera automáticamente al finalizar)
CREATE TABLE historiales (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    solicitud_id  INT UNIQUE NOT NULL,
    resolucion_id INT NOT NULL,
    fecha_itv     DATE NULL,
    notas         TEXT NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP,
    FOREIGN KEY (solicitud_id)  REFERENCES solicitudes(id) ON DELETE CASCADE,
    FOREIGN KEY (resolucion_id) REFERENCES resoluciones(id)
);

-- TABLA: mensajes_contacto (nueva — no existía en el anteproyecto)
CREATE TABLE mensajes_contacto (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    nombre        VARCHAR(150) NOT NULL,
    email         VARCHAR(150) NOT NULL,
    mensaje       TEXT NOT NULL,
    respuesta     TEXT NULL,
    leido_at      DATETIME NULL,
    respondido_at DATETIME NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP
);

-- TABLA: personal_access_tokens (gestionada automáticamente por Laravel Sanctum)
CREATE TABLE personal_access_tokens (
    id             BIGINT AUTO_INCREMENT PRIMARY KEY,
    tokenable_type VARCHAR(255) NOT NULL,
    tokenable_id   BIGINT NOT NULL,
    name           VARCHAR(255) NOT NULL,
    token          VARCHAR(64) UNIQUE NOT NULL,
    abilities      TEXT NULL,
    last_used_at   TIMESTAMP NULL,
    expires_at     TIMESTAMP NULL,
    created_at TIMESTAMP, updated_at TIMESTAMP
);
```
