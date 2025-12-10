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
