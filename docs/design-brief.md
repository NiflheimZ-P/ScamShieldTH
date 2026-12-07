# Design brief — ScamShield TH (web app UI)

## 1. What we're building
ScamShield TH is a web app where a Thai user pastes a suspicious SMS, LINE or email message and gets a
clear answer: **is this a scam, how risky is it, why, and what should I do now** — backed by citations
to official Thai advisories (Bank of Thailand, Cyber Police, ETDA 1212, NCSA).

Behind the scenes an AI agent works in visible steps (searching advisories, checking a phone number /
link / LINE ID against a database of reported scams, inspecting a URL), then returns a structured verdict.
The UI should make those steps visible while they happen, then land on a verdict the user can trust.

It is a university capstone project, so it will be **demoed live** (projector + screen recording) and
graded partly on how clearly it shows what the AI did.

## 2. Users
- **Primary:** ordinary Thai adults who just got a suspicious message, often on a phone.
- **Important secondary:** older people (55+) and the family members who help them.
  → large, readable Thai type; high contrast; few choices per screen; no jargon.
- **Demo audience:** instructor and classmates watching on a projector.

## 3. Tone
Calm, trustworthy, plain-spoken. Helpful like a sensible friend, not alarming. Avoid scare tactics,
flashing red everywhere, hacker/skull imagery, or "cyber" neon clichés. A high-risk result should be
unmistakable but still calm and actionable.

**Do not** use logos, seals, colours or names in a way that suggests the app is run by the Bank of Thailand,
the police, or any government body or bank. It *cites* them; it is not them.

## 4. Screens and states

### 4.1 Check (home)
- Short headline + one-line explanation (Thai first; English optional secondary).
- Large multi-line text area: "วางข้อความที่สงสัยตรงนี้" (paste the suspicious message here).
- Optional channel selector: SMS · LINE · อีเมล · อื่น ๆ.
- (Later / nice-to-have) attach a screenshot instead of text.
- Primary button: "ตรวจสอบ" (Check). Disabled when empty; max 4,000 characters with a counter.
- 3–4 example messages the user can tap to try (great for the live demo).
- Privacy note: don't paste passwords/OTP codes you haven't used; we don't store messages (wording TBD).

### 4.2 Analysing (streaming)
The agent emits steps in real time. Show them as a live, readable timeline, e.g.:
1. 🔎 ค้นคำเตือนที่เกี่ยวข้อง — "พัสดุตกค้าง ลิงก์ชำระค่าธรรมเนียม" → found 3 advisories
2. 🔗 ตรวจลิงก์ — `thaipost-th.co` → lookalike of thailandpost.co.th, new TLD
3. 📞 ตรวจเบอร์ — `08x-xxx-1234` → reported 12 times
Each step: icon, short Thai label, the argument it used, a one-line result. Steps animate in as they arrive.
Include a "Stop" control. Total time may be 5–20 s — the screen must feel alive, never frozen.

### 4.3 Verdict (the most important screen)
Content (all from the API, see §5):
- **Risk level**: low / medium / high — the dominant element. Thai labels e.g. "เสี่ยงสูง — น่าจะเป็นมิจฉาชีพ".
- **Scam type** (one of: fake parcel, fake bank/loan, investment, romance, job/task, phishing link,
  government impersonation, prize/lottery, genuine message, other).
- **Summary** — 1–2 sentences.
- **Red flags** — a short list. Ideally the original message is shown with the suspicious parts highlighted
  (links, phone numbers, urgency words); design for highlights even if v1 only lists them.
- **What to do now** — 2–5 concrete actions (e.g. "อย่ากดลิงก์", "โทร 1441 สายด่วนตำรวจไซเบอร์").
  Make phone numbers easy to read (show them as text, not only as links).
- **Sources** — citation cards: title, issuing organisation, link. Must look like references, not ads.
- Secondary actions: check another message, copy/share the result (e.g. to send to a parent on LINE).
- Collapsible "How did we decide?" showing the step timeline from 4.2.

States to design: high risk · medium/uncertain · low risk / genuine message · "not enough information".
A genuine message must feel reassuring but still careful ("ดูเหมือนข้อความจริง แต่…").

### 4.4 Errors & edge cases
- Validation (empty / too long) inline on the form.
- Rate limited ("ลองใหม่ในอีก N วินาที").
- AI service failed mid-way (keep any steps already shown, show a friendly error + retry).
- Very long messages, messages with many links, English or mixed Thai-English messages.

### 4.5 About / how it works (small page)
For the demo and grading: what the app does, the pipeline in a simple diagram (message → agent → tools →
verdict), the data sources, and a small results table (accuracy numbers will be filled in later),
plus an honest "limitations" note. Clean, document-like.

## 5. Data the UI receives
`POST /api/scan` with `{ "message": string, "channel": "sms" | "line" | "email" | "other" | null }`
returns a Server-Sent Events stream of JSON events:

```jsonc
{ "type": "step", "tool": "search_advisories" | "check_indicator" | "inspect_url", "args": { ... } }
{ "type": "observation", "tool": "...", "summary": "found 3 advisories" }
{ "type": "verdict", "verdict": {
    "scam_type": "fake_parcel",
    "risk_level": "high",
    "summary": "...",
    "red_flags": ["..."],
    "recommended_actions": ["..."],
    "citations": [{ "title": "...", "source": "ธปท.", "url": "https://..." }]
} }
{ "type": "error", "message": "..." }
```
Number of steps varies (0–6). Text fields are Thai and may be long. Citations may be empty.

## 6. Technical constraints
- Next.js 15 (App Router) + React 19 + TypeScript + Tailwind CSS v4. Components should be easy to build
  with plain Tailwind; avoid designs that depend on heavy animation libraries.
- **Mobile-first** (most users are on phones), and it must also look good full-width on a projector.
- Thai typography: a good Thai web font (e.g. IBM Plex Sans Thai, Noto Sans Thai, Sarabun), generous line
  height; Thai text must not be clipped (tone marks above/below).
- Accessibility: WCAG AA contrast; never convey risk by colour alone (use words + icons); large tap targets;
  keyboard usable; screen-reader friendly live updates for the streaming steps.
- Light theme required; dark theme nice-to-have.

## 7. What we'd like back
1. A visual direction: colour palette (including the 3 risk colours), type scale, spacing, icon style.
2. Designs for: Check, Analysing, Verdict (high / medium / low / genuine / insufficient info), error states,
   About — mobile and desktop.
3. A small component list we can implement: message input, example chips, step timeline item,
   risk badge/banner, red-flag list / highlighted message, action list, citation card, toast/error banner.
4. Short notes on interaction (how steps animate in, transition from Analysing → Verdict, Stop behaviour).
