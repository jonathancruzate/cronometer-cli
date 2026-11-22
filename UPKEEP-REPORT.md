# Weekly Upkeep Audit Report — `cronometer-cli`

**Date:** 2026-11-22  
**Branch:** `remote-agent/upkeep-20261122`  
**Base commit:** `7c2771a` (`main`)

## Executive Summary

- **Test suite:** All 23 offline unit tests pass (`python3 -m unittest discover -s tests -v`: 19 in `tests/test_crono.py`, 4 in `tests/test_keepalive.py`).
- **Documentation sync:** `README.md` was updated to reconcile CLI `--help` flags, aliases, defaults, and environment variables, add `"lastLoginAt"` to the `session.json` example, and reflect the `POST /api/v2/get_diary` pre-fetch introduced in `7c2771a` (for `diary add` and `biometric log`) plus the previously missing `diary export` row in the endpoint map.
- **Stale markers / links / TODOs:** Zero `TODO`/`FIXME`/`XXX`/`HACK`/`TBD` comments exist anywhere in the repository (initial commits `fd0bda7` and `a6e897d` from `2026-10-19` are now 34 days old). All checked URLs resolve (`HTTP 200`).
- **Dependency hygiene:** `requirements.txt` contains only an unpinned `requests` requirement (no outdated pins in the repository); outdated host environment packages are listed below without upgrading anything.

---

## Findings by Severity

### Critical / High
- **None.**

### Medium (Fixed)
1. **Stale / incomplete Mobile API Endpoint Map in `README.md`:**
   - `diary add` and `biometric log` still showed single-endpoint flows (`POST /api/v2/add_serving` and `POST /api/v2/add_biometric`) after commit `7c2771a` (2026-11-19) added a `POST /api/v2/get_diary` pre-fetch (`_next_group_order`) to compute the next packed `(group_id << 16) + seq` order.
   - `diary export` was missing from the Mobile API Endpoint Map table despite being present in `crono.py diary --help` and documented in §5b.
2. **Missing CLI flags, aliases, defaults, env vars, and session field in `README.md`:**
   - `auth web-login` omitted `[--totp TOTP]` and `CRONOMETER_TOTP`.
   - `diary add` omitted the `--group` alias for `--group-id`.
   - `diary delete` omitted the `--entry-id` alias for `--serving-id`.
   - `diary export` omitted explicit documentation of optional flag defaults (`--from` defaults to today, `--to` defaults to `--from`, `--format` defaults to `json`).
   - `biometric log` omitted optional `--unit-id` (and the `POST /api/v2/get_diary` pre-fetch for group `6`).
   - `Session durability` omitted `keepalive.py` CLI flags (`--session-file`, `--state-file`, `--max-age-days`) and the `CRONO_KEEPALIVE_STATE` and `CRONOMETER_CREDENTIALS_FILE` environment variables.
   - The `session.json` example omitted `"lastLoginAt"`, which `CronoClient.login()` and `CronoClient.check_status()` (on key rotation) write via `save_session_data`.

### Low / Informational (Not Changed)
1. **Minor staleness in `crono.py` `--help` strings:**
   - `crono.py:1527` (`diary show --date`) says `defaults to today for 'diary show' only`, whereas `diary export --from` (`crono.py:1546`) also defaults to today (`default: today`).
   - `crono.py:1536` (`diary add --group-id` / `--group`) still describes the option as `Optional diary meal group / order`, whereas `7c2771a` separated `--group-id` (packed into `(group_id << 16) + seq`) from `--order` (raw packed value).
   - Deliberately left unchanged per the non-goal of no CLI changes.
2. **Post-delete verification ID mismatch in `crono.py` (`delete_diary_entry`):**
   - Pre-delete lookup (`crono.py:889`) checks `servingId`, `biometricId`, `exerciseId`, `noteId`, and `id`, whereas post-delete verification (`crono.py:914`) checks only `servingId`, `biometricId`, and `id` (omitting `exerciseId` and `noteId`). If an Exercise or Note entry lacks `id`, `still_present` would evaluate to `False` even if deletion failed. Kept unchanged per the no-CLI-behavior-changes constraint.
3. **Dependency hygiene (`requirements.txt` & host packages):**
   - `requirements.txt` lists a single unpinned requirement (`requests`), and there are no lockfiles, `pyproject.toml`, or `setup.py`, so there are no outdated pins in the repo.
   - On the audit host (`Python 3.11.2`), installed packages lag PyPI upstream (see table in §4 below).
4. **Minimum Python version (`README.md:10`):**
   - Documents `Python 3.9+`. Static AST parsing (`ast.parse(..., feature_version=(3, 9))`) passes for all 4 Python files (`crono.py`, `keepalive.py`, `tests/test_crono.py`, `tests/test_keepalive.py`). However, Python 3.9 reached EOL in Oct 2025 (and Python 3.10 in Oct 2026), and latest upstream `requests` (`2.34.2`) declares `Requires-Python >=3.10`. Left unchanged to avoid altering the documented floor without maintainer sign-off.
5. **Client build / User-Agent constants (`crono.py`, `README.md`, `tests/test_crono.py`):**
   - `APP_VERSION = "4.58.3"`, `APP_BUILD_NUMBER = "3541"`, `APP_BUILD_STRING = "4.58.3 b3541-a"`, and `User-Agent: Dart/3.11 (dart:io)` are consistent across `crono.py`, `README.md`, and `tests/test_crono.py`. Wire-protocol values intentionally preserved.
6. **Untracked provenance / local workspace references:**
   - `AUTH-FINDINGS.md` (`DURABILITY.md:10`, `crono.py:102`), `AUTH-FINDINGS-2.md` (`README.md:3`, `DURABILITY.md:9,17`, `crono.py:112,666,1746`), and local workspace paths (`~/workspace/cronometer-cli`, `~/workspace/nutrition/cronometer-notes.md`, `~/.config/agent-google/password` in `README.md:14` and `DURABILITY.md:11,13`) are plain-text/inline-code historical citations rather than broken Markdown links; preserved.
7. **Permissions wording nuance in `credentials.example`:**
   - `credentials.example:8-9` states `crono.py REFUSES to read the file unless its permissions are exactly 0600`, whereas `crono.py:156` checks `mode & 0o077` (rejecting any group/other permission bits, so `0400` would also pass). Preserved because `0600` is the intended practical mode.
8. **Unit test coverage gaps after `7c2771a`:**
   - All 23 existing tests pass, though `diary_group_for_time` (across all 4 time buckets), `--group-id`/`--order` overrides, `_next_group_order` sequence increment with existing entries, `CronoClient.edit_serving_order`, and `diary export` (`json`/`csv` and 366-day validation) do not yet have dedicated unit tests.

---

## Audit Details

### 1. README and Docs vs. CLI `--help` Surface
Verified `python3 crono.py --help`, all 5 command groups (`auth`, `diary`, `food`, `targets`, `biometric`), all 12 leaf subcommands, and `python3 keepalive.py --help` against `README.md`, `DURABILITY.md`, and `credentials.example`:
- **Global flags:** `--json`, `--base-url BASE_URL` (default `https://mobile.cronometer.com/api/v2/`, env `CRONOMETER_BASE_URL`), `--session-file SESSION_FILE` (default `~/.config/cronometer-cli/session.json`, env `CRONOMETER_SESSION_FILE`).
- **Subcommands verified:**
  - `auth login [--totp TOTP]`
  - `auth web-login [--totp TOTP]`
  - `auth status`
  - `diary show [--date DATE]`
  - `diary add --food-id FOOD_ID --measure-id MEASURE_ID --amount AMOUNT --date DATE --time TIME [--group-id GROUP_ID | --group GROUP_ID] [--order ORDER] [--dry-run]`
  - `diary delete --serving-id SERVING_ID | --entry-id SERVING_ID --date DATE [--dry-run]`
  - `diary export [--from FROM_DATE] [--to TO_DATE] [--format {json,csv}]`
  - `food search query`
  - `food custom`
  - `targets show`
  - `biometric log --metric-id METRIC_ID --value VALUE [--unit-id UNIT_ID] --date DATE --time TIME [--dry-run]`
  - `biometric search [query]`
- **Keep-alive CLI (`keepalive.py --help`):** `--session-file SESSION_FILE`, `--state-file STATE_FILE` (default `~/.config/cronometer-cli/keepalive-state.json`, env `CRONO_KEEPALIVE_STATE`), `--max-age-days MAX_AGE_DAYS` (default `5`), and exit codes `0` / `2` / `3`.

### 2. Test Suite
- Command: `python3 -m unittest discover -s tests -v`
- Result: **23/23 tests passed** (`19` in `tests/test_crono.py`, `4` in `tests/test_keepalive.py`).
- No failing tests were found; no real CLI bugs caused test failures. (Note: `pytest` is not installed on the audit host, and bare `python3 -m unittest discover -v` discovers 0 tests because `tests/` has no `__init__.py`; `README.md` already documents `-s tests`.)

### 3. Stale Version Strings, Dead Links, and TODO/FIXME Comments
- **`TODO` / `FIXME` / `XXX` / `HACK` / `TBD` comments:** `0` matches across all tracked files (initial commits `fd0bda7` / `a6e897d` from `2026-10-19` are 34 days old).
- **Version strings:** `APP_VERSION = "4.58.3"`, `APP_BUILD_NUMBER = "3541"`, `APP_BUILD_STRING = "4.58.3 b3541-a"` in `crono.py` match `README.md` and `tests/test_crono.py`.
- **External links & endpoints:**
  - `https://github.com/jonathancruzate/cronometer-cli` → `HTTP 200`
  - `https://cronometer.com/login/` → `HTTP 200` (`README.md` and `crono.py:573-574` use `/login/` for `GET` and `/login` for `POST`)
  - `https://mobile.cronometer.com/api/v2/` and `https://mobile.cronometer.com/api/v3/` match `crono.py:20-21`.

### 4. Dependency Hygiene
- `requirements.txt` contains a single unpinned entry (`requests`), so there are no outdated pins in the repository.
- Outdated HTTP stack packages installed in the audit host environment (`Python 3.11.2`):

| Package | Host Installed | PyPI Latest | Notes |
|---|---|---|---|
| `requests` | `2.28.1` | `2.34.2` | PyPI latest declares `Requires-Python >=3.10` |
| `urllib3` | `1.26.12` | `2.8.0` | Major version behind (`1.x` → `2.x`) |
| `certifi` | `2022.9.24` | `2026.11.20` | CA bundle ~4 years behind upstream |
| `charset-normalizer` | `3.0.1` | `3.5.2` | Minor versions behind |
| `idna` | `3.3` | `3.20` | Minor versions behind |

---

## What Was Changed
- **`README.md`:**
  - Added `"lastLoginAt"` to the `session.json` example.
  - Added `[--totp TOTP]` and `CRONOMETER_TOTP` to `auth web-login`.
  - Updated the Mobile API Endpoint Map (`diary add` and `biometric log` `get_diary` pre-fetch; added `diary export` row).
  - Documented `--group` alias (`diary add`), `--entry-id` alias (`diary delete`), optional flag defaults (`diary export`), and `--unit-id` plus `get_diary` pre-fetch (`biometric log`).
  - Documented `keepalive.py` CLI flags (`--session-file`, `--state-file`, `--max-age-days`) plus `CRONO_KEEPALIVE_STATE` and `CRONOMETER_CREDENTIALS_FILE`.
- **`UPKEEP-REPORT.md`:** Added this audit report at the repository root on branch `remote-agent/upkeep-20261122`.

## What Was Deliberately Not Changed (and Why)
- **`crono.py`, `keepalive.py`:** No CLI behavior changes or help-string rewrites were made per audit non-goals (`delete_diary_entry` verification gap, `--date`/`--group-id` help text nuances, and client version constants were documented only).
- **`tests/test_crono.py`, `tests/test_keepalive.py`:** All 23 existing tests pass; new tests for `7c2771a` features were not added since adding new features/behavior changes is out of scope.
- **`requirements.txt`:** Kept `requests` unpinned rather than adding pins or upgrading packages that could alter HTTP/CLI behavior.
- **`DURABILITY.md`, `credentials.example`:** Accurately describe the durability design and template; historical provenance references (`AUTH-FINDINGS*.md`, local workspace paths) and recommended `0600` wording were preserved.
