# Demo script + defence prep (private — .wiki is git-ignored)

## ก่อนอัด
- รัน backend (`uv run uvicorn app.main:app --port 8000`) + frontend (`pnpm dev`), `NEXT_PUBLIC_SCAN_MOCK=0`
- เช็ค index มีอยู่ (`data/index/advisories/`), ลองสแกน 1 ข้อความก่อนอัด (proxy มี rate limit ต่อช่วงเวลา — อย่ากดรัว)
- เตรียมข้อความไว้ใน Notepad: copy ทีละอันตอนอัด
- อัดด้วย Win+G หรือ OBS, ความยาว 3–6 นาที, พากย์สด

## สคริปต์ (≈5 นาที)
| เวลา | ภาพ | พูด |
|---|---|---|
| 0:00–0:30 | หน้าแรก | ปัญหา: SMS มิจฉาชีพเยอะ แต่ข้อความจริงจากแบรนด์ก็มีลิงก์เหมือนกัน → ScamShield ตอบว่าเสี่ยงแค่ไหน + ทำอะไรต่อ พร้อมอ้างอิงคำเตือนทางการ |
| 0:30–1:45 | **Success**: วาง `ขนส่งไม่สามารถจัดส่งพัสดุของคุณได้ ... www.fir-line.cc` (หรือ PEA ถอดมิเตอร์ `www.p.ea-rth.com`) | ชี้ trace สด: precheck/inspect_url บอกโดเมนเลียนแบบ, search_advisories เจอคำเตือนไปรษณีย์/กฟภ., ผล high + จุดน่าสงสัยไฮไลต์ในข้อความ + เบอร์ 1441 + citation |
| 1:45–2:30 | **Genuine**: วาง AIS `... https://m.ais.co.th/viuottaisth ...` | บอกว่าเวอร์ชันแรกเตือนข้อความแบบนี้เกือบทั้งหมด → เพิ่มการตรวจ "แบรนด์ที่อ้าง ↔ เจ้าของลิงก์" → ตอนนี้ได้ "ข้อความจริง" |
| 2:30–3:15 | **Screenshot**: Ctrl+V ภาพ SMS | อ่านภาพด้วย gemma vision → ข้อความเข้าช่องให้ตรวจแก้ก่อน (เพราะอ่านไทยผิดได้) |
| 3:15–4:15 | **Failure**: วางใบเคลมธนชาต `ท่านสามารถเปิดเอกสาร ด้วยเลขบัตรประชาชน 4 หลักท้าย ... tnibe.cc` | ข้อความจริงแต่ถูกเตือน high — ลิงก์ .cc ที่ไม่รู้จัก + ขอเลขบัตร ซึ่งแยกจากของปลอมไม่ได้ด้วยข้อความอย่างเดียว; คำแนะนำจึงบอก "ตรวจกับบริษัทผ่านช่องทางทางการ" |
| 4:15–5:00 | README ตารางผล | test 27 ข้อจริงที่ไม่ได้ใช้จูน: baseline เตือนผิด 3/10 → agent 1–2/10, จับ scam ครบ 17/17; min_score 0.40 ลด legit-hit 100→90% โดย recall ไม่ลด; ข้อจำกัด: ข้อมูลน้อย ความต่าง = 1–2 ข้อความ |

## คำถามที่น่าจะโดน + คำตอบสั้น
**ทำไมใช้ agent ไม่ใช่ prompt เดียว?**
v1: zero-shot เตือนข้อความจริง 13/19. ข้อมูลที่ช่วยตัดสินจริงคือ "ลิงก์เป็นของใคร" — ต้องคำนวณ (precheck, inspect_url, SQL) ไม่ใช่ให้โมเดลเดา. บน test: precision 0.850 → 0.944.

**ทำไม precheck เป็นโค้ด ไม่ให้โมเดลทำ?**
Deterministic, ทดสอบได้ (unit test), โมเดล 4B ไม่รู้ว่าโดเมนไหนเป็นของแบรนด์ไหน. โมเดลยังเป็นคนสรุปและอธิบาย.

**ตัวเลขเชื่อได้ไหม เห็น test แล้วจูนหรือเปล่า?**
v1 ใช้ทั้ง 53 ข้อ → เห็นปัญหา → แบ่ง dev/test แบบ seeded stratified ครั้งเดียว (`scripts/split_messages.py`) → แก้จาก dev เท่านั้น → test รันครั้งเดียว. v1 เก็บไว้ใน `eval/results/v1/`. ข้อจำกัด: test 27 ข้อ ความต่าง 1 ข้อความ ≈ 4–10 จุด.

**Measured improvement คืออะไร?**
`min_score` gate: naive (dense, ไม่มี gate) legit-hit 100% → 0.40 เหลือ 90% โดย R@3 คงที่ 0.824; ค่าเดิม 0.45 ทำ R@3 ตกเหลือ 0.765. เลือกค่าจาก dev. ตรงไปตรงมา: hybrid ชนะบน dev แต่เสมอบน test.

**RAG ช่วยไหม?**
ช่วย type macro-F1 (0.667 → 0.740) และให้ citation/คำแนะนำ แต่เพิ่ม FP 1 ข้อ (KKP สินเชื่อ) เพราะคำเตือนเงินกู้ปลอมทำให้โมเดลระแวง → เลยแยก advisories ออกจาก evidence และแนบ citation เฉพาะผลที่เตือน.

**proxy ไม่รองรับ response_format ทำยังไง?**
prompt ให้ตอบ JSON → extract → Pydantic validate (+ กฎข้ามฟิลด์) → repair ≤2 รอบ → ตัด quote ที่ไม่อยู่ในข้อความจริง. Tool phase ไม่สั่ง "JSON only" เพราะทำให้ tool_calls หาย.

**ความปลอดภัย?**
Key อยู่ backend เท่านั้น; tool allow-list + validate args; SQL read-only + bind params + LIMIT; ข้อความผู้ใช้ห่อ `<message>` ประกาศเป็นข้อมูล; inspect_url ไม่เปิดเว็บ; รูปเช็ค MIME + magic bytes; evidence floor บังคับ high เมื่อมีหลักฐานแข็ง.

**label มาจากไหน?**
ข้อความจริงจากมือถือ, ปกปิด PII; 11 ข้อเป็นการตัดสินของผู้รับ (`label_basis`) เช่น pizza.1112.to = scam เพราะ SMS จริงที่มีเลขออเดอร์ใช้ 1112pizza.com.

**ถ้าเจอแบรนด์ที่ไม่อยู่ใน brands.csv?**
ตัดสินจากเนื้อหา + กฎ TLD (.go.th/.co.th) — เป็นข้อจำกัดที่เขียนไว้; next step: RDAP อายุโดเมน.

**ตัวเลข eval ที่ต้องจำ**
- test: scam 17/17 ทุกระบบ; genuine flagged 3/10 (baseline) → 1/10 (no RAG) → 2/10 (RAG)
- precision 0.850 → 0.944 / 0.895; type macro-F1 0.667 → 0.740 (RAG)
- v1 (ก่อนแก้): agent เตือนข้อความจริง 17/19
- retrieval: R@3 0.824, legit-hit 1.00 → 0.90 ที่ min_score 0.40
