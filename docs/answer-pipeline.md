# The `/answer` Pipeline — Deep Dive

> How the grounded, source-cited Q&A endpoint is built, **where every piece of information comes
> from**, and **exactly what happens on each request** — with diagrams.

This is the anti-hallucination heart of the KI-PV-Assistent. The `/answer` endpoint powers both the
main dashboard answer panel and the floating **PV-Chat** widget. Its single design rule:

> **Deterministic code decides _what is true_ and _which rules apply_. The LLM is only ever allowed
> to _rephrase_ rules that the code already selected — never to add facts from its own memory.**

Relevant source files:

| Concern | File |
|---|---|
| HTTP endpoint | `backend/app/main.py` (`/answer`, `AnswerRequest`) |
| Orchestration | `backend/app/services/answer.py` (`answer_question()`) |
| Deterministic retrieval | `backend/app/services/retrieval.py` (`retrieve()`) |
| LLM phrasing (ReAct agent) | `backend/app/services/langchain_agent.py` (`run_agent()`) |
| Raw LLM client | `backend/app/services/llm.py` (`chat()`) |
| Audit log | `backend/app/services/logbook.py` (`save_answer()`) |
| Data shapes | `backend/app/models/__init__.py` |
| Knowledge base | `backend/app/knowledge/rules/*.yaml` |
| Offline demo cache | `backend/app/demo/cached_answers.json` |

---

## 1. Where the information comes from

The answer is assembled from up to four sources, in a strict order of trust. **Anything the model
"just knows" is explicitly forbidden.**

```mermaid
graph TD
    Q["User question + ProjectContext"] --> R{Sources, by trust}
    R -->|1 · authoritative| KB["Knowledge base<br/>rules/*.yaml<br/>cited as [rule-id]"]
    R -->|2 · project docs| DOCS["Local docs/*.md<br/>cited as [doc:file.md]"]
    R -->|3 · only if 1+2 insufficient| WEB["Tavily web search<br/>official sources, URLs"]
    R -->|fallback · offline/no key| CACHE["Demo cache<br/>cached_answers.json"]
    R -.->|FORBIDDEN| MEM["LLM parametric memory ❌"]

    style MEM stroke-dasharray: 5 5
    style KB fill:#1b5e20,color:#fff
    style DOCS fill:#2e7d32,color:#fff
    style WEB fill:#558b2f,color:#fff
    style CACHE fill:#827717,color:#fff
```

1. **Knowledge base (`rules/*.yaml`)** — the source of truth. Each entry is a `KBRule` with a
   `statement`, a validity `status` (`valid` / `announced` / `expired` / `unclear`), an `applies_if`
   condition block, and a `source` (`name`, `url`, `legal_status`, `as_of`). These are cited as
   `[rule-id]`. **For how this base is built and where each rule comes from, see
   [`knowledge-base.md`](knowledge-base.md).**
2. **Local project docs (`docs/*.md`)** — architecture, source log, demo constraints. Searched by
   keyword; cited as `[doc:filename.md]`.
3. **Tavily web search** — *optional*, only enabled if `TAVILY_API_KEY` is set, and the agent is
   instructed to use it **only when the local rules and docs are insufficient**, preferring official
   sources (laws, Bundesnetzagentur, KfW, grid operators) and including URLs.
4. **Demo cache (`cached_answers.json`)** — a small set of pre-written answers so the prototype
   never hard-fails during an offline demo.

---

## 2. The data that goes in and out

**Request** — `AnswerRequest` (`main.py`):

```jsonc
POST /answer
{
  "question": "Do I need a permit for a 9 kWp system in Braunschweig?",
  "context":  { /* ProjectContext: state, grid_operator, measures, planned_pv_kwp, ... */ },
  "lang":     "de",                       // "de" | "en"
  "history":  [ {"role": "user", "text": "..."}, {"role": "assistant", "text": "..."} ]
}
```

`history` lets the **chat widget** ask follow-ups ("and what about the battery?") — the last 8 turns
are summarized into the agent's prompt so references like "that" resolve.

**Response** — `AnswerResponse`:

```jsonc
{
  "answer": "…grounded text with [rule-id] and [doc:file.md] citations…",
  "citations": [
    { "rule_id": "eeg-feedin-teileinspeisung-2026h1",
      "source_name": "EEG 2023 § 48 …", "url": "https://…",
      "status": "valid", "as_of": "2026-02-01" }
  ],
  "applicable_rules": [ /* full KBRule objects → rendered in the source panel */ ],
  "clarifying_questions": [ { "field": "...", "question": "...", "why": "..." } ],
  "out_of_scope": false,   // true → question not covered by the KB
  "cached": false,         // true → served from the demo cache
  "disclaimer": "…not legally binding…"
}
```

---

## 3. The request flow, end to end

```mermaid
flowchart TD
    A["POST /answer<br/>(question, context, lang, history)"] --> B["answer_question()"]
    B --> C["retrieve(rules, ctx)<br/>DETERMINISTIC"]
    C --> D{"any rules<br/>matched?"}

    D -->|yes| E["run_agent()<br/>phrase over matched rules only"]
    D -->|no| F["run_agent() with empty rule set<br/>out_of_scope = true*"]

    E -->|AgentUnavailable| G["_legacy_llm_answer()<br/>single grounded LLM call"]
    G -->|empty / LLM down| H["_load_cached()<br/>demo cache"]
    H -->|miss| I["_template_answer()<br/>list rules by validity — pure code"]
    F -->|AgentUnavailable| I

    E --> J["assemble AnswerResponse"]
    G --> J
    H --> J
    I --> J
    J --> K["save_answer() → backend/logs/answer-*.json"]
    K --> L["return to dashboard / chat widget"]

    style C fill:#0d47a1,color:#fff
    style E fill:#4a148c,color:#fff
    style I fill:#1b5e20,color:#fff
```

\* When nothing matches, the agent still runs with an **empty** rule set so it can answer general PV
questions from `docs/*.md` or politely decline — but it can never invent regulation, because it has
no rules to cite and the prompt forbids outside knowledge.

The whole thing is a **fallback ladder**: each rung is tried only if the one above it is unavailable,
and the bottom rung (`_template_answer`) needs **no LLM and no network at all** — so the endpoint
*always* returns a source-based answer.

---

## 4. Step 1 — Deterministic retrieval (the safety layer)

`retrieve(rules, ctx)` in `retrieval.py` is plain Python — no LLM. It walks **every** rule in the
knowledge base and decides, by the rule's own `applies_if` block, whether it applies to *this*
project. Matching rules are sorted into three buckets by their `status`.

```mermaid
flowchart TD
    START["for each KBRule in knowledge base"] --> CAT{"_matches_categorical?<br/>measure ∩ ctx.measures · state · grid_operator · building_type · usage"}
    CAT -->|no| SKIP["skip rule"]
    CAT -->|yes| ST{"rule.status"}

    ST -->|valid| QV{"_matches_quantitative<br/>(with dates)"}
    QV -->|yes| APP["bucket: applicable<br/>✅ currently authoritative"]
    QV -->|no| SKIP

    ST -->|unclear| APP

    ST -->|announced| QA{"_matches_quantitative<br/>(ignore dates)"}
    QA -->|yes| ANN["bucket: announced<br/>📣 heads-up / upcoming"]

    ST -->|expired| QE{"_matches_quantitative<br/>(ignore dates)"}
    QE -->|yes| OUT["bucket: outdated<br/>⚠️ common myth to correct"]

    style APP fill:#1b5e20,color:#fff
    style ANN fill:#e65100,color:#fff
    style OUT fill:#b71c1c,color:#fff
```

### Categorical match — `_matches_categorical()`

A rule is rejected unless **all** of these hold (each check is skipped when the rule leaves that
field unset, i.e. "no constraint"):

| Condition in `applies_if` | Passes when |
|---|---|
| `measure` (e.g. `[pv]`) | at least one overlaps `ctx.measures` |
| `state` (e.g. `[NI]`) | `ctx.state` is in the list |
| `grid_operator` (e.g. `[BS\|Netz]`) | `ctx.grid_operator` is in the list |
| `building_type` | `ctx.building_type` is in the list |
| `usage` | `ctx.usage` is in the list |

> Because a measure-specific rule needs an overlapping selected measure, a context with **no
> measures at all** cleanly yields an empty result → a deterministic `out_of_scope`, with no LLM
> involved.

### Quantitative match — `_matches_quantitative()`

Numeric and time bounds:

- **Capacity:** `capacity_kwp_min/max` vs `ctx.planned_pv_kwp`.
- **Wallbox:** `wallbox_kw_min/max` vs `ctx.planned_wallbox_kw`.
- **Commissioning-date window** (only when `ignore_dates=False`):
  - Reference date = `ctx.existing_pv_commissioning` **if** the rule has `requires_existing_pv`,
    otherwise **today** (a newly planned system).
  - The reference must fall within `commissioning_after … commissioning_before`.
  - If a rule `requires_existing_pv` but the user has none → it cannot apply.

### Why the date logic is split by status

- `valid` rules use the **full** date check — they must actually be in force for this project's
  commissioning date.
- `announced` and `expired` rules are matched with **`ignore_dates=True`** on purpose: an announced
  rule's window hasn't started yet (still worth flagging), and an expired rule's window is in the
  past (worth surfacing precisely *because* people still believe it). This is the traffic-light:
  **valid → green, announced → amber, outdated → red.**

The buckets are flattened (`applicable + announced + outdated`) into the `surfaced` list. **Only
these already-selected rules are ever handed to the LLM.**

---

## 5. Step 2 — Phrasing over the selected rules (the LLM layer)

The selected rules go to `run_agent()` (`langchain_agent.py`), a **LangChain ReAct agent** whose
tools are deliberately restricted:

```mermaid
flowchart LR
    subgraph Agent["ReAct agent · ChatOpenAI via OpenRouter · temp 0.15"]
      direction TB
      T1["local_structured_rules<br/>→ the matched rules (use FIRST, cite [rule-id])"]
      T2["local_project_docs<br/>→ keyword search of docs/*.md (cite [doc:file.md])"]
      T3["TavilySearchResults<br/>→ web, ONLY if TAVILY_API_KEY set &<br/>local sources insufficient"]
    end
    P["System prompt:<br/>• domain = rooftop PV only<br/>• answer from sources, not memory<br/>• cite every regulatory claim<br/>• project context + last 8 chat turns"] --> Agent
    Agent --> OUT["grounded answer text<br/>with [rule-id] / [doc:file.md] citations"]

    style T1 fill:#1b5e20,color:#fff
    style T2 fill:#2e7d32,color:#fff
    style T3 fill:#827717,color:#fff
```

The system prompt (built per request) hard-codes the guarantees:

- **Domain scope** — only rooftop PV, sizing, yield, grid connection, metering, feed-in tariffs,
  registration, Niedersachsen/Braunschweig rules, funding, next steps. Off-topic → politely decline.
- **Source-and-tool policy** — *"You MUST answer from sources, not from memory."* Use
  `local_structured_rules` first and cite `[rule-id]`; `local_project_docs` second and cite
  `[doc:file.md]`; Tavily only as a last resort with URLs. **Every** regulatory/tariff/threshold
  claim needs a citation.
- **Personalization** — the project context (location, state, grid operator, roof, planned kWp,
  consumption, existing PV) and the **last 8 chat turns** are injected so answers are house-specific
  and follow-ups resolve.
- **Honesty** — *"Never invent numbers, tariff rates, deadlines, or source names. If sources are
  insufficient, say what is missing instead of guessing."*

The model itself is configured in `llm.py` / `config.py`: an **OpenRouter** OpenAI-compatible
endpoint, `settings.text_model` (a cost-optimized model that supports tool-calling), low temperature
for determinism.

After the agent returns, `cited_doc_names()` extracts every `[doc:…]` reference via regex and turns
it into an extra `Citation`, so doc-backed statements are traceable too.

---

## 6. The fallback ladder (graceful degradation)

`answer_question()` tries each rung and stops at the first that produces text:

| # | Rung | Needs LLM? | Needs network? | What it does |
|---|---|---|---|---|
| 1 | `run_agent()` | ✅ | ✅ (and Tavily optional) | ReAct agent over the matched rules + docs |
| 2 | `_legacy_llm_answer()` | ✅ | ✅ | single grounded `chat()` call, JSON mode, same rule set |
| 3 | `_load_cached()` | ❌ | ❌ | matches the question against `cached_answers.json` |
| 4 | `_template_answer()` | ❌ | ❌ | lists the bucketed rules grouped by validity — pure markdown |

Rungs 1–2 raise `AgentUnavailable` / `LLMUnavailable` (no key, dependency missing, API/network
error). Rung 4 always succeeds. **So even with no API key and no internet, `/answer` still returns a
correct, source-cited (if templated) response** — it just isn't as fluently phrased.

---

## 7. A concrete walk-through

**Question:** *"Brauche ich eine Genehmigung für eine 9-kWp-Anlage in Braunschweig?"*
**Context:** `state = NI`, `grid_operator = BS|Netz`, `measures = [pv]`, `planned_pv_kwp = 9`,
`lang = de`.

1. **Retrieve.** Every rule is filtered. A building-law rule with
   `applies_if: { measure: [pv], state: [NI] }` and `status: valid` passes categorical (pv ∈
   measures, NI = state) and quantitative (no capacity bound, today within window) → **applicable**.
   A grid-registration rule for `capacity_kwp_max: 100` also lands in **applicable**. An expired
   "70 % feed-in throttle" rule that still matches lands in **outdated**.
2. **Phrase.** The agent calls `local_structured_rules` first, reads those rules, and writes a German
   answer: no separate building permit needed under NBauO, but registration with **BS|Netz** and the
   Marktstammdatenregister is required — *each sentence ending in a `[rule-id]`* — and notes the
   70 % rule as an **outdated** misconception.
3. **Assemble & log.** The response carries the answer, the citations (rule id + source + URL +
   status + `as_of`), the full rules for the source panel, `out_of_scope = false`, and the
   disclaimer. `save_answer()` writes one timestamped JSON file under `backend/logs/`.

If the OpenRouter key were missing, step 2 would instead emit the **template**: a markdown list
grouped into *Aktuell geltend / Angekündigt / Veraltet* — same rules, same citations, just
unphrased.

---

## 8. Auditability

Every call is persisted by `save_answer()` to `backend/logs/answer-YYYYMMDD-HHMMSS-ffffff.json`,
capturing the question, the full project context, the answer text, the citations, the surfaced rule
IDs and their sources, the clarifying questions, and the `out_of_scope` / `cached` flags. Any past
assessment can therefore be reconstructed and verified after the fact — see
[`manual-answer-check.md`](manual-answer-check.md) for the hand-audit procedure.

---

## 9. The guarantees, and how this design enforces them

| Guarantee | Mechanism |
|---|---|
| **No hallucinated regulation** | Retrieval is deterministic; the LLM only sees pre-selected rules and must cite each claim. |
| **Traceable** | Every statement ships a `[rule-id]`/`[doc:file]` citation; each rule carries `source.url` + `as_of`; every answer is logged to disk. |
| **valid vs announced vs outdated** | Rules are bucketed by `status` and shown as a traffic-light, so myths and future rules aren't mistaken for current law. |
| **Always answers** | Four-rung fallback ladder; the last rung needs neither an LLM nor a network. |
| **Honest scope** | No matching rules ⇒ `out_of_scope = true`; the prompt forbids answering from memory and forbids inventing numbers/sources. |
| **Personalized & conversational** | The `ProjectContext` and last 8 chat turns are injected into the agent prompt. |

---

*Part of the KI-PV-Assistent prototype (KI-Hackathon Energie '26). Source-based orientation,
**not legally binding**. See also [`architecture.md`](architecture.md) and the top-level
[`README.md`](../README.md#the-analysis-pipeline-in-detail).*
