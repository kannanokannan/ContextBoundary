# Egress Tier Classification

Version: 0.2.0 (2026-12-02) · Pending review (G2.8 keyword pass)

ContextBoundary defines three egress tiers. The classification governs where data is permitted to flow, not merely how sensitive it is. Tier I is the most restrictive. The adopting organization MUST NOT permit Tier I data to leave the system by default; the exceptions are the crossing rules below. Tier III is the least restrictive. The adopting organization MAY permit Tier III egress via explicit per-call API escalation. All tiers are deployment-agnostic.

Specific regulations map their own categories onto these tiers through Audit Profiles.

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Examples, data profile descriptions, rationale, notes and the changelog are informative. The crossing and assignment rules are organizational obligations.

---

## The Three Tiers

### Tier I — Never Leaves the System by Default

**Egress rule.** The adopting organization MUST NOT permit Tier I data to cross out of the Customer Sovereign Zone under any default condition. The adopting organization MUST NOT let any API call, external inference endpoint, or external logging pipeline receive Tier I data in raw or identifying form.

TODO(chanakya): strength — do the absolute raw/identifying-form restrictions in the second sentence also apply under the stated in-jurisdiction and regulatory exceptions? Preserve both clauses pending clarification.

**Data profile.** Highly regulated, classified, or legally constrained data. Personally Identifiable Information (PII) covered under GDPR, DPDP, or LGPD special categories. Personal Health Information (PHI) covered under HIPAA. Classified defence data. ITAR-restricted materials. Specific categories of financial data under RBI or other sovereign banking regulators. Trade secrets and intellectual property where exposure is an existential risk. Biometric data. Identity documents.

**Target infrastructure boundary.** On-premises physical clusters, sovereign enclaves operated entirely within customer jurisdiction, or fully air-gapped deployments. No public internet path.

TODO(chanakya): strength — are the Tier I target infrastructure and connectivity profiles (including no public internet path, internal CAs and internal identity providers) and Tier II federated identity mandatory controls or illustrative target architecture — MUST or SHOULD?

**Technical connectivity.** Physical fibre connections, hardware diodes for one-way transfer, internal-only network paths. Internal Certificate Authorities. Identity providers operating entirely within the customer's network perimeter.

**Examples (illustrative, vendor-neutral).** Patient clinical notes. Identity documents and biometric records. Classified defence intelligence. Financial records subject to mandatory localisation. Privileged legal communications. Source code containing trade secrets.

**Crossing rules.** The adopting organization MUST NOT permit Tier I data to cross out of the Customer Sovereign Zone by default. The adopting organization MUST establish at least one of the following exceptions before permitting such a crossing:
- Full redaction and tokenisation rendering the payload Tier II or Tier III equivalent before crossing
- Deployment of the receiving zone entirely within the customer's jurisdictional perimeter
- Explicit regulatory permission with documented evidence and audit trail

---

### Tier II — Anonymised or Aggregated, With Consent or Contractual Basis

**Egress rule.** The adopting organization MAY permit Tier II data to cross zone boundaries only in anonymised or aggregated form with documented consent or contractual basis. The adopting organization MUST NOT allow direct personal identifiers. The adopting organization MUST NOT allow data that can be re-identified by combining fields available to the receiving zone.

**Data profile.** Internal company information, non-public business data, customer metadata without direct personal identifiers, operational logs, anonymised usage analytics, non-PHI healthcare administrative data, non-financial customer interactions. Information treated as confidential but not subject to the strictest regulatory regimes.

**Target infrastructure boundary.** Secure Virtual Private Cloud (VPC), Bring Your Own Cloud (BYOC) enclave, or dedicated tenant on a managed AI platform. Self-hosted gateways with DLP integration.

**Technical connectivity.** Site-to-site VPN, dedicated network interconnects, or managed private connectivity. Federated identity from the customer's identity provider. The adopting organization MUST NOT allow shared service accounts.

**Examples (illustrative).** Internal Standard Operating Procedures (SOPs). Customer support transcripts with PII redacted. Anonymised usage analytics. Internal financial planning documents (non-disclosed). Product roadmap documents.

**Crossing rules.** The adopting organization MAY permit Tier II data to cross to AMS, Product, Compute, and LLM Vendor zones under contractual controls (DPA, MSA, BAA where applicable). The adopting organization MUST log crossings. The adopting organization MUST redact or tokenise at crossings as defined by the applicable Audit Profile. The adopting organization MUST assess re-identification risk before any cross-zone transfer.

---

### Tier III — Explicit Per-Call API Escalation

**Egress rule.** The adopting organization MAY permit Tier III data egress to external zones only via explicit per-call escalation. The adopting organization MUST ensure each outbound request carries a declared intent, a named receiving endpoint, and a log entry. The adopting organization MUST NOT permit implicit or batch egress. The calling system carries these obligations on the organization's behalf; see `boundary-policy-spec.md` for what the reference mechanism classifies automatically, which in v0 is response payloads only.

**Data profile.** Information that is publicly available, intentionally published, or without confidentiality or regulatory constraint. Generic queries, public documentation, marketing copy, unstructured external communication, public knowledge base content. Data where the organisation has determined that external processing carries no regulatory or reputational risk.

**Target infrastructure boundary.** Public cloud SaaS endpoints. Standard managed AI APIs over the public internet.

**Technical connectivity.** Direct HTTPS connections. Managed via standard API keys and rate-limited access.

**Examples (illustrative).** A generic question about a public technology. A request to summarise a publicly available document. A marketing copy generation task with no embedded customer data. A coding query containing no proprietary code.

**Crossing rules.** The adopting organization MAY permit Tier III data to cross to any zone in the canonical diagram. The adopting organization MUST explicitly declare each crossing at call time. The adopting organization MUST NOT rely on implicit or inherited permission. The adopting organization MUST log each crossing under standard logging. The adopting organization MAY omit special redaction; the per-call declaration and log entry remain mandatory.

---

## Tier Assignment Responsibility

The adopting organization MUST assign Egress Tier classification per Context Asset through the Context Owner (in ContextOps terminology) or through the data owner or responsible business unit where ContextOps is not in use. The adopting organization MUST record the assignment in asset metadata. The adopting organization MUST review the assignment during the asset's Freshness Score refresh cycle.

The adopting organization MUST make every tier assignment defensible. The framework does not enforce a specific classification scheme — different organisations and different regulators define data categories differently. The adopting organization MUST make the assignment explicit, recorded, and traceable. The adopting organization MUST treat implicit or assumed classification as missing.

---

## Tier Inheritance

When two pieces of data are combined into a single payload, the adopting organization MUST assign the combined payload the most restrictive applicable Tier. A payload containing both a Tier III public reference and a Tier I patient identifier is a Tier I payload until the Tier I component is removed.

Inheritance is a one-way operation. The adopting organization MAY return a payload to its base Tier after removing a Tier I component only if removal is complete and irreversible. The adopting organization MUST NOT reduce the Tier after partial redaction that retains identifying patterns.

---

## What Tier Classification Does Not Replace

Egress Tier classification is a routing and architecture signal. It does not replace:

- Regulatory classification (PHI, PII, special category data, etc.)
- Data Loss Prevention (DLP) policy
- Encryption requirements
- Retention and deletion policy
- Cross-border transfer documentation

The adopting organization MUST retain these responsibilities within its existing data protection programme. Tier classification overlays them at the architecture layer. The framework's contribution is making the routing implication of each regulatory classification explicit and auditable.

---

## Failure Mode

The primary failure mode this classification prevents is silent Tier escalation — data flowing to a zone that exceeds its Tier ceiling without the organisation knowing. This typically happens when:

- A Tier I payload is bundled with Tier III traffic and routed through a shared crossing
- A Tier I asset is reclassified as Tier II after partial redaction that did not actually remove identifying patterns
- A new pipeline stage is added that processes a more restrictive Tier than its predecessors, without re-evaluating the crossing policy

The adopting organization MUST record explicit classification metadata for every Context Asset. The adopting organization MUST re-verify classification on every crossing. These controls make silent escalation detectable.

## Changelog

- 2026-12-02 — v0.2.0 pending review. G2.8 keyword pass with named organizational subjects and unchanged crossing conditions.
