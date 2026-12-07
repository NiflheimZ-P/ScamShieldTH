

## BUILDING LLM-POWERED APPLICATIONS · LECTURE 9
## Structured Retrieval & Query
## Construction
When "search by meaning" isn't enough — let the LLM build the
query.
Press F for fullscreen · navigate with ← →

Your vector store has only cosine-similarity search (no filters). A
user asks: "diffusion papers published AFTER 2020". Your corpus
includes a very on-topic 2018 diffusion survey. What does top-1
most likely return?
The 2018 survey — it's the most similar in meaning, and 'after 2020' isn't in the embedding ✓
Nothing — the store knows 2018 fails the year constraint and skips it
An error, because the query mixes a topic and a date
Only papers from 2021 onward, ranked by year

Where we are
So far: meaning search
Embeddings & a vector store (L5)
RAG: retrieve → stuff → answer
## (L6)
Evaluate, re-rank, hybrid search (L8)
## Today
Questions with hard constraints —
dates, authors, tags. Have the LLM
turn the question into a structured
query: semantic part + metadata
filters, and route it to the right source.

## LECTURE 9 · OBJECTIVES
By the end you can
Explain why semantic search
misses hard constraints
Turn a natural-language question
into a structured query
Build a metadata-filtered retriever:
construct → filter → rank
Validate an untrusted LLM filter and
fall back safely
Route a question to the right source
Where this sits
Builds on L2 (structured output /
JSON) and L5–6 (embeddings,
RAG). It opens the agentic half —
choosing how to search is one step
from choosing which tool to call
## (L10).
Tie-in: HW5 — query construction over
your HW3 RAG.

Semantic search alone isn't enough
Cosine similarity ranks by meaning. But many real questions carry hard constraints that
meaning can't enforce:
"papers on diffusion models after 2020 by author X"
A vector match might return a 2018 survey by someone else — it's similar, but it violates
the constraint. "After 2020" is a filter, not a vibe.
The fix: split the question into a semantic part (what to embed) and a filter part (what to check
exactly).

Metadata: the part that isn't text
A "document" is rarely just a blob. Alongside the content you store metadata — structured
fields you can query exactly.
## {
"title":  "DDPM",
"text":   "denoising diffusion ...",  # → embedded
## "year":   2020,                     # ┐
"author": "Ho",                    # ├ exact fields
## "tags":   ["diffusion", "vision"], # ┘
## }
Set at ingestion
Back in L5, when you
chunk + embed: the text
becomes a vector; the
other fields ride along as
plain data.
Capture: dates, authors,
source, doc type, language,
tags, any numeric you might
filter or sort on.

Pre-filter, then rank
A metadata-filtered retriever does two things at query time. The order matters.
## Pre-filter ✓
Drop non-qualifying docs first, then
rank the survivors by similarity.
Similarity only ever sees docs that
already satisfy the constraint.
## Post-filter ✗
Rank everything by similarity, then
throw away the ones that fail. You can
run out of k before finding qualifying
docs.
construct → filter → rank. Filtering before similarity is almost always what you want.

The structured query
Query construction = use an LLM to translate a natural-language question into a
structured query with two fields:
# NL: "diffusion papers after 2020 by Ho"
## {
"query":   "diffusion models",        # semantic → embed
## "filter":  {
"year":   {"$gt": 2020},        # metadata → exact
"author": "Ho"
## }
## }
Embed query against the documents · apply filter exactly. This is just structured output (Lecture 2)
pointed at retrieval.

Schema: year(int), author(str), tag(str). The user asks: "tell me about
generative models" — no date, author, or tag is named. What filter
SHOULD the constructor emit?
{} — no hard constraint, so fall back to plain semantic search ✓
{"tag": "generative"} — invent a tag from the topic so the filter is never empty
{"query": "generative models"} — put the topic in the filter
Refuse — every query must constrain at least one field

The operator allow-list
A closed set of operators the matcher honours — a small operator vocabulary that most
vector stores accept.
opmeaningvalueexample
$gtgreater thanint{"year":{"$gt":2020}}
## $gte≥ (includes)int{"year":{"$gte":2020}}
$lt / $lteless than / ≤int{"year":{"$lte":2022}}
$eqequalint/str{"author":{"$eq":"Ho"}}
$inmember oflist{"author":{"$in":["Ho","Song"]}}
$gt vs $gte is the boundary case: "after 2020" excludes 2020; "from 2020 onward" includes it. $in is
the only way to say "Ho or Song".

Few-shot: one example per capability
A small model copies its examples almost literally. So the rule is blunt: every capability you
want needs an example that uses it.
# each example teaches exactly one behaviour:
Q: diffusion papers from 2020 onward   → $gte (boundary: includes 2020)
Q: surveys before 2019                 → $lt
Q: work by Ho or Song                  → $in (disjunction)
Q: vision work                         → tag (a bare scalar)
Q: tell me about generative models     → {} (no-constraint fallback)
Drop the $in example and "Ho or Song" silently loses an author. Drop the {} example and the model
invents filters for vibes-only questions. The prompt is the capability list.

## Pipeline
NL question:
papers after 2020
by Ho
## LLM
query constructor
semantic query:
diffusion models
filter:
year > 2020,
author = Ho
Embed + similarityMetadata match
## AND
Matching docs

## Construct Filter Rank
bad filter
NL question
construct
(LLM → query +
filter)
validate
(drop unknown
keys/ops → {})
filter
(exact metadata
match)
rank
## (semantic
similarity)
top-k hits
{} = plain search

The schema has these fields: year, author, tag. The user asks:
"vision papers before 2019 by Ho". When the query constructor
builds the metadata filter, how should it map this question?
year = before 2019, author = Ho, tag = vision — each phrase maps to its matching schema field ✓
Put the whole sentence into one 'query' field and let it be embedded as-is
Make up new field names like 'date', 'by', and 'topic' that aren't in the schema
Filter on year only and drop the author and topic, since text search will catch those

The system prompt does the work
Pin down the exact schema — field names, types, allowed operators — so the model can't
invent a "date" field. A few few-shot examples stabilise the extraction:
'... fields year (int), author (str), tag (str). "filter" uses ONLY'
'keys the question constrains; year may be {"$gt": N}, {"$lt": N} ...'
## # Examples:
Q: diffusion papers after 2020 by Ho
A: {"query":"diffusion","filter":{"year":{"$gt":2020},"author":"Ho"}}
Q: vision work          ← keeps the tag
## A: {"query":"vision","filter":{"tag":"vision"}}
Q: tell me about generative models   ← no constraint
A: {"query":"generative models","filter":{}}
Include the "no constraint → {}" and a tag case — without them the model drops the tag for "vision
work".

No JSON mode? Use the L2 mechanism
Some providers offer a JSON mode (response_format={"type":"json_object"}) that
forces valid JSON. Our class proxy accepts the parameter and ignores it.
So rely on the portable Lecture-2 loop:
prompt for JSON → json.loads → validate → repair / fall back
Strip ```json fences before parsing.
temperature=0 — extraction must be repeatable.
Parse fails → {"filter": {}} = plain search, never a crash.

"summaries of transformer papers published before 2019". The
query constructor strips the question into a semantic part + a
metadata filter. Which span goes into the FILTER (exact), not the
embedded semantic query?
"published before 2019" ✓
"transformer papers" — the topic to embed
"summaries" — the output format the user wants
"papers" — it names the document type generically

Self-querying retrievers
Wrap the whole thing in one component: you describe the metadata schema once, the
user asks in plain English, and the retriever does the rest.
You provide
A document description
Each field: name, type,
meaning
It produces
The semantic sub-query
A metadata filter
Then runs the search for you
LangChain ships this as SelfQueryRetriever. We build the core idea by hand next.

A self-querying retriever takes a plain-English question plus a
metadata schema you describe once. At RUN time, what does it
produce from the question before searching?
Both a semantic sub-query AND a metadata filter — the LLM splits the question, then the retriever filters
and ranks ✓
Only an embedding of the whole question — 'self-query' just means it embeds itself, no filter
Only a metadata filter — the schema replaces semantic search entirely
A hand-written WHERE clause you must supply for each question

The filter is untrusted input
The model's JSON is not your code — it can hallucinate a field, an operator, or a wrong-
typed value. Two layers defend you:
validate(flt)
Keep only keys in ALLOWED_KEYS and
ops in ALLOWED_OPS with the right
value type. Drop the rest → {} = plain
search.
matches fails closed
An unrecognised operator returns
False — never lets a doc through.
The old bug let unknown ops fall
through, matching every doc.
An untrusted field can only narrow to nothing or fall back to semantic-only — never widen or corrupt
the search.

## PREDICT → RUN → MODIFY
Before you run the query constructor
The next slide runs "diffusion papers after 2020" through the model.
Commit to an answer first:
(a) What JSON filter does it emit — and does it include a tag?
(b) Which match? DDPM (2020) · Latent Diffusion (2022) ·
GAN survey (2018) · Score-based SDE (2021) — watch the
2020 boundary: $gt:2020 excludes 2020.
Hint: the model often drops the topic tag and emits only the year filter. Write both down, then run.

The user asks for "diffusion work from 2020 onward". 'Onward'
means the year 2020 itself should be included. Which operator
captures that, and why?
Greater-than-or-equal ($gte) on year — 'onward' includes the boundary year 2020 itself ✓
Greater-than ($gt) on year — 'onward' means strictly after 2020, so 2020 is excluded
Exact-match on year 2020 — 'onward' just means that single year
No filter at all — a year phrase like this belongs in the semantic search, not the filter

## Text To Filter
# NL question -> STRUCTURED query {query, filter} -> filter -> rank (pure Python).
# Same structured-output trick as Lecture 2, pointed at retrieval.
import json
from openai import OpenAI
client = OpenAI()
# Tiny in-memory "index": documents + metadata. No vector DB needed to show the idea.
## DOCS = [
{"title": "DDPM", "year": 2020, "author": "Ho", "tags": ["diffusion", "vision"],
"text": "denoising diffusion probabilistic models for image generation"},
{"title": "Latent Diffusion", "year": 2022, "author": "Rombach", "tags": ["diffusion"],
"text": "high resolution image synthesis with latent diffusion models"},
{"title": "GAN survey", "year": 2018, "author": "Ho", "tags": ["gan", "vision"],
"text": "a survey of generative adversarial networks for vision"},
{"title": "Score-based SDE", "year": 2021, "author": "Song", "tags": ["diffusion"],
"text": "score-based generative modeling through stochastic differential equations"},
## ]
# JSON mode (response_format={"type":"json_object"}) exists on SOME providers but is
# NOT enforced on our class model -- so we do the real thing: prompt -> parse ->

## Validate Adversarial
# The model's filter JSON is UNTRUSTED. validate() keeps only known keys/ops/types
# and drops the rest -> {} (plain search). No model call — we hand it bad input and
# watch it fail closed. Press Ctrl/Cmd+Enter.
ALLOWED_KEYS = {"year", "author", "tag"}
ALLOWED_OPS = {"$gt", "$lt", "$eq"}
def validate(flt):
clean = {}
for key, cond in flt.items():
if key not in ALLOWED_KEYS:
print("  reject unknown key:", key); continue        # hallucinated field
if isinstance(cond, dict):
ok = cond and all(
op in ALLOWED_OPS and isinstance(v, (int, str) if op == "$eq" else int)
for op, v in cond.items())
if ok:
clean[key] = cond
else:
print("  reject bad operator/value:", key, cond)

## Extract And Apply
# Code-along: extract ONE filter from NL via the LLM, then apply it in pure Python.
# Smaller than slide 13 — just construct -> filter, on three records. temperature=0.
import json
from openai import OpenAI
client = OpenAI()
## DOCS = [
{"title": "DDPM", "year": 2020, "author": "Ho"},
{"title": "Latent Diffusion", "year": 2022, "author": "Rombach"},
{"title": "GAN survey", "year": 2018, "author": "Ho"},
## ]
## SYSTEM = (
'Return JSON {"filter": {...}} over fields year (int), author (str). '
'year may be {"$gt": N} or {"$lt": N}. Use ONLY constrained keys. JSON only.\n'
'Q: papers after 2020\nA: {"filter": {"year": {"$gt": 2020}}}\n'
'Q: tell me about GANs\nA: {"filter": {}}'
## )
ALLOWED_KEYS, ALLOWED_OPS = {"year", "author"}, {"$gt", "$lt"}

## Wider Matcher
# The matcher with the FULL operator allow-list. Pure Python -> always runs, no
# model, no network. The closing `return False` is the fail-closed guarantee.
ALLOWED_OPS = {"$gt", "$gte", "$lt", "$lte", "$eq", "$in"}
## RECORDS = [
{"title": "DDPM",             "year": 2020, "author": "Ho",      "tags": ["diffusion", "vision"]},
{"title": "Latent Diffusion", "year": 2022, "author": "Rombach", "tags": ["diffusion"]},
{"title": "GAN survey",       "year": 2018, "author": "Ho",      "tags": ["gan", "vision"]},
{"title": "Score-based SDE",  "year": 2021, "author": "Song",    "tags": ["diffusion"]},
## ]
def matches(rec, flt):
for key, cond in flt.items():
if key == "tag":
if cond not in rec["tags"]: return False
elif isinstance(cond, dict):
for op, v in cond.items():
if op not in ALLOWED_OPS:        return False   # FAIL CLOSED
val = rec.get(key)
if op == "$gt"  and not val >  v: return False

Query "high resolution diffusion image synthesis" with filter {"year":
{"$gte": 2020}} over the four papers. The combine step is filter-then-
rank. Which result is right?
Filter drops the 2018 GAN survey first, then semantic ranking floats Latent Diffusion(2022) to the top of
the survivors ✓
Semantic ranking runs first, so the 2018 GAN survey can still appear because it is somewhat similar
The filter alone decides the order, so DDPM(2020) is always first regardless of the query text
With a non-empty query the filter is ignored and all four papers are ranked

Routing: pick the right source
A question doesn't always belong to one index. Routing uses the LLM to choose where to
look before building the query.
"refund policy?"
→ the docs index
"orders over $100 today"
→ the SQL database
Same pattern as query construction: classify the question, return a route label, then
dispatch.
Routing + tools is the doorway to agents — the second half of this course.

## Router Validate
# Routing: classify the question to ONE source label, then VALIDATE the label.
# The router output is untrusted too -- but it's a bare word, not JSON, so
# "validate" = check it's one we recognise. Off-schema -> default DOCS.
## VALID_ROUTES = {"DOCS", "SQL", "WEB"}
def pick_route(raw):
label = raw.strip().upper().rstrip(".")        # "sql." -> "SQL"
if label not in VALID_ROUTES:                  # sentence, typo, new label...
print(f"  off-schema route {raw!r} -> default DOCS")
return "DOCS"                              # safest, most-general source
return label
# A small model emits all of these for the SAME intent. Normalise + fall back:
for raw in ["SQL", "  docs ", "sql.", "Database",
"I think this is a WEB question"]:
print(f"{raw!r:38} -> {pick_route(raw)}")

Sources: DOCS (policy/how-to vector store), SQL
(orders/counts/totals), WEB (live events). Where should the router
send: "How many refunds did we issue last week?"
SQL — it's a count/total over order records, not a meaning-search ✓
DOCS — it contains the word 'refund', which is in the policy docs
WEB — 'last week' means it needs live, current information
DOCS, then SQL — always search the docs first as a default

## THINK · PAIR · SHARE
Routing and construction stack
First route to a source, then construct the right query for that source:
DOCS → a metadata filter for the vector store
SQL → a parameterised WHERE clause
WEB → a search string
Discuss (2 min): a user asks "how many refunds over $100 did we issue last week,
and what's our refund policy?" — does this fit ONE route? What breaks if you force it
into one?
When the routes become callable functions and the model picks one with arguments → that's tool
calling (L10).

In production
The toy filters a Python list. Real systems push the filter into the store so it runs alongside
the vector search:
pgvector — store metadata as columns / JSONB, add a WHERE year >
2020 next to the ORDER BY embedding <=> q.
Qdrant / Weaviate / Pinecone — native filter on payload fields, combined
with the ANN search.
LangChain SelfQueryRetriever — give it the field schema; it emits the
filter and runs it.
Pre-filter before the vector search so similarity ranks only the candidates that already
satisfy the hard constraints.

## Filter To Sql
# Validated filter dict -> (WHERE, params). Values are PARAMETERS, never spliced into
# SQL -> injection-proof. Field names are trusted (they came from ALLOWED_KEYS).
OPS = {"$gt": ">", "$lt": "<", "$eq": "="}
def filter_to_sql(flt):
clauses, params = [], []
for key, cond in flt.items():
if key == "tag":
clauses.append("%s = ANY(tags)"); params.append(cond)
elif isinstance(cond, dict):
for op, v in cond.items():
clauses.append(f"{key} {OPS[op]} %s"); params.append(v)
else:
clauses.append(f"{key} = %s"); params.append(cond)
return (" AND ".join(clauses) if clauses else "TRUE"), params
for flt in [{"year": {"$gt": 2020}, "author": "Ho"}, {"tag": "vision"}, {}]:
where, params = filter_to_sql(flt)

Symptom → fix
symptomcausefix
Filter returns every recordunknown op fell throughend the loop in return False — fail
closed
Filter returns nothing{"$gt":"2020"} str-vs-
int
validate types → drop to {}
"2020 onward" excludes
## 2020
model used $gtadd a $gte example; name the
boundary
"Ho or Song" matches only
## Ho
no $in exampleadd a disjunction example to the prompt
Invents a "date" fieldschema not pinnedname exact fields + types in SYSTEM
Constraints leak into
## "query"
prompt didn't say "remove"instruct: query = topic, constraints
stripped
The through-line: most fixes live in the prompt (teach the capability) or in validation (fail closed). Keep
the matcher boring and total.

Filter → WHERE
When the source is a database, the metadata filter becomes a SQL WHERE — it keeps
only the rows that match a hard constraint:
SELECT product, category, unit_price FROM dim_product
WHERE unit_price BETWEEN 100 AND 700           -- range
AND category IN ('Phones', 'Audio')      -- set
AND (brand = 'Nova' OR product LIKE '%Pro%')  -- text
Everyday operators: = <> < > <= >= · BETWEEN a AND b · IN (...) · LIKE '%pat%' ·
combined with AND / OR / NOT. Same job as the $gt / $in filter — now against a table.

Aggregate → GROUP BY
Collapse many rows into a summary — COUNT · SUM · AVG · MIN · MAX — with one
number per group:
SELECT product_id, COUNT(*) AS sales,
ROUND(SUM(revenue),0) AS revenue
FROM fact_sales
GROUP BY product_id
HAVING SUM(revenue) > 400000       -- filter the GROUPS
ORDER BY revenue DESC LIMIT 5        -- top-N
WHERE filters rows before grouping; HAVING filters groups after. ORDER BY ... DESC + LIMIT
gives you top-N.

Join → bring in the words
fact_sales stores ids, not names — it has product_id, not category. JOIN to the
dimension on the shared key to slice by words:
SELECT p.category, ROUND(SUM(f.revenue),0) AS revenue
FROM fact_sales f
JOIN dim_product p ON p.product_id = f.product_id
GROUP BY p.category
ORDER BY revenue DESC
JOIN ... ON key matches each fact row to its dimension row — always one hop, fact → dim. Now
you can filter and group on category, not the raw id.

The star schema
dim_date        dim_customer
## \        /
## \      /
+- fact_sales -+
## /      \
## /        \
dim_product   (more dims...)
Fact — long & numeric: the measures
(units, revenue) plus a key to each
dimension.
Dimensions — short & descriptive: the who
/ what / when / where you slice by
(category, region, month, segment).
Every analytics question = join → filter → aggregate.

NL → SQL over the star
The LLM's job: read English, emit the SQL. Because the schema is a star, it only decides
which dims to join, what to filter, what to group — the joins are always fact → dim:
-- "Which laptop had the most revenue in Q4 2025?"
SELECT p.product, SUM(f.revenue) AS revenue FROM fact_sales f
JOIN dim_product p ON p.product_id = f.product_id
JOIN dim_date    d ON d.date_id    = f.date_id
WHERE p.category='Laptops' AND d.year=2025 AND d.quarter=4
GROUP BY p.product_id ORDER BY revenue DESC LIMIT 1
Guardrails — model SQL is untrusted: read-only connection · allow-list tables/columns · bind values
as parameters · add a LIMIT · validate it parses, else fall back.

Pitfalls that hold up
Constrain the schema. Tell the model the exact field names, types, and
allowed operators — don't let it invent "date" when the field is year.
Validate the filter. The output is untrusted JSON (Lecture 2). Reject unknown
keys before you run it.
Empty filter is fine. If the question has no hard constraint, fall back to plain
semantic search.
temperature = 0. Query construction is extraction — it should be repeatable.
Never build SQL by string concatenation. Emit a structured filter, then
translate it safely (parameterised query).

The model emits a filter using an operator your matcher does not
recognize (one it was never built to handle). To be safe ("fail closed"
— reject when unsure), how should the matcher treat a document
under this unknown operator?
Treat it as NO match and keep the document out — never let an operator you don't understand quietly
pass everything through ✓
Treat it as a match for every document, since the operator is unknown anyway
Match only documents whose year equals the given value
Ignore the whole query and return all documents unfiltered

In HW3 your Mini-RAG over course PDFs returns a 2024 slide for
the question "what did the WEEK-3 slides say about embeddings?".
Per this lecture, the cleanest fix is to:
Add a metadata filter on source/week and construct it from the question (pre-filter, then rank) ✓
Raise k so more chunks come back and hope week-3 is among them
Lower the temperature of the answer model
Re-embed all PDFs with a bigger embedding model

Recap & what's next
You can now
Say why semantic search misses
hard constraints
Build an LLM query constructor
(semantic + filter)
Apply a metadata filter to a retriever
Route a question to the right source
Next lecture
## Lecture 10
Agent & Tool Calling — let the model
decide which function to call, with
what arguments, and act on the
result.
This combines Lecture 2 (structured output) with Lectures 5–6 (retrieval) and opens the agentic half.
Tie-in: HW5 (Query Construction).
▶ Hands-on: SQL companion notebook (Colab) → colab.research.google.com/github/Nat-D/kmitl-llm-
notebooks/blob/main/llm-l9-sql-star-schema.ipynb

