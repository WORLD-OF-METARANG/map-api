<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | b3038645b100 -->
<div dir="rtl" lang="ar-SA" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / map-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/map-api" />
  <meta itemprop="programmingLanguage" content="Node.js 22, Express 4.22.3, MySQL2 3.24.6, Axios 1.21.0, CORS 2.8.5, MySQL 8.4 LONGBLOB Cache, Docker Compose" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ar-SA" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**اللغات الرسمية (7/7):** [English](https://github.com/WORLD-OF-METARANG/map-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/map-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/map-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/map-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/map-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/map-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/map-api/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`3d-spatial-unity` · `REPO-026`):** بوابة HTTP لتخزين وتقديم بلاطات المتجهات (`.mvt`) وخطوط الخرائط (`.pbf`) على `api-map.metarang.com` لصالح `map-web` و`app-reactjs` و`web-nextjs` ضمن **عالم ميتارانغ (ميتافيرس رانغ)** (`18` ملفاً متتبَّعاً، `344` سطر شيفرة وإعداد، `12` رمزاً مفهرساً). مبنية على **Node.js 22** و**Express `4.22.3`** و**MySQL2 `3.24.6`** و**MySQL `8.4`** (جداول `tiles` و`fonts` من نوع `LONGBLOB` في `schema.sql`). **نتيجة تدقيق حرجة للسيادة غير المتصلة (`SEC-MA-01`):** رغم أن `.github/readme.md` يصف معمارية طموحة غير متصلة بنسبة 100% باستخدام Go وPostGIS وPMTiles حتى مستوى التكبير 20، فإن الشيفرة الفعلية في `index.js` (200 سطر) تجلب البلاطات والخطوط غير المخزنة مؤقتاً من CartoCDN الخارجي (`basemaps.cartocdn.com`) مما يسبب أخطاء HTTP `500` أثناء انقطاع الإنترنت الدولي.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / map-api` (بوابة تخزين مؤقت لبلاطات المتجهات وخطوط الخريطة الوطنية — Node.js 22 وMySQL 8.4)

بوابة HTTP لتخزين وتقديم بلاطات المتجهات (`.mvt`) وخطوط الخرائط (`.pbf`) على `api-map.metarang.com` لصالح `map-web` و`app-reactjs` و`web-nextjs` ضمن **عالم ميتارانغ (ميتافيرس رانغ)** (`18` ملفاً متتبَّعاً، `344` سطر شيفرة وإعداد، `12` رمزاً مفهرساً). مبنية على **Node.js 22** و**Express `4.22.3`** و**MySQL2 `3.24.6`** و**MySQL `8.4`** (جداول `tiles` و`fonts` من نوع `LONGBLOB` في `schema.sql`). **نتيجة تدقيق حرجة للسيادة غير المتصلة (`SEC-MA-01`):** رغم أن `.github/readme.md` يصف معمارية طموحة غير متصلة بنسبة 100% باستخدام Go وPostGIS وPMTiles حتى مستوى التكبير 20، فإن الشيفرة الفعلية في `index.js` (200 سطر) تجلب البلاطات والخطوط غير المخزنة مؤقتاً من CartoCDN الخارجي (`basemaps.cartocdn.com`) مما يسبب أخطاء HTTP `500` أثناء انقطاع الإنترنت الدولي.

> **إشعار الأمان والمستودع العام:** لا تقم أبداً بإيداع كلمات مرور قواعد البيانات الإنتاجية أو مفاتيح التوقيع أو ملفات `.env` السرية أو الرموز غير المشفرة في الفروع أو القضايا أو طلبات السحب العامة. أبلغ عن الثغرات بسرية وفق `SECURITY.md`.

---

## 1. الدور المعماري والتصنيف الحوكمي رباعي الأبعاد (4D Taxonomy)

بوابة HTTP لتخزين وتقديم بلاطات المتجهات (`.mvt`) وخطوط الخرائط (`.pbf`) على `api-map.metarang.com` لصالح `map-web` و`app-reactjs` و`web-nextjs` ضمن **عالم ميتارانغ (ميتافيرس رانغ)** (`18` ملفاً متتبَّعاً، `344` سطر شيفرة وإعداد، `12` رمزاً مفهرساً). مبنية على **Node.js 22** و**Express `4.22.3`** و**MySQL2 `3.24.6`** و**MySQL `8.4`** (جداول `tiles` و`fonts` من نوع `LONGBLOB` في `schema.sql`). **نتيجة تدقيق حرجة للسيادة غير المتصلة (`SEC-MA-01`):** رغم أن `.github/readme.md` يصف معمارية طموحة غير متصلة بنسبة 100% باستخدام Go وPostGIS وPMTiles حتى مستوى التكبير 20، فإن الشيفرة الفعلية في `index.js` (200 سطر) تجلب البلاطات والخطوط غير المخزنة مؤقتاً من CartoCDN الخارجي (`basemaps.cartocdn.com`) مما يسبب أخطاء HTTP `500` أثناء انقطاع الإنترنت الدولي.

| بُعد الحوكمة | القيمة المُحقَّقة من الشيفرة المصدرية | المرجع الرسمي |
| :--- | :--- | :--- |
| **Repository ID & Package** | `REPO-026` · `WORLD-OF-METARANG/map-api` · `Meli MAP Backend` (unversioned Node.js 22) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `3d-spatial-unity` (National GIS Tile & Glyph Backend) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | `Backend-Go-Laravel` (`container-cluster-horizontal` — Node.js 22 Express + MySQL 8.4) | `repo-topology/topology/repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-2-Core-Domain` | `executive-specs/architecture/org-40-taxonomy.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`83%`** | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `108f670422c3023347e1a740f1a659674b07b696` | `git rev-parse origin/main` |
| **Codebase Footprint** | **`18`** tracked files · **`6`** non-test source/config modules (`344` LOC) · **`0`** test files | Direct AST & Git scan of `origin/main` |
| **Indexed Symbols / Datasets** | **`12`** indexed symbols & geospatial artifacts | `code-graph/snapshots/repos/map-api.symbols.json` |
| **Offline-Sovereignty GIS Posture** | `CRITICAL_FAILURE (HARD_EXTERNAL_CDN_ON_CACHE_MISS)` · `2` CartoCDN URLs in `index.js` · `0` PMTiles/MBTiles/PostGIS code | `audit-engine` Stage `stage7b-gis` |
| **License & Ownership** | `AGPL-3.0-only` · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `map-web`, `geo-maps`, `app-reactjs`, `web-nextjs`, `shared-contracts`, `ci-actions` | Cross-repo dependency mesh |
| **Primary Domains & Bale Group** | `api-map.metarang.com`, `map.metarang.com`, `world.metarang.com` · `repo:map-api` (`team_chat_id: 5540189949`) | `github-bale-router/kv-seed.json` |

---

## 2. المعمارية العابرة للمستودعات وطوبولوجيا السيادة غير المتصلة لنظم المعلومات الجغرافية

### 2.1 مخطط الاعتماديات ونطاق التأثير عبر المستودعات

```mermaid
flowchart LR
    MW["map-web (map.metarang.com)"] -->|"GET /tiles/{z}/{x}/{y}.mvt & /fonts/*"| API["map-api (Express 4.22.3 · index.js)"]
    REACT["app-reactjs & web-nextjs"] -->|"Shared Tile/Font Requests"| API
    API -->|"Single Connection (SEC-MA-03)"| DB[("MySQL 8.4 (map_main.tiles, fonts LONGBLOB)")]
    API -->|"CRITICAL Cache-Miss Egress (SEC-MA-01)"| CARTO["External CartoCDN (basemaps.cartocdn.com)"]
    PMT["Target P0: Local PMTiles/MBTiles z0..z20 + PostGIS"] -.->|"MR-MA-01-OFFLINE-PMTILES-Z20"| API
```

### 2.2 تسلسل التشغيل المكاني وبلاطات المتجهات والاستقلالية دون إنترنت

```mermaid
sequenceDiagram
    participant Client as map-web / app-reactjs / web-nextjs
    participant API as map-api (index.js)
    participant MySQL as MySQL 8.4 (LONGBLOB Cache)
    participant Carto as External CartoCDN (BLOCKER)
    Client->>API: GET /tiles/{z}/{x}/{y}.mvt (CORS_ORIGIN check, no rate limit)
    API->>MySQL: SELECT data FROM tiles WHERE zoom=? AND x=? AND y=?
    alt Cache Hit
        MySQL-->>API: LONGBLOB MVT bytes
        API-->>Client: 200 application/vnd.mapbox-vector-tile (no Cache-Control/ETag)
    else Cache Miss (Fails Offline!)
        API->>Carto: axios GET tiles-a.basemaps.cartocdn.com/... (no timeout!)
        Carto-->>API: MVT buffer (or network timeout/block -> HTTP 500)
        API->>MySQL: INSERT INTO tiles ... ON DUPLICATE KEY UPDATE
        API-->>Client: 200 application/vnd.mapbox-vector-tile
    end
```

---

## 3. تشريح قاعدة الشيفرة ومصفوفة الرموز المصدّرة الكاملة (AST)

### 3.1 هيكل الدلائل المُحقَّق للمستودع

```text
map-api/
├── .github/
│   ├── CODEOWNERS                      # Canonical @hosseinqadiri ownership
│   ├── readme.md                       # Aspirational Persian offline Go/PostGIS/PMTiles spec (drifted -> SEC-MA-01)
│   └── workflows/metarang-core.yml     # ci-actions@v2 caller (needs: [governance] drift -> SEC-MA-04)
├── index.js                            # 200-LOC Express 4 server (/health, /tiles/:z/:x/:y, /fonts/:stack/:range)
├── schema.sql                          # 17-LOC MySQL InnoDB schema (map_main.tiles & map_main.fonts LONGBLOB)
├── package.json                        # Unnamed package (axios, cors, express, mysql2; 0 test/lint scripts)
├── package-lock.json                   # 96 locked packages (express 4.22.3, axios 1.21.0, mysql2 3.24.6)
├── Dockerfile                          # docker.arvancloud.ir/node:22-alpine (unpinned, root user, no HEALTHCHECK)
├── docker-compose.yml                  # app (port 3001) + mysql:8.4 with schema.sql init mount
├── vercel.json                         # Legacy serverless manifest (incompatible with persistent MySQL)
├── .env.example                        # DB passwords + CORS_ORIGIN (contains malformed token `5175` -> SEC-MA-03)
└── SECURITY.md / CONTRIBUTING.md / CODE_OF_CONDUCT.md / LICENSE (AGPL-3.0)
```

### 3.2 الرموز والمسارات ومجموعات البيانات الجغرافية المستخرجة

Full `12`-entry snapshot is archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/map-api.symbols.json`:

| الرمز / المسار / مجموعة البيانات | النوع | ملف المصدر والسطر |
| :--- | :--- | :--- |
| `MetaRang Unified Governance & CI` | `workflow` | `.github/workflows/metarang-core.yml:5` |
| `allowedOrigins` | `constant` | `index.js:6` |
| `scheduleReconnect` | `function` | `index.js:16` |
| `handleDisconnect` | `function` | `index.js:27` |
| `query` | `function` | `index.js:53` |
| `baseUrl (CartoCDN upstream)` | `constant` | `index.js:67` |
| `downloadTile` | `function` | `index.js:70` |
| `GET /health` | `http_endpoint` | `index.js:80` |
| `GET /tiles/:zoom/:x/:y` | `http_endpoint` | `index.js:84` |
| `downloadFontData` | `function` | `index.js:124` |
| `GET /fonts/:fontStack/:fontRange` | `http_endpoint` | `index.js:171` |
| `map_main.{tiles,fonts}` | `sql_schema` | `schema.sql:4` |

---

## 4. مصفوفة التحقق من العقود والبروتوكولات والروابط عبر المستودعات

### 4.1 التحقق من العقود البينية والسيادة غير المتصلة

| المستودع النظير / العقد | البروتوكول / الواجهة | حالة التحقق التدقيقي |
| :--- | :--- | :--- |
| `map-web` / `app-reactjs` / `web-nextjs` | `GET /tiles/{z}/{x}/{y}.mvt` & `GET /fonts/{fontstack}/{range}` | ACTIVE IN PROD (Zero `Cache-Control`/`ETag`, fails offline on cache miss) |
| `shared-contracts` | OpenAPI 3.1 (`openapi/map-api/openapi.yaml`) | MISSING (`MR-MA-01-OFFLINE-PMTILES-Z20` queued) |
| `.github/readme.md` Spec | `/api/v1/tiles/{z}/{x}/{y}.pbf`, `/api/v1/geocode/{search,reverse}`, PMTiles/PostGIS | CRITICAL DRIFT (`SEC-MA-01`: 0 of 7 `/api/v1/*` routes exist in `index.js`) |
| `geo-maps` | Ariana Island parcel polygons -> vector tiles | DISCONNECTED (No Tippecanoe PMTiles ingestion into `map-api`) |
| `ci-actions@v2` | `metarang-core.yml` 4-gate caller | DRIFT (`SEC-MA-04`: `ai-spec-gate.needs` omits `security-gate`) |

### 4.2 نموذج التكامل القياسي واستخدام البروتوكول

```bash
# Live HTTP API surface verified in index.js (lines 80, 84, 171)
curl -fsS http://localhost:3001/health
# -> {"status":"ok"}

# Vector tile fetch (served from MySQL LONGBLOB cache or fetched from CartoCDN on miss)
curl -fsS -o tile.mvt http://localhost:3001/tiles/11/1309/802.mvt

# Font glyph range PBF fetch (validated regex: /^[a-zA-Z0-9 _-]+$/ and /^\d+-\d+$/, max 0xffff)
curl -fsS -o glyph.pbf "http://localhost:3001/fonts/Noto%20Sans%20Regular/0-255"
```

---

## 5. أوامر التثبيت والمزامنة والبناء والتحقق المحلي الدقيقة

```bash
# 1. Install locked production dependencies (Node.js 22+)
npm ci --omit=dev --no-audit --no-fund

# 2. Verify JS syntax & JSON manifests
node --check index.js
python3 -m json.tool package.json > /dev/null
python3 -m json.tool vercel.json > /dev/null

# 3. Bootstrap MySQL 8.4 + API via Docker Compose (requires .env from .env.example)
cp .env.example .env
# Edit .env with strong MYSQL_ROOT_PASSWORD, DB_PASSWORD, and sanitized HTTPS CORS_ORIGIN
docker compose up -d --build
```

---

## 6. مصفوفة إعدادات البيئة وأهداف البناء والسيادة غير المتصلة

| مفتاح الإعداد / الهدف | النطاق / الطبقة | الدور التشغيلي وحدود الأمان |
| :--- | :--- | :--- |
| `PORT` | Express Server | HTTP listen port on `0.0.0.0` (default `3001`, `index.js:197-198`). |
| `DB_HOST` / `DB_PORT` / `DB_USER` / `DB_PASSWORD` / `DB_NAME` | MySQL 8.4 Cache | Defaults to `127.0.0.1:3306`, `root`, empty password, `map_main`; single non-pooled connection (`SEC-MA-03`). |
| `MYSQL_ROOT_PASSWORD` | Docker Compose DB | Required root password for `mysql:8.4` container initialization (`docker-compose.yml:24`). |
| `CORS_ORIGIN` | CORS Allowlist | Comma-separated allowed browser origins (`index.js:6-14`); `.env.example:3` includes invalid bare `5175` and `http://` prod URLs (`SEC-MA-03`). |
| `baseUrl` (Hardcoded) | Upstream Tile Source | Hardcoded `https://tiles-a.basemaps.cartocdn.com/vectortiles/carto.streets/v1/` (`SEC-MA-01` offline blocker). |

---

## 7. حوكمة البوابات الأربع الصارمة `ci-actions@v2` ونتائج التدقيق النشطة

### 7.1 البوابات الأربع الإلزامية غير القابلة للتجاوز (`Zero-Override`)

| البوابة الصارمة | سير العمل القابل لإعادة الاستخدام (`ci-actions@v2`) | نطاق التنفيذ الحتمي |
| :--- | :--- | :--- |
| البوابة 1: `governance` | `reusable-pr-governance.yml@v2` | التحقق من عنوان Conventional Commit وتوقيع DCO (`Signed-off-by`) ومعرف المواطن (`HM-\d{4,10}`) و`Task-UID` ورابط `Closes WORLD-OF-METARANG/<repo>#<num>`. |
| البوابة 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` و`reusable-domain-pr-gates.yml@v2` | اكتشاف المكدس التقني، والتحقق من JSON/GeoJSON/YAML، وبناء Vite/Node وبوابات نظم المعلومات الجغرافية مع إلزام LF. |
| البوابة 3: `security-gate` | `reusable-security-gate.yml@v2` | فحص الأسرار عبر Gitleaks والتحليل الساكن Semgrep SAST وفحص ثغرات Trivy وتثبيت 40 محرفاً لبصمة SHA ومراجعة الفريق الأحمر الذكي. |
| البوابة 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | تدقيق التغييرات سطراً بسطر مقابل مواصفات `task-hub` الإلزامية ووثيقة التسليم ثنائية اللغة `docs/tasks/<TASK-UID>/README.md`. |

### 7.2 قائمة المراقبة النشطة للأمان والسيادة غير المتصلة والمعمارية (`AUDIT-v2026.12.19-R3`)

| معرّف النتيجة | الخطورة | موقع الملف:السطر وإسناد الإيداع | الأدلة الجنائية المُحقَّقة |
| :--- | :---: | :--- | :--- |
| `SEC-MA-01` | **CRITICAL** | `index.js:67-78,154-195; .github/readme.md` (`00cdb48` / `fbce50e`) | Hard runtime dependency on external CartoCDN (`basemaps.cartocdn.com`) breaking offline sovereignty on every cache miss, plus total architectural divergence from `.github/readme.md` Go/PostGIS/PMTiles z20 spec. |
| `SEC-MA-02` | **HIGH** | `index.js:70-122,171-195` (`00cdb48` / `parsa`) | Unbounded `z/x/y` tile coordinates (`z > 20` accepted), zero rate limiting, missing `timeout` and `maxRedirects: 0` in `downloadTile()`, and unbounded MySQL `LONGBLOB` writes enabling disk-exhaustion DoS. |
| `SEC-MA-03` | **HIGH** | `index.js:11-65,80-82; .env.example:3` (`00cdb48` / `eeda109` / `parsa`) | Single non-pooled `mysql.createConnection()`, fake `/health` probe (never pings DB), malformed `5175` token + plaintext `http://` prod origins in `.env.example`, and missing `helmet`/`Cache-Control`/`ETag` headers. |
| `SEC-MA-04` | **MEDIUM** | `package.json; Dockerfile; vercel.json; metarang-core.yml:32-46` (`66e7a23` / `f6267ba` / `108f670`) | Zero automated tests, unnamed `package.json`, unpinned root mirror Docker image without `HEALTHCHECK`, stale `vercel.json`, missing `shared-contracts` OpenAPI spec, and `ai-spec-gate.needs` missing `security-gate`. |

---

## 8. سير عمل `task-hub` القائم على القضايا واحتساب XP والخزائن الحوكمية الخمس

تخضع كل عملية تعديل هندسي أو مكاني أو توثيقي في منظومة **عالم ميتارانغ (ميتافيرس رانغ)** ذات الـ 40 مستودعاً لدورة حياة موحدة تحكمها `WORLD-OF-METARANG/task-hub`. يُمنع الدفع المباشر إلى `main`. يقوم المساهم بربط القضية الفرعية بـ Sub-Issues API قبل دفع أي فرع، وتوقيع كل إيداع بـ DCO (`git commit -s`)، وتوثيق المخرجات في `docs/tasks/<TASK-UID>/README.md`، وتقديم طلب سحب بقالب XP Ledger ذي الأقسام الأربعة، ليتم تلقائياً احتساب XP وتحديث السيرة الدولية المفتوحة المصدر وإرسال إيصال موقّع من 11 حقلاً إلى مجموعة بله المختصة.

**الأرشيف المتزامن للخزائن الحوكمية الخمس (`AUDIT-v2026.12.19-R3`):**
- **Vault 1 (`audit-engine`):** `catalog/3d-spatial-unity/map-api/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/map-api.symbols.json` (`12` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/map-api.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/3d-spatial-unity/map-api-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/map-api.md` (`Schema.org/SoftwareSourceCode`)

---

<!-- METARANG-GOV-GRAPH:START -->
## مخطط الحوكمة الحي وطوبولوجيا المستودعات وجدول البيانات المركزي

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **الدور المعماري والطبقة:** `map-api` · `gis` / `backend-distributed` (`ci_profile: node-express`) — Node.js geospatial API & EPSG:3857 vector tile service for virtual parcels | سرویس API مکانی و تایل برداری اراضی متارنگ با Node.js و GIS
- **مسار التسليم GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **مستودعات مستوى التحكم الحوكمي:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [الدستور الحي `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **المزودون الأعلى (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **المستهلكون الأدنى (أقران `LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`app-reactjs`](https://github.com/WORLD-OF-METARANG/app-reactjs) · [`map-web`](https://github.com/WORLD-OF-METARANG/map-web) · [`web-nextjs`](https://github.com/WORLD-OF-METARANG/web-nextjs)
- **الخوارزميات الأساسية المسجلة (`GOV-ALGO-10`):** [`ALG-GIS-01`](https://github.com/WORLD-OF-METARANG/map-api/blob/main/index.js#L70-L78) (downloadTile) · [السجل المركزي](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **جدول Google المركزي ذو 10 علامات تبويب (روابط مباشرة للتعليق):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
