# Conformance

Version: 1.0.0-draft (2026-12-02). Becomes 1.0.0 with the Core 1.0 manifest.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY in this document are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all capitals.

---

## 1. What this document defines

What a software implementation must do to conform to ContextBoundary, and exactly what it may then claim. It answers the Core 1.0 bar: a third party can test whether an implementation conforms without asking the author what was meant.

It does not define conformance to AARM (§6), and it does not cover obligations on the adopting organization (§7).

## 2. Conformance classes

| Class | Who | Bound by |
|---|---|---|
| **Implementation** | Software that evaluates actions against a compiled boundary policy, returns R1–R5 decisions and emits the audit chain | `boundary-policy-spec.md`, `boundary-audit-spec.md`, the software controls in `agent-authority-enforcement.md` and `vendor-continuity.md` |
| **Verifier** | Software that checks a sealed audit chain and its receipts | `boundary-audit-spec.md` §4 (verification) and §8 |

A product MAY claim one class or both. Each claim stands alone.

## 3. What conformance requires

A claimant conforms to ContextBoundary *version V* in class *K* when all four hold:

1. **Must-pass corpus.** It passes every must-pass scenario for class *K* in the corpus pinned by the Core *V* manifest (`context-stack/VERSIONING.md` §3), run against the corpus fixture policy, with the fixture files unmodified. A must-pass scenario that is red, or marked expected-failure, is a failure.
2. **Conditional capabilities.** `modify` (policy `transforms`) and `defer` (policy `defer_rules`) are optional. A claimant that declares a capability MUST pass every scenario conditional on it. A claimant that does not declare it MUST NOT be tested on those scenarios. A claimant that does not declare a capability MUST refuse to load a policy that uses it, rather than ignore those entries.
3. **Generated report.** It publishes the report the harness generates, unedited. The report MUST state the corpus version, the policy artifact hash, the claimant's name and version, the declared capabilities, the run date, and the counts by status.
4. **Declaration.** It publishes a declaration against the checklist for Core *V* (§5), marking every item. Every item marked *not applicable* MUST carry a one-line reason.

A declaration is a statement by the claimant. **It is not verified by this document, the corpus or its maintainer**, and §4 keeps the two apart.

## 4. The claim

A conforming claimant states its claim in this form, and in no shorter form:

> Conforms to ContextBoundary *V* (*class*): corpus *V* *p*/*p* must-pass[, capabilities: *transforms*, *defer_rules*]; declared *V* checklist: *n* implemented, *m* not implemented, *a* not applicable.

- The corpus part and the declared part MUST appear together.
- The claim MUST link the generated report and the declaration.
- A claim MUST NOT use "certified", "compliant", "validated" or "approved". No body certifies ContextBoundary conformance.
- A claim MUST NOT present declared items as tested.
- A claim against corpus *V* stays true for *V* after a later corpus is published. It MUST NOT be restated against the later version without a new run.

## 5. The declaration checklist

The checklist for Core *V* lists every requirement classed `1.x` or `declare-only` in the gap triage for *V* (A-04 for 1.0). For 1.0 it is `CONFORMANCE-CHECKLIST.md`. Each item cites the document, section and requirement. A declaration is YAML:

```yaml
contextboundary_declaration: "1.0.0"
claimant: { name: "<product>", version: "<x.y.z>", class: implementation }
corpus_report: "<URL of the generated report>"
capabilities: [transforms]            # or []
items:
  - id: D-001
    status: implemented               # implemented | not_implemented | not_applicable
  - id: D-014
    status: not_applicable
    reason: "No defer support declared."
```

An item moves from the checklist into the corpus when a scenario for it is added. It is then tested, not declared.

## 6. Relationship to AARM

ContextBoundary conformance and an AARM claim are separate claims, against separate specifications, assessed separately.

- Passing this corpus is **not** AARM conformance, and this document does not raise the reference gateway's AARM claim ceiling: *AARM-aligned strict-determinism profile — all Core requirements (R1–R6) implemented and CI-verified; independent conformance review not yet undertaken.*
- A claimant MUST NOT state a ContextBoundary claim next to an AARM claim as though one implied the other.

## 7. Outside software conformance

- **Organizational obligations** (the crossing rules in `tier-classification.md`, the legal-instrument requirements in `FRAMEWORK.md`, and requirements whose subject is the adopting organization, operator or policy author) bind the adopting organization. No software report evidences them, and an adopting organization MUST NOT cite a software claim as evidence that it meets them.
- **Descriptive material** (Boundary Zones, Audit Profiles, Endpoint Atlas) carries no conformance requirement.
- **The intent-envelope subsystem** is out of scope for 1.0, as stated in `README.md`.

## 8. Changes to this document

The corpus, the checklist and this document are versioned under `context-stack/VERSIONING.md`. Moving an item from the checklist into the corpus is a minor change to the corpus. Removing a must-pass scenario, or tightening what a passing claim must state, is a major change.
