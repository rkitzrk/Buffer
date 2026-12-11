# PROJECT_CONTEXT: Invest-Tracker

Source: `Invest-Tracker-main.zip` (zip comment commit `e0ba6758f11a4599a47fb9652ba182d4b1070d19`). No `.git` history, README, tests, CI, or benchmarks exist in the archive. Docs present: `implementation_plan.md`, `walkthrough.md` (both Vercel-deployment notes, both listed in `.gitignore`).

## 1. Summary
Personal portfolio tracker. A signed-in user records stock holdings (ticker, shares, buy price) and gold/silver holdings (grams, buy price), then sees value, gain/loss, and a pie allocation chart. Also has a news page and market calendar page. Stack: React 18 + Vite 6 + Tailwind + Tremor/Recharts frontend (`frontend/package.json`); Node ESM Express 4 backend (`backend/package.json`, `"type": "module"`); Supabase (Postgres + Auth) for storage and login; Finnhub (stock quotes/search), MetalPriceAPI (gold/silver), Marketaux (news) as external APIs. Deployed as two Vercel projects. Node version not pinned [unverified]. No scale or performance target stated anywhere.

## 2. Architecture
- `frontend/src/context/AuthContext.jsx`: Supabase client auth (signUp, signIn, signOut, resetPassword); `ProtectedRoute.jsx` redirects unauthenticated users to `/`.
- `frontend/src/services/api.js`: axios instance (`timeout: 10000`); request interceptor attaches `Bearer <supabase access_token>`; response interceptor sends 401s to `/`.
- `frontend/src/pages/`: Dashboard, Portfolio, OtherAssets, News, MarketCalendar, StockDetail, Profile, Settings, Homepage (87 KB).
- `backend/src/server.js`: Express app, CORS allow-list, mounts `/api/stocks`, `/api/assets`, `/api/news`, `/api/health`; exports `app`. `api/index.js` re-exports it for Vercel.
- `backend/src/middleware/auth.js` (`authenticateUser`): validates the Bearer token with `supabase.auth.getUser(token)`, sets `req.user`.
- `backend/src/routes/{stocks,assets,news}.js`: HTTP handlers. `backend/src/models/{Stock,Asset}.js`: thin Supabase wrappers imitating an ORM (`findAll`, `findByPk` returning `update`/`destroy`, `create`).
- `backend/src/services/stockPriceService.js` (Finnhub `/quote`, `/stock/candle`), `assetPriceService.js` (MetalPriceAPI `/latest`).
- Tables (from `init-db.js` text, no SQL in repo): `stocks`, `watchlists`, `assets`. Schema/RLS not in repo [unverified].

Flow: browser -> Supabase login -> JWT -> axios -> Express -> `authenticateUser` -> route -> Supabase (service-role key, `backend/.env.example`) with `.eq('user_id', req.user.id)`. On create, route calls Finnhub/MetalPriceAPI once and stores `current_price`.

## 3. Key design decisions
1. **Supabase Auth + backend token check** (`auth.js`). Alt rejected: none documented. Trade-off: one network call to Supabase per request; no local JWT verification.
2. **Service-role key on backend, per-user scoping in app code** (`.eq('user_id', ...)`; PUT/DELETE compare `stock.user_id`). Trade-off: any missed filter leaks data; RLS not evidenced.
3. **Model wrappers over supabase-js** (`models/Stock.js`) instead of an ORM. Reason not documented. Trade-off: `Stock.findAll` handles only `gt`/`lt`/equality.
4. **Fallback instead of failure on Finnhub outage**: `POST /api/stocks` stores `buy_price` as `current_price` when the quote is missing (`stocks.js` comment: "Finnhub is down / rate-limited").
5. **7000 ms axios timeout** on Finnhub and Metal calls, commented "Fail fast, don't hang the serverless function" (`stockPriceService.js`, `assetPriceService.js`).
6. **Express exported as a serverless handler**: `api/index.js` re-exports `server.js`; `app.listen` conditional (see section 4). Alt: separate serverless functions; not documented.
7. **Two-project monorepo deploy** (`implementation_plan.md`): `frontend/` as Vite static site, `backend/` as Vercel Node function. CORS origins = hardcoded list + `FRONTEND_URL`.
8. **Search ranking fallback** (`GET /api/stocks/search`): filter to NASDAQ/NYSE/BATS/ARCA, else `Common Stock`, else anything; cap 10; query under 2 chars returns `{result: []}`.

## 4. Hard problems and bugs (from `walkthrough.md` + code)
- **Serverless startup.** Symptom (doc): `app.listen()` "crashes in Vercel serverless". Fix: `server.js` line 59 `if (NODE_ENV !== 'production' || VERCEL !== '1') app.listen(...)`; `api/index.js` exports app. Tested: no; plan says manual `GET /api/health`.
- **Wrong function name.** `stocks.js` called `getQuote()`; function is `getStockQuote()`; response field also fixed `.currentPrice` -> `.c`. Fix in `stocks.js` (history route and POST). Tested: no.
- **CORS blocking new frontend domains.** Origins were hardcoded; now `FRONTEND_URL` is appended and preflight uses `app.options('*', cors(corsOptions))`. Tested: no.
- **Hung upstream calls.** Added `timeout: 7000` and null-return on error in both price services. Tested: no.
- **Dependency placement.** `react-router-dom` moved to `dependencies` (doc claim "not installed in prod builds" not verified).

## 5. Concurrency, errors, failure behaviour
- No locks/transactions; relies on single Supabase statements. No retries anywhere (grep). No rate limiting or `helmet`.
- `getStockQuote`/`getAssetQuote` swallow errors, return `null`. `POST /api/stocks` tolerates null; `POST /api/assets` does not (`quote.rates.USDXAU` throws TypeError, returned as 400 with message).
- `getHistoricalData` rethrows but is never called by a route.
- `updateStockPrices` iterates all users' stocks sequentially with `setTimeout 1000` between calls and only writes when `quote.c > 0`; `startPeriodicUpdates` (5-minute `setInterval`) is **never called** anywhere. Stored prices therefore only change at insert.
- Validation: `POST /api/assets` checks missing fields, NaN, <=0. `POST /api/stocks` does not (undefined `name` -> TypeError -> 400).
- `PUT /api/stocks/:id` spreads `req.body` into the update (no field allow-list); responds with the pre-update object. Missing row: `.single()` throws, so the `403` branch is not reached for nonexistent IDs.
- Public (no auth) routes: `/api/stocks/search`, `/test-finnhub/:ticker`, `/test-search/:query`, `/:ticker/history`, `/api/news/search`. Error bodies include `apiKey: 'Present'/'Missing'`; news route reports `FINNHUB_API_KEY`, not `NEWS_API_KEY`.
- Logging: auth middleware logs first 30 chars of `Authorization` header; frontend logs 20 chars of token and `VITE_SUPABASE_ANON_KEY` (`App.jsx`).
- Frontend: `Promise.allSettled` on StockDetail/MarketCalendar; Dashboard falls back to random sample data in `components/dashboard/StockDetail.jsx`.

## 6. Testing and quality
- Test files: 0. Test framework: none in either `package.json`. CI config: none. Linting: `eslint` script and devDeps in frontend only; `eslint.config.js` is gitignored and absent, so lint is not runnable [unverified]. No sanitizers.
- Verification is manual: `walkthrough.md` checklist (login, dashboard, prices, portfolio, news) and `GET /api/health`.
- Not tested: auth middleware, ownership checks, price math, API fallbacks, CORS, frontend.

## 7. Measured results
None. No benchmarks, load tests, or timings in the repo. Only configured values: backend timeout 7000 ms, frontend timeout 10000 ms, price-refresh interval 5 min (unused), 1000 ms inter-call delay, search cap 10.

## 8. Known limitations / next steps (from code)
- Wire `startPeriodicUpdates` or a Vercel cron; `setInterval` is unreliable on serverless [reasoning, not in repo].
- Real price history: `GET /:ticker/history` returns a **random walk** around the current quote (`Math.random()`), with a hardcoded `100` fallback.
- Add missing endpoints the frontend calls (section 10), asset PUT/DELETE, a field allow-list for PUT, auth on public routes, input validation, tests, README.
- Remove dead code: empty `store/stockSlice.js`, unused `store.js`, `config/database.js`, `migrations/init.js`, `scripts/migrate.js` (Railway `.env.railway`), duplicated axios instances (`AddStockModal.jsx`, `Sidebar.jsx`), commented chart code in `Dashboard.jsx`.
- Portfolio search debounce is ineffective: `handleSearchChange` returns a cleanup function from an event handler, so no timer is cancelled.

## 9. Likely interview questions
1. How does a request authenticate? -> `middleware/auth.js`, `services/api.js`.
2. How is one user's data isolated from another's? -> `routes/stocks.js` `.eq('user_id')`, PUT/DELETE checks.
3. Why service-role key, and what if a filter is missed? -> `.env.example`, `routes/*.js`.
4. How do prices stay current? -> `stockPriceService.js` `updateStockPrices` (not started).
5. What happens when Finnhub is down? -> `POST /api/stocks` fallback; `getStockQuote` returns null.
6. How did you run Express on Vercel? -> `api/index.js`, `server.js:59`, `backend/vercel.json`.
7. How is CORS configured and why `FRONTEND_URL`? -> `server.js:15-39`.
8. How do you compute gain %? -> `routes/stocks.js` `/summary`; `Dashboard.jsx` `percentageGain`.
9. How would you test this? -> no tests; services are mockable via axios.
10. What did you do about rate limits/timeouts? -> `timeout: 7000`, 1000 ms delay.

## 10. Discrepancies and unverified claims
- `walkthrough.md` says listen is guarded with `VERCEL !== '1'`; code uses `NODE_ENV !== 'production' || VERCEL !== '1'`.
- `frontend/.env.example` points `VITE_API_BASE_URL` to an Onrender URL; docs deploy to Vercel. `scripts/migrate.js` references Railway. Which entry (`api/index.js` vs `backend/vercel.json`) is live: [unverified].
- Frontend calls backend routes that do not exist: `/stocks/:ticker/historical`, `/quote`, `/profile`, `/metrics`, `/news`, `/stocks/calendar/earnings`, `/stocks/calendar/ipo`, `/stocks/market/status`. Backend has only `/:ticker/history`. Calendar, ticker detail, and Dashboard history therefore rely on failure paths/sample data.
- `/stock/:id` route renders `pages/StockDetail.jsx` without its `ticker` prop (`App.jsx:100`), so it never fetches.
- `OtherAssets.jsx` edit/delete call `/stocks/:id` and undefined `fetchStocks()`; backend has no asset PUT/DELETE.
- Gold/silver price = `USDXAU / 28.34`; troy ounce is 31.1035 g (28.35 g is avoirdupois). Whether the API quotes per troy ounce is [unverified].
- Redux (`@reduxjs/toolkit`, `react-redux`) is a dependency but no `Provider`; `stockSlice.js` is 0 bytes.
- `@tremor/react`, `framer-motion`, `react-icons`, `@heroicons/react` are runtime imports but listed in devDependencies.
- `watchlists` table and `is_in_watchlist` exist, but no watchlist route/page; `Watchlist` import is commented out. `/reset-password` is used in `AuthContext.jsx` but not routed.
- `percentageGain` in `Dashboard.jsx` is 0/0 (NaN) for an empty portfolio [from reading, not run].
- `routes/news.js` requests fixed symbols `TSLA,AMZN,MSFT`, not the user's holdings.
- Not found: README, tests, benchmarks, git history, DB schema, RLS policies, Node version.
