

KMITL CoursesCoursesGetting StartedMy EnrollmentsMy ProgressProfile
v b203f35
Siwaphat · student
Sign out
Lecture 8: Evaluate RAG, post-processing
& hybrid search
Making retrieval actually work.
## ▶ Slides
## ⤓ PDF
Lecture 8 — Evaluate RAG, Post-processing & Hybrid Search
Goal of this lecture: measure whether your RAG retrieval is actually any good, then make it better. You'll build
a small labeled eval set, compute recall@k / precision@k / MRR / nDCG, and add two upgrades to the pipeline
— post-processing (deduplication + reranking) and hybrid search (BM25 + vectors fused with reciprocal rank
fusion).
By the end you should be able to take the RAG pipeline you built in Lecture 6, attach a numeric score to its retrieval,
and improve that score with reranking and hybrid search — exactly the loop you'll run on HW4.
- You can't improve what you don't measure
Last week you built a RAG pipeline: retrieve the top-
k
chunks, stuff them into the prompt, generate an answer with
citations. It produced something for every question. But "it produced an answer" is not "it produced a good answer",
and when a teammate asks "is the new chunking better or worse?" you have no way to say.
The fix is the same discipline you'd apply to any other code: a test suite. For retrieval, that means a set of queries
whose correct results you already know, plus a metric that turns "did it find the right chunks?" into a number. Once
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

you have a number, every change — a new embedding model, a different chunk size, adding a reranker — becomes
a measurable experiment instead of a vibe.
RAG can fail in two distinct places, and you should measure them separately:
StageQuestionHow to measure
RetrievalDid we fetch the right chunks?
recall@k, precision@k, MRR, nDCG (automatic,
cheap)
## Generation
Given good chunks, is the answer faithful and
useful?
LLM-as-judge or human labels (harder)
Fix retrieval first. As we saw in Lecture 6, if the right passage isn't in the top-
k
, no amount of prompting will rescue
the answer. Retrieval metrics need only labels and a ranked list — no model call — so they're fast to compute and
run on every change.
- The labeled eval set
The foundation is a small, hand-built dataset mapping *each query to the ids of the documents that should be
retrieved* for it.
## EVAL = [
{"q": "term code 1/2026",    "relevant": {"d3"}},
{"q": "run python sandbox",  "relevant": {"d7", "d9"}},
{"q": "what is RAG",         "relevant": {"d1"}},
## ]
A few practical notes:

It's small on purpose. 20–50 labeled queries is enough to catch regressions and compare two retrievers. You
don't need thousands. (The 3-query demo set in this lecture is too small — expect jumpy numbers; that's why
HW4 asks for 15–20.)
Label by hand, or bootstrap with an LLM. A cheap trick: feed each chunk to a model and ask it to write a
question that chunk answers — that chunk's id becomes the relevant label. Then spot-check a sample by hand.
Relevance can be a set. Some queries have several acceptable answers; store all of them.
Version it. When you re-index, ids may change — keep the eval set in sync, the same way you'd update a test
fixture.
Treat this file as a golden test set. Every retrieval change gets scored against it before you ship.
- Retrieval metrics
You run your retriever on each query, get back a ranked list of doc ids (best first), and compare it to the labeled
relevant
set. Four metrics cover almost everything.
recall@k — did we find it at all?
Of all the relevant docs, what fraction appear in the top-
k
## ?
This is usually the metric you care about most for RAG: if recall@k is low, the right chunk never reaches the model
and the answer is doomed.
precision@k — how much noise?
Of the
k
docs you returned, what fraction are relevant?
recall@k=
## ∣relevant∣
## ∣relevant∩top ∣
k
precision@k=
k
## ∣relevant∩top ∣
k

Low precision means you're padding the context with junk, which costs tokens and can distract the model
(remember "lost in the middle" from Lecture 6).
MRR — Mean Reciprocal Rank
For each query, find the rank of the first relevant hit and take  (0 if none is found). Average over all queries.
A first hit at rank 1 scores 1.0; at rank 2, 0.5; at rank 4, 0.25. MRR rewards putting a correct answer near the top —
ideal when one good chunk is enough.
recall@k and MRR can disagree — that's expected. RR scans the whole ranked list for the first hit, while
recall@k stops at
k
. So a query whose only relevant doc sits at rank 3 scores  (missed by the
top-2) but  (found, just deep). recall@k answers "is it inside my cutoff?"; RR answers "how
high overall?". You'll see exactly this row in the §4 output.
nDCG — Normalized Discounted Cumulative Gain
Like MRR but it credits every relevant hit in the list, each discounted by how far down it sits (a hit at rank 5 counts
less than one at rank 1). The "normalized" part divides by the best possible ordering so the score lands in . Use
nDCG when multiple relevant chunks matter and their order matters.
Which to report? For RAG, lead with recall@k (can the model even see the answer?) and MRR (is it near the
top?). Add precision@k to watch for noise and nDCG when several chunks per query are relevant.
- Computing the metrics (runnable)
Here's the whole thing in pure Python — no libraries, no model call.
ranked
is what a toy retriever returned for
each query;
relevant
is the label. This runs in the class sandbox unchanged.
## 1/rank
## RR=
## MRR=
rank of first relevant hit
## 1
mean(RR)
recall@2=0
## RR=1/3≈0.33
## [0,1]

Where does
ranked
come from? Here it's hardcoded so the metric math is the focus. In your pipeline it's the
output of your Lecture 6 retriever — the
bge-m3
nearest-neighbour list (or, later in this lecture, a hybrid one).
Plug that list in place of
ranked
and the metrics below are unchanged.
## EVAL = [
{"q": "term code 1/2026",   "relevant": {"d3"},       "ranked": ["d3", "d7", "d1"]},
{"q": "run python sandbox", "relevant": {"d7", "d9"}, "ranked": ["d2", "d7", "d5"]},
{"q": "what is RAG",        "relevant": {"d1"},       "ranked": ["d8", "d4", "d1"]},
## ]
def recall_at_k(ranked, relevant, k):
topk = set(ranked[:k])
return len(topk & relevant) / len(relevant)
def precision_at_k(ranked, relevant, k):
topk = ranked[:k]
hits = sum(1 for d in topk if d in relevant)
return hits / k
def reciprocal_rank(ranked, relevant):
for i, doc in enumerate(ranked, start=1):
if doc in relevant:
return 1 / i
return 0.0
## K = 2
recalls, precisions, rrs = [], [], []

for row in EVAL:
r = recall_at_k(row["ranked"], row["relevant"], K)
p = precision_at_k(row["ranked"], row["relevant"], K)
rr = reciprocal_rank(row["ranked"], row["relevant"])
recalls.append(r); precisions.append(p); rrs.append(rr)
print(f"{row['q']:<18} recall@{K}={r:.2f}  prec@{K}={p:.2f}  RR={rr:.2f}")
n = len(EVAL)
print("-" * 48)
print(f"mean recall@{K}    = {sum(recalls) / n:.3f}")
print(f"mean precision@{K} = {sum(precisions) / n:.3f}")
print(f"MRR              = {sum(rrs) / n:.3f}")
Run it and look at the
what is RAG
row:
recall@2 = 0.00
but
## RR = 0.33
. The only relevant doc (
d1
) sits at rank
3 — outside the top-2 cutoff, so recall@2 misses it, but RR scans the whole list and finds it at rank 3 ().
That's the recall@k-vs-MRR disagreement from §3, live in the output.
nDCG, including graded relevance (runnable)
The metrics above treat relevance as binary (a doc is relevant or it isn't). nDCG also handles graded relevance — a
doc can be "perfect" (2), "partial" (1), or "irrelevant" (0) — and discounts each hit by how far down it lands.
## DCG
sums the gains with a
log2(rank+1)
discount;
## IDCG
is the DCG of the ideal ordering (all gains sorted high-to-low);
lands in .
import math
def dcg(gains):
return sum(g / math.log2(i + 1) for i, g in enumerate(gains, start=1))
def ndcg(gains):
ideal = sorted(gains, reverse=True)
## 1/3≈0.33
nDCG=DCG/IDCG[0,1]

denom = dcg(ideal)
return dcg(gains) / denom if denom else 0.0
# Binary case: 1 for a relevant hit, 0 otherwise, in returned order.
binary = [0, 1, 0, 1, 0]      # hits at ranks 2 and 4
print(f"binary nDCG = {ndcg(binary):.3f}")
# Graded case: relevance in {0, 1, 2}. The rank-1 doc is only "partial" (1),
# a "perfect" doc (2) sits at rank 3 — nDCG penalises that ordering.
graded = [1, 0, 2, 0, 2]      # gains at ranks 1..5
print(f"DCG  = {dcg(graded):.3f}")
print(f"IDCG = {dcg(sorted(graded, reverse=True)):.3f}   (ideal: [2, 2, 1, 0, 0])")
print(f"graded nDCG = {ndcg(graded):.3f}")
The graded example scores
nDCG ≈ 0.737
## (
## DCG ≈ 2.774
## ,
## IDCG ≈ 3.762
): not 1.0, because the two "perfect" (2)
docs should have been ranked first but one of them landed at rank 5 and a "partial" (1) doc sat at rank 1. Reorder
the list to
## [2, 2, 1, 0, 0]
and nDCG becomes exactly 1.0.
Now any change to the retriever — swap the embedding model, tweak chunk size — is a one-line diff in the
numbers it prints. That's the whole point.
- Answer quality: LLM-as-judge
Retrieval metrics stop at the chunks. They say nothing about whether the final answer is faithful, relevant, and
complete. Judging that needs to read natural language — so the standard trick is to ask a strong model to grade
the answer.
from openai import OpenAI
client = OpenAI()

def judge(question, context, answer):
resp = client.chat.completions.create(
model="gemma-4-E4B-it",
temperature=0,
messages=[
## {"role": "system", "content":
"Score 1-5 how well the ANSWER is supported by the CONTEXT. "
"Reply with only the number."},
## {"role": "user", "content":
f"CONTEXT:\n{context}\n\nQUESTION: {question}\n\nANSWER: {answer}"},
## ],
## )
return resp.choices[0].message.content.strip()
Common dimensions to judge:
Faithfulness / groundedness — is every claim supported by the context, with no invention? This is the big one
for RAG.
Answer relevance — does it actually address the question?
Completeness — did it use all the relevant context, or miss part of the answer?
LLM-as-judge is cheap and fast compared to human raters, but it has real caveats: a judge can be biased toward
longer answers, toward its own style, or toward the first option in a comparison. Validate the judge against a
handful of human labels before you trust its scores, and pin
temperature=0
so the grades are repeatable.
The two metric families, side by side. Retrieval metrics (recall, MRR...) are automatic, label-based, and grade
the chunks. Answer metrics (LLM-as-judge) read language and grade the response. You need both: perfect
retrieval with a sloppy prompt still gives bad answers, and a great prompt can't fix missing chunks.
- Post-processing: dedupe and rerank

Don't hand the raw top-
k
straight to the model. Two cheap post-processing steps sharpen the context first.
## Deduplication
Overlapping chunks (especially with the chunk overlap from Lecture 6) often surface several near-identical passages.
They waste context budget and crowd out variety. Drop chunks that are too similar to one already kept — by exact
text, by source + page, or by a similarity threshold. Concretely, walk the list best-first and drop any chunk too similar
to one you've already kept. In the sandbox a stdlib Jaccard word-overlap stands in for the embedding cosine you'd
use in production (your
bge-m3
vectors from Lecture 5):
def jaccard(a, b):                      # production: cosine over bge-m3 vectors
A, B = set(a.lower().split()), set(b.lower().split())
return len(A & B) / len(A | B) if (A | B) else 0.0
def dedupe(chunks, threshold=0.6):      # chunks: list of (id, text), best first
kept = []
for cid, text in chunks:
if all(jaccard(text, kept_text) < threshold for _, kept_text in kept):
kept.append((cid, text))
return kept
retrieved = [
("d07", "to run python open the scratch editor and press ctrl enter"),
("d19", "press ctrl enter to run python in the editor sandbox"),  # near-dup of d07
("d01", "students run python in an in browser piston sandbox"),
## ]
for cid, text in dedupe(retrieved):
print(cid, text)
d19
is a near-duplicate of
d07
, so it's dropped before the prompt is assembled — freeing context budget for
genuinely new information. Keep the highest-ranked copy (the list is best-first), drop the rest.

## Reranking
The retrieval scores (keyword overlap or embedding similarity) are a fast first pass, not the last word. The winning
pattern is retrieve broad, then rerank precise:
- Retrieve a wide net — say the top 20 candidates.
- Re-score each candidate against the query with a more accurate model.
- Keep only the top 3–5 to put in the prompt.
This works because retrieval and reranking use different model architectures:
Bi-encoder (retrieval)Cross-encoder (rerank)
## How
Embed query and chunk separately, compare
vectors
Feed query and chunk together, output one
score
SpeedFast — chunk vectors are precomputedSlow — one forward pass per candidate
AccuracyGood enough to shortlist
Much higher; query and chunk "see" each
other
ScaleMillions of chunksOnly the shortlist
The bi-encoder is what makes search over millions of chunks fast (every chunk is embedded once, offline). The
cross-encoder is too slow to run over the whole corpus, but excellent on a 20-item shortlist. Production rerankers
include
bge-reranker
, Cohere Rerank, and "just ask an LLM to score each chunk 1–10".
In the class sandbox we can't load a cross-encoder, so demonstrate the shape with a plain keyword reranker over a
hardcoded candidate list — the pipeline (retrieve broad → rerank → truncate) is identical to production; only the
scoring function changes.
# A broad first-pass retrieval returned ~20 candidates (id, text). We rerank
# them with a toy scorer and keep only the top 5 for the prompt.

QUERY = "how do students run python in the sandbox"
## CANDIDATES = [
("d01", "students run python in an in-browser piston sandbox"),
("d02", "the term code 1/2026 means semester 1 of 2026"),
("d03", "rag grounds answers in retrieved context"),
("d04", "the sandbox executes python via the piston service"),
("d05", "admins manage course content and lectures"),
("d06", "bm25 weights rare terms higher than common ones"),
("d07", "to run python, open the scratch editor and press ctrl-enter"),
("d08", "vector search matches meaning, not exact words"),
("d09", "enrollment maps a student to a course under a term"),
("d10", "the openai client is pre-pointed at the class proxy"),
("d11", "reranking reorders a shortlist with a stronger model"),
("d12", "students can register for a course each term"),
("d13", "python code runs in a rate-limited sandbox per user"),
("d14", "recall at k asks if the right chunk was retrieved"),
("d15", "the frontend is a sveltekit single page app"),
("d16", "a lecture has an order index, title, and summary"),
("d17", "the piston sandbox supports the python standard library"),
("d18", "hybrid search fuses keyword and vector rankings"),
("d19", "press ctrl-enter to run python in the editor sandbox"),
("d20", "mrr rewards putting the first relevant hit near the top"),
## ]
def rerank_score(query, text):
# Toy "cross-encoder": count shared words. In production this is a model
# that reads (query, chunk) together and returns one relevance score.
q, t = set(query.lower().split()), set(text.lower().split())
return len(q & t)
ranked = sorted(CANDIDATES, key=lambda c: rerank_score(QUERY, c[1]), reverse=True)

top5 = ranked[:5]                 # retrieve broad (20) -> rerank precise (5)
print("Reranked top-5:")
for cid, text in top5:
print(f"  {cid}  score={rerank_score(QUERY, text)}  {text}")
The toy scorer is just word overlap, but the control flow is exactly production reranking: pull a wide net, score each
candidate against the query with a stronger function, truncate to a handful. To make the scorer "real" in the
sandbox, swap
rerank_score
for a chat call that asks the model to rate each chunk 1–10 (one call per candidate,
temperature=0
) — same loop, sharper scores.
Did the reranker actually help? (runnable)
Reordering isn't the goal — a higher metric is. So score the first-pass order and the reranked order against a
labeled eval set and watch the number move. Same discipline as §3, now on a real upgrade:
## EVAL = [
{"q": "how to run python in the sandbox", "relevant": {"d01"},
"first_pass": ["d05", "d02", "d01", "d09", "d18"]},   # d01 buried at rank 3
{"q": "what does the term code 1/2026 mean", "relevant": {"d02"},
"first_pass": ["d09", "d12", "d02", "d05", "d16"]},   # d02 buried at rank 3
## ]
## CHUNKS = {
"d01": "students run python in an in-browser piston sandbox",
"d02": "the term code 1/2026 means semester 1 of 2026",
"d05": "admins manage course content and lectures",
"d09": "enrollment maps a student to a course under a term",
"d12": "students can register for a course each term",
"d16": "a lecture has an order index title and summary",
"d18": "hybrid search fuses keyword and vector rankings",
## }

def overlap(query, text):                 # toy reranker; swap for an LLM 1–10 score
return len(set(query.lower().split()) & set(text.lower().split()))
def rerank(query, ids):
return sorted(ids, key=lambda d: overlap(query, CHUNKS[d]), reverse=True)
def recall_at_k(ranked, relevant, k):
return len(set(ranked[:k]) & relevant) / len(relevant)
def reciprocal_rank(ranked, relevant):
for i, doc in enumerate(ranked, start=1):
if doc in relevant:
return 1 / i
return 0.0
## K = 2
for label, order in [("before (first pass)", lambda q, l: l),
("after  (reranked)  ", lambda q, l: rerank(q, l))]:
recs = [recall_at_k(order(r["q"], r["first_pass"]), r["relevant"], K) for r in EVAL]
rrs = [reciprocal_rank(order(r["q"], r["first_pass"]), r["relevant"]) for r in EVAL]
print(f"{label}  recall@{K}={sum(recs)/len(recs):.2f}  MRR={sum(rrs)/len(rrs):.2f}")
First pass buries the one relevant chunk at rank 3 in both queries, so
recall@2 = 0.00
and
## MRR = 0.33
## . The
reranker floats the right chunk to rank 1:
recall@2 = 1.00
## ,
## MRR = 1.00
. That delta is your evidence to keep the
reranker. On HW4 you swap
overlap
for an LLM 1–10 score and run exactly this before/after — keep the change
only if the number goes up.
- Hybrid search: keyword + vector
Lecture 6 ended on a tension. Keyword overlap (essentially BM25) matches words and misses synonyms ("car" won't
find "automobile"). Dense embedding search matches meaning but can fuzz over an exact rare term — a product

code, a name, an acronym. They fail in different ways, which is exactly why combining them wins.
Sparse — BM25. A refined keyword score: it counts term matches, but weights rare terms higher (a match on
"Piston" means more than a match on "the") and dampens very long documents. Unbeatable for exact tokens:
ids, codes, names.
Dense — vectors. Embed query and chunk into the same space; nearest neighbours match on semantics,
synonyms and paraphrases included.
To see why BM25 beats naive keyword counting, here's its scoring spelled out on hardcoded numbers — no corpus
needed. BM25 multiplies an IDF (rare-term) weight by a saturating term-frequency factor with a length penalty:
import math
# --- IDF: rare terms weigh far more than common ones ---
N = 1000                          # docs in the corpus
df = {"the": 900, "piston": 5}    # how many docs contain each term
def idf(term):
n = df[term]
return math.log((N - n + 0.5) / (n + 0.5) + 1)
print(f"IDF('the')    = {idf('the'):.3f}   (in 900/1000 docs -> tiny weight)")
print(f"IDF('piston') = {idf('piston'):.3f}   (in 5/1000 docs -> big weight)")
# --- TF saturation + length penalty ---
k1, b, avgdl = 1.5, 0.75, 100
def tf_factor(tf, dl):
return (tf * (k1 + 1)) / (tf + k1 * (1 - b + b * dl / avgdl))
print("\nTF saturation (avg-length doc):")
for tf in (1, 2, 5, 20):
print(f"  tf={tf:<2} -> {tf_factor(tf, avgdl):.3f}")

print("  20 occurrences is only ~2.3x tf=1 (capped near k1+1=2.5): diminishing returns, not linear.")
print("\nLength penalty (tf=3 fixed):")
for dl in (50, 100, 400):
print(f"  doc length={dl:<3} -> {tf_factor(3, dl):.3f}")
print("  Same 3 hits count for MORE in a short doc than a long, padded one.")
So a match on
## "piston"
() dominates a match on
## "the"
(), extra repeats of a term give
ever-smaller boosts, and a hit in a short focused passage outscores the same hit buried in a long document. That is
BM25 in three knobs.
Hybrid search runs both retrievers and merges their results. The hard part is that BM25 scores and cosine
similarities live on completely different scales — you can't just add them. The clean solution is to fuse by rank, not
score.
- Reciprocal Rank Fusion (RRF)
RRF combines several ranked lists into one using only each document's rank in each list:
A document ranked high in either list gets a boost; a document ranked high in both wins outright. There are no
score weights to tune and no normalisation to get wrong — just ranks. That simplicity is why RRF is the default
fusion in most hybrid search stacks.
Here's RRF over two toy ranked lists in pure Python (sandbox-safe):
def rrf(rank_lists, k=60):
scores = {}
for ranked in rank_lists:
for rank, doc in enumerate(ranked, start=1):
## IDF≈5.2IDF≈0.1
RRF(d)=

## (
k
## ≈
lists
## ∑
k+rank(d)
## 1
## 60)

scores[doc] = scores.get(doc, 0.0) + 1 / (k + rank)
return sorted(scores, key=scores.get, reverse=True)
bm25_results   = ["d3", "d1", "d7", "d5"]   # keyword ranking
vector_results = ["d7", "d3", "d9", "d2"]   # semantic ranking
fused = rrf([bm25_results, vector_results])
print("fused order:", fused)
d3
and
d7
appear near the top of both lists, so RRF floats them above documents that only one retriever liked.
## The
k
knob (≈ 60).
k
controls how steeply rank matters. The contribution of a doc at rank
r
is , so
with a small
k
the gap between rank 1 () and rank 2 () is large — top ranks dominate. With a
large
k
those terms are nearly equal, so being in many lists matters more than being #1 in one —
k
flattens the
rank discount. The standard default
k = 60
is a mild flattening that stops any single list's #1 from steamrolling the
fusion; Practice #3 has you push
k
down to 1 to feel the difference.
Feed the fused order into the reranker from §6, then into the prompt assembly from Lecture 6 — that's the full
upgraded pipeline:
query → BM25  ─┐
├─ RRF fuse → rerank top-N → dedupe → prompt → answer
query → vector ┘
Proving the upgrade: RRF into the eval (runnable)
The whole point of §3's metrics is to prove hybrid search helps. Here we fuse two single retrievers with RRF and
score all three on the same query — the number should move:
def rrf(rank_lists, k=60):
scores = {}
## 1/(k+r)
## 1/(k+1)1/(k+2)

for ranked in rank_lists:
for rank, doc in enumerate(ranked, start=1):
scores[doc] = scores.get(doc, 0.0) + 1 / (k + rank)
return sorted(scores, key=scores.get, reverse=True)
def recall_at_k(ranked, relevant, k):
return len(set(ranked[:k]) & relevant) / len(relevant)
def reciprocal_rank(ranked, relevant):
for i, doc in enumerate(ranked, start=1):
if doc in relevant:
return 1 / i
return 0.0
relevant = {"d1", "d7"}                      # both should be retrieved
bm25   = ["d1", "d3", "d5", "d2", "d7"]      # keyword: nails d1 (rare term), buries d7
vector = ["d7", "d4", "d8", "d6", "d1"]      # semantic: nails d7, buries d1
fused  = rrf([bm25, vector])
## K = 3
for name, lst in [("BM25 only", bm25), ("vector only", vector), ("hybrid RRF", fused)]:
r = recall_at_k(lst, relevant, K)
rr = reciprocal_rank(lst, relevant)
print(f"{name:<12} recall@{K}={r:.2f}  RR={rr:.3f}")
print("fused order:", fused)
Each single retriever finds only one of the two relevant docs in its top-3 (
recall@3 = 0.50
), because each buries
what the other ranks high. RRF surfaces both near the top, so
recall@3 = 1.00
. The metric moved — that's the
evidence you keep the change. (Try swapping in a query where fusion doesn't help, and you'll see a flat number that
tells you to revert it.)

- Putting it together — the evaluation loop
The reason all of this lives in one lecture: the metrics from §3 are how you prove the upgrades from §6–§8 help. The
workflow:
- Run the current retriever over the eval set; record recall@k, MRR, nDCG.
- Add one change (hybrid search, or a reranker — one at a time).
- Re-run the metrics. Did they go up?
- Keep the change if it helped; revert it if it didn't.
Without the eval set, "add a reranker" is a guess. With it, it's an experiment with a yes/no answer. Change one thing
at a time so you know which change moved the number — the same discipline as iterating on a prompt back in
## Lecture 1.
- A wider evaluation toolkit — worked examples
The sections above gave you the metrics and the upgrades. This one goes deeper on the craft: reading the numbers
correctly, building the eval set you score against, designing an LLM judge you can trust, and running experiments so
the result actually means something. Six worked examples, each one you'll repeat on HW4.
10.1 precision@k and recall@k pull in opposite directions
§3 defined both. Here's why you watch them together: on a fixed ranked list, growing
k
almost always raises recall
and lowers precision. Recall can only go up as you include more docs (more chances to catch a relevant one);
precision dilutes as the new slots are mostly junk. Take one query with four relevant docs landing at ranks 1, 2, 5, 10
of a longer list:
k
recall@kprecision@kreading
10.251.00top doc is relevant, but 3 of 4 still missing

k
recall@kprecision@kreading
20.501.00first two both relevant — clean so far
50.750.60caught a third, but slots 3–4 were noise
101.000.40found them all — at the cost of 6 junk docs
For RAG you usually pick the smallest
k
that gets recall high enough, because every extra chunk past that is
precision you're paying for in tokens and "lost in the middle" distraction (Lecture 6). recall@k says "can the model
see the answer?"; precision@k says "how much garbage did I make it read to get there?". A single number from either
one, reported without its
k
, is meaningless — always write
recall@5
, never "recall".
10.2 Graded nDCG, with the arithmetic shown
§4's runnable code computes nDCG; here is the hand-arithmetic so the number stops being a black box. Relevance
is graded — a doc is perfect (2), partial (1), or irrelevant (0) — and each gain is discounted by
log2(rank + 1)
## .
Suppose your retriever returns gains
## [2, 0, 1, 0, 2]
in rank order (a perfect doc on top, but the other perfect
doc buried at rank 5):
rank
i
gaindiscount
log2(i+1)
contribution
## 121.0002.000
## 201.5850.000
## 312.0000.500
## 402.3220.000
## 522.5850.774

## DCG = 2.000 + 0.500 + 0.774 = 3.274
. The ideal ordering sorts the same gains high-to-low,
## [2, 2, 1, 0, 0]
## ,
giving
## IDCG = 2/1.000 + 2/1.585 + 1/2.000 = 3.762
## . So
nDCG = 3.274 / 3.762 ≈ 0.870
. Not 1.0 — the second
perfect doc should have sat at rank 2 (contributing
## 2/1.585 = 1.262
) but landed at rank 5 (contributing only
## 0.774
); that lost
## 0.488
is exactly the gap from a perfect score. Reorder to
## [2, 2, 1, 0, 0]
and
## DCG = IDCG
, so
nDCG = 1.0
. This is the metric to report when several chunks per query are relevant and their order matters — MRR
would have given full credit the moment the rank-1 doc was relevant, blind to the buried one at rank 5.
10.3 Building the eval set — hand-label vs. bootstrap-with-an-LLM
You can't score retrieval without a labeled set, and §2 said "build it once, by hand." In practice you have two routes,
and the honest answer is both:
Hand-label (the gold standard). Write 15–20 real questions a user would ask, then for each one read the corpus
and record the chunk ids that genuinely answer it. Slow, but every label is trustworthy. This is your HW4 baseline.
Bootstrap with an LLM (fast, noisy). Flip the direction: hand each chunk to a model and ask it to invent a question
that chunk answers. The chunk's own id becomes the relevant label, for free, at corpus scale. The catch: the
generated question may be trivially keyword-shaped ("What is the term code 1/2026?" lifted verbatim from the
chunk), which makes BM25 look artificially great and tells you nothing about hard semantic queries. So spot-check:
hand-audit ~10% of the generated pairs, throw out the lazy ones, and keep the eval set honest.
# Bootstrap-an-eval-set, shown as a real LLM call. Temperature 0 for repeatable
# labels. One question per chunk; the chunk's id is its relevant label.
from openai import OpenAI
client = OpenAI()
## CHUNKS = {
"d1": "RAG retrieves relevant chunks and grounds the answer in them.",
"d2": "BM25 weights rare terms higher and dampens very long documents.",
## }
def gen_question(text):

resp = client.chat.completions.create(
model="gemma-4-E4B-it",
temperature=0,
messages=[
## {"role": "system", "content":
"Write ONE natural question this passage answers. "
"Do not copy phrases verbatim. Reply with only the question."},
{"role": "user", "content": text},
## ],
## )
return resp.choices[0].message.content.strip()
eval_set = [{"q": gen_question(t), "relevant": {cid}} for cid, t in CHUNKS.items()]
for row in eval_set:
print(row)          # then SPOT-CHECK ~10% of these by hand before trusting them
A 50-query set built as "bootstrap 45, hand-write 5 hard ones, audit a sample of the 45" is a realistic, defensible eval
set for a course project.
10.4 Designing the LLM judge — and its three biases
§5 introduced LLM-as-judge. The prompt design matters more than people expect, and a sloppy judge produces
confident, wrong, repeatable numbers. Three biases dominate:
Length bias — judges tend to score longer answers higher, mistaking verbosity for completeness. Two answers
can be equally correct; the wordier one wins.
Position bias — in a pairwise "which answer is better, A or B?" prompt, the option shown first is favored
regardless of content. Always run both orderings (A/B then B/A) and only count a win if it survives the swap.
Self-preference bias — a model rates text written in its own style higher. Don't grade an answer with the same
model that wrote it if you can avoid it; if you must, treat near-ties as ties.

Two defenses make a judge usable. First, prompt design: force a rubric and a fixed output format (a bare integer,
or strict JSON) so grades are comparable and parseable — never "write a paragraph of feedback." Second, validate
against human labels: hand-grade ~20 answers yourself, run the judge on the same 20, and check agreement
before you trust it at scale. Pin
temperature=0
throughout so a re-run reproduces the grades.
# A rubric-anchored judge that returns strict JSON, then VALIDATE it against your
# own human labels. Agreement on a handful of items is the gate before trusting it.
import json
from openai import OpenAI
client = OpenAI()
RUBRIC = ("Score the ANSWER 1-5 for faithfulness to the CONTEXT "
'(5=every claim supported, 1=fabricated). Reply ONLY as JSON: '
'{"score": <int>, "reason": "<8 words>"}.')
def judge(context, question, answer):
resp = client.chat.completions.create(
model="gemma-4-E4B-it",
temperature=0,
messages=[
{"role": "system", "content": RUBRIC},
## {"role": "user", "content":
f"CONTEXT:\n{context}\n\nQUESTION: {question}\n\nANSWER: {answer}"},
## ],
## )
return json.loads(resp.choices[0].message.content)["score"]
# human_labels are YOUR hand grades on the same items; agreement gates trust.
context = "Students run Python in an in-browser Piston sandbox."
cases = [
("How do students run Python?", "In an in-browser Piston sandbox.", 5),

("How do students run Python?", "On the course's own GPU cluster.",  1),  # unsupported
## ]
agree = 0
for q, ans, human in cases:
got = judge(context, q, ans)
agree += (got == human)
print(f"judge={got}  human={human}  question={q!r}")
print(f"agreement: {agree}/{len(cases)}  (validate on ~20 before trusting at scale)")
If the judge disagrees with you on the obvious cases above, it will not save you on the subtle ones — fix the rubric
before you scale it to 500 answers.
10.5 The change-one-thing-at-a-time discipline
§9 said "one at a time"; here is why, made concrete. Suppose you change two things at once — swap the
embedding model and add a reranker — and recall@5 climbs from 0.62 to 0.78. Which change earned the +0.16?
You cannot say. Maybe the reranker added +0.20 and the new embedding model cost you 0.04; you'd happily keep
a worse embedding model because the bundle looked good. The fix is the A/B discipline from any experiment: hold
everything fixed, change exactly one variable, re-run the same eval set, compare. Only then does the delta belong to
that one change.
runembeddingrerankerrecall@5conclusion
baseline
bge-m3
none0.62—
A: +reranker only
bge-m3
LLM 1–100.74reranker worth +0.12
B: +new embed only
bge-large
none0.58new embed −0.04, revert it
both at once
bge-large
LLM 1–100.78looks great, but hides the −0.04
Run A and B separately and you keep the reranker, drop the embedding swap, and ship 0.74

a known-good reranker. Bundle them and you ship 0.78 while unknowingly carrying a
regression. Same eval set every time, or the comparison is noise.
10.6 Tuning the RRF
k
knob (runnable)
§8 explained that
k
flattens the rank discount and defaulted it to ≈60. Here's the knob under your fingers. Two
retrievers: BM25 nails a rare exact term at rank 1 but that doc appears in no other list; a second doc sits mid-pack
(ranks 5 and 6) in both lists — weak agreement, never #1. Small
k
lets the lone rank-1 win; large
k
lets the two-
list consensus win. The crossover happens as
k
grows:
def rrf(rank_lists, k):
scores = {}
for ranked in rank_lists:
for rank, doc in enumerate(ranked, start=1):
scores[doc] = scores.get(doc, 0.0) + 1 / (k + rank)
return scores
# "A": bm25's rank-1 exact-term hit, in NO other list.
# "B": sits mid-pack in BOTH lists (rank 5 and rank 6) — weak two-list consensus.
bm25   = ["A", "p", "q", "r", "B", "s"]   # A@1, B@5
vector = ["t", "u", "v", "w", "x", "B"]   # B@6
for k in (1, 10, 60):
s = rrf([bm25, vector], k)
top = "A" if s["A"] > s["B"] else "B"
print(f"k={k:<3} A={s['A']:.4f}  B={s['B']:.4f}  ->  top doc: {top}")
## At
k=1
the rank gap is steep, so
## A
's lone rank-1 (
## 1/2 = 0.50
) beats
## B
's two deep hits (
## 1/6 + 1/7 ≈ 0.31
## ) — A
wins. By
k=10
the discount has flattened enough that
## B
's two contributions (
## 1/15 + 1/16 ≈ 0.129
) overtake
## A
's single one (
## 1/11 ≈ 0.091
) — B wins, and stays winning at the default
k=60
. That is the whole trade: small
k

trusts a single list's top pick; large
k
rewards docs that several lists agree on. The default 60 leans toward
consensus, which is usually what you want from hybrid search — but if one retriever is far stronger than the other, a
smaller
k
lets its top hit lead. Tune
k
like any other knob: change it, re-run the §3 metrics, keep it only if recall@k
or MRR moved up.
10.7 Which metric for which question
A cheat sheet for HW4. Pick the metric from the question you're actually asking:
Your questionMetricWhy
Can the model even see the answer?recall@k
the gate — a missed chunk dooms
the answer
Is the best chunk near the top? (one good
chunk is enough)
## MRR
rewards the first hit's rank, ignores
the rest
Am I padding the prompt with junk?precision@k
fraction of the top-
k
that's
actually relevant
Several chunks matter, and their order
matters
nDCG
credits every hit, discounted by
depth
Given good chunks, is the answer faithful?LLM-as-judge
reads language; retrieval metrics
can't
Is retriever X better than retriever Y?
all of the above, same
eval set
one number rarely tells the whole
story
The common mistake is reporting a single metric and calling retrieval "good." Lead with recall@k and MRR, add
precision@k to watch noise and nDCG when order matters, and reach for the LLM judge only after retrieval metrics
say the chunks are there.

Key terms
Eval set — labeled queries mapped to their relevant doc ids; a test suite for retrieval.
recall@k — fraction of relevant docs that appear in the top-
k
## .
precision@k — fraction of the top-
k
that are relevant.
MRR — Mean Reciprocal Rank: average of  of the first relevant hit.
nDCG — Normalized Discounted Cumulative Gain; credits every relevant hit, discounted by position.
LLM-as-judge — using a strong model to score answer faithfulness/relevance.
Reranking — re-scoring a retrieved shortlist with a more accurate model.
Bi-encoder / cross-encoder — separate vs. joint encoding of query and chunk; fast retrieval vs. accurate
reranking.
BM25 — a sparse, rarity-weighted keyword relevance score.
Hybrid search — combining sparse (keyword) and dense (vector) retrieval.
RRF — Reciprocal Rank Fusion: merge ranked lists by .
Eval-set bootstrapping — generating labeled queries by asking an LLM to write a question for each chunk
(chunk id = label), then spot-checking a sample by hand.
Graded relevance — labeling a doc's usefulness on a scale (e.g. 0/1/2 for irrelevant/partial/perfect) rather than
binary; the input nDCG credits.
Judge bias — systematic errors in an LLM judge: length bias (favoring longer answers), position bias (favoring
the first option in a pairwise prompt), and self-preference bias (favoring its own style); validate against human
labels.
One-thing-at-a-time (A/B) discipline — changing a single variable per experiment, re-run on the same eval set,
so the metric delta is attributable to that one change.
## Practice
## 1/rank
## 1/(k+rank)

- Run the metrics example from §4. Change
## K
from 2 to 1 and to 3, and watch recall@k climb as K grows (mean
recall is
## 0.333
at K=1,
## 0.500
at K=2,
## 0.833
at K=3 on this data). Note that mean precision@k stays flat at
## 0.333
here — on a small eval set precision need not fall as K grows; whether it rises or falls depends on where
the relevant docs land in each list.
- Add a fourth query to
## EVAL
whose first relevant hit is at rank 3, and confirm its reciprocal rank is .
- Run the RRF example from §8. Swap the order of one list and observe how the fused ranking changes; bump
k
to 1 and see how the small-
k
case sharpens the effect.
- For HW4, take your HW3 RAG, write a 15–20 query eval set against the course PDFs, and report recall@k and
MRR for the keyword retriever.
- Add an LLM reranker (score each candidate 1–10 with a chat call) over the top 10 and re-measure. Did MRR
improve? Keep the change only if the number went up.
- Run the RRF
k
-knob example from §10.6. Push
k
from 60 down to 1 and report which doc —
## A
or
## B
## —
leads at each value. Then explain, in one sentence, why the lone rank-1 doc
## A
overtakes the two-list doc
## B
as
k
shrinks.
- Take the graded nDCG from §10.2 (
gains = [2, 0, 1, 0, 2]
## ,
nDCG ≈ 0.870
). By hand, reorder the gains to
make nDCG exactly
## 1.0
, and find one different reordering that scores below 0.870. What single property of an
ordering drives nDCG up?
## Answers
## 1.
## A
leads at
k=1
## ;
## B
leads at
k=10
and
k=60
## . As
k
shrinks the discount
## 1/(k+rank)
gets steeper, so a rank-1
hit's single large contribution outweighs
## B
's two deep-but-summed contributions — small
k
trusts one list's
top pick, large
k
rewards cross-list consensus.
- nDCG is
## 1.0
for any ordering that sorts gains high-to-low, e.g.
## [2, 2, 1, 0, 0]
(its DCG equals the IDCG). A
lower ordering pushes high gains deeper, e.g.
## [0, 0, 1, 2, 2]
scores well under 0.870. The driver: nDCG rises
as higher-gain docs sit at shallower (earlier) ranks — it rewards putting your best chunks first.
Further reading
## 1/3≈0.33

Robertson & Zaragoza — The Probabilistic Relevance Framework: BM25 and Beyond
Cormack et al. — Reciprocal Rank Fusion outperforms Condorcet and individual rank learning methods
Liu et al. — Lost in the Middle: How Language Models Use Long Contexts
BGE reranker and Cohere Rerank — production cross-encoder rerankers
pgvector hybrid search — combining BM25 + vectors in Postgres
Zheng et al. — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena — measures the length, position,
and self-preference biases head-on
RAGAS and TREC nDCG — production RAG-evaluation metrics and the canonical nDCG definition
Reference app
Study the reference app: the eval harness that scores retrieval with Recall@k / MRR / nDCG and adds an LLM-as-
judge — read
eval/
at tag
l07-eval
. It's the working version of this lecture's metrics over a small labelled set. Try
it live: <https://rag-demo.nat-d.uk>. It's a reference to learn from, not a homework answer.