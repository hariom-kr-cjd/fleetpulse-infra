# FleetPulse Infrastructure

Docker orchestration for all FleetPulse services.

## Prerequisites
- Docker & Docker Compose
- All 4 repos cloned as siblings in the same parent directory

## Quick Start
```bash
cp .env.example .env
docker-compose up --build
```

## Services
| Service | URL |
|---------|-----|
| Frontend | http://localhost:4200 |
| API | http://localhost:3000 |
| Notifications | http://localhost:3001 |
| MongoDB | localhost:3017 |

## Development (with hot reload)
```bash
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

## Seed Data
```bash
docker-compose exec api npm run seed
```

## Architecture
```
┌─────────────┐     ┌──────────────┐     ┌─────────────────────┐
│  Angular 15  │────▶│  Express API  │────▶│  Kotlin Notifications│
│  :4200       │     │  :3000        │     │  :3001               │
└─────────────┘     └──────┬───────┘     └──────────┬──────────┘
                           │                         │
                           └────────┬────────────────┘
                                    ▼
                              ┌──────────┐
                              │ MongoDB 7 │
                              │  :27017   │
                              └──────────┘
```

## Test Credentials
| Role | Email | Password |
|------|-------|----------|
| Admin | admin@fleetpulse.com | Admin123! |
| Fleet Manager | manager1@fleetpulse.com | Manager123! |
| Driver | driver1@fleetpulse.com | Driver123! |
