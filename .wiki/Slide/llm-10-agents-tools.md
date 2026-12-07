BUILDING LLM-POWERED APPLICATIONS · LECTURE 10 Agent & Tool Calling 

Give the model hands: let it call your functions, read the result, and keep going until it's done. 

Press `F` for fullscreen · navigate with ← → 

# The pivot into agents 

So far 

Prompting & structured output (1–2) Backend, streaming UI (3–4) Vectors → RAG → eval (5–7, 9) The model read context you chose for it. 

### Today 

The model gets to act: it asks your code to run a function, sees the result, and decides what to do next — the core loop behind every agent. By the end you can: (1) trace one tool-call round-trip through the message history, and (2) write an observe→think→act loop that stops cleanly and recovers from a bad call. → HW5. 

You ask gemma-4-E4B-it (no tools, plain chat): "What is today's date, and what's 4831 * 7702?" What actually happens? 

It gives today's real date and the exact product 

It guesses a plausible-but-wrong date and an arithmetic answer that's often slightly off ✓ 

It refuses both because it has no internet 

It returns today's date but says it cannot multiply 

#### Why Tools 

```
# WHY tools exist: watch the bare model FAIL at exact arithmetic. It predicts
# plausible digits -- it does not compute. The fix is not a bigger model or a
# cleverer prompt; it's handing the multiply to code that's actually good at it.
from openai import OpenAI
```

```
client =OpenAI()
MODEL ="gemma-4-E4B-it"
```

```
q ="What is 4831 * 7702? Reply with only the number."
plain = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": q}],
    temperature=0,
```

```
).choices[0].message.content
```

```
print("model says:", plain.strip())
print("actually  :", 4831*7702)   # computed by your CPU, not the model
```

# What is a "tool"? 

A tool is just a function the model can ask you to call, described by a JSON schema. 

The model can't run code It only emits text. So it never executes anything itself — it requests a call by naming a tool and its arguments. 

You stay in control Your code runs the function, validates the args, and feeds the result back. The model never touches your system directly. 

Tools turn a text generator into something that can search, calculate, query a DB, or call an API. 

# Describing a tool: the schema 

You pass a list of tool definitions in `tools=` . Each one names the function and types its parameters with JSON Schema: 

```
{
"type": "function",
"function": {
"name": "calculator",
"description": "Evaluate a math expression like '12 * 8'.",
"parameters": {
"type": "object",
"properties": {
"expression": {"type": "string"}
      },
"required": ["expression"]
}
```

The description is a prompt — it's how the model decides when to use the tool. Write it well. 

# The trap: **`arguments`** is a string 

When the model requests a call, the arguments come back as a JSON string — not a Python dict: 

`# what message.tool_calls[0].function.arguments actually IS '{"expression": "12 * 8"}' #` ← `a str, note the quotes # so you MUST parse it before calling your function args = json.loads(call.function.arguments)   # {'expression': '12 * 8'} result = calculator(**args)                   # now it's a dict` 

Forget the parse? 

Parse defensively 

`calculator(**"...")` raises — a string isn't keyword args. A classic firstagent bug. 

A confused model can emit invalid JSON. Wrap `json.loads` in `try/except` and return an error string. 

# Two paths — and they're either/or 

The class model returns real `tool_calls` when you pass `tools=[...]` . That's the path you ship. 

NATIVE (SHIP THIS) PROMPTED-JSON (FALLBACK) Request assistant `tool_calls` assistant JSON text Result `role:"user" role:"tool"` , tagged by id smuggled back as Stop assistant with no `tool_calls` assistant emits `{"answer": …}` The trap: add a "reply with ONLY JSON" system prompt and you suppress the native path — `tool_calls` comes back empty. Use one path or the other, never both. 

## Roundtrip 



<!-- Start of picture text -->
User Model Your code Function<br>messages + tools=[...]<br>tool_call: calculator("12 * 8")<br>run calculator("12 * 8")<br>"96"<br>append tool message: "96"<br>"12 x 8 is 96."<br>User Model Your code Function<br><!-- End of picture text -->

The model just asked for calculator("12 * 8") and your code ran it, getting "96". To get the final answer, what do you do next? 

Append the "96" as a role:"tool" message and call the model AGAIN with the longer history ✓ 

Return "96" straight to the user — the model is done once it requested the tool 

Send "96" back as a new role:"user" message that replaces the history 

Re-run calculator until the model stops requesting it 

# Four roles in one tool-calling run 

Every native round-trip uses exactly these message roles, in this order: 

1. user — the question "How many cookies total?" 

2. assistant — with `tool_calls` no text content — the request is the message 

3. tool — the result, tagged by id `tool_call_id="c1"` , content `"96"` 4. assistant — the final answer no tool call → this ends the loop 

Every later model call sees the whole history — that's why turn 4 can use the `96` it never computed itself. 

The agent has two tools: calculator(expression) and lookup(city) **→** weather. User asks: "Is it warmer in Bangkok than 25 degrees right now?" What is the model's FIRST tool call? 

lookup(city="Bangkok") — it needs the temperature before it can compare ✓ 

calculator(expression="Bangkok > 25") — it's a comparison 

calculator(expression="25") — start from the threshold 

No tool — the model already knows Bangkok's weather 

# The round-trip is just messages 

A tool call adds two new message kinds to the history you already know: 

```
# 1. model replies, but instead of content it emits a tool_call
{"role": "assistant", "tool_calls": [
  {"id": "c1", "function": {"name": "calculator",
"arguments": '{"expression": "12 * 8"}'}}]}
# 2. YOU run it, then append the result as a tool message
{"role": "tool", "tool_call_id": "c1", "content": "96"}
```

Then you call the model again with the longer history. It reads the result and writes the final answer (or asks for another tool). 

#### Trace Roundtrip 

```
# ONE clean round-trip, traced. Watch the messages list grow 1 -> 2 -> 3 -> 4
# as: user asks -> assistant requests a tool -> YOU run it & append a tool
# message -> assistant reads the result and answers. The loop in slide 12 is
# just this, repeated.
import json
from openai import OpenAI
```

```
client =OpenAI()
MODEL ="gemma-4-E4B-it"
```

```
defcalculator(expression):
```

```
returnstr(eval(expression))   # toy only -- real tools validate the charset first
```

```
specs = [{"type": "function", "function": {"name": "calculator",
"description": "Evaluate a math expression like '12 * 8'.",
"parameters": {"type": "object",
"properties": {"expression": {"type": "string"}}, "required": ["expression"]}}}]
```

```
messages = [{"role": "user", "content": "A box holds 12 rows of 8 cookies. How many total?"}]
```

In one tool round-trip, which roles end up in the message history, in order? The model first asks for a tool, your code runs it and feeds the result back, then the model answers. 

user, assistant (asks for tool), tool (the result), assistant (final answer) ✓ 

user, tool (the result), assistant (final answer) 

user, assistant (final answer) 

user, assistant (asks for tool), user (the result), assistant (final answer) 

# From one call to an agent loop 

One round-trip is a tool call. Repeat it in a loop and you have an agent: 

Observe **→** Think **→** Act Observe the latest result Think — model picks next step Act — run the chosen tool Repeat until it answers 

ReAct 

Reason + Act: interleave a thought ("I need today's rate") with an action (call a tool). The thought keeps the model honest about why it acts. Our toy code omits the visible thought (native `tool_calls` carry no prose), so the trace shows only ACT/OBS. 

The loop ends when the model returns a normal message with no tool call — that's the final answer. 

You repeat the tool round-trip in a loop to make an agent. What tells your code the loop is DONE and it should return the answer? 

The model replies with a normal message that has NO tool call ✓ 

The model emits the literal word "DONE" in its text 

The tool returns an empty string 

You always run exactly max_steps iterations, then stop 

## Loop Sequence 



<!-- Start of picture text -->
user question<br>call model with<br>messages + tools<br>tool_calls in reply?<br>no yes<br>run each tool via<br>return final answer dispatch<br>yes<br>natural stop always returns a<br>string<br>append one<br>role:tool message<br>per call<br>step < max_steps?<br>no<br>stop: hit max_steps<br>termination<br>guardrail<br><!-- End of picture text -->

# ReAct: make the "think" visible 

Native `tool_calls` carry no prose — you can't see why the model acted. ReAct emits a thought next to each action: 

```
# prompted-JSON path (SUPPRESSES native tool_calls — §4 trade-off)
{"thought": "I need 18*7 before I can add 100",
"tool": "calculator", "args": {"expression": "18 * 7"}}
# ...observe 126, then:  {"thought": "now add 100", "answer": "226"}
```

Native path (ship this) Real `tool_calls` , no prose. Robust, production-ready. 

ReAct prose (debug this) Visible thought → see why it acted. You parse the JSON yourself. 

Same observe → think → act loop — ReAct just makes think show up in the text. 

#### React Code 

```
# ReAct, made VISIBLE. The native path hides the model's reasoning. Drop to the
```

```
# prompted-JSON convention and ask for a `thought` next to each action so you can
# WATCH it reason. NOTE: the "reply with ONLY JSON" prompt SUPPRESSES native
# tool_calls (the slide-5c trade-off) -- so here you parse JSON yourself and feed
# observations back as user messages.
```

```
import json
```

```
from openai import OpenAI
```

```
client =OpenAI()
```

```
MODEL ="gemma-4-E4B-it"
```

```
SYSTEM ="""You solve tasks step by step. You have one tool: calculator(expression).
Reply with ONLY a JSON object, nothing else.
```

```
To use the tool:  {"thought": "<why>", "tool": "calculator", "args": {"expression": "..."}}
When done:        {"thought": "<why>", "answer": "<final answer>"}"""
```

```
defcalculator(expression):
```

```
ifnotset(expression) <=set("0123456789+-*/(). "):   # validate untrusted args
return"error: only numbers and + - * / ( ) allowed"
```

PREDICT → RUN → MODIFY 

# Before you run the agent loop 

The next slide runs an agent on `"What's 18 * 7, and what's the weather in Tokyo?"` with two tools ( `calculator` , `lookup` ). Commit to all three: 

- (a) Which tool does it call first, with what args? 

- (b) How many model calls happen before the final answer? 

- (c) What ends the loop — a natural stop (no tool call) or `max_steps` ? 

Write all three down, then run. On a small model the loop may not stop cleanly — which is exactly why `max_steps` exists as a backstop. 

#### Agent Loop 

```
# A tiny agent loop using NATIVE tool calling -- the real OpenAI-style path,
# verified to work on gemma-4-E4B-it here. We pass tools=[...], read
# resp.choices[0].message.tool_calls, run the tool, and feed the result back as
# a role:"tool" message, then loop. (NOTE: do NOT add a "reply only with JSON"
# system prompt -- that SUPPRESSES native tool_calls. See the fallback note below.)
import json
from openai import OpenAI
```

```
client =OpenAI()
MODEL ="gemma-4-E4B-it"
```

```
# --- the actual tools: plain Python functions ----------------------------
defcalculator(expression):
```

```
# safety guardrail: validate args. Only digits + arithmetic, never raw eval.
ifnotset(expression) <=set("0123456789+-*/(). "):
raiseValueError("only numbers and + - * / ( ) allowed")
```

# Dispatching among many tools 

Don't grow an `if/elif` ladder. Use a registry: one dict, one `dispatch()` , adding a tool is one entry. 

```
def add(a, b):      returnstr(a + b)
def to_upper(t):    return t.upper()
TOOLS = {"add": add,
"to_upper": to_upper}
def dispatch(name, raw):
if name not in TOOLS:
returnf"error: unknown {name!r}"
    args = json.loads(raw or"{}")
returnstr(TOOLS[name](**args))
```

```
tool_choice
```

"auto" — model decides (default) "none" — must answer in prose {name:…} — force one tool A final "none" turn can't loop back into another call — handy for a closing summary. 

Look up by name; never branch per tool. The `required` list should be derived from the properties so it can't drift. 

# **`arguments`** is a JSON string, not a dict 

The #1 tool-calling bug. The API hands you a string that looks like a dict. Unpack it raw and you get a confusing error, not a useful one: 

```
raw = call.function.arguments     # '{"a": 18, "b": 7}'  <- a STRING
# WRONG: ** over a str iterates its characters as keys
add(**raw)        # TypeError: argument after ** must be a mapping
# RIGHT: parse the JSON string into a real dict FIRST
args = json.loads(raw)            # {'a': 18, 'b': 7}  <- a dict
add(**args)                       # add(a=18, b=7) -> "25"
```

Do it once, inside `dispatch()` , wrapped in `try/except json.JSONDecodeError` — a small model sometimes emits almost-valid JSON, and one bad token shouldn't kill the loop. 

# Parallel tool calls 

Ask "What's 18 × 7, and the weather in Tokyo?" and this model emits both calls in a single assistant message: 

```
user       "What's 18 * 7, and the weather in Tokyo?"
assistant  tool_calls=[calculator(id=A), lookup(id=B)]   # no text
tool       tool_call_id=A  "126"
tool       tool_call_id=B  "18C, clear"
assistant  "18 * 7 is 126, and Tokyo is 18C, clear."
```

One assistant message can carry several calls, so you append one `tool` message per call, each matched by its `tool_call_id` — answer every id before the next model turn, or the history is invalid. A model that called them one-at-a-time would just interleave more `assistant` → `tool` turns — same roles, more steps. 

#### Recover Bad Call 

```
# Why dispatch() returns an ERROR STRING instead of raising: a bad tool call
# becomes one more observation the agent can READ and recover from -- not a crash.
# Here we force a bad first call, feed the error back, and watch it self-correct.
import json
from openai import OpenAI
```

```
client =OpenAI()
MODEL ="gemma-4-E4B-it"
```

```
defcalculator(expression):
ifnotset(expression) <=set("0123456789+-*/(). "):
raiseValueError("only numbers and + - * / ( ) allowed")
returnstr(eval(expression))
```

```
specs = [{"type": "function", "function": {"name": "calculator",
"description": "Evaluate a math expression like '12 * 8'.",
"parameters": {"type": "object",
"properties": {"expression": {"type": "string"}}, "required": ["expression"]}}}]
```

#### Error Recovery 

```
# Feed a tool's ERROR back as the tool result -- don't let it raise into the loop.
```

```
# We FORCE a bad first call (a country, not a city) and watch the model recover.
```

```
# Deterministic at temperature=0. Native tool_calls path on gemma-4-E4B-it.
import json
```

```
from openai import OpenAI
```

```
client =OpenAI()
```

```
MODEL ="gemma-4-E4B-it"
```

```
defget_population(city):
```

```
    db = {"tokyo": 37, "bangkok": 11, "paris": 11}        # millions
    key = city.strip().lower()
```

```
if key notin db:                                     # a readable, helpful error
raiseKeyError(f"no data for {city!r}; known cities: {sorted(db)}")
returnf"{db[key]} million"
```

```
tool_specs = [{"type": "function", "function": {"name": "get_population",
```

Your dispatch() catches a bad calculator call and appends {"role":"tool", "content":"error: only numbers and + - * / ( ) allowed"}. At temperature=0, what does the agent most likely do next? 

Read the error from the history and retry calculator with a valid expression like "144 / 12" ✓ 

Crash, because an error string in a tool message is malformed 

Repeat the exact same bad call forever, since nothing changed 

Ignore the error and answer in prose without computing 

Your agent keeps calling lookup("Tokyo") over and over and never finishes. You DID append a tool/result message each time. Most likely cause? 

The model never emits the no-tool-call / final-answer stop signal, so only max_steps ends it ✓ 

temperature is too low — raise it so the model gets creative 

You forgot to pass tools=[...], so the model can't see the tool 

lookup returned a string instead of a dict, which the loop can't parse 

Your dispatch does `args = call.function.arguments; TOOLS[name] (**args)` and crashes with `TypeError: argument after ** must be a mapping`. What's wrong? 

`arguments` is a JSON string, not a dict — call `json.loads(...)` on it before unpacking with ** ✓ 

The tool name isn't in TOOLS, so the lookup returns None 

You forgot to pass tools=[...] in the request, so there are no arguments 

temperature is too high, so the model returned malformed arguments 

Termination & guardrails An agent that loops forever is a bug — and a bill. Bound it. 

Stop conditions No tool call → final answer max_steps cap (e.g. 5) Budget: token / call limit 

Safety Validate args before running Allow-list tools & actions Confirm dangerous calls (delete, pay, email) 

The model requests; your code decides. Treat every tool call as untrusted input. 

Why **`temperature=0`** for dispatch Every example here passes `temperature=0` . Tool selection is control flow, not creative writing — you want the opposite of variety: 

What 0 buys you 

Reproducible traces — same question, same run, easy to test Fewer hallucinated tool names Fewer malformed arguments 

What higher temp costs Variety you don't want in a loop Occasional calls to tools that don't exist Flaky, hard-to-debug runs 

Raise temperature for brainstorming prose; keep it at 0 for the agent's decisions. 

Which of these is a TERMINATION guardrail (stops the loop) rather than a SAFETY guardrail (limits what a call may do)? 

max_steps cap on iterations ✓ 

Validating arguments before running the tool 

Allow-listing which tools exist 

Requiring human confirmation before a delete 

Symptom **→** fix: keep this next to your loop 

SYMPTOM FIX `** must be a mapping json.loads(call.function.arguments)` before unpacking `id` Loop never ends, re-calls same Append a `role:"tool"` result, tagged by tool Answer ignores the tool result After appending, call the model again `tool_calls` empty / None Drop the "reply ONLY JSON" prompt — it suppresses native calls History invalid after parallel calls Answer every `call.id` in the turn Crash the instant a tool errors Catch in `dispatch` ; return an error string Spins, burns tokens, never `max_steps` + repeated-call detection finishes Almost every agent bug is one row here. Most are bookkeeping, not the model. 

# What goes wrong 

Vague tool descriptions. If the model can't tell when to use a tool, it won't — or it'll use the wrong one. The description is a prompt. Forgetting to append the tool result. Skip the `tool` message and the model loops, re-calling the same tool forever. 

Trusting the arguments. The model can emit bad or malicious args — validate before you run. 

No step cap. A confused agent burns your budget. Always bound the loop. Too many tools. A huge tool list confuses the model; keep it small and task-focused. 

# HW5 tool-design checklist 

Before wiring the loop, audit your 2–3 tools. This is what separates an agent that works from one that flails: 

Small & orthogonal — each tool does one thing; no two overlap (overlap makes the model dither). 

Described like a prompt — the `description` says when to reach for it, with a concrete example. 

Self-validating — every tool checks its own args and returns a readable error string; never raises into the loop. 

Bounded — a `max_steps` cap plus a no-progress guard, so a confused agent stops instead of billing you. 

The recurring principle: the model requests, your code decides. Every tool boundary is a place to validate, log, and refuse. 

##### THINK · PAIR · SHARE 

# Design tools for a trip planner 

A user asks your agent: `"I have 5000 baht. Can I afford 3 nights in Tokyo right now?"` With a partner, sketch the 2–3 tools you'd give it: 

- (a) Name + one-line description (the when-to-use prompt) for each tool. 

- (b) What args does each take, and what does it return — as a string? 

- (c) In what order does the agent call them, and what ends the loop? 

Watch for overlap: if two tools could both answer "is it affordable?", the model will dither. Keep each one small and orthogonal. 

In your HW5 agent, the model returns a tool call with args {"expression":"weather in Tokyo"} and your code crashes. Per this lecture, what is the RIGHT fix? 

Validate args in the tool and return an error string the model can read and recover from ✓ 

Add 'please send valid arguments' to the system prompt and hope 

Wrap the whole agent in try/except and return 'something went wrong' 

Raise max_steps so it has more tries 

Recap & what's next You can now 

### Next lecture 

Define a tool with a JSON schema Trace the call → run → tool-message round-trip Write an observe → think → act loop Add stop conditions & guardrails 

Lecture 11 

Agentic RAG & SQL-based RAG — let the agent decide when to retrieve, and answer from a database with generated SQL. 

Read the lecture notes, then start HW5 — Query Construction & Tool-Calling Agents. 

