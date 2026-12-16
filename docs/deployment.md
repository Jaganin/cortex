# Deployment Guide

## Prerequisites

- Cortex server (Ubuntu 24.04) with public internet access
- DuckDNS account with token for `jaganin.duckdns.org`
- Ports 80 and 443 forwarded on the Freebox/Synology to Cortex (`192.168.1.120`)

## 1. Port forwarding

On the **Freebox** (or Synology if it's the NAT entry point), add:

| Protocol | External port | Internal IP     | Internal port |
|----------|--------------|-----------------|---------------|
| TCP      | 80           | 192.168.1.120   | 80            |
| TCP      | 443          | 192.168.1.120   | 443           |

## 2. Deploy on Cortex

```bash
# Clone and bootstrap (as root)
git clone https://github.com/Jaganin/cortex.git /opt/cortex-internet
cd /opt/cortex-internet
bash scripts/install.sh
```

The script stops if `.env` is missing. Fill it in:

```bash
nano /opt/cortex-internet/.env
```

Required values:
```bash
DUCKDNS_TOKEN=<your token from duckdns.org>
AUTHELIA_JWT_SECRET=$(openssl rand -hex 32)
AUTHELIA_SESSION_SECRET=$(openssl rand -hex 32)
AUTHELIA_STORAGE_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

Également requis pour AutoClaude (voir « AutoClaude — secret de proxy » plus bas) :
```bash
AUTOCLAUDE_PROXY_AUTH_SECRET=$(openssl rand -hex 32)
```

## 3. Create Authelia user password

```bash
docker run --rm authelia/authelia:latest \
  authelia crypto hash generate argon2 --password 'yourpassword'
```

Copy the `$argon2id$...` hash into `authelia/users_database.yml`, field `password`.

## 4. Set up Authelia TOTP

First start:
```bash
cd /opt/cortex-internet
docker compose up -d
```

Open `https://auth.jaganin.duckdns.org`, log in, and enroll your TOTP device (Google Authenticator / Bitwarden / etc.).

## 5. DuckDNS auto-update (cron)

```bash
chmod +x /opt/cortex-internet/scripts/update-duckdns.sh

# Add to crontab
crontab -e
# Add:
*/5 * * * * /opt/cortex-internet/scripts/update-duckdns.sh >> /var/log/duckdns.log 2>&1
```

## 6. Verify

```bash
# Check all containers are running
docker compose ps

# Check Traefik logs
docker compose logs traefik -f

# Test HTTPS
curl -I https://auth.jaganin.duckdns.org
```

## Additional services

### leboncoin-mcp

MCP server ([wydii/leboncoin-mcp](https://github.com/wydii/leboncoin-mcp)) exposing Leboncoin search to AI assistants. Built as a Docker image from the upstream source (not vendored in this repo — cloned once, gitignored):

```bash
cd /opt/cortex-internet
git clone https://github.com/wydii/leboncoin-mcp.git lbc-mcp
docker compose up -d --build leboncoin-mcp
```

The `dockerfile_inline` in `docker-compose.yml` builds the image directly from `./lbc-mcp` (requirements.txt + server.py). No host port is published — it's reached by Traefik over the `proxy` Docker network only.

Exposed at `https://leboncoin.jaganin.duckdns.org` via Docker labels (`docker-compose.yml`, Traefik's Docker provider), protected by **Traefik Basic Auth** (not Authelia — MCP clients connect over SSE and can't complete Authelia's interactive TOTP login).

Credentials file (gitignored, generate on Cortex):
```bash
mkdir -p /opt/cortex-internet/traefik/secrets
docker run --rm httpd:2.4-alpine htpasswd -nbB <user> '<password>' \
  > /opt/cortex-internet/traefik/secrets/leboncoin-mcp.htpasswd
docker compose up -d traefik   # recreate to pick up the new secrets volume mount
```

The Dockerfile overrides upstream's CLI (`server.py --sse`, legacy transport) and instead calls
`server.mcp.run(transport='http', ...)` directly — modern **streamable-http** transport, served at `/mcp` (not `/sse`).

Client config example (MCP client with streamable-http transport + Basic Auth in the URL or an `Authorization: Basic` header):
```
https://<user>:<password>@leboncoin.jaganin.duckdns.org/mcp
```

To update after an upstream change:
```bash
cd /opt/cortex-internet/lbc-mcp && git pull
cd /opt/cortex-internet && docker compose up -d --build leboncoin-mcp
```

### AutoClaude — secret de proxy

Traefik ajoute l'en-tête `X-Proxy-Auth` sur les requêtes vers
`https://autoclaude.jaganin.duckdns.org` validées par Authelia. L'orchestrateur s'en sert
pour vérifier qu'une requête est bien passée par Authelia, car ses ports `8000` et `3001`
sont aussi joignables directement sur l'hôte. Sur les routes qui contournent Authelia
(widget, `/api/credentials`, `/mcp`, `/api/attachments/`), Traefik supprime
`X-Proxy-Auth` et les en-têtes `Remote-*` envoyés par le client. Détails dans
`docs/services.md`.

1. Générer le secret :
   ```bash
   openssl rand -hex 32
   ```
2. Le renseigner dans `/opt/cortex-internet/.env` :
   ```bash
   AUTOCLAUDE_PROXY_AUTH_SECRET=<valeur générée>
   ```
3. Renseigner **exactement la même valeur** dans `PROXY_AUTH_SECRET` du `.env` de
   l'orchestrateur AutoClaude, puis redémarrer l'orchestrateur.
4. Recréer Traefik pour qu'il lise la nouvelle variable (le templating
   `{{ env "..." }}` est évalué au chargement de la config dynamique) :
   ```bash
   docker compose up -d traefik
   ```

Le secret n'est jamais versionné : il vit uniquement dans les deux `.env` (gitignorés).
Cette configuration doit être en place, avec le secret renseigné des deux côtés,
**avant** de déployer côté AutoClaude le contrôle de `X-Proxy-Auth`
(Jaganin/AutoClaude#414), qui s'active sans phase de transition.

## Updates

```bash
cd /opt/cortex-internet
git pull
docker compose pull
docker compose up -d
```

## Traefik v3.8.2 upgrade

Run these steps on Cortex with Docker access. Keep the backup outside the checkout and
retain it until routing and certificate renewal have been checked. The release's
[v3 migration notes](https://doc.traefik.io/traefik/migrate/v3/) were reviewed for
the Docker and file providers, routing, TLS, and ACME. The current configuration uses
neither `clientAuth.caFiles` nor `rootCAs`, which have stricter failure behavior in
v3.8.1. The Docker provider's minimum API version is 1.40; confirm the host still
meets it before upgrading. No configuration change is required for the existing
DuckDNS DNS challenge or `Host` rules.

### Before changing the running container

```bash
cd /opt/cortex-internet
docker version
docker inspect traefik --format 'running image: {{.Config.Image}} ({{.Image}})'
docker compose ps traefik
docker compose logs --tail 100 traefik
openssl s_client -connect auth.jaganin.duckdns.org:443 \
  -servername auth.jaganin.duckdns.org </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -ext subjectAltName
openssl s_client -connect preview.mycgp.jaganin.duckdns.org:443 \
  -servername preview.mycgp.jaganin.duckdns.org </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -ext subjectAltName
```

Record the image and certificate details. Stop if the Docker provider already reports
errors, the certificates are invalid, or the running image differs unexpectedly from
the version you intend to replace.

Back up the active configuration, including local secrets, and the **actual mounted
volume** (its Compose project prefix can vary). Treat the backup as sensitive because
`acme.json`, `.env`, and `traefik/secrets/` contain credentials and private keys.

```bash
umask 077
backup_dir="/var/backups/cortex-traefik-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$backup_dir"
cert_volume="$(docker inspect traefik --format '{{range .Mounts}}{{if eq .Destination "/etc/traefik/certs"}}{{.Name}}{{end}}{{end}}')"
test -n "$cert_volume"
tar -czf "$backup_dir/config.tar.gz" docker-compose.yml traefik .env
docker run --rm -v "$cert_volume:/certs:ro" -v "$backup_dir:/backup" \
  alpine:3.20 tar -C /certs -czf /backup/traefik-certs.tar.gz .
tar -tzf "$backup_dir/config.tar.gz" | grep -Fx 'docker-compose.yml'
tar -tzf "$backup_dir/config.tar.gz" | grep -Fx 'traefik/traefik.yml'
tar -tzf "$backup_dir/traefik-certs.tar.gz" | grep -Fx './acme.json'
mkdir "$backup_dir/restore-check"
tar -xzf "$backup_dir/config.tar.gz" -C "$backup_dir/restore-check"
test -s "$backup_dir/restore-check/traefik/traefik.yml"
docker run --rm -v "$backup_dir:/backup" alpine:3.20 sh -c \
  'mkdir /restore && tar -xzf /backup/traefik-certs.tar.gz -C /restore && test -s /restore/acme.json'
rm -r "$backup_dir/restore-check"
```

All archive checks must succeed. Keep the `backup_dir` path and `cert_volume` value
for rollback.

### Deploy and verify

After human review and merge, update the checkout, then recreate **only** Traefik:

```bash
git pull
docker compose config --quiet
docker compose pull traefik
docker compose up -d --no-deps traefik
docker inspect traefik --format 'running image: {{.Config.Image}} ({{.Image}}); restarts: {{.RestartCount}}; status: {{.State.Status}}'
docker compose ps
docker compose logs --since 10m traefik
```

Confirm `traefik:v3.8.2` is running without a restart loop, `unhealthy` containers,
provider errors, or ACME errors. Check an HTTP-to-HTTPS redirect, a public route
(`auth.jaganin.duckdns.org`), an Authelia-protected file-provider route
(`traefik.jaganin.duckdns.org`), and the Docker-provider route
(`leboncoin.jaganin.duckdns.org`, which should require Basic Auth). Verify the
public and preview wildcard certificates, their expiry and SANs, and subsequent ACME
renewal in the logs. A successful response from one route alone does not validate
both providers.

### Roll back if routing or renewal fails

Restore the previous Compose configuration from the verified backup; its image tag
was `traefik:v3.6`. If ACME data was changed or damaged, stop Traefik before restoring
the certificate volume. Use the same `backup_dir` and `cert_volume` values recorded
above:

```bash
cd /opt/cortex-internet
docker compose stop traefik
tar -xzf "$backup_dir/config.tar.gz" docker-compose.yml traefik
# Only if ACME data needs restoration:
docker run --rm -v "$cert_volume:/certs" -v "$backup_dir:/backup:ro" \
  alpine:3.20 sh -c 'cd /certs && tar -xzf /backup/traefik-certs.tar.gz'
docker compose up -d --no-deps traefik
docker compose ps traefik
docker compose logs --tail 100 traefik
```

Recheck the public and protected routes and the certificate after rollback.
