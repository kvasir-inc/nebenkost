# `nebenkost` — Technical Architecture
**kvasir-inc/nebenkost · Ruleset-Verified, Quadrilingual Swiss Landlord Settlement (`Nebenkostenabrechnung` / `Décompte de charges`) & `Referenzzins` Compliance Autopilot** *(concept — killed by post-audit, Kill #14)*
Owner: IT Architect · Status: **Post-audit corrected & archived** (wargame consensus was 5/5 at 91.2/135.0; post-audit 71.0/135.0, D3 = 3) · v1.1, 2026-12-31

> Design contract: **the settlement PDF is produced by pure, versioned Swiss-statutory code — never by an LLM.** AI extracts, classifies, heals, translates, and re-checks drafts; it never invents an amount, a rule, or a legal citation. Every number in the output traces to a source document hash and a rule-pack version.
>
> **Post-audit rename & scope bound:** the customer-facing artifact is the **Ruleset Verification Report (RVR)** — ruleset version, deterministic checks run, input document hashes, timestamp, explicit limitations. It replaces the former "Audit-Pass Seal" / "Tenant-AI-Proof" naming everywhere. The RVR asserts *only* what our own deterministic checks covered; **no legal-compliance guarantee and no equivalence with third-party proprietary tenant-AI tools**; any public assurance positioning is gated on independent *Fachanwalt SAV Mietrecht* review (`UWG Art. 3` risk). Post-audit legal corrections are applied to the deadline logic (§3) and the rate source (§5).

---

## 1. Architectural Philosophy

1. **Pure-code statutory engine.** OR Art. 257a–g, the VMWG (cost-catalogue + allocation rules), and OR Art. 269d (rent-adjustment form duties) are encoded as **versioned rule packs** (`law/or257@1.2.0`), hardcoded allow-lists of umlagefähige positions, and deterministic allocation math. A wrong rule is a bug with a fix and a changelog — not a hallucination with an apology.
2. **Adversarial pre-send verifier with a bounded report.** Because 8+ free/cheap tenant-AI checkers audit every settlement within seconds of receipt, the pipeline *simulates the adversary*: a deterministic checker implementing our codified Swiss-law rule classes re-checks every draft. Drafts that pass all checks get the **Ruleset Verification Report** (rule-pack version, checks run, input hashes, timestamp, limitations stamped on the PDF) — **an internal-QA record, not a compliance certificate or third-party equivalence claim**.
3. **"Never guesses" extraction discipline.** Ambiguity is a *product feature*: the extractor batches questions (≤ 3 per landlord per year) instead of filling gaps. Low-confidence extraction blocks, never auto-completes — this is the anti-dispute guardrail that kills the liability furnace other NKA tools walk into.
4. **Mobile-first capture, bank-verified reconciliation.** The landlord's annual session is: photograph utility bills + basement meters, drag in `camt.053/054` for Akonto payments, confirm keys, approve. Everything else is autonomous.
5. **Quadrilingual from day 1 (DE/FR/IT/EN).** Romandie (décompte de charges, Arca-class expectations) and Ticino (conguaglio) are first-class: cantonal form schemas and terminology packs are data, not code forks.

---

## 2. End-to-End Pipeline

```mermaid
flowchart TD
    subgraph IN["Annual capture (15-min guided session)"]
        A1["Mobile camera:\nutility invoices (heating/water/electric),\nbasement heating & water meters,\nlease Nebenkosten clause photo"]
        A2["camt.053/054 Akonto import\n(QR-reference matching per tenant)"]
    end
    subgraph X["Confidence-Gated Extractor (never guesses)"]
        B1["VLM/OCR extraction →\nsupplier, period, amount, cost category,\nmeter delta, lease clause fields"]
        B2{"confidence"}
        B3["0.93 or higher → auto-post with provenance"]
        B4["0.80–0.92 → batched: ≤3 questions/yr,\nplain-language, per building"]
        B5["below 0.80 → blocked, field-precise error"]
    end
    subgraph C["Deterministic Allocation & Proration Engine"]
        C1["Allow-list filter (VMWG/OR 257a):\nunbilled position → warning banner\nin the user's own document"]
        C2["Allocation keys:\nm² · heads · meters · consumption ·\ncontract-mixed (user-confirmed)"]
        C3["Day-exact proration:\nmove-in/out, vacancy-to-landlord rule,\nrappengenau 0.05 CHF rounding"]
        C4["Cantonal schemas:\nVaud chauffage-variables, Geneva\nforms, heat fixed/variable split\nper building Heizkostenreglement"]
    end
    subgraph V["Pre-Send Ruleset Verification Checker"]
        D1["Rule packs of our own Swiss-law\nrule classes: OR 257a legality,\nVMWG key limits, period correctness,\nproportionality, formal criteria"]
        D2{"all checks pass?"}
        D3["Ruleset Verification Report\n(rule-pack version, checks run,\ninput hashes, timestamp, limitations)"]
        D4["Draft returned with\nfix-list, not sent"]
    end
    subgraph OUT["Delivery"]
        E1["Cited per-tenant PDF\n(every line → lease §, OR/VMWG art., invoice ID)"]
        E2["Shareable read-only Tenant Proof Portal\n(link expires after 5-yr Verjährung)"]
        E3["ISO 20022 Swiss QR-bill\n(balance due / credit carry-forward)"]
    end
    A1 --> B1 --> B2
    A2 --> B1
    B2 --> B3 --> C1
    B2 --> B4 --> C1
    B2 --> B5
    C1 --> C2 --> C3 --> C4 --> D1 --> D2
    D2 -->|yes| D3 --> E1
    D2 -->|no| D4 --> C3
    E1 --> E2
    E1 --> E3
```

**The ≤ 3 questions/yr budget is enforced in code:** a per-building question ledger; a 4th ambiguity in the same cycle *auto-defers to the least-legally-risky default* (e.g., landlord-borne) **and prints its assumption visibly in the PDF** — the tenant checker sees an honest, cited assumption, not a hidden error.

---

## 3. Core Schemas (Postgres 16, Drizzle)

```sql
CREATE TABLE building (
  id uuid PK, landlord_id uuid NOT NULL,
  address jsonb, language_region text CHECK (language_region IN ('CH-DE','CH-FR','CH-IT')),
  canton char(2), abr_period jsonb,          -- Abrechnungsperiode per lease/contract
  heat_split jsonb,                           -- {fixed_pct, variable_pct} per Heizkostenreglement
  rule_pack_version text NOT NULL
);

CREATE TABLE tenancy (
  id uuid PK, building_id uuid REFERENCES building,
  tenant_label text,                          -- no marketing use; FADP-minimal
  move_in date NOT NULL, move_out date,
  area_m2 numeric, rooms numeric, has_meter boolean,
  nk_clause_doc_id uuid                       -- photographed lease clause
);

CREATE TABLE source_doc (
  id uuid PK, building_id uuid NOT NULL,
  kind text CHECK (kind IN ('utility_invoice','meter_photo','lease_clause','camt053','camt054')),
  file_sha256 bytea NOT NULL, ocr_confidence numeric,
  extracted jsonb,                            -- {supplier, period_from, period_to, amount_cents, category, confidence}
  status text CHECK (status IN ('auto_posted','needs_input','rejected'))
);

CREATE TABLE allocation_key (
  id uuid PK, building_id uuid NOT NULL,
  cost_category text NOT NULL,                -- heating, hot_water, cold_water, garbage, ...
  key_type text CHECK (key_type IN ('area','heads','meter','consumption','custom')),
  custom_formula jsonb, confirmed_by_user boolean NOT NULL DEFAULT false
);

CREATE TABLE settlement_line (
  id uuid PK, settlement_id uuid NOT NULL,
  tenancy_id uuid, cost_category text, key_type text,
  total_cents bigint, tenant_share_cents bigint,   -- integer rappen math
  citations jsonb NOT NULL,                        -- [{doc_id, span, rule_id, clause_ref}]
  audit_verdict text CHECK (audit_verdict IN ('pass','flagged','assumption_declared'))
);

CREATE TABLE settlement (
  id uuid PK, building_id uuid NOT NULL, period jsonb,
  status text CHECK (status IN ('draft','verification_failed','verification_passed','sent')),
  rule_pack_version text, report_id uuid, sent_at timestamptz,
  -- Post-audit legal correction: NO statutory contest deadline exists (OR 257d is
  -- payment arrears, not settlement contests). Clocks tracked are contractual and
  -- limitation clocks only:
  limitation_date date GENERATED ALWAYS AS (sent_at::date + interval '5 years')::date STORED,  -- OR 128 Ziff. 1 (periodic claims)
  enrichment_reclaim_relative date GENERATED ALWAYS AS (sent_at::date + interval '3 years')::date STORED,  -- OR 67 Abs. 1 (from discovery; 10-yr absolute)
  saldovereinbarung_deadline date              -- ONLY if the lease contains a 30-day Saldovereinbarung (BGer 4C.24/2002)
);

CREATE TABLE rent_contract (
  id uuid PK, building_id uuid NOT NULL,
  net_rent_cents bigint, ref_rate_basis numeric,   -- reference rate baked into contract
  lik_basis jsonb, reservation numeric,            -- Vorbehalt / Mietzinsreservation
  notice_months int, next_possible_adjustment date
);
```

**Rounding & money rules (hard-coded, unit-tested to the rappen):** integer rappen arithmetic throughout; total allocation distributes the *exact* invoice sum (residual cent allocated to the largest share — printed as "Rundung"); vacancy months are landlord-borne and printed as such; no floating point ever touches a CHF figure.

---

## 4. Pre-Send Ruleset Verification (bounded report, no assurance overclaim)

The checker is a **deterministic rule engine** (`ruleset/checks@0.x`) whose rule packs encode **our own Swiss-law rule classes** (published OR/VMWG checklists and case law — testable without third-party code; **no equivalence with proprietary tenant-AI tools is claimed or implied**):

| Check class | Deterministic implementation |
|---|---|
| Legality per position | Position ∈ VMWG/OR 257a allow-list **and** named in lease clause extraction result; else banner + report refused |
| Contractual basis | Cost position maps to a lease-clause allocation clause or standard VMWG catalogue entry with citation |
| Period correctness | Invoice period ⊆ Abrechnungsperiode; partial periods pro-rated day-exact |
| Proportionality | Key total = 100% ± rounding; no position allocated to vacated months |
| Formal criteria | Landlord identity, period, itemized positions with amounts, **Belegeinsicht offer (OR Art. 257b Abs. 2 — cannot be time-limited)**. **No "30-day Widerspruch window" is printed: `OR Art. 257d` governs payment arrears, and no statutory settlement-contest deadline exists** (post-audit correction; Mieterinnen- und Mieterverband Merkblatt) |
| Management-fee sanity | Verwaltung share ≤ contract cap; honoraria never allocated to tenants unless clause says so |
| Heat/water math | Fixed/variable split consistent with building reglement; meter sums reconcile to invoice totals ± declared losses |

**RVR semantics (post-audit bounded):** `Ruleset Verification Report v(n)` = "checked against ruleset X.Y.Z on date D; every line carries citations; input documents SHA-256-hashed; checks run: [list]." The report is **explicit about its limitations**: it is an automated internal pre-check, **not legal advice, not a legal-compliance guarantee, not OCR/receipt-validity assurance, and not equivalence with any third-party proprietary tenant-AI tool**. Any public assurance positioning requires independent *Fachanwalt SAV Mietrecht* review (`UWG Art. 3` misleading-assurance risk). No pass-rate statistics existed at archive time (0 audits run).

---

## 5. Contract-Aware OR Art. 269d `Referenzzins` & CPI Watch Engine

```mermaid
flowchart LR
    S["BWO publishes\nhypothekarischer Referenzzinsatz\n(quarterly, Art. 12a VMWG)"] --> W["Watcher Agent\ndiffs official BWO feed"]
    B["BFS publishes LIK\ndelta (contract-enabled)"] --> W
    W --> M["Per-lease engine (pure code):\nmax Δ% of net rent per OR 269d/b from\nthe lease's baseline BWO reference rate;\nCPI pass-through only if contract allows;\nreservation (Vorbehalt) arithmetic;\nearliest permissible date\n(notice period, cantonal form duty)"]
    M --> F["Official cantonal form pre-fill\n(Art. 269d OR Formular where mandated)\n+ change letter in 4 languages"]
    F --> U["Mobile 1-tap approval;\nuser signs & sends — we never send"]
```

- **Watcher:** zero-scrape by preference (**BWO/BFS official feeds** — the BWO publishes the authoritative *hypothekarischer Referenzzinsatz*; the SNB only surveys bank data on BWO's behalf — plus a curated diff agent over press sources); any source format change is a P2 healing event, not a data incident.
- **Per-lease math** respects the contract's baked-in reference rate, indexed-clause flags, and accumulated `Vorbehalt`; the UI shows the *entire* computation chain before approval, and every generated letter embeds the same calculation trace ID the support agent later cites.
- **Scope guard:** the product computes and pre-fills; **the user always reviews, signs, and sends.** No automated dispatch of rent increases — this keeps us on the "calculation software" side of the line the Business Analyst defined in Round 1.

---

## 6. Dual-Funnel Domain & Data Firewall (free checker ⇄ landlord workspace)

- **Separate surface:** the free CHF 0 pre-check lives on an unbranded domain (`nk-check.app`-style), a separate Next.js deployment with its own auth realm, its own DB **role** (`funnel_ro`), and zero cookies/shared sessions with the workspace.
- **Data flow is one-directional and aggregate-only:** funnel submissions are discarded after the session result (retention ≤ 30 days, FADP-minimal); only **anonymized error-class frequencies** ("38% of pre-checked settlements misallocate heating fixed/variable") flow into the workspace's rule-pack backlog and programmatic-SEO pages. No funnel record can be joined to a landlord account by any query — enforced by separate roles + an integration test that fails CI on any cross-schema join.
- **Brand firewall:** the funnel never upsells dispute letters (killed as a paid product by Round 2 evidence: 8 free checkers, €1.99 war) and never emails landlords directly; its CTA is a single line: *"See how a settlement that passes this check is built →"* (deep link to workspace signup).
- **Why both directions still win:** the funnel's audit corpus improves the landlord engine's allow-lists; the workspace's tenant Proof Portal is the funnel's best organic content — one corpus, two surfaces, zero conflict (Finance Expert's three-layer firewall, implemented).

---

## 7. The 4 Background AI Agents (ops < 2.5 hrs/week)

| # | Agent | Cadence | Autonomy contract | Human touch |
|---|---|---|---|---|
| 1 | **Statutory-Rule & Case-Law Watch Agent** | weekly + event | Monitors OR/VMWG amendments, BGE decisions, BWO guidance, cantonal form changes; diffs against `law/` packs; opens PRs with new rule versions + fixtures. No rule ships without the regression suite (golden settlements incl. VD/GE/Ticino fixtures) passing | 30 min/month rule-PR review |
| 2 | **Document & Meter Healing Agent** | on failure | Supplier invoice layout drift, meter-photo quality coaching (guided overlay UX), camt edge cases; patches parser profiles in branches with fixtures, like `flusswaechter`'s agent (shared runtime) | 15 min/month |
| 3 | **Quadrilingual L10n & Cantonal-Form Agent** | per release | Maintains DE/FR/IT/EN terminology (décompte/conguaglio/NKA), cantonal form field labels, tenant-portal explanations — always rendering from the structured settlement object, never paraphrasing amounts | 20 min/release |
| 4 | **Trace-Grounded Support Agent** | async | Answers tenant/landlord questions strictly from the calculation trace + citations ("why is heating 12% higher?" → meter deltas + tariff note); hard boundary on legal advice; escalation digest batched weekly | 30 min/week |

---

## 8. Shared Rails with `flusswaechter` (~40%), Stack, 10-Week MVP

**Shared modules:** file-ingest + sha256 dedup; camt.053/054 parser + QRR matching; confidence-gated VLM/OCR extraction service; Swiss QR-bill + PDF/A generator; BullMQ fabric; Paddle MoR; auth/tenancy; Swiss-hosted Postgres; l10n pipeline; support-agent runtime; healing-agent runtime with golden-regression CI.

**NebenkoST-specific:** allocation/proration engine, statutory rule packs, ruleset-verification checker, tenant Proof Portal, Referenzzins engine, cantonal form schemas.

**Stack:** identical to the sibling repo (TypeScript / Next.js / Drizzle / Postgres 16 / BullMQ / object storage / Paddle / PWA capture) — two deployables, one platform repo with shared packages (`@kvasir/ingest`, `@kvasir/qrbill`, `@kvasir/agents`).

| Week | Deliverable | Exit criterion |
|---|---|---|
| 1 | Platform scaffold, schema v0, auth, Paddle sandbox | Landlord signup (test mode) |
| 2 | camt Akonto import + QR-reference matching to tenancies | Seeded building reconciles 100% |
| 3 | Lease-clause + utility-invoice extraction, confidence gate, question ledger | ≤3 questions enforced; block path proven |
| 4 | Allocation engine v1 (keys, allow-list, day-exact proration, rappen math) | Golden settlement fixtures match to the rappen |
| 5 | Meter capture (photo → delta with plausibility check) + heat split logic | VD/GE fixture settlements pass |
| 6 | Ruleset-verification checker rule packs v1 + bounded RVR | Checker catches 12 seeded defect settlements |
| 7 | Cited PDF + Tenant Proof Portal + QR-bill output | Tenant link shows line-by-line drill-down |
| 8 | Referenzzins engine + BWO feed watcher + cantonal form pre-fill | Snapshot test on last 4 BWO quarterly publications |
| 9 | Quadrilingual pass (FR/IT full flow) + funnel domain with firewall tests | FR + IT golden settlements render; CI firewall test green |
| 10 | Agents 1–4 wired; Q1 batch-scaling load test (5k buildings); 50-settlement pilot audit | Pilot error-rate ≤ 2%; load test within budget |

---

## 9. Q1 Peak Batch-Scaling Runbook

- **Load shape:** Jan–Mar = ~70% of annual runs. Capacity target: 5,000 buildings × ~40 invoices = 200k extraction jobs in 6 weeks; deterministic engine is cheap (CPU-bound, ~50 ms/settlement); **extraction is the only expensive stage.**
- **Pre-season drill (Nov):** replay prior year's anonymized job histogram at 1.5× on staging; fix top-3 latency percentiles.
- **Queue policy:** extraction jobs sharded by building; `p95` SLO < 15 min; overflow spills to serverless workers (Cloud Run / Exoscale autoscaling) with the same container image; **per-tenant extraction spend cap** enforced (Q1 budget × 12 not allowed to spike the month's COGS beyond plan).
- **Degradation ladder:** (1) raise OCR batch size; (2) defer *non-blocking* re-extractions to April (settlement quality unaffected — cache extracted JSON); (3) status banner "season rush: your report is queued, ETA" instead of silent slowness; (4) never lower confidence thresholds to drain the queue — correctness over throughput, always.
- **Incident ladder:** P1 data issue → freeze sends (settlements are reversible until `sent_at`); P2 rule-pack defect found post-send → automated **rectificatif/Hinweis** generation flow (a correction settlement is a first-class document type, modeled on Arca's immuable-décompte principle: a sent settlement never mutates, it is corrected).
- **Cost control:** deterministic stage < CHF 5/season total; extraction ≤ CHF 0.03/settlement-line budgeted; alerts at 80% of monthly extraction budget.

---

[README](README.md) · [Business Plan](BUSINESS_PLAN.md) · [Value Proposition](VALUE_PROPOSITION.md) · [Market Potential](MARKET_POTENTIAL.md) · [Financial Model](FINANCIAL_MODEL.md) · [Wargaming & Consensus](WARGAMING_CONSENSUS.md)
