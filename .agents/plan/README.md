# Planning Docs — opencloud-backup-plugin

Per-phase planning documents.

- **[decisions.md](decisions.md)** is the canonical record of locked decisions,
  the trust/key model, threat model, and success criteria. Read it first.
- **[key-envelope-format.md](key-envelope-format.md)** specifies the key-envelope
  and Recovery-Key wire formats. It is a **long-term compatibility promise**: the
  standalone decrypt CLI must parse every version forever.
- **[compatibility-policy.md](compatibility-policy.md)** is the second
  promise: plugin versioning, the supported OpenCloud window, and what never
  breaks (decisions.md #24, #25).
- The per-phase docs below break each phase into concrete deliverables, tasks,
  and exit criteria.

## Phase index & dependencies

| Phase | Doc | Depends on | Produces |
|---|---|---|---|
| 0 | [phase-0-spikes.md](phase-0-spikes.md) | — | Validated assumptions, test fixtures |
| 0 | [phase-0-admin-role-spike.md](phase-0-admin-role-spike.md) | 0 fixture (Spikes 3 & 4) | Admin-role detection (server + client), pinned |
| 1 | [phase-1-scaffolding.md](phase-1-scaffolding.md) | 0 (partially parallel) | Module layout, CI, K8s manifests |
| 2 | [phase-2-auth-spaces.md](phase-2-auth-spaces.md) | 0 (CS3 spike, admin-role spike), 1 | OIDC + admin middleware, space & granted-target APIs |
| 3 | [phase-3-keys.md](phase-3-keys.md) | 1 | Key service (DK/RK/SRW/TW) |
| 4 | [phase-4-snapshot-pipeline.md](phase-4-snapshot-pipeline.md) | 0 (kopia spike), 2, 3 | Backup pipeline CS3→kopia→Garage |
| 5 | [phase-5-restore.md](phase-5-restore.md) | 4 | Take-Out CLI, decrypt CLI, Path B API |
| 6 | [phase-6-scheduling.md](phase-6-scheduling.md) | 4 | Scheduler, job store, notifications |
| 7 | [phase-7-immutability.md](phase-7-immutability.md) | 4, 6 | Tier 2/3 hardening, capability probe |
| 8 | [phase-8-web-ui.md](phase-8-web-ui.md) | 0 (extension spike, admin-role spike), 2, 3, 5, 6 | OpenCloud Web extension (incl. admin target mgmt) |
| 9 | [phase-9-opencloud-compat.md](phase-9-opencloud-compat.md) | 8 | OpenCloud 7.3.0–8.1.0 tested (newest two majors; 7.2.x excluded; today's window: compatibility-policy.md §3), CI version matrix, canary, runtime version check |
| 10 | [phase-10-hardening.md](phase-10-hardening.md) | 9 | Bug fixes, diagnosability, config struct, fuzzing + frozen fixtures, module rename + `internal/` |
| 11 | [phase-11-release-supply-chain.md](phase-11-release-supply-chain.md) | 10 | License, versioning, signed GitHub Releases with `decrypt`, Renovate/scanning, `v0.1.0` |
| 12 | [phase-12-packaging.md](phase-12-packaging.md) | 9, 11 | Compose add-on (primary), Kustomize add-on, fixture on opencloud-compose |
| 13 | [phase-13-docs-site.md](phase-13-docs-site.md) | 11, 12 | VitePress docs site, OpenAPI, README slimmed |
| 14 | [phase-14-operability-web-quality.md](phase-14-operability-web-quality.md) | 10, 11 | Metrics, R10, accessibility, i18n, browser matrix |

Phases are numbered in the order they are worked on. 13 and 14 run in
parallel. Unscheduled work: [backlog.md](backlog.md).

**Post-Phase-6 review (September 2026):**
[review-2026-09.md](review-2026-09.md) records what was found;
[remediation-plans.md](remediation-plans.md) holds the fixes. R1–R9 are
implemented, each with an outcome section recording how it differed from its
plan. **R10** (unbounded revision growth in the state Space) is not on the
critical path and still needs a spike before it can be costed.

The review also changed Phase 7's scope: Tier 1 moved forward into R7, so the
phase covered the credential split, the capability probe and the operator
documentation. See that phase's outcome section for what the backend allowed of
it.

**Phase 8 is split into sub-phases** (8a crypto interop, 8b admin API, 8c
skeleton, 8d user flows, 8e admin view, 8f E2E); see that phase's doc for the
split, the decisions behind it, and what has landed. **8a–8f are
implemented**:
- the browser crypto in `/web/src/crypto`, pinned against `pkg/keys` in both
  directions;
- the admin API;
- the extension skeleton;
- the overview and the status board;
- the setup wizard (target, Recovery Key ceremony and gate, schedule);
- the restore flow (backup picker, confirmation, progress, folder link);
- the Recovery Key page ("Check my Recovery Key", the `recovery.ocbke`
  download) and the Recovery Key replacement;
- the admin view (#41): target list, create/edit with write-only keys and a
  connection check, "everyone"/"these people" grants, delete;
- the browser E2E (#42, `make e2e`): admin setup, the family journey, the
  offline take-out with the browser's key before and after rotation, and the
  network-level check that no Recovery Key is ever sent.

The review of the UI against the OpenCloud design system is **8g**
([phase-8g-ui-design.md](phase-8g-ui-design.md)): PR A (#59) the app shell
and pages, PR B (#60) the forms and flows. Both have landed, and the E2E job
is green in CI on `main`, so **Phase 8 is complete**. Issue #35 was closed by
the merge of 8a–8d and no longer tracks the rest.

**October 2026 review:** [review-2026-10.md](review-2026-10.md) records what
was found after Phase 8 — bugs, Go hygiene, release and supply chain,
OpenCloud compatibility, packaging, docs. Phases 9–14 hold the work;
decisions.md #23–#28 the decisions taken while planning it.

**Deployment readiness:** [deployment-readiness.md](deployment-readiness.md)
records what stood between 8d and a first real deployment (CSP, publishing,
ingress, the setup race) and what was decided about each.

**Target management (decisions.md #12–#15):** backup targets are managed in-app
by an OpenCloud admin, who grants each target to all or specific users. The
target store, access grants, and at-rest credential encryption (TW key) live in
`internal/targets`; admin identity reuses OpenCloud's admin role (validated by the
admin-role spike). See the per-phase docs for where each piece is implemented.

**Which target a Space uses** is the user's choice, not the admin's, so the
binding lives separately in `internal/spacecfg` (target id + time-based retention
window). It is only stored after a server-side grant check.

## Rules that apply to every phase

- **Untested code is incomplete.** Every phase ships unit tests; integration
  tests run against the Garage fixture (Phase 0) and, where relevant, a test
  OpenCloud instance.
- **A backup path is not done until its restore path is tested** (decisions.md).
- **No hand-rolled crypto or dedup** — kopia does that (decisions.md #5).
- **Keys are never logged** and never appear in the admin UI (decisions.md).
  **S3 target credentials are key-class:** write-only in the UI/API, stored only
  as TW-wrapped ciphertext, decrypted only in worker memory (decisions.md #14).
- Retention is always **time-based (`keep-within`)**, never count-based.
- Design for testability: dependency injection, interfaces at the boundaries
  (CS3 client, S3 target, key store, clock).

## Glossary

- **DK** — per-Space Data Key (encrypts snapshot data; = kopia repo password).
- **RK** — Recovery Key (user-held, wraps DK; stored only in user's password
  manager).
- **SRW** — Server Runtime Wrap (server-held wrapped DK for unattended runs).
- **TW** — Target Wrap (cluster/KMS key wrapping S3 target credentials at rest;
  decisions.md #14).
- **Target** — an admin-managed S3 destination ("Buddy-S3"), granted to users.
- **Grant** — an access grant binding a target to all users or specific
  users/spaces.
- **Path A** — admin Take-Out: ciphertext out of S3, user decrypts offline.
- **Path B** — user-triggered full restore into `Restore/<ts>/` via GUI.
- **Space** — oCIS storage space; unit of backup, keying, and scheduling.
- **Garage** — S3-compatible target store (no Object Lock/versioning today).
- **Repo layout** — one kopia repository per Space, at
  `s3://<bucket>/<prefix>spaces/<space-id>/`.
