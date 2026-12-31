# NebenkoST — *Your tenant's €1.99 AI audits your settlement in 60 seconds. Make sure yours passes before you send it.*

> **The tenant-AI-proof, quadrilingual Swiss landlord settlement & `Referenzzins` compliance autopilot.**
> Snap your utility bills and basement meters. Get an OR Art. 257a–g/VMWG-compliant `Nebenkostenabrechnung` / *décompte de charges* that survives the very AI checkers your tenants are already using — with the proof portal and QR-bill to end the mistrust before it starts.

`kvasir-inc/nebenkost` · Web + Mobile · 🇨🇭 Swiss-hosted · DE/FR/IT/EN from day 1 · Deterministic statutory engine

---

## The 2026 Market Inflection: The Audit Weapon Got Cheap

Between 2025 and 2026, **8+ free/€1.99 AI tenant-audit tools flooded Switzerland** — `veriloc.ch`, `mietheld.ch`, `reklamiere.ch`, `nebenkostenpruefen.ch`, `mietkosten.ch`, `nebenkosten.guru` (€1.99), `kostenklar.ch`, plus German `nebify.de` marketing into the same queries. A tenant can now photograph their annual settlement and receive a machine-audited list of contested positions — with a ready objection letter — in about 60 seconds.

The demand datum behind those tools is not hype:

- **43,000+ *Schlichtungsverfahren* per year**, with Nebenkosten the **#1 dispute topic** (BWO data cited across the tenant-checker ecosystem).
- The closest analog market (Germany) shows **86% of audited settlements defective** (Mineko, 37,000 settlements; DMB: ~50%), typical overcharge ≈ €565/tenant/year.
- Swiss landlords face a *harder* compliance environment: no binding national settlement format ("in der Praxis keine verbindliche Darstellungsform"), 26 cantonal enforcement cultures, and a strict **30-day contest window** (OR 257d).

**The equilibrium flipped.** A landlord's Excel settlement used to be invisible; now it is machine-audited before the tenant even opens the envelope. Sloppy output is no longer a rounding error — it is a dispute, a Schlichtungsbehörde date, and CHF 250/hr of legal time.

## The Solution: One Deterministic Engine, Four Shields

| Shield | What it does |
|---|---|
| **1. Deterministic OR Art. 257a–g / VMWG Settlement Engine** | Upload/photograph utility invoices + meter readings; import `camt.053` Akonto payments. AI agents extract with confidence gates; **pure deterministic code** allocates: only contract-listed, legally permissible positions (hardcoded *umlagefähig* allow-list per VHG/MWG guidance), canton-aware, vacancy borne by the landlord, prorations handled. The LLM never writes a number that matters. |
| **2. Adversarial Pre-Send "Tenant-AI-Proof" Audit** | Before issuing, the draft settlement is **re-attacked by our own agent fleet against the public tenant-AI rule sets** (the same OR 257a/VMWG checks the €1.99 tools run). Flagged positions are fixed or cited before the envelope is sealed. The output carries an **Audit-Pass Seal** — and the pass rate is published, computed from 200+ self-audits. |
| **3. Shareable Tenant Proof Portal** | Every tenant gets a per-tenant link (`abrechnung.…/x7f2/`) with line-by-line drill-down, legal citations ("per your lease §4, per MWG"), and the settlement QR-bill. Transparency isn't charity — **it is the dispute-prevention feature**: the portal answers the tenant's AI before the tenant asks it. |
| **4. Contract-Aware OR 269d `Referenzzins`/CPI Autopilot** | Year-round watch on SNB reference-rate moves and CPI triggers, matched against each contract's clause type (indexed/fixed/Bruttozonemiete). Alerts with cantonal official form pre-fill (Mietzinsanpassung) — the anti-seasonal retention hook that keeps the product alive between settlement seasons, and a quarterly press-cycle magnet. |

**Quadrilingual from day 1 (DE/FR/IT/EN).** This is the strategic wedge: nearly every Swiss landlord-side tool is German-only. Romandie's *décompte de charges* — with **Vaud/Geneva strict cantonal forms** — is served today only by demo-gated pro régie software at CHF 800+/yr. Ticino's small-landlord segment is effectively unaddressed. One engine, three language markets, zero German-first competitor can cheaply follow.

## System & Business Schemas

### 1. High-Level Logical Architecture

Pure cloud-native SaaS hosted in Switzerland (`revDSG` / `nFADP` aligned), enforcing strict domain and database isolation between the unbranded free diagnostic funnel and the deterministic landlord settlement platform.

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
flowchart TB
    subgraph FunnelSurface["Isolated Acquisition Surface (Separate Domain)"]
        FreeScanner(["Unbranded CHF 0 NKA Pre-Check Scanner"])
    end

    subgraph ClientSurfaces["Landlord & Tenant Surfaces (DE / FR / IT / EN)"]
        LandlordWeb(["Landlord Web Workspace"])
        MobileCapture(["Mobile PWA (Snap Bills & Basement Meters)"])
        ProofPortal(["Read-Only Tenant Proof Portal + QR-Bill"])
    end

    subgraph CloudCH["Swiss Cloud SaaS Core (Scale-to-Zero Containers)"]
        Gateway["HTTPS API, Auth & 1-20 Unit Scope Gate"]
        Extractor["Confidence-Gated Intake (camt.053 Akonto + Utility PDFs / Photos)"]
        StatEngine["Deterministic Statutory Engine (OR Art. 257a-g, VMWG, Integer-Rappen Proration)"]
        AdvAudit["Adversarial Pre-Send Checker (Simulates Public Tenant-AI Rules)"]
        RefEngine["Contract-Aware OR Art. 269d Engine (SNB Referenzzins & BFS CPI Watch)"]
    end

    subgraph DataCH["Swiss Data Layer (revDSG Isolated)"]
        DocVault[("Encrypted Receipt & PDF Vault (Auto-Expiring Links)")]
        PropDB[("Landlord Postgres DB (No Cross-Join to Funnel)")]
        RulePacks[("Versioned Legal & Cantonal Form Packs (VD / GE / ZH / TI)")]
    end

    subgraph ExtAPIs["Stateless External Cloud Feeds & APIs"]
        ZDRVision["Zero-Retention Vision OCR API (Extraction Only, Zero Legal Math)"]
        SNBBFS["Public SNB & BFS Rate Feeds"]
        Billing["Paddle MoR & TWINT (Annual Prepay Billing)"]
    end

    FreeScanner -.->|"Anon Error Stats Only (Brand Firewall)"| RulePacks
    LandlordWeb -->|HTTPS| Gateway
    MobileCapture -->|HTTPS| Gateway
    Billing -->|Subscription Webhooks| Gateway
    Gateway --> Extractor
    Extractor --> DocVault
    Extractor -->|OCR Request| ZDRVision
    ZDRVision -->|Extracted Fields| Extractor
    Extractor --> StatEngine
    RulePacks --> StatEngine
    StatEngine --> AdvAudit
    AdvAudit -->|"Audit-Pass Seal + Cited PDF"| PropDB
    PropDB -->|"Signed Expiring Token"| ProofPortal
    SNBBFS --> RefEngine
    RefEngine -->|"Cantonal Form Pre-Fill"| LandlordWeb
```

### 2. High-Level Business Process

End-to-end self-serve lifecycle converting the 2026 Swiss tenant-AI wave into zero-CAC landlord acquisition, dispute-proof annual settlements, and year-round statutory retention (`~2.5 hrs/wk` founder ops).

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
flowchart LR
    subgraph S1["1. Dual-Funnel Acquisition"]
        Search(["Winter NKA Search & Régie Overflow"]) --> PreScan["Free Unbranded Pre-Check Diagnostic (Zero Dispute Letters Sold)"]
        PreScan -->|"Exposes Contestable Risks"| Sub["Landlord Annual Plan (CHF 89 / 149 / 219 per yr)"]
    end

    subgraph S2["2. Guided Intake (20 Min / Yr)"]
        Sub --> Scope{"Residential 1-20 Units?"}
        Scope -->|"No (Commercial / Over 20 / STWEG)"| Decline["Polite Scope Decline"]
        Scope -->|Yes| Intake["Snap Bills & Meters on Mobile + Import camt.053 Akonto"]
        Intake --> Conf{"Confidence High & Keys Clear?"}
        Conf -->|No| BatchQ["Max 3 Plain-Language Questions (User Confirms Allocation Key)"]
        BatchQ --> Alloc["Confirmed Canonical Inputs"]
        Conf -->|Yes| Alloc
    end

    subgraph S3["3. Deterministic & Adversarial Gate"]
        Alloc --> Calc["Pure-Code OR 257a / VMWG Allocation & Vacancy Absorption"]
        Calc --> Attack{"Passes Adversarial Tenant-AI Check?"}
        Attack -->|"Flagged Item"| Fix["Auto-Exclude Non-Billable Cost or Attach Lease Citation"]
        Fix --> Attack
        Attack -->|Clean| Seal["Issue Verified Audit-Pass Seal"]
    end

    subgraph S4["4. Delivery & Year-Round Retention"]
        Seal --> Deliver["Send Per-Tenant Cited PDF + Proof Portal Link + Swiss QR-Bill"]
        Deliver -->|"Pre-Answers Tenant AI (Avoids 30-Day Dispute)"| OffSeason["SNB Referenzzins / CPI Watch & 5-Yr Verjährung Clock"]
        OffSeason -->|"OR 269d Form Alert + Statutory Annual Cycle"| Intake
    end
```

## Canonical Pricing

| Tier | Price | Includes |
|---|---|---|
| **Free diagnostic funnel** | **CHF 0** | Unbranded *"Test what tenant AI checkers flag in an NKA"* scanner — programmatic-SEO magnet; routes landlords to the production tool; **never** sells tenant dispute letters (dual-funnel firewall, §below) |
| **Solo Landlord** | **CHF 89/yr** | 1–2 units, full settlement engine, Audit-Pass Seal, tenant proof portal, QR-bill |
| **Portfolio Landlord** | **CHF 149/yr** | Up to 10 units, + `camt.053` bank-sync reconciliation, `Referenzzins` engine, year-round alerts |
| **Plus** | **CHF 219/yr** | Up to 20 units, multi-property dashboard, priority extraction queue |

*Calibrated against `kostenklar.ch` (CHF 120/yr, manual, no bank-sync) — we price at parity for a superset of capability, with automation the incumbents don't have.*

| Metric | Value |
|---|---|
| Gross margin | **~88–92%** |
| Retention engine | Statutory annual obligation (OR 257a regenerates *every year by law*) + quarterly `Referenzzins` hooks + portal engagement |
| Y3 P50 solo net | **CHF 165–210k/yr** (P25 downside CHF 90–130k) |
| Steady-state founder ops | **~2.5 hrs/wk** (Q1–Q2 seasonal spike absorbed by batch pipelines + confidence dashboard) |

## The 5-Specialist Consensus Scorecard

| Specialist | Score /135 | Note |
|---|---:|---|
| **Innovator** | **97.3** | Tenant-AI paradox weaponized; Romandie-first flank |
| Business Analyst | 95.0 | One persona, deterministic inputs, guardrail SOPs |
| Finance Expert | 95.0 | Statutory recurrence + verified incumbent price bands |
| Market Analyst | 86.0 | 7+ landlord tools exist; moat is the *combination* |
| IT Architect | 82.5 | Narrowed spec: NKA core, Mahnwesen excluded |
| **Consensus Mean** | **91.2 / 135.0** | **5/5 unanimous winner #2** |

## Solo-Dev + AI Agents Operating Footprint

| Function | Operator |
|---|---|
| Invoice/meter extraction & classification | AI agents, confidence-gated (low-confidence → batched, max-3-questions UX — never invented content) |
| Statutory rule maintenance (OR/VMWG/cantonal forms) | Rules-as-data + agent-drafted change reports; human review ~1–2×/yr |
| Adversarial pre-send audit runs | Agent fleet, nightly batch |
| Tier-1 support (DE/FR/IT/EN) | Template-based answers + in-document citations; target < 0.1 tickets/user/yr |
| **Founder steady-state** | **~2.5 hrs/wk** |

**Strict scope guardrails (reconciled across all 5 specialists):**
- **Excluded from MVP:** STWEG assemblies (`etagia`/`EinfachSTWEG` already occupy that lane), commercial mixed-use, >20-unit portfolios, and **automated Mahnwesen/Betreibung** (the debt-collection liability trap — payment reminders stay with the landlord's existing process).
- **Dual-funnel brand firewall:** the free tenant-side checker is a **CHF 0 diagnostic**, never a paid dispute-letter product (that war is already lost at €1.99), and never cross-linked from the landlord product. Aggregate, anonymized error-class frequencies flow into the landlord allow-lists; individual tenant documents never do. Landlord product launches two quarters after the funnel.
- Decline-gate: commercial/mixed-use or ambiguous lease clauses → politely declined. Document-generation software executing the landlord's own inputs — no legal or tax advice, ever.

## What the Annual Run Actually Produces (per property)

| Artifact | Purpose |
|---|---|
| **Per-tenant settlement PDF** with line-by-line legal citations ("per your lease §4, per MWG") | The statutory deliverable — OR 257a-compliant structure, canton-aware |
| **Audit-Pass Seal** (after the adversarial pre-send audit) | The machine-checkable claim: this settlement passed the same rule sets the €1.99 tenant tools run |
| **Tenant Proof Portal link** (per tenant, expiring after the limitation period) | Line-by-line drill-down + allocation-key explanation — dispute prevention as a product feature |
| **ISO 20022 QR-bill** for any balance due | The tenant pays by scanning; no bank-detail hunt |
| **Year-over-year comparison** ("Heizung +12% vs. Vorjahr") | The landlord's own cost-control instrument |
| **Compliance clock state** | 30-day contest window, delivery deadline, 5-year Verjährung — visible at a glance |
| **Referenzzins/CPI adjustment drafts** (year-round) | OR 269d Mietzinsanpassung with official cantonal form pre-fill, one tap to approve |

## The Adversarial Pre-Send Audit — How the Seal Is Earned

1. The deterministic engine produces the draft settlement.
2. An agent fleet **re-attacks it nightly** against the public tenant-AI rule sets — the same OR 257a/VMWG checks the free/€1.99 checkers run: impermissible positions, missing contractual basis, allocation-key inconsistency, missing traceability, proration errors.
3. Flagged positions are either fixed (deterministic re-run) or explicitly cited in-document.
4. Only a clean draft earns the **Audit-Pass Seal**. The aggregate pass rate is published, computed from **200+ self-audits** — a claim we can only make because we actually run the gauntlet we describe.

This is the product's answer to the 2026 inflection: we don't argue that tenant AI is unfair. **We make it our QA department — and our marketing.**

## Seasonality & Workload Profile (Solo-Operator Reality)

| Period | Workload character | Who carries it |
|---|---|---|
| Q1–Q2 (settlement season) | Batch processing spike: thousands of bills through confidence-gated pipelines; a **confidence dashboard**, not ticket-by-ticket babysitting | AI agents; founder reviews the dashboard |
| Q2–Q4 (dead months) | `Referenzzins`/CPI windows fire on SNB announcement days; portal engagement continues | Agents; founder ~nil |
| Annual | Statutory rule updates (OR/VMWG/cantonal forms), agent-drafted change reports | Founder ~1–2 reviews/year |
| **Steady state** | | **~2.5 hrs/wk** |

Counter-cyclical with [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) (flat monthly): combined portfolio ≈ 5–6 hrs/wk.

## Why the Free Funnel Doesn't Cannibalize the Product

- The checker answers *"what will your tenants' AI find?"* — a diagnostic. The product answers *"produce a settlement that passes."* Different jobs, same corpus.
- The checker's output for a landlord is a **fear list with a CTA**; for a tenant, an awareness tool that never generates a letter (no €1.99 commodity war, no dispute-factory liability).
- Seasonal press cycles (Finanztip/K-Geld/Beobachter every Dec–Mar; BFS rent statistics every March) hit the funnel's SEO surface — the landlord product harvests the intent.

## Roadmap Highlights

- **Phase 1 (funnel + DE beachhead):** free diagnostic scanner, programmatic SEO (canton × cost-type long-tails), Solo tier, Audit-Pass Seal v1.
- **Phase 2 (Romandie/Ticino flank):** FR-first with Vaud/Geneva décompte forms encoded; IT follows; Portfolio tier with `camt.053` reconciliation.
- **Phase 3:** `Referenzzins` engine GA, indexed-contract CPI tracking, multi-property dashboard; STWEG allocation variant *re-evaluated only* against `etagia`/`EinfachSTWEG`'s then-current position.

## FAQ

**Is this a legal service?**
No. NebenkoST is document-generation software executing the landlord's own inputs, with in-document citations to the lease and the statute (OR/VMWG/MWG). It advises nothing; the specification is the authority.

**Does it handle Mahnwesen / debt collection?**
No — deliberately. An automated system one misconfiguration away from a Betreibung is a liability trap. We track the clocks; reminders stay with your existing process.

**What if my lease has weird allocation clauses?**
You confirm every allocation key before the run; ambiguous clauses offer the four standard patterns; exotic structures are politely declined at the gate ("designed for residential 1–20 units").

**My tenants speak three different languages.**
The portal and every document render per tenant in DE, FR, IT, or EN — one run, multilingual output.

**Is my data (and my tenants' data) safe?**
Swiss-hosted, revDSG/nFADP-compliant, no third-party marketing use; tenant portal links expire after the limitation period.

**Why "Audit-Pass Seal" — can you guarantee no dispute?**
No product can guarantee that. What we guarantee is transparency: the seal means the settlement passed the same public rule sets the tenant checkers run, on the date of issue. The published pass rate shows how often that holds.

---

## Documentation Index

| File | Contents |
|---|---|
| [`README.md`](README.md) | This page — executive overview & Mermaid architecture/process schemas |
| [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) | Strategy, dual-funnel GTM, roadmap, risks |
| [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) | Full Value Proposition Canvas (landlord + tenant), UX flow, ROI math |
| [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) | TAM/SAM/SOM, competitive teardown, demand evidence |
| [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) | Extraction → deterministic engine → seal → portal pipeline |
| [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) | Pricing, unit economics, 3-year projections, seasonality |
| [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) | The 3-round adversarial record & 5/5 consensus decision |

---

*NebenkoST · kvasir-inc · Zurich, Switzerland · DE/FR/IT/EN*
