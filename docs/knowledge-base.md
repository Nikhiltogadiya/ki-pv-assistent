# The Knowledge Base — How It's Built and Where the Rules Come From

> The "database" behind every answer. This explains **what a rule is**, **where each rule was
> sourced from**, **how rules get created and verified**, and **how they're validated before they
> can ever reach a user** — with diagrams.

There is no SQL database. The knowledge base is a set of **hand-curated, source-verified YAML files**
under [`backend/app/knowledge/rules/`](../backend/app/knowledge/rules/), each validated against a
strict schema at startup. This is a deliberate choice: a small, transparent, auditable set of rules
beats a large opaque one for a tool whose whole promise is *traceability instead of hallucination*.

| File | Topic | # rules |
|---|---|---|
| `pv.yaml` | feed-in tariffs, registration, feed-in/control rules | 9 |
| `grid.yaml` | grid connection, §14a EnWG, wallbox thresholds | 3 |
| `building_metering_funding.yaml` | building law (NBauO), smart-meter duty, KfW funding | 4 |
| `expansion.yaml` | battery/wallbox/heat-pump combos, BEG heating subsidy | 4 |
| **Total** | | **20** |

---

## 1. What one rule *is* (the `KBRule` schema)

Every rule is one record. It is **not** a free-text answer — it is structured data that the
retrieval layer can match deterministically and the source panel can render. Schema in
[`backend/app/models/__init__.py`](../backend/app/models/__init__.py):

```yaml
- id: eeg-feedin-teileinspeisung-2026h1        # unique, kebab-case
  topic: pv                                     # pv|battery|wallbox|heatpump|grid|metering|funding|building_law
  title: "EEG feed-in tariff (surplus feed-in), commissioning Feb–Jul 2026"
  statement: >-                                 # layperson-friendly explanation (EN)
    New PV systems with surplus feed-in commissioned between 2026-02-01 and 2026-07-31
    receive fixed tariff rates: 7.78 ct/kWh up to 10 kWp, 6.73 ct/kWh for 10–40 kWp …
  status: valid                                 # valid | announced | expired | unclear   ← the traffic-light
  valid_from: "2026-02-01"
  valid_until: "2026-07-31"
  applies_if:                                   # ← matched against ProjectContext (deterministic)
    measure: [pv]
    capacity_kwp_max: 100
    commissioning_after: "2026-02-01"
  value:                                        # structured numbers (so they aren't buried in prose)
    ct_per_kwh_le10: 7.78
    ct_per_kwh_10_40: 6.73
    guarantee_years: 20
  uncertainties:                                # honest caveats, surfaced to the user
    - "Rates fall ~1% every six months; the actual commissioning date is decisive."
  review_needed: "Check the tariff rate for the planned commissioning date with the Bundesnetzagentur."
  source:                                       # ← the provenance every answer cites
    name: "EEG 2023 § 48 …; current rates: Bundesnetzagentur"
    url: "https://www.gesetze-im-internet.de/eeg_2014/__48.html"
    type: regulation
    legal_status: "in force (current version)"
    as_of: "2026-02-01"                         # the date the content reflects
    retrieved: "2026-06-17"                     # when we last checked the source
  title_de: …                                   # full German translation (bilingual)
  statement_de: …
```

The fields that matter most for *this* document are **`status`** (drives the valid/announced/outdated
traffic-light) and **`source`** (the `name` + `url` + `legal_status` + `as_of` + `retrieved` that
makes every statement checkable).

---

## 2. Where the rules came from (provenance)

The 20 rules were **researched and hand-written from primary German legal and official sources**, all
re-checked on **2026-06-17** (recorded in each rule's `source.retrieved` and in the provenance log
[`docs/sources.md`](sources.md)). Secondary sources were used to look up current numeric values; the
primary source is always authoritative.

```mermaid
graph LR
    subgraph Primary["Primary / official sources"]
      L1["gesetze-im-internet.de<br/>EEG · EnWG §14a · NAV · MsbG"]
      L2["Bundesnetzagentur<br/>tariff rates & degression"]
      L3["Marktstammdatenregister<br/>registration duty"]
      L4["NBauO (NI · VORIS)<br/>building law §32a, §60"]
      L5["BS|NETZ TAB NS Nord 2023<br/>grid-operator connection terms"]
      L6["KfW 270 · BEG 458<br/>funding programs"]
    end
    Primary --> RES["Manual research<br/>+ value cross-check"]
    RES --> YAML["rules/*.yaml<br/>(20 KBRule records)"]
    YAML --> LOG["docs/sources.md<br/>provenance log"]

    style Primary fill:#0d47a1,color:#fff
    style YAML fill:#1b5e20,color:#fff
```

**The actual sources, per rule group:**

| Rules | Sourced from |
|---|---|
| Feed-in tariffs (`eeg-feedin-*`), degression | **EEG 2023 §§ 48/49** (gesetze-im-internet) + **Bundesnetzagentur** for the current rates |
| Solar-peak law (`solarspitzen-*`, 60 % cap, negative prices) | **Solarspitzengesetz 2025 / EnWG amendment** |
| 70 % rule repealed (`eeg-70-prozent-regel-abgeschafft`) | **EEG 2023** (removal of §9(2) EEG 2021) — kept as an `expired` myth-buster |
| MaStR registration (`mastr-registrierung-pflicht`) | **MaStRV / Bundesnetzagentur**, Marktstammdatenregister |
| Grid connection (`bsnetz-pv-anmeldung-vde4105`) | **BS\|NETZ TAB NS Nord 2023** + VDE-AR-N 4105 |
| §14a controllable loads (`enwg-14a-*`) | **§14a EnWG** + BNetzA rulings BK6-22-300/301 |
| Wallbox thresholds (`wallbox-anmeldung-*`) | **NAV §19 / VDE-AR-N 4100** |
| Building law (`nbauo-pv-verfahrensfrei`, `nbauo-pv-pflicht-neubau`) | **NBauO §32a / Anhang §60** (Niedersachsen, VORIS) |
| Smart-meter duty (`msbg-smartmeter-pflicht`) | **MsbG §29 ff. / Solarspitzengesetz** |
| Funding (`kfw-270-foerderkredit`, `beg-heizungsfoerderung-waermepumpe`) | **KfW Program 270 / BEG · KfW grant 458** |
| Sizing heuristics (`battery-sizing-faustregel`, `wallbox-pv-ueberschussladen`, `heatpump-pv-kombination`) | **industry rule-of-thumb / derived** — explicitly flagged `legal_status: "guidance value (not a standard)"` |

The full table (every rule ID → statement → status → source → date) lives in
[`docs/sources.md`](sources.md), together with the **primary source links** (gesetze-im-internet,
Bundesnetzagentur, Marktstammdatenregister, NBauO/VORIS, BS|NETZ, KfW).

> **Important honesty note baked into the data:** rules that are *not* law (the battery/wallbox/heat
> pump rules of thumb) carry `type: faq` and a `legal_status` like *"guidance value (not a
> standard)"* — so the assistant never dresses up a heuristic as a regulation.

---

## 3. How a rule gets created — two paths

```mermaid
flowchart TD
    subgraph A["Path A · Manual curation (how today's 20 rules were made)"]
      A1["Read primary source<br/>(law / BNetzA / TAB / KfW)"] --> A2["Hand-author KBRule YAML<br/>statement + status + applies_if + source"]
      A2 --> A3["Cross-check value & date,<br/>record in docs/sources.md"]
    end

    subgraph B["Path B · AI-assisted ingestion (the scaling story)"]
      B1["Raw regulatory text / FAQ page"] --> B2["ingest.py → LLM extractor<br/>temp 0.0, JSON, 'do not invent'"]
      B2 --> B3["DRAFT candidates<br/>_needs_human_review = true<br/>legal_status = 'to verify'"]
      B3 --> B4["Human reviews & corrects"]
    end

    A3 --> M["rules/*.yaml"]
    B4 -->|approved| M
    M --> V["loader.py — schema validation at startup"]

    style A2 fill:#1b5e20,color:#fff
    style B2 fill:#4a148c,color:#fff
    style B3 fill:#e65100,color:#fff
    style V fill:#0d47a1,color:#fff
```

### Path A — Manual curation (the source of the current base)

All 20 live rules were written this way: read the primary source, encode the statement + validity +
matching conditions + provenance as a `KBRule`, verify the numbers, and log it in `sources.md`. This
is slow but maximally trustworthy — and it's why the assistant can cite a `legal_status` and an
`as_of` date for every claim.

### Path B — AI-assisted ingestion (`backend/app/services/ingest.py`)

This is the **scalability** path, and it demonstrates that the system can *process regulations into
structure* rather than rely on hand-typed answers. A CLI feeds a source text to the LLM with a strict
extractor prompt:

```bash
uv run python -m app.services.ingest path/to/source.txt \
  --topic pv --source-name "EEG 2023 § 48" --url "https://…" --as-of 2026-01-01
```

- The extractor prompt orders the model to **"Do not invent anything"** and to set
  `status="unclear"` with a described uncertainty whenever a value is doubtful (temperature `0.0`,
  JSON output).
- The output is **DRAFT** candidates only: each is stamped `_needs_human_review = true` and
  `source.legal_status = "to verify"`.
- **Nothing is auto-merged.** A human reviews, corrects, and only then copies the rule into
  `rules/*.yaml`. The LLM never writes directly into the source of truth.

So even the AI path keeps the same guarantee: a person signs off before a rule can influence an
answer.

---

## 4. How rules become live — load-time validation (fail-fast)

At startup, [`loader.py`](../backend/app/knowledge/loader.py) reads every `*.yaml`, validates each
entry against the `KBRule` Pydantic schema, and rejects duplicate IDs:

```python
rule = KBRule.model_validate(entry)          # malformed / incomplete rule → hard error
if rule.id in seen_ids:
    raise ValueError(f"Duplicate rule id: {rule.id}")
```

If **any** rule is malformed, missing a required field (e.g. a `source`), or has a duplicate ID, the
backend **refuses to boot**. The consequence: the running system can only ever serve a clean,
fully-structured, fully-sourced knowledge base — there is no way for a half-written rule to silently
reach a user.

```mermaid
flowchart LR
    Y["rules/*.yaml"] --> P["KBRule.model_validate()"]
    P -->|valid| OK["loaded into memory<br/>→ available to retrieval"]
    P -->|invalid / duplicate id| FAIL["startup aborts ❌"]
    style OK fill:#1b5e20,color:#fff
    style FAIL fill:#b71c1c,color:#fff
```

From here the rules feed the deterministic retrieval layer described in
[`answer-pipeline.md`](answer-pipeline.md): `applies_if` decides *which* rules fit a project, `status`
sorts them into valid / announced / outdated, and only those selected rules are handed to the LLM to
phrase — each one cited back to the `source` recorded here.

---

## 5. The guarantees this build process buys

| Guarantee | How the knowledge base enforces it |
|---|---|
| **Every claim is checkable** | Each rule carries `source.name`, `url`, `legal_status`, `as_of`, `retrieved`; mirrored in `docs/sources.md`. |
| **Validity is explicit** | `status: valid / announced / expired / unclear` → the traffic-light; outdated rules are *kept* to bust myths, not deleted. |
| **No heuristic posing as law** | Rules-of-thumb are `type: faq` with `legal_status: "guidance value (not a standard)"`. |
| **No silent/garbage rules** | Schema validation + duplicate-ID check at startup; the server won't run on a broken base. |
| **AI can scale it, humans gate it** | `ingest.py` produces review-only DRAFTs (`_needs_human_review`, `legal_status: "to verify"`); nothing auto-merges. |
| **Honest about freshness** | Numeric values (e.g. degressive tariffs) note that the rate for the *planned commissioning date* must be re-verified. |

---

*Part of the KI-PV-Assistent prototype (KI-Hackathon Energie '26). Source-based orientation,
**not legally binding** — the original sources and a specialist review are authoritative. See also
[`sources.md`](sources.md), [`answer-pipeline.md`](answer-pipeline.md), and the top-level
[`README.md`](../README.md).*
