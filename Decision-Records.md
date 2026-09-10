<!-- Generated from docs/adr/README.md. Edits here are overwritten. -->

# Architecture decision records

Every architecturally significant decision, numbered and dated. An ADR is a record of what was
decided and when, so it is not rewritten when the world changes: a decision is changed by writing a
new ADR that supersedes it, and a detail that turned out differently is corrected by a dated note at
the top of the affected record ([ADR-0001](ADR-0001-Record-Architecture-Decisions)).

Each carries Context, Decision, Consequences, and the alternatives that were rejected. `make docs-check` enforces that.

<!-- adr-count -->42<!-- /adr-count --> records.

| ADR                                                                             | Decision                                                                                                                  |                    | Date |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------ | --- |
| [0001](ADR-0001-Record-Architecture-Decisions)                                   | Record architecture decisions                                                                                             |                    | 2026-07-26 |
| [0002](ADR-0002-Go-as-Core-Language)                                             | Go as the core language                                                                                                   |                    | 2026-07-26 |
| [0003](ADR-0003-Hashicorp-Go-Plugin)                                             | `hashicorp/go-plugin` for the engine plugin system                                                                        | corrected          | 2026-07-26 |
| [0004](ADR-0004-Protobuf-Buf-Grpc-Gateway)                                       | Protobuf with `buf`, gRPC internally, REST via grpc-gateway                                                               |                    | 2026-07-26 |
| [0005](ADR-0005-Postgres-Metadata-Store)                                         | PostgreSQL 16 as the metadata store                                                                                       | corrected          | 2026-07-26 |
| [0006](ADR-0006-Victoriametrics-for-Metrics)                                     | VictoriaMetrics as the metrics store                                                                                      |                    | 2026-07-26 |
| [0007](ADR-0007-S3-Object-Storage-for-Artifacts)                                 | S3-compatible object storage for backup artifacts                                                                         | superseded in part | 2026-07-26 |
| [0008](ADR-0008-Oidc-Rbac-Multitenancy)                                          | OIDC authentication, scoped RBAC, and day-one multi-tenancy                                                               |                    | 2026-07-26 |
| [0009](ADR-0009-Secrets-Provider-Interface)                                      | `SecretsProvider` interface with AES-GCM at rest for MVP                                                                  |                    | 2026-07-26 |
| [0010](ADR-0010-React-Frontend-Stack)                                            | React 19 + TypeScript + Vite + Tailwind + shadcn/ui + TanStack                                                            |                    | 2026-07-26 |
| [0011](ADR-0011-Opentelemetry-and-Semconv)                                       | OpenTelemetry SDK and OTel database semantic conventions                                                                  |                    | 2026-07-26 |
| [0012](ADR-0012-Testcontainers-and-Conformance-Suite)                            | testcontainers-go integration tests and a shared plugin-conformance suite                                                 |                    | 2026-07-26 |
| [0013](ADR-0013-Internal-Scheduler-with-Leases)                                  | Internal cron scheduler with Postgres lease locking                                                                       | superseded in part | 2026-07-26 |
| [0014](ADR-0014-Slog-Structured-Logging)                                         | `log/slog` for structured logging                                                                                         |                    | 2026-07-26 |
| [0015](ADR-0015-Observed-and-Managed-Backups)                                    | Observed and managed backups                                                                                              |                    | 2026-07-27 |
| [0016](ADR-0016-Schema-Drift-Snapshots)                                          | Structural drift detection via schema snapshots                                                                           |                    | 2026-07-27 |
| [0017](ADR-0017-Access-Compliance-Read-Only)                                     | Access compliance is read-only, with generated remediation                                                                |                    | 2026-07-27 |
| [0018](ADR-0018-Query-Editor-on-the-Roadmap)                                     | The query editor moves from non-goal to final phase                                                                       |                    | 2026-07-27 |
| [0019](ADR-0019-Rest-Api-Without-a-Grpc-Listener)                                | The REST API is served by in-process grpc-gateway handlers, with no gRPC listener                                         |                    | 2026-07-28 |
| [0020](ADR-0020-Sandbox-Credentials-from-Template-Placeholders)                  | Sandbox credentials are generated by core and placed by template placeholders                                             |                    | 2026-07-30 |
| [0021](ADR-0021-Plugins-Upload-Artifacts-as-Multipart-Parts)                     | Plugins upload artifacts through presigned multipart parts                                                                |                    | 2026-08-29 |
| [0022](ADR-0022-Failed-and-Inconclusive-are-Different-Answers)                   | A verification distinguishes a bad backup from broken machinery                                                           |                    | 2026-08-31 |
| [0023](ADR-0023-Conformance-Fixtures-Seed-what-the-Contract-cannot)              | The conformance suite carries a per-engine fixture, and only a fixture                                                    |                    | 2026-08-31 |
| [0024](ADR-0024-Production-Readiness-is-a-Slice-Property)                        | Production readiness is a property of every slice, not a phase                                                            |                    | 2026-09-02 |
| [0025](ADR-0025-An-Expired-Lease-Fails-its-Job)                                  | An expired lease fails its job rather than making it claimable again                                                      |                    | 2026-09-02 |
| [0026](ADR-0026-A-Shared-Directory-Carries-a-File-Based-Artifact)                | An engine that writes its artifact to a file hands it over through a shared directory                                     |                    | 2026-09-02 |
| [0027](ADR-0027-An-Observed-Backup-is-Identified-by-what-the-Engine-Calls-it)    | An observed backup is identified by what the engine calls it                                                              |                    | 2026-09-02 |
| [0028](ADR-0028-Observation-is-a-Schedule-Kind-and-an-Expectation-is-Declared)   | Observation is a schedule kind, and an expectation is declared rather than inferred                                       |                    | 2026-09-02 |
| [0029](ADR-0029-The-Openapi-Document-is-Generated-to-Match-the-Wire)             | The OpenAPI document is generated to match the wire, and the web app's types come from it                                 |                    | 2026-09-03 |
| [0030](ADR-0030-Retention-Sweeps-the-Estate-and-Never-Deletes-a-Row)             | Retention sweeps the estate on the tick, and deletes the artifact behind a row it never removes                           |                    | 2026-09-03 |
| [0031](ADR-0031-An-Expiry-is-Stamped-When-a-Backup-is-Taken)                     | A backup's expiry is stamped when it is taken, not computed from its schedule                                             |                    | 2026-09-03 |
| [0032](ADR-0032-Retention-Never-Deletes-the-Last-Good-Backup)                    | Retention never deletes an instance's last good backup, and verification decides the floor rather than eligibility        |                    | 2026-09-03 |
| [0033](ADR-0033-The-Bootstrap-Credential-is-Configuration-and-Never-a-Row)       | A principal is an API token, a session is minted from one, and the first credential is configuration rather than a row    |                    | 2026-09-03 |
| [0034](ADR-0034-Grants-are-Additive-and-the-Highest-Rank-Wins)                   | Grants are additive and the highest rank wins, because the schema has no way to say "deny"                                |                    | 2026-09-03 |
| [0035](ADR-0035-Enforcement-is-a-Policy-Table-and-a-Decorator)                   | Enforcement is a policy table and a decorator, scope comes from the request, and a refusal that names somebody is audited |                    | 2026-09-03 |
| [0036](ADR-0036-The-Scheduler-is-an-Actor-and-not-a-User)                        | The scheduler is an actor string and not a user, and the tenant comes from the caller                                     |                    | 2026-09-03 |
| [0037](ADR-0037-The-Demo-and-the-End-to-End-Test-are-One-Program)                | The demo and the end-to-end test are one program                                                                          |                    | 2026-09-08 |
| [0038](ADR-0038-Alert-Evaluation-is-a-Pass-Over-the-Estate)                      | Alert evaluation is a pass over the estate, not a job                                                                     |                    | 2026-09-09 |
| [0039](ADR-0039-The-Alert-is-the-Record-and-the-Notification-is-Best-Effort)     | The alert row is the record, and the notification is best-effort                                                          |                    | 2026-09-09 |
| [0040](ADR-0040-An-Inconclusive-Verification-is-not-an-Alert-About-the-Artifact) | An inconclusive verification is not an alert about the artifact                                                           |                    | 2026-09-09 |
| [0041](ADR-0041-What-a-Fleetward-Metric-is-Allowed-to-Carry)                     | What a Fleetward metric is allowed to carry                                                                               |                    | 2026-09-10 |
| [0042](ADR-0042-Scraping-Metrics-is-a-Question-About-the-Whole-Estate)           | Scraping metrics is a question about the whole estate                                                                     |                    | 2026-09-10 |

## Reading the older records

**ADRs 0001–0014 were written on the same day**, from the original implementation brief, before any
code existed. They are sound, and two things about them are worth knowing:

- **They use "Stage N" for roadmap positions.** The roadmap has since been reorganised into phases
  and slices, and lives at [`../roadmap.md`](Roadmap). Where an early record says
  "Stage 3", read it as "a later slice"; the sequencing claim is usually still true and only the
  label is retired. The conformance suite's own **Stage 0** and **Stage 1** are a different and
  current concept — the two levels a plugin can pass — and are not affected.
- **A few describe intentions that implementation revised.** Those carry a dated correction note at
  the top, and are marked in the table above. The engineering
  [journal](Engineering-Journal) records when and why.

Records from 0015 onward were written alongside the work, and several name the slice that produced
them.

---

Generated from [the repository](https://github.com/danmorcov88/Fleetward/). **Edits made here are overwritten on the next merge to `main`** — change the source file and open a pull request instead.
