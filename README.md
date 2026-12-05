<div align="center">

# 🎓 ProfsAgent

### An agentic AI system that designs a university course and helps teach it

*From one form filled in by a professor to an approved course sheet, lecture slides, video lectures, guest speakers and simulations.*

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agents-1C3C3C)
![Pydantic](https://img.shields.io/badge/Pydantic-structured%20outputs-E92063?logo=pydantic&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-knowledge%20graph-4581C3?logo=neo4j&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)

*B.Tech Project · IIIT-Delhi · HMI Lab*

</div>

---

## Why this exists

Designing a new course takes a professor weeks. Course outcomes, learning outcomes, a week-by-week plan, labs,
assessments and readings all have to agree with each other and with the institute's rules, and then every single
lecture still needs material.

Chat assistants can draft all of this in minutes. We tried: we built a carefully instructed Gemini assistant, grounded
it in IIIT-Delhi's catalogue, and asked it to design a course. It produced a beautiful 13-section proposal and reported
that **every one of its checks had passed**. A manual audit found real mistakes, including an exam scheduled two weeks
before the content it tested was taught.

> **ProfsAgent is built around one idea: the AI writes, but it never gets to mark its own homework.**
> Every rule is checked by code, every fact is grounded in a real source, and the professor approves every decision
> that matters.

---

## What it does

```mermaid
flowchart LR
    P["👩‍🏫 Professor's<br/>course idea"] --> D["🧠 Course design<br/>agents"]
    KG[("🕸️ Knowledge graph<br/>of IIIT-D courses")] -. grounds .-> D
    D --> A{"✅ Professor<br/>approves"}
    A --> S["📑 Lecture slides"]
    A --> Y["▶️ YouTube lectures<br/>from verified clips"]
    A --> V["🎙️ AI-narrated<br/>slide videos"]
    A --> R["📚 Readings &<br/>guest speakers"]
    A --> M["🧪 Interactive<br/>simulations"]
```

### 1 · Course design: from one form to the official course sheet

The professor fills in a single 14-field form. A chain of small, specialised agents then designs the course in eight
steps, pausing three times for the professor's approval:

```mermaid
flowchart TB
    F["Course form"] --> S1["Understand the request<br/>+ regulation defaults"]
    S1 --> S2["Place the course among<br/>IIIT-D courses (knowledge graph)"]
    S2 --> S3["Turn wishes into<br/>checkable rules"]
    S3 --> G1{{"Professor approves context"}}
    G1 --> S4["Course outcomes → programme<br/>outcomes → learning outcomes"]
    S4 --> G2{{"Professor approves outcomes"}}
    G2 --> S5["Modules, topics,<br/>week-by-week timetable"]
    S5 --> S6["Labs, tutorials,<br/>assessment plan"]
    S6 --> S7["Reading list verified<br/>against library records"]
    S7 --> S8["Official IIIT-D course sheet<br/>(Excel + PDF)"]
    S8 --> G3{{"Professor gives final approval"}}
```

Every step runs the same agent loop:

| | |
|---|---|
| **Gather** | Code collects only what the step needs: approved answers, related IIIT-D courses from the knowledge graph, the regulations. |
| **Draft** | An LLM agent answers in a strict Pydantic schema; malformed output is retried, then handed to the next model. |
| **Check** | Rules written in code: weights sum to 100, nothing is tested before it is taught, every outcome has one measurable Bloom verb, every prerequisite exists… |
| **Repair** | A repair agent gets the exact errors and fix hints. A fix is kept **only if the error count goes down**. |
| **Record** | The result is stored with its sources; whatever is still open is shown to the professor. |

Numbers never come from the model: weeks and hours come from the regulations, assessment weights are fitted by code,
and every book or paper is looked up in OpenLibrary or Crossref before it appears.

### 2 · The institutional knowledge graph

IIIT-Delhi's public course catalogue, extracted into **Neo4j**: courses, outcomes, weekly topics, assessments,
readings and prerequisites, all connected. The design agents query it to find overlapping courses, real prerequisites
and comparable courses, and every finished design is written back into the graph next to the real ones.

### 3 · Lectures assembled from YouTube, verified clip by clip

For a lecture taught entirely from existing videos, a team of agents builds a playlist that fills the class:

```mermaid
flowchart LR
    PL["🗺️ Planner<br/>splits the lecture<br/>into parts"] --> SC["🔭 Scout<br/>finds who teaches<br/>it best"]
    SC --> SE["🔎 Search<br/>free YouTube search,<br/>channels, playlists"]
    SE --> GR["⚖️ Grader<br/>reads transcript<br/>excerpts, scores fit"]
    GR --> RD["✂️ Reader<br/>cuts exact clips<br/>by quotes"]
    RD --> VE["🛡️ Verifier<br/>a different model<br/>checks every point"]
    VE --> AS["🧩 Assemble<br/>playlist in<br/>teaching order"]
```

* The **grader** judges what teachers actually *say*, using transcript windows matched locally, not titles.
* The **reader** must quote the clip's first and last words; code finds them in the transcript and snaps the clip to
  whole sentences, so invented timestamps are thrown away.
* The **verifier** is always a different model from the reader, so no agent checks its own work.
* Each lecture ends as *ready*, *usable* or *not enough video*, and the professor sees why every clip was chosen.

### 4 · Everything else a lecture needs

* **Lecture slides:** each deck is planned first and then written one slide per call, and every number and formula on
  a slide is computed or checked by code.
* **Readings, videos and guest speakers:** ranked suggestions with reasons, plus a ready-to-send *guest kit*: speaker
  brief, ranked speakers with evidence, and an invitation draft.
* **AI-narrated slide videos:** slides turned into a narrated lecture with animations and word-aligned captions
  (prototype).
* **Interactive simulations:** existing ones are linked first; a new one is built only if nothing fits, and only after
  the professor approves it.

---

## A look inside

<p align="center">
  <img src="docs/img/10_ui_home.png" width="49%" alt="Home screen"/>
  <img src="docs/img/10_ui_outcomes_check.png" width="49%" alt="Checking the course outcomes"/>
</p>
<p align="center">
  <img src="docs/img/10_ui_lectures.png" width="49%" alt="Lectures of a course"/>
  <img src="docs/img/10_ui_simulations.png" width="49%" alt="Simulations"/>
</p>

---

## Quick start

```bash
git clone <this repository>
cd ProfsAgent
pip install -r requirements.txt
python -m playwright install chromium        # used to read YouTube transcripts
```

Create a `.env` file (it is git-ignored) with your own free-tier keys:

```env
GEMINI_API_KEYS=key1,key2
GROQ_API_KEYS=key1
NEO4J_PASSWORD=your-password
```

Then pick how you want to use it:

```bash
# The professor web app
python scripts/run_app.py --port 8100

# Design a course from the command line (stops at each approval gate)
python scripts/run_design.py --input eval/inputs/cse201_P2.yaml --run-id demo-01

# Build a YouTube lecture playlist for a designed course
python scripts/run_ytlecture.py --run-id demo-01 --first 3

# Run the tests
python -m pytest -q tests
```

Everything runs on free tiers: when Gemini's daily quota runs out, calls fall back to other free providers
automatically, and every run can resume from its last checkpoint.

---

## Repository map

| Path | What lives there |
|---|---|
| `src/profsagent/agents/`, `orchestrator/` | The design agents and the LangGraph state machine with approval gates |
| `src/profsagent/validate/`, `evaluate/` | Rule checks, automatic fixers, the repair loop, and three-tier evaluation |
| `src/profsagent/kg/`, `ingest/` | The knowledge graph: extraction, enrichment and the Neo4j client |
| `src/profsagent/ytlecture/` | The multi-agent YouTube lecture engine |
| `src/profsagent/delivery/`, `content/` | Readings, guest speakers and lecture slides |
| `src/profsagent/app/` | The FastAPI backend and the professor web app |
| `prompts/` | Every agent's prompt, versioned |
| `docs/` | Design documents; the full technical reference is in [`docs/TECHNICAL.md`](docs/TECHNICAL.md) |

---

## Team

Built as a B.Tech Project at **IIIT-Delhi** by **Amit Kumar**, **Parth Malik** and **Vihan Ahlawat**,
advised by **Prof. Pankaj Jalote** and **Prof. Jainendra Shukla**.

<div align="center">

*Course design is a chain of decisions. ProfsAgent makes each one visible, checkable, and the professor's to approve.*

</div>
