**Project:** Food Waste Analytics Dashboard
**Stack:** React 18 + TypeScript (frontend) · Django 5 + Python 3.13 (backend) · MySQL (database) · Docker + Coolify (deployment)  
**Repo:** https://github.com/Aman-k-s7/BNY-dashboard  

---

## 1. What this project does

A real-time food waste analytics dashboard that connects to a MySQL database receiving scan data from Agnext's food waste scanning devices. It provides:

- KPI tiles (total waste, scans, CO₂e, anomaly days)
- Waste breakdowns by food item, meal type, waste type, site
- Trend analysis, weekly comparisons, weekday grids
- Bain Marie waste analytics card
- Daily average waste per food category
- Usage analytics (scan counts by meal and waste type)
- Anomaly/spike detection
- AI chat assistant (local keyword mode + Google Gemini mode)
- Filters: date range, meal type, food category, waste type, week
- Download as PDF

---

## 2. Repository structure

```
apollo-dashboard/
├── backend/                        ← Django project
│   ├── .env.example                ← All environment variables with defaults
│   ├── manage.py
│   ├── requirements.txt            ← Django, mysqlclient, gunicorn, whitenoise
│   ├── waste_dashboard_backend/
│   │   ├── settings.py             ← App config, DB switching, reads .env
│   │   ├── urls.py                 ← Root URL router
│   │   ├── views.py                ← health_check + serves React index.html
│   │   ├── wsgi.py                 ← Gunicorn entry point
│   │   └── asgi.py
│   └── analytics/
│       ├── urls.py                 ← All /api/* route definitions
│       ├── views.py                ← One Django view per endpoint
│       ├── dashboard_faqs.json     ← FAQ answers for local chat mode
│       └── services/
│           ├── dashboard.py        ← ALL SQL queries and service functions
│           ├── filters.py          ← URL param → FilterParams dataclass
│           └── chat.py             ← Local keyword chat + Gemini AI chat
│
├── src/                            ← React frontend
│   ├── main.tsx                    ← Mounts React into <div id="root">
│   ├── App.tsx                     ← Providers (React Query, Router) + routes
│   ├── index.css                   ← Tailwind + CSS variables + print styles
│   ├── config/dashboard.ts         ← Reads VITE_FIXED_DEVICE_SERIAL env var
│   ├── lib/dashboard.ts            ← All TypeScript interfaces + API calls
│   ├── hooks/use-dashboard-data.ts ← React Query hooks for all API calls
│   ├── pages/
│   │   └── Index.tsx               ← Main dashboard page, orchestrates everything
│   └── components/dashboard/
│       ├── FilterSidebar.tsx        ← Left sidebar with all filter dropdowns
│       ├── KpiStrip.tsx             ← 6 top KPI tiles + CO₂e footnote
│       ├── CostImpact.tsx           ← CO₂e, top food, peak meal, top weight
│       ├── CoreAnalysis.tsx         ← Most Wasted Food + MealTypeBreakdown + per Site
│       ├── MealTypeBreakdown.tsx    ← Waste by meal, filtered by waste type
│       ├── TrendAnalysis.tsx        ← Daily waste line chart with spike markers
│       ├── TimeAnalysis.tsx         ← Wrapper → WeekdayComparisonGrid
│       ├── WeekdayComparisonGrid.tsx← Mon–Sun vs weeks grid with % change
│       ├── AlertsAnomalies.tsx      ← Anomaly day alerts + category breakdown
│       ├── BainMarieAnalytics.tsx   ← Bain Marie-specific analytics card
│       ├── DailyAvgByCategory.tsx   ← Avg kg/day per food category bar chart
│       ├── UsageAnalytics.tsx       ← Scan count KPIs + by meal + by waste type
│       ├── PatternDetection.tsx     ← Auto-generated pattern text
│       ├── FinalInsights.tsx        ← Key insights + recommended actions
│       └── ChatBar.tsx              ← AI chat input (local + Gemini modes)
│
├── Dockerfile                      ← 2-stage build: Node (build) → Python (run)
├── vite.config.ts                  ← Dev proxy /api → Django; build output path
└── package.json
```

---

## 3. Tech stack explained

| Tool | Why it's used |
|---|---|
| **React 18 + TypeScript** | Component UI with full type safety across all API responses |
| **Vite + SWC** | Very fast dev server and build tool; SWC replaces Babel for TS/JSX |
| **Tailwind CSS** | Utility-first CSS, no separate stylesheet files needed |
| **shadcn/ui** | Pre-built accessible components (dropdowns, calendars, checkboxes) built on Radix UI |
| **Recharts** | React-native chart library using D3 under the hood (Bar, Line, Pie charts) |
| **TanStack React Query** | Caches API responses, handles loading/error states, auto-refetches when filters change |
| **React Router** | Client-side routing (`/` = dashboard, `*` = 404) |
| **Lucide React** | SVG icon components |
| **date-fns** | Date formatting and parsing for the filter calendar |
| **Django 5** | REST API backend — no ORM used for data, all raw SQL for performance |
| **mysqlclient** | MySQL driver for Django |
| **Gunicorn** | Production WSGI server (3 workers) |
| **whitenoise** | Django serves its own compiled JS/CSS without needing nginx |
| **Docker** | Single container runs both frontend (static files) and backend (Django) |
| **Coolify** | Self-hosted PaaS for deployment — auto-deploys on git push |

---

## 4. How to run locally

### Prerequisites
- Node.js 20+
- Python 3.13
- MySQL database with the `scm_scans` table (or skip for UI-only work)

### Backend
```bash
cd apollo-dashboard/backend
cp .env.example .env
# Edit .env — fill in MYSQL_NAME, MYSQL_USER, MYSQL_PASSWORD, MYSQL_HOST
pip install -r requirements.txt
python manage.py runserver
# Django starts on http://127.0.0.1:8000
```

> Without `MYSQL_NAME` set, Django falls back to SQLite — the server runs but all chart endpoints return empty data. Useful for frontend/UI work.

### Frontend (separate terminal)
```bash
cd apollo-dashboard
npm install
npm run dev
# Vite starts on http://localhost:8080
# /api/* requests are proxied to Django on port 8000
```

Open `http://localhost:8080`

---

## 5. Environment variables

All variables live in `backend/.env`. Copy from `backend/.env.example`.

### Database (required for data)
| Variable | Default | Description |
|---|---|---|
| `MYSQL_NAME` | — | Database name |
| `MYSQL_USER` | — | Database user |
| `MYSQL_PASSWORD` | — | Database password |
| `MYSQL_HOST` | `127.0.0.1` | Database host |
| `MYSQL_PORT` | `3306` | Database port |

### Dashboard behaviour
| Variable | Default | Description |
|---|---|---|
| `WASTE_SCAN_TABLE` | `scm_scans` | Table holding all scan records |
| `WASTE_COMPANY_ID` | `312` | All queries are filtered to this company ID |
| `WASTE_FIXED_DEVICE_SERIAL` | `AGFW26005` | Locks all queries to BNY Pune device |
| `WASTE_WEIGHT_MULTIPLIER` | `100` | Applied when weight is stored in raw units |
| `WASTE_ABNORMAL_MULTIPLIER` | `1.2` | Days above `avg × 1.2` are flagged as anomalies |

### AI Chat
| Variable | Default | Description |
|---|---|---|
| `GEMINI_API_KEY` | — | Google Gemini key. Leave blank for local-only chat. |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Which Gemini model to use |

### Django
| Variable | Description |
|---|---|
| `DJANGO_SECRET_KEY` | **Must be changed in production** |
| `DJANGO_DEBUG` | Set to `false` in production |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated allowed hostnames |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | e.g. `https://yourdomain.com` |
| `DJANGO_TIME_ZONE` | Default: `Asia/Kolkata` |

### Production data sync (optional)
Only needed when syncing from a separate source production database.

| Variable | Default | Description |
|---|---|---|
| `PROD_SYNC_HOST` | — | Source DB host |
| `PROD_SYNC_NAME` | — | Source DB name |
| `PROD_SYNC_USER` | — | Source DB user (read-only recommended) |
| `PROD_SYNC_PASSWORD` | — | Source DB password |
| `PROD_SYNC_SOURCE_TABLE` | `scm_scans` | Table to read from on source |
| `PROD_SYNC_TARGET_TABLE` | `scm_scans` | Table to write into on dashboard DB |
| `PROD_SYNC_CURSOR_COLUMN` | `id` | Column used to track sync progress |
| `PROD_SYNC_BATCH_SIZE` | `5000` | Rows per sync batch |
| `PROD_SYNC_COMPANY_ID` | `312` | Filters sync to one company |

---

## 6. Database schema (key fields in `scm_scans`)

| Column | Description |
|---|---|
| `id` | Auto-increment primary key, used as sync cursor |
| `company_id` | Company identifier — all queries filter to `312` (BNY) |
| `device_serial_no` | Which scanning device — `AGFW26005` = BNY Pune |
| `commodity_name` | Food item name (e.g. "Rice", "Dal", "Bread") |
| `weight` | Raw weight value — multiply by `WASTE_WEIGHT_MULTIPLIER` (100) to get kg |
| `created_on_date` | Date of the scan (used for all date filtering) |
| `request` | **JSON column** — contains the scan payload. Key fields extracted: |
| | `$.scan_data.weight` — actual weight in kg (preferred over `weight` column) |
| | `$.scan_data.day_part` — meal type (Breakfast / Lunch / Dinner / Snacks) |
| | `$.scan_data.food_waste_type` — waste type (Plate Waste / Bain Marie Waste / etc.) |

The `request` JSON column is extracted using MySQL `JSON_EXTRACT()` / `JSON_UNQUOTE()` in every query. This is why `_json_value_expr()` helper exists in `dashboard.py`.

---

## 7. API endpoints reference

All `GET` endpoints accept these optional query params (can be combined):

| Param | Example | Description |
|---|---|---|
| `date_from` | `2026-01-01` | Start date (ISO format) |
| `date_to` | `2026-03-31` | End date (ISO format) |
| `meal_types` | `Lunch,Dinner` | Comma-separated meal names |
| `categories` | `Rice,Dal` | Comma-separated food item names |
| `waste_types` | `Plate Waste` | Comma-separated waste type names (exact DB values) |
| `weeks` | `2026-W10,2026-W11` | ISO week strings |
| `devices` | `AGFW26005` | Device serials (usually set by frontend automatically) |

### Endpoints

| Endpoint | Returns |
|---|---|
| `GET /api/dashboard-summary` | Total waste, CO₂e (×1.75), scans, devices, avg daily waste, abnormal days, top food, peak meal |
| `GET /api/filter-options` | All dropdown values: devices, meals, categories, waste types, weeks, date range |
| `GET /api/waste-by-food-item` | kg per food item, sorted descending |
| `GET /api/waste-by-category` | kg per waste type |
| `GET /api/waste-by-meal` | kg per meal |
| `GET /api/top-devices` | Top sites by waste (device serial mapped to site name) |
| `GET /api/reason-breakdown?category=Rice` | Waste type % breakdown for one food item |
| `GET /api/daily-waste-trend` | Daily kg + `spike: true` for anomaly days |
| `GET /api/anomaly-days` | Only the spike days |
| `GET /api/weekly-waste` | Total kg per ISO week with labels |
| `GET /api/waste-by-weekday` | Total kg per day of week |
| `GET /api/weekday-comparison-grid?weeks=...` | Mon–Sun grid across weeks with % change |
| `GET /api/bain-marie-analytics` | Bain Marie-specific: totals, top items, by meal, daily trend |
| `GET /api/daily-avg-by-category` | Average kg/day per food category |
| `GET /api/usage-analytics` | Scan counts total, per day, by meal, by waste type |
| `GET /api/dashboard-insights` | Auto-generated text insights and recommended actions |
| `POST /api/chat-query` | AI chat. Body: `{ "question": "...", "provider": "local"/"gemini", "filters": {...} }` |
| `GET /health/` | Health check — returns `{ "status": "ok" }` |

---

## 8. How filters work end-to-end

```
User selects filters in sidebar (e.g. Meal = Lunch, Waste Type = Plate Waste)
  ↓
FilterSidebar calls onApply(filters)
  ↓
Index.tsx updates appliedFilters state
  ↓
React Query detects new queryKey (includes filters object)
  ↓
All API hooks fire new requests e.g.:
  /api/waste-by-food-item?meal_types=Lunch&waste_types=Plate+Waste
  ↓
Django: parse_filters() reads URL params → FilterParams dataclass
  ↓
_where_clause(filters) builds SQL WHERE with all active conditions
  ↓
Service functions run filtered SQL → return JSON
  ↓
React Query caches response and updates all chart components simultaneously
```

Every single chart, KPI, and breakdown respects the same active filters.

---

## 9. CO₂e calculation

- **Formula:** `total_waste_kg × 1.75 = CO₂e kg`
- **Factor:** 1.75 kg CO₂e per kg of food waste (avg emission factor)
- **Where to change it:** `backend/analytics/services/dashboard.py` → `get_dashboard_summary()` → `* 1.75` in the SQL

Footnote displayed in the dashboard:
> *CO₂e figures based on avg emission factors (1.75 kg CO₂e/kg food waste). Emission factors are applied based on procurement weight basis. Cooked weight is used as a conservative proxy. Cooking energy not included; values are indicative.*

---

## 10. Deployment (Coolify + Docker)

### How the Dockerfile works (2-stage build)

**Stage 1 — Node (frontend build):**
```
node:20-bookworm-slim
  → npm ci
  → npm run build  (Vite builds React → backend/frontend_dist/)
```

**Stage 2 — Python (runtime):**
```
python:3.13-slim
  → pip install -r requirements.txt
  → copy backend/ + built frontend_dist/
  → python manage.py collectstatic
  → EXPOSE 8000
  → gunicorn waste_dashboard_backend.wsgi:application --workers 3
```

One container runs everything — no separate nginx or frontend container needed.

### Deploy a change
1. Push to `main` branch on GitHub
2. Coolify detects the push → automatically rebuilds Docker image → redeploys
3. Done. Zero-downtime if configured with health checks.

### Coolify setup checklist
- Set all environment variables in Coolify → Environment Variables
- Set the DB service internal URL in `MYSQL_HOST`
- Make sure `DJANGO_SECRET_KEY` is set to a random secure string
- Set `DJANGO_DEBUG=false`
- Set `DJANGO_ALLOWED_HOSTS` to your domain
- Set `DJANGO_CSRF_TRUSTED_ORIGINS=https://yourdomain.com`

---

## 11. Data sync command

Syncs scan records from a production source database into the dashboard database.

```bash
# Preview what will be synced (safe, read-only)
python manage.py sync_prod_snapshot --preview

# Run the actual sync
python manage.py sync_prod_snapshot
```

- Reads from source DB in batches of 5000 rows
- Upserts into dashboard DB
- Tracks progress in `analytics_sync_state` table (auto-created)
- Resumable — picks up where it left off on the next run
- Requires `PROD_SYNC_*` env vars

---

## 12. AI Chat

The chat bar at the top supports two modes:

**Local mode** (no API key needed):
- Keyword matching against the question
- Looks up `dashboard_faqs.json` for exact FAQ matches
- Intent detection for common questions (total waste, peak meal, trend, etc.)
- Answers using live data from the current filters
- Restricted to dashboard-related topics only

**Gemini mode** (requires `GEMINI_API_KEY`):
- Sends full dashboard data context + user question to Google Gemini API
- Can answer complex analytical questions
- Still restricted to dashboard-related topics via `ALLOWED_KEYWORDS` check (prevents prompt injection)

To add new FAQ answers: edit `backend/analytics/dashboard_faqs.json`.

---

## 13. Site / device name mapping

Device serials are mapped to human-readable site names in `get_top_devices()` in `dashboard.py`:

```python
site_names = {
    "AGFW26005": "BNY (Pune)",
}
```

To add more sites or rename existing ones, update this dictionary.

---

## 14. How to add a new chart (step-by-step)

**Example: add "Waste by Hour of Day"**

1. **Backend service** — add function in `analytics/services/dashboard.py`:
```python
def get_waste_by_hour(filters: FilterParams) -> list[dict]:
    where_sql, params = _where_clause(filters)
    sql = f"""
        SELECT HOUR(created_at) AS hour,
               ROUND(COALESCE(SUM({_weight_expr()}), 0), 3) AS value
        FROM {_table()} {where_sql}
        GROUP BY HOUR(created_at) ORDER BY hour ASC
    """
    return _fetch_all(sql, params)
```

2. **Backend view** — add to `analytics/views.py`:
```python
@require_GET
def waste_by_hour(request):
    try:
        payload = get_waste_by_hour(_parse_request_filters(request))
    except ValidationError as exc:
        return _invalid_filters_response(exc)
    except DatabaseError as exc:
        return _database_error_response(exc)
    return JsonResponse(payload, safe=False)
```

3. **URL** — add to `analytics/urls.py`:
```python
path("waste-by-hour", views.waste_by_hour, name="waste-by-hour"),
```

4. **TypeScript type + API call** — add to `src/lib/dashboard.ts`:
```typescript
export interface HourPoint { hour: number; value: number; }
// in dashboardApi:
getWasteByHour: (filters: DashboardFilters) => fetchJson<HourPoint[]>("waste-by-hour", filters),
```

5. **React Query hook** — add to `src/hooks/use-dashboard-data.ts`:
```typescript
export function useWasteByHour(filters: DashboardFilters) {
  return useQuery({
    queryKey: ["waste-by-hour", filters],
    queryFn: () => dashboardApi.getWasteByHour(filters),
  });
}
```

6. **Component** — create `src/components/dashboard/WasteByHour.tsx` using Recharts

7. **Add to page** — import and render in `src/pages/Index.tsx`

---

## 15. Quick reference — common maintenance tasks

| Task | Where |
|---|---|
| Change CO₂e conversion factor | `dashboard.py` → `get_dashboard_summary()` → `* 1.75` |
| Rename a site (device serial → display name) | `dashboard.py` → `get_top_devices()` → `site_names` dict |
| Change anomaly sensitivity | `WASTE_ABNORMAL_MULTIPLIER` env var (1.2 = 20% above average) |
| Add/edit chat FAQ answers | `backend/analytics/dashboard_faqs.json` |
| Change which device is shown | `WASTE_FIXED_DEVICE_SERIAL` env var |
| Update chart color palette | Each component file → `COLORS` array at the top |
| Add a new filter type | `filters.py` (add to `FilterParams`) + `_where_clause()` + `FilterSidebar.tsx` + `DashboardFilters` interface in `dashboard.ts` |
| Switch from SQLite to MySQL | Set `MYSQL_NAME` and other `MYSQL_*` env vars |
| Enable Gemini AI chat | Set `GEMINI_API_KEY` env var |
| Add allowed keywords to chat | `chat.py` → `ALLOWED_KEYWORDS` set |

---

## 16. Key files at a glance

| File | Why you'd open it |
|---|---|
| `backend/analytics/services/dashboard.py` | Add/modify any data query or calculation |
| `backend/analytics/services/filters.py` | Add a new filter parameter |
| `backend/analytics/views.py` | Add a new API endpoint |
| `backend/analytics/urls.py` | Register a new URL route |
| `src/lib/dashboard.ts` | Add a new TypeScript type or API method |
| `src/hooks/use-dashboard-data.ts` | Add a new React Query hook |
| `src/pages/Index.tsx` | Change page layout or add a new card |
| `src/index.css` | Change global styles or design tokens |
| `backend/.env.example` | Reference for all environment variables |
| `Dockerfile` | Modify the build or deployment process |
