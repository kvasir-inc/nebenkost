# NebenkoST — *Your tenant's AI audits your settlement in 60 seconds. Make sure yours is defensible before you send it.*

> **⚠️ POST-AUDIT STATUS: KILLED / ARCHIVED (Kill #14 of 15 — Post-Audit Score `71.0 / 135.0`, `D3 Moat = 3/10` Auto-Kill).** Retained as a corrected, primary-source-verified research & post-mortem record. Do not build without resolving the `kostenklar.ch` moat overlap and completing external Swiss *Mietrecht* legal review.
>
> **The ruleset-verified, quadrilingual Swiss landlord settlement & `Referenzzins` compliance autopilot (concept — archived).**
> Snap your utility bills and basement meters. Get an OR Art. 257a–g/VMWG-compliant `Nebenkostenabrechnung` / *décompte de charges* with a bounded **Ruleset Verification Report** — with the proof portal and QR-bill to end the mistrust before it starts. *(Assurance claims below are bounded per the post-audit directive: a deterministic ruleset check is not legal compliance, and no equivalence with third-party proprietary tenant-AI tools is claimed.)*

`kvasir-inc/nebenkost` · Web + Mobile · 🇨🇭 Swiss-hosted · DE/FR/IT/EN from day 1 · Deterministic statutory engine

---

## The 2026 Market Inflection: The Audit Weapon Got Cheap

Between 2025 and 2026, **8+ free/cheap AI tenant-audit tools went live targeting Swiss tenants** — `veriloc.ch` (CHF 9.90), `mietheld.ch`, `reklamiere.ch` (free → CHF 79/yr PRO), `nebenkostenpruefen.ch` (CHF 29), `mietkosten.ch` (CHF 19.90), `kostenklar.ch` (CHF 0 pre-check / CHF 29 CHECK), `lawgo.ch` (CHF 29), plus German-law tools marketed into the same queries: `nebenkosten.guru` (**€1.99 — explicitly German law, not a Swiss-law comparator**) and `nebify.de` (€24.90, DE). A tenant can now photograph their annual settlement and receive a machine-audited list of contested positions — with a ready objection letter — in about 60 seconds.

The demand datum behind those tools must be stated precisely (post-audit correction, primary source `bwo.admin.ch`):

- **Schlichtungsverfahren (BWO statistics):** 2024 — **42,424 new / 45,300 completed** cases; 2025 — **36,998 new / 35,677 completed** cases. **Nebenkosten is NOT the #1 topic**: `Mietzinserhöhung` dominates (#1: 14,253 completed in 2024; 2,964 in H1 2025) and `Ordentliche Kündigung` is #2 (4,596 in 2024; 2,573 in H1 2025), while explicit **Nebenkosten completions were only 1,187 in all of 2024 (620 H1 + 567 H2, ≈2.6%) and 619 in H1 2025 (≈3.4%)**. Earlier agent reports repeated a secondary claim from `nebenkostenpruefen.ch` without checking the BWO primary table — corrected here.
- The closest analog market (Germany) shows **86% of audited settlements defective** (Mineko, 37,000 settlements; DMB: ~50%) — but Mineko's sample is **self-selected and German**, not a Swiss baseline. No Swiss defect-rate study exists.
- Swiss landlords face a compliance environment with **no statutory deadline to contest an annual `Nebenkostenabrechnung`** (*keine gesetzliche Einsprachefrist* — Mieterinnen- und Mieterverband, *Merkblatt Fristen & Termine Heiz- und Nebenkostenabrechnung*). `OR Art. 257d` governs **payment arrears & eviction threat** (*Zahlungsverzug*), not settlement contests; receipt inspection (`OR Art. 257b Abs. 2`) cannot be time-limited. The 30-day deadlines in `OR Art. 269d Abs. 3` / `Art. 270b Abs. 2` apply **only** to unilateral contract modifications on an official cantonal form. Even a lease-level 30-day balance-approval clause (*Saldovereinbarung*, `BGer 4C.24/2002`) leaves tenants their unjust-enrichment reclaim rights (`OR Art. 62 ff.`, `Art. 67 Abs. 1`: 3-year relative limitation from discovery, 10-year absolute), and unsettled periodic claims run **5 years (`OR Art. 128 Ziff. 1`)**.

**The equilibrium shifted.** A landlord's Excel settlement used to be invisible; now it is machine-audited before the tenant even opens the envelope. Sloppy output is no longer a rounding error — it is a Schlichtungsbehörde date and CHF 250/hr of legal time — even if Nebenkosten disputes are a minority slice of the caseload.

## The Solution: One Deterministic Engine, Four Shields

| Shield | What it does |
|---|---|
| **1. Deterministic OR Art. 257a–g / VMWG Settlement Engine** | Upload/photograph utility invoices + meter readings; import `camt.053` Akonto payments. AI agents extract with confidence gates; **pure deterministic code** allocates: only contract-listed, legally permissible positions (hardcoded *umlagefähig* allow-list per VHG/MWG guidance), canton-aware, vacancy borne by the landlord, prorations handled. The LLM never writes a number that matters. |
| **2. Ruleset Verification Pre-Send Check** | Before issuing, the draft settlement is re-checked by our own deterministic engine against **our codified Swiss-law rule set** (OR 257a/VMWG-derived rule classes; **no equivalence with third-party proprietary tenant-AI tools is claimed**). Flagged positions are fixed or cited before the envelope is sealed. The output carries a **Ruleset Verification Report (RVR)** — ruleset version, deterministic checks run, input document hashes, timestamp, and explicit limitations; **gated on independent *Fachanwalt SAV Mietrecht* review before any public assurance claim**. |
| **3. Shareable Tenant Proof Portal** | Every tenant gets a per-tenant link (`abrechnung.…/x7f2/`) with line-by-line drill-down, legal citations ("per your lease §4, per MWG"), and the settlement QR-bill. Transparency isn't charity — **it is the dispute-prevention feature**: the portal answers the tenant's questions before the tenant asks them. |
| **4. Contract-Aware OR 269d `Referenzzins`/CPI Autopilot** | Year-round watch on the **Federal Office for Housing (BWO)** *hypothekarischer Referenzzinsatz* (published quarterly Mar/Jun/Sep/Dec under `Art. 12a VMWG` / `Zinssatzverordnung` SR 221.213.111; e.g., 1 Dec 2026 = 1.25%) and **BFS LIK** (CPI) triggers, matched against each contract's clause type (indexed/fixed/Bruttozonemiete) and its baseline rate/LIK/prior `Art. 18 VMWG` reservations. Alerts with cantonal official form pre-fill (Mietzinsanpassung) — the anti-seasonal retention hook that keeps the product alive between settlement seasons, and a quarterly press-cycle magnet. |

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
        AdvAudit["Ruleset Verification Checker (Deterministic Swiss-Law Checks, Bounded Report)"]
        RefEngine["Contract-Aware OR Art. 269d Engine (BWO Quarterly Reference Rate & BFS LIK)"]
    end

    subgraph DataCH["Swiss Data Layer (revDSG Isolated)"]
        DocVault[("Encrypted Receipt & PDF Vault (Auto-Expiring Links)")]
        PropDB[("Landlord Postgres DB (No Cross-Join to Funnel)")]
        RulePacks[("Versioned Legal & Cantonal Form Packs (VD / GE / ZH / TI)")]
    end

    subgraph ExtAPIs["Stateless External Cloud Feeds & APIs"]
        ZDRVision["Zero-Retention Vision OCR API (Extraction Only, Zero Legal Math)"]
        BWOBFS["Public BWO Reference-Rate & BFS LIK Feeds"]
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
    AdvAudit -->|"Ruleset Verification Report + Cited PDF"| PropDB
    PropDB -->|"Signed Expiring Token"| ProofPortal
    BWOBFS --> RefEngine
    RefEngine -->|"Cantonal Form Pre-Fill"| LandlordWeb
```

### 2. High-Level Business Process

End-to-end self-serve lifecycle converting the 2025–2026 Swiss tenant-AI wave into low-CAC landlord acquisition, well-documented annual settlements, and year-round statutory retention (`~2.5 hrs/wk` founder ops — **[UNVALIDATED HYPOTHESIS]**). Post-audit legal correction: there is **no statutory deadline** to contest an annual settlement; the clocks below track contractual terms, the 5-year periodic-claim limitation (`OR Art. 128 Ziff. 1`) and unjust-enrichment reclaim windows (`OR Art. 62 ff. / 67 Abs. 1`).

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

    subgraph S3["3. Deterministic & Ruleset-Verification Gate"]
        Alloc --> Calc["Pure-Code OR 257a / VMWG Allocation & Vacancy Absorption"]
        Calc --> Attack{"Passes Ruleset Verification Check?"}
        Attack -->|"Flagged Item"| Fix["Auto-Exclude Non-Billable Cost or Attach Lease Citation"]
        Fix --> Attack
        Attack -->|Clean| Seal["Issue Ruleset Verification Report (RVR: Ruleset Version, Checks Run, Input Hashes, Limitations)"]
    end

    subgraph S4["4. Delivery & Year-Round Retention"]
        Seal --> Deliver["Send Per-Tenant Cited PDF + Proof Portal Link + Swiss QR-Bill"]
        Deliver -->|"Pre-Answers Tenant Questions (No Statutory Contest Deadline — OR 257d Not Applicable)"| OffSeason["BWO Reference Rate / BFS LIK Watch & 5-Yr Verjährung Clock"]
        OffSeason -->|"OR 269d Form Alert + Statutory Annual Cycle"| Intake
    end
```

## Canonical Pricing

| Tier | Price | Includes |
|---|---|---|
| **Free diagnostic funnel** | **CHF 0** | Unbranded *"Test what tenant AI checkers flag in an NKA"* scanner — programmatic-SEO magnet; routes landlords to the production tool; **never** sells tenant dispute letters (dual-funnel firewall, §below) |
| **Solo Landlord** | **CHF 89/yr** | 1–2 units, full settlement engine, Ruleset Verification Report, tenant proof portal, QR-bill |
| **Portfolio Landlord** | **CHF 149/yr** | Up to 10 units, + `camt.053` bank-sync reconciliation, `Referenzzins` engine, year-round alerts |
| **Plus** | **CHF 219/yr** | Up to 20 units, multi-property dashboard, priority extraction queue |

*Post-audit recalibration: `kostenklar.ch` (`/vermieter`, `/preise`) already advertises settlement creation, automated invoice field extraction, allocation keys, automatic `Akonto` reconciliation, automatic Swiss-law checks, multi-property history and PDF export at **CHF 0** (calculation + check), **CHF 9/settlement** and **CHF 120/yr Pro**. The earlier "superset at price parity" claim is **falsified** — `kostenklar` is direct overlap on the core workflow, and this product was killed as Kill #14 on that basis.*

| Metric | Value |
|---|---|
| Gross margin | **~88–92%** `[UNVALIDATED HYPOTHESIS]` |
| Retention engine | Statutory annual obligation (OR 257a regenerates *every year by law*) + quarterly `Referenzzins` hooks + portal engagement `[UNVALIDATED HYPOTHESIS]` |
| Y3 P50 solo net | **CHF 165–210k/yr** (P25 downside CHF 90–130k) `[UNVALIDATED HYPOTHESIS]` |
| Steady-state founder ops | **~2.5 hrs/wk** (Q1–Q2 seasonal spike absorbed by batch pipelines + confidence dashboard) `[UNVALIDATED HYPOTHESIS]` |

## The 5-Specialist Consensus Scorecard

| Specialist | Score /135 | Note |
|---|---:|---|
| **Innovator** | **97.3** | Tenant-AI paradox weaponized; Romandie-first flank |
| Business Analyst | 95.0 | One persona, deterministic inputs, guardrail SOPs |
| Finance Expert | 95.0 | Statutory recurrence + verified incumbent price bands |
| Market Analyst | 86.0 | 7+ landlord tools exist; moat is the *combination* |
| IT Architect | 82.5 | Narrowed spec: NKA core, Mahnwesen excluded |
| **Consensus Mean** | **91.2 / 135.0** | **5/5 unanimous winner #2** |
| **⚠️ Independent Post-Audit (Dec 2026)** | **71.0 / 135.0 (52.6%)** | **`D3 Moat = 3/10` → Charter Auto-Kill (Kill #14). `D7 = 4/10`. 5 confirmed blockers; see banner.** |

## Solo-Dev + AI Agents Operating Footprint

| Function | Operator |
|---|---|
| Invoice/meter extraction & classification | AI agents, confidence-gated (low-confidence → batched, max-3-questions UX — never invented content) |
| Statutory rule maintenance (OR/VMWG/cantonal forms) | Rules-as-data + agent-drafted change reports; human review ~1–2×/yr |
| Ruleset verification pre-send checks | Agent fleet, nightly batch |
| Tier-1 support (DE/FR/IT/EN) | Template-based answers + in-document citations; target < 0.1 tickets/user/yr `[UNVALIDATED HYPOTHESIS]` |
| **Founder steady-state** | **~2.5 hrs/wk** `[UNVALIDATED HYPOTHESIS]` |

**Strict scope guardrails (reconciled across all 5 specialists):**
- **Excluded from MVP:** STWEG assemblies (`etagia`/`EinfachSTWEG` already occupy that lane), commercial mixed-use, >20-unit portfolios, and **automated Mahnwesen/Betreibung** (the debt-collection liability trap — payment reminders stay with the landlord's existing process).
- **Dual-funnel brand firewall:** the free tenant-side checker is a **CHF 0 diagnostic**, never a paid dispute-letter product (a war `kostenklar.ch` also fights on the tenant side at CHF 0, and one German-law tool sells at €1.99), and never cross-linked from the landlord product. Aggregate, anonymized error-class frequencies flow into the landlord allow-lists; individual tenant documents never do. Landlord product launches two quarters after the funnel.
- Decline-gate: commercial/mixed-use or ambiguous lease clauses → politely declined. Document-generation software executing the landlord's own inputs — no legal or tax advice, ever.

## What the Annual Run Actually Produces (per property)

| Artifact | Purpose |
|---|---|
| **Per-tenant settlement PDF** with line-by-line legal citations ("per your lease §4, per MWG") | The statutory deliverable — OR 257a-compliant structure, canton-aware |
| **Ruleset Verification Report (RVR)** (after the pre-send ruleset check) | The bounded, machine-checkable claim: ruleset version, deterministic checks run, input document hashes, timestamp, and explicit limitations. **Not** a legal-compliance guarantee; **not** equivalence with third-party tenant-AI tools; gated on independent *Fachanwalt SAV Mietrecht* review |
| **Tenant Proof Portal link** (per tenant, expiring after the limitation period) | Line-by-line drill-down + allocation-key explanation — dispute prevention as a product feature |
| **ISO 20022 QR-bill** for any balance due | The tenant pays by scanning; no bank-detail hunt |
| **Year-over-year comparison** ("Heizung +12% vs. Vorjahr") | The landlord's own cost-control instrument |
| **Compliance clock state** | Delivery deadline, 5-year periodic-claim Verjährung (`OR Art. 128 Ziff. 1`), unjust-enrichment reclaim windows (`OR Art. 62 ff. / 67 Abs. 1`) — visible at a glance. **No "30-day contest deadline" exists in law** (post-audit correction) |
| **Referenzzins/CPI adjustment drafts** (year-round) | OR 269d Mietzinsanpassung with official cantonal form pre-fill, one tap to approve |

## How the Ruleset Verification Report Is Earned (and What It Does NOT Claim)

1. The deterministic engine produces the draft settlement.
2. An agent fleet **re-checks it nightly** against **our codified Swiss-law rule set** — OR 257a/VMWG-derived rule classes: impermissible positions, missing contractual basis, allocation-key inconsistency, missing traceability, proration errors.
3. Flagged positions are either fixed (deterministic re-run) or explicitly cited in-document.
4. A clean draft earns the **Ruleset Verification Report (RVR)**: ruleset version, every deterministic check run, SHA-256 hashes of all input documents, timestamp, and an explicit limitations block.
5. **What the RVR does not claim:** legal compliance, receipt validity or OCR completeness, or equivalence with any third-party proprietary tenant-AI tool. Any public assurance positioning is **gated on independent *Fachanwalt SAV Mietrecht* review** (misleading-assurance risk under `UWG Art. 3`).
6. **No pass-rate statistics exist yet** — `0` audits have been run and `0` customers exist. Any historical "200+ self-audits" figure in earlier versions of this dossier was an unvalidated hypothesis.

This was the product's answer to the 2025–2026 tenant-AI inflection — bounded as a QA report, never as a guarantee. **The post-audit review killed the concept anyway (Kill #14): the `kostenklar.ch` overlap left no defensible moat.**

## Seasonality & Workload Profile (Solo-Operator Reality)

| Period | Workload character | Who carries it |
|---|---|---|
| Q1–Q2 (settlement season) | Batch processing spike: thousands of bills through confidence-gated pipelines; a **confidence dashboard**, not ticket-by-ticket babysitting | AI agents; founder reviews the dashboard |
| Q2–Q4 (dead months) | `Referenzzins`/CPI windows fire on **BWO quarterly reference-rate publication days** (Mar/Jun/Sep/Dec); portal engagement continues | Agents; founder ~nil |
| Annual | Statutory rule updates (OR/VMWG/cantonal forms), agent-drafted change reports | Founder ~1–2 reviews/year |
| **Steady state** | | **~2.5 hrs/wk** |

Counter-cyclical with [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) (flat monthly): combined portfolio ≈ 5–6 hrs/wk.

## Why the Free Funnel Doesn't Cannibalize the Product

- The checker answers *"what will your tenants' AI find?"* — a diagnostic. The product answers *"produce a settlement that passes."* Different jobs, same corpus.
- The checker's output for a landlord is a **fear list with a CTA**; for a tenant, an awareness tool that never generates a letter (no commodity war against `kostenklar.ch`'s CHF 0 pre-check, no dispute-factory liability).
- Seasonal press cycles (Finanztip/K-Geld/Beobachter every Dec–Mar; BFS rent statistics every March) hit the funnel's SEO surface — the landlord product harvests the intent.

## Roadmap Highlights

- **Phase 1 (funnel + DE beachhead):** free diagnostic scanner, programmatic SEO (canton × cost-type long-tails), Solo tier, Ruleset Verification Report v1.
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

**Why "Ruleset Verification Report" — can you guarantee no dispute?**
No product can guarantee that, and the RVR does not try. It is a bounded internal-QA report: ruleset version, deterministic checks run, input document hashes, timestamp, explicit limitations. It is **not** legal advice, **not** a guarantee of legal compliance, and **not** equivalence with third-party tenant-AI tools; any public assurance positioning would require independent *Fachanwalt SAV Mietrecht* sign-off. And per the post-audit review, the concept is **archived (Kill #14)** regardless.

**What is the actual legal deadline landscape?** *(Post-audit correction.)* There is **no statutory deadline to contest an annual `Nebenkostenabrechnung`** (*keine gesetzliche Einsprachefrist*, Mieterinnen- und Mieterverband). `OR Art. 257d` governs payment arrears/eviction, not contests. The 30-day rules in `OR Art. 269d Abs. 3` / `Art. 270b Abs. 2` apply only to unilateral contract modifications on official cantonal forms. Even a 30-day *Saldovereinbarung* (`BGer 4C.24/2002`) leaves tenants unjust-enrichment reclaim rights (`OR Art. 62 ff.`, `Art. 67 Abs. 1`: 3 years from discovery / 10 years absolute), and unsettled periodic claims prescribe after **5 years** (`OR Art. 128 Ziff. 1`).

**Who publishes the rental reference rate?** *(Post-audit correction.)* The **Federal Office for Housing (BWO)** publishes the *hypothekarischer Referenzzinsatz* quarterly (Mar/Jun/Sep/Dec) under `Art. 12a VMWG` and the `Zinssatzverordnung` (SR 221.213.111) — e.g., 1 Dec 2026 = **1.25%**. The SNB only surveys bank data on BWO's behalf; the SNB policy rate (*Leitzins*) is **not** the rental reference rate. `BFS` publishes `LIK` (CPI). Pass-through math needs each lease's baseline rate, baseline `LIK`, and prior `Art. 18 VMWG` reservations.

---

## Documentation Index

| File | Contents |
|---|---|
| [`README.md`](README.md) | This page — executive overview & Mermaid architecture/process schemas |
| [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) | Strategy, dual-funnel GTM, roadmap, risks |
| [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) | Full Value Proposition Canvas (landlord + tenant), UX flow, ROI math |
| [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) | TAM/SAM/SOM, competitive teardown, demand evidence |
| [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) | Extraction → deterministic engine → ruleset verification → portal pipeline |
| [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) | Pricing, unit economics, 3-year projections, seasonality |
| [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) | The 3-round adversarial record & 5/5 consensus decision |

---

*NebenkoST · kvasir-inc · Zurich, Switzerland · DE/FR/IT/EN*
