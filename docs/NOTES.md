# Functional Specification: Vibe Hunter (Multi-Mode Prospecting & Validation Module)

**Target Repository:** `benneberg/opportunity-hunter`  
**Status:** Draft / Conceptual Specification  
**Purpose:** A complementary, natural-language prospecting, enrichment, and pre-project validation tool designed to pair with Opportunity Hunter's deterministic scoring engine (`shared/scoring-core.mjs`) and offline-first PWA pipeline.

---

## 1. Overview & Problem Statement

While **Opportunity Hunter** excels at passively ingesting structured feeds (`RSS`, `JSON`, `grant_program`) and deterministically scoring them against a static developer profile, independent AI developers frequently operate across different project lifecycles—from early research theses to finished tools ready for handover.

**Vibe Hunter** adds an active, conversational layer inspired by modern "vibe prospecting" workflows (plain-English discovery, signal enrichment, and contextual outreach) while keeping deterministic scoring and local-first privacy intact.

---

## 2. Hunting Modes (Scenario Lenses)

Instead of a single static search behavior, Vibe Hunter operates through **Hunting Modes**. Selecting a mode dynamically adjusts target counterparties, web search signals, scoring weights, and generated artifacts.

| Mode | Input Asset | Target Counterparties | Signals to Hunt For | Primary Output |
| :--- | :--- | :--- | :--- | :--- |
| **1. Production Meta-Tool** | Ready-to-use dev tool, SDK, CLI, or workflow engine | AI startups, dev-tool teams, engineering leads, accelerators | Teams using adjacent tech stacks, hiring platform/AI engineers, public pain points on GitHub/blogs | **Design Partner / Adoption Pitch** (demo offer, integration value, pilot framing) |
| **2. 0–1 PoC Handover** | Working prototype or MVP ready for acquisition, licensing, or team transfer | Venture studios, product-led startups, corporate innovation labs | Companies launching new AI verticals, acquiring small tools, or hiring founding teams to build what already exists | **Asset Handover / Licensing Brief** (architecture overview, time-to-market saved, demo walkthrough) |
| **3. Research & AI Architecture** | Philosophical AI architecture, novel systems thesis, or early research concept | AI research labs, fellowships, grant foundations (e.g., Vinnova, EU Horizon, independent labs), academic peers | Calls for proposals (CFPs), open-ended research grants, labs publishing on matching architectural bottlenecks | **Research Proposal / Collaborator Note** (problem framing, hypothesis, alignment with recent lab papers) |
| **4. Pre-Project Validation** | Raw hypothesis or problem space *before* writing code | Existing tools, open-source repos, niche communities, potential early users | Competitor gaps, stale/abandoned repos, recurring complaints on Reddit/HN/forums, market demand signals | **Go / No-Go Validation Dossier** (landscape map, existing alternatives, gap analysis, recommended next step) |

> **Future Version Note:** Additional specialized scenarios—such as dedicated **Funding & Non-Dilutive Grants** or **Fractional / Freelance Technical Advisory**—may be split out into standalone modes in a future version once the core 4-mode architecture is validated.

---

## 3. Core Functional Modules

### F1: Mode & Asset Context Loader (`set_hunting_context`)
* **Input:** Selected Mode (`1–4`) + a short Asset Brief (Markdown or JSON describing the tool, PoC, thesis, or research question) + base developer constraints from `shared/default-profile.json`.
* **Behavior:** Configures the active prompt instructions and adjusts category weighting rules before running discovery.

### F2: Natural-Language Discovery (`vibe_search`)
* **Input:** Plain-English intent prompt (e.g., *"Find Nordic or remote venture studios building AI career/workflow tools"* or *"Check if anyone has built a local-first deterministic grant scorer"*).
* **Behavior:** Translates natural language into targeted search queries, extracts candidate entities (organizations, grants, repositories, decision-makers), and deduplicates against existing records in `public/data/opportunities.json`.

### F3: Context & Signal Enrichment (`enrich_target`)
* **Input:** Target entity name, domain, or URL.
* **Behavior:** Inspects engineering blogs, recent launches, open roles, funding/grant announcements, and tech stack signals to populate structured metadata (`AI Systems Depth`, `Category`, `Eligibility`, `Matched Signals`).

### F4: Deterministic Gatekeeper (`score_and_filter`)
* **Input:** Enriched candidate JSON + active Mode weights + `shared/default-profile.json`.
* **Behavior:** Passes AI-discovered leads through `shared/scoring-core.mjs` (`0–100` score + Sweden/remote eligibility gate) so LLM enthusiasm cannot inflate scores for ineligible or off-target leads. *(Note: Bypassed or adapted for Mode 4 competitor mapping).*

### F5: Mode-Adaptive Artifact Generator (`generate_artifact`)
* **Input:** Scored opportunity or validated research cluster + active Mode + Asset Brief.
* **Behavior:** Produces tailored output based on the active mode:
  * **Modes 1–3:** Generates a personalized cold email, handover brief, grant abstract, or collaborator note referencing specific matched signals, plus a 3-bullet call/meeting prep summary.
  * **Mode 4:** Generates a structured Markdown **Validation Dossier** summarizing existing solutions, user pain points, technical differentiators, and a Go / No-Go recommendation.

### F6: Sanitized PWA Handoff (`export_to_hunter`)
* **Input:** User-approved prospects (Modes 1–3) or research notes (Mode 4).
* **Behavior:**
  * **Leads (Modes 1–3):** Outputs a sanitized JSON batch matching Opportunity Hunter’s IndexedDB import schema (`new` or `saved` workflow stage) with `untrusted data sanitization` applied.
  * **Research (Mode 4):** Exports clean Markdown notes for local reference before deciding whether to initialize a new repository.

---

## 4. End-to-End User Workflow

1. **Select Mode & Asset:** User defines the active scenario (`Mode 1–4`) and provides a brief description of the asset or idea.
2. **Converse & Hunt:** User runs plain-English discovery queries inside their preferred AI chat/IDE environment.
3. **Enrich & Score:** The tool gathers live signals, enriches missing context, and ranks leads through `scoring-core.mjs`.
4. **Review & Act:**
   * For **Modes 1–3**, user syncs top matches into the Opportunity Hunter PWA (`saved`) and copies generated outreach drafts (`preparing`).
   * For **Mode 4**, user reviews the Validation Dossier to decide whether to build, pivot, or discard the idea.

---

## 5. Non-Functional Requirements & Guardrails

* **Local-First & Zero Backend Dependency:** Must operate locally (e.g., via MCP server, CLI, or BYOK browser module) without requiring a hosted database or breaking Opportunity Hunter’s static GitHub Pages deployment.
* **Strict Sanitization:** All external web snippets and scraped metadata must pass through existing sanitization rules before rendering in the PWA.
* **Explainability:** Every AI-discovered prospect synced to Opportunity Hunter must retain explicit `matched_signals` and `uncertain_checks` so scoring remains transparent.
