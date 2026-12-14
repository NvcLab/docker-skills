# Docker Compose Patterns (`compose.yaml`)

Source: [Compose Specification](https://docs.docker.com/reference/compose-file/) and [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/).

## 1. Full Stack: Healthchecked DB, One-Shot Migration, Secrets & `develop.watch`

```yaml
services:
  db:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: app
      POSTGRES_DB: app
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  migrate:
    build:
      context: .
      target: runtime
    command: ["migrate", "up"]
    restart: "no"
    secrets:
      - db_password
    networks:
      - backend
    depends_on:
      db:
        condition: service_healthy

  api:
    build:
      context: .
      target: dev
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"
    secrets:
      - db_password
    networks:
      - frontend
      - backend
    depends_on:
      db:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: rebuild
          path: package-lock.json
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:8080/healthz"]
      interval: 15s
      timeout: 3s
      retries: 3

  adminer:
    image: adminer:4
    profiles: ["debug"]
    ports:
      - "127.0.0.1:8081:8080"
    networks:
      - backend

networks:
  frontend:
  backend:
    internal: true

volumes:
  pgdata:

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

## 2. Hardened Service Baseline (Production / Staging)

```yaml
services:
  api:
    image: ghcr.io/org/app:1.2.3
    read_only: true
    tmpfs:
      - /tmp:size=64m,noexec,nosuid
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    init: true
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
```

## 3. Useful Compose Features

- **YAML anchors / extension fields** (`x-common: &common`): reuse shared `logging`, `environment`, or `networks` blocks without duplicating config.
- **`include:`**: split large multi-team stacks into modular Compose files (`include: [./infra/compose.db.yaml]`).
- **`compose.override.yaml`**: automatically merged on `docker compose up` for local dev overrides; ignored when passing explicit `-f compose.yaml`.
