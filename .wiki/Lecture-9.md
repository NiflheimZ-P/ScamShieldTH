

KMITL CoursesCoursesGetting StartedMy EnrollmentsMy ProgressProfile
v b203f35
Siwaphat · student
Sign out
Lecture 9: Structured retrieval / query
construction
Turning questions into precise queries.
## ▶ Slides
## ⤓ PDF
## Lecture 9 — Structured Retrieval / Query Construction
 This session is online — Google Meet. Tuesday, September 1 · 9:00 am – 12:00 pm (Asia/Bangkok). Join
the video call —
meet.google.com/mgy-rdkx-xyv
. Or dial in:  (US) +1 512-887-3072 , PIN:     497 145 901 #.
Goal of this lecture: understand why pure semantic search fails on questions with hard constraints, and learn
to use an LLM to turn a natural-language question into a structured query — a semantic part plus a metadata
filter — then route that question to the right source. By the end you should be able to build a metadata-
filtered retriever and translate an English question into a structured query your code can execute.
▶ Hands-on (Colab): Open the SQL companion notebook — the SQL you need for query construction (filter,
aggregate, join) and the star schema that makes analytics join → filter → aggregate, ending in natural-
language → SQL.
sqlite3
## +
pandas
, no setup.
This lecture sits at a seam in the course. It combines Lecture 2 (getting strict, schema-valid JSON out of a model)
with Lectures 5–6 (embeddings, vector storage, and RAG), and it opens the agentic half of the course: once the
model is choosing how to search — building filters, picking sources — it is one short step from choosing which tool
to call (Lecture 10).
## 
## 
1.LLM and prompt
engineering
## ▦
2.Structured Output and
## JSON
## ▦
3.Backend and REST API▦
4.Frontend, Reactivity and
## SSE
## ▦
5.Building a vector storage▦
6.Retrieval Augmented
## Generation
## ▦
7.Revision 1▦
8.Evaluate RAG, post-
processing & hybrid
search
## ▦
9.Structured retrieval /
query construction
## ▦
10.Agent and Tool calling▦
11.Agentic RAG and SQL-
based RAG
## ▦
12.Agentic web search and
web automation
## ▦
13.Agentic code execution
and coding assistant
## ▦
14.Skill and Model Context▦

- Where pure semantic search runs out
In Lectures 5–7 you built a retriever around similarity. You embed the question, embed every document, and return
the documents whose vectors are closest by cosine similarity. This is wonderful for fuzzy meaning — "papers about
making images from noise" finds the diffusion papers even though they never use that phrase.
But many real questions carry hard constraints that similarity cannot enforce:
"diffusion papers published after 2020 by Ho"
"refund emails from last week tagged URGENT"
"functions in the auth module longer than 50 lines"
"After 2020", "last week", "longer than 50 lines" are not vibes — they are exact predicates over metadata. Cosine
similarity has no notion of them. Ask a vector store for "papers after 2020" and it will happily rank a similar 2018
survey above a less-similar 2021 paper, because 2018 and 2021 are not in the embedding; they're attached to the
document as a field.
The mental model:
Part of the questionBelongs toEnforced by
what it's about ("diffusion models")the semantic queryembeddings + similarity
the hard constraints ("year > 2020", "author = Ho")the filterexact metadata match
Semantic search answers "what is this like?". Filtering answers "does this satisfy the constraint?". You need both, and
the question almost always mixes them. Query construction is the technique that splits one into the other.
- Metadata: the part of a document that isn't text
A retrievable "document" is rarely just a blob of text. Alongside the content you store metadata — structured fields
describing it:

## {
"title": "DDPM",
"text":  "We present denoising diffusion probabilistic models ...",
## "year":  2020,
"author": "Ho",
## "tags":  ["diffusion", "vision"],
## }
You set this up at ingestion time (back in Lecture 5, when you chunked and embedded). The text gets embedded
into a vector; the other fields ride along as plain, exactly-queryable data. Good metadata to capture: dates,
authors/owners, source, document type, language, tags/categories, and any numeric attribute you might filter or
sort on.
A metadata-filtered retriever does two things at query time:
- Pre-filter the collection down to documents whose metadata satisfies the hard constraints.
- Rank the survivors by semantic similarity to the query's semantic part.
Filtering before similarity (a pre-filter) is usually what you want: similarity then ranks only the candidates that already
qualify, instead of returning similar documents you have to throw away afterward.
- Query construction: from NL to a structured query
The problem now is purely: how do we get "year > 2020, author = Ho" out of an English sentence? This is a
translation task, and an LLM is exactly the right tool — it's the same skill as Lecture 2's structured output, just
pointed at retrieval.
We ask the model to emit a small JSON object with two parts:
## {
"query": "diffusion models",

## "filter": {
## "year":   {"$gt": 2020},
"author": "Ho"
## }
## }
query
— the semantic sub-query. This is the text we embed and run through similarity. Note it has had the
constraints stripped out: we embed "diffusion models", not "diffusion models after 2020 by Ho", because the year
and author are handled exactly, not fuzzily.
filter
— a structured predicate over the metadata fields. The
## {"$gt": 2020}
operator syntax is just a small,
generic operator vocabulary for filters —
## $gt
## /
## $lt
## /
## $in
and friends — that most vector stores and
LangChain converge on, so the same shape ports across stacks.
The system prompt does the heavy lifting. It must pin down the exact schema — field names, types, and which
operators are allowed — so the model can't invent a
## "date"
field when your data calls it
year
. A couple of few-
shot examples (including a "no constraint →
## {}
" case and a tag case) make the extraction much more stable —
without them the model tends to drop the tag for a phrase like "vision work":
## SYSTEM = (
'Convert the question into a JSON object {"query": str, "filter": {...}} over '
'fields year (int), author (str), tag (str). "query" is the topic to embed with '
'constraints removed. "filter" uses ONLY keys the question constrains; '
'year may be {"$gt": N}, {"$lt": N}, or an int. Reply with ONLY the JSON object.\n'
"Examples:\n"
"Q: diffusion papers after 2020 by Ho\n"
'A: {"query": "diffusion", "filter": {"year": {"$gt": 2020}, "author": "Ho"}}\n'
"Q: vision work\n"
'A: {"query": "vision", "filter": {"tag": "vision"}}\n'
"Q: tell me about generative models\n"

'A: {"query": "generative models", "filter": {}}'
## )
Everything you learned in Lecture 2 applies: ask for JSON only, set
temperature=0
(extraction must be repeatable),
and validate the result before you trust it.
A note on JSON mode. Some providers expose a JSON mode (
response_format={"type": "json_object"}
## )
or a JSON-schema mode that forces the output to be valid JSON. Use it when you have it — but it is not
enforced on our class model (the proxy accepts the parameter and ignores it). So the real, portable
mechanism is the Lecture-2 one: prompt for JSON →
json.loads
→ validate → repair. We rely on that
below, not on provider JSON mode.
- Applying the filter — a runnable example
Here is the whole loop in pure Python: a tiny in-memory "index", an LLM that builds the structured query, a
validator that rejects hallucinated keys/operators, a hand-written matcher that applies the filter, and a tiny token-
overlap ranker standing in for embedding similarity. No vector database is needed to demonstrate the idea — the
point is the pipeline construct → filter → rank.
import json
from openai import OpenAI
client = OpenAI()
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
## SYSTEM = (
'Convert the question into a JSON object {"query": str, "filter": {...}} over '
'fields year (int), author (str), tag (str). "query" is the topic to embed with '
'constraints removed. "filter" uses ONLY keys the question constrains; '
'year may be {"$gt": N}, {"$lt": N}, or an int. Reply with ONLY the JSON object.\n'
"Examples:\n"
"Q: diffusion papers after 2020 by Ho\n"
'A: {"query": "diffusion", "filter": {"year": {"$gt": 2020}, "author": "Ho"}}\n'
"Q: vision work\n"
'A: {"query": "vision", "filter": {"tag": "vision"}}\n'
"Q: tell me about generative models\n"
'A: {"query": "generative models", "filter": {}}'
## )
ALLOWED_KEYS = {"year", "author", "tag"}
ALLOWED_OPS = {"$gt", "$lt", "$eq"}
def extract(question):
# NOTE: no response_format here -- the class proxy ignores JSON mode. We prompt
# for JSON, then parse + validate + repair ourselves (the Lecture-2 mechanism).
resp = client.chat.completions.create(
model="gemma-4-E4B-it", temperature=0,
messages=[{"role": "system", "content": SYSTEM},
{"role": "user", "content": question}],
## )
raw = resp.choices[0].message.content.strip()

if raw.startswith("```"):                       # strip ```json fences if present
raw = raw.strip("`").lstrip("json").strip()
try:
obj = json.loads(raw)
except json.JSONDecodeError:
return {"query": question, "filter": {}}    # parse failed -> plain search
return {"query": obj.get("query", question), "filter": obj.get("filter", {})}
def validate(flt):
"""Untrusted model JSON. Keep only known keys/ops; drop the rest -> {} (plain search)."""
clean = {}
for key, cond in flt.items():
if key not in ALLOWED_KEYS:
print("  reject unknown key:", key)           # a hallucinated field
continue
if isinstance(cond, dict):
ok = cond and all(
op in ALLOWED_OPS and isinstance(v, (int, str) if op == "$eq" else int)
for op, v in cond.items())
if ok:
clean[key] = cond
else:
print("  reject bad operator/value:", key, cond)
elif isinstance(cond, (str, int)):
clean[key] = cond
else:
print("  reject bad value type:", key, cond)
return clean
def matches(doc, flt):

for key, cond in flt.items():
if key == "tag":
if cond not in doc["tags"]:
return False
elif isinstance(cond, dict):
for op, v in cond.items():
if op == "$gt" and not doc[key] > v:
return False
elif op == "$lt" and not doc[key] < v:
return False
elif op == "$eq" and not doc[key] == v:   # model emits $eq for "by Ho"
return False
elif op not in ALLOWED_OPS:
return False                          # FAIL CLOSED on unknown op
elif doc.get(key) != cond:
return False
return True
def rank(docs, query):
"""Token-overlap 'semantic' score (stands in for embeddings, L5-6)."""
q = set(query.lower().split())
return sorted(docs, key=lambda d: len(q & set(d["text"].lower().split())), reverse=True)
def search(question):
sq = extract(question)
flt = validate(sq["filter"])                          # construct (+ repair)
print(f"Q: {question!r}  ->  query={sq['query']!r}  filter={flt}")
survivors = [d for d in DOCS if matches(d, flt)]      # filter (exact)
for d in rank(survivors, sq["query"]):                # rank (semantic)
print("  HIT:", d["title"], d["year"], d["author"])

for q in ["diffusion papers after 2020", "anything by Ho",
"vision work", "tell me about generative models"]:
search(q)
# ---- The validator, run against adversarial input (no model call) ----------
# The model's JSON is untrusted. These are the cases validate() must survive:
# each collapses to {} = plain search, never a crash, never a wrong match.
print("\n-- validate() vs. bad model output --")
for bad in [
{"date": {"$lt": 2019}},           # hallucinated field -> unknown key
{"year": {"$regex": 2019}},        # unsupported operator
{"year": {"$gt": "2020"}},         # right op, wrong value type (str, not int)
{"author": ["Ho", "Song"]},        # list where a scalar is expected
{"year": {"$gt": 2020}, "author": "Ho"},   # the one GOOD filter
## ]:
print(f"  in : {bad}\n  out: {validate(bad)}\n")
Run the adversarial block at the bottom too: it feeds
validate
the filters a flaky model actually produces — a
hallucinated
date
field, a
## $regex
we never allowed, a year compared against the string
## "2020"
, a list where we
expect a scalar — and watches each collapse to
## {}
(plain search) instead of crashing or silently matching the
wrong documents. Only the last, well-formed filter survives. That collapse is the safety net: an untrusted field can
never widen or corrupt your search, only fall back to semantic-only.
Three things to notice in the output:
"anything by Ho"
returns only DDPM and the GAN survey. The model emits
{"author": "Ho"}
## (sometimes
{"author": {"$eq": "Ho"}}
) — and the matcher fails closed: it handles
## $gt
## /
## $lt
## /
## $eq
and
return False
on anything else. The old matcher had a bug — an unrecognised operator fell through and the document
passed, so an unknown filter returned every document. Failing closed is the safe default for untrusted input.

"vision work"
keeps the
tag
filter thanks to the few-shot example; without it the model often drops the tag
and falls back to
## {}
## .
"tell me about generative models"
has no hard constraint, so
filter
is
## {}
and
matches
lets every
document through — the plain-search fallback.
The same
## {}
fallback also catches a hallucinated field: if the model returns
## {"date": "<2019"}
## ,
validate
rejects the unknown key
date
and returns
## {}
, so you do a plain semantic search instead of silently matching the
wrong documents (or crashing). For a stricter system you could do one repair round-trip — send the rejected keys
back to the model and ask it to fix them — but falling back to
## {}
is the simplest safe behaviour. (Note: dropping a
tag to
## {}
is usually correct, not a bug — many phrasings genuinely have no exact constraint.)
In a real system
matches
would be the vector store's native filter and
rank
would be embedding similarity to
sq["query"]
. The structure is identical: construct → filter → rank.
- Self-querying retrievers
The pattern in section 4 is common enough that frameworks package it. LangChain calls it the
SelfQueryRetriever
. You give it:
a one-line description of the documents ("Academic papers on machine learning"), and
a list of metadata field descriptions — for each field, its name, type, and what it means
## (
AttributeInfo(name="year", type="integer", description="Year the paper was published")
## ).
From that, it builds the same system prompt we wrote by hand, asks the LLM to emit a structured query, parses it
into the framework's filter objects, and runs the search against the underlying vector store — all from one
retriever.invoke("...")
call. It is exactly the loop above, generalised and wired to real stores.
You do not need the framework to get the benefit. The value is conceptual: describe your schema to the model, get a
structured query back, apply it exactly. Knowing how to build it by hand means you can debug it, constrain it, and
drop it into any stack — including the FastAPI backend you built in Lecture 3.

- Filtering in a real store (pgvector and friends)
The toy filters a Python list; production pushes the filter into the store so it runs next to the vector search.
With pgvector (Postgres), you store the embedding in a
vector
column and the metadata as ordinary columns (or
a
## JSONB
blob). A filtered similarity search is then one SQL statement:
SELECT title, year, author
FROM papers
WHERE year > 2020 AND author = 'Ho'      -- the metadata filter (exact)
ORDER BY embedding <=> :query_embedding  -- similarity (the <=> distance operator)
## LIMIT 5;
## The
## WHERE
clause is the structured filter you constructed; the
## ORDER BY ... <=>
is the semantic ranking. Your
query constructor's job is to produce a safe representation of that
## WHERE
clause — never by string-concatenating
model output into SQL (an injection hole), but by emitting a structured filter that your code translates into a
parameterised query.
Dedicated vector databases work the same way under a different surface: Qdrant, Weaviate, Pinecone, and Milvus
all accept a
filter
over payload/metadata fields alongside the nearest-neighbour search, and apply it as a pre-
filter so the ANN index only considers qualifying points.
6.1 From the
filter
dict to a parameterised query
"Never string-concatenate model output into SQL" has a concrete shape. Your validated
filter
is a small, known-
safe dict; turning it into SQL is a mechanical walk that puts every value behind a placeholder, so the model's output
becomes data, never code. Field names are safe because they came from
## ALLOWED_KEYS
, not from the model:
# Validated filter -> (WHERE clause, params). Values go in `params`, never in the
# SQL string -> injection-proof. Runs anywhere; we just print the result.
OPS = {"$gt": ">", "$lt": "<", "$eq": "="}

def filter_to_sql(flt):
clauses, params = [], []
for key, cond in flt.items():            # key is from ALLOWED_KEYS -> trusted
if key == "tag":
clauses.append("%s = ANY(tags)")  # tag membership (Postgres array)
params.append(cond)
elif isinstance(cond, dict):
for op, v in cond.items():
clauses.append(f"{key} {OPS[op]} %s")   # op is from ALLOWED_OPS
params.append(v)
else:
clauses.append(f"{key} = %s")
params.append(cond)
where = " AND ".join(clauses) if clauses else "TRUE"   # empty filter -> match all
return where, params
for flt in [{"year": {"$gt": 2020}, "author": "Ho"}, {"tag": "vision"}, {}]:
where, params = filter_to_sql(flt)
print(flt, "->", where, "| args:", params)
The values (
## 2020
## ,
"Ho"
## ,
## "vision"
) land in
args
, handed to the driver separately as
## %s
parameters — so even if
the model emitted
author = "Ho'; DROP TABLE papers;--"
, it would be matched as a literal author name, not
executed. This is the safe bridge between §4's structured filter and the
## WHERE
clause above, and it's exactly the step
you build for HW5 when you point the constructor at your real store.
- When the source is a database: SQL and the star schema
Everything so far pointed the constructed query at a vector store: a semantic string plus a metadata
filter
## . But
many of the hardest questions — "how much", "how many", "which is the top" — aren't about meaning at all; they're

about rows and numbers that live in a relational database. There the structured query the LLM emits is SQL, and
the same three moves reappear under new names: filter (
## WHERE
), aggregate (
## GROUP BY
), and join.
We'll work over a small but realistic retail warehouse — the same schema as the companion notebook, so you can
run every query there:
fact_sales(sale_id, date_id, product_id, customer_id, units, discount, revenue)
dim_product(product_id, product, category, brand, unit_price)
dim_customer(customer_id, customer, region, segment)
dim_date(date_id, date, year, quarter, month, weekday)
## 7.1 Filter —
## WHERE
## WHERE
keeps only the rows that match a condition. This is the SQL form of the metadata filter from §3 — the hard
constraints in a question, made exact:
-- "sales of 3 or more units"
SELECT sale_id, product_id, units, revenue FROM fact_sales WHERE units >= 3;
-- ranges, sets, text patterns, combined with AND / OR
SELECT product, category, brand, unit_price FROM dim_product
WHERE category IN ('Phones', 'Audio')
AND (brand = 'Nova' OR unit_price < 100);
The everyday operators:
## = <> < > <= >=
## ,
BETWEEN a AND b
## ,
## IN (...)
## ,
LIKE '%pattern%'
## ,
## IS NULL
, combined
with
## AND
## /
## OR
## /
## NOT
. Notice these are the same predicates as the
## $gt
## /
## $lt
## /
## $in
filter vocabulary — SQL just
spells them out in words.
## 7.2 Aggregate —
## GROUP BY

Aggregation collapses many rows into a summary —
## COUNT
## ,
## SUM
## ,
## AVG
## ,
## MIN
## ,
## MAX
— and
## GROUP BY
computes
one summary per group. This answers the "how much / how many" questions similarity search cannot:
-- one number over the whole table
SELECT COUNT(*) AS sales, SUM(revenue) AS total, AVG(revenue) AS avg_sale
FROM fact_sales;
-- a number PER GROUP, biggest first, top 5 only
SELECT product_id, COUNT(*) AS sales, SUM(revenue) AS revenue
FROM fact_sales
GROUP BY product_id
ORDER BY revenue DESC
LIMIT 5;                         -- ORDER BY + LIMIT = "top-N"
-- HAVING filters the GROUPS (WHERE filters rows, HAVING filters aggregates)
SELECT product_id, SUM(revenue) AS revenue
FROM fact_sales GROUP BY product_id
HAVING SUM(revenue) > 400000;
The one distinction students trip on: *
## WHERE
filters rows before grouping;
## HAVING
filters groups after. "Sales over
$100" is
## WHERE
; "products whose total* revenue tops $400k" is
## HAVING
## .
7.3 Join — bring in the descriptive columns
fact_sales
stores only
product_id
, not the category. To group by category we join the fact table to
dim_product
on the shared key, then filter and aggregate on the words, not the ids:
-- revenue per CATEGORY = join fact -> product, then group
SELECT p.category, COUNT(*) AS sales, SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_product p ON p.product_id = f.product_id

GROUP BY p.category
ORDER BY revenue DESC;
JOIN ... ON key
matches each fact row to its dimension row. The schema is shaped so this join is always fact →
dimension on an id — one hop, no chains.
7.4 The data warehouse & the star schema
A data warehouse is a database shaped for analytics — reading and summarizing history — rather than for running
the live app. The dominant design is the star schema:
dim_date          dim_customer
## \                 /
## \               /
+--  fact_sales  --+     <- the FACT: one row per event,
/               \           numeric measures + id keys
## /                 \
dim_product         (more dims...) <- DIMENSIONS: who / what / when / where
The fact table is long and numeric: one row per event (a sale), holding the measurements (
units
## ,
discount
## ,
revenue
) plus a foreign key to each dimension. Millions of rows.
Each dimension table is short and descriptive: the context you slice by (
category
## ,
region
## ,
month
## ,
segment
## )
— the who / what / when / where.
The payoff is a single, blunt idea: every analytics question is the same three moves — join → filter → aggregate
— and the joins are always fact → dim on a key.
- JOIN the fact to the dimension(s) you want to slice by,
- WHERE to keep the slice you care about,
- GROUP BY + an aggregate to summarize.

Once you see it, business questions become mechanical. A few realistic use cases — read each as join → filter →
aggregate:
-- revenue by category, per quarter, for Business customers in the North, 2025
SELECT d.quarter, p.category, SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_product  p ON p.product_id  = f.product_id
JOIN dim_customer c ON c.customer_id = f.customer_id
JOIN dim_date     d ON d.date_id     = f.date_id
WHERE d.year = 2025 AND c.region = 'North' AND c.segment = 'Business'
GROUP BY d.quarter, p.category
ORDER BY d.quarter, revenue DESC;
-- top 5 customers by spend in the East region
SELECT c.customer, SUM(f.revenue) AS spend
FROM fact_sales f JOIN dim_customer c ON c.customer_id = f.customer_id
WHERE c.region = 'East'
GROUP BY c.customer_id ORDER BY spend DESC LIMIT 5;
-- monthly revenue trend for the Audio category in 2025
SELECT d.month, SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_product p ON p.product_id = f.product_id
JOIN dim_date    d ON d.date_id    = f.date_id
WHERE p.category = 'Audio' AND d.year = 2025
GROUP BY d.month ORDER BY d.month;
-- does discounting move volume? avg units & revenue by discount level
SELECT f.discount, COUNT(*) AS sales, AVG(f.units) AS avg_units, SUM(f.revenue) AS revenue
FROM fact_sales f
GROUP BY f.discount ORDER BY f.discount;

The shape never really changes: pick the dimensions to join, the slice to
## WHERE
, the measure to
## GROUP BY
## +
aggregate. That predictability is the whole point of the star schema.
7.5 Query construction over the star schema
Now tie it back to the lecture. Query construction here means: the LLM reads an English question and emits the
SQL that answers it over this schema. Because the schema is a star, the model only ever decides three things —
which dimensions to join, what to filter, what to group and aggregate — and the joins are always
fact → dim
on a key. That narrow, predictable target is exactly what makes text-to-SQL reliable; a tangle of chained tables is
what makes it hallucinate.
You give the model the schema and ask for SQL only:
## SCHEMA = """
fact_sales(sale_id, date_id, product_id, customer_id, units, discount, revenue)
dim_product(product_id, product, category, brand, unit_price)
dim_customer(customer_id, customer, region, segment)
dim_date(date_id, date, year, quarter, month, weekday)
Joins: fact_sales.product_id=dim_product.product_id,
## .customer_id=dim_customer.customer_id, .date_id=dim_date.date_id
## """
SYSTEM = ("You translate a question into ONE read-only SQLite SELECT over this "
"schema. Return SQL only, no prose.\n" + SCHEMA)
A couple of question → SQL pairs the model should produce:
-- "How many Phones did we sell in 2024?"
SELECT SUM(f.units) AS units FROM fact_sales f
JOIN dim_product p ON p.product_id = f.product_id
JOIN dim_date    d ON d.date_id    = f.date_id
WHERE p.category = 'Phones' AND d.year = 2024;

-- "Which laptop had the most revenue in Q4 2025?"
SELECT p.product, SUM(f.revenue) AS revenue FROM fact_sales f
JOIN dim_product p ON p.product_id = f.product_id
JOIN dim_date    d ON d.date_id    = f.date_id
WHERE p.category = 'Laptops' AND d.year = 2025 AND d.quarter = 4
GROUP BY p.product_id ORDER BY revenue DESC LIMIT 1;
The model's SQL is untrusted output — the exact same rule as §4's filter and §8's router. Never
execute()
a raw
model string. In production you:
run it on a read-only connection (no
## INSERT/UPDATE/DELETE/DROP
## ),
allow-list the tables/columns the model may touch and reject anything else,
add a
## LIMIT
, and pass any literal values as bound parameters (
WHERE revenue > ?
), never string-spliced —
the same injection-proofing as §6.1's parameterised
## WHERE
## ,
validate that it parses (and only then execute); otherwise fall back to a plain search or ask the user to clarify.
A structured, star-shaped schema shrinks both the attack surface and the space of queries the model can get wrong.
Same discipline as everywhere in this lecture: the model proposes a query, your code decides whether to run it.
- Routing: choosing the source before you query
So far we assumed one index. Real applications have several places an answer might live: a docs vector store, a SQL
database of orders, a web search, a calculator. Routing uses the LLM to decide where to look before constructing
the query.
It's the same trick once more — classify the question, return a label, dispatch:
## ROUTER = (
"Route the question to one source. Reply with ONLY one word: "
"DOCS (policies, how-to), SQL (orders, counts, totals), or WEB (current events)."

## )
route = client.chat.completions.create(
model="gemma-4-E4B-it", temperature=0,
messages=[{"role": "system", "content": ROUTER},
{"role": "user", "content": "How many orders shipped today?"}],
## ).choices[0].message.content.strip()
# -> "SQL"  → hand off to the SQL-backed retriever (Lecture 11)
"What's the refund policy?" → DOCS (semantic retrieval over the policy index).
"How many orders over $100 today?" → SQL (a structured query over a database).
"Who won the match last night?" → WEB (live search).
Routing and query construction stack: first route to a source, then construct the right query for that source (a
metadata filter for the vector store, a
## WHERE
clause for SQL, a search string for the web). When the router's choices
become callable functions and the model picks one with arguments, you've arrived at tool calling — Lecture 10.
Handle the off-schema case. The router output is untrusted too — but here it's a bare label, not JSON, so
"validate" means check it's one you recognise. A small model will occasionally answer
## "sql."
## ,
"Database"
, or a
whole sentence instead of
## SQL
. Normalise, then fall back if it's still off-schema — never dispatch on a label you
don't know:
## VALID_ROUTES = {"DOCS", "SQL", "WEB"}
def pick_route(raw):
label = raw.strip().upper().rstrip(".")          # "sql." -> "SQL"
if label not in VALID_ROUTES:                    # sentence, typo, new label...
print(f"  off-schema route {raw!r} -> default DOCS")
return "DOCS"                                # safest, most-general source
return label

for raw in ["SQL", "  docs ", "sql.", "Database", "I think this is a WEB question"]:
print(f"{raw!r:40} -> {pick_route(raw)}")
A sensible default route (often DOCS, the general knowledge base) keeps the system answering when the label is
unclear; for high-stakes actions, prefer asking the user to clarify over routing wrong. Same discipline as the filter
validator: the model requests a route, your code decides whether to trust it.
- A wider filter toolkit: richer operators, worked extractions, and combining
The vector-store sections deliberately ran on a three-operator allow-list (
## $gt
## /
## $lt
## /
## $eq
). Real questions ask for
ranges ("from 2020 onward"), membership ("by Ho or Song"), and bounded windows ("between 2019 and 2022").
This section widens the grammar to
## $gte
## /
## $lte
## /
## $in
, shows the few-shot prompt that teaches the model to use
each one, and ends with the part students always skip: actually combining the semantic string and the filter into
one ranked result. Every new operator threads through the same three places —
## ALLOWED_OPS
## ,
matches
, and the
## SYSTEM
prompt — and if you forget any one of them the capability either silently fails or fails closed.
9.1 The operator allow-list, fully specified
An operator allow-list is the contract between the model's untrusted JSON and your matcher. It is a closed set: the
validator keeps an operator only if it's on the list, and the matcher's loop ends in a
return False
for anything that
slipped through — fail closed. Here is the wider list:
OperatorMeaningValue typeExample filter
## $gt
strictly greater than
int{"year": {"$gt": 2020}}
## $gte
greater than or equal
int{"year": {"$gte": 2020}}
## $lt
strictly less than
int{"year": {"$lt": 2019}}
## $lte
less than or equal
int{"year": {"$lte": 2022}}

OperatorMeaningValue typeExample filter
## $eq
equal
int
## /
str{"author": {"$eq": "Ho"}}
## $in
member of a list
list{"author": {"$in": ["Ho", "Song"]}}
## $gt
## /
## $gte
exists precisely because of the boundary case: "after 2020" (
## $gt
, excludes 2020) and "from 2020
onward" (
## $gte
, includes 2020) are different questions, and the model can only pick the right one if the prompt
names both.
## $in
is the disjunction operator: "by Ho or Song" is
{"author": {"$in": ["Ho", "Song"]}}
, which no
single
## $eq
can express.
9.2 Few-shot design: one worked example per capability
A small model copies its few-shot examples almost literally. So the rule for extraction prompts is blunt: every
capability you want needs at least one example that exercises it. Below, each row of the prompt is annotated
with the behaviour it buys you. Notice the deliberate inclusion of the "no constraint →
## {}
" case — without it the
model invents filters for vibes-only questions:
Q: diffusion papers from 2020 onward     -> teaches $gte (boundary: includes 2020)
Q: surveys before 2019                   -> teaches $lt
Q: work by Ho or Song                    -> teaches $in (disjunction)
Q: vision work                           -> teaches tag extraction (a bare scalar)
Q: tell me about generative models       -> teaches the {} (no-constraint) fallback
The matching
## SYSTEM
prompt spells out the full grammar and pins the schema:
## SYSTEM = (
'Convert the question to JSON {"query": str, "filter": {...}} over fields '
'year (int), author (str), tag (str). "query" is the topic to embed, with '
'constraints removed. "filter" uses ONLY keys the question constrains. '

'year ops: {"$gt": N}, {"$gte": N}, {"$lt": N}, {"$lte": N}. '
'author may be "X" or {"$in": ["X","Y"]}. Reply with ONLY the JSON object.\n'
"Examples:\n"
'Q: diffusion papers from 2020 onward\n'
'A: {"query": "diffusion", "filter": {"year": {"$gte": 2020}}}\n'
'Q: surveys before 2019\n'
'A: {"query": "survey", "filter": {"year": {"$lt": 2019}}}\n'
'Q: work by Ho or Song\n'
'A: {"query": "", "filter": {"author": {"$in": ["Ho", "Song"]}}}\n'
'Q: vision work\n'
'A: {"query": "vision", "filter": {"tag": "vision"}}\n'
'Q: tell me about generative models\n'
'A: {"query": "generative models", "filter": {}}'
## )
## When
## "query"
comes back empty (the
## $in
example above), that's correct: "work by Ho or Song" has no topic to
embed — it's a pure metadata lookup. Your search function should treat an empty query as "rank arbitrarily / return
all survivors", not as an error.
9.3 The wider matcher — runnable, no model call
Here is the matcher extended to the full operator set, run over the same hardcoded records. It is pure Python, so it
always runs — no proxy, no network — and it's the piece you'd hand to a vector store as its native filter in
production. The closing
return False
is the fail-closed guarantee: an operator that isn't handled rejects the record
rather than letting it through.
ALLOWED_OPS = {"$gt", "$gte", "$lt", "$lte", "$eq", "$in"}
## RECORDS = [
{"title": "DDPM",            "year": 2020, "author": "Ho",      "tags": ["diffusion", "vision"]},
{"title": "Latent Diffusion","year": 2022, "author": "Rombach", "tags": ["diffusion"]},

{"title": "GAN survey",      "year": 2018, "author": "Ho",      "tags": ["gan", "vision"]},
{"title": "Score-based SDE", "year": 2021, "author": "Song",    "tags": ["diffusion"]},
## ]
def matches(rec, flt):
"""Apply a validated metadata filter to one record. Fails CLOSED on any op
not in ALLOWED_OPS (returns False rather than letting the record through)."""
for key, cond in flt.items():
if key == "tag":                                  # tag = list-membership on tags
if cond not in rec["tags"]:
return False
elif isinstance(cond, dict):                      # operator form
for op, v in cond.items():
if op not in ALLOWED_OPS:
return False                          # FAIL CLOSED on unknown op
val = rec.get(key)
if op == "$gt"  and not val >  v: return False
if op == "$gte" and not val >= v: return False
if op == "$lt"  and not val <  v: return False
if op == "$lte" and not val <= v: return False
if op == "$eq"  and not val == v: return False
if op == "$in"  and val not in v: return False
elif rec.get(key) != cond:                        # bare scalar = equality
return False
return True
tests = [
("from 2020 onward",   {"year": {"$gte": 2020}}),
("strictly after 2020",{"year": {"$gt": 2020}}),
("2019..2022 window",  {"year": {"$gte": 2019, "$lte": 2022}}),

("by Ho or Song",      {"author": {"$in": ["Ho", "Song"]}}),
("hallucinated op",    {"year": {"$between": [2019, 2022]}}),  # not allowed -> all out
## ]
for label, flt in tests:
hits = [r["title"] for r in RECORDS if matches(r, flt)]
print(f"{label:22} {flt}\n  -> {hits}")
Read the output against the boundary:
## $gte 2020
keeps DDPM (2020),
## $gt 2020
drops it. The
## 2019..2022
filter
shows that two operators on the same key AND together — a record must satisfy both to survive, giving a bounded
window. The last row's
## $between
is not on the allow-list, so the matcher rejects every record — the unknown
operator fails closed instead of silently matching all four.
9.4 Combining: the semantic string AND the filter
The whole point of query construction is that you keep both halves. The filter narrows which records are eligible
(exact, boolean); the semantic string ranks the survivors (fuzzy, ordered). Skipping either one loses information: filter
alone gives you an unordered pile, semantic alone ignores the hard constraint. Here is the combine step, again pure
## Python:
DOCS = [dict(r, text=t) for r, t in zip(RECORDS, [
"denoising diffusion probabilistic models for image generation",
"high resolution image synthesis with latent diffusion models",
"a survey of generative adversarial networks for vision",
"score-based generative modeling through stochastic differential equations",
## ])]
def rank(docs, query):
q = set(query.lower().split())                        # stand-in for embedding sim
return sorted(docs, key=lambda d: len(q & set(d["text"].lower().split())), reverse=True)

def search(query, flt):
survivors = [d for d in DOCS if matches(d, flt)]      # 1. filter (exact)
ranked = rank(survivors, query) if query else survivors  # 2. rank (semantic)
print(f"query={query!r}  filter={flt}")
for d in ranked:
print("  HIT:", d["title"], d["year"], d["author"])
# "high resolution diffusion, 2020 onward" -> semantic + a $gte filter, COMBINED
search("high resolution diffusion image synthesis", {"year": {"$gte": 2020}})
# pure metadata lookup: empty query, only the filter ranks (insertion order)
search("", {"author": {"$in": ["Ho", "Song"]}})
The first call shows the combination clearly: the
## $gte
filter throws out the 2018 GAN survey before ranking, then
the semantic score floats Latent Diffusion (the "high resolution ... synthesis" match) to the top over DDPM and
Score-based SDE. That ordering is impossible with the filter alone and wrong with the semantic score alone (which
would happily rank the 2018 survey). The construct → filter → rank spine is the deliverable.
9.5 Symptom → fix
When a query constructor misbehaves, the cause is almost always one of a short list. This is the table to keep next to
your debugger:
SymptomLikely causeFix
Filter returns every
record
Unknown operator fell through the
matcher
End the op loop in
return False
— fail
closed
Filter returns nothing
Value-type mismatch (
## {"$gt":
## "2020"}
vs
int
## )
Validate types; reject str-where-int →
## {}

SymptomLikely causeFix
Model invents a
## "date"
field
Schema not pinned in the promptName exact field names + types in
## SYSTEM
"2020 onward" excludes
## 2020
Model used
## $gt
, not
## $gte
Add a
## $gte
few-shot example; describe
the boundary
"Ho or Song" only
matches Ho
## No
## $in
example; model dropped
one author
Add an
## $in
disjunction example to the
prompt
Tag silently dropped to
## {}
No tag few-shot; weak signal
Add a
tag
example (or accept
## {}
if truly
unconstrained)
Constraints leak into
## "query"
Prompt didn't say "remove
constraints"
## Instruct:
## "query"
is the topic with
constraints removed
json.loads
raises
Model wrapped output in ```

## `
json
``` fences
Strip fences, then parse; on failure fall back
to
## {}
The through-line: most fixes live in the prompt (teach the capability with an example) or in validation (fail closed,
fall back to
## {}
). The matcher should be boring and total.
Key terms
Metadata — structured fields attached to a document (year, author, tags, source) that are queried exactly, not by
similarity.
Query construction — using an LLM to translate a natural-language question into a structured query (a
semantic part + a metadata filter).
Structured / metadata filter — an exact predicate over metadata, often in a small operator vocabulary
## (
## {"year": {"$gt": 2020}}
## ).

Self-querying retriever — a component (e.g. LangChain's
SelfQueryRetriever
) that does query construction
for you from a described schema.
Pre-filter — applying the metadata filter before the similarity search, so ranking only considers qualifying
documents.
Routing — using the LLM to pick which index/source/tool a question should go to before building its query.
Operator allow-list — the closed set of operators (
## $gt
## ,
## $gte
## ,
## $lt
## ,
## $lte
## ,
## $eq
## ,
## $in
) the matcher will
honour; anything outside it fails closed.
Fail closed — when an untrusted operator/key/type is unrecognised, reject the record (or drop the clause to
## {}
) rather than letting it pass — the safe default for adversarial input.
Combine step — applying the metadata filter to select survivors, then ranking those survivors by the semantic
query — keeping both halves of the structured query rather than collapsing to one.
## WHERE
— the SQL clause that filters rows by a condition — the exact, hard-constraint counterpart of the
metadata filter.
## Aggregate /
## GROUP BY
— collapsing many rows into a summary (
## COUNT
## ,
## SUM
## ,
## AVG
## );
## GROUP BY
computes
one summary per group (
## HAVING
then filters groups).
## JOIN
— matching a fact row to a dimension row on a shared key, so you can slice and aggregate by descriptive
columns (category, region, month).
Fact table — the long, numeric table in a warehouse: one row per event, with measures (units, revenue) plus a
foreign key to each dimension.
Dimension table — a short, descriptive table (who / what / when / where) you join to and slice by
## (
dim_product
## ,
dim_customer
## ,
dim_date
## ).
Star schema — one fact table surrounded by dimensions, so every analytics question is the same shape: join →
filter → aggregate, joins always fact → dim on a key — the structure that makes LLM text-to-SQL reliable.
## Practice

- Run the section-4 example. Then try the questions "papers before 2019", "anything by Ho", and "vision work" —
inspect the
filter
the model produces for each, and confirm the matches are correct. Verify that "anything by
Ho" returns only Ho's documents (the matcher must handle
## $eq
and fail closed).
- Break the validator on purpose. Call
validate({"date": "<2019"})
and
validate({"year": {"$regex":
## 2019}})
directly and confirm each is rejected and returns
## {}
(plain search). Then make
matches
raise on an
unknown operator instead of returning
## False
, and see why failing closed is the safer default.
- Add a
## $gte
## /
## $lte
operator (and update
## ALLOWED_OPS
## ,
matches
, and the
## SYSTEM
prompt), then ask "papers
from 2020 onward". Does DDPM (2020) now match? Notice how the system prompt must describe each new
capability or the model won't use it.
- Write the router from section 8 and test it on ten mixed questions. How often does it pick the right source? Add
the ambiguous-question fallback (default route or ask-to-clarify) and confirm an off-schema label can't crash the
dispatch.
- Tie-in — HW5 (Query Construction): give each chunk in your HW3 RAG metadata for its source PDF and page,
then add a query constructor so a question like "what does the week-3 slides say about X" filters to that source
before retrieving.
- Run the §9.3 matcher. Predict the hits for each test before running, then run it. Pay attention to the boundary:
which records survive
## $gte 2020
versus
## $gt 2020
? Then add a
## $ne
("not equal") operator to
## ALLOWED_OPS
and
matches
, and write a filter for "diffusion work not by Ho".
- Combine, then break the combine. Run §9.4's first
search(...)
and confirm Latent Diffusion ranks first. Now
delete the
matches
filter (rank all
## DOCS
) and re-run — which non-qualifying document creeps back into the
results, and why is that the bug §9.4 is preventing?
- SQL over the star schema. Open the companion notebook and write, for the retail warehouse, "revenue by
category
for customers in the
## South
, per
year
" — count the joins (which dimensions?), the
## WHERE
, and the
## GROUP BY
. Then write the
## SYSTEM
prompt you'd send an LLM to produce it, and name the guardrail that stops
the model's SQL from dropping a table.
## Answers

## 1.
## $gte 2020
keeps DDPM (2020), Latent Diffusion (2022), Score-based SDE (2021) — three records;
## $gt 2020
drops DDPM, leaving two. For
## $ne
: add
## "$ne"
to
## ALLOWED_OPS
and the line
if op == "$ne" and not val !=
v: return False
; the filter is
{"tag": "diffusion", "author": {"$ne": "Ho"}}
(Latent Diffusion and Score-
based SDE — DDPM is excluded because its author is Ho).
- With the filter removed, the 2018 GAN survey reappears: its text ("a survey of generative adversarial networks
for vision") shares no strong tokens with the query, but with nothing filtering it out it sits in the ranked pile and
can outrank a low-overlap diffusion paper. The
## $gte 2020
pre-filter is exactly what keeps a constraint-violating-
but-similar document out of the results.
Further reading
LangChain — Self-querying retriever
LangChain — How to do "query construction"
pgvector — Filtering with vector search
## Qdrant — Filtering
Query and projection operators — one reference for the
## $gt
## /
## $gte
## /
## $in
operator vocabulary
SQLite — SELECT and The star schema —
## WHERE
## /
## GROUP BY
## /
## JOIN
and the fact-plus-dimensions warehouse
design
Pinecone — Metadata filtering (the same operator grammar over a hosted vector store)