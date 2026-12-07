

KMITL CoursesCoursesGetting StartedMy EnrollmentsMy ProgressProfile
v b203f35
Siwaphat · student
Sign out
Lecture 10: Agent and Tool calling
LLMs that act.
## ▶ Slides
## ⤓ PDF
## Lecture 10 — Agent & Tool Calling
Goal of this lecture: understand that a tool is a function the model can ask you to call, wire an LLM to one and
trace the round-trip, then wrap that round-trip in a loop to build a small multi-step agent with a sensible stop
condition and guardrails.
By the end you should be able to define a tool with a JSON schema, run the call → execute → feed-result-back cycle,
and write an agent loop that runs several steps and stops cleanly. This is the pivot lecture into agents — it sets up
HW5 (tool-calling agents) and everything in lectures 11–14.
▶ Hands-on (Colab): Open the companion notebook and run it live on the class model — trace the tool-
calling round-trip (native
tool_calls
), watch a ReAct step reason out loud, then build a tiny agent loop with
dispatch()
## ,
max_steps
, a duplicate guard, and error recovery. Paste your course API key (Profile → API key)
to see it fire.
- From reading context to taking actions
Up to now the model has only ever read. You chose what to put in the prompt — a system message, few-shot
examples (Lecture 1), a JSON schema (Lecture 2), retrieved passages (Lectures 6–7), a constructed query (Lecture 9)
— and the model produced text. It never did anything in the outside world.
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

An agent changes that. We give the model a menu of functions it is allowed to use, and we let it decide — turn by
turn — to call them. The model still only produces text; what's new is that some of that text is a structured request
that your code interprets as "please run this function with these arguments." You run it, hand back the result, and
the model continues. That single capability — tool calling (a.k.a. function calling) — is the foundation of every
agent.
The mental model to hold onto:
The model requests; your code decides and executes. The LLM is the brain that plans; your program is the
hands that act and the gatekeeper that says no.
1.5. Why bother? Watch the model fail without a tool
Before building anything, see the gap a tool fills. Ask the bare model a question it can't answer reliably from its
weights — exact arithmetic — and compare:
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
q = "What is 4831 * 7702? Reply with only the number."
plain = client.chat.completions.create(
model=MODEL, messages=[{"role": "user", "content": q}], temperature=0,
## ).choices[0].message.content
print("model says:", plain.strip())
print("actually  :", 4831 * 7702)   # computed by your CPU, not the model
A small model emits a confident, wrong number — it's predicting plausible digits, not computing (the throughline
again: it's all next-token prediction, and multiplication isn't a token-prediction problem). The fix isn't a bigger model

or a cleverer prompt; it's giving the model a
calculator
tool and letting your code do the arithmetic. That's the
entire reason tools exist: route the parts the model is bad at to code that's good at them. The rest of this lecture
is the machinery.
- What is a tool?
A tool is nothing exotic. It is:
- A plain function in your code (
def calculator(expression): ...
## ).
- A JSON-schema description of that function — its name, what it does, and what arguments it takes — that you
hand to the model.
The model can't import your function or run code. It can only emit text. So the description is how it learns the tool
exists, and a structured tool call is how it asks you to run it. The description is effectively a prompt: if it's vague, the
model won't know when to reach for the tool.
def calculator(expression):
# only digits and arithmetic — never eval() arbitrary model output blindly
if not set(expression) <= set("0123456789+-*/(). "):
return "error: only numbers and + - * / ( ) allowed"
return str(eval(expression))
Here is the schema you'd advertise for it. This is OpenAI-style "function tool" shape — a
type
, then a
function
object with
name
## ,
description
, and a JSON Schema
parameters
block:
calculator_spec = {
## "type": "function",
## "function": {
## "name": "calculator",
"description": "Evaluate a math expression like '12 * 8'.",
## "parameters": {

## "type": "object",
## "properties": {
## "expression": {"type": "string"},
## },
## "required": ["expression"],
## },
## },
## }
## The
parameters
block is the same JSON Schema you met in Lecture 2 — it constrains the shape of the arguments
the model is allowed to send. The
description
fields (both the function's and each property's) are the model's
only guide to when and how to call the tool. Spend your effort there.
- The function-calling round-trip
A tool call adds two new things to the message history you already know (
system
## /
user
## /
assistant
). The cycle
is:
- You call the model with
messages
and
tools=[...]
## .
- Instead of normal
content
, the model may reply with one or more
tool_calls
— each names a function and
carries JSON
arguments
## .
- Your code parses the call, runs the matching Python function, and gets a result.
- You append a new message with
role: "tool"
carrying that result (tagged with the call's id).
- You call the model again with the now-longer history. It reads the result and either writes the final answer or asks
for another tool.
In messages, steps 2 and 4 look like this:
# (2) the model's reply — no content, just a request to call a function
## {"role": "assistant", "tool_calls": [

## {"id": "c1", "type": "function",
## "function": {"name": "calculator",
## "arguments": '{"expression": "12 * 8"}'}}]}
# (4) you ran calculator("12 * 8") == "96"; feed it back, tagged with the id
## {"role": "tool", "tool_call_id": "c1", "content": "96"}
Note two easy-to-miss details:
## *
arguments
is a JSON string, not a dict.* You must
json.loads
it before calling your function.
## The
tool
message must reference the call's
id
. When the model issues several calls at once, the ids are how
the results get matched back to the requests. Append one
tool
message per call.
If you forget to append the result and just call the model again, it has no idea the tool ran — so it calls it again, and
you get an infinite loop. Appending the
tool
message is what closes the loop.
- Native tool calls work here — the prompted convention is a fallback
Big hosted models (GPT-4o, Claude, Gemini) return native
tool_calls
objects, and the OpenAI Python client
surfaces them at
resp.choices[0].message.tool_calls
. Good news: so does the model behind this course's
LiteLLM proxy. Passing
tools=[...]
to
gemma-4-E4B-it
makes it return real
message.tool_calls
reliably — this
is verified, and it is the primary path you should use. It matches the real OpenAI API, so what you learn here
transfers directly to production code.
There is one trap. If you also add a system prompt that says "reply with ONLY a JSON object", you suppress the
native path — the model dutifully emits text JSON instead of a
tool_calls
object, and
message.tool_calls
comes back empty. So it's an either/or choice: use
tools=[...]
and read
tool_calls
(native), OR prompt for
JSON and parse it yourself (fallback) — not both.
The prompted-JSON convention is a fallback for models that genuinely lack tool support. You instruct the model
to reply with a single JSON object like
## {"tool": "calculator", "args": {"expression": "12 * 8"}}
when it
wants a tool, and
## {"answer": "..."}
when it's done, then
json.loads
whatever comes back and dispatch on it

yourself. This is exactly structured output from Lecture 2 applied to control flow. Note: you cannot lean on
response_format
## JSON/
json_schema
mode to enforce it here — the class proxy silently ignores
response_format
(Lecture 2), so the fallback relies on prompt + parse + validate, not on provider JSON mode. Parse defensively
## (
try/except
around
json.loads
; treat unparseable text as a plain-prose answer).
There's also a small message-accounting difference between the two paths:
Native pathPrompted-JSON fallback
## The
request
assistant message with
tool_calls
assistant message with JSON text
The result
a
role: "tool"
message, tagged by
tool_call_id
smuggled back as a
role: "user"
message
Stop signalassistant message with no
tool_calls
assistant emits
## {"answer": "..."}
(or plain
prose)
Because the class model emits native
tool_calls
, the rest of this lecture uses the native path. Knowing the
fallback means your agent can also drive a model that has no tool support at all.
- One round-trip, traced step by step
Before the loop, walk one clean round-trip end to end — a single tool, two model calls — and watch the
messages
list grow. This is the whole mechanism in miniature; the loop in §6 is just this, repeated.
import json
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"

def calculator(expression):
return str(eval(expression))   # stripped to one line to keep the trace minimal —
# NEVER ship raw eval(model output); §2/§7 keep the
# charset guard, and so must your HW5.
tool_specs = [
## {"type": "function", "function": {"name": "calculator",
"description": "Evaluate a math expression like '12 * 8'.",
## "parameters": {"type": "object",
## "properties": {"expression": {"type": "string"}},
## "required": ["expression"]}}},
## ]
def show(messages, label):
print(f"--- messages after {label}: {len(messages)} ---")
for m in messages:
if isinstance(m, dict):                       # our user/tool messages
print(f'  {m["role"]:9} {m.get("content", "")!r}')
elif m.tool_calls:                            # assistant requesting a tool
print(f'  {m.role:9} tool_calls={[c.function.name for c in m.tool_calls]}')
else:                                         # assistant final answer
print(f'  {m.role:9} {m.content!r}')
messages = [{"role": "user", "content": "A box holds 12 rows of 8 cookies. How many total?"}]
show(messages, "user question")
# turn 1: model requests a tool (no content, just a tool_call).
# temperature=0 here (and below) makes tool choice deterministic, so this trace is
# identical every run — easy to test. Full reasoning in §8.1.
msg = client.chat.completions.create(
model=MODEL, messages=messages, tools=tool_specs, temperature=0).choices[0].message

messages.append(msg)                                  # keep the assistant request
show(messages, "assistant tool request")
# YOU run it, append the result as a role:'tool' message tagged by id
call = msg.tool_calls[0]
result = calculator(**json.loads(call.function.arguments))   # arguments is a JSON string
messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
show(messages, "tool result")
# turn 2: model reads the result, writes the final answer (no tool call)
final = client.chat.completions.create(
model=MODEL, messages=messages, tools=tool_specs, temperature=0).choices[0].message
messages.append(final)
show(messages, "final answer")
## At
temperature=0
this prints the same trace every run — the
messages
list grows from 1 to 4:
--- messages after user question: 1 ---
user      'A box holds 12 rows of 8 cookies. How many total?'
--- messages after assistant tool request: 2 ---
user      'A box holds 12 rows of 8 cookies. How many total?'
assistant tool_calls=['calculator']
--- messages after tool result: 3 ---
user      'A box holds 12 rows of 8 cookies. How many total?'
assistant tool_calls=['calculator']
tool      '96'
--- messages after final answer: 4 ---
user      'A box holds 12 rows of 8 cookies. How many total?'
assistant tool_calls=['calculator']
tool      '96'
assistant 'A box holds a total of 96 cookies.'

Read the final list top to bottom: user asks → assistant requests a tool → tool carries the result back → assistant
answers. Every later step sees the whole history, which is why the model can use the
## 96
it never computed itself.
Notice the assistant's tool-request message has no text content — the request is the message. (On a small model
that final assistant turn can occasionally come back empty; phrasing the question as a word problem, as here,
reliably elicits a sentence.)
- The agent loop: observe → think → act
One round-trip runs one tool. An agent is just that round-trip wrapped in a loop so the model can take several
steps to reach a goal:
observe  →  think        →  act          →  repeat
(result)    (model picks)   (run tool)       (until done)
Each iteration:
- Observe — the latest result is in the message history.
- Think — call the model; it decides the next action (or that it's finished).
- Act — if it requested a tool, run it and append the result.
- Loop. Stop when the model returns a normal answer with no tool call.
ReAct: reason + act
ReAct ("Reasoning and Acting") is the most common pattern for structuring this loop. The idea: have the model
interleave a short thought ("I need today's exchange rate") with an action (call a tool), then observe the result
before the next thought. The visible reasoning keeps the model honest about why it's acting and makes the trace far
easier to debug. Other framings you'll hear — "plan-act-observe", "plan-and-execute" — are variations on the same
observe/think/ act skeleton; ReAct simply makes the think step explicit in the text.
Seeing the "thought": a runnable ReAct step

The native path hides the model's reasoning — a
tool_calls
object carries no prose. To actually watch ReAct
reason, drop to the prompted-JSON convention and ask the model to emit its thought alongside its action — the
same "structured output as control flow" idea, now with a visible
thought
field:
import json
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
SYSTEM = """You solve tasks step by step. You have one tool: calculator(expression).
Reply with ONLY a JSON object, nothing else.
To use the tool:  {"thought": "<why>", "tool": "calculator", "args": {"expression": "..."}}
When done:        {"thought": "<why>", "answer": "<final answer>"}"""
def calculator(expression):
if not set(expression) <= set("0123456789+-*/(). "):
return "error: only numbers and + - * / ( ) allowed"
return str(eval(expression))
messages = [
{"role": "system", "content": SYSTEM},
{"role": "user", "content": "What is (18 * 7) + 100?"},
## ]
for step in range(1, 5):
raw = client.chat.completions.create(
model=MODEL, messages=messages, temperature=0).choices[0].message.content
try:
action = json.loads(raw)          # untrusted: parse defensively
except json.JSONDecodeError:

print("FINAL (prose):", raw); break
print(f"STEP {step}  THOUGHT  {action.get('thought')!r}")
if "answer" in action:
print("FINAL:", action["answer"]); break
result = calculator(**action["args"])
print(f"          ACT  calculator({action['args']})  OBS  {result}")
messages.append({"role": "assistant", "content": raw})
messages.append({"role": "user", "content": f"observation: {result}"})
The visible
thought
is the whole point of ReAct: it keeps the model honest about why it's acting and makes the
trace easy to debug. Note the trade-off from §4 — the "reply with ONLY JSON" system prompt suppresses native
tool_calls
, so here you parse the JSON yourself and feed observations back as
user
messages. Native tool
calling (§7) is the path you ship; ReAct-with-prose is the one you reach for when you need to see the model think.
- A tiny agent in pure Python
Putting it together — two real functions, exposed as tools, driven by a loop using the native
tool_calls
path
(verified on this course's model). One extra detail beyond §5: we run a tool call through a
dispatch()
helper that
always returns a string, even on failure, so a bad call becomes an error the model can read and recover from rather
than a crash:
import json
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
def calculator(expression):
if not set(expression) <= set("0123456789+-*/(). "):   # validate args first
raise ValueError("only numbers and + - * / ( ) allowed")

return str(eval(expression))
def lookup(city):
fake_db = {"bangkok": "33C, humid", "tokyo": "18C, clear", "paris": "12C, rain"}
return fake_db.get(city.strip().lower(), "no data")
TOOLS = {"calculator": calculator, "lookup": lookup}
tool_specs = [
## {"type": "function", "function": {"name": "calculator",
"description": "Evaluate a math expression like '12 * 8'.",
## "parameters": {"type": "object",
"properties": {"expression": {"type": "string"}}, "required": ["expression"]}}},
## {"type": "function", "function": {"name": "lookup",
"description": "Get the weather for a city name.",
## "parameters": {"type": "object",
## "properties": {"city": {"type": "string"}}, "required": ["city"]}}},
## ]
def dispatch(name, raw_args):
# ALWAYS return a string. Turn every failure into an error string the model
# can read on the next step and recover from -- never let it crash the loop.
if name not in TOOLS:                                   # hallucinated tool name
return f"error: unknown tool {name!r}"
try:
args = json.loads(raw_args or "{}")                # arguments is a JSON string
except json.JSONDecodeError:
return f"error: arguments were not valid JSON: {raw_args!r}"
try:
return str(TOOLS[name](**args))
except Exception as e:                                  # bad args / tool raised
return f"error: {type(e).__name__}: {e}"

def agent(question, max_steps=5):
messages = [{"role": "user", "content": question}]
seen = set()
for step in range(1, max_steps + 1):                   # guardrail: bounded steps
# temperature=0 -> reproducible tool dispatch, fewer hallucinated names
resp = client.chat.completions.create(
model=MODEL, messages=messages, tools=tool_specs, temperature=0)
msg = resp.choices[0].message
if not getattr(msg, "tool_calls", None):           # STOP: no tool call = final answer
return msg.content or ""
messages.append(msg)                               # the assistant's request(s)
for call in msg.tool_calls:                        # may be several at once
sig = (call.function.name, call.function.arguments)
print(f"STEP {step}  ACT  {call.function.name}({call.function.arguments})")
if sig in seen:                                # no-progress / duplicate guard
result = "error: already called with these args; try something else"
else:
seen.add(sig)
result = dispatch(call.function.name, call.function.arguments)
print(f"          OBS  {result}")
messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
return "stopped: hit max_steps"                         # termination guardrail
print("FINAL:", agent("What's 18 * 7, and what's the weather in Tokyo?"))
This model emits both tool calls in one assistant message (a parallel tool call), so you append two
role: "tool"
messages, then call the model once more — and it answers with no tool call, ending the loop. At
temperature=0

the trace is identical every run:
STEP 1  ACT  calculator({"expression": "18 * 7"})
## OBS  126
STEP 1  ACT  lookup({"city": "Tokyo"})
OBS  18C, clear
FINAL: The result of 18 * 7 is 126, and the weather in Tokyo is 18C and clear.
The accumulated message history across the run
After both tools run, the
messages
list looks like this — note how the single assistant message carries both requests
and each gets its own
tool
reply, matched by
tool_call_id
## :
user       "What's 18 * 7, and what's the weather in Tokyo?"
assistant  tool_calls=[calculator(id=A), lookup(id=B)]   # no text content
tool       tool_call_id=A  "126"
tool       tool_call_id=B  "18C, clear"
assistant  "The result of 18 * 7 is 126, and the weather in Tokyo is 18C, clear."
A model that called tools one-at-a-time instead would interleave
assistant→tool→assistant→tool→assistant
## —
same roles, just more turns. (In the prompted-JSON fallback, there are no
tool
messages: the request is JSON text
in an assistant message and the result comes back as a
user
message — the message-accounting difference from
## §4.)
Recovering from a bad tool call
dispatch()
earns its keep when a call goes wrong. Here we force a bad first call — the model asked the calculator
to evaluate worded text — and watch the agent read the error string and retry with a valid expression:

# pre-seed a BAD first tool call so we can watch the agent recover
messages = [
{"role": "user", "content": "What is 144 divided by 12?"},
## {"role": "assistant", "tool_calls": [
## {"id": "bad1", "type": "function",
## "function": {"name": "calculator",
"arguments": '{"expression": "one hundred forty-four / twelve"}'}}]},
## ]
err = dispatch("calculator", '{"expression": "one hundred forty-four / twelve"}')
print("OBS (bad call):", err)
messages.append({"role": "tool", "tool_call_id": "bad1", "content": err})
for step in range(2, 6):
msg = client.chat.completions.create(
model=MODEL, messages=messages, tools=tool_specs, temperature=0).choices[0].message
if not msg.tool_calls:
print("FINAL:", msg.content); break
messages.append(msg)
for call in msg.tool_calls:
print(f"STEP {step}  ACT  {call.function.name}({call.function.arguments})")
result = dispatch(call.function.name, call.function.arguments)
print(f"          OBS  {result}")
messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
Output (deterministic at
temperature=0
## ):
OBS (bad call): error: ValueError: only numbers and + - * / ( ) allowed
STEP 2  ACT  calculator({"expression": "144 / 12"})
## OBS  12.0
FINAL: The answer is 12.

The error string went back into the history; the model read it and self-corrected. That is the whole point of returning
errors instead of raising: a tool failure becomes one more observation the agent can act on. Contrast this with
letting the exception propagate, which kills the loop and gives the model no chance to recover.
- Termination and guardrails
An agent that never stops is a bug and a bill. Bound it from several directions:
Natural stop: the loop ends the moment the model replies with no tool call — that is the final answer. This is the
normal exit.
max_steps
: a hard cap on iterations (5 is plenty for small tasks). A confused agent will otherwise loop, re-calling
tools and burning tokens.
Budget: track total tokens or total calls and stop when you exceed a limit.
No-progress detection: if the model requests the same call with the same args twice in a row, break — it's
stuck.
Safety guardrails are separate from termination and just as important, because a tool call is untrusted input
generated by a model:
Validate arguments before running. Never
eval()
raw model output; the calculator above restricts the
character set first.
Allow-list tools and actions. The model can only call what's in your registry — keep that registry small and task-
scoped.
Confirm dangerous actions. For anything irreversible (delete a file, send an email, make a payment), require an
explicit human confirmation step before your code executes the call. The model proposes; a person approves.
The recurring principle: the model requests, your code decides. Every tool boundary is a place to validate, log, and
refuse.
## Why
temperature=0
for tool selection

Notice every example above passes
temperature=0
. For creative writing you might raise it, but for tool dispatch
you want the opposite: temperature 0 makes the model pick the most-likely tool and arguments, which means
reproducible runs (the same question yields the same trace — easy to test and debug) and fewer hallucinated
tool names or malformed arguments. A higher temperature buys variety you don't want in control flow, at the
cost of the occasional call to a tool that doesn't exist. Keep it at 0 for the agent's decisions.
- Where this goes next
Tool calling is the spine of the rest of the course. Lecture 11 turns retrieval itself into a tool, so the agent decides
when to search and can answer from a database via generated SQL. Lecture 12 adds web search as a tool; Lecture
13 adds code execution; Lecture 14 standardises tool definitions across servers with the Model Context Protocol
(MCP). They are all this same observe → think → act loop, with richer and more dangerous tools — which is why the
guardrails you learn here matter more each week.
- A wider toolkit: dispatch, parallel calls, errors, and a full transcript
Sections 5–8 gave you the skeleton. This section is the muscle: the handful of patterns that separate an agent that
works from one that flails the moment the model does something slightly unexpected. Everything here uses the
native
tool_calls
path, all tools are tiny and pure-Python, and every example runs at
temperature=0
so the trace
is the same every time.
10.1. Dispatch among many tools without an
if/elif
ladder
With one tool you can get away with
result = calculator(...)
. With three or five, hard-coding the wiring rots
fast. The house pattern is a registry: a dict mapping each tool name to its function, plus a parallel list of specs. One
dispatch()
looks the function up by name — so adding a tool is one dict entry and one spec, never a new branch
in the loop.
import json
from openai import OpenAI

client = OpenAI()
MODEL = "gemma-4-E4B-it"
def add(a, b):          return str(a + b)
def to_upper(text):     return text.upper()
def char_count(text):   return str(len(text))
TOOLS = {"add": add, "to_upper": to_upper, "char_count": char_count}
def spec(name, desc, props):
return {"type": "function", "function": {
"name": name, "description": desc,
"parameters": {"type": "object", "properties": props,
"required": list(props)}}}
tool_specs = [
spec("add", "Add two numbers. Use for any arithmetic sum.",
## {"a": {"type": "number"}, "b": {"type": "number"}}),
spec("to_upper", "Uppercase a string.", {"text": {"type": "string"}}),
spec("char_count", "Count the characters in a string.",
## {"text": {"type": "string"}}),
## ]
def dispatch(name, raw_args):
if name not in TOOLS:                                  # hallucinated name
return f"error: unknown tool {name!r}; valid: {sorted(TOOLS)}"
try:
args = json.loads(raw_args or "{}")               # arguments is a JSON STRING
except json.JSONDecodeError:
return f"error: arguments were not valid JSON: {raw_args!r}"
try:

return str(TOOLS[name](**args))
except Exception as e:                                 # bad args / tool raised
return f"error: {type(e).__name__}: {e}"
resp = client.chat.completions.create(
model=MODEL, messages=[{"role": "user", "content": "Uppercase the word 'agent'."}],
tools=tool_specs, tool_choice="auto", temperature=0)
call = resp.choices[0].message.tool_calls[0]
print("model picked:", call.function.name, call.function.arguments)
print("result      :", dispatch(call.function.name, call.function.arguments))
## The
spec()
helper keeps the schemas honest — the
required
list is derived from the properties, so it can't drift.
## Note
tool_choice="auto"
(the default): the model decides whether and which tool to call. You can also force it
with
tool_choice={"type": "function", "function": {"name": "add"}}
(always call
add
) or forbid all tools with
tool_choice="none"
(answer in prose) — handy when you want a final summary turn that can't loop back into
another call.
## 10.2. The
json.loads
pitfall, worked
This is the single most common tool-calling bug, so it earns its own example.
call.function.arguments
is a JSON
string, not a dict — even when it looks like one in your debugger. Unpack it the wrong way and you don't get an
error you can read; you get a different, more confusing error:
raw = '{"a": 18, "b": 7}'        # exactly what the API hands you
# WRONG — arguments is a str, so this iterates its characters as kwargs keys:
try:
add(**raw)                   # TypeError: ... not a mapping / argument after ** must be a mapping
except TypeError as e:
print("bug:", e)

# RIGHT — parse the JSON string into a dict first, THEN unpack:
args = json.loads(raw)           # {'a': 18, 'b': 7}  <- a real dict
print("a + b =", add(**args))    # add(a=18, b=7) -> "25"
The fix is always the same:
json.loads(call.function.arguments)
before you touch the values. Do it once, inside
dispatch()
, and the rest of your code never sees the raw string. (And wrap it in
try/except
json.JSONDecodeError
— a small model occasionally emits almost-valid JSON, and a crash there kills the whole
loop over one bad token.)
10.3. Parallel tool calls in one turn
When a question needs two independent facts, the class model often issues both tool calls in a single assistant
message — a parallel tool call. The rule: append the assistant message once, then loop over
msg.tool_calls
and
append one
tool
message per call, each tagged with its own
call.id
. Skip one and the next model turn fails,
because every
tool_call
must be answered before the history is valid again.
import json
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
def add(a, b):       return str(a + b)
def char_count(text): return str(len(text))
TOOLS = {"add": add, "char_count": char_count}
tool_specs = [
{"type": "function", "function": {"name": "add", "description": "Add two numbers.",
## "parameters": {"type": "object",
## "properties": {"a": {"type": "number"}, "b": {"type": "number"}},
## "required": ["a", "b"]}}},
## {"type": "function", "function": {"name": "char_count",

"description": "Count characters in a string.",
## "parameters": {"type": "object",
## "properties": {"text": {"type": "string"}}, "required": ["text"]}}},
## ]
messages = [{"role": "user",
"content": "What is 41 + 1, and how many letters are in 'banana'?"}]
msg = client.chat.completions.create(
model=MODEL, messages=messages, tools=tool_specs, temperature=0).choices[0].message
messages.append(msg)                                      # ONE assistant message...
print(f"the model issued {len(msg.tool_calls)} call(s) in this turn")
for call in msg.tool_calls:                               # ...but possibly MANY calls
args = json.loads(call.function.arguments)            # JSON string -> dict
result = TOOLS[call.function.name](**args)
print(f"  {call.function.name}({args}) -> {result}")
messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
final = client.chat.completions.create(
model=MODEL, messages=messages, tools=tool_specs, temperature=0).choices[0].message
print("FINAL:", final.content)
If the model instead calls tools one at a time, you get the same roles spread over more turns
## (
assistant→tool→assistant→tool→assistant
) — your loop already handles both, because it always appends every
call's result before going back to the model. The number of calls per turn is the model's choice; your bookkeeping is
the constant.
10.4. Feeding an error back as the tool result
The most important design decision in the loop is what happens when a tool fails. Two options:

Raise the exception → it propagates up and kills the loop. The model never learns what went wrong and gets no
chance to recover.
*Catch it and return a readable error string as the tool result* → the error becomes one more observation in the
history. The model reads it on the next turn and self-corrects.
Always do the second. An error fed back as a
tool
message is a gift to the model — it's specific, in-context
feedback. Here we force a bad call (wrong key) and watch the model recover, deterministically:
import json
from openai import OpenAI
client = OpenAI()
MODEL = "gemma-4-E4B-it"
def get_population(city):
db = {"tokyo": 37, "bangkok": 11, "paris": 11}        # millions
key = city.strip().lower()
if key not in db:
raise KeyError(f"no population data for {city!r}; known: {sorted(db)}")
return f"{db[key]} million"
tool_specs = [{"type": "function", "function": {"name": "get_population",
"description": "Population of a major city. Pass a single city name.",
## "parameters": {"type": "object",
## "properties": {"city": {"type": "string"}}, "required": ["city"]}}}]
def safe_call(raw_args):
try:
return get_population(**json.loads(raw_args))     # parse, then call
except Exception as e:
return f"error: {type(e).__name__}: {e}"          # error -> tool result

# seed a BAD first call (a country, not a city) so we can watch recovery
messages = [
{"role": "user", "content": "What's the population of the capital of Japan?"},
## {"role": "assistant", "tool_calls": [{"id": "x1", "type": "function",
"function": {"name": "get_population", "arguments": '{"city": "Japan"}'}}]},
## ]
messages.append({"role": "tool", "tool_call_id": "x1",
"content": safe_call('{"city": "Japan"}')})
for step in range(2, 5):
msg = client.chat.completions.create(
model=MODEL, messages=messages, tools=tool_specs, temperature=0).choices[0].message
if not msg.tool_calls:
print("FINAL:", msg.content); break
messages.append(msg)
for call in msg.tool_calls:
out = safe_call(call.function.arguments)
print(f"STEP {step}  {call.function.name}({call.function.arguments}) -> {out}")
messages.append({"role": "tool", "tool_call_id": call.id, "content": out})
The first observation is
error: KeyError: 'no population data for 'Japan'...'
; the model reads it, realises
Japan is a country, and retries with
"Tokyo"
. The error message taught it. A good error string names the problem
and hints at the fix (here, the list of known cities) — write them for the model the way you'd write them for a junior
teammate.
10.5. Formatting results so the model can actually use them
A tool's return value is text the model reads next turn, so format it for a reader, not for a log file. Three rules of
thumb:

Label the numbers. Return
"126 cookies"
or
"37 million"
, not a bare
## "126"
— the unit travels with the
value and survives into the final answer.
Keep it small. If a tool could return a 10,000-row table, summarise or paginate. Every token of tool output is re-
sent on every subsequent turn (it's all in the history) and competes for the model's attention.
Serialize structures predictably. For a dict or list,
json.dumps(...)
is better than
str(...)
: it's valid,
compact, and unambiguous.
import json
def search_users(query):
rows = [{"id": 7, "name": "Ada"}, {"id": 9, "name": "Alan"}]   # pretend DB hit
# GOOD: compact JSON the model can parse, with a count it can cite.
return json.dumps({"count": len(rows), "results": rows})
print(search_users("a"))   # {"count": 2, "results": [{"id": 7, ...}, {"id": 9, ...}]}
Compare that to handing back Python's
repr
of a list — single quotes, possible
datetime(...)
objects, no count.
The model can often muddle through messy output, but clean output is one fewer thing for it to get wrong, and it
makes your own logs readable.
10.6. Loop guards:
max_steps
and repeated-call detection
Two failure modes end an agent's life as a bug-and-a-bill: it loops forever, or it loops uselessly — calling the same
tool with the same args again and again because it can't make progress. Guard both.
max_steps
is the blunt cap;
repeated-call detection is the smart one. Track a signature
(name, args)
of every call; if one repeats, don't re-run
it — feed back a nudge instead.
def make_guard(max_steps=6):
seen, steps = set(), 0
def guard(name, raw_args):

nonlocal steps
steps += 1
if steps > max_steps:
return ("stop", "stopped: hit max_steps")
sig = (name, raw_args)
if sig in seen:                       # exact repeat -> no progress
return ("nudge", "error: already called with these exact args; "
"try different args or give your final answer")
seen.add(sig)
return ("ok", None)
return guard
guard = make_guard(max_steps=3)
for name, args in [("lookup", '{"city":"Tokyo"}'),
("lookup", '{"city":"Tokyo"}'),   # exact repeat
("lookup", '{"city":"Osaka"}'),
("lookup", '{"city":"Kyoto"}')]:   # 4th call -> over the cap
print((name, args), "->", guard(name, args))
## Output (deterministic):
('lookup', '{"city":"Tokyo"}') -> ('ok', None)
('lookup', '{"city":"Tokyo"}') -> ('nudge', 'error: already called with these exact args; ...')
('lookup', '{"city":"Osaka"}') -> ('ok', None)
('lookup', '{"city":"Kyoto"}') -> ('stop', 'stopped: hit max_steps')
In a real loop you'd feed the
nudge
string back as the tool result (the model reads "stop repeating yourself" and
tries something else) and
break
on
stop
. Repeated-call detection is what turns a stuck agent into one that either
escapes or quits cleanly — far better than letting
max_steps
quietly eat your token budget while it spins.

10.7. A full transcript, annotated
Here is one complete multi-step run laid out as a transcript — the thing you'll stare at when debugging. Read it top
to bottom; every later turn sees the whole history above it.
[user]       "What is 18 * 7, and how many letters in the result spelled out?"
[assistant]  tool_calls = [ calculator(id=A, args='{"expression": "18 * 7"}') ]
(no text content — the request IS the message)
[tool A]     "126"                       <- you ran calculator, tagged by id A
[assistant]  tool_calls = [ char_count(id=B, args='{"text": "one hundred twenty-six"}') ]
(it used the 126 it never computed, then spelled it out itself)
[tool B]     "21"                         <- you ran char_count, tagged by id B
[assistant]  "18 * 7 is 126, and 'one hundred twenty-six' has 21 letters
and spaces (18 letters)."  <- NO tool_calls -> loop STOPS here
Three things to notice. (1) The stop signal is structural, not a magic word: the loop ends the instant an assistant turn
arrives with no
tool_calls
## . (2) Each
tool
message is matched to its request by
id
, never by position. (3) The
model chained two tools — the second call depended on the first's result — which is only possible because the
result was appended to the history before the second model turn. Drop the
tool
append and the chain breaks.
10.8. Symptom → fix
When an agent misbehaves, the cause is almost always one of these. Keep this table next to your HW5 loop:

SymptomLikely causeFix
TypeError: argument after
** must be a mapping
unpacked
arguments
## (a
JSON string) directly
json.loads(call.function.arguments)
first
Loop never ends, re-calls the
same tool
forgot to append the
role:"tool"
result
append one
tool
message per call, tagged by
id
Loop ends, but answer
ignores the tool result
appended the result but
never called the model
again
after appending tool messages, loop back for
another turn
message.tool_calls
is
empty /
## None
a "reply with ONLY JSON"
system prompt
suppressed native calls
## (§4)
drop the JSON-only prompt; use
tools=[...]
or
the fallback, not both
## Second
tool
message
rejected / history invalid
answered only one of
several parallel calls
append a
tool
message for every
call.id
in
the turn
Model invents a tool that
doesn't exist
tool list too big or
descriptions overlap
shrink + sharpen descriptions;
dispatch
returns
"unknown tool"
so it recovers
Crash the moment a tool
errors
tool raised into the loopcatch in
dispatch
, return an error string (§10.4)
Agent spins, burns tokens,
never finishes
no cap / no progress
check
max_steps
+ repeated-call detection (§10.6)
Tool calls vary run-to-run,
can't reproduce a bug
temperature
> 0 on the
dispatch call
set
temperature=0
for every agent decision
## (§8.1)

Key terms
Tool / function calling — letting the model request that your code run a named function with structured
arguments.
Tool schema — the JSON-Schema description (name, description, parameters) you advertise so the model
knows a tool exists and how to call it.
tool
message — a message (
role: "tool"
) carrying a function's result back to the model, tagged with the
originating call's id.
Agent loop — repeating the observe → think → act cycle until a stop condition.
ReAct — a loop pattern that interleaves an explicit reasoning thought with each action.
Guardrail — a limit or check (max steps, budget, arg validation, confirmation) that keeps the loop safe and
bounded.
Tool registry — a
name → function
dict (and parallel specs) that lets one
dispatch()
look up the right
function instead of an
if/elif
ladder (§10.1).
tool_choice
— the knob that controls calling:
## "auto"
(model decides),
## "none"
(answer in prose), or a named
function (force that one call) (§10.1).
Parallel tool calls — several
tool_calls
in one assistant turn; each needs its own
role:"tool"
reply, matched
by
tool_call_id
## (§10.3).
Repeated-call detection — a no-progress guard that spots an identical
(name, args)
call and nudges or stops
instead of re-running it (§10.6).
## Practice
- Run the tiny agent (§7) and the single round-trip (§5). Confirm the §7 trace is identical across two runs — that's
temperature=0
. Then raise it to
## 1.0
and run a few times; do the tool calls ever vary?
- Add a third tool — e.g.
string_length(text)
— register it in
## TOOLS
, write its schema, and ask a question that
needs all three.

## 3. Set
max_steps=1
and ask a two-tool question. Confirm the loop hits the termination guardrail and returns
"stopped: hit max_steps"
## .
- Break the loop on purpose: comment out the line that appends the
tool
message and observe the model re-
calling the same tool. Then put it back.
- Trigger the recovery path: ask
lookup
for a city not in
fake_db
(e.g. "What's the weather on Mars?"). Watch it
return
"no data"
and the agent answer sensibly. Then make
dispatch
raise instead of returning an error string
and see the loop crash — that's why we return errors.
- Self-check: without looking, list the four message roles in a native tool-calling run and what ends the loop.
(Answer:
user
## ,
assistant
## (with
tool_calls
## ),
tool
## ,
assistant
(final); the loop ends when the assistant
returns no tool call.)
- Start HW5 — Query Construction & Tool-Calling Agents: give the model 2–3 tools and a multi-step task, with
a
max_steps
cap and argument validation that returns a readable error string on every call.
- HW5 tool-design check. Before wiring the loop, audit your 2–3 tools against this list — it's what separates an
agent that works from one that flails: pair makes the model dither). concrete example, not just what it is. string**
(never raises into the loop) — the recovery path from §7. instead of billing you.
Small & orthogonal: each tool does one thing; no two overlap (an overlapping
Described like a prompt: the
description
says when to reach for it, with a
Self-validating: every tool checks its own args and **returns a readable error
Bounded: a
max_steps
cap and a no-progress guard so a confused agent stops
## 9. The
json.loads
drill (§10.2). Without running anything, predict what
add(**'{"a": 1, "b": 2}')
does (hint:
## **
over a string), then run it and confirm the
TypeError
. Now fix it with
json.loads
and get
## "3"
. Burn this
in — it's the bug you'll hit most in HW5.
- Parallel-call bookkeeping (§10.3). Run the §10.3 example. Then delete the
messages.append({"role": "tool",
## ...})
line for one of the two calls and re-run the final model call. Confirm it fails — every parallel
call.id
must be answered before the history is valid again. Restore the line.

- Make a good error string (§10.4). Take the
get_population
example and change its error to a bare
## "error"
with no detail. Re-run and watch the agent flail or give up. Then restore the version that lists the known cities and
watch it recover. The lesson: the error message is feedback you're writing for the model.
- Format for the reader (§10.5). Change
search_users
to return
str(rows)
(Python
repr
) instead of
json.dumps(...)
. Ask the model to "list the user names"; compare how cleanly it answers from the JSON
version versus the
repr
. Which is easier for it to parse?
Further reading
OpenAI — Function calling guide
Anthropic — Tool use (function calling) overview
Yao et al. — ReAct: Synergizing Reasoning and Acting in Language Models
LiteLLM — Function calling across providers
OpenAI — Parallel function calling &
tool_choice
Python docs —
json.loads
and the JSON ↔ dict boundary