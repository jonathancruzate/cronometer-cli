# cronometer-cli weekly upkeep — 2026-12-20

Branch: `remote-agent/upkeep-20261220`, from `main` at `21283b2`.
Executor: Muse direct (2026-12-15 amendment, no agy). Completed 2026-12-20
after Jonathan's standing self-handle go-ahead; the midnight kick-off had
stopped at an execution-risk check on the VM clone and left a read-only
static audit, which this run then executed and verified.

## Findings by severity

Critical / High / Medium: none.

Low / documentation (fixed on this branch, README only):
- `auth web-login` accepts `--totp` (or `CRONOMETER_TOTP`); README only
  documented it for `auth login`. Now documented for both.
- `diary export` was missing from the Mobile API Endpoint Map table.
  Added: composed over `POST /api/v2/get_diary` + `POST /api/v2/get_foods`
  per day in range, no new endpoint.
- Undocumented aliases: `diary add --group` (alias of `--group-id`) and
  `diary delete --entry-id` (alias of `--serving-id`). Now documented.
- Undocumented flag: `biometric log --unit-id`. Now documented.
- Undocumented env var: `CRONOMETER_CREDENTIALS_FILE` overrides the
  credentials file path. Now documented in Session durability.

Info (not changed):
- Tests: all 23 offline unit tests pass
  (`python3 -m unittest discover -s tests -v`, OK in 0.09s).
- No TODO/FIXME comments in `crono.py`, `keepalive.py`, or `tests/`.
- Version strings consistent: app 4.58.3 / build 3541 in code and README.
  Currency against the live Cronometer app was not checked (no account
  access in upkeep).
- `requirements.txt` is a single unpinned `requests`; no outdated pin to
  list. Pinning left alone, it is a behavior-adjacent choice.
- README/DURABILITY reference `AUTH-FINDINGS.md` / `AUTH-FINDINGS-2.md`,
  which are not in this repo. Left intact as historical provenance notes,
  consistent with prior upkeep runs.
- `.gitignore` does not cover a local `credentials` file; the documented
  location is `~/.config/cronometer-cli/`, outside the repo. Not changed.

## What changed
- `README.md`: the five documentation fixes above.
- `UPKEEP-REPORT.md`: this report.
- No code, tests, or CLI behavior changes. No merge to main.
