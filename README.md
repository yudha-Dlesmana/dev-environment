# dev-environment

Shared backing services for local development, run with Docker Compose.
Start it once and use it from any project.

## Services

| Service       | Image                                     | Host port                 |
|---------------|-------------------------------------------|---------------------------|
| MySQL         | `mysql:8.4`                               | 3306                      |
| PostgreSQL    | `postgres:18-alpine`                      | 5432                      |
| Redis         | `redis:8.12-alpine`                       | 6379                      |
| RabbitMQ      | `rabbitmq:4.4-management-alpine`          | 5672, UI 1004             |
| MinIO (Silo)  | `pgsty/silo:RELEASE.2026-12-07T07-00-00Z` | 9000, UI 1005             |
| Portainer     | `portainer/portainer-ce:2.45.5`           | 1001 (HTTPS)              |
| Adminer       | `adminer:5`                               | 1002                      |
| Redis Insight | `redis/redisinsight:3.10`                 | 1003                      |

All ports are bound to `127.0.0.1`.

> The `minio` service runs [Silo](https://github.com/pgsty/silo), a community fork of MinIO.
> The official `minio/minio` image is no longer available.

## Requirements

- Docker Engine 25 or newer (for `start_interval`)
- Docker Compose v2 or newer

## Getting started

```bash
git clone git@github.com:yudha-Dlesmana/dev-env.git
cd dev-env
cp .env.example .env     # then set PASSWORD
docker compose up -d --wait
```


### Environment variables

| Variable        | Used by                                |
|-----------------|----------------------------------------|
| `PASSWORD`      | All services (min. 8 characters)       |
| `RABBITMQ_USER` | RabbitMQ username                      |
| `S3_ACCESS_KEY` | MinIO username (access key)            |

Stick to letters, numbers, `-`, `_` and `.` so the password is safe in connection strings.

## First-time setup

Run these once, and again after the volumes are deleted.
RabbitMQ and MinIO accounts are created from `.env` automatically.

### Portainer

Open <https://localhost:1001>, accept the self-signed certificate and create `admin-portainer`
(password of at least 12 characters).

If the page asks for a setup token, find it in the logs:

```bash
docker logs portainer
```

If the setup page has timed out, run `docker restart portainer`, then check the logs again for the token.

### MySQL

`root` can only log in from inside the container, create a separate account for apps and GUI tools:

```bash
docker exec -i mysql sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot' <<'SQL'
CREATE USER IF NOT EXISTS 'admin-mysql'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON *.* TO 'admin-mysql'@'%' WITH GRANT OPTION;
SQL
```

### PostgreSQL

```bash
docker exec -i postgres psql -U postgres <<'SQL'
CREATE USER "admin-postgres" WITH SUPERUSER PASSWORD '<password>';
SQL
```


## Web interfaces

| Tool          | URL                      | Login                                              |
|---------------|--------------------------|----------------------------------------------------|
| Portainer     | <https://localhost:1001> | `admin-portainer`                                  |
| Adminer       | <http://localhost:1002>  | server `mysql` or `postgres`, with the accounts above |
| Redis Insight | <http://localhost:1003>  | none (connection is preconfigured)                 |
| RabbitMQ      | <http://localhost:1004>  | `RABBITMQ_USER` / `PASSWORD`                       |
| MinIO         | <http://localhost:1005>  | `S3_ACCESS_KEY` / `PASSWORD`                       |

## Connecting an application

From an app running on the host:

| Service    | Address |
|------------|---------|
| MySQL      | `mysql://admin-mysql:<password>@localhost:3306/<db>` |
| PostgreSQL | `postgresql://admin-postgres:<password>@localhost:5432/<db>` |
| Redis      | `redis://:<password>@localhost:6379` |
| RabbitMQ   | `amqp://admin-rabbitmq:<password>@localhost:5672` |
| MinIO (S3) | `http://localhost:9000`, path-style enabled |

From a container in another project, join the shared network and use the service name
(`mysql`, `postgres`, `redis`, `rabbitmq`, `minio`) instead of `localhost`:

```yaml
services:
  app:
    build: .
    networks: [default, shared]

networks:
  shared:
    name: dev-environment_net
    external: true
```

`depends_on` does not work across projects, so the app should retry its connections.

## Common commands

```bash
docker compose up -d              # start all services
docker compose ps                 # status
docker compose logs -f <service>  # logs
docker compose stop               # stop, data is kept
```

## Reset

**This permanently deletes all data and manually created accounts.**

```bash
docker compose down -v
docker compose up -d --wait
```

## Notes

- Changing `PASSWORD` in `.env` does not update existing MySQL, PostgreSQL, RabbitMQ or
  Portainer accounts. Change those inside each service.
- On WSL, containers stop when WSL shuts down and start again when it is next opened.
- This setup is for local development only. Do not use it in production.
