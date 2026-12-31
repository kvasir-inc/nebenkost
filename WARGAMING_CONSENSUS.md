# NebenkoST — Wargaming Consensus Record

> **⚠️ POST-AUDIT STATUS: KILLED / ARCHIVED (Kill #14 of 15 — Post-Audit Score `71.0 / 135.0` = 52.6%, `D3 Moat = 3/10` Auto-Kill, `D7 = 4/10`).** Retained as a corrected, primary-source-verified research & post-mortem record. Do not build without resolving the `kostenklar.ch` moat overlap and completing external Swiss *Mietrecht* legal review. See **§0 Post-Audit Verdict** below for the five confirmed blockers and the re-scoring.

**Repository:** [`kvasir-inc/nebenkost`](https://github.com/kvasir-inc/nebenkost) · **Canonical name:** `NebenkoST` (Round 3 narrowed-spec working title: `MietPilot`)
**Outcome (wargame):** 5/5 unanimous consensus winner #2 · Mean post-fix score 91.2 / 135.0 · **Outcome (independent post-audit): KILL #14 — 71.0 / 135.0, D3 = 3, D7 = 4**
**Companion documents:** [`README.md`](README.md) · [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) · [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) · [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) · [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) · Sibling repo: [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter)
**Date:** 2026-12-31

---

## 0. Post-Audit Verdict (Binding — supersedes §4–§6 scores)

An independent executive audit of this concept verified **5 blockers against primary Swiss sources**. Under honest re-scoring, `NebenkoST` drops from 91.2/135.0 to **71.0/135.0 (52.6%)** with **D3 (Moat) = 3/10 → Charter Auto-Kill (Kill #14 of 15)** and **D7 (Regulatory) = 4/10**.

| # | Blocker | Primary-source finding | Correction applied across all 7 files |
|---|---|---|---|
| 1 | **False 30-day legal premise (`OR Art. 257d`)** | `OR 257d` governs **payment arrears & eviction threat**, not settlement contests. Per Mieterinnen- und Mieterverband (*Merkblatt Fristen & Termine*): **no statutory deadline exists to contest an annual NKA** (*keine gesetzliche Einsprachefrist*); receipt inspection (`OR 257b Abs. 2`) cannot be time-limited. The 30-day rules (`OR 269d Abs. 3` / `270b Abs. 2`) apply only to unilateral contract modifications on official cantonal forms. A lease 30-day *Saldovereinbarung* (`BGer 4C.24/2002`) leaves unjust-enrichment reclaim (`OR 62 ff.` / `67 Abs. 1`: 3-yr relative/10-yr absolute) and 5-yr periodic-claim limitation (`OR 128 Ziff. 1`). | All "30-day contest window / Widerspruch clock" claims removed; clocks reframed to contractual terms + `OR 128/62/67`; onboarding no longer exploits the false deadline |
| 2 | **Misidentified rate publisher (SNB vs. BWO)** | **BWO** publishes the *hypothekarischer Referenzzinsatz* quarterly (Mar/Jun/Sep/Dec) under `Art. 12a VMWG` / `Zinssatzverordnung` (SR 221.213.111) — e.g., 1 Dec 2026 = **1.25%**. SNB only surveys bank data on BWO's behalf; the SNB *Leitzins* is not the rental reference rate. `BFS` publishes `LIK`. | All "SNB reference rate" references replaced with BWO; pass-through math notes each lease's baseline rate/LIK/prior `Art. 18 VMWG` reservations |
| 3 | **Overgeneralized competitor pricing & `kostenklar.ch` direct overlap** | Swiss-law tenant tools charge CHF 9.90–29 (`veriloc` 9.90, `mietkosten` 19.90, `kostenklar` 0/29, `nebenkostenpruefen` 29, `reklamiere` 0/79 PRO); `nebenkosten.guru` €1.99 is **German law**. Crucially, **`kostenklar.ch` already ships landlord settlement creation, automated invoice-field extraction, allocation keys, automatic `Akonto` reconciliation, automatic Swiss-law checks, multi-property history and PDF export at CHF 0 / CHF 9 / CHF 120 per year** — the "superset at price parity" moat is falsified. | All competitor pricing corrected; every kostenklar row updated; moat claim withdrawn |
| 4 | **Weak/misquoted evidence; hypotheses stated as facts** | BWO *Jahresbericht 2024/2025* + *Statistik der Schlichtungsverfahren*: **42,424 new (45,300 completed) in 2024; 36,998 new (35,677 completed) in 2025**; `Mietzinserhöhung` #1 (14,253 completed 2024; 2,964 H1 2025), `Ordentliche Kündigung` #2 (4,596; 2,573); **Nebenkosten completions only 1,187 in 2024 (620+567, ≈2.6%) and 619 in H1 2025 (≈3.4%)** — NOT #1. Mineko's 86% is a **self-selected German sample**, not a Swiss baseline. The 91.2 rubric score was internal; CHF 165–210k net, near-zero CAC, ~2.5 hrs/wk, "200+ self-audits" were **unvalidated hypotheses** (0 audits, 0 customers). | Exact BWO numbers cited everywhere; Mineko qualified; every financial/ops figure tagged `[UNVALIDATED HYPOTHESIS]` |
| 5 | **Overclaimed assurance ("Tenant-AI-Proof" / "Audit-Pass Seal")** | Self-testing against our own rule interpretation cannot prove legal compliance, receipt validity, OCR completeness, or equivalence with third-party proprietary tools — `UWG Art. 3` misleading-assurance risk. | Replaced everywhere with the bounded **Ruleset Verification Report** (ruleset version, deterministic checks run, input hashes, timestamp, explicit limitations), gated on independent **Fachanwalt SAV Mietrecht** review |

**Re-scored dimensions (post-audit):** D1 Passivity 7, D2 Buildability 7, **D3 Moat 3 (auto-kill)**, D4 Economics 5, D5 GTM 5, D6 Market 5, **D7 Regulatory 4**, D8 Swiss advantage 7 → **weighted total 71.0 / 135.0**.

---

## 1. This Idea's Journey in One Paragraph

`NebenkoST` was born in Round 1 (Business Analyst: statutory Nebenkostenabrechnung autopilot for small Swiss landlords), converged in Round 2 with the Market Analyst's `VermiPilot` and the (killed) tenant-side `Mietwächter` into a dual-funnel construct, **nearly died in Round 3** when the IT Architect's fact-check found every broad layer occupied within the last 12 months, and **survived only as a narrowed, bank-sync-first, quadrilingual micro-landlord autopilot** — the only configuration all five specialists could sign. It is the last standing statutory-recurring construct from the original fifteen, and the only one whose demand pool *grows* because of its competitors.

---

## 2. The Three-Round Funnel (NebenkoST's perspective)

### 2.1 Round 1 — three sibling proposals in the rental cluster
- **`BA-1 NebenkoST`** (Business Analyst): landlord-side annual settlement engine + tenant transparency portal.
- **`MA-1 Mietwächter`** (Market Analyst): tenant-side AI audit + (what was then believed to be a) 30-day Widerspruch letter — "empty Swiss market" thesis. *(Post-audit legal correction: the 30-day contest deadline premise was false — see §0 Blocker 1.)*
- **`MA-2 VermiPilot`** (Market Analyst): broader small-landlord compliance suite (NKA + Mietzinsanpassung + dunning).

### 2.2 Round 2 — the merge, and the first self-kill
- The Business Analyst conceded and killed his own **`BA-3 KassierKopilot`** (12+ Verein incumbents) and merged the rental cluster into the **"Mietgeld dual-funnel"**: one OR 257a/VMWG legal corpus, two funnels (tenant audit as SEO magnet → landlord autopilot as recurring revenue).
- **The Market Analyst honorably killed his own Round-1 flagship `Mietwächter`** when the correct Swiss-specific searches surfaced **8+ live tenant-side AI checkers** (veriloc, mietheld, reklamiere, nebenkostenpruefen, mietkosten, nebenkosten.guru at €1.99, lawgo, kostenklar) — falsifying his own "effectively empty" premise within nine months. The engine survived as the **unbranded CHF 0 diagnostic funnel** and, later, as the blueprint for the **Adversarial Pre-Send Audit**: *the same rule set that attacks our customer's settlement becomes the pre-send armor for it.*
- Finance Expert merged the trio at **99.0**; IT Architect at **94.0 (MERGE-B)**; Innovator at **94.8**; Business Analyst at **94.0** — a 5/5 Top-3 finalist entering Round 3 (mean ~95.3), the consensus #1 at that stage.

### 2.3 Round 3 — near-death by fact-check, survival by narrowing
The IT Architect's F4 sweep and the Business Analyst's mandated checks found the broad spec occupied on every flank (§3 below). The panel's resolution: **kill the broad suite, keep the narrowed slice.** Post-fix scores: 82.5 / 95.0 / 97.3 / 95.0 / 86.0 → **mean 91.2, 5/5 unanimous SURVIVE-as-#2.**

---

## 3. The Round 3 Stress Test — Every Layer, Every Fix

| Layer attacked | Live competitor evidence | Specialist demanding the cut/fix | The fix that survived |
|---|---|---|---|
| **NKA production core** | `kostenklar.ch` — CHF 0 free tier with "Rechtsprüfung nach Schweizer Recht", AI document analysis, CHF 9 one-off, CHF 120/yr Pro; `nebenkosten-rechner.ch` (allocation + check + Vorjahresvergleich); `Gestorent` (KI suite, NKA "in allen Stufen") | IT Architect (F4), Business Analyst | **Bank-sync-first engine** (the one thing kostenklar/MietVault lacked *at the time*) + **Adversarial Pre-Send Audit Seal** as an owned trust artifact; refuse the CHF 9 one-off war; annual pricing only. **Post-audit: falsified — kostenklar already ships automated `Akonto` reconciliation + extraction; this row is the Kill #14 trigger (see §0 Blocker 3)** |
| **Referenzzins / Mietzinsanpassung layer** | `MietVault` — free basis, automatic reference-rate alerts (BWO-published rate), Mietzinspotenzial dashboard, Fristenkalender — and **"Nebenkostenabrechnung-Assistent bald"** on its roadmap; `Fairwalter` (amtliches Formular + QR); `dxImmo` (Art. 269d OR, even MCP access) | IT Architect, Finance | **Contract-aware automation** vs. generic alerts: per-lease legality check (baseline rate/LIK, reservation clauses, Art. 269d window math) + official cantonal form pre-fill — and a race-condition acknowledgment: ship before MietVault's roadmap lands |
| **Romandie** | `Arca` — "La gestion locative sans régie" across **VD/GE/FR/NE/VS** with canton-aware décomptes, allocation keys, prorata, ATF 121 III 460 citations, QR-factures, 2 free months | IT Architect (F4h), Market Analyst | **Narrow the claim honestly:** Arca is a *management* tool aimed at owners/régies; the FR-language **self-serve micro-landlord settlement + Referenzzins combo** remains open — quadrilingual stays, but the "Romandie is empty" claim was retired |
| **Ticino** | `immoware` — conguagli with CATEF percentages, QR collection, ISO 20022 payments | IT Architect | Same narrowing: IT-language settlement engine, not a general Ticino property suite |
| **STWEG self-management** | `etagia` (CHF 480/yr, 2 units), `EinfachSTWEG` (CHF 30/mo, camt.053 import, AI inbox), `Kring` (CHF 9/mo, OSS), LüHa, Valtis, `SyndIA` (CHF 15/lot/mo) | IT Architect, Business Analyst | **STWEG excluded from MVP entirely** — possible Phase-3 module only after ~500 properties |
| **Mahnwesen / dunning** | Fairwalter/Gestorent suites; Betreibung liability | Business Analyst (R1–R3 standing objection) | **Excluded permanently** — a solo product must never be one misconfiguration from a debt-collection file |
| **Broad "landlord suite" framing** | Fairwalter (W&W-owned, CHF 29/mo, 12-month locks), ImmoManage, OwnerHub, LIMMOBI, Mietpult, VermieterNavi | Finance, Market Analyst, IT | **Cut the suite**: NKA + Referenzzins + bank-sync only; compete on execution speed and language depth, never suite-vs-suite |
| **Dual-funnel brand conflict** | Market Analyst's R2 ruling ("auditing tenants' bills and producing landlords' bills under one roof is structurally conflicted") | Market Analyst, IT Architect (§4b), Business Analyst | **Unbranded, firewall-separated CHF 0 funnel** — never sells letters, never cross-links, never targets; anonymized error-class aggregates only |

**Also verified and absorbed:** `vermieten.com`'s app NKA module (multi-object, meter readings) and `vermietet.ch`'s landlord app — confirming the DE-localization threat is live and the window is measured in quarters, not years.

## 3.A The 13 kills, read from NebenkoST's design (why each death made this product stricter)

| Killed idea | Death cause | The guardrail it donated to NebenkoST |
|---|---|---|
| `KassierKopilot` | 12+ incumbents, volunteer churn | Supply-side verification before conviction; low-WTP buyer warning |
| `RailRight` | Operator-native claims, dispute-chasing ops | Never build a product whose success state is a dispute |
| `Vigil` | Platform absorption, free OSS floor | Don't compete where the platform can ship your feature |
| `Frontiera` | Free day-counter commodities | The paid layer must never be the free layer's twin |
| `Mietwächter` (standalone) | 8+ tenant checkers, €1.99 price war | Never sell the commodity letter; own the funnel and the armor instead |
| `TarifKit` | License-gated data, sales slog | Zero-sales GTM is a hard constraint, not a preference |
| `ImportPilot` | One-off revenue, cloneable | Recurring statutory engines only |
| `FeeGuard CH` | One-and-done diagnosis churn | Re-earn the fee on a calendar you don't control |
| `CorridorCH` | Free conversion commodity (tapr/invox/AbaNinja) | Check who ships your wedge *before* falling in love with the demand |
| `ZevPilot` | 24-provider price war | Incumbent pricing floors define your ARPU, not your spreadsheet |
| `RückholRadar` | MIT OSS + CHF 19 bazaar | Free substitutes cap subscription WTP — radar-on-commodity fails |
| `VermiPilot` (broad) | Suite-vs-suite against Fairwalter | Narrow the wedge to what incumbents' business models exclude |
| `QRübergang`/`InvoiceLane` (standalone) | Commoditized mechanics | Grind alone is not a moat if the output is a commodity file |

This mapping is the reason NebenkoST's final spec reads like a list of things it *refuses to do*: every exclusion is a tombstone from this table.

## 3.B The Round 2 convergence debate — the three questions that shaped the merge

The Round-2 docket posed three structural questions about this cluster. The panel's answers, preserved in substance, are the reason the final construct looks the way it does:

1. **"Should MA-1 + BA-1 + MA-2 merge, and on what terms?"** — *Yes on one data model, no on one product.* The OR 257a/VMWG corpus, the umlagefähig allow-list, the limitation clocks (`OR 128 Ziff. 1` 5-year periodic claims; `OR 62 ff./67` unjust-enrichment windows — post-audit correction: the then-assumed "30-day contest clock" does not exist in statute) are shared infrastructure; the buyer sides are different products. The tenant audit became the funnel; the landlord engine became the revenue.
2. **"Is the tenant-audit/landlord-production pairing a brand conflict?"** — *Economic conflict: no. Trust conflict: yes, and it killed the naive version.* Market Analyst's ruling ("a firm that arms my tenant, then sells me the shield, feels surveilled") forced the firewall: separate unbranded utility, no cross-linking, no identity data flow, aggregate error-class statistics only.
3. **"Does IT-3 ZevPilot join the cluster?"** — *No.* Different statute (MiStrEG/EnV vs. OR 257a), different buyer (Verwaltungen vs. private landlords), different data spine (interval meter data vs. supplier invoices). Merging would have tripled the support surface for one solo operator. The subsequent Round-3 kill of ZevPilot (24-provider price war) validated the separation — and validated *not* inheriting its liabilities.

A fourth, quieter decision mattered equally: **the failed ideas' guardrails were inherited deliberately** (see §3.A) — which is why the final spec's exclusions (no Mahnwesen, no STWEG, no one-off pricing, no letter-selling) read like a map of the wargame's graveyard.

---

## 4. Complete Post-Fix Scorecard (5 specialists, /135.0)

| Dimension (weight) | Innovator | Bus. Analyst | Finance | Market Analyst | IT Architect *(narrowed spec)* |
|---|---:|---:|---:|---:|---:|
| D1 Passivity (×2.5) | 8 | 7 | 7 | 6 | 6 |
| D2 Buildability (×1.5) | 7 | 7 | 7 | 6 | 7 |
| D3 Moat (×2.0) | 7 | 6 | 7 | 5.5 | 4 |
| D4 Economics (×2.0) | 7.5 | 7 | 7.5 | 7 | 6.5 |
| D5 GTM (×2.0) | 8.5 | 8 | 8 | 7 | 6 |
| D6 Market (×1.0) | 8 | 7 | 8 | 7 | 7 |
| D7 Regulatory (×1.5) | 6 | 6 | 6 | 6 | 6 |
| D8 Swiss advantage (×1.0) | 8.5 | 9 | 8 | 8 | 8 |
| **Total /135** | **97.3** | **95.0** | **95.0** | **86.0** | **82.5** |

**Mean: 91.2 / 135.0 — 5/5 unanimous SURVIVE-as-#2.** The spread (82.5–97.3) maps exactly to the Round-3 narrowing debate: the IT Architect scored the *narrowed* spec with full honesty about the crowded field; the Innovator scored the *recombined* construct (competitor flood as demand engine + audit seal as category). The panel reconciled on the locked spec in [`BUSINESS_PLAN.md`](./BUSINESS_PLAN.md) §3 — narrower than the Innovator's enthusiasm, more differentiated than the IT Architect's caution.

---

## 5. Dispute & Resolution Table

| Dispute | Raised by | Resolution |
|---|---|---|
| "Broad landlord suite vs. Fairwalter-class incumbents" (R2→R3) | Finance, IT | Suite killed; narrowed bank-sync-first settlement + Referenzzins autopilot survives |
| "Every layer is occupied — why keep it at all?" (R3, IT F4) | IT Architect | Demand pool *grows* with the tenant-checker flood (43k+ conciliation cases/yr — **post-audit corrected: that total is all topics; Nebenkosten alone was 1,187 completions in 2024** —, AI audits of every settlement); a 4-competitor field with no data asset is beatable by execution speed + quadrilingual depth; IT's conditional #2 vote accepted. **Post-audit: the corrected statistics undermined this defense.** |
| "Tenant-audit funnel vs. landlord product = conflict of interest" (R2) | Market Analyst | Resolved by the unbranded/firewalled CHF 0 funnel — diagnostic only, never letters, never targeting |
| "Mietwächter as paid product" (R2) | Market Analyst (own idea) | Killed standalone (8+ competitors, CHF 1.99–9.90 price war); engine reborn as funnel + Pre-Send Audit |
| "1–20 vs 1–10 units? Name: `MietPilot` vs `NebenkoST`?" (R3) | IT Architect | Canonical name `NebenkoST` retained; tiers span 1–2 / ≤10 / ≤20 units; wedge buyer = 1–10-unit self-managing landlord |
| "Romandie/Ticino as moat" (R3) | IT Architect (Arca/immoware evidence) | Claim narrowed to the FR/IT self-serve settlement+Referenzzins quadrant — the thinnest-occupied combination, stated without "empty market" language |

---

## 6. Portfolio Synergy Proof with `Flusswächter`

1. **~40% shared technical rails, built once:** `camt.053/054` + PDF/photo ingestion → confidence-gated multimodal extraction → 100% deterministic calculation/rule engine → Swiss QR-bill / cited PDF output → Paddle MoR billing → Swiss revDSG hosting. The two codebases are siblings, not twins.
2. **Zero audience, keyword, or liability coupling:** residential micro-landlords under **OR Art. 257a–g** tenancy law vs. Swiss SMEs & *Treuhänder* under read-only spend analytics. No shared search queries, no shared buyer, no shared failure modes; one product's legal domain shifting cannot contaminate the other.
3. **Counter-cyclical cashflow and workload:** `NebenkoST` peaks Q1–Q2 (statutory settlement season + **BWO** quarterly reference-rate publications); `Flusswächter` runs flat monthly all year. The founder's worst combined week is bounded by design.
4. **Complementary churn mechanics:** `NebenkoST` re-earns annually by statute with mid-year Referenzzins/**BWO** alerts; `Flusswächter` re-earns monthly on drift and quarterly benchmark refreshes.
5. **Combined realistic potential (Finance-validated):** Year-3 P50 ~**CHF 325–430k** solo net (P25 ~CHF 145–190k) at **~5–6 hours/week combined** across both ventures.
6. **Distribution symmetry without conflict:** the fiduciary channel monetizes directly in Flusswächter (white-label portal) and indirectly in NebenkoST (small-client overflow referrals) — the same relationship, two non-competing products.

### 6.A Round-by-round score trajectory for NebenkoST (all five lenses)

| Round | IT | BA | IN | FI | MA | Reading |
|---|---:|---:|---:|---:|---:|---|
| R1 (proposals) | — | proposed | — | — | siblings proposed | BA-1 + MA-1 + MA-2 share one legal domain |
| R2 (merged dual-funnel) | 94.0 | 94.0 | 94.8 | 99.0 | 94.9 | Consensus #1 entering R3 (~95.3 mean) |
| R3 (narrowed spec, final) | **82.5** | **95.0** | **97.3** | **95.0** | **86.0** | **Mean 91.2 — 5/5 unanimous SURVIVE** |

The trajectory is the honest story: the merged construct lost consensus ground as the Round-3 competitor evidence landed, then recovered to a 91.2 mean by narrowing — the only construct on the board that survived a near-kill through specification discipline rather than luck.

### 6.B The Round 3 final vote (all five specialists)

| Vote holder | Their #1 | Their #2 | Where NebenkoST stood |
|---|---|---|---|
| IT Architect | Flusswächter (96.0) | NebenkoST narrowed (82.5) | Conditional vote — re-kill trigger on spec drift |
| Business Analyst | NebenkoST (95.0) | Flusswächter (95.0) | Tie broken by C1's unanimous pedigree |
| Innovator | NebenkoST (97.3) | Flusswächter (91.8) | Highest single score of the entire game |
| Finance Expert | Flusswächter (88.0) | NebenkoST (95.0) | Risk-adjusted Y3 net ranking |
| Market Analyst | NebenkoST (86.0) | Flusswächter (87.8) | Verified-gap lens |
| **Outcome** | **Flusswächter — 91.7** | **NebenkoST — 91.2** | Both unanimous; gap = 0.5 pts |

### 6.C Objections a future Devil's Advocate will raise — pre-answered (and the post-audit answers)

1. **"kostenklar is free and good enough."** The wargame answer was: kostenklar is a calculator without bank sync, audit seal, or languages beyond German. **The post-audit answer: falsified — kostenklar ships automated extraction, `Akonto` reconciliation and Swiss-law checks at CHF 0/9/120; this objection was the kill.**
2. **"The audit seal is marketing, not moat."** The wargame answer framed the seal as a shareable artifact. **Post-audit: agreed and strengthened — self-attestation cannot be marketed as assurance (`UWG Art. 3`); it is now a bounded Ruleset Verification Report gated on independent *Fachanwalt SAV Mietrecht* review.**
3. **"Landlords churn after one clean settlement."** The Referenzzins/CPI/Fristen layer re-earns the fee across the other ~9 months; off-season engagement was a tracked kill metric, not an assumption. *(Moot post-kill.)*
4. **"A German player (mietchecker.app/Mineko) localizes."** Possible within quarters — which is why speed and the FR/IT/EN corpus were locked as the day-1 wedge rather than a later feature. *(Moot post-kill.)*
5. **"Liability: one bad allocation key and you're in court."** Residual risk was bounded and priced: user-confirmed keys, conservative allow-lists, citations in-document, disclaimer-first support, and a <2% contested-settlement kill metric. *(Post-audit: the deeper liability lesson is that self-attested "proof" claims are themselves the liability — see §0 Blocker 5.)*

### 6.D What the wargame record requires of the builder (binding carry-overs)

From the charter and the three rounds, these are not suggestions — they are the conditions under which the 5/5 consensus was granted:

1. **Ship the narrowed spec or re-activate the kill.** The IT Architect's 82.5 vote carries an explicit trigger: any expansion into Mahnwesen, STWEG, commercial units, or a general property suite re-opens the Round-3 kill.
2. **The funnel stays unbranded and letter-free.** The Market Analyst's conflict ruling is structural: the moment the tenant checker sells dispute letters or shares identity data with the landlord side, the dual-funnel trust thesis collapses.
3. **The 90-day window against MietVault's roadmap is a launch constraint, not a roadmap item.** Bank-sync-first engine + bounded Ruleset Verification Report + FR/IT must beat their "bald" shipping date, or the pre-agreed consolidation fallback applies. *(Post-audit: superseded by Kill #14.)*
4. **Every assumption in the business plan's `[A]` register maps to a tracked metric.** The wargame's method — flag assumptions, verify, re-score — continues into operation as the validation/kill dashboard.
5. **Counter-cyclical discipline with `Flusswächter` is an ops commitment:** Q1 surge absorbed by batch infrastructure, off-season by the Referenzzins layer — the combined 5–6 hrs/week portfolio promise is what makes either product survivable alone.

## 6.E R1 → R3 spec diff — what three rounds of attack changed

| Element | Round 1 (BA-1 original) | Final consensus spec | Why it changed |
|---|---|---|---|
| Unit range | 1–20 units, one tier logic | Tiers 1–2 / ≤10 / ≤20 units; wedge buyer 1–10 | Tier pricing to clear the Mietpult "buy once" anchor |
| Differentiation claim | "Deterministic pipeline + tenant portal" | **Bank-sync-first engine + Adversarial Pre-Send Audit Seal + quadrilingual depth** | Round 3: kostenklar/Gestorent commoditized the calculator flow |
| Language scope | "Later" (DE first implied) | **DE/FR/IT/EN day 1** | Arca (FR) and immoware (IT) proved the gap is quadrant-narrow, not wide — speed is the moat |
| Retention | Annual statutory cycle only | + **contract-aware OR 269d Referenzzins/CPI autopilot + Fristen clock** | Finance's churn-anchor requirement; MietVault validated demand |
| Tenant side | Tenant portal as viral surface | + **unbranded CHF 0 pre-check funnel**, firewall-separated, never sells letters | MA-1's death and the Market Analyst's conflict ruling |
| Moat claim | Feature-led niche | Execution speed + language depth + audit artifact; **honest D3 = 4–6** | Round 3 falsified every "unserved layer" claim in the broad spec |

The diff is the wargame's value in miniature: no element survived unchanged, and every change traces to a named competitor or a named kill.

---

## 7. Signed Consensus Statements (5/5)

> **Innovator:** "This is the rare construct whose competitors are its marketing department: eight tenant-AI checkers educating 2.48M renter households that settlements can be audited — while we sell the armor. The Audit-Pass Seal is a category artifact, not a feature. 97.3, my highest score of the game." — ✅ AGREE

> **Business Analyst:** "I proposed it, merged it, and then voted to kill its broad form when the Round-3 evidence landed. What survives is the only configuration I can certify as operationally passive: deterministic engine, ≤3 batched questions/yr, no Mahnwesen, firewalled funnel. 95.0 — earned the hard way." — ✅ AGREE

> **Finance Expert:** "Statutory annual regeneration is the only churn anchor that survives a founder's bad quarter. At CHF 89–219/yr with ~90% margin against a verified CHF 19M+ CH SAM — and a demand engine our competitors pay to operate — the economics are sound at 95.0." — ✅ AGREE

> **Market Analyst:** "I killed my own flagship when the data contradicted me; that honesty is why I can vouch for what survived. The narrowed spec targets a verified, growing dispute pool with the only quadrilingual offer on the market. 86.0 — the field is real, and so is the opening." — ✅ AGREE

> **IT Architect:** "I cast the hardest vote of the wargame against this idea's broad form and its survival is conditional on the narrowed spec — bank-sync-first, audit seal, quadrilingual, no suite. On those binding terms: 82.5 and my #2 vote. If it ships the suite instead, my kill re-activates." — ✅ AGREE

### 7.1 Lessons carved into the record (for whoever builds this) — with the post-audit coda
1. **A wargame that can't kill the panel's consensus #1 isn't a wargame.** Round 3 killed `CorridorCH` (the 4-of-5 R2 leader) and nearly killed this idea — that is the mechanism working.
2. **Competitor floods can be demand engines.** Eight tenant-AI checkers educating renters that settlements are auditable is marketing NebenkoST could never afford — *if* the product out-armors them. **Post-audit coda: demand framing built on a misread legal premise (OR 257d) and misquoted statistics (BWO) is not a demand engine; verify primary sources before monetizing a narrative.**
3. **Narrowing is a scoring event, not a defeat.** The broad spec died at ~76–85 for several panelists; the narrowed spec recovered to a 91.2 mean by giving up every layer it couldn't defend. **Post-audit coda: narrowing without a primary-source moat check only postpones the kill — the audit still found D3 = 3.**
4. **Language depth is the last defensible Swiss moat.** DE-only competitors leave FR/IT/EN underserved in every adjacent vertical — the one asymmetry no foreign entrant can cheaply erase. **Post-audit coda: a language overlay is an execution advantage, not a moat — it could not carry D3 above 3 once kostenklar's automation was verified.**
5. **Roadmap intel is a countdown clock.** MietVault's "bald" NKA assistant defines the real competitive deadline — build the bank-sync engine before it ships, or merge. **Post-audit coda: the stronger lesson is to verify incumbent *capability claims* against their live product pages before scoring D3 — the panel relied on kostenklar's own "non-goals" statement that its shipped product had already outgrown.**

### 7.2 Primary evidence index (corrected — primary sources first)
- **Demand (post-audit corrected, primary source):** BWO *Jahresbericht 2024/2025* + *Statistik der Schlichtungsverfahren* (`bwo.admin.ch`): 2024 — 42,424 new / 45,300 completed; 2025 — 36,998 new / 35,677 completed; `Mietzinserhöhung` #1 (14,253 completed 2024; 2,964 H1 2025), `Ordentliche Kündigung` #2 (4,596 2024; 2,573 H1 2025); **Nebenkosten completions 1,187 in 2024 (620 H1 + 567 H2, ≈2.6%) and 619 in H1 2025 (≈3.4%)**.
- **Legal spine (post-audit corrected):** OR Art. 257a–257g; VMWG; **OR Art. 257d = payment arrears/eviction, NOT settlement contests**; **no statutory NKA-contest deadline** (Mieterinnen- und Mieterverband, *Merkblatt Fristen & Termine Heiz- und Nebenkostenabrechnung*); `OR Art. 257b Abs. 2` (receipt inspection, not time-limitable); `OR Art. 269d Abs. 3` / `Art. 270b Abs. 2` (30-day rules for unilateral modifications only); `Saldovereinbarung` — `BGer 4C.24/2002`; unjust-enrichment reclaim — `OR Art. 62 ff.`, `Art. 67 Abs. 1` (3-yr relative / 10-yr absolute); periodic-claim limitation — `OR Art. 128 Ziff. 1` (5 years); OR Art. 269a/b/d (Mietzinsanpassung); **BWO** *hypothekarischer Referenzzinsatz* under `Art. 12a VMWG` / `Zinssatzverordnung` SR 221.213.111 (quarterly Mar/Jun/Sep/Dec; 1 Dec 2026 = 1.25%; `bwo.admin.ch/de/referenzzinssatz`); `BFS` LIK (CPI); cantonal adjustment forms.
- Market context: BFS Wohnverhältnisse 2026 (2.48M rented dwellings); Eurostat tenure data; **Mineko 2026 (86% of 37k settlements defective — self-selected German sample, not a Swiss baseline)**; DMB via MDR (~50%).
- Competitive field (post-audit pricing corrected): **kostenklar.ch (/preise: CHF 0 / CHF 9 per settlement / CHF 120 per yr Pro / CHF 29 tenant CHECK — with automated extraction, `Akonto` reconciliation, Swiss-law checks)**; veriloc.ch (CHF 9.90); mietkosten.ch (CHF 19.90); reklamiere.ch (free/CHF 79 PRO); nebenkostenpruefen.ch (CHF 29); lawgo.ch (CHF 29); **nebenkosten.guru (€1.99 — German law); nebify.de (€24.90, DE)**; mietvault.ch; gestorent.ch; fairwalter.com; arcaimmo.ch; immoware.ch; nebenkosten-rechner.ch; mietpult.ch; vermieternavi.ch; etagia.ch; einfachstweg.ch; kring.ch; syndia.ch.
- Round-3 field clears (context): tapr.ch; invox.ch; abaninja.ch; opensteuerauszug; swisstaxkit.ch; pvshare.ch; zevvy.org; leg-app.ch; celium.ch.

Full per-round citations are consolidated in [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md), [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md), and [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md).

### 7.3 Open questions carried into execution (recorded, not hidden)

1. **Swiss NKA defect-rate study** — no Swiss equivalent of the Mineko study exists; the 50-settlement pilot audit (Day-30 checkpoint) doubles as the first Swiss data point and the launch content asset.
2. **Referenzzins engine scope** — reservation-clause variants across lease generations are the long tail; v1 covers standard Art. 269d math, exotic clauses route to the ≤3-questions digest.
3. **FR/IT corpus provenance** — the l10n agent needs legally-reviewed FR/IT terminology (décompte de charges / conguaggio); one native-speaker review pass per language before GA, budgeted in sprints 9–10.
4. **Tenant-portal retention policy** — exact expiry (limitation-period-aligned) and access logging need a short revDSG legal review before the first portal ships.
5. **SAM pinning** — the ~200k private-landlord estimate needs the BFS Gebäude-/Wohnungsstatistik deep-dive flagged by the Market Analyst in Round 1; before DE expansion, not before CH launch.

Each open question has an owner (the builder), a deadline (the corresponding validation horizon in [`BUSINESS_PLAN.md`](./BUSINESS_PLAN.md) §9), and a kill-criterion linkage — the wargame's evidence discipline, carried into delivery.

---

## 8. Document Map

- **This repository (`kvasir-inc/nebenkost`):** [`README.md`](README.md) · [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) · [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) · [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) · [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) · [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) (this file)
- **Portfolio sibling (`kvasir-inc/flusswaechter`):** [Repository](https://github.com/kvasir-inc/flusswaechter) · [Business Plan](https://github.com/kvasir-inc/flusswaechter/blob/main/BUSINESS_PLAN.md) · [Wargaming Consensus](https://github.com/kvasir-inc/flusswaechter/blob/main/WARGAMING_CONSENSUS.md)

---

*Consensus record closed 2026-12-31 · **Superseded by the independent post-audit: KILL #14 (71.0/135.0, D3 = 3, D7 = 4)** · Canonical names `NebenkoST` and `Flusswächter` locked per `CONSENSUS_DECISION.md` · This document, the business plan, and all five sibling files constitute the corrected, primary-source-verified post-mortem record of why the 5/5 wargame consensus did not survive primary-source verification — and of every lesson that transferred to the surviving portfolio (`Flusswächter`).*
