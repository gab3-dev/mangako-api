# MangaKo API

Rust API for the MangaKo app.

[![Tests](https://github.com/gab3-dev/mangako-api/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/gab3-dev/mangako-api/actions/workflows/ci.yml)
[![Release image](https://github.com/gab3-dev/mangako-api/actions/workflows/docker.yml/badge.svg?branch=master)](https://github.com/gab3-dev/mangako-api/actions/workflows/docker.yml)

The API provides a local catalog with MangaDex search and refresh fallback, manual catalog management, and locally mirrored cover assets.

## Database

Start PostgreSQL:

```sh
docker compose up -d postgres
```

Start PostgreSQL and the API:

```sh
docker compose up --build
```

Default local connection string:

```sh
postgres://mangako:mangako@localhost:5432/mangako_api
```

Migrations live in `migrations/` and are intended to be compatible with `sqlx`.

## Run The API

```sh
DATABASE_URL=postgres://mangako:mangako@localhost:5432/mangako_api \
API_READ_TOKEN=replace-with-a-unique-32-character-read-token \
API_WRITE_TOKEN=replace-with-a-different-32-character-write-token \
cargo run
```

The API listens on `127.0.0.1:3000` by default. Override it with `HTTP_ADDR`.
When running through Docker Compose, it is exposed on `localhost:3000`.

## Authentication

Read routes require `API_READ_TOKEN`. Catalog mutations, uploads, and `refresh=true` require the separate server-only `API_WRITE_TOKEN`; do not distribute it to the Android app.

Send it as a Bearer token:

```sh
curl -H 'Authorization: Bearer replace-with-the-read-token' 'http://localhost:3000/mangas?title=frieren'
```

Public routes do not require a token: `GET /health`, `GET /docs`, and `GET /api-docs/openapi.json`.

## Operations

Production startup enables structured request logs and an in-memory response cache for successful catalog `GET` requests.

Default settings:

```env
CACHE_TTL_SECONDS=600
CACHE_MAX_ENTRIES=1000
CACHE_MAX_BYTES=67108864
RUST_LOG=mangako_api=info,tower_http=info
```

- Cacheable responses include `X-Cache: MISS` on the first request and `X-Cache: HIT` while cached.
- Responses larger than the total byte budget include `X-Cache: BYPASS` and are not stored.
- `CACHE_TTL_SECONDS=0` disables response caching.
- Searches without a title use a response-specific cache TTL of 6 hours.
- MangaDex volume synchronization is cached per manga for 6 hours and is invalidated by local catalog edits.
- Requests with `refresh=true` bypass and invalidate cached pages for that endpoint.
- `GET /stats/mangadex-fallback` requires an API token and reports `catalogRequests`, `fallbackRequests`, and `fallbackRate` since the API process started. A request counts as a fallback at most once, including when serving stale local manga or volumes after MangaDex fails.
- `GET /stats/requests` requires the read token and reports seven-day totals for catalog API requests plus MangaDex attempts, successes, and failures. Metrics are aggregated by UTC hour and survive API restarts.

Cache state is local to each API process. A multi-instance deployment should move caching to a reverse proxy, CDN, API gateway, or shared Redis-backed implementation.

Fallback statistics are process-local and reset when the API restarts. Request metrics are retained in PostgreSQL as hourly aggregates; retain or export them externally for history beyond the seven-day endpoint window.

Catalog requests are rate-limited in the API, and outbound MangaDex calls are serialized with a 250 ms minimum interval (at most four requests per second). A `429` or `403` opens a shared circuit breaker immediately; other failures open it after three consecutive errors. After a cooldown, one half-open probe is allowed. A failed probe reopens the circuit with exponential backoff, capped at one hour, and the API serves local fallback data when available. Set `MANGADEX_PROXY_URL` to an `http://` or `https://` proxy when MangaDex traffic must use a separate egress; it affects only MangaDex catalog calls and the asynchronous MangaDex cover downloader.

Every response receives an `X-Request-Id`, and request logs include request ID, method, URI, status, and latency. Authorization headers are not logged. MangaDex requests use a 5-second connection timeout and a 15-second total timeout.

## ARM64

CI publishes a `linux/amd64` image and runs an ARM64 smoke test. See `docs/arm64-deployment.md` for GHCR deployment, cache sizing, and PostgreSQL migration instructions.

## Cover Storage

Production stores cover files in a persistent Docker volume and serves them publicly through Caddy at `/media/*`. The API never proxies image bytes.

- MangaDex covers are queued for asynchronous mirroring after catalog synchronization. Existing MangaDex records are queued at startup as an incremental backfill. Downloads are globally serialized through PostgreSQL and start no more than once per second; `429` and `403` pause a failed cover for at least 30 minutes.
- Each stored cover has an original asset and a JPEG thumbnail with a maximum width of 512 pixels. Thumbnail keys use the MangaDex-style `.512.jpg` suffix.
- JSON responses preserve `sourceUrl` as provenance and fallback. `imageUrl` and `thumbnailUrl` are populated when the local asset is ready; `assetStatus` reports `pending`, `ready`, or `failed`.
- Manual multipart uploads accept JPEG, PNG, and WebP. Files are size-limited, decoded for validation, hashed with SHA-256, and written using immutable keys.

Production defaults:

```env
COVER_STORAGE_DIR=/var/lib/mangako/covers
COVER_PUBLIC_BASE_URL=https://mangako-api.kostudio.io/media
MAX_COVER_UPLOAD_BYTES=8388608
```

Back up the `cover-data` Docker volume together with PostgreSQL. Removing that volume removes locally mirrored images but does not remove their MangaDex source URLs.

## Endpoints

### Mercado Livre offers

The Mercado Livre integration is currently disabled in the deployed API; the route is unavailable and OAuth renewal is stopped. The following describes the retained integration for future use.

`GET /shopping/mercado-livre/offers?title=Frieren&volume=15&locale=pt-BR`
accepts the existing API read token and returns a camelCase response with
`query`, `fetchedAt`, `volumeSpecific`, and `offers`. Each offer includes the
listing ID, catalog title, price, optional original price/discount, currency,
thumbnail, condition, and an official product page link.

Configure `MERCADOLIBRE_ACCESS_TOKEN` only on the backend. It is optional:
without credentials the shopping route returns `503`, while existing catalog
routes remain available. Upstream errors return `502`.

#### Automatic OAuth renewal

For unattended operation, configure `MERCADOLIBRE_CLIENT_ID` and
`MERCADOLIBRE_CLIENT_SECRET` on the backend. Seed a new installation with the
latest `MERCADOLIBRE_REFRESH_TOKEN` and optionally `MERCADOLIBRE_ACCESS_TOKEN`
and its RFC3339 `MERCADOLIBRE_ACCESS_TOKEN_EXPIRES_AT`. If expiry is unknown,
the backend renews immediately to learn it. The user authorization must include
`offline_access`. Never distribute these credentials to Android clients.

The private `mercadolivre_oauth_tokens` PostgreSQL table is the source of truth
after bootstrap. Rotated access/refresh tokens and expiry are committed together
before use. Startup never overwrites persisted tokens with stale environment
values. Keep the PostgreSQL volume/backups private; they contain OAuth secrets.

A server task checks expiry every 30 seconds and renews within the final minute.
Requests also check expiry and refresh once on an upstream `401`, retrying the
GET at most once. Database row locking coordinates API instances and concurrent
requests. Failed exchanges have a 60-second cooldown; `invalid_grant`,
`invalid_client` and `unauthorized_client` require operator intervention and
are not retried indefinitely. OAuth failures return a credential-free `503`.

If the account revokes authorization, obtain a new authorization-code grant,
update the seed environment values, stop all API instances, remove only the
affected client ID from `mercadolivre_oauth_tokens`, and restart the API to
bootstrap the new grant. Do not reuse refresh tokens from old `.env` files:
Mercado Livre refresh tokens are single-use and rotate on each exchange.

Without client ID/secret, static access-token mode remains supported.
An optional `mangaRef` (MangaKo ID, slug or MangaDex ID) resolves localized
display titles through the local catalog. The client searches the books domain
by series name, then checks the series and exact volume locally. Products with
no item collection (`404`) are skipped; unrelated series, guidebooks and bundles
are excluded.
The client uses `products/search` and `products/{id}/items`; product-page links
show the catalog product rather than guaranteeing selection of a particular seller.

### Catalog

- `GET /docs`: Swagger UI.
- `GET /api-docs/openapi.json`: OpenAPI JSON specification.
- `GET /health`: returns `ok`.
- `GET /stats/mangadex-fallback`: requires API token. Returns MangaDex fallback statistics since process start.
- `GET /stats/requests`: requires the read token. Returns seven-day catalog request and MangaDex outcome totals.
- `POST /mangas`: requires API token. Creates a local-only manga, including metadata, localizations, aliases, and general covers. Local-only manga are never refreshed from MangaDex and are returned by title search before MangaDex is queried.
- `PATCH /mangas/{id_or_slug}` and `DELETE /mangas/{id_or_slug}`: require the write token. Update catalog metadata partially or soft-delete a manga.
- `POST /mangas/{id_or_slug}/covers`: requires API token. Adds a general cover by external `sourceUrl` or internal `storageKey`; setting `isPrimary` replaces the current primary cover.
- `POST /mangas/{id_or_slug}/covers/upload`: requires the write token. Accepts a `multipart/form-data` `file` plus optional `fileName`, `locale`, `volume`, and `isPrimary` fields.
- `POST /mangas/{id_or_slug}/volumes`: requires API token. Adds a local volume cover by external `sourceUrl`. Numbered volumes are unique per normalized number and locale; fractional and unnumbered entries are special editions.
- `POST /mangas/{id_or_slug}/volumes/upload`: requires the write token. Accepts a `multipart/form-data` `file`, required `fileName`, and optional `locale` and `volume` fields.
- `PATCH /mangas/{id_or_slug}/volumes/{volume_id}` and `DELETE /mangas/{id_or_slug}/volumes/{volume_id}`: require the write token. Update or soft-delete a volume cover.
- `GET /mangas?title={title}&limit=10&offset=0&locale={locale}`: requires API token. Matching local-only manga are returned first; otherwise MangaDex defines search ordering and pagination, and its results are persisted locally. If MangaDex fails, the API returns a paginated local fallback. `locale` calculates `latestVolumeNumber` from that cover language; regional values are matched by base language (`pt` matches `pt-br`) and `original` selects the manga's original language. `/mangas/` with a trailing slash is also accepted.
- `GET /mangas?limit=10&offset=0`: requires API token. Returns MangaDex titles ordered by followed count. Successful pages are cached for 6 hours.
- `GET /mangas/{id_or_slug}?refresh=false&locale={locale}`: requires the read token. Returns one manga by internal UUID, MangaDex UUID, or slug. Records older than one day are refreshed from MangaDex; `refresh=true` forces the attempt and requires the write token. Stale local data is served if MangaDex is unavailable. `locale` calculates `latestVolumeNumber` from that cover language, falling back to the original language when needed.
- `GET /mangas/{id_or_slug}/volumes?limit=50&offset=0&refresh=false&locale={locale}`: requires API token. Returns regular volumes for `locale` plus active special editions in all languages, combined before stable ordering and pagination. Regional values match by base language (`pt` matches `pt-br`); `original` selects the manga's original language. An explicit `locale` does not fall back to another language for regular volumes. Without `locale`, it uses Japanese and falls back to the original language only when no active regular Japanese volumes exist; Japanese special editions do not block fallback. Deleted covers are excluded. Missing or stale volume data is synchronized from MangaDex. `refresh=true` forces a complete refresh and reconciles removed covers.

`MangaResponse.latestVolumeNumber` contains the highest regular synchronized numeric volume for `locale` when supplied. Without `locale`, it preserves the Japanese default and falls back to the original language, then MangaDex `lastVolume`, before cover synchronization.

## Initial Manga Catalog Model

- `mangas`: canonical manga records, optionally linked to MangaDex via `mangadex_id`.
- `manga_localizations`: one localized title and/or description per normalized language, for example `en`, `pt-br`, `ja`, and `ko`.
- `manga_aliases`: alternate titles per language for search and MangaDex ingestion.
- `manga_covers`: general cover metadata, source URLs, and optional local cover assets.
- `creators` and `manga_creators`: MangaDex authors/artists and their manga roles.
- `manga_volumes`: MangaDex or local cover records used as volume images, deduplicated by `(manga_id, volume_key, locale)` for numbered volumes.
- `manga_source_syncs`: source refresh bookkeeping for incremental sync from MangaDex.
- `cover_assets`: local original and thumbnail files, integrity metadata, mirroring state, and retry bookkeeping.

User library, progress, and ownership data are intentionally not modeled in this API yet.

## Tests

PostgreSQL is required for integration tests. Start it before running the full suite:

```sh
docker compose up -d postgres
cargo test
```
