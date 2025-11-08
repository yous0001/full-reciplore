# Docker Setup for Reciplore

This project includes Docker Compose configuration for easy deployment and development.

## Prerequisites

- Docker Desktop (Windows/Mac) or Docker Engine + Docker Compose (Linux)
- Docker version 20.10+ and Docker Compose version 2.0+

## Quick Start

1. **Create environment file:**

   ```bash
   cp .env.example .env
   ```

2. **Edit `.env` file** with your actual configuration values (API keys, secrets, etc.)

3. **Build and start all services:**

   ```bash
   docker-compose up -d --build
   ```

4. **View logs:**

   ```bash
   # All services
   docker-compose logs -f

   # Specific service
   docker-compose logs -f backend
   docker-compose logs -f frontend
   docker-compose logs -f mongodb
   ```

5. **Stop all services:**

   ```bash
   docker-compose down
   ```

6. **Stop and remove volumes (clean slate):**
   ```bash
   docker-compose down -v
   ```

## Services

### MongoDB (Database)

- **Container:** `reciplore-mongodb`
- **Port:** 27017 (configurable via `MONGO_PORT`)
- **Default Credentials:**
  - Username: `admin`
  - Password: `password123`
  - Database: `graduationproject`
- **Data Persistence:** Stored in Docker volume `mongodb_data`

### Backend (Node.js/Express)

- **Container:** `reciplore-backend`
- **Port:** 3000 (configurable via `BACKEND_PORT`)
- **Health Check:** Available at `http://localhost:3000/test`
- **Build:** Uses `backend/Dockerfile`

### Frontend (React/Vite)

- **Container:** `reciplore-frontend`
- **Port:** 80 (configurable via `FRONTEND_PORT`)
- **Health Check:** Available at `http://localhost/health`
- **Build:** Multi-stage build using `frontend/Dockerfile` (Node.js build + Nginx serve)

## Network

All services are connected to a Docker network named `reciplore-network` (bridge driver). Services can communicate with each other using their service names:

- Backend connects to MongoDB using: `mongodb:27017`
- Frontend can access backend via: `http://backend:3000` (internal) or `http://localhost:3000` (from host)

## Environment Variables

See `.env.example` for all available environment variables. Key variables:

- **Database:** `MONGO_ROOT_USERNAME`, `MONGO_ROOT_PASSWORD`, `MONGO_DATABASE`
- **Backend:** `BACKEND_PORT`, `NODE_ENV`
- **Frontend:** `FRONTEND_PORT`, `VITE_BACKEND_URL`
- **Secrets:** JWT secrets, API keys, Cloudinary, Stripe, Email, AI services

## Development vs Production

### Development

- Use `docker-compose.yml` for local development
- Backend uses `dev.env` file when `NODE_ENV` is not "production"
- Hot reload can be enabled by mounting source code volumes (not included by default)

### Production

- Set `NODE_ENV=production` in `.env`
- Ensure all secrets and API keys are set
- Consider using secrets management instead of `.env` file
- Use reverse proxy (nginx/traefik) in front of services
- Enable HTTPS/TLS

## Troubleshooting

### Check service status:

```bash
docker-compose ps
```

### Access MongoDB shell:

```bash
docker exec -it reciplore-mongodb mongosh -u admin -p password123 --authenticationDatabase admin
```

### Access backend container:

```bash
docker exec -it reciplore-backend sh
```

### Access frontend container:

```bash
docker exec -it reciplore-frontend sh
```

### Rebuild a specific service:

```bash
docker-compose build backend
docker-compose up -d backend
```

### View resource usage:

```bash
docker stats
```

## File Structure

```
reciplore/
├── docker-compose.yml       # Main compose file
├── .env.example             # Environment variables template
├── backend/
│   ├── Dockerfile           # Backend container definition
│   └── .dockerignore        # Files to exclude from build
└── frontend/
    ├── Dockerfile           # Frontend container definition
    └── .dockerignore        # Files to exclude from build
```

## Notes

- Frontend builds are static (Vite), so environment variables must be set at **build time** via `docker-compose build` args
- MongoDB data persists in Docker volumes even when containers are stopped
- Health checks ensure services start in the correct order (MongoDB → Backend → Frontend)
- All services restart automatically unless stopped manually (`restart: unless-stopped`)
