

## BUILDING LLM-POWERED APPLICATIONS · LECTURE 11
Agentic RAG & SQL-based RAG
Let the model decide when to retrieve — and answer from a
database with generated SQL.
Press F for fullscreen · navigate with ← →

Where we are
Already built
Lecture 6: classic RAG — embed,
retrieve, stuff context, answer
Lecture 10: agents — the model
calls tools in a loop
Two outcomes today
Let the model decide WHEN to
retrieve — skip it for chit-chat.
Answer from a database by
generating and guarding SQL.

Your classic RAG (Lecture 6) indexes 5,000 product-review
documents. A user asks: "How many reviews mention 'battery' AND
give 5 stars?" You retrieve the top-8 most similar chunks and let the
model answer. What do you get?
An exact count — the retriever finds every matching review
A confident number that is basically a guess: top-k returns 8 chunks, so the model never sees all
matches and can't truly count ✓
An error, because vector search can't take a numeric question
The right count, but only if you raise k to 5000

Classic RAG vs. agentic RAG
Classic RAG
Every query always retrieves once, then
answers. Simple — but it retrieves even for
"Hi!" or a follow-up the model already knows.
Agentic RAG
Retrieval is a tool. The model decides whether,
what, and when to retrieve — and can retrieve
again after reading.
The shift: from a fixed pipeline to a decision the model makes, using the tool-calling loop from Lecture 10.

What "always retrieve" costs you
Classic RAG fires one vector search on every turn. Three concrete failures:
## Waste
"Hi!" and "Thanks!" still trigger
an embed + search — latency and
tokens spent for nothing.
## Degrade
Irrelevant passages get stuffed into
context and can pull the answer off
course.
Too few: "Compare X in Lecture 1 and Lecture 8" needs two lookups — one shot can't
return both, and classic RAG can't go back for more.
Agentic RAG fixes all three by making retrieval a decision: whether, what, and when to stop.

## Loop
needs facts
already knows
no, refine
yes
User question
Model decides
Call retrieve /
SQL tool
## Answer
Rows / passages
Enough to
answer?

Retrieval as a tool
Wrap your Lecture 6 retriever in a tool the model can call — the same native
schema as Lecture 10:
## {
## "type": "function",
## "function": {
## "name": "search_docs",
"description": "Search course notes. Call ONLY when you need facts.",
## "parameters": {
## "type": "object",
## "properties": {"query": {"type": "string"}},
## "required": ["query"]
## }
## }
## }
Pass it in tools=[...]; the model emits search_docs("nucleus sampling"); you run the vector search and feed
passages back as a role:"tool" message — it may then call again with a better query.

The tool description is your control surface
Steer the decision
"Call this ONLY when you need facts
you don't already have" discourages
needless retrieval. A vague
description makes the model over- or
under-call. Treat descriptions like
prompts — iterate on them.
Carry the source through
Have search_docs return each
passage with its source — "
[handbook p.3] Refunds..." — so
the citation rides back inside the
role:"tool" message.
Better still: record which passages you fed back rather than trusting the model to repeat the source. Retrieval without
attribution is a confident guess with extra steps.

A user says "Thanks, that's all!". What should an agentic-RAG
system do?
Always run a vector search first, then reply — context never hurts
Let the model decide — here it just replies, no retrieval ✓
Run the SQL tool instead, since vector search isn't needed
Embed the message and store it, in case it's useful later

An agentic-RAG chat just answered a question using a retrieved
passage. The user follows up: "Can you say that more simply?"
With a well-written tool description, what does the model most likely
do?
Re-run search_docs — every turn must retrieve to stay grounded
Answer directly by rephrasing what's already in the conversation — no new retrieval needed ✓
Call run_sql instead, since search_docs already ran once
Refuse, because it has no fresh passages to cite

## Decide Retrieve
# Decide WHEN to retrieve -- over a REAL bge-m3 retriever (it runs in the sandbox).
# One tool, search_docs, via the native tools= path (verified on gemma-4-E4B-it).
# For chit-chat the model emits NO tool call; for a factual question it calls
# search_docs, we embed-and-rank, feed the passage back, and it answers grounded.
import json
import math
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
# The Lecture 6 retriever, verbatim: real bge-m3 embeddings + pure-Python cosine.
## KB = [
"Refunds are issued within 14 days of purchase to the original card.",
"Standard shipping takes 3-5 business days; express is next-day.",
"All products carry a 1-year limited warranty against defects.",
## ]
def embed(texts):

## THINK · PAIR · SHARE
Read the retrieval trace
An agent logged this while answering "Compare sampling defaults in L1 and
## L8":
# step 1 search_docs("sampling defaults")   -> thin, mixes both lectures
# step 2 search_docs("sampling defaults")   # same query again!
# step 3 search_docs("sampling defaults")   # ...and again
Diagnose: why is it spinning, and what
should step 2's query have been?
Fix: which two guard-rails from the reading
would have stopped this?
Discuss in pairs, then we'll name the fixes on the next slide.

Iterative retrieval: retrieve, reflect, retrieve again
Hard questions rarely answer from one search. The agent loops:
Retrieve with a first query.
Reflect — did the passages answer it? What's still missing?
Retrieve again with a refined or follow-up query.
"Compare the sampling defaults in Lectures 1 and 8" → search L1, search L8, then
synthesise.
Cap the loop (e.g. max 4 tool calls) so it always terminates.

Your iterative-retrieval agent occasionally issues the SAME search
query over and over, burning tokens until it times out. Which pair of
guard-rails directly prevents this?
Raise temperature, and increase top_k
Cap the number of tool calls (then force a final answer), and detect a repeated query and stop ✓
Add more example documents to the knowledge base
Switch from vector search to text-to-SQL

Text-to-SQL: retrieve from structured data
Not all knowledge is prose. Tables hold sales, users, orders. Instead of
embedding rows, let the model write a query:
# 1. Give the model the schema
CREATE TABLE sales(region TEXT, product TEXT, units INT)
# 2. NL question  ->  generated SQL
"Total units sold in the North?"
-> SELECT sum(units) FROM sales WHERE region='North'
# 3. Run it, feed the rows back, answer in words
The database does the arithmetic exactly — models are bad at summing a column; a SQL engine is perfect
every time. Model translates, DB computes.

Schema-aware prompting: paste the DDL, don't
describe it
A vague description makes the model guess column names — a guess is a
runtime error or a silently wrong query. Pin the exact CREATE TABLE:
# sqlite_master stores the literal DDL -- THIS is your schema prompt
schema = "\n".join(
sql for (sql,) in db.execute(
"SELECT sql FROM sqlite_master WHERE type='table'"))
# CREATE TABLE customers(id INTEGER PRIMARY KEY, name TEXT, region TEXT)
# CREATE TABLE orders(id ..., customer_id INTEGER,
#                     FOREIGN KEY(customer_id) REFERENCES customers(id))
Build the system prompt from that string. Exact names + types + foreign keys (for JOINs). Expose only the
tables the feature needs — the schema is also your scope fence.

Text-to-SQL in three steps
- Give the model the schema — table and column names with types. Without
it the model invents columns and the query fails (or silently returns wrong
rows).
- Translate the natural-language question into a single SELECT (temperature
0 — we want one deterministic, correct query).
- Run it and feed the rows back so the model phrases an answer grounded in
the real numbers.
The schema is also where you limit scope — only expose the tables this feature should
ever touch.
Model translates language → query; the database computes the answer. Two jobs, each to the tool that's good at it.

Predict: your data is a 50,000-row sales table and the user asks
"What were total units sold in the North?". You could (a) embed
every row and vector-retrieve, or (b) let the model write one
SELECT sum(units) ... WHERE region='North' and run it. Which is
right, and why?
Embed the rows — vector search always beats SQL for retrieval
Let the model add up the units itself from a few retrieved rows — no database needed
Generate SQL and let the database compute the sum — it aggregates exactly over all rows, which top-k
retrieval and model arithmetic can't ✓
Either works equally well; the table is just unstructured text to the model

Schema: CREATE TABLE sales(region TEXT, product TEXT, units
INT). Question: "Which region sold the most units in total?" Which
SELECT correctly answers it?
SELECT region FROM sales ORDER BY units DESC LIMIT 1
SELECT region FROM sales GROUP BY region ORDER BY SUM(units) DESC LIMIT 1 ✓
SELECT MAX(units), region FROM sales
SELECT region, COUNT(*) FROM sales GROUP BY region ORDER BY COUNT(*) DESC LIMIT 1

## PREDICT → RUN → MODIFY
Before you run the text-to-SQL agent
The next slide asks gemma-4-E4B-it to turn "Which region sold the most units in total?" into one
SQLite SELECT over sales(region, product, units), guards it, runs it, then answers. Commit to
all three:
(a) Write the exact SELECT you expect.
(b) Does it pass the SELECT-only guard — or trip on a stray ; or a
```sql fence?
(c) What rows come back, and what's the one-sentence answer?
The model often wraps SQL in a ```sql ... ``` fence or adds a trailing ; — the code cleans the fence and strips the
; before the guard runs. Write your three answers, then run.

Parameterized query vs. f-string injection
Hostile input North' OR '1'='1 reaches a region filter two ways. Same
input, opposite outcome — the only difference is who builds the string:
user_region = "North' OR '1'='1"   # from a form / chat box
# WRONG: f-string glues user text in -> WHERE becomes always-true
bad = f"SELECT * FROM sales WHERE region = '{user_region}'"
db.execute(bad).fetchall()        # -> leaks BOTH rows
# RIGHT: ? is a bind parameter -> matched as a literal value
db.execute("SELECT * FROM sales WHERE region = ?",
## (user_region,)).fetchall()   # -> []
In text-to-SQL the model writes the SELECT; your code gates it. The moment you f-string user text in,
you've reopened the exact hole binding exists to close. Bind values; never concatenate.

## Build And Query
# Code-along: build a tiny sqlite3 table and run a GUARDED GROUP BY SELECT.
# No LLM here -- just the database half of text-to-SQL, so you can see the guard
# and the GROUP BY aggregation that the model never has to do itself.
import re
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales(region TEXT, product TEXT, units INT)")
db.executemany("INSERT INTO sales VALUES (?,?,?)", [
("North", "Widget", 120), ("North", "Gadget", 80),
("South", "Widget", 45),  ("South", "Gadget", 200),
## ])
db.commit()
def guard(sql):                                  # SELECT-only, single statement
if not re.match(r"(?is)^\s*select\b", sql):
return "not a SELECT"
if ";" in sql:

## Sql Rag
# Text-to-SQL RAG with the standard-library sqlite3 module.
# Hand the LLM the schema, ask for a SELECT, GUARD it, run it, and if SQLite
# raises an error we FEED THE ERROR BACK for ONE retry -- iterative retrieval
# applied to SQL. Then answer in natural language.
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

The guard, line by line
def guard(sql):
if not re.match(r"(?is)^\s*select\b", sql):
return "not a SELECT"   # must START with SELECT
if ";" in sql:
return "multiple statements"  # no second query
if BANNED.search(sql):       # insert|update|delete|drop|
return "banned keyword"  # alter|attach|pragma|...
return None                  # ok -> safe to run
Three independent checks, any one of which refuses. clean() first strips a ```sql fence and a trailing ;;
add_limit() appends LIMIT 100 if absent. The denylist catches a banned word even inside something that starts
with SELECT.

## Guard Probes
# Run the guard against hostile probes -- no LLM, no DB writes, pure stdlib.
# This is the SELECT-only safety layer from the reading, exercised directly.
import re
BANNED = re.compile(r"(?is)\b(insert|update|delete|drop|alter|create|attach|"
r"detach|pragma|replace|vacuum|reindex)\b")
def clean(text):                                 # strip ```sql fences and a ';'
sql = text.strip().strip("`")
return re.sub(r"^sql\b", "", sql, flags=re.I).strip().rstrip(";").strip()
def guard(sql):
if not re.match(r"(?is)^\s*select\b", sql):
return "not a SELECT"
if ";" in sql:
return "multiple statements"
if BANNED.search(sql):

Guarding text-to-SQL — defense in depth
Treat generated SQL as untrusted. Layer independent defences:
Read-only role (strongest). Connect as a user that can ONLY SELECT — a
buggy or jailbroken query physically cannot write.
Single statement. Reject embedded ; — and sqlite3.execute itself
refuses multiple statements (a second, free layer).
Keyword denylist. Block PRAGMA, ATTACH, DROP, DELETE, UPDATE,
INSERT... even inside a "SELECT".
Force a LIMIT (append one if missing) and set a timeout.
Caveat: ^SELECT false-rejects a read-only WITH ... SELECT CTE — it's safe, so allow WITH too if you need it. In
production: a read replica + allow-listed tables, never your prod write user.

Your read-only guard rejects a query if any of these is true: it does
NOT start with SELECT, OR it contains a ';', OR it contains a data-
changing word (DROP, DELETE, INSERT, ...). One query below
passes the first two rules (it starts with SELECT and has no ';') yet
is still dangerous, so only the third rule stops it. Which query is that?
DROP TABLE customers
SELECT 1; DROP TABLE customers
select * from orders -- then DROP TABLE customers ✓
PRAGMA table_info(orders)

## Guard Layers
# The SELECT-only guard, worked against a battery of HOSTILE probes.
# Four independent layers -- ANY one refusing is enough. Watch each fire.
# Pure standard library: deterministic, no model needed.
import re
BANNED = re.compile(r"(?is)\b(insert|update|delete|drop|alter|create|attach|"
r"detach|pragma|replace|vacuum|reindex)\b")
def clean(text):  # strip markdown fences / backticks / a leading 'sql' / trailing ;
sql = text.strip().strip("`")
return re.sub(r"^sql\b", "", sql, flags=re.I).strip().rstrip(";").strip()
def guard(sql):
if not re.match(r"(?is)^\s*select\b", sql):  # layer 1: must START with SELECT
return "not a SELECT"
if ";" in sql:                               # layer 2: single statement only
return "multiple statements"
if BANNED.search(sql):                       # layer 3: keyword denylist

Let the model translate — never concatenate
A region filter, two ways. One safe, one a classic injection:
user_region = "North' OR '1'='1"        # hostile input
# WRONG: glue user text into SQL -> filter bypassed
bad = f"SELECT * FROM sales WHERE region = '{user_region}'"
db.execute(bad)            # -> leaks BOTH rows
# RIGHT: pass it as a PARAMETER -> treated as one literal
db.execute("SELECT * FROM sales WHERE region = ?", (user_region,))
# -> [] : matched as a value, not code
In text-to-SQL the model writes the SELECT from the schema; your code only gates and runs it. The moment you f"...
{user_text}..." a query together, you've reintroduced the exact bug parameters exist to kill.

JOIN + GROUP BY + HAVING — what the DB does,
exactly
This is the work you never let the model do by hand. SQLite computes it
perfectly every time:
SELECT c.name, SUM(o.units) AS total
FROM customers c JOIN orders o ON o.customer_id = c.id
GROUP BY c.id
HAVING total > 100          -- filters the SUM, not raw rows
ORDER BY total DESC
-- -> [('Globex', 200), ('Acme', 150)]
WHERE filters raw columns, before aggregation.HAVING filters computed aggregates, after
## GROUP BY.
Model translates the question; database computes the answer. That division of labour is the whole point of text-to-SQL.

Your text-to-SQL feature must NEVER modify data, even if the
model is jailbroken or buggy. Which defence gives the strongest
guarantee on its own?
A regex that checks the query starts with SELECT
Connecting to the database as a role that can only SELECT (read-only) ✓
Putting "please only read, never write" in the system prompt
Setting temperature=0 so the model writes the same SQL every time

The model returns 'SELECT * FROM sales;' (with a trailing
semicolon). Your add_limit naively does sql + ' LIMIT 100'. What
goes wrong, and how does the reading's pipeline avoid it?
Nothing — 'SELECT * FROM sales; LIMIT 100' is valid SQL
You get 'SELECT * FROM sales; LIMIT 100' which is broken; clean() already rstrip(';') first, so LIMIT
appends to a valid query ✓
The LIMIT is ignored, so a million rows come back regardless
SQLite silently drops the LIMIT and runs the unbounded query

Wrap the guarded SQL pipeline as a run_sql tool
The whole §11–16 pipeline — schema-aware prompt → generate SQL →
guard + add LIMIT → run — collapses into one tool, just like search_docs:
# tool spec the model sees — the schema rides in the description
## {"name": "run_sql",
"description": "Answer questions over sales(region, product, units).",
## "parameters": {"question": "string"}}
def run_sql(question):              # the guard lives INSIDE
sql = add_limit(gen_sql(question))  # prompt + generate + LIMIT
if guard(sql): raise Refused(sql) # reject writes / multi-stmt
return db.execute(sql).fetchall()
The model takes a question, not raw SQL — the schema rides in the description, the guard + LIMIT stay inside, so
the model never bypasses them. Now you can expose both search_docs and run_sql and let it route.

Which retriever? Give the agent both
Vector search
Unstructured prose — notes, PDFs, docs. "What
does the lecture say about nucleus sampling?"
Text-to-SQL
Structured tables — counts, sums, filters, joins.
"How many orders shipped last week?"
An agentic system exposes both as tools and lets the model route each question to the right one — or use both, then
combine.

An agent has THREE options: search_docs (vector), run_sql (text-
to-SQL), or answer directly. User asks: "What's our refund policy,
and how many refunds did we process last month?" What should it
do?
Answer directly from what the model already knows
Only run_sql — it's a numbers question
Only search_docs — it's a policy question
Both: search_docs for the policy text, run_sql for the count, then combine ✓

You're making your HW3 mini-RAG agentic. A user types "Thanks,
that's all!" and your agent runs a full vector search anyway before
replying. Per this lecture, what's the fix?
Make retrieval a tool and let the model DECIDE — for chit-chat it answers without calling search_docs ✓
Lower the similarity threshold so the search returns nothing
Add a hard-coded if-statement listing every greeting phrase
Always retrieve — it's safer to have context than not

Text-to-SQL: symptom → fix
## SYMPTOMLIKELY CAUSEFIX
no such column: XModel guessed; schema
vague
Paste literal CREATE TABLE; feed error back
for one retry
Guard refuses a valid read
query
WITH ... SELECT CTE vs
## ^select
Allow a leading WITH, keep the denylist
Million rows / timeoutNo LIMIT, no timeoutadd_limit() + driver statement timeout
Wrong totals / off sumsThe model did the mathPush SUM/GROUP BY into SQL; only render
rows
Aggregate filter ignoredUsed WHERE on a SUMUse HAVING — runs after aggregation
Injection / data leakCode f-strings user text inBind values with ?; never concatenate
Retrieves on every
## "hi"/"thanks"
Always-retrieve, no decisionGate with a router or native tools=
The thread through all of it: model translates, database computes, your code gates. Most bugs are one doing another's
job.

Recap & what's next
You can now
Explain classic vs. agentic RAG
Expose retrieval as a tool the model
chooses
Loop: retrieve, reflect, retrieve again
Generate & guard SQL to answer
from a database
Next lecture
## Lecture 12
Agentic Web Search & Automation — give the
agent the open web as a tool, and chain actions
into workflows.
Read the lecture notes, then extend your HW3 mini-RAG to decide when to retrieve.

