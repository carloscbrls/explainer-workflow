# W5 — The Standing Engine (knowledge-layer explainer system)

_Built 2026-11-29 as our research's Phase 3 deliverable: the blueprint of Tool Drop's "NotebookLM: I Built a Video System That Never Resets" (Q2nTaCahHMQ), reverse-engineered under our build protocol and rebuilt on our own material, our own voice, and our own stack. Full audit and build record: internal research files._

## What this is

The blueprint's one real idea: **stop rebuilding the research for every video.** Build the knowledge once — layered, persistent, reusable — and let two fixed transformation modules (script, then assets) turn any approved topic into a production-ready package. W5 keeps that skeleton and replaces every substrate that doesn't fit this house:

| Blueprint part | W5 equivalent | Why the swap |
|---|---|---|
| 6 NotebookLM notebooks (persistent knowledge) | 6 local **knowledge layers** (`engine/layers/`) — plain files in this repo | Notebooks live in a consumer UI agents may not orchestrate (Antigravity ruling; our research §4.4). Files are ours, versioned, and readable by any lane. Optional Gemini Notebook ingest via the official API is a GATE-FIRST spec (report S2). |
| Competitor-research + hook notebooks built from rivals' videos/transcripts | **HELD** — replaced by a performance-evidence layer built from *our own* published pieces and their measured results | Third-party-input steps are held pending our research's compliance verdict, and the house IP line (methods yes, expression no) bars building scripts on rivals' transcripts regardless. |
| 2 Gemini Gems with master prompts | 2 house **prompt modules** (`engine/modules/`) — instruction files any house model run executes | Gems went read-only 2026-11-17 and are deleted 2026-12-17 (house Dec-5 kit record); agent orchestration of the Gemini consumer UI is prohibited; RB-7 leaves no sanctioned agent Gemini route. Modules are the same idea in a substrate we control. |
| ElevenLabs, a designed AI voice, free plan | Carlos's **recorded voice**; his ElevenLabs clone for pickups only, per-render approval | Own-voice rule. (Also: the free plan carries no commercial license — our research §2.) |
| Nano Banana 2 via Google Flow, "free and unlimited" | Canva-built diagrams (W1 rule) + the house media pipeline for stills; **no text inside generated images** | Flow is credit-metered (our research: 50/day free; AI Pro +1,000/mo) — not unlimited. W1's visual bar stands. |
| Veo 3 Lite via Higgsfield (paid) / Hunyuan Video 1.5 (free web demo) | **HELD / GATE-FIRST** — Runway lane exists but is credit-constrained and reserved for the previs work (W1) | Spending and new vendor lanes are Carlos's gate. The engine's table is tool-agnostic: any clip source that meets the duration spec can fill it later. |
| Assembly in "whatever editor you have" | `engine/engine.py` table + ffmpeg/OpenShorts on the render workstation (our render workstation), per W1 step 5 | Already our stack, already proven (OpenShorts pilot, podcast chain). |

## Inputs

- A **concept-bank card** (the topic, its wall, its boundary, its receipt) — plus Carlos's specific angle: the blueprint is honest that the engine cannot invent the idea; the human brings the specific moments and angle. W5 keeps that division.
- Target length in seconds.
- The six knowledge layers, read at run time (never from memory).

## Steps → outputs

1. **Brief lock (agent drafts, Carlos picks).** One card + one angle + target length → a one-page brief. *Gate: topic pick (shared with W1's review queue item).*
2. **Script module** (`engine/modules/story-engine.md`) executed by a house model run over the brief + layers L2–L5 → a clean narration script: words only, no labels, no brackets, no stage directions; segmented at the walls (≤ ~6 min per segment, W1 rule); the boundary beat scripted; one check question per segment. Output: `script.txt`.
3. **Script checks (deterministic first).** `engine.py check` — format (no brackets/labels), word count, estimated seconds at 150 wpm. Then the W1 claim-traceability pass: every factual claim traces to the card's receipt or a primary source. *Gate: Carlos's exact-text script approval.*
4. **Voice (Carlos).** He records; the exact audio length in seconds is measured from the file (faster-whisper/ffprobe on the render workstation) — the blueprint's one manual measurement, kept, because the asset table is only as exact as this number. Clone pickups only, per-render approval.
5. **Asset module** (`engine/modules/asset-generator.md`) + `engine.py table` — inputs: approved script, **measured** audio seconds, locked visual style (named, never left to the model to guess), clip length (default 6.0s, reserve 0.5s → scene duration 5.5s). Output: the **production table** — scene #, script span (exact words), start/end seconds, image prompt, video prompt, transition. The table's arithmetic is deterministic code, not model output.
6. **Assets.** Stills per table (Canva diagrams / media pipeline, no text in generated images). Motion clips: HELD until a clip source is ruled (Runway gate or a free path Carlos approves). A stills-only assembly (pan/zoom over stills, dissolves) is the interim shape and is fully buildable today.
7. **Assembly (workstation).** ffmpeg/OpenShorts per the table: clips/stills in order, 0.5s dissolves, music bed under, captions via faster-whisper spot-checked against the script (WER discipline). Output: long cut + segment short cuts.
8. **Publish pack.** Exactly W1 step 7 — title = the claim, description = the map + check questions, one destination link, pinned check-question thread. *Gate: final watch.* Publishing rides our YouTube lead's YouTube plan shape and our social lead's lanes; W5 changes neither.

## Quality checks (the ones the blueprint lacks, added)

- **Claim traceability** (step 3) — the blueprint has no truth check anywhere; ours is the load-bearing addition.
- **Receipts rule** (JOB-CONVENTIONS §4): the table and timings are read from artifacts, not from a model's summary of them.
- **Segment audit + boundary beat + caption spot-check** — inherited from W1/README bar.
- **Deterministic table arithmetic** — scene spans must partition the script exactly (every word assigned once); `engine.py table` refuses a script that fails `check`.

## Human gates

Topic pick · script exact-text approval · voice render (clone pickups) · final watch. All batch into the piece's one review queue item, evenings only.

## Failure handling

- Empty/failed model run = a FAILED run, recorded as one (JOB-CONVENTIONS §3) — never read as a pass.
- `engine.py check` failure stops the pipeline before the asset step; no table is built on an unapproved or malformed script.
- Missing knowledge layer = the run stops and names the layer; layers are never improvised from model memory.

## Production load (estimate)

Carlos ≈ W1's 60–75 min (the engine removes re-research, not his gates). Agents ≈ 2–4 hrs/piece once layers exist. Layer upkeep: only when a receipt changes or a measured result lands — the "never resets" property, with an audit trail the blueprint's notebooks don't have.

## Success metric

W1's: long-cut completion % and per-segment retention; short cuts' saves+sends per reach vs ordinary posts. Plus an engine metric of its own: **brief-to-approved-script cycles per piece** — if the standing layers work, the second piece on a new card takes fewer cycles than the first.

## Fit grade

**FIT-WITH-ISOLATION.** Every running part is our stack and our material; the isolated parts are named, not hidden: third-party knowledge layers HELD (pending #55), motion-clip generation GATE-FIRST (Runway/previs), Gemini Notebook API ingest GATE-FIRST (OAuth + Cloud project are Carlos's steps). Blast radius: none unattended — every output stops at a human gate. **Week-without-Carlos:** drafting and table-building queue at his gates; nothing publishes, spends, or sends.
