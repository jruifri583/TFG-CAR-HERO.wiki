erDiagram
    users {
        int id PK
        string name
        string email
        string password
        int role_id FK
        string phone
        string vehicle_info NULL
        timestamps
    }
    roles {
        int id PK
        string name
        text description
        timestamps
    }
    vehicles {
        int id PK
        int owner_id FK
        string plate
        string model
        string color
        timestamps
    }
    requests {
        int id PK
        int client_id FK
        int vehicle_id FK
        string pickup_address
        decimal pickup_lat
        decimal pickup_lng
        int assigned_employee_id FK NULL
        string status
        datetime scheduled_at
        text notes
        timestamps
    }
    itv_records {
        int id PK
        int request_id FK
        date itv_date
        boolean passed
        text notes
        timestamps
    }
    history {
        int id PK
        int user_id FK
        string action
        text details
        datetime occurred_at
    }

    users }|--|| roles : "has_role"
    users ||--o{ vehicles : "owns"
    users ||--o{ requests : "creates"
    users ||--o{ history : "logs"
    vehicles ||--o{ requests : "used_in"
    users ||--o{ requests : "assigned_to"
    requests ||--o{ itv_records : "produces"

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

