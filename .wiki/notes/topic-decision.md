# Topic decision — ScamShield TH

**Status:** chosen (2026-10-21). Alternatives considered: Dorm Lease Checker, a fixed-up Customer Ticket Triage.

## Why not the original "Customer Ticket Triage" idea
It passes the minimum (structured output + RAG + agent + eval), but:
1. No retrieval metric/knob → can't show the required "measured improvement over a naive default".
2. No real KB source; all-synthetic tickets → leaky/easy eval, conflicts with "real input".
3. 30–50 items used for both dev and test.
4. Prompt-vs-agent before/after may not move categorization accuracy.
5. Generic: no routing destination, no UI, no advanced capability.
6. Planned to use Gemini Pro — rubric requires the class proxy (gemma).

## Why ScamShield TH
Real, current Thai problem; the reference app cannot answer it; Thai text exercises bge-m3's multilingual strength;
very demo-friendly (instructor pastes a new SMS → live verdict); covers 5–6 of 6 capability families.

## Users
Ordinary Thai users, elderly people and their family members who receive suspicious SMS / LINE / email messages.

## Design (draft)
| Family | How |
|---|---|
| (1) Structured output | Pydantic `Verdict`, prompt→parse→validate→repair |
| (2) RAG | official Thai advisories, bge-m3, chunks with source/url/date, cite `[n]` |
| (3) Evaluation | labelled message set + labelled relevant advisories |
| (4) Agent loop | native `tools=`, max_steps, duplicate-call guard, error strings |
| (5) Advanced | SQLite indicator DB via guarded SQL (SELECT-only, bind params, LIMIT) |
| (6) Interface | FastAPI + SSE streaming UI (agent trace + final verdict card) |

**Verdict schema**
- `scam_type`: enum `fake_parcel | fake_bank_or_loan | investment | romance | job_task | phishing_link | gov_impersonation | prize_lottery | legit | other`
- `risk_level`: `low | medium | high`
- `red_flags`: list[str] · `recommended_actions`: list[str]
- `citations`: built by code from the retrieval/tool trail, never trusted from model prose

**Tools (allow-listed)**
- `search_advisories(query)` — RAG over the advisory corpus
- `check_indicator(kind, value)` — kind ∈ {phone, domain, line_id, bank_account}; parameterised SQL lookup
- `inspect_url(url)` — pure Python: lookalike of known brands, punycode, suspicious TLD, URL shortener; no network

**Data (committed)**
- `data/advisories/` — official warning articles (ธปท., ตำรวจไซเบอร์/thaipoliceonline, ETDA 1212, สกมช., bank notices) via fetch script + raw text + metadata
- `data/messages/` — real scam messages quoted in news/official posts + genuine messages (real OTPs, real parcel/bank notices) as negatives
- `data/indicators.sqlite` — seeded from public reports
- User message is wrapped as untrusted data (scam texts may contain injection attempts)

## Decisions log
- 2026-10-22 — First agent pipeline live (inspect_url + check_indicator; RAG not yet). Verdict rules enforced in
  `Verdict` validator → repair loop: legit ⇔ low, any scam type (incl. `other`) ⇒ medium/high, medium/high needs ≥1
  red flag. Prompt lists red_flags *before* the decision. On the 8-item synthetic dev set this removed the
  false positives (OTP, Flash notice flagged medium → legit/low). Dev only — not a reportable number.
- Taxonomy overlap: bank-impersonation phishing flips between `fake_bank_or_loan` and `phishing_link`. Rule: the
  impersonated sector wins; `phishing_link` only when no sector fits. Expect this as a confusion in the report.
- Steam-gift case (real Discord DM): visible link is the *official* steamcommunity.com, so URL checks can't catch
  it — the signal is the unsolicited gift-behind-a-link. Prompt now says an official domain ≠ safe. inspect_url
  gained mixed-script / homoglyph / typosquat detection; such "strong" evidence (plus reported indicators) forces
  risk=high in code (`apply_evidence_floor`) — a deterministic guardrail worth an ablation in the report.
- 2026-10-22 — RAG live: 26 advisories (gov agencies, banks, AIS, news quoting them) → 210 chunks (600 chars,
  1-piece overlap), bge-m3 + pythainlp BM25 + RRF, dense-cosine `min_score` gate. **Finding (report material):**
  feeding retrieved advisories as evidence brought back false positives (OTP, Flash, AIS flagged) — the model treats
  "a warning on this topic exists" as proof. Fix: advisories go in a separate `<advisories>` block that may shape
  advice and name the matching warning but must not drive the decision; citations attach only to medium/high
  verdicts. Dev back to 9/9. Also: model quoted the OTP's own "ห้ามแจ้งรหัสนี้" as a red flag → prompt rule.
- Retrieval on dev: genuine messages still retrieve advisories at every gate ≤ 0.55 (bank/OTP topics are close in
  embedding space) — `min_score` alone can't separate them; needs the real test set to tune honestly.
- No public Thai SMS dataset to borrow; ThaiScamBench (KMITL, 2025) notes the "every scam has a URL, no legit one
  does" shortcut → our test set must include genuine messages with links.
- 2026-10-23 — **v1 on 53 real messages** (user's phone, PII redacted; `gambling` type added): recall 34/34 but
  genuine-with-link messages flagged — baseline FP 13/19, agent_norag 17/19 (tools made it worse: "unknown domain"
  read as suspicious). RAG run hit the proxy's per-window token cap (200k). Kept in `eval/results/v1/`.
  Fix protocol: seeded stratified split → dev (9 synth + 26 real) / test (27 real, untouched).
  Fixes on dev only: (1) code precheck — brand named in text vs link owner (`brands.csv`, 30 brands with evidence
  URLs) → CONSISTENT / MISMATCH evidence; no brand named ⇒ owner of official links is the sender; (2) type
  definitions aligned with the label guide (gambling sign-up bonus; fake shop promos = phishing_link); (3) token
  savings (advisory excerpts only to the verdict, 400 chars) + 429 retry. Dev: FP 1/13, recall 22/22.
  Retrieval knobs chosen on dev: hybrid + min_score 0.40 (R@3 0.773 vs dense 0.591; 0.45 drops to 0.636).
  Remaining dev FP: Thanachart surveyor notice (official link + bit.ly) — model distrusts the shortener.
- Gemini's proposed JSON (`is_scam`, free-text `category`, string advice) rejected: free text can't be scored,
  two fields can contradict, no quotes to highlight, no citations. `is_scam` is derived in code instead.

## Evaluation plan
- Split: few-shot/dev set kept **separate** from test set (test ≥ 40 messages, incl. legit negatives).
- Classification: macro-F1 over `scam_type`; precision/recall for scam-vs-legit (false positives matter).
- Retrieval: label relevant advisory ids per message → recall@5, MRR.
- Answer quality: LLM-as-judge faithfulness of advice vs. cited context (gemma, temp 0, rubric JSON),
  validated against ~20 human labels. Gemini may serve offline as a second judge only.
- **Baseline:** zero-shot gemma, no RAG, no tools.
- **Measured improvement:** dense-only vs hybrid BM25 (pythainlp tokenisation) + RRF; and/or tune `min_score` — one change at a time.

## Risks → likely failure cases for the report
- gemma 4B Thai understanding; confusing similar scam types.
- False positives on genuine bank/parcel messages.
- Prompt injection inside the scam text itself.
- Small labelled set → noisy numbers (report with counts).

## Proposal draft (milestone 1)
**EN:** ScamShield TH is an LLM agent that helps Thai users decide whether an SMS, LINE or email message is a scam.
Given a message, it returns a validated JSON verdict (scam type, risk level, red flags, recommended actions) grounded
in official Thai advisories (Bank of Thailand, Cyber Police, ETDA, NCSA) with citations. The agent (gemma-4-E4B-it via
the class proxy, native tool calling) can search the advisory corpus (bge-m3 RAG), look up reported phone numbers /
domains / LINE IDs in a guarded SQLite database, and inspect URLs for lookalike or punycode domains; it is served via
FastAPI with a streaming UI. We evaluate on a hand-labelled set of ≥40 real scam and genuine messages using macro-F1
and scam-vs-legit precision/recall against a zero-shot no-tools baseline, plus recall@5/MRR for advisory retrieval,
comparing dense-only vs hybrid (BM25+RRF) retrieval.

**TH:** ScamShield TH คือ agent ที่ช่วยคนไทยตัดสินว่า SMS/LINE/อีเมลเป็นมิจฉาชีพหรือไม่ โดยตอบเป็น JSON ที่ผ่านการตรวจ schema
(ประเภทกลโกง ระดับความเสี่ยง จุดน่าสงสัย คำแนะนำ) อ้างอิงคำเตือนทางการ (ธปท., ตำรวจไซเบอร์, ETDA, สกมช.) พร้อม citation
agent ใช้ gemma-4-E4B-it ผ่าน class proxy เรียก tool ค้นคำเตือน (RAG ด้วย bge-m3) ตรวจเบอร์/โดเมน/LINE ID ในฐาน SQLite
และวิเคราะห์ URL ปลอม ให้บริการผ่าน FastAPI + UI แบบ streaming วัดผลด้วยชุดข้อความจริง ≥40 ข้อ (macro-F1,
precision/recall scam vs ข้อความจริง) เทียบ baseline zero-shot ไม่มี tool และวัด retrieval ด้วย recall@5/MRR
เปรียบเทียบ dense-only กับ hybrid (BM25+RRF)
