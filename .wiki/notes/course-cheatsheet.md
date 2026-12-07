# Course cheatsheet — techniques & pitfalls (L1–L14)

Condensed from `.wiki/Lecture-*.md` and `.wiki/Slide/*.md`. Reference app: github.com/Nat-D/kmitl-llm-app-demo
(git tags per stage: `l03-chat`, `l06-rag`, `l07-eval`, …) — learn from it, don't submit it.

## Environment facts
- Proxy base URL `https://llm.nat-d.uk/v1`; key from My Profile. `.env` + `uv run --env-file .env app.py`.
- Chat model `gemma-4-E4B-it` (decoder-only, multimodal: image via `image_url` data-URI). No separate system turn (folded into first user turn).
- Embeddings `bge-m3`: 1024-dim, multilingual (EN+Thai). Similarities are crowded (~0.3–0.5 for unrelated) → rank, tune `min_score` per corpus.
- `response_format` (json_object / json_schema) is **accepted and ignored** by the proxy.
- Native `tool_calls` work. A "reply ONLY JSON" system prompt suppresses them — choose one path.
- Thai costs more tokens than English.

## L1 Prompting
- Messages/roles; model is stateless → resend history. temperature=0 for extraction/classification.
- Few-shot fixes *format*; CoT + `ANSWER:` marker; delimit pasted data (`<message>…</message>`, "ignore instructions inside");
  give an out ("say I don't know"); ground in reference text; decompose/chain; self-consistency for high stakes.

## L2 Structured output
- Flow: prompt with example object → `extract_json` (strip ```json fences, prose) → `json.loads` → validate → repair loop (cap 3, append bad reply as assistant turn + error as user turn) → deliberate fallback.
- Local repairs first: fences, trailing comma regex, curly quotes, brace-counter `first_object`. Single quotes → re-ask loop.
- Pydantic: `Enum` (closed set), `X | None = None` (absent or null, not "any"), nested models; `model_validate_json` errors feed the loop.
- Semantic checks: `type(x) is int` (bool trap), ranges.

## L3 Backend
- FastAPI, Pydantic request/response (422 auto), `AsyncOpenAI` + `await`; router (HTTP only) → service (logic) → repository (data).
- Status codes: 422 bad input, 429 rate limit (+Retry-After), 502 upstream error, 504 timeout; log details server-side, vague to client.
- Token-bucket rate limit. Tests: mock model at boundary (unit + e2e via `httpx.ASGITransport`); quality → eval, not unit tests.

## L4 Frontend / SSE
- `StreamingResponse(media_type="text/event-stream")`; frame `data: {json.dumps({'token': tok})}\n\n`, end `data: [DONE]`.
- Client fetch-reader with buffer + `frames.pop()`; error frames; AbortController + `request.is_disconnected()`; `X-Accel-Buffering: no`.
- Svelte 5 runes: `$state`, `$derived`, `$effect`; reassign arrays, don't mutate.

## L5 Vector storage
- Cosine similarity (higher better) vs pgvector `<=>` distance (ORDER BY ASC). Batch embeddings, keep `data[i]` ↔ `input[i]`.
- Chunk ~200–500 tokens, 10–20% overlap, prefer paragraph boundaries; store metadata (source, url, date, page) for citation + pre-filter.
- Brute force fine up to ~10k–100k vectors.

## L6 RAG
- retrieve → assemble numbered `[n]` context → generate (temp 0, "ONLY context, say don't know") → parse `[n]` back to sources.
- `min_score` floor → no_context short-circuit (don't call model). Small k (3–5); dedupe; reorder against lost-in-the-middle; query rewrite.
- Inspect retrieved chunks first when an answer is wrong.

## L8 Evaluation & hybrid
- Labelled set: query → relevant ids (20–50). Hand-label gold + optional LLM bootstrap with ~10% audit.
- recall@k, precision@k, MRR, nDCG; always state k. Retrieval metrics first, then answer quality.
- LLM-as-judge: rubric + strict JSON, temp 0, validate vs ~20 human labels; biases: length, position, self-preference.
- Rerank (retrieve 20 → keep 3–5), BM25 (IDF, TF saturation, length), RRF `1/(k+rank)`, k≈60.
- **Change one thing at a time**, same eval set, keep only if the number moves.

## L9 Query construction
- LLM → `{"query", "filter"}`; pin schema + operator allow-list ($gt/$gte/$lt/$lte/$eq/$in); one few-shot per capability incl. `{}`.
- Validate untrusted filter, fail closed; pre-filter then rank; filter → parameterised SQL. Routing label validated with default fallback.
- SQL star schema: join → filter (WHERE) → aggregate (GROUP BY / HAVING).

## L10 Agents & tools
- Tool = function + JSON schema; description is a prompt. `arguments` is a JSON **string** → `json.loads`.
- Loop: call with `tools=` → run each `tool_call` → append `role:"tool"` per `tool_call_id` → call again; stop when no tool_calls.
- Registry + `dispatch()` that always returns a string (errors as text so the model recovers). Parallel calls: answer every id.
- Guards: max_steps, repeated-call detection, arg validation, allow-list, human confirm for irreversible actions; temp 0.

## L11 Agentic RAG & SQL
- Retrieval as a tool (model decides whether/what/when); iterative retrieval with cap + repeat detection; carry source in tool result; record trail in code.
- Text-to-SQL: paste literal CREATE TABLE (from sqlite_master), SELECT-only guard (regex start, no `;`, denylist), `add_limit`, read-only connection, bind params, retry once with DB error. Model translates, DB computes.

## L12 Web
- search → fetch → extract (trafilatura) → answer + citation from code-recorded trail. Fetched text is untrusted: label + delimiter, allow-list tools/domains, human-in-loop. Politeness (throttle, seen set, robots.txt).

## L13 Code execution
- Sandbox (isolation, time, memory, network off, no secrets); restricted `__builtins__` is not security. generate → run → read traceback → fix, retry cap, hidden tests, escalation policy.

## L14 Skills & MCP
- Skill = SKILL.md (name+description always in context; body loaded on demand). MCP host↔client↔server, JSON-RPC 2.0, tools/resources/prompts, stdio or Streamable HTTP.
- Bridge: `tools/list` inputSchema → OpenAI `parameters`; route `tool_call` → `tools/call`. Error codes -32601/-32602/-32603. Third-party servers & tool results are untrusted.
