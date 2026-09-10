<!-- Generated from docs/dev/journal/README.md. Edits here are overwritten. -->

# Engineering journal

One entry per delivered slice: what shipped, what was verified and how, the decisions worth
carrying forward, and what was deliberately left unbuilt.

These entries are **append-only**. An entry records what was true and why it was decided at the time
it was written, and is never edited afterwards — a decision that is later reversed is recorded as a
reversal in the newer entry, not by quietly rewriting the older one. That is what makes the journal
evidence rather than a summary.

One consequence: the Phase A entries refer to "Phase C", "Phase E", and "Phase F", the roadmap
vocabulary in use when they were written. [`../../roadmap.md`](Roadmap) is the current plan,
and Phase F no longer exists at all
([ADR-0024](ADR-0024-Production-Readiness-is-a-Slice-Property)). Read those references as
"a later slice".

The journal exists because this content used to live in `STATUS.md`, which grew to 586 lines mixing
three documents with three different lifetimes: current status (rewritten every slice), historical
rationale (never rewritten), and the roadmap (duplicated from three other files). Splitting them by
lifetime is what keeps each one trustworthy. Status now answers *where are we*; the journal answers
*why is it like this*; [`../../roadmap.md`](Roadmap) answers *where are we going*.

The reader in a hurry should start with [`../design-notes.md`](Design-Notes), which selects
the decisions with the longest reach and links back to the entries they came from.

| Entry | Delivered | Slice brief |
|---|---|---|
| [Foundation](Journal-00-Foundation) — contract, control plane, dev stack | 2026-07-27 | — |
| [A1](Journal-A1-Health-and-Discover) — PostgreSQL health checks and discovery | 2026-07-27 | — |
| [A2](Journal-A2-Inventory-and-Cli) — inventory, credential storage, instance CLI | 2026-07-30 | [brief](Slice-A2-Inventory-and-Cli) |
| [A3](Journal-A3-Sandbox-Provider) — Docker sandbox provider, teardown guaranteed | 2026-08-29 | [brief](Slice-A3-Sandbox-Provider) |
| [A4](Journal-A4-Backup-and-Manifest) — backups with a source manifest | 2026-08-29 | [brief](Slice-A4-Backup-and-Manifest) |
| [A5](Journal-A5-Restore-and-Verify) — restore into a sandbox, and prove it | 2026-08-31 | [brief](Slice-A5-Restore-and-Verify) |
| [A6](Journal-A6-Verification-Fails-Loudly) — verification fails loudly | 2026-08-31 | [brief](Slice-A6-Verification-Fails-Loudly) |
| [B1](Journal-B1-Scheduler-and-Leases) — the scheduler and the job lease | 2026-09-02 | [brief](Slice-B1-Scheduler-and-Leases) |
| [B2](Journal-B2-Sqlserver-Plugin) — SQL Server, and the claim it was written to test | 2026-09-02 | [brief](Slice-B2-Sqlserver-Plugin) |
| [B3](Journal-B3-Observed-Backups) — reporting on backups Fleetward did not take | 2026-09-02 | [brief](Slice-B3-Observed-Backups) |
| [B4](Journal-B4-Estate-Overview) — fifty servers at a glance, and a contract the client can trust | 2026-09-03 | [brief](Slice-B4-Estate-Overview) |
| [B5](Journal-B5-Retention-and-Expiry) — the first slice that can destroy data | 2026-09-03 | [brief](Slice-B5-Retention-and-Expiry) |
| [B6](Journal-B6-Authorization-Spine) — the slice where a stranger could | 2026-09-03 | [brief](Slice-B6-Authorization-Spine) |
| [D1](Journal-D1-the-Demo) — the demo, which is also the end-to-end test | 2026-09-08 | [brief](Slice-D1-the-Demo) |
| [B7](Journal-B7-Alerts-and-Delivery) — the slice that makes it monitoring | 2026-09-09 | [brief](Slice-B7-Alerts-and-Delivery) |
| [B8](Journal-B8-Self-Observability) — the slice that made the wiring run | 2026-09-10 | [brief](Slice-B8-Self-Observability) |

## Writing an entry

Closing a slice means adding one file here, named `<slice>-<short-slug>.md`, and rewriting
[`../STATUS.md`](Project-Status) to point at the next slice. The shape that the Phase A entries
settled into, and that later ones should keep:

1. **What shipped** — a paragraph naming the packages, not a changelog.
2. **How it was verified** — the actual command, the actual numbers, the platform, the date. *"A
   backup of the stack's own PostgreSQL 16 produced a 66.9 KiB artifact"* is evidence; *"backups
   work"* is not.
3. **Decisions worth carrying forward** — the reasoning, especially where the obvious choice was
   rejected. This is the part that is worth writing.
4. **Not built, deliberately** — and which slice owns it. A gap that is named is a scope fence; a
   gap that is silent is a bug waiting to be rediscovered.
5. **Still open** — anything known-broken, so `STATUS.md` can list it without re-deriving it.

---

Generated from [the repository](https://github.com/danmorcov88/Fleetward/). **Edits made here are overwritten on the next merge to `main`** — change the source file and open a pull request instead.
