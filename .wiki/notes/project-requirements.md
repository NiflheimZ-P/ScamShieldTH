# Project requirements — Capstone: Build & Evaluate an LLM-Powered Application (200 pts)

Source: `.wiki/Project_Topic.pdf`. Covers Lectures 1–15.

## Goal
Design, build, evaluate and demo your own LLM app end-to-end. Pick the *right* techniques for a real problem,
wire them together, and tell the truth about how well it works (honest evaluation).
A good project: takes real input → calls the class proxy (`OpenAI()`, `model="gemma-4-E4B-it"`) → does something useful
→ has at least one place where quality is **measured**, not guessed.

## Scope — minimum
1. Call the LLM through the class proxy (`from openai import OpenAI`).
2. Demonstrate **≥ 3 capability families**, which **must include (3) evaluation and at least one agentic family (4 or 5)**:
   1. Structured output with schema validation
   2. Retrieval / RAG (embed → index → retrieve → cite)
   3. Retrieval evaluation — a metric on a labelled test set
   4. Agent loop with tools — function calling + a stop condition *(agentic)*
   5. Advanced capability — SQL, web search, sandboxed code execution, or MCP *(agentic)*
   6. Served interface — FastAPI/REST backend and/or SSE-streaming UI
3. A **real evaluation**: small labelled/curated test set, ≥ 1 quantitative metric
   (accuracy, recall@k, MRR, faithfulness, LLM-as-judge…), and a **baseline** to compare against.

Coverage is graded first: < 3 families, or no eval, or no agentic work → score capped.

## Pass criteria (how we differ from the reference app `kmitl-llm-app-demo`)
- [ ] **Own corpus** the reference app can't answer (not the course stack). Commit raw data or a fetch script.
- [ ] **Own eval set (~30 examples)** and **beat a named baseline** (no-retrieval, BM25-only, top-1…). Numbers reproducible from the repo.
- [ ] **One measured improvement over a naive default** — justify `min_score`, chunk size, or retrieval choice with a before/after number.
- [ ] **Live defence** — run the app on a *new* input given by the instructor; explain one design choice and one eval number.

The reference app may be read, run, forked, cited. Submitting it or a re-skin does not pass.

## Milestones
1. **Proposal** (week 1): one paragraph — problem, who it's for, techniques, how it's evaluated. Sanity-check scope with instructor.
2. **Build**: clean repo, README (what + how to run), sensible structure, no secrets (env vars), incremental commits.
3. **Evaluate**: test set + metric(s) vs baseline; eval script/notebook in repo, reproducible.
4. **Demo**: 3–6 min screen recording (or live link) with one success and at least one honest failure case.

## Deliverables & rubric
| Item | Pts | Graded on |
|---|---|---|
| Q1 GitHub repo (public github.com URL) | 90 | runs from README (~25) · code quality & layering router→service→repository (~25) · correct & safe LLM/tool use: env config, validated structured output, allow-listed tool calls (~25) · README/repo clarity (~15) |
| Q2 Report PDF, 4–8 pages | 70 | problem & users · design (architecture diagram + which techniques and *why*) · evaluation (test set, metric, baseline, results table) · honest results incl. ≥1 failure case · limitations / next steps |
| Q3 Demo video (unlisted YouTube/Drive) or live URL | 40 | running on real input, one success + one failure, narrated |

Q1 + Q2 are also discussed in an in-person demo session (run app, explain a design choice, defend an eval number).

## Tips from the brief
- Scope ruthlessly — small and finished beats big and broken.
- Build the eval early (even 20 labels turn "I think" into a number).
- `temperature=0` for anything evaluated/repeatable.
- Validate everything that crosses a boundary (L2, L10, L15): parse/repair JSON with a schema, allow-list + check tool args, treat tool results as untrusted.
- Cite sources in RAG output; report a baseline so metrics mean something (L6–7).
- Don't commit secrets: `OPENAI_API_KEY` / `OPENAI_BASE_URL` from env.
- Tell the truth: a clearly described failure case beats a suspiciously perfect table.
