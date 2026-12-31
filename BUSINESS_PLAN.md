# NebenkoST — Executive Business Plan

> **⚠️ POST-AUDIT STATUS: KILLED / ARCHIVED (Kill #14 of 15 — Post-Audit Score `71.0 / 135.0`, `D3 Moat = 3/10` Auto-Kill).** Retained as a corrected, primary-source-verified research & post-mortem record. Do not build without resolving the `kostenklar.ch` moat overlap and completing external Swiss *Mietrecht* legal review. All financial/ops figures below are **[UNVALIDATED HYPOTHESES]** — `0` audits run, `0` customers at time of archive.

**Repository:** [`kvasir-inc/nebenkost`](https://github.com/kvasir-inc/nebenkost) · **Canonical name:** `NebenkoST` (Round 3 narrowed-spec working title: `MietPilot`)
**Wargame consensus (now superseded):** 5/5 unanimous · Mean score **91.2 / 135.0** · Round 3 winner #2 · **Independent post-audit: 71.0 / 135.0, D3 = 3 (auto-kill), D7 = 4 — KILL #14**
**Companion documents:** [`README.md`](README.md) · [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) · [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) · [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) · [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) · Sibling repo: [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter)
**Author of record:** Business Analyst (consolidated on behalf of the 5-specialist panel) · **Date:** 2026-12-31

---

## 1. Executive Summary

**NebenkoST** (concept — **archived, Kill #14**) was designed as the **ruleset-verified, quadrilingual compliance autopilot** for self-managing Swiss residential landlords (1–20 units across tiers): utility invoices and meter readings in, a statutory **OR Art. 257a–g / VMWG** settlement out — re-checked by a deterministic pre-send ruleset check, shipped with a bounded **Ruleset Verification Report (RVR)**, legal citations on every line, a shareable **Tenant Proof Portal**, ISO 20022 **QR-bill** settlement, and a year-round, contract-aware **OR Art. 269d Referenzzins / CPI rent-adjustment autopilot** keyed to the **BWO-published** reference rate.

- **Why-now claim (post-audit corrected):** 8+ free/cheap AI tenant-audit tools went live for Swiss tenants in 2025–2026. Every sloppy Excel settlement is now machine-auditable within minutes — but **Nebenkosten is NOT the #1 Schlichtungsverfahren topic**: per BWO primary statistics, explicit Nebenkosten completions were only **1,187 of 45,300 completed cases in 2024 (≈2.6%)** and **619 in H1 2025 (≈3.4%)** (`Mietzinserhöhung` #1, `Ordentliche Kündigung` #2). Landlord demand for compliance-grade output was a hypothesis our competitors' marketing supported qualitatively, not a verified pool.
- **Economics `[UNVALIDATED HYPOTHESIS]`:** CHF 0 funnel / **CHF 89 / 149 / 219 per year**, ~88–92% gross margin, Year-3 P50 solo net **CHF 165–210k** (P25 ~CHF 85–110k) at **~2.5–3.5 hrs/week** annualized — all unvalidated (`0` customers).
- **The moat — post-audit falsified:** `kostenklar.ch` already ships AI invoice-field extraction, allocation keys, automatic `Akonto` reconciliation, automatic Swiss-law checks, multi-property history and PDF export at **CHF 0 / CHF 9 per settlement / CHF 120 per year**. The claimed "superset at price parity" (bank-sync, seal, quadrilingual as the differentiators) collapsed under the audit; **D3 = 3 → auto-kill**.

**One-sentence thesis (as originally stated):** *Swiss tenant AI made every landlord settlement machine-auditable; the landlord who can evidence careful compliance — in the tenant's own language, with citations — holds a scarcity the market has not priced.* **Post-audit verdict: the scarcity thesis failed the competition test, and the "prove compliance" framing overstated what software can evidence.**

---

## 2. The 2026 Market Inflection

### 2.1 The demand shock our competitors manufactured
- **8+ live tenant-side NKA audit tools** (verified Dec 2026): veriloc.ch (CHF 9.90), mietheld.ch, reklamiere.ch (free → CHF 79/yr PRO), nebenkostenpruefen.ch (CHF 29), mietkosten.ch (CHF 19.90), lawgo.ch (CHF 29), kostenklar.ch (CHF 0 pre-check / CHF 29 CHECK) — plus **German-law tools** marketed into the same queries: nebenkosten.guru/ch (**€1.99 — explicitly German law, not a Swiss-law comparator**), nebify.de (€24.90, DE).
- German proof *of the model, not of Swiss demand*: 86% of 37,000 audited settlements defective (Mineko 2026 — **self-selected German sample, not a Swiss baseline**); DMB estimates ~50% defective; typical overcharge ≈ €565/tenant/yr. **No Swiss defect-rate study exists.**
- **Schlichtungsverfahren (BWO primary statistics, post-audit correction):** 2024 — 42,424 new / 45,300 completed; 2025 — 36,998 new / 35,677 completed. `Mietzinserhöhung` #1 (14,253 completed 2024; 2,964 H1 2025), `Ordentliche Kündigung` #2 (4,596 2024; 2,573 H1 2025); explicit **Nebenkosten completions only 1,187 in 2024 (620 H1 + 567 H2, ≈2.6%) and 619 in H1 2025 (≈3.4%)** — the earlier "43,000+/yr, Nebenkosten #1" claim repeated a secondary source (`nebenkostenpruefen.ch`) without checking BWO's table.
- 2.48M Swiss rented dwellings (BFS) — the highest renter share in Europe; the settlement regenerates **statutorily every year** (OR Art. 257c/257f). This statutory recurrence is real and was never in dispute.

### 2.2 The supply side we had to survive (Round 3 kill-screen)
Round 3 found every broad layer occupied: NKA core (kostenklar CHF 0/9/120 with AI document analysis; Gestorent "in allen Stufen"), rent adjustment (MietVault — free basis, reference-rate alerts (BWO-published rate), "Nebenkostenabrechnung-Assistent bald" on their roadmap; Fairwalter; dxImmo), Romandie (Arca — VD/GE/FR/NE/VS décomptes with ATF citations), Ticino (immoware conguagli), STWEG (etagia, EinfachSTWEG, Kring, LüHa, SyndIA — 6+ tools). **The panel therefore killed the broad "landlord suite" spec and locked a narrowed one** — and the post-audit review went further, killing even the narrowed spec (Kill #14). The full adjudication is in [`WARGAMING_CONSENSUS.md`](./WARGAMING_CONSENSUS.md) §4.

### 2.3 The surviving wedge — post-audit falsified
The Round-3 panel's four surviving-wedge arguments, and what the independent audit found:
1. ~~**kostenklar** is deliberately *no bank sync, no full property module*~~ — **FALSIFIED.** `kostenklar.ch` (`/vermieter`, `/preise`) already advertises settlement creation, automated invoice field extraction, allocation keys, **automatic `Akonto` reconciliation**, automatic Swiss-law checks, multi-property history and PDF export at CHF 0 / CHF 9 / CHF 120 per year. The residual difference (live bank-sync vs. imported statements, FR/IT, contract-aware 269d engine) was too thin to carry a `D3 ≥ 4` moat score.
2. **MietVault's NKA assistant is "bald"** — roadmap, not shipped (still true); irrelevant once the core moat collapsed.
3. **Arca is Romandie-only; kostenklar/Gestorent/MietVault are German-first** — the FR/IT quadrant remains linguistically underserved, but a language overlay is copyable and cannot anchor a moat on its own.
4. ~~**Nobody ships the adversarial pre-send audit as a trust artifact**~~ — **REFRAMED.** Self-testing against our own rule interpretation cannot evidence legal compliance or equivalence with third-party proprietary tools (and risks `UWG Art. 3` misleading-assurance liability). The customer-facing artifact becomes a bounded **Ruleset Verification Report** gated on independent *Fachanwalt SAV Mietrecht* review — an honest QA document, not a competitive seal.

**Post-audit scoring consequence:** with the kostenklar overlap confirmed, `D3 (Moat) = 3/10` → **Charter auto-kill (Kill #14)**; `D7 = 4/10` (assurance-claim and legal-premise risks). Post-audit score **71.0 / 135.0**.

---

## 3. Product Scope

### 3.1 MVP (Months 1–6) — the annual settlement engine
- **Deterministic OR 257a–g / VMWG engine:** the umlagefähig allow-list and allocation-key rules are **versioned data, not prompts**; allocation keys (m², heads, meter, consumption) computed in pure code with day-precise proration, vacancy-to-landlord logic, Akonto ledger, rappengenau rounding.
- **Ingestion:** upload/photograph utility bills and meter readings (mobile capture); **camt.053 Akonto-payment import & reconciliation** by QR-reference — the live bank-sync layer that kostenklar (import-only reconciliation) and MietVault lack.
- **Contract-aware onboarding:** lease-clause extraction to exactly five deterministic fields (billing period, cost items, allocation basis, Akonto terms, adjustment clause); confidence-gated; ambiguity → user selects from standard patterns, never AI-invented.
- **Ruleset Verification Pre-Send Check:** the finished draft is re-checked by a deterministic internal checker against **our codified Swiss-law rule set** (OR 257a legality, VMWG key limits, formal criteria). A clean draft ships with the bounded **Ruleset Verification Report (RVR)** — ruleset version, checks run, input hashes, timestamp, explicit limitations; **not** a compliance guarantee, **not** third-party-tool equivalence; gated on independent *Fachanwalt SAV Mietrecht* review.
- **Per-tenant output:** cited PDF (lease clause §, OR/VMWG article, invoice ID on every line) + **Tenant Proof Portal** (shareable, tenant-readable drill-down, expires with the limitation period) + **ISO 20022 QR-bill** for any balance.
- **DE / FR / IT / EN from day 1** (quadrilingual by construction — the l10n agent maintains all four from one corpus).

### 3.2 Phase 2 (Months 6–18) — the year-round retention engine
- **Contract-aware OR Art. 269d Referenzzins / CPI autopilot:** **BWO publication-watch agent** (hypothekarischer Referenzzinsatz, quarterly Mar/Jun/Sep/Dec under `Art. 12a VMWG` / `Zinssatzverordnung`; the SNB only surveys bank data on BWO's behalf) → per-contract legality check (baseline rate, baseline `LIK`, `Art. 18 VMWG` reservations, adjustment windows) → **official cantonal form pre-fill**, user signs. MietVault proved demand; our difference is contract-aware automation vs. generic alerts.
- **Fristen & Verjährung clock:** automatic tracking of settlement deadlines and the 5-year limitation — the compliance calendar no spreadsheet maintains.
- **camt.053 payment-drift signals** → "prepare a Mietzinsanpassung" nudges (retention hook between settlement seasons).

### 3.3 Phase 3 (Year 2+) — sequenced expansion, explicitly gated
- DE market (5.2–5.5M private landlords; BGB §556/BetV engine variant — a new legal corpus, funded by CH cashflow).
- STWEG/vZEV module **only** after ~500 properties under management — same settlement skeleton, new buyer (Verwaltungen), never before the core is defensible.

### 3.4 Explicit MVP non-goals (wargame-locked)
- ❌ **No STWEG assemblies** (etagia/EinfachSTWEG et al. occupy; different buyer).
- ❌ **No commercial mixed-use, no >20-unit portfolios** (decline with routing note — prevents bespoke onboarding).
- ❌ **No Mahnwesen / Betreibung** — a solo-dev product must never be one misconfiguration away from starting a debt-collection file.
- ❌ **No tenant dispute letters for sale** (the €1.99–29 commodity war; brand-firewall requirement, §8).
- ❌ No property suite against Fairwalter on Fairwalter's terms.

---

## 4. Pricing & Revenue Model

| Tier | Price | Contents |
|---|---|---|
| **Free funnel** | CHF 0 | Unbranded tenant-style pre-check diagnostic (SEO magnet; see §5) — never a paid product |
| **Solo Landlord** | **CHF 89/yr** | 1–2 units, unlimited tenants: full settlement engine, Pre-Send Ruleset Check, QR-bill, portal |
| **Portfolio Landlord** | **CHF 149/yr** | Up to 10 units: + bank-sync (camt.053), Referenzzins/CPI engine, Fristen clock |
| **Plus** | **CHF 219/yr** | Up to 20 units: + multi-property batch runs, fiduciary share-link, priority l10n support |

- **Unit economics `[UNVALIDATED HYPOTHESIS]`:** ~88–92% gross margin; annual billing aligned to the statutory cycle (negative working capital); logo churn bounded by the annual regeneration + year-round alert layer; blended ARPU ≈ CHF 135/property/yr.
- **Projections `[UNVALIDATED HYPOTHESIS — 0 customers]`:** Y3 P50 solo net **CHF 165–210k** (≈ 1,400–1,800 properties), P25 **CHF 85–110k**; bootstrap capital < CHF 5k; break-even ~180–220 properties.
- **Pricing discipline — post-audit falsified:** the plan "calibrated *above* kostenklar (CHF 120/yr, manual, no bank sync) for a superset" assumed kostenklar lacked automation. The audit found kostenklar already ships automated invoice extraction, `Akonto` reconciliation and Swiss-law checks at CHF 0/9/120 — the superset premise is false, and with it the pricing rationale.

---

## 5. Zero-Sales-Team Go-To-Market

**Engine 1 — the unbranded CHF 0 Pre-Check funnel (programmatic SEO).**
A separate, unbranded diagnostic utility: *"Prüfen Sie, was KI-Mieter-Checker an einer Nebenkostenabrechnung markieren."* Upload-or-answer flow → instant flag summary against OR 257a/VMWG rules. It **never** names the landlord product, **never** harvests tenant documents for landlord marketing, and **never sells dispute letters**. Landlord-side landing pages convert the same search demand with the inverted pitch: *"Ihre Mieter prüfen mit KI. Senden Sie eine Abrechnung, die sie übersteht."*

**Engine 2 — Romandie/Ticino/DE search capture.**
Per-canton × per-language long-tails: "décompte de charges Vaud modèle", "SBB Ticino conguagli", "Nebenkostenabrechnung Zürich Frist" — thousands of queries where incumbents are absent or monolingual. The BFS rent-statistics press cycle (every March) and **BWO quarterly reference-rate publications** (Mar/Jun/Sep/Dec) are permanent earned-media hooks. *(Note: "Nebenkostenabrechnung Frist" queries exist because tenants/landlords believe a deadline exists — the product content must correct that belief per the post-audit legal review, not exploit it.)*

**Engine 3 — Fiduciary/Régie small-client overflow referrals.**
Treuhand firms and small Régies routinely refuse micro-landlords (unprofitable at CHF 200–400/hr). NebenkoST becomes their referral link instead of a rejection — the same overflow-referral pattern validated for Flusswächter's fiduciary channel, at zero CAC. (Distinct from Flusswächter's fiduciary *white-label* product; no channel conflict — see [`WARGAMING_CONSENSUS.md`](./WARGAMING_CONSENSUS.md) §6.)

**First 100:** funnel SEO + 20 landlord-community content placements (HEV-adjacent blogs, r/Switzerland, regional forums). **First 1,000:** programmatic pages + referral links + the Ruleset Verification Report appearing on tenant portals across Switzerland (every tenant portal view is an impression with the landlord as the messenger).

### 5.4 Funnel math (the stages, in numbers)

| Stage | Mechanism | Target | Conversion assumption |
|---|---|---|---|
| Free pre-check completions | Programmatic SEO (canton × language long-tails) | 1,500/mo by M6, 4,000/mo in Q1 season | 3–5% waitlist capture |
| Waitlist → paying landlord | Seasonal launch + "tenant AI" positioning | 20–30% at Q1 | — |
| Tenant-portal virality | Each paying property exposes the product to 2–8 tenants | 5–10% of new landlords via portal/word-of-mouth by Y2 | compounding |
| Fiduciary/Régie overflow | Referral links replacing rejections | 25–40 referrers by M18 | 2–6 properties each |
| Blended CAC | Near-zero (organic-dominant) | — | LTV:CAC > 8x |

### 5.5 End-to-end user journey (landlord, one annual cycle)
1. **Discovery:** SEO page or fiduciary referral → unbranded pre-check → "here's what tenant AI would flag" → landlord landing.
2. **Setup (30 min):** property + tenants; lease upload → 5-field clause extraction; last year's numbers as opening balances.
3. **Annual run (20–45 min):** utility bills + meter photos in; camt.053 Akonto auto-matching; allocation keys confirmed (one click over 4 standard patterns).
4. **Armor:** Ruleset-verification pre-send check runs; Ruleset Verification Report issued; cited per-tenant PDFs + Tenant Proof Portal links + QR-bills rendered.
5. **All year:** Referenzzins/CPI watch fires only when *this* landlord's contracts have a lawful adjustment window; cantonal form pre-filled; Fristen/Verjährung clock ticks silently.
6. **Renewal:** the annual invoice lands against a year of alerts and one clean, uncontested settlement season — renewal is the default, not a decision.

### 5.6 Competitive positioning (verified Dec 2026, narrowed-spec lens)

| Player | What they have | What they lack (post-audit view) |
|---|---|---|
| kostenklar.ch (CHF 0 / CHF 9 per settlement / CHF 120 per yr Pro / CHF 29 tenant CHECK) | Guided NKA flow, **automated AI invoice field extraction**, allocation keys, **automatic `Akonto` reconciliation**, automatic Swiss-law checks, multi-property history, PDF export, tenant pre-check | Live bank-sync, FR/IT/EN, contract-aware 269d engine. **Post-audit: this row is direct overlap — the reason for Kill #14** |
| MietVault (free basis) | Reference-rate alerts (BWO-published rate), Fristenkalender, Mietzins-Check | NKA assistant "bald" (roadmap); no settlement engine shipping |
| Gestorent | KI suite incl. Mietzinserhöhung "in allen Stufen", NKA, QR | Manager-oriented; German-first; no ruleset-verification artifact |
| Fairwalter (CHF 29+/mo) | Mietzinsanpassung + amtliches Formular, STWEG module | Demo-gating, 12-month locks, professional segment — not micro-landlord self-serve |
| Arca (VD/GE/FR/NE/VS) | Canton-aware décomptes, ATF citations, QR-factures | Owner/régie management tool; FR only |
| immoware (Ticino) | Conguagli CATEF, QR, ISO 20022 | General Ticino suite; not IT-language micro-landlord settlement + Referenzzins |
| Mietpult / VermieterNavi | CHF 89 one-off / CHF 390 licence | Print/PDF-era, no bank sync, no AI, no portal |
| veriloc.ch (CHF 9.90) / mietkosten.ch (CHF 19.90) / reklamiere.ch (free → CHF 79/yr PRO) / nebenkostenpruefen.ch (CHF 29) / lawgo.ch (CHF 29) | Swiss-law tenant-side audits | Tenant-side only; but they define the price ceiling of anything audit-shaped |
| nebenkosten.guru (€1.99, German law) / nebify.de (€24.90, DE) | Commoditized letter generation | **German law — not Swiss-law comparators** |

---

## 6. Solo-Dev + AI-Agent Operating Playbook (~2.5 hrs/week annualized)

### 6.1 Workload shape and budget
| Period | Load | Content |
|---|---|---|
| **Q1–Q2 surge** (settlement season) | ~4–5 hrs/wk for 8–10 weeks | Batch review of generated settlements (10–15 min/property, push-approved), Q&A digest triage |
| **Rest of year** | ~1.5 hrs/wk | Extraction-confidence dashboard (20 min), Referenzzins watch review (15 min/mo), support digest (15–30 min), spec/regulation watch (15 min) |
| **Annualized** | **~2.5–3.5 hrs/wk** | The Q1 spike is absorbed by batch infrastructure + annual-billing discounts, not by founder hours |

### 6.2 Support-elimination SOPs
1. **≤3 batched questions/yr per property:** every ambiguity the extraction agent flags accumulates into at most three plain-language questions asked once per settlement cycle — the user is never interrupted in real time.
2. **Deterministic-only artifacts:** no LLM-generated content anywhere a statute cares; the LLM layer extracts, classifies, translates and explains — it never allocates, computes, or drafts legal positions.
3. **User-confirmed allocation keys:** the engine proposes from 4 standard patterns; the user confirms with one click; the confirmation is logged in the document's citation trail.
4. **Decline gates:** commercial/mixed-use, >20 units, exotic Statuten-level structures → polite decline with routing note (to a Treuhänder or — in portfolio overlap — to the user's own fiduciary).
5. **Template-only tier-1:** answers cite the calculation trace ("show-the-math, not hallucination"); anything resembling legal interpretation gets the boundary statement + Mieterverband/HEV resource links.
6. **In-document liability defusal:** every settlement carries its own source citations and the standing disclaimer — the document defends itself, which is also the support strategy.

### 6.3 AI-agent fleet roster
Onboarding agent (lease-clause extraction, confidence-gated) · Extraction agent (bills, meter photos) · Standards-watch agent (OR/VMWG/MWG revisions, **BWO quarterly reference-rate publications**, cantonal form changes) · l10n agent (DE/FR/IT/EN from one corpus) · Tier-1 support agent (calculation-trace-cited) · Batch-run agent (Q1 surge orchestration, push approvals) · Funnel agent (unbranded checker operations, programmatic SEO pages).

### 6.4 The Q1 surge, week by week (why it stays at ~4–5 hrs/wk even at peak)
| Week (Jan–Mar) | Batch-run state | Founder touches |
|---|---|---|
| W1–2 | Agent ingests prior-year invoices en masse; extraction queues fill | 1× confidence dashboard review (30 min); exception batch (60 min) |
| W3–6 | Deterministic engine generates draft settlements property-by-property | Push-approvals (10–15 min/property, batched); ≤3-questions digests (30 min/wk) |
| W7–8 | Ruleset-verification checks run on every draft; RVRs issued; QR-bills rendered | Spot-QA 10% sample (45 min); support digest (45 min) |
| W9–10 | Tenant portals live; payments reconcile via camt.053 | Payment-drift flags review (30 min) |
| **Total surge load** | ~90% of annual document volume | **~4–5 hrs/wk for 8–10 weeks, then ~1.5 hrs/wk** |

The surge is *scheduled*, not emergent — infrastructure is sized for 10× annual volume in Q1, and annual-billing discounts shift cash flow to match.

### 6.5 The three structural choices that keep ops passive
1. **No bank APIs at launch:** camt.053 file import first (every Swiss e-banking exports it); aggregator integration only in the CHF 149/219 tiers after stability is proven.
2. **The document defends itself:** citations on every line mean tenant questions are answered by the artifact, not by the founder.
3. **Decline-gates as a growth strategy:** every declined edge case (commercial, >20 units, STWEG, Mahnwesen requests) is a support ticket that never exists.

---

## 7. Legal & Brand-Firewall Boundaries

| Boundary | Status | Mechanism |
|---|---|---|
| Legal-services boundary | **Clean** | Document-generation software executing the landlord's own inputs; prominent disclaimer; allocation rules encoded from published OR/VMWG guidance; "check your lease clause" prompts — no advice |
| Debt-collection liability | **Eliminated by exclusion** | No Mahnwesen, no Betreibung, no payment chasing in any tier |
| Double-agency perception (audit vs. produce) | **Eliminated by firewall** | Unbranded tenant checker: separate utility, no cross-linking, no data reuse for targeting; aggregate anonymized error-class frequencies may inform the landlord engine's allow-lists — never individual exposure |
| Tenant data (revDSG/nFADP) | **Clean by design** | Swiss-hosted; tenant portal links expire with the limitation period; no third-party marketing use of member/tenant data |
| FINMA / licensing | **Clean** | No payment custody — settlements render QR-bills the landlord's own bank processes |
| Anti-collision (kvasir-inc) | **Zero overlap** | No overlap with Koatschy, AccessProof, Verklar, ComplyPass, HealthBridge, ExitPass, LexHerit, Counterweight, Watchstone — and none with `Flusswächter`'s spend-analytics domain |

---

## 8. Risk Register (top 6)

| # | Risk | Likelihood | Impact | Mitigation / kill trigger |
|---|---|---|---|---|
| R1 | Wrong allocation key → contested settlement | Medium | High | Conservative allow-lists, mandatory user confirmation, in-document citations; residual risk is the user's own input — stated in-product |
| R2 | MietVault ships its "bald" NKA assistant with bank sync | Medium | High | Speed: ship the bank-sync-first engine + bounded ruleset report before their roadmap lands; win on quadrilingual depth they lack |
| R3 | Q1 surge exceeds batch capacity / founder hours | Medium | Medium | Batch infrastructure sized for 10x; push-approval UX; annual-billing smoothing; surge-hour alarm |
| R4 | kostenklar adds bank sync + FR/IT | Medium | Medium | Differentiate on the bounded ruleset report + Referenzzins automation + quadrilingual corpus; their stated non-goals are our roadmap window — **post-audit: this risk materialized in substance; the differentiation was judged insufficient (Kill #14)** |
| R5 | Seasonality cash-flow trough (Q3–Q4) | High | Low | Referenzzins/CPI alerts + Fristen clock keep value and renewals alive; annual upfront billing |
| R6 | Brand-firewall breach (funnel ↔ landlord product) | Low | Fatal | Separate brands/domains, no data reuse for targeting, firewall audit in every release checklist |

---

## 9. Measurable 30/90/180-Day Validation & Kill Criteria

| Horizon | Must-true checkpoints | Kill criteria (any one) |
|---|---|---|
| **Day 30** | Unbranded pre-check live in DE/FR/IT; ≥ 1,000 completed free checks; ≥ 3% email capture into the landlord waitlist; settlement engine passes a 50-settlement pilot audit (self-audit vs. published OR/VMWG rules) | FR/IT search capture unmeasurable (< 50 sessions/mo after content push); pilot audit defect rate > 5%; funnel-to-waitlist conversion < 1% |
| **Day 90** | ≥ 50 paying landlord subscriptions; ruleset-verification pass-rate ≥ 95% on first-run settlements; tenant-portal dispute/complaint rate < 2%; first Régie/fiduciary referral links live | < 25 paying; ruleset-verification pass-rate < 90%; > 5% of settlements formally contested within 60 days |
| **Day 180** | ≥ 250 properties under management; ≥ CHF 25k ARR run-rate; Referenzzins engine shipped and driving ≥ 20% of logins in off-season months; churn on first annual cohort < 20% | < 120 properties; off-season engagement < 10% (retention thesis falsified); a competitor ships bank-sync + bounded ruleset report + FR/IT simultaneously (moat collapsed → merge scope with Flusswächter rails per [`WARGAMING_CONSENSUS.md`](./WARGAMING_CONSENSUS.md) §6) |

**Standing kill rule (charter):** steady-state breach of 5 hrs/week for two consecutive months, or any brand-firewall/liability breach, triggers immediate scope rollback review.

### 9.1 Metric definitions (so kill criteria can't be gamed)
- **Property under management:** a paid subscription covering ≥ 1 residential unit, 30+ days after first payment.
- **Ruleset-verification pass-rate:** share of generated settlements clearing the deterministic pre-send ruleset check without human intervention — the engine's health metric (internal QA only; not a legal-compliance measure).
- **Contested-settlement rate:** share of issued settlements formally disputed by tenants within 60 days — target < 2%.
- **Off-season engagement:** share of active subscriptions with ≥ 1 alert interaction per quarter (Referenzzins/Fristen) — the retention thesis metric.
- **Steady-state hours:** weekly founder time notes, annualized; the Q1 spike is averaged in, not excluded.

### 9.2 The one-sentence stress test
If MietVault (or kostenklar) ships bank-sync + NKA engine + FR/IT simultaneously before our 90-day checkpoint, the differentiation window has closed; the pre-agreed fallback is consolidation onto shared Flusswächter rails (settlement as a fiduciary-channel module) per [`WARGAMING_CONSENSUS.md`](./WARGAMING_CONSENSUS.md) §5–6 — not a feature war against funded incumbents.

## 9.A What the customer receives — the settlement pack & the year around it

**The annual settlement pack (per tenant):**
1. **The cited settlement PDF** — every line carries its evidence chain: lease clause §, OR Art. 257a–g / VMWG citation, source invoice ID, allocation-key math shown to the rappen. The document is designed to be *read by an adversary* and survive.
2. **The Ruleset Verification Report** — a signed, bounded audit report stating the settlement passed the built-in deterministic ruleset check (ruleset version, checks run, input document hashes, timestamp) with an explicit limitations block: no legal-compliance guarantee, no third-party-tool equivalence, gated on independent *Fachanwalt SAV Mietrecht* review; attached to the PDF and referenced in the portal.
3. **The Tenant Proof Portal link** — shareable, tenant-readable drill-down ("how my CHF 412.30 was computed"), per-position explanations in the tenant's language; expires with the limitation period.
4. **The QR-bill** — ISO 20022 payment part for any balance, reference-matched to the camt.053 Akonto ledger.
5. **The landlord's summary sheet** — multi-tenant overview, vacancy costs isolated, year-over-year deltas, and the Verjährung clock for every open item.

**The other 9 months (why the subscription renews):**
- **Referenzzins watch:** when the **BWO** publishes the quarterly *hypothekarischer Referenzzinsatz* (Mar/Jun/Sep/Dec), the engine checks every contract's adjustment clause (baseline rate, baseline `LIK`, `Art. 18 VMWG` reservations) and fires only for lawful windows — with the official cantonal form pre-filled.
- **CPI/indexed-contract watch** for contracts with index clauses.
- **Fristen clock:** settlement-deadline and 5-year limitation tracking per tenant and per property.
- **Payment-drift signals** from camt.053 reconciliation: a tenant's Akonto shortfall becomes a quiet dashboard note — never an automated dunning letter (excluded by design).

## 9.B Trust architecture (why landlords will believe a no-brand founder)

| Mechanism | Purpose |
|---|---|
| Deterministic engine, versioned legal data | OR/VMWG rules are data with release notes — never LLM judgment |
| Adversarial Pre-Send Audit + bounded Ruleset Verification Report | The product re-checks its own output before the tenant's tools can — and reports exactly what was checked, with limitations |
| Per-line citations | Every number answers "says who?" inside the document |
| User-confirmed allocation keys (logged) | The landlord's confirmation is part of the audit trail |
| `< 2%` contested-settlement target, measured | The quality claim is a tracked metric, not marketing |
| Unbranded funnel firewall | No double-agency perception — the checker never knows the landlord product exists |

## 9.C Build sequence & MVP milestones (12-week core)

| Sprint | Deliverable | Exit criteria |
|---|---|---|
| 1–2 | Deterministic allocation engine (OR 257a–g allow-list, keys, proration, Akonto) | 50 real historical settlements reproduced without defects |
| 3–4 | Invoice/meter extraction agent with confidence gates; lease-clause 5-field extractor | <5% human-touch rate on pilot corpus |
| 5–6 | Pre-Send ruleset-verification checker + cited PDF generation + bounded Ruleset Verification Report | Checker catches 100% of seeded defect corpus |
| 7–8 | Tenant Proof Portal + QR-bill rendering + camt.053 Akonto matching | Pilot: 10 friendly landlords complete full annual runs |
| 9–10 | FR/IT l10n from single corpus; unbranded pre-check funnel live | Quadrilingual parity audit passed |
| 11–12 | Referenzzins engine v1 (BWO feed watch + 269d window math + form pre-fill) | Contract-aware alert correctness on 100 synthetic contracts |
| 13+ | Portfolio tier, Fristen clock GA, Régie referral program | 90-day validation checkpoint (§9) |

## 9.D Assumptions register (`[A]` — flagged for challenge, as the wargame requires)

| # | Assumption | Basis | Sensitivity if wrong |
|---|---|---|---|
| A1 | CH private-landlord count ~200k, ~40% self-managing 1–10 units | BFS building-statistics pattern; Market Analyst R1 data-gap flag | SAM scales linearly; even a 50% haircut keeps Y3 P50 in the CHF 120k+ band |
| A2 | Swiss NKA defect rate ≈ German 43–86% benchmark | **No Swiss study exists; Mineko's 86% is a self-selected German sample, not a Swiss baseline** (post-audit correction) | Lower defect rate → weaker fear-based conversion; mitigated by statutory-obligation framing (the settlement must be produced regardless) |
| A3 | Referenzzins windows recur often enough to drive off-season engagement | The BWO-published reference rate moved repeatedly 2022–2025; BFS LIK series | Low-rate-stability scenario → weight shifts to Fristen clock + annual cycle; tracked at the 180-day kill metric |
| A4 | Régie/fiduciary overflow referrals materialize without formal partnerships | Documented pattern: managers declining micro-clients | Slow referral ramp → SEO carries growth alone (modeled in §5.4) |
| A5 | Annual billing at CHF 89–219 clears the "buy once" anchor (Mietpult CHF 89) | Annual = staying current + ruleset report + bank sync vs. print-era incumbents | Price sensitivity → tier mix shifts ARPU down ~15%; break-even moves to ~260 properties |

Every `[A]` above maps to a tracked metric in §9 — no assumption is allowed to fail silently.

---

## 10. Document Map (all 7 repository files)

- **This repository (`kvasir-inc/nebenkost`):** [`README.md`](README.md) · [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) (this file) · [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) · [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) · [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) · [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md)
- **Portfolio sibling (`kvasir-inc/flusswaechter`):** [Repository](https://github.com/kvasir-inc/flusswaechter) · [Business Plan](https://github.com/kvasir-inc/flusswaechter/blob/main/BUSINESS_PLAN.md) · [Wargaming Consensus](https://github.com/kvasir-inc/flusswaechter/blob/main/WARGAMING_CONSENSUS.md)
