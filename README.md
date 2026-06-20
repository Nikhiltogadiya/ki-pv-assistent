# 🌱 KI-PV-Assistent — *Empowerment statt Verunsicherung (empowerment instead of uncertainty)*

> **KI-Hackathon Energie '26 · Challenge 3 (Plankton PV — „Energiewende von unten" (grassroots energy transition))**
>
> An **independent, source-based** AI assistant that brings together current regulations, funding,
> and building and site data into an **understandable, traceable initial assessment** for
> decentralized energy projects (PV, storage, wallbox, heat pump) — **better than a
> (potentially hallucinated) AI answer**.

---

## Demo

🎥 **Video walkthrough — *final vid: Energie Hack solar panel assistant*:** a full end-to-end run of
the KI-PV-Assistent: entering project context, the technical initial assessment, the roof-panel
configurator, and the source-based assessment with the grounded PV-Chat.

<!--
  NOTE: Markdown renderers (GitHub, VS Code preview, most viewers) strip <iframe> and block
  JavaScript for security, so an inline YouTube *player* cannot render in a README. The standard
  reliable approach is a clickable thumbnail that links out to YouTube — used below.
-->
<div align="center">
  <a href="https://youtu.be/l-oEOvdLlZI" title="Watch the KI-PV-Assistent demo on YouTube">
    <img src="https://img.youtube.com/vi/l-oEOvdLlZI/maxresdefault.jpg" alt="▶ Watch the KI-PV-Assistent demo on YouTube" width="860">
  </a>
  <br>
  <em>▶ Click to watch the demo on YouTube</em>
</div>

### Screens

**1. Dashboard & initial assessment** — the intake form feeds a deterministic technical assessment
(solar score, **20 kWp**, **~14,000 kWh/year**) with an object-centric roof visualization that
overlays the PV panels on the aerial/satellite image of the building.

<img src="docs/assets/Screenshot%20from%202026-06-18%2014-00-04.png" alt="Dashboard with intake form, solar score, and roof visualization" width="900">

**2. PV setup & configurator** — the roof-panel layout (per chosen variant) alongside the
*PV-Konfiguration & Kostenabbildung*, comparing planning variants (e.g. **77 modules · 28.4 kWp ·
~13,650 kWh**) with cost/yield figures.

<img src="docs/assets/Screenshot%20from%202026-06-18%2014-00-15.png" alt="Roof panel layout and PV configuration with planning variants" width="900">

**3. Source-based assessment + PV-Chat** — the *Quellenbasierte Einschätzung* checklist (building
permit, grid registration, smart-meter obligation, Marktstammdatenregister, feed-in tariff) with the
floating **PV-Chat** widget answering free-form questions from the same grounded, source-cited engine.

<img src="docs/assets/Screenshot%20from%202026-06-18%2014-00-25.png" alt="Source-based checklist with grounded PV-Chat widget" width="900">

---

## The Problem

Anyone planning a PV system, a storage battery, a wallbox, or a heat pump faces contradictory
information: incomprehensible legal texts, outdated or speculative press coverage, hallucinating
chatbots, and advertising-driven platforms. The result (according to Plankton PV): **systems don't
get built at all – or are kept profit-optimized and too small.** Reliable information is hard to find.

## The Idea

**Reliable, source-based knowledge base  ➕  project context  ➡️  deeply, but not
overwhelmingly informed users.**

The key is a **structured knowledge base**: every rule is a record with **source,
legal/version status, and a validity flag** (`valid` / `announced` / `outdated` /
`unclear`). A deterministic match against the project context decides **which** rules
apply; the LLM **phrases** the answer exclusively from those rules and **cites every
statement**. Questions outside the knowledge base are openly marked as "not covered" rather than
made up.

---

## Features (and how they fulfill the challenge)

| Feature | Challenge | Jury criterion |
|---|---|---|
| Structured, source-based knowledge base with validity flags | §1, **Req 3** | Technology / validation |
| Source-based answers with citations + source panel + "as of" date | §2, **Req 1** | Technology / problem understanding |
| Capture project context + **proactive follow-up questions** + project-specific matching | §3, **Req 2** | User focus |
| Deterministic technical initial assessment (tested) | §4 | Validation |
| Dashboard: form, measures, **object-centric house graphic**, map, checklist, score, next steps | §7 | Maturity / presentation |
| **AI ingestion** (raw text → rule drafts) | §1 | Technology / scaling |
| **"Questions for the specialist contractor"** | Task | User focus |
| AI roof potential analysis (vision, as a plausibility check) | Extension | Technology (wow) |
| PDF one-pager export | §8 | Maturity |
| Tooltips + persistent "not legally binding" notice | §6 | User focus |

**Concrete example context:** single-family house in **Braunschweig**, grid operator **BS|Netz**,
building law **Niedersachsen (NBauO)**.

---

## Architecture

```
                    ┌─────────────────────────────┐
   User\*      ───▶ │   Next.js Dashboard (DE)     │   Map: Leaflet + OpenStreetMap (no key)
                    │  Form · Answer · Sources     │
                    └───────────────┬─────────────┘
                                    │ REST (JSON)
                    ┌───────────────▼─────────────┐
                    │      FastAPI Backend         │
                    │                              │
   Address ───────▶ │  geo  (Nominatim → NI/BS|Netz)│
                    │  retrieval (applies_if filter)│◀── Knowledge base: rules/*.yaml
   Question ──────▶ │  answer  (LLM, sources only)  │     (source, as of, valid/announced/outdated)
   Building data ─▶ │  assessment (deterministic)   │
   Roof photo ────▶ │  vision  (plausibility check) │── LLM via OpenRouter (DeepSeek / Qwen-VL)
                    │  ingest  (text → rule drafts) │
                    └─────────────────────────────┘
```

**Principle:** Retrieval is **deterministic** (traceable, testable). The LLM **only phrases**
answers over already-selected rules and may not use external knowledge → no hallucination. Without
an LLM key, the backend delivers deterministic template answers; on network errors, a demo cache kicks in.

---

## The analysis pipeline in detail

This is the heart of the project: **how raw user input becomes a traceable, source-cited
assessment.** The design rule throughout is a strict split — *deterministic code decides **what** is
true and **which** rules apply; the LLM is only ever allowed to **rephrase** what the code already
selected.* Everything below maps to real backend services (`backend/app/services/*`) and the
knowledge base (`backend/app/knowledge/rules/*.yaml`).

### The data that flows through it

Every stage operates on one central object, `ProjectContext` (a Pydantic model in
`backend/app/models/`). The user fills part of it; the pipeline progressively **enriches** it:

| Group | Fields | Filled by |
|---|---|---|
| Location | `address`, `lat`/`lon`, `plz`, `state` (e.g. `NI`), `grid_operator` (e.g. `BS\|Netz`) | user → enriched by **geo** |
| Roof | `roof_area_m2`, `roof_azimuth_deg` (180 = south), `roof_tilt_deg`, `shading` | user → optionally **Google Solar** |
| Demand | `annual_consumption_kwh`, `ev_annual_kwh`, `heat_demand_kwh` | user |
| Measures | `measures: [pv, battery, wallbox, heatpump]` | user |
| Planned system | `planned_pv_kwp`, `planned_battery_kwh`, `planned_wallbox_kw` | user / configurator |
| Existing system | `existing_pv`, `existing_pv_kwp`, `existing_pv_commissioning` | user (triggers expansion rules) |

The knowledge base on the other side is a list of `KBRule` records. The fields that drive the
pipeline are: `status` (`valid` / `announced` / `expired` / `unclear`), `applies_if` (the matching
conditions — measure, capacity bounds, state, grid operator, commissioning date window, "requires
existing PV"), `source` (`name`, `url`, `legal_status`, `as_of`), and the human-readable
`statement` (bilingual). **Rules are validated at startup** (`knowledge/loader.py`) — a malformed
rule or a duplicate ID fails the boot immediately (fail-fast), so the live system can only ever run
on a clean knowledge base.

### Stage 0 — Capture & clarify (`/context`)

When the user clicks **Analyze**, the frontend first POSTs the raw `ProjectContext` to `/context`.
Two things happen:

1. **Geocoding & grid resolution** (`services/geo.py`, `enrich_location()`): the address/PLZ is sent
   to **Nominatim** (OpenStreetMap) to obtain `lat`/`lon`/`state`, then the postal-code prefix is
   looked up in `data/grid_operators.yaml` to derive the **grid operator** and confirm the state
   (e.g. PLZ `38…` → `NI` / `BS|Netz`). No Google key required.
2. **Proactive follow-up questions** (`services/retrieval.py`, `generate_clarifying_questions()`):
   the code inspects the context for *decisive* gaps — no location (→ can't pick state/operator), an
   existing system with no commissioning date (→ can't pick the feed-in tariff tier), PV selected
   with no roof area or kWp, etc. Each question carries a `field`, the `question` text, and a `why`,
   so the user understands *why* it changes the answer.

The output is an **enriched** `ProjectContext`. (Optionally, if a Google Solar key is present, the
frontend also calls the Solar API and merges real roof azimuth/tilt/area/panel-count into the
context — but **user-entered values always win** over the API values.)

### Stage 1 — Three analyses run in parallel

With the enriched context, the dashboard fires three independent requests at once
(`Promise.all` in `frontend/app/page.tsx`):

```
                      ┌───────────────────────────────────────────────┐
  enriched   ───┬──▶ │ /assess     deterministic technical assessment  │──▶ score, kWp, yield, autarky
  ProjectContext│    ├───────────────────────────────────────────────┤
                ├──▶ │ /configure  deterministic sizing + cost variants│──▶ compact/recommended/max
                │    ├───────────────────────────────────────────────┤
                └──▶ │ /answer     grounded, source-cited regulation   │──▶ answer + citations
                      └───────────────────────────────────────────────┘
```

**A) `/assess` — technical first assessment (no LLM).** `services/assessment.py` is pure math over
two lookup tables (`data/yield_factors.yaml`):

- **Capacity:** use `planned_pv_kwp` if given, else `roof_area_m2 × 0.19 kWp/m²` (usable-area factor
  that accounts for spacing, setbacks, margins).
- **Specific yield:** `base_by_state × azimuth_factor × tilt_factor` (e.g. NI ≈ 970 kWh/kWp; south =
  1.00, E/W = 0.85, N = 0.70; optimal 25–40° tilt = 1.00). Annual yield = `kWp × specific_yield`.
- **Self-consumption & autarky:** 30 % self-use without a battery, 65 % with one; autarky =
  self-consumed ÷ total demand (where heat-pump demand is divided by a COP of ~3).
- **Suitability score (0–100):** banded by specific yield (≥920 → "good"/90, ≥820 → "moderate"/70,
  …), then a shading penalty (−10 medium, −25 high). This is the **solar score** shown on the gauge.
- It also emits **notes, open points, prioritized next steps, and "questions for the installer."**

Because it's deterministic, this stage is unit-tested and reproducible — the same inputs always
yield the same number.

**B) `/configure` — system sizing & cost bands (no LLM).** `services/configurator.py` computes how
many ~430 Wp modules physically fit (from the Google Solar panel count if available, else from roof
area), then builds **variants** — *compact* (~1 kWp per 1000 kWh of demand), *recommended* (~90 % of
roof max), *roof maximum*, and the *user's own plan*. For each variant it expands a **bill of
materials** from `data/pv_components.yaml` (modules, inverter, mounting, electricals, smart meter
above 7 kWp, labour, planning/registration) into a **cost range** (low/high, €/kWp), and adds
**regulatory threshold notes** (smart-meter duty >7 kWp, feed-in tariff tiers ≤10/≤40 kWp, tax
exemption ≤30 kWp, direct-marketing duty announced ≥25 kWp). These are the variant cards in the
"PV-Konfiguration & Kostenabbildung" panel of the demo.

**C) `/answer` — grounded, source-cited regulation (deterministic retrieval + LLM phrasing).** This
is where anti-hallucination lives, in two steps:

> **Step 1 — Deterministic retrieval (`services/retrieval.py`, `retrieve()`).** Every rule in the
> knowledge base is tested against the context via its `applies_if` block — *categorical* checks
> (measure overlaps, state matches, grid operator matches, building type) **and** *quantitative*
> checks (capacity within bounds, wallbox power, and a **commissioning-date window**: for a new
> system "today" is used, for an existing system its commissioning date). Matching rules are sorted
> into three buckets by `status`:
> - **`applicable`** — `valid` and all conditions pass → *currently authoritative for this project.*
> - **`announced`** — upcoming changes (date checks relaxed) → *what's coming.*
> - **`outdated`** — `expired` rules that still match → *common myths to correct* (e.g. the 70 % rule).
>
> Only these already-selected rules are ever handed onward. The LLM never sees the full corpus and
> cannot pull in unrelated or invented regulation.

> **Step 2 — Phrasing over the selected rules only (`services/answer.py`).** The grounded rules are
> passed to the LLM with a system prompt that forbids outside knowledge and **requires a citation
> (`[rule-id]`) for every regulatory claim.** The primary path is a small **ReAct agent**
> (`langchain_agent.py`) with tools restricted to *local structured rules* first, then *local project
> docs* (`[doc:file.md]`), and only optionally a web search for official sources when the local set
> is insufficient. If the agent is unavailable it falls back to a single grounded LLM call, and if
> there is **no LLM key at all**, a deterministic **template** simply lists the bucketed rules
> grouped by validity — so the endpoint *always* returns a sourced answer.

The response carries the answer text, the **citations** (rule id + source name + URL + legal status +
`as_of` date), the full matched rules (for the source panel), any clarifying questions, an
`out_of_scope` flag, and the persistent legal disclaimer. **Every answer is also written to a JSON
logbook** (`services/logbook.py`) — question, context, matched rule IDs, sources, and the final text
— so any assessment can be audited after the fact.

> **📄 Full deep-dives with diagrams:**
> - [`docs/answer-pipeline.md`](docs/answer-pipeline.md) — a step-by-step breakdown of the `/answer`
>   service: where each piece of information comes from, the deterministic retrieval logic, the ReAct
>   agent and its tools, the four-rung fallback ladder, and a concrete worked example (Braunschweig).
> - [`docs/knowledge-base.md`](docs/knowledge-base.md) — **how the knowledge base is built and where
>   every rule comes from**: the `KBRule` schema, the primary legal sources behind each rule, manual
>   curation vs. AI-assisted ingestion, and load-time validation.

### Stage 2 — Optional AI cross-checks

- **Roof vision (`/vision/roof`, `services/vision.py`):** the user can upload a roof photo; a
  vision model returns a **rough** module-count / kWp estimate with explicit assumptions and
  uncertainties. This is deliberately framed as a **plausibility check** (`is_cross_check = True`),
  never the authoritative capacity — that always comes from the deterministic assessment/configurator.
- **AI ingestion (`/ingest` CLI, `services/ingest.py`):** raw regulatory text → **draft** `KBRule`
  objects marked for human review. This scales the knowledge base *without* letting the LLM write
  directly into the live source of truth.

### Why this shape (the guarantees it buys)

| Guarantee | How the pipeline enforces it |
|---|---|
| **No hallucinated regulation** | Retrieval is deterministic; the LLM only rephrases pre-selected rules and must cite each one. |
| **Traceability** | Every claim ships a source (`name`, `url`, `legal_status`, `as_of`); every answer is logged to disk. |
| **valid vs announced vs outdated** | Rules are bucketed by `status`, shown as a traffic-light so users aren't misled by myths or future rules. |
| **Always answers** | Graceful degradation: ReAct agent → single LLM call → deterministic template; assessment/config never need an LLM at all. |
| **Reproducibility** | The numeric core (yield, score, costs) is pure functions over YAML tables — unit-tested, key-free. |
| **Honest scope** | Questions outside the knowledge base are flagged `out_of_scope` instead of being answered from model memory. |

---

## Tech stack

- **Frontend:** Next.js 16 (App Router, TypeScript, Tailwind v4), Leaflet/OpenStreetMap.
- **Backend:** Python FastAPI, managed with **uv**; Pydantic schemas; YAML knowledge base.
- **LLM:** **OpenRouter** (OpenAI-compatible). Cost-optimized with **Chinese Models**:
  - Text/answers + ingestion: `deepseek/deepseek-v4-flash`
  - Vision (roof analysis): `qwen/qwen3-vl-32b-instruct`
- **Geodata:** Nominatim (geocoding) + postal-code→grid-operator table — **without a Google key**.
- **Bilingual (DE/EN):** language toggle in the UI (default German); answers, rules, assessment, and the one-pager are all rendered in the selected language.
- **Google Solar (optional):** with `GOOGLE_API_KEY` + `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`, the app
  auto-fills real roof azimuth/tilt/area/capacity from Google's `buildingInsights` and shows a
  satellite panel overlay + 3D building view (panel count follows the chosen configurator variant).
  Without keys it falls back to mock insights + the keyless Leaflet/OSM map. See [`docs/credits.md`](docs/credits.md).
- **PV chatbot:** a floating chat widget for free-form questions, answered by the same grounded,
  source-cited engine (no separate model). Integrated from a teammate repo (see credits).

---

## Repo structure

```
backend/   FastAPI: app/knowledge (rules/*.yaml + loader), app/services
           (geo, retrieval, answer, assessment, vision, ingest, llm), tests/ (pytest)
frontend/  Next.js dashboard + /onepager print page, components/, lib/
docs/      challenge/ (task), architecture.md (system diagrams), spec.md,
           sources.md (provenance log), demo-script.md, test-inputs.json (sample scenarios)
```

See [`docs/architecture.md`](docs/architecture.md) for the system + request-flow diagrams,
[`docs/test-inputs.json`](docs/test-inputs.json) for ready-to-use test scenarios, and
[`docs/evaluation-guide.md`](docs/evaluation-guide.md) for a step-by-step guide to verify
everything is correct (requirements, anti-hallucination, bilingual, fact-checking sources).
To **check the answers by hand**, see [`docs/manual-answer-check.md`](docs/manual-answer-check.md)
(no scripts — a worked line-by-line audit + a blank verification template).

---

## Setup & start

### 1) Backend (port 8000)
```bash
cd backend
uv venv && uv pip install -e .          # Python-Umgebung + Abhängigkeiten
cp .env.example .env                    # OPENROUTER_API_KEY eintragen (oder aus ~/.bashrc)
uv run uvicorn app.main:app --reload --port 8000
```
> Without `OPENROUTER_API_KEY`, everything keeps working (deterministic answers + demo cache).

### 2) Frontend (port 3000)
```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev      # http://localhost:3000
```

### Tests
```bash
cd backend && uv run pytest          # 20 Tests: Retrieval, Geo, Assessment, Antwort/Anti-Halluzination
```

### AI ingestion (extend the knowledge base)
```bash
cd backend
uv run python -m app.services.ingest ../docs/ingestion_sample.txt \
  --topic pv --source-name "Solarpaket I (2024)" --url "https://..." --as-of 2024-05-16
# → Regel-Entwürfe (DRAFT) zur fachlichen Prüfung, bevor sie in rules/*.yaml übernommen werden
```

---

## How the mandatory requirements are met

- **Req 1 – source-based answer:** example Braunschweig/BS|Netz → every statement with rule ID +
  source + legal status (source panel, "as of" date).
- **Req 2 – user input → project-specific:** the intake form feeds `ProjectContext`; the
  `applies_if` filter + the technical calculation derive project-specific statements.
- **Req 3 – valid vs. announced vs. outdated:** validity flag per rule; traffic-light display
  (e.g. feed-in tariff *valid*, reduction 08/2026 *announced*, 70% rule *outdated*).

## Meaningful use of AI (jury criterion 3)
1. **Grounded generation** – the LLM phrases answers only from verified sources, with citations, without external knowledge.
2. **Vision** – rough roof potential analysis from a photo (deliberately as a plausibility check, with uncertainties).
3. **Ingestion** – the LLM structures raw texts into rule drafts (scaling the knowledge base).

---

## Limits / "Not part of the challenge"
No legal advice, no complete professional planning, no binding economic feasibility, no
live grid-connection processes, no real installation quotes, no nationwide
grid-operator coverage. Numeric values (e.g. tariff rates) depend on the effective date and must be
verified before a decision (see [`docs/sources.md`](docs/sources.md)).

## Outlook
More grid operators & federal states, an automated ingestion crawler with diff/review workflow,
integration of the Google Solar API / solar cadastre, structured tendering to specialist contractors,
adaptive level of detail per user.

---

*Prototype for the KI-Hackathon Energie '26. Source-based orientation, **not legally binding**.*
