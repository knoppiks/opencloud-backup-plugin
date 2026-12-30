# Locked Decisions & Threat Model

Canonical record of design decisions and their rationale. This file preserves
the reasoning that was worked out during planning. If a phase doc and this 
file disagree, **this file wins** — reopen the decision explicitly rather 
than drifting.

---

## Product framing

- **Target user:** the self-hosting parent running OpenCloud for the whole
  family. Not enterprise. Optimize for "one click, then forget", admin-supported
  recovery, and simple mental models over feature breadth.
- **Core promise:** a user clicks "back up my data" once; backups then run
  **scheduled and unattended** to an external S3 target ("Buddy S3"). Targets are
  **managed in-app by an admin** (decision #12), who grants them to all or
  specific users. The admin operates targets/grants but **never sees plaintext**
  and cannot reach users' backups (decision #15).
- **Non-goals:** client↔OpenCloud sync (the normal OpenCloud clients do that;
  this backs up what is *already in* OpenCloud); enterprise scale/SLAs; HSM key
  custody.

---

## Decisions (locked)

1. **SRW (Server Runtime Wrap) accepted.** Unattended scheduled backups require a
   server-held wrapped copy of the Data Key. This is **not** pure zero-knowledge
   — a server compromise that also leaks the SRW-wrapping key could decrypt data.
   Accepted trade-off for "runs while everyone sleeps". The SRW-wrapping key lives
   in a K8s secret / KMS, never in the admin UI, never logged.

2. **Restore roles split.** The admin can **only extract ciphertext** (Take-Out,
   Path A). Only the **user** restores into OpenCloud (Path B, via GUI, authorized
   by their own session). There is **no admin restore into a user's space**.

3. **Restore granularity.** v1 = **full restore** into a dedicated
   `Restore/<timestamp>/` folder (never silent overwrite). Single-file/partial
   restore and overwrite-in-place are **backlog**.

4. **Backup scope: files + folder structure + mtime only.** No shares,
   permissions, versions, or trash. Rationale: oCIS shares/permissions bind to
   internal space/user IDs; after disaster recovery OpenCloud is rebuilt with
   *different* IDs, so restored permissions would be meaningless or dangerous.
   Users re-upload and re-share manually.

5. **Engine: kopia as a library** (`github.com/kopia/kopia/repo`, `/snapshot`).
   Importable Go packages, mandatory client-side encryption, content-addressed
   dedup, native snapshots, per-file restore. restic rejected (logic in
   `internal/`, subprocess-only). **We do not hand-roll crypto or dedup.**
   kopia's own Object-Lock ransomware feature is **not usable on Garage** (no
   Object Lock) → kopia used for snapshot/dedup/crypto only; immutability handled
   out-of-band (see threat model). Keep the Object-Lock path capability-flagged.
   *Status:* the **probe** is built (Phase 7): the service asks each target what
   it supports on every maintenance run, and logs the answer. The **enabled
   path** is not, and deliberately so — no backend in this project's test
   environment implements Object Lock, so code written for it would be untested
   from the day it landed. Issue #33 tracks closing that gap. There is no
   feature flag, because a flag no backend can exercise is the placeholder R9
   deleted, wearing a different hat.

6. **Key/snapshot scope: per Space.** One Data Key + one kopia repo + one snapshot
   chain per Space. A shared space is backed up **once**, not once per member.

7. **Shared-space Recovery Key: shared / retrievable by space members.** No single
   owner. A shared space's confidentiality is already distributed across its
   members, and the backup's job is disaster recovery + ransomware mitigation, not
   a new confidentiality boundary. Any member may perform the Take-Out decrypt or
   trigger restore. **Shamir N-of-M secret sharing was considered and rejected**
   as overkill for the family scenario. See "Amendments from … R3" for what
   "member" means precisely (role, expiry, group) and which actions moved above
   plain membership.

8. **Target: Garage** (self-hosted buddy S3). As of v2.3.0 it has **no S3 Object
   Lock and no versioning** (upstream Garage #166 versioning, #1127 Object Lock;
   no ETA). Only read/write/owner grants, and `write` implies overwrite/delete →
   **no API-enforced append-only**. Immutability handled out-of-band. The
   grant table is now measured rather than asserted (see the Phase-7 amendment
   and `phase-0-findings.md`), and one part of it was measured to be the
   opposite of what this entry implied: `owner` is bucket administration and
   grants **no object access**, so it is not the "more powerful" grant a
   maintenance role could be built on.

9. **Immutability is layered:**
   - **Tier 1** (covers the primary threat fully): server-side worker; write key
     never on the client; deep time-based retention; prune runs as a **separate
     job** from backup. **Implemented** (see the R7 amendment), and since
     Phase 7 both of its claims are tested rather than argued.
   - **Tier 2** (credential separation): backup and maintenance runs resolve
     **separate credentials** from the target record, and neither run ever holds
     the other's. **Implemented as a separation, not as a bound** — on Garage
     both credentials must hold `read+write`, so a leaked backup credential can
     still delete. See the Phase-7 amendment for why the original design (a
     write-only worker key, an owner key for prune) cannot work on this backend.
   - **Tier 3** (the only real out-of-band WORM available today): ZFS/Btrfs
     snapshots of the Garage `data_dir`/`meta_dir`. **Not code this project
     ships**; it is an operator practice, and since Phase 7 it is written down —
     README, "Protecting backups from the credential that writes them".

10. **Retention: time-based (`keep-within`), never count-based.** A count-based
    policy can be weaponized — an attacker injecting many bogus recent snapshots
    could push legitimate ones out of a "keep last N" window.

11. **Unattended worker authenticates with an OpenCloud service account**
    (`auth-service`, CS3 auth type `"serviceaccounts"`). See "Amendments from
    Phase 0" below for the full rationale. Listed here so the locked-decision
    numbering is contiguous.

12. **Backup targets are in-app, admin-managed (not a single deploy-time
    config).** An in-app admin creates/edits multiple S3 targets through the UI
    and grants each to **all users** or **specific users**. This supersedes the
    earlier "single pre-configured Buddy-S3" framing. The user experience is
    unchanged when exactly one target is granted (it is auto-selected — "one
    click" preserved); a picker appears only when a user has more than one.
    Rationale: a family admin wants to point different people at different buddy
    stores without redeploying the cluster. **Enforcement is server-side** (a
    user sees/uses only granted targets); client input is never trusted.
    *Status:* the target store, the grant model, the server-side enforcement and
    the **admin API** exist — `/api/v1/admin/targets` and `.../grants` are real
    since sub-phase 8b, so the admin is no longer limited to the optional
    first-start seeding below. The **admin UI** landed in sub-phase 8e (#41).

13. **The in-app admin identity is the OpenCloud admin role, reused — we do not
    build our own admin user store.** Admin status is derived from OpenCloud
    (server-side via the graph `appRoleAssignments`; client-side via the web
    SDK's ability/CASL model). **Validated by the Phase-0 admin-role spike**
    (see `phase-0-findings.md`): on 7.3.0 the OIDC token carries no role claim,
    so detection uses `GET /graph/v1.0/me?$expand=appRoleAssignments` and maps the
    Admin app-role id (`71881883-1768-46bd-a24d-a356a2afdf7f`, configurable) →
    admin. Graph detection proved reliable; the fallback (operator-provided
    allow-list of admin subject IDs in config) is still implemented in Phase 2 as
    an alternative resolver. The client-side CASL gate is deferred to Phase 8.

14. **Target S3 credentials are app-managed and encrypted at rest.** The admin
    enters credentials in the UI (Phase 8; today, first-start seeding); the app
    stores them **wrapped by a
    cluster/KMS "Target-Wrap" (TW) key** — the same custody class as the SRW key
    (K8s secret / KMS, never in the admin UI, never logged). Credential fields
    are **write-only**: no API `GET` ever returns them, and they are decrypted
    **only in worker memory at run time** and zeroized after use where Go allows.
    Threat-model delta from this is recorded below.

15. **Admin scope is targets + grants only.** The admin can manage targets and
    who may use them, and nothing else. The admin gets **no plaintext, no restore
    into a user's Space, and no visibility into or control over users' backup
    jobs/contents for Spaces they are not a member of.** This reaffirms
    decision #2 rather than weakening it; the admin is a *configuration* actor,
    not a *data* actor.

16. **The service's own state lives in OpenCloud, over CS3** — a dedicated Space
    no end user belongs to, not a database. See "Amendments from Phase 6" for the
    rationale, the validation, and the constraints it imposes (single instance;
    no transactions; state Space must not be a user's Space).

17. **Establishing a Space's keys is a once-only act.** Setup is refused for a
    Space that already has them; there is no override. A second ceremony would
    orphan every backup that Space has ever written. See "Amendments from the
    September 2026 review — R2".

18. **Every key is replaceable, and replacing one never rewrites data.** The
    Recovery Key rotates in the browser, the server's SRW and TW keys rotate
    through an operator command; the Data Key itself does not rotate. Same
    amendment section for the constraints (resumable, not atomic; not alongside
    backups).

19. **Client-produced Recovery Key envelopes must meet a minimum work factor.**
    The server cannot see the Recovery Key, so how hard it is to derive from is
    the only property of the client's ceremony it can check.

20. **A grant that cannot be evaluated is refused, not guessed.** Group
    membership is resolved from OpenCloud's graph API; when that is unavailable
    the affected callers get an error rather than a decision. See "Amendments
    from the September 2026 review — R3".

21. **A bearer token is accepted only if it was issued for this service.**
    Audience is required configuration and expiry is required in the token. See
    "Amendments from the September 2026 review — R5".

22. **Retention has a floor.** A member may shorten their Space's history, but
    not below a week: depth is the defence the threat model rests on, and a
    browser session is not enough authority to remove it. Same amendment section.

23. **License: Apache-2.0**, conditional on a dependency license audit with a
    CI gate. See "Amendments from the October 2026 review".

24. **One plugin version, independent SemVer.** backupd, the web bundle, the
    CLIs and the deployment add-ons share one version that does not track
    OpenCloud's; formats with their own version numbers are read forever
    regardless. Spelled out in `compatibility-policy.md`.

25. **Supported OpenCloud = every release of the newest two majors from the
    oldest tested one up, plus the current Production line**, bracketed by
    CI legs (the oldest release, the newest minor of each major, the newest
    Production patch). Outside that window the service warns and keeps
    running. `compatibility-policy.md` §3. *(Amended 2026-10-08, "Moving to
    OpenCloud 8.x"; was "the current Production line plus every Rolling
    release since it".)*

26. **Module path `github.com/knoppiks/opencloud-backup-plugin`; everything
    under `internal/` except the format reference implementations**
    (`pkg/keys`, `pkg/takeout`, `pkg/takeout/decrypt`). Amends the Phase-1
    layout.

27. **The primary deployment artifact is a Docker Compose add-on for
    `opencloud-compose`;** Kustomize is a secondary add-on. The test fixture
    becomes opencloud-compose plus that add-on.

28. **Documentation is a VitePress site on GitHub Pages, English only,**
    versioned per release with a `next` build from `main`.

---

## Still open (must be resolved in Phase 0, may amend decisions)

**All Phase-0 open items are now resolved.** See `phase-0-findings.md`.

- ~~Exact OpenCloud Web extension packaging + auth-forwarding mechanism.~~
  **RESOLVED** (Spike 4). Vite 8 + `@opencloud-eu/extension-sdk` module-
  federation bundle; drop under `web/assets/apps/<id>/`; OpenCloud injects it
  into `config.json`. Auth = user's OIDC browser session (implicit forwarding).
- ~~kopia-as-library API surface, incl. per-file restore.~~ **RESOLVED** (Spike 2,
  kopia v0.23.1). Full lifecycle validated against Garage via importable
  packages; per-file restore works (`snapshotfs.GetNestedEntry` + `restore.Entry`).
  restic fallback not needed.
- ~~CS3 gRPC + data-provider read path … which token/credential the unattended
  worker uses.~~ **RESOLVED** (Spike 3). Read path validated end-to-end;
  worker uses a **service account** (see decision #11 below).
- ~~How CS3 exposes shared-space membership.~~ **RESOLVED** (Spike 3). Read the
  space's `Opaque` map `grants` / `groups` / `grants_expirations` from
  `ListStorageSpaces`.

### Amendments from Phase 0

- **Decision #8 confirmed by test:** Garage v2.3.0 returns `NotImplemented` for
  both Object Lock and bucket versioning (`internal/testutil` integration tests
  guard this).
- **Decision #10 implementation pinned:** kopia's own retention policy is
  **count-based only** (no native `keep-within`). Time-based retention is
  therefore implemented **above** kopia (list snapshots → delete manifests older
  than the window → full maintenance GC), never via kopia's policy engine. This
  reinforces #10 rather than changing it. See `phase-0-findings.md`.
- **New decision #11 (locked): the unattended worker authenticates with an
  OpenCloud service account** (`auth-service`, CS3 auth type `"serviceaccounts"`).
  Rationale: reva grants service accounts an *owner scope* and they may read all
  spaces, so a single credential backs up any space with no per-user
  impersonation. Machine-auth (impersonation) was considered and rejected as
  unnecessary coupling. The service-account secret lives in the cluster
  (`OC_SERVICE_ACCOUNT_ID`/`SECRET`), never in the admin UI, never logged — same
  handling class as the SRW key. This validates the Phase 6 scheduler / SRW model
  (the highest-risk assumption held).
- **Membership for shared-space RK retrieval (decisions.md #7):** query the
  space grants via the `ListStorageSpaces` opaque map; no separate sharing API
  needed.

### Amendments from Phase 4

These refine *how* locked decisions are implemented; none reopens one.

- **CS3 → kopia uses a virtual filesystem, not a staging directory**
  (phase-4 "Option B"). kopia's `fs` interfaces are implemented directly over
  CS3, so no Space is ever staged on disk. Files are exposed as **`fs.File`**
  rather than `fs.StreamingFile`, because kopia's cache-hit check skips the size
  comparison for streaming files — a content change that preserved mtime would
  otherwise be silently missed. This couples us to a non-guaranteed kopia API,
  so kopia stays pinned and the adapter is thin and behaviour-tested.

- **Decision #10, implementation hardened.** It is not enough to *not call*
  kopia's count-based retention: the uploader applies it automatically while
  checkpointing long runs. Every backup therefore pins a source-level retention
  policy with all counters set to zero, which kopia interprets as "keep
  everything". Expiry happens exclusively in the separate prune job, by
  time-based `keep-within`.

- **Prune never deletes the newest snapshot**, even when it is older than the
  retention window. A Space whose backups stopped must not silently lose its last
  copy. Retention depth is the protection (threat model); zero copies is not a
  retention outcome anyone asked for.

- **A partially-read Space is a failed run, not a thin backup.** kopia records
  per-entry read failures in the manifest and still returns success. We reject
  such a manifest and do **not** persist it, so a run that could not read every
  file is reported as failed rather than producing a snapshot that silently
  omits data. The error carries counts only, never the failing paths.

- **The Space→target binding is user-owned and lives in `internal/spacecfg`,**
  separate from the admin-owned `internal/targets`. A binding is only stored after a
  server-side grant check (`targets.Authorizer.MayUse`); a client-supplied target
  id is never trusted, and "not granted" is indistinguishable from "no such
  target". This keeps decision #12's enforcement boundary explicit in the
  package layout.

- **Optional first-start seeding of one default target** (`targets.Bootstrap`,
  disabled by default). It only runs when the target store is empty, so it can
  never override admin configuration, and the seeded credentials are TW-sealed
  exactly like admin-entered ones (#14). Rationale: preserve "one click, then
  forget" on a fresh deployment before the admin UI (Phase 8) exists.

- **Ownership is skipped on restore.** Permissions and ownership are out of
  backup scope (#4) and the virtual source carries no real uid/gid, so restoring
  ownership would only attempt — and fail — a chown to root.

### Amendments from Phase 5

These refine *how* the restore paths are implemented; none reopens a locked
decision.

- **The RK-wrapped envelope is published to the S3 target on every backup run**
  (`<prefix>keys/<space-id>/recovery.ocbke`). Path A must work with OpenCloud
  fully down, and `takeout` has S3 access only, so the envelope cannot live
  exclusively in the service's key store. What is published is ciphertext the
  server itself cannot open (the RK is never held or learned server-side), so
  this does not widen what the buddy store can read: it is the same trust class
  as the encrypted repository already there. Publication failure is logged, not
  fatal — the snapshot is still valid and still restorable via Path B.
  The envelope deliberately sits **outside** the kopia repo prefix: everything
  under a repository prefix is kopia-owned and maintenance may reclaim blobs it
  does not recognise.
  *Threat-model delta:* a leaked S3 **write** credential can overwrite or delete
  the envelope, exactly as it can the repository (decision #8 already accepts
  this; immutability Tiers 2/3 bound it). It cannot *read* anything new.

- **A Take-Out is a standard kopia filesystem repository, not a raw object
  copy.** kopia's S3 driver stores flat blob ids while its filesystem driver
  shards and suffixes them, so objects synced verbatim out of a bucket would not
  reopen locally. The copy therefore runs at kopia's *blob* level, which is what
  makes the artefact a well-formed kopia repository on disk rather than a private
  format. Copying blobs needs no Data Key, which is what keeps `takeout`
  structurally unable to decrypt.
  **What this does *not* promise is that a stock kopia release can open it.**
  The repository password is the Data Key — 32 raw random bytes — and kopia's own
  tooling takes a password as terminal input, an environment variable or a config
  file, none of which carries arbitrary binary. So the layout is standard and the
  credential is not: `decrypt` remains the supported way in. (An earlier version
  of this file claimed stock-kopia openability outright; it was never true and
  never tested. Making it true would mean encoding the Data Key as text before
  using it as a password, which re-keys every existing repository — not worth it
  for a property nobody needs.)

- **`takeout` has no key input at all, and this is enforced by test.** Not a
  convention: `cmd/takeout` is audited for key-accepting flags and for any
  reference to the unwrap APIs. S3 credentials come from the environment, never
  from flags (command lines are world-readable).

- **The Recovery Key is never a command-line argument.** `decrypt` prompts
  without echo, or reads one line from stdin when piped.

- **Path B streams from kopia straight into CS3 (no staging).** The snapshot
  engine grew a `Walk` that yields entries with lazy readers, mirroring the
  Phase-4 decision that no Space is ever staged on disk.

- **Path B restores never overwrite.** Each run writes into its own
  `Restore/<timestamp>/` folder (timestamp is filename-safe, no colons). A
  restore and a backup for one Space share the per-Space run lock, so they cannot
  overlap.

- **Path B is member-only, with no admin variant.** The restore endpoints are
  gated on CS3 membership exactly like the rest of the space-scoped API; an
  OpenCloud admin who is not a member gets 403 (reaffirms #2/#15). The client
  cannot choose a restore destination — the request carries a snapshot id and
  nothing else.

- **Path B unwraps via SRW, not the Recovery Key.** The plaintext RK still never
  crosses the network; a user restoring through the UI is authorized by their
  session, and the worker uses the server wrap it already holds (decision #1).

### Amendments from Phase 6

- **New decision #16 (locked): the service's own state lives in OpenCloud, over
  CS3 — not in a database.** Schedules, run history, wrapped key envelopes and
  target records are documents in a **dedicated Space** reached with the service
  account (`internal/cs3state`), behind the small `internal/state` document-store
  interface. This *supersedes the phase-6 plan's "backend: SQLite"*.
  Rationale: the deployment already has one durable, operated, backed-up storage
  system; adding a database and its volume for a family-scale plugin is
  infrastructure nobody asked for.
  **Validated against OpenCloud 7.3.0** (`internal/cs3state` integration test): the
  service account can create folders, write, *overwrite*, list and delete, and
  run history survives a new store instance. Since R9 this is enforced: CI starts
  the pinned OpenCloud, runs these tests against it, and fails rather than skips
  when the fixture is missing. The four Phase-6 exit criteria run over this store
  as well as the in-memory one.
  *Constraints this imposes, which are binding:*
  - The state Space must be one **no end user is a member of**. A member could
    delete the service's memory, and it is not a user's document. Since the R1
    remediation this is **enforced at startup**: the service refuses to start
    against a personal Space or one carrying any member grant.
  - A CS3 Space is a filesystem: **no transactions, no compare-and-set**. Nothing
    is built on pretending otherwise (see the lock decision below).
  - **Records whose loss is unrecoverable are append-only; only re-derivable
    records may be replaced in place.** See the R1 amendment below.
  - Only ciphertext (SRW/TW envelopes) and metadata are stored — never plaintext
    key material. That is defence in depth, not a licence to relax the first
    constraint.

- **Mutual exclusion is process-local; the durable lease only covers crashes.**
  Two runs racing inside one process are prevented by a mutex — exact and cheap.
  The persisted lease exists so a process that *died* holding a Space is cleaned
  up: it carries an expiry, is renewed while the run lives, and `Recover` marks
  the abandoned run failed and frees the Space. The durable half deliberately
  does **not** attempt cross-process exclusion, because the backend has no CAS
  and faking it would be the subtle bug rather than a fix for it.
  **Running two instances against one state Space is unsupported** — the
  single-instance deployment target is now a correctness requirement, not just a
  simplification.

- **Due-ness is derived from the last *attempt*, not the last success**, and from
  stored history rather than an in-memory registry. Two consequences fall out and
  both are wanted: downtime catches up **exactly once** (one overdue occurrence,
  which then becomes the new baseline), and a Space whose runs keep failing
  retries on its normal schedule instead of hammering a broken target every tick.
  The stale-backup notification, not a retry loop, is what stops that failure
  being silent.

- **Jitter is derived from the Space id, not randomised.** Spaces sharing a
  schedule are spread across the window, and each keeps its slot across restarts
  instead of wandering.

- **Notifications split by audience, and decision #15 wins over the phase plan.**
  The phase-6 plan said "notify space owner + admin" on failure. Space members
  get per-space events (run failed, backup stale). The **operator's notification
  records carry no space id and no user** (target unusable) — enforced in
  `internal/notify` by validation, not convention. Telling an admin *in a
  notification* that this Space is failing would hand them exactly the visibility
  #15 denies them.
  Delivery: events are always **recorded** durably and delivered best-effort.
  Member events are served by the API; operator events are recorded, logged and
  mailed, and there is no read endpoint for them yet (the admin surface is
  Phase 8). v1 sinks are structured logs and SMTP for operator events.
  OpenCloud's own notification service was the plan's first choice but no
  Phase-0 spike established a usable API for an external plugin, so it is not
  implemented on speculation; it becomes another sink when verified. Member
  events have no email path yet (that needs the user directory) — they are
  recorded and served, not dropped.

- **The service log is a different surface, and it does name Spaces** (R8). Every
  runner, scheduler and monitor line carries `space=<id>`, and the always-wired
  log sink logs member events too. #15 is about what the *product* shows an
  administrator — the admin UI, the notifications they receive, the API they can
  call — not about what a process writes to stdout. In this deployment the
  operator is the person who owns the machine, has the service account, and can
  read every Space in plaintext anyway; withholding space ids from the logs would
  make failures undiagnosable to the only person who can fix them, in exchange
  for a boundary that person is already on the wrong side of.
  *So the honest statement of the property is:* the operator's notification
  records, and the mail built from them, never identify a Space or a user; the
  logs do. Anything that changes that — a hosted deployment where the operator is
  not the household — has to revisit this, and the place to start is the log sink
  and the space-id fields in the runner and scheduler.

- **Live progress during a run is not tracked.** Job records carry the file and
  byte counts a run *processed*, written when it finishes. Streaming progress
  would mean wiring kopia's uploader-progress interface through the snapshot
  engine boundary; the status board reports "running since <time>" plus the last
  completed run's counts instead. Deferred to Phase 8 if the UI proves it needs
  more.

- **Retention of run history is time-based too** (`JOB_HISTORY_DAYS`, default one
  year), pruned on its own slow cadence. Consistent with decision #10: nothing in
  this system expires by count.

- **The history endpoint stayed `GET .../backup/runs`** (the phase plan wrote
  `.../backup/jobs`). It is the Phase-4 route, it now takes `?limit=`, and
  renaming a live contract to match a planning doc would be churn for nothing.

### Amendments from the September 2026 review — R1 (durable state)

- **#16 amended: key, target and Space-config records are append-only and are
  never replaced.** A write adds an immutable document named after a fixed-width
  nanosecond timestamp; a read takes the newest. Layouts:
  `keyenvelopes/<space-id>/{rk,srw}/<nanos>`, `targetrecords/<id>/<nanos>`,
  `targetgrantlists/<id>/<nanos>`, `spaceconfigs/<space-id>/<nanos>`.
  Superseded versions are kept: they are tiny, they are ciphertext where they
  hold key material, and they are the only audit trail a rotation leaves.
  Rationale: replacing a document in place on a backend with no transactions is
  destructive, and for a wrapped Data Key the loss is permanent — no envelope,
  no restore, ever.
  Records the service can re-derive after a restart — **leases and job
  records** — keep replace-in-place semantics. The distinction is enforced by
  the `state.Store` interface, which offers `Create` (refuses to overwrite) and
  `Replace` (explicitly destructive) rather than a single `Put`.
  The pre-versioned layouts (`keys/`, `targets/`, `targetgrants/`, `spacecfg/`)
  are still read when a record has no version yet, and are never rewritten.

- **Pinned against OpenCloud 7.3.0: `InitiateFileUpload` over an existing path
  overwrites silently** — it does *not* return `ALREADY_EXISTS`
  (`TestIntegration_CS3StateOverwriteSemantics`). Consequences, both recorded
  because they are load-bearing:
  - Nothing in the transport prevents a write from destroying a stored envelope,
    so `cs3state.Create` checks the folder itself before writing. "The upload
    would have refused" is not a guarantee anything may rely on.
  - **Each overwrite creates a file revision that is never reclaimed** (measured
    on the fixture: five writes to one path left four revision nodes). Leases are
    renewed every few minutes, so a long-lived deployment accumulates revisions
    for the lease and job documents. They are small, but the growth is unbounded
    and there is no purge in this codebase yet. **Open item**, not addressed by
    R1: either purge revisions on a slow cadence, or document the OpenCloud-side
    cleanup an operator must run.

- **The SRW envelope is published to the target** as
  `<prefix>keys/<space-id>/server.ocbke`, next to the RK-wrapped
  `recovery.ocbke` (R1 option D). Rationale: the state Space was the only place
  the service's own copy existed, so losing it cost every unattended backup for
  that Space rather than a re-configuration.
  **This is a trust-model change and is recorded as such:** an attacker holding
  both the target's contents *and* the cluster's SRW key can now decrypt without
  also holding the state Space. The marginal exposure is small — the SRW key
  already lives in the same cluster as the service account that can read every
  Space in plaintext — but it is real. The recovery envelope's guarantee is
  unchanged: it remains openable only with the user's Recovery Key.
  Recovering *from* `server.ocbke` is currently a manual operator step (fetch
  the object, unwrap with the SRW key, re-seed the state Space); no code path
  reads it back yet. Phase 5b would make it a flow.

### Amendments from the September 2026 review — R2 (ceremony, rotation)

- **New decision #17 (locked): establishing a Space's keys is a once-only act.**
  `POST .../backup/setup` answers 409 for a Space that already holds both
  envelopes, and there is no override flag.
  Rationale: a second ceremony installs a new Data Key. Every snapshot already
  written stays encrypted under the previous one, which nobody holds any more —
  the backups remain listed, intact and permanently unreadable, with no attacker
  involved and no warning. That is the exact outcome this project exists to
  prevent, so it is not something a member gets to do by clicking twice.
  A *half-finished* setup (one envelope, from a crash between the two writes) can
  still be completed by re-running it: there are no snapshots behind it to
  orphan. The predicate is "both present", not "any".

- **New decision #18 (locked): every key in the system is replaceable, and
  replacing one never rewrites data.**
  - The **Recovery Key** rotates through `POST .../backup/recovery-key/rotate`:
    the browser unwraps with the old RK, re-wraps the *same* DK under a new one,
    and posts the envelope alone. The DK is not sent on this path.
  - The **SRW and TW keys** rotate through `backupd rotate-srw` / `rotate-tw`
    (`internal/rotate`), which visit every Space or target and re-wrap in place.
  - The **Data Key** does not rotate. Re-keying it would mean re-uploading every
    backup, and no threat this system models is answered by it.
  Rationale: a key that cannot be replaced forces the wrong choice after a
  suspected exposure — keep using it, or destroy the history. Both were the only
  options before this.
  *Constraints, which are binding:*
  - **Rotation is resumable, not atomic.** No transactions (#16), so an
    interrupted rotation leaves records split across two keys. Re-running
    finishes it; a record that opens with *neither* key stops the run rather
    than being rewritten under an assumption that already failed once.
  - **Rotation must not run alongside backups.** The operator asserts it
    (`-service-stopped`) and the command verifies no run lease is live. Neither
    is a lock — there is no CAS — so this catches the mistake that happens, not
    every possible race.
  - **The old key must be removed from the deployment afterwards.** Nothing
    opens with it any more; leaving it configured only widens what a leak costs.

- **New decision #19 (locked): client-produced Recovery Key envelopes must meet
  a minimum work factor** (`keys.MinArgonParams`: Argon2id, 2 passes, 19 MiB,
  1 lane — OWASP's low-memory baseline), checked at the API boundary on setup
  and rotation.
  Rationale: the server cannot see the Recovery Key, so the work factor is the
  only thing about the client's ceremony it can check at all. The envelope will
  sit in a state Space, be published to an S3 target, and end up in whatever
  Take-Out an operator hands over; if it is cheap to brute-force, nothing else in
  the design matters. Distinct from the existing Argon2id *ceilings*, which are
  DoS protection for the server and stay exactly as they were.
  The floor is checked **on the way in only**. An envelope already stored keeps
  unwrapping whatever its costs — the alternative is a Recovery Key that stops
  working because the server changed its mind.

- **What the server still cannot verify, and says so:** that a client's envelope
  wraps the DK it claims, or opens with the key the user was shown. Checking
  either would need the Recovery Key. The obligation is written into
  `key-envelope-format.md` §5 as a binding client invariant, and Phase 8's
  interop test is where it gets enforced for the shipped client. The mitigation
  for a client that gets it wrong is #16's append-only storage: the superseded
  envelope is still there.

### Amendments from the September 2026 review — R3 (roles, expiry, groups)

- **Decision #7 clarified: "member" is now a role, not a boolean.** A CS3 grant
  carries a *permission set*, not a role name, and may be held by a group and/or
  carry an expiry. All three were previously ignored: presence of any key in the
  `grants` map was full authority. The parsed grant now yields
  `{Role, ExpiresAt, Group}` and each route states a minimum role. The table is
  in `phase-2-auth-spaces.md`; the parsing is pinned against a live OpenCloud by
  `TestIntegration_SpaceGrantsShape`.

- **#7 stands as written for retrieval *and* restore.** Any non-expired member —
  viewer included — may retrieve the recovery envelope and trigger a restore.
  Only the *management* actions moved up: key setup and Recovery-Key rotation
  now require the manager role, because they decide or replace what the whole
  Space's members can decrypt with.
  *Known consequence, accepted deliberately:* a restore writes into the Space
  through the service account, so a viewer can cause files to appear in a Space
  they cannot otherwise write to. The write is confined to a fresh
  `Restore/<timestamp>/` folder and never overwrites live data (#3), and #7's
  premise — that disaster recovery is a member capability rather than a
  management one — was judged to outweigh it for the family scenario. If this is
  revisited, the change is one row of the role table.

- **New decision #20 (locked): a grant that cannot be evaluated is refused, not
  guessed.** Group grants are resolved from
  `GET /graph/v1.0/me?$expand=memberOf` with the caller's own bearer token —
  OpenCloud 7.3.0 puts no groups claim on the access token and has no
  `/me/memberOf` route. When that lookup is unavailable or fails, a Space
  carrying a group grant answers 503/502 for the callers who would need it.
  Rationale: treating an unresolvable group as "no groups" silently denies a
  legitimate member; treating it as "member" silently grants a stranger. An
  error is the only answer that is not a wrong decision.
  *Constraint:* groups are resolved **lazily** — only when the caller's own
  grant falls short *and* the Space actually has a group grant — and memoised
  per request. A Space granted to users only, and a caller whose direct grant
  already suffices, cost no upstream call.

- **Reva prunes expired grants itself, but the check stays.** On OpenCloud 7.3.0
  an expired grant disappears from the `grants` map on the next read. The
  expiry check is nonetheless enforced locally: the pruning is lazy, undocumented
  as a guarantee, and relying on it would make correctness depend on a reva
  implementation detail this project does not control.

### Amendments from the September 2026 review — R4 (kopia correctness)

- **kopia's ignore conventions are disabled; a Space's contents are never a
  policy input.** kopia honours `.kopiaignore` files and `CACHEDIR.TAG` markers
  found *inside* the tree it is backing up. That is right for a laptop, where the
  person writing the rules is the person running the backup, and wrong for a
  user's Space, where anyone who can write a file could otherwise silence the
  backup of everything around it — a `.kopiaignore` containing `*` yields an
  empty snapshot reported as a success. `Uploader.DisableIgnoreRules` is
  therefore set on every run and the marker files are backed up as ordinary
  files. There is no opt-out: an exclusion mechanism a user's *files* can trigger
  is indistinguishable from an attack.

- **Checkpoint manifests are transient and removed when the run ends.** kopia
  saves a partial tree every `CheckpointInterval` (45 min by default) so a long
  upload survives a crash; the saved manifest is a normal snapshot manifest
  carrying `IncompleteReason`. This project never serves one: `List`, snapshot
  lookup for restore/walk, the offline `decrypt` tool's default selection and
  prune's "newest snapshot" protection all filter on completeness. Every run —
  successful or failed — deletes the source's incomplete manifests before
  returning, the failure path in a write session of its own because kopia's
  checkpoints flush themselves and outlive a rolled-back session. Prune deletes
  any that remain, regardless of the retention window, since only a killed
  process can leave one behind. The orphaned content they referenced is reclaimed
  by the next maintenance pass.
  *This is what makes the Phase-4 amendment "a partially-read Space is a failed
  run" true of what the repository holds, and not only of what the run returns.*

- **Prune's protection is on the newest *complete* snapshot.** Protecting the
  newest manifest of any kind would let a mid-upload checkpoint stand in for it,
  and the last genuinely restorable backup be deleted underneath it — retention
  destroying exactly what it promises to keep.

### Amendments from the September 2026 review — R5 (deployment hardening)

- **#14 made exact: target credentials never touch a filesystem.** kopia will not
  open a repository without a local config file, and `repo.Connect` serialises the
  storage's connection settings into it — for S3, the secret access key in clear
  text. The repository is therefore connected through a **storage handle**: a
  type registered with kopia's own `blob.AddSupportedStorage` whose serialised
  form is a random per-run token resolved against an in-process registry. The
  credentials exist in exactly two places — the TW-wrapped record in the state
  Space, and process memory for the duration of a run — on any filesystem, after
  any kind of crash.
  *One exception, by the operator's own choice:* when first-start seeding is
  enabled the same credentials are also in the deployment's environment
  (`BOOTSTRAP_S3_*`), for the life of the process and readable to anything that
  can read `/proc/<pid>/environ`. That is the ordinary custody of a Secret-backed
  variable, no worse than `SRW_KEY` beside it, but it is not "two places" and is
  worth knowing before enabling it.
  *Also true of kopia's per-run cache, by a different mechanism:* it holds
  repository content (ciphertext), so `BACKUP_WORK_DIR` must be memory-backed and
  the service refuses to start otherwise unless
  `BACKUP_WORK_DIR_ALLOW_DISK=true`. Run directories left by a killed process are
  swept at startup.

- **#16's single-instance constraint is enforced, not just documented.** The
  manifest deploys `strategy: Recreate` — the default rolling update ran two
  instances against one state Space on every image update — and each instance
  writes a short-lived record announcing itself, refusing to start while another
  one is live. **This is not a lock**: the same missing compare-and-set that stops
  the run lease from being one stops this from being one. It catches the rollout
  case, which is the one that actually happens.

- **Durable state is required.** `STATE_SPACE_ID` unset used to mean "keep
  everything in memory, with a warning". The loss is silent, arrives on an
  ordinary restart, and includes every wrapped Data Key; a warning in a log is not
  consent. A throwaway instance now says `STATE_BACKEND=memory` explicitly.

- **New decision #21 (locked): a token is accepted only if it was issued for this
  service.** `OIDC_AUDIENCE` is required whenever `OIDC_ISSUER` is set — one
  OpenCloud issuer signs tokens for several clients, so "signed by the right
  issuer" says nothing about who the token was for — and a token without an `exp`
  claim is rejected rather than being valid forever. JWKS refetches are
  rate-limited so an unknown key id, which anyone can mint unauthenticated, cannot
  be turned into load on the household's identity provider.
  *Corollary:* discovery moved to first use with background retry. An identity
  provider that is a few seconds late in a co-ordinated restart now costs a 503 on
  authenticated routes, not a crash-looping backup service.

- **New decision #22 (locked): retention has a floor of 7 days.** Retention depth
  is the entire defence against slow-burn ransomware, and setting it required no
  more than a member's browser session — which, in the threat this project exists
  for, is what the attacker has. The API refuses a shorter window with an
  explanation; `EffectiveRetentionWindow` also raises anything below the floor,
  so a record written before the floor existed cannot make prune delete history
  the API would not have given up.

- **The listener is plain HTTP and that is now stated where a deployer reads
  it** (README preconditions, manifest comment): it must sit behind a
  TLS-terminating ingress on the same origin as OpenCloud, because the DK crosses
  it once at setup. `TLS_CERT_FILE`/`TLS_KEY_FILE` cover deployments with nothing
  in front of them.

### Amendments from the September 2026 review — R6 (scheduler and runner)

- **A run gives up its lock only after its outcome is durable.** The order used
  to be the other way round, and one lost write was permanent: the job record
  stayed at `running`, the lease that would have recovered it was already gone,
  and every later tick saw a run in progress that did not exist — that Space
  never backed up again, silently. The outcome write is now retried, on a context
  detached from the run's (a run stopped by shutdown or by its own deadline must
  still be able to say why), and if it cannot be recorded the **lease is kept on
  purpose**: it expires, and recovery closes the run out.
  *Second line of defence:* recovery also sweeps, on a slow cadence, for jobs
  recorded as running that no live lease corresponds to — the one shape the
  expired-lease pass cannot see, since it has no lease to expire.

- **Unattended runs are bounded in time.** A scheduled run had no deadline at
  all, so a target that accepted a connection and then stalled held one of the
  service's few run slots until the process restarted. It now takes the same
  bound a backgrounded manual run has, and a run stopped that way records "the
  backup run timed out" rather than whichever read happened to be in flight.

- **Transfers must make progress, not finish quickly.** Reading a file out of
  OpenCloud has no overall timeout — a large file may legitimately take an hour —
  but a transfer that moves no bytes for two minutes is failed. The guard stops
  watching at end of input, so a server finalising an upload is not cut short.
  *It does not cover a source that blocks forever inside a single read:* Go's
  HTTP transport waits for its write loop, so cancelling cannot unwedge that.
  The run timeout covers it.

- **"Is a run already under way" is answered by the run lock, not by history.**
  A non-terminal job record is not evidence — it can outlive the run it describes,
  which is how the wedge above became permanent. The lease can not: it expires.
  Due-ness now reads one history record for the schedule baseline (widening only
  when the newest run was a restore) and asks the lock about the rest.

- **Silence is reserved for things that are fine.** A stored document that cannot
  be decoded used to be skipped without a trace, which for a Space configuration
  means that Space silently stops being scheduled. The store now reports
  unreadable records by key: the scheduler logs each one, and the monitor raises
  an operator notification carrying **only a count** — the key contains a space
  id, and #15 forbids naming a Space to the operator.

- **Everything the service keeps is trimmed.** Notification history grew forever;
  it is now pruned with the run history it describes, on the same cadence and to
  the same window.

- **An idle service is close to idle.** The staleness sweep runs every 15 minutes
  rather than every minute (staleness is measured in days), and the worker's reva
  token is reused until shortly before its own expiry instead of being minted
  once per gateway call — which had made a thousand-file backup a thousand extra
  round trips against the OpenCloud instance this service sits beside. A token
  reva rejects is dropped immediately.

- **Schedules default to the container's timezone (`TZ`), not UTC.** "Nightly at
  02:30" is about the family's night; a household that sets `TZ` has already said
  which zone it means. `SCHEDULE_TIMEZONE` still overrides it, and an unknown
  zone is refused at startup rather than at 02:30.

### Amendments from the September 2026 review — R7 (prune and maintenance)

- **Tier 1's prune job exists, and it runs in this process.** Everything above
  described retention as something a separate job did; nothing did it. Retention
  is now applied by a job of its own kind (`prune`), started by the scheduler on
  its own slow cadence (daily by default, `PRUNE_INTERVAL_HOURS`), holding the
  same per-Space run lock a backup takes. **What Tier 2 changes is the
  credentials, not the design:** the worker gets a write-only key and this job a
  key that may delete. The job kind, the lock and the cadence stay.

- **Retention has two numbers and they belong to different people.** How much
  history a Space keeps is the Space's setting, per Space, time-based, floored at
  a week (#10, #22). How often that window is *enforced* is the operator's, one
  value for the deployment, staggered per Space so a household does not run full
  maintenance against every repository at the same instant. Making the cadence a
  per-Space setting would have been a knob nobody wants and a UI surface nobody
  asked for.

- **A Space with no successful backup is never pruned.** There is no repository
  to open until one run has finished, so a prune could only fail — daily, for as
  long as the Space stays broken, filling its history with failures that describe
  a symptom rather than the cause. This also covers a Space whose runs never get
  past a checkpoint: an incomplete run is not a success (R4 amendment), so it
  never makes a Space prunable.

- **Maintenance ownership is enforced rather than announced.** The code claimed
  the repository's maintenance owner on first use and then passed kopia's
  `force` flag, which skips the very check the claim exists for. The flag is gone.
  A repository some other kopia client has claimed now fails the prune with a
  clear error instead of two uncoordinated processes rewriting the same indexes;
  the other owner's identity stays out of the job record, which a user can read.

- **A failed prune is not a failed backup, and is not reported as one.** The
  member-facing notification path is not called for prune runs: the data is
  exactly where it was, and only the reclamation did not happen. It is on the job
  record and in the operator's log, which is where somebody can act on it.

- **A job's kind is part of its key.** Run history is one stream per Space, and
  adding a daily prune to it would have halved the reach of every bounded scan
  that looks for "the last backup" — the schedule baseline, the staleness check,
  the status board — while roughly quintupling the reads an idle deployment makes
  per tick. The durable layout is now
  `jobs/<space-id>/<nanos>-<kind>-<job-id>`, so those questions are answered by
  one listing and one document read, whatever else happened in between. Records
  written under the old layout are still read; they simply cost a read to
  classify. This retires R6's "widen the read when the newest run was a restore"
  workaround, which prune would have made the common case.

### Amendments from the September 2026 review — R8 (docs-to-code truth pass)

R8 changed prose, not behaviour, with one exception noted below. What it corrected
is listed here so the corrections are themselves on the record:

- **Unbuilt things now say so.** Immutability Tiers 2 and 3, the Object-Lock
  capability probe, and the admin/target UI were all written in the present
  tense. Each now carries its status. The threat model no longer credits Tier 2
  with bounding a blast radius it does not bound yet, and no longer mentions a
  "prune key", which has never existed.
- **"Openable by a stock kopia release" was never true** and is retracted, with
  the reason (the repository password is 32 raw bytes) and the cost of making it
  true (re-keying every repository) recorded so it is not re-proposed.
- **"The operator is never told which Space is failing" was true of the wrong
  half.** It holds for notification records and mail; the service log names
  Spaces throughout, deliberately. The property is restated as what it is.
- **"Validated against OpenCloud 7.3.0" meant a test run by hand.** None of those
  tests ran in CI, because CI started no OpenCloud. R9 fixed that; the wording
  here is left as the record of what it was.
- **The service-account secret joined the trust and threat models** as the
  highest-value credential in the deployment. It was documented in the manifests
  and absent from the model those manifests implement.
- **One behavioural change:** the shipped manifest's `REPLACE_ME` placeholders for
  the OIDC audience and the state Space id started up happily, contradicting R5's
  "fails loudly". Startup now refuses a value that still says `REPLACE_ME`. A
  deployment that came up and then rejected every token was worse than one that
  did not come up.
- **Structural, not conventional:** the offline decrypt code moved into a package
  of its own (`pkg/takeout/decrypt`) so the admin's Take-Out binary is *built*
  without it, asserted by a dependency-graph test. `pkg/keys` is still linked
  there — extraction reads envelope headers — and that limit is stated rather
  than glossed.

### Amendments from the September 2026 review — R9 (real-OpenCloud CI)

- **A skipped test is now a failed one, where a fixture was promised.** Every
  OpenCloud-dependent test skipped itself when no OpenCloud was present, and CI
  never started one — so they all skipped, every run, and the summary was green.
  `OPENCLOUD_FIXTURE_REQUIRED` inverts that for the CI job that does start the
  fixture: a missing variable, or a Space that is not there, fails and says
  which. Locally the skip stays, because a unit-test run should not depend on
  Docker.

- **Path B is tested against reva, and the first run found a bug.** A zero-length
  upload is *completed by `InitiateFileUpload` itself* on OpenCloud 7.3.0; the
  PUT that used to follow is answered 500. Every restore would have failed on the
  first empty file in a Space. The in-memory Space that stood in for reva could
  not have shown this — it agreed with the code by construction. Empty files,
  empty directories, names with spaces and non-Latin names, and modification
  times are now round-tripped through a real Space; `X-OC-Mtime` is honoured, so
  the mtime in backup scope (#4) is asserted rather than assumed.
  *The general lesson, worth more than the fix:* a fake at a boundary tests the
  code's idea of the boundary. It is worth having for speed and for failure
  injection, and it is not evidence about the other side.

- **The Phase-6 exit criteria run over the real state store.** Unattended run,
  restart safety, crash recovery and stale reporting are claims about
  durability, and were only ever exercised against the in-memory store — which
  has none of the properties that make the real one hard. Each now runs twice,
  the second time against an OpenCloud Space over CS3.

- **Dead code was removed rather than documented.** A capability-probe package
  nothing imported and a `Walk` method on the CS3 read boundary that no
  production path called, plus the six test fakes that implemented it. Both were
  described in this file as if they existed for a reason.

### Amendments from Phase 7 (immutability hardening, issue #32)

- **Tier 2 shipped as a separation of actors, not as a limit on either actor,
  because Garage cannot express the limit.** The plan was a write-only key for
  the worker ("a stolen writer key cannot exfiltrate existing backups") and the
  owner key for prune. Measuring the backend first — which the plan asked for and
  which nobody had done — showed both halves fail:
  - `--write` includes `DeleteObject`, so a "writer" key destroys as easily as it
    writes. #8 already said this; now a test says it.
  - `--owner` is *bucket administration* and grants no object access at all. A
    prune key holding only the owner grant could not have deleted one snapshot.
    This was not a weak assumption, it was an inverted one.
  - A key without `--read` cannot open a kopia repository — the format blob and
    the indexes are reads, before any deduplication decision is made. So the
    write-only worker is not a worker with less reach; it is a worker that fails
    on its first run.

  Both roles therefore hold `read+write`: the same capability. What was built is
  still worth building — a target carries one credential per role, a backup run
  never holds the maintenance one and a prune run never holds the backup one, and
  the two rotate and revoke independently — but **it is not a blast-radius bound
  and this file will not call it one.** The value is realised the day a backend
  with real IAM policies is in scope; the seam is what makes that a configuration
  change rather than a rewrite.

- **A target with one credential stays correct, and is the default.** The sealed
  credential record gained an optional second pair rather than a second record:
  old blobs are flat JSON and keep opening, an absent maintenance pair means both
  roles use the one key, and nothing has to be migrated or re-sealed. A
  *half-configured* maintenance pair is refused at seal time instead of falling
  back, because silently falling back produces a deployment that looks separated
  and is not.

- **Capabilities are observed, not assumed, and only what is observable is
  reported.** The service asks each target on every maintenance run — the run
  that would use Object Lock if there were anything to use, and slow enough that
  the question keeps being asked for the life of the deployment rather than once
  at first start. "Supported" is logged at info because an operator can act on
  it; everything else at debug, because a daily line per Space restating the
  expected answer is how a log becomes unread.
  The probe reports Object Lock as a *capability* (Garage answers
  `NotImplemented`, a real S3 answers with a configuration or
  `ObjectLockConfigurationNotFoundError` — three distinguishable states) and
  versioning only as a *status*. It cannot be a capability: Garage answers
  `GetBucketVersioning` successfully with an empty status, identical to a real
  bucket that never enabled it, and the only call that tells them apart is a
  write this service will not make against a backup bucket.

- **Tier 1's two claims are now tests rather than arguments.** That a ransomware
  snapshot does not evict good history was the sentence the whole project rests
  on and nothing checked it: a Space is backed up, every file is replaced with
  random bytes and a ransom note, it is backed up again, retention runs, and the
  pre-attack snapshot still restores byte-identically. That target credentials
  never reach a client is asserted over the whole route table, against a target
  holding real sealed credentials, for the *most* privileged caller — credentials
  are write-only for everyone, not just for viewers. Both were true; neither
  would have stayed true by accident.

- **The retention floor is what stops the attack that the depth defence invites.**
  Tested with the shortest window a stored record can hold: without the floor
  that prune deletes the pre-attack snapshot and leaves the household with the
  ransomware snapshot as its only copy. The floor is why it does not.

- **Deployment defect found while documenting it:** the shipped manifest's
  commented-out bootstrap credentials sat under `envFrom:`, where an entry with
  `name`/`valueFrom` is not valid. An operator following the comment got a
  rejected Deployment. They are in `env:` now, and `kubeconform` is run over the
  uncommented form as well as the shipped one.

### Amendments from Phase 8 — 8c (the state Space was unobtainable)

- **#16's constraint said "no end user is a member"; the code checked "no
  member at all", and no Space satisfying the second one can be created.**
  Measured against the OpenCloud 7.3.0 fixture while standing `backupd` up for
  the web extension:
  - A project Space created through graph (the path README's runbook told the
    operator to use) leaves its **creator** — a real admin user — holding a
    manager grant.
  - That grant cannot be removed. Graph answers `403 accessDenied`, *"cannot
    remove the last share with manager permissions on a space root"*.
  - So a Space with zero member grants does not exist, `cs3state.Check` refused
    every candidate, and since R5 made `STATE_SPACE_ID` required, **a default
    deployment with durable state could not start at all.** The runbook had been
    impossible to follow since it was written, and nothing caught it because
    every integration test constructs its own store and never calls `Check`.

  The predicate is what was wrong. A Space created **over CS3 by the service
  account** carries exactly one grant, held by the service account itself — no
  end user can reach it, which is the property #16 actually asks for. `Check`
  now discounts a grant held by that one principal and refuses every other, so
  an admin's grant is still refused and a personal Space is still refused
  whoever holds what. With no service-account id configured the check stays
  strict, because silence must not widen a security predicate.

  *The exemption is for one named principal, not for "a single manager".* The
  rejected alternative — allow any lone manager grant — permits precisely the
  case R1 added the check to prevent, since the admin who would hold it is an
  end user.

- **Provisioning is an operator command, because it cannot be a UI step.**
  `backupd provision-state-space` creates the Space as the service account,
  verifies it with the same `Check` startup uses, and prints the id. It refuses
  to run while `STATE_SPACE_ID` is already set: a second state Space leaves the
  first holding every wrapped Data Key with nothing pointing at it. Startup
  deliberately does **not** provision implicitly — on a mistyped
  `STATE_SPACE_ID` that would quietly create a fresh Space and begin writing to
  it, which is the same silent-orphaning failure #17 exists to prevent.

- **The general lesson, which is R9's again in a new place.** `Check` was
  covered by unit tests against a fake Space, and they all passed: the fake
  agreed with the code's idea of what a Space looks like. Nothing had ever run
  the predicate against a Space OpenCloud actually produces. A startup check is
  a claim about the environment, and a claim about the environment tested only
  against a fake is untested.

### Amendments from Phase 8 — 8d.1 (what the member's UI is told)

- **`GET /spaces` carries the caller's own role.** This is not a disclosure of
  membership. Other members' grants stay server-side. The caller's own role is
  what they could learn by trying an action and reading the 403. It is resolved
  under #20: if a group grant could raise the role and groups cannot be
  resolved, the listing fails rather than understating the role.
- **Staleness has one definition** (`notify.StaleRule`). The member
  notification and the status board both use it, over the same history window,
  so they cannot disagree.
- **A job record may carry one path: the restore folder**, which the service
  names itself. It never carries paths from the user's data, which is what the
  earlier rule was protecting.

### Amendments from Phase 8 — 8d.2 (setup order and the schedule's zone)

- **A Space is enabled only once it has keys.** The scheduler never looks at
  keys, so an enabled Space without them fails at every due time and fires a
  `run_failed` notification each time. The wizard therefore binds the target
  with `enabled: false` and switches runs on at the schedule step, which is
  reachable only after the ceremony. Only the client enforces this. The API
  still lets a caller enable a keyless Space (see the 8d.2 outcome).
- **The schedule's zone is part of the API.** `/backup/status` and
  `/backup/schedule` carry `timezone`, the IANA name presets are read in (R6),
  or omit it when the service cannot name it. A preset hour with no zone
  beside it is a time the user cannot interpret.
- **`PUT /backup/schedule` refuses unknown fields.** `enabled` is a plain bool,
  so a misspelt body used to answer 200 while switching backups off.

### Amendments from Phase 8 — 8d.3 (following a restore)

- **Any member can read a single run of their Space**, through
  `GET /spaces/{id}/backup/runs/{jobId}`. It returns the same record the
  history list already gives a viewer, so it discloses nothing new. For a
  run of another Space it answers the same 404 as for an id that never
  existed, so a member of one Space cannot use it to probe the runs of
  another.
  The lookup is scoped by the Space's own history (`jobs.Store.GetInSpace`)
  and not by the process-wide id index. The index can be stale in a process
  that did not create the job, and there a stale index would report the
  restore as gone.

### Amendments from Phase 8 — 8d.4 (replacing and checking the Recovery Key)

- **A rotation names the envelope it replaces, and lands only if that is still
  the stored one.** `POST .../backup/recovery-key/rotate` requires
  `replaces_sha256`, the lowercase hex SHA-256 of the envelope the browser
  unwrapped. The field is refused with 400 when it is missing or malformed, and
  with 409 `conflict` when it no longer matches.
  The handler holds a lock per Space across "read, compare, write". #16 still
  gives the store no compare-and-set, but it also makes the service a single
  instance, and within that one process the lock is a real compare-and-set.
  Rationale: without it, two managers rotating at once both got 200, and the
  one whose write lost kept a Recovery Key that opened nothing. The response
  gave no hint of that. The digest is a hash of ciphertext any member may
  already read, so it discloses nothing new.
- **"The old Recovery Key stops working" is true once the next backup has run,
  not when the rotation returns.** The rotation writes the state Space. The
  copy on the target, which every Take-Out is made from, is refreshed by the
  next run. Until then a new Take-Out still opens with the old key only. A
  Take-Out made *before* the rotation keeps the old envelope for good. The UI
  says so and offers "Back up now".
- **`decrypt` accepts the envelope from outside the Take-Out** (`-envelope
  <file>`, the `recovery.ocbke` any member can download). The Data Key never
  changes, so the Space's current envelope opens every Take-Out of that Space
  with the current key. That includes one made before a rotation and one
  forced without an envelope. The Take-Out layout promise is unchanged: this
  is an extra input, and the CLI still reads every Take-Out it ever read. The
  file gets the same checks as the Take-Out's own envelope. A file that opens
  with the key but does not open the repository is reported as belonging to
  another Space, not as damage.

### Amendments before the first real deployment (deployment-readiness.md)

- **A user is identified by their OpenCloud user id, never by the token's
  `sub`.** Before this, every authorization decision that named a user used the
  OIDC `sub`: Space membership, target grants, and the admin allow-list. It was
  measured on the 7.3.0 fixture with a real browser login:
  - the built-in IdP issues an opaque `sub`;
  - graph `/me` answers with the OpenCloud user id (a UUID);
  - CS3 grants and Space ownership use the OpenCloud user id.
  So every real user was refused every Space, including their own personal
  Space, and `GET /spaces` returned an empty list. Every test passed anyway,
  because every fake validator issued a `sub` equal to the user id. This is
  R9's lesson (a fake at a boundary tests the code's idea of the boundary) at
  the most important boundary there is.
  - `Authenticate` now resolves the id from graph `/me` with the caller's own
    token. The answer is cached per token (by hash) until the token's `exp`,
    bounded at 4096 entries.
  - Asking OpenCloud is IdP-agnostic: with Keycloak or any other external IdP,
    OpenCloud has already mapped the claim for its own purposes.
  - The rejected alternative was the built-in IdP's `lg.i.id` claim. It needs
    no extra request, but it exists only on the built-in IdP.
  - If the id cannot be resolved, the answer is 503. It never falls back to
    `sub`, because that fallback is exactly the old bug.
  - `OC_BASE_URL` is therefore required whenever `OIDC_ISSUER` is set, and
    startup is refused without it.
- **Target grants name `user_id`, not `user_sub`** (#12). This applies on the
  wire and in the stored record. No deployment existed outside the fixture, so
  the rename is a clean break rather than a migration.
- **`ADMIN_SUBJECT_ALLOWLIST` holds OpenCloud user ids** (#13). Its name
  predates the finding and is kept, so existing configuration does not
  silently stop matching. The values are what OpenCloud's user management
  shows.
- **The fake validators now issue a `sub` that differs from the user id**, and
  `TestRealTokenReachesTheCallersOwnSpace` drives a real token through the real
  validator, resolver and CS3 Space list. Going back to `sub` in `access.go`
  fails 125 unit tests, and the integration test reports `got []`.

### Amendments from #37 (reading files OpenCloud has not finished with)

- **"Too early" is not ready, not missing and not broken.** OpenCloud accepts
  an upload before post-processing (virus scan and the like) has run, and
  refuses reads in that window: HTTP 425 on the data path, `CODE_TOO_EARLY`
  on the gateway. The CS3 client used to treat that like any other refusal and
  fail at once. It now retries such a read, in one place (`cs3.Client.OpenFile`).
  That covers both callers: the service reading its own state records straight
  after writing them, and a backup reading a file a person saved just before
  the run.
  - Backoff starts at 250 ms and doubles to a 5 s cap. Each attempt initiates
    its own download, because a transfer token is not assumed to be reusable.
  - Only "too early" is retried. 404, 401, 5xx and every other gateway code
    fail at once, exactly as before.
- **The bound is 2 minutes per file** (`cs3.DefaultNotReadyWait`, settable
  with `cs3.WithNotReadyWait`, no environment variable yet).
  - It matches `DefaultStallTimeout`. Both say how long OpenCloud may go
    without delivering a file before the service stops waiting for it.
  - 2 minutes covers plain post-processing (well under a second on the
    fixture) and a virus scan of a mid-sized file.
  - A per-file bound is enough; no per-run budget is needed. A file that stays
    unreadable fails the run it is part of, so a run waits out at most one
    full window. Files that become ready inside the window were being processed
    in parallel on the server, so a later wait is shorter than a first.
  - The run deadline (`DefaultRunTimeout`) still outranks the window: the wait
    ends when the run's context does.
- **Running out of the window stays a failure** (`cs3.ErrNotReady`). It is
  never reported as "not found": in the state store that would let a caller
  act on a record it has not seen. A backup that cannot read a file is still
  discarded, never completed without it.

### Amendments from moving to OpenCloud 7.5.0 (first real deployment)

- **Supported range: 7.3.0 to 7.5.0.** The fixture is pinned to 7.5.0 by the
  digest the home deployment runs. The full OpenCloud suite and the browser E2E
  pass on it. The admin app-role id and the grants format are unchanged.
- **7.5.0 no longer routes CS3 clients through the data gateway.**
  opencloud-eu/opencloud#3289 hard-codes `expose_data_server: true` and
  removes `STORAGE_USERS_EXPOSE_DATA_SERVER`. `InitiateFileDownload` and
  `InitiateFileUpload` now return the storage provider's own address
  (`STORAGE_USERS_DATA_SERVER_URL`, default `http://localhost:9158/data`)
  with no transfer token. Every read and write from a worker outside the pod
  failed with "connection refused". The PR says OpenCloud does not expose the
  CS3 API. That makes CS3 (decision #11) an interface upstream can change
  without notice, and each OpenCloud upgrade has to be tested against the
  fixture first.
- **Fixed on the plugin side: `CS3_DATA_SERVER_URL`** (scheme and host only).
  The client keeps the path the gateway returns and replaces the scheme and
  host. A path in the setting is refused at startup, because it would
  otherwise be silently ignored.
  - The rejected alternative was setting `STORAGE_USERS_DATA_SERVER_URL` on
    OpenCloud. That needs no plugin code, but it sends OpenCloud's own
    proxy-to-data-server traffic out through the cluster Service and back
    into the same pod.
  - Either way OpenCloud has to bind the data server beyond loopback
    (`STORAGE_USERS_HTTP_ADDR=0.0.0.0:9158`) and publish the port. The data
    server answers 401 without a token and is plaintext, the same class as
    the gRPC gateway.
  - The owner decided against a NetworkPolicy limiting 9142/9158 to the
    backupd pod. That is recorded here, not assumed.

### Amendments from the October 2026 review

Findings in `review-2026-10.md`; work in phases 9–14. Decided with the owner
on 2026-10-06. None reopens an earlier decision; #26 amends the Phase-1
layout, which was a scaffolding choice rather than a locked decision.

- **New decision #23 (locked): Apache-2.0.** Matches OpenCloud and its web
  extensions, carries a patent grant, and is what `web/package.json` already
  claimed. *Conditional:* Phase 11 audits every linked Go module and every
  bundled npm package, ships the NOTICE files Apache-2.0 dependencies
  require, and adds a CI gate. A first count on 2026-10-06 found no copyleft
  among the Go modules linked into the binaries (40 Apache-2.0, 17 BSD, 16 MIT,
  1 ISC) and MIT for the web runtime dependencies. Open within it: the web
  image's busybox base is GPL-2.0 (Phase 11.1).

- **New decision #24 (locked): one version, independent SemVer.** Rejected:
  tracking OpenCloud's major. OpenCloud ships a major every few months; tying
  to it would spend the plugin's MAJOR on events that break nothing here and
  leave no way to signal a break of the plugin's own. backupd and the web
  bundle must match — now checked at runtime through `GET /api/v1/version`
  and an API level, not only stated in `release.yml`. The envelope format,
  Recovery Key encoding, Take-Out manifest, TW blob and state layouts are
  outside SemVer: they are read forever.

- **New decision #25 (locked): the OpenCloud support window.** The current
  Production line plus every Rolling release since it. Rationale: Production
  is what OpenCloud recommends for production, and a family following that
  advice must not be excluded — today it is (7.2.x was never tested). Rolling
  is where the owner's deployment runs and where CS3 breakage arrives first.
  LTS is customer-only and out of scope. *Supported means CI runs it*: the
  matrix is Production, oldest Rolling in the window, newest Rolling, plus a
  non-blocking nightly canary on `opencloud-rolling:latest`.
  *Warn, never refuse:* outside the window the service logs and shows a
  notice and keeps backing up. Refusing would turn "OpenCloud upgraded a day
  early" into "no backups", and CS3 drift already fails loudly through the
  stale-backup path.

- **New decision #26 (locked): module path and layout.** The dotless module
  path made `go install …/cmd/decrypt` impossible — the one tool whose
  install-from-source fallback matters most. Moving to `internal/` lets the
  compiler enforce what is API. The three packages that stay public are the
  reference implementations of the formats this project promises to read
  forever; publishing them is part of "you are not locked in". `spikes/` is
  deleted; its findings live in `phase-0-findings.md`.

- **New decision #27 (locked): compose first.** OpenCloud's own deployment
  artifact is `opencloud-compose` (base file + `COMPOSE_FILE` overlays), and
  that is what households run. The add-on follows its conventions; Kustomize
  serves Kubernetes users second. The CI fixture becomes opencloud-compose
  plus the shipped add-on, so the thing tested is the thing installed — R9's
  lesson applied to packaging.

- **New decision #28 (locked): docs site.** VitePress (the repository
  already has a Vue/pnpm toolchain), GitHub Pages, English only, `/vX.Y/` per
  release and `/next/` from `main`. Rejected: Docusaurus (adds a React
  toolchain for the look of docs.opencloud.eu), MkDocs (adds Python). German
  docs were considered and rejected for maintenance cost; the UI stays
  bilingual.

- **Still open, owned by the phase docs:** dropping an OpenCloud version that
  left the window — MINOR or MAJOR (policy §2); the grace period for the
  previous Production line (policy §3; superseded by the #25 amendment in
  "Moving to OpenCloud 8.x"); per-Space metric labels (Phase 14);
  the CSP mechanism for the compose add-on (Phase 12; settled 2026-10-26:
  the documented edit of deployment-readiness decision 1, checked by
  `setup.sh`, phase-12 §12.2); busybox (Phase 11);
  R10's option; Phase 5b — v1 or backlog.

### Amendments from moving to OpenCloud 8.x (Phase 9, #64)

- **Production 7.2.x is outside the window (owner decision, 2026-10-07).**
  #25 asks for the current Production line. On 7.2.x (reva 2.46.x) a service
  account cannot create a project Space: the service account's permissions
  are a fixed set that ignores grants on the node, so the gateway's initial
  manager share for the creator is denied ("insufficient permissions to
  create that kind of share") and the Space is rolled back.
  `backupd provision-state-space` cannot work there, and the service
  account's grant on its own state Space would be ignored too. Upstream fixed
  it in reva e87f7a03 ("merge service account permissions with node grants",
  reva 2.47.0 = OpenCloud 7.3.0) and did not backport it to stable-2.46.
  Measured: PR #66's `production` E2E leg failed in `provision-state-space`
  while its Go integration suite passed. Working around it would need an
  admin to create the Space and hand it over, which is the procedure 8c
  replaced because it leaves a non-removable admin grant (decisions.md, 8c
  amendment). So 7.3.0 is a floor, and `versions.yaml` has no `production`
  leg until the next Production line (due 2026-10-26, built on a reva with
  the fix). An upstream backport request to stable-2.46 would bring 7.2.x
  back.
- **#25 amended: a version range over two majors, not a channel rule (owner
  decision, 2026-10-08).** Production is not a separate codebase: it is a
  Rolling release OpenCloud keeps patching on a side branch, and each new
  line restarts from `main`. The old rule ("the current Production line plus
  every Rolling release since it was cut") therefore restarted the window at
  every cut: on 2026-10-26 everything from 7.3.0 to the new line would have
  left at once, including the release households ran the day before, and
  the proposed 90-day grace for the previous Production line covered nobody.
  The rule now: every release of the newest two majors, from the oldest leg
  up, plus every patch of the current Production line, whatever its major.
  Legs: `oldest` (first release of the previous major, floor 7.3.0), because
  breaks land in minors too (7.5.0's data URLs) and the oldest version
  claimed must run; `previous-major` (its newest minor); `newest`;
  `production` (newest patch, kept because its patches come from a side
  branch). `Parse` refuses Rolling legs spanning three majors, so the window
  cannot silently grow. Rejected: a time-based window (would have pulled the
  broken 7.2 reva into range); newest-only (drops anyone a release behind).
  The channel survives only in the pin file, for the image and the
  Production patches.
- **Supported range: 7.3.0 to 8.1.0.** CI legs `oldest` (7.3.0),
  `previous-major` (7.5.0) and `newest` (8.1.0), pinned by digest. The full
  OpenCloud suite and the browser E2E passed on 7.3.0 and 8.1.0 in PR #66;
  7.5.0 was the only leg before PR #66 and is a leg again since #67.
  Per-item measurements: phase-9 doc, 9.3 outcome.
- **What did not change from 7.3.0 to 8.1.0:** the admin app-role id
  (`71881883-…`) and the `appRoleAssignments` / `memberOf` shape; the Space
  grants `Opaque` map and the permission sets `role.go` maps to roles; the
  state Space's overwrite semantics; graph `/me` as the source of the user
  id; read-straight-after-upload (the "too early" retry stays; whether 8.1
  still answers 425 was not observed). OpenCloud 8.1.0 vendors the same
  `go-cs3apis` pseudo-version as 7.3.0 and as this module, so no bump.
- **What changed, and what the plugin did about it (PR #66):**
  - *Data path below 7.5.* 7.3.0 and 7.4.0 hand out the public data gateway
    with a transfer token; 7.5.0 and 8.x the data server's own address
    without one (`expose_data_server` hard-coded on). `CS3_DATA_SERVER_URL`
    now rewrites only tokenless URLs, so one configuration serves the whole
    window and an upgrade across 7.5. It keys on the gateway's response,
    not on a version number.
  - *Default CSP.* 8.1.0 adds `blob:` to `style-src`. Neither 7.x nor 8.1
    allows `'wasm-unsafe-eval'`. The fixture's CSP is now 8.1's default plus
    that one line, on every leg; operators are told to start from their own
    version's default.
  - *Web SDK.* `extension-sdk`, `web-pkg`, `web-client` at 8.1.0. **One
    bundle serves both majors**: the same build passes E2E on a 7.3.0 and an
    8.1.0 host, so the policy needs no "bundle per OpenCloud major" clause.
  - *Version detection.* `backupd` reads `/status.php` `productversion` (no
    credential, same shape 7.2–8.1), warns outside the embedded window,
    never refuses (#25).
- **Canary proven (#67):** a hand-started dry run resolved
  `opencloud-rolling:latest` to 8.1.0, passed, and opened its test issue
  (#68).
- **Policy items (#67):** dropping a version that left the window is MINOR
  (policy §2): confirmed (owner, 2026-10-12). The
  90-day grace for the previous Production line (policy §3) is superseded by
  the amended #25: a release leaves only when the second major after its own
  ships, and the current Production line never leaves (confirmed, owner,
  2026-10-12). Neither has bound anything yet: the plugin is 0.x and the only
  drop (7.2.x) came before any release.

### Amendments from Phase 10.1 (silent-failure bugs, #70)

None reopens a locked decision. Two choices the plan left to the PR,
**confirmed (owner, 2026-10-12)**:

- **A state read that fails for any reason other than not-found or
  malformed fails the whole listing** (Space configurations, targets, run
  history). Alternative rejected for now: collecting it next to the
  `unreadable` keys, which would report a blinking backend as a corrupt
  record. Cost: one transient error fails that scheduler tick (logged; the
  next tick retries) or that API call.
- **An undecodable target record is an error for the full target list**
  (`ErrUnreadableTargets`), not a silent omission, because TW rotation and
  bootstrap act on what the list does not show. Members' own target view
  still skips it.

Also recorded: S3 access never falls back to ambient AWS credentials or the
cloud metadata service, server side (kopia) or in `takeout`; credentials are
static and explicit (review-2026-10.md F5, consistent with #14). Logs go to
stderr; stdout is command output only.

### Amendments from Phase 10.2 (diagnosability, #72)

None reopens a locked decision. The R8 amendment (the service log names
Spaces; notifications do not) covers the new request lines: they carry the
request path, which holds Space and job ids.

- **Every 5xx names its cause in the operator's log, on the request's one
  line, with a request id the client also gets** (`X-Request-Id`). The client
  still gets only the safe message. The line never holds the query string,
  any header, or a request or response body, which is where tokens, the Data
  Key at setup and target credentials travel; tests drive those routes and
  check the log.
- **Request id (owner decision, 2026-10-08):** a well-formed incoming
  `X-Request-Id` (1–128 characters of `[A-Za-z0-9._:-]`) is used as it is,
  from any caller, so a request can be followed from an ingress or the
  browser into this log; anything else is replaced by a minted one. Taking it
  from anyone is safe because the id only finds log lines and is never used
  to decide anything; the JSON handler escapes it. Not in the JSON error
  body or the UI for now.
- **Confirmed (owner, 2026-10-12):** levels: 503 WARN, other 5xx and panics
  ERROR, passing health probes DEBUG, everything else INFO.
- **Confirmed (owner, 2026-10-12):** an SMTP server's reply is logged by its
  numeric code only, never its text, because a reply to AUTH can quote the
  credentials. Locally produced causes (connect, TLS, timeout, the step that
  failed) are logged in full.

### Amendments from Phase 10.3 (configuration, #74)

None reopens a locked decision. All configuration is read, defaulted and
validated once at startup, and the environment reference is generated from
the declarations.

- **Configuration is declared per component (owner, 2026-10-09).** Each
  component declares the variables it needs on a struct of its own, with its
  defaults and its checks (`api.Env`, `cs3.Env`, `scheduler.Env`,
  `notify.SMTPEnv`, `targets.BootstrapEnv`). Each binary composes them into
  one root (`cmd/backupd/env.go`, `cmd/takeout/env.go`) and adds the checks
  that span components. Every part of the wiring is handed its own section,
  never the root. `internal/config` is machinery only (loader, `Secret`,
  reference renderer) and imports no domain package. *Why:* one struct for
  everything becomes a god object referenced everywhere, and its package has
  to know every component's rules and defaults (it imported `pkg/keys`, and
  a test had to hold its defaults equal to the packages' own).
  - Defaults are the values in the struct when it is loaded, taken from the
    component's own constants: no second copy.
  - Public packages (`pkg/keys`, `pkg/takeout`, 10.7) declare no variables;
    the binary declares those sections. `pkg/snapshot` neither, because
    `decrypt` links it.
  - The reference is one file per binary (`docs/reference/environment-*.md`),
    written by a golden test in the binary's package (`make generate`).

- **Secrets are redacted by type.** Whatever a deployment takes from a
  Kubernetes Secret (wrapping keys, the service account's id and secret,
  SMTP password, S3 access key ids and secrets) is a `config.Secret`, which
  cannot be formatted or logged as its value. The startup configuration line
  shows such a variable only as set or unset. This extends "never log key
  material" to every credential, by construction rather than by a list.
- **Confirmed (owner, 2026-10-12):** booleans accept exactly `true` and
  `false`; `STATE_BACKEND` accepts only `memory`; both refuse anything else
  at startup instead of reading it as "off"/"durable". The service account
  is required whenever `CS3_GATEWAY_ADDR` is set, for the service and every
  operator command alike. These refuse configurations rc.2 accepted.
- **Confirmed (owner, 2026-10-12); reworked 2026-10-09:** `BOOTSTRAP_ENABLE=true`
  is refused at startup when the `BOOTSTRAP_S3_*` target is incomplete or
  `TW_KEY` is unset. rc.2 failed on the first (after claiming the instance
  record) and skipped seeding silently on the second. `CS3_DATA_SERVER_URL` is
  checked at load as well, no longer only when dialling.

### Amendments from Phase 10.4 (fuzzing, frozen fixtures, #76)

None reopens a locked decision. The compatibility promises of
`compatibility-policy.md` §2 are now checked by tests: a Take-Out and sealed
target credentials written by the code of 2026-10-07 are committed, each with
the throwaway key generated for it (allowlisted by path in `.gitleaks.toml`),
and opened by every test run. Frozen fixtures are append-only.

- **Confirmed (owner, 2026-10-12):** a new frozen Take-Out is required for
  every new Take-Out format: a new manifest version, a new envelope version,
  or a new on-disk repository format written by kopia (format or index
  version, hash, encryption, ECC or splitter). Not for every kopia release:
  the existing fixture is what proves a kopia upgrade still reads an old
  repository. kopia's format is read from the repositories themselves, since
  kopia can change its default without a version bump of ours. A new sealed
  credential file is required for every new envelope version or payload
  shape.
- **Confirmed (owner, 2026-10-12):** the Take-Out manifest reader refuses a
  version below 1 and a blob id that is not a flat file name (`.`, `..`, or
  anything with a separator), both as a damaged Take-Out. No `takeout` ever
  wrote either; `Verify` would have read such an id as a path. The state
  key decoder accepts only the canonical form `EscapeSegment` writes:
  exactly two upper-case hex digits per escape, no escaped safe byte, no raw
  unsafe byte. Anything else gave one record a second key. `EscapeSegment`
  has only ever written the canonical form, so no stored key is affected.
- **Confirmed (owner, 2026-10-12):** the nightly fuzz run opens (or comments
  on) one issue labelled `fuzz` when it finds a failing input, like the
  OpenCloud canary. Only a failing input the fuzzer wrote counts; a run
  that fails for any other reason stays red without an issue.

### Amendments from Phase 10.5 (command line, #78)

None reopens a locked decision. `takeout` and `decrypt` keep their input
surface (no key flag, credentials from the environment only); the tests that
audit it are unchanged.

- **One exit-status convention for all three programs:** 0 success and
  help, 1 failure, 2 wrong usage. **Confirmed (owner, 2026-10-12):** "usage"
  is whatever is decidable from the command line alone, including a missing
  required flag, a stray positional argument (ignored before) and a rotation
  without `-service-stopped`; anything read from the environment is a
  failure.
- **`backupd` reads a command's flags before its configuration**, so help,
  version and wrong usage need no environment.
- **Confirmed (owner, 2026-10-12):** `takeout -insecure` is renamed
  `-plain-http` outright, with no deprecated alias: nothing has been
  released and the version is 0.x (compatibility-policy.md §1). The flag
  rules that do apply from 1.0.0 are added to §2: `decrypt`'s flags are
  never removed or renamed (an alias at most); `takeout`'s and `backupd`'s
  get the environment variables' one-MINOR deprecation with a warning.

### Amendments from Phase 10.6 (slim decrypt, #80)

None reopens a locked decision. The admin/user split of Path A is unchanged:
`takeout` still cannot link the decrypt path; `decrypt` can now no longer
link the S3 side either, and a test says so.

- **Confirmed (owner, 2026-10-12):** `decrypt` keeps the Azure SDK and
  Prometheus modules. kopia's core (`repo/blob`, `repo` via its metrics)
  imports them for every storage, the local filesystem included; removing
  them means patching or forking kopia, and replacing its reader is ruled
  out (AGENTS.md: no hand-rolled crypto or dedup). kopia's storage drivers,
  the AWS SDK and minio are gone and forbidden by test.
  `cmd/decrypt` pins the third-party modules it is built from, so a kopia
  upgrade that adds or drops one (Azure or Prometheus among them) fails a
  test instead of passing unnoticed.
- **Confirmed (owner, 2026-10-12):** the target-facing code lives in
  `internal/snapshot/s3repo` (the S3 storage opener) and `internal/takeout/remote`
  (extract, envelope publishing); `pkg/takeout` is the format only. Both
  new packages went to `internal/` with 10.7 (they were under `pkg/` until
  then); #26's public set is unchanged.


### Amendments from Phase 10.7 (module path and layout, #82)

None reopens a locked decision; #26 is implemented as written.

- **Confirmed (owner, 2026-10-12):** the Go toolchain is pinned to one
  patch release (`toolchain go1.26.9`), named the same in `go.mod`, the
  Dockerfile's build stage and the CI, fuzz and canary workflows; a test
  fails when they disagree. The language version stays `go 1.26`.
- **Confirmed (owner, 2026-10-12):** `.gitleaks.toml` allowlists the frozen
  credentials fixture under its old path (`pkg/targets/testdata/`) as well
  as its new one, because the history scan still meets it there.
- **Confirmed (owner, 2026-10-12):** no exported identifier under `pkg/`
  names a type declared under `internal/`; a test enforces it. A public API
  that does is unusable from outside the module. The durable key store
  therefore lives in `internal/keystore`, not `pkg/keys`, and the manifest's
  blob record is `takeout.BlobRef`.

### Amendments from Phase 10.8 (API request bodies and response headers, #90)

None reopens a locked decision.

- **Every JSON request body is read the same way (owner, 2026-10-12):**
  within its endpoint's size limit, exactly one JSON value, no field the
  endpoint does not define at any depth, an empty body refused. Before, two
  of the eight bodies refused unknown fields and the rest dropped them, so
  a misspelt field (`credential` for `credentials`) was answered with
  success having done less than asked. This refuses requests rc.2 accepted. The only client is
  the bundle of the same version, which sends no other fields.
- **Too large is 413 `payload_too_large` (owner, 2026-10-12)**; every other
  refusal stays 400 `bad_request`, "malformed request body". Neither names
  the field or repeats the input (owner, 2026-10-12).
- **Every response of `backupd` carries `Cache-Control: no-store` and
  `X-Content-Type-Options: nosniff` (owner, 2026-10-12):** errors, probes,
  a recovered panic and the base-path mount's own 404 included, not only
  `/api/v1/*`.
- **Only an explicit `[]` revokes a target from everyone (owner,
  2026-10-12).** `PUT /admin/targets/{id}/grants` with the `grants` field
  missing or `null` is refused (400) and the audience is unchanged; before,
  `{}` took the target away from every user.
- **The web bundle knows `payload_too_large` (owner, 2026-10-12)**, with its
  own wording ("too large", "nothing was changed"), and reads an envelope-less
  413 (an ingress's own page) the same way.
- Requiring `Content-Type: application/json` on requests with a body is
  left to its own PR (owner, 2026-10-12; #92).

### Amendments from Phase 10.8 (unit test speed, #94)

None reopens a locked decision.

- **Unit tests build with kopia's own `testing` tag (owner, 2026-10-12).**
  Under it kopia gives new repositories its fast, insecure test key
  derivation instead of scrypt, which was most of the unit run under
  `-race` (CI: 390 s, `internal/snapshot` alone 297 s; locally `make test`
  now takes under a minute). It is kopia's mechanism, not ours; nothing else
  in kopia changes under it but an opt-in fake clock. `make test` is the one
  definition and CI runs it.
- **The release derivation stays covered:** the frozen Take-Out was written
  with it and is opened by every run; the integration jobs build without the
  tag and create repositories with it (since #93: the job `integration
  (release key derivation)`; the `-race` runs set the tag); and a test compiled only without the
  tag fails when no frozen fixture uses kopia's release default (a kopia
  upgrade that changes it). The fixture generator refuses to run under the
  tag. No build that ships sets it.
- **Build, vet and lint are their own CI job** (`build / vet / lint`), beside
  `unit tests (race)` (owner, 2026-10-12). The required check
  `build / vet / lint / test` in the `Default` ruleset is replaced by those two.

### Amendments from Phase 10.8 A (lint set and trust boundaries, #84)

None reopens a locked decision; the ciphertext-only admin path and the
offline decrypt path are now lint rules (depguard, forbidigo) on top of the
dependency tests that already pinned them.

- **Error types are named `XxxError` (owner, 2026-10-12):** `NotFoundError`
  (`state`, `jobs`, `spacecfg`, `targets`, public `pkg/keys`),
  `MalformedError`, `ExistsError`, `UnreadableTargetsError`; sentinel values
  stay `ErrXxx`. `pkg/keys.ErrNotFound` → `NotFoundError` changes the public
  API, which 0.x allows (compatibility-policy §1); nothing was released.
- **gosec G115 stays on (owner, 2026-10-12):** CS3 sizes and timestamps
  (unsigned on the wire) are clamped to `math.MaxInt64` instead of wrapping
  negative; every other conversion carries a `//nolint:gosec` naming why it
  is in range.
- **Targeted `//nolint` with a reason, not global exclusions (owner,
  2026-10-12):** G704 (SSRF) on the OIDC discovery and JWKS fetch, whose
  URLs are the operator's issuer. G118 needed none: the instance record and
  the run lease are renewed and released with `context.WithoutCancel` of the
  caller's context instead of `context.Background()`, which keeps its values
  and still outlives it; tests prove a release after the caller's context
  ended still lands.
- **Test-support packages are test-only (owner, 2026-10-13):**
  `internal/testutil`, `internal/config/configtest` and
  `internal/state/statetest` may be imported from `_test.go` files only
  (depguard `test-support-in-tests-only`), and are therefore linted like
  tests. No binary imports them.

### Amendments from Phase 10.8 B (CI plumbing, #93)

Amends one #94 amendment: integration runs under `-race` now set kopia's
`testing` tag too; the release derivation moves to its own job.

- **Integration tests run under `-race` everywhere (owner, 2026-10-13):**
  the Garage job and every step of the OpenCloud suite, on every leg and
  the canary.
- **Integration runs select the integration tests only (owner,
  2026-10-13):** the test functions in files built only with the
  `integration` tag, derived from the sources by the Makefile. The unit
  tests in those packages, and the unit-only packages, ran in the unit job
  already; re-running them without the `testing` tag and under `-race`
  (`internal/snapshot` 378 s) was most of the Garage job's time.
- **Race-instrumented integration runs use kopia's `testing` tag (owner,
  2026-10-13), amending #94's "the integration jobs build without the
  tag":** scrypt is pure Go, the race detector multiplies its cost, and the
  Garage job outgrew go test's 10-minute limit (`internal/backup` ~620 s,
  288 s before `-race`). The release derivation is covered by a separate
  job, `integration (release key derivation)` (`make
  test-integration-release`): the same integration tests without the tag
  and without `-race`, plus the tests only such a build compiles
  (`TestFrozenTakeOutsCoverTheReleaseKeyDerivation`). Every repository
  those tests create uses scrypt. The frozen Take-Out is still opened by
  every run.
- **Coverage is reported, not gated (owner, 2026-10-13):** module-wide
  (`-coverpkg=./...`) in the job summary of the unit job, which runs
  `make cover` in place of `make test` (same flags plus a profile), and of
  the Garage job (integration tests only). The OpenCloud legs and the
  release-derivation job report none. The gate stays Phase 14's.
- **Module files are checked in CI (owner, 2026-10-13):** `go mod tidy
  -diff` and `go mod verify` (`make mod-check`).
- **The trust-boundary lint rules are probed in CI (owner, 2026-10-13):**
  `make lint-probe` breaks each depguard rule and forbidigo pattern in a
  copy of the sources and fails unless lint reports each violation.
- **A new depguard rule or forbidigo pattern is not complete without a
  probe (owner, 2026-10-13)** in `test/lintprobe/lint-probe.sh`, the same
  way a backup path is not complete without its restore test.
- **`integration (release key derivation)` is a required check (owner,
  2026-10-13)** in ruleset `Default`, beside `integration (Garage
  fixture)`, so no merge skips the release derivation.

### Amendments from Phase 10.8 follow-up (request content type, #92)

- **Request bodies must be declared as JSON (owner, 2026-10-13):** a body
  route answers 415 `unsupported_media_type` unless the request carries
  exactly one `Content-Type` of `application/json`, without a charset or
  with `charset=utf-8`; the body is not read. The web bundle knows the
  code.
- **Confirmed (owner, 2026-10-13):** parameters other than `charset` are
  ignored rather than refused (`application/json` defines none);
  `application/*+json` types are refused; the web advice for the code is
  "nothing was changed, reload the page".

### Amendments from Phase 11.1 (licensing, #99)

The audit #23 was conditional on is done; Apache-2.0 stands. Two findings
needed exceptions: MPL-2.0 until `decrypt` is slimmed further, AGPL-3.0 for
good.

- **Correction to #23's rationale:** "matches OpenCloud and its web
  extensions" is half true. The OpenCloud server is Apache-2.0; OpenCloud
  Web, its extension SDK (`@opencloud-eu/extension-sdk`, `web-pkg`,
  `web-client`) and `opencloud-eu/web-extensions` are AGPL-3.0. Apache-2.0
  code may be combined with AGPL-3.0 code (the compatibility runs that way),
  so the decision is unaffected.
- **`LICENSE` is the Apache-2.0 text; no per-file headers and no NOTICE of
  our own (owner, 2026-10-13).**
- **License allow-list (owner, 2026-10-13):** Apache-2.0, BSD-2-Clause,
  BSD-3-Clause, MIT, ISC, CC0-1.0. CC0-1.0 is needed for `zeebo/blake3`
  (through kopia). MPL-2.0 and anything else only as a named exception.
- **Exception: MPL-2.0 for `github.com/mxk/go-vss` (owner, 2026-10-13).**
  kopia's upload path links it (and `go-ole`) into the Windows `decrypt`
  only, because `decrypt` reaches `internal/snapshot`, which holds the
  backup side as well. Its notice links the module's source on
  proxy.golang.org. The license is not the problem (file-level copyleft,
  met by the link); the offline recovery tool linking backup code it never
  runs is. Follow-up: `decrypt` stops linking kopia's upload path,
  continuing 10.6; MPL-2.0 then leaves the allow-list.
- **Standing exception: AGPL-3.0 for the extension SDK's stylesheet
  (owner, 2026-10-13),** and only that file (`dist/tailwind.css`): Tailwind
  compiles its theme into the bundle's CSS, so that part of the bundle is
  AGPL-3.0 material. Any other SDK module in the bundle fails the build. The
  notices link the SDK's npm tarball and repository. Not to be removed:
  the bundle runs inside OpenCloud Web (AGPL-3.0) and shares the host's
  `web-pkg`, `web-client` and Vue at runtime, so dropping the stylesheet
  would remove AGPL bytes from the artifact without changing what the
  extension is part of, at the cost of a stylesheet of our own and drift
  from the host's design tokens. Stated plainly instead: our sources are
  Apache-2.0; the distributed bundle contains AGPL-3.0 material and runs as
  part of an AGPL-3.0 application.
- **The web audit reads the bundle, not a dependency list (owner,
  2026-10-13).** `pnpm licenses --prod` sees three packages; the bundle
  holds eight, including the Module Federation runtime (from the SDK, a
  devDependency). A Vite plugin traces every bundled module to its package
  and fails the build on a license outside the list, a missing license
  file, a module it cannot trace, or a host-provided package (Vue,
  `web-pkg`, …), which proves the "not bundled" claim on every build.
- **Notices are generated where they ship, never committed (owner,
  2026-10-13):** the image builds and, from 11.3, the release.
- **The web image drops busybox (owner, 2026-10-13):** a static Go
  program, `cmd/install-bundle`, on distroless does the copy. No shell, no
  GPL-2.0 source offer. The default command keeps the documented
  initContainer working; an initContainer that overrides the command with
  `sh -c "mkdir … && cp …"` breaks, and the README says so. The owner's
  deployment (knoppiks-home) runs the default command.
- **The web image builds from the repository root (owner, 2026-10-13)**
  (`-f web/Dockerfile .`), with `web/Dockerfile.dockerignore` admitting only
  the web sources and install-bundle's packages.
- **Where the notices sit (owner, 2026-10-13):** Images:
  `/licenses/LICENSE` and `/licenses/THIRD_PARTY_NOTICES` (the image's Go
  programs, for its platform); the web image also
  `/licenses/backup-vault/THIRD_PARTY_NOTICES`. The bundle carries its own
  `THIRD_PARTY_NOTICES` beside `manifest.json`, so the notices reach
  OpenCloud's apps directory with it.
- **What the notices contain (owner, 2026-10-13)** beyond each
  dependency's license and NOTICE files: the Go standard library's license
  (every Go binary embeds it; go-licenses does not report it); code that
  build plugins generate into the bundle, attributed to the plugin
  (`@module-federation/vite`, `vite`, `tailwindcss`); and a supplement for
  `hash-wasm`, whose embedded argon2 derives from `golang.org/x/crypto`
  (BSD-3-Clause) and whose blake2b is used under CC0-1.0.
- **`install-bundle` behaves like `cp -R` (owner, 2026-10-13):**
  the bundle's files are replaced, others in the volume are left alone. It
  refuses a symlink in the bundle, writes through an `os.Root` so nothing
  already in the volume redirects a write, and refuses positional
  arguments, so a leftover one-liner in `args` fails instead of being
  ignored.
- **The license check is probed like the lint rules (owner,
  2026-10-13):** `make license-probe` (CI) feeds it a stand-in dependency without a
  license and one under GPL-3.0 and fails unless both are refused. A change
  to the allow-list or the script is not complete with the probe failing.
- **`third-party licenses` is a required check (owner, 2026-10-13)** in
  ruleset `Default`.
- **go-licenses is pinned (v2.0.1) (owner, 2026-10-13)** in
  `scripts/third-party-notices.sh` only, the one place that runs it, until
  11.7 settles how tool versions are shared.

### Amendments from Phase 11.2 (version in every artifact, #102)

Implements #24's runtime check. None reopens a locked decision.

- **What the bundle says on a difference (owner, 2026-10-14):** a different
  API level warns admins (both versions, what to do) and gives members a
  calm "reload, else ask your administrator"; the same API level with a
  different version informs admins only. Shown on the member Overview and
  the admin's destinations page; asked once per page load.
- **`dev` compares the API level only (owner, 2026-10-14),** so development
  and the E2E fixture (unstamped bundle) stay quiet.
- **The API level is a Go constant with a TypeScript twin (owner,
  2026-10-14):** `internal/api.APILevel`, `web/src/api/apilevel.ts`; a Go
  test fails when they differ. Level 1 is the API as of 11.2.
- **The stamp's date is the commit's time (owner, 2026-10-14),** in UTC, so
  the same commit builds the same binary and image labels.
- **Every build is stamped with `git describe` (owner, 2026-10-14)**
  against `v[0-9]*` tags (`--abbrev=12 --dirty`): `make build`, the images
  via `make image`/`web-image`, CI; the release sets VERSION to the tag
  itself, because describe may name an -rc tag on the same commit.
- **Confirmed (owner, 2026-10-14):** a `go install`ed binary without VCS
  information reads its commit and time from its pseudo-version; a build in
  a checkout keeps the full `vcs.revision`.
- **Confirmed (owner, 2026-10-14):** the OCI labels are the Dockerfiles' own
  (title, description, source, licenses, version, revision, created); the
  release no longer passes metadata-action's labels, whose `created` is the
  build time. The web image's `licenses` is `Apache-2.0 AND AGPL-3.0` (the
  SDK stylesheet, 11.1).
- **Confirmed (owner, 2026-10-14):** the admin destinations page names both
  versions under the list ("Backup Vault X, backup service Y"), for bug
  reports; members are not shown versions.
- **Confirmed (owner, 2026-10-14):** CI checks every artifact of the two
  images reports one version and commit (`make image-stamp-check`: the
  programs' `-version`, both labels, the bundle's constant), and an E2E
  plays a service of another release by altering `/version` in the browser.
- **Confirmed (owner, 2026-10-14):** `AdminApi.openCloudVersion` is replaced
  by `serviceVersion`; the destinations page reads the OpenCloud check from
  the same single answer.

### Amendments from Phase 11.3 (GitHub Releases, #104)

None reopens a locked decision. Takes over the release-workflow parts of
11.4.

- **Publishing the draft is the approval, also for the images (owner,
  2026-10-15).** The tag push pushes both images by digest only, signs and
  attests them; `release-publish.yml` adds `X.Y.Z` (and `X.Y` while it is the
  newest published patch of X.Y) when the draft is published. Pre-releases
  get only `X.Y.Z-rc.N`. No `latest` (unchanged). Digests of a draft that is
  never published stay untagged in GHCR and are deleted by hand.
- **Signature (owner, 2026-10-15):** keyless cosign over `SHA256SUMS`, as
  one `SHA256SUMS.sigstore.json` bundle; the identity is `release.yml` at
  the tag. Plus GitHub build provenance for every asset `SHA256SUMS` lists.
  `SHA256SUMS` covers every asset, including image SBOMs and `images.txt`
  (the digests), so the publish step trusts the digests only through the
  signature.
- **Images (owner, 2026-10-15):** BuildKit's provenance and SBOM off; cosign
  signature (recursive), `attest-build-provenance` pushed to the registry,
  and a syft SPDX SBOM per platform image, attested on that image and
  attached to the release.
- **Archives (owner, 2026-10-15):** `<program>_<version>_<os>_<arch>` with
  the version without its `v`; tar.gz, zip for Windows; one directory with
  the program, `LICENSE` and the notices for that platform only (the
  Windows `decrypt` names `go-vss`, the others do not). Archives and the
  web bundle archive rebuild bit-identically from the same commit (fixed
  times, owners, order); SBOMs do not (syft writes a timestamp and UUID).
- **The web bundle is a release asset (owner, 2026-10-15):**
  `backup-vault_<version>.tar.gz` (bundle, its notices, `LICENSE`), for
  installs without the initContainer image. `web/package.json`'s version is
  set in the release build only; the committed file stays 0.0.0.
- **One build definition (owner, 2026-10-15):** `.goreleaser.yaml`, run
  through make (`decrypt-release`, `release-snapshot`, `release`), which
  passes the stamp. CI's `release assets (snapshot)` builds every asset on
  every pull request and runs the same checks as the release
  (`scripts/check-release-assets.sh`), plus a probe that the check still
  refuses damaged assets. It replaces `decrypt-cross-build`. GoReleaser,
  syft and Node are pinned in both `ci.yml` and `release.yml`; a Go test
  fails when they differ.
- **Release workflow guards (owner, 2026-10-15; from 11.4):** refuses a ref
  that is not a `vX.Y.Z[-rc.N]` tag, a tag whose commit is not on `main`
  (R5), and a tag whose release is already published. `concurrency` per
  tag. Re-run = `workflow_dispatch` on the tag; it replaces the draft.
  **No `release` environment** (solo maintainer; the draft gates).
- **Release notes (owner, 2026-10-15):** GoReleaser's changelog off;
  `scripts/release-notes.sh` writes the images by digest, the asset list and
  the verification steps. Categorised notes are 11.5.
- **Users verify with `scripts/verify-release.sh`** or the two commands it
  wraps (README "Verifying a release"); it runs under macOS's bash 3.2.
  macOS binaries stay un-notarised (backlog); the README says how to clear
  the quarantine flag.
- **cosign is pinned, and its major is part of the user contract (owner,
  2026-10-15, #108).** Files verify with cosign v2.4 or newer; images need
  the major the release signs with (v3), since an older one finds no
  signature. `COSIGN_VERSION` is pinned in `release.yml` and
  `release-publish.yml`; a Go test fails when they differ or when README and
  the release notes name another major. Bumping the major is therefore a
  documented change for users, not a silent one.

### Amendments from Phase 11.4 (tags and manifests, #110)

None reopens a locked decision.

- **Release tags are immutable for everyone, the owner included (owner,
  2026-10-16).** Two rulesets on `refs/tags/v*`: no update, deletion or
  force push, with no bypass; creation by the repository admin role only.
  A mistaken tag is superseded by the next version, never re-pointed.
- **`deploy/` is checked, not written by the release (owner, 2026-10-16).**
  No workflow commits to `main`. CI refuses a manifest naming this
  project's images at anything but a published version tag (optionally
  with its digest). Until `v0.1.0`, `deploy/` names the newest release
  candidate; Renovate (11.6) takes over the bump.

### Amendments from Phase 11.5 (release notes, #112)

Replaces the planned `CHANGELOG.md` and PR-label categories.

- **The changelog is the GitHub release notes (owner, 2026-10-17)**, built
  from the issues a release ships, grouped by `kind/`, `hint/Breaking` and
  `hint/Operator Action` first, then the OpenCloud legs tested by digest.
  No CHANGELOG file. Generated deterministically; the owner edits the
  draft. No language model writes them.
- **Labels on issues, not PRs (owner, 2026-10-17):** `kind/` (exactly one),
  `aspect/`, `hint/`, `status/`. They live on GitHub only; AGENTS.md
  describes them.
- **Milestones are phases, not versions (owner, 2026-10-17).** A release's
  issues come from what was merged since the previous final tag, so
  phases and releases need not line up.
- **Checks (owner, 2026-10-17):** a PR must close an issue of this
  repository with one `kind/` and a milestone (`pr-issue.yml`, required);
  a final release refuses an issue without one `kind/`, an rc warns.
- **`.agents/` leaves git in Phase 13 (owner, 2026-10-17)**, following the
  knoppiks-home conventions (phase-13 §13.6).

### Amendments from Phase 11.6 (dependency updates and scanning, #116)

None reopens a locked decision.

- **Renovate runs as the hosted Mend app (owner, 2026-10-19)**; the repository
  holds only `renovate.json`. **Nothing is automerged** until every job is
  required (11.7); OpenCloud legs, the web SDK and the CS3 APIs never.
- **Actions are pinned by commit through Renovate (owner, 2026-10-19)**
  (`helpers:pinGitHubActionDigests`): its first pull request pins them.
  11.7 enforces it in the repository settings.
- **Scanners:** govulncheck (source mode, `./cmd/...` on every shipped
  platform, blocking on reachable), **osv-scanner** for the web, **Trivy**
  for the images (owner, 2026-10-19; Trivy over grype). The scanners run
  as images pinned by digest (osv-scanner v2.7.0 needs Go 1.27 to build),
  govulncheck with the project's own toolchain, since it judges the
  standard library by it.
- **The web audit is judged against the bundle, not the lockfile (owner,
  2026-10-19)**, for the reason the license audit is (11.1): `--prod` sees 3
  of the bundle's packages. Blocking: high, critical, unrated or malicious
  findings in a package whose own files are in the bundle. Packages that
  contribute only generated code (vite, Tailwind, the Module Federation
  plugin) and tooling are listed, not blocking: their advisories concern
  the tool.
- **The image gate is a fixable CRITICAL** (as planned); HIGH and unfixed
  are listed. The release scans both platform images by digest before
  signing them.
- **Three-day minimum release age** for npm and Go modules (proposed in
  #116, for the owner's review): a hijacked release is usually withdrawn
  within that time. Not for security fixes, and not for datasources
  without release timestamps, whose updates it would hold forever.

### Amendments from Phase 11.7 (CI hardening, #125)

None reopens a locked decision.

- **Every external action is pinned to a commit (owner, 2026-10-20)**, with
  its version as a comment for Renovate; the repository refuses unpinned
  ones, and allows GitHub-owned and verified actions plus an explicit list.
- **One set of tool versions for `make` and CI (owner, 2026-10-20):** Go
  tools as `tool` directives in their own modules under `tools/`; other
  tools as images pinned by digest. CI runs the make targets.
- **The pipeline's own files are linted, and any finding fails (owner,
  2026-10-20):** actionlint, zizmor, shellcheck, hadolint. Exceptions carry
  their reason where they are made.
- **No Actions cache where a release is built.** A cache can be written by
  any pull request's run; the jobs that build what ships read none on a tag.
- **Every CI job is required except `fuzz (short)` (owner, 2026-10-20)**,
  until its intermittent time-out is fixed.

### Amendments from Phase 11.8 (repository hygiene, #137)

None reopens a locked decision.

- **Security fixes go to the newest published release only while 0.x
  (owner, 2026-10-21).** No backports; release candidates are never fixed.
  Reports go through GitHub's private vulnerability reporting (enabled
  2026-10-21); acknowledgement within 14 days, best effort (solo
  maintainer), no fixed disclosure deadline.
- **Security scope follows the threat model.** In: key handling, the
  ciphertext-only admin boundary, access between users, silently failing
  backups, release verification. Out, as documented behaviour: Garage's
  missing Object Lock, the server's wrapped copy of the Data Key (whoever
  controls the cluster can decrypt; the boundary is the OpenCloud admin
  *role*), the service-account secret, upstream vulnerabilities.
- **Questions are issues with `kind/Question` (owner, 2026-10-21)**, not
  Discussions. Issue forms preset the kind (Bug, Feature, Question); no
  blank issues; no milestone preset, the owner triages.
- **CODEOWNERS is `* @knoppiks`** and the ruleset does not require a code
  owner's review (a solo maintainer cannot approve his own pull request).
- **`make build` strips like the release (owner, 2026-10-21)**; `DEBUG=1`
  keeps symbols.
- **`.editorconfig` is checked, except indentation.** editorconfig-checker
  (a `tools/` module) runs in CI's lint job over every tracked file:
  charset, LF, final newline, trailing whitespace. Indentation stays with
  gofmt and prettier: its check flagged 345 lines, all inside raw strings,
  heredocs and multi-line jq programs.

### Amendments from Phase 12 (packaging; #152, waiting for OpenCloud)

Amends #16's single-instance check; reopens nothing else.

- **Startup waits for OpenCloud, with a deadline (owner, 2026-10-28).**
  `STARTUP_WAIT_SECONDS`, default 120; `0` waits as long as it takes. An
  orchestrator that restarts with backoff (Kubernetes) keeps the default and
  lets the pod die after it; the Compose add-on sets `0`, because Compose
  restarts by policy without any ordering on OpenCloud's health.
- **The listener comes first.** While startup waits, `/healthz` answers 200,
  `/readyz` 503, every other route 503 `starting`. SIGTERM during the wait
  is a clean stop (exit 0).
- **Only "not up yet" is waited out.** Measured on the fixture
  (phase-0-findings.md, "Phase 12 spike" §4): a booting OpenCloud yields
  gRPC `Unavailable`/`DeadlineExceeded` and nothing else; a wrong
  service-account secret yields `CODE_INTERNAL` from `Authenticate` as soon
  as the gateway listens. So transport errors and CS3 `CODE_UNAVAILABLE` are
  retried (1 s doubling to 30 s, a log line at most every 30 s); any other
  CS3 answer stays fatal at once: wrong secret, missing state Space, unsafe
  state Space. Configuration errors are fatal before the listener starts.
  Operator commands (`rotate-*`) do not wait.
- **#16 amended: a stale instance record is waited out, a live one is
  refused (owner, 2026-10-28).** After an unclean stop (host reboot,
  SIGKILL) the record outlives its process by up to the 2-minute TTL, and
  the replacement used to exit until it expired. Now the replacement watches
  the record (re-read every TTL/12): renewed — the other instance is alive
  (it renews every TTL/3) — means `ErrAnotherInstance` as before; expired or
  withdrawn unrenewed means take over. The wait is bounded by the record's
  own TTL, not by `STARTUP_WAIT_SECONDS`. Still a check, not a lock.

### Amendments from Phase 12 (packaging; #156, the compose add-on)

None reopens a locked decision.

- **The add-on is distributed as a release archive (owner, 2026-10-28).**
  The repository's copy names no version: images are
  `${BACKUP_[WEB_]DOCKER_IMAGE:-ghcr.io/…}:${BACKUP_VERSION:?…}`. The
  release (#160) stamps `:?…` into `:-<version>@sha256:<digest>`, each image
  its own digest; the docs show the stamped form. `BACKUP_VERSION` stays an
  override (a mirror, the fixture's CI build). A test holds the form.
  `check-deploy-images.sh` and kubeconform cover `deploy/*.yaml` only.
- **Own CA through `SSL_CERT_DIR`, not `SSL_CERT_FILE`.** The spike measured
  `SSL_CERT_FILE`, which replaces the public bundle and would break a
  publicly certified backup destination. `backup/ca/` (or `BACKUP_CA_DIR`)
  is mounted as `SSL_CERT_DIR`, which adds. Measured with local certificates:
  issuer discovery, token validation, Graph calls.
- **Both proxy setups ship (owner, 2026-10-28):** `traefik/backup.yml` and
  `external-proxy/backup.yml` (port on `127.0.0.1`, default 9280). Both
  walked by hand (phase-0-findings.md, "Phase 12 spike" §5); CI covers the
  Traefik one with #158.
- **Keycloak / external IdPs: not supported yet (owner, 2026-10-28).**
  Documented; admin detection with role claims is unmeasured (#162,
  Roadmap).
- **OpenCloud version (owner, 2026-10-28):** opencloud-compose `main`
  defaults to OpenCloud 9.0.0 (2026-10-28), outside the tested window. The
  add-on's README tells operators to set `OC_DOCKER_TAG` to a supported
  version; `setup.sh` (#157) warns.
- **All add-on variables are `BACKUP_*`** in opencloud-compose's `.env`,
  including the service account (`BACKUP_OC_SERVICE_ACCOUNT_*`), so nothing
  collides with OpenCloud's own variables. Mail settings are the add-on's
  own, not upstream's `SMTP_*`: the two mailers differ in what they accept.

### Amendments from Phase 12 (packaging; #157, setup.sh)

None reopens a locked decision.

- **`backup/setup.sh` fills in, never replaces.** Keys, service account and
  state Space are written only into empty `.env` entries, single-quoted; a
  configured `BACKUP_STATE_SPACE_ID` means no provisioning (decision #16's
  orphaning rule). A service account in `.env` that differs from OpenCloud's
  is refused, not corrected. It never prints a key or the secret.
- **It checks, and does not edit, OpenCloud's files** (CSP, 12.2): a missing
  `'wasm-unsafe-eval'` is a to-do, a wrong `COMPOSE_FILE` stops it before
  anything is written, an untested `OC_DOCKER_TAG` and an `idm/*` overlay are
  warnings. Its tested range is held to `versions.yaml` by a test.
- **It starts OpenCloud when needed**, with stand-ins for the add-on's
  required variables that are still empty: Compose refuses to read
  `backup.yml` without them even for a command about `opencloud`, and those
  commands never create `backupd`.
- **Provisioning is retried while OpenCloud starts** (24 x 5 s), except after
  "the Space was created but is not usable": a retry there would create a
  second Space.
- **The add-on's README is `backup/README.md`.** At the top level, copying the
  add-on into an opencloud-compose checkout replaced upstream's README.
- Tested against a fake `docker` (`make compose-test`, in CI); walked once on
  a fresh opencloud-compose checkout that had never started OpenCloud
  (phase-0-findings.md, "Phase 12 spike" §6).

### Amendments from Phase 12 (packaging; #158, the fixture)

None reopens a locked decision; this is #27 applied to the tests.

- **The OpenCloud fixture is opencloud-compose + the add-on + a test-only
  overlay.** The bespoke compose file, its Caddy proxy and its own CSP file
  are gone. `up.sh` fetches opencloud-compose by commit
  (`test/fixtures/opencloud/opencloud-compose.env`; git verifies the
  content), copies `deploy/compose/` in, appends the add-on's `.env.example`,
  makes the README's CSP edit and sets the rest through `.env`, as an
  operator does. `fixture.yml` adds only what no operator sets: the CS3 ports
  on loopback, and Garage's name for the add-on's backupd. No sha256 of a
  tarball: Renovate could not bump it, and a commit fetched by git is
  checked anyway.
- **Origin `https://cloud.opencloud.localhost:9200`.** The add-on's backupd
  must reach the OIDC issuer from inside the network, which rules out
  `localhost`; `*.localhost` resolves to loopback on the host
  (systemd-resolved, Chrome, curl) and to Traefik inside (upstream's alias),
  so no `/etc/hosts` edit. A test CA per stack signs the certificate; the
  host trusts it through `SSL_CERT_FILE`, backupd through `backup/ca/`.
- **Two modes (`FIXTURE_BACKUPD`).** `host` (`make dev-up`, the integration
  job): `host-backupd.yml` leaves the add-on's containers out and Traefik
  routes `/backup/api` to the host's :8080; the add-on's required variables
  get stand-ins per command (`lib.sh`), never in `.env`. `container` (the
  E2E job): images built in the job, `backup/setup.sh` run as an operator
  would, the add-on's installer puts the extension in place, and the E2E
  global-setup starts no backupd. The integration job stays in host mode:
  its tests need OpenCloud, not backupd, and it saves the image builds.
- **The dev Garage is `garage.opencloud.localhost:3900`** for both the
  service and the take-out tool: loopback on the host, `host-gateway` in the
  add-on's container.
- **Renovate moves the commit to `main`'s head** (custom regex manager,
  `git-refs`); the canary runs on `main` itself (`compose-ref: main`).
- `setup.sh` reads a tag pinned by digest (`8.1.0@sha256:…`) as its release:
  the fixture pins OpenCloud that way, and so may an operator.

### Amendments from Phase 12 (packaging; #159, Kustomize)

None reopens a locked decision.

- **`deploy/*.yaml` moved into `deploy/kustomize/base`**, with
  `overlays/example` (every `REPLACE_ME`) and `components/web-extension`. One
  copy; the Secret is in the example overlay only, because a placeholder
  Secret in a base would overwrite real keys on the next `apply -k`.
- **The base names no release, like the compose add-on (#156):**
  `images:` sets `newTag: unreleased` and `app.kubernetes.io/version:
  unreleased` (not on selectors). #160 stamps both, `newTag` plus `digest`
  (Kustomize 5.8 renders `name:tag@digest`). The post-release Renovate bump
  of `deploy/` (#110) is gone; `check-deploy-images.sh` stays, for #160's
  archives, and CI runs only its own test.
- **Settings move into `backupd.env`** → a generated ConfigMap
  (`opencloud-backup-env`, hashed, so a change rolls the pod), shared by the
  Deployment and the operator commands; secrets stay `secretKeyRef`.
- **Operator commands are suspended CronJobs** (`kubectl create job
  --from=cronjob/…`), not suspended Jobs: a Job's template is immutable, so
  the next `apply -k` after any image or ConfigMap change would fail. Their
  pods are `component: operator-command`, so the Service never routes to
  them and the service's NetworkPolicy does not cover them. Walked with the
  binary and exactly their environment against the fixture: provision with
  `STATE_SPACE_ID=""` overriding the placeholder, then both rotations.
- **NetworkPolicy**: ingress from the ingress controller's namespace on
  8080; egress DNS, OpenCloud's namespace on 9142/9158, 443 and 3900
  anywhere. Probes are not listed (kubelet traffic is exempt on Calico and
  Cilium; the test checks readiness survives). Tested in CI on kind + Calico
  with stand-in pods, every connection shown to work before the policy is
  applied (`make k8s-kind-test`).
- **Web extension**: the Component's initContainer runs as OpenCloud's uid
  and copies into the data volume (`install-bundle -to`), like the compose
  add-on. A first design mounted an emptyDir with `subPath` under the apps
  directory; on a fresh data volume the runtime then creates
  `web/assets/apps` as root, and OpenCloud (uid 1000) could no longer write
  under `web/assets`. The kind test checks both.
- **Helm (12.4 spike)**: `opencloud-eu/helm` is archived (community charts;
  supported charts are commercial). `opencloud-microservices` takes
  `services.web.additionalInitContainers` with its `apps` volume;
  `opencloud` has no hook, so a post-renderer with the Component. Read from
  the chart source (72de94b), not deployed.
- **`GOMEMLIMIT` from the downward API is not done**: the service already
  derives the limit from the cgroup, less the memory-backed volumes
  (internal/memlimit), which the downward API value would override with a
  worse one.
- **Kubernetes 1.35 to 1.37**, the minors upstream maintains on 2026-11-02;
  kubeconform validates oldest and newest, a test holds README and Makefile
  together.

### Amendments from Phase 12 (packaging; #160, release archives)

None reopens a locked decision.

- **Two assets (owner, 2026-11-05):** `backup-vault-compose_<ver>.tar.gz`
  and `backup-vault-kustomize_<ver>.tar.gz`. The compose archive has **no
  wrapping directory**: it unpacks straight into an opencloud-compose
  checkout (`backup/`, `traefik/backup.yml`, `external-proxy/backup.yml`,
  `LICENSE` under `backup/`), file entries only, so upstream's directories
  keep their own modes. The Kustomize archive wraps in
  `backup-vault-kustomize_<ver>/`.
- **Stamped in the release job from `images.txt`** (`make deploy-archives`,
  `scripts/deploy-archives.sh`), before GoReleaser, so `SHA256SUMS`, its
  signature and build provenance cover them like every other asset. Only
  git-tracked files, git's modes (`setup.sh` 0755, the rest 0644), root
  owner, the commit's time: bit-identical rebuilds. Compose:
  `${BACKUP_VERSION:-<ver>@sha256:…}`; Kustomize: `newTag` + `digest`, and
  `app.kubernetes.io/version`.
- **Checked twice (owner, 2026-11-05).** Offline in the release
  (`check-deploy-archives.sh`, run by `check-release-assets.sh`): file list
  and modes against git, every image against `images.txt`, and the base and
  the Component as Kustomize renders them. Against the registry in
  `release-publish.yml` after tagging (`check-deploy-images.sh`, which now
  reads compose defaults and kustomization `images:` through
  `deploy-images.sh`): a draft has no tags to check yet.
- **Every pull request builds and checks them (owner, 2026-11-05):**
  `make release-snapshot` stamps with stand-in digests, listed in a stand-in
  `images.txt`. `make deploy-images` probes what the check refuses.
- A remote Kustomize base at a release tag names `unreleased` like `main`;
  the README tells such users to set the images by digest in their overlay.

### Amendments from moving to OpenCloud 9.x (#194)

None reopens a locked decision. This applies #25 (as amended by "Moving to
OpenCloud 8.x") to the releases since October 2026.

- **Supported range: 8.0.0 to 9.3.0, plus every 9.1.x patch release.** 7.x
  left when 9.0.0 shipped. On it the service warns and continues to run.
- **The `production` leg is back.** OpenCloud's Production line is 9.1.x (its
  lifecycle page and the `opencloudeu/opencloud` image). It is above the
  7.3.0 floor, so `provision-state-space` works on it. The line came from
  9.1.0, not from 8.2.0 as expected in October; no 8.2.0 was released.
- **Measured on 8.0.0, 9.1.2 and 9.3.0 (local, 2026-12-30):** the OpenCloud
  integration suite and the browser E2E pass with no change to the plugin.
  The nightly canary passed on every run since 2026-10-07, so 9.0.0 to 9.2.0
  ran while each was `latest`.
- **What did not change up to 9.3.0:** the admin app-role id, and the
  `go-cs3apis` version OpenCloud uses. 9.3.0 is on reva v3 (9.1.x on v2).
- **The web bundle is still built with SDK 8.1.0** and passes on a 9.3.0
  host. The SDK update is a separate change.
- **Default CSP:** 9.1 adds `blob:` to `media-src`. Neither 8.x nor 9.x allows
  `'wasm-unsafe-eval'`, so the documented edit stays.

---

## Trust & key model

- **DK (Data Key):** 256-bit random, per Space; doubles as the kopia repo
  password; plaintext only in memory during a run; never stored plaintext.
- **RK (Recovery Key):** generated **client-side** at setup, shown once, stored by
  the user externally (password manager). Plaintext RK **never crosses the wire**.
  Wraps the DK via an Argon2id-derived KEK. Replaceable without touching the DK
  (`POST .../backup/recovery-key/rotate`); the re-wrap happens in the browser and
  the DK is not sent on that path.
- **The DK *is* sent to the server, once, at setup, over TLS.** That is the
  price of decision #1: unattended runs need the server to reconstruct the DK, so
  it must receive it to produce the SRW wrap. It is held in memory for the
  duration of that request, zeroized after wrapping, and never stored in
  plaintext. Saying this plainly matters — "the Recovery Key never crosses the
  network" is true and is sometimes misread as "no key material ever does".
- **SRW (Server Runtime Wrap):** server-held wrapped DK enabling unattended runs;
  KEK from K8s secret / KMS. The wrapped DK is stored in the state Space **and
  published to the target** as `server.ocbke` (R1 amendment above), so the state
  Space is not a single point of failure for unattended runs. Retirable with
  `backupd rotate-srw` (R2 amendment below).
- **Service-account secret (`OC_SERVICE_ACCOUNT_SECRET`):** not a key in this
  scheme, and the most valuable secret in the deployment. It carries **owner
  scope on every Space**, which is to say plaintext — it is how the worker reads
  the data it backs up. SRW and TW only ever unlock *ciphertext*; this one does
  not need to unlock anything. Whoever holds it does not need a Data Key, a
  target, or this service. Same custody as SRW/TW (cluster Secret, never in the
  admin UI, never logged), rotated in OpenCloud rather than here.
- **TW (Target Wrap):** a cluster/KMS-held key that wraps **S3 target
  credentials** at rest (decision #14). Same custody class as SRW — lives in a
  K8s secret / KMS, never in the admin UI, never logged. Distinct key from SRW so
  the two concerns (data-key custody vs. target-credential custody) rotate
  independently — and the service **refuses to start** if the two are configured
  to the same value, because that collapses the separation while looking like it
  works. Retirable with `backupd rotate-tw`. The wrap uses the same maintained AEAD-envelope primitive as the
  DK wraps; **no hand-rolled crypto.**
- **Envelope format is a long-term compatibility promise** — versioned from day
  one (the standalone decrypt CLI must parse it forever). The TW-wrapped
  credential blob is versioned for the same reason. The **Take-Out manifest**
  (`manifest.json`) joins the same promise: `decrypt` must keep reading every
  version of a Take-Out it has ever produced.

---

## Threat model

**Primary threat: a user's own machine gets ransomware-encrypted.** Chain:
ransomware encrypts local files → OpenCloud client syncs them up → OpenCloud holds
garbage → next scheduled run would snapshot the garbage.

Why we are still protected:

1. **The backup worker runs server-side**, holds the S3 write credentials in the
   cluster (never on the client). Client ransomware **cannot reach the backup
   store** — it has no credentials. Object Lock is not even required against this
   (the most likely) attacker.
2. **Snapshot history is the real protection.** The encrypted files become one bad
   snapshot; prior good snapshots remain. Recovery = restore yesterday.
3. **The critical property is retention depth, not WORM.** Slow-burn ransomware is
   defeated by deep, time-based retention.

**Secondary threat: server/cluster compromise** leaking the S3 target
credentials. Less likely in the family scenario, and **still not bounded by
anything in S3**: a leaked target credential can delete a repository as well as
write to it, because Garage has no grant that writes without deleting
(decision #8, measured). Tier 2 shipped, and what it changed is *which* actor
holds which key, not what a key can do — so it narrows who to suspect and what to
revoke, and it does not narrow the damage. What still holds: the credential opens
ciphertext only. What actually bounds the damage is Tier 3, the operator's own
filesystem snapshots of the storage host, which is documented in the README and
is not something this project can ship.

**The worst single secret to leak is not any of the keys.** It is
`OC_SERVICE_ACCOUNT_SECRET`: owner scope on every Space, i.e. plaintext, with no
Data Key, target or backup involved. An attacker holding it does not need to
attack this service at all — they read OpenCloud directly. It is listed here
because the key model's careful separation of SRW, TW and DK can otherwise read
as if those were the crown jewels; they unlock ciphertext, and this one unlocks
the data itself.

**Secondary-threat delta from in-app target management (decisions #12/#14):**
moving target credentials into an app-managed store widens this threat: one
compromise of the service's state could expose *all* targets' credentials instead
of custody being limited to K8s secrets. (That store is a dedicated OpenCloud
Space, not a database — decision #16.) Mitigations that keep the delta
acceptable:

- The state Space holds **only ciphertext** (TW-wrapped credential blobs). The TW
  key itself stays in the cluster secret / KMS, **not** in the state Space, so
  stolen state alone does not yield plaintext credentials.
- Credentials are **write-only** across the API and UI (decision #14): never
  returned by any read path, so an admin-session or API compromise cannot
  exfiltrate existing credentials, only overwrite them.
- Plaintext credentials exist **only in worker memory at run time** and are
  zeroized after use where Go allows; they are never logged. (Plus the
  deployment's environment, when first-start seeding is used — R5 amendment.)
- The blast radius is bounded by **Tier 3 only** — the operator's out-of-band
  filesystem snapshots. Tier 2 exists and separates the actors, but on Garage
  both credentials hold the same grants, so it bounds nothing by itself. Absent
  Tier 3, the radius is bounded only by how quickly a leak is noticed.

---

## Restore paths (contract)

- **Path A — Admin Take-Out (primary, acceptance-critical).** Must work with
  OpenCloud **fully down**: admin extracts an encrypted, self-contained blob from
  S3 (ciphertext only, no key input possible); user decrypts locally with the RK
  via the standalone `decrypt` CLI, independent of OpenCloud and the server.
- **Path B — User restore into OpenCloud.** User-only, via GUI (Backup Vault,
  Phase 8) or the same API; full restore into `Restore/<ts>/`; requires
  OpenCloud to be up.
- **A backup path is not "done" until its restore path is tested.** Path A is the
  acceptance-critical path.

---

## Success criteria (definition of done for v1)

1. Single static Go binary.
2. A scheduled run produces an encrypted, deduplicated snapshot of a Space on
   Garage — content and paths fully obfuscated; files + structure + mtime.
3. With OpenCloud down, admin Take-Out + offline `decrypt` (RK only) recovers the
   data.
4. User Path B restore lands a full snapshot in `Restore/<ts>/`.
5. Admin operates scheduling/storage/Take-Out **without ever seeing plaintext**
   and cannot restore into a user's space.
6. A shared Space is backed up exactly once.
7. UI looks natively integrated into OpenCloud.
8. Every backup path has a tested restore path.
