<html><head></head><body>
Campo | Tipo | Restricciones
-- | -- | --
id | INT | PK, AUTO_INCREMENT
nombre | VARCHAR(50) | UNIQUE, NOT NULL

</body></html>

CREATE TABLE roles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) UNIQUE NOT NULL
);

### TABLA: roles
CREATE TABLE roles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) UNIQUE NOT NULL
);

### TABLA: usuarios
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    nombre VARCHAR(150) NULL,
    apellidos VARCHAR(250) NULL,
    nif VARCHAR(20) NULL,
    telefono VARCHAR(50) NULL,
    direccion VARCHAR(255) NULL,
    imagen VARCHAR(255) NULL,
    rol_id INT NOT NULL DEFAULT 3,
    activo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (rol_id) REFERENCES roles(id)
);

### TABLA: vehiculos
CREATE TABLE vehiculos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    matricula VARCHAR(20) UNIQUE NOT NULL,
    vin VARCHAR(20) UNIQUE NOT NULL,
    imagen VARCHAR(255) NULL,
    marca VARCHAR(100) NULL,
    modelo VARCHAR(100) NULL,
    antiguedad YEAR NULL,
    kilometros INT NULL,
    fecha_ultima_itv DATE NULL,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE
);

### TABLA: solicitudes
CREATE TABLE solicitudes (
    id INT AUTO_INCREMENT PRIMARY KEY,

    cliente_id INT NULL,
    vehiculo_id INT NOT NULL,
    empleado_id INT NULL,

    direccion_recogida VARCHAR(255) NOT NULL,
    latitud DECIMAL(10,7) NULL,
    longitud DECIMAL(10,7) NULL,
    estado_id INT NOT NULL,
    resolucion_id INT NOT NULL,

    fecha_programada DATETIME NULL,
    hora_recogida DATETIME NULL,
    hora_itv DATETIME NULL,
    hora_entrega DATETIME NULL,

    precio DECIMAL(10,2) NULL,
    notas TEXT NULL,

    FOREIGN KEY (cliente_id) REFERENCES usuarios(id) ON DELETE SET NULL,
    FOREIGN KEY (vehiculo_id) REFERENCES vehiculos(id) ON DELETE CASCADE,
    FOREIGN KEY (empleado_id) REFERENCES usuarios(id) ON DELETE SET NULL,
    FOREIGN KEY (estado_id) REFERENCES estados(id),
    FOREIGN KEY (resolucion_id) REFERENCES resoluciones(id)
);


### TABLA: estados
CREATE TABLE estados (
    id INT AUTO_INCREMENT PRIMARY KEY,
    codigo VARCHAR(30) NOT NULL UNIQUE,
    nombre VARCHAR(50) NOT NULL,   (pendiente,asignado,en_recogida,en_itv,retornando,finalizado)
    orden INT NOT NULL
);

### TABLA: resoluciones_itv
CREATE TABLE resoluciones (
    id INT AUTO_INCREMENT PRIMARY KEY,
    codigo VARCHAR(30) NOT NULL UNIQUE,
    nombre VARCHAR(50) NOT NULL   (pendiente,favorable,desfavorable)
);

### TABLA: registros_itv
CREATE TABLE registros_itv (
    id INT AUTO_INCREMENT PRIMARY KEY,
    solicitud_id INT NOT NULL,
    fecha_itv DATE NOT NULL,
    resolucion_id INT NOT NULL,
    observaciones TEXT NULL,
    FOREIGN KEY (solicitud_id) REFERENCES solicitudes(id) ON DELETE CASCADE,
    FOREIGN KEY (resolucion_id) REFERENCES resoluciones(id)
);

### TABLA: pagos
CREATE TABLE pagos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    solicitud_id INT NOT NULL,
    importe DECIMAL(10,2) NOT NULL,
    metodo_pago_id INT NULL,
    estado_pago_id INT NOT NULL DEFAULT 1,
    FOREIGN KEY (solicitud_id) REFERENCES solicitudes(id) ON DELETE CASCADE,
    FOREIGN KEY (metodo_pago_id) REFERENCES metodos_pago(id),
    FOREIGN KEY (estado_pago_id) REFERENCES estados_pago(id)
);

### TABLA metodos_pago
CREATE TABLE metodos_pago (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE
);

### TABLA estados_pago
CREATE TABLE estados_pago (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE
);
