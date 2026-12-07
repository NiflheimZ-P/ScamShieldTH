# Build-LLM Capstone — ScamShield TH

Capstone project (200 pts) of the KMITL course "Building LLM-Powered Applications".
Topic: **ScamShield TH** — an agent that checks Thai SMS/LINE/email messages for scams
and returns a structured verdict with citations to official advisories.

## Non-negotiable rules
- The app calls the LLM **only** via the class proxy: `from openai import OpenAI; OpenAI()` with
  `model="gemma-4-E4B-it"`; embeddings with `model="bge-m3"` (1024-dim, handles Thai).
- Read `OPENAI_API_KEY` / `OPENAI_BASE_URL` from env (`backend/.env`, git-ignored). Never commit secrets.
  The key lives **only in the backend**; the frontend never sees it (it calls `/api/*`, proxied to FastAPI).
- The proxy **ignores `response_format`** → always prompt for JSON → parse → Pydantic validate → repair (capped).
- Native `tools=[...]` works on gemma. Never combine it with a "reply ONLY JSON" system prompt (it suppresses `tool_calls`).
- `temperature=0` for anything evaluated or deterministic (classification, tool dispatch, judge).
- Treat every model output, tool argument, tool result and user message as untrusted: validate,
  allow-list tools, guard SQL (SELECT-only, bind params, LIMIT), delimit user messages as data.
- Gemini Pro is **not** used at runtime — offline dev aid only (e.g. a second judge), with separate env vars.
- Layering: router → service → repository. Eval must be reproducible from the repo.

## Notes (read these before planning work)
- [.wiki/notes/project-requirements.md](.wiki/notes/project-requirements.md) — full checklist from Project_Topic.pdf
- [.wiki/notes/course-cheatsheet.md](.wiki/notes/course-cheatsheet.md) — techniques + pitfalls per lecture
- [.wiki/notes/topic-decision.md](.wiki/notes/topic-decision.md) — ScamShield TH design, eval plan, proposal draft
- [docs/design-brief.md](docs/design-brief.md) — UI brief (screens, states, SSE event contract)
- Layout: `backend/` (FastAPI, uv), `frontend/` (Next.js 15 + TS + Tailwind, pnpm), `data/`
- UI is ported from the Claude Design export (`ScamShield TH.html` / `ScamShield TH Board.html`, Nocturne theme):
  styles in `frontend/src/styles/{nocturne,scamshield}.css`. The SSE/Verdict contract lives in
  `frontend/src/lib/types.ts` ⇄ `backend/app/api/schemas.py` + `scan_service.py` docstring — change both together.
  `NEXT_PUBLIC_SCAN_MOCK=1` replays designer sample scenarios (`frontend/src/lib/mock-scan.ts`) — not eval data.
- Source material: `.wiki/Project_Topic.pdf`, `.wiki/Lecture-*.md`, `.wiki/Slide/*.md`
