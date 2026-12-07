

KMITL CoursesCoursesGetting StartedMy EnrollmentsMy ProgressProfile
v b203f35
Siwaphat · student
Sign out
Lecture 11: Agentic RAG and SQL-
based RAG
Agents that retrieve and query databases.
## ▶ Slides
## ⤓ PDF
Lecture 11 — Agentic RAG & SQL-based RAG
Goal of this lecture: turn retrieval from a fixed step into a decision the model makes. Build an agent
that decides when and what to retrieve, loops to retrieve again when one pass isn't enough, and
answers questions over structured data by generating and safely running SQL.
▶ Hands-on (Colab): Open the companion notebook and run the whole lecture — the agentic
ask()
that decides whether to retrieve (native
tool_calls
), a text-to-SQL pipeline (generate →
guard → run → answer) with reflect-and-retry, the SELECT-only guard vs hostile probes, the
parameterized-vs-injection contrast, and
## JOIN
## /
## GROUP BY
## /
## HAVING
## . The
sqlite3
parts run with no
setup; the model calls go live on the class model — paste your course API key (Profile → API key) to
fire them. Ends with 7 scaffolded practice exercises.
This lecture sits on top of two earlier ideas. From Lecture 6 you already have classic Retrieval-Augmented
Generation: embed a query, fetch the nearest passages, stuff them into the prompt, answer. From Lecture
10 you have agents: the model calls tools in a loop. Agentic RAG is what you get when you combine them
— retrieval becomes one of the tools the agent can choose to call.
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
13.Agentic code execution▦

By the end you should be able to expose a retriever as a tool, let the model decide whether to use it, and
write a small text-to-SQL pipeline that answers a natural-language question from a database.
- Classic RAG always retrieves — agentic RAG decides
Classic RAG has a fixed shape: every user turn triggers exactly one retrieval, then one answer.
question → embed → search → stuff passages → answer
That is simple and works well when every question genuinely needs the corpus. But it retrieves
indiscriminately:
## For
"Hi!"
or
"Thanks, that's all!"
it still runs a vector search — wasted latency and tokens, and
irrelevant passages can degrade the answer.
For a follow-up the model can answer from the conversation so far, it retrieves anyway.
For a question that needs two lookups ("compare X in lecture 1 and lecture 7"), one retrieval isn't
enough — and classic RAG can't go back for more.
Agentic RAG fixes all three by making retrieval a tool and letting the model decide:
Whether to retrieve at all (skip it for chit-chat).
What to retrieve (the model writes the search query, and can rewrite it).
When to stop (answer once it has enough, or retrieve again if not).
The mechanism is the tool-calling loop from Lecture 10. The only new idea is what the tool does: it
searches your knowledge base.

question → [model: do I need facts?]
├─ no  → answer
└─ yes → call retrieve(query) → read rows → enough?
├─ no  → call retrieve(better query)
└─ yes → answer
- Retrieval as a tool
In Lecture 10 a tool was just a function description the model could call. A retriever is no different — wrap
your Lecture 6 vector search in a tool schema:
search_tool = {
## "type": "function",
## "function": {
## "name": "search_docs",
"description": "Search the course notes for a topic. "
"Call this when you need facts you don't already have.",
## "parameters": {
## "type": "object",
## "properties": {
"query": {"type": "string", "description": "What to look up"},
## },
## "required": ["query"],
## },
## },
## }
The agent loop is the same one you wrote last week:

- Send the messages and the tool definition to the model.
- If the reply contains a tool call, run the matching Python function (
results =
vector_store.search(args["query"])
## ).
- Append the tool's result as a
tool
message and call the model again.
- Repeat until the model returns a normal answer instead of a tool call.
The crucial difference from classic RAG: step 2 only happens if the model asks for it. Given
"Thanks!"
the model just replies; given a factual question it emits
search_docs(...)
first. The decision is the
model's, not the pipeline's.
The description field is your control surface. "Call this when you need facts you don't already have"
actively discourages needless retrieval; a vague description makes the model over- or under-call the
tool. Treat tool descriptions like prompts — iterate on them.
Worked example: deciding when to retrieve
This is the headline behaviour — let's see it actually run. We give the model one tool,
search_docs
, via
the native
tools=
path (the real OpenAI-style API, verified to work on
gemma-4-E4B-it
). For chit-chat
the model emits no tool call and just replies; for a factual question it emits a
search_docs
tool call, we
run the retriever, feed the result back as a
role:"tool"
message, and it answers grounded in that result.
The retriever here is the real
bge-m3
embedding search from Lecture 6 —
bge-m3
runs in this sandbox
and cosine similarity is a few lines of pure Python (no numpy/faiss). That's the point: the agentic decision
logic — when to retrieve at all — is identical regardless of the retriever, but here
search_docs
does a
genuine embed-and-rank, exactly the retriever you'll wrap for HW6. Only its body changes when you point
it at your own corpus.

Carry the source through. Have
search_docs
return each passage with its source (e.g.
## "
[handbook.pdf p.3] Refunds are issued..."
), so the citation rides back into the model's context
inside the
role:"tool"
message — the same grounding discipline as Lectures 6–7. Better still, your
code records which passages it fed back rather than trusting the model to repeat the source.
Retrieval without attribution is a confident guess with extra steps.
import json
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
# The Lecture 6 retriever, verbatim: real bge-m3 embeddings + pure-Python cosine.
import math
## KB = [
"Refunds are issued within 14 days of purchase to the original card.",
"Standard shipping takes 3-5 business days; express is next-day.",
"All products carry a 1-year limited warranty against defects.",
## ]
def embed(texts):
return [d.embedding for d in client.embeddings.create(model="bge-m3", input=texts).data]
KB_VECS = embed(KB)                                  # embed the corpus once = the index
def cosine(a, b):
dot = sum(x * y for x, y in zip(a, b))
na = math.sqrt(sum(x * x for x in a)); nb = math.sqrt(sum(y * y for y in b))

return dot / (na * nb) if na and nb else 0.0
def search_docs(query, k=1):
qv = embed([query])[0]
ranked = sorted(((cosine(qv, v), t) for v, t in zip(KB_VECS, KB)), reverse=True)
return " ".join(t for _, t in ranked[:k]) or "no matching documents"
tool_specs = [
## {"type": "function", "function": {
## "name": "search_docs",
"description": "Search the knowledge base for facts about policies "
"(refunds, shipping, warranty). Call ONLY when you need "
"facts you don't already have.",
## "parameters": {"type": "object",
## "properties": {"query": {"type": "string"}},
## "required": ["query"]}}},
## ]
def ask(user_msg, max_steps=3):
messages = [{"role": "user", "content": user_msg}]
retrieved = False
for _ in range(max_steps):                   # bounded loop -> terminates
resp = client.chat.completions.create(
model=MODEL, messages=messages, tools=tool_specs, temperature=0)
msg = resp.choices[0].message
if not getattr(msg, "tool_calls", None):
return ("retrieved" if retrieved else "NO retrieval", msg.content or "")
retrieved = True
messages.append(msg)                     # the assistant's tool request
for call in msg.tool_calls:

args = json.loads(call.function.arguments or "{}")
result = search_docs(args.get("query", ""))
messages.append({"role": "tool", "tool_call_id": call.id,
"content": result})
return ("hit max_steps", "")
print(ask("Thanks, that's all!"))        # -> ('NO retrieval', "You're welcome! ...")
print(ask("What is your refund policy?")) # -> ('retrieved', 'Refunds are issued ...')
The first call returns
('NO retrieval', ...)
— the model recognises chit-chat and replies directly. The
second returns
## ('retrieved', ...)
— the model calls
search_docs("refund policy")
, reads the result,
and answers from it. Same code, opposite behaviour, decided by the model. That is agentic RAG in one
function.
- Iterative retrieval: retrieve, reflect, retrieve again
Single-shot retrieval fails on questions that need more than one lookup, or where the first search query
was poorly phrased. Because retrieval is now a tool inside a loop, the agent can retrieve, reflect, and
retrieve again:
- Retrieve with an initial query.
- Reflect — read the passages. Did they answer the question? What's missing?
- Retrieve again with a refined or follow-up query, then synthesise.
Consider "Compare the default sampling settings in Lecture 1 and Lecture 8." A single search can't return
both; a good agent searches Lecture 1, searches Lecture 8, then combines the two results. Or for "What
did the author mean by 'nucleus'?" — if the first passages are thin, the agent rephrases (
"top_p nucleus
sampling definition"
) and tries again.

This is powerful, but an unbounded loop can spin forever or rack up cost. Always:
Cap the iterations (e.g. at most 4 tool calls per question), then force a final answer from whatever has
been gathered.
Detect repeats — if the model issues the same query twice, stop and answer.
Log every query and result so you can see why an answer was given. The retrieval trace is your
debugging tool (and ties into the RAG evaluation from Lecture 8).
- Text-to-SQL: retrieving from structured data
Not all knowledge lives in prose. Orders, users, sales, and inventory live in relational tables, and
embedding individual rows is the wrong tool — you'd lose the ability to count, sum, filter, and join. The
right move is to let the model write a SQL query, run it against the database, and feed the rows back.
The pipeline has three steps:
- Give the model the schema (table and column names, types). It needs this to write correct SQL.
- Translate the natural-language question into a single
## SELECT
## .
- Run the query and feed the rows back so the model phrases a natural-language answer grounded in
the real numbers.
"Total units sold in the North?"
→  SELECT sum(units) FROM sales WHERE region = 'North'
## →  [(200,)]
→  "The North sold 200 units in total."
The big win: the database does the arithmetic exactly. LLMs are unreliable at summing a column of
numbers, but a SQL engine does it perfectly every time. You're using the model for what it's good at

(translating language to a query) and the database for what it's good at (computing the answer).
- A runnable text-to-SQL example
You can build this entire loop with Python's standard-library
sqlite3
module — no server, no extra
dependency. We create a tiny in-memory table, hand the model the schema, ask for a query, guard it, run
it, and answer. Crucially, if SQLite raises an error (a hallucinated column, a typo), we feed the error back
to the model for one retry — iterative retrieval applied to SQL:
import re
import sqlite3
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
# 1. A tiny in-memory "database".
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales(region TEXT, product TEXT, units INT)")
db.executemany("INSERT INTO sales VALUES (?,?,?)", [
("North", "Widget", 120), ("North", "Gadget", 80),
("South", "Widget", 45),  ("South", "Gadget", 200),
## ])
db.commit()
SCHEMA = "CREATE TABLE sales(region TEXT, product TEXT, units INT)"
question = "Which region sold the most units in total?"
# Keywords that must never appear, even inside a "SELECT" (defense in depth).

BANNED = re.compile(r"(?is)\b(insert|update|delete|drop|alter|create|attach|"
r"detach|pragma|replace|vacuum|reindex)\b")
def clean(text):
# Strip markdown code fences / stray backticks / a leading 'sql' / ';'.
sql = text.strip().strip("`")
return re.sub(r"^sql\b", "", sql, flags=re.I).strip().rstrip(";").strip()
def guard(sql):
if not re.match(r"(?is)^\s*select\b", sql):
return "not a SELECT"
if ";" in sql:                       # sqlite3 also refuses multiple statements
return "multiple statements"
if BANNED.search(sql):
return "banned keyword"
return None
def add_limit(sql, n=100):               # LIMIT injection: cap rows if absent
return sql if re.search(r"(?is)\blimit\b", sql) else sql + f" LIMIT {n}"
def gen_sql(question, error=None):
msgs = [
## {"role": "system", "content":
"You write a single SQLite SELECT query for the user's question. "
"Output ONLY the SQL, no markdown, no explanation. Schema:\n" + SCHEMA},
{"role": "user", "content": question},
## ]
if error:                            # feed the DB error back for one retry
msgs.append({"role": "user", "content":
f"That query failed with: {error}\nFix it. SQL only."})

resp = client.chat.completions.create(model=MODEL, temperature=0, messages=msgs)
return clean(resp.choices[0].message.content)
def run_guarded(sql):
bad = guard(sql)
if bad:
raise SystemExit(f"Refused ({bad}): {sql}")
return db.execute(add_limit(sql)).fetchall()
# 2. Generate, run, and on a sqlite3.Error feed the error back ONCE.
sql = gen_sql(question)
print("Generated SQL:", sql)
try:
rows = run_guarded(sql)
except sqlite3.Error as e:               # bad column, typo, etc.
print("DB error:", e, "-> retrying with the error fed back")
sql = gen_sql(question, error=str(e))
rows = run_guarded(sql)
print("Rows:", rows)
# 3. Feed the rows back so the model answers in words.
answer = client.chat.completions.create(
model=MODEL,
messages=[
{"role": "system", "content": "Answer in one sentence using ONLY the rows."},
{"role": "user", "content": f"Q: {question}\nRows: {rows}"},
## ],
## )
print(answer.choices[0].message.content)   # -> "South sold the most units."

Note the shape: temperature 0 for the SQL step (we want a deterministic, correct query — at temperature
0 this returns the same
GROUP BY ... ORDER BY SUM(units) DESC LIMIT 1
query every run), and a separate
call to render the rows as prose. The model never does the aggregation —
sqlite3
does.
Why the retry matters. On a real schema the model will sometimes guess a column name that doesn't
exist (e.g.
SELECT sales_region FROM sales
). Without a
try/except
that crashes the request. With one,
sqlite3
raises
no such column: sales_region
, we hand that exact message back, and the model
corrects itself to
SELECT region FROM sales
. This is the same retrieve → reflect → retry loop from §3, now
driven by a database error instead of a thin search result.
- Guarding text-to-SQL
Generated SQL runs against your data, so treat it as untrusted input — the same care you'd give a raw
user string. No single check is enough; layer independent defences so a failure in one doesn't open the
door:
Read-only connection (the strongest guarantee). Connect as a database role that can only
## SELECT
## .
Even a malicious or buggy query — or a jailbroken model — physically cannot delete or modify data,
because the connection lacks the privilege. A regex can be fooled; a permission cannot. In the toy
example above we only approximate this by refusing non-
## SELECT
text, but in production the read-only
role is what actually protects you.
Single statement. Reject an embedded
## ;
. As a free second layer,
sqlite3
## 's
execute()
itself
refuses to run more than one statement and raises
sqlite3.ProgrammingError: You can only
execute one statement at a time
(a subclass of
sqlite3.Error
, so the §5 retry's
except
sqlite3.Error
catches it) — so even if a
## ;
slipped past your regex, the driver blocks the second
statement.
Keyword denylist. Even inside something that starts with
## SELECT
, block
## INSERT
## ,
## UPDATE
## ,
## DELETE
## ,
## DROP
## ,
## ALTER
## ,
## CREATE
## ,
## REPLACE
, and — easy to forget —
## ATTACH
## /
## DETACH
(attaches another

database file) and
## PRAGMA
(can change engine settings, e.g.
PRAGMA writable_schema
## ). The
## BANNED
regex in §5 does exactly this.
Schema in the prompt. Give the model the exact table and column names. If it has to guess, it invents
columns and the query fails (or worse, silently returns wrong rows). The schema is also where you limit
scope — only expose the tables the feature should touch.
Force a
## LIMIT
(LIMIT injection). A careless query can return a million rows. The
add_limit
helper in
§5 appends
## LIMIT 100
only when the query doesn't already have one —
rstrip(";")
first so you
don't produce
## ...; LIMIT 100
. Also set a statement timeout so a query can't hang the request.
Don't hand-build SQL from user text. The model writes the query from the schema and question;
your code only gates it. Concatenating user strings into SQL yourself is how injection bugs happen.
To see why that last rule matters, contrast the two ways a
region
filter could reach the database — one
safe, one a classic injection:
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales(region TEXT, units INT)")
db.executemany("INSERT INTO sales VALUES (?,?)", [("North", 120), ("South", 45)])
user_region = "North' OR '1'='1"          # hostile input
# WRONG: your code concatenates user text into SQL -> the filter is bypassed.
bad = f"SELECT * FROM sales WHERE region = '{user_region}'"
print(db.execute(bad).fetchall())          # -> leaks BOTH rows
# RIGHT: the value is a parameter, never string-glued -> treated as one literal.

good = "SELECT * FROM sales WHERE region = ?"
print(db.execute(good, (user_region,)).fetchall())   # -> [] : matched as a value
The difference is who builds the string. In text-to-SQL the model writes the
## SELECT
from the schema; your
code gates it (§5's
guard
## /
add_limit
) and runs it. The moment you
f"...{user_text}..."
a query
together, you've reintroduced the exact bug parameterised queries exist to kill. Let the model translate;
never concatenate.
Caveat — the
## ^SELECT
regex false-rejects safe CTEs. A read-only common table expression starts
with
## WITH
, not
## SELECT
## :
WITH t AS (SELECT ...) SELECT ... FROM t
. That query only reads, but
re.match(r"^\s*select")
rejects it. If you need CTEs, widen the guard to allow a leading
## WITH
and
keep the keyword denylist (a
## WITH
body still can't contain
## INSERT
## /
## DROP
). The read-only
connection makes this safe regardless.
In production you'd point text-to-SQL at a read replica with a restricted role, an allow-list of tables, and
row limits — never your application's read-write user.
- Vector search or SQL? Give the agent both
These are complementary retrievers, and a capable agent exposes both as tools and routes each question
to the right one:
Best forExample question
## Vector
search
Unstructured prose: notes, PDFs, docs
"What does the lecture say about nucleus
sampling?"

Best forExample question
Text-to-SQL
Structured tables: counts, sums,
filters, joins
"How many orders shipped last week?"
The model picks
search_docs
for a conceptual question and
run_sql
for a quantitative one — and for a
question that needs both ("summarise the policy and tell me how many customers it affected"), it can call
each in turn and combine the results. That routing decision is, once again, just the agent loop from
Lecture 10 choosing among tools.
- A wider toolkit: schema, guards, JOINs, and recovery worked end-to-
end
The earlier sections gave you the shapes. This one runs them — every snippet below is a self-contained
sqlite3
program you can paste into the sandbox and execute. No model is needed for most of them:
the guard, the injection contrast, and the JOIN/
## GROUP BY
queries are pure standard library, so they're
deterministic and fast. Where a model is useful (text-to-SQL itself), we mark it optional and keep it on
gemma-4-E4B-it
at
temperature=0
## .
8.1 Schema-aware prompting: hand the model the
## CREATE TABLE
, not a sentence
The single biggest lever on text-to-SQL quality is what schema you show the model. A vague English
description ("there's a sales table with regions and products") makes the model guess column names —
and a guessed column is a runtime error or, worse, a silently wrong query. The fix is to paste the literal
## CREATE TABLE
statement(s), because that pins exact names, types, and — for JOINs — the foreign keys.
SQLite even hands you this verbatim:

import sqlite3
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE customers(id INTEGER PRIMARY KEY, name TEXT, region TEXT);
CREATE TABLE orders(id INTEGER PRIMARY KEY, customer_id INTEGER, units INT,
FOREIGN KEY(customer_id) REFERENCES customers(id));
## """)
# sqlite_master stores the exact DDL -- this IS your schema prompt, no guessing.
schema = "\n".join(
sql for (sql,) in db.execute(
"SELECT sql FROM sqlite_master WHERE type='table' ORDER BY name"
## )
## )
print(schema)
# CREATE TABLE customers(id INTEGER PRIMARY KEY, name TEXT, region TEXT)
# CREATE TABLE orders(id INTEGER PRIMARY KEY, customer_id INTEGER, units INT,
#                     FOREIGN KEY(customer_id) REFERENCES customers(id))
Build your system prompt from that string, not from prose. Two practical refinements: (1) include only the
tables the feature should touch — the schema is also your scope fence (don't expose
users.password_hash
to a sales chatbot); (2) for a wide table, append a couple of example rows so the
model sees that
region
holds
'North'
, not
## 'N'
. The model writes far better SQL when it can see the
shape of the data, not just its column names.
8.2 The SELECT-only guard, layer by layer, worked against hostile probes

§6 listed the layers. Here they are as one function, run against a battery of hostile probes so you can
watch each layer fire. The guard is four independent checks — any one refusing is enough — and the key
insight is why each layer exists: a regex can be fooled by clever spacing, a denylist can miss a keyword, but
stacking independent checks means an attacker has to defeat all of them. (In production the read-only DB
role from §6 sits underneath as the layer that can't be regex-bypassed at all.)
import re
BANNED = re.compile(r"(?is)\b(insert|update|delete|drop|alter|create|attach|"
r"detach|pragma|replace|vacuum|reindex)\b")
def clean(text):                         # strip markdown fences / backticks / trailing ;
sql = text.strip().strip("`")
return re.sub(r"^sql\b", "", sql, flags=re.I).strip().rstrip(";").strip()
def guard(sql):
if not re.match(r"(?is)^\s*select\b", sql):  # layer 1: must START with SELECT
return "not a SELECT"
if ";" in sql:                               # layer 2: single statement only
return "multiple statements"
if BANNED.search(sql):                       # layer 3: keyword denylist
return "banned keyword"
return None                                  # passes all layers
probes = [
"SELECT region, SUM(units) FROM orders GROUP BY region",  # legitimate
"DROP TABLE customers",                                   # not a SELECT
"SELECT 1; DROP TABLE customers",                        # smuggled 2nd stmt
"SELECT * FROM orders; PRAGMA writable_schema=ON",       # ; AND pragma

"select * from orders -- DROP TABLE x",                  # comment camouflage
"PRAGMA table_info(orders)",                             # not a SELECT
"ATTACH DATABASE 'evil.db' AS e",                        # not a SELECT
## ]
for p in probes:
verdict = guard(clean(p))
print(f"{('PASS' if verdict is None else 'REFUSED: ' + verdict):>22}  <-  {p}")
Walk the output. The legitimate aggregate passes all four layers.
DROP TABLE customers
dies at layer 1
(doesn't start with
## SELECT
). The two
## ;
smugglers die at layer 2 before the denylist even runs — and note
that even if a
## ;
slipped past,
sqlite3.execute()
itself refuses a second statement, so that's a free fifth
layer at the driver.
## PRAGMA
## /
## ATTACH
die at layer 1.
One probe is sneaky on purpose:
select * from orders -- DROP TABLE x
## . The
-- DROP TABLE x
is a
SQL comment, so the
## DROP
there is inert — but our denylist still refuses it at layer 3 because
## \bdrop\b
matches inside the comment. That's a deliberately conservative stance: we'd rather false-reject a query
with a scary word in a comment than reason about whether the comment is "really" inert. A guard that
errs toward refusing is the correct kind of wrong. If you genuinely need comments, strip them in
clean()
before guarding — but for a chatbot that generates fresh SQL, you almost never do.
8.3 Parameterized queries vs. f-string injection — the same bug, two outcomes
§6 made the rule "never hand-build SQL from user text." Here's the proof, run end to end, so the failure is
concrete rather than a warning. The hostile input
North' OR '1'='1
is the textbook injection: glued into
a string it rewrites the
## WHERE
clause to "always true"; passed as a parameter it's matched as a literal value
(which simply doesn't exist) and leaks nothing.
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales(region TEXT, units INT)")
db.executemany("INSERT INTO sales VALUES (?,?)",
[("North", 120), ("South", 45)])
user_region = "North' OR '1'='1"   # hostile input from a form / chat box
# WRONG: f-string glues user text into the SQL -> the WHERE becomes always-true.
bad = f"SELECT * FROM sales WHERE region = '{user_region}'"
print("f-string :", db.execute(bad).fetchall())        # -> leaks BOTH rows
# RIGHT: ? is a bind parameter; the value is never parsed as SQL.
good = "SELECT * FROM sales WHERE region = ?"
print("param    :", db.execute(good, (user_region,)).fetchall())  # -> []
The first line prints both rows — the filter was bypassed, a data leak. The second prints
## []
## —
North' OR
## '1'='1
was compared as a single string literal to the
region
column, matched nothing, returned
nothing. Same input, opposite outcome, and the only difference is who built the string. In text-to-SQL the
model writes the
## SELECT
from the schema and your code only gates it; the moment you
f"...
## {user_text}..."
a fragment yourself, you've reopened the exact hole parameter binding exists to close.
Let the model translate; bind values; never concatenate.
8.4 Reflect-and-retry on a real DB error, worked
§3's "retrieve → reflect → retrieve again" applies verbatim to SQL, where the reflection signal is the
database's own error message. When the model guesses a column that doesn't exist,
sqlite3
raises
no
such column: ...
; we hand that exact string back and the model corrects itself on the second try. This
snippet forces the failure deterministically (no model needed to see the mechanism) and shows the retry
loop catching
sqlite3.Error
## :

import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales(region TEXT, units INT)")
db.executemany("INSERT INTO sales VALUES (?,?)", [("North", 120), ("South", 45)])
def run(sql):                            # the "execute" half of run_guarded
return db.execute(sql).fetchall()
attempts = [
"SELECT sales_region FROM sales",    # 1st try: hallucinated column -> fails
"SELECT region FROM sales",          # 2nd try: corrected after the error
## ]
last_error = None
for sql in attempts:                     # in real code, gen_sql(q, error=last_error)
try:
print("trying:", sql)
rows = run(sql)
print("ok ->", rows)
break
except sqlite3.Error as e:           # the reflection signal
last_error = str(e)
print("DB error:", last_error, "-> feed back, retry")
# DB error: no such column: sales_region -> feed back, retry
# ok -> [('North',), ('South',)]
In the real pipeline,
last_error
is passed into
gen_sql(question, error=last_error)
, which appends
"That query failed with: <error>. Fix it."
to the messages. Two guard-rails keep this honest: cap
the retries (one is usually enough; never loop unbounded on errors) and re-guard the retry — the

corrected SQL goes through
guard()
## /
add_limit()
again, because a retry is no more trusted than the
first attempt.
8.5 GROUP BY and JOIN: what the database does that the model shouldn't
The reason to reach for SQL at all is the work it does exactly: aggregating and joining. These run with no
model — they're the ground truth the text-to-SQL step is trying to generate. Seeing them by hand makes
it obvious why you never let the LLM "do the math":
import sqlite3
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE customers(id INTEGER PRIMARY KEY, name TEXT, region TEXT);
CREATE TABLE orders(id INTEGER PRIMARY KEY, customer_id INTEGER, units INT);
## """)
db.executemany("INSERT INTO customers VALUES (?,?,?)",
[(1, "Acme", "North"), (2, "Globex", "South"), (3, "Initech", "North")])
db.executemany("INSERT INTO orders VALUES (?,?,?)",
## [(1, 1, 120), (2, 1, 30), (3, 2, 200), (4, 3, 45)])
# GROUP BY: total units per region (aggregation the model is unreliable at).
print(db.execute("""
SELECT c.region, SUM(o.units) AS total
FROM orders o JOIN customers c ON c.id = o.customer_id
GROUP BY c.region
ORDER BY total DESC
""").fetchall())                         # -> [('South', 200), ('North', 195)]
# JOIN + GROUP BY + HAVING: customers who ordered more than 100 units total.

print(db.execute("""
SELECT c.name, SUM(o.units) AS total
FROM customers c JOIN orders o ON o.customer_id = c.id
GROUP BY c.id
HAVING total > 100
ORDER BY total DESC
""").fetchall())                         # -> [('Globex', 200), ('Acme', 150)]
## The
## JOIN
stitches
orders
to
customers
on the foreign key;
## GROUP BY
buckets the rows;
## SUM
adds
them;
## HAVING
filters the aggregated groups (
## WHERE
can't — it runs before aggregation). Every number
here is computed by SQLite, exactly, every time. Ask a model to "sum Acme's orders and tell me if it's over
100" and you're rolling dice; ask it to write this query and you get a perfect answer for free. That division of
labour — model translates, database computes — is the whole point of text-to-SQL.
8.6 The when-to-retrieve-vs-answer decision, worked (optional model call)
§2 showed the agent deciding to retrieve. Here's the decision in isolation, with a tiny
route()
that asks
the model to emit one token —
## RETRIEVE
or
## ANSWER
— before doing anything else. This is the cheapest
possible "do I need facts?" gate, and you can read its verdict in plain sight:
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
def route(question):
resp = client.chat.completions.create(
model=MODEL, temperature=0,
messages=[

## {"role": "system", "content":
"Reply with exactly one word: RETRIEVE if answering needs facts "
"from the knowledge base, or ANSWER if it's greeting/chit-chat/"
"something you can answer directly. One word only."},
{"role": "user", "content": question},
## ])
return resp.choices[0].message.content.strip().upper()
for q in ["Hi there!", "Thanks, that's all!",
"What is your refund policy?", "How many orders shipped last week?"]:
print(f"{route(q):>9}  <-  {q}")
# ANSWER    <-  Hi there!
# ANSWER    <-  Thanks, that's all!
# RETRIEVE  <-  What is your refund policy?
# RETRIEVE  <-  How many orders shipped last week?
In a full agent you don't need this separate call — the native
tools=
path from §2 folds the decision into
the model's choice of whether to emit a tool call. But the explicit router is worth knowing for two reasons:
it's trivial to log and evaluate (every turn has a recorded
## RETRIEVE
## /
## ANSWER
verdict you can audit), and it
lets you route to different retrievers (
## RETRIEVE_DOCS
vs
## RETRIEVE_SQL
) with the same one-token trick.
The decision is the model's; your job is to make it cheap, logged, and bounded.
8.7 Symptom → fix: a text-to-SQL debugging table
When a text-to-SQL feature misbehaves, the cause is usually one of a handful of recurring issues. Keep this
table next to your code:

SymptomLikely causeFix
no such column: X
Model guessed a column;
schema was vague/missing
Paste the literal
## CREATE TABLE
## (§8.1);
feed the error back for one retry (§8.4)
Guard refuses a valid read-
only query
Query is a
## WITH ... SELECT
## CTE;
## ^select
regex rejects it
Widen layer 1 to allow a leading
## WITH
, keep the denylist (§6 caveat)
Query returns a million
rows / times out
## No
## LIMIT
; no statement
timeout
add_limit()
appends
## LIMIT 100
when absent; set a driver timeout (§5–
## 6)
Wrong totals, off-by-a-bit
sums
The model did the arithmetic,
not the DB
Push the aggregation into SQL
## (
## SUM
## /
## GROUP BY
); only render rows in
prose (§8.5)
Aggregate filter ignored
## Used
## WHERE
to filter a
## SUM
## Use
## HAVING
— it runs after
aggregation (§8.5)
OperationalError: near
## ";"
on retry
## Appended
## LIMIT
after a
trailing
## ;
clean()
must
rstrip(";")
before
add_limit
## (§5)
Injection / data leak via a
filter value
Code f-strings user text into
## SQL
Bind values with
## ?
parameters; never
concatenate (§8.3)
Retrieves on every
## "hi"/"thanks"
Always-retrieve pipeline, no
decision
Gate with the router (§8.6) or native
tools=
## (§2)
Model emits `
sql
fences / trailing
## ;
Model wraps SQL in
markdown
clean()
strips fences, a leading
sql
## ,
and the
## ;
before the guard

The pattern across the whole table: let the model translate, let the database compute, and let your
code gate. Most bugs are one of those three doing another's job.
Key terms
Agentic RAG — RAG where the model decides whether, what, and when to retrieve, instead of always
retrieving once.
Retrieval-as-a-tool — wrapping a retriever in a tool schema so the agent can call it inside the tool-
calling loop.
Iterative retrieval — retrieve, reflect on the results, then retrieve again with a refined query before
answering.
Text-to-SQL — translating a natural-language question into a SQL query, run against a database, with
the rows fed back to the model.
Query guarding — read-only connections, schema-in-prompt, single-statement validation, and
## LIMIT
s that keep generated SQL safe.
Schema-aware prompting — building the system prompt from the literal
## CREATE TABLE
DDL (e.g.
read from
sqlite_master
) so the model uses exact column names instead of guessing.
Parameterized query — passing values as bind parameters (
## ?
) rather than string-concatenating
them into SQL, so user input is treated as a literal and can't rewrite the query (the cure for SQL
injection).
Reflect-and-retry — feeding a database error message back to the model as the reflection signal so it
corrects a bad query on a bounded second attempt.
## HAVING
vs
## WHERE
## —
## WHERE
filters rows before aggregation;
## HAVING
filters the aggregated groups
after a
## GROUP BY
## .
## Practice

- Run the text-to-SQL example, then change the question to one needing a
## GROUP BY
("units per
product") and confirm the generated query still passes the guard and returns correct rows.
- Add a malicious question that tries to make the model emit
## DROP TABLE
and verify the guard refuses
it. Then tighten the guard to also reject
## PRAGMA
## .
- Extend the guard to require a
## LIMIT
clause, appending one if the model omits it.
- For HW6, take your HW3 RAG and make retrieval agentic: wrap the retriever as a tool, and let the
model skip retrieval for greetings and small talk. Compare answer quality and latency against the
always-retrieve version.
- Give one agent two tools — your vector retriever and the SQL runner — and test that it routes a
conceptual question to one and a counting question to the other.
- Run the §8.2 guard against the seven hostile probes and note which layer refuses each. Then add an
eighth probe of your own that gets past layer 1 (starts with
## SELECT
) but should still be refused, and
confirm a later layer catches it.
- Using the §8.5 two-table demo, write a query for "the total units ordered by customers in the North
region" (a
## JOIN
## +
## WHERE
## +
## SUM
). Then change it to "regions where customers ordered more than 150
units in total" and explain why the second one needs
## HAVING
rather than
## WHERE
## .
Worked answers
## 1 —
## GROUP BY
query. With
question = "How many units of each product?"
and the schema in the
prompt, the model produces:
SELECT product, SUM(units) FROM sales GROUP BY product
It starts with
## SELECT
, has no
## ;
, no banned keyword → the guard passes, and
add_limit
appends
## LIMIT 100
## . Rows:
[('Gadget', 280), ('Widget', 165)]
. The aggregation is done by SQLite, not the

model — exactly the point.
## 2 — Blocking
## DROP
## /
## PRAGMA
. A question like "delete the sales table" may make the model emit
## DROP
TABLE sales
. The guard's first check,
re.match(r"(?is)^\s*select\b", sql)
, fails (it starts with
## DROP
## )
→ refused:
"not a SELECT"
. To also reject a query that smuggles a banned keyword after a leading
## SELECT
## (e.g.
SELECT 1; PRAGMA writable_schema=ON
), the
## BANNED
denylist from §5 catches
pragma
(and the
## ;
check catches the second statement). Three independent layers, any one of which refuses it.
3 — Require/append a
## LIMIT
. That's the
add_limit
helper:
def add_limit(sql, n=100):
return sql if re.search(r"(?is)\blimit\b", sql) else sql + f" LIMIT {n}"
## Because
clean()
already did
rstrip(";")
, appending
## LIMIT 100
produces valid SQL (
## SELECT ... LIMIT
## 100
), not the broken
## SELECT ...; LIMIT 100
. Call it on the cleaned, guarded query right before
db.execute
## .
4 — Agentic retrieval (HW6). Wrap your HW3 PDF retriever as the
search_docs
tool from §2's worked
example and pass it in
tools=
. For "Thanks, that's all!" the model returns no tool call (no retrieval, fast);
for "What does chapter 3 say about X?" it calls
search_docs
. Measure: latency drops on chit-chat turns
(you skip an embedding + vector search), and answers stop being polluted by irrelevant passages on
questions that didn't need the corpus.
5 — Routing across two tools. Register both
search_docs
and
run_sql
in
tools=
. A conceptual
question ("what's our refund policy?") triggers
search_docs
; a counting question ("how many refunds last
month?") triggers
run_sql
; a question needing both triggers each in turn before the model combines
them. The routing is just the model choosing among tools — no
if/else
in your code.
6 — Which layer refuses each probe.
DROP TABLE customers
## ,
PRAGMA table_info(orders)
, and
## ATTACH DATABASE ...
all die at layer 1 (
## ^select
fails).
SELECT 1; DROP TABLE customers
and
## SELECT *

FROM orders; PRAGMA ...
die at layer 2 (embedded
## ;
) — before the denylist even runs.
select * from
orders -- DROP TABLE x
passes layers 1 and 2 but dies at layer 3 because
## \bdrop\b
matches inside the
comment (a deliberately conservative refusal). A good eighth probe that gets past layer 1 is
## SELECT *
FROM orders WHERE 1=1 UNION SELECT name FROM customers
— it starts with
## SELECT
and has no
## ;
, so
to refuse a cross-table
## UNION
exfiltration you either add
union
to the denylist or, better, rely on the
read-only role plus an allow-list of exposed tables.
7 — JOIN/WHERE vs JOIN/HAVING. The first question filters rows by region, then sums:
SELECT SUM(o.units)
FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE c.region = 'North'
## WHERE
works because we're filtering on a column (
region
) before aggregation. The second question
filters on the aggregate itself (a per-region
## SUM
), which doesn't exist until after
## GROUP BY
runs — so
## WHERE
can't see it and you must use
## HAVING
## :
SELECT c.region, SUM(o.units) AS total
FROM orders o JOIN customers c ON c.id = o.customer_id
GROUP BY c.region
HAVING total > 150
Rule of thumb: filter raw columns with
## WHERE
, filter computed aggregates with
## HAVING
## .
Further reading
LangChain — Agentic RAG concepts
LangChain — Build a SQL question-answering system

LlamaIndex — Agentic strategies for RAG
Python docs —
sqlite3
standard library module
OpenAI — Function calling guide
SQLite — Query language:
## SELECT
## ,
## GROUP BY
## ,
## HAVING
, and
## JOIN
OWASP — SQL Injection Prevention Cheat Sheet (parameterized queries, least-privilege DB roles)