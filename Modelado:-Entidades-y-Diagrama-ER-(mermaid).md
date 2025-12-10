### Explicación textual

roles: define los tipos de usuario (admin, cliente, empleado, usuario).

users: tabla principal con todos los usuarios; referencia a roles.

vehicles: vehículos registrados por usuarios (clientes).

requests: solicitudes de recogida, con referencia al cliente y al empleado asignado.

itv_records: registro de ITV vinculado a cada solicitud.

history: historial de peticiones.

<img width="887" height="639" alt="image" src="https://github.com/user-attachments/assets/17f4adb8-7c2f-44c8-a328-38954cf317d1" />

### Esquema SQL inicial / Migraciones (ejemplo MySQL + Laravel Eloquent)

CREATE TABLE roles (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) UNIQUE
);

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(150),
  email VARCHAR(150) UNIQUE,
  password VARCHAR(255),
  role_id INT NOT NULL,
  phone VARCHAR(50),
  vehicle_info VARCHAR(255),
  created_at TIMESTAMP NULL,
  updated_at TIMESTAMP NULL,
  FOREIGN KEY (role_id) REFERENCES roles(id)
);

CREATE TABLE vehicles (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  plate VARCHAR(20),
  model VARCHAR(100),
  color VARCHAR(50),
  created_at TIMESTAMP NULL,
  updated_at TIMESTAMP NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE requests (
  id INT AUTO_INCREMENT PRIMARY KEY,
  client_id INT NOT NULL,
  vehicle_id INT NOT NULL,
  pickup_address VARCHAR(255),
  pickup_lat DECIMAL(10,7),
  pickup_lng DECIMAL(10,7),
  assigned_employee_id INT NULL,
  status ENUM('pendiente','asignado','en_recogida','en_itv','retornando','finalizado') DEFAULT 'pendiente',
  scheduled_at DATETIME NULL,
  notes TEXT,
  created_at TIMESTAMP NULL,
  updated_at TIMESTAMP NULL,
  FOREIGN KEY (client_id) REFERENCES users(id),
  FOREIGN KEY (vehicle_id) REFERENCES vehicles(id),
  FOREIGN KEY (assigned_employee_id) REFERENCES users(id)
);

CREATE TABLE itv_records (
  id INT AUTO_INCREMENT PRIMARY KEY,
  request_id INT NOT NULL,
  itv_date DATE,
  passed TINYINT(1),
  notes TEXT,
  created_at TIMESTAMP NULL,
  updated_at TIMESTAMP NULL,
  FOREIGN KEY (request_id) REFERENCES requests(id)
);

