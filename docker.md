---
title: "Installing with Docker"
section: "getting-started"
sortOrder: 15
---

The official Docker image runs TastyIgniter on any server with Docker, with HTTPS, a database, Redis, the queue worker and the task scheduler already set up. It is a good fit for a VPS or a dedicated server where you would rather not install and maintain PHP, a web server and MySQL yourself.

The image is published as `tastyigniter/tastyigniter` on [Docker Hub](https://hub.docker.com/r/tastyigniter/tastyigniter) and as `ghcr.io/tastyigniter/tastyigniter` on GitHub, for `linux/amd64` and `linux/arm64`. The source, `compose.yaml` and setup script are in the [tastyigniter/docker](https://github.com/tastyigniter/docker) repository.

## Which install method should I use?

Use Docker on a server you control. On shared hosting without Docker, use the [setup wizard](installation#setup-wizard-installation). To add TastyIgniter to an existing Laravel app, use the [package installation](installation#package-installation). The [installation page](installation) compares the methods.

## Requirements

- A Linux server (or macOS / Windows with Docker Desktop for local testing)
- **Docker Engine** with the **Docker Compose v2** plugin (the `docker compose` command)
- For automatic HTTPS: a domain whose DNS points at the server, and ports **80** and **443** open

PHP, Composer, MySQL and Redis are provided by the containers. You do not install them on the server.

## Quick start

Run the setup script on your server:

```bash
curl -fsSL https://raw.githubusercontent.com/tastyigniter/docker/main/install.sh | sh
```

The script asks for your domain, restaurant name and email address. It then:

1. Creates a `tastyigniter/` folder holding `compose.yaml` and `.env`
2. Writes generated database passwords and an app key into `.env`
3. Starts the stack and waits until it is healthy

Open the URL it prints and add `/admin` to create your administrator account. The first start takes a few minutes while the database is created.

> Back up `tastyigniter/.env`. It holds your app key and database passwords, and your data cannot be decrypted without the app key.

To skip the questions, set the answers first:

```bash
curl -fsSL https://raw.githubusercontent.com/tastyigniter/docker/main/install.sh | TI_DOMAIN=shop.example.com TI_SITE_NAME="My Restaurant" TI_SITE_EMAIL=hello@example.com sh
```

| Option | Default | Meaning |
| --- | --- | --- |
| `TI_DIR` | `tastyigniter` | Folder to install into |
| `TI_DOMAIN` | *(empty)* | Domain for automatic HTTPS. Leave empty to serve `http://localhost` |
| `TI_PROXY` | `n` | `y` when your own reverse proxy handles HTTPS. See [Behind your own reverse proxy](#behind-your-own-reverse-proxy) |
| `TI_URL` | *(empty)* | With `TI_PROXY`: the public address, such as `https://shop.example.com` |
| `TI_PROXY_NETWORK` | *(empty)* | With `TI_PROXY`: the proxy's Docker network to join. Leave empty to publish `HTTP_PORT` on the host instead |
| `TI_SITE_NAME` | `My Restaurant` | Restaurant name |
| `TI_SITE_EMAIL` | `hello@example.com` | Site and sender email address |
| `HTTP_PORT`, `HTTPS_PORT` | `80`, `443` | Host ports. With `TI_PROXY` and no network, `HTTP_PORT` defaults to `8080` |
| `TI_START` | `1` | Set to `0` to write the files without starting the stack |

The script will not overwrite an existing `.env`.

### Manual setup

If you would rather not pipe a script into `sh`:

1. Download `compose.yaml` and the example environment file:

    ```bash
    mkdir tastyigniter && cd tastyigniter
    curl -fsSL --remote-name-all "https://raw.githubusercontent.com/tastyigniter/docker/main/{compose.yaml,.env.example}"
    mv .env.example .env
    ```

2. In `.env`, set `APP_URL`, `DB_PASSWORD` and `DB_ROOT_PASSWORD`. For HTTPS on a domain, also set `SERVER_NAME` (see [HTTPS](#https)).

3. Start the stack:

    ```bash
    docker compose up -d
    ```

4. Open `APP_URL/admin` and create your administrator account.

To create the administrator without the browser step, set the `TI_ADMIN_*` values in `.env` before the first start.

## What runs

| Service | What it does |
| --- | --- |
| `web` | Serves the site with FrankenPHP (Caddy and PHP 8.5). Installs TastyIgniter on first start |
| `queue` | Runs `php artisan queue:work` |
| `scheduler` | Runs `php artisan schedule:work`. No cron entry is needed |
| `db` | MySQL 8.4 |
| `redis` | Redis, used for the cache, sessions and queue |

`web`, `queue` and `scheduler` all run the same image. `queue` and `scheduler` wait until `web` has finished installing.

### Data and volumes

| Volume | What it holds |
| --- | --- |
| `app` | The whole TastyIgniter app: code, `vendor/`, the app's own `.env`, `storage/`, uploaded media, and installed extensions and themes |
| `db` | MySQL data |
| `redis` | Redis data |
| `caddy_data`, `caddy_config` | TLS certificates and Caddy state |

On first start the image copies TastyIgniter into the `app` volume. From then on the `app` volume is your install: updates from the admin are written there, and they are kept when the containers are recreated or a newer image is pulled.

## Configuration reference

All settings are in the `.env` file next to `compose.yaml`. After changing it, apply the change with:

```bash
docker compose up -d
```

### Image and ports

| Variable | Default | Meaning |
| --- | --- | --- |
| `TASTYIGNITER_TAG` | `latest` | Image tag to run. See [Image tags](#image-tags) |
| `HTTP_PORT` | `80` | Host port for HTTP |
| `HTTPS_PORT` | `443` | Host port for HTTPS (TCP and UDP) |

### App

| Variable | Default | Meaning |
| --- | --- | --- |
| `APP_URL` | `http://localhost` | The public address of the site, including `https://` when served over HTTPS |
| `SERVER_NAME` | `:80` | A domain turns on automatic HTTPS for it. `:80` serves plain HTTP |
| `APP_KEY` | *(generated)* | Encryption key. When empty, one is generated into the `app` volume on first start |
| `APP_ENV` | `production` | Laravel environment |
| `APP_DEBUG` | `false` | Shows detailed errors. Never enable in production |
| `TRUSTED_PROXIES` | *(unset)* | Proxies whose `X-Forwarded-*` headers are trusted. See [Behind your own reverse proxy](#behind-your-own-reverse-proxy) |
| `SESSION_SECURE_COOKIE` | *(unset)* | `true` sends the session cookie over HTTPS only |

### Database

| Variable | Default | Meaning |
| --- | --- | --- |
| `DB_HOST` | `db` | Database host. `db` is the bundled MySQL service |
| `DB_PORT` | `3306` | Database port |
| `DB_DATABASE` | `tastyigniter` | Database name |
| `DB_USERNAME` | `tastyigniter` | Database user |
| `DB_PASSWORD` | *(required)* | Database user's password |
| `DB_ROOT_PASSWORD` | *(required)* | MySQL root password, used by the bundled `db` service |
| `DB_PREFIX` | `ti_` | Table prefix |

### Redis, cache, sessions and queue

| Variable | Default | Meaning |
| --- | --- | --- |
| `REDIS_HOST` | `redis` | Redis host |
| `REDIS_PORT` | `6379` | Redis port |
| `REDIS_PASSWORD` | `null` | Redis password |
| `CACHE_STORE`, `CACHE_DRIVER` | `redis` | Cache driver. Both names are set so the setting works across TastyIgniter versions |
| `SESSION_DRIVER` | `redis` | Session driver |
| `QUEUE_CONNECTION` | `redis` | Queue driver |

### First start only

These are read once, when TastyIgniter is installed into an empty `app` volume. Changing them later has no effect; change the same settings in the admin instead.

| Variable | Default | Meaning |
| --- | --- | --- |
| `TI_SITE_NAME` | `My Restaurant` | Restaurant name |
| `TI_SITE_EMAIL` | `hello@example.com` | Site email address |
| `TI_DEMO_DATA` | `false` | `true` installs demo menus and categories |
| `TI_ADMIN_NAME`, `TI_ADMIN_EMAIL`, `TI_ADMIN_PASSWORD` | *(empty)* | Create the administrator account. Set all three, or none to create it in the browser. The password needs 8 or more characters with upper and lower case, a number and a symbol |
| `TI_ADMIN_USERNAME` | `admin` | Administrator username |
| `TI_LOCATION_ADDRESS`, `TI_LOCATION_CITY`, `TI_LOCATION_STATE`, `TI_LOCATION_POSTCODE`, `TI_LOCATION_TELEPHONE` | *(empty)* | Details of the first location, applied with the administrator account |
| `TI_LOCATION_COUNTRY` | *(empty)* | Country of the first location, as a two-letter ISO code such as `GB` or `US` |

### Mail

| Variable | Default | Meaning |
| --- | --- | --- |
| `MAIL_MAILER` | `log` | `log` writes emails to the log instead of sending them. Use `smtp` to send |
| `MAIL_HOST`, `MAIL_PORT` | *(empty)*, `587` | SMTP server |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | *(empty)* | SMTP credentials |
| `MAIL_ENCRYPTION` | `tls` | SMTP encryption |
| `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | | Sender address and name |

### Other

| Variable | Default | Meaning |
| --- | --- | --- |
| `IGNITER_CARTE_KEY` | *(empty)* | Your marketplace carte key, for installing extensions and themes |
| `IGNITER_LOCATION_MODE` | `multiple` | `single` or `multiple` locations |

### Secrets from files

Instead of putting a secret in `.env`, you can point to a file holding it, for example a Docker secret. Set the variable with a `_FILE` suffix:

`APP_KEY_FILE`, `DB_PASSWORD_FILE`, `REDIS_PASSWORD_FILE`, `MAIL_PASSWORD_FILE`, `TI_ADMIN_PASSWORD_FILE`, `IGNITER_CARTE_KEY_FILE`

```dotenv
DB_PASSWORD_FILE=/run/secrets/db_password
```

Set either the variable or its `_FILE` version, not both.

## HTTPS

### Automatic HTTPS

Set your domain in `.env`:

```dotenv
SERVER_NAME=shop.example.com
APP_URL=https://shop.example.com
```

Point the domain's DNS at your server and make sure ports 80 and 443 are reachable from the internet. Caddy, built into the image, gets a certificate from Let's Encrypt and renews it automatically. HTTP requests are redirected to HTTPS.

Certificates are stored in the `caddy_data` volume, so they survive restarts and image updates.

### Behind your own reverse proxy

If another proxy already handles HTTPS on the server (Nginx Proxy Manager, Traefik, Nginx, a load balancer and so on), the container serves plain HTTP and the proxy forwards to it. Caddy stays in the image, because it is the web server that runs PHP, but it gets no certificates and does not redirect to HTTPS.

#### With the setup script

Answer `y` when the script asks whether your own reverse proxy handles HTTPS, then give the public URL. It asks for the proxy's Docker network:

- **Give the network** (for a proxy running in Docker, such as Nginx Proxy Manager). The site publishes no ports on the host and joins that network. In the proxy, forward to `http://tastyigniter-web:80`. Find the network name with `docker network ls`.
- **Leave it empty.** The site publishes plain HTTP on port `8080` (or `HTTP_PORT`). In the proxy, forward to `http://<server IP>:8080`.

Without the questions:

```bash
curl -fsSL https://raw.githubusercontent.com/tastyigniter/docker/main/install.sh | TI_PROXY=y TI_URL=https://shop.example.com TI_PROXY_NETWORK=npm_default sh
```

#### By hand

Set these in `.env`:

```dotenv
SERVER_NAME=:80
APP_URL=https://shop.example.com
TRUSTED_PROXIES=PRIVATE_SUBNETS
SESSION_SECURE_COOKIE=true
```

- `SERVER_NAME=:80` serves plain HTTP.
- `APP_URL` is the public `https://` address, so links and redirects use HTTPS.
- `TRUSTED_PROXIES` lets TastyIgniter read the proxy's `X-Forwarded-*` headers, so it sees each visitor's real IP address (used for login rate limits and logs) and knows the request came in over HTTPS. `PRIVATE_SUBNETS` trusts proxies on private addresses, such as a proxy container on the same server. You can also list the proxy's IP addresses or CIDR ranges, comma-separated, or use `*` when the container's port can be reached through your proxy alone.
- `SESSION_SECURE_COOKIE` sends the session cookie over HTTPS only.

`compose.yaml` publishes ports 80 and 443, which your proxy most likely uses already. Create a `compose.override.yaml` next to it. Docker Compose reads it automatically; the `!reset` and `!override` tags need Compose 2.24.4 or newer. Use one of these.

To join the proxy's Docker network, with no ports published on the host, replace `npm_default` with your proxy's network:

```yaml
services:
  web:
    ports: !reset []
    networks:
      default:
      proxy:
        aliases: [tastyigniter-web]

networks:
  proxy:
    name: npm_default
    external: true
```

The proxy then forwards to `http://tastyigniter-web:80`.

To publish plain HTTP on a host port instead, set `HTTP_PORT=8080` in `.env` and use:

```yaml
services:
  web:
    ports: !override
      - "${HTTP_PORT:-8080}:80"
```

The proxy then forwards to `http://<server IP>:8080`. If the proxy runs in Docker, do not use `127.0.0.1`: inside the proxy's container, that address is the container itself.

Apply the changes with `docker compose up -d`.

> `TRUSTED_PROXIES` is read by `config/trustedproxy.php`, which the image adds to new installs. An install first started from an older image does not have this file. Copy [`docker/trustedproxy.php`](https://github.com/tastyigniter/docker/blob/main/docker/trustedproxy.php) into `config/` in the `app` volume to use the setting.

## Updating

There are two separate things to update.

### TastyIgniter, extensions and themes

Update them from the admin, as on any other install: **Manage > Updates**, then **Check Updates**. Composer is included in the image, so the updater works inside the container.

After an update, restart the background workers so they load the new code:

```bash
docker compose restart queue scheduler
```

### The image (PHP, FrankenPHP and system libraries)

Pull the newer image and recreate the containers:

```bash
docker compose pull
docker compose up -d
```

Pulling a newer image does **not** change the TastyIgniter version already installed in the `app` volume. The image tag only decides which version a fresh install gets. Use the admin updater to update TastyIgniter itself.

The `web` logs show the image release and the installed core version every time it starts:

```bash
docker compose logs web | grep 'installed core'
```

### Image tags

| Tag | Meaning |
| --- | --- |
| `4.6.1` | An exact TastyIgniter release |
| `4.6`, `4` | The newest release in that line |
| `latest` | The newest stable release |
| `edge` | A nightly build of the development branch. Not for production |

## Backups

Back up both the database and the `app` volume, and keep a copy of `.env`. Run these from the folder holding `compose.yaml`.

Back up the database:

```bash
docker compose exec db sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' > tastyigniter.sql
```

Back up the `app` volume (code, uploads and installed extensions):

```bash
docker run --rm -v tastyigniter_app:/app -v "$PWD":/backup alpine tar czf /backup/app.tgz -C /app .
```

The volume name is `tastyigniter_app` with the default Compose project name. Check it with `docker volume ls`.

Take a backup before every update. To restore, stop the stack with `docker compose stop`, extract `app.tgz` into the `app` volume, import `tastyigniter.sql` into the `db` service, and start the stack again.

## Running commands

Run artisan commands in the `web` container:

```bash
docker compose exec web php artisan list
```

Other useful commands:

```bash
docker compose ps              # status and health of each service
docker compose logs -f web     # follow the web logs
docker compose restart         # restart everything
docker compose down            # stop and remove the containers (volumes are kept)
```

> `docker compose down -v` also deletes the volumes, and with them your database and uploads. Only use it to start over.

## Troubleshooting

Start with the status and logs:

```bash
docker compose ps
docker compose logs web
```

Application errors are also written to `storage/logs/laravel.log` inside the `app` volume:

```bash
docker compose exec web tail -n 100 storage/logs/laravel.log
```

### The setup script says Docker is not running

- *Cause:* The Docker daemon is stopped, or your user cannot reach it.
- *Fix:* Start Docker. On Linux, run the script with `sudo` or add your user to the `docker` group, then log in again.

### A port is already in use

- *Symptom:* `docker compose up` fails with "port is already allocated" or "address already in use".
- *Cause:* Another web server is already listening on port 80 or 443.
- *Fix:* Stop the other server, or set `HTTP_PORT` and `HTTPS_PORT` in `.env` to free ports. Automatic HTTPS needs ports 80 and 443. If another proxy already uses them, set TastyIgniter up [behind your own reverse proxy](#behind-your-own-reverse-proxy), which also stops publishing port 443.

### The site is not ready after starting

- *Symptom:* The URL does not load, or `docker compose ps` shows `web` as `starting` or `unhealthy`.
- *Cause:* The first start creates the database tables, which takes a few minutes. `queue` and `scheduler` wait for `web` and log "Waiting for the web container to finish installing".
- *Fix:* Wait a few minutes, then check `docker compose logs web` for an error.

### The HTTPS certificate is not issued

- *Symptom:* The browser shows a certificate error, or the `web` logs show ACME or challenge errors.
- *Cause:* Let's Encrypt cannot reach your server on the domain.
- *Fix:* Check that the domain's DNS points at this server, that ports 80 and 443 are open in your firewall and cloud provider, and that `SERVER_NAME` is the bare domain (no `https://`). Let's Encrypt limits repeated failures, so fix the cause before restarting many times.

### Redirect loop, mixed content or "Page expired" behind a proxy

- *Cause:* TastyIgniter does not know the visitor is using HTTPS, or the session cookie does not match how the site is served.
- *Fix:* Set `APP_URL` to the `https://` address and set `TRUSTED_PROXIES` as described in [Behind your own reverse proxy](#behind-your-own-reverse-proxy). Set `SESSION_SECURE_COOKIE=true` only when the site is served over HTTPS.

### "is not empty but has no artisan file"

- *Cause:* The `app` volume holds files, but not a TastyIgniter install. The image refuses to copy over them.
- *Fix:* Check what is in the volume. If it is not needed, remove it with `docker compose down` and `docker volume rm tastyigniter_app`, then start again.

### "Both X and X_FILE are set"

- *Cause:* A secret is set both directly and with a `_FILE` variable.
- *Fix:* Remove one of them from `.env`.

### Changed settings have no effect

- *Cause:* Settings marked [first start only](#first-start-only) are read only when TastyIgniter is installed. Other settings are applied when the containers are recreated, not on `docker compose restart`.
- *Fix:* Run `docker compose up -d` after editing `.env`. Change site, location and administrator details in the admin.

### Emails are not sent

- *Cause:* `MAIL_MAILER` is `log` by default, so emails are written to `storage/logs/laravel.log` instead of being sent.
- *Fix:* Set `MAIL_MAILER=smtp` and the `MAIL_*` settings for your mail provider, then run `docker compose up -d`.

### Queued jobs or scheduled tasks stop after an update

- *Cause:* The `queue` and `scheduler` workers are still running the old code.
- *Fix:* Run `docker compose restart queue scheduler`.

For other problems, see the general [troubleshooting](installation#troubleshooting) and [getting help](installation#getting-help) sections, or report image issues on the [tastyigniter/docker issue tracker](https://github.com/tastyigniter/docker/issues).
