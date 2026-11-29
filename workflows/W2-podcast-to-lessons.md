# W2 — Podcast-to-Lessons

_Every Own Your Stack episode already becomes a transcript, clips, and promo drafts. This workflow adds the missing derivative: the episode's one teachable claim, packaged so someone can learn it without hearing the episode — and find the episode because of it. Design only; the pilot spec is in `START-HERE.md`, and execution awaits Carlos's go._

## Purpose + audience

Convert a finished episode into **teaching assets**: a lesson clip, a one-page lesson sheet, and a social lesson. Audience: the show's existing listeners (depth) and the social lanes' non-listeners (discovery — the lesson is the shareable unit the episode itself isn't). The podcast stays Carlos-only, as ruled; this workflow touches only derivatives.

## Inputs (all produced by the existing chain)

From the episode's run folder: `transcript.md` (+ `.vtt/.srt`), `segments.json`, `editorial.json`, `clips/`, `promo-drafts.md`. **The workflow starts where the chain ends** — it is deliberately *not* a chain stage (the chain's S6 precedent: derivatives stay out of the chain until ruled in; wiring an extraction step into `chain.py` is a separate gate decision).

## Steps → outputs

1. **Lesson extraction (agent).** From `editorial.json` + the transcript, name the episode's **one teachable claim** — the sentence a listener could act on Monday morning — and the timestamped passage that teaches it. If the episode has no single claim, the workflow stops and says so (a recap episode produces promo only; forcing a lesson is the volume failure in miniature). Output: extraction note with the claim + passage timestamps + the verbatim transcript lines relied on.
2. **Lesson clip (workstation tooling).** Cut the passage as a standalone segment, **≤ ~6 minutes**; if the passage runs long, cut at its internal wall boundaries and take the first complete unit. Captions on (OpenShorts / chain clip tooling), designed cover frame, the check question as the closing frame's spoken line (text on a designed frame is layout, not generated imagery). Output: `lesson-clip.mp4` + caption file.
3. **Lesson sheet (Canva template → PDF + web copy).** One page: the claim as the title (numbers convention, rule 1) · the steps, in order · **the check question with its answer key** · one "try it this week" action · the receipt line (episode title + timestamp + date). Stored with the episode's run folder and in the shared asset library with the piece. Output: `lesson-sheet.pdf` + sheet text.
4. **Social lesson (our social lead's lanes, posting-workflow rules).** A carousel built from the sheet (IG + Facebook Page — brand door; the show is brand content when it teaches systems) and a Threads-native thread: one idea, ending with the check question as the post's answerable question — the posting workflow already requires "an answerable question or a save-worthy line"; here that rule *is* the retrieval practice. The sheet is the destination (bio link / Story sticker on IG; first-comment link on the Page post). Output: post pack, filed in the content records.
5. **One gate, not three.** All three assets join the episode's **existing review queue item** — Carlos hears the episode at his listen-gate and sees the lesson assets in the same sitting.

## Quality checks

- **Verbatim traceability:** the claim and every step on the sheet trace to transcript lines (quote-grounded checker: the sheet's factual lines must be supported by quoted transcript passages — the same discipline as the quote-anchored learning entries).
- **Answer key verified** against the episode by a second read of the passage (the key is a factual claim; it gets a receipt).
- **Heavy-episode rule:** if the episode is heavy, every asset carries the crisis block (README bar §3) — sheet included.
- **Surface rules** per asset (README bar §2); one destination per post; no URL in the IG caption.

## Human gates

The chain's **listen-gate** (already Carlos's) + **exact-text approval of the lesson copy** in the same review queue item. Nothing publishes from this workflow directly — publication rides the existing lanes on his tap.

## Production load (estimate)

Carlos: **+~15 minutes** beyond the listen-gate he already owes (read the sheet, glance at the clip, approve the post pack). Agents: ~1–2 hrs per episode, all workstation work. This is the cheapest new capability in the package — its inputs are already paid for by the chain.

## Success metric

**Saves + sends per reach** of the lesson assets vs the same episode's ordinary promo assets over the same window (our weekly scoreboard is the tally) — the lesson format exists to be saved and sent, which is the discovery behavior our research found missing. Secondary: lesson-sheet clicks (bio link / Story sticker). If lesson assets do not beat ordinary promo on saves/sends, the format — not the episode — is what failed, and the workflow returns to design (see the pilot oracle, `START-HERE.md`).

## Fit grade

**FIT.** Pure downstream extension of a built, pilot-passed chain; no new tool, no new lane, no new subscription; nothing unattended (the chain has no publish path and neither does this). Blast radius: one episode's derivatives. Week-without-Carlos: extraction and cutting can proceed; everything queues at the listen-gate he already controls.
