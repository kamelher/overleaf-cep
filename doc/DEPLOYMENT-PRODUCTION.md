# Production Deployment Guide (CE+ stack)

Deploys the verified `ext-ce` stack — Overleaf Community Edition Plus
(LLM, git-bridge, template gallery, instance stats, project inspection,
linked-url-proxy) — to a production server that already runs
**Docker Engine 29.x** with **Docker Compose v5.x** installed. No sandboxed
compiles: all TeX runs locally inside the `sharelatex` container against the
TeX Live baked into the image.

Verified reference: built and run on Docker 29.10.2 / Compose v5.8.1,
branch `ext-ce`, commit `28a143e2b8`.

## 1. Requirements

| Item | Value |
|---|---|
| CPU arch | Same as the build machine, **or** build on the server (recommended — see below) |
| RAM | 8 GB minimum for the server (compiles are memory-hungry; 4 GB works but pdflatex on large projects may OOM) |
| Disk | ~10 GB free for images (base 1.5 GB + CE 1.3 GB + git-bridge 0.6 GB) plus headroom for documents |
| Docker | Engine 29.x, Compose plugin v5.x, BuildKit enabled (default) |
| Ports | 80 (or 443 behind TLS) reachable; nothing else exposed |

> **Architecture note:** the images are built natively for whatever
> architecture the server is. Do **not** `docker save`/`load` arm64 images to
> an x86_64 server (or vice versa) — build on the server instead. Building
> on the server is the supported path in this guide.

## 2. Push the branch

From your development machine:

```bash
git push origin ext-ce
```

## 3. Fetch the code on the server

```bash
# Pick a permanent location, e.g. /opt/overleaf
sudo -u <deploy-user> git clone -b ext-ce git@github.com:kamelher/overleaf-cep.git /opt/overleaf
cd /opt/overleaf
```

Use a non-root user that has access to the Docker socket
(`sudo usermod -aG docker <deploy-user>`), then re-login.

## 4. Build the images

Three images, in dependency order. Build from the repo root.

```bash
# 1) Base image (Ubuntu + TeX Live + system deps). ~10–30 min, mostly apt.
docker build -f server-ce/Dockerfile-base \
  -t sharelatex/sharelatex-base:ext-ce .

# 2) CE+ web image (yarn install + app source + nginx config).
#    The yarn layer uses build cache mounts, so rebuilds after a
#    template/config change are fast.
docker build -f server-ce/Dockerfile \
  --build-arg OVERLEAF_BASE_TAG=sharelatex/sharelatex-base:ext-ce \
  -t sharelatex/sharelatex:ext-ce .

# 3) Git bridge (Maven + JDK 21 build stage → slim JRE 21 runtime).
docker build -f services/git-bridge/Dockerfile \
  -t overleaf-git-bridge:ext-ce services/git-bridge
```

First builds total roughly 30–60 min (Maven and yarn downloads dominate).
Rebuilds after source changes are incremental.

## 5. Configure `docker-compose.yml`

The repo's `docker-compose.yml` is the verified production-ready file
(CE+ flags, git-bridge service, `V1_HISTORY_URL` fix, `location /api/`
already baked into the nginx template). Edit **only** these settings:

```yaml
    ports:
      - "80:80"            # serve on 80 (change to 8080:80 for a test box)

    environment:
      OVERLEAF_SITE_URL: http://your-production-host      # MUST match the URL users type
      ADMIN_EMAIL: you@your-domain.com                    # first registration with this email becomes admin
      OVERLEAF_INVITE_TOKEN_SECRET: "<generate a new one>"
```

Generate a fresh invite token secret (do **not** reuse the development one):

```bash
openssl rand -base64 32
```

Leave everything else as committed:

- `ENABLED_LINKED_FILE_TYPES`, template gallery, `INSTANCE_STATS_ENABLED`,
  `PROJECT_INSPECTION_ENABLED`, `LLM_ENABLED`
- `GIT_BRIDGE_ENABLED: "true"` and `V1_HISTORY_URL: http://sharelatex:3100/api`
  (the latter is **required** for git clone to work — it must point at the
  container name, not 127.0.0.1)

Volumes default to `~/sharelatex_data`, `~/mongo_data`, `~/redis_data`,
`~/git-bridge_data` in the deploy user's home directory. Move them to
e.g. `/var/lib/overleaf/` (edit the four `~/...` lines) if you prefer
system-managed paths.

## 6. Start the stack

```bash
cd /opt/overleaf
docker compose config -q          # sanity-check the file
docker compose up -d
```

First boot runs DB migrations and takes 1–2 minutes. Wait for mongo to be
healthy and the web to answer:

```bash
docker compose ps
curl -sf -o /dev/null -w '%{http_code}\n' http://localhost/login   # expect 200
```

Expected runit states inside `sharelatex`: all services `run:` **except**
`nextcloud-sync-overleaf` (no Nextcloud configured) and `sshd`, which are
intentionally `down:`.

## 7. Create the admin account & post-launch setup

1. Open `http://your-production-host` and register an account using the
   `ADMIN_EMAIL` value — it automatically has admin privileges.
2. **LLM provider:** `/admin/llm/settings` → choose provider, paste the API
   key. (The provider/key live in the database, not in env.)
3. Optional integrations (all commented out in compose, add if needed):
   - Zotero: `ZOTERO_API_KEY` + `ZOTERO_USER_ID`
   - Nextcloud sync: needs a Nextcloud server (`NEXTCLOUD_SYNC_*`)
   - LDAP/SAML/OIDC: standard Overleaf env vars

## 8. Verification checklist

Run all from the server (or from your machine for the URL-facing ones):

```bash
# 1. Login page
curl -sf -o /dev/null -w 'login: %{http_code}\n' http://localhost/login

# 2. Template gallery API (logged-in session cookie required; or check in browser: /templates)

# 3. Instance stats (admin): GET /admin/instance-stats → 200 in browser

# 4. Compile: create a test project, add a minimal main.tex, hit Compile
#    in the editor → should produce output.pdf.

# 5. Git bridge end-to-end:
#    a) In the UI, create a Personal Access Token (git-bridge section)
#    b) From any machine:
git clone http://git:<PASTE_PAT>@your-production-host/git/<project-id>.git
#    → must contain the project files (main.tex, binaries, …)
```

If step 5 fails with 401: the PAT or `GIT_BRIDGE_ENABLED` is wrong.
With 403: check `V1_HISTORY_URL` in compose (blob fetches) and that the
nginx config has `location /api/` (`docker exec sharelatex grep -n "location /api/" /etc/nginx/sites-enabled/overleaf.conf`).

## 9. TLS / reverse proxy

Overleaf itself serves plain HTTP. For production, put a TLS-terminating
reverse proxy in front (or use `8080:80` on a non-standard port internally).

**Caddy (simplest):**

```
your-production-host {
    reverse_proxy 127.0.0.1:80 {
        flush_interval -1     # required for websockets (collaborative editing)
    }
}
```

Then point `OVERLEAF_SITE_URL` at the https URL and set compose to
`8080:80` (Caddy proxies the internal port), recreate, and users use
`https://your-production-host`.

**nginx** minimum requirements: `proxy_http_version 1.1` plus
`Upgrade`/`Connection "upgrade"` headers (websockets) and a
`proxy_read_timeout` of at least 600s. The internal nginx template in
`server-ce/nginx/overleaf.conf.template` is a working reference.

## 10. Operations

### Logs

```bash
docker logs git-bridge                      # git-bridge (JSON lines)
docker exec sharelatex tail -n 100 /var/log/overleaf/web.log        # web process
docker exec sharelatex tail -n 100 /var/log/overleaf/web-api.log    # private API
docker exec sharelatex tail -n 100 /var/log/overleaf/clsi.log       # compiles
```

### Updating after a code change

```bash
cd /opt/overleaf
git pull --ff-only origin ext-ce

# Rebuild whatever changed:
docker build -f server-ce/Dockerfile-base -t sharelatex/sharelatex-base:ext-ce .        # only if Dockerfile-base / base deps changed
docker build -f server-ce/Dockerfile --build-arg OVERLEAF_BASE_TAG=sharelatex/sharelatex-base:ext-ce -t sharelatex/sharelatex:ext-ce .
docker build -f services/git-bridge/Dockerfile -t overleaf-git-bridge:ext-ce services/git-bridge

docker compose up -d --force-recreate sharelatex git-bridge
```

mongo/redis keep running; their volumes are untouched. Users get briefly
reconnected (websockets drop and re-establish automatically).

### Backups

Back up these four things (everything else is rebuildable):

```bash
# Mongo (users, projects, tokens, LLM settings, sessions)
docker exec mongo mongodump --archive=/backups/overleaf-mongo-$(date +%F).archive --db sharelatex

# Files + outputs + TeX caches
tar czf /backups/sharelatex_data-$(date +%F).tgz -C ~ sharelatex_data
# Optional (git clone history cache; safe to drop — repos re-clone on demand):
tar czf /backups/git-bridge_data-$(date +%F).tgz -C ~ git-bridge_data
# Optional (redis is a cache/session store; cold start is fine)
```

Restore: recreate the containers from the same compose file, stop
`sharelatex`, restore the files, `docker exec mongo mongorestore --archive=... --db sharelatex`.

### Resource monitoring

```bash
docker stats sharelatex git-bridge mongo redis
docker exec sharelatex df -h /var/lib/overleaf    # document storage
```

## 11. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Base image build fails on `apt-get update` | Plain-HTTP archive mirrors blocked — the committed `Dockerfile-base` already rewrites sources to HTTPS; don't revert that |
| `git clone` returns 401 | Bad/expired PAT, or `GIT_BRIDGE_ENABLED` missing in compose |
| `git clone` returns 403 | `V1_HISTORY_URL` not set to `http://sharelatex:3100/api`, or nginx image predates the `location /api/` fix — rebuild + recreate `sharelatex` |
| Compile → HTTP 500 / ECONNREFUSED `127.0.0.1:3013` | A `SANDBOXED_COMPILES=true` block crept back into compose — remove it (sandboxed compiles are Server-Pro-only; Stage A fix) |
| Login 500 with missing `analyticsId` | Only possible for hand-inserted Mongo user docs; real registrations are fine |
| OOM kills during pdflatex | Raise the server's available RAM; check `docker stats` while compiling |
| Templates page empty but 200 | Expected until someone publishes a template (`/templates` → "New template") |
| `swapStore: noop` warning in git-bridge logs | Harmless (filesystem persistence, not swap) |

## 12. What is intentionally NOT configured

- **Sandboxed compiles** — disabled by design (Pro-only feature); compiles run in-container, which is the same trust model as a classic self-hosted Overleaf.
- **Nextcloud sync** — commented out (no Nextcloud server).
- **Zotero** — linked file type enabled, credentials not set.
- **`sshd`** service in the image — `down:` by design; not needed.
