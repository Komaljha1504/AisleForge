# AisleForge — project status

**Last update:** 2026-12-07, after the first CI runs on GitHub (Sprint 1).

**Requirement-level completion:** 93 % (86 of 92 VERIFIED; see [PROJECT_COMPLETION_MATRIX.md](PROJECT_COMPLETION_MATRIX.md)).

Final report: [FINAL_VALIDATION_REPORT.md](FINAL_VALIDATION_REPORT.md). Phase details:
[docs/IMPLEMENTATION_STATUS.md](docs/IMPLEMENTATION_STATUS.md).

## Phases

| Phase                   | State                                                      |
| ----------------------- | ---------------------------------------------------------- |
| 0 Audit and design      | done                                                       |
| 1 Database correctness  | verified                                                   |
| 2 Kafka                 | verified; worker crash D-K5 root-caused and fixed          |
| 3 Auth                  | verified (HTTP + Chromium)                                 |
| 4 Offline PWA           | verified in Chromium (3 UI details not asserted)           |
| 5 Routing               | verified (OR-Tools batching deferred)                      |
| 6 Stress and resilience | measured (E5/E6/E7 not executed)                           |
| 7 Redis                 | verified functionally; 1.7 % cache hit rate reported       |
| 8 Docker/CI             | CI runs on GitHub; 4 of 6 jobs green (see below)           |
| 9 Kubernetes/Helm       | verified on kind, 12/12                                    |
| 10 Final validation     | done: `audit/test-results/phase10/final-20261123T165033Z/` |

## Waiting on the owner

- **Upstream report of the librdkafka crash** (public; needs approval).

## CI on GitHub

The repository is pushed and CI runs on every pull request. Latest results (PR #1, 2026-12-07,
`audit/test-results/sprint1-ci-2026-12-07/RESULT.md`): helm, unit-db (194/194) and containers (27/27) pass; e2e passes
7 of 8; static fails only at the dependency audit (19 new node-tar advisories with no compatible fix); images is skipped
because it depends on static.

## Open items

- An intermittent 1 × 503 on `/health/ready` during kind rolling updates (cause not determined; user requests
  unaffected).
- Unfixable base-image CVEs.
- Catalog cache redesign.
- Browser test `offline picking survives a real browser restart` fails on CI (refresh returns 401 after relaunch).
- node-tar advisories in the dependency audit (via `@confluentinc/kafka-javascript`).
- Missing tests for the route map and storage quota; the last-sync assertion is written but blocked by the e2e failure.

Details: FINAL_VALIDATION_REPORT §5 and §8.

## Environment notes

- Windows 11 with 7.7 GB RAM; Docker Desktop with a 4 GiB VM.
- OneDrive's memory growth starved runs several times. The final run was paused once for it, and runs started under
  memory pressure are labelled environment-invalid.
- The machine rebooted twice on 2026-11-23. Docker Desktop does not start automatically.
