# Releases

A ContextBoundary release pins every normative document by version, the conformance corpus, and the reference implementation that demonstrates it. A claim under `CONFORMANCE.md` names a release. Each release is identified by the git tag `vX.Y.Z` on this repository. This file records what each tag contains. Entries are added, never edited.

## 1.1.0 — 2026-12-05

A corpus release. **No normative requirement changed.** `boundary-conformance-scenarios.md` is at 1.1.0; every other normative document stays at 1.0.0, as listed under 1.0.0 below.

**What changed.** Five mediation scenarios, ☆S-MED-01 to ☆S-MED-05, exercise the existing closed-by-default requirement (policy spec §1) at the router: batches, ungoverned methods, header and body disagreement, duplicate keys, and non-POST requests with a body. Each oracle observes what reaches the upstream, so an implementation may either refuse or govern.

**Conformance corpus.** `contextboundary-gw` tag `v2.1.1`:

- `test/conformance/scenarios.json`: SHA-256 of the CR-stripped file `66537c3e20caff2161f0ec2f5de7a7af4c833ec2224feed6a1cd2adeef279a00`
- fixture policy `policy/boundary-policy.yaml`: `19d1942fe5e7f7b396e2d6476b7ec6a15f0aababd5d9e792c8fdb00d04ca60fc` (unchanged)
- compiled policy artifact hash: `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7` (unchanged)

**Known results.** Gateway v2.0.0 fails S-MED-01 to S-MED-05 and passes the other 60; it did not meet closed by default, and the 1.0.0 corpus did not test it (error ledger #43). Gateway v2.1.0 and v2.1.1 pass all 65. A claim against corpus 1.0.0 stays a claim against 1.0.0 (`CONFORMANCE.md` §4).

**What 1.1 promises.** The same as 1.0: within 1.x, nothing that conformed stops conforming. These scenarios do not break that promise, because an implementation that failed them already failed a 1.0.0 MUST.

## 1.0.0 — 2026-12-03

**Normative documents**

| Document | Version |
|---|---|
| `boundary-policy-spec.md` | 1.0.0 |
| `boundary-audit-spec.md` | 1.0.0 |
| `boundary-conformance-scenarios.md` | 1.0.0 |
| `CONFORMANCE.md` | 1.0.0 |
| `CONFORMANCE-CHECKLIST.md` | 1.0.0 |
| `agent-authority-enforcement.md` | 1.0.0 |
| `vendor-continuity.md` | 1.0.0 |
| `tier-classification.md` | 1.0.0 (organizational) |
| `FRAMEWORK.md` | 1.0.0 (organizational) |

**Conformance corpus.** `contextboundary-gw` tag `v2.0.0`:

- `test/conformance/scenarios.json`: SHA-256 of the CR-stripped file `2c4e25accf7070c261b39ab563547683435cf65a0cb76716ecf4e2cf98bb72ad`
- fixture policy `policy/boundary-policy.yaml`: `19d1942fe5e7f7b396e2d6476b7ec6a15f0aababd5d9e792c8fdb00d04ca60fc`
- compiled policy artifact hash: `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7`

The scenario count and verdict are in that tag's generated `test/conformance/CONFORMANCE.md`.

**Reference implementation.** `contextboundary-gw` v2.0.0 passes the corpus. That is a demonstration that the corpus is satisfiable, not a certification of the gateway.

**What 1.0 promises** (`context-stack/VERSIONING.md` §2 and §5): within 1.x, nothing that conformed stops conforming. A breaking change is a 2.0.

**Not in this release:**

- *Informative material*, not pinned: the boundary diagram, vendor tier matrix, Endpoint Atlas (`vendors.md`), Audit Profiles (`gdpr.md`), `contextops-mapping.md`, `maturity-ladder.md`, `patterns/`, `consulting/`, `examples/`, the AARM gap analysis, `RATIONALE.md` and `ARCHITECTURE.md`.
- *The intent-envelope subsystem* (`README.md`, "Normative status of each document").
- *Core 1.0.* ContextOps is still 0.x. Core 1.0 (`context-stack/VERSIONING.md` §3) is cut when ContextOps has its own normative pass.
- *An AARM conformance claim.* The claim ceiling is unchanged.
