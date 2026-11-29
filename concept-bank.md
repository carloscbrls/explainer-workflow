# Concept Bank — the shared input for W1–W4

_The raw material of the educational workflows. One concept, researched once, taught four ways (W1 video · W2 lesson · W3 Lab build-along · W4 written edition). A concept enters the bank only when it names all four fields — a concept without a receipt is a topic, not a bank entry. Seeded 2026-11-29 from systems the Village operates; Carlos rules additions that imply public claims._

**Card shape:** Concept · The wall (the failure it fixes, in the learner's words) · What it does NOT do (the boundary) · Our receipt (the run record where we operate it) · Formats served.

---

### 1. MCP — how an AI app gets tools
- **The wall:** "My AI can chat, but it can't *do* anything — and every connection is custom glue that breaks."
- **Does NOT do:** MCP doesn't make a tool safe, approved, or correctly used — the host still checks permissions and validates every request.
- **Our receipt:** the house connector estate itself (GitHub, Firecrawl, Gmail, Calendar, Stripe and the rest run as MCP connections; documented in our own connector library).
- **Formats:** W1 (flagship explainer — our research's source subject) · W3 · W4.

### 2. A2A — how independent agents hand work to each other
- **The wall:** "My assistant can't ask *your* assistant for anything — they don't speak the same language, and neither can prove who it is."
- **Does NOT do:** an agent card states what an agent claims it can do; it does not prove the agent is trustworthy. Discovery runs through trusted sources only.
- **Our receipt:** a live agent-to-agent (A2A) bridge between two of our AI systems — handoffs proven in both directions.
- **Formats:** W1 · W4.

### 3. RAG — how an AI answers from *your* facts instead of its training
- **The wall:** "It sounds confident and it's wrong about my own business — my prices, my policy, my schedule."
- **Does NOT do:** retrieval doesn't give the AI authority to act, and a poisoned or stale document poisons the answer — permissions filter *before* retrieval, and sources stay current or get pulled.
- **Our receipt:** the Village's own CURRENT-doc / knowledge discipline (per-claim provenance; our internal knowledge base) and our AI phone agent's audited knowledge base.
- **Formats:** W1 · W3 · W4.

### 4. Test a restore — a backup you haven't restored is a hope, not a backup
- **The wall:** "We have backups" — said by every business that discovers, during the incident, that they don't.
- **Does NOT do:** a successful backup job proves a file was written; only a restore proves the business survives.
- **Our receipt:** Own Your Stack Ep2, "Test a Restore" (produced end-to-end by the podcast chain, at Carlos's listen-gate) + the GoGeek quarterly restore-verification routine (first run Fri 2027-01-15).
- **Formats:** W2 (the pilot's source episode) · W1 · W4.

### 5. DMARC — how a domain proves a message is really from it
- **The wall:** "Anyone can send email that looks like it's from my business — and my real mail lands in spam."
- **Does NOT do:** DMARC doesn't stop lookalike domains or display-name spoofing; it authenticates *your* domain's mail and tells receivers what to do with failures.
- **Our receipt:** the house DMARC program — p=quarantine pct=100 live on cc3po.com + ccfamily.com, with the move to p=reject staged as a written decision packet.
- **Formats:** W1 · W4 · W3.

### 6. The approval gate — why the human confirms before the money moves
- **The wall:** "The demo booked it, charged it, sent it — nobody checked anything." (The source video's closing journey is this lesson taught by demonstration.)
- **Does NOT do:** a gate doesn't slow the safe 95% — it exists so the unsafe 5% meets a human before it becomes a charge, a send, or a deletion.
- **Our receipt:** the house's own operating doctrine (approval covers only what Carlos actually saw; the podcast chain's listen-gate; per-tool host approval in our agent lanes) — this is the Village explaining its own design.
- **Formats:** W1 · W2 · W3 · W4. (Also the natural first Lab lesson: it *is* the guardrail pedagogy of our research, stated as a concept.)

---

_Addition rule: new cards arrive from run records (a system we operated, a pilot we graded, an incident we handled) — never from a video's say-so alone. A card whose receipt goes stale (system retired, record superseded) is marked STALE with the date, not silently edited._
