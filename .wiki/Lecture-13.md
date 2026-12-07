

KMITL CoursesCoursesGetting StartedMy EnrollmentsMy ProgressProfile
v b203f35
Siwaphat · student
Sign out
Lecture 13: Agentic code execution and
coding assistant
Agents that write and run code.
## ▶ Slides
## ⤓ PDF
## Lecture 13 — Agentic Code Execution & Coding Assistant
 This session is online — Google Meet. Tuesday, September 29 · 9:00 am – 12:00 pm (Asia/Bangkok). Join
the video call —
meet.google.com/mqk-uwos-pjy
. Or dial in:  (US) +1 669-221-4631 , PIN:     424 705 672 #.
Goal of this lecture: give an agent the ability to write and run code — safely. You will learn why code execution
unlocks data analysis, math, and self-correction; why running model output is dangerous and how a sandbox
contains it; and how to build a coding-assistant loop that generates code, runs it, reads the error, and fixes itself
until the tests pass.
▶ Hands-on (Colab): Open the companion notebook and run the whole loop — a deterministic stubbed
version of generate → run → read → fix, then the live one on the class model (watch it re-derive the
pct()
fix
from a real traceback), plus the over-restricted-builtins trap, visible-vs-hidden tests, and the escalation policy.
The stubbed/stdlib cells run with no key; the live loop needs your course API key (Profile → API key).
By the end you should be able to run LLM-generated code in a sandbox with sensible resource limits, and implement
a self-correcting "code-fixing" agent loop with a bounded number of retries.
This lecture builds directly on Lecture 10 (Agents & Tool Calling) — a coding assistant is a tool-using agent whose
most important tool is run this code. It also uses the very sandbox that powers the Scratch page and code slides you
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

have been running Python on all term.
- Why give an agent code?
Language models are next-token predictors (Lecture 1). That makes them excellent at describing a computation and
surprisingly bad at performing one. Ask an LLM to add two ten-digit numbers, sort a list of 200 items, or count the
vowels in a paragraph, and it will produce a plausible-looking answer that is often wrong — because it is pattern-
matching, not calculating.
The fix is simple and powerful: let the model write code and run it. A Python interpreter does not guess that
## 198473
## * 7711
is some number that looks right; it computes the exact value. Once an agent can run code, a whole class of
tasks opens up:
Math and data analysis — real arithmetic, statistics, parsing CSV/JSON, aggregations, plots.
File and text transforms — read a file, reshape it, write the result.
Self-correction — run the code, observe that it failed, and fix it. This is the single biggest reason to give an agent
code: it can check its own work against an objective signal (the program ran, or it didn't).
This is the same pattern behind real coding assistants and "code interpreter" tools: the model is the planner and
author; an execution environment is the ground truth that keeps it honest.
The catch is the title of the next section.
- Executing model output is dangerous
The moment your program runs text the model produced, you are executing code you did not write and cannot
fully predict. The model might be wrong, or it might be manipulated — a document, a webpage, or a "test file" the
agent reads can contain instructions (a prompt injection) that steer it into writing harmful code.
Treat all generated code as untrusted. Concretely, code from a model could:
Delete or corrupt files (
shutil.rmtree
## ,
os.remove
, overwriting data).

Read environment variables and credentials and exfiltrate them over the network.
Make outbound calls to an attacker-controlled server (download a payload, leak data).
Consume unbounded CPU/memory or spin forever (a denial-of-service against your own machine).
## Never
exec()
model output on your own host. A successful run must be a survivable event — at worst you
throw away a container, not your laptop.
The defence is a sandbox: an isolated environment with strict limits, where the worst case is bounded.
- Anatomy of a sandbox
A good code sandbox combines several independent layers. None is sufficient alone; together they make execution
safe-by-default.
Map each control to the specific attack it stops — that is how you reason about whether your sandbox is actually
safe:
ControlWhat it doesThe attack it stops
## Isolation
A throwaway container, microVM, or gVisor
sandbox with no access to the host
filesystem
shutil.rmtree('/')
/ reading other users' data
— hostile code can't reach your real machine
Time limitWall-clock timeout per run (e.g. 30s)
An infinite loop (
while True: pass
) or a fork
bomb that never returns
## Memory
limit
Hard cap (e.g. 256 MiB)
Memory exhaustion, e.g.
x = [0] * 10**12
crashing the host
## Network
off
No outbound network by default
## Exfiltration (
POST your secrets to
attacker.com
) and download-and-run of a
payload

ControlWhat it doesThe attack it stops
No secrets
inside
Don't mount API keys/credentials
There is simply nothing valuable to steal even if
the code runs
Output cap
Limit on stdout/stderr size and process
count
A log-flood / disk-fill that bounds the blast radius
A few important nuances:
## Restricting
## __builtins__
in
exec()
is not a security boundary. It stops accidental use of
open
## /
## __import__
## ,
but a determined payload can escape pure in-process restrictions. In-process limits are a convenience, not a
sandbox. Real isolation comes from the OS/container layer (containers, gVisor, microVMs).
Don't over-restrict, either. A namespace that exposes only
{range, len, list}
gives misleading errors: the
model's correct answer using
max
or
sorted
dies with a
NameError
, and you waste retries "fixing" a problem
your sandbox invented rather than a real logic bug. Allow the builtins the task legitimately needs (
max
## ,
min
## ,
abs
## ,
sorted
## ,
set
, ...) so failures reflect the model's logic, not your guard. The real safety is the OS/container
layer, not a short builtins list.
Isolation options, roughly weakest → strongest: a separate process → OS containers (Docker/Firecracker
images) → a syscall-filtering runtime like gVisor → a full microVM. Pick based on how hostile your inputs are.
Network is the highest-value control. With the network off, an exfiltration attempt simply fails, and prompt-
injected "download and run this" can't.
- A real sandbox in practice: Piston
You have been using a real sandbox all term. The Run button on every code slide and the Scratch page do not run
Python on your laptop — they forward it to Piston, an isolated code executor running in our cluster.
The shape is a small backend runner service that forwards each submission to Piston and bounds it. The relevant
properties:

Each run is a fresh, throwaway process with no host filesystem and no shared state between runs or users —
that isolation is Piston's, not the service's.
A wall-clock timeout (~30s), a memory cap (256 MiB), and a per-user rate limit (30 runs/minute) bound every
run. These three are the kind of limits the runner service sets.
The network reaches only the LLM proxy — an egress allow-list enforced at the cluster layer (a network policy,
not the runner service). This is the load-bearing control: the runner injects the proxy key into the sandbox env so
OpenAI()
just works, which means the code can read that key — but with nowhere else to send it, an exfiltration
attempt simply fails. (One shared proxy key is the simplest version; per-user keys make even a leaked key low-
value.)
This is exactly the shape your own coding agent needs when it runs model-written code: isolate it, limit it, and keep
secrets out of it. Piston is a concrete example of the pattern to copy.
- Tools for a coding agent
From Lecture 10, an agent uses tools: your code exposes functions the model can call, runs them, and feeds the
results back. A coding assistant is mostly three tools:
read_file(path)
— inspect existing code, a spec, or a failing test before changing anything.
run(code)
— execute code in the sandbox; return stdout, stderr, and exit status.
run_tests()
— run assertions or a test suite; the pass/fail signal is what tells the loop whether to stop.
The pattern is identical to any tool-using agent: the model proposes a call, your code executes it (inside the sandbox),
and the output becomes the next piece of context. The output is the feedback the model needs to improve —
without it, the model is coding blind.
# A tool is just a function plus a description the model can see.
def run(code: str) -> str:
"""Execute Python in the sandbox; return combined stdout/stderr."""
return sandbox_execute(code)   # forwards to Piston, never runs locally

Two ways to wire this up. The worked loop in §6 uses a simpler reply-with-code convention: the model just replies
with code in a fenced block, and your loop
exec()
s it. That is the right shape when the model's only job each turn is
"write the function". But when the model needs to drive several tools itself — read a file, then run code, then run
tests, choosing which and when — use the native
tools=
path from Lecture 10: register
run(code)
as a real tool,
and the model returns
tool_calls
that your loop dispatches. A native
run
tool is just the function above plus a
JSON schema:
run_tool = {"type": "function", "function": {
## "name": "run",
"description": "Execute Python in the sandbox and return stdout/stderr.",
## "parameters": {"type": "object",
## "properties": {"code": {"type": "string"}}, "required": ["code"]}}}
# pass tools=[run_tool]; read resp.choices[0].message.tool_calls; run them; feed
# each result back as a role:"tool" message (exactly like L10's agent loop).
Rule of thumb: one fixed step per turn → reply-with-code; the model orchestrates many tools → native
tools=
## .
- The self-debugging loop
The heart of a coding assistant is a loop: generate → run → read → fix, repeated until the tests pass.
- Generate — ask the model for code that satisfies a spec.
- Run — execute it in the sandbox and run the tests.
- Read — on failure, capture the traceback / assertion message.
- Fix — send the broken code and the exact error back to the model and ask for a corrected version.
- Repeat — until the tests pass, or a retry cap stops you.
The single most important ingredient is step 3: feed the real error back. Models are dramatically better at fixing code
when they can see exactly how it failed (
IndexError: list index out of range
at a specific line) than when told
only "it didn't work". The traceback is the gold.

Two rules keep the loop safe:
Always cap retries. Without a limit, a loop can burn tokens forever and may never converge. Three to five
attempts is usually plenty; if it can't fix it, surface the failure to a human.
Trust the tests, not the model's word. "It works now" means the suite is green — not that the model claimed
success.
A worked self-correcting loop
Here is the loop end-to-end using only the standard library and the
openai
client. It asks the model for a function,
exec()
s it in a restricted namespace (a toy in-process guard — the real safety is that this whole program runs inside
Piston), runs assert-based tests, and on failure feeds the full traceback back and retries up to three times.
The task is chosen so attempt 1 fails on a genuine logic bug, not a sandbox artefact:
pct(part, whole)
must round
to the nearest integer with
## .5
rounding up. The model's confident first answer,
int(part / whole * 100 + 0.5)
, is
the textbook trick — but it has a real floating-point bug:
## 23/40*100
is
## 57.4999...
in float, so
## + 0.5
lands at
## 57.999...
and
int()
truncates to
## 57
, not
## 58
. The failing assertion (
got 57, expected 58
) is exactly the signal the
model needs to fix it.
import traceback
from openai import OpenAI
client = OpenAI()
## MAX_ATTEMPTS = 3
SPEC = ("Write a function `pct(part, whole)` that returns what percentage `part` is of "
"`whole`, rounded to the NEAREST integer, where a value ending in exactly .5 "
"rounds UP. Example: pct(1, 8) is 12.5%, which rounds to 13. Assume whole > 0.")
## TESTS = [
("pct(1, 8)", 13),     # 12.5% -> 13 : the visible, easy case (attempt 1 passes this)
("pct(3, 8)", 38),     # 37.5% -> 38 : float is exact here, also passes
("pct(23, 40)", 58),   # HIDDEN: true 57.5% but float reads 57.4999... -> attempt 1 gives 57

("pct(29, 200)", 15),  # HIDDEN: true 14.5% but float reads 14.4999... -> attempt 1 gives 14
## ]
# Allow the builtins a reasonable solution legitimately needs, so a CORRECT answer
# does not die on a NameError. An over-restricted namespace produces misleading
# NameErrors that hide the real logic bug.
## SAFE_BUILTINS = {
"range": range, "len": len, "list": list, "int": int, "float": float,
"round": round, "abs": abs, "min": min, "max": max, "sum": sum, "sorted": sorted,
## }
def extract_code(text):
# Good-enough-for-a-toy fence stripping; production uses a regex. Handles
# ```py / ```python / bare ``` fences.
if "```" in text:
block = text.split("```")[1]
for tag in ("python", "py"):
if block.startswith(tag):
block = block[len(tag):]
break
return block.strip()
return text.strip()
def looks_like_code(text):
# If the model replied with prose (no fence) that doesn't even compile, treat it
# as "no code" and ask again — never exec() prose blindly.
try:
compile(text, "<model>", "exec")
return True
except SyntaxError:
return False

def ask(messages):
resp = client.chat.completions.create(
model="gemma-4-E4B-it", temperature=0, messages=messages)
return resp.choices[0].message.content
def run_tests(code):
ns = {}
# A restricted namespace is a convenience guard, NOT a security boundary —
# the real isolation is that this runs inside the Piston sandbox.
exec(code, {"__builtins__": SAFE_BUILTINS}, ns)
for call, expected in TESTS:
got = eval(call, ns)
assert got == expected, f"{call} -> {got!r}, expected {expected!r}"
messages = [
{"role": "system", "content": "You are a terse Python coding assistant. Use ONLY "
"builtins, no imports, no comments or docstrings. Reply with ONLY the function "
"code in a fenced block."},
{"role": "user", "content": SPEC},
## ]
for attempt in range(1, MAX_ATTEMPTS + 1):     # bounded retries — never loop forever
raw = ask(messages)
code = extract_code(raw)
messages.append({"role": "assistant", "content": raw})
if not looks_like_code(code):              # model returned prose / no code
print(f"--- attempt {attempt}: no runnable code, asking for a fenced block ---")
messages.append({"role": "user",
"content": "Return ONLY the function code in a fenced ```python block."})
continue
print(f"--- attempt {attempt} ---\n{code}")
try:

run_tests(code)
print("All tests passed.")
break
except Exception:
err = traceback.format_exc()           # the FULL traceback...
print(f"FAILED: {err.strip().splitlines()[-1]}")  # ...short line to stdout
messages.append({"role": "user",       # ...but the FULL error back to the model
"content": f"That failed:\n{err}\nFix the function. Reply with ONLY the code in a fenced bloc
else:
print(f"Gave up after {MAX_ATTEMPTS} attempts.")  # for/else: ran out of retries
Run this on the Lecture 13 code slide. At temperature 0 it usually shows genuine self-debugging: attempt 1 emits the
buggy
int(... + 0.5)
and fails
pct(23, 40)
; fed the assertion, a later attempt switches to integer arithmetic
## (
int((part * 100 / whole) + 0.5)
or
(part * 200 + whole) // (whole * 2)
) and passes. But it's still a 4B model
— it may fix it on attempt 1 (no debugging shown) or, rarely, not converge. To study the loop's mechanics without
that variance, run the
## 14a-self-debug-stub
slide first: it's the identical loop with the model stubbed out by a
scripted list of attempts, so generate → run → read → fix is 100% reproducible. Then run the live version and watch a
real model re-derive the same fix. Notice that the conversation grows: each failed attempt appends the broken code
and its traceback, so the model accumulates context about what didn't work. That growing history is the self-
debugging signal.
Three points of loop hygiene this toy glosses over:
The conversation grows without bound. Every retry appends the broken code and a full traceback. Over many
attempts that balloons the prompt (and the bill). In production, truncate or summarise old attempts — keep the
latest failing code and error, drop the rest.
The model can OVERFIT to the visible tests. If it can see every assertion, it may special-case them (
if xs ==
[9, 9, 2]: return 18
) instead of solving the problem. Hold back a hidden test the model never sees and run it
last — exactly what the
pct(23, 40)
## /
pct(29, 200)
cases do here.

Handle "no code". If the model replies with prose, don't
exec()
it; detect it (it won't
compile()
) and ask again
for a fenced block, as
looks_like_code
does.
The loop may not converge — that's a first-class outcome, not a bug. A small model can miss the fix every
attempt. The retry cap bounds the cost; it does not guarantee success. When the cap is hit, escalate deliberately
rather than retrying blindly: raise temperature for more diverse attempts, switch to a stronger model, simplify the
spec, or — the safe default — surface the last failing code and error to a human. "Gave up after N attempts"
must lead somewhere.
- Putting it together with a sandbox
The toy above runs inside Piston, so
exec()
is already contained. In your own application you would replace the in-
process
exec()
with a call to a real sandbox service:
def run_tests(code: str) -> tuple[bool, str]:
# send code + tests to the sandbox; capture the result
result = sandbox_execute(code + "\n" + TEST_HARNESS)  # isolated, time/mem-limited, network-off
return (result.exit_code == 0), result.output
Everything else — the prompt, the retry cap, feeding the error back — stays the same. The architecture is: model
writes, sandbox judges, error informs the next attempt. Keep secrets out of the sandbox, keep the network off,
and keep a human-visible failure path for when the loop gives up.
- A wider toolkit for the self-debugging loop
§6 gave you the loop end-to-end. This section deepens it: a fully runnable, deterministic version you can paste into the
code slide with no API call, the test-driven variant, the isolation ladder in concrete terms, the over-restriction failure
mode worked out, an escalation policy for non-convergence, and a symptom → fix table for when the loop
misbehaves.
8.1 The loop with the model stubbed — run this and trace every step

The live loop in §6 depends on what a 4B model emits today. To study the mechanics with zero variance, replace the
API call with a scripted "model" that hands back canned attempts in order. The loop has no idea the replies are
canned — it still does generate → run → read → fix. This is the cheapest way to see the four phases interlock, and it
runs in the sandbox with no network.
import traceback
MAX_ATTEMPTS = 3                       # cap retries — never loop forever
# A "model" that returns scripted attempts in order. Attempt 1 is the textbook
# round-half-up trick with a real FLOATING-POINT bug; attempt 2 is the integer fix.
## SCRIPTED = [
"def pct(part, whole):\n    return int(part / whole * 100 + 0.5)",    # buggy
"def pct(part, whole):\n    return int((part * 100 / whole) + 0.5)",  # fixed
## ]
TESTS = [("pct(1, 8)", 13), ("pct(23, 40)", 58)]   # 2nd is the FP trap
class StubModel:
def __init__(self, replies):
self.replies, self.i = replies, 0
def reply(self, _messages):                    # ignores convo; next scripted reply
r = self.replies[min(self.i, len(self.replies) - 1)]
self.i += 1
return r
# Allow the builtins a correct answer legitimately needs — see §8.3 for WHY this
# matters. Under-provisioning here invents NameErrors that hide the real bug.
SAFE_BUILTINS = {"int": int, "float": float, "round": round, "abs": abs}
def run_tests(code):
ns = {}
exec(code, {"__builtins__": SAFE_BUILTINS}, ns)   # toy guard; real safety = Piston

for call, expected in TESTS:
got = eval(call, ns)
assert got == expected, f"{call} -> {got!r}, expected {expected!r}"
model = StubModel(SCRIPTED)
messages = [{"role": "user", "content": "Write pct(part, whole)."}]
for attempt in range(1, MAX_ATTEMPTS + 1):
code = model.reply(messages)
messages.append({"role": "assistant", "content": code})
print(f"--- attempt {attempt} ---\n{code}")
try:
run_tests(code)
print("All tests passed.")
break
except Exception:
err = traceback.format_exc()                  # READ: the full traceback
print("FAILED:", err.strip().splitlines()[-1])
messages.append({"role": "user",              # FIX: feed the error back
"content": f"That failed:\n{err}\nFix the function."})
else:
print(f"Gave up after {MAX_ATTEMPTS} attempts.")
Trace it: attempt 1 prints the buggy body, then
FAILED: AssertionError: pct(23, 40) -> 57, expected 58
; the
loop appends that traceback to
messages
; attempt 2 returns the integer-arithmetic version (
## 2300 / 40 == 57.5
exactly), and
run_tests
passes. The output is byte-for-byte identical every run — that is the point of stubbing the
model. Once the mechanics are clear, swap
StubModel
for a real
client.chat.completions.create(...)
call (§6)
and watch a live model re-derive the same fix from the same traceback.
8.2 Test-driven self-debug: write the tests first, let the model chase them
The loop above hard-codes
## TESTS
. A more disciplined pattern is test-driven self-debug: the human (or a separate
"spec" model) writes the asserts first, and the coding model's only job is to turn a red suite green. The tests are the

contract; the model never sees a "correct" reference solution, only pass/fail and tracebacks. Three properties make
this powerful:
The objective is unambiguous. "Make the suite green" has no wiggle room, unlike "write a good function". The
model can't argue with
AssertionError
## .
Hidden tests defeat overfitting. Show the model some asserts but hold others back and run them last. A model
that special-cases the visible tests (
if xs == [9, 9, 2]: return 18
) gets caught by the hidden ones — exactly
what the
pct(23, 40)
## /
pct(29, 200)
cases do in §6.
Tests double as regression guards. Every bug you ever fixed becomes a permanent test; the loop can't re-break it
without the suite catching it.
Concretely, the harness splits visible from hidden:
VISIBLE = [("pct(1, 8)", 13), ("pct(3, 8)", 38)]      # shown to the model in the SPEC
HIDDEN  = [("pct(23, 40)", 58), ("pct(29, 200)", 15)] # NEVER shown; run last
def run_tests(code, cases):
ns = {}
exec(code, {"__builtins__": SAFE_BUILTINS}, ns)
for call, expected in cases:
got = eval(call, ns)
assert got == expected, f"{call} -> {got!r}, expected {expected!r}"
# loop: run VISIBLE each attempt; only AFTER it's green, run HIDDEN once. A pass on
# VISIBLE but fail on HIDDEN means the model overfit — feed the HIDDEN failure back.
The rule of thumb: the tests the model can see shape what it writes; the tests it can't see measure whether it
generalised. Keep at least one of each.
8.3 Over-restricting builtins invents bugs the model can't fix

## Restricting
## __builtins__
in
exec()
feels like a safety win, but it has a sharp edge: a namespace too small
produces spurious
NameError
s, and the model burns retries "fixing" a problem your sandbox invented. Watch it
happen deterministically:
TOO_SMALL = {"range": range, "len": len}          # no max, no sorted, no int...
code = "def top(xs):\n    return max(xs)"          # a perfectly correct answer
ns = {}
try:
exec(code, {"__builtins__": TOO_SMALL}, ns)
print(ns["top"]([3, 9, 2]))
except NameError as e:
print("spurious:", e)                          # -> spurious: name 'max' is not defined
The function is correct. The error is entirely an artefact of the guard. Fed this
NameError
, the model will dutifully
rewrite
max(xs)
as a manual loop — solving a problem that never existed while the actual spec drifts. The fix is to
allow the builtins the task legitimately needs (
max
## ,
min
## ,
abs
## ,
sorted
## ,
set
## ,
sum
, ...) so that every failure reflects
the model's logic, not your guard. And remember the deeper point from §3: a short builtins list is not a security
boundary anyway — a determined payload escapes pure in-process restrictions. Real isolation is the OS/container
layer. So restricting builtins buys you almost no safety and risks real harm to the loop; keep the list generous and lean
on the sandbox.
8.4 The isolation ladder — process → container → gVisor → microVM
§3 named the isolation options weakest → strongest. Here is what each actually costs and stops, so you can pick
deliberately rather than defaulting to "Docker":

RungIsolation mechanismStopsStartupUse when
## Separate
process
OS process +
rlimit
(CPU/mem), dropped
privileges
Accidental host-state corruption;
not a hostile kernel exploit
## ~ms
Inputs are semi-
trusted (your own
model, your own
prompts)
## OS
container
Linux namespaces +
cgroups (Docker) —
shared host kernel
Filesystem/network reach if
configured tightly; a shared
kernel is still the attack surface
## ~100ms
Default for most
coding agents; pair
with network-off
gVisor
User-space kernel
intercepts syscalls
## (runsc)
Kernel-level escapes — the guest
never touches the host kernel
directly
## ~100–
## 300ms
Genuinely untrusted
code (public users,
prompt-injected
inputs)
microVM
## Hardware
virtualisation, own
kernel (Firecracker)
Almost everything short of a
hypervisor/CPU bug
## ~125ms+
Multi-tenant, hostile-
by-assumption;
strongest blast-radius
limit
The trade is isolation strength vs. startup latency and operational weight. A separate process boots in
milliseconds but shares your kernel; a microVM gives each run its own kernel at the cost of more moving parts. Two
rules cut through it: (1) the strength you need is set by how hostile your inputs are — a closed-class assistant on
trusted prompts can live in a container; a public "run my code" endpoint should assume hostility and reach for gVisor
or a microVM. (2) No matter the rung, network-off + no-secrets-inside does most of the practical work: with
nowhere to exfiltrate to and nothing worth stealing, even a kernel escape has a tiny payoff. This course's Piston sits
around the container rung with a cluster-enforced network allow-list — strong enough for class inputs.
8.5 When the loop won't converge: escalate, don't spin

The retry cap bounds cost, not success. A small model may miss the fix every attempt — non-convergence is a first-
class outcome, not a bug to paper over. When the cap is hit, escalate deliberately, cheapest lever first:
- Raise temperature for the next batch — temp 0 emits the same wrong answer every time; a little diversity may
stumble onto the fix.
- Add a hint to the prompt — paste the failing case and a nudge ("the bug is in how you round; floats aren't
exact").
- Switch to a stronger model — a bigger model for the fix turn only, keeping the cheap model for the easy first
draft.
- Simplify the spec — split one hard function into two simpler ones the small model can each solve.
- Surface to a human — the safe default. Hand over the last failing code and its traceback. "Gave up after N
attempts" must lead somewhere.
Encode this as data, not as a tangle of
if
s:
def escalate(attempt, base_temp=0.0):
# Return (temperature, model, give_up) for this attempt's retry.
if attempt <= 2:
return (base_temp, "gemma-4-E4B-it", False)      # cheap, deterministic first
if attempt <= 4:
return (0.7, "gemma-4-E4B-it", False)            # diversify before upgrading
return (0.7, "gemma-4-E4B-it", True)                 # cap hit -> escalate to a human
for attempt in range(1, 6):
temp, model, give_up = escalate(attempt)
if give_up:
print("Escalating to human: last code + traceback handed off.")
break
print(f"attempt {attempt}: model={model} temp={temp}")   # ... call + run + read + fix

The shape that matters: a policy function decides the lever, the loop just follows it, and the terminal rung is always a
clean human hand-off — never a silent infinite retry.
8.6 Symptom → fix: debugging the debugger
When your self-debugging loop itself misbehaves, the cause is usually one of a handful of patterns. Match the
symptom, apply the fix:
SymptomLikely causeFix
NameError: 'max' is not
defined
on a correct answer
## Over-restricted
## __builtins__
## (§8.3)
Add the builtins the task needs; lean on
the sandbox for safety
Loop "passes" but the answer is
still wrong
Model overfit the visible testsAdd a hidden test, run it last (§8.2)
Prompt balloons; cost spikes
over attempts
Every retry appends full code +
traceback
Keep only the latest failing code + error;
drop older attempts
exec()
blows up on prose, not
code
Model replied with explanation,
no fenced block
compile()
-check first; if it doesn't parse,
re-ask for a fenced block
Loop runs forever / never stops
No retry cap, or "it works"
trusted over the suite
Cap attempts; trust the green suite, not
the model's claim
Same wrong answer every retry
Temperature 0 + no new
information
Feed the exact traceback (not "it's
wrong"); raise temp on escalation (§8.5)
Code passes locally, fails in the
real sandbox
## In-process
exec()
differs from
the isolated runtime
Run tests inside the sandbox, not in your
harness process
Secrets leak / network call
## "works"
Sandbox has network on or
secrets mounted
Network-off + no secrets inside; the call
should fail (§8.4)

The meta-lesson: most loop failures are not the model's logic but the harness's — a guard too tight, a test too visible,
a context that grew unbounded, or a "success" signal you trusted instead of measured. Fix the harness and the model
gets dramatically more competent for free.
Key terms
Code execution / code interpreter — giving an agent the ability to run code it writes, so it can compute exactly
and check its own work.
Sandbox — an isolated environment (container / gVisor / microVM) with time, memory, and network limits where
untrusted code runs safely.
Self-debugging loop — generate → run → read error → fix → repeat, until tests pass or a retry cap is hit.
Traceback feedback — feeding the exact error message back to the model so it can fix the specific failure.
Prompt injection — instructions hidden in data the agent reads (files, web pages) that try to hijack its behaviour.
Retry cap — a hard limit on loop iterations so the agent can't run forever.
Piston — the isolated code executor powering the Scratch page and code slides you have been running Python
on all term.
Test-driven self-debug — write the asserts (the contract) first; the model's only job is to turn the red suite green,
judged on pass/fail, never on a reference solution (§8.2).
Hidden test — an assertion the model never sees, run last, to catch a model that overfit the visible cases instead
of solving the problem.
Isolation ladder — the strength/latency spectrum of process → container → gVisor → microVM; pick by how
hostile your inputs are (§8.4).
Escalation policy — the deliberate sequence (raise temperature → hint → stronger model → simplify → human)
taken when the retry cap is hit without convergence (§8.5).
## Practice

- Run the self-debugging loop on the code slide and watch attempt 1 fail
pct(23, 40)
and a later attempt fix it.
Then change
## SPEC
to a different tricky rule (e.g. "round
## .5
down, toward zero") and confirm it re-derives a fix.
- Add a hidden edge-case test (e.g.
## ("pct(0, 5)", 0)
) and confirm the loop still passes — or, if you make it
stricter, watch the loop adapt.
## 3. Lower
## MAX_ATTEMPTS
to 1 and observe how the failure surfaces when the model can't fix the code in a single shot.
- List the resource limits a backend runner service sets (timeout, memory, rate limit) and name, for each, which
attack it defends against — then name the two controls that come from the platform instead (Piston's process
isolation / no host FS, and the cluster's proxy-only network allow-list).
- Start HW7 — Agentic Code Execution: extend your tool-calling agent with a
run
tool that executes code in a
sandbox, then add a
run_tests
tool and turn it into a code-fixing agent.
- Run the stubbed loop from §8.1. Now split the tests into
## VISIBLE
and
## HIDDEN
as in §8.2: put
pct(1, 8)
in
## VISIBLE
and
pct(23, 40)
in
## HIDDEN
, run
## VISIBLE
each attempt and
## HIDDEN
only after green. With the buggy
attempt 1, what does each set report — and what does that tell you the visible suite alone would have missed?
- Take the over-restriction snippet in §8.3 (
TOO_SMALL = {"range": range, "len": len}
with
return max(xs)
## ).
Predict the error before running, then run it. Add
"max": max
to the namespace and confirm the same correct
code now works. In one sentence, say why feeding the original
NameError
back to the model would waste a retry.
Worked answers
- The model's first answer is
int(part / whole * 100 + 0.5)
. It passes
pct(1, 8)
(12.5 is exact in float) but fails
pct(23, 40)
## :
## 23/40*100
evaluates to
## 57.4999...
, so
## + 0.5
is
## 57.999...
and
int()
truncates to 57. Fed the
assertion
pct(23, 40) -> 57, expected 58
, the model rewrites it with integer arithmetic — e.g.
int((part *
100 / whole) + 0.5)
## (where
## 2300 / 40 == 57.5
exactly) or
(part * 200 + whole) // (whole * 2)
— and all
tests pass. Swapping in "round
## .5
down" flips the visible/ hidden cases and the loop re-derives accordingly.
## 2.
pct(0, 5)
is
## 0%
, which both the buggy and the fixed version return correctly, so it passes either way — a good
regression guard. To force adaptation, add a case the current solution gets wrong (e.g. a different rounding rule)
and watch the traceback drive the fix.

## 3. With
## MAX_ATTEMPTS = 1
the loop runs once, the FP bug fails, the
for/else
branch fires, and you see
Gave up
after 1 attempts.
— the failure surfaces cleanly to a human instead of looping silently. This is the human-
visible failure path.
- In the runner service: a run timeout (~30s wall clock) stops infinite loops / runaway work; the memory cap (256
MiB) stops
## [0] * 10**12
-style exhaustion; the rate limit (30 runs/min) bounds abuse. Two more controls come
from the platform, not the runner: Piston gives the throwaway process + no host FS (isolation against
rmtree
## /file
access), and the cluster network policy allows egress only to the LLM proxy — so even though the runner injects
the proxy key into the sandbox env (your code can read it), an exfiltration attempt has nowhere to go and fails.
## 5. Register
run(code)
and
run_tests()
as native L10 tools (each a function + a JSON schema), pass
tools=[...]
## ,
dispatch the
tool_calls
, and feed each result back as a
role:"tool"
message. The model now drives the read
→ run → test cycle itself; your loop just enforces the sandbox, the step cap, and a clean give-up path.
- On the buggy attempt 1 (
int(part / whole * 100 + 0.5)
## ):
## VISIBLE
is green —
pct(1, 8)
is
## 13
because
## 12.5
is exact in float — so the visible suite alone says "done". Run
## HIDDEN
and
pct(23, 40)
fails (
## 57
, not
## 58
). That gap is the whole point: the visible suite would have missed the float bug and shipped a wrong function.
Feed the
## HIDDEN
failure back and attempt 2 derives the integer-arithmetic fix.
- It raises
NameError: name 'max' is not defined
, even though
return max(xs)
is correct — the error is an
artefact of the empty namespace, not the code. Adding
"max": max
makes the identical code work. Feeding the
original
NameError
back would waste a retry because the model would "fix" a non-bug (rewriting
max
as a
manual loop) while the real spec drifts; the guard, not the model, was wrong.
Further reading
Piston — code execution engine
gVisor — application kernel for sandboxing containers
OpenAI — Code Interpreter / tools overview
Anthropic — Building effective agents
Chen et al. — Teaching Large Language Models to Self-Debug
Firecracker — secure and fast microVMs for serverless computing

E2B — open-source sandbox runtime for AI-generated code