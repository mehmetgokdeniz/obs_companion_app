# OBS Companion + Self-Hosted OBS API

**[English](./README.md)** · **[Türkçe](./README.tr.md)**

[![CI](https://github.com/mehmetgokdeniz/obs_companion_app/actions/workflows/ci.yml/badge.svg)](https://github.com/mehmetgokdeniz/obs_companion_app/actions/workflows/ci.yml)

A multi-part solution for fetching Muş Alparslan University OBS data (grades, class schedule, and attendance) **without ever seeing a login screen**:

1. **`supabase/`** — Live API. Edge Functions (TypeScript) sign into OBS on your behalf (solving the CAPTCHA with pure-JS OCR and falling back to a manual flow in the app if needed), keep the session alive, and serve data as JSON. `pg_cron` invokes the worker every 15 minutes (keep-alive + heartbeat).
2. **`packages/obs_core/`** — Core OBS scraper and parser (pure Dart). Used by local tools and the legacy server; mirrors the TypeScript port in `supabase/functions/_shared/`.
3. **Flutter app** — Never connects to OBS directly; communicates with your API using a Bearer token. Enter the URL + token once on the setup screen and skip login screens afterward.
4. **`server/`** — Legacy Dart server (reference only). Designed for VM hosting and no longer used for deployment after the Supabase migration.

Other apps can consume the exact same API: a single Bearer token and a single set of JSON endpoints.

## Architecture

```text
Flutter app        ──┐
Other clients      ──┼── GET /status, /all, /captcha (Bearer token)
                     │         │
                     │         ▼
                     │   Supabase Edge Functions (status, all, captcha)
                     │         │  ├─ Postgres: session_state, snapshot,
                     │         │  │            captcha_challenge, heartbeat
                     │         │  └─ _shared: obs_client + parser + OCR
                     │         │
                     │   pg_cron (*/15) ──► worker: keep-alive + scrape ──► OBS
                     │
                     └─ local cache (offline launch)
```

## API Endpoints

| Endpoint | Auth | Description |
| :--- | :--- | :--- |
| `GET /status` | Bearer | Session/cache status (+ `lastWorkerAt`) |
| `GET /all` | Bearer | Grades + schedule + attendance in a single request |
| `GET /captcha` | Bearer | Fresh CAPTCHA image (manual fallback flow only) |
| `POST /captcha` | Bearer | Submits a manual CAPTCHA answer (`{"code": "70"}`) |
| `worker` | Supabase JWT | `pg_cron` target (not called by clients) |

`/all` caches responses with a 5-minute TTL; `?refresh=1` bypasses the cache. When a fresh snapshot exists, responses return immediately from Postgres; otherwise data is scraped from OBS.

Example:

```bash
curl -H "Authorization: Bearer $API_TOKEN" \
  "https://<REF>.supabase.co/functions/v1/all"
```

```json
{
  "studentName": "Ayşe Yılmaz",
  "fetchedAt": "2026-10-09T10:00:00.000",
  "courses": [{"code": "BIL101", "name": "...", "midtermGrade": 85, "...": "..."}],
  "schedule": [{"courseCode": "BIL101", "day": "Pazartesi", "...": "..."}],
  "attendance": [{"courseCode": "BIL101", "absentHours": 6, "totalHours": 30, "...": "..."}]
}
```

## Running Locally (Legacy Dart Server)

```bash
cd server
copy .env.example .env      # fill in API_TOKEN, OBS_USERNAME, OBS_PASSWORD
dart pub get
dart run bin/server.dart
```

> The server exits with code **78 (`EX_CONFIG`)** if `API_TOKEN` is missing.

The session is persisted to `server/data/session.json` after the first login so it survives restarts. As long as the randomized homepage ping (every 10–15 min) extends the sliding session timeout, re-login is rarely needed.

### When Do You See a CAPTCHA?

- **Normal operation:** Never. The worker keeps the session alive every 15 minutes and silently re-authenticates via pure-JS OCR if it expires.
- **OCR failure** (`OCR_ENABLED=false` or low-confidence read): The API returns `needsManualCaptcha: true`. The app shows a yellow **"Security code required to refresh session"** banner with a **Solve** button that opens a dialog displaying the image; enter the sum of the digits to sign back in and refresh data.

> OCR never guesses: low-confidence reads return `null` and trigger the manual flow (a wrong answer is worse than none). Templates are generated from real samples (`supabase/tools/build_templates.ts`), achieving **0 false positives** in leave-one-out (LOO) evaluation.

## Tests

```bash
deno test --config supabase/deno.json --allow-read supabase/tests   # parser port + expression + OCR (20 tests)
cd packages/obs_core && dart test   # parser + model + scheduler
cd server && dart test              # legacy server: auth, endpoints, cache, rate-limit
flutter test                        # API client + captcha flow
flutter analyze && (cd server && dart analyze) && (cd packages/obs_core && dart analyze)
```

`packages/obs_core/test/login_flow_test.dart` runs live tests against the real OBS server; run it separately via `dart test test/login_flow_test.dart`.

### Diagnostic Tools (`server/tool/`)

If OBS HTML changes, use these tools to inspect output and adjust parsers:

```bash
cd server
dart run tool/dump_pages.dart                       # download raw HTML for all pages with active session
dart run tool/verify_parsers.dart                   # verify parsers against downloaded HTML
dart run tool/dump_period.dart 20251                # fetch grades for a previous term
dart run tool/admin_e2e.dart <base> <token> fetch   # download manual captcha image
dart run tool/admin_e2e.dart <base> <token> post 70 # submit captcha form answer
```

Output is written to `%TEMP%\obs_pages`. `verify_parsers` lists each course with code, name, midterm/final/letter grades, and attendance ratios so you can compare directly against OBS.

## Deployment

### Option S — Supabase (Recommended: Serverless, No VM Required)

The entire system runs serverless: scraping, keep-alive, and API all live on Supabase. The Free plan requires **no credit card** (2 projects, 500 MB DB).

> **Pause risk:** Free projects pause after ~7 days of low database activity. The `*/15` cron job's heartbeat write prevents this; if you ever receive a warning email, go to Dashboard → **Resume project** (data is preserved and restores cleanly).

**1) Account + Project**

1. Open [supabase.com/dashboard](https://supabase.com/dashboard) → sign in with GitHub/email → **New project** → choose a region (e.g., `eu-central-1`) → save your DB password.
2. Under **Project Settings → API**, copy your `Project ref`, `anon key`, and `service_role key`.

**2) CLI + Link**

```bash
npm i -g supabase
supabase login                      # authorize in browser
supabase link --project-ref <REF>
```

**2b) OBS Access Relay (Cloudflare Worker — Required)**

> **Important:** OBS (`obs.alparslan.edu.tr`) resets TCP connections from datacenter IPs, so Supabase cannot reach it directly. The proven workaround is a transparent Cloudflare Worker relay (free tier, never sleeps, 100k requests/day; routes via the nearest POP to `.tr` origins).

```bash
npx wrangler login      # sign in with GitHub, no card required
npx wrangler deploy tools/obs-relay/worker.js --name obs-relay
# output: https://obs-relay.<your-username>.workers.dev
```

*(Dashboard alternative: Workers & Pages → Create → Hello World → **Edit code** → paste `tools/obs-relay/worker.js` → Deploy.)*

**3) Schema + Secrets + Functions**

```bash
supabase db push                    # supabase/migrations/0001_init.sql

supabase secrets set \
  API_TOKEN=<32+ random chars> \
  OBS_USERNAME=<student ID> \
  OBS_PASSWORD=<password> \
  OBS_BASE_URL=https://obs-relay.<your-username>.workers.dev \
  OCR_ENABLED=true

supabase functions deploy status  --no-verify-jwt
supabase functions deploy all     --no-verify-jwt
supabase functions deploy captcha --no-verify-jwt
supabase functions deploy worker            # keep JWT verification enabled
```

- `API_TOKEN` is the bearer token entered on the app's setup screen.
- Setting `OCR_ENABLED=false` disables automatic OCR and forces the manual flow on refresh (useful for testing).
- Shared modules under `supabase/functions/_shared/` are bundled automatically on deploy.

**4) Cron (Keep-Alive + Heartbeat)**

Fill in `<REF>` and `<ANON_KEY>` in `supabase/migrations/0002_cron.sql` and apply with `supabase db push`, or run the SQL directly in Dashboard → **SQL Editor**:

```sql
create extension if not exists pg_cron;
create extension if not exists pg_net;

select cron.schedule('obs-worker', '*/15 * * * *', $$
  select net.http_post(
    url := 'https://<REF>.supabase.co/functions/v1/worker',
    headers := '{"Content-Type": "application/json",
                "Authorization": "Bearer <ANON_KEY>"}'::jsonb,
    body := '{}',
    timeout_milliseconds := 30000
  );
$$);
```

**5) Verification**

```bash
BASE="https://mqfnecoswcobbwlecmlf.supabase.co/functions/v1"   # replace <REF> with your own project
curl -s $BASE/status                                           # 401 (without token)
curl -s -H "Authorization: Bearer $API_TOKEN" $BASE/status
# {"sessionAlive":true,"needsManualCaptcha":false,...}

supabase functions invoke worker                               # keep-alive + scrape
# should return data; if session expired, needsManualCaptcha: true is returned
```

On first run (or whenever OCR fails), `/captcha` returns the image; the answer is the **result of the expression** shown (e.g., `29+5=?` → `34`). Calling `POST /captcha {"code":"34"}` returns `{"success":true}`, after which `/all` returns fresh data.

Confirm `obs-worker` appears under Dashboard → **Database → Cron Jobs** and that **Table Editor → heartbeat** updates after 15 minutes.

**6) Connect the App**

- API Base URL: `https://<REF>.supabase.co/functions/v1`
- Token: `API_TOKEN`

> Free-tier Edge Function limits: 150s wall-clock, 256 MB memory, 2s CPU per request (excluding I/O). Scraping stays within budget; if a timeout occurs, the previous snapshot is preserved and the next request retries.

### Legacy — Dart Server (VM Options, No Longer Used)

The options below deploy the `server/` Docker image and are no longer needed after the Supabase migration. They remain for local development and reference.

#### Option A — Oracle Cloud Always Free VM (Never Sleeps)

Because the VM stays awake, session keep-alive never stops and CAPTCHAs are rarely required.

**1) Provision VM in OCI Console** (Always Free: `VM.Standard.E2.1.Micro`, Ubuntu 22.04/24.04, ~4 GB disk). Add **Ingress Rules** in the Security List:

| Port | Source |
| :--- | :--- |
| 22 | `0.0.0.0/0` |
| 80 | `0.0.0.0/0` |
| 443 | `0.0.0.0/0` |
| 8080 | `0.0.0.0/0` (only if no domain is used) |

**2) On the VM (Ubuntu):**

```bash
sudo apt-get update
sudo apt-get install -y git docker.io nginx
git clone <repo> && cd obs_companion_app

cp server/.env.example server/.env   # API_TOKEN / OBS_USERNAME / OBS_PASSWORD
chmod 600 server/.env

# NOTE: Build context must be the repo ROOT; Dockerfile copies packages/obs_core.
docker build -f server/Dockerfile -t obs-api .
docker run -d --name obs-api --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -v "$PWD/server/data:/app/data" -v "$PWD/server/.env:/app/.env:ro" \
  obs-api

curl -s http://127.0.0.1:8080/health   # expect {"status":"ok",...}
```

> Persistent storage (`/app/data`) is required so `session.json` survives restarts without re-authenticating to OBS.

**3) Connection URL**

- **With a domain (recommended):** Put Nginx + Let's Encrypt in front and enter `https://api.example.com` in the app.
- **Without a domain:** Replace `-p 127.0.0.1:8080:8080` with `-p 8080:8080` and use `http://<VM-IP>:8080`. The app allows `http://` for IP literals. **This path is unencrypted** (token and grades travel in plaintext) — use only for testing.

Configure Nginx with Let's Encrypt (or use Caddy):

```nginx
server {
  server_name api.example.com;
  location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

```bash
sudo apt-get install -y certbot python3-certbot-nginx
sudo certbot --nginx -d api.example.com
```

> The `X-Forwarded-For` header is required so rate limiting identifies client IPs accurately.

#### Option B — Render (Free Tier, Sleeps)

`server/Dockerfile` is ready to use. On Render: **New → Web Service** → connect repo:

- **Runtime**: Docker
- **Dockerfile Path**: `server/Dockerfile`
- **Environment**: `API_TOKEN`, `OBS_USERNAME`, `OBS_PASSWORD`

> Persistent disks on Render require a **paid plan**. On the free tier, `session.json` is wiped on restart and the instance **sleeps after 15 minutes** (~50s cold start), so Option A/C is preferred for persistent sessions.

When the free-tier instance wakes up without a session cookie, it silently retries via OCR and falls back to `/admin/captcha` if OCR fails.

#### Option C — Google Cloud Always-Free VM (Never Sleeps, 30 GB Disk)

Always-free allowance (per Google's official free-tier page, 2026-10-07):

- 1 non-preemptible **`e2-micro`** (1 GB RAM) in `us-west1`, `us-central1`, or `us-east1` — runs 24/7 within the monthly hours quota.
- **30 GB** standard persistent disk.
- **1 GB/month** egress (polling ~15 KB every 10–15 min uses **~65 MB/month**).

> Regions are US-only; requesting OBS from a US IP may increase CAPTCHA frequency.

**1) Create VM in Console** (requires billing account, ~$0–1 temporary hold):

```bash
gcloud compute instances create obs-api \
  --machine-type=e2-micro --zone=us-central1-a \
  --image-family=ubuntu-2204-lts --image-project=ubuntu-os-cloud \
  --boot-disk-size=10GB --tags=obs-api

gcloud compute firewall-rules create allow-obs-8080 \
  --allow=tcp:8080 --source-ranges=0.0.0.0/0 --target-tags=obs-api
```

**2) Budget alert** (recommended): Console → **Billing → Budgets & alerts → Create budget**, threshold **$1**.

**3) Build image in Cloud Shell** (since 1 GB RAM cannot build locally; `cloudbuild.yaml` uses free Cloud Build quota of 2,500 min/month):

```bash
git clone https://github.com/mehmetgokdeniz/obs_companion_app.git && cd obs_companion_app
gcloud services enable cloudbuild.googleapis.com artifactregistry.googleapis.com
gcloud artifacts repositories create obs-api --repository-format=docker --location=us-central1
gcloud builds submit

# Grant the VM's default service account permission to pull images
# (without this, `docker pull` returns 403 on the VM)
gcloud artifacts repositories add-iam-policy-binding obs-api \
  --location=us-central1 \
  --member="serviceAccount:$(gcloud config get-value project)-compute@developer.gserviceaccount.com" \
  --role=roles/artifactregistry.reader
```

**4) On the VM** (`gcloud compute ssh obs-api --zone=us-central1-a`):

```bash
# Add 2 GB swap to prevent OOM kills during dart/tesseract execution on 1 GB RAM
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

curl -fsSL https://get.docker.com | sh

mkdir -p ~/obs-data
cat > ~/obs-data/.env <<'EOF'
API_TOKEN=<32+ random chars>
OBS_USERNAME=<student ID>
OBS_PASSWORD=<password>
EOF
chmod 600 ~/obs-data/.env

gcloud auth configure-docker us-central1-docker.pkg.dev

docker pull us-central1-docker.pkg.dev/<PROJECT>/obs-api/obs-api:latest
docker run -d --name obs-api --restart unless-stopped \
  -p 8080:8080 \
  -v "$HOME/obs-data:/app/data" \
  -v "$HOME/obs-data/.env:/app/.env:ro" \
  us-central1-docker.pkg.dev/<PROJECT>/obs-api/obs-api:latest

curl -s http://127.0.0.1:8080/health     # expect {"status":"ok",...}
```

Retrieve the VM IP:

```bash
gcloud compute instances describe obs-api --zone=us-central1-a \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)'
```

Enter **`http://<VM-IP>:8080`** in the app (or front with Nginx + Let's Encrypt for HTTPS as in Option A).

### Security Notes

- If `API_TOKEN` leaks, grades can be read — use HTTPS and never share your token. Supabase functions set `verify_jwt=false` and enforce their own Bearer check.
- `service_role key` lives only in Edge Function secrets and is never bundled in clients. `anon key` is public (used only by the cron request).
- `.env` and `server/data/` are excluded from Git via `.gitignore`.
- The API rate-limits to 60 requests/min per IP (returning `429`; best-effort since isolate memory is not shared — `API_TOKEN` is the primary boundary).

## Connecting the App

1. Open the app → the **Setup** screen appears.
2. Enter the API URL (`https://<REF>.supabase.co/functions/v1`) and `API_TOKEN`, then tap **Connect**.
3. Grades, schedule, and attendance load immediately with no OBS login screen.
4. If the yellow security code banner appears, tap **Solve** and submit the answer to refresh the session.
5. The logout icon clears only the local app configuration (not the server session).
