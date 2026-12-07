# BUILDING LLM-POWERED APPLICATIONS · LECTURE 8 Evaluate RAG, Post-processing & Hybrid Search 

You can't improve what you don't measure — then make retrieval better. 

Press `F` for fullscreen · navigate with ← → 

You change your RAG chunk size and answers "feel" a bit better on the 3 questions you tried by hand. A teammate asks: "Is retrieval actually better, or worse?" What can you honestly say right now? 

Nothing rigorous — 3 hand-checks aren't a measurement; I need a metric on a labeled set ✓ 

It's better — I read the answers and they looked good 

It's worse — bigger chunks always hurt retrieval 

Can't tell without a bigger LLM to judge the answers 

From "it works" to "it's good" Last week You built a RAG pipeline (Lecture 6) Retrieve top-k chunks → answer + cite But: is the retrieval any good? 

Today Build a labeled eval set and measure retrieval with recall@k, precision@k, MRR, nDCG. Then improve it: postprocessing (dedupe + rerank) and hybrid search (BM25 + vectors). 

## By the end you can 



Build a labeled eval set (query → relevant ids) Compute recall@k, precision@k, MRR, nDCG by hand and in code Choose the right metric for the job Improve retrieval with a reranker + hybrid RRF Prove an upgrade by the number moving — one change at a time 

This IS HW4 

HW4 evaluates & improves RAG. Today you learn to score your HW3 retrieval and prove each upgrade helped — that's the grading rubric. 

Builds on L5 (vector store) and L6 (the RAG pipeline you're now measuring). 

## Two questions, two kinds of metric 

RAG can fail in two places. Measure them separately. 

Retrieval quality Did we fetch the right chunks? Cheap, automatic, no LLM needed: recall@k, precision@k, MRR, nDCG. 

Answer quality Given good chunks, is the answer faithful and useful? Harder — usually an LLM-asjudge. 

Fix retrieval first: if the right passage isn't in the top-k, no prompt can save the answer. 

## The labeled eval set 

A handful of queries with their known-relevant doc ids. Build it once, by hand. 

`# query` → `the doc ids that SHOULD be retrieved EVAL = [ {"q": "term code 1/2026",    "relevant": {"d3"}}, {"q": "run python sandbox",  "relevant": {"d7", "d9"}}, {"q": "what is RAG",         "relevant": {"d1"}}, ]` 

20–50 labeled queries is plenty to catch regressions. Treat it like a test suite for retrieval. 

## Building the eval set: two routes 

Hand-label (gold) Write 15–20 real questions, then read the corpus and record the chunk ids that genuinely answer each. Slow, but every label is trustworthy. Your HW4 baseline. 

Bootstrap with an LLM Hand each chunk to a model: "write a question this answers." The chunk's id becomes its label — free, at corpus scale. 

The catch: generated questions can be lazily keyword-shaped (lifted verbatim), making BM25 look fake-great. So spot-check ~10% by hand and throw out the lazy ones. A defensible 50-query set: bootstrap 45, hand-write 5 hard ones, audit a sample. 

## The four metrics 

#### recall@k 

Of the relevant docs, how many landed in the top-k? Did we find it? recall@ _k_ = ∣rel ∩top _k_ ∣/∣rel∣ precision@k 

Of the top-k returned, how many are relevant? How much noise? precision@ _k_ = ∣rel ∩top _k_ ∣/ _k_ 

Average each metric over all queries in the eval set. rank. 

#### MRR 

Mean reciprocal rank of the first relevant hit — rewards a hit near the top. MRR = mean(1/rankfirst) nDCG 

Credits every relevant hit, discounted by depth. DCG = ∑ _i_ rel _i_ / log2( _i_ + 1) , nDCG = DCG/IDCG 

`rel` = relevant set, `top_k` = first k retrieved, `i` = 

###### RECALL@K VS PRECISION@K 

## Grow k: recall climbs, precision falls 

One query, 4 relevant docs landing at ranks 1, 2, 5, 10 of a longer list. 

|k|recall@k|precision@k||
|---|---|---|---|
|1|0.25|1.00|recall@k—can the modelseethe<br>answer?|
|2|0.50|1.00||
|5|0.75|0.60|precision@k —how much junk did<br>I make it read?|
|10|1.00↑|0.40↓||



Pick the smallest k with high-enough recall — every extra chunk is tokens + "lost in the middle". And never report "recall" without its k. 

## recall@k & precision@k, worked by hand 

Query `"run python sandbox"` , relevant = `{d7, d9}` , retriever returned `[d2, d7, d5]` . Take k = 2 → top-2 = `{d2, d7}` . 

= Metric Formula Plug in recall@2 ∣rel ∩top2∣/∣rel∣ ∣{ _d_ 7}∣/2 0.50 precision@2 ∣rel ∩top2∣/ _k_ 1/2 0.50 

Only `d7` is in the top-2: of the 2 relevant we caught one (recall), and of the 2 returned one was right (precision). `d9` was never retrieved at all — no `k` would save it. Same intersection, different denominator: recall divides by relevant, precision by k. 

## Different metrics measure different things 











Recall asks “did we find it?”, MRR “how high?”, nDCG “graded + position”. Measure first, then tune. 

The one relevant doc d1 comes back at rank 3 in your list. recall@k uses a hard top-k cutoff; reciprocal rank looks at where the first hit lands in the whole list. With k=2, how do the two metrics treat this case differently? 

recall@2 counts it as a miss (d1 is past the top-2 cutoff), but reciprocal rank still credits it — it just sees a hit at rank 3 instead of rank 1 ✓ 

Both count it as a full hit, since d1 is somewhere in the list 

Both count it as a total miss, since d1 isn't in the top-2 

recall@2 credits it but reciprocal rank ignores anything past the top-2 

recall@k and MRR can disagree — on purpose Query `"what is RAG"` , relevant = `{d1}` , returned `[d8, d4, d1]` . The only good doc sits at rank 3. 

recall@2 = 0.00 recall@k stops at the cutoff. Top-2 = `{d8, d4}` — `d1` is past `k` , so as far as recall@2 cares, we missed it. 

RR = 0.33 

RR scans the whole list for the first hit. `d1` is found at rank 3, so RR = 1/3 ≈ 0.33 — found, just deep. 

recall@k asks "inside my cutoff?"; RR asks "how high overall?". Both are right — they answer different questions. A reranker that lifts `d1` to rank 1 fixes both. 

###### Eval Metrics 

```
# Measure a toy retriever over a labeled eval set. Pure stdlib, no LLM call.
# RANKED = the doc ids the retriever returned (best first).
# RELEVANT = the ids that SHOULD have been retrieved.
import math
```

```
EVAL = [
```

```
    {"q": "term code 1/2026",   "relevant": {"d3"},       "ranked": ["d3", "d7", "d1"]},
    {"q": "run python sandbox", "relevant": {"d7", "d9"}, "ranked": ["d2", "d7", "d5"]},
    {"q": "what is RAG",        "relevant": {"d1"},       "ranked": ["d8", "d4", "d1"]},
]
```

```
defrecall_at_k(ranked, relevant, k):       # of the relevant, how many in top-k?
returnlen(set(ranked[:k]) & relevant) /len(relevant)
```

```
defprecision_at_k(ranked, relevant, k):    # of the top-k, how many relevant?
returnsum(1for d in ranked[:k] if d in relevant) / k
```

###### Ndcg Graded 

```
# nDCG with GRADED relevance: a doc can be perfect (2), partial (1), or
# irrelevant (0). DCG discounts each hit by log2(rank+1); nDCG = DCG / IDCG,
# where IDCG is the DCG of the IDEAL ordering. Pure stdlib. Ctrl/Cmd+Enter.
import math
```

```
defdcg(gains):                                  # sum gain / log2(rank + 1)
returnsum(g / math.log2(i +1) for i, g inenumerate(gains, start=1))
```

```
defndcg(gains):                                 # normalise by the ideal ordering
    ideal =sorted(gains, reverse=True)
    denom =dcg(ideal)
returndcg(gains) / denom if denom else0.0
```

```
# Binary case: 1 = relevant hit, 0 = miss, in the order returned.
binary = [0, 1, 0, 1, 0]                         # hits at ranks 2 and 4
```

## Graded nDCG, with the arithmetic 

|Gains<br>`[2,`|`0, 1, 0`|`, 2]`in rank order—a perfect|doc on top, theother perfect doc buried at|
|---|---|---|---|
|rank 5. Eac|h gain di|scounted by<br>.<br>log<br> (_i_+<br>2<br>1)||
|rank i|gain|÷ log₂(i+1)<br>= contrib||
|1|2|1.000<br>2.000|DCG = 2.000 + 0.500 + 0.774 =<br>3.274|
|2|0|1.585<br>0.000|ideal order<br>`[2,2,1,0,0]` :|
|3|1|2.000<br>0.500|IDCG = 3.762<br>|
|4|0|2.322<br>0.000|0.870<br>nDCG =<br> ≈<br>3.762<br>3.274|
|5|2|2.585<br>0.774||



Not 1.0: the rank-5 perfect doc should have sat at rank 2. MRR would've scored full marks the moment rank 1 was relevant — blind to the buried hit. Use nDCG when order matters. 

Your retriever returns graded gains [2, 0, 1, 0, 2]: a perfect chunk at rank 1, but the OTHER perfect chunk buried at rank 5. You need several chunks AND their order to be right. Which metric reflects the buried chunk, and what does MRR say here? 

nDCG **≈** 0.87 (penalises the rank-5 perfect doc); MRR = 1.0, blind to it because rank 1 was already relevant ✓ 

nDCG = 1.0 (a perfect doc is on top); MRR = 0.2 because the second perfect doc is at rank 5 

Both nDCG and MRR drop to ~0.5 — they measure the same thing on graded relevance 

precision@5 is the only metric that sees the buried doc; nDCG ignores order 

Reciprocal rank is 1 divided by the rank of the first relevant doc. So as that first relevant doc shows up LOWER in the list, what happens to the reciprocal rank? 

It gets smaller — the deeper the first hit, the lower the score (best is a hit at rank 1) ✓ 

It gets bigger — a deeper hit means a higher score 

It stays the same — reciprocal rank ignores where the hit lands 

It drops to 0 once the hit falls outside the top 3 

Your RAG only needs ONE good chunk to answer most questions, and you stuff the top-5 into the prompt. You mainly want the best chunk near the TOP so the model isn't distracted. Which metric should you optimise first? 

MRR — it rewards putting the first relevant hit near rank 1 ✓ 

precision@k — it counts how many of the 5 are relevant 

nDCG — you need credit for every relevant hit, in order 

recall@k with a huge k — just make sure the chunk is somewhere in the index 

Graded relevance gains in the returned order are [1, 0, 2, 0, 2] (a "partial" doc at rank 1, two "perfect" docs at ranks 3 and 5). Will nDCG be 1.0? 

No — the ideal order is [2, 2, 1, 0, 0]; this list buries perfect docs, so nDCG < 1.0 ( **≈** 0.74) ✓ 

Yes — every relevant doc appears somewhere in the list, so nDCG = 1.0 

Yes — nDCG only cares that the rank-1 doc is relevant, and it is 

No — nDCG is always 0.0 unless the list is sorted alphabetically 

## Answer quality: LLM-as-judge 

Retrieval metrics need labels and stop at the chunks. To grade the final answer, ask a strong model to score it. 

```
# grade faithfulness against the retrieved context
```

```
{"role": "system", "content":
```

```
"Score 1-5 how well the ANSWER is supported by the CONTEXT. "
```

```
"Reply with only the number."}
```

Judge for faithfulness (grounded, no invention), relevance, and completeness. Cheaper and faster than humans, but a judge has biases — validate it against a few human labels first. 

## The LLM judge has three biases 

Length Position Self-preference Scores longer answers In "A or B?" favors the Rates its own style higher. higher — mistakes first option. Run both Don't grade with the verbosity for orderings; a real win model that wrote the answer. completeness. survives the swap. 

Two defenses: force a rubric + strict format (bare int or JSON), and validate against ~20 human labels before trusting at scale. Pin `temperature=0` . 

A sloppy judge gives confident, wrong, repeatable numbers. Fix the rubric on the obvious cases before scaling to 500 answers. 

You use gemma as an LLM-judge to score answer faithfulness 1-5. Before trusting its scores at scale, what's the FIRST thing to do? 

Validate it against a handful of human labels, and pin temperature=0 for repeatable grades ✓ 

Trust it — it's an LLM, so it understands language better than metrics 

Use the same model that wrote the answer, so the style matches 

Skip retrieval metrics entirely now that the judge grades end-to-end 

THINK · PAIR · SHARE — 3 MIN 

Where could the judge be wrong? 

An LLM-judge scores two RAG answers to the same question and prefers answer B. Before you trust it — name a bias that could explain the preference without B being better. 

Known judge biases 

Length — longer ≠ more faithful Self-style — favours its own phrasing Position — favours the first option shown 

##### Defences 

Validate vs. human labels first Pin `temperature=0` for repeatable grades Swap A/B order; re-ask to catch position bias 

A judge is a measurement instrument — calibrate it before you report its numbers. 

Post-processing the retrieved chunks 

Don't feed raw top-k to the model. Clean it up first. 

Deduplicate Near-identical chunks waste context and crowd out variety. Drop overlapping passages before assembling the prompt. 

Rerank Retrieve a wide net (k=20), then reorder with a cross-encoder (query + chunk scored together) or LLM reranker; keep the top 3–5. Far sharper than first-pass scores. 

Retrieve broad → rerank precise. Retrieval (bi-encoder) is fast and scales; the cross-encoder is slow, so only it sees the short list. Production: `bge-reranker` , Cohere Rerank, or an LLM. 

Before the details: the right chunk often comes back from first-pass retrieval at rank 8, so you only ever keep the top 3. What's the best fix to get it into the prompt? 

Retrieve a wider net (e.g. top-20), then rerank that shortlist and keep the top 3 — the good chunk gets lifted up ✓ 

Just keep the top 3 but lower the embedding model's temperature 

Always send all 20 chunks to the model so nothing is ever dropped 

Re-embed the query a second time and average the two first-pass rankings 

###### Rerank Measured 

```
# Reordering isn't the goal — a HIGHER metric is. Score first-pass vs reranked
```

```
# against a labeled eval set and watch the number move. Pure stdlib. Ctrl/Cmd+Enter.
EVAL = [
```

```
    {"q": "how to run python in the sandbox", "relevant": {"d01"},
"first_pass": ["d05", "d02", "d01", "d09", "d18"]},   # d01 buried at rank 3
    {"q": "what does the term code 1/2026 mean", "relevant": {"d02"},
```

```
"first_pass": ["d09", "d12", "d02", "d05", "d16"]},   # d02 buried at rank 3
]
```

```
CHUNKS = {
```

```
"d01": "students run python in an in-browser piston sandbox",
```

```
"d02": "the term code 1/2026 means semester 1 of 2026",
```

```
"d05": "admins manage course content and lectures",
```

```
"d09": "enrollment maps a student to a course under a term",
```

```
"d12": "students can register for a course each term",
```

- `"d16": "a lecture has an order index title and summary",` 

- `"d18": "hybrid search fuses keyword and vector rankings",` 

```
}
```

###### Dedupe 

```
# Dedupe BEFORE the prompt: overlapping chunks (from chunk overlap in L6) waste
# context budget. Walk best-first, drop any chunk too similar to one already kept.
# In the sandbox a stdlib Jaccard word-overlap stands in for the bge-m3 cosine
# you'd use in production. Pure stdlib. Ctrl/Cmd+Enter.
```

```
defjaccard(a, b):                         # production: cosine over bge-m3 vectors
    A, B =set(a.lower().split()), set(b.lower().split())
returnlen(A & B) /len(A | B) if (A | B) else0.0
```

```
defdedupe(chunks, threshold=0.6):         # chunks: list of (id, text), best first
    kept = []
```

```
for cid, text in chunks:
```

```
ifall(jaccard(text, kept_text) < threshold for _, kept_text in kept):
            kept.append((cid, text))
return kept
```

Why do we use a fast bi-encoder to retrieve millions of chunks but only a slow cross-encoder to rerank a 20-item shortlist? 

Bi-encoder embeds query and chunk separately (chunk vectors precomputed once **→** scales); crossencoder scores query+chunk together (more accurate but one forward pass each **→** too slow for the whole corpus) ✓ 

Cross-encoders are less accurate, so we only risk them on a small list 

Bi-encoders can't read text, so they're only safe on tiny corpora 

They produce identical scores; using both is just defensive redundancy 

Hybrid search: keyword + vector Sparse — BM25 Dense — vectors Lexical: scores exact word matches, weighted by rarity. Great for names, codes, acronyms — but blind to blurs. synonyms. 

Dense — vectors 

Semantic: matches meaning. Finds "automobile" for "car" — but can miss an exact rare term the embedding blurs. 

They fail in different ways, so combine them. Run both, then fuse the two ranked lists into one. 

A user searches for the exact code "1/2026". Pure vector (semantic) search keeps surfacing generic "enrollment term" passages and misses the chunk with the literal code. What does adding keyword (BM25) search to the mix buy you? 

BM25 nails the exact rare token "1/2026" that the embedding blurred — they fail differently, so fusing both lists catches what either alone misses ✓ 

Nothing — vector search is strictly better, so BM25 only adds noise 

BM25 understands synonyms, so it replaces the vector search entirely 

It lets you drop the eval set, since two retrievers can't both be wrong 

## BM25 = keyword counting in three knobs 

Why BM25 beats naive term counting: it multiplies an IDF weight by a saturating TF factor with a length penalty. 

IDF — rarity A match on `"piston"` (5/1000 docs) outweighs `"the"` (900/1000). Rare terms carry the signal. 

TF saturation More hits help, but with diminishing returns — 20 occurrences ≈ 2.3× one, not 20×. Capped near `k1+1` . 

Length penalty 

The same 3 hits count for more in a short focused passage than buried in a long padded one — controlled by `b` against the average doc length. 

Unbeatable for exact tokens — ids, codes, names — where dense vectors can blur. Next slide: these knobs in runnable numbers. 

###### Bm25 Score 

```
# BM25 in three knobs, on hardcoded numbers — no corpus needed. Pure stdlib.
import math
```

```
# --- IDF: rare terms weigh far more than common ones ---
N =1000# docs in the corpus
df = {"the": 900, "piston": 5}    # how many docs contain each term
```

```
defidf(term):
    n = df[term]
return math.log((N - n +0.5) / (n +0.5) +1)
```

```
print(f"IDF('the')    = {idf('the'):.3f}   (in 900/1000 docs -> tiny weight)")
print(f"IDF('piston') = {idf('piston'):.3f}   (in 5/1000 docs -> big weight)")
# --- TF saturation + length penalty ---
k1, b, avgdl =1.5, 0.75, 100
```

## Reciprocal Rank Fusion 

BM25 and vector scores aren't on the same scale — so fuse by rank, not raw score. 

```
# sum 1 / (k + rank) across every list a doc appears in
score(doc) = sum( 1 / (k + rank_in_list) )   # k ~ 60
```

A doc ranked high in either list rises; a doc ranked high in both wins. No tuning of score weights, no normalisation — just ranks. 

Simple, robust, and the default fusion in most hybrid search stacks (and you'll see it in the reading's runnable example). 

###### Rrf Proof 

```
# Prove hybrid helps: fuse BM25 + vector with RRF, score all three on one query.
defrrf(rank_lists, k=60):
```

```
    scores = {}
```

```
for ranked in rank_lists:
```

```
for rank, doc inenumerate(ranked, start=1):
```

```
            scores[doc] = scores.get(doc, 0.0) +1/ (k + rank)
returnsorted(scores, key=scores.get, reverse=True)
```

```
defrecall_at_k(ranked, relevant, k):
```

```
returnlen(set(ranked[:k]) & relevant) /len(relevant)
```

```
relevant = {"d1", "d7"}                       # both should be retrieved
bm25 = ["d1", "d3", "d5", "d2", "d7"]         # keyword: nails d1 (rare term), buries d7
vector = ["d7", "d4", "d8", "d6", "d1"]       # semantic: nails d7, buries d1
fused =rrf([bm25, vector])
```

```
K =3
```

## RRF rewards consensus 



RRF adds 1/(k+rank) across the lists a doc appears in — a doc ranked decently in both beats one ranked #1 in only one. 

## The RRF **`k`** knob ( **≈** 60) 

A doc at rank  contributes _r_ . The size of 1/( _k_ + _r_ ) `k` decides how steeply rank matters. 

Small k (e.g. 1) Rank 1 ( `1/2` ) dwarfs rank 2 ( `1/3` ) — top ranks steamroll. Being #1 in one list can win outright. 

Large k (e.g. 60) vs 1/61 1/62 are nearly equal — the discount flattens, so being in many lists matters more than being #1 in one. 

Default `k = 60` is a mild flattening that stops any single list's #1 from dominating the fusion. Practice #3 pushes `k` down to 1 so you can feel the sharpening. 

###### Rrf Ktuning 

```
# The RRF k-knob under your fingers. k flattens the 1/(k+rank) discount:
# small k trusts ONE list's top pick; large k rewards cross-list consensus.
defrrf(rank_lists, k):
    scores = {}
for ranked in rank_lists:
for rank, doc inenumerate(ranked, start=1):
            scores[doc] = scores.get(doc, 0.0) +1/ (k + rank)
return scores
```

```
# "A": bm25's rank-1 exact-term hit, in NO other list.
# "B": sits mid-pack in BOTH lists (rank 5 and rank 6) — weak two-list consensus.
bm25 = ["A", "p", "q", "r", "B", "s"]     # A@1, B@5
vector = ["t", "u", "v", "w", "x", "B"]   # B@6
```

```
for k in (1, 10, 60):
    s =rrf([bm25, vector], k)
    top ="A"if s["A"] > s["B"] else"B"
print(f"k={k:<3} A={s['A']:.4f}  B={s['B']:.4f}  ->  top doc: {top}")
```

### Fusion 



<!-- Start of picture text -->
BM25 keyword<br>Ranked list A<br>search<br>Reciprocal Rank  Top chunks to<br>Query Rerank top-N<br>Fusion prompt<br>Vector search Ranked list B<br><!-- End of picture text -->

On HW4 you add BOTH a reranker AND hybrid search at once, and recall@k goes up. What's the problem with what you just learned? 

You can't tell WHICH change helped — add one at a time and re-measure each ✓ 

Nothing — recall went up, ship both 

recall@k is the wrong metric for reranking; only MRR counts 

You should have raised the LLM temperature to confirm the gain 

## Recap & what's next 

You can now 

##### Next lecture 

Build a labeled eval set (query → relevant ids) Compute recall@k, precision@k, MRR, nDCG 

Lecture 9 

Structured Retrieval / Query Construction — turn a natural-language question into a precise query with metadata filters, as we move into the agents block. 

Dedupe + rerank with a crossencoder 

Fuse BM25 + vectors with RRF 

Measure your HW3 retrieval, then add hybrid + rerank and watch the metrics move. 

