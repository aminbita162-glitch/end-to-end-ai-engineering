# Marketplace — Publications and Agent Skills

![Marketplace — Publications and Agent Skills](./assets/marketplace.svg)

**Last verified:** 2026-12-18  
**Method:** Every public listing page on each platform was opened and read on 2026-12-18 (106 Alinme listings, 13 Agensi listings, 6 Gumroad listings). No product files are stored, copied or reproduced in this repository.  
**Authorship:** All publications and skills below are authored by Amin Azimi, Azimi Innovation Lab. They are professional engineering materials, not independent certifications, audits or endorsements.

This catalog introduces the publications and agent skills produced alongside the portfolio: what each one is, what it is not, who it is for, and where it is listed. It is an index of public listings. The listing pages on each platform remain the authoritative source for availability and terms.

---

## At a Glance

| Library | Items | Access |
|---------|-------|--------|
| [Library: Alinme](#library-alinme) | 114 | 97 Paid · 15 Free · 2 Not linked |
| [Library: Gumroad](#library-gumroad) | 6 | Paid |
| [Library: Agensi](#library-agensi) | 17 | Paid |

**Platforms:** [Gumroad — Amin Azimi](https://azimilab.gumroad.com/) · [Alinme — Amin Azimi](https://www.alinme.com/amin-azimi) · Agensi (skill listings are linked per entry)

---

### How to read this catalog

- **Listed as.** Every title is written exactly as the platform shows it. The same product can carry a slightly different title on another platform; both are given, never merged.
- **Is / Is not.** Each entry states its scope and its limits in the same place. Limits are taken from the listing text or from the product's own stated boundaries.
- **Links.** A link is shown only where a listing URL exists. An entry without a link is described in full and carries no URL.
- **Descriptions.** Under every public link sits a 150–200 word professional description written from the live listing page: what the material is, who it is for, what problem it solves, what it is not, and where and how it is used.
- **No price information** is published here. Prices and terms are set and shown on the platforms.

---

## Library: Alinme

The Alinme library indexes every public Alinme listing authored here: 106 listing pages were opened and read on 2026-12-18, and each card below carries a description written from the live page content, including its explicit boundaries. Entries are numbered 2.1–2.106 in catalog order, followed by two companion skills that have no public listing and by the portfolio's free listings. Skills are packaged instructions that give an AI assistant a defined, repeatable review, audit, or design procedure; the skill sources are not published in this repository.

**Review-skill output contract (2.100, 2.101, 2.105):** findings ranked Critical, High, Medium or Low, each with evidence, impact and a required fix, closing with a PASS, CONDITIONAL or FAIL verdict.
### 2.1 Observability Chaos Recovery Pack

| | |
|---|---|
| **Listed as** | Alinme: *Observability Chaos Recovery Pack* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/observability-chaos-recovery-pack) |

**Description:** Observability Chaos Recovery Pack is an offline engineering reference for capturing recovery evidence and performing deterministic JSON state comparison during isolated recovery drills. It is written for senior and principal engineers, site-reliability leads, AI architects, backend engineers, and assurance reviewers who must show whether a restored state matches a previously captured baseline. The pack addresses the problem that a successful local check is routinely mistaken for proof of production recoverability: it implements a fail-closed evidence boundary in which the host defines recovery scope, recovery-time and recovery-point objectives, normalizes non-deterministic fields, then calls start_drill on a known-good state and check_recovery on the restored state. A true result only certifies that the digest matches and the local evidence chain is intact at that moment. The pack never executes faults, restores databases, contacts networks, or certifies production recoverability; it is not a restore tool, chaos platform, or certification, and promises no quantified improvement in recovery time or data loss. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest, usable in architecture reviews, recovery planning, and drill-definition discussions.

### 2.2 Independent Risk Safety Core Pack

| | |
|---|---|
| **Listed as** | Alinme: *Independent Risk Safety Core Pack* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/independent-risk-safety-core-pack) |

**Description:** Independent Risk Safety Core Pack is an offline engineering reference that integrates three components into one local synthetic simulation boundary: a deterministic risk kernel, a short-lived exact-order capability issuer, and an authenticated emergency-stop mechanism. It targets senior and principal engineers, AI architects, risk officers, and platform leads who need every exposure-increasing proposal evaluated against a trusted snapshot, bound to a single-use capability, reserved against an aggregate budget, and subject to an authenticated halt. The pack solves the problem of combining independent risk controls without granting execution authority: the trusted host commissions a private instance with high-entropy keys; each evaluation presents a structured order with a previously issued capability; the core verifies it, evaluates the proposal, reserves synthetic exposure, and rechecks the stop state. Only when all controls pass does it report SIMULATION_ELIGIBLE, with execution authority always false; an accepted stop blocks admissions for the instance's life. It never places or transmits real orders, connects to an exchange, or substitutes for a production risk engine or emergency-stop system, and promises no quantified safety improvement. Purchasers receive a self-contained archive with the integrated core, component archives, unit and qualification tests, documentation, history tree, and SHA-256 manifest for architecture reviews and control-design sessions.

### 2.3 Identity Isolation Defense Pack

| | |
|---|---|
| **Listed as** | Alinme: *Identity Isolation Defense Pack* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/identity-isolation-defense-pack) |

**Description:** Identity Isolation Defense Pack is an offline engineering reference for evaluating tenant-bound, single-use artifact admission under explicit isolation and adversarial controls. It is designed for senior and principal engineers, AI architects, security leads, platform architects, and threat-model reviewers who must ensure an artifact advances only when a tenant-scoped session is active, an independently issued HMAC approval is presented exactly once, and no replay or cross-tenant leakage is possible. The pack implements a fail-closed admission boundary: a tenant is bound to a short-lived session; an approval binds the session, tenant, exact SHA-256 digest of the artifact bytes, a random nonce, and an expiry, signed with HMAC-SHA256; admission verifies signature, tenant binding, session validity, digest, and single-use nonce, then consumes the approval, rejecting any second presentation. It removes reliance on informal process for promotion between stages. The pack never executes artifacts, scans for malware, or replaces host-side authentication or key custody; it performs no network calls and is not an authentication service, sandbox, or certification, and promises no quantified security improvement. Purchasers receive a self-contained archive with the implementation, adversarial regression tests, threat model, history tree, and SHA-256 integrity manifest for threat-modeling and architecture reviews.

### 2.4 Four-Agent Intelligence Orchestration Pack

| | |
|---|---|
| **Listed as** | Alinme: *Four-Agent Intelligence Orchestration Pack* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/four-agent-intelligence-orchestration-pack) |

**Description:** Four-Agent Intelligence Orchestration Pack is an offline engineering reference for maintaining a local, deterministic, authenticated message journal among four cooperating advisory roles: Market, Strategy, Execution, and Mining. It is written for senior and principal engineers, AI architects, platform leads, and system designers who must ensure messages among roles are validated against explicit role and topic contracts, carry causal links, and stay within simulation boundaries. The pack solves the problem of unstructured multi-role exchange: before a message is recorded, the host supplies role, topic, payload, and causal references; the journal verifies the role may publish the topic, the payload satisfies the closed topic contract, and causal links point to previously accepted messages; only passing messages are appended to the authenticated SQLite ledger. An accepted message is a recorded advisory event, never permission to execute a trade, start mining, or invoke an external system. The pack contains no autonomous AI models, trading algorithms, exchange client, mining controller, or distributed broker, performs no network calls, and is not a production multi-agent framework or certification, promising no quantified improvement. Purchasers receive a self-contained archive with the journal, unit tests, documentation, history tree, and SHA-256 manifest for architecture and control-design reviews.

### 2.5 Financial Ledger Policy

| | |
|---|---|
| **Listed as** | Alinme: *Financial Ledger Policy* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/financial-ledger-policy-wijn) |

**Description:** Financial Ledger Policy is an offline engineering reference for maintaining an append-only financial ledger in which every profit entry is evaluated against an immutable maximum-profit-ratio policy before acceptance. It is designed for senior and principal engineers, risk officers, platform architects, compliance leads, and audit reviewers who must ensure recorded profit never exceeds an agreed policy boundary and that historical entries cannot be altered after being written. The pack implements a fail-closed ledger: the ledger is instantiated with a policy ratio agreed by risk and compliance; before profit is recorded, record_profit is called; a violating entry returns False and is rejected, and rejected entries are still appended so attempts remain visible for forensic review. Once constructed, the maximum ratio cannot be modified by any agent or calling system; entries are append-only with no update or delete path, and the total method sums only accepted amounts. It prevents silent policy drift in agent-driven financial recording. The pack is not a production accounting system, general ledger, multi-currency engine, or regulatory reporting tool; it does not handle fees, taxes, partial fills, or time-weighted returns, performs no network calls. Purchasers receive a self-contained archive with implementation, unit tests, documentation, history tree, and SHA-256 manifest.

### 2.6 Financial & Mining Boundary Reference

| | |
|---|---|
| **Listed as** | Alinme: *Financial & Mining Boundary Reference* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/financial-mining-boundary-reference) |

**Description:** Financial & Mining Boundary Reference is an offline engineering reference combining two independent fail-closed boundaries: a synthetic financial ledger and a mining-economics scenario model. It is written for senior and principal engineers, AI architects, research leads, instructors, and platform architects who need a small, inspectable implementation showing how a bounded financial policy and mining economics stay strictly separate from operational authority. On the financial side, an in-memory ledger starts at a fixed credit and evaluates every proposed credit against a maximum-ratio policy using exact integer arithmetic, recording rejections and appending accepted credits exactly once. On the mining side, fixed inputs — hash rate, revenue per unit, daily cost, currency — produce an estimated net contribution with all assumptions, formula version, and a synthetic scenario identifier; the mining result never modifies the ledger. Both outputs carry explicit synthetic labels and may not enter execution, payment, withdrawal, or hardware-control paths. The reference never connects to financial services or mining hardware and never issues operational authorization; it is not a production accounting system, mining-control platform, or investment tool, and promises no quantified improvement. Purchasers receive a self-contained archive with implementation, self-check tests, documentation, history tree, and SHA-256 manifest for training and control-design sessions.

### 2.7 Decision Integrity & Replay Pack

| | |
|---|---|
| **Listed as** | Alinme: *Decision Integrity & Replay Pack* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/decision-integrity-replay-pack) |

**Description:** Decision Integrity & Replay Pack is an offline engineering reference for validating scoped decision requests, recording authenticated evidence, and replaying trusted deterministic decision logic to confirm the original outcome has not diverged. It is designed for senior and principal engineers, AI architects, reliability leads, platform architects, and audit reviewers who need an inspectable chain from an authenticated request through a pure decision callback to a durable, verifiable record. The pack implements a fail-closed integrity boundary: a tenant-bound input contract feeds a trusted pure callback; the result is checked against its output contract, bound to input, context, evidence, and version labels, and stored with the request in one authenticated SQLite transaction. Later audits verify history against an externally trusted checkpoint, re-validate records, and recompute decisions; divergence, invalid state, or uncertain commit is treated as rejection. It supports decision.request v1 and order.proposed v2 contracts, and every audit result sets execution_authority to false. The pack never executes trades, connects to external models, or authorizes actions; it is not a production decision engine, trading system, or model-serving platform, and promises no quantified audit improvement. Purchasers receive an archive with the integrated pack, component lineages, tests, documentation, and SHA-256 manifest for change-control and architecture reviews.

### 2.8 Agent Authorization & Budget Control Pack

| | |
|---|---|
| **Listed as** | Alinme: *Agent Authorization & Budget Control Pack* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-authorization-budget-control-pack) |

**Description:** Agent Authorization & Budget Control Pack is an offline engineering reference for enforcing conjunctive agent admission: an action proceeds only when authenticated compliance evidence, explicit authenticated human approval, and a bounded token allocation all pass, committed in a single atomic SQLite transaction with no partial success. It is written for senior and principal engineers, AI architects, platform leads, risk officers, and compliance leads who must prevent agent actions advancing on informal or partial authorization. The trusted host commissions a private instance with a fixed token ceiling, a policy digest, and three high-entropy keys for the human issuer, the compliance issuer, and storage. Each admission supplies exact immutable action bytes, a trusted identity context, signed compliance evidence, a signed human approval, and an external checkpoint; if any condition fails or the commit is ambiguous, the operation stops, with no retry of uncertain admissions. Allocated tokens are charged conservatively and never refunded. The pack never invokes a provider, connects to an exchange, executes the action, or serves as a per-user quota, billing system, or production authorization service, and promises no quantified safety improvement. Purchasers receive a self-contained archive with the integrated pack, component modules, qualification tests, documentation, history tree, and SHA-256 manifest.

### 2.9 Token Budget Governor

| | |
|---|---|
| **Listed as** | Alinme: *Token Budget Governor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/token-budget-governor) |

**Description:** Token Budget Governor is an offline engineering reference for limiting token-consuming agent operations through a local, deterministic accounting ledger. It is designed for senior and principal engineers, AI architects, platform leads, and cost-control officers who must bound every token-consuming operation by a fixed budget before dispatch, without relying on informal tracking. The governor works fail-closed: before dispatch the host calls reserve with a conservative upper bound, which is charged against the remaining budget; after completion the host calls reconcile with the actual usage; unfinished reservations stay charged across restarts so budget is never silently restored, and a reservation exceeding the remaining budget returns False, blocking dispatch. It solves silent cost overrun in token-consuming agent systems. The implementation never calls an AI provider, tokenizes prompts, or authorizes trading or payment actions; it performs no network calls, stores no secrets, and is not a production billing system, provider quota service, or cost-management platform, and it promises no quantified improvement in cost control or compliance. Actual usage measurement, durable persistence, and enforcement remain the host's responsibility. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for architecture reviews and budget-control design.

### 2.10 Signed Risk Token Issuer & Verifier

| | |
|---|---|
| **Listed as** | Alinme: *Signed Risk Token Issuer & Verifier* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/signed-risk-token-issuer-verifier) |

**Description:** Signed Risk Token Issuer & Verifier is an offline engineering reference for issuing and consuming short-lived HMAC-SHA256 risk capabilities bound to an exact order digest, tenant, authorization identifier, policy identifier and version, and execution audience. It is written for senior and principal engineers, AI architects, risk officers, and platform leads who need risk capabilities that are single-use, time-bounded, and cryptographically bound to a specific order context, replacing informal token handling. The fail-closed issuer and verifier work as follows: a trusted issuer constructs a token embedding the order digest and required context fields, signs it with a high-entropy secret, and sets a short expiry; the consuming side authenticates the token, verifies the binding, and consumes it exactly once, rejecting any second presentation. It solves capability leakage where an approval for one order is reused for another. The implementation never executes orders, evaluates risk, or authorizes trades; it performs no network calls and is a local simulation reference only — not a production token service, risk engine, or identity provider, and it promises no quantified safety or compliance improvement. Purchasers receive a self-contained archive with the implementation, unit tests, documentation, history tree, and SHA-256 integrity manifest for capability-control design reviews.

### 2.11 Schema-First Event Bus Contract

| | |
|---|---|
| **Listed as** | Alinme: *Schema-First Event Bus Contract* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/schema-first-event-bus-contract) |

**Description:** Schema-First Event Bus Contract is an offline engineering reference for enforcing closed, versioned contracts on untrusted JSON events before a trusted host admits them to any message transport. It is designed for senior and principal engineers, AI architects, platform leads, and integration engineers who must ensure only events satisfying an explicit schema and version proceed, without relying on informal validation. The skill implements a fail-closed admission gate: an engineer supplies untrusted JSON bytes claiming to represent an order proposal or a risk decision; the gate validates them against the corresponding versioned schema and returns canonical bytes only on an exact match, while malformed structure, missing fields, unexpected versions, or extra content produce a structured rejection. It solves the problem of underspecified event payloads silently entering transport and downstream consumers. The gate never executes orders, makes risk decisions, or authorizes actions, and the host remains responsible for transporting only accepted bytes. The implementation performs no network calls and is not a production message broker, schema registry, order-execution engine, or certification product. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for schema-first event-control design.

### 2.12 Payment Tier Guard

| | |
|---|---|
| **Listed as** | Alinme: *Payment Tier Guard* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/payment-tier-guard) |

**Description:** Payment Tier Guard is an offline engineering reference for enforcing explicit paid-tier limits immediately before any capability is granted. It is designed for senior and principal engineers, AI architects, product leads, and platform architects who must ensure a requested capability is available only when the user's current paid tier meets or exceeds the required minimum. The skill implements a fail-closed guard: the host resolves the user's current paid tier from a trusted billing source and supplies it with the requested capability name; the guard evaluates whether the tier satisfies the capability's minimum, returning False and forcing denial when it does not, with the denial recorded so the decision remains auditable. The agent is never permitted to supply or override the user-tier value; the host remains responsible for a current, trusted view of tier state. It addresses silent capability leakage in commercial gating. The implementation performs no network calls and does not substitute for an external billing platform, subscription service, payment processor, or cost-management system, and it is not a certification product. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for commercial capability-control reviews.

### 2.13 Multi-Tenant Identity Isolation

| | |
|---|---|
| **Listed as** | Alinme: *Multi-Tenant Identity Isolation* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/multi-tenant-identity-isolation) |

**Description:** Multi-Tenant Identity Isolation is an offline engineering reference for establishing a local deterministic session boundary that binds a random bearer token to a specific tenant, authenticated subject, upstream login, verified device, and host-maintained membership revision. It is designed for senior and principal engineers, AI architects, platform leads, and security officers who must ensure every session use resolves the current context and refuses cross-tenant resource ownership. The skill implements a fail-closed guard: the host obtains the current tenant, subject, login, device, membership, and membership revision from trusted sources; on every use the guard resolves the current context; the local token expires no later than its original upstream expiry and is never extended by rotation; and the guard refuses cross-tenant ownership, expired or inactive contexts, binding mismatches, revoked tokens, invalid clocks, and unexpected database schemas, treating any false result or exception as denial. The agent may never supply tenant headers or identity JSON as authority. The implementation performs no authentication, proof-of-possession, multi-factor, or role-based access control and is not an identity provider, distributed session authority, or substitute for row-level security. Purchasers receive a self-contained archive with implementation, unit and qualification tests, documentation, history tree, and SHA-256 manifest for multi-tenant session-control design.

### 2.14 Mode Boundary Guard

| | |
|---|---|
| **Listed as** | Alinme: *Mode Boundary Guard* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/mode-boundary-guard) |

**Description:** Mode Boundary Guard is an offline engineering reference for validating explicit operating-mode transitions and instance-bound route checks across simulation, paper, and live-intent workflows. It is designed for senior and principal engineers, AI architects, platform leads, and safety officers who must ensure any change of operating mode is authorized, instance-specific, and free of unintended elevation, without relying on informal process. The skill implements a fail-closed guard: an engineer supplies the current mode, the proposed target mode, and the instance identity; the guard evaluates whether the transition is permitted under explicit rules and whether the route is bound to the correct instance; any unauthorized transition, mismatched instance, or malformed request produces immediate rejection. It solves silent elevation between simulation, paper, and live-intent operation. The implementation never executes orders, never connects to external systems, and never substitutes for human authorization of a live-intent change; it performs no network calls and is not a production mode-management system, trading control, order-execution platform, or certification product. Historical code is preserved for lineage only, not as an executable entry point. Purchasers receive a self-contained archive with the implementation, unit and qualification tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for mode-transition control design.

### 2.15 Mining Profitability Boundary

| | |
|---|---|
| **Listed as** | Alinme: *Mining Profitability Boundary* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/mining-profitability-boundary) |

**Description:** Mining Profitability Boundary is an offline engineering reference for enforcing a hard separation between mining-profitability simulation outputs and any operational action. It is designed for senior and principal engineers, AI architects, research leads, and platform architects who must ensure a simulation result can never be interpreted as permission to start, continue, or modify real mining activity. The skill implements a fail-closed boundary: every evaluation result carries an explicit simulation-only label and the operational-authority field is always false; before any result is displayed, logged, or passed onward, the consuming system must confirm the simulation-only flag is true and operational authority remains false; the result object is never permitted to enter an execution or hardware-control path, and inputs with the full result are retained for auditability. It addresses the problem of research outputs leaking into operational decisions. The implementation performs no network calls, stores no secrets, and does not substitute for an external mining-control system, profitability engine, or operational authorization service; it is not a production calculator, hardware orchestrator, or certification product, and promises no quantified improvement. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for simulation-boundary design reviews.

### 2.16 Market Data Quarantine

| | |
|---|---|
| **Listed as** | Alinme: *Market Data Quarantine* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/market-data-quarantine) |

**Description:** Market Data Quarantine is an offline engineering reference for screening individual market events before any downstream feature computation. It is designed for senior and principal engineers, AI architects, data leads, and platform architects who must ensure only events satisfying strict structural, temporal, and sequencing rules proceed, without informal filtering. The skill implements a fail-closed qualification gate: the host supplies a policy defining allowed source and symbol pairs; the gate accepts only events with exactly seven fields — source, symbol, event identifier, millisecond timestamp, sequence number, price, and volume — as bounded-precision decimal strings; it rejects malformed inputs, unauthorized sources, stale or future timestamps, duplicate identifiers, out-of-order sequences, gaps, and abrupt price jumps. Only a committed result whose accepted field is True is forwarded as an immutable field tuple; original unqualified bytes are never forwarded, and a denial blocks all feature, signal, and decision consumers. The implementation never connects to exchanges, places trades, or performs imputation or repair; it is not a production market-data feed, exchange connector, feature store, or certification product. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for data-qualification control reviews.

### 2.17 Kill Plane Emergency Stop

| | |
|---|---|
| **Listed as** | Alinme: *Kill Plane Emergency Stop* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/kill-plane-emergency-stop) |

**Description:** Kill Plane Emergency Stop is an offline engineering reference for establishing an immediate, session-scoped halt of all exposure-increasing activity. It is designed for senior and principal engineers, AI architects, risk officers, and platform leads who must ensure a single authorized signal can block every path that would increase exposure, without relying on informal process or delayed reaction. The skill implements a fail-closed mechanism: once the kill plane is activated, the activation is immediate and irreversible within the same session; after activation no order that would increase exposure is accepted; the kill-plane status is always observable and the activation itself is recorded so the event remains auditable. It stops agents from continuing risk-increasing actions once an operator decides to halt. The host remains responsible for ensuring the signal originates from an authorized source and that the mechanism is invoked before further exposure-increasing action is considered. The implementation performs no network calls, stores no secrets, and does not substitute for an external emergency-stop system, exchange kill switch, or production trading control, and it is not a certification product. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for emergency-stop control design.

### 2.18 Independent Risk Safety Kernel

| | |
|---|---|
| **Listed as** | Alinme: *Independent Risk Safety Kernel* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/independent-risk-safety-kernel) |

**Description:** Independent Risk Safety Kernel is an offline engineering reference for establishing a deterministic safety boundary between an agent's exposure-increasing order proposal and a simulation host. It is designed for engineers, AI architects, risk officers, and platform leads evaluating proposals against a trusted policy and account snapshot. The skill implements a fail-closed kernel: the host supplies a strictly structured order with a trusted policy and account snapshot; the kernel evaluates the proposal against explicit limits, freshness constraints, and authorization conditions, with immediate deterministic rejection on malformed input, over-limit exposure, stale data, or unauthorized conditions. The authorized field means only that the supplied simulation inputs pass this reference policy; execution authority is always false, and the kernel never places, cancels, modifies, or transmits orders. A local SQLite reservation service is included solely to demonstrate why independent assessments are insufficient when concurrent proposals compete for the same budget. The implementation performs no network calls and is not a production risk engine, trading system, exchange connector, or certification product. Purchasers receive a self-contained archive with the kernel, unit and mutation tests, documentation, security model, history tree, and SHA-256 integrity manifest for safety-boundary design reviews.

### 2.19 Human Authority Gate

| | |
|---|---|
| **Listed as** | Alinme: *Human Authority Gate* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/human-authority-gate) |

**Description:** Human Authority Gate is an offline engineering reference for enforcing a final human-approval control on high-impact actions. It is designed for senior and principal engineers, AI architects, platform leads, and safety officers who must ensure an action proceeds only after an explicit, independently issued approval bound to the exact immutable bytes of that action. The skill implements a fail-closed gate: a trusted issuer signs an approval envelope after explicit affirmative human confirmation, binding the action digest, context, policy, expiry, and a unique action identifier with HMAC-SHA256; the host calls authorize with the signed envelope and an independently obtained trusted context; only a decision whose allowed field is True may proceed, and a successful decision durably consumes the approval and action identifier, and a failed operation may still consume it. The agent never holds the signing key or the ability to produce an approval. The implementation never executes the action, verifies human identity, or performs network calls; it is not a production identity provider, legal approval certificate, distributed consensus system, or certification product. Purchasers receive a self-contained archive with the implementation, unit and anchor tests, documentation, history tree, and SHA-256 integrity manifest for human-authorization control design.

### 2.20 Graduated Autonomy Controller

| | |
|---|---|
| **Listed as** | Alinme: *Graduated Autonomy Controller* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/graduated-autonomy-controller) |

**Description:** Graduated Autonomy Controller is an offline engineering reference for enforcing explicit, time-bounded promotions and immediate demotions of autonomy levels under the control of a trusted host. It is designed for senior and principal engineers, AI architects, platform leads, and safety officers who must ensure any increase in autonomy is authorized, time-limited, and reversible without informal process. The skill implements a fail-closed controller: a trusted host generates a high-entropy secret and constructs a controller beginning in MANUAL mode with a SUPERVISED ceiling, with AUTONOMOUS available only after explicit host configuration; after independent authentication, authorization, and human decision, a trusted authority produces a signed Approval binding the instance, epoch, source and target levels, provenance, and timing; the elevate method accepts only a valid Approval, any false result or exception is rejection, and demotion is immediate without requiring a signature. None of these levels confers live-trading or external-action authority, and the agent never receives the signing key. The implementation never executes trades or connects to external systems; it is not a production autonomy framework, trading system, model-serving platform, or certification product, and promises no quantified improvement. Purchasers receive a self-contained archive with the implementation, hardening tests, documentation, history tree, and SHA-256 integrity manifest.

### 2.21 Financial Ledger Policy

| | |
|---|---|
| **Listed as** | Alinme: *Financial Ledger Policy* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/financial-ledger-policy) |

**Description:** Financial Ledger Policy is an offline engineering reference for maintaining an append-only financial ledger in which every profit entry is evaluated against an immutable maximum-profit-ratio policy before it is accepted. It is written for engineers, risk officers, platform architects, and compliance leads ensuring recorded profit never exceeds an agreed policy boundary and that historical entries cannot be altered once written. The skill implements a fail-closed ledger: an engineer instantiates it with a policy ratio agreed by risk and compliance, and before any profit is recorded the record_profit method is called; a proposal that would violate the immutable ratio returns False and is rejected, and rejected entries are still appended so the attempt remains visible. Once constructed, the maximum-profit-ratio cannot be modified by any agent or calling system; all entries are append-only with no update or delete path, and the host remains responsible for persisting the full entry list in durable, access-controlled storage. The reference performs no network calls and is not a production accounting platform, general-ledger system, regulatory reporting tool, or certification product. Purchasers receive a self-contained archive with implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for profit-policy and ledger control reviews.

### 2.22 Evidence Observability Trail

| | |
|---|---|
| **Listed as** | Alinme: *Evidence Observability Trail* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/evidence-observability-trail) |

**Description:** Evidence Observability Trail is an offline engineering reference for recording significant events in a deterministic, hash-linked, append-only chain and later verifying the chain has not been altered. It is designed for engineers, reliability leads, platform architects, and audit reviewers who must establish a clear, inspectable record of decisions, authorizations, mode changes, and rejections without informal logs. The skill implements a fail-closed evidence chain: each significant event is appended immediately after it occurs, and every record carries a cryptographic link to the immediately preceding record, so any modification, insertion, or deletion of an earlier event produces a detectable break in the chain. Before any historical claim is relied upon, the verify function is called; False means the chain was altered and must not be trusted. Agents and calling systems can never rewrite or delete prior records; the host must persist the full chain in durable, access-controlled storage. The reference is deliberately stateless: it performs no network calls, stores no secrets, and is not a production logging platform, SIEM, legal evidence system, or certification product. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for audit-trail design reviews.

### 2.23 Decision Replay Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Decision Replay Auditor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/decision-replay-auditor-o7ux) |

**Description:** Decision Replay Auditor is an offline engineering reference for recording deterministic decisions, independently anchoring their fingerprints, and recomputing outputs from the original inputs and context. It is written for engineers, reliability leads, platform architects, and audit reviewers determining whether a later execution of the same decision logic produced the same result, or whether policy-version drift, input divergence, or insufficient evidence occurred. The skill implements a local, SQLite-backed ledger storing decision records with their input fingerprints: an engineer records a decision by supplying inputs, context, and the resulting output; the auditor computes and stores a deterministic fingerprint; later, the same inputs and context are supplied again and the recomputed fingerprint is compared against the independently anchored original, yielding MATCH or a clear divergence report. There is no silent acceptance of mismatch and no automatic rewriting of history, and the ledger refuses unexpected schemas and existing files to prevent accidental reuse. The auditor never executes trades, connects to external models, or authorizes actions; it is not a production decision engine, trading system, model-serving platform, or certification product. Purchasers receive a self-contained archive with the auditor, unit tests, example records, protocol documentation, history tree, and SHA-256 integrity manifest for decision-recording and regression-detection reviews.

### 2.24 Compliance Eligibility Gate

| | |
|---|---|
| **Listed as** | Alinme: *Compliance Eligibility Gate* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/compliance-eligibility-gate) |

**Description:** Compliance Eligibility Gate is an offline engineering reference for enforcing explicit, deterministic eligibility rules immediately before any action that could create or increase exposure. It is designed for engineers, compliance leads, platform architects, and risk officers ensuring an operation proceeds only when every required eligibility condition is satisfied by trusted sources. The skill implements a fail-closed gate: an engineer supplies a context dictionary populated exclusively from authenticated identity, KYC, and policy sources; the gate evaluates this context against explicit rules; if any rule fails, the method returns False and the action must be blocked, with no partial success and no deferred evaluation. Failures report the specific rule that rejected the action. The agent or calling system is never permitted to construct or modify the context dictionary; the host remains responsible for a current, trusted view of eligibility state. The implementation is deliberately stateless and pure — it performs no network calls and stores no eligibility decisions — and is not a production KYC system, sanctions-screening service, regulatory reporting tool, or certification product. Purchasers receive a self-contained archive with the implementation, unit tests, protocol documentation, security model, history tree, and SHA-256 integrity manifest for pre-action eligibility control reviews.

### 2.25 Chaos PITR Recovery Drill

| | |
|---|---|
| **Listed as** | Alinme: *Chaos PITR Recovery Drill* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/chaos-pitr-recovery-drill) |

**Description:** Chaos PITR Recovery Drill is an offline engineering reference for verifying isolated recovery exercises against an independently anchored checkpoint, an exact recovery target, execution observations, and explicit recovery budgets. It is designed for engineers, reliability leads, platform architects, and site-reliability practitioners establishing whether a recovery procedure restored the intended state within defined time and point objectives, without informal assurance. The skill provides a deterministic recovery-evidence verifier and a runnable synthetic SQLite backup and logical-replay laboratory: the engineer captures a known-good state with drill identity, scope, timeline, target cursor, and integer recovery budgets, storing the checkpoint and its digest in separate, externally anchored storage before any fault is injected; after an authorized reversible fault and restore, an Observation records timestamps, execution flags, and reference identifiers, and verify compares the restored state against the anchored checkpoint. Only PASS counts as successful; any mismatch, missing execution evidence, wrong target, exceeded budget, or malformed input produces an immediate non-PASS result with no recapture after failure. The implementation never executes external restore commands or certifies an external service, and is not a production restore tool, database engine, chaos platform, or certification product. Purchasers receive a self-contained archive with verifier, laboratory, tests, documentation, and SHA-256 manifest.

### 2.26 Adversarial Admission Gate

| | |
|---|---|
| **Listed as** | Alinme: *Adversarial Admission Gate* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/adversarial-admission-gate) |

**Description:** Adversarial Admission Gate is an offline engineering reference defining a strict, fail-closed boundary for admitting software artifacts into any subsequent controlled stage. It is built for engineers, AI architects, platform leads, security reviewers, and reliability engineers deciding whether a candidate artifact may advance based solely on independently signed release evidence and structured security review reports bound to the exact immutable bytes of that artifact. The gate requires an authenticated review profile: a pinned artifact digest, independent signing keys, revoked fingerprints, revision constraints, time windows, ordered tool identities, and a minimum test count. It evaluates the signed release and the structured security review against this profile; only a QUALIFIED_STRICT decision matching the exact bytes may proceed, while any digest mismatch, missing evidence, unavailable tool, expired window, revoked key, or failed structural validation produces immediate denial, with no fallback to legacy interfaces. The implementation never executes, installs, or scans the candidate artifact, and remains stateless; policy enforcement, rollback prevention, and one-time deployment authorization stay with the host. It is not a production scanner, dependency resolver, SBOM generator, malware detector, or certification product. Purchasers receive a self-contained archive with the implementation, unit and mutation tests, documentation, history tree, and SHA-256 integrity manifest.

### 2.27 Agent Action Authorization Guard

| | |
|---|---|
| **Listed as** | Alinme: *Agent Action Authorization Guard* |
| **Category** | Skills |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-action-authorization-guard) |

**Description:** The Alinme listing for Agent Action Authorization Guard describes a deterministic engineering reference for secure Agentic AI authorization, covering SHA-256-bound human approval, tenant isolation, policy enforcement, approval expiration, and single-use authorization, inspired by the Aegis Agent architecture. The material is authored by AI Architect Amin Azimi of Azimi Innovation Lab and is distributed free of charge as a downloadable skill in the Alinme marketplace, hosted by Alinme with instant download after sign-in. It is intended for engineers and architects studying how an agent-proposed action can be bound to an explicit, exact-boundary human authorization before it proceeds: the tagline's SHA-256 binding ties an approval to specific action bytes, tenant isolation scopes authorization to one tenant, policy enforcement applies explicit rules, expiration bounds the approval in time, and single-use authorization prevents replay of a consumed approval. The listing page presents this scope through the product tagline and cover artwork; it publishes no additional description text, no price, and no verified test results. It makes no production-readiness, certification, or compliance claim, and does not present itself as a production authorization service. Availability and terms remain governed by the Alinme listing.

### 2.28 Uncertainty & Abstention Gate

| | |
|---|---|
| **Listed as** | Alinme: *Uncertainty & Abstention Gate* |
| **Category** | Skills |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/uncertainty-abstention-gate) |

**Description:** Uncertainty & Abstention Gate is a compact, executable engineering reference showing how to translate incomplete evidence, contradictory findings, elevated uncertainty, and high-impact contexts into a deterministic, inspectable eligibility policy. It is distributed free of charge as an Engineering Reference Candidate for AI architects, agentic AI developers, RAG engineers, reviewers, quality engineers, and educators who need a predictable contract for deciding when an analytical record is not ready to advance. The gate evaluates a structured record and returns a machine-readable status and reason code, separating malformed inputs, high-impact cases, conflicting evidence, severe uncertainty, and incomplete evidence under explicit decision precedence, with PASS, HOLD, ABSTAIN, and ESCALATE outcomes; the same valid input always produces the same result under the same policy. It distinguishes eligibility for human review from operational permission — no outcome grants authority to execute an action — and human review is a required output condition, not proof review occurred. The package (version 1.1.0, twelve files, Python 3.10+ with no external runtime dependencies, MIT license) includes reproducible exercises and boundary tests. It is not a trained model, uncertainty estimator, production authorization service, or substitute for domain expertise or a safety case, and no independent audit or production readiness is claimed.

### 2.29 Orbital Evidence Chain Pack

| | |
|---|---|
| **Listed as** | Alinme: *Orbital Evidence Chain Pack* |
| **Category** | Skills |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/orbital-evidence-chain-pack) |

**Description:** Orbital Evidence Chain Pack is a standalone, executable engineering reference for exploring evidence integrity through a deterministic, four-stage synthetic orbital advisory record, combining Python implementation, structured JSON, SHA-256 hash chaining, reproducibility exercises, negative tests, engineering documentation, and explicit human-authority boundaries. Distributed free of charge, it serves AI and software architects, security engineers, quality and verification engineers, space-systems students, educators, and governance reviewers. Its central principle is evidence before claims: rather than treating a successful hash comparison as proof of trustworthiness, it separates internal consistency, external anchoring, publisher identity, provenance, and operational authority, teaching that a structurally valid record can still contain incorrect information, an internally consistent chain can have been completely replaced, and a completed audit stage is not permission to act. Engineers reproduce positive and negative tests, compare hash vectors with independent utilities, and use supplied checklists, a threat model, and an acceptance guide. Version 3.3.0 ships as a 33-file ZIP under MIT terms requiring Python 3.0+. It is not an operational space situational-awareness system: it computes no orbital trajectories, collision probabilities, or maneuver recommendations, claims no independent audit or production readiness, and is not a substitute for orbital analysis or authorized human decision-making.

### 2.30 Physics-First Advisory Boundary Pack

| | |
|---|---|
| **Listed as** | Alinme: *Physics-First Advisory Boundary Pack* |
| **Category** | Skills |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/physics-first-advisory-boundary-pack) |

**Description:** Physics-First Advisory Boundary Pack is a free, executable engineering reference making the distinction between an AI recommendation and an authorization explicit through a narrowly scoped Python implementation, a closed advisory data contract, deterministic validation, review-record binding, distribution integrity checks, and practical documentation. Its core problem statement: a system may produce a plausible recommendation without valid evidence, a reliable physical model, authenticated human approval, or permission to initiate an action, and if an integrating application treats the existence of a recommendation as sufficient authorization, a fundamental trust-boundary failure has occurred. It is relevant to aerospace-inspired decision-support architectures and engineering environments where physical conclusions must depend on independently validated evidence rather than the fluency of an AI-generated explanation. The distribution includes working reference code, a machine-readable JSON Schema, synthetic examples, regression tests, an integration guide, a security model, and documented qualification results — not a prompt collection or a diagram without executable behavior. Version 3.2.0 is a 25-file free ZIP under MIT. It demonstrates a small, testable advisory boundary; it is not an operational control system, makes no production-readiness claim, and does not solve every safety, scientific, or operational challenge.

### 2.31 Explainable Decision Workflow

| | |
|---|---|
| **Listed as** | Alinme: *Explainable Decision Workflow* |
| **Category** | Skills |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/explainable-decision-workflow) |

**Description:** Explainable Decision Workflow is a free, executable engineering reference that connects inventory risk assessment, demand forecasting, replenishment recommendations, warehouse allocation, and route estimation within a single advisory decision chain for supply chain engineering. It is written for AI architects and agentic systems engineers studying how to separate numerical reasoning, evidence generation, and execution authority, and for supply chain engineers, operations-research practitioners, and educators examining how recent demand, lead time, inventory availability, replenishment economics, and warehouse proximity combine into a reviewable recommendation. Each stage records its numerical output, explains the calculation or selection rule used, and links its record to the preceding evidence hash, so the complete report can be recomputed from the original input — an answer to apparently reasonable recommendations that conceal weaknesses in demand estimation, inventory data, or transportation assumptions. Written in Python on the standard library, it requires no AI model, external API, cloud account, or credentials, and its explanations describe implemented formulas rather than generated narratives. The workflow produces advice, not operational authority: it does not place purchase orders, reserve inventory, dispatch vehicles, or modify external systems. Version 1.x ships as an 18-file ZIP with 20 automated tests and 8 laboratory exercises under MIT terms.

### 2.32 JWT & RBAC Reference Pattern

| | |
|---|---|
| **Listed as** | Alinme: *JWT & RBAC Reference Pattern* |
| **Category** | Skills |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/jwt-rbac-reference-pattern) |

**Description:** JWT & RBAC Reference Pattern is a free, executable engineering reference that brings together JSON Web Token authentication, role-based access control, token lifecycle management, session revocation, replay detection, authorization boundaries, and reproducible security verification within a structured FastAPI implementation. Its engineering foundation is a set of distinctions: a successful login does not establish that a user may perform every operation, a valid token does not automatically establish sufficient authorization, and a correct authentication mechanism does not by itself secure an entire system. It is designed for security engineers and application-security specialists examining authentication boundaries, token lifecycle, access-control enforcement, and adversarial verification scenarios, and for AI architects adapting these foundations to AI-powered applications and agent orchestration platforms. The implementation lets engineers investigate how identity information is processed, how tokens are validated, how roles influence access decisions, how sessions are managed, and how invalid or unauthorized operations are rejected, with particular attention to the relationship between token validity and actual authorization. Distributed free of charge for engineering education, security-architecture evaluation, local experimentation, and responsible adaptation, it distinguishes demonstrated technical capabilities from broader security assurances and invites critical examination rather than acceptance of security claims at face value.

### 2.33 Layered FastAPI Service Pattern

| | |
|---|---|
| **Listed as** | Alinme: *Layered FastAPI Service Pattern* |
| **Category** | Skills |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/layered-fastapi-service-pattern) |

**Description:** Layered FastAPI Service Pattern is a flagship free engineering reference demonstrating how a backend service can stay understandable, maintainable, testable, and adaptable as its responsibilities grow, through layered architecture, dependency injection, repository patterns, persistent data management, transaction integrity, and practical verification. It addresses the common trajectory in which a simple API accumulates endpoints, persistence mechanisms, validation rules, and integrations until tightly coupled components, duplicated business logic, and fragile implementations make maintenance expensive. The reference shows how deliberate architectural separation, explicit component responsibilities, controlled dependencies, structured data access, and reproducible verification keep individual components independently testable and replaceable without affecting the entire application, connecting architectural reasoning with executable behavior so readers can examine why particular engineering decisions were made. It is a structured engineering resource — not a collection of generic prompts, disconnected code fragments, or theoretical recommendations — intended for engineers, architects, developers, and researchers exploring the author's methodology, reproducing its behavior, and independently evaluating its practical value. Distributed free of charge for education, evaluation, architectural exploration, and responsible adaptation, it invites readers to execute the tests, question the design, identify improvements, and verify the behavior that matters to their own requirements.

### 2.34 Zero-Token Deterministic Grammar

| | |
|---|---|
| **Listed as** | Alinme: *Zero-Token Deterministic Grammar* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/zero-token-deterministic-grammar) |

**Description:** Zero-Token Deterministic Grammar is a reference skill implementing strict zero-token deterministic grammar validation with immutable groups, conflict detection, and exact-match affirmation. It is intended for senior and principal AI architects, platform engineers, reliability engineers, and security engineers who design multi-agent systems and must ensure confirmation or intent matching occurs only through exact, deterministic grammar rules with no open interpretation. It closes recurring production gaps: open or partial matching that accepts unintended inputs, absence of immutable groups preventing later modification of accepted patterns, no testable contract for detecting and rejecting conflicting rules, lack of an exact-match requirement, missing fail-closed behavior on non-matching input, and no shared reference for aligning deterministic grammar controls. Purchasers receive a 16-file archive with SKILL.md contracts and grammar rules, a standard-library Python reference implementation, tests covering exact matches, conflicts, and rejections, example grammar definitions and validation scripts, schema notes, explicit limitations, a commercial license, and a changelog; no external services are needed to run the tests. It is an engineering reference, not a live grammar engine, parser, or production intent service: it processes no real user input, and the zero-token and exact-match properties must be implemented and verified inside the consuming system.

### 2.35 Offline Merkle Verification

| | |
|---|---|
| **Listed as** | Alinme: *Offline Merkle Verification* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/offline-merkle-verification) |

**Description:** Offline Merkle Verification is a reference skill implementing offline Merkle-style verification of evidence chains, including leaf integrity checks, session anchors, and immutability guarantees. It is intended for senior and principal AI architects, reliability engineers, security engineers, and platform teams who must verify the integrity of an evidence history without access to the original system. It closes recurring production gaps: no Merkle structure for efficient offline chain verification, missing leaf-level integrity checks, no session anchors binding a chain to its operational context, no immutability contract once a chain is sealed, difficulty proving offline that content and order are unchanged, and inability to detect truncation without the original system. Purchasers receive a 25-file archive with SKILL.md verification contracts, a standard-library Python reference implementation, tests covering valid chains, leaf modification, truncation, and anchor mismatch, example evidence chains and verification scripts, schema notes, explicit limitations, a commercial license, and a changelog; no external services are required. It is an engineering reference, not a live ledger, monitoring service, or production verification system: it executes no agents and operates no persistent store, and the offline-verifiable and immutable properties must be implemented and verified inside the consuming system.

### 2.36 Staged Release Controls

| | |
|---|---|
| **Listed as** | Alinme: *Staged Release Controls* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/staged-release-controls) |

**Description:** Staged Release Controls is a reference skill implementing staged release gates with arm, disarm, and emergency read-only modes that enforce controlled progression of agent actions. It is intended for senior and principal AI architects, reliability engineers, platform engineers, and security engineers who must establish explicit, testable gates before any consequential release or execution step. It closes recurring production gaps: absence of explicit stages that must be passed before an action proceeds, no clear arm, disarm, or emergency read-only modes changing allowed behavior, no testable contract for valid versus blocked progression, missing fail-closed behavior when a stage condition is unsatisfied, difficulty proving an action only advanced after required gates were met, and inability to replay and verify a staged decision sequence offline. Purchasers receive a 17-file archive with SKILL.md state rules, a standard-library Python reference implementation, tests covering armed, disarmed, read-only, and blocked progression, example sessions and verification scripts, schema notes, explicit limitations, a commercial license, and a changelog; no external services are needed. It is an engineering reference, not a live release-management system, deployment pipeline, or production enforcement service: it executes no agents, and the staged and fail-closed properties must be implemented and verified inside the consuming system.

### 2.37 Short-TTL Evidence Encryption

| | |
|---|---|
| **Listed as** | Alinme: *Short-TTL Evidence Encryption* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/short-ttl-evidence-encryption) |

**Description:** Short-TTL Evidence Encryption is a reference skill implementing short-lived derived-key encryption of evidence records with explicit expiration and offline verification. It is intended for senior and principal AI architects, reliability engineers, security engineers, and platform teams who must protect evidence records with time-bounded encryption that can still be verified independently. It closes recurring production gaps: evidence records that remain encrypted indefinitely without an expiration boundary, absence of a derived-key approach limiting the scope and lifetime of encryption material, no testable contract distinguishing valid from expired encrypted records, difficulty verifying encrypted evidence offline after the original session ends, missing rejection paths when encryption material has expired or mismatches, and inability to prove encryption was applied with a short, controlled lifetime. Purchasers receive a 27-file archive with SKILL.md encryption contracts, a standard-library Python reference implementation, tests covering valid encryption, expiration, and verification, example payloads and offline verification scripts, schema notes, explicit limitations, a commercial license, and a changelog; no external services are required. It is an engineering reference, not a live encryption service, key-management system, or production evidence store: it executes no agents, and the short-TTL and offline-verifiable properties must be implemented and verified inside the consuming system.

### 2.38 Telephony Anti-Corruption Layer

| | |
|---|---|
| **Listed as** | Alinme: *Telephony Anti-Corruption Layer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/telephony-anti-corruption-layer) |

**Description:** Telephony Anti-Corruption Layer is a reference skill implementing allow-list sanitization and anti-corruption boundaries for telephony and external channel inputs before they reach privileged agent paths. It is intended for senior and principal AI architects, platform engineers, reliability engineers, and security engineers designing multi-agent systems that accept input from telephony or other external channels and must prevent corrupted or unexpected content from influencing agent decisions. It closes recurring production gaps: no strict allow-list defining what input may pass, no testable rejection contract for out-of-list content, mixing of external channel data with privileged decision paths, no explicit sanitization step, difficulty proving only approved input reached the agent core, and missing fail-closed behavior on invalid input. Purchasers receive a 16-file archive with SKILL.md allow-list contracts, a standard-library Python reference implementation, tests covering allowed, rejected, and malformed input, example payloads and sanitization scripts, schema notes, explicit limitations, a commercial license, and a changelog; no external services are needed. It is an engineering reference, not a live telephony gateway, input filter, or production sanitization service: it processes no real calls, authenticates no channels, and executes no agents, and its allow-list and fail-closed properties must be verified inside the consuming system.

### 2.39 Deterministic Memory Reconstruction

| | |
|---|---|
| **Listed as** | Alinme: *Deterministic Memory Reconstruction* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/deterministic-memory-reconstruction) |

**Description:** Deterministic Memory Reconstruction is a reference skill implementing version-monotonic deterministic reconstruction of agent memory state from verified evidence records. It is intended for senior and principal AI architects, reliability engineers, platform engineers, and security engineers who must rebuild a consistent memory state from an evidence history without ambiguity or non-determinism. It closes recurring production gaps: absence of a deterministic procedure for rebuilding memory from recorded evidence, version numbers that do not increase monotonically and allow inconsistent reconstructions, no testable contract for valid versus invalid reconstruction sequences, difficulty proving a reconstructed state matches the original evidence history, missing rejection paths when evidence is incomplete, out of order, or inconsistent, and inability to perform reconstruction offline and independently of the original system. Purchasers receive a 17-file archive with SKILL.md reconstruction contracts, a standard-library Python reference implementation, tests covering valid sequences, version conflicts, and incomplete evidence, example histories and reconstruction scripts, schema notes, explicit limitations, a commercial license, and a changelog; no external services are required. The skill is an engineering reference, not a live memory service, state store, or production reconstruction system: its deterministic and version-monotonic properties must be implemented and verified inside the consuming system.

### 2.40 Chaos Mutation Testing Gates

| | |
|---|---|
| **Listed as** | Alinme: *Chaos Mutation Testing Gates* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/chaos-mutation-testing-gates) |

**Description:** Chaos Mutation Testing Gates is a reference skill implementing armable mutation testing gates that verify invariants and enforce fail-closed behavior when controlled adversarial changes are introduced. It is intended for AI architects, reliability engineers, platform engineers, and security engineers establishing testable release and operational gates that remain safe under mutation. It closes recurring production gaps: no explicit gates that can be armed, disarmed, or placed in a controlled test mode, no reliable way to inject controlled mutations and confirm invariants hold, no testable contracts for valid versus invalid state under mutation, missing fail-closed behavior when a mutation violates an invariant, difficulty proving a control path stays safe under adversarial conditions, and no offline replay of gated decisions. Purchasers receive a 16-file archive with SKILL.md contracts and state rules, a standard-library Python implementation, tests covering armed, disarmed, valid, and failing mutation cases, example sessions and scripts, schema notes, explicit limitations, a commercial license, and changelog; no external services are needed. It is an engineering reference, not a live chaos-engineering platform, release-management system, or production enforcement service: it injects no real mutations into a running environment, and its fail-closed and testable properties must be verified inside the consuming system.

### 2.41 Self-Verifying Evidence Documentation

| | |
|---|---|
| **Listed as** | Alinme: *Self-Verifying Evidence Documentation* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/self-verifying-evidence-documentation) |

**Description:** Self-Verifying Evidence Documentation is a reference skill that embeds verification contracts directly into evidence documentation so integrity can be checked offline, without external services or live systems. It is intended for senior and principal AI architects, reliability engineers, security engineers, and platform teams who must produce evidence records that remain independently verifiable after the fact. It closes recurring production gaps: evidence documents with no embedded means of verification, dependence on a live system to confirm integrity, no testable contract for valid versus invalid records, no reliable detection of modification or truncation after production, difficulty proving offline that a recorded event sequence is unaltered, and missing structure correlating verification results with the original evidence. Purchasers receive a 16-file archive with SKILL.md verification rules, a standard-library Python reference implementation, tests covering valid evidence, modification detection, and truncation, example documents and offline verification scripts, schema notes, explicit limitations, a commercial license, and a changelog; no external services are needed. It is an engineering reference, not a live documentation service, digital signature platform, or production verification system: it executes no agents and operates no persistent store, and the self-verifying and offline properties must be verified inside the consuming system.

### 2.42 Voice Production Suite

| | |
|---|---|
| **Listed as** | Alinme: *Voice Production Suite* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/voice-production-suite) |

**Description:** Voice Production Suite is an integrated reference suite combining deterministic voice confirmation, zero-token grammar validation, and production voice execution controls for multi-agent systems. It is intended for senior and principal AI architects, platform engineers, reliability leads, and security engineers who design voice-enabled or confirmation-driven agent systems and must establish closed-grammar confirmation, proposal binding, and strict validation before any consequential action. It closes gaps that recur in confirmation-driven systems: confirmation not cryptographically bound to the exact proposal presented, open grammar allowing partial matches to be accepted as approval, missing challenge identifiers and expiration rules, no testable contracts for valid versus invalid outcomes, no structured rejection of mismatched, replayed, or expired confirmations, and difficulty proving after the fact which exact proposal was confirmed. Purchasers receive a 59-file archive containing the complete standalone component packages, each with SKILL.md contracts, a standard-library Python reference implementation, tests covering confirmation, denial, mismatch, replay, and expiration, grammar definitions, example sessions, verification scripts, explicit limitations, a commercial license, and a changelog. It is an engineering reference, not a live voice interface, speech-recognition service, or production confirmation system: it processes no real audio, authenticates no users, and executes no agent actions.

### 2.43 Testing Release Hardening Suite

| | |
|---|---|
| **Listed as** | Alinme: *Testing Release Hardening Suite* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/testing-release-hardening-suite) |

**Description:** Testing Release Hardening Suite is a reference suite providing staged release controls, chaos mutation testing gates, and release hardening contracts for multi-agent systems. It is intended for senior and principal AI architects, reliability engineers, platform engineers, and security engineers who design production agent systems and must establish controlled release paths, testable failure modes, and fail-closed behavior under mutation. It closes gaps that recur in agent release practice: no staged release gates that can be armed, disarmed, or placed in read-only mode, no structured way to inject controlled mutations and verify invariants hold, no testable contract for valid versus invalid release states, missing fail-closed behavior when a mutation violates an invariant, difficulty proving a release path stays safe under adversarial conditions, and no offline replay of release decisions. Purchasers receive a 45-file archive containing the complete standalone component packages, each with SKILL.md engineering contracts, a standard-library Python implementation, tests covering valid cases, mutation scenarios, and failure modes, schemas, example sessions, verification scripts, explicit limitations, a commercial license, and changelog. It is an engineering reference, not a live release-management system, chaos-engineering platform, or enforcement product: it executes no agents and injects no real mutations into production.

### 2.44 Full Deterministic Voice Execution Core

| | |
|---|---|
| **Listed as** | Alinme: *Full Deterministic Voice Execution Core* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/full-deterministic-voice-execution-core) |

**Description:** Full Deterministic Voice Execution Core is the complete reference collection of deterministic execution skills for multi-agent systems, bringing together confirmation gates, hash-chained evidence, capability-token idempotency, untrusted extraction boundaries, and supporting controls in one self-contained archive. It is intended for senior and principal AI architects, platform engineers, reliability leads, and security engineers who need a full set of inspectable contracts for the agent control plane. It closes gaps that recur when these controls are built in isolation: confirmation not bound to the exact proposal presented, absence of tamper-evident offline-verifiable history, capability tokens that can be reused or redirected, untrusted extraction results entering privileged decision paths, missing rejection contracts and fail-closed behavior, and difficulty replaying and verifying a complete operational session. Purchasers receive a 237-file archive containing the complete standalone skill packages for all components, each with SKILL.md engineering contracts, a standard-library Python reference implementation, verification tests, example sessions and verification scripts, schemas, transition notes, explicit limitations, a commercial license, and a changelog with no external services. It is an engineering reference, not a live runtime, monitoring service, or enforcement product: it executes no agents and collects no telemetry, and its non-bypassable and fail-closed properties must be verified inside the consuming system.

### 2.45 Evidence Audit Security Suite

| | |
|---|---|
| **Listed as** | Alinme: *Evidence Audit Security Suite* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/evidence-audit-security-suite) |

**Description:** Evidence Audit Security Suite is an integrated reference suite combining evidence integrity, offline audit verification, and security boundary controls for multi-agent systems. It is intended for senior and principal AI architects, reliability engineers, security engineers, and platform teams who must establish verifiable history, tamper detection, and strict separation between untrusted content and privileged paths. It closes gaps created when evidence, auditability, and security boundaries are built in isolation: history that cannot be verified offline, no reliable tampering or truncation detection after events are recorded, missing cryptographic binding between successive records, untrusted extraction results entering privileged decision contexts, no testable contract for valid versus invalid chains, difficulty correlating evidence across one session, and no rejection path on validation failure. Purchasers receive an 81-file archive containing the complete standalone component packages, each with SKILL.md engineering contracts, a standard-library Python implementation, verification tests, example sessions and offline verification scripts, schemas, transition notes, explicit limitations, a commercial license, and changelog. It is an engineering reference, not a live production ledger, monitoring service, or enforcement product: it executes no agents, collects no telemetry, and operates no persistent production store, and its tamper-evident and fail-closed properties must be verified inside the consuming system.

### 2.46 Capability Token Idempotency

| | |
|---|---|
| **Listed as** | Alinme: *Capability Token Idempotency* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/capability-token-idempotency) |

**Description:** Capability Token Idempotency is a reference skill implementing short-lived capability tokens bound to a specific action and subject, combined with idempotency keys that make duplicate or replayed executions detectable and rejectable. It is intended for senior and principal AI architects, platform engineers, reliability engineers, and security engineers who must prevent both unauthorized reuse of permissions and accidental double execution of consequential actions. It closes failure modes: capability tokens reusable for a different action or subject after issuance, tokens valid longer than necessary, no idempotency key preventing one logical request from executing more than once, retries or network duplicates triggering repeated side effects, no distinction between a legitimate first execution and a replay, no rejection contract for expired, mismatched, or consumed tokens, and inability to prove an action executed exactly once under a specific capability. Purchasers receive a 12-file archive with SKILL.md state rules, a standard-library Python implementation, tests covering valid use, expiration, mismatch, reuse, and duplicate execution, example token issuance and execution sessions, schema notes, explicit limitations, a commercial license, and changelog. It is an engineering reference, not a live authorization service, token issuer, or production execution gate: it authenticates no users and executes no agent actions.

### 2.47 Deterministic Voice Confirmation

| | |
|---|---|
| **Listed as** | Alinme: *Deterministic Voice Confirmation* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/deterministic-voice-confirmation) |

**Description:** Deterministic Voice Confirmation is a reference skill implementing a closed-grammar confirmation engine with proposal-hash binding, challenge-id issuance, and risk-level gating, so a spoken or typed confirmation can only authorize the exact proposal that was presented. It is intended for senior and principal AI architects, platform engineers, reliability leads, and security engineers who must ensure human confirmation is cryptographically bound to a specific proposal and cannot be reused or applied to a different action. It closes failure modes of treating confirmation as a yes/no signal: a confirmation accepted for a proposal the user never saw, the same confirmation replayed against a later proposal, no challenge tying confirmation to a unique identifier, risk levels not requiring stronger confirmation for high-impact actions, open grammar letting ambiguous matches count as approval, no expiration or single-use rule, and inability to prove which exact proposal was confirmed. Purchasers receive a 47-file archive with SKILL.md state-machine rules, a standard-library Python implementation, tests covering valid confirmation, denial, mismatch, replay, and expiration, grammar definitions, transition tables, example sessions, schema notes, a commercial license, and changelog. It is an engineering reference, not a live voice interface or speech-recognition service: it processes no real audio and authenticates no users.

### 2.48 Hash-Chained Evidence Ledger

| | |
|---|---|
| **Listed as** | Alinme: *Hash-Chained Evidence Ledger* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/hash-chained-evidence-ledger) |

**Description:** Hash-Chained Evidence Ledger is a reference skill implementing an append-only, hash-chained evidence ledger with a genesis block, canonical serialization, offline verification, and explicit detection of tampering and truncation. It is intended for senior and principal AI architects, reliability engineers, security engineers, and platform teams who must maintain a verifiable, tamper-evident history of every consequential transition. It closes recurring problems in incident reconstruction: no cryptographic binding between successive events, allowing silent modification of past records; no genesis block anchoring the chain; inconsistent serialization making the same event produce different hashes; no reliable truncation detection; inability to verify the chain offline; no testable contract for valid versus invalid chains; and no structure correlating evidence across one session. Purchasers receive a 12-file archive with SKILL.md contracts, a standard-library Python implementation, tests demonstrating correct chaining, tamper detection, and truncation detection, example sessions and offline verification scripts, canonical serialization rules, schema notes, a commercial license, and changelog; no cloud dependencies are required. Session-scoped chains let each operational context keep its own verifiable history. It is an engineering reference, not a live production ledger, monitoring service, or enforcement product, and its tamper-evident and fail-closed properties must be verified inside the consuming system.

### 2.49 Untrusted Extraction Boundary

| | |
|---|---|
| **Listed as** | Alinme: *Untrusted Extraction Boundary* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/untrusted-extraction-boundary) |

**Description:** Untrusted Extraction Boundary is a reference skill establishing a hard structural boundary between untrusted extraction results and any privileged decision or execution path inside an agent system. It is intended for senior and principal AI architects, platform engineers, and security engineers who must prevent extracted content from silently escalating into agent authority. It closes failure modes: extracted text concatenated directly into the agent's privileged context, missing schema validation on extraction output, silent acceptance of malformed results, no rejection contract when content fails validation, mixing of untrusted data with system instructions or tool results, and no clear, testable interface between extraction and decision layers. Purchasers receive a 12-file archive with SKILL.md contracts, a standard-library Python implementation, tests covering valid and invalid cases, example extraction payloads and rejection scenarios, schemas, explicit limitation statements, a commercial license, and changelog; no external services are needed to run the tests. Teams use it when defining the interface between extraction tools and the agent's decision core, implementing schema enforcement, and establishing fail-closed behavior for untrusted input. It is an engineering reference, not a live runtime filter or enforcement service: it executes no agents, calls no external tools, and operates no production environment.

### 2.50 Core Deterministic Kernel

| | |
|---|---|
| **Listed as** | Alinme: *Core Deterministic Kernel* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/core-deterministic-kernel) |

**Description:** Core Deterministic Kernel is a collection of four foundational reference skills for deterministic, auditable multi-agent execution: Deterministic Voice Confirmation (closed-grammar intent detection, proposal-hash binding, challenge-id issuance, risk-level gating), Hash-Chained Evidence Ledger (append-only chain with genesis block, canonical serialization, offline verification, tamper and truncation detection), Capability Token Idempotency (short-lived tokens bound to a specific action and subject, with idempotency keys making duplicates and replays rejectable), and Untrusted Extraction Boundary (strict separation of untrusted extraction results from privileged decision paths, with validation contracts and rejection rules). It is intended for senior and principal AI architects, platform engineers, reliability leads, security engineers, and AI operations teams who must establish non-bypassable confirmation, evidence integrity, idempotent capability control, and strict untrusted-input boundaries before consequential agent actions are considered safe to execute. Purchasers receive a 104-file archive with the complete standalone packages for all four skills, each including SKILL.md, a standard-library Python reference implementation, unit and verification tests, example sessions, schemas, a commercial license, and a changelog. It is an engineering reference, not a live runtime or enforcement product: its non-bypassable and fail-closed properties must be implemented and verified inside the consuming system.

### 2.51 AILORA Operational Duo

| | |
|---|---|
| **Listed as** | Alinme: *AILORA Operational Duo* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/ailora-operational-duo) |

**Description:** AILORA Operational Duo is a documentation package combining two operational concerns of the AILORA agentic-system design: correlation-driven observability and debugging, and authenticated human authority with append-only hash-chain audit design. It is built for senior engineers and architects who already hold the foundational design packages and need a defensible way to reconstruct execution history when an agentic system produces an unexpected result, plus a reviewable record — rather than an informal assurance — when a consequential transition requires human approval. The Observability and Debugging package supplies a correlation-driven debugging protocol with trace examples, establishing the design expectation that a valid correlation identifier must exist before an investigation proceeds, and giving architecture and reliability teams a common basis for judging whether a reconstruction stays within the boundaries of the evidence. The Human Authority and Audit package addresses the relationship between consequential transitions, human authority, and the records that make transitions reviewable. The Duo is an engineering reference, not an executable agent, monitoring service, or runtime enforcement product: it collects no telemetry, executes no agents, enforces no gates, and its non-bypassable authority and fail-closed audit properties must be implemented and verified in the actual system; it claims no production readiness or certification.

### 2.52 Landed Cost Estimator

| | |
|---|---|
| **Listed as** | Alinme: *Landed Cost Estimator* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/landed-cost-estimator) |

**Description:** Landed Cost Estimator is a specialized AI agent skill for estimating landed costs of import shipments: assessing import cost components, evaluating transportation expenses, and supporting transparent, evidence-driven international trade and financial planning. It is suitable for AI architects, international trade professionals, freight forwarders, supply-chain specialists, and procurement teams who need a structured, evidence-driven method rather than unsupported assumptions, and for organizations wanting reproducible calculations with transparent financial visibility. The skill accepts supplied commercial and transportation cost components and produces a clear landed-cost estimate, replacing ad-hoc spreadsheets with a consistent, auditable process that shows every cost component, reduces reliance on incomplete data, and supports human review before any financial decision; teams apply it for import cost estimation, shipment budgeting, procurement planning, and profitability assessment. Purchasers receive the complete standalone skill package with the estimation methodology, structured input-output contracts, reproducible calculation steps, example scenarios covering complete and incomplete inputs, and explicit limitation statements. The skill operates only on supplied information: it retrieves no live tariffs, exchange rates, or carrier quotes, guarantees no final customs values, and authorizes no transactions; independent professional verification and authorized human oversight remain essential.

### 2.53 Freight Invoice Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Freight Invoice Auditor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/freight-invoice-auditor) |

**Description:** Freight Invoice Auditor is a deterministic AI agent skill for auditing freight invoices: reviewing documented billing rates and quantities, identifying potential billing discrepancies and duplicate charges, and supporting evidence-driven transportation cost assurance. It is suitable for freight forwarders, logistics finance teams, supply-chain auditors, procurement specialists, and AI architects who want to replace manual spreadsheet checks with a reproducible process that surfaces potential discrepancies before payment. The skill accepts supplied invoice records, documented rates, quantities, and supporting commercial evidence, then produces structured findings on arithmetic accuracy, rate application, quantity consistency, possible duplicates, and currency alignment, so every invoice runs through the same transparent process and yields clear findings that support human review and internal audit preparation. Purchasers receive the complete standalone skill package with the assessment methodology, input-output contracts, deterministic calculation steps, example scenarios showing both clean invoices and common discrepancy patterns with sample inputs and expected outputs, and explicit limitation statements. The skill operates only on supplied information: it does not authenticate invoices against live carrier systems, declare fraud, guarantee savings, or authorize payments. Independent professional verification and authorized human oversight remain essential, and all limitations are stated explicitly so buyer expectations stay accurate.

### 2.54 Bonded & Transit Checker

| | |
|---|---|
| **Listed as** | Alinme: *Bonded & Transit Checker* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/bonded-transit-checker) |

**Description:** Bonded & Transit Checker is a deterministic AI agent skill for reviewing bonded warehouse and customs transit conditions: assessing movement documentation, evaluating regulatory requirements, and identifying potential compliance gaps in international trade and logistics workflows. It is suitable for customs technology specialists, freight forwarders, bonded warehouse operators, trade compliance teams, and AI architects who need a structured, evidence-driven method to review transit and bonded movements,, and for organizations surfacing documentation gaps early rather than relying on informal checks. The skill accepts supplied movement records, authorization details, route information, validity periods, and guarantee data, then produces structured findings on regulatory alignment and possible deficiencies, so every transit or bonded record passes through the same transparent process and generates clear findings supporting internal compliance reviews and human decision-making. Purchasers receive the standalone package with the assessment methodology, input-output contracts, rule-based verification steps, examples showing complete records and common gap patterns, and explicit limitation statements. The skill operates only on supplied information: it retrieves no live customs data, authenticates no official documents, physically inspects no seals, issues no binding customs decisions, and authorizes no movements; it does not replace qualified trade compliance professionals, and independent verification against current authoritative sources remains essential.

### 2.55 Regulation Change Radar

| | |
|---|---|
| **Listed as** | Alinme: *Regulation Change Radar* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/regulation-change-radar) |

**Description:** Regulation Change Radar is a deterministic AI agent skill for comparing versioned regulatory rule sets: identifying regulatory changes, assessing rule validity periods, and supporting evidence-driven regulatory change management and compliance review. It is suitable for regulatory technology specialists, trade compliance professionals, customs engineers, enterprise risk teams, and AI architects who need a structured way to compare regulatory rule versions, replacing manual side-by-side reviews with a reproducible process that surfaces potentially significant changes for further human assessment. The skill accepts two supplied rule sets and produces structured findings on newly introduced rules, removed rules, modified provisions, validity-period shifts, and source changes, letting teams run every regulatory update through the same transparent process, maintain clear change records, and reduce reliance on unsupported interpretations. Purchasers receive the complete standalone skill package with the comparison methodology, input-output contracts, deterministic comparison steps, example scenarios showing minor editorial differences and material rule changes with sample before-and-after inputs and expected outputs, and explicit limitation statements. The skill operates only on supplied information: it does not monitor live legislation, retrieve real-time updates, authenticate official publications, or issue legally binding interpretations. Identified changes always require independent review against current authoritative sources and qualified professional oversight.

### 2.56 Customs Valuation Anomaly

| | |
|---|---|
| **Listed as** | Alinme: *Customs Valuation Anomaly* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/customs-valuation-anomaly) |

**Description:** Customs Valuation Anomaly is a specialized AI agent skill for assessing declared customs values: identifying potential valuation anomalies, reviewing supplied reference ranges, and supporting evidence-driven customs risk assessment and international trade compliance. It is suitable for customs technology specialists, trade compliance teams, valuation analysts, freight professionals, and AI architects who need a structured method to review declared values against supplied reference information, surfacing potential discrepancies early while keeping every finding clearly labeled as requiring further human investigation. The skill accepts declared values, supporting valuation data, and reference boundaries, then produces structured findings on possible under- or over-valuation, missing information, and evidence gaps, so every declaration passes through the same transparent process and generates findings that support internal reviews without treating numerical differences as proof of violation. Purchasers receive the complete standalone skill package with the assessment methodology, input-output contracts, deterministic comparison steps, example scenarios demonstrating aligned valuations and common discrepancy patterns, and explicit limitation statements. The skill operates only on supplied information: it retrieves no official valuation databases, establishes no legally binding values, proves no misconduct, and authorizes no clearance. An identified anomaly is only a potential discrepancy requiring independent professional verification and authorized human oversight.

### 2.57 Credential Sentinel

| | |
|---|---|
| **Listed as** | Alinme: *Credential Sentinel* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/credential-sentinel) |

**Description:** Credential Sentinel is a deterministic AI agent skill for reviewing regulatory credentials: assessing authorization scope, evaluating validity periods and recorded credential status, and identifying potential authorization gaps in international trade and compliance workflows. It is suitable for regulatory technology specialists, trade compliance teams, customs engineers, logistics operations staff, and AI architects who need a structured method to review credentials against documented requirements, replacing informal checks with a reproducible process that surfaces authorization gaps early. The skill accepts supplied credential records, validity dates, scope descriptions, and holder details, then produces structured findings on expiration status, scope alignment, missing elements, and consistency issues, so every credential passes through the same transparent process and generates clear findings that support internal reviews and human decision-making. Purchasers receive the standalone package with the assessment methodology, input-output contracts, deterministic review steps, examples showing valid credentials and common deficiency patterns, and explicit limitation statements. The skill operates only on supplied information: it does not authenticate issuers, validate cryptographic signatures, retrieve live government records, or issue binding approvals, and it does not replace official verification procedures or qualified compliance professionals. Independent verification and authorized human oversight remain essential, and all limitations are stated explicitly.

### 2.58 Sanctions Screening Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Sanctions Screening Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/sanctions-screening-reviewer) |

**Description:** Sanctions Screening Reviewer is a specialized AI agent skill for reviewing sanctions screening evidence: assessing potential watchlist matches, identifying incomplete screening records, and supporting accountable international trade compliance and regulatory risk management. It is suitable for trade compliance professionals, regulatory technology specialists, financial compliance teams, enterprise risk managers, and AI architects who must review sanctions screening evidence without unsupported clearance decisions, and for organizations needing a conservative, auditable process that examines supplied records, identifies gaps, and escalates uncertain results for human review. The skill accepts screening outputs, watchlist match details, source provenance, list freshness indicators, and coverage statements, then produces structured findings that classify potential matches, flag missing evidence, and highlight conditions requiring further investigation, forcing every uncertain or incomplete result to be labeled as requiring human attention and reducing the chance of treating incomplete data as clearance. Purchasers receive the standalone package with the assessment methodology, input-output contracts, reproducible review steps, examples covering clean records, partial matches, stale lists, and missing provenance, evidence-quality checklists, and explicit limitation statements. The skill provides no live official sanctions databases, guarantees no complete coverage, authenticates no external records, and establishes no legal clearance; certified screening services and qualified compliance professionals remain mandatory.

### 2.59 Logistics Charge Controller

| | |
|---|---|
| **Listed as** | Alinme: *Logistics Charge Controller* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/logistics-charge-controller) |

**Description:** Logistics Charge Controller is a deterministic AI agent skill for auditing time-based logistics charges: reviewing demurrage and detention invoices, identifying duplicate billing periods and calculation discrepancies, and supporting evidence-driven freight cost assurance. It serves senior engineers, AI architects, logistics technology specialists, freight forwarders, supply-chain and transportation finance teams, container operations managers, international trade professionals, enterprise auditors, and agentic AI developers who need a systematic method to replace manual invoice checks with a transparent, reproducible process that surfaces potential discrepancies before payment decisions are made. The skill accepts supplied charge records, tariff conditions, container movement data, billing periods, and rate information, then produces structured findings on period consistency, chargeable duration, arithmetic accuracy, possible duplicates, and potential over- or under-charges, giving teams a single consistent workflow that improves cost visibility, reduces exposure to unsupported charges, and generates auditable findings suitable for internal review, dispute preparation, or governance processes. Purchasers receive the standalone package with the full assessment methodology, input-output contracts, deterministic calculation steps, worked examples covering clean invoices, duplicate charges, incorrect periods, and rate mismatches, and explicit limitation statements. The skill authenticates nothing against live carrier systems, retrieves no current tariffs, guarantees no savings, resolves no contractual disputes, and authorizes no payments.

### 2.60 Regulation Shock Simulator

| | |
|---|---|
| **Listed as** | Alinme: *Regulation Shock Simulator* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/regulation-shock-simulator) |

**Description:** Regulation Shock Simulator is a deterministic AI agent skill for simulating hypothetical regulatory changes: comparing baseline and alternative scenarios, assessing potential financial exposure, and supporting evidence-driven regulatory risk management in international trade. It serves senior engineers, AI architects, regulatory technology specialists, international trade professionals, customs engineers, enterprise risk managers, trade compliance teams, and strategic planning groups who need a structured way to examine the potential effects of hypothetical regulatory changes, exploring what-if scenarios with clear separation between established conditions and simulated alternatives before decisions are made. The skill accepts a documented baseline and one or more alternative scenarios, such as rate changes or policy shifts, then produces structured comparative findings that estimate potential financial impact and highlight differences, letting teams test assumptions reproducibly, compare outcomes side by side, and prepare contingency thinking without treating any simulation as a forecast or legal fact. Purchasers receive the standalone package with the scenario methodology, input-output contracts, deterministic comparison steps, worked examples spanning modest rate adjustments and larger structural changes, interpretation notes, and explicit limitation statements. The skill retrieves no current legislation, predicts no future regulations, issues no binding interpretations, overrides no sanctions requirements, and authorizes no operational decision; results are conditional assessments only.

### 2.61 Free-Time & Cost Shield

| | |
|---|---|
| **Listed as** | Alinme: *Free-Time & Cost Shield* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/free-time-cost-shield) |

**Description:** Free-Time & Cost Shield is a deterministic AI agent skill for assessing logistics free-time allowances, evaluating container movement timelines, and estimating time-based charges to support evidence-driven demurrage and detention cost management. It is suitable for senior engineers, AI architects, logistics technology specialists, freight forwarders, supply-chain and container operations teams, international trade professionals, transportation software engineers, and enterprise cost managers who need a structured method to assess free-time allowances and estimate time-based container charges, giving clear visibility into potential demurrage or detention exposure before delays become unexpected costs. The skill accepts supplied movement records, contractual free-time terms, charging conditions, and timeline data, then produces structured findings on free-time status, expiration points, estimated charges, and missing evidence, letting teams reproducibly review every container movement, identify approaching or exceeded free-time, and generate transparent estimates that support planning and human decision-making. Purchasers receive the standalone package with the assessment methodology, input-output contracts, deterministic time-based calculation steps, worked examples covering on-time movements, borderline cases, and clear delay scenarios, checklists, and explicit limitation statements. It retrieves no live tracking data, authenticates no carrier contracts, guarantees no final charges, prevents no delays, and authorizes no payments; independent verification and human oversight remain essential.

### 2.62 Classification Evidence Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Classification Evidence Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/classification-evidence-reviewer) |

**Description:** Classification Evidence Reviewer is a deterministic AI agent skill for reviewing declared customs classification codes against supplied evidence: assessing classification candidates and exclusions, identifying evidence gaps, and supporting accountable trade compliance workflows. It serves senior engineers, AI architects, customs technology specialists, trade compliance teams, logistics software engineers, and enterprise risk teams needing a structured, evidence-driven way to review declared codes, separating documented evidence from unsupported classification decisions and keeping every review conservative and auditable. The skill accepts declared codes, candidate classifications, documented exclusions, and evidence-verification metadata, then produces structured findings identifying missing evidence, exclusion conflicts, authorization gaps, and cases that must abstain, replacing informal judgment with a transparent, offline process that labels insufficient evidence clearly and generates findings suitable for human review and internal audit. Purchasers receive the package with the review methodology, input-output contracts, deterministic assessment logic, a Python review engine using the standard library only, synthetic demonstration data, example assessment outputs, an automated test suite with execution report, and explicit limitations. It retrieves no official tariff schedules, generates no authoritative classifications, authenticates no evidence, performs no live lookups or automated ranking, and issues no legally binding decisions; verification by qualified customs professionals remains essential.

### 2.63 Engineering Quality Gate Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Engineering Quality Gate Auditor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/engineering-quality-gate-auditor) |

**Description:** Engineering Quality Gate Auditor is a deterministic AI agent skill for auditing engineering quality gates: assessing mandatory verification requirements, identifying missing or failed controls, and supporting evidence-driven software release assurance. It serves engineering teams managing release processes, CI/CD pipelines, and quality assurance — principal software engineers, DevOps and DevSecOps practitioners, platform engineering groups, release managers, and AI architects can use it to examine recorded quality-gate results against defined requirements and surface gaps before any release decision. The skill reviews supplied gate outcomes, mandatory verification lists, and execution evidence, identifying missing checks, failed verifications, phase-readiness shortfalls, and inconsistencies in the recorded results. Instead of accepting developer or automated completion claims at face value, teams obtain a transparent, reproducible review that highlights incomplete verification and keeps the separation between implementation, independent checking, and authorized release explicit. Purchasers receive the full standalone package: assessment methodology, input-output contracts, deterministic evaluation logic, structured finding formats, example scenarios illustrating complete and incomplete gate sets, and clear statements of what the skill will not do. The skill executes no external gates itself, authenticates no individual test results, guarantees no defect-free software, certifies no production readiness, and authorizes no release; comprehensive testing and authorized human approval remain necessary.

### 2.64 Statistical Calibration Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Statistical Calibration Auditor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/statistical-calibration-auditor) |

**Description:** Statistical Calibration Auditor is a specialized AI agent skill for statistical calibration assessment, conformal prediction review, empirical coverage evaluation, uncertainty analysis, and evidence-driven validation of predictive AI systems. Machine learning engineers, data scientists, AI research teams, and model-risk specialists who work with predictive systems use it to examine calibration quality and uncertainty estimates, and it gives AI architects, statistical modeling groups, and enterprise governance professionals a structured way to review supplied calibration data, empirical coverage figures, and configuration details without conflating model output with independently verified reliability. Supplied calibration records, conformal-prediction settings, and coverage observations are assessed for consistency, discrepancies, and gaps in the documented evidence, so teams can surface potential calibration weaknesses, document uncertainty more rigorously, and keep a visible separation between raw predictions, statistical confidence, and independently evaluated evidence. Purchasers receive the package containing the assessment methodology, input-output specifications, reproducible evaluation steps, example scenarios contrasting well-calibrated and weakly-supported cases, and precise statements of methodological limits. Assessment remains confined to supplied information: the skill guarantees no future accuracy, claims no universal coverage, authenticates no datasets itself, and does not remove the impact of distribution shift; independent scientific validation and human oversight remain necessary.

### 2.65 Independent Constraint Verifier

| | |
|---|---|
| **Listed as** | Alinme: *Independent Constraint Verifier* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/independent-constraint-verifier) |

**Description:** Independent Constraint Verifier is a deterministic AI agent skill for independently verifying candidate solutions against mathematical constraints: validating integer variable domains, detecting constraint violations, and supporting reproducible, evidence-driven optimization assurance. It serves optimization engineers, operations-research specialists, mathematical modeling teams, and AI architects who must verify candidate solutions independently of the original solver, keeping solution generation and solution verification architecturally separate in accountable workflows. The skill accepts candidate assignments together with explicitly defined integer domains and linear constraints, then checks domain membership, upper and lower bounds, constraint satisfaction, and assignment consistency using exact integer arithmetic, returning structured findings that identify any violations. Teams can thereby surface constraint violations a solver or generative system may have missed, reduce reliance on unverified outputs, and keep a reproducible record of the verification step. Purchasers receive the complete standalone skill containing the verification methodology, input-output contracts, deterministic logic, example scenarios contrasting valid and violating solutions, and explicit limitation statements. Verification stays within the supplied integer domains and linear constraints: the skill generates no optimal solutions, proves no global optimality, establishes no model infeasibility, and does not guarantee the model correctly represents real-world requirements; independent model validation and authorized human oversight remain essential.

### 2.66 Deterministic Calculation Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Deterministic Calculation Auditor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/deterministic-calculation-auditor) |

**Description:** Deterministic Calculation Auditor is a deterministic AI agent skill for auditing numerical calculations: validating arithmetic consistency, assessing financial totals, identifying quantitative discrepancies, and supporting reproducible, evidence-driven calculation assurance. Financial technology engineers, software quality assurance teams, data engineers, enterprise auditors, and AI architects use it to audit supplied calculation records independently of any generative model, and it is built for organizations wanting deterministic, reproducible checks instead of probabilistic language-model arithmetic. The skill accepts numerical records containing quantities, unit prices, weights, totals, and related fields, applying exact arithmetic and precision-aware logic to reconcile totals, confirm quantity-price consistency, detect discrepancies, and return structured findings. Teams can run every commercial invoice, logistics document, or AI-generated total through the same transparent process, surface arithmetic errors that would otherwise remain hidden, and keep an auditable record of the verification. Purchasers receive the standalone package: assessment methodology, input-output contracts, deterministic verification steps, examples contrasting correct and inconsistent calculations, checklists, and explicit statements of scope. Assessment stays inside the supplied numerical information: the skill authenticates no source documents, establishes no factual accuracy of input values, certifies no financial statements, and replaces no professional accounting or audit services; correct source data, independent verification, and authorized human oversight remain essential.

### 2.67 Risk & Control Intelligence

| | |
|---|---|
| **Listed as** | Alinme: *Risk & Control Intelligence* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/risk-control-intelligence) |

**Description:** Risk & Control Intelligence is a deterministic AI agent skill for structured risk assessment: likelihood and severity scoring, residual risk evaluation, control status review, and evidence-driven risk governance within enterprise AI and software engineering workflows. Risk management professionals, AI governance specialists, cybersecurity engineers, internal audit teams, enterprise software architects, and technology leaders who maintain formal risk registers use it to bring deterministic structure to the assessment of supplied risk and control records, obtaining consistent scoring, clear residual-risk evaluation, and an explicit flag when authorized human review or risk acceptance is required. The skill accepts structured entries containing likelihood scores, severity ratings, inherent and residual risk values, control-implementation status, review dates, and acceptance records, applying deterministic classification logic to identify expired reviews, incomplete control documentation, mismatches between residual exposure and recorded mitigations, and conditions requiring escalation; findings preserve the original evidence trail. Purchasers receive the package with the full assessment methodology, input-output contracts, reproducible classification steps, examples contrasting complete and deficient risk records, register-hygiene checklists, and precise limitation statements. The skill establishes no actual control effectiveness, eliminates no operational risks, authorizes no risk acceptance, certifies no regulatory compliance, and replaces no professional risk-management process; independent verification and human oversight remain essential.

### 2.68 Source Provenance Validator

| | |
|---|---|
| **Listed as** | Alinme: *Source Provenance Validator* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/source-provenance-validator) |

**Description:** Source Provenance Validator is a deterministic AI agent skill for validating source provenance metadata: assessing evidence classification, reviewing source verification status, identifying outdated records, and supporting accountable evidence-driven AI workflows. AI architects, knowledge engineers, RAG system developers, data-governance professionals, and AI assurance teams maintaining source registries apply it to examine the completeness and consistency of supplied provenance metadata, identifying documentation gaps before source material enters evidence-driven or retrieval-augmented workflows. The skill accepts structured source records containing publisher details, verification status, freshness indicators, evidence classification, licensing and redistribution metadata, and reference identifiers, checking consistency across these fields, flagging missing provenance elements, and returning structured findings that distinguish complete records from incomplete ones. Teams thereby surface incomplete provenance before it enters a knowledge base or RAG pipeline, keep evidence classifications consistent, and reduce the risk of relying on inadequately documented information. Purchasers receive the standalone package: validation methodology, input-output contracts, deterministic assessment steps, examples contrasting well-documented and deficient source entries, checklists, and explicit limitations. Validation is limited to supplied metadata: the skill authenticates no publishers, verifies no factual accuracy of external content, establishes no legal licensing rights, and guarantees no source reliability; independent source verification and human oversight remain essential.

### 2.69 Multi-Tenant Security Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Multi-Tenant Security Auditor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/multi-tenant-security-auditor) |

**Description:** Multi-Tenant Security Auditor is a deterministic AI security auditing skill for assessing tenant context, reviewing tenant isolation requirements, identifying potential cross-tenant access risks, and supporting evidence-driven security assurance in multi-tenant architectures. Cybersecurity engineers, SaaS platform architects, database engineers, cloud infrastructure teams, and AI governance professionals who design or review multi-tenant systems use it to examine supplied tenant-context information for isolation weaknesses, obtaining a structured, deterministic review of tenant-aware architectures before release or during internal security assurance. The skill accepts tenant context records, isolation requirements, database structure descriptions, and access-path metadata, checking consistency of tenant context, evaluating stated isolation controls, and identifying potential cross-tenant access risks, returning structured security findings. Teams thereby surface potential cross-tenant risks in architecture reviews, improve pre-release assurance records, and keep a reproducible trail of the assessment. Purchasers receive the package with the assessment methodology, input-output contracts, deterministic review logic, worked examples contrasting properly isolated and weakly isolated configurations, checklists, and explicit limitations. Assessment stays inside the supplied tenant-related information: the skill enforces no database isolation itself, does not validate every runtime access path, performs no comprehensive penetration testing, and guarantees no absence of cross-tenant vulnerabilities; independent security testing, database-level enforcement, and authorized human review remain essential.

### 2.70 Agent Containment Guard

| | |
|---|---|
| **Listed as** | Alinme: *Agent Containment Guard* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-containment-guard) |

**Description:** Agent Containment Guard is a deterministic AI agent safety and governance skill for auditing execution traces: assessing autonomy boundaries, detecting policy violations, reviewing kill-switch states, and identifying potentially unsafe agent behavior. AI architects, agentic AI developers, AI security and safety engineers, and multi-agent system engineers use it for a deterministic, offline review of autonomy boundaries and operational safety constraints before live deployment or during security assurance. The skill accepts execution traces containing action sequences, permission classifications, kill-switch states, tool-call patterns, and step counts. It detects unauthorized state transitions, identifies repetitive tool execution, checks step limits, flags excessive output and repeated verification failures, and returns structured containment findings. Teams surface potential safety-boundary violations, keep a reproducible audit trail, and support evidence-driven human oversight without live runtime controls. Purchasers receive the package: skill instructions, a standard-library Python containment audit engine, technical documentation, input and output specifications, synthetic demo data, example audit output, and an automated test suite with execution report. It is an offline trace-auditing tool, not a live runtime containment system: it enforces no OS isolation, sandboxes no execution, authenticates no approvals, activates no external kill switches, and guarantees no trace completeness; runtime enforcement and human oversight remain essential.

### 2.71 AI Governance Report Generator

| | |
|---|---|
| **Listed as** | Alinme: *AI Governance Report Generator* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/ai-governance-report-generator) |

**Description:** AI Governance Report Generator is a deterministic AI agent skill for generating structured AI governance reports: assessing control evidence coverage, identifying evidence gaps, and supporting transparent, auditable enterprise AI assurance workflows. AI governance specialists, AI assurance engineers, risk and compliance professionals, enterprise audit teams, and responsible-AI practitioners who must produce structured governance reports use it to organize supplied control evidence and identify documentation gaps, replacing ad-hoc summaries with consistent, evidence-driven reporting. The skill accepts control definitions together with the evidence records collected against them, mapping evidence to controls, assessing coverage, flagging missing documentation, and generating a structured governance assessment report that preserves the traceability of every finding. Teams thereby surface gaps in control evidence before an internal review or audit, keep reporting formats consistent across projects, and maintain an auditable trail from raw evidence to final assessment. Purchasers receive the standalone package with the reporting methodology, input-output contracts, deterministic assessment logic, examples contrasting complete and incomplete evidence sets, checklists, and explicit limitations. Reporting is based only on supplied evidence and control information: the skill does not authenticate evidence, establish actual control effectiveness, certify regulatory compliance, or replace professional legal and regulatory assessments; independent verification and authorized human review remain essential.

### 2.72 AI Cost & Token Governor

| | |
|---|---|
| **Listed as** | Alinme: *AI Cost & Token Governor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/ai-cost-token-governor) |

**Description:** AI Cost & Token Governor is a deterministic AI resource governance skill for assessing token consumption, computational budgets, model usage, tool calls, execution limits, and cost exposure within accountable agentic AI workflows. AI infrastructure engineers, FinOps specialists, platform engineering teams, and AI architects who must govern computational budgets use it to evaluate recorded token and resource consumption against defined operational limits, gaining structured visibility into agentic AI cost exposure before or after workflow execution. The skill accepts consumption records that include token counts, model-call volumes, tool-call counts, execution-step totals, and the configured thresholds that apply to them, assessing usage against those limits, identifying potential budget overruns, and returning structured governance findings. Teams thereby surface threshold breaches reproducibly, keep resource-governance records consistent across projects, and supply structured information for engineering and financial decision-making. Purchasers receive the standalone package with the assessment methodology, input-output contracts, deterministic evaluation logic, examples contrasting compliant and over-limit consumption patterns, checklists, and explicit limitations. Evaluation stays inside the supplied consumption records and limits: the skill monitors no live API billing, enforces no runtime spending limits, retrieves no current provider pricing, and guarantees no cost savings; accurate usage records, appropriate pricing information, and external runtime enforcement remain necessary.

### 2.73 Bilingual Document Intelligence

| | |
|---|---|
| **Listed as** | Alinme: *Bilingual Document Intelligence* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/bilingual-document-intelligence) |

**Description:** Bilingual Document Intelligence is an AI agent skill for Arabic-English document intelligence: bilingual evidence assessment, structured field comparison, numerical normalization, and cross-language inconsistency detection within auditable document workflows. Multilingual AI engineers, document intelligence specialists, international trade technology teams, and AI architects who process Arabic-English document workflows use it to compare supplied bilingual fields and detect inconsistencies, providing a deterministic check of structured evidence before bilingual information enters downstream decision processes. The skill accepts paired Arabic and English document fields together with supported normalization rules for numerical representations, compares the fields, applies the allowed normalizations, identifies cross-language inconsistencies, and returns structured, traceable findings. Teams thereby surface supported discrepancies in invoices or other structured records before the evidence is used further, keep assessment outcomes reproducible, and maintain a clear audit trail of what was compared. Purchasers receive the standalone package with the assessment methodology, input-output contracts, deterministic comparison logic, examples contrasting consistent and inconsistent bilingual records, checklists, and explicit limitations. Assessment is limited to the supported structured bilingual information supplied: the skill does not certify translation accuracy, authenticate source documents, establish full semantic equivalence, or replace professional translation services; independent verification and authorized human review remain essential.

### 2.74 Duplicate Document Shield

| | |
|---|---|
| **Listed as** | Alinme: *Duplicate Document Shield* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/duplicate-document-shield) |

**Description:** Duplicate Document Shield is an AI agent skill for duplicate document detection: document fingerprint comparison, near-duplicate assessment, and structured evidence review within document-intensive AI governance workflows. Document intelligence engineers, knowledge engineering specialists, data quality professionals, and AI assurance teams who manage evidence repositories use it to identify potentially redundant document records, providing a deterministic check for duplicates and near-duplicates before supplied documents are treated as independent evidence. The skill accepts document records together with their fingerprints and text content, compares fingerprints, assesses text similarity, detects near-duplicates, and returns structured findings that flag possible redundancy. Teams thereby surface repeated records before they enter an evidence-driven workflow or knowledge base, reduce the risk of treating the same information as multiple independent sources, and keep a reproducible trail of the similarity assessment. Purchasers receive the standalone package with the assessment methodology, input-output contracts, deterministic comparison logic, examples contrasting unique and redundant document sets, checklists, and explicit limitations. Similarity findings do not establish document identity, authenticity, ownership, or fraudulent intent: potential duplicates require contextual assessment and human review, and the skill is not a substitute for forensic document examination or enterprise-wide document management infrastructure.

### 2.75 Document Consistency Graph

| | |
|---|---|
| **Listed as** | Alinme: *Document Consistency Graph* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/document-consistency-graph) |

**Description:** Document Consistency Graph is a deterministic AI agent skill for cross-document fact comparison: structured consistency graph generation, conflicting information detection, and traceable evidence assessment across document-driven AI workflows. Knowledge engineers, document intelligence engineers, data quality professionals, and AI architects reconciling facts from multiple documents use it to build a consistency graph and surface conflicts, providing a deterministic, offline check of structured facts before they enter evidence-driven workflows. The skill accepts structured facts extracted from several documents with their relationships, builds a graph representation, compares numerical and textual values using exact decimal arithmetic, checks unit consistency, identifies conflicting values and incomplete evidence, and returns structured audit outcomes. Teams detect conflicting invoice or shipment values, incomplete evidence sets, and unit mismatches reproducibly, keeping a graph-based audit trail. Purchasers receive the package: skill instructions, a Python consistency audit engine, technical documentation, input and output specifications, synthetic demo data, example audit output, and an automated test suite with execution report. The skill compares only supplied structured facts: it extracts nothing from raw documents, authenticates no sources, and establishes no semantic equivalence between differently worded statements; a consistent result indicates agreement within the supplied data and implemented rules, not independent confirmation of factual accuracy.

### 2.76 Verifiable Control Certificate

| | |
|---|---|
| **Listed as** | Alinme: *Verifiable Control Certificate* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/verifiable-control-certificate) |

**Description:** Verifiable Control Certificate is a cryptographic AI assurance skill for verifying signed control certificates: checking certificate integrity through Ed25519 signatures and supporting auditable control verification within evidence-driven AI governance workflows. Security and assurance teams apply it to check cryptographic integrity before relying on recorded evidence; AI architects, AI security engineers, governance specialists, and enterprise auditors use it to confirm a supported certificate has not been modified within the supplied trust assumptions. The skill accepts control certificates together with their Ed25519 signatures and corresponding public keys, performing deterministic signature verification, detecting supported modifications, and returning structured verification outcomes. Teams obtain a reproducible integrity check they can show in audit preparation or governance reviews — a clear pass-or-fail result on certificate integrity without depending on external services. Purchasers receive the package: skill instructions, a Python certificate verification engine, technical documentation, an automated test suite, synthetic demo data, example verification output, and the test execution report. Successful verification establishes integrity only within the supported cryptographic scope and supplied trust assumptions: the skill does not establish signer identity, actual control effectiveness, legal certificate validity, or regulatory compliance; trusted public keys, independent evidence verification, and authorized human oversight remain essential.

### 2.77 Decision Replay Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Decision Replay Auditor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/decision-replay-auditor) |

**Description:** Decision Replay Auditor is a deterministic AI agent skill for auditing recorded AI decisions: verifying decision fingerprints, checking evidence hash consistency, and supporting reproducible, traceable AI governance workflows. It addresses the gap between a recorded decision and its record remaining consistent with the original state, giving AI architects designing traceable decision systems, agentic AI developers building workflows that retain decision records, AI governance specialists, AI assurance engineers, enterprise auditors, and technical investigation teams a dedicated integrity-verification component. Rather than relying on AI-generated narrative assessments, it applies reproducible verification logic to supported decision records and their associated evidence hashes: it evaluates decision fingerprints, checks evidence hash consistency, identifies supported record modifications, and produces structured audit outcomes; identical supported inputs produce consistent results, making repeated assessments comparable. It is used during testing to examine retained records, after workflow execution to investigate inconsistencies, and in post-decision investigations distinguishing record-integrity questions from decision-quality questions. It does not authenticate external evidence, establish factual accuracy, demonstrate the original decision was correct, or prove policy or regulatory satisfaction; hash consistency cannot establish authenticity when record and reference share an untrusted source. Trustworthy reference fingerprints, independent evidence validation, and authorized human review remain essential.

### 2.78 Cryptographic Evidence Passport

| | |
|---|---|
| **Listed as** | Alinme: *Cryptographic Evidence Passport* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/cryptographic-evidence-passport) |

**Description:** Cryptographic Evidence Passport is a cryptographic evidence verification skill for AI agents, combining Ed25519 digital signature verification, evidence hash integrity checks, and auditable evidence passport assessment within trustworthy AI governance workflows. Developed by Azimi Innovation Lab, it serves professionals building, securing, and evaluating evidence-driven AI systems — AI architects designing evidence-oriented architectures, AI security engineers implementing integrity verification, agentic AI developers with evidence-collecting workflows, cybersecurity and digital-evidence specialists, governance and assurance teams, and enterprise auditors seeking reproducible outcomes. It accepts supported evidence passports with signatures, public keys, and expected hash values, then applies two complementary mechanisms: Ed25519 signature verification assesses whether signed information is consistent with the supplied signature and public key, while cryptographic hash integrity assessment examines whether evidence remains consistent with its expected fingerprints. The distinction matters: a hash detects changes relative to a reference, a signature establishes verification against a key, and neither is an unconditional guarantee of authenticity or factual accuracy. It is applied before recorded evidence is accepted for technical review. It does not establish completeness of an external evidence chain, legal admissibility, formal certification, or regulatory compliance, and belongs inside a broader assurance architecture with independent evidence validation, governance procedures, and authorized human oversight.

### 2.79 Human Approval Gate

| | |
|---|---|
| **Listed as** | Alinme: *Human Approval Gate* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/human-approval-gate) |

**Description:** Human Approval Gate is a deterministic AI agent skill for reviewing human approval records, assessing authorization consistency, and supporting accountable human-in-the-loop governance before consequential AI actions. Its premise: an agent's ability to perform an action must never be confused with its authority to perform it. Developed by Azimi Innovation Lab, it serves AI architects designing systems in which automated reasoning stays subordinate to authorized human decisions, agentic AI developers evaluating workflows with approval requirements in multi-agent architectures, enterprise automation engineers designing consequential operations, and AI governance specialists examining approval records. Instead of treating the presence of an approval record as sufficient justification for proceeding, the skill performs a structured, deterministic assessment of whether the supplied approval information is consistent with the authorization requirements within the supported scope, informing subsequent human-controlled decisions rather than granting execution authority. It separates recommendation ability, approval-record assessment, and execution authority. It does not authenticate human identities, establish the trustworthiness of approval records, or enforce gates at runtime; organizations must maintain trustworthy approval records, independently established identities, clear authorization responsibilities, and technical enforcement mechanisms. Its central principle: AI may propose, analyze, and support decisions, while authority over consequential actions remains with the authorized human decision-maker.

### 2.80 Evidence-Grounded Decision Engine

| | |
|---|---|
| **Listed as** | Alinme: *Evidence-Grounded Decision Engine* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/evidence-grounded-decision-engine) |

**Description:** Evidence-Grounded Decision Engine is a deterministic AI agent skill for evidence-grounded decision evaluation: evidence quality assessment, rule-failure detection, calibration safeguards, and auditable outcomes within human-governed AI workflows. It answers what accountable architectures should do when evidence is incomplete, a verification is missing, a rule has failed, or support is insufficient: rather than generating another prediction, it determines whether supplied information satisfies the conditions for a positive decision at all. The engine assesses supplied evidence metadata, verification statuses, reported rule outcomes, and calibration information against implemented eligibility criteria, returning four outcomes — ALLOW (inputs satisfy the criteria within the supported scope, without permission to execute), HOLD (rule failures prevent a positive decision), ABSTAIN (evidence or validation is insufficient, explicitly representing the absence of an adequate basis), and ESCALATE (additional review or human intervention is required). These distinct states let surrounding workflows respond per their own governance requirements. It generates no new evidence, predicts no outcomes, and determines no factual truth. Purchasers receive a standalone, locally executable skill with reason codes. Its defining principle: a recommendation is not sufficient evidence of its own eligibility, eligibility is not authorization, and authorization must never be assumed from capability.

### 2.81 Evidence Grounding Validator

| | |
|---|---|
| **Listed as** | Alinme: *Evidence Grounding Validator* |
| **Category** | AI Agents |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/evidence-grounding-validator) · [Agensi](https://www.agensi.io/skills/evidence-grounding-validator) |

**Description:** Evidence Grounding Validator (Product ID S03) is a standalone AI agent skill providing deterministic textual validation for document-based information extraction in AI governance, RAG, and document intelligence workflows. It addresses the problem that a source reference alone does not demonstrate that the referenced text matches the extracted information: a reference may point to a missing document, an invalid text span, or a passage containing a different value. Rather than asking a language model for a subjective judgment, the validator applies defined checks to structured inputs and produces structured JSON findings. Operating on supplied source documents, extracted fields, and explicit evidence span references, it performs exact text-to-evidence matching, normalized textual comparison under documented rules (not semantic equivalence or unrestricted approximate matching), source document reference validation, evidence span boundary verification, detection of empty evidence spans and non-matching extracted values, and rejection of duplicate field identifiers. It serves engineering and assurance teams assessing whether extracted values satisfy documented text-matching controls, improving traceability and making incomplete validation states explicit before information is relied upon elsewhere. It preserves the boundaries between textual correspondence, semantic interpretation, and trustworthy real-world evidence, and does not replace contextual, factual, or provenance-based review.

### 2.82 Evidence Ledger Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Evidence Ledger Auditor* |
| **Category** | AI Agents |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/evidence-ledger-auditor) · [Agensi](https://www.agensi.io/skills/evidence-ledger-auditor) |

**Description:** Evidence Ledger Auditor (Product ID S02) is a standalone AI agent skill for deterministic, read-only inspection of supported EGCT SHA-256 evidence ledgers, helping engineering teams examine the cryptographic relationships, sequence continuity, and integrity references connecting records. A ledger can appear internally consistent while containing incomplete, altered, or incorrectly scoped evidence; the auditor identifies detectable inconsistencies and potential tampering without modifying the evidence or relying on probabilistic language-model judgments. It performs SHA-256 record integrity checks, hash-chain validation against the documented ledger format, sequence continuity checks identifying supported sequence gaps, duplicate record identifier detection, and tenant and case consistency checks on recorded scope information. Payload integrity verification checks supported payload hashes against their integrity references, with salted payload verification where the necessary material is available; it does not recover unavailable salts or establish the authenticity of supplied verification material. Merkle root computation and comparison, including against independently supplied references, add a further integrity measure. It serves professionals working with compatible evidence ledgers as a repeatable foundation for integrity assessment. It does not modify evidence, enforce tenant isolation, or make accept/reject/remediate decisions; those remain with authorized personnel, and the distinction between cryptographic consistency, evidence authenticity, and human judgment is preserved.

### 2.83 Public Claims Verifier

| | |
|---|---|
| **Listed as** | Alinme: *Public Claims Verifier* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/public-claims-verifier) |

**Description:** Public Claims Verifier is an instruction-based AI agent skill that checks what a product, platform, or vendor says in public against what its own interface, documentation, and defaults show, building a claim-to-evidence table that separates measured figures from estimates, flags badges shown before the state behind them, and rates each claim from Supported to Contradicted. Developed by Amin Azimi at Azimi Innovation Lab, it serves technology buyers examining product promises before purchase, AI and software architects evaluating platforms and providers (claims about model provenance, infrastructure ownership, hosting, and data handling), security and compliance reviewers applying it to trust pages and security documentation, and founders reviewing their own communications for wording that needs qualification. It establishes what the available material supports, where qualifications are necessary, and which questions remain unresolved, evaluating the relationship between public wording and observable product information without assuming intent. It is a communication and evidence review, not a technical security test or compliance audit: it does not inspect underlying infrastructure, establish where workloads execute, validate backend configurations, confirm certification status, establish actual service performance, or provide legal advice; its ratings describe the evidentiary relationship between claims and available material, not legal standing or trustworthiness.

### 2.84 Prompt Library Governance Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Prompt Library Governance Reviewer* |
| **Category** | Prompts |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/prompt-library-governance-reviewer) |

**Description:** Prompt Library Governance Reviewer is an instruction-based AI skill that reviews a prompt library or team prompt collection and turns it into governed assets, checking ownership, model compatibility, input trust, the read-versus-write boundary, injection exposure, fail-closed states, and evaluation evidence, then producing a gap table, a metadata template, and a five-phase roadmap. It serves individuals and teams maintaining prompt libraries, commercial prompt packs, internal playbooks, and shared collections: AI architects defining reusable prompt assets, prompt engineers maintaining collections, agentic system developers reviewing tool-adjacent instructions, engineering leads identifying naming and ownership gaps, governance specialists examining approval requirements and evidence standards, and creators of commercial collections planning clearer documentation. It establishes a visible assurance layer around existing prompt assets without sacrificing convenience, and it is not a prompt expansion tool: it does not assume longer instructions are safer, focusing instead on whether prompt assets have clear identities, compatibility information, input requirements, operational boundaries, and evaluation evidence. It examines the structure, metadata, and safety wording of supplied prompts; it does not establish that a prompt produces accurate, reliable, or safe outputs, certify security, or demonstrate injection resistance — actual behavior must be tested on a named model with relevant tools and conditions.

### 2.85 Plan-Then-Execute Architecture Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Plan-Then-Execute Architecture Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/plan-then-execute-architecture-reviewer) |

**Description:** Plan-Then-Execute Architecture Reviewer is an instruction-based AI skill examining agent execution architectures in which the model writes a typed plan once and a deterministic runtime executes it while keeping tool output opaque to the model by default. It helps engineers distinguish architectural advantages from unverified assumptions: plan schema and validation, how the runtime transfers values between steps, handles failures, applies policies, records execution evidence, and which paths still allow tool output to reach the model. It examines the actual design in the supplied materials rather than the label: a system described as plan-then-execute may still contain reactive paths, and if the evidence shows the design is reactive, the review says so, producing a loop map of where the model receives information and where the runtime acts. It serves AI engineers and agent architects designing structured runtimes, technical reviewers examining an existing runtime or proposal, and engineers comparing plan-and-execute designs with ReAct loops across model exposure, predictability, value integrity, and efficiency. It separates a strong architecture from production qualification: reviewing supplied code, descriptions, and records does not establish that every runtime behavior is safe, that injection is impossible, or that production requirements are met, and it certifies no security or compliance.

### 2.86 Coding Agent Field Evaluator

| | |
|---|---|
| **Listed as** | Alinme: *Coding Agent Field Evaluator* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/coding-agent-field-evaluator) |

**Description:** Coding Agent Field Evaluator is an instruction-based AI skill for structured, evidence-oriented evaluation of real software development experiences with AI coding agents, based on real projects instead of demos. It turns project histories, execution logs, development observations, and first-run failures into a balanced technical assessment separating agent quality from product and usage limits and from defects in the delivered project: a repository can look complete and come with a confident completion report yet fail to start, while a difficult startup does not necessarily mean the agent performed poorly. It checks self-reported completion against release evidence and turns the first run into problem cards and a controlled workflow, evaluating context continuity, scope management, verification, environment configuration, and deployment integration as separate dimensions rather than assigning a single label. It serves software engineers reviewing an AI-assisted build, technical leads examining how work was divided and whether acceptance criteria were verified, and founders preparing grounded accounts of usage limits, session continuity, and verification effort. It evaluates one supplied project account: it does not execute the project, reproduce tests, establish defect provenance, rank coding agents, or claim universal performance — the report is an engineering opinion grounded in the available material, not a certification.

### 2.87 Sponsored Research Critic

| | |
|---|---|
| **Listed as** | Alinme: *Sponsored Research Critic* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/sponsored-research-critic) |

**Description:** Sponsored Research Critic is an instruction-based AI skill for evaluating analyst reports, surveys, white papers, and vendor-sponsored research before decisions are built on them. It scores relevance, data richness, usability, and method transparency, separates findings from the sponsor's narrative, and turns them into governance, control, and evidence decisions. Its premise: sponsorship is a reason to examine a publication carefully, not dismiss it — a commissioned survey may contain valuable observations while presenting conclusions that extend beyond what its disclosed methodology can establish. It serves AI and enterprise architects assessing whether findings support architectural changes, security and compliance leads reviewing publications about preparedness or regulatory readiness, product and strategy teams examining whether market findings support priorities, and technical reviewers communicating strengths and limitations. The review begins with provenance — who commissioned, produced, and published it, and whether it is identified as sponsored — then assesses methodology, causal claims, and which implications the evidence supports. It reviews a document, not the market: it cannot establish whether a survey was conducted correctly or represents the wider population, verifies no operational controls, certifies no methodology, and provides no legal advice — regulatory and legal determinations belong to qualified counsel and the competent authority.

### 2.88 Evidence-Grounded RAG Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Evidence-Grounded RAG Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/evidence-grounded-rag-reviewer) |

**Description:** Evidence-Grounded RAG Reviewer is an instruction-based AI skill reviewing a RAG or knowledge-graph system for answers traceable to evidence, examining the entire retrieval and answer-generation chain rather than whether vector search returns relevant passages. It checks how documents enter the system, how original content is preserved, how searchable representations are produced, how access restrictions apply, how evidence is referenced, and how answer quality is evaluated — including chunking, hybrid search, reranking, tenant filtering before ranking, evidence spans bound to unchanged source bytes, supported/unsupported labels, faithfulness evaluation, and index rebuilds. It serves AI architects reviewing ingestion, storage, retrieval, authorization, evidence representation, and answer composition as one chain; RAG developers investigating pipeline, chunking, and retrieval weaknesses; document intelligence engineers assessing long documents, clauses, and tables; knowledge graph developers examining whether edges stay connected to evidence; and technical reviewers distinguishing documented intentions from demonstrated behavior. Verification boundaries are explicit: faithfulness to retrieved text does not establish that the source is factually correct, and an architecture review does not establish the measured quality of a deployed system — only an evaluation set on the actual system can. It reviews supplied designs and records, guarantees no accuracy, certifies no security, and validates no operational behavior.

### 2.89 Early-Stage AI Product Evaluator

| | |
|---|---|
| **Listed as** | Alinme: *Early-Stage AI Product Evaluator* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/early-stage-ai-product-evaluator) |

**Description:** Early-Stage AI Product Evaluator is an instruction-based AI skill for a structured, evidence-conscious review of an early-stage AI product, newsletter, media brand, or research startup. Its premise: a promising direction is not yet a defensible product. The review separates direction from proven market fit, checks positioning, retention evidence, and willingness to pay, then maps a path from content to a defensible data asset. It serves founders examining whether positioning and product direction form a coherent proposition, product advisors reviewing young specialist businesses, investors organizing preliminary screening questions (it replaces no financial due diligence and recommends no investment decision), and AI engineers assessing demonstrated technical depth, including attention to deployment costs, trade-offs, failure modes, data limitations, and security. The evaluation classifies the product into one of four stages — idea, early specialist product, growing product, or established reference — with supporting evidence stated, never assigned on ambitious language or polished presentation. Claims are labeled observed, reported, or inferred, and every recommendation identifies the asset it would create, a first step, an effort level, and its compounding path. It is constructive peer review, not dismissal of early work or prediction of commercial success.

### 2.90 Agent Standards Evidence Mapper

| | |
|---|---|
| **Listed as** | Alinme: *Agent Standards Evidence Mapper* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-standards-evidence-mapper) · [Agensi](https://www.agensi.io/skills/agent-standards-evidence-mapper) |

**Description:** Agent Standards Evidence Mapper is an instruction-based AI audit skill mapping the engineering evidence of an AI agent system to the sources auditors cite — EU AI Act, GDPR, NIST AI RMF, ISO/IEC 42001, and OWASP — building a crosswalk with evidence, a strength grade, and a named gap per row, flagging unsupported claims. Its premise: a list of familiar standards rarely answers a customer asking how an agent system addresses human oversight, logging, security, or data protection. Each crosswalk row separates the source reference in outline, the engineering interpretation of the concern it raises, and the evidence the system actually holds — a design document may describe an intended safeguard without showing it operates, and a log may demonstrate one event without establishing every requirement is satisfied. Evidence strength grades range from asserted to anchored. EU AI Act coverage addresses selected articles on logging, human oversight, accuracy and robustness, and deployer duties; GDPR coverage addresses erasure, data protection by design, and processing security. The product is instruction-only and requires a compatible AI agent. It is no compliance rating, legal determination, or independent confirmation of control effectiveness; the review depends on the material supplied.

### 2.91 Agent Limits and Degradation Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Agent Limits and Degradation Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-limits-and-degradation-reviewer) · [Agensi](https://www.agensi.io/skills/agent-limits-and-degradation-reviewer) |

**Description:** Agent Limits and Degradation Reviewer is an instruction-based audit skill for AI agents that call models, tools, and services in a loop. It reviews spend, volume, failure, and time limits, atomic reservation, durable breaker state, and named, labeled degraded modes, with a drill plan per limit. Its premise: an agent need not be compromised to become operationally expensive or unreliable — a legitimate workflow can repeatedly invoke a model, retry an unavailable service, or stay trapped in a planning loop, and the question is whether a configured limit remains effective under concurrency, failure, and restart, with evidence of the intervention preserved. The review organizes resource controls into four categories, treats limits as engineering controls rather than isolated configuration values, and distinguishes a configured threshold, an enforcing mechanism, and a record demonstrating it fired. It serves AI engineers, software architects, platform teams, reliability specialists, and technical reviewers preparing security reviews or audits where resource governance must be described accurately. Instruction-only: no scripts, no installs. It does not enforce spending caps, modify retry logic, persist breaker state, or monitor live infrastructure; it reviews supplied design and evidence, and is not legal advice, a certification, or a guarantee.

### 2.92 Agent Access and Data Auditor

| | |
|---|---|
| **Listed as** | Alinme: *Agent Access and Data Auditor* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-access-and-data-auditor) · [Agensi](https://www.agensi.io/skills/agent-access-and-data-auditor) |

**Description:** Agent Access and Data Auditor is an instruction-based audit skill for AI agents that hold credentials, read files, and write to stores. It checks what the agent can reach, whether secrets leak into records, and whether deletion is real, with store inventory, purge tests, and before-and-after counts. Its premise: an agent's security boundary is defined by what it can reach, what it can leave behind, and what the organization can demonstrate has been removed — a diagram may describe a restricted environment, but its strength depends on the implementation, configuration, and records behind it. The review examines tool allow-lists, filesystem restrictions, canonical path resolution, network scope, tenant boundaries, and denial records; write paths across logs, prompts, database rows, exports, error reports, and traces for secrets exposure; and erasure requests with purge tests and before-and-after counts, distinguishing observed conditions from inferred risks and treating missing evidence as a verification gap. Instruction-only: no scripts, no installs. It does not guarantee credentials were never exposed, that every store was discovered, or that erasure is complete; it is an engineering audit aid, not legal advice, penetration testing, or a certification — retention and personal-data determinations remain with the DPO and counsel.

### 2.93 Agent Change Governance Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Agent Change Governance Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-change-governance-reviewer) · [Agensi](https://www.agensi.io/skills/agent-change-governance-reviewer) |

**Description:** Agent Change Governance Reviewer is an instruction-based audit skill for AI agent systems that change over time. It reviews whether every agent has an owner and a recorded scope, whether prompt, policy, and model changes are approved and versioned, whether a regression set detects behavior change, and whether public claims match the evidence. Its premise: an agent does not remain the system originally reviewed — prompts are revised, models change, tools acquire capabilities, and owners move on, weakening the link between documented controls and deployed behavior. A system can have a register without every deployed agent in it, a release history without a documented prompt revision, a model change without regression assessment, an approved incident procedure never exercised, and public descriptions reflecting an earlier version. The skill compares deployed agents against the register, examines ownership currency and tool-list consistency, traces change and approval records, checks regression and incident-preparedness evidence, and separates observed findings from inferred concerns — missing documentation limits what can be established, not proving absence. Instruction-only: no scripts, no installs. It cannot establish deployment-inventory completeness, confirm approvals without evidence, execute behavioral tests, enforce release gates, or verify live incident response; it is not legal advice or a certification.

### 2.94 Agent Input Trust Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Agent Input Trust Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-input-trust-reviewer) · [Agensi](https://www.agensi.io/skills/agent-input-trust-reviewer) |

**Description:** Agent Input Trust Reviewer is an instruction-based audit skill for AI agent systems that read outside text. It reviews whether untrusted content is marked at entry, stays marked, is filtered with an honestly measured miss rate, is kept away from tools with side effects, and meets a human gate before action. Its premise: an agent need not receive a malicious instruction from its user to hit a security problem — instructions can appear in an email, retrieved document, web page, file name, or tool output. The question is whether external content can influence action beyond its intended authority. It examines four layers: provenance marking at entry (including indirect paths like tool responses and file names) that stays visible at later decision points; filtering with an honestly measured miss rate; separating consumers of outside text from components with side effects; and a human approval gate before action. A document can be relevant without being authorized to direct a task, and content passing a pattern filter is not automatically trustworthy. Instruction-only. It intercepts no traffic, sanitizes no inputs, enforces no tool permissions, and establishes no prompt-injection immunity; observed and inferred findings stay distinct, and proposed fixes require implementation and validation.

### 2.95 Agent Assurance Evidence Kit

| | |
|---|---|
| **Listed as** | Alinme: *Agent Assurance Evidence Kit* · Gumroad: *Agent Assurance Evidence Kit* |
| **Category** | Books |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-assurance-evidence-kit) · [Gumroad](https://azimilab.gumroad.com/l/zodrx) |

**Description:** Agent Assurance Evidence Kit is a 101-page technical guide with tested reference code, control cards, registers, checklists, and an auditor question bank, built to give agentic systems engineering evidence auditable under the EU AI Act, ISO/IEC 42001, and NIST AI RMF, grounded in a real reference system pinned to an exact commit. Its premise: an agent may have extensive controls and policies, but when a customer, auditor, or regulator asks how they operated, the decisive question is whether the organization can produce evidence another party can independently examine — a description of a control is not a record of its operation. The kit connects control design with evidence generation, storage, and independent verification, distinguishing a documented control, an implemented control, and one whose operation can be independently checked. It serves engineering leads, AI architects, security owners, and compliance professionals preparing customer assessments and translating governance expectations into engineering work. Python reference implementations (standard library only) cover hash-chain auditing, approval binding, erasure, taint tracking, and budget reservation, reported against edit, truncation, and corruption tests; they are reference code, not a runtime enforcement platform. The question bank supplies strong, weak, and red-flag answers. It is not legal advice and not a certification.

### 2.96 PageLM Architecture Evaluation

| | |
|---|---|
| **Listed as** | Alinme: *PageLM Architecture Evaluation* |
| **Category** | AI Agents |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/pagelm-architecture-evaluation) |

**Description:** PageLM Architecture Evaluation is a freely available specialized architecture evaluation of the open-source NotebookLM alternative PageLM, assessing its potential as a production-grade enterprise knowledge platform. It serves senior engineers and architects evaluating open-source knowledge systems for production deployment who need a clear view of what the project currently offers and what architectural work would move it from a student-facing document-to-interactive-learning tool into an enterprise knowledge intelligence platform. The assessment examines PageLM's present positioning and evaluates the concrete changes needed for multi-agent design, strict data-privacy boundaries, multimodal RAG capability, and a practical path that extracts organizational knowledge without external data leakage, distinguishing current utility from the controls, isolation layers, and governance mechanisms production use would demand. Readers receive the complete evaluation at no cost; its value is the explicit separation between existing student-oriented features and the engineering steps required for enterprise deployment, giving teams evidence-based criteria for deciding whether to adopt, extend, or replace the system. It records an architectural analysis of one open-source project: it certifies PageLM for no production environment, guarantees no compliance outcomes for suggested changes, and replaces no team's own security and privacy validation; recommendations remain subject to professional review under local constraints.

### 2.97 IBM Bob Technical Evaluation

| | |
|---|---|
| **Listed as** | Alinme: *IBM Bob Technical Evaluation* |
| **Category** | AI Agents |
| **Access** | Free |
| **Links** | [Alinme](https://www.alinme.com/marketplace/ibm-bob-technical-evaluation) |

**Description:** IBM Bob Technical Evaluation is a freely available, hands-on architecture and agent-system evaluation of IBM Bob based on a real multi-stage enterprise software project. It serves senior engineers and architects evaluating agent tools for production use who need evidence-based criteria for deciding whether and how to apply an engineering agent on sustained, multi-stage work. The assessment draws on a real enterprise project that reached production-candidate grade, examining agent performance across structured repository tasks, specification implementation, context continuity in long sessions, and the practical limits of state-rich development. Concrete observations cover backend, API, database, authentication, containerization, frontend, and integration layers, showing where continuity held and broke; agent behavior is separated from product and trial constraints, and the workflow conditions where the agent proved most effective are identified. Readers receive the complete evaluation at no cost; its value is the clear distinction between marketing claims and measured behavior on a real multi-package project, giving teams evidence-backed points to compare against their own constraints before adoption. It records observations from one real project: it certifies the agent for no environment, guarantees no identical results elsewhere, and replaces no team's own validation; findings remain subject to professional judgment and testing under local conditions.

### 2.98 Tool Contract Patterns for Production Agents

| | |
|---|---|
| **Listed as** | Alinme: *Tool Contract Patterns for Production Agents* · Gumroad: *Tool Contract Patterns for Production Agents* |
| **Category** | Online Courses |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/tool-contract-patterns-for-production-agents) · [Gumroad](https://azimilab.gumroad.com/l/gsekjq) |

**Description:** Tool Contract Patterns for Production Agents is a two-document engineering reference covering tool contract design patterns and operational governance for senior engineers building reliable agent systems. Its premise: a tool invocation is an engineering boundary at which assumptions, responsibilities, failure behavior, and operational expectations must become explicit — a contract sufficient in an isolated demonstration may become ambiguous when requests overlap, a dependency fails, or the system evolves. The first document examines contract design and implementation patterns through preconditions (when an invocation is appropriate), postconditions (expected results and completion obligations), failure modes, and retry behavior, with decision tables and examples drawn from the open-source aegis-agent project. The second extends into maintenance, monitoring, governance, and long-term operational durability — versioning, observability, and change control — providing material for creating new contracts and reviewing existing ones. The deliverable is written engineering documentation readers can inspect, discuss, and adapt. It executes no tools, enforces no runtime contracts, and certifies no production readiness; aegis-agent examples are contextual references whose applicability depends on the reader's architecture, and engineers remain responsible for selecting, adapting, and validating patterns under their own concurrency and failure conditions.

### 2.99 Agentic Systems Implementation Course Package

| | |
|---|---|
| **Listed as** | Alinme: *Agentic Systems Implementation Course Package* · Gumroad: *Agentic Systems Implementation Course Package* |
| **Category** | Online Courses |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agentic-systems-implementation-course-package) · [Gumroad](https://azimilab.gumroad.com/l/qzpafh) |

**Description:** Agentic Systems Implementation Course Package is a five-document senior-level engineering reference covering foundations, design, evaluation, tool contracts, and implementation roadmaps for production agent systems. It is designed for experienced practitioners needing a structured body of material connecting foundational concepts with system design, reliability engineering, governance, security, and implementation planning, rather than isolated recommendations or a prescribed universal architecture. The five documents: Organizational Mapping and Foundations of Agentic Systems (responsibility distribution, organizational context, shared vocabulary); the System Design Playbook (patterns and decision frameworks, and when operational constraints make a pattern inappropriate); Evaluation, Debugging and Reliability Engineering; Tool Contracts, Governance and Security; and an Implementation Roadmap and Decision Frameworks. Its premise: the hard part of building an agentic system is not making an agent respond, but keeping an engineering approach coherent when architecture, responsibilities, evaluation requirements, tool boundaries, and operational constraints are considered together. The collection provides frameworks engineers adapt to their own circumstances. It is written documentation: it executes no agents, enforces no runtime controls, and certifies no production readiness; it is no substitute for system-specific architecture review, security assessment, testing, or operational validation, and responsibility for decisions and acceptance criteria remains with the applying engineers.

### 2.100 Agentic System Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Agentic System Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agentic-system-reviewer) |

**Description:** Agentic System Reviewer is a principal-level review skill for agentic systems, multi-agent workflows, tool contracts, and reliability designs, used by senior engineers and architects who require structured, evidence-backed findings. An agent architecture, tool-use design, or reliability plan is submitted for review, and the skill inspects system boundaries, tool selection and contracts, state management, failure modes, human gates, and governance arrangements. It returns only severity-ranked findings — Critical, High, Medium, or Low — each stating the evidence, the impact, and the required fix, and closes with an unambiguous verdict of PASS, CONDITIONAL, or FAIL; there is no praise or filler. Purchasers receive the skill that conducts this examination and produces the ranked findings plus the final verdict, giving teams a focused audit trail that highlights concrete deficiencies in boundaries, contracts, or failure handling before any production deployment discussion; the output can be used directly in architecture reviews or reliability assessments. The skill evaluates the design information it is given: it does not implement the system, execute workflows, or certify production readiness, and the verdict and required fixes remain subject to further engineering judgment and validation.

### 2.101 Senior Code Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Senior Code Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/senior-code-reviewer) · [Agensi](https://www.agensi.io/skills/senior-code-reviewer) |

**Description:** Senior Code Reviewer is a principal-level code review skill producing severity-ranked findings on concurrency, security, resource bounds, failure semantics, and maintainability at ten-times scale. Senior engineers who need structured, evidence-backed findings rather than narrative feedback apply it to pull-request reviews, security audits, or principal-level critique of production code; it runs a rigorous checklist examining concurrency under load, security boundaries, resource bounds, failure semantics, and maintainability at 10x scale. Every finding is severity-ranked and includes the supporting evidence, the impact, and the required fix, and the review ends with an unambiguous verdict of PASS, CONDITIONAL, or FAIL with no praise or filler. Purchasers receive the skill that performs this examination and returns the ranked findings together with the final verdict — a concise, inspectable critique that keeps attention on concrete defects and required changes, usable directly in review discussions or audit records without extracting signal from commentary. The skill analyzes the code and context it is given: it does not modify the codebase, execute tests, or certify that a PASS verdict equals production readiness; findings and verdict remain subject to the reviewing engineer's judgment and additional validation.

### 2.102 Agentic System Design Playbook

| | |
|---|---|
| **Listed as** | Alinme: *Agentic System Design Playbook* · Gumroad: *Agentic System Design Playbook* |
| **Category** | AI Agents |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agentic-system-design-playbook) · [Gumroad](https://azimilab.gumroad.com/l/bevmkx) |

**Description:** Agentic System Design Playbook is a senior-level playbook for designing, evaluating, and debugging production agent systems, with patterns, checklists, and decision frameworks. It serves senior and principal engineers who have already shipped production agent systems or are designing them, as a working reference for architecture reviews, design decisions, and operational readiness. The playbook supplies a structured framework covering organizational mapping of agent responsibilities, design patterns for multi-agent workflows, tool contracts, evaluation protocols, reliability engineering, and decision frameworks for production trade-offs; each section contains checklists, explanations of why and how the patterns apply, and concrete examples drawn from real system constraints. Purchasers receive the full playbook document organized for direct use during design and review sessions. The practical outcome is a shared senior-level vocabulary and set of checklists teams apply when mapping responsibilities, defining tool boundaries, or weighing reliability against other constraints, supporting consistent decision-making rather than ad-hoc discussion. It is documentation for engineering reference: it executes no agents, enforces no runtime behavior, and certifies no production readiness; engineers are expected to adapt the frameworks to their own systems and validate results under their operational conditions.

### 2.103 Agentic Workflow Builder

| | |
|---|---|
| **Listed as** | Alinme: *Agentic Workflow Builder* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agentic-workflow-builder) · [Agensi](https://www.agensi.io/skills/production-workflow-builder) |

**Description:** Agentic Workflow Builder is a production-grade skill for designing multi-step agent workflows with explicit state machines, tool contracts, human gates, and failure semantics. Senior engineers and architects who need explicit, reviewable specifications before implementation begins use it to define multi-step agentic workflows, receiving a structured design that includes system boundaries, named states with transitions and invariants, per-tool preconditions and postconditions, retry and timeout behavior, partial-failure handling, observability requirements, resource bounds, human-in-the-loop gates, and termination conditions. The output is design documentation only — no filler and no code. Purchasers receive the skill that generates these structured workflow specifications for new agent systems, tool-use loops, or multi-agent processes, giving teams a clear, inspectable blueprint that keeps failure semantics, tool contracts, and human gates visible from the start and reducing ambiguity when later implementation or review occurs; the design can be examined, revised, and approved before any code is written. The skill creates the specification from the requirements it is given: it does not generate executable code, deploy workflows, or certify that an implemented system will behave as designed — final validation remains the responsibility of the engineering team.

### 2.104 Senior AI Prompt Systems for Engineers — 1000 Prompts

| | |
|---|---|
| **Listed as** | Alinme: *Senior AI Prompt Systems for Engineers — 1000 Prompts* · Gumroad: *Senior AI Prompt Systems for Engineers* |
| **Category** | Prompts |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/senior-ai-prompt-systems-for-engineers-1000-prompts) · [Gumroad](https://azimilab.gumroad.com/l/hvwmjr) |

**Description:** Senior AI Prompt Systems for Engineers — 1000 Prompts is a collection of one thousand production-grade prompts for senior engineers, covering agent design, tool use, evaluation, reliability, security, and operational workflows. Principal-level software and ML platform engineers who design, build, and operate production AI systems draw on this working collection, which addresses agent design, multi-step workflows, tool-use loops, evaluation and debugging, reliability engineering, security and governance, deployment constraints, and operational decision-making. Every prompt is written with explicit state, failure modes, resource bounds, and human gates where required, so it can be adapted directly for production testing. Purchasers receive the full document containing the thousand prompts, organized as a reference for designing new agent systems, reviewing existing architectures, or standardizing prompt practices. The practical benefit is a ready source of principal-grade patterns that reduce the time spent drafting foundational prompts and keep failure handling and human oversight visible; engineers select, adapt, and test individual prompts against their own systems instead of starting from generic templates. It is a documentation reference: it executes no agents, enforces no runtime behavior, and certifies no system — users remain responsible for adapting prompts to their environment and validating results under their own operational constraints.

### 2.105 Reliability & Failure Semantics Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Reliability & Failure Semantics Reviewer* |
| **Category** | Skills |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/reliability-failure-semantics-reviewer) · [Agensi](https://www.agensi.io/skills/reliability-failure-semantics-reviewer) |

**Description:** Reliability & Failure Semantics Reviewer is a senior principal-level skill for reviewing AI agent system reliability, failure modes, recovery design, and operational resilience, outputting severity-ranked findings only. Senior engineers and architects who design, review, or operate production agent systems use it to run a focused reliability examination: it inspects system boundaries, partial-failure behavior, retry and backoff logic, timeout handling, state consistency, recovery paths, resource bounds, observability, concurrency, and LLM-specific failure modes. The skill returns only severity-ranked findings — Critical, High, Medium, or Low — each accompanied by evidence, an impact statement, and the required fix, and closes with an unambiguous verdict of PASS, CONDITIONAL, or FAIL, containing no praise or filler. Purchasers receive the complete skill that performs this structured examination and produces the ranked findings and final verdict — a concise, evidence-based reliability assessment applicable before deployment, during incident review, or when evaluating an existing agent architecture, giving teams issues ordered by severity rather than narrative commentary. The skill examines the system information it is given and reports findings: it does not modify code, execute the target system, or certify production readiness; the verdict and required fixes remain subject to the reviewing engineer's judgment and further validation.

### 2.106 Production Agent Systems Engineering Package

| | |
|---|---|
| **Listed as** | Alinme: *Production Agent Systems Engineering Package* · Gumroad: *Production Agent Systems: 7-Document Engineering Package* |
| **Category** | AI Agents |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/production-agent-systems-engineering-package) · [Gumroad](https://azimilab.gumroad.com/l/mbdbk) |

**Description:** Production Agent Systems Engineering Package is a seven-document senior-level reference covering foundations, tooling contracts, evaluation, reliability, security, deployment, and implementation of production AI agents, with concrete patterns from the open-source aegis-agent project. Teams building or reviewing production-grade AI agent systems receive seven dense documents covering the full lifecycle from foundational design through deployment and cost control, each written with decision tables, checklists, protocols, failure modes, and concrete patterns: Foundations of Production Agents, Tooling and Integration Contracts, Evaluation and Observability, Reliability and Failure Semantics, Security and Governance, Deployment and Cost Control, and an Implementation Playbook. Every claim about real system behavior is traced to specific files and observed behaviors in the aegis-agent repository, so readers can verify the source material directly, and the sourcing keeps the distinction between documented repository behavior and any extension clear. The material supports design reviews, architecture decisions, and operational planning with ready-to-adapt patterns rather than abstract advice. It is documentation for engineering use: it executes no agents, certifies no production readiness, and replaces no project-specific validation; readers are expected to examine the referenced repository and apply professional judgment when adapting the patterns.

### 2.107 Agent Evidence Control Card Writer

| | |
|---|---|
| **Listed as** | No public listing link is published for this skill |
| **Companion to** | [Agent Assurance Evidence Kit](#15-agent-assurance-evidence-kit) |

**Is:** A skill that writes a one-page evidence control card for a single control in an AI agent system (an approval gate, a log, a limit, a redaction rule, an erasure routine or a kill switch). The card links the control to the record it emits, the strength grade of that record and a check an outside reviewer can run to verify it. Statements are labeled observed, documented or assumed.

**Is not:** Legal advice, a certification, or a determination of compliance with any law or standard.

### 2.108 Agent Human Oversight Auditor

| | |
|---|---|
| **Listed as** | No public listing link is published for this skill |
| **Companion to** | [Agent Assurance Evidence Kit](#15-agent-assurance-evidence-kit) |

**Is:** An audit of the human approval and oversight mechanism of an agent that proposes actions and a person approves them. It checks whether approvals are bound to exact content, to a named approver and to a time limit, whether every execution path passes the gate, whether rubber-stamping can be measured, and whether the system can be stopped.

**Is not:** Legal advice or a certification. Its rubber-stamping measures are behavioral signals, not proof of awareness.

### Free Listings

Portfolio systems also listed on Alinme at no charge. Each links to its case in this repository, where the evidence-based status is defined.

| Alinme listing | Portfolio case | Access |
|----------------|----------------|--------|
| [End-to-End AI Engineering Portfolio](https://www.alinme.com/marketplace/end-to-end-ai-engineering-portfolio) | This repository | Free |
| [Aegis Agent – Autonomous Digital Twin & AI System Architecture](https://www.alinme.com/marketplace/aegis-agent-autonomous-digital-twin-ai-system-architecture) | [02 Aegis Agent](./cases/02-aegis-agent/) | Free |
| [Ailora – System Qualification Record (Candidate)](https://www.alinme.com/marketplace/ailora-system-qualification-record-candidate) | [01 AILORA](./cases/01-ailora/) | Free |
| [Enterprise Supply Chain Optimization & AI Platform (IBM Bob Challenge 2026)](https://www.alinme.com/marketplace/enterprise-supply-chain-optimization-ai-platform-ibm-bob-challenge-2026) | [03 IBM Supply Chain](./cases/03-supply-chain-challenge-ibm-2026/) | Free |
| [AlinaMatrix Enterprise](https://www.alinme.com/marketplace/alinamatrix-enterprise) | [04 AlinaMatrix Enterprise](./cases/04-alina-matrix-enterprise/) | Free |
| [Kian Trading Intelligence](https://www.alinme.com/marketplace/kian-trading-intelligence) | [05 Kian Trading Intelligence](./cases/05-kian-trading-intelligence/) | Free |

Where a platform listing describes a system in different terms, the status stated in the corresponding case file governs. This portfolio describes a system as production-ready only when implementation, tests, deployment, security and operational evidence exist.

---

## Library: Gumroad

Documents authored for senior and principal engineers who design, review or operate production AI agent systems. Documents are reference material: decision tables, checklists, protocols, failure modes and patterns.

| # | Publication | Form | Listed on |
|---|-------------|------|-----------|
| 1.1 | [Production Agent Systems Engineering Package](#11-production-agent-systems-engineering-package) | 7 documents | Alinme · Gumroad |
| 1.2 | [Agentic Systems Implementation Course Package](#12-agentic-systems-implementation-course-package) | 5 documents | Alinme · Gumroad |
| 1.3 | [Agentic System Design Playbook](#13-agentic-system-design-playbook) | 101-page playbook | Alinme · Gumroad |
| 1.4 | [Tool Contract Patterns for Production Agents](#14-tool-contract-patterns-for-production-agents) | 2 documents | Alinme · Gumroad |
| 1.5 | [Agent Assurance Evidence Kit](#15-agent-assurance-evidence-kit) | 101-page guide with reference code | Alinme · Gumroad |
| 1.6 | [Senior AI Prompt Systems for Engineers — 1000 Prompts](#16-senior-ai-prompt-systems-for-engineers--1000-prompts) | 1,000 prompts, 113 pages | Alinme · Gumroad |

### 1.1 Production Agent Systems Engineering Package

| | |
|---|---|
| **Listed as** | Alinme: *Production Agent Systems Engineering Package* · Gumroad: *Production Agent Systems: 7-Document Engineering Package* |
| **Form** | Seven documents |
| **Audience** | Senior and principal engineers, and teams building or reviewing production-grade agent systems |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/production-agent-systems-engineering-package) · [Gumroad](https://azimilab.gumroad.com/l/mbdbk) |
| **Related case** | [Aegis Agent](./cases/02-aegis-agent/) |

**Documents:** Foundations of Production Agents · Tooling and Integration Contracts · Evaluation and Observability · Reliability and Failure Semantics · Security and Governance · Deployment and Cost Control · Implementation Playbook.

**Is:** A seven-document engineering reference for designing, evaluating, securing and operating production AI agent systems. Each document carries decision tables, checklists, protocols, failure modes and concrete patterns. The listing states that claims about real systems are tied to specific files and behavior in the open-source aegis-agent repository.

**Is not:** A software product or runnable framework. Not a certification, compliance attestation or legal advice. Not published in this repository.

### 1.2 Agentic Systems Implementation Course Package

| | |
|---|---|
| **Listed as** | Alinme: *Agentic Systems Implementation Course Package* · Gumroad: *Agentic Systems Implementation Course Package* |
| **Form** | Five documents, self-paced |
| **Audience** | Senior and principal engineers who must build and maintain agent systems under real-world constraints |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agentic-systems-implementation-course-package) · [Gumroad](https://azimilab.gumroad.com/l/qzpafh) |

**Documents:** Foundations of Agentic Systems & Organizational Mapping · Agentic System Design Playbook · Evaluation, Debugging & Reliability Engineering · Tool Contracts, Governance & Security · Implementation Roadmap & Decision Frameworks.

**Is:** A production-focused course package covering how to map organizational work to agent boundaries, design reliable tool interfaces, test non-deterministic systems, limit failure impact and move to production against defined readiness criteria. Sections reference a real local-first, approval-gated agent system.

**Is not:** Introductory tutorial material. Not software. Not a certification. Not published in this repository.

### 1.3 Agentic System Design Playbook

| | |
|---|---|
| **Listed as** | Alinme: *Agentic System Design Playbook* · Gumroad: *Agentic System Design Playbook* |
| **Form** | 101-page guide (as stated on the Gumroad listing); also a component of [1.2](#12-agentic-systems-implementation-course-package) |
| **Audience** | Senior and principal engineers who have shipped or are designing production agent systems |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agentic-system-design-playbook) · [Gumroad](https://azimilab.gumroad.com/l/bevmkx) |

**Is:** A senior-level framework for designing, evaluating and debugging production agent systems: failure patterns in agent systems, tool contract designs, evaluation protocols, step-by-step diagnostic sequences and decision frameworks, with measurable checklists, detection signals and trade-off analyses. Intended as a working reference for architecture reviews and operational readiness, for engineers who have already shipped agent systems.

**Is not:** A framework, library or code package. Not a certification. Not published in this repository.

### 1.4 Tool Contract Patterns for Production Agents

| | |
|---|---|
| **Listed as** | Alinme: *Tool Contract Patterns for Production Agents* · Gumroad: *Tool Contract Patterns for Production Agents* |
| **Form** | Two documents |
| **Audience** | Senior and principal engineers who design, implement and govern tool contracts in agent systems |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/tool-contract-patterns-for-production-agents) · [Gumroad](https://azimilab.gumroad.com/l/gsekjq) |
| **Related case** | [Aegis Agent](./cases/02-aegis-agent/) |

**Documents:** Tool Contract Design Patterns (preconditions, postconditions, failure modes, retry behavior, with examples from the open-source aegis-agent project) · Operational Tool Governance (checklists and protocols for maintaining, monitoring and evolving contracts in production: versioning, observability, change control).

**Is:** A two-document guide with decision tables, the reasoning behind each pattern, and references to real code paths.

**Is not:** A tool library or contract-validation software. Not a certification. Not published in this repository.

### 1.5 Agent Assurance Evidence Kit

| | |
|---|---|
| **Listed as** | Alinme: *Agent Assurance Evidence Kit* · Gumroad: *Agent Assurance Evidence Kit* |
| **Form** | 101-page PDF guide, A4, English, version 1.0.0 (November 2026); 45 tables and 7 figures; tested Python reference code (standard library only) |
| **Audience** | Engineering leads, architects, and security or compliance owners who need to show an auditor, customer or regulator how an agentic system is controlled |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agent-assurance-evidence-kit) · [Gumroad](https://azimilab.gumroad.com/l/zodrx) |
| **Companion skills** | [Agent Evidence Control Card Writer](#2107-agent-evidence-control-card-writer) · [Agent Audit Trail Reviewer](#34-agent-audit-trail-reviewer) · [Agent Human Oversight Auditor](#2108-agent-human-oversight-auditor) · [Agent Auditor Question Bank](#317-agent-auditor-question-bank) |

**Contents:** Regulatory and standards landscape with edition and date tracking · evidence model with a control-card template · evidence guidance for human oversight, audit trail, access and credentials, input trust and resource limits · agent inventory and authority register templates · an auditor question bank in seven families · release, review and incident checklists, drill protocols and an evidence pack index · glossary and source list · ten evidence gaps found in the reference system, ranked by risk and effort.

**Is:** An engineering guide that maps evidence expectations of the EU AI Act, ISO/IEC 42001 and the NIST AI RMF to controls, records and checks that engineers can build and outside reviewers can verify. Each control is structured as a chain of control, evidence generator, evidence store and independent verifier, and each record is rated on a five-step strength scale. It is tied to an open-source reference system pinned to a specific commit.

**Is not:** Legal advice. Not a certification and not a compliance attestation against any law or standard. Not published in this repository.

### 1.6 Senior AI Prompt Systems for Engineers — 1000 Prompts

| | |
|---|---|
| **Listed as** | Alinme: *Senior AI Prompt Systems for Engineers — 1000 Prompts* · Gumroad: *Senior AI Prompt Systems for Engineers* |
| **Form** | 1,000 prompts; 113 pages (as stated on the Gumroad listing) |
| **Audience** | Senior software and ML platform engineers responsible for systems in production |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/senior-ai-prompt-systems-for-engineers-1000-prompts) · [Gumroad](https://azimilab.gumroad.com/l/hvwmjr) |

**Is:** A collection of senior-level prompts designed as decision tools for architecture reviews, security post-mortems, cost-optimization discussions and multi-agent design sessions. Prompts cover agent design, multi-step workflows, tool-use loops, evaluation and debugging, reliability, security and governance, and deployment constraints, and specify state, failure modes, resource bounds and human gates where needed.

**Is not:** Software or an automation product. Not an introductory prompt-writing course; it assumes engineers who already run production systems. Not published in this repository.

---

## Library: Agensi

The Agensi library indexes the agent skills listed on Agensi. Every listing page was opened and read on 2026-12-18; all seventeen entries 3.1–3.17 carry descriptions with explicit Is / Is not boundaries. Skills are used through a compatible AI agent connected to the Agensi MCP; the listing pages remain the authoritative source for availability, terms and current prices.

### 3.1 Senior Code Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Senior Code Reviewer* · Agensi: *senior code reviewer* |
| **Audience** | Senior engineers who need structured review output for pull requests, security audits or critiques of production code |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/senior-code-reviewer) · [Agensi](https://www.agensi.io/skills/senior-code-reviewer) |

**Description:** Senior Code Reviewer is a principal-level code review skill that turns a hard review task into a repeatable procedure with a fixed report format, producing structured, evidence-backed findings instead of narrative feedback. It serves senior engineers who need structured review output for pull requests, security audits, or principal-level critique of production code. The skill examines concurrency under load, security boundaries, resource bounds, failure semantics, and maintainability at ten-times scale, and accepts source code, pull-request diffs, or architecture documents as text. Every finding is severity-ranked — Critical, High, Medium, or Low — and states the supporting evidence, the impact, and the required fix; the review closes with an unambiguous verdict of PASS, CONDITIONAL, or FAIL, with no praise or filler. The result is a concise, inspectable critique that keeps attention on concrete defects and required changes, usable directly in review discussions or audit records without extracting signal from commentary. It is not a linting or style tool: it invents no metrics or line numbers and gives no general advice outside evidenced findings. It does not modify the codebase, execute tests, or certify production readiness; the verdict remains subject to the reviewing engineer's judgment and further validation.

### 3.2 Reliability & Failure Semantics Reviewer

| | |
|---|---|
| **Listed as** | Alinme: *Reliability & Failure Semantics Reviewer* · Agensi: *Reliability Failure Semantics Reviewer* |
| **Audience** | Senior engineers and architects who design, review or operate production agent systems |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/reliability-failure-semantics-reviewer) · [Agensi](https://www.agensi.io/skills/reliability-failure-semantics-reviewer) |

**Description:** Reliability & Failure Semantics Reviewer is a senior principal-level review skill for AI agent system reliability, failure modes, recovery design, and operational resilience. It serves senior engineers and architects who design, review, or operate production agent systems, and it is framework-agnostic: usable before deployment, during incident review, or when evaluating an existing architecture. The review inspects system boundaries, state handling, tool failure modes, retry and backoff behavior, timeout handling, recovery paths, resource bounds, failure observability, concurrency, and LLM-specific failure modes. It returns only severity-ranked findings — Critical, High, Medium, or Low — each accompanied by evidence, an impact statement, and the required fix, and closes with an unambiguous verdict of PASS, CONDITIONAL, or FAIL, containing no praise or filler and giving teams issues ordered by severity rather than narrative commentary. It is not a live testing or monitoring tool: it works from a detailed description of the system's architecture or code, and it does not recommend new tools or frameworks. It does not modify code, execute the target system, or certify production readiness; the verdict and required fixes remain subject to the reviewing engineer's judgment and further validation.

### 3.3 Agentic Workflow Builder

| | |
|---|---|
| **Listed as** | Alinme: *Agentic Workflow Builder* · Agensi: *Production Workflow Builder* |
| **Audience** | Senior engineers and architects who need explicit, reviewable workflow specifications |
| **Access** | Paid |
| **Links** | [Alinme](https://www.alinme.com/marketplace/agentic-workflow-builder) · [Agensi](https://www.agensi.io/skills/production-workflow-builder) |

**Description:** Agentic Workflow Builder is a production-grade design skill for specifying multi-step agent workflows with explicit state machines, tool contracts, human gates, and failure semantics, used before implementation begins. It serves senior engineers and architects who need explicit, reviewable specifications rather than informal plans. The skill produces a structured design covering system boundaries; named states with transitions and invariants; per-tool preconditions and postconditions; retry and timeout behavior; partial-failure handling; human-in-the-loop gates; termination conditions; observability requirements; and resource bounds. It is framework-agnostic: the output is a workflow specification teams can examine, revise, and approve before any code is written, keeping failure semantics, tool contracts, and human gates visible from the start and reducing ambiguity when later implementation or review occurs. It needs the list of tools the workflow will use, and it works from the requirements it is given. It is not a code generator: its output is structured design documentation only — no filler and no code. It does not generate executable code, deploy workflows, or certify that an implemented system will behave as designed; final implementation and validation remain the responsibility of the engineering team.

### 3.4 Agent Audit Trail Reviewer

| | |
|---|---|
| **Listed as** | Agensi: *Agent Audit Trail Reviewer* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/agent-audit-trail-reviewer) |
| **Companion to** | [Agent Assurance Evidence Kit](#15-agent-assurance-evidence-kit) |

**Description:** Agent Audit Trail Reviewer is a review skill for the audit logs, receipts, and event records of an AI agent system, produced as a companion to the Agent Assurance Evidence Kit. It serves engineering leads, security owners, and auditors who must show whether an agent's recorded history can support an audit, a customer assessment, or a security review. Each supplied log is graded from 0 to 4 and checked for coverage, ordering, tamper evidence, damage handling, truncation detection, and correlation across restarts. The review produces a log inventory, a coverage matrix of execution paths, ranked findings with fixes and effort estimates, and verifier tests an outside reviewer can run, giving teams an evidence-based view of what their records actually demonstrate. The skill works from the logs, schemas, code, or architecture descriptions supplied in the session, and its findings stay within that material. It is not legal advice or a certification: it cannot verify physical storage security, and it establishes no compliance with any law or standard. Independent verification and authorized human oversight of the underlying records remain essential.

### 3.5 Azimi Enterprise AI Intelligence & Assurance Suite

| | |
|---|---|
| **Listed as** | Agensi: *Azimi Enterprise AI Intelligence & Assurance Suite* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/azimi-enterprise-ai-intelligence-assurance-suite) |

**Description:** The Azimi Enterprise AI Intelligence & Assurance Suite is a commercial AI agent skill portfolio of 31 independently usable skills, by Azimi Innovation Lab, supporting evidence-grounded enterprise intelligence, engineering verification, operational governance, financial transparency, and human-controlled decision-making. It is designed for AI architects and engineering leaders, enterprise AI teams, governance and assurance professionals, platform and security teams, risk and audit departments, financial controllers, and trade, customs, and logistics organizations. The skills span three domains: Evidence & Decision Assurance (S01–S10) covers the decision engine, ledger auditor, grounding validator, approval gate, evidence passport, decision replay, control certificate, document consistency, duplicate shield, and bilingual intelligence; AI Governance & Engineering Assurance (S11–S20) covers cost and token governance, governance reporting, containment, multi-tenant security, provenance, risk controls, calculation and constraint verification, calibration, and quality gates; Global Trade & Logistics Intelligence (S21–S31) covers classification evidence, free-time and cost, regulation shock and radar, logistics charges, sanctions screening, credentials, customs valuation, bonded transit, freight invoices, and landed cost. Purchasers receive one organized package with the 31 skills, documentation, and commercial terms. It provides evidence reviews and flags for human attention — never legal advice or automatic clearance — and authorizes no autonomous deployment, transaction, customs release, or consequential execution.

### 3.6 Azimi Global Trade & Logistics Intelligence Suite

| | |
|---|---|
| **Listed as** | Agensi: *Azimi Global Trade & Logistics Intelligence Suite* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/azimi-global-trade-logistics-intelligence-suite) |

**Description:** The Azimi Global Trade & Logistics Intelligence Suite is a premium AI agent skill pack of eleven independently usable skills from Azimi Innovation Lab, supporting evidence-grounded international trade operations, financial transparency, structured risk assessment, and human-controlled decision-making. It serves trade professionals, customs and compliance specialists, freight forwarders and logistics operators, supply chain teams, procurement and financial controllers, importers and exporters, risk teams, and AI architects. The eleven capabilities cover classification evidence, free-time allowances with demurrage and detention exposure, regulatory shock simulation and change radar, logistics charge review, sanctions screening evidence, trade credential validity, customs valuation anomalies, bonded warehousing and transit conditions, freight invoice auditing, and landed cost estimation with explicit assumptions. Purchasers receive the eleven skills, executable Python scripts, technical documentation, example inputs, test files, and commercial terms in one organized pack. Operational boundaries: the suite provides analytical, auditing, and decision-support capabilities based on supplied evidence, configured rules, and explicit assumptions — not authoritative customs classifications, live sanctions clearance, binding legal advice, regulatory certification, or authorization to release goods. Current regulations, tariff rates, sanctions lists, and customs requirements must be independently verified against authoritative sources. It grants no legal clearance, authorizes no payments, and files no customs entries.

### 3.7 Azimi AI Governance & Engineering Assurance Suite

| | |
|---|---|
| **Listed as** | Agensi: *Azimi AI Governance & Engineering Assurance Suite* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/azimi-ai-governance-engineering-assurance-suite) |

**Description:** The Azimi AI Governance & Engineering Assurance Suite is a professional suite of ten specialized AI agent skills covering AI governance, cost control, security auditing, source provenance, risk assessment, deterministic verification, statistical calibration, and engineering quality assurance. It corresponds to Domain II of the Azimi Enterprise AI Intelligence & Assurance Suite (S11–S20): AI Cost & Token Governor, AI Governance Report Generator, Agent Containment Guard, Multi-Tenant Security Auditor, Source Provenance Validator, Risk & Control Intelligence, Deterministic Calculation Auditor, Independent Constraint Verifier, Statistical Calibration Auditor, and Engineering Quality Gate Auditor. It is used where an organization must bring deterministic, evidence-based structure to AI operational governance: evaluating recorded token and resource consumption against limits, generating structured governance reports that map control evidence and surface gaps, auditing recorded execution traces for autonomy-boundary and kill-switch violations, reviewing multi-tenant isolation, validating provenance metadata, scoring risk and control records, auditing numerical calculations with exact arithmetic, verifying candidate solutions against constraints, assessing statistical calibration, and auditing release quality gates. Findings are structured, reproducible, and traceable to supplied evidence. Known limitations stated on the listing: requires Python 3.10+, performs no live enforcement or network-based verification, and audit results do not constitute regulatory compliance or transaction authorization.

### 3.8 Azimi Evidence & Decision Assurance Suite

| | |
|---|---|
| **Listed as** | Agensi: *Azimi Evidence & Decision Assurance Suite* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/azimi-evidence-decision-assurance-suite) |

**Description:** The Azimi Evidence & Decision Assurance Suite is a premium AI agent skill pack of ten specialized engineering capabilities from Azimi Innovation Lab, for professionals and organizations requiring traceable, evidence-grounded, human-controlled decision workflows. It serves AI architects, engineering teams, assurance professionals, governance specialists, internal auditors, and organizations developing evidence-grounded agent workflows. The ten skills: Evidence-Grounded Decision Engine (evidence and information gaps for decision reviews), Evidence Ledger Auditor (integrity, continuity, cryptographic consistency), Evidence Grounding Validator (claims against referenced source passages), Human Approval Gate (approval consistency and authorization requirements), Cryptographic Evidence Passport (payload integrity and signatures), Decision Replay Auditor (decision consistency against reference data), Verifiable Control Certificate (signed certificate payloads), Document Consistency Graph (conflicting information across documents), Duplicate Document Shield (duplicates and similarities), and Bilingual Document Intelligence (bilingual structured information). Purchasers receive the ten skills, Python scripts, technical documentation, example inputs, tests, and commercial terms. The suite supports technical verification and decision assurance but does not authenticate every external source, provide legal certification, or authorize autonomous execution; results remain subject to supplied evidence, trusted references, and human review. Known limitations: requires Python 3.10+ and the cryptography library; it verifies no identity or legal compliance, and detection is limited to explicit JSON-schema fields.

### 3.9 Evidence Grounding Validator

| | |
|---|---|
| **Listed as** | Agensi: *Evidence Grounding Validator* · Alinme: *Evidence Grounding Validator* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/evidence-grounding-validator) · [Alinme](https://www.alinme.com/marketplace/evidence-grounding-validator) |

**Description:** Evidence Grounding Validator (S03) is a specialized AI skill that validates extracted information against explicitly referenced source documents, helping engineering, governance, and document intelligence teams identify unsupported extracted values, missing evidence, invalid source references, and inconsistencies between extracted text and its designated source span. Core capabilities: exact text-to-evidence matching, normalized comparison, source reference validation, span boundary verification, missing document detection, empty span and value mismatch detection, duplicate field identifier rejection, unknown-field handling, and structured JSON reports. Validation outcomes: TEXT_MATCH, FAIL, INCOMPLETE (unknown fields prevent a complete result), and INVALID_INPUT (data violates the input contract). It is designed for evidence-grounded AI systems, RAG workflows, document intelligence pipelines, governance and assurance teams, agentic extraction workflows, and technical auditors. Its security principles: deterministic logic, read-only inspection, no external API dependencies or network access, explicit input validation, and untrusted document content treated as data, not instructions. The package contains skill instructions, a standalone Python validation engine (standard library, Python 3.10+), a documented UTF-8 JSON input contract, an automated test suite, a synthetic example dataset, execution results, local test evidence, and release documentation. Textual agreement does not establish semantic entailment, factual accuracy, source authenticity, or real-world truth; unknown fields are never treated as validated evidence.

### 3.10 Evidence Ledger Auditor

| | |
|---|---|
| **Listed as** | Agensi: *Evidence Ledger Auditor* · Alinme: *Evidence Ledger Auditor* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/evidence-ledger-auditor) · [Alinme](https://www.alinme.com/marketplace/evidence-ledger-auditor) |

**Description:** Evidence Ledger Auditor (S02) is a specialized AI skill for systematic integrity assessments of EGCT SHA-256 evidence ledgers through deterministic validation, structured audit findings, and explicit trust boundaries. Core capabilities: SHA-256 record integrity verification, hash-chain consistency validation, sequence gap and duplicate identifier detection, tenant and case scope checks, payload hash and salted payload verification when material is available, Merkle root computation, and comparison against supplied reference roots and record counts. It offers two modes: Structural Audit examines records, sequence continuity, identifiers, scope consistency, and chain integrity; Full Evidence Audit extends validation to payloads and salt material, identifying missing or inconsistent evidence. It is designed for AI architects and engineers, governance and assurance teams, security and technical auditors, agentic workflow developers, and risk specialists. Operating principles: read-only inspection, no ledger modification or repair, no external APIs or network access, and an explicit distinction between internal consistency and independently referenced integrity. The package contains skill instructions, a Python audit engine (standard library, Python 3.10+), verification contracts, a test suite, a synthetic dataset, and documentation. Known limitations: no legal certification, no repair of corrupted data, local file inputs only; internal consistency does not establish authenticity, and trusted references must be supplied separately.

### 3.11 AI System Review Skills Pack

| | |
|---|---|
| **Listed as** | Agensi: *AI System Review Skills Pack* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/ai-system-review-skills-pack) |

**Description:** AI System Review Skills Pack is a package of seven review skills from Amin Azimi, Azimi Innovation Lab, each turning a hard review task into a repeatable procedure with a fixed report format, producing a structured, evidence-based review rather than a loose opinion. The seven skills: Public Claims Verifier (claims against the vendor's own interface, documentation and defaults, rated Supported, Supported with limits, Not verifiable, or Contradicted), Prompt Library Governance Reviewer (ownership, compatibility, input trust, read/write boundary, fail-closed states, evaluation evidence; gap table and roadmap), Plan-Then-Execute Architecture Reviewer (what the pattern reduces and does not; architecture strength versus production qualification), Evidence-Grounded RAG Reviewer (chunking, retrieval, access filtering before ranking, evidence spans, faithfulness), Coding Agent Field Evaluator (agent quality versus usage limits versus project-state defects), Sponsored Research Critic (method transparency, findings versus sponsor narrative, correlation versus cause), and Early-Stage AI Product Evaluator (direction versus market fit; path to a defensible asset). It serves AI engineers, architects, security and compliance leads, advisors, and founders.  Findings are labeled observed, reported, or inferred; a missing source is never treated as proof a claim is false. These are qualitative engineering reviews of supplied material — not certification, legal advice, a security audit, or a forecast.

### 3.12 Agent Standards Evidence Mapper

| | |
|---|---|
| **Listed as** | Agensi: *Agent Standards Evidence Mapper* · Alinme: *Agent Standards Evidence Mapper* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/agent-standards-evidence-mapper) · [Alinme](https://www.alinme.com/marketplace/agent-standards-evidence-mapper) |

**Description:** Agent Standards Evidence Mapper is for teams that must answer a customer questionnaire, prepare an evidence pack, or say honestly what their AI agent system can claim. A crosswalk shows which source touches which engineering concern; it proves no compliance, and this skill keeps that distinction honest. Every row separates three things: the source in outline, the engineering reading of it, and the evidence the system actually holds. Coverage includes EU AI Act articles on logging, human oversight, accuracy and robustness, and deployer duties; GDPR rows for erasure, data protection by design, and processing security; NIST AI RMF functions and the public structure of ISO/IEC 42001; and OWASP risk names linked to their engineering concern. Included: a crosswalk with an evidence grade and named gap per row; a claims check flagging unsupported statements; a gap list ranked by risk, fix, and effort, marked observed or inferred; and a statement of what the records can and cannot prove. It serves engineers, security and compliance leads, and founders preparing for a security review or audit. Instructions only: no scripts, no network, no installs; source references must be verified against current texts. An engineering aid, not legal advice, not a certification.

### 3.13 Agent Limits and Degradation Reviewer

| | |
|---|---|
| **Listed as** | Agensi: *Agent Limits and Degradation Reviewer* · Alinme: *Agent Limits and Degradation Reviewer* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/agent-limits-and-degradation-reviewer) · [Alinme](https://www.alinme.com/marketplace/agent-limits-and-degradation-reviewer) |

**Description:** Agent Limits and Degradation Reviewer is for agents that can call a model, a tool, or an outside service in a loop. An agent that can call something once can call it ten thousand times, and the failure is rarely an attack: a retry storm, an agent stuck in a plan, or a cost nobody capped. It checks four limits — spend, volume, failure, time — plus atomic reservation so two concurrent callers cannot both pass, durable limit and breaker state across restarts, named degraded states with entry and exit records and honest fallback labels, time zone boundaries, provider estimates against the real bill, and shared pools. Included: a limit map across the four categories; ranked findings with risk, fix, and effort, marked observed or inferred; a verifier procedure to confirm each control with a test; six degradation drills for a test tenant; and a statement of what the records can and cannot prove. It serves engineers, platform and reliability teams, and anyone preparing an agent that spends money or calls outside services. Instructions only: no scripts, no network, no installs. A limit protects only what it measures, and provider figures are estimates until reconciled. Not legal advice or certification.

### 3.14 Agent Input Trust Reviewer

| | |
|---|---|
| **Listed as** | Agensi: *Agent Input Trust Reviewer* · Alinme: *Agent Input Trust Reviewer* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/agent-input-trust-reviewer) · [Alinme](https://www.alinme.com/marketplace/agent-input-trust-reviewer) |

**Description:** Agent Input Trust Reviewer checks whether outside text can make your agent act. An agent that reads email, web pages, files, or tool results is reading content written by someone else, and this skill reviews whether that content is marked, contained, and gated. It checks four layers: provenance — outside content is marked at entry and stays marked through summaries, embeddings, and derived data; the pattern filter — used with an honestly measured miss rate, never as the only defense; privilege separation — outside content cannot reach tools with side effects; and the human gate — a person approves before any consequential action, each decision leaving evidence you can re-check later. Included: a structured review across the four layers; a reference list of attack categories to test against; ranked findings with risk, fix, and effort, marked observed or inferred; a verifier procedure to confirm each control with a test; and a statement of what the records can and cannot prove. It serves engineers, security teams, and founders building agents that read email, web pages, files, or tool results. Instructions only: no scripts, no network, no installs. A filter lowers risk but does not remove it. Not legal advice or certification.

### 3.15 Agent Change Governance Reviewer

| | |
|---|---|
| **Listed as** | Agensi: *Agent Change Governance Reviewer* · Alinme: *Agent Change Governance Reviewer* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/agent-change-governance-reviewer) · [Alinme](https://www.alinme.com/marketplace/agent-change-governance-reviewer) |

**Description:** Agent Change Governance Reviewer checks whether an agent system can show who owns each agent, what changed, who approved it, whether behavior was re-tested, and whether public claims match its records. Controls decay quietly: a prompt is edited, a model version moves, an owner leaves, a new agent appears that nobody registered. The skill checks the register (every agent has an owner, a deputy, and a recorded scope matching the agents actually found in the code), change approval (prompts, policies, and model versions versioned and approved), model pinning (a version move triggers review), regression sets (behavior re-tested after each model or prompt change), incident procedures (written, owned, and actually exercised), and a claims check comparing public statements with what the evidence supports. Included: a structured governance review with a register comparison table; ranked findings with risk, fix, and effort, marked observed or inferred; a verifier procedure that finds unregistered agents and untested changes; a register template; and a statement of what the records can and cannot prove. It serves engineering leads, platform and security teams, and founders preparing an agent system for an audit or security review. Instructions only: no scripts, no network, no installs. Not legal advice or certification.

### 3.16 Agent Access and Data Auditor

| | |
|---|---|
| **Listed as** | Agensi: *Agent Access and Data Auditor* · Alinme: *Agent Access and Data Auditor* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/agent-access-and-data-auditor) · [Alinme](https://www.alinme.com/marketplace/agent-access-and-data-auditor) |

**Description:** Agent Access and Data Auditor reviews three questions that recur in every agent review: what could this agent reach, did a secret ever end up in a record, and when a person asked for deletion, what was actually deleted. For reach, it checks tool allow-lists, path cages with canonical path checks, network limits, tenant scoping, and whether refused calls leave records. For secrets, it checks where secrets live, redaction on every write path — logs, prompts, database rows, exports, error reports, traces — and scheduled scans. For deletion, it checks an independent store inventory, purge coverage, derived data (summaries, embeddings, caches), backups, and retention versus erasure. Included: a structured audit with tables for reach, secrets, and deletion; ranked findings with risk, fix, and effort, marked observed or inferred; a verifier using a planted test tenant with purge and before-and-after counts per store; and a statement of what the records prove. It serves engineers, platform and security teams, and anyone preparing an agent for audit. Instructions only: no scripts, no network, no installs. Not legal advice or certification — retention and legal questions stay with your data protection officer and counsel, and backups may need manual verification where access is restricted.

### 3.17 Agent Auditor Question Bank

| | |
|---|---|
| **Listed as** | Agensi: *Agent Auditor Question Bank* |
| **Access** | Paid |
| **Links** | [Agensi](https://www.agensi.io/skills/agent-auditor-question-bank) |

**Description:** Agent Auditor Question Bank prepares you for the questions before they are asked. Describe your AI agent system, or give it code and documents, and it builds a question set fitted to your system, then helps you rate your own answers honestly. Questions come in seven families: scope and inventory, human oversight, logging and audit trail, access and data, input trust, limits and degradation, and governance and change. For each question you get the evidence that should answer it, what a strong answer looks like, and what is a red flag, plus a readiness rating — supported, supported with limits, claimed, unknown, or contradicted — and a ranked gap list and preparation plan. The skill learns your system first, drops questions that cannot apply (saying why), adds questions your design makes necessary, and if you supply answers or evidence, rates each one — giving no credit for claims without evidence. Use it before an audit, security review, or vendor questionnaire; during due diligence or an internal assurance review of an agent or LLM application; or for self-assessment against EU AI Act, ISO/IEC 42001, or NIST AI RMF expectations. An engineering preparation tool, not legal advice or certification.

---

## Scope and Integrity

- **Not stored here.** No publication text, PDF, prompt, skill source or reference code is published in this repository. Only descriptions, scope boundaries and listing links appear.
- **Authored material.** Publications and skills are authored professional work. None is an independent certification, audit report or endorsement by any standards body, regulator, platform or reviewed organization.
- **No legal or compliance claims.** Publications and skills that refer to the EU AI Act, ISO/IEC 42001 or the NIST AI RMF are engineering aids. They do not decide whether a system complies with any law or standard.
- **Source of descriptions.** Descriptions summarize public listing text and each product's stated boundaries. If a listing changes, the listing prevails.
- **Source drift.** Availability, titles and links were observed on 2026-12-18 and may change without notice.

---

## Verification Notes

| Item | Method | Class |
|------|--------|-------|
| Alinme listings (106, entries 2.1 – 2.106) | Public listing page read on 2026-12-18; description written from the live page | OBSERVED |
| Agensi listings (13, entries 3.5 – 3.17) | Public listing page read on 2026-12-18; description written from the live page | OBSERVED |
| Agensi listings (Senior Code Reviewer, Reliability Failure Semantics Reviewer, Production Workflow Builder, Agent Audit Trail Reviewer) | Public listing page read on 2026-12-18; description written from the verified card content | OBSERVED |
| Gumroad listings (6 products) and the Gumroad storefront | Public listing page read | OBSERVED |
| Alinme free listings (6) | Seller profile page read; individual pages not opened | OBSERVED (profile page) |
| Skills 2.107, 2.108 | No listing URL available to the portfolio | NOT LINKED |
| Product contents | Not reproduced; descriptions follow listing text | REPORTED |

---

Return to the [portfolio README](./README.md).
