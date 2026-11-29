# Build report — DMARC explainer example

- **Asked by:** Carlos, Sun 2026-11-29 ~00:56 PT — "can we start at least making
  one example so I can see it in real time on the big computer?"
- **Status:** built as an internal demonstration of the explainer workflow.
  The example itself was not posted, uploaded, or shared anywhere; all
  publication gates (script approval, final watch, channel placement)
  remain in place for any real piece.
- **Piece:** DMARC explainer, W5 pilot script used **as-is** (395 words,
  `engine/pilot/script-dmarc.txt`); no claim was rewritten. Production-table
  scene partition (34 scenes) followed exactly.
- **Final artifact:** rendered on the workstation
  (1920×1080, H.264 30 fps + AAC 160k, 4.19 MB, faststart), with a copy in
  our project archive.

## What ran where

| Step | Where | Detail |
|---|---|---|
| Voice generation | ElevenLabs (connected service) | Carlos C3 Pro clone, model `eleven_v4`, 2,200 chars → `audio/narration-clone.mp3` |
| File staging | authoring environment → workstation | narration, script, production table |
| Transcription + word timestamps | **On the box** — transcribe venv, faster-whisper 1.2.1, `small`, CUDA float16 (RTX 3060), NVIDIA DLL dirs registered per house rule | 394 words detected, `captions/whisper-words.json` |
| Alignment, WER, scene timings, SRT | **On the box** — `build/align.py` | anchors from sequence alignment; `build/scene-timings.json`, `build/wer.json`, `captions/captions.srt` (40 cues) |
| Scene visuals (34 PNGs) | **On the box** — `build/make_scenes.py` (Pillow) | text-free programmatic diagrams, one per scene, house tokens (deep navy panel, paper/amber/teal/red line icons, top progress track) |
| Assembly | **On the box** — ffmpeg 9.1 (`build/assemble.py`) | 34 looped scene inputs timed by whisper-derived scene boundaries, concat, captions burned in (Arial, boxed), narration muxed |
| Quality pass | frames pulled back to VM and eyeballed | 4 frames checked (scenes 1, 18, 25, 33): diagrams read instantly, captions script-exact, progress track correct |

## Voice route actually used

Carlos's own ElevenLabs clone (Carlos C3 Pro) on his own account — the
own-voice-only rule is satisfied (his voice, his script-approved text, internal
example). **No fallback was needed and no substitution was made.**

## Numbers

- **Runtime: 133.3 s actual vs 158.0 s table target.** The production table
  assumed 150 wpm; the clone reads this script at ~178 wpm. Scene timings were
  re-derived from the real narration, so picture/voice sync is correct — the
  delta is pacing, not drift. If Carlos wants the 158 s shape, the script
  needs ~465 words or a slower delivery setting; the table's wpm assumption
  should be updated to ~178 for clone-narrated pieces.
- **WER check (faster-whisper vs script): 2.53 %** (S=7, D=2, I=1 over 395
  words). Every mismatch is a *recognizer* artifact, not a narration error:
  "DMARC" heard as "dmark" ×3, "one hundred percent" transcribed as "100",
  "lookalike" split as "look alike", "here is" contracted to "here's". The
  narration itself is faithful to the script; captions carry the script text,
  so no recognizer error reaches the viewer.
- **Claim traceability: unchanged (100 %)** — the script file was used
  byte-for-byte; traceability is inherited from the W5 pilot verification.
- **Scenes present: 34 / 34**, in table order.

## Substitutions, defects, and honest notes

1. **Visuals are programmatic diagrams, not Canva.** The W5 table's image
   prompts called for built diagrams in house tokens; Pillow-drawn line
   diagrams satisfy that directly and kept the whole visual step on the box.
   No generated imagery was used, so the no-text-in-generated-art rule had
   nothing to bite on; all words live in the caption layer only.
2. **Pillow was not installed** on the box's system Python; installed via pip
   (free package) as part of the build toolchain. Recorded here so the box's
   state is no surprise later.
3. **SSH quirk:** the big computer's host key verifies only when
   `UserKnownHostsFile` is passed explicitly in this VM's exec environment
   (key fingerprint matches the recorded one — SHA256:xAEZCTUW… — verified
   before connecting, not bypassed).
4. **Minor aesthetics (not fixed; example-grade):** the fence posts' pointed
   tops read slightly arrow-like in scene 25's frame; one late caption cue
   spans a sentence boundary ("…can write on. The check is one published rule
   away."). Both are polish items for a publishable pass, not defects in the
   pipeline.
5. **OpenShorts was not needed** — plain ffmpeg assembly covered this piece
   (static scenes + burned captions). OpenShorts remains the render workstation tool for
   pieces that need its caption/edit features.

## What a PUBLISHABLE version would still need

1. Carlos's **script-for-publication approval** of the exact text (the W5
   script was verified as an internal pilot artifact; public use is a
   separate ruling).
2. Carlos's call on voice for public pieces: this same clone, or his
   **recorded** voice with clone pickups only (W1's default).
3. His **final watch** of the finished piece.
4. **our YouTube lead's plan placement** (YouTube 90-day plan) + the short-cut versions
   for our social lead's lanes, if he wants them.
5. **Disclosure line:** none required for the voice (his own clone of his own
   voice, his own words); if a future version adds AI-generated scenes
   depicting real events, the upload-time GenAI disclosure from our research
   applies.
6. Optional polish: the two aesthetic notes above; a title card / end card in
   the house showroom standard; loudness normalization pass.

---

# V2 — visual upgrade (Sun 2026-11-29, built same night at Carlos's direction)

- **Asked by:** Carlos, ~01:06 PT — "we just need more visuals. If a blue
  background is the only option we can try something different. And we should
  probably watermark all this with CC3PO, that way it looks legitimate."
- **Status:** internal demonstration only, same as v1. Nothing posted or uploaded.
  Script and narration are **byte-for-byte v1's** (claims and traceability
  unchanged, WER not re-run — audio untouched). Only the picture changed.
- **Final artifact:** rendered on the workstation
  (1920×1080, H.264 30 fps + AAC 160k, 20.4 MB, faststart), with a copy in
  our project archive. Intermediates kept with the project (stages/, assets/,
  build/, qa/).
- **Runtime: 139.97 s** = 3.0 s intro card + 132.96 s narration (unchanged) +
  4.0 s outro card.

## Palette map (section-based, house tokens, contrast-safe pairings)

| Section (scenes) | Background | Accent | Notes |
|---|---|---|---|
| Cards (intro/outro) | Brand night `#0a0a12` + rose glow | gold / paper | stacked + horizontal C07 lockups |
| The Problem (1–7) | Deep slate `#161c22 → #232d36` | danger tint `#ff8296` | v1's fence/envelope world, warmed off navy |
| The Check (8–17) | Warm dark umber `#1d130a → #2e2012` | brand gold `#e6a50f` | DNS card, policy chips live here |
| The Receipts (18–23) | **Light paper** `#f7f3ea → #ffffff` panel | accent-strong `#b82d45`, navy `#0f3460` | the staged-rollout section; ink diagrams |
| The Boundary (24–28) | Brand night `#0a0a12 → #14142a` | info `#4fc3f7` | fence/lookalike material |
| The Question (29–34) | Deep teal `#081a17 → #0e2a24` | teal `#2dd4bf` | spotlight + closing key |

Every frame: vertical gradient + soft radial accent glow + dot-grid texture +
raised center panel + section kicker (top-left, letterspaced, accent rule).
No flat fills anywhere; section changes get a longer (0.85 s) crossfade so the
palette shift reads as a chapter turn.

## More visuals per scene

- Each scene is a **staged reveal** (2–3 stage variants per scene, 79 stage
  frames total): elements appear in narration order — e.g. scene 15's three
  policy chips light up one at a time (eye / folder / shield-X); the roadmap
  squares in scenes 8–10 fill left → right; scene 19's coverage bar fills
  none → partial → full across its stages.
- **The 10 % → 50 % → 100 % ramp is a real bar chart** (scenes 20–23), steps
  filling in accent-strong as the staged rollout advances — the same staged
  ramp the DMARC-reject decision packet recommends, drawn from our own record.
- **Artifact mocks** (drawn shapes + overlay-layer text only, per the standing
  rule): a DNS TXT record card in scene 14 (`v=DMARC1 / p=quarantine / pct=100`
  in Consolas with status dots), a stamped/postmarked envelope (scene 1),
  an invoice document (scene 4), letter-difference dot rows (scene 25).

## Motion

ffmpeg zoompan on 2×-supersampled frames (3840×2160 → 1920×1080, Lanczos):
section openers zoom **out** 1.07 → 1.0, other scenes alternate gentle zoom-in
(1.0 → 1.07) and horizontal pans at 1.07; motion interpolates continuously
across a scene's stages. xfade chain: 0.35 s within a scene, 0.45 s between
scenes, 0.7–0.85 s at card junctions and section boundaries. One ffmpeg 9.1
note: `-filter_complex_script` no longer exists; the graph is passed via
`-/filter_complex <file>`.

## Branding / watermark

- **Logo asset used (canonical):** C07 "Spark Node" (system "Nightshift"),
  adopted 2026-11-25 as the canonical mark
  (the retired glitch/circuit marks were not used).
  Files: `exports/lockup-horizontal-on-dark-500.png` (bug + outro) and
  `exports/lockup-stacked-on-dark-500.png` (intro), staged to
  `v2/assets/` on the box.
- **Corner bug, whole video:** horizontal lockup on a semi-transparent night
  chip (alpha 205/255), top-right, 28 px margins, applied after motion and
  before captions — present on cards, all five sections, and the light paper
  section (chip keeps it legible there; verified in QA frames).
- **Intro card (3.0 s):** stacked lockup, "THE DMARC CHECK", the hook line as
  subtitle, "CARLOS CABRALES III · CC3PO" in gold.
- **Outro card (4.0 s):** horizontal lockup, the script's own closing line
  ("The check is one published rule away."), **(209) 701-1137**, **cc3po.com**.
- **Lower-third strap** on scene 1 (all its stages): rose bar +
  "Carlos Cabrales III" / "CC3PO" in gold.

## QA (frames extracted from the finished MP4 and eyeballed)

- Sampled t = 1.5 (intro), 5.0 (Problem + strap), 35 (Check), 76 (Receipts,
  mid-stage-fade), 100 (Boundary), 120 (Question), 138 (outro) — **bug present
  in every frame**; palette variety confirmed across all five sections;
  captions legible on the lightest (paper) background — white on the same
  near-black box as v1, unchanged style, timings shifted +3.0 s for the intro.
- Stage frames eyeballed pre-assembly: intro, outro, scenes 1, 14 (DNS card),
  15 (chips), 19 (paper + meter), 21 (ramp), 25 (letter-diff), 34 (finale).
- Two defects caught and fixed before assembly: scene 1's stamp/postmark sat
  half off the envelope's corner (moved inside); scene 34's mini document drew
  its text lines below its outline (redrawn as a small rule card).

## V2 defects / honest notes

1. The bug also sits on the intro/outro cards, where the cards already carry a
   large lockup — slight duplication, kept deliberately because Carlos asked
   for the watermark across the whole video; dropping it on cards only is a
   one-line change if he prefers.
2. Frames sampled mid-crossfade show the expected xfade ghosting (doubled
   kicker/diagram for ≤0.85 s at junctions) — inherent to the transition
   choice, not a render error.
3. Scene 25's two letter-difference dot rows sit adjacent and read as one row
   of ten dots with the differing letter lit — the point survives; a stacked
   two-row layout would be clearer in a publishable pass.
4. Scene 19's meter end-ticks extend slightly past the bar and read as end
   caps. Polish item only.
5. Fonts are the box's Segoe UI / Arial / Consolas (same family discipline as
   v1's Arial captions); no new assets, services, or spend.

## What a PUBLISHABLE version would still need

Unchanged from the v1 list above (script-for-publication approval, voice call,
final watch, our YouTube lead placement, disclosure note) — with one partial close-out:
v1's optional item 6 asked for a title card / end card; v2 now has both, in
the house system. The loudness-normalization polish from that item is still
open.

## Folder map (render workstation)

- `dmarc-explainer-example.mp4` — the example
- `audio/narration-clone.mp3` — clone narration
- `scenes/scene-01..34.png` — the 34 diagram slides
- `captions/captions.srt` — sidecar captions (script text, whisper timings)
- `captions/whisper-words.json` — raw word timestamps
- `build/` — script copy, production table, scene-timings.json, wer.json,
  and the four build scripts (transcribe.py, align.py, make_scenes.py,
  assemble.py) + QA frames
- `dmarc-explainer-example-v2.mp4` — the V2 visual upgrade
- `v2/` — `stages/` (79 stage frames + 2 cards), `assets/` (C07 lockups +
  bug), `build/` (make_scenes_v2.py, assemble_v2.py, manifest-v2.json,
  filter-v2.txt), `captions-v2.srt` (+3.0 s shifted), `qa/` (extracted frames)
