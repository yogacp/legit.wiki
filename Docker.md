# Docker

Docker runs the Legit server in a container. The port is published on `127.0.0.1` only, so only your computer can reach it.

## Before you start

1. Make sure `~/.gitconfig` exists. Compose refuses to start without it, so commits use your identity.
2. Create a `.env` file next to `compose.yaml` with the workspace folder as an absolute path:

   ```bash
   echo "LEGIT_ROOT=/absolute/path/to/your/workspace" > .env
   ```

   On Windows, use a path such as `C:\Users\you\work`.

## Run it

```bash
docker compose up --build -d
docker compose logs legit      # shows the link with the token
```

Open the link in your browser. To stop it, run `docker compose down`.

## Limits

- **Private HTTPS clones do not work** in Docker, because the container has no credential manager. Use SSH instead.
- **SSH clones**: add `COMPOSE_FILE=compose.yaml:compose.ssh.yaml` to `.env`. The container uses your ssh-agent through its socket, and private keys never enter the container. Load your key with `ssh-add` first.
- Opening a repository in Finder or a terminal is not available in Docker.
- On Linux, the workspace folder must be writable by uid 1000.

## Check the installation

```bash
docker compose exec legit node scripts/doctor.js
```
