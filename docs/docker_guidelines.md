# Docker Guidelines for the Student Registration API

This guide runs the Go/Gin API and MySQL locally with Docker Compose on Kiri. See the [Yii2 migration plan](migrasi_yii2_to_golang.md) and [repository guidelines](repo_guidelines.md) for project context.

## 1. Set up Docker and configuration

```text
 Your computer (127.0.0.1)                    Kiri server (context: kiri)
┌─────────────────────────────┐              ┌──────────────────────────────────────┐
│ docker CLI                  │  --context   │ Docker Engine                        │
│  └─ docker compose ─────────┼─────kiri────▶│  └─ Compose network                  │
│                             │              │      ┌────────────┐   ┌───────────┐  │
│ .env.dist ──cp──▶ .env      │   reads      │      │ gin_demo   │──▶│ gin_db    │  │
│  (HOST, PORT, DB_*, secrets)│─────────────▶│      │ Gin API    │   │ MySQL     │  │
│                             │              │      │ HOST=0.0.0.0   │ DB_HOST=  │  │
│ Browser                     │              │      │ PORT=7788  │   │ gin_db    │  │
│  └─ 127.0.0.1:7788 ─────────┼──EXPOSE_PORT─┼─────▶│            │   │ :3306     │  │
│                             │              │      └────────────┘   └───────────┘  │
│ GoLand (Database tool)      │              │                             ▲        │
│  └─ 127.0.0.1:33061 ────────┼─EXPOSE_DB_PORT─────────────────────────────┘        │
│                             │              │  volume: database_mysql              │
└─────────────────────────────┘              └──────────────────────────────────────┘

 .dockerignore keeps .env out of the image; Compose injects its values at container creation.
```

- Run the commands from the repository folder containing [`compose.yml`](../compose.yml). Check `docker compose version`, `docker context ls`, and `docker --context kiri info`. The `kiri` context tells the Docker CLI to connect to the Kiri server. [Docker Context guide](https://docs.docker.com/engine/manage-resources/contexts/).
- On the first installation, copy [`.env.dist`](../.env.dist) to `.env` with `cp .env.dist .env`. If `.env` already exists, edit it directly.

| `.env` setting | Value and purpose |
| --- | --- |
| `HOST` | `0.0.0.0` so Gin accepts connections on the container's network interface. `localhost` inside the container only accepts connections from that container itself. |
| `PORT` / `EXPOSE_PORT` | `7788` / `7788`. The Gin port inside the container and the browser port on the computer. |
| `DB_HOST` / `DB_PORT` | `gin_db` / `3306`. The MySQL address used by the API on the Compose network. |
| `EXPOSE_DB_PORT` | `33061`. The MySQL port for GoLand on the computer. |
| `DB_CONN_MAX_LIFE` | `360s`, or 6 minutes. Go requires a time unit, so `360` causes startup to fail. |
| `AUTH_JWT_SECRET` / `DB_PASSWORD` | Use two different values generated with `openssl rand -hex 32`. Rename the template's default `JWT_SECRET` to `AUTH_JWT_SECRET`. |

- `compose.yml` limits the API and MySQL ports to `127.0.0.1` on the computer. The browser uses `127.0.0.1:7788`, and GoLand uses `127.0.0.1:33061`. [Port publishing guide](https://docs.docker.com/engine/network/port-publishing/).
- [`.dockerignore`](../.dockerignore) excludes `.env` from the image. Compose still passes those settings through when creating the container. Store secret values only in the local `.env`.

## 2. Run and verify

```text
 1. compose config --quiet        validate compose.yml + .env
            │
            ▼
 2. compose up -d mysql           pull MySQL image ─▶ start gin_db
            │                     (first run: create user/DB from DB_USER, DB_PASSWORD, DB_NAME
            │                      into the empty database_mysql volume)
            ▼
 3. compose build app             Dockerfile ─▶ API image (go mod download caches dependencies)
            │
            ▼
 4. compose up -d --no-build app  start gin_demo
            │
            ▼
    ┌───────────────────────────── inside gin_demo ─────────────────────────────┐
    │ prepare Swagger ─▶ wait for MySQL ─▶ run Goose migrations ─▶ compile & run │
    └────────────────────────────────────────────────────────────────────────────┘
            │
            ▼
 5. compose ps / logs --tail=40 app    containers up? any startup errors?
            │
            ▼
 6. curl -i http://127.0.0.1:7788/health ──▶ HTTP 200 ──▶ open Swagger UI
                                              │
                                              └─ not 200 ─▶ see "3. Troubleshooting"
```

```bash
docker --context kiri compose config --quiet
docker --context kiri compose up -d mysql
docker --context kiri compose build app
docker --context kiri compose up -d --no-build app
docker --context kiri compose ps
docker --context kiri compose logs --tail=40 app
```

- Compose downloads the ready-to-use MySQL image and creates the `gin_db` container. Compose builds the API image from [`Dockerfile`](../Dockerfile) and runs it as the `gin_demo` container.
- When the `database_mysql` volume is empty for the first time, MySQL creates the account and database from `DB_USER`, `DB_PASSWORD`, and `DB_NAME`. After initialization, changing `.env` alone does not change the account or database stored in the volume.
- In GoLand, open **Database → + → Data Source → MySQL**. Use host `127.0.0.1`, port `33061`, and the `DB_USER`, `DB_PASSWORD`, and `DB_NAME` values from `.env`. Click **Test Connection**. [MySQL in GoLand guide](https://www.jetbrains.com/help/go/mysql.html).
- The API prepares Swagger, waits for MySQL, then runs Goose migrations and compiles the Go code. After startup, run `curl -i http://127.0.0.1:7788/health` and verify that the response is **HTTP 200**. Open [Swagger UI](http://127.0.0.1:7788/swagger/index.html). See the [README](../README.md#usage) for the registration and login flow.

## 3. Troubleshooting

- **BuildKit times out while fetching the base image on Kiri.** Create a host-network builder once, then use it for the build. [BuildKit driver guide](https://docs.docker.com/build/builders/drivers/docker-container/).

  ```bash
  docker --context kiri buildx create --name kiri-host-test \
    --driver docker-container --driver-opt network=host kiri
  docker --context kiri compose build --builder kiri-host-test app
  docker --context kiri compose up -d --no-build app
  ```

- **Timeout to `proxy.golang.org` when the API starts.** Rebuild the image with the builder above. `RUN go mod download` in the Dockerfile prepares the dependency cache during the build so startup compilation can use it.
- **The port is already in use.** Check `docker --context kiri compose ps`. The `app` service uses `EXPOSE_PORT`, while `mysql` uses `EXPOSE_DB_PORT`.
- **`.env` changed or the project folder was moved.** Run `docker --context kiri compose up -d --no-build --no-deps --force-recreate app` from the current folder so Compose reads the configuration and mounts the correct folder.
- **Finished working.** Run `docker --context kiri compose stop` to stop the containers while preserving the MySQL data in the volume.
