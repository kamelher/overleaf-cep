# Production Deployment Guide (CE+ stack)

Upgrades a **running Overleaf production instance** (Docker Engine 29.x /
Compose v5.x already installed, live user data in mongo + volumes) to the
verified `ext-ce` stack — Overleaf Community Edition Plus (LLM, git-bridge,
template gallery, instance stats, project inspection, linked-url-proxy).
No sandboxed compiles: TeX runs locally inside the `sharelatex` container
against the TeX Live baked into the image.

> **Golden rule: never touch the data until you have a verified backup and a
> working rollback plan.** The cutover itself (section 8) takes minutes;
> everything before it exists to make the cutover reversible.

Verified reference: built and run on Docker 29.10.2 / Compose v5.8.1,
branch `ext-ce`, commit `28a143e2b8`.

## 1. What changes, what stays

| Component | Action |
|---|---|
| `sharelatex` container | **Replaced** by the `sharelatex/sharelatex:ext-ce` image (same container name, same data volume) |
| `git-bridge` container | **New** (git clone support) |
| `mongo` container | **Kept** — same image tag, same replSet, same data directory |
| `redis` container | **Kept** — same image tag, same data directory |
| Data volumes (`sharelatex_data`, `mongo_data`, `redis_data`) | **Untouched** — new compose must point at the same paths |
| Env | Old values preserved; new CE+ flags added |
| TLS / reverse proxy | **Untouched** — it still points at the same host:port |

## 2. Inventory the live stack

Before building anything, record the current setup. Run on the production
server, where the live `docker-compose.yml` lives:

```bash
cd <current-overleaf-dir>
cp docker-compose.yml /root/compose-OLD-$(date +%F).yml   # keep the old file!

docker compose ps                                          # containers, ports, states
docker inspect mongo --format '{{.Image}} | cmd={{.Config.Cmd}}'
docker inspect redis --format '{{.Image}}'
docker inspect sharelatex --format '{{.Image}}'
docker inspect sharelatex --format '{{json .Mounts}}' | python3 -m json.tool   # volume paths
docker inspect sharelatex --format '{{.Config.Env}}' | tr ' ' '\n' | grep -E 'SITE_URL|INVITE_TOKEN|ADMIN|MONGO|REDIS'
docker network ls                                          # note the network name
```

Write down: the mongo image tag, the mongo `--replSet` argument (or "none" if
standalone), the exact volume paths, and `OVERLEAF_SITE_URL` +
`OVERLEAF_INVITE_TOKEN_SECRET`. The new compose must mirror all of these.

## 3. Full backup (do this first, verify it)

```bash
mkdir -p /root/backup-$(date +%F) && cd /root/backup-$(date +%F)

# 1) Mongo — users, projects, tokens, all of it
docker exec mongo mongodump --archive=/tmp/sharelatex.archive --gzip --db sharelatex
docker cp mongo:/tmp/sharelatex.archive ./sharelatex.archive   # pull it onto the host
docker exec mongo rm -f /tmp/sharelatex.archive
ls -lh sharelatex.archive    # must be >0 bytes

# 2) Document files, outputs, TeX caches
tar czf sharelatex_data.tgz -C <parent-of-~/sharelatex_data> sharelatex_data

# 3) redis (optional; it's a cache, but it's cheap)
tar czf redis_data.tgz -C <parent-of-~/redis_data> redis_data

# 4) Old compose file (done in section 2) and note the old image tags
docker images | grep sharelatex > images-OLD.txt
```

**The backup is not real until you can read it back.** Quick sanity check:

```bash
docker exec mongo mongosh --quiet sharelatex --eval '
  print("users:", db.users.countDocuments({}));
  print("projects:", db.projects.countDocuments({}));
'
# then eyeball the archive size against project count.
# Also record the old image's build date (used in section 4):
docker image inspect <old-sharelatex-image> --format '{{.Created}}'
```

## 4. Version compatibility check

The CE+ fork tracks a recent Community Edition (base image built
2026-08-27). Data migrations run **forward only**, at container start.

- Old production image **older or equal** to the fork's base → safe upgrade.
- If the live instance is somehow *newer* than the fork's base, **stop** —
  the new image would not understand the newer data. Check the live image
  tag and build date first:

  ```bash
  docker inspect sharelatex --format '{{.Image}}'
  docker image inspect <that-image> --format '{{.Created}}'
  ```

  Compare that date against the fork's base (≈ 2026-08-27).

Note for rollback planning: after the new image starts, it migrates the DB
forward. The *old* image then cannot start against the migrated DB, so the
real rollback is **restore the section-3 backup**, not "restart the old
container". Keep the old images and old compose file until the new stack is
proven (at least a full day).

## 5. Push the branch & fetch on the server

```bash
# on the dev machine
git push origin ext-ce

# on the server, permanent location e.g. /opt/overleaf (NOT the old dir)
sudo -u <deploy-user> git clone -b ext-ce git@github.com:kamelher/overleaf-cep.git /opt/overleaf
cd /opt/overleaf
```

## 6. Build the images (on the server)

Build on the server so the images match its CPU architecture. From
`/opt/overleaf`:

```bash
# 1) Base (Ubuntu + TeX Live). ~10–30 min.
docker build -f server-ce/Dockerfile-base \
  -t sharelatex/sharelatex-base:ext-ce .

# 2) CE+ web image. Fast on rebuilds (build cache).
docker build -f server-ce/Dockerfile \
  --build-arg OVERLEAF_BASE_TAG=sharelatex/sharelatex-base:ext-ce \
  -t sharelatex/sharelatex:ext-ce .

# 3) Git bridge (Maven build stage → JRE 21 runtime).
docker build -f services/git-bridge/Dockerfile \
  -t overleaf-git-bridge:ext-ce services/git-bridge
```

Total roughly 30–60 min on first run. **Do not `docker rmi` the old
`sharelatex` image yet** (rollback reference).

## 7. Configure the compose file for migration

The committed `docker-compose.yml` is the verified file. For a migration,
adapt it to match the live stack (values from section 2):

```yaml
    ports:
      - "80:80"                      # whatever the live site already uses

    environment:
      OVERLEAF_SITE_URL: <unchanged from old stack>
      OVERLEAF_MONGO_URL: mongodb://mongo/sharelatex
      OVERLEAF_REDIS_HOST: redis
      REDIS_HOST: redis
      OVERLEAF_INVITE_TOKEN_SECRET: "<copy the OLD secret>"   # keep old invite links working

      # --- new CE+ settings (keep as committed) ---
      OVERLEAF_TEMPLATE_GALLERY: "true"
      # Categories are space-separated (split on whitespace, not commas)
      OVERLEAF_TEMPLATE_CATEGORIES: "thesis slides"
      OVERLEAF_NON_ADMIN_CAN_PUBLISH_TEMPLATES: "true"
      INSTANCE_STATS_ENABLED: "true"
      INSTANCE_STATS_RETENTION_DAYS: "365"
      PROJECT_INSPECTION_ENABLED: "true"
      LLM_ENABLED: "true"
      LLM_WEB_FETCH_ENABLED: "true"
      GIT_BRIDGE_ENABLED: "true"
      V1_HISTORY_URL: http://sharelatex:3100/api   # REQUIRED for git clone
```

Match the `mongo` and `redis` services to the live ones:

- `mongo`: **same image tag** as live (e.g. `mongo:8.0`), same
  `command: "--replSet overleaf"` **if** the live mongo uses a replSet (if
  live is standalone, drop the `command` and the init-script mount), same
  data volume path, same `container_name: mongo`.
- `redis`: same image tag, same volume path, same `container_name: redis`.
- `sharelatex` volume: **same path** as the live bind mount, so the new
  container sees the existing files, outputs and TeX caches unchanged.

Do **not** change the mongo image tag in this cutover — mongo data files
are not downgradable, and changing the version in the same step would
destroy rollback-ability. Bump mongo separately, later, if desired.

- Use the **absolute** paths from the `.Mounts` output in section 2 — the
  old compose likely used relative paths (`./mongo_data`) resolved against
  the old directory.
- `GIT_BRIDGE_ALLOWED_CORS_ORIGINS`: set to the production site URL
  (e.g. `https://overleaf.example.com`), not `http://localhost:8080`.
- `ADMIN_EMAIL`: **not needed** for an upgrade — the existing admin
  account survives in mongo. Only set it for a fresh install (section 11).

Everything else stays as committed (the `location /api/v0/` nginx fix and
`GIT_BRIDGE_*` defaults are baked into the image; the git-bridge service
block and `~/git-bridge_data` volume are new and start empty — that's fine).

## 8. Cutover (short downtime, ~10 minutes)

```bash
# 1) Announce maintenance (if you have an out-of-band page), then:
cd <old-overleaf-dir>
docker compose down                      # removes old containers, KEEPS volumes
                                         # (do NOT add -v; that would delete the data)
                                         # ("stop" is not enough: the old
                                         # containers would still hold the
                                         # names mongo/redis/sharelatex)

cd /opt/overleaf
docker compose config -q                 # validate
docker compose up -d                     # new sharelatex + git-bridge;
                                         # mongo/redis containers recreated
                                         # on the SAME data volumes

# 2) Watch startup: DB migrations (900_run_web_migrations.sh) run here.
docker logs -f sharelatex 2>&1 | grep -iE 'ready|listen|error|migrat'
# mongo/redis must be Up and mongo healthy first — if not, sharelatex retries.

# 3) First boot takes 1–3 min. Poll:
curl -sf -o /dev/null -w '%{http_code}\n' http://localhost/login   # expect 200
```

Expected runit states in `sharelatex`: all `run:` **except**
`nextcloud-sync-overleaf` and `sshd` (intentionally `down:`).

**Verify before declaring success** (section 9). If anything fails: restore
from the section-3 backup (see section 10).

## 9. Post-cutover verification

Use the real admin account (users, passwords, sessions survived — the old
mongo data is untouched; websockets reconnect automatically).

1. **Log in** as a real user → project list intact.
2. **Open an existing project** → files present, editor loads.
3. **Compile** an existing project → `output.pdf` produced.
4. **Git bridge**: create a Personal Access Token (UI → git-bridge section), then
   `git clone https://git:<PAT>@<your-host>/git/<project-id>.git` (use the site
   URL scheme — `https` behind the TLS proxy) → files present.
5. **Admin**: `/admin/instance-stats`, `/admin/llm/settings` → 200.
6. **LLM provider**: in `/admin/llm/settings`, set provider + API key
   (stored in DB, not env).
7. Optional: Zotero (`ZOTERO_API_KEY`, `ZOTERO_USER_ID`), Nextcloud, LDAP.

Git-clone error codes: 401 = bad/expired PAT or `GIT_BRIDGE_ENABLED`
missing; 403 = `V1_HISTORY_URL` not `http://sharelatex:3100/api`, or the
nginx image predates the `location /api/v0/` fix (rebuild + recreate).

**Template gallery**: `/api/templates` and friends are served by the web
process, so nginx routes **only** `/api/v0/` (git-bridge's snapshot API) to
the private api process; a blanket `location /api/` to 3000 would break the
gallery (Express 404 → empty list). Categories are whitespace-separated —
`"thesis,slides"` would create a single bogus category.

## 10. Rollback

If the new `sharelatex` **never got past first boot** (no migrations ran),
the data is untouched — just `down` the new stack and `up` the old one
(steps 1 + 4). If it **did start**, the DB has been migrated forward and
you must restore the section-3 backup (steps 1–4):

1. Stop the new stack (do **not** add `-v`):
   ```bash
   cd /opt/overleaf && docker compose down
   ```
2. Restore the document data (old stack is stopped, so the path is free):
   ```bash
   tar xzf /root/backup-<date>/sharelatex_data.tgz -C <parent-of-the-data-dir>
   ```
3. Restore mongo — bring up **only** the old mongo first:
   ```bash
   cd <old-overleaf-dir>
   docker compose up -d mongo
   docker cp /root/backup-<date>/sharelatex.archive mongo:/tmp/
   docker exec mongo mongorestore --archive=/tmp/sharelatex.archive --gzip --db sharelatex --drop
   docker exec mongo rm -f /tmp/sharelatex.archive
   ```
4. Start the rest of the old stack (old images are still there):
   ```bash
   cd <old-overleaf-dir> && docker compose up -d
   ```
5. Verify the site works, and keep the ext-ce images for forensics.

If you skipped the backup in section 3, **do not roll back** without a
backup — work the problem forward on the new stack instead.

## 11. Fresh install (new server, no existing data)

If the target actually has no live data, skip sections 2–4 and 10 and:

1. Build the images (section 6), configure compose (section 7) with a fresh
   `OVERLEAF_INVITE_TOKEN_SECRET` (`openssl rand -base64 32`) and
   `ADMIN_EMAIL`.
2. `docker compose up -d`, wait for 200 on `/login`.
3. Register the admin (first registration with `ADMIN_EMAIL` is admin).
4. Run the verification checklist (section 9) with a test project.

## 12. TLS / reverse proxy

The live instance is presumably already behind TLS — leave that proxy as is;
the upstream port is unchanged. If you are setting one up fresh, the proxy
must pass websockets:

**Caddy:**

```
your-production-host {
    reverse_proxy 127.0.0.1:80 {
        flush_interval -1     # required for collaborative-editing websockets
    }
}
```

**nginx** minimum: `proxy_http_version 1.1` + `Upgrade`/`Connection
"upgrade"` headers + `proxy_read_timeout >= 600s` (the internal template in
`server-ce/nginx/overleaf.conf.template` is a working reference).
`OVERLEAF_SITE_URL` must equal the URL users type (it feeds git-clone URLs
and email links).

## 13. Operations

### Logs

```bash
docker logs git-bridge                                             # JSON lines
docker exec sharelatex tail -n 100 /var/log/overleaf/web.log       # web
docker exec sharelatex tail -n 100 /var/log/overleaf/web-api.log   # private API
docker exec sharelatex tail -n 100 /var/log/overleaf/clsi.log      # compiles
```

### Updating after a code change

```bash
cd /opt/overleaf && git pull --ff-only origin ext-ce
docker build -f server-ce/Dockerfile-base -t sharelatex/sharelatex-base:ext-ce .        # only if base changed
docker build -f server-ce/Dockerfile --build-arg OVERLEAF_BASE_TAG=sharelatex/sharelatex-base:ext-ce -t sharelatex/sharelatex:ext-ce .
docker build -f services/git-bridge/Dockerfile -t overleaf-git-bridge:ext-ce services/git-bridge
docker compose up -d --force-recreate sharelatex git-bridge       # mongo/redis keep running
```

### Backups (recurring)

```bash
docker exec mongo mongodump --archive=/backups/overleaf-mongo-$(date +%F).archive --gzip --db sharelatex
tar czf /backups/sharelatex_data-$(date +%F).tgz -C <parent> sharelatex_data
# optional: git-bridge_data (re-cloneable), redis_data (cache)
```

### Monitoring

```bash
docker stats sharelatex git-bridge mongo redis
docker exec sharelatex df -h /var/lib/overleaf
```

## 14. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Base image build fails on `apt-get update` | Plain-HTTP archive mirrors blocked — the committed `Dockerfile-base` rewrites sources to HTTPS; don't revert |
| After cutover, login fails / "connection refused" to mongo | New compose mongo service doesn't mirror the live one (replSet name, image tag, data path). Compare with section 2 notes |
| `git clone` 401 | Bad/expired PAT, or `GIT_BRIDGE_ENABLED` missing |
| `git clone` 403 | `V1_HISTORY_URL` not `http://sharelatex:3100/api`, or image predates the `location /api/v0/` nginx fix |
| Compile → 500 / ECONNREFUSED `127.0.0.1:3013` | A `SANDBOXED_COMPILES=true` block crept into compose — remove it (sandboxed compiles are Pro-only) |
| Old image won't start after a failed cutover | Expected: DB was migrated forward. Restore the backup (section 10) |
| OOM kills during pdflatex | Raise available RAM; watch `docker stats` while compiling |
| `/templates` empty but 200 | Expected until someone publishes a template |
| `swapStore: noop` in git-bridge logs | Harmless |

## 15. Intentionally NOT configured

- **Sandboxed compiles** — Pro-only; compiles run in-container (same trust
  model as classic self-hosted Overleaf).
- **Nextcloud sync** — commented out (no Nextcloud server).
- **Zotero** — linked file type enabled, credentials not set.
- **`sshd`** in the image — `down:` by design.
