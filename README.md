# fastapi-hoster

An interactive Go CLI that takes a FastAPI app from a folder on a fresh Linux server to a production HTTPS endpoint: a systemd service, firewall rules, a Let's Encrypt certificate and an NGINX reverse proxy.

```
$ sudo ./fastapi-hoster
Welcome to the FastAPI Systemd Service Setup!

Select an option:
1. Launch application
2. Host application
3. Exit
```

## What "Host application" does

| Step | What happens | Code |
|---|---|---|
| 1. systemd unit | Renders `/etc/systemd/system/<name>.service` running `uvicorn` from your virtualenv with N workers and `Restart=always`, then optionally enables and starts it | [`internal/service`](internal/service/service.go) |
| 2. Firewall | Opens the app port (TCP and UDP) in UFW | [`internal/ufw`](internal/ufw/ufw.go) |
| 3. TLS | Requests a certificate for `domain` and `www.domain` with `certbot --nginx`, and offers to retry if it fails | [`internal/ssl`](internal/ssl/ssl.go) |
| 4. NGINX | Writes a server block that redirects HTTP to HTTPS and proxies to the app with `X-Forwarded-*` headers, enables it, runs `nginx -t`, then reloads | [`internal/nginx`](internal/nginx/nginx.go) |

The generated NGINX config is hardened by default: TLS 1.2/1.3 only, modern AEAD ciphers, OCSP stapling, session tickets off and a shared session cache.

"Launch application" is the dev path: it activates the virtualenv and runs `uvicorn --reload` on the port you choose.

## Design

- **Standard library only.** No dependencies: config files are rendered with `text/template`, and `systemctl`, `ufw`, `certbot` and `nginx` are called with `os/exec` as argument lists rather than shell strings.
- **One package per system concern** (`service`, `ufw`, `ssl`, `nginx`), wired together by `internal/host`, so each step can be reused or tested on its own.
- **Asks before changing the system.** After writing the unit file, enabling and starting the service, opening the firewall and configuring NGINX are each confirmed first.

## Requirements

- Linux with systemd, `ufw`, `nginx` and `certbot` (with the NGINX plugin) installed
- Root, since it writes to `/etc/systemd/system` and `/etc/nginx`
- A domain whose DNS points at the server (for the TLS step)
- Go 1.23+ to build

## Build and run

```bash
git clone https://github.com/AkhileshThykkat/fastapi-hoster.git
cd fastapi-hoster
go build -o fastapi-hoster ./cmd/fastapi-hoster
sudo ./fastapi-hoster
```

## Roadmap

- Non-interactive mode (flags or a config file) so it can run from CI
- `--dry-run` that prints the generated unit and NGINX files
- Gunicorn with Uvicorn workers as an alternative process manager
- Tests for the generated systemd and NGINX files
