### Arquitectura general
- Frontend (SPA) ↔ REST API (Laravel) ↔ MySQL
- Autenticación: JWT (API) + cookies/secure storage en cliente
- Despliegue: Docker Compose (servicios: app, db, redis, nginx) + CI (GitHub Actions) => hosting (DigitalOcean, AWS, Railway, etc.)

### Stack recomendado
- Frontend: React (Vite o Create React App) + TypeScript opcional
  - UI: TailwindCSS + shadcn/ui (opcional)
  - Estado: React Query para datos, Zustand o Redux Toolkit si se necesita
  - Rutas: react-router
- Backend: Laravel 10+ (PHP 8.1+) 
  - Auth: sanctum o JWT (tymon/jwt-auth)
  - ORM: Eloquent
  - Tests: PHPUnit
- DB: MySQL 8
- Otros: Redis (caching/queues), Horizon (si se usa queues), Mailtrap/SendGrid para emails
