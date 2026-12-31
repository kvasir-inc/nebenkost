# MARKET POTENTIAL — `NebenkoST` (`kvasir-inc/nebenkost`)
**Ruleset-Verified, Quadrilingual Swiss Landlord Settlement (`Nebenkostenabrechnung` / `Décompte de charges`) & `Referenzzins` Compliance Autopilot** *(concept — killed by post-audit, Kill #14)*
*Author: Market Agent (Market Analyst lens) · Status: **Post-audit corrected & archived (Kill #14)** · Date: 2026-12-31 · Consensus Mean was 91.2/135.0; **post-audit score 71.0/135.0, D3 = 3 (auto-kill)***
*Tagging: `[E]` = externally verified fact with named source · `[A]` = explicit planning assumption (owned by this document, challenge via `WARGAMING_CONSENSUS.md`)*

---

## 1. Product thesis in one paragraph

Switzerland's 2025–2026 **tenant-AI shock** turned the landlord's annual `Nebenkostenabrechnung` from paperwork into a document that AI tools grade instantly. `NebenkoST` was designed for **self-managing private residential landlords with 1–15 units, in all four Swiss languages (DE/FR/IT/EN) from day 1**: upload/photograph utility invoices & meter readings + import `camt.053` Akonto payments → a deterministic **OR Art. 257a–g / VMWG** allocation engine (pure code, per-line legal citations) → a deterministic **Pre-Send Ruleset Verification check** re-checks the draft against our codified Swiss-law rule classes (no third-party-tool equivalence claimed) → settlements that pass ship with a bounded **Ruleset Verification Report**, per-tenant cited PDF, **shareable Tenant Proof Portal** and ISO 20022 **QR-bill** balance settlement — plus year-round contract-aware **OR Art. 269d `Referenzzins`/CPI rent-adjustment watch** keyed to the **BWO-published** reference rate with official cantonal form pre-fill. No Mahnwesen, no Betreibung, no advice. *(Post-audit: killed — `kostenklar.ch` overlaps the core workflow.)*

---

## 2. Validated structural demand & the 2026 Tenant-AI Shock `[E]`

### 2.1 The market is Europe's largest tenant block — and its disputes are measurable
- **2,477,061 households** lived in rented dwellings end-2024 vs. 1.45M owner-occupied — **64% of dwellings rented, the highest share in Europe** (ahead of DE 55%, DK 47%, AT 44%) `[E: BFS Wohnverhältnisse, data published 03/2026; Mieterverband dossier, Oct 2026]`; Eurostat puts the person-level share at **58.0%**, still #1 of 34 countries `[E: Eurostat ilc_lvho02]`.
- Average net rent 4-room flat end-2024: **CHF 1,708**; the 2023 reference-rate hikes triggered broad rent adjustments `[E: BFS, 03/2026]` — every adjustment event is a legal-logistics burden for self-managing landlords.
- **Schlichtungsverfahren (BWO primary statistics — post-audit correction):** 2024 — **42,424 new / 45,300 completed**; 2025 — **36,998 new / 35,677 completed**. `Mietzinserhöhung` is the #1 topic (14,253 completed 2024; 2,964 H1 2025), `Ordentliche Kündigung` #2 (4,596 2024; 2,573 H1 2025); **explicit Nebenkosten completions: 1,187 in 2024 (620 H1 + 567 H2, ≈2.6%) and 619 in H1 2025 (≈3.4%)** `[E: bwo.admin.ch, Statistik der Schlichtungsverfahren 2024/2025]`. The earlier "43,000+/yr, Nebenkosten #1" claim repeated a secondary source (`nebenkostenpruefen.ch`) and was wrong on the primary table.

### 2.2 Settlement defect rates — DACH evidence with a strict qualifier
- **86% of audited settlements defective**; average tenant overcharge ≈ €565/yr; average demanded back-payment ≈ €907; **151,348 paid audits** at Mineko alone; error classes: 74.6% "unkonkret" positions, 33.4% non-contracted costs, 26% formally defective positions `[E: Mineko Nebenkosten-Studie 2026, n=37,000]`. **Post-audit qualifier: Mineko's sample is self-selected and German — it is not a Swiss baseline and must not be cited as one.**
- **~50% of all settlements contain errors** per the German Tenants' Association (DMB); Finanztip/Yourxpert corroborate 75%+ on submitted cases `[E: Finanztip press release Aug 2026; DMB via MDR/Sparkasse]` — same German caveat applies.
- Swiss law is structurally analogous (OR 257a–g + VMWG; 5-year Verjährung for periodic claims per `OR Art. 128 Ziff. 1`; unjust-enrichment reclaim at 3 years from discovery / 10 years absolute per `OR Art. 62 ff. / 67 Abs. 1`) but — post-audit correction — **there is no statutory deadline to contest an annual settlement** (*keine gesetzliche Einsprachefrist*; `OR Art. 257d` governs payment arrears, not contests), and **no binding Swiss error-rate study exists** `[A1: we assume a rate at or above the DMB 50% floor — low standardization in CH settlement formats per Mieterverband checklist; unvalidated]`.

### 2.3 The 2025–2026 Tenant-AI Shock — the demand inflection
Eight-plus free/cheap AI tenant-side NKA checkers went live in Switzerland in 2025–2026, turning every sloppy Excel settlement into a contest-ready case file within minutes:

| Tenant AI checker (live Dec 2026) | Model | Price |
|---|---|---|
| `veriloc.ch` | Upload Mietvertrag + Abrechnung → audit + objection letter | free → **CHF 9.90** |
| `mietheld.ch` | "KI analysiert in Sekunden" | free → paid |
| `reklamiere.ch` | Position-by-position AI classification, Zürich data | free → **CHF 79/yr PRO** |
| `nebenkostenpruefen.ch` | 60-second AI check + Widerspruch letter | free → CHF 29 |
| `mietkosten.ch` | AI check vs. regional benchmarks + OR 257a/b | free → CHF 19.90 |
| `nebenkosten.guru/ch` | AI check + letter — **explicitly German law, not a Swiss-law comparator** | free → **€1.99** |
| `lawgo.ch` | Rule-based (non-AI) check, Swiss law | free → CHF 29 |
| `kostenklar.ch` | Tenant pre-check ("Rechtsprüfung nach Schweizer Recht") | CHF 0 pre-check / **CHF 29 CHECK** |
| `mietzins-check` / `mietcheck-app.ch` | AI Mietzinsherabsetzung letters | **CHF 9.90** |
| `nebify.de` (DE) | German-law AI NKA check, marketed into CH queries | **€24.90** |

`[E: all sites live, checked Dec 2026; pricing per site pricing pages; post-audit pricing corrections applied — the €1.99 anchor is a German-law product and must not be read as the Swiss-law price floor]`

**Strategic consequence (the consensus thesis — and its post-audit limit):** the *tenant side* of this wave is a CHF 0–29.90 commodity war we deliberately refused to fight. Its effect is to convert landlord compliance from "optional polish" into **financial self-defense** — every landlord's settlement now faces instant AI-grade scrutiny. Demand for *production-side, well-documented* tooling plausibly grows with every tenant checker launched `[A2: hypothesis — the paradox that powers the funnel; **unvalidated and, post-audit, moot: the concept was killed**]`. **There is no statutory contest deadline to weaponize** (post-audit correction): the urgency framing rests on contractual terms, limitation windows and reputational exposure only.

---

## 3. Bottom-up TAM / SAM / SOM (explicit formulas)

### 3.1 Swiss beachhead
| Step | Formula | Result | Status |
|---|---|---|---|
| Private landlords, CH | Share of 2.48M rented dwellings held by private individuals in 1–20-unit parcels | **≈ 200k landlords** | `[A3: derivation from BFS building-size statistics pending; pinned in FINANCIAL_MODEL.md]` |
| Self-managing (no professional Verwaltung) | ≈ 40% of the above | **≈ 80k** | `[A4]` |
| Language-region split of the self-managing base | Deutschschweiz ~65% · Romandie ~25% · Ticino ~8% · other ~2% | 52k / 20k / 6.4k | `[A5: mirrors BFS language-region population shares; verify against owner-residence data]` |
| Realistic WTP | See pricing ladder; blended ACV at mature mix | ≈ CHF 134/yr | `[A6: mix below]` |
| **TAM (CH, theoretical)** | 200k × CHF 120 avg | **≈ CHF 24M/yr** | `[A]` |
| **SAM (CH, self-serve)** | 80k self-managers × CHF 100–134 | **≈ CHF 8–10.7M/yr** | `[A]` |
| **Y3 SOM (canonical P50)** | **≈ 1,600 paying landlords × ≈ CHF 134 blended ACV ≈ CHF 215k ARR**; solo net P50 **CHF 165–210k** at ~2.5–3.5 hrs/wk, 88–92% gross margin — **all `[UNVALIDATED HYPOTHESES]`** | | `[spec: CONSENSUS_DECISION §3 — canonical, aligned across all 7 repo files; killed post-audit]` |
| Mix behind the CHF 134 blend | ~40% Solo (CHF 89) / ~50% Portfolio (CHF 149) / ~10% Plus (CHF 219) → 33.8 + 74.5 + 26.3 ≈ **CHF 134** | | `[A6]` |
| Penetration implied | 1,600 / 80,000 self-managers | **2.0%** | `[A7]` |
| P25 downside | Trust-seasonality slower; ~900 landlords × CHF 120 | ≈ CHF 108k ARR | `[A]` |

### 3.2 Phase-2 Germany expansion (Y3+, same engine, BGB §556/BetriebskostenV re-spec)
- **5.2–5.5 million private landlords** in Germany (BBSR/IW/Haus & Grund convergence), holding **~16.1M of 25M rental flats = 64.4% of rental stock**; the typical private landlord owns **one unit**; 58% of Haus & Grund members rent out 1–5 units `[E: IW Köln "Private Vermieter in Deutschland," Jun 2025; Haus & Grund Vermieterbefragung 2025 (n≈9,000); Bundestag Drucksache 21/8091, Sep 2026]`.
- German systems think in BGB §556 + BetrKV (24-item catalogue, 12-month regime) — different statute, same document shape: *supplier invoices in → per-tenant settlement out*. Expansion is a rules-pack swap, not a rebuild `[A8; IT Architect's deterministic-core design]`. Even 0.1% DE penetration ≈ 5,200–5,500 landlords ≈ CHF 600k+ ARR upside `[A9]`.

### 3.3 The funnel that makes CAC ≈ 0
The **free, unbranded diagnostic checker** ("Test what tenant AI checkers flag in an NKA") is the top-of-funnel: it ranks on the same seasonal query storm the tenant tools compete for, and every user it educates is either (a) a tenant → future landlord, or (b) routed to the production tool ("See how a settlement that passes gets made"). The dual-funnel firewall (R2/BA/FI consensus): the checker never sells dispute letters and is never cross-branded from the landlord product — one engine, two brands, no conflict-of-interest perception `[E: CONSENSUS_DECISION §3; BA R2 §5.2]`.

---

## 4. Competitive teardown matrix — complete Dec-2026 field

Legend: ✅ = yes · ⚠️ = partial · ❌ = no. Columns: **(1)** NKA production, **(2)** deterministic OR/VMWG engine w/ per-line citations, **(3)** `camt.053` bank-sync Akonto matching, **(4)** QR-bill settlement, **(5)** Referenzzins/LIK engine + official forms, **(6)** Ruleset Verification (pre-send checks + bounded report), **(7)** Tenant Proof Portal, **(8)** FR/IT/EN UI, **(9)** Verified pricing.

| Competitor | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 Verified pricing |
|---|---|---|---|---|---|---|---|---|---|
| **NebenkoST** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ *(bounded RVR — killed concept)* | ✅ | ✅ DE/FR/IT/EN day 1 | CHF 89 / 149 / 219 per yr `[E: consensus spec — killed]` |
| **kostenklar.ch** (new CH entrant) | ✅ | ⚠️ **automated invoice-field extraction** + auto "Rechtsprüfung" (Swiss-law checks); **automatic `Akonto` reconciliation** of imported statements — but **no live bank-sync** (post-audit corrected) | ❌ live bank-sync (reconciles imports only) | ❌ | ❌ | ❌ (helpful drafting, no bounded ruleset report) | ⚠️ explanatory check flow (tenant-side) | ❌ DE-only | **CHF 0 free / CHF 9 per settlement / CHF 120 per yr Pro (unlimited) / CHF 29 tenant CHECK** `[E: kostenklar.ch/preise — post-audit corrected]` |
| **nebenkosten-rechner.ch** | ✅ | ✅ 9-point OR/VMWG pre-send gate | ⚠️ bank *import* payment control (not live camt-sync) | ✅ QR-Einzahlungsschein | ❌ | ❌ | ❌ | ❌ DE-only | **CHF 39 one-off (12 mo) + CHF 19.90/additional; or CHF 19/settlement** `[E]` |
| **vermieten.com app** | ✅ basic | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | ❌ | free ≤2 units + IAP `[E]` |
| **MietVault** | ⚠️ NKA-Assistent **"bald"** (roadmap) | ❌ | ❌ | ❌ | ✅ **free** reference-rate alerts (BWO-published rate), Mietzins-Check, Formular 14a, Fristenkalender | ❌ | ❌ | ⚠️ | free basis `[E: mietvault.ch — IT R3 §F4c]` |
| **Gestorent** | ✅ | ✅ KI document-filling | ⚠️ payment monitoring, push | ✅ QR | ✅ Mietzinserhöhung (BWO reference rate + LIK) in allen Stufen | ❌ | ❌ | ❌ German-first | quote/subscription `[E: gestorent.ch — IT R3 §F4d]` |
| **Mietpult** | ✅ | ✅ (print/PDF-era, OR/VMWG) | ❌ | ✅ QR-Einzahlungsscheine (Plus tier) | ⚠️ Referenzzins-Rechner | ❌ | ❌ | ❌ DE-only | CHF 49 one-off / CHF 89–249 per yr `[E: mietpult.ch]` |
| **VermieterNavi** | ✅ | ✅ | ❌ | ✅ QR module (CHF 120–190) | ⚠️ Referenzzins-Rechner | ❌ | ❌ | ❌ | CHF 390–790 one-time desktop licence `[E: vermieternavi.ch]` |
| **Fairwalter** | ✅ (in Buchhaltung suite) | ✅ | ✅ (professional camt module) | ✅ | ✅ Mietzinsanpassung w/ amtliches Formular `[E: IT R3 §F4e]` | ❌ | ❌ | ⚠️ DE-first | CHF 29–99+/mo, 12-mo lock, demo-gated `[E: fairwalter.com]` |
| **LIMMOBI** | ✅ | ✅ | ✅ bank sync | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | from CHF 9/mo `[E]` |
| **ImmoManage** | ✅ (Standard tier+) | ✅ | ❌ at Starter | ✅ QR | ❌ | ❌ | ⚠️ Mieterportal | ❌ | CHF 29–165/mo `[E]` |
| **OwnerHub** | ⚠️ Nebenkosten as module "auf Anfrage" | ✅ | ⚠️ | ✅ | ❌ | ❌ | ❌ | ❌ | CHF 39–199/mo, demo-gated `[E]` |
| **Arca** (Romandie) | ✅ décompte des charges | ✅ canton-aware keys, prorata, **ATF 121 III 460 citations** | ❌ | ✅ QR-factures | ⚠️ | ❌ | ❌ | ✅ **FR-native** (VD/GE/FR/NE/VS); "gestion locative sans régie"; 2 free months | `[E: arcaimmo.ch — IT R3 §F4h]` |
| **immoware** (Ticino) | ✅ conguagli | ✅ CATEF percentages | ✅ ISO 20022 payments | ✅ | ❌ | ❌ | ❌ | ✅ **IT-native** | `[E: immoware.ch — IT R3 §F4i]` |
| **objego** (DE) | ✅ | ✅ BGB/BetrKV — **wrong statute** | ⚠️ (DE banks) | ❌ (no Swiss QR-bill) | ❌ (DE rent law) | ❌ | ❌ | ❌ | free / €7.95 / €0.95 per unit `[E]` |
| **vermietet.de** (ImmoScout24) | ✅ | ✅ BGB — wrong statute; no OR/VMWG, no Swiss QR `[E: R1 teardown]` | ❌ (no auto bank-sync `[E]`) | ❌ | ❌ | ❌ | ❌ | ❌ | €9.90 + €0.99/unit/mo `[E]` |
| **immocloud** (DE) | ✅ | ✅ BGB — wrong statute | ✅ (DE banks) | ❌ | ❌ | ❌ | ⚠️ | ❌ | from €9.99/mo `[E]` |

### Honest reading of the matrix (no hype) — and the post-audit verdict
- The *category* is occupied: at least **seven live CH tools produce NKAs**, from CHF 39 one-off to CHF 29/mo suites. No cell of the market is "empty," and the DE localization threat (vermietet.de-class players) is live, not hypothetical `[E: R1–R3 evidence trail]`.
- The **surviving intersection** — deterministic cited engine + **live `camt.053` bank-sync Akonto matching** (kostenklar reconciles *imported* statements automatically but has no live bank-sync `[E: post-audit correction]`; nebenkosten-rechner has import-only) + **bounded Ruleset Verification Report** (no competitor ships a versioned, hash-cited pre-send check report — but post-audit, self-attestation without independent *Fachanwalt SAV Mietrecht* review cannot be marketed as assurance) + **Tenant Proof Portal** + **contract-aware Referenzzins automation** (MietVault does generic free alerts; nobody does contract-aware window math + form pre-fill + payment-drift triggers) + **one product across DE/FR/IT** (Arca is FR-only Romandie, immoware IT-only, all DE-first tools lack FR/IT) — was judged unoccupied `[E: absence verified per row]`, **but the audit ruled the residual too thin against `kostenklar.ch`'s CHF 0/9/120 automation**: `D3 = 3 → Kill #14`. The wedge would have won by *execution depth + quadrilingual integration*, not by first-mover claims (R2 lesson, MA §A8) — and the panel's own scoring discipline (D3 ≤ 3 auto-kill) applied to the post-audit facts ended it.

---

## 5. Why the excluded adjacencies stay excluded (MVP discipline)

- **STWEG assemblies — excluded.** Six-plus live tools already occupy self-managed Stockwerkeigentum: **etagia (CHF 480/yr, 2 units), EinfachSTWEG (CHF 30/mo, camt.053 import + AI inbox), Kring (CHF 9/mo, open-source, Swiss-hosted), LüHa (CHF 470–1,110/yr), SyndIA (CHF 15/lot/mo, Geneva, human-validation-first)** plus Fairwalter/LIMMOBI STWEG modules `[E: IT R3 §F4g]`. A CHF 9/mo OSS floor and multi-party governance (Versammlung/Beschlüsse) make it a crowded, support-heavy sub-market that would break the one-persona rule.
- **Tenant dispute letters — excluded.** The €1.99–29 price war (nebenkosten.guru at €1.99; mietcheck-app.ch letters at CHF 9.90 `[E]`) is a commoditized one-off business; selling it would also make us the *adversary* of our own paying customers — the brand-firewall problem Finance's rigorous version resolved (`"they arm my tenant, then sell me the shield"`) `[E: FI R2 §3]`. The checker stays free, unbranded, and funnel-only.
- **Mahnwesen/Betreibung — excluded.** A solo-dev product one misconfiguration away from initiating a debt-collection file (Betreibung) is a liability trap; ladder ceilings and user-initiated steps only, or nothing — consensus chose nothing `[E: IT R2 §3.6; BA R2 §5.2]`.
- **Commercial mixed-use / >20-unit portfolios — declined at the gate.** Bespoke-onboarding swamp prevention; routing note to professional suites instead `[E: BA R1 guardrail]`.

---

## 6. Organic SEO, quadrilingual asymmetry & dual-funnel mechanics

### 6.1 Keyword clusters
- **DE:** "Nebenkostenabrechnung erstellen", "Nebenkostenabrechnung Vorlage", "Nebenkostenabrechnung Frist", "Mieter hat Widerspruch eingelegt", per-canton programmatic pages ("…Kanton Zürich/St. Gallen/Wallis"), "Mietzinsanpassung Referenzzins Rechner", "Formular Mietzinserhöhung". Contested but high-intent; incumbents rank with thin content `[E: incumbent blog footprints, R1–R3]`.
- **FR (Romandie):** "décompte des charges locatives", "régularisation des charges modèle", "révision du loyer indice SUVA", per-canton (VD/GE/VS/FR/NE) pages — Arca owns *service* positioning ("sans régie") but publishes thin SEO; the DE-first tool stack is absent here `[A10]`.
- **IT (Ticino):** "conguaglio spese accessorie", "aumento canone locazione" — immoware is service/software-oriented with minimal content footprint `[A10]`.
- **EN (expat landlords):** "Swiss rental property expenses settlement", small but near-zero competition `[A10]`.

### 6.2 Seasonal press & event hooks (free, recurring)
- **March:** BFS annual rent/tenure statistics release — every year `[E: BFS 03/2026 publication pattern]`.
- **Quarterly:** **BWO** hypothetical reference-rate (*hypothekarischer Referenzzinsatz*; `Art. 12a VMWG` / `Zinssatzverordnung` SR 221.213.111; published Mar/Jun/Sep/Dec, e.g., 1 Dec 2026 = 1.25%) — each change is a mass Mietzinsanpassung event and a re-engagement push for the engine `[E: BWO publication cadence per Art. 12a VMWG; MietVault/Gestorent productize alerts — demand proof]`.
- **Q1–Q2:** settlement season; the BWO Schlichtungsverfahren statistics (42,424 new cases 2024; 36,998 in 2025) and tenant-checker launches are perennial press hooks `[E: BWO; launch coverage pattern]`.

### 6.3 The dual-funnel conversion mechanics (consensus-locked)
1. Free unbranded checker → shows *n* AI-flagged issues → CTA: "See what a settlement that passes looks like" → landlord waitlist (never a tenant dispute sale).
2. Every **Tenant Proof Portal** page is a public, branded, line-cited artifact — tenants share them, other landlords discover them; the output is the ad `[E: BA R1 §Idea1 loop]`.
3. The **Ruleset Verification Report** was designed as the viral/trust asset: a bounded, verifiable report on the settlement PDF answering the exact question tenant AI raises ("what was checked, and by which ruleset?") — with limitations stated, never a guarantee. *(Post-audit: even this bounded form requires independent *Fachanwalt SAV Mietrecht* review before any public assurance positioning.)*
4. Fiduciary referral lane: Treuhänder with landlord clients (a minority but real overlap with the ~9,000-firm fiduciary base `[A]`) get a light referral path — the same channel that monetizes directly in `Flusswächter` `[E: CONSENSUS_DECISION §4]`.

---

## 7. Market risks & defenses

| # | Risk | Class | Defense |
|---|---|---|---|
| R1 | **Price-anchor collapse** — kostenklar CHF 0 calc+check / CHF 9 per settlement / CHF 29 tenant CHECK / CHF 120 per yr Pro; nebenkosten-rechner CHF 39 one-off | High → **confirmed fatal** | The plan was to price for the *ruleset-verified + bank-sync + Referenzzins* bundle (CHF 89–219/yr ladder); the post-audit audit found kostenklar's automation already covers extraction + `Akonto` reconciliation + Swiss-law checks, collapsing the differentiation. **Kill #14 triggered.** |
| R2 | **kostenklar adds bank-sync + FR/IT** (the nearest fast follower; already has AI ingestion + automatic `Akonto` reconciliation + tenant+landlord sides — post-audit corrected) | High | Their stated non-goals ("keine vollständige Immobilienbuchhaltung, keine Bankanbindung" `[E: IT R3 §F4a]`) show the flank — but assume a 6–12-month copy window `[A11]`. Defense: ship the full intersection first, compound the portal/RVR artifact loop, and own Romandie/Ticino language depth. **Post-audit: moot — the intersection thesis itself was killed (Kill #14).** |
| R3 | **vermietet.de/DE players localize to CH** | Medium | OR/VMWG + VMWG keys + QR-bill + cantonal forms + FR/IT are a structural lock-out; DE domestic market is larger and keeps them busy `[A12]`. |
| R4 | **Document-liability events** (wrong allocation key → contested settlement) | Medium | Hardcoded OR/VMWG allow-lists as versioned data; user-confirmed allocation keys; in-document citations (lease §, OR/VMWG article, invoice ID); decline-gate for ambiguous leases; the bounded **Ruleset Verification Report** (not an assurance claim) is the pre-emption layer `[E: consensus architecture]`. |
| R5 | **Seasonality** (Q1–Q2 revenue concentration) | Medium | Annual billing upfront; **BWO reference-rate alerts** + Verjährung clock as year-round retention hooks; batch infrastructure for the Q1 spike `[E: Finance R2 §BA-1 stress test]`. |
| R6 | **Tenant-checker rule-set drift** (our ruleset check must track 8+ public tools) | Low | The check implements the *statutory* rule set (OR/VMWG/case law) — but post-audit: **no equivalence with third-party proprietary tools is claimable**; the bounded RVR must state its own ruleset scope only, and any stronger claim requires independent *Fachanwalt SAV Mietrecht* review `[A13 — upgraded from assumption to binding constraint]`. |
| R7 | **Perceived double-agency** (auditor for tenants, tool for landlords) | Medium | Solved by design: free checker is unbranded, never sells letters, no cross-linking; aggregate anonymized error-class frequencies (not individual cases) feed the product's allow-lists `[E: FI R2 firewall protocol]`. |

---

## 8. Canonical alignment
- Pricing: **Solo CHF 89/yr (1–2 units) · Portfolio CHF 149/yr (≤10 units; bank-sync + Referenzzins engine + Tenant Proof Portal) · Plus CHF 219/yr (≤20 units)**. Gross margin ~88–92% `[UNVALIDATED HYPOTHESIS — modeled, not measured]`.
- Year-3: **P50 ≈ CHF 215k ARR** (≈ 1,600 paying landlords × ≈ CHF 134 blended ACV); **solo net P50 CHF 165–210k at ~2.5–3.5 hrs/wk** — **all `[UNVALIDATED HYPOTHESES]`** (0 customers, 0 audits at archive); P25 ≈ CHF 108k ARR `[A]`.
- Exclusions (locked): STWEG assemblies, commercial mixed-use, >20 units, Mahnwesen/Betreibung, paid tenant dispute letters.
- **Post-audit status: KILL #14 — score 71.0/135.0, D3 = 3 (kostenklar.ch moat overlap), D7 = 4 (legal-premise + assurance risks).**
- Portfolio note: shares ~40% technical rails with `kvasir-inc/flusswaechter` (`camt.053` ingestion → confidence-gated extraction → deterministic engine → QR-bill → Paddle MoR → Swiss revDSG hosting); zero buyer/keyword/liability overlap; counter-cyclical cashflow (Q1–Q2 NKA season vs. flat monthly SME audits) `[E: CONSENSUS_DECISION §4]`.

---

## 9. Sibling documents (this repository)
Full dossier at [`github.com/kvasir-inc/nebenkost`](https://github.com/kvasir-inc/nebenkost):
- [`README.md`](README.md) — product overview & quick facts
- [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) — GTM sequencing, funnel design & fiduciary referral lane
- [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) — landlord persona math & the Ruleset Verification Report story
- [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) — deterministic OR/VMWG engine, agent fleet, revDSG posture
- [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) — P50/P25 cashflow, seasonality & churn model (source of the canonical Y3 numbers)
- [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) — 3-round adversarial history, kill evidence & 5/5 sign-off
- **Portfolio sibling:** [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) — Zero-Migration Swiss SME Spend-Leakage & Vendor Price-Benchmarking Platform
