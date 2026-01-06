> [!IMPORTANT]
> LogPort is distributed and run **entirely through Docker**.  
> This ensures a consistent, reproducible environment across all systems and avoids any local setup or dependency issues.

This guide will walk you through downloading the official LogPort image, starting the service, and understanding the available release channels.

## Prerequisites

Make sure you have the following installed:

- [Docker](https://www.docker.com/) (Docker Desktop or Docker Engine)
- Docker Compose (included with Docker Desktop)

## Official Docker Images

All official LogPort images are published under the following repository:
```
thiagomvas/logport
````
The main repository has 3 channels: `latest`, `beta` and `nightly`
### Release Channels Explained
| Tag | When to use it |
| - | - |
| `latest` | Stable and production ready. Recommended for most users. |
| `beta` | Preview upcoming features before they reach stable. |
| `nightly` | Automatically built from the latest code. Best for testing and development. |

If you’re unsure which one to choose, start with `latest`.

## Installation
### Docker CLI
The simplest way to start LogPort is with a single Docker command. 
> [!NOTE]
> Do keep in mind you still need a postgres instance running to use LogPort
```bash
docker run -d \
  --name logport \
  -p 8080:8080 \
  -e LOGPORT_POSTGRES_HOST=postgres \
  -e LOGPORT_POSTGRES_PORT=5432 \
  -e LOGPORT_POSTGRES_DATABASE=logport \
  -e LOGPORT_POSTGRES_USERNAME=logport_user \
  -e LOGPORT_POSTGRES_PASSWORD=change_me \
  thiagomvas/logport:latest
```

### Docker Compose (Recommended)
You can also use the following docker compose to get started quickly
```yaml
version: "3.9"

services:
  postgres:
    image: postgres:15
    container_name: logport-postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: logport
    ports:
      - "5432:5432"
    networks:
      - logport-network
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5
    labels:
      - "com.logport.monitor=true"

  logport:
    image: thiagomvas/logport:latest
    container_name: logport-agent
    environment:
      LOGPORT_POSTGRES_HOST: postgres
      LOGPORT_POSTGRES_PORT: 5432
      LOGPORT_POSTGRES_DATABASE: logport
      LOGPORT_POSTGRES_USERNAME: postgres
      LOGPORT_POSTGRES_PASSWORD: postgres
      LOGPORT_USE_DOCKER: true
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - logport-network
    ports:
      - "8080:8080"
    volumes:
      - ./conf:/conf
      - /var/run/docker.sock:/var/run/docker.sock
    user: root

networks:
  logport-network:

volumes:
  pgdata:
```

This setup will spin up a postgres database instance and hook it to LogPort, whilst also monitoring said container.
