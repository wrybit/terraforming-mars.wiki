# Docker

Run the server in a container. The quickest way is the [[Installation]] script – choose **Run with Docker**. This page explains what it does and how to do it by hand.

## Start

```bash
git clone https://github.com/wrybit/terraforming-mars.git
cd terraforming-mars
cp .env.sample .env          # then edit it, at least SERVER_ID
docker compose up -d --build
```

The game runs on <http://localhost:8080>. The first build takes a few minutes.

## What is in `docker-compose.yml`

| Part | Meaning |
|---|---|
| `restart: unless-stopped` | Starts again after a crash, a reboot – and after **Restart server** in the admin pages. |
| `ports: 8080:8080` | Host port : container port. |
| `tm-db` volume | The `db` folder with all games, lobby and chat. Survives rebuilds. |
| `./db/rust-ai` | The Rust AI, writable so **Install now** in the admin page can update it. Empty folder: no AI players. |

## Your settings

Put your settings into a `docker-compose.override.yml` next to `docker-compose.yml` – Docker merges both, and `git pull` never touches it.

**Recommended:** mount the `.env` file, so the [admin settings page](Admin-Settings) can save into it:

```yaml
services:
  terraforming-mars:
    volumes:
      - ./.env:/usr/src/app/.env
```

The container runs as an unprivileged user, so the file must be writable for it (for example `chmod a+rw .env`).

> ⚠️ Avoid `env_file:` or `environment:` for settings you want to change in the admin pages. Values given to the container at start always win over the `.env` file, so changes saved in the browser would be ignored.

### Other port
The port inside the container must stay 8080 (leave `PORT` empty in `.env`). Change only the host side:

```yaml
services:
  terraforming-mars:
    ports: !override
      - "9000:8080"
```

### PostgreSQL
Set `POSTGRES_HOST` in `.env` – see [[Databases]]. A database on the same host is reachable from the container as `host.docker.internal` (Docker Desktop) or via the host's IP.

## Rust AI

Unpack the Rust AI package for **Linux** into `./db/rust-ai` (the container is Linux, also on a Mac or Windows host) and restart. See [[Installation]]. New versions are installed with **Install now** in the admin page ([[Updating]]) – the folder must be writable for the container user (`node`, uid 1000); otherwise the admin page says *read-only*.

## Everyday commands

| Task | Command |
|---|---|
| Logs | `docker compose logs -f` |
| Stop | `docker compose down` |
| Update | `git pull && docker compose up -d --build` |
| Shell in the container | `docker compose exec terraforming-mars sh` |

## Backup

The games live in the `tm-db` volume. Its full name starts with the folder name (`docker volume ls`):

```bash
docker run --rm -v terraforming-mars_tm-db:/db -v "$PWD":/backup alpine \
  tar czf /backup/tm-db.tgz -C /db .
```

Restore by unpacking the archive into the volume the same way (`tar xzf`) while the server is stopped.
