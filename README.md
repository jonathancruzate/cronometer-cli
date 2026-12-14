# `crono` — Cronometer CLI (Read + Write via Verified Mobile V2/V3 APIs)

Single-file Python 3 CLI talking to Cronometer's verified mobile V2 RPC API (`https://mobile.cronometer.com/api/v2/`) and V3 REST API (`https://mobile.cronometer.com/api/v3/`), reconstructed via Dart AOT disassembly (`AUTH-FINDINGS-2.md`) and live-verified end-to-end on 2026-10-18.

---

## Installation & Setup

### Requirements
- Python 3.9+
- `requests` (`pip install -r requirements.txt`)

```bash
cd <workspace>/cronometer-cli
pip install -r requirements.txt
python3 crono.py --help
```

---

## Global Flags

All global flags are passed before the command group:

- `--json` — Emit machine-readable JSON output to stdout (and JSON error objects to stderr).
- `--base-url URL` — Override the mobile API V2 base URL (default: `https://mobile.cronometer.com/api/v2/`, or `CRONOMETER_BASE_URL` env var; `/api/v2/` is automatically mapped to `/api/v3/` for V3 calls).
- `--session-file PATH` — Override the session file location (default: `~/.config/cronometer-cli/session.json`, or `CRONOMETER_SESSION_FILE` env var).

---

## Authentication Flow & Session Format

### Primary Mobile Login (`auth login`)
1. Reads credentials from `CRONOMETER_USER` and `CRONOMETER_PASS` environment variables, or prompts interactively (`getpass` for password). Credentials and tokens are **never** hardcoded or printed to stdout/stderr.
2. Reads optional 6-digit 2FA TOTP code from `--totp` or `CRONOMETER_TOTP` (sent in `"userCode"`). If 2FA is required and not provided, the server returns `{"error": "TOTP_CODE_REQUIRED"}`.
3. Sends `POST https://mobile.cronometer.com/api/v2/login` with the full Android v4.58.3 (build 3541) JSON body:
   - `"email"`, `"password"`, `"timezone"`, `"userCode"`, `"build": "4.58.3 b3541-a"`, `"device"`, `"firebaseToken": null`
   - `"auth": {"userId": null, "token": null, "api": 3, "os": "Android", "build": "3541", "flavour": null}`
   - `"lastSeen": 0`, `"config": {"call_version": 4}`
4. Extracts `id` (integer `userId`) and `sessionKey` (32-character token) from the HTTP 200 JSON response and saves them to `~/.config/cronometer-cli/session.json` with `0600` permissions:
   ```json
   {
     "lastLoginAt": "2026-10-18T20:25:00+00:00",
     "sessionKey": "<32_CHAR_TOKEN>",
     "updatedAt": "2026-10-18T20:25:00+00:00",
     "userId": 1234567
   }
   ```

### Session Validation (`auth status`)
- Sends a session-resume `POST https://mobile.cronometer.com/api/v2/login` (`API::loginWithSessionKey` shape: no `email`/`password`, `auth` populated with saved `userId` and `token: sessionKey`) and reports whether the session is active.

### Legacy Web Login (`auth web-login`)
- Preserved separately as `python3 crono.py auth web-login [--totp TOTP]` (`GET /login/` for `anticsrf` + `POST https://cronometer.com/login`), reading optional 2FA code from `--totp` or `CRONOMETER_TOTP` and storing web cookies in the session file.

---

## Mobile API Endpoint Map: V2 RPC vs V3 REST

| Command | API Layer | Method & Path | Auth Mechanism | Verification Status |
|---|---|---|---|---|
| `auth login` | **V2 RPC** | `POST /api/v2/login` (with `email` + `password`) | `body["auth"]` (`null` userId/token) | **Live-verified** |
| `auth status` | **V2 RPC** | `POST /api/v2/login` (no `email`/`password`) | `body["auth"]` (`{userId, token}`) | **Live-verified** |
| `diary show` | **V2 RPC** | `POST /api/v2/get_diary` + `POST /api/v2/get_foods` | `body["auth"]` + `lastSeen: 0` | **Live-verified** |
| `diary add` | **V2 RPC** | `POST /api/v2/get_diary` (when `--order` is omitted) → `POST /api/v2/add_serving` (`config: {call_version: 2}`) | `body["auth"]` + `lastSeen: 0` | **Live-verified** |
| `diary delete` | **V2 + V3** | `POST /api/v2/get_diary` → `DELETE /api/v3/user/{userId}/diary-entries` → `POST /api/v2/get_diary` | V2 `body["auth"]` + V3 `X-CRONO-SESSION` | **Live-verified (204)** |
| `diary export` | **V2 RPC** | `POST /api/v2/get_diary` + `POST /api/v2/get_foods` (per day in range) | `body["auth"]` + `lastSeen: 0` | Composed over live-verified `get_diary` |
| `food search` | **V3 REST** | `GET /api/v3/user/{userId}/food-search/string?query=<q>&selectedTab=ALL` | Header `X-CRONO-SESSION` + `X-CRONO-APP-*` | **Live-verified** |
| `food custom` | **V2 RPC** | `POST /api/v2/get_myfoods` (`config: {call_version: 2}`) | `body["auth"]` + `lastSeen: 0` | AOT-reconstructed (response shape unverified live) |
| `targets show` | **V3 REST** | `GET /api/v3/user/{userId}/targets` | Header `X-CRONO-SESSION` + `X-CRONO-APP-*` | **Live-verified (57-item list)** |
| `biometric log` | **V2 RPC** | `POST /api/v2/get_diary` → `POST /api/v2/add_biometric` | `body["auth"]` + `lastSeen: 0` | AOT-reconstructed |
| `biometric search` | **V2 RPC** | `POST /api/v2/get_metrics` (`{"includeForest": true}`) | `body["auth"]` + `lastSeen: 0` | AOT-reconstructed |

---

## Commands & Examples

### 1. `auth login` (and `auth web-login`)
```bash
export CRONOMETER_USER="user@example.com"
export CRONOMETER_PASS="..."
python3 crono.py auth login

# With 2FA TOTP:
python3 crono.py auth login --totp 123456

# Legacy web-form login (kept separate):
python3 crono.py auth web-login
python3 crono.py auth web-login --totp 123456
```

### 2. `auth status`
Validate cached `userId` + `sessionKey` via V2 session-resume:
```bash
python3 crono.py auth status
python3 crono.py --json auth status
```

### 3. `diary show [--date YYYY-MM-DD]`
Fetch diary entries (`POST /api/v2/get_diary`), resolve food names via `POST /api/v2/get_foods` when needed, and render entries + `summary.consumed` totals (`kcal`, `protein_g`, `carbs_g`, `fat_g`):
```bash
python3 crono.py diary show
python3 crono.py diary show --date 2026-10-17
python3 crono.py --json diary show --date 2026-10-17
```

### 4. `diary add`
Add a food serving entry (`POST /api/v2/add_serving`).
Note: `--date` and `--time` (`HH:MM` or `HH:MM:SS`) are **required explicit flags** and never default to today/now. `--amount` is in grams. Live writes pre-fetch `POST /api/v2/get_diary` to compute the next packed order unless `--order` is passed.
```bash
# Dry-run (prints exact V2 request body without network call):
python3 crono.py diary add \
  --food-id 464785 \
  --measure-id 1072753 \
  --amount 210 \
  --date 2026-10-18 \
  --time 08:30 \
  --dry-run

# Live write:
python3 crono.py diary add \
  --food-id 464785 \
  --measure-id 1072753 \
  --amount 210 \
  --date 2026-10-18 \
  --time 08:30
```

**Diary groups (fixed 2026-11-19):** this account's groups in display order are Previous Day (0), 12:00 AM (1), 8:00 AM (2), 12:00 PM (3), 4:00 PM (4), Next Day (5), Biometrics & Exercise (6), Supplements (7). Cronometer encodes an entry's group in its `order` field as `(group << 16) + sequence_within_group` (sequence starts at 1); `get_diary` returns no groupId, and the server stores `order` verbatim. An add with no `order` therefore lands at order 0, displayed under **Previous Day**, regardless of its time. That was the pre-fix behavior, repaired in place via `POST /api/v2/edit_serving` (see `CronoClient.edit_serving_order`). Current behavior: a plain `diary add` reads the day's diary, picks the time-of-day group for `--time` (00:00-07:59 -> 1, 08:00-11:59 -> 2, 12:00-15:59 -> 3, 16:00-23:59 -> 4), and uses the next free sequence in that group. `--group-id N` / `--group N` overrides the group (same sequence logic); meds and supplements must pass `--group-id 7`. `--order` passes a raw packed value through untouched. `biometric log` always uses group 6. Groups 0 and 5 are explicit adjacent-day allocation only, never a default.

### 5. `diary delete`
Delete a diary entry by `--serving-id` (alias `--entry-id`) and `--date` (`DELETE /api/v3/user/{userId}/diary-entries`). Fetches that day's diary first to locate the exact entry object, sends the V3 `DELETE` (204 No Content), and re-fetches the diary to verify removal (supports `--dry-run`):
```bash
python3 crono.py diary delete --serving-id 5312075123 --date 2026-10-18 --dry-run
python3 crono.py diary delete --serving-id 5312075123 --date 2026-10-18
```

### 5b. `diary export` (added 2026-10-26, CLI full-enhancement pass)
Export diary entries across a date range, composed purely over the verified `get_diary` plumbing (no new endpoints/auth). Optional flags: `--from YYYY-MM-DD` (default: today), `--to YYYY-MM-DD` (default: `--from`), and `--format {json,csv}` (default: `json`; passing global `--json` forces JSON output):
```bash
python3 crono.py diary export --from 2026-10-20 --to 2026-10-26 --format json
python3 crono.py diary export --from 2026-10-25 --format csv
```
Max range 366 days. Composition verified offline against a stubbed diary (incl. Exercise/Note-type entry passthrough — `diary show` surfaces those entry types and `diary delete` already handles their IDs). Live run 2026-10-26 reached the API and failed only on the expired saved session (`auth status`: "Token Authorization failed"); re-run `auth login` to use it live.

**Exercise logging / diary notes — checked, not implemented (2026-10-26):** the app binary contains `add_exercise` / `add_note` RPC names (libapp-strings), but their payload schemas are documented nowhere in this repo (unlike `add_serving`/`add_biometric`, whose shapes were reverse-engineered and live-verified), and the saved session was expired at check time, so a guessed write could neither be verified nor reliably cleaned up. Not shipped; revisit after a session refresh with a payload-capture pass.

### 6. `food search QUERY`
Search foods (`GET /api/v3/user/{userId}/food-search/string?query=QUERY&selectedTab=ALL`) and render `id`, `name`, `source`, `measureId`, and `measureDisplayName`:
```bash
python3 crono.py food search "banana"
python3 crono.py --json food search "greek yogurt"
```

### 7. `food custom`
List user-created custom foods, recipes, and meals via `POST /api/v2/get_myfoods` (note: endpoint name and parser `MyFood::buildMyFoods` are AOT-verified, though live response item fields are unverified on an account with custom foods):
```bash
python3 crono.py food custom
```

### 8. `targets show`
Show user nutrient targets (`GET /api/v3/user/{userId}/targets`, returning a list of 57 target objects):
```bash
python3 crono.py targets show
python3 crono.py --json targets show
```

### 9. `biometric log`
Log a biometric measurement (`POST /api/v2/add_biometric`). `--date` and `--time` (`HH:MM` or `HH:MM:SS`) are required explicit flags; optional `--unit-id UNIT_ID` defaults to `1` (`--dry-run` prints the payload without sending). Live writes pre-fetch `POST /api/v2/get_diary` to assign the next sequence in group `6` (`Biometrics & Exercise`):
```bash
python3 crono.py biometric log \
  --metric-id 1 \
  --value 75.4 \
  --date 2026-10-18 \
  --time 07:00 \
  --dry-run
```

### 10. `biometric search [QUERY]`
List biometric metric definitions (`POST /api/v2/get_metrics` with `{"includeForest": true}`) and filter by `QUERY`:
```bash
python3 crono.py biometric search
python3 crono.py biometric search "Weight"
```

---

## Error Handling & Security
- **Top-level `"error"` in HTTP 200 JSON**: Raised as `CronoError` (`API error: <message>`), matching `_MixinApplication5&Object&APIService::handleHttpPostResponse`.
- **Legacy `{"result": "FAIL", "error": "..."}`**: Also raised as `CronoError`.
- **HTTP 401 / 403**: Reports `session missing or expired, run auth login`.
- **Secret Protection**: `sessionKey` and `password` values are never printed in CLI output, error messages, or `--dry-run` payloads.
- **Timeouts**: All HTTP calls use a strict 20-second timeout.

---

## Running Offline Unit Tests
```bash
python3 -m unittest discover -s tests -v
```

---

## Session durability (added 2026-11-09)

The mobile sessionKey has a fixed ~7–8 day lifetime from mint; use does not extend it. Full analysis: `DURABILITY.md`. The CLI now self-heals:

- **Rotation persistence:** if a session-resume response carries a rotated `sessionKey`, `auth status` saves it (previously discarded).
- **Heal in place:** a failed `auth status` triggers one automatic re-login from stored credentials, then re-checks (`healed: true`).
- **Auto-relogin + retry:** any non-`auth` command failing with an auth error is retried once after an automatic re-login (auth failures happen before endpoint dispatch, so no double-posting). Kill switch: `CRONO_NO_AUTOLOGIN=1`.
- **Keep-alive:** `keepalive.py` runs daily (cron `cronometer-cli-keepalive`, ~05:30 America/New_York): resume check, proactive re-mint when the token is older than 5 days, heal-by-relogin if already dead. CLI flags: `--session-file`, `--state-file`, and `--max-age-days` (default `5`). State: `~/.config/cronometer-cli/keepalive-state.json` (or `CRONO_KEEPALIVE_STATE` env var; 0600, timestamps/booleans only). Exit codes: 0 healthy, 2 still dead after re-login, 3 no stored credentials yet.
- **Credentials:** `CRONOMETER_USER`/`CRONOMETER_PASS` env first, else the 0600 file `~/.config/cronometer-cli/credentials` (or `CRONOMETER_CREDENTIALS_FILE` env var; `email=` / `password=` lines; template: `credentials.example`). The loader refuses files with group/other permission bits. The password goes only to the login call — never printed, logged, or stored elsewhere.

---

## Install it with Muse

Just give this prompt to your Muse:

> "Install Cronometer CLI from https://github.com/jonathancruzate/cronometer-cli — read the README, install it, set it up for me, and show me how to use it."
