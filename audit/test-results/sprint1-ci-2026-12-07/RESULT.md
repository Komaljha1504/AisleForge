# Sprint 1 CI validation, 2026-12-07

First runs of the full workflow on GitHub Actions, on PR #1 (branch `sprint-1`).

| Run | react-router | static | helm | unit-db | containers | e2e | images |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [47829115403](https://github.com/Komaljha1504/AisleForge/actions/runs/47829115403) | 7.18.7 | fail (audit) | pass | pass | pass | 7/8 | skipped |
| [47830227148](https://github.com/Komaljha1504/AisleForge/actions/runs/47830227148) | 6.30.6 | fail (audit) | pass | pass | pass | 7/8 | skipped |

- **unit + db:** 194/194 tests, 19 files (same count as the Phase 10 final run).
- **Kafka + Redis:** 27/27 tests, 6 files (same as Phase 10).
- **static:** typecheck, lint and format pass. `pnpm audit --prod --audit-level high` fails on 19 node-tar advisories
  (tar 7.x via `@confluentinc/kafka-javascript` → `@mapbox/node-pre-gyp`), published after the Phase 10 run. tar 8 fixes
  them but breaks the librdkafka install (`extract needs input or file`), so there is no compatible fix yet.
- **images:** skipped because it needs `static`. The lowercase-registry fix (AF-2) is therefore not yet proven on CI.
- **e2e:** 7 of 8 pass. `offline picking survives a real browser restart` fails on CI only: after the persistent
  browser profile is relaunched, `POST /api/v1/auth/refresh` returns 401, the offline session can never be confirmed,
  and the 3 queued ops stay pending (`offline-restart-failure.png`, `playwright-report-run47830227148.json`). The same
  result with react-router 6 and 7 rules out the upgrade. Working hypothesis, not yet proven: Chromium on Linux
  restores a refresh cookie older than the last rotation, and reuse detection rejects it.
