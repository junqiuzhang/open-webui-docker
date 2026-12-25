# Open WebUI & Xray Deployment

Deploy [Open WebUI](https://github.com/open-webui/open-webui), [Xray](https://github.com/XTLS/Xray-core) and an optional UDP proxy node — on a plain VM or on Azure.

| Approach | Folder | Best for |
|---|---|---|
| **A** — VM + Docker Compose | `docker-compose/` | Full control, one VM, Let's Encrypt |
| **B** — Azure Container Apps | `container-app/` | Serverless, managed TLS, minimal ops |
| **C** — VM + sing-box (Hysteria2) | `azure-hy2-node/` | UDP/QUIC proxy where TCP is throttled or blocked |

Each folder has its own README with the full details.

## A: VM + Docker Compose

```
Internet
  ├─ :443  ──► Nginx ──► Open WebUI (:8080)
  │              └────► Certbot (renewal)
  └─ :8443 ─► Xray (VLESS + REALITY)
```

| Service | Image | Role |
|---|---|---|
| nginx | `nginx:latest` | Reverse proxy, TLS termination (80/443) |
| open-webui | `ghcr.io/open-webui/open-webui:main` | Web UI (8080, internal) |
| xray | `ghcr.io/xtls/xray-core:latest` | VLESS + REALITY (8443) |
| certbot | `certbot/certbot:latest` | Let's Encrypt certificates |
| watchtower | `containrrr/watchtower:latest` | Auto-update labeled containers |

### Deploy

```bash
export DOMAIN="example.com"        # DNS A record → this VM

cd docker-compose
mkdir -p nginx/conf nginx/logs certbot/conf certbot/www xray/logs
cp nginx/default.conf nginx/conf/ && cp xray/config.json xray/
docker compose run --rm certbot    # first run only
docker compose up -d
```

Open ports 80, 443 and 8443. Generate a UUID and REALITY keys with `docker run --rm ghcr.io/xtls/xray-core:latest uuid` / `x25519` — see `docker-compose/README.md`.

### Ops

```bash
docker compose logs -f open-webui
docker compose pull && docker compose up -d

# renew certificates daily at 03:00
0 3 * * * cd ~/docker-compose && docker compose run --rm certbot renew && docker compose exec nginx nginx -s reload
```

## B: Azure Container Apps

Two scripts in `container-app/`, three modes: `auto` (default), `create`, `update`.

```bash
export PG_ADMIN_USER="myadmin" PG_ADMIN_PASSWORD="..."   # required
bash container-app/deploy-openwebui.sh

export XRAY_UUID="$(uuidgen)"                            # required
bash container-app/deploy-xray.sh
```

| Script | Creates | Required env |
|---|---|---|
| `deploy-openwebui.sh` | Apps env, PostgreSQL Flexible Server (B1ms), storage + file share, Open WebUI (1 CPU / 2 Gi) | `PG_ADMIN_USER`, `PG_ADMIN_PASSWORD` |
| `deploy-xray.sh` | Apps env, Xray app (0.25 CPU / 0.5 Gi) | `XRAY_UUID` |

`RESOURCE_GROUP`, `LOCATION`, `APP_NAME`, `WS_PATH` and friends are optional overrides — see `container-app/README.md`. Container Apps expose **TCP only**.

## C: VM + sing-box (Hysteria2, UDP/443)

One Standard_B1s running sing-box with Hysteria2, for ISPs that throttle each TCP flow to a few tens of KB/s. Measured 78–94 Mbps on a single stream where direct TCP to the same region gave 20–33 KB/s.

```bash
sed -e "s|__SERVER_NAME__|$FQDN|g" \
    -e "s|__HY2_PASSWORD__|$HY2_PASSWORD|g" \
    azure-hy2-node/cloud-init.yaml > /tmp/ci.yaml
```

Full deploy command, verification and cost: `azure-hy2-node/README.md`.

## Comparison

| | A: VM + Compose | B: Container Apps | C: Hysteria2 VM |
|---|---|---|---|
| Infra | you manage the VM | fully managed | you manage the VM |
| TLS | Let's Encrypt (Certbot) | built-in | self-signed (`insecure`) |
| UDP ingress | — | ✗ TCP only | ✓ |
| Cost (japaneast) | VM price | pay-per-use | ≈ $17/mo |
| Best for | full control | fast setup, low ops | bypassing TCP throttling |
