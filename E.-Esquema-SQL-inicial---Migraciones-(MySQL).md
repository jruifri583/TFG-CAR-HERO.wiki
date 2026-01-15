
### TABLA: roles
CREATE TABLE roles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) UNIQUE NOT NULL,
);

### TABLA: usuarios
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    apellidos VARCHAR(250),
    email VARCHAR(150) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    nif VARCHAR(20) UNIQUE NOT NULL,
    telefono VARCHAR(50),
    imagen VARCHAR(255),
    direccion VARCHAR(255),
    rol_id INT NOT NULL,
    FOREIGN KEY (rol_id) REFERENCES roles(id)
);

### TABLA: vehiculos
CREATE TABLE vehiculos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    matricula VARCHAR(20) UNIQUE NOT NULL,
    vin VARCHAR(20) UNIQUE NOT NULL,
    imagen VARCHAR(255),
    marca VARCHAR(100),
    modelo VARCHAR(100),
    antiguedad YEAR,
    kilometros INT,
    fecha_ultima_itv DATE,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE
);

### TABLA: solicitudes
CREATE TABLE solicitudes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    cliente_id INT NOT NULL,
    vehiculo_id INT NOT NULL,
    empleado_id INT NULL,
    direccion_recogida VARCHAR(255) NOT NULL,
    latitud DECIMAL(10,7),
    longitud DECIMAL(10,7),
    estado_servicio ENUM(
        'pendiente',
        'asignado',
        'en_recogida',
        'en_itv',
        'retornando',
        'finalizado'
    ) DEFAULT 'pendiente',
    resolucion_itv ENUM(
        'pendiente',
        'favorable',
        'desfavorable'
    ) DEFAULT 'pendiente',
    fecha_programada DATETIME,
    hora_recogida DATETIME,
    hora_itv DATETIME,
    hora_entrega DATETIME,
    precio DECIMAL(10,2),
    notas TEXT,
    FOREIGN KEY (cliente_id) REFERENCES usuarios(id),
    FOREIGN KEY (vehiculo_id) REFERENCES vehiculos(id),
    FOREIGN KEY (empleado_id) REFERENCES usuarios(id)
);

### TABLA: registros_itv
CREATE TABLE registros_itv (
    id INT AUTO_INCREMENT PRIMARY KEY,
    solicitud_id INT NOT NULL,
    fecha_itv DATE,
    resultado ENUM('favorable','desfavorable'),
    observaciones TEXT,
    FOREIGN KEY (solicitud_id) REFERENCES solicitudes(id) ON DELETE CASCADE
);

### TABLA: pagos
CREATE TABLE pagos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    solicitud_id INT NOT NULL,
    importe DECIMAL(10,2) NOT NULL,
    metodo_pago ENUM('tarjeta','efectivo','transferencia'),
    estado ENUM('pendiente','pagado','cancelado') DEFAULT 'pendiente',
    FOREIGN KEY (solicitud_id) REFERENCES solicitudes(id) ON DELETE CASCADE
