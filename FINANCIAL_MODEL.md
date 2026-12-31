# NebenkoST — FINANCIAL_MODEL.md

> **⚠️ POST-AUDIT STATUS: KILLED / ARCHIVED (Kill #14 of 15 — Post-Audit Score `71.0 / 135.0`, `D3 Moat = 3/10` Auto-Kill).** **Every figure in this model is an `[UNVALIDATED HYPOTHESIS]`** — `0` audits run, `0` customers, no measured churn, no measured conversion. The model is retained solely as a corrected planning artifact; the `kostenklar.ch` competitive anchor (§2.2) is the post-audit-corrected row that killed the concept.

**Repo:** `kvasir-inc/nebenkost` · **Document class:** Institutional-grade financial model · **Date:** December 2026
**Companion documents:** `README.md`, `BUSINESS_PLAN.md`, `VALUE_PROPOSITION.md`, `MARKET_POTENTIAL.md`, `TECHNICAL_ARCHITECTURE.md`, `WARGAMING_CONSENSUS.md`
**Tagging:** `[E]` = empirical, externally verifiable benchmark (source named) · `[A]` = modeled assumption, sensitivity-tested below · **`[UNVALIDATED HYPOTHESIS]` = every modeled output below**.

---

## 1. Model Summary (Board View)

| Metric | Y1 | Y2 | Y3 (P50) | Y3 (P25 stress) |
|---|---:|---:|---:|---:|
| Annual billings (landlord-years sold) | 420 | 1,150 | 1,700 | 850 |
| Exit active landlords | 420 | 1,150 | 1,700 | 850 |
| Exit ARR (CHF) | ~53,000 | ~147,000 | **~221,000** | ~104,000 |
| Blended gross margin | 88.9% | 89.7% | 90.2% | 89.0% |
| Fixed overhead (CHF) | 10,500 | 12,000 | 13,500 | 11,500 |
| **Pre-tax founder profit (CHF)** | **~36,500** | **~119,800** | **~186,000** | **~80,900** |
| After mandatory AHV/IV/EO (CHF) `[A]` | ~34,000 | ~113,000 | **~180,000** | **~75,000** |
| Annual churn (renewal-cohort) | ~20% | ~19% | ~18% | ~28% |
| Blended LTV:CAC | ~9–11x | ~10–13x | **~12x** | ~7x |
| Founder hours/week (steady-state) | 6–8 (build+launch) | 3–4 | **~2.5–3.5** | 4–5 |

Bootstrap capital requirement: **< CHF 3,500** total pre-revenue (§7). Annual-upfront billing = structurally **negative working capital** (cash before service; §4.2).

---

## 2. Pricing Architecture & December-2026 Market Re-Calibration

### 2.1 Tiers (locked per `WARGAMING_CONSENSUS.md` §3)

| Tier | Price | Scope |
|---|---|---|
| **Free Pre-Check Funnel** | **CHF 0** | Unbranded diagnostic: *"Test what tenant AI checkers flag in a Nebenkostenabrechnung"* — anonymous scan shows *that/how many* issues exist, no letter, no document output. **Deliberately refuses the tenant-letter price war** (Swiss-law tools at CHF 9.90–29: `kostenklar` CHF 29 CHECK, `veriloc` CHF 9.90, `mietkosten` CHF 19.90, `nebenkostenpruefen` CHF 29; **German-law** tools `nebenkosten.guru` €1.99, `nebify` €24.90; 8+ live checkers, Dec 2026). Sells nothing to tenants; routes self-managing landlords to the production tool. |
| **Solo Landlord** | **CHF 89/yr** | 1–2 units. Annual NKA run: invoice/photo ingestion → deterministic **OR Art. 257a–g / VMWG** allocation engine → per-tenant cited PDF + **Pre-Send Ruleset Verification check** (bounded **Ruleset Verification Report** — no compliance guarantee, no third-party equivalence) + **Tenant Proof Portal** + **QR-bill** settlement. |
| **Portfolio Landlord** | **CHF 149/yr** | Up to 10 units. Everything in Solo **+ `camt.053` Akonto-payment reconciliation**, **year-round OR Art. 269d `Referenzzins` / CPI rent-adjustment watch** (quarterly cantonal reference-rate monitoring + official cantonal form pre-fill + 1-tap approval), multi-property history & year-over-year cost-driver comparison. |
| **Plus Landlord** | **CHF 219/yr** | 11–20 units. Portfolio scope + per-building cost-center split, proration across mid-year tenant changes, consolidated audit trail export for the Steuererklärung/Verwaltungsrat. |

**Explicitly excluded from scope & pricing (consensus kill conditions):** STWEG assemblies (`etagia`/`EinfachSTWEG` already occupy), commercial mixed-use, >20-unit portfolios, automated Mahnwesen/Betreibung (debt-collection liability trap). Every exclusion is also a *support-surface exclusion* — see `BUSINESS_PLAN.md`.

### 2.2 Competitive anchoring `[E]`

| Competitor | Price | What they are | NebenkoST's wedge |
|---|---|---|---|
| **kostenklar.ch** (CH, live) | **CHF 0** (calculation + check) / **CHF 9** per settlement / **CHF 120 per yr Pro** (multiple properties, unlimited settlements, multi-property history) / **CHF 29** tenant-side CHECK; **automated invoice field extraction, allocation keys, automatic `Akonto` reconciliation, automatic Swiss-law checks, PDF export** — post-audit corrected; DE-only UI | **Direct overlap on the core workflow — post-audit Kill #14 trigger.** The prior row ("manual data entry", "no Akonto reconciliation") was wrong. Residual deltas (live bank-sync, FR/IT, contract-aware 269d engine) were judged too thin for a `D3 ≥ 4` moat |`[E; kostenklar.ch/vermieter + /preise, Dec 2026 — post-audit verified]` |
| **Mietpult** | CHF 49 one-off / CHF 89–249/yr | Print/PDF-era licence, no bank sync, no AI, no portal | We sell *staying compliant against tenant AI*, not a one-time document |
| **Fairwalter** (W&W-owned) | **CHF 348+/yr** (CHF 29/mo), 12-month lock, demo-gated | Professional-verwaltung-adjacent suite | They up-priced away from the 1–10-unit self-serve landlord; we own the segment they reject |
| **VermieterNavi** | CHF 390 one-time + CHF 90–290 modules | Desktop-era licensing | Subscription beats shelfware for annual statutory cycles |
| **Traditional property managers** | **CHF 150–400/unit/yr** `[E; R1 market research]` | Full outsourcing incl. human dunning | For the micro-landlord, we are 8–30x cheaper per unit with better dispute-proofing |
| **Tenant-side AI checkers** (8+ live; Swiss-law tools CHF 0–29: `kostenklar` CHF 0/29, `veriloc` CHF 9.90, `mietkosten` CHF 19.90, `nebenkostenpruefen` CHF 29, `reklamiere` free/CHF 79 PRO, `lawgo` CHF 29; **German-law tools** `nebenkosten.guru` €1.99, `nebify` €24.90) | The *demand generator*: every sloppy Excel NKA can now be machine-flagged by tenants | The **Pre-Send Ruleset Verification check** was designed against this attack surface — but post-audit: no third-party-tool equivalence is claimable, and the bounded RVR needs independent *Fachanwalt SAV Mietrecht* review |

**Pricing logic `[A]` — `[UNVALIDATED HYPOTHESIS]`, and the premise the audit falsified:** the Portfolio tier at CHF 149/yr ≈ 2.1x Kostenklar Pro was justified by "replaces 20–60 hrs of manual work/yr and produces a *dispute-hardened* artifact" for a landlord facing one 30-day Widerspruch cycle. **Post-audit: kostenklar is not manual** (automated extraction + `Akonto` reconciliation), and the "30-day Widerspruch cycle" framing rested on the false `OR 257d` premise. What remains true: annual billing aligns cash with the statutory cycle that regenerates **every year by law** (OR 257a) — necessary, but not sufficient to save the moat.

---

## 3. Per-Landlord COGS & Gross Margin (~89–92%)

### 3.1 Variable COGS per landlord per year (CHF)

| Component | Solo (89) | Portfolio (149) | Plus (219) |
|---|---:|---:|---:|
| OCR/multimodal LLM extraction of annual invoices (10–40 supplier bills/photos; confidence-gated; batch API, small-model first) | 2.20 | 3.60 | 5.20 |
| Tenant-Ruleset-Verification pass (deterministic re-check of draft against the internal Swiss-law ruleset — bounded RVR output) | 0.80 | 1.20 | 1.80 |
| `camt.053` parsing + reconciliation compute (Portfolio/Plus) | — | 0.50 | 0.90 |
| BWO reference-rate watch (4 quarterly rate checks + form pre-fill) | — | 0.60 | 0.60 |
| Swiss-hosted storage of settlement artifacts + tenant portal (variable slice) | 0.90 | 1.30 | 1.90 |
| QR-bill generation (deterministic, ~CHF 0.01/settlement) | 0.10 | 0.15 | 0.25 |
| Transactional e-mail (tenant portal invitations, deadline notices) | 0.30 | 0.40 | 0.60 |
| **Subtotal technical COGS** | **4.30** | **7.75** | **11.25** |
| Paddle MoR fee ~5% + CHF 0.50 on the single annual transaction, absorbing global + CH VAT admin `[A; Paddle published pricing]` | 4.95 | 7.95 | 11.45 |
| *(Alt: Stripe 2.9% + CHF 0.30 + TWINT 1.9% + CHF 0.30 for Swiss-trust checkout — ~3.2–3.5% but VAT admin stays with us; used only as secondary option)* | | | |
| **Total COGS** | **9.25** | **15.70** | **22.70** |
| **Gross margin** | **89.6%** | **89.5%** | **89.6%** |

- Fixed infrastructure (Swiss VPS/DB CHF 60–120/mo, batch Q1 compute headroom) sits in fixed overhead (§7), not per-landlord COGS.
- **Blended gross margin: ~88.9% (Y1) → ~90.2% (Y3)** as Portfolio/Plus mix rises from ~45% to ~55% of billings (higher tiers amortize the fixed LLM overhead of the audit pass) `[A]`.
- The Q1 batch surge (§4) is pre-budgeted: processing ~1,000 landlords' annual runs in a 10-week window costs ~CHF 1.2k in LLM credits at P50 volumes — provisioned monthly across the year (CHF 100/mo reserve) `[A]`.

### 3.2 Net contribution per landlord-year

| Tier | Price | COGS | Contribution |
|---|---:|---:|---:|
| Solo | 89 | 9.25 | **79.75** |
| Portfolio | 149 | 15.70 | **133.30** |
| Plus | 219 | 22.70 | **196.30** |

---

## 4. Seasonality & Cashflow Curve

### 4.1 The statutory calendar is the demand calendar `[E; OR 257a/VMWG cycle]`
- **Q1–Q2 (Jan–Jun): ~65% of new annual billings** `[UNVALIDATED HYPOTHESIS]`. Landlords face the annual settlement duty; press waves (Finanztip/K-Geld/Beobachter NKA checklists every winter) drive peak SEO intent exactly when the funnel would convert. **Post-audit correction: there is no 30-day tenant contest clock** (`OR 257d` is payment arrears, not settlement contests), and BWO statistics show Nebenkosten is a minority Schlichtungsverfahren topic (1,187 completions in 2024; 619 in H1 2025) — the seasonal-demand framing rests on the statutory production duty, not on dispute volume.
- **Q3–Q4 (~35%): BWO/`Referenzzins` wave.** The **BWO** re-publishes the *hypothekarischer Referenzzinsatz* quarterly (Mar/Jun/Sep/Dec, `Art. 12a VMWG` / `Zinssatzverordnung`); Q3–Q4 rate movements trigger Mietzinsanpassung evaluations (Portfolio tier) — the built-in re-engagement hook that fights off-season churn and sells the Portfolio upgrade (`[A]` anchored on quarterly publication cadence `[E; BWO publication cycle]`).
- **Cash smoothing by design:** annual upfront billing converts the Q1–Q2 signup surge into cash covering the *full year* of COGS+overhead — worst-month cash position positive from M3 `[A; modeled]`. No revenue is recognized on unearned billings in the management accounts; founder profit accrues evenly.

### 4.2 Churn curve (annual renewal product)
- Modeled renewal retention: **80–82%/yr P50** (Y1 80%, improving to 82% as Referenzzins watch + portal stickiness compound); **72% P25** (Kostenklar free tier + mietchecker localization erode marginal accounts).
- Churn concentrates in the 4 weeks *after* the annual run completes ("job done" cliff) → countered by: Verjährung clock, next-period Akonto tracking (Portfolio), Q3 Referenzzins alert, and early-bird renewal pricing (−10% for re-up in Q4).
- **Lifetime at 18% annual churn = 5.6 yr** `[A]`.

---

## 5. Dual-Funnel CAC Math (LTV:CAC > 8x)

### 5.1 Funnel mechanics
1. **Free Pre-Check (CHF 0, unbranded)** ranks on the seasonal query cluster: "Nebenkostenabrechnung prüfen", "Widerspruch Nebenkosten Frist", per-canton programmatic pages ("Nebenkostenabrechnung Zürich/Bern/Lausanne: Fristen, Vorlage"), FR: "décompte de charges contestation", IT: "Sintesi delle spese accessorie".
2. **40,000–80,000 seasonal organic sessions/yr** (P50; built from German-incumbent content footprints + Swiss press-cycle behavior) `[A; R1-R2 SEO reach modeling]`.
3. **Landlord conversion 0.8–1.5% of sessions** (the checker's CTA: *"So produzieren Sie eine Abrechnung, die jeder Mieter-KI-Check besteht"* → Portfolio tier demo) → **320–1,200 landlord signups/yr at near-zero cash CAC**.
4. **Language-region expansion:** DE ~70%, FR ~22%, IT ~8% of traffic at maturity; FR/IT pages face materially thinner competition (Kostenklar & German incumbents are DE-first) → 2–3x conversion on the same content effort `[A]`.

### 5.2 CAC & LTV:CAC

| Channel | CAC per paying landlord | Share of Y3 billings |
|---|---:|---:|
| Free Pre-Check funnel (organic) | **CHF 18–30** (content production amortized) | ~70% |
| Programmatic SEO pages (per canton × language × topic) | CHF 25–45 | ~20% |
| Partner loops (Mieterverband-adjacent blogs, HEV regional content, treuhand referrals) | CHF 40–60 | ~10% |
| **Blended CAC** | **< CHF 35** `[A]` | 100% |

- Blended ARPU: ~CHF 126/yr at Y3 mix (50% Solo / 40% Portfolio / 10% Plus) `[A]`.
- LTV (margin-adjusted, 5.6-yr lifetime): 126 × 5.6 × 0.90 ≈ **CHF 635**.
- **LTV:CAC ≈ 18x P50 headline; conservatively reported as ~12x using a 3-yr truncated lifetime (CHF 340 LTV) `[A]`.** Both readings clear the >8x mandate with wide margin — this is the cheapest-acquisition product in the entire 15-idea wargame, and the P25 case still holds ~7x.

---

## 6. 36-Month P50 Base Case & P25 Stress-Test

### 6.1 P50 billings build (landlord-years sold per year) — `[UNVALIDATED HYPOTHESIS]`

| | Billings | Composition | Revenue (blended ARPU) |
|---|---:|---|---:|
| **Y1** | 420 | new only; Q1–Q2 share 65% | CHF 53,000 (ARPU 126) |
| **Y2** | 1,150 | renewals 336 (80% of Y1 base) + 814 new | CHF 147,200 (ARPU 128) |
| **Y3** | 1,700 | renewals 932 (81%) + 768 new | CHF 221,000 (ARPU 130) |

- Exit ARR Y3 = 1,700 × CHF 130 ≈ **CHF 221k**. Penetration context: ~1,700 landlords ≈ 0.85% of the ~200k self-managing private Swiss landlord pool `[A; R1 BFS-anchored estimate]` — a deliberately conservative share that still clears the mission's CHF 10k+/mo band.
- Mix shift Y1→Y3: 55/35/10 → 50/40/10 Solo/Portfolio/Plus as Referenzzins + bank-sync prove upgrade value.

### 6.2 P50 P&L (CHF)

| | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Revenue | 53,000 | 147,200 | 221,000 |
| Variable COGS (incl. Paddle MoR) | 5,900 | 15,200 | 21,700 |
| **Gross profit** | 47,100 | 132,000 | **199,300** |
| Fixed overhead (§7) | 10,500 | 12,000 | 13,500 |
| **Pre-tax founder profit (Einzelfirma)** | **36,600** | **120,000** | **~185,800** |
| AHV/IV/EO self-employed (~6.4% band + reduced marginal above) `[A; SVA/ESTV 2026 parameters]` | ~2,600 | ~7,300 | ~9,800 |
| **Founder net income (before personal income tax, canton-dependent)** | **~34,000** | **~112,700** | **~180,000** |

### 6.3 P25 stress-test
- Funnel sessions −50% (SEO underperforms), Kostenklar reaches feature parity in 12 months (AI ingestion + portal), churn 28%, FR/IT expansion slips a year.
- Build: Y1 220 billings → Y2 520 (renewals 158 + new 362) → Y3 850 (renewals 374 + new 476); blended ARPU CHF 122.

| | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Revenue | 26,800 | 63,400 | 103,700 |
| Gross profit (89%) | 23,900 | 56,400 | 92,300 |
| Fixed overhead | 10,000 | 11,500 | 11,500 |
| **Founder net income (post-AHV)** | **~12,500** | **~40,500** | **~75,000** |

P25 still funds a lean solo operation from Y2 — the downside is a modest living, not failure.

### 6.4 Sensitivity table (Y3 founder net income, CHF)

| Lever → | ARPU −20% (price war) | Base | ARPU +15% (Plus mix wins) |
|---|---:|---:|---:|
| Billings −35% (P25-like) | 61,000 | 75,000 | 86,000 |
| **Billings P50** | **147,000** | **180,000** | **207,000** |
| Billings +25% | 213,000 | 225,000 | 259,000 |
| Churn 28% (no Q3/Q4 hooks working) | — | 148,000 | 170,000 |
| Kostenklar feature parity at 12 mo (conversion −30%) | — | 128,000 | 148,000 |

Dominant sensitivities: (1) funnel conversion vs. free-checker commoditization, (2) renewal retention, (3) Portfolio-tier upgrade mix, (4) ARPU defense vs. Kostenklar anchor.

---

## 7. Bootstrap Capital & Fixed Overhead (<CHF 3,500 initial)

| One-time / setup | CHF |
|---|---:|
| Domain + DNS (3 yr) | 45 |
| Swiss hosting first 3 months | 200 |
| Legal consult (disclaimer architecture, OR/VMWG allow-list review, revDSG) | 900 |
| Legal-corpus build (OR/VMWG/MWG sources + 200-settlement pilot audit as content) | 700 |
| Design/brand (AI-assisted) | 400 |
| Accounting setup + software (Banana CHF 89 `[E]`) | 250 |
| Contingency | 1,000 |
| **Total bootstrap** | **~3,300** |

| Recurring fixed overhead | CHF/mo |
|---|---|
| Swiss hosting + DB + tenant-portal edge | 75 |
| Tooling (e-mail, monitoring, canton-rate watchers) | 35 |
| Accounting/tax amortized | 40 |
| **Total** | **~150/mo → ~CHF 13,500/yr by Y3** |

---

## 8. Legal-Tax Framing `[A]`
- **Einzelfirma** through Y2; GmbH conversion option at sustained profit > CHF 150k/yr (capital CHF 20k; effective corporate tax ~11–19% cantonal; salary/dividend split with fiduciary advice).
- AHV/IV/EO self-employed ≈ 6.4% of profit within CHF 9,800–90,800 band; modeled CHF 9,800 at Y3 P50.
- VAT: below CHF 100k turnover exempt; above, Paddle MoR carries SaaS VAT compliance; QR-bills *generated for landlords* are the landlords' own VAT obligations — NebenkoST is document-generation software, not a party to the tenancy (see `BUSINESS_PLAN.md` §Liability Boundary: no advice, no Mahnwesen, user confirms allocation keys).
- Annual-billing prepay = negative working capital; refund policy (14-day) provisioned at ~2% of billings.

---

## 9. Financial Kill Gates (pre-committed, quarterly review)

| Gate | Threshold | Consequence |
|---|---|---|
| **K1 — Funnel demand** | <120 landlord signups by M9 (first full NKA season) | The seasonal funnel thesis failed → kill or pivot the checker corpus toward the Treuhand/B2B buyer |
| **K2 — Conversion quality** | Free-checker → paid conversion <0.5% for 2 consecutive seasons | Funnel is attracting DIY freebie-seekers only → kill |
| **K3 — Price-floor collapse** | Kostenklar/mietchecker reach feature parity (AI ingestion + portal) AND price <CHF 60/yr | Margin structure broken → kill (do not fight a CHF 0 anchor) |
| **K4 — Renewal retention** | Renewal rate <70% after Y2 | Statutory-recurrence thesis failing → kill |
| **K5 — Dispute exposure** | >2% of settlements formally contested with a claim attributable to our engine's allocation logic | Liability boundary breached → halt output scope, narrow to allow-list-only mode, or kill |
| **K6 — Time discipline** | >5 hrs/wk steady-state for 2 consecutive months (Q1 peak excluded) | Cut partner-channel scope; passivity is a mission constraint |

---

## 10. Portfolio Cashflow Smoothing (with `kvasir-inc/flusswaechter`)

| | Q1–Q2 | Q3–Q4 |
|---|---|---|
| **NebenkoST** | 65% of annual billings + Q1 batch-run workload peak (4–5 h/wk seasonal) | Referenzzins wave + renewal early-birds (2–3 h/wk) |
| **Flusswächter** | Flat monthly; fiduciary onboarding cadence | Flat monthly; benchmark quarterly reports |
| **Combined** | One product's crunch is the other's quiet season | Balanced MRR base + seasonal spikes |

- **Combined Y3 P50 solo net: ~CHF 385,000** (NebenkoST ~180k + Flusswächter ~205k); **combined P25: ~CHF 150k** — each venture independently survives its P25, so the portfolio downside requires *both* theses to fail simultaneously `[A; see WARGAMING_CONSENSUS.md §4]`.
- Shared rails (~40% of code: ingestion → deterministic engine → QR-bill/PDF → Paddle MoR → Swiss hosting) mean the second product amortizes the first's infrastructure; combined fixed overhead stays < CHF 30k/yr.

---

## 11. Cross-Links to Sibling Documents
- [`README.md`](README.md) — product overview & the ruleset-verified positioning
- [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) — scope firewalls (no STWEG/Mahnwesen/commercial), legal boundary, roadmap
- [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) — dispute-hardening value math & the Adversarial Pre-Send Audit
- [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) — landlord TAM/SAM/SOM & teardowns (kostenklar.ch, Mietpult, Fairwalter, tenant-checker flood)
- [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) — deterministic OR/VMWG engine, confidence-gated ingestion, Tenant Proof Portal
- [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) — full 3-round elimination record & locked consensus spec
- **Portfolio sibling:** [`kvasir-inc/flusswaechter` Financial Model](https://github.com/kvasir-inc/flusswaechter/blob/main/FINANCIAL_MODEL.md) — counter-cyclical pairing & combined portfolio economics
