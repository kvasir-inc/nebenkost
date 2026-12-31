# NebenkoST — Value Proposition

> **⚠️ POST-AUDIT STATUS: KILLED / ARCHIVED (Kill #14 of 15 — Post-Audit Score `71.0 / 135.0`, `D3 Moat = 3/10` Auto-Kill).** Retained as a corrected research record. Key corrections below: no statutory 30-day contest deadline exists (`OR Art. 257d` ≠ settlement contests); the reference rate is published by the **BWO**, not the SNB; `kostenklar.ch` already overlaps the core workflow (CHF 0/9/120); "Audit-Pass Seal" is replaced everywhere by the bounded **Ruleset Verification Report**; all financial/ops figures are **[UNVALIDATED HYPOTHESES]**.

**"A legally-cited settlement your tenant's AI can't break — produced in 20 minutes a year, defended in public before it's ever sent."** *(Post-audit note: the assurance implied here is not claimable — the shipped artifact was redesigned as the bounded Ruleset Verification Report, and the concept was killed before launch.)*

This document is the deep-dive Value Proposition for the self-managing Swiss residential landlord (primary persona) and the tenant viewing the Proof Portal (secondary persona), the 20-minute annual workflow across web and mobile, the quantified ROI against property managers and legal disputes, and the dual-funnel firewall + scope guardrails that keep the product defensible and the founder passive.

---

## 1. Primary Persona — The Self-Managing Swiss Residential Landlord (1–20 units)

### 1.1 Who they are

- A private owner of 1–20 rented residential units — often an inherited flat, a former primary residence now rented, or a small two-to-six-unit building — spread across the **Deutschschweiz**, **Romandie** (Vaud, Geneva, Fribourg, Valais, Neuchâtel, Jura), and **Ticino**.
- They self-manage: no professional *Verwaltung* (which charges **CHF 150–400+ per property per year** and won't take small portfolios), no bookkeeper. Their stack is Excel, a shoebox of supplier invoices, their bank's e-banking, and memory.
- Statutory reality: the annual **Nebenkostenabrechnung** (*décompte de charges*) is a legal obligation under **OR Art. 257a–257f**, renewing every year, forever. It must be traceable, contract-bounded, and delivered on time. **Post-audit legal correction: there is NO statutory deadline to contest an annual settlement** (*keine gesetzliche Einsprachefrist*, Mieterinnen- und Mieterverband); `OR Art. 257d` governs payment arrears/eviction, not contests; `OR Art. 257b Abs. 2` receipt inspection cannot be time-limited; 30-day rules (`OR Art. 269d Abs. 3` / `Art. 270b Abs. 2`) apply only to unilateral contract modifications on official cantonal forms; a lease-level 30-day *Saldovereinbarung* (`BGer 4C.24/2002`) still leaves unjust-enrichment reclaim rights (`OR Art. 62 ff.`, `Art. 67 Abs. 1`) and 5-year periodic-claim limitation (`OR Art. 128 Ziff. 1`). Contested positions can reach the *Schlichtungsbehörde* — **but Nebenkosten is a minority slice: 1,187 of 45,300 completed cases in 2024 (≈2.6%), 619 in H1 2025 (≈3.4%)** per BWO primary statistics (rent increases and terminations dominate).
- And since 2025–2026, the tenant side is armed: **8+ free/cheap AI checkers** (`veriloc` CHF 9.90, `mietheld`, `reklamiere` free/CHF 79 PRO, `nebenkostenpruefen` CHF 29, `mietkosten` CHF 19.90, `kostenklar` CHF 0/29, `lawgo` CHF 29) audit a photographed settlement in ~60 seconds and produce an objection letter. Germany's data says what *can* land next — **86% of audited settlements defective, €565 average annual overcharge, €907 average back-payment demand (Mineko; a self-selected German sample, not a Swiss baseline)**.

### 1.2 Value Proposition Canvas — Landlord

**Customer jobs**
1. **Statutory job:** produce a complete, traceable, on-time NKA per unit — every year, without fail.
2. **Defensive job:** survive the tenant's AI audit (and, occasionally, the Mieterverband) without a dispute escalating.
3. **Revenue job:** make justified Mietzinsanpassungen (OR 269d reference-rate/CPI) — correctly, on time, with the right cantonal form.
4. **Peace-of-job:** stop lying awake about the shoebox of invoices and the *Fristen*.

**Pains**
- Excel allocation keys are brittle (per m², per head, per meter — often mixed); one wrong key = a contestable document.
- Unbilled positions (e.g., "Reparaturen") are the classic dispute trigger — and the landlord doesn't know which positions are *umlagefähig*.
- Payment matching across Akonto QR-bills is manual; meter readings live in a basement notebook.
- Cantonal forms (Vaud/GE *décompte* strict formats) and language barriers: the Romandie landlord gets German-only tools.
- No statutory contest deadline exists, but contractual *Saldovereinbarungen* and the 5-year/3-year-10-year reclaim windows still create real Q1 exposure; **BWO** reference-rate windows pass unexploited.

**Pain relievers**
- Deterministic allocation engine with **hardcoded OR/VMWG allow-list** — an impermissible position triggers a warning *in the landlord's own document*, never a consultation.
- `camt.053` import with QR-reference auto-matching (Portfolio tier) — payments reconcile themselves.
- Mobile camera capture: utility bills, basement heating/water meters, photographed once a year.
- **FR/IT/EN + DE from day 1** — Vaud/Geneva *décompte* strict forms encoded; the first AI-native quadrilingual settlement tool.
- `Referenzzins`/CPI watch: push alert when a contract's adjustment window opens, official cantonal form pre-filled.

**Gains / expected outcomes**
- A settlement that *passes the internal ruleset check* — evidenced by a bounded **Ruleset Verification Report** (ruleset version, checks run, input hashes, timestamp, limitations; no legal-compliance guarantee).
- A **Tenant Proof Portal** link that answers every line item before the tenant's AI is even consulted — the dispute defused at the source.
- Year-round calm: the compliance clock (5-year Verjährung, delivery deadlines, adjustment windows) runs itself.
- Looking professional: the QR-bill, the portal, the cited PDF — the landlord's output looks like a régie's, at CHF 119/year not CHF 400/unit.

### 1.3 Gain creators & pain relievers — the complete canvas lists

**Pain relievers (each mapped to a shipped capability)**
| Landlord pain | Reliever |
|---|---|
| Excel allocation keys are brittle and disputed | Deterministic engine + mandatory user-confirmed keys, 4 standard patterns on ambiguity — never invented |
| "Is this position even umlagefähig?" | Hardcoded OR/VMWG allow-list; impermissible positions warn *in the document* |
| Payment matching by hand | `camt.053` import with QR-reference auto-matching (Portfolio tier) |
| Meter readings live in a basement notebook | Mobile camera capture, once a year |
| Romandie/Ticino language & form barriers | DE/FR/IT/EN from day 1; Vaud/Geneva décompte strict forms encoded |
| BWO adjustment windows pass unexploited | Contract-aware OR 269d watch + cantonal form pre-fill |
| The shoebox | E-mail-forwarding invoice intake; confidence-gated extraction, max-3-questions batching |

**Gain creators**
| Expected gain | Creator |
|---|---|
| Settlement survives the tenant's AI audit | Deterministic Pre-Send Ruleset Check + bounded **Ruleset Verification Report** (no pass-rate statistics exist — 0 audits run at archive) |
| Disputes never start | Tenant Proof Portal answers every line before it's asked |
| Look professional at micro-landlord scale | Régie-grade output (cited PDF + portal + QR-bill) at CHF 119/yr avg |
| Year-round calm | Compliance clocks (deadlines, 5-year Verjährung, unjust-enrichment windows) run themselves |
| Justified rent adjustments | Referenzzins/CPI engine matched to each contract's clause type |
| Social license | Transparency portal turns "the landlord" into "the landlord who shows their math" |

**Products & services (what we actually deliver)**
Per-tenant settlement PDF with legal citations · per-tenant portal link with drill-down + QR-bill · Ruleset Verification Report · annual run wizard (mobile capture → confirm keys → pre-send ruleset check → issue) · `Referenzzins` alerts + form pre-fill · `camt.053` reconciliation · Verjährung/deadline clock.

---

## 2. Secondary Persona — The Tenant at the Proof Portal

The tenant is not a buyer; they are the reason the buyer stays. Their experience is designed deliberately:

| Tenant moment | Without NebenkoST | With NebenkoST |
|---|---|---|
| Envelope arrives with a CHF 640 Nachzahlung | Suspicion → phone photo → cheap AI checker → 14 contested positions → objection letter *(note: several tenant tools are German-law; Swiss-law tools charge CHF 9.90–29)* | Portal link on the letter: *"Every line, explained and cited."* |
| "Why is heating CHF 89/m²?" | Guesswork; the landlord answers defensively | Drill-down: consumption × tariff × allocation key, with the lease clause quoted ("per your lease §4") |
| "Is this even legal?" | Google → Beobachter article → anxiety | Each line tagged against the VMWG allow-list; impermissible positions would already have been flagged *before* sending |
| "I'll contest this" | Schlichtungsverfahren — weeks, stress, CHF 250/hr lawyers | **Mistrust eliminated before the dispute starts** — the portal is the counter-argument |
| "How do I pay the balance?" | Bank details hunt | **QR-bill** rendered in the portal, one scan |

The strategic point: **the tenant portal is the product's distribution surface.** Tenants talk to other tenants; rental listings reference "transparent Abrechnung"; every portal page carries discreet branding and *"Also a landlord? Create yours free."* The output *is* the ad — into exactly the audience (small landlords) that is hardest to reach with advertising.

---

## 3. Web + Mobile UX Flow — The 20-Minute Annual Run

**Once per year, ~20 minutes per property; the other 50 weeks, the product watches.**

1. **Mobile capture (minutes 0–5).** Photograph the year's utility bills (heating, water, electricity, waste, chimney sweep) as they arrive or in one batch session; snap basement meter readings once. E-mail-forwarding inbox is the alternative path ("forward the supplier's PDF — done"). Confidence-gated extraction prepares everything; anything ambiguous is **batched into at most 3 questions**, asked once, in plain language — never silently guessed, never a ticket.
2. **Confirm allocation keys (minutes 5–10).** The AI proposes the allocation key per cost position from the lease's Nebenkosten clause (photographed once at setup). The user confirms with one click — **we never invent a key.** Four standard patterns offered where the clause is ambiguous (per m² / per head / per meter / mixed).
3. **Ruleset-verification pre-send check (minutes 10–12).** The draft settlement is re-checked by our deterministic engine against **our codified Swiss-law rule set** (OR 257a/VMWG-derived rule classes; no third-party-tool equivalence claimed). Flagged positions are fixed or explicitly cited. The final document carries the bounded **Ruleset Verification Report**.
4. **1-click issue (minutes 12–15).** Per-tenant PDF (cited), **Tenant Proof Portal** links, **ISO 20022 QR-bill** for any balance due — generated, ready to send. Portfolio tier: `camt.053` reconciliation marks paid Akonto instalments against each tenant's account automatically.
5. **The other 50 weeks (passive).** `camt.053` payments keep reconciling; the Verjährung and deadline clocks tick; **BWO `Referenzzins` quarterly publications** trigger contract-aware OR 269d alerts with cantonal form pre-fill — one tap to approve the Mietzinsanpassung draft. Next January, the rollover (credits/deficits, year-over-year comparison: *"Heizung +12% vs. Vorjahr"*) is pre-staged.

**Design law:** the AI only extracts and classifies with confidence scores; **every number that matters is produced by deterministic, versioned, regression-tested code.** The LLM drafts nothing a statute cares about.

### 3.1 Edge cases & the error philosophy (why support stays near zero)

- **Low-confidence extraction never guesses.** Anything below threshold is blocked and batched into at most **3 plain-language questions per cycle** — asked once, answered by checkboxes where possible.
- **Ambiguous lease clause ≠ invented interpretation.** The user picks one of 4 standard allocation patterns; the document then cites *their* choice and the lease section.
- **Impermissible positions warn in-place.** An "umlagefähig" violation renders as a warning banner inside the landlord's own document — self-service compliance education, zero consultation tickets.
- **Decline-gate.** Commercial mixed-use, >20 units, or pathological structures → polite decline with a routing note. The swamp is avoided by refusing to enter it.
- **Camera capture fallbacks.** No API meter? Photograph it. No PDF bill? Forward the e-mail. The pipeline degrades gracefully; it never silently drops data.
- **Expectation-setting at onboarding.** The tenant portal, the RVR's meaning and limitations, and the **correct legal-deadline picture** (no statutory contest deadline; contractual and limitation clocks only) are explained in the first run — defusing the "what does this mean for *me*" ticket class before it exists, and not exploiting a legal misconception that the post-audit review debunked.

### 3.2 What the mobile app is (and isn't)

**Is:** the capture edge (bills, basement meters, lease clause photos) and the decision edge (1-tap BWO reference-rate adjustment approvals, push alerts on adjustment windows and delivery deadlines).
**Isn't:** a full management suite. Rent accounting, contract management, and messaging stay out of scope — the annual settlement and its compliance clocks are the product.

---

## 4. Quantified ROI — The Three Alternatives, Priced Honestly

| Alternative | Real cost today | Failure mode | NebenkoST |
|---|---|---|---|
| **Professional property management** | CHF 150–400+ **per property per year** — CHF 1,200–8,000 for a 4–20-unit landlord | Won't accept small portfolios; generic output; you still chase them | **CHF 89–219/yr total**, all units, self-serve |
| **Disputed settlement** | CHF 250/hr legal advice; Schlichtungsverfahren costs; weeks of stress; a lost contest can claw back years of positions | The 2026 default for sloppy Excel settlements — now machine-detected | The **Ruleset Verification Report + Proof Portal** are the pre-emptive strike: disputes mostly never start. One avoided procedure pays for a decade of subscriptions `[UNVALIDATED HYPOTHESIS]` |
| **Manual calculators & desktop tools** | `kostenklar.ch` CHF 0 calc+check / CHF 9 per settlement / CHF 120 per yr Pro — **with** automated invoice-field extraction, allocation keys, automatic `Akonto` reconciliation, automatic Swiss-law checks, multi-property history and PDF export (post-audit corrected); `Mietpult` CHF 49 one-off / CHF 89–249/yr (print/PDF-era); `VermieterNavi` CHF 390 one-time desktop licence | Post-audit: kostenklar's overlap on the core workflow is the reason this concept was killed — the differentiation left (live bank-sync, FR/IT, contract-aware 269d engine) was judged too thin | Full pipeline: capture → engine → ruleset report → portal → QR-bill, with live reconciliation — a residual lane, not a moat |

**Worked example (5-unit landlord, Zurich):** today — 2 weekend days assembling Excel, CHF 180 in stationery/QR effort, one contested position on the 3rd floor (heating key), one letter from the tenant's lawyer (CHF 350 at the low end), settlement resolved with a CHF 210 concession. With NebenkoST: CHF 149/yr, 20-minute run, zero contested positions, portal link answered the question before it was asked. **First-year ROI: the avoided dispute alone pays ~5×; every subsequent year is pure calm at CHF 149.**

**For the Romandie/Ticino landlord, add the availability argument:** before NebenkoST, the choice was German-only tools (wrong language, wrong forms) or pro régie software at CHF 800+/yr behind demo gates. There was no self-serve option in French or Italian. Now there is one.

---

## 5. Quantified ROI — Segment-Level Sanity Check

| Landlord profile | Current alternative cost | NebenkoST | 3-year delta |
|---|---|---|---|
| 1 flat (inherited, self-managed) | Excel weekends + exposure; property mgmt CHF 300/yr if outsourced | CHF 89/yr | ≥ CHF 630 + dispute risk eliminated |
| 4 flats (two buildings) | CHF 1,200/yr property manager (or DIY + 1 dispute in 3 yrs ≈ CHF 750 legal) | CHF 149/yr | ≥ CHF 3,150 |
| 12 flats (small portfolio) | CHF 3,600–4,800/yr property manager | CHF 219/yr | ≥ CHF 10,000 |
| Romandie 6 flats | German-only tools (unusable) or régie CHF 900+/yr | CHF 219/yr, in French, Vaud forms | Availability itself is the ROI |

Assumptions: property-management band CHF 150–400/unit/yr [wargame R1 evidence]; one avoided Schlichtungsverfahren ≈ CHF 500–1,500 in legal time and concessions at CHF 250/hr; disputes are probabilistic and the 2025–2026 tenant-AI flood plausibly raises their base rate — **[UNVALIDATED HYPOTHESIS]**, and per BWO statistics Nebenkosten is a minority slice (1,187 of 45,300 completed cases in 2024). The entire ROI table is an unvalidated hypothesis at archive time.

---

### 5.1 What success looks like at month 12 (the scoreboard we hold ourselves to)

| Metric | Target | Why it matters |
|---|---|---|
| Ruleset-verification pass rate | ≥ 97% — `[UNVALIDATED HYPOTHESIS]`: 0 self-audits had been run at archive | A bounded internal-QA metric; the RVR's limitations block is the product's honesty feature |
| Landlord NKA runs completed fully self-serve | ≥ 95% `[UNVALIDATED HYPOTHESIS]` | The "20-minute annual run" claim, audited |
| Tenant portal open rate | ≥ 70% of issued settlements `[UNVALIDATED HYPOTHESIS]` | The dispute-prevention thesis, measured |
| Disputes per 100 settlements among active users | < 2 (vs. the BWO baseline: 1,187 Nebenkosten completions in 2024, 619 in H1 2025) | The core ROI promise `[UNVALIDATED HYPOTHESIS]` |
| Support tickets | < 0.1/user/year `[UNVALIDATED HYPOTHESIS]` | The passivity claim, auditable |
| Romandie share of new signups by Q4 | ≥ 30% `[UNVALIDATED HYPOTHESIS]` | The quadrilingual flank actually taken, not just claimed |

Each metric is printed in-product and in marketing — the same conspicuous-truthfulness standard the *Flusswächter* ledger uses, applied to compliance.

---

## 6. Dual-Funnel Brand Firewall & Strict Scope Guardrails

### 6.1 The firewall (why one company can run both sides)

The tenant checker and the landlord autopilot are **complements in equilibrium** — tenant audits discipline landlord output quality, which *raises* landlord willingness to pay for compliance-grade tooling. But the perception risk ("they arm my tenant, then sell me the shield") is real in Swiss relationship culture. The reconciled firewall:

1. **Separate consumer brand/domain** for the free diagnostic checker ("Test what tenant AI checkers flag in an NKA") — never cross-linked from the landlord product's pages; tenants arrive by search, not by push.
2. **The checker is free and stays free.** It never sells tenant dispute letters — that market is a €1.99 commodity war we refuse to fight, and selling "audit ammunition" against our own landlord customers would be a brand conflict we cannot win.
3. **Data firewall:** individual tenant documents never flow toward the landlord product; only **aggregate, anonymized error-class frequencies** ("37% of audited settlements misallocate heating costs") feed the allow-lists and marketing.
4. **Sequencing:** funnel first (cheap, viral, seasonal press waves every Dec–Mar), landlord SaaS two quarters later under the landlord brand. The funnel finances the SaaS and pre-warms its audience.

### 6.2 Scope guardrails (what we will never do — and why that's the moat)

| Excluded from MVP / forever | Reason |
|---|---|
| **Automated Mahnwesen/Betreibung** | A solo-dev product that files payment reminders must never be one misconfiguration away from starting a debt-collection file. Reminders stay with the landlord's existing process; we track deadlines, we don't fire shots. |
| **STWEG assembly management** | `etagia` (CHF 480/yr, FR-first) and `EinfachSTWEG` (CHF 30/mo, DE) already occupy self-managed condo administration; wargame Round 3 killed the expansion on competitor evidence. Allocation-engine variant possible later; not a pitch line today. |
| **Commercial/mixed-use, >20-unit portfolios** | Bespoke-onboarding swamp; the decline-gate ("designed for residential 1–20 units") *prevents* the support swamp that kills solo products. |
| **Legal/tax advice** | Product = document-generation software executing the landlord's own inputs, with in-document source citations and prominent disclaimers. The specification (OR/VMWG/MWG) is the authority, not us. |
| **Open-banking credential custody at launch** | CSV/PDF/photo upload first; `camt.053` files come from the user's own e-banking export. Trust grows into bank-sync, not out of it. |

---

### 6.3 Objection Handling (the first conversations with landlords)

- *"My Excel works fine."* — Your Excel was fine in 2024. In 2026, your tenant photographs it and a cheap AI tool contests it in 60 seconds. The question isn't whether your Excel computes correctly; it's whether the document survives an adversarial review you didn't design for.
- *"I only have two flats — is this overkill?"* — The Solo tier exists exactly for you, at CHF 89/yr: less than one hour of a lawyer's time, and the audit risk you carry is identical to a 20-unit landlord's.
- *"I don't want my tenants seeing my costs."* — The portal shows **your settlement's own lines**, cited — not your books. Landlords running the portal report fewer questions, not more; transparency pre-empts the dispute instead of inviting it.
- *"Can't my Treuhänder do this?"* — They can book it. They cannot run a deterministic pre-send ruleset check, reconcile `camt.053` Akonto payments, or watch BWO reference-rate windows across your contracts — and they charge CHF 200–400/hr for the privilege of trying.
- *"What if a tenant still contests?"* — Your document carries line-level citations and the bounded Ruleset Verification Report. There is no statutory contest deadline (post-audit correction); contestation risk is governed by your lease terms, unjust-enrichment limitation windows (`OR Art. 62 ff. / 67 Abs. 1`) and the 5-year periodic-claim rule (`OR Art. 128 Ziff. 1`) — and good documentation is the strongest position a self-managing landlord has at a Schlichtungsverfahren.
- *"Why should I trust the Ruleset Verification Report?"* — You shouldn't trust it as a guarantee. It states exactly which deterministic checks ran, against which ruleset version, over which hashed inputs, with explicit limitations. Any stronger public claim would require independent *Fachanwalt SAV Mietrecht* sign-off (misleading-assurance risk under `UWG Art. 3`).

---

### 6.4 The pricing ladder's internal logic (why these numbers)

| Tier | Price | Positioning logic |
|---|---|---|
| Free diagnostic | CHF 0 | SEO magnet + trust engine; priced at zero because `kostenklar.ch` already runs a CHF 0 tenant pre-check and we refuse a race to the bottom |
| Solo (1–2 units) | CHF 89/yr | ~~At parity with `kostenklar.ch` (CHF 120/yr) for a superset of capability~~ — **post-audit falsified**: kostenklar's CHF 0/9/120 ladder already includes automated extraction, `Akonto` reconciliation and Swiss-law checks; the remaining delta (live bank-sync, FR/IT, contract-aware 269d) was judged too thin to defend (Kill #14) |
| Portfolio (≤10 units) | CHF 149/yr | ~CHF 15/unit/yr — an order of magnitude below property management (CHF 150–400/unit/yr), so the ROI table never needs a footnote |
| Plus (≤20 units) | CHF 219/yr | Still < CHF 11/unit/yr; the tier a 12-unit landlord upgrades to in one click when the second building arrives |

Annual billing aligns cash flow with the statutory cycle (negative working capital, Finance Expert's R2 pattern); the `Referenzzins` hooks and portal engagement carry the off-season so renewal is a non-decision.

---

## 7. What the 2026 Inflection Means for Each Stakeholder (Closing Frame)

- **For the landlord:** the audit weapon got cheap; compliance-grade output is no longer optional. NebenkoST makes it automatic, quotable, and quadrilingual.
- **For the tenant:** transparency as a product feature — the portal is *their* instrument, and it makes the dispute unnecessary more often than it makes the landlord defensive.
- **For the Schlichtungsbehörden:** every properly cited, VMWG-allow-listed settlement that never gets contested is one fewer dispute — though per BWO statistics, Nebenkosten was only 1,187 of 45,300 completed procedures in 2024; rent increases and terminations dominate the docket.
- **For the founder:** one deterministic engine, one homogeneous buyer, one seasonal spike an agent fleet absorbs — and a market where the competitive gravity of 2026 (free tenant AI everywhere) works *for* the product instead of against it. *(Post-audit: the same gravity — kostenklar's free/automated landlord side — killed it.)*

## 8. The One-Sentence Pitch, Per Audience

- **To the landlord:** *"Your tenants' AI already reads your settlement. NebenkoST is the only tool that writes it to pass — and shows you the proof before you send it."*
- **To the tenant:** *"Your landlord uses NebenkoST. Every line of this settlement is explained, cited, and machine-audited. Here's the portal — check it yourself."*
- **To the Romandie landlord:** *"Enfin un outil qui parle décompte de charges — aux formes vaudoises et genevoises, en français, pour CHF 89 par an."*
- **To the skeptic:** *"OR Art. 257a regenerates your obligation every year whether you like it or not. The only question is whether the document you send is documented well enough to face the AI review your tenant can run for free."* *(Post-audit: this question was not enough to sustain a defensible product — see the banner.)*

---

## Companion Documentation
[README](README.md) · [Business Plan](BUSINESS_PLAN.md) · [Market Potential](MARKET_POTENTIAL.md) · [Technical Architecture](TECHNICAL_ARCHITECTURE.md) · [Financial Model](FINANCIAL_MODEL.md) · [Wargaming & Consensus](WARGAMING_CONSENSUS.md) · Sibling repo: [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter)
