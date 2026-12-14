# Weekly Upkeep Audit Report — `cronometer-cli`

**Scheduled Audit Date:** 2026-12-13 (completed 2026-12-14)  
**Branch:** `remote-agent/upkeep-20261213`  
**Base Commit:** `21283b2` (`origin/main`)

---

## Executive Summary

- **Docs vs. CLI `--help` Surface:** Audited `README.md`, `DURABILITY.md`, and `credentials.example` against `crono.py --help` (5 command groups, 12 leaf subcommands) and `keepalive.py --help`. Reconciled `README.md` to document missing CLI flags/aliases/defaults, environment variables, `POST /api/v2/get_diary` pre-fetches, the `diary export` endpoint map row, and `"lastLoginAt"` in the `session.json` example.
- **Test Suite:** All **23/23** offline unit tests pass (`python3 -m unittest discover -s tests -v`: 19 in `tests/test_crono.py`, 4 in `tests/test_keepalive.py`) with 0 failures and 0 errors. No tests needed fixing.
- **Stale Version Strings, Dead Links, and TODO/FIXME >30 Days:**
  - Zero `TODO`, `FIXME`, `XXX`, `HACK`, `TBD`, or `BUG` markers exist in any tracked file (repository history spans 2026-10-19 to 2026-11-30).
  - Checked public URLs (`https://github.com/jonathancruzate/cronometer-cli` and `https://cronometer.com/login/`) both returned `HTTP 200`.
  - Mobile client wire-protocol constants (`4.58.3`, `3541`, `4.58.3 b3541-a`, `Dart/3.11 (dart:io)`) are internally consistent across `crono.py`, `README.md`, and `tests/test_crono.py`.
- **Dependency Hygiene:** `requirements.txt` contains a single unpinned dependency (`requests`); there are no outdated pins, lockfiles, `pyproject.toml`, or `setup.py` in the repository. Outdated packages on the audit host (`Python 3.11.2`) are listed below without upgrading anything.

---

## Findings by Severity

### Critical / High
- **None.**

### Medium (Fixed)
1. **Stale / incomplete Mobile API Endpoint Map in `README.md`:**
   - `diary add` and `biometric log` listed only `POST /api/v2/add_serving` and `POST /api/v2/add_biometric`, omitting the `POST /api/v2/get_diary` pre-fetch (`_next_group_order`) introduced in `7c2771a` (2026-11-19).
   - `diary export` was missing from the Mobile API Endpoint Map table despite being implemented in `crono.py` and documented in §5b.
2. **Missing CLI flags, aliases, defaults, env vars, and session field in `README.md`:**
   - `auth web-login` omitted `[--totp TOTP]` and `CRONOMETER_TOTP` support (`crono.py:1515`).
   - `diary add` omitted the `--group` alias for `--group-id` (`crono.py:1536`), `HH:MM` or `HH:MM:SS` acceptance for `--time` (`crono.py:1535`), and the `get_diary` pre-fetch note when `--order` is omitted (`crono.py:795-799`).
   - `diary delete` omitted the `--entry-id` alias for `--serving-id` (`crono.py:1541`) and `--dry-run` mention (`crono.py:1543`).
   - `diary export` omitted explicit option defaults from `crono.py:1546-1548` (`--from` defaults to today, `--to` defaults to `--from`, `--format` defaults to `json`) and global `--json` precedence (`crono.py:1665`).
   - `biometric log` omitted optional `--unit-id` (defaults to `1`, `crono.py:348,1571`), `HH:MM` or `HH:MM:SS` for `--time` (`crono.py:1573`), `--dry-run` (`crono.py:1574`), and the `get_diary` pre-fetch for group `6` (`crono.py:974`).
   - `Session durability` omitted `keepalive.py` CLI flags (`--session-file`, `--state-file`, `--max-age-days` default `5`, `keepalive.py:145-152`), `CRONO_KEEPALIVE_STATE` (`keepalive.py:129`), and `CRONOMETER_CREDENTIALS_FILE` (`crono.py:140`).
   - The `session.json` example omitted `"lastLoginAt"`, which `CronoClient.login()` (`crono.py:563`) and `CronoClient.check_status()` on key rotation (`crono.py:680`) write via `save_session_data`.

### Low / Informational (Deliberately Not Changed)
1. **Minor `--help` wording staleness in `crono.py`:**
   - `crono.py:1527` (`diary show --date`) says `defaults to today for 'diary show' only`, although `diary export --from` (`crono.py:1546`) also defaults to today (`default: today`).
   - `crono.py:1536` (`diary add --group-id`, `--group`) still reads `Optional diary meal group / order`, although `--order` (`crono.py:1537`) is a separate flag and `--group-id` selects the meal group (`(group << 16) + seq`).
   - Preserved per the non-goal of no CLI changes.
2. **Post-delete verification ID mismatch and export day-span check in `crono.py`:**
   - `delete_diary_entry` (`crono.py:889-890`) locates the target entry pre-delete using `servingId`, `biometricId`, `exerciseId`, `noteId`, or `id` with `int(...)` comparison, while post-delete verification (`crono.py:914`) checks only `servingId`, `biometricId`, or `id` without `int(...)` casting. If an Exercise or Note entry lacks `id`, `still_present` could evaluate to `False` even if deletion failed.
   - `export_diary` (`crono.py:751`) rejects `(end - start).days > 366`, which permits up to 367 inclusive calendar days.
   - Preserved per the non-goal of no CLI behavior changes.
3. **Documented minimum Python version (`README.md:10`):**
   - `README.md` specifies `Python 3.9+`. Static AST parsing (`ast.parse(..., feature_version=(3, 9))`) succeeded on all 4 Python files (`crono.py`, `keepalive.py`, `tests/test_crono.py`, `tests/test_keepalive.py`). However, Python 3.9 reached EOL in Oct 2025 (and 3.10 in Oct 2026), and upstream `requests` (`2.34.2`) targets newer Python versions. Left unchanged to avoid altering support policy without maintainer approval.
4. **Mobile wire-protocol constants:**
   - `APP_VERSION = "4.58.3"`, `APP_BUILD_NUMBER = "3541"`, `APP_BUILD_STRING = "4.58.3 b3541-a"`, `APP_DEVICE_STRING = "Android 14 (SDK 34), Google Pixel 8"`, and `User-Agent: Dart/3.11 (dart:io)` (`crono.py:25-28,406`) are internally consistent across code, docs, and tests; preserved to maintain wire-protocol compatibility.
5. **Untracked local citations and historical report (`DURABILITY.md`):**
   - Plain-text/inline-code provenance references (`AUTH-FINDINGS.md`, `AUTH-FINDINGS-2.md`, `<workspace>/nutrition/cronometer-notes.md`, `<workspace>/cronometer-cli/`, `~/.config/agent-google/password`) in `README.md`, `DURABILITY.md`, and `crono.py` are historical citations rather than broken Markdown links. `DURABILITY.md` is a dated `2026-11-09` engineering report and was preserved unchanged.
6. **Permissions wording nuance in `credentials.example`:**
   - `credentials.example:8-9` states `crono.py REFUSES to read the file unless its permissions are exactly 0600`, whereas `crono.py:156` checks `mode & 0o077` (refusing any group/other permission bits, so `0400` is also accepted). Preserved because `0600` is the intended practical setup guidance.
7. **Unit test coverage gaps:**
   - All 23 existing tests pass, though `diary_group_for_time` (across all 4 time buckets), `--group-id`/`--order` overrides, `_next_group_order` sequence increments with existing entries, `CronoClient.edit_serving_order`, and `diary export` (`json`/`csv` and range validation) do not have dedicated unit tests. Left unchanged per scope (only fix failing tests; no new features).

---

## What Was Changed

- **`README.md`:**
  - Added `"lastLoginAt"` to the `session.json` example (keys sorted alphabetically to match `save_session_data`).
  - Documented `[--totp TOTP]` and `CRONOMETER_TOTP` under **Legacy Web Login (`auth web-login`)** and added a `--totp` example.
  - Updated the **Mobile API Endpoint Map** for `diary add` and `biometric log` to include the `POST /api/v2/get_diary` pre-fetch, and added a row for `diary export`.
  - Documented `--time` (`HH:MM` or `HH:MM:SS`), `--group` alias, `--entry-id` alias, `diary delete --dry-run`, `diary export` defaults (`--from`, `--to`, `--format`, and global `--json` behavior), and `biometric log --unit-id` + group-6 `get_diary` pre-fetch.
  - Documented `keepalive.py` flags (`--session-file`, `--state-file`, `--max-age-days`) plus `CRONO_KEEPALIVE_STATE` and `CRONOMETER_CREDENTIALS_FILE` under **Session durability**.

## What Was Deliberately Not Changed and Why

- **`crono.py` and `keepalive.py`:** No edits made; strictly respected the non-goals of no CLI behavior changes and no new features (minor `--help` wording staleness, `delete_diary_entry` post-delete ID check, `export_diary` 366-day diff check, and mobile client constants were documented as informational findings instead).
- **`tests/test_crono.py` and `tests/test_keepalive.py`:** All 23 existing tests passed cleanly on the base commit (`21283b2`), so no test modifications or additions were made.
- **`requirements.txt` and host Python packages:** Kept `requirements.txt` (`requests`, unpinned) and host packages untouched per the non-goal against upgrades that could alter CLI behavior.
- **`DURABILITY.md` and `credentials.example`:** Preserved as-is (historical `2026-11-09` durability report and practical `0600` template guidance).

---

## Audit Details

### 1. CLI `--help` Surface Checked
Verified `python3 crono.py --help`, all 5 command groups (`auth`, `diary`, `food`, `targets`, `biometric`), all 12 leaf subcommands (`auth login`, `auth web-login`, `auth status`, `diary show`, `diary add`, `diary delete`, `diary export`, `food search`, `food custom`, `targets show`, `biometric log`, `biometric search`), and `python3 keepalive.py --help`.

### 2. Test Suite Execution
```bash
python3 -m unittest discover -s tests -v
```
Result: `Ran 23 tests in 0.408s — OK` (re-verified after final `README.md` edits).

### 3. Dependency Hygiene (`requirements.txt` & Host Environment)
- **Repository manifests:** `requirements.txt` contains 1 line: `requests` (unpinned). There are no pinned dependency versions in the repository, so there are no outdated pins to report in repo files. Note: unpinned `requests` allows floating major/minor installs in fresh environments.
- **Audit host (`Python 3.11.2`, Debian `dist-packages`):** Installed packages for `requests` and its direct dependencies lag PyPI upstream (shown for visibility; nothing upgraded):

| Package | Installed | Latest on PyPI |
|---|---|---|
| `requests` | `2.28.1` | `2.34.2` |
| `urllib3` | `1.26.12` | `2.8.0` |
| `charset-normalizer` | `3.0.1` | `3.5.3` |
| `idna` | `3.3` | `3.22` |
| `certifi` | `2022.9.24` | `2026.11.20` |
