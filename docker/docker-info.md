docker build --no-cache -t workshumon/aipoweredcommunity:latest . && docker push workshumon/aipoweredcommunity:latest

# Remove the nginx config
sudo rm /etc/nginx/sites-enabled/partners-aipowered
sudo rm /etc/nginx/sites-available/partners-aipowered

# Remove both SSL certs
sudo certbot delete --cert-name partner.aipoweredcommunity.pro
sudo certbot delete --cert-name partners.aipoweredcommunity.pro

# Test and reload nginx
sudo nginx -t && sudo systemctl reload nginx

---

# VPS Diagnostic Commands (404 / Reverse Proxy Issues)

## Check 1 — Is nginx installed/running?
```bash
sudo systemctl status nginx
```

## Check 2 — What's listening on ports 80 and 443?
```bash
sudo ss -tlnp | grep -E ':80|:443'
```

## Check 3 — Do the old nginx config files still exist?
```bash
ls -la /etc/nginx/sites-available/
ls -la /etc/nginx/sites-enabled/
```

## Check 4 — Verify specific config files
```bash
cat /etc/nginx/sites-available/aipoweredcommunity 2>/dev/null && echo "--- EXISTS ---" || echo "--- NOT FOUND ---"
cat /etc/nginx/sites-available/partners-aipowered 2>/dev/null && echo "--- EXISTS ---" || echo "--- NOT FOUND ---"
cat /etc/nginx/sites-enabled/partners-aipowered 2>/dev/null && echo "--- EXISTS ---" || echo "--- NOT FOUND ---"
```

## Check 5 — Test container directly (bypass reverse proxy)
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:7000/
```

## Check 6 — What's inside the container?
```bash
docker exec aipoweredcommunity ls /usr/share/nginx/html/
```

## Check 7 — Reverse proxy logs
```bash
sudo tail -50 /var/log/nginx/access.log
sudo tail -50 /var/log/nginx/error.log
```

---

# Rebuild & Deploy (After Code Changes)

```bash
# On dev machine — build and push
docker build --no-cache -t workshumon/aipoweredcommunity:latest .
docker push workshumon/aipoweredcommunity:latest

# On VPS — pull and restart
cd /root/docker/aipoweredcommunity/
docker compose pull
docker compose up -d
```

---

# Traefik Reverse Proxy (Dokploy)

Since ~June 2025, Dokploy installed Traefik which took over ports 80/443. Nginx is no longer running.

## Traefik config locations

| File | Purpose |
|---|---|
| `/etc/dokploy/traefik/traefik.yml` | Main Traefik config (entrypoints, cert resolver, providers) |
| `/etc/dokploy/traefik/dynamic/aipoweredcommunity.yml` | Route rules for AI Powered Community |
| `/etc/dokploy/traefik/dynamic/acme.json` | SSL certificates |

## Current Route Config

```bash
cat /etc/dokploy/traefik/dynamic/aipoweredcommunity.yml
```

Routes `aipoweredcommunity.pro` → `http://145.79.0.166:7000` (Docker container) with automatic Let's Encrypt SSL.

## Useful Traefik Commands

```bash
# List all routers
curl -s http://localhost:8080/api/http/routers | python3 -c "
import sys, json
data = json.load(sys.stdin)
for r in data:
    print(f'{r[\"name\"]:45s} {\", \".join(r.get(\"entryPoints\",[])):15s} -> {r.get(\"service\",\"?\")}  [{r.get(\"status\",\"?\")}]')
"

# View Traefik logs
docker logs dokploy-traefik --tail 50

# Check SSL cert
echo | openssl s_client -connect aipoweredcommunity.pro:443 -servername aipoweredcommunity.pro 2>/dev/null | openssl x509 -noout -issuer -subject -dates
```
