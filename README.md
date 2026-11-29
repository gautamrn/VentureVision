# VentureVision

**Paste a startup pitch. Agents research it on the live web and write an investment memo in which every "supported" claim must quote a real source, or it gets downgraded.**

[![CI](https://github.com/gautamrn/VentureVision/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gautamrn/VentureVision/actions/workflows/ci.yml)

<!-- PORTFOLIO TODO: add **[Live demo →](https://your-app.vercel.app)** and screenshots under docs/screenshots/. -->

Python 3.12 · FastAPI · LangGraph · OpenAI `gpt-4o-mini` · Tavily search · Next.js 16 / React 19 · Pydantic + Zod · MCP

## How it works

```mermaid
flowchart LR
    Planner --> Scout --> Critic
    Critic -- "evidence thin<br/>(max 3 or 4 rounds, $0.25 budget)" --> Scout
    Critic -- "good enough" --> Writer --> Audit["Citation audit"] --> Memo
```

| Step | Job |
|---|---|
| **Planner** | Turns the pitch into specific web search queries (4 in Market Scan, 6 to 8 in Pitch Lab). |
| **Scout** | Runs each query on Tavily and stores the results as evidence. No LLM. |
| **Critic** | Scores how well the evidence covers the plan. If coverage is under 0.8, writes 2 to 4 new queries and sends the Scout back out. |
| **Writer** | Writes the memo from the evidence only, citing an evidence number and a verbatim quote for each claim. |
| **Citation audit** | Checks every quote actually appears in the cited source. A "supported" or "contradicted" claim without a real quote is downgraded. |

All nodes share one typed `AgentState` ([`backend/app/graph/state.py`](backend/app/graph/state.py)). Each node's output is streamed to the browser over server-sent events (SSE) as it finishes, so you watch the agents work.

**Two modes.** *Market Scan* asks "is this worth building and who else does it?" *Pitch Lab* asks "how investor-ready is this text?" and annotates the pitch line by line with suggested rewrites.

**The memo** contains a 0 to 100 score with four subscores, a competitor table, risks, investor questions, an annotated copy of the pitch, deal context, a groundedness line (claims cited, total, downgraded), and per-run cost and latency.

## Keeping it honest

- **Research before writing.** The model is never asked to recall market facts.
- **Citations come from code, not the model.** The Writer returns an evidence number and a quote; the server resolves the URL itself.
- **Mechanical grounding check.** A quote must be 3+ words and appear verbatim (ignoring case, whitespace and curly quotes) in the cited snippet ([`verification/grounding.py`](backend/app/verification/grounding.py)).
- **Gaps stay visible.** Unknown pricing reads `not found in evidence`; absence of evidence is never "contradicted".

**Known gap:** the check proves a quote *exists*, not that it *supports* the claim.

## Evaluation

The claim-verdict step (supported / unsupported / contradicted) is scored against a hand-labeled set of 36 cases in [`evals/golden_dataset.jsonl`](evals/golden_dataset.jsonl).

| Verifier | Accuracy |
|---|---|
| Heuristic baseline, no model ([`heuristic.py`](backend/app/verification/heuristic.py)) | 83.3% (30/36). CI fails if it drops more than 3 points. |
| LLM verifier ([`claimVerifier.py`](backend/app/verification/claimVerifier.py)) | Not run yet (costs money): `python evals/run_evals.py --mode llm --publish` |

Readers can mark any verdict correct or wrong. Feedback is reviewed on `/admin`, exported to `evals/candidates.jsonl`, and promoted into the golden set by hand only.

## Cost and reliability

| Concern | Control |
|---|---|
| Spend | Per-run budget ($0.25 default). The Critic stops the research loop if another round plus the memo would exceed it. Recorded runs cost $0.07 to $0.18, mostly search. |
| Abuse | 5 analyses per hour per IP, 5 active runs at once, 512 KB request body cap. |
| Failures | Each failure names the node and kind (upstream API, bad model output, internal). A failed run can be retried from the failed node using LangGraph checkpoints, up to 2 times. |
| Cancel | Closing the tab or pressing cancel stops the graph before its next step. |
| Trust | Finished memos are HMAC-signed, so share links and feedback only accept memos this server produced, without storing pitches server-side. |

## Other features

- **Share links and PDF.** Public read-only share links (SQLite) and a print-styled PDF export.
- **History and compare.** Past analyses live in browser `localStorage`; any two can be compared side by side.
- **Zero-key demo.** `/demo/*` replays recorded runs, so the app works without API keys.
- **MCP server.** [`mcp/`](mcp/README.md) exposes `analyze_pitch`, `verify_claim`, and `get_eval_scores` to Cursor or Claude Code over stdio or HTTP.

## Run it locally

You need Python 3.12, Node 20+, an [OpenAI key](https://platform.openai.com/api-keys), and a [Tavily key](https://app.tavily.com).

```bash
# backend (port 3001)
cd backend
python -m venv .venv && .venv\Scripts\activate    # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 3001

# frontend (port 3000), in a second terminal
cd frontend
npm install
npm run dev
```

Create `backend/.env`:

```env
OPENAI_API_KEY=sk-...
TAVILY_API_KEY=tvly-...
ADMIN_KEY=long-random-string          # unlocks /admin; locked if unset
SHARE_SIGNING_KEY=long-random-string  # without it, seals stop verifying after a restart
```

Optional: `CORS_ORIGINS`, `RUN_BUDGET_USD`, `TRUSTED_PROXY_HOPS` (set to 1 behind a single proxy so rate limits use the real client IP), `SHARE_DB_PATH`, `FEEDBACK_DB_PATH`. The frontend reads `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_ADMIN_KEY` from `frontend/.env.local`.

**Tests:** `cd backend && pytest` runs 153 tests with OpenAI and Tavily faked. CI also runs frontend lint, typecheck, and build.

**Deploy:** frontend on Vercel, backend on Render (`uvicorn app.main:app --host 0.0.0.0 --port $PORT`).

## Project layout

```text
backend/app/
  graph/         AgentState, graph wiring, per-node instrumentation
  nodes/         planner, scout, critic (+ citation audit), writer
  routers/       /analyze, /runs, /shares, /feedback, /admin
  runs/          run registry, executor, SSE event shaping
  verification/  grounding check, heuristic and LLM claim verifiers
  telemetry/     token and search cost, budget
  shares/, feedback/, middleware/
frontend/src/    Next.js app, components, Zod schemas (lib/types.ts), SSE client (lib/api.ts)
evals/           golden dataset, runner, results
mcp/             MCP server
docs/            case study and demo script
```

## Limitations

- Rate-limit counters, run metrics, and checkpoints live in process memory. They reset on restart and don't work across multiple workers.
- `NEXT_PUBLIC_ADMIN_KEY` ships in client JavaScript, so it is not a real secret.
- The LLM verifier has not been scored, and the heuristic CI gate is not what runs in production.
- No frontend unit tests.

For the reasoning behind the design, see [`docs/case-study.md`](docs/case-study.md).

<sub>MIT licensed. Research assistance, not investment advice.</sub>
