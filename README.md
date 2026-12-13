# Haulcast – Weather-Aware Route Comparison for Trucking

React + Django app. You enter origin, destination, departure time and your load; Haulcast asks **OSRM** (OpenStreetMap
routing, free, no API key) for up to 3 routes, checks **Open-Meteo** wind, rain and snow at the time your truck reaches
each checkpoint, applies your risk and load rules, and recommends the route with the least weather risk.
Place search uses **Photon** (OpenStreetMap data). The map is **Leaflet + OpenStreetMap**. **No paid service and no API key is required anywhere** (Open-Meteo has an optional commercial-plan key setting that is empty by default and never needed).

> **Read this: routes are CAR routes, not truck routes.** The free OSRM server routes with a car profile. Haulcast does
> **not** check truck height, weight, width, length, axle limits, hazmat rules, low bridges or truck-prohibited roads.
> Always confirm the chosen route is legal and safe for your truck before departing. See "Limitations".

## What it does
- Up to 3 road routes from OSRM (whatever OSRM returns, often 1-3). Only real routes are shown, nothing is invented or padded.
- Weather checkpoints every 10, 25 or 50 miles (16, 40 or 80 km) with estimated arrival time and wind/rain/snow risk.
- Interactive map, route comparison table, checkpoint table, risk-coloured routes, weather heatmap and a 0–48 h forecast slider.
- Ranking (eligible routes): fewest Severe miles, then fewest High miles, lowest average risk, shortest travel time. Ineligible routes follow, ordered by No Travel miles first; unknown-weather miles count as Severe.
- **Eligibility for a safe recommendation:** a route must have no vehicle-restriction warning, complete weather coverage (no miles without forecast data) and no No Travel miles. Ineligible routes are never recommended and rank after eligible ones.
- If no route is eligible, Haulcast shows **"No reliable safe recommendation available."** (the best-ranked route is shown for reference only).
- Big red **DO NOT DEPART** warning when every route has No Travel conditions (no route is "recommended" then).
- **Missing weather is never safe.** It shows as grey "Unknown" / "No forecast", and a route with any missing weather is never recommended.
- Worldwide place search, and a **mi · lb ⇄ km · kg** switch (see below).
- Validation, rate limiting, security headers, safe error messages. No demo data anywhere.

## Free services used (no API keys, no payment details)

| Service | Used for | Key | Terms you must respect |
|---|---|---|---|
| **OSRM** public demo server `router.project-osrm.org` | Routing (car profile) | None | Reasonable, **non-commercial** use; **max 1 request/second**; identify your app in the User-Agent; show OpenStreetMap (ODbL) and OSRM attribution; no uptime guarantee and access can be withdrawn. |
| **Photon** public server `photon.komoot.io` | Place search | None | "Fair use": heavy use is throttled or blocked; no uptime guarantee. Data is OpenStreetMap (attribution shown). |
| **Open-Meteo** | Weather forecasts | None | Free for **non-commercial** use within fair-use limits (see open-meteo.com/en/terms); attribution shown. Commercial use needs a paid plan (then set `OPEN_METEO_API_KEY`). |
| **OpenStreetMap** tile server `tile.openstreetmap.org` | Map tiles (via Leaflet) | None | Light use only under the OSM tile usage policy; attribution shown. Busy sites must use another tile provider or their own (`VITE_TILE_URL`). |

How Haulcast stays polite: the server **throttles** OSRM (one request per 1.1 s) and Photon (one per 1 s), **caches** identical
routes for 10 minutes and place searches for 24 hours, the browser waits for a pause in typing before searching, each visitor
is limited (6 analyses/min, 40 searches/min) and everyone together is capped at 150 analyses/day (`ANALYZE_GLOBAL_DAILY_LIMIT`).
Set `APP_CONTACT` (your email or site URL) so the free servers can identify you.

This setup suits personal or small, non-commercial use. For a public or commercial site, run your own OSRM and Photon
(set `OSRM_URL`, `PHOTON_URL`, and `OSRM_MIN_INTERVAL_S=0` / `PHOTON_MIN_INTERVAL_S=0`) and use a tile provider you are licensed for.
Throttling is per server process, so run one worker (gunicorn's default) against the public servers.

## Windows setup (step by step)

Install once: **Python 3.10+** (python.org, tick "Add python.exe to PATH") and **Node.js 18+** (nodejs.org).

**1. Backend** – open *Command Prompt* in the project folder:
```bat
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
notepad .env
```
In Notepad, set `DJANGO_SECRET_KEY` to any long random text (or keep `DJANGO_DEBUG=true` for local use) and put your email in `APP_CONTACT=` (recommended). **No API key is needed.** Save, then:
```bat
python manage.py test
python manage.py check_providers
python manage.py runserver
```
`check_providers` makes one live call each to Photon, OSRM and Open-Meteo and tells you if they are reachable.
The API runs at http://127.0.0.1:8000.

**2. Frontend** – open a second Command Prompt:
```bat
cd frontend
npm install
npm run dev
```
Open http://localhost:5173. Type a place, **pick it from the list** (a ✓ appears), open *Vehicle details* if needed, press **Find safest route**.

Production build check: `npm run build` (output in `frontend/dist`).

## Environment variables

Backend (`backend/.env`):

| Variable | Meaning |
|---|---|
| `APP_CONTACT` | Recommended. Your email or site URL, sent in the User-Agent to OSRM and Photon |
| `OSRM_URL`, `OSRM_PROFILE` | Routing server (default public demo, profile `driving`). Use your own server for heavy use or a truck profile |
| `OSRM_SNAP_RADIUS_M` | How far (metres) a place may be from the nearest road, default 5000 |
| `OSRM_MIN_INTERVAL_S`, `PHOTON_MIN_INTERVAL_S` | Seconds between calls to the public servers (defaults 1.1 and 1.0). Use 0 only for your own servers |
| `PHOTON_URL` | Place-search server (default public Photon) |
| `DJANGO_SECRET_KEY` | Long random string. **Required when `DJANGO_DEBUG=false`** (server refuses to start without it). Generate: `python -c "import secrets;print(secrets.token_urlsafe(50))"` |
| `DJANGO_DEBUG` | `true` locally, `false` when deployed |
| `DJANGO_ALLOWED_HOSTS` | e.g. `haulcast-api.onrender.com` |
| `CORS_ALLOWED_ORIGINS` | Your frontend URL, e.g. `https://haulcast.vercel.app` |
| `NUM_PROXIES` | `1` on Render so rate limits work per visitor |
| `RATE_LIMIT_ANALYZE_PER_MIN`, `RATE_LIMIT_GEOCODE_PER_MIN`, `ANALYZE_GLOBAL_DAILY_LIMIT` | Rate limits (defaults 6 / 40 / 150) |
| `OPEN_METEO_API_KEY` | Only for a paid commercial Open-Meteo plan |
| `REDIS_URL` | Optional. Without it, limits and the forecast cache live in each server process's memory (fine for one instance; use Redis for several) |
| `GEOCODER_COUNTRIES` | Empty (default) = search the whole world. Optionally restrict place search to 2-letter country codes, e.g. `DE,FR,PL` |
| `GEOCODER_LANG` | Language of place names: `en` (default), `de`, `fr` or `default` (local names), as supported by public Photon |

Frontend (`frontend/.env`): `VITE_API_URL` – empty locally; your backend URL when deployed. Optional `VITE_TILE_URL` / `VITE_TILE_ATTRIBUTION` for another map tile provider.

## International use

- **No country restriction.** Origin and destination search covers any country Photon/OpenStreetMap knows. Restriction is optional (`GEOCODER_COUNTRIES`).
- **Coverage depends on OpenStreetMap data.** Open-Meteo forecasts are global. OSRM can only route where OpenStreetMap has connected roads. If a place is more than 5 km from any road (`OSRM_SNAP_RADIUS_M`) or no road connects the two places (for example across water), Haulcast shows a clear error. It never invents a route.
- **Units.** Use the **mi · lb / km · kg** switch at the top of the sidebar. It changes the vehicle form (lb/kg, ft/m), distances, wind (mph / km/h), rain and snow (in/h / mm/h, cm/h), the checkpoint spacing labels (10/25/50 miles = 16/40/80 km) and the rules table. The first visit picks km/kg unless your browser locale is US, Liberia or Myanmar; your choice is remembered. Calculations stay in miles/mph/in internally, so results are identical in either system; the metric rule table is a rounded display of the same rules.
- **Times** are shown in your browser's time zone, and the departure field is in your local time.

## Interface and motion

- Layout: the result area is a compact summary (recommendation and warnings on the left, key figures as a tile grid on the right), the map, route cards and the details tables. The main column scrolls on its own.
- Motion is CSS plus a small React hook (`src/motion.js`), no animation library: the selected route draws from origin to destination (checkpoints appear as the line reaches them), origin and destination pins pulse twice, route cards and summary fade in, risk bars grow, the forecast slider thumb and buttons give hover and press feedback. Switching routes redraws the line.
- `prefers-reduced-motion: reduce` turns all of it off: transitions and animations are disabled and the route is drawn immediately.
- **React Bits is not used.** No React Bits component is in this project. The sandbox this release was built in had no internet, so none could be fetched or installed, and nothing is labelled as React Bits.

### Optional: add genuine React Bits components later
React Bits is copied into your source by its CLI (it is not an npm dependency). From `frontend`, using either method from the React Bits docs (confirm the exact component names and variants on reactbits.dev; these commands were not run for this release):
```bat
npx shadcn@latest add @react-bits/<ComponentName>-JS-CSS
npx jsrepo add https://reactbits.dev/default/<Category>/<ComponentName>
```
`JS-CSS` is the plain JavaScript and CSS variant, which matches this project (React 18.3.1, Vite, no Tailwind, no TypeScript). Some components need an extra animation package (for example `gsap` or `motion`); the CLI lists it. Reasonable fits: a count-up for the summary figures, an animated-content wrapper for the card entrance, a border-glow on the main button.

## Limitations (please read)

**Routing is not truck-aware.**
- The free OSRM demo server only offers a **car** profile. Truck height, weight, width, length, axle load, hazmat and bridge restrictions, truck-prohibited roads and road suitability are **not** checked. A route may use roads or low bridges that a truck cannot legally or physically use. The app shows a warning on every result.
- The vehicle details you enter (except cargo weight) are validated but **not used for routing**. Cargo weight only drives the wind load rules.
- Because OSRM cannot report restrictions, "vehicle-restriction warnings" never occur and that eligibility check is inactive. A "safest" result means least **weather** risk among the car routes OSRM returned, not that the route is legal for your vehicle.
- A truck-capable engine would need your own server with a truck profile and truck-restriction data (for example a self-hosted router with a truck costing model). Haulcast has not been tested with one, so none is claimed.

**Timing and routes.**
- OSRM ignores the departure time (no traffic or time-dependent speeds). Durations are free-flow **car** times and are usually shorter than real truck times (speed limits, hours-of-service, breaks, traffic). Checkpoint arrival times, and so the weather lookups, are therefore approximate.
- **How many routes you get (public-API limit).** Haulcast asks OSRM for 3 alternatives (`alternatives=3`; older servers get `alternatives=true`). The public OSRM demo server frequently returns only 1 or 2, because OSRM's alternative-route search only keeps routes that are different enough and not much longer than the best one, and (depending on how the server is built) may be limited to a single alternative. I could not query the live server while building this, so I cannot say which applies to it. When fewer than 3 distinct routes come back, Haulcast makes up to `OSRM_MAX_VIA_ATTEMPTS` (default 4, 0 = off) extra OSRM requests that route through a waypoint placed beside the main route. Such a route is kept only if OSRM really computed it, it is at most 50% longer/slower than the fastest, at least 15% of it lies away from every other route, it is not the same road as another route, and it does not go out and back along the same road. Kept routes are tagged "Via detour". Nothing is ever copied, invented or padded, and **3 routes are not guaranteed**: some trips (for example places with only one sensible road) will show 1 or 2. Extra attempts cost extra requests to the public server (1 per 1.1 s), so a trip can take several seconds longer.

**Free-service limits.**
- The public OSRM, Photon and OSM tile servers have no uptime guarantee and may throttle or block heavy use. Expect occasional "service busy/unavailable" errors; Haulcast then shows an error instead of results. Open-Meteo has fair-use limits and may answer "rate limit".
- Non-commercial use only on OSRM demo and Open-Meteo free access. Do not sell access to the app built on the OSRM demo server.
- Place-search quality and road data come from OpenStreetMap volunteers and vary by country.

**Weather safety.** Unchanged: a missing forecast is **never** treated as safe. Routes with any missing weather are never recommended, and if no route has full coverage Haulcast shows "No reliable safe recommendation available." If the weather service is down, no route is rated at all.

## Decisions you should know about

- **Risk thresholds and load rules** are the ones already in your project's `backend/api/risk.py` (kept unchanged; its comments say they follow your PDF). The PDF itself was not in the ZIP, so please compare the table in *Risk rules* with your requirements. Ranges like "25–34 / 35–44" are treated as "starts at the lower bound" (34.9 mph = Moderate). Rain > 1.00 and snow > 3.0 are No Travel.
- **"Load" = cargo weight** for the wind load rules (cargo over 30,000 lb at 45–54 mph = No Travel; over 40,000 lb at 35–44 mph = Severe). Gross weight and the other dimensions are validated but not used (OSRM ignores them).
- **Ranking and eligibility** follow `backend/api/recommend.py`: `eligible()` requires no restriction warning, no unknown miles and no No Travel miles; eligible routes are then ordered by Severe miles, High miles, average risk (mile-weighted, 0 = Low ... 4 = No Travel) and travel time (whole minutes). Ineligible routes sort after eligible ones: fewest No Travel miles first, then the same four measures, with miles that have no forecast counted as Severe (never as safe). DO NOT DEPART applies only when every route has No Travel conditions.
- **ETA** is linear along the route using OSRM's car duration (OSRM ignores the departure time). It does not model traffic, truck speeds, breaks or hours-of-service.
- **Heatmap** shows the forecast at every checkpoint of every route at departure + N hours (not a full grid).
- **Alternatives**: OSRM decides how many (1–3). Fewer routes means OSRM found fewer genuinely different ones.

## What was tested (and what was not)

This release was built in a sandbox with **no internet**, so Django and the npm packages could not be installed there. What was and was not run:
- **Backend, run and passing (75 tests):** with a small stand-in for Django's `settings`, `cache` and `SimpleTestCase`. Covers risk thresholds and load rules, ranking and eligibility, DO NOT DEPART, missing-data handling, OSRM/Photon/Open-Meteo parsing, throttling, caching, and full-pipeline scenarios for Low, Moderate, High, Severe, No Travel and missing weather.
- **Frontend, run and passing (28 browser checks, no console errors or warnings):** the real `src` code bundled with esbuild and driven in headless Chromium at 1440, 820 and 390 px wide, with the real backend pipeline's output as the API answer and **Leaflet replaced by a stub**. Checked: form validation, the request payload (API contract), 10/25/50-mile choice, mi/lb to km/kg conversion in both directions, route selection by card and by compare table, progressive route drawing, forecast slider and play button, heatmap data, DO NOT DEPART and "No reliable safe recommendation" screens, missing weather shown as no forecast, car-route warning, reduced-motion behaviour, no horizontal overflow.
- **Not run:** the 16 HTTP API tests (`ApiTests`, need real Django), `npm run build` (the real Vite build), and everything that needs real Leaflet: tile loading, the actual map drawing, the heat layer rendering, and pin animation on the real map. **Run `python manage.py test`, `npm run build` and `npm run dev` on your PC and look at the map.**
- **Not tested live:** the public OSRM, Photon and Open-Meteo servers. Run `python manage.py check_providers` first. Truck behaviour cannot be tested because OSRM here is car-only.

Earlier builds covered: the real React app against the real Django backend with local stand-ins for OSRM, Photon and Open-Meteo (`frontend/e2e/full_stack.py`, `frontend/e2e/no_reliable.py`): 3-route comparison, car-route warning, mi/lb and km/kg switch, 10-mile checkpoints, forecast slider, DO NOT DEPART, no-road-route error and weather outage.

To run the browser tests: `pip install playwright`, `playwright install chromium`, `npm run build` (for `no_reliable.py`), then from `frontend`: `python e2e/full_stack.py` and `python e2e/no_reliable.py` (set `DJANGO_SECRET_KEY` to any long string for the second).

## Deploy

**GitHub**
```bat
cd weather-truck-router
git init
git add .
git commit -m "Haulcast"
git branch -M main
git remote add origin https://github.com/YOUR-USER/YOUR-REPO.git
git push -u origin main
```
`.env` files are git-ignored.

**Backend on Render** (New → Web Service → your repo)
- Root directory `backend`; build `pip install -r requirements.txt`; start `gunicorn config.wsgi`
- Environment: `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=false`, `DJANGO_ALLOWED_HOSTS=<your>.onrender.com`, `CORS_ALLOWED_ORIGINS=https://<your-site>.vercel.app`, `APP_CONTACT=<your email or site>`, `NUM_PROXIES=1`
- Check `https://<your>.onrender.com/api/health/` shows `"status": "ok"`. Keep a single gunicorn worker so the 1-request-per-second throttle holds.
- Render's free tier sleeps when idle (first request can take about a minute). Render plans and prices are set by Render.

**Frontend on Vercel** (New Project → your repo)
- Root directory `frontend`, framework Vite, build `npm run build`, output `dist`
- Environment: `VITE_API_URL=https://<your>.onrender.com`
- Then put the final Vercel URL into the backend's `CORS_ALLOWED_ORIGINS`.

## Project layout
```
backend/   config/ (settings)  api/ (risk, recommend, pipeline, ratelimit, validators, services/, tests/)
frontend/  e2e (browser tests), src/components (TripForm, RouteMap, HeatLayer, ForecastSlider, RouteCard, Details, Summary, DoNotDepart, RulesPanel)
```
Source files: `backend/api/services/routing.py` (OSRM), `geocoding.py` (Photon), `weather.py` (Open-Meteo).
API: `GET /api/health/`, `GET /api/geocode/?q=`, `POST /api/analyze/` (origin, destination, departure ISO, interval_miles, vehicle{type, cargo_weight_lb, gross_weight_lb, height_ft, width_ft, length_ft, axle_count, weight_per_axle_lb?, trailer_count}). Errors: 400 with `fields`, 422 no route, 429 rate limit, 502/503 provider problems (the free services were busy or unreachable).
