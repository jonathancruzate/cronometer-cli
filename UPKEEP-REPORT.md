# Weekly Upkeep Report: 2026-12-27

Branch: `remote-agent/upkeep-20261227`, based on `origin/main` at `21283b2`
("Leg 3 consolidation 2026-11-29"). Main has not moved since 2026-11-29, so
this audit re-checks the same tree as the 2026-12-20 run. That run's branch
(`remote-agent/upkeep-20261220`, commit `db8e178`) was never merged, so its
README fixes are not on main; the same five documentation gaps were found
again independently and re-applied here. Merging either upkeep branch (they
carry identical README changes) closes them; no merge was performed by this
run, per the non-goals.

Executed muse-direct in a VM clone (agy automations retired 2026-12-13).

## Tests

- `python3 -m unittest discover -s tests -v`: all 23 tests pass
  (19 in `tests/test_crono.py`, 4 in `tests/test_keepalive.py`), 0.43s,
  offline. No failing tests; nothing to fix, no suspected CLI bug.

## Findings by severity

### Critical / High
None.

### Medium
None. (The README gaps below are documentation-only; the CLI behavior they
describe already works.)

### Low (fixed in this branch, README.md only)

CLI `--help` output for every subcommand was diffed against README.md and
DURABILITY.md. Five undocumented surface items on main:

1. `auth web-login` accepts `--totp` (or `CRONOMETER_TOTP`), same as
   `auth login`; README mentioned it only for `auth login`. Documented.
2. `diary export` was missing from the Mobile API Endpoint Map table
   (it had a Commands section). Row added: V2 `get_diary` + `get_foods`
   per day in range, composed, no new endpoint.
3. `diary add --group` alias for `--group-id` undocumented. Documented.
4. `diary delete --entry-id` alias for `--serving-id` undocumented.
   Documented.
5. `biometric log --unit-id` optional flag undocumented. Documented.
6. `CRONOMETER_CREDENTIALS_FILE` env override for the credentials file
   path undocumented. Documented in the Session durability section.

All other flags, defaults (`diary export --from` today, `--to` defaults to
`--from`, `--format` json; `diary show --date` defaults to today), env vars
(`CRONOMETER_USER`, `CRONOMETER_PASS`, `CRONOMETER_TOTP`,
`CRONOMETER_BASE_URL`, `CRONOMETER_SESSION_FILE`, `CRONO_NO_AUTOLOGIN`), and
command examples match the `--help` surface.

### Informational (deliberately not changed)

- **Version strings consistent:** `APP_VERSION 4.58.3`, build `3541`,
  build string `4.58.3 b3541-a` in `crono.py` match every README mention.
  Whether Cronometer has shipped a newer app build since is not checked
  here; bumping the impersonated client version is a behavior change and
  out of scope.
- **No TODO/FIXME/XXX/HACK** anywhere in `*.py` or `*.md`.
- **Links:** the only external URLs in the docs are `cronometer.com/login`,
  `mobile.cronometer.com/api/v2|v3`, and this repo's GitHub URL. No dead
  markdown links; no link targets were changed.
- **`AUTH-FINDINGS.md` / `AUTH-FINDINGS-2.md`** are referenced by README.md
  and DURABILITY.md but are not in the repo. Left as historical provenance
  notes, same call as prior runs; adding or removing them is Jonathan's
  decision, not a mechanical fix.
- **Dependency hygiene:** `requirements.txt` contains a single unpinned
  dependency, `requests` (2.31.0 installed in the audit environment).
  No outdated pins exist because nothing is pinned. Pinning was not done:
  it could change install behavior, and prior runs left it unpinned
  deliberately. Flagged here only.
- **Python floor:** README says Python 3.9+; nothing in the audit
  contradicted it (tests run on 3.12.3 here). Python 3.9 is end-of-life
  upstream, but raising the stated floor is a support decision, not a
  mechanical doc fix.
- **`.gitignore`** covers `__pycache__/`, `*.pyc`, `session.json`, `.env`.
  The real credentials file lives outside the repo
  (`~/.config/cronometer-cli/credentials`), so no ignore entry is needed.

## What changed

- `README.md`: six documentation additions listed under Low above.
- `UPKEEP-REPORT.md`: this file.

No code, tests, or CLI behavior changes. No new features. No credentials
or account access. No merge to main.
