# Signal Matrix — คู่มือระบบฉบับเต็ม (อัพเดตล่าสุด)

> เอกสารนี้สรุปทั้งระบบ (frontend + backend) ให้ chat ใหม่เริ่มงานได้ทันทีโดยไม่ต้องอธิบายซ้ำ
> วางไฟล์นี้ไว้ที่ root ของ repo `signal_supabase` เป็น `README.md`
> **🆕 อัพเดต 2026-12-31 (อ่านส่วนท้ายไฟล์ "สิ่งที่เพิ่มช่วง ธ.ค. 2026"):** ระบบหลายผู้ใช้+ล็อกอิน, ตารางสรุป+แชตอ่านข้อมูล (Gemini ผ่าน Cloudflare Worker), P4 ยกเลิก · **Forward Model (1D/+7D/+14D) ถูกเลิกใช้แล้ว** — ข้อความเรื่อง Forward Model ด้านบนเป็นประวัติเท่านั้น แชตไม่พูดถึง
> **อัพเดตรอบนี้ (สำคัญที่สุด, 2026-09-21/22):** เพิ่ม Convergence/Divergence 4 ภาวะ (แท็บ Recovery Forecast) + Forward Model 1D + Price Timeline คาดการณ์ + **⚙️ Config Control panel** (แท็บใหม่ที่ backend — ผูก threshold 5 ตัวเข้าโค้ดจริงครบแล้วตามภาวะตลาด) + แก้บั๊ก order/limit ร้ายแรงที่ backend (pattern เดียวกับ frontend) + เพิ่มหัวข้อ **Supabase schema** และ **Deployment (Cloudflare/GitHub Pages)** เต็มรูปแบบ — ดูหัวข้อ "🗳️ Convergence/Divergence", "🔮 Forward Model 1D", "⚙️ Config Control", "🗄️ Supabase", "☁️ Deployment" ด้านล่าง
> **อัพเดตก่อนหน้า (2026-09-18/19):** เพิ่มแท็บใหม่ **"🌊 จุดเปลี่ยนรอบ" (Turning Point Monitor)** ฝั่ง frontend — รวม Gate + Breadth Saturation (2 แท่ง) + Divergence Trend คำนวณสดจาก Supabase ล้วนๆ ไม่พึ่ง backend เลย + แก้บั๊ก dedupe หลาย session/วัน 3 จุด + Forward Model แยกป้าย 4 กรณี (++/--/+-/-+) พร้อมปุ่มเช็ค accuracy แยกตามคู่สัญญาณ
> **อัพเดตก่อนหน้า:** แก้บั๊ก sign ของ weight เสร็จสมบูรณ์ทั้งวงจร (คำนวณ weight + กลับทิศทางเปรียบเทียบใน 10 จุด) — ก่อนหน้านี้แก้แค่ครึ่งเดียวแล้วเกิดบั๊กใหม่ (STX ร้อนสุดกลับได้ BUY, ONDS เย็นสุดกลับได้ SELL) วันนี้แก้ครบวงจรแล้วยืนยันด้วยข้อมูลจริง
> **อัพเดตล่าสุด (2026-09-10):** เพิ่ม Fear Streak Badge (มิติใหม่ ไม่แตะของเดิม) + สร้างระบบ ML Forward Model 7D/14D ทดลองคู่ขนาน (ดูหัวข้อ "ML Forward Model" — ตอนนี้ผ่านเกณฑ์ >55% แล้ว ดูหัวข้อ Turning Point Monitor) + แก้บั๊ก Leader Tag timing (บั๊กที่ 3 ของสาย Leader Tag ขัดกับ Action)

## หลักการออกแบบ (อ่านก่อนอย่างอื่น)

ระบบช่วยตัดสินใจซื้อขายหุ้น ~34-38 ตัว ใช้ ML ช่วยสอบทาน **คนตัดสินใจสุดท้ายเสมอ ไม่มี auto-trade**

**3 แกนที่ตั้งใจแยกอิสระจากกัน:** ML แยกกัน (Momentum vs Value) · ข้อมูลจริง (seed vs live) · การตัดสินใจของคน

**ML คือฐานที่จำเป็นแต่ไม่พอเพียง:** ML ช่วยชี้ว่าฟีเจอร์ไหนสำคัญ (เช่น GroupRS ที่ยืนยันซ้ำหลายรอบ train ทั้ง 2 โมเดล) แต่ไม่รู้จักบริบทปัจจุบันเสมอไป — ต้องเช็คคู่กับสถิติจริงเสมอผ่าน Convergence

**ทุกอย่างต้องมองผ่านภาพรวมตลาดก่อน:** สัญญาณรายตัวเป็นแค่ "ภาพซูมเข้า" — ต้องรู้ก่อนว่าอยู่ช่วงไหนของรอบตลาดใหญ่ ไม่งั้นตีความสัญญาณย่อยผิดทางได้ง่าย

**หลักการตัดสินใจที่ยึดจริง (ยืนยันจากการใช้งานจริงหลายวัน):** ไม่ตัดสินใจจาก P&L เป็นหลัก แต่เช็คว่า **"รูปแบบที่เกิดขึ้นตรงกับสมมติฐานที่ตั้งไว้ตอนเข้าไหม"** — SL/TP ทั้งระบบออกแบบมาตอบคำถามนี้ ไม่ใช่ตอบว่า "กำไร/ขาดทุนเท่าไหร่"

**ความสัมพันธ์ 2 แอป:** backend train seed จากประวัติ (ฐานมั่นคง) → frontend refine ด้วย live snapshot (ทันเหตุการณ์) → ระบบใช้ live ก่อนเสมอ fallback seed ถ้ายังไม่เคย train

**กฎที่ยึดตลอดการพัฒนา:**
1. แต่ละส่วนทำหน้าที่เดียว แก้จุดหนึ่งไม่กระทบจุดอื่น
2. Fail gracefully — ไม่ error ไม่ block ส่วนอื่น
3. อย่าเชื่อ correlation/weight ที่ยังอ่อน (r<0.15) หรือ median ที่มาจาก sample น้อย (<5 รอบ) ว่าเป็นค่าจริงนิ่งแล้ว
4. ทุก error ต้องเช็คของจริงจาก DB ก่อนฟันธง ไม่เดาจาก error type
5. **ก่อนแก้ไฟล์ backend/frontend ทุกครั้ง ต้องขอไฟล์ปัจจุบันจริงจากผู้ใช้ก่อนเสมอ**
6. **เวลาถอด UI ส่วนไหนออก ต้องเช็คว่ามีโค้ดจุดอื่นเรียกใช้ element แบบไม่มีเงื่อนไขไหม**
7. **เพิ่มเงื่อนไข/ฟีเจอร์ใหม่เฉพาะที่ให้ข้อมูลมิติใหม่จริง** ไม่เพิ่มเพื่อกรองซ้ำมิติเดิม
8. **ข้อมูลนิ่ง (คำนวณจากประวัติจริง) ต้องซิงค์ให้เหมือนกันทั้ง 2 แอป ผ่าน Supabase — ข้อมูลต่อยอดสดใช้ตัดสินใจในตัวเองได้เลย ไม่ต้อง sync กลับ**
9. **เวลาแก้ทิศทาง/สเกลของค่าตัวไหน ต้อง grep หาทุก occurrence ของ field name ที่เกี่ยวข้องทั้งไฟล์ ไม่ใช่ไล่ตามแค่ชื่อฟังก์ชันที่จำได้** — บทเรียนจากบั๊ก sign-direction ที่แก้ไม่ครบรอบแรก (ดูรายละเอียดด้านล่าง)

---

## ⚠️⚠️ บั๊กใหญ่ที่สุดที่เจอ — Sign ของ weight/composite score (แก้ครบแล้ว 2026-09-09)

### ต้นตอ
ทุกจุดที่ train ML (`runMLTrain`/`mlStep3` ที่ backend, `trainLive`/`trainValueLive` ที่ frontend) คำนวณ weight ด้วย `Math.abs(corr)/total` — **ทิ้งเครื่องหมายของ correlation ไปเก็บแค่ขนาด** ทำให้ feature ที่มี correlation จริงเป็นลบ (เช่น Heat -0.08, RSI -0.04 — ยืนยันจากตลาดหมียาวที่ train มา) ถูกบวกเข้า composite score ในทิศทางบวกเสมอ **ผลคือหุ้นร้อนจัด (RSI 87+, EXTREME) กลับได้คะแนนสูงราวกับเป็นหุ้นดี**

### แก้ขั้นที่ 1 — คำนวณ weight ให้เก็บ sign (เสร็จ)
5 จุด: backend `runMLTrain()`, `mlStep3()`, `trainValueModel()`; frontend `trainLive()`, `trainValueLive()` — เปลี่ยนจาก `Math.abs(corr)/total` เป็นเก็บ sign ไว้ (`corr/total`) ยัง normalize ด้วยผลรวม "ขนาด" เหมือนเดิม

**ผล:** composite score กลับทิศทันที — หุ้นร้อนจัดได้คะแนนต่ำ/ติดลบมาก (สมเหตุสมผลแล้ว) หุ้นเย็น/กลุ่มแข็งแรงได้คะแนนสูงกว่า

### แก้ขั้นที่ 2 — กลับทิศทางเปรียบเทียบทุกจุดที่ใช้ threshold (เสร็จ — สำคัญที่สุด)
**นี่คือจุดที่พลาดตอนแรก** — แก้แค่ขั้นที่ 1 แล้วคิดว่าจบ แต่ลืมว่าโค้ดทุกจุดที่ "แปลคะแนนเป็น action" ยังเทียบทิศเดิม ("คะแนนต่ำ = ปลอดภัย ซื้อได้") ซึ่งเคยถูกตอน scale เป็นบวกล้วน แต่ scale กลับทิศแล้ว **ทำให้หุ้นร้อนสุด (STX RSI92) ถูกแนะนำ BUY และหุ้นเย็นสุด (ONDS RSI58) ถูกแนะนำ SELL สลับกันไปหมด** — เจอจาก user ทดสอบเทียบ 2 ตัวจริงแล้วสังเกตความขัดแย้ง

ต้องกลับทิศเปรียบเทียบครบ **10 จุด**:

| # | ไฟล์ | จุด | อะไรเปลี่ยน |
|---|---|---|---|
| 1 | Backend | `autoTrain()` percentile threshold | tBuy=percentile สูง(ปลอดภัย) / tSell=percentile ต่ำ(ร้อนสุด) — สลับจากเดิม |
| 2 | Backend | `mlStep3()` percentile threshold | เหมือนข้อ 1 (ปุ่ม TRAIN ML) |
| 3 | Backend | `aiLabel()` | ป้าย BUY/SELL/STRONG BUY บนการ์ดหลัก SIGNAL MATRIX |
| 4 | Backend | `portfolioAction()` | คำแนะนำ "ซื้อเพิ่ม/ขายบางส่วน/ขายหมด" ใน Portfolio backend |
| 5 | Backend | `compClr()` + `gradeLabel()` | สีตัวเลขคะแนน + ป้าย "FRESH BUY/MOMENTUM" — จุดที่ทำให้ STX ดูน่าซื้อผิดๆ |
| 6 | Backend | `renderThresholds()` + `renderScoreChart()` zone | ข้อความ/สี/zone chart อธิบาย threshold ในหน้า ML Analyzer |
| 7 | Frontend | `compositeToAction()` | action ที่บันทึกเข้า `stock_signals` (Supabase) |
| 8 | Frontend | `leaderTag` inline logic | **จุดที่พลาดไปรอบแรกจริงๆ** — logic คำนวณ "Leader Tag" แยกก้อนจาก action/signal ใช้ `comp`/`mlConfig.thresholds` ตัวเดียวกันแต่เขียนเงื่อนไขซ้ำเอง ไม่มีชื่อฟังก์ชันแยกให้ grep เจอง่าย ทำให้ Leader Tag กับ Action ขัดกันเอง |
| 9 | Frontend | สีคอลัมน์ "ML Score" ในตาราง SIGNAL MATRIX | เจอตอน grep ซ้ำหา `thresholds.buy_add`/`sell_all` ทั้งไฟล์ |
| 10 | — | (สำรอง — ตรวจสอบด้วย `grep -n "thresholds\.\|mlThresholds\."` ทั้ง 2 ไฟล์ทุกครั้งที่แก้ scale) | |

**บทเรียนสำคัญ:** จุดที่ 8-9 คือเหตุผลที่เพิ่มกฎข้อ 9 ด้านบน — ต้อง `grep` หา **field name** (`.buy`/`.sell`/`.partial`/`thresholds.buy_add` ฯลฯ) ทั้งไฟล์เสมอเวลากลับทิศ/เปลี่ยน scale ไม่ใช่ไล่ตามแค่ชื่อฟังก์ชันหลักที่จำได้ เพราะ logic อาจถูกเขียนซ้ำแบบ inline โดยไม่มีชื่อฟังก์ชันให้ grep เจอ

### ยืนยันผลถูกต้องแล้วจากข้อมูลจริง
เทียบ COHR (RSI84.6 EXTREME, GroupRS **+3.13** Memory) vs MRVL (RSI86.4 EXTREME ใกล้เคียงกัน, GroupRS **-3.15** Other) — COHR ได้ ML Score -7.6 (BUY/ADD), MRVL ได้ -18.9 (HOLD) — GroupRS (feature เดียวที่ทิศถูกมาตั้งแต่แรก ไม่เคยมีบั๊ก) ดึงผลลัพธ์ให้สมเหตุสมผลได้จริง ยืนยันว่าการกลับทิศทำถูกแล้ว

### ขั้นตอนที่ต้องทำหลัง deploy โค้ดที่แก้แล้ว
1. Deploy backend → กด **Train ML** + **Train Value** ใหม่ (คำนวณ threshold ทิศใหม่ + weight sign ใหม่)
2. กด **Save ML Config → Supabase**
3. Deploy frontend → กด **Train Live** + **Train Value Live** ใหม่
4. เช็คว่า action/Leader Tag/สี ตรงทิศกันหมดในทุกตาราง

### สิ่งที่ยืนยันแล้วว่า "ไม่กระทบ" ไม่ต้องแก้
- **Score (Screener filter, 0-8 point)** — มาจากกฎ rule-based ง่ายๆ (price>EMA20 ฯลฯ) คนละสูตรกับ composite/ML ไม่เคยผ่าน weight ที่มีบั๊กเลย เกณฑ์ scoreMin เดิม (5/3) ยังใช้ได้ปกติ
- **GroupRS (Screener filter)** — มาจาก `computeGroupRegime()` สูตรสถิติดิบ (group avg - market avg) ไม่ใช่ weighted composite
- **Confidence A/B/C** — กฎ rule-based คงที่ (score 0-8 เทียบ threshold hardcode 7/5/0) ไม่เกี่ยวกับ ML เลย
- **Screener ทั้งหมด (pct50/RSI/Trend ดิบ)** — ไม่เคยแตะ composite/weight เลยตั้งแต่ต้น

---

## สถาปัตยกรรม 2 แอป

| แอป | Deploy ที่ | ไฟล์ | หน้าที่หลัก |
|---|---|---|---|
| **Backend** | GitHub Pages, repo `signal_supabase` | `index_backend.html` | Train ML จากประวัติ (seed), Portfolio (มุมมองวิเคราะห์อิสระ ไม่ sync มา frontend), ML Analyzer, สรุป Stock ล่าสุด |
| **Frontend** | Cloudflare Workers | `index_front.html` | Dashboard, ML Pick, Ranking, Screener, **Portfolio (จุดตัดสินใจ/ลงมือขายจริง)**, Train Live, **🌊 จุดเปลี่ยนรอบ (คำนวณสดล้วนๆ ไม่พึ่ง backend)** |

ทั้งคู่ต่อ Supabase project เดียวกัน (ID `dhnlnvppveotthhxkcdu`)

---

## Frontend — Screener (หัวใจของการตัดสินใจ) — 6 preset

| ปุ่ม | เงื่อนไข | ใช้เมื่อ |
|---|---|---|
| 🟢 พื้นฐาน | Trend UP, Conf A/B, Score≥5, Upside≥15, GroupRS≥0, สอดคล้อง, **ConDiv = Bull Conv** (เพิ่ม 2026-10-03) | หาจุดเข้าเข้มสุด |
| 🟡 ปานกลาง | ผ่อน Score≥3, Upside≥10, **ConDiv = Bull Conv/Neutral** | หลักฐานแน่นสุดที่ยังผ่อนได้ |
| 🔴 สูง | ผ่อน Conf A/B/C, Upside≥5, GroupRS≥-2, **ConDiv = Bull Conv/Neutral** | ปลด Score/Convergence |
| 🔥 ร้อนเกิน | Trend UP, pct50≥8%, RSI≥70 | เตือนพิจารณาขาย |
| 🧊 ดิ่งหนักสะสม | Trend DOWN, pct50≤-5%, RSI≤30 | เตือนพิจารณาตัดขาดทุน |
| 💎 เด้งยืนยันแล้ว | pct50≤-2% + ราคาเพิ่มขึ้นต่อเนื่อง 3 รอบติด (hardcode) | กันหุ้นร่วงต่อเนื่องไม่มีวี่แววเด้งติดอันดับ |

> 🆕 (2026-10-03) Screener มี **🧭 โหมดตลาด** (ปกติ / ↔️ ไซด์เวย์) และ chip **📡 CONDIV** — ดูหัวข้อ "🧭 Screener โหมดตลาด + ตัวกรอง ConDiv" ด้านล่าง

**📍 กล่องบริบทตลาด (dynamic)** — โชว์ "กระทิง/หมีวันที่เท่าไหร่ เทียบ median" 3 ชั้น (ปกติ/จับตา±1วัน/เกินจริง) แค่โชว์ ไม่ auto-ปรับ filter

---

## Frontend — Portfolio (จุดตัดสินใจ/ลงมือขายจริง)

### 🧊 SL ใหม่ (RSI Recovery-based) — automate จริง
เคยแตะ RSI≤30 → ฟื้นเหนือ 30 ได้จริง → **ร่วงกลับต่ำกว่า 30 อีกครั้ง = 🔴 TRIGGER** ข้อมูล 2 ชั้น: ฐานนิ่งจาก backend (`recoveryTroughSince()`) + สดจาก session tracker ใน browser (รีเซ็ตเมื่อปิด/รีโหลดหน้า)

### 💎 TP Confidence — ยกระดับจาก "ตัวเลขดิบ" เป็น "สถานะความมั่นใจ" (ไม่ automate)
```
peak = max(momentum_peaks จาก backend, RSI สดตอนนี้ถ้า≥70)
rsiDropFromPeak = peak - currentRSI

🟢 ยืดแบบมีเหตุผล: rsiDropFromPeak≤0 (ยัง new high) + GroupRS≥0 + Volume=HIGH (ครบ 3 สัญญาณอิสระ)
🔴 อ่อนแรงหลายสัญญาณ: rsiDropFromPeak>5 + (GroupRS<0 หรือ Volume≠HIGH)
🟡 ทดสอบแนวต้าน: ที่เหลือ (ฟันธงไม่ได้ — เปิด modal เช็คเอง)
```
**เจตนา:** แทนที่การเดา ("จะทะลุแนวต้านไหม") ด้วยการรอสัญญาณจริงยืนยัน — ใช้ปรัชญาเดียวกับ SL (ไม่ทำนาย รอ pattern ยืนยัน) แต่ตั้งใจไม่ automate เพราะทำนายทิศทางราคาไม่ได้จากข้อมูลที่มี

**ผลทดสอบจริง (2026-09-08/09):** DELL ขาย +9.5% ตาม Capital Rotation แนะนำ (Upside บีบแคบ) ตัวกลุ่ม EXTREME (RSI88-95) ขึ้นแดงพร้อมกันหลายตัวเช้าวันถัดมา ตรงกับสมมติฐาน "ปลายกระทิง/พักตัว" ที่ผู้ใช้คาดไว้ล่วงหน้า (breadth กว้างผิดปกติ + day 3 ตรง median + ราคาเริ่มผ่อนจาก peak จริง) — ยืนยันว่า TP Confidence ใช้เป็นเครื่องมือ "ยืนยันสมมติฐาน" ได้ผลจริง ไม่ใช่แค่ทฤษฎี

### Capital Rotation banner — แยกคำ SL กับ Upside ชัดเจนแล้ว
เดิมใช้คำว่า "ถึง SL" ปนกันทั้ง SL trigger จริงกับ Upside ต่ำ (คนละเรื่อง) แก้เป็น: 🔴 "SL Trigger จริง" / 🟠 "Upside บีบแคบมาก" / 🟡 "Upside เริ่มน้อย"

---

## Backend — 4 Tabs (ถอด UI ที่ไม่ใช้แล้วออก 2026-09-09)

Signal Matrix (การ์ดหลัก + High/Low, ไม่มี Timeline table แล้ว) / Portfolio (มุมมองวิเคราะห์อิสระ — `portfolioAction()`, ไม่ sync มา frontend) / สรุป Stock ล่าสุด (7D/14D/30D + High/Low table เท่านั้น, ไม่มี action/rotation table แล้ว) / ML Analyzer

### ถอดออกแล้ว (ไม่ใช้งานจริง ผู้ใช้ยืนยันแล้ว)
- **TIMELINE table** (วันที่/Symbol/Action/Score/ราคา ใน SIGNAL MATRIX tab) — ใช้ `aiLabel()`
- **สรุป Stock ล่าสุด — Action/Rotation table** (KPI cards, filter BUY/TAKE PROFIT/WATCH, Rotate IN/OUT) — filter นับจาก `r.action` (field เก่า) แต่แถวโชว์จาก `aiLabel()` (คนละตัว) ทำให้ filter กับแถวขัดกันเอง (BUY(38) ทั้งที่แถวโชว์ SELL หมด) เป็นอีกเหตุผลที่ถอดออก ไม่ใช่แค่ไม่ได้ใช้

โค้ดลดจาก 4,459 → 4,198 บรรทัด `aiLabelPill()` ยังเก็บไว้ (การ์ดหลักยังใช้อยู่)

### 📤 กลไกส่งข้อมูลไป Supabase (`config_type='pricerange'`)
ปุ่ม "ส่ง 14D → Supabase" hardcode 14 วัน ไม่ผูกกับปุ่มดูตาราง ส่ง 3 ชุด: `prices` (High/Low), `momentum_peaks` (RSI≥70, สำหรับ TP), `recovery_troughs` (เคยแตะ RSI≤30, สำหรับ SL)

**ต้องรัน SQL นี้ครั้งแรกก่อนใช้:**
```sql
ALTER TABLE ml_config DROP CONSTRAINT ml_config_config_type_check;
ALTER TABLE ml_config ADD CONSTRAINT ml_config_config_type_check
  CHECK (config_type IN ('value', 'backend', 'live', 'value-live', 'pricerange'));
```

---

## บั๊กสำคัญที่เจอและแก้แล้ว (ประวัติ — อย่าทำซ้ำ)

| บั๊ก | สาเหตุ | แก้ยังไง |
|---|---|---|
| Bounce Score เป็น 0 เสมอ | อ่าน history ผิด localStorage key | เปลี่ยน key |
| Heat filter กรองไม่ได้เลย | เทียบ string มี emoji กับเปล่า | strip emoji ก่อนเทียบ |
| R:R หลอก | สูตรเก่ากลับด้าน | เปลี่ยนเป็น RSI-based |
| Backend Upside 90-130% ผิดปกติ | สูตรปลอม | เปลี่ยนเป็น RSI+Risk |
| ราคาไม่อัพเดตข้ามแอป | `run_seq` วนซ้ำ | เปลี่ยนเป็นวินาทีเต็ม |
| ส่ง pricerange ไป Supabase ไม่ได้ | CHECK constraint ไม่รู้จักค่าใหม่ | รัน SQL เพิ่มค่า |
| Save stock_signals ไม่ได้ (`stock_signals_action_check`) | `compositeToAction()` return `"SELL ALL"` ซึ่งไม่อยู่ใน constraint (มีแค่ 7 ค่า) | เปลี่ยนเป็น `"TAKE PROFIT"` + เพิ่ม defensive fallback ใน `cleanAction()` ให้ default WATCH เสมอถ้าไม่รู้จักค่า |
| **สลับขั้ว BUY/SELL ทั้งระบบ (STX ร้อนสุด=BUY, ONDS เย็นสุด=SELL)** | แก้บั๊ก sign ของ weight แล้ว แต่ลืมกลับทิศเปรียบเทียบใน 10 จุดที่ใช้ threshold | ไล่ grep หา field name `mlThresholds.`/`thresholds.buy_add` ฯลฯ ทั้ง 2 ไฟล์ กลับทิศครบ (ดูหัวข้อด้านบน) |
| "Leader Tag" ขัดกับ "Action" ในตารางเดียวกัน (บั๊กที่ 1-2) | logic คำนวณ leaderTag แยกก้อน ซ้ำ logic กับ action แต่ไม่ได้กลับทิศตอนแก้รอบแรก | grep หา field name ซ้ำทั้งไฟล์เจอจุดที่ตกหล่น |
| "Leader Tag" ขัดกับ "Action" อีกครั้ง (บั๊กที่ 3, คนละสาเหตุ) | `leaderTag` คำนวณก่อนรู้ group (ไม่มี GroupRS) แต่ `action` คำนวณหลังรู้ group — ค่าเดียวกันแต่คำนวณคนละจังหวะ | ย้าย leaderTag ไปคำนวณครั้งเดียวพร้อม action ที่จุดเดียวกัน (comp6D) ลบจุดคำนวณก่อนหน้าออก |
| **Breadth/Divergence นับเกินจำนวน symbol จริงมาก (2026-09-18)** | ทุกครั้งที่ Refresh INSERT แถวใหม่เข้า `stock_signals` เสมอ ไม่ทับของเดิม — query ตรงๆ นับซ้ำทุก session/วัน | dedupe ด้วย `run_seq` (group by symbol_id+signal_date เก็บ run_seq สูงสุด) ก่อนคำนวณเสมอ — แก้ 3 จุด (`computeBreadthSaturation`, `computeDivergenceHistoryLive`, `buildPriceIndex`) |

---

## ข้อจำกัดที่รู้อยู่

- Correlation ส่วนใหญ่ยังอ่อน ยกเว้น Value GroupRS/Drawdown, Momentum GroupRS
- Market regime median ผันผวนสูง (sample <5 รอบ) — ห้ามพยากรณ์แม่นยำ (แต่ใช้ประกอบกับสัญญาณอื่นได้ — ดูเคส "ปลายกระทิง" ที่ยืนยันถูกจากหลายสัญญาณพร้อมกัน)
- SL ใหม่ฝั่งสด (`sessionTroughTracker`) เป็น in-memory รีเซ็ตทุกครั้งที่ปิด/รีโหลดหน้าเว็บ
- TP ไม่มี trigger อัตโนมัติโดยตั้งใจ — ใช้เป็นเครื่องมือ "ยืนยันสมมติฐาน" ไม่ใช่ตัวทำนาย
- "จุดเข้า" พื้นฐานมักได้ 0/38 ตัว = ทำงานถูกต้อง ไม่ใช่บั๊ก

## สิ่งที่รอทำ

- Win-rate tracking มีอยู่แล้วจริงที่ backend (Train ML modal, 79+ รายการ) — ควรเริ่มผูก bScore/composite เข้ากับสถิติจริงอย่างเป็นระบบ (ตอนนี้ sign แก้ถูกแล้ว ทำได้)
- ผูก Portfolio SL (backend เอง, `portfolioAction()`) เข้ากับ regime timing
- เก็บ median regime ให้ครบ ≥5 รอบทั้งกระทิง/หมี
- สังเกตผล SL ใหม่ (RSI Recovery) ใช้งานจริงสักพัก — ยังไม่เคยเห็น trigger จริงเกิดขึ้นเลยแม้แต่ครั้งเดียว (ข้อมูล ณ 2026-09-09)
- "Leader Tag" — ถอดหรือรวมกับ Action ให้เป็นตัวเดียวกันไปเลยดีไหม (แก้บั๊ก timing แล้ว แต่ยังเป็น 2 field คู่ขนานที่ต้องระวังไม่ให้หลุด sync กันอีกในอนาคต)
- ML Forward Model 7D/14D — **ผ่านเกณฑ์แล้ว** (7D accuracy 66% จาก 38-76 ครั้งที่เช็คได้จริง, เกณฑ์ ≥55-60%) แต่ n ยังไม่มากพอมั่นใจ 100% — เริ่มใช้เป็นตัวช่วยกรอง/ยืนยันสัญญาณอื่นได้แล้ว ยังไม่ควรตัดสินใจเทรดเดี่ยวๆ ดูหัวข้อ "🌊 Turning Point Monitor" สำหรับการต่อยอดล่าสุด
- Accuracy แยกตามคู่สัญญาณ (4 quadrant) — สร้างเครื่องมือแล้ว รอสะสม n≥5 ต่อกลุ่มถึงจะฟันธงได้ว่า `-/+` พิเศษกว่า `+/-` จริงไหม
- `autoTrain()`/`mlStep3()` เดิมยังมีบั๊ก pct50 ซ้ำ EMAMom (แก้แล้วเฉพาะใน trainForwardModel() ทดลอง) — รอตัดสินใจว่าจะแก้ของจริงด้วยไหม (ต้อง retrain ทั้งระบบใหม่)

---

## 🆕 Fear Streak Badge (2026-09-09) — มิติใหม่ของ Market Fear Index

**ปัญหาที่เจอ:** `updateFearTrend()` เดิม (กล่อง "FEAR TREND ENGINE") วัดแค่ "ขนาด" (diff ของค่าสูงสุด-ต่ำสุดใน 5 ค่าล่าสุด ≥8 ถึงจะเปลี่ยนสถานะ) — คืนที่ทดสอบจริง Fear ไหลลงต่อเนื่อง 5 รอบติด (49→48→47→46→45, diff=-4) **แต่กล่องเดิมยังโชว์ "STABLE" เพราะ diff ไม่ถึง 8** ทั้งที่ทิศทางชัดเจนมาก

**แก้ด้วยมิติใหม่ที่ไม่ซ้ำของเดิม:** เพิ่ม `calcFearStreak()`/`renderFearStreakBadge()` — นับ **"ก้าวติดทิศเดียวกัน"** แทนขนาด (ไม่สนว่าก้าวใหญ่แค่ไหน นับแค่ทิศทาง) badge ขึ้นเมื่อ ≥3 ก้าวติด (ใช้เลข 3 เดียวกับ 💎 เด้งยืนยันแล้ว) กฎ: ค่าเท่าเดิม=พัก(ไม่รีเซ็ต) / กลับทิศ=รีเซ็ตเริ่มนับ 1 ใหม่ ไม่แตะ `fearHistory`/`updateFearTrend()` เดิมเลย เป็น badge แยกที่วางข้างตัวเลข Fear ในการ์ดเดิม

**ทดสอบจริง:** เจอ badge นี้ทำงานถูกต้องตอน Fear ไหลลง 4 ก้าวติด (จับได้ ของเดิมจับไม่ได้) แล้วดีดกลับขึ้นเต็มที่ภายในคืนเดียว (49→45→50) — ยืนยันสมมติฐาน "พักตัวเพราะขึ้นเกิน 10%" มากกว่า "หมียาว" ตามที่ผู้ใช้คาดจากประสบการณ์รอบก่อน

---

## 🆕 ML Forward Model 7D/14D — ระบบทดลองคู่ขนาน (2026-09-10, "การบ้าน ML")

**ที่มา:** ผู้ใช้ให้คะแนนคุณภาพ ML เดิมแค่ 5/10 เพราะ "ไม่มี algorithm เรียนรู้และพัฒนาตัวเองที่ดี" — ยืนยันจากตัวเลข accuracy จริง (BUY 28%, TAKE PROFIT 33%) เสนอให้ใช้ข้อมูลสรุป 7/14/30 วันที่เก็บไว้แล้ว (ใช้กับ TP/SL อยู่แล้ว) มาพัฒนา ML ด้วย เป้าหมายสุดท้ายคือ "C" = เทรน 2 โมเดลแยก (7D/14D) แล้วดู Convergence ข้าม horizon

**สถานะ: ระบบทดลองคู่ขนาน 100% — ยังไม่เชื่อมเข้า `composite()`/`aiLabel()`/`portfolioAction()`/Screener เลยแม้แต่จุดเดียว** ถอดปุ่มพวกนี้ออกพรุ่งนี้ได้โดยไม่กระทบระบบที่ใช้งานจริงเลย

### สถาปัตยกรรม
```
buildForwardTrainingSetByDays(days, tolerance=1)  — สร้าง (X,Y) จาก "วันปฏิทินจริง" (ต่าง
  จาก buildForwardTrainingSet(horizon) เดิมที่นับ "จำนวนรอบ/session" ซึ่งมีปัญหาเวลาไม่คงที่
  เหมือน SlopeRec เดิม) มี tolerance ±1 วันกันวันหยุดตลาด/ข้อมูลขาด
       ↓
trainForwardModel(days) — เทรนจาก 5 feature "point-in-time ปลอดภัย" เท่านั้น
  (RSI, Heat, pct50, EMAMom, Score) — ตัด GroupRS/Slope ออกโดยเจตนา เพราะสองตัวนั้น
  คำนวณจากข้อมูล "ตอนนี้" เท่านั้น ไม่มีเวอร์ชันย้อนเวลา เอามาจับคู่กับแถวอดีตจะเกิด
  look-ahead bias (เอาอนาคตมาอธิบายอดีต) — เก็บผลใน mlForwardModels{7:{},14:{}} แยกจาก
  mlWeights/mlThresholds เดิมเด็ดขาด
       ↓
renderForwardConvergence() — คำนวณคะแนนของทุกตัว ณ ปัจจุบันด้วย weight ที่เทรนไว้ เทียบ
  ทิศทาง (บวก/ลบ) ระหว่าง 7D กับ 14D — 3 หมวด: ✅ตรงกัน/❌ขัดกันจริง/⚪ไม่มีสัญญาณ
  (ทั้ง 2 ค่า |score|<0.05 ไม่นับขัดกัน กันเคส noise ใกล้ศูนย์ เช่น AVGO/IONQ)
       ↓
saveForwardSnapshot(rows) — INSERT อัตโนมัติทุกครั้งที่กด Convergence เข้า ml_config
  (config_type='forward-snapshot') ใช้ pattern เดียวกับ exportMLConfig() เป๊ะ (ไม่ทับ
  ของเก่า มี trigger ปิด is_active ของแถวเก่าแต่ไม่ลบ) เก็บไว้เทียบผลจริงในอนาคต
```

**ต้องรัน SQL เพิ่มก่อนใช้ auto-save (ครั้งเดียว):**
```sql
ALTER TABLE ml_config DROP CONSTRAINT ml_config_config_type_check;
ALTER TABLE ml_config ADD CONSTRAINT ml_config_config_type_check
  CHECK (config_type IN ('value','backend','live','value-live','pricerange','forward-snapshot'));
```

### ผลทดสอบจริง (2026-09-10)
- Sample: 7D=684-722, 14D=532-570 (ผ่านเกณฑ์ ≥50 ขาดลอย, เฉลี่ยคลาดเคลื่อน 0.32-0.36 วัน = ข้อมูลต่อเนื่องดี)
- ทุก feature ทั้ง 2 horizon เป็นลบสม่ำเสมอ (ไม่สลับทิศเหมือนโมเดลเดิมที่เคยมีบั๊ก) — **แต่ต้องตีความด้วยความระวัง: ข้อมูล ~2 เดือนที่มีอยู่คือ "หมียาว + peak สั้นๆ" เป็นหลัก ผลลบอาจสะท้อนช่วงข้อมูลนี้ ไม่ใช่กฎสากล เหมือนบทเรียนเดิมกับโมเดลหลัก**
- RSI อ่อนกำลังเมื่อ horizon ยาวขึ้น (7D w=-16.5% → 14D w=-2.0%) ส่วน EMAMom แรงขึ้น (7D -21.1% → 14D -33.6%) — สมเหตุสมผล (RSI เป็นตัวชี้วัดระยะสั้น)
- **Convergence: ✅ตรงกัน 33 · ❌ขัดกันจริง 0 · ⚪ไม่มีสัญญาณ 5 (จาก 38 ตัว)** — ไม่มีตัวไหนขัดกันจริงเลย

### บั๊กที่เจอและแก้ระหว่างทาง
`pctArr` ใน `trainForwardModel()` copy สูตรจาก `autoTrain()` เดิมมาผิด — ใช้ `ema20/ema50` ซ้ำกับ EMAMom เป๊ะ (ป้ายชื่อ "pct50" แต่ไม่ได้วัด pct50 จริง) แก้เป็น `r.pct_ema50` ตรงๆ **หมายเหตุ: `autoTrain()`/`mlStep3()` เดิมที่ใช้งานจริงยังมีบั๊กเดียวกันอยู่ ไม่ได้แก้ เพราะคนละขอบเขต ต้อง retrain ทั้งระบบใหม่ถ้าจะแก้ตรงนั้น**

### ขั้นตอนใช้งานที่แนะนำ
กด **Train Forward 7D/14D** ก่อนเสมอทุกครั้งที่เปิดแอปใหม่ (weight เก็บใน memory ของ browser เท่านั้น หายเมื่อรีเฟรช) แล้วค่อยกด **Forward Convergence** — **วันละ 1 ครั้งพอ ไม่ต้องกดถี่ระหว่างวัน** (ข้อมูลพื้นฐานยังไม่ทันเปลี่ยนมากในไม่กี่ชั่วโมง) แต่ต้องกดสม่ำเสมอทุกวันเพื่อสะสม snapshot ให้พอเทียบผลจริงได้ในอนาคต (7-14 วันข้างหน้า)

### ขั้นต่อไปที่ยังไม่ทำ (ต้องรอเวลา)
รอสะสม snapshot 7-14 วัน → ดึงย้อนหลังมาเทียบราคาจริง → ได้ accuracy ที่แท้จริงครั้งแรกของโมเดลนี้ (ไม่ใช่แค่ "สอดคล้องกันเอง") → ถ้า accuracy น่าเชื่อกว่าเดิมมาก ค่อยคุยเรื่องเชื่อมเข้าการตัดสินใจจริง

---

## 🐛 Leader Tag Timing Bug (2026-09-10) — บั๊กที่ 3 ของสาย "Leader Tag ขัดกับ Action"

หลังแก้บั๊ก sign-direction (10 จุด) และแก้ inline logic ที่ตกหล่น (2 จุด) เมื่อคืนก่อน วันถัดมาเจอ **MU/SNDK/STX/WDC (กลุ่ม Memory, GroupRS บวก) ขึ้น 🔴 SELL ใน Leader Tag แต่ Action เป็นแค่ PARTIAL SELL** — คนละบั๊กจากที่เคยแก้ทั้งหมด

**ต้นตอ:** `leaderTag` คำนวณจาก `calcCompositeScore(baseResult)` **ก่อนรู้จัก group** (ใน `fetchData()`, ไม่มี GroupRS ประกอบ) — ส่วน `Action`/`ML Score` คำนวณจาก `calcCompositeScore(d, group)` **หลังรู้ group แล้ว** (ในลูปจัดกลุ่ม) `d.action`/`d.signal` ถูกคำนวณซ้ำด้วยค่าที่ถูกต้องทีหลัง **แต่ `d.leaderTag` ไม่เคยถูกคำนวณซ้ำเลย** ค้างค่าเก่าที่ไม่มี GroupRS ตลอดมา

**แก้โดยย้ายการคำนวณ `leaderTag` ทั้งหมดไปทำครั้งเดียว ณ จุดที่มี `comp6D`** (ถูกต้อง รู้ group แล้ว) ลบการคำนวณ premature ออกจาก `fetchData()` ทั้งหมด รับประกันว่า Leader Tag กับ Action มาจากค่า composite เดียวกันเป๊ะ ไม่มีทางขัดกันได้อีก — ระวังไว้ตอนแก้: เกือบเผลอเพิ่ม `else` branch ทับ 🏆LEADER/🚀MOMENTUM tag เดิมในโซนกลางโดยไม่ตั้งใจ (เกินขอบเขตบั๊กจริง) ตรวจพบและแก้คืนก่อนส่ง

**บทเรียนสำหรับบั๊กสาย "ค่าเดียวกัน คำนวณคนละที่":** ไม่ใช่แค่ทิศทาง (sign) ที่ต้องตรวจ — ต้องเช็ค**จังหวะ/context ที่ใช้คำนวณ**ด้วยว่าครบถ้วนเหมือนกันไหม ค่าที่ควรจะเท่ากันแต่มาจากฟังก์ชันเรียกคนละจุดคนละเวลา มีความเสี่ยงหลุด sync กันได้เสมอ

---

## 🔮 Recovery Forecast + 📊 Forward Model แยกเป็น 2 แท็บ (2026-09-11) — โครงสร้างสุดท้าย

**Forward Model** ย้ายออกจาก ML Analyzer มาเป็นแท็บแยก (เหตุผล: มีหลายขั้นตอน Preview→Train→Convergence→Snapshot Trend→Check Accuracy ปนกับโมเดลจริงแล้วรกเกินไป) — ตอนนี้มี **6 แท็บ**: Signal Matrix / Portfolio / สรุป Stock ล่าสุด / 🧠 ML Analyzer / 📊 Forward Model / 🔮 Recovery Forecast

**Recovery Forecast** — ต่อยอดจากไอเดีย "อีกกี่วันสัญญาณหมดแรงจะเกิดจริง" ผสม `detectRSIDivergence()` (แบ่งช่วง 20 วันเป็น 2 ครึ่ง เช็ค price lower-low + RSI higher-low) + `calcHistoricalRecoveryStats()` (สแกนทุกครั้งในอดีตที่ RSI≤30→ฟื้น>50 จริง หา median/average) — ตารางกดเรียงคอลัมน์ได้ (Symbol/Group/Price/RSI/Divergence)

**ผลทดสอบจริง (15 ก.ย.):** สถิติสะสม 72 ครั้ง median 3 วัน เฉลี่ย 4.1 วัน — **แยก "oversold ธรรมดา" ออกจาก "มี divergence จริง" ได้ชัดเจน** (เช่น 7/38 ตัวมี divergence ขณะ 31 ตัวแค่ RSI ต่ำเฉยๆ) ตัวเลขประมาณเวลาเป็นค่ารวมทั้งตลาด (ไม่แยกรายหุ้น/กลุ่ม เพราะ sample จะเล็กเกินไป) — ตัดสินใจคงไว้แบบนี้ ใช้ดูประกอบกว้างๆ พอ

---

## 📡 Market Signal Log (2026-09-15) — เชื่อม Fear/Breadth/Divergence

ต่อยอดคำถาม "Divergence เยอะขึ้น = สัญญาณกระทิงไหม" — backend คำนวณ Fear-equivalent (`avg(smartRank)/10*100`, สูตรเดียวกับ frontend) + Breadth (`trend` field) + Divergence % เองได้จากข้อมูลที่มีอยู่แล้ว ไม่ต้องพึ่ง frontend บันทึกอัตโนมัติทุกครั้งที่กด (config_type='market-signal-log', ต้องรัน SQL เพิ่มก่อนใช้เหมือน forward-snapshot)

**🐛 บั๊กที่เจอ:** `allRows[i].trend` เก็บเป็น `'🟢 UP'` (มี emoji) ไม่ใช่ `'UP'` ดิบๆ — เทียบ `===` ตรงๆ ได้ Bullish/Bearish=0 เสมอ แก้เป็น `.includes()` แทน **บทเรียน: ต้อง grep เช็ค field ก่อนสมมติรูปแบบข้อมูลเสมอ แม้จะดูเหมือนชัดเจนแค่ไหนก็ตาม**

**ยังไม่มีข้อสรุปเรื่อง correlation จริง** (ข้อมูลมีแค่ไม่กี่วัน) — เป็นสมมติฐานที่กำลังสะสมข้อมูลเช็คต่อเนื่อง

---

## 🎯 TP Filter ใน Screener (2026-09-15) — จุดค้นพบใหม่จากเคส INTC

**ที่มา:** INTC ผ่าน preset 🟢 พื้นฐาน (GroupRS=+1.04 เฉียดขอบ ≥0) แต่ TP Confidence ขึ้น 🔴 อ่อนแรงตั้งแต่แรก — เข้าไม้ทดสอบแล้ว SL Trigger จริงตามที่ TP เตือนไว้ (ภายในไม่กี่ชม.) **เหตุผล:** Screener เดิมดูแค่ค่าปัจจุบัน ไม่มี "ความจำ" อดีต (peak ที่เคยร้อนมาก่อน) TP มีมิตินี้อยู่แล้ว

**แก้:** เพิ่ม `excludeTpWeak` เข้า 4 preset "จุดเข้า" เท่านั้น (🟢🟡🔴💎) — ตัดตัวที่ `slTp.tpLabel === '🔴 อ่อนแรง'` ออก **ไม่แตะ 2 preset "จุดเตือน"** (🔥🧊 เป็นคำเตือนอยู่แล้วในตัว ไม่ต้องมี TP ช่วยตีความซ้ำ) เพิ่ม checkbox ใน filter panel ให้เปิด/ปิดเองได้ด้วย **ตัดสินใจไม่ใส่ SL เข้าเกณฑ์** (SL คือสัญญาณ "ขายจริง" ใช้ตอนมีตำแหน่งแล้ว ไม่ใช่ตอนหาจุดเข้า — ผิดจุดประสงค์ถ้าเอามากรอง)

---

## 📚 บทเรียนสำคัญจากการเทรดจริง (Sept 10-16)

1. **Timeline หมี/กระทิงจาก median ในอดีต + สัญญาณแนวต้านไม่ผ่าน → ทำนายจังหวะเข้าหมีได้แม่น** (ขาย port ก่อนหมีจริง 1 วันพอดี จาก breadth+แนวต้านไม่ผ่าน แม้ไม่รู้ผลจริงล่วงหน้า)
2. **Fear Index หลอกได้ (แกว่งแรงใน noise) — Fear Streak Badge (นับก้าวต่อเนื่อง ไม่สนขนาด) กรอง noise ได้แม่นกว่าดูค่าดิบเฉยๆ** พิสูจน์ซ้ำ 2 รอบ (45→50→ร่วง วันที่ 9, 29→44→ร่วง วันที่ 14)
3. **สัญญาณรายตัว (Screener ผ่านเกณฑ์) ไม่ชนะบริบทมหภาค (หมียังไม่ถึง median)** — เคส INTC เข้าทั้งที่รู้ว่าไม่ควร (ทดสอบ) → ขาดทุนตามที่ TP เตือนไว้ตั้งแต่แรก
4. **⚠️ Event risk (FOMC/CPI ฯลฯ) ทำให้สัญญาณ technical ทั้งหมดใช้ไม่ได้ชั่วคราว** — INTC ที่เพิ่ง SL Trigger ไปกลับ +6% หลัง FOMC ประกาศผล (dovish) วันถัดมา **ไม่ใช่ระบบผิด แค่ event risk ที่ไม่มีใครรู้ล่วงหน้าได้** บทเรียนคือ "ระวังถือข้ามคืนก่อน event ใหญ่" ไม่ใช่ "อย่าเชื่อ SL"
5. **Premarket เขียว/แดงทั้งกระดานแบบไม่มี technical รองรับ (Divergence ต่ำ) → เช็คปฏิทินเศรษฐกิจก่อนเชื่อ** อาจเป็นการรอข่าวไม่ใช่สัญญาณกลับตัวจริง

---

## 🌊 Turning Point Monitor (2026-09-18/19) — แท็บใหม่ฝั่ง frontend

**ที่มา:** จากบทสนทนายาวเรื่อง "สัญญาณเปลี่ยนรอบตลาด" — ผู้ใช้สังเกตว่า Divergence เดิม (มีอยู่แล้วใน Market Signal Log) ใช้ไม่ได้ตอนตลาดไปทางเดียวกันเกือบหมด (Divergence=0% เพราะไม่เหลือหุ้นให้สวนทาง) และ bull/bear count เป็นแค่ตัวยืนยันหลังเหตุการณ์ (coincident) ไม่ใช่ตัวเตือนล่วงหน้า (leading) — ต้องการสัญญาณที่เตือนได้**ก่อน**ทั้งฝั่งหมีถึงจุดหมดรอบ (ก่อนกระทิง) และกระทิงถึงจุดพีค (ก่อนหมี)

**สถาปัตยกรรม (สำคัญ — ยึดตามกฎข้อ 8):** คำนวณสดฝั่ง frontend ล้วนๆ จากข้อมูลที่มีอยู่แล้วใน Supabase (`stock_signals`, `market_regime`) **ไม่พึ่ง backend เลยแม้แต่จุดเดียว** — เหตุผลตรงตามที่ผู้ใช้ยืนยัน: "เป็นจุดที่ไม่ต้องพึ่ง back" เพราะเคยเจอปัญหา Market Signal Log (เก่าจาก backend) ต้องรอมีคนกดปุ่มที่ backend ก่อนถึงจะเห็นค่าล่าสุด ทำให้ไม่ตรงกับ Dashboard สดๆ

### 3 สัญญาณที่รวมกันในแท็บนี้

**1) Gate — ตำแหน่งในรอบ.** ใช้ `regimeCtx` ที่มีอยู่แล้ว (จาก `loadRegimeStats()`) ไม่สร้างสูตรใหม่ซ้ำ — โชว์ "กระทิง/หมีวันที่เท่าไหร่ เทียบ median" **สีของแถบไล่โทนต่อเนื่อง** (ไม่ใช่ 3 ช่วงคงที่แบบเดิม) จากคะแนนผสม:
```
compositeScore = (ตำแหน่งในรอบ % × 60%) + (breadth ที่ตรงทิศทางรอบ % × 40%)
  BULL → breadth ร้อน (HOT+EXTREME%)     — เตือนก่อนหมี
  BEAR → breadth เย็นจัด (oversold%)      — เตือนก่อนกระทิง (สมมาตร)
```
เหตุผลที่ต้องสลับตามทิศทาง: ตอนแรกใช้ breadth ร้อนเสมอไม่ว่ารอบไหน ทำให้เตือนได้แค่ "ใกล้จบขาขึ้น" ไม่เคยเตือน "ใกล้จบขาลง" เลย — ผู้ใช้ชี้ว่า "ก่อนขึ้นก็มีสัญญาณร่วงหนักสุดขีดเหมือนกัน" (capitulation ก่อนกระทิง) จึงแก้ให้สมมาตร 2 ทิศทาง

**2) Breadth Saturation — 2 แท่งแนวนอนตรงข้ามกัน.** ใช้เกณฑ์เดียวกับคอลัมน์ Heat ในตาราง Signal Matrix เป๊ะ (`mlConfig.heat_boundary`, ไม่ hardcode 70/30 แยกต่างหากเหมือนตอนแรกที่ทำผิดจนตัวเลขไม่ตรงกับตาราง):
- **แท่งบน (🔥):** 3 สี COOL/HOT/EXTREME — เตือนก่อนหมี
- **แท่งล่าง (🧊, ตรงข้าม):** OVERSOLD (RSI≤30) vs ปกติ — เตือนก่อนกระทิง (เพิ่มกลับเข้ามาหลังผู้ใช้ชี้ว่าตอนปรับให้ตรงกับ Heat ทำให้ตัวชี้วัด oversold เดิมหายไปโดยไม่ตั้งใจ)

ทั้งคู่มี percentile เทียบ 90 วันย้อนหลัง เตือนเมื่อ ≥85 — **satFlag ข้าม Gate ได้เลย** ถ้าฝั่งใดฝั่งหนึ่งเตือน (ไม่ต้องรอ Gate เปิดก่อน)

**3) Divergence Trend.** พอร์ตสูตรจาก backend (`detectRSIDivergence`, `computeMarketSignalSnapshot`) มาคำนวณสดฝั่ง frontend ทั้งชุด — ดึง `stock_signals` ย้อนหลัง 45 วัน (7 วันแสดงผล + เผื่อ lookback 20 วันสำหรับตรวจ divergence ของวันท้ายสุด)

### แถบ "LIVE" — ต้องเข้าใจ 2 ชั้นข้อมูลที่อัพเดตคนละจังหวะ
- **Dashboard Bullish/Bearish Count:** คำนวณสดในเบราว์เซอร์ทันทีทุกครั้งที่ Refresh (ไม่ต้องเขียน DB ก่อน)
- **แท็บนี้:** อ่านจาก `stock_signals` ซึ่งอัพเดตเฉพาะตอนกดปุ่ม **"💾 Save to Supabase"** เท่านั้น — อาจล่าช้ากว่า Dashboard ถ้ายังไม่มีใครกด Save หลังราคาขยับต่อ

เดิมติดป้าย "🔴 LIVE" ทำให้เข้าใจผิดว่าเท่ากับ Dashboard — แก้เป็น **"💾 ล่าสุดที่ Save"** พร้อมข้อความเตือนต่อท้าย **ลำดับใช้งานที่ถูกต้อง: กด Save to Supabase ที่ Dashboard ก่อนเสมอ แล้วค่อยมากด Refresh ที่แท็บนี้**

### 🐛 บั๊ก dedupe หลาย session/วัน (แก้แล้ว 3 จุด)
ทุกครั้งที่กด Refresh จะ **INSERT แถวใหม่เข้า `stock_signals` เสมอ ไม่ทับของเดิม** — 1 วันมีได้หลาย session ต่อ 1 symbol ถ้าไม่ dedupe ก่อนนับ ตัวเลขจะพองเกินจำนวน symbol จริง (เจอ 🐂63+🐻165=228 ทั้งที่มีแค่ 38 ตัว) แก้ด้วย `run_seq` (unix timestamp ตอน insert, มีอยู่แล้วในตาราง) — group by `symbol_id+signal_date` เก็บแค่ `run_seq` สูงสุด ก่อนคำนวณทุกครั้ง

จุดที่แก้: `computeBreadthSaturation()`, `computeDivergenceHistoryLive()`, `buildPriceIndex()` (ตัวหลังกระทบเบากว่า เพราะแค่เลือกราคาไม่ชัวร์ ไม่ได้นับซ้ำ) — **ถ้าเพิ่มฟังก์ชันใหม่ที่ query `stock_signals` ในอนาคต ต้องเช็ค dedupe ด้วย run_seq เสมอ ไม่งั้นซ้ำบั๊กนี้แน่นอน**

### Forward Model — แยกป้าย 4 กรณี (++/--/+-/-+) แทน agree/conflict แบบเดิม
ที่มา: ChatGPT เสนอไอเดียว่า `-/+ (7D ลบ, 14D บวก)` ควรมีความหมายพิเศษกว่า `+/- (7D บวก, 14D ลบ)` — ตรวจสอบด้วยข้อมูลจริงก่อนเชื่อ (ไม่ใช่เชื่อทฤษฎีเฉยๆ):
- ตาราง Forward Convergence (backend) แยก badge เป็น `🐂🐂 ตรงกันขึ้น` / `🐻🐻 ตรงกันลง` / `🐂🐻 +/-` / `🐻🐂 -/+` แทนแค่ ✅/❌
- Snapshot Trend (ชั้น 3) แยกนับ 4 กรณีต่อวันแทนนับรวม agree/conflict
- **ปุ่มใหม่ "🧭 Accuracy แยกตามคู่สัญญาณ (4 กรณี)"** — จัดกลุ่ม snapshot ตาม sign(7D)/sign(14D) เช็คความแม่นยำแยกอิสระ พร้อมเทียบ `-/+` vs `+/-` ตรงๆ ให้อัตโนมัติ สรุปเป็นภาษาคน (ใกล้เคียงกัน=ยังไม่มีหลักฐาน / ต่างกันจริง=บอกทิศที่ถูก) — **ต้องมี n≥5 ต่อกลุ่มถึงจะเชื่อผลได้**

**บทเรียน:** ไอเดียจากภายนอก (ChatGPT หรือแหล่งอื่น) ที่ฟังดูสมเหตุสมผลทางทฤษฎี ต้องพิสูจน์กับข้อมูลจริงของระบบนี้โดยเฉพาะก่อนเชื่อ — ระบบนี้แต่ละหุ้นมีนิสัยต่างกัน (เช่น SNDK แกว่งขึ้นซ้ำๆ ผ่านแนวต้าน vs CRWV ยังไม่เคยพิสูจน์ตัวว่ากลับตัวได้) กฎเดียวใช้กับทุกหุ้นไม่ได้เสมอไป

### บทเรียนสำคัญเรื่อง "ไม่ใช่ทุกข้อสังเกตต้องเป็นฟีเจอร์ใหม่"
ผู้ใช้สังเกตว่าขนาดรอบกระทิงกำลังอ่อนลง (median ดัชนีจาก ~10% เหลือ 7.8%) แต่ตัดสินใจ**ไม่**สร้างตัวชี้วัดใหม่ เพราะ ML Score (backend) และ FW Model (7D/14D) ควรสะท้อนแรงถดถอยนี้อยู่แล้วในตัวเลขของมันเอง — เพิ่มแท่งใหม่มาวัดเรื่องเดียวกันจะเป็นการนับซ้ำ (double-counting) ไม่ใช่มิติใหม่จริง **ตรงกับกฎข้อ 7 ที่ยึดมาตั้งแต่ต้น**

### ผลทดสอบจริงจากการใช้งาน (18-19 ก.ย.)
- Gate พลิกกลับไปกลับมาในเวลาไม่ถึง 1 วัน (หมีวันที่ 1 → กระทิงวันที่ 2) — ยืนยันว่า Gate เป็นแค่กรอบสถิติ ไม่ใช่คำทำนาย
- Divergence ไต่ขึ้นต่อเนื่อง 2 วันติด (0%→3%→5%) ตอนเข้าสู่หมีใหม่ — ตรงกับที่เคยพิสูจน์ตัวจากรอบก่อน (21%→24% ก่อนพลิกจริง) แต่ n ยังน้อยเกินฟันธง
- ผู้ใช้ตัดสินใจขาย RXRX ก่อน median จะ "ครบ" โดยใช้ Gate+Breadth ประกอบ แทนรอสัญญาณยืนยัน 100% — ตรงตามเจตนาการออกแบบว่าเป็นเครื่องมือช่วยตัดสินใจเร็วขึ้น ไม่ใช่ทำนายแม่นยำ

---

## 🗄️ Supabase — โครงสร้างฐานข้อมูล + บทเรียนสำคัญ (2026-09-22)

### ตารางหลักที่ใช้จริง
| ตาราง | ใช้ทำอะไร | เขียนจากไฟล์ไหน |
|---|---|---|
| `stock_signals` | ราคา/RSI/EMA/action ฯลฯ รายหุ้นรายวัน — ต้นทางของแทบทุกฟีเจอร์ | frontend (ปุ่ม Save to Supabase) |
| `market_regime` | Gate — วันที่เท่าไหร่ของรอบกระทิง/หมี (`regime_date`, `regime`, `bullish_ratio`) | frontend (upsert อัตโนมัติทุก Refresh) |
| `ml_config` | **key-value store กลาง** ใช้ `config_type` แยกประเภท — เก็บได้หลายอย่างในตารางเดียว | ทั้ง frontend และ backend |
| `symbols`, `groups`, `portfolio`, `live_quotes`, `trade_journal` | ข้อมูลตั้งต้น/พอร์ตจริง ไม่ใช่ snapshot รายวัน | ตามหน้าที่ |

### 🐛 บั๊กร้ายแรงที่สุดที่เจอทั้งโปรเจกต์ — `order=asc` + ไม่มี `limit`
**อาการ:** Breadth Saturation/ConDiv เห็นข้อมูลเก่ากว่าความจริงมาก ทั้งที่ Save สำเร็จแล้วจริงๆ
**สาเหตุ:** Supabase/PostgREST มี default row limit ต่อ request (มักเป็น 1000) — query เรียง `order=run_seq.asc` (เก่า→ใหม่) พอข้อมูลสะสมเกิน limit จะ**ตัดแถวใหม่สุดทิ้ง**เพราะอยู่ท้ายลำดับ ไม่ใช่ตัดแถวเก่าอย่างที่ควรจะเป็น
**แก้:** เปลี่ยนทุก query ที่ดึง `stock_signals` เป็น `order=run_seq.desc&limit=5000` เสมอ (เรียงใหม่→เก่า ถ้าโดนตัดจะตัดของเก่าแทน) — **เจอบั๊กนี้ซ้ำ 2 รอบ (frontend ก่อน, backend ทีหลัง) เพราะ pattern เดียวกันถูก copy ไปใช้คนละไฟล์โดยไม่เช็คซ้ำ**
**กฎกันซ้ำ:** ทุก query ที่มีโอกาสข้อมูลสะสมเยอะ (`stock_signals`, `ml_config` แบบ log) ต้องมี `order=...desc` + `limit=` ระบุชัดเจนเสมอ ห้ามปล่อย default

### `stock_signals` — UNIQUE constraint ตัวจริง (เช็คแล้วยืนยันด้วย SQL)
```sql
stock_signals_unique_per_save   UNIQUE (symbol_id, signal_date, session, created_at)
```
**`created_at` อยู่ใน key ด้วย** — แปลว่าแทบไม่มีทางชนกันเลย (Save กี่ครั้งก็ insert แถวใหม่ได้เสมอ ไม่ทับกัน) **เคยเข้าใจผิดคิดว่า `ignore-duplicates` เป็นสาเหตุที่ข้อมูลไม่อัพเดต** (สมมติฐานผิด) ก่อนจะรู้ว่าสาเหตุจริงคือบั๊ก order/limit ด้านบน — **บทเรียน: ก่อนเชื่อสมมติฐานเรื่อง "ข้อมูลหาย" ให้เช็คข้อมูลจริงในฐานข้อมูลด้วย SQL ตรงๆ ก่อนเสมอ** อย่าเดาจากพฤติกรรมที่เห็นในแอปอย่างเดียว

### `ml_config` — CHECK constraint ต้องอัปเดตทุกครั้งที่เพิ่ม `config_type` ใหม่
คอลัมน์ `config_type` มี CHECK constraint ล็อครายชื่อที่อนุญาตไว้ (`ml_config_config_type_check`) — ถ้าใช้ค่าใหม่ที่ไม่อยู่ในรายการ **INSERT จะ error ทันที** (`violates check constraint`) ต้องแก้ที่ SQL Editor บน Supabase โดยตรง (Postgres ไม่มีคำสั่งแก้ CHECK ตรงๆ ต้อง DROP แล้ว ADD ใหม่ทั้งก้อน ไม่กระทบข้อมูลเดิม):
```sql
ALTER TABLE ml_config DROP CONSTRAINT ml_config_config_type_check;
ALTER TABLE ml_config ADD CONSTRAINT ml_config_config_type_check
  CHECK (config_type = ANY (ARRAY['value','backend','live','value-live','pricerange',
    'forward-snapshot','market-signal-log','condiv-log','regime-thresholds']::text[]));
```
**รายชื่อ `config_type` ที่ใช้จริงตอนนี้ (9 ตัว):** `value`, `backend`, `live`, `value-live`, `pricerange`, `forward-snapshot`, `market-signal-log`, `condiv-log`, `regime-thresholds`
**กฎกันพลาด:** ทุกครั้งที่จะเพิ่ม `config_type` ใหม่ในโค้ด ต้องรัน `ALTER TABLE` เพิ่มชื่อเข้า constraint ก่อนเสมอ ไม่งั้น Save จะ error เงียบๆ (เจอปัญหานี้ 2 รอบติด — ConDiv และ Config Control panel)

**วิธีเช็ค constraint ปัจจุบันแบบไม่โดนตัดทอน (ข้อความยาวจะโดน UI ตัด):**
```sql
SELECT unnest(regexp_matches(pg_get_constraintdef(oid), '''([^'']+)''', 'g')) AS allowed_value
FROM pg_constraint WHERE conname = 'ml_config_config_type_check';
```

---

## ☁️ Deployment — Cloudflare Worker (frontend) + GitHub Pages (backend)

| | Frontend | Backend |
|---|---|---|
| **โฮสต์ที่** | Cloudflare Workers | GitHub Pages |
| **URL** | `frontsupabase.surathin3320500281957.workers.dev` | `surathin3320500281957-cmd.github.io` |
| **Repo/ที่เก็บไฟล์** | Cloudflare dashboard โดยตรง | GitHub repo ชื่อ `signal_supabase` |
| **ชื่อไฟล์จริงบน repo** | — | **`index.html`** (ไม่ใช่ `index_backend.html`! ชื่อ `index_backend.html` เป็นแค่ชื่อที่ใช้เรียกกันในบทสนทนาเพื่อแยกจาก frontend เท่านั้น) |
| **วิธี deploy** | อัพโหลดผ่าน Cloudflare dashboard | **Upload files** ผ่านหน้า GitHub Code (ไม่ใช้ copy-paste เนื้อไฟล์ยาวๆ เพราะเสี่ยงตัดทอนบนมือถือ) → Commit → GitHub Actions build อัตโนมัติ |
| **เช็คสถานะ deploy** | Cloudflare dashboard → Deployments | GitHub repo → แท็บ Actions → "pages build and deployment" |

### 🐛 บั๊กที่ไม่ใช่บั๊ก — cache ล้าหลัง deploy
ทั้ง Cloudflare และ GitHub Pages มี edge cache ที่บางทีไล่ตามไฟล์ใหม่ไม่ทันทันที (แม้ deploy status ขึ้น "Success" แล้ว) **เจอปัญหานี้ซ้ำหลายรอบตลอดทั้งโปรเจกต์**
**วิธีเช็คให้ชัวร์ก่อนสรุปว่าโค้ดผิด:**
1. เช็คก่อนว่า deploy สำเร็จจริง (Actions log / Cloudflare dashboard)
2. เปิดเว็บใน **Incognito/Private tab ใหม่** (กัน browser cache)
3. ถ้าเป็นไปได้ ลองคนละเบราว์เซอร์ไปเลย (เช่น Safari สดๆ)
4. ถ้ายังไม่ขึ้นทั้งที่ทำครบ → รอ 1-2 นาทีแล้วลองใหม่ (edge cache บางทีต้องใช้เวลาไล่ตามจริงๆ)

### 🐛 เคสพิเศษ — deploy ไฟล์เก่าทับของใหม่โดยไม่ตั้งใจ
เคยเกิดขึ้นจริง: ผู้ใช้อัพโหลดไฟล์ผิดเวอร์ชันทับของที่เพิ่งพัฒนาไปเมื่อวันก่อน (สังเกตจาก UI หน้าตาเปลี่ยนไปเป็นเวอร์ชันเก่าทั้งที่ deploy สำเร็จ) — **วิธีกู้คืนที่ได้ผล:** ให้ AI ส่งไฟล์เวอร์ชันล่าสุดที่เก็บไว้ในเซสชันกลับมาให้ใหม่ แล้ว deploy ทับอีกรอบ ไม่ต้องงมหาผ่าน git history ถ้า AI ยังมีไฟล์ถูกต้องอยู่ในมือ

---

## 🗳️ Convergence/Divergence — 4 ภาวะตลาด (2026-09-21/22, แท็บ Recovery Forecast)

**ที่มา:** อยากรู้ในแต่ละภาวะตลาด (กระทิง/หมี) มีหุ้นกี่ตัวที่ "ยืนยัน" (Convergence) กับกี่ตัวที่ "เริ่มขัดแย้ง" (Divergence) — คล้ายนับโหวตรายวัน ต่อยอดจาก Divergence ตัวเดิมที่วัดได้แค่ทิศทางเดียว (หมี+สัญญาณขึ้น) ให้ครบทั้ง 4 การผสมทิศทาง

**นิยาม:**
```
"ตลาด" (marketDir) = ราคา vs EMA50 รายตัว (นิยามเดียวกับ Gate/Dashboard — พิสูจน์แล้วว่าแม่น
                       เคยลองใช้ EMA20 vs EMA50 ก่อน แต่ตัวเลขไม่ตรงกับ Dashboard เลย เปลี่ยนกลับ)
"สัญญาณ" (signalDir) = ทิศทาง RSI เฉลี่ยครึ่งหลัง vs ครึ่งแรกของ 20 วันล่าสุด
                        ต้องต่าง ≥2 จุด (RSI_NOISE_THRESHOLD) ถึงนับว่ามีนัยสำคัญ ไม่งั้นเป็น Neutral

4 ภาวะ:
  ตลาดขึ้น + สัญญาณขึ้น → Bullish Convergence  (ยืนยันขาขึ้น)
  ตลาดขึ้น + สัญญาณลง   → Bearish Divergence   (เตือนใกล้จบขาขึ้น)
  ตลาดลง   + สัญญาณลง   → Bearish Convergence  (ยืนยันขาลง)
  ตลาดลง   + สัญญาณขึ้น → Bullish Divergence   (เตือนใกล้จบขาลง — ตัวเดิมที่มีอยู่แล้วก่อนหน้านี้)
```

**⚠️ บทเรียนเรื่องตำแหน่ง:** ตอนคุยกันตัดสินใจย้ายจาก Recovery Forecast ไป ML Analyzer แต่**โค้ดจริงไม่เคยถูกย้ายตาม** ยังอยู่ Recovery Forecast เดิม — ทำให้เสียเวลาหากันนานมาก **กฎกันพลาด: หลังคุยตัดสินใจ "จะย้ายไปไว้ตรงไหน" ต้องเช็คโค้ดจริงว่าทำตามจริงหรือยัง ก่อนบอกตำแหน่งให้ผู้ใช้ตามหา**

**ยอดรวมกระทิง/หมี:** `bullTotal = bullish_convergence + bearish_divergence`, `bearTotal = bearish_convergence + bullish_divergence` — ถ้าต่างจากยอด Dashboard (ที่นับจากราคาล้วนๆ ไม่สนสัญญาณ) แปลว่ามีหุ้นที่ Neutral (สัญญาณ RSI ยังไม่ชัด) ปนอยู่ ไม่ใช่บั๊ก — ยิ่งช่องว่างกว้าง ยิ่งบอกว่าตลาดขึ้น/ลงแบบ "ไม่มีแรงหนุนชัดเจน"

---

## 🔮 Forward Model 1D + Price Timeline คาดการณ์ (2026-09-21/22)

**ต่อยอดจาก Forward Model 7D/14D เดิม** — `trainForwardModel(days)` เป็น generic function รับ `days` เท่าไหร่ก็ได้อยู่แล้ว เพิ่ม `trainForwardModel(1)` ก็ใช้งานได้ทันทีไม่ต้องเขียนใหม่

**ลำดับการใช้งานที่ต้องรู้:**
```
1. กด "Train Forward 1D" ก่อนเสมอ (สร้าง mlForwardModels[1])
2. กด "Forward Convergence 7D vs 14D" (ปุ่มเดิม) — ปุ่มนี้แหละที่บันทึก s1 ลง snapshot
   (ไม่ใช่ปุ่ม ConDiv ตามที่เข้าใจผิดตอนแรก)
3. ทำซ้ำทุกวัน สะสม n≥20 คู่ข้อมูล ถึงจะเห็นตัวเลข % คาดการณ์จริง (ก่อนหน้านั้นเห็นแค่ทิศทาง ↑/↓)
```

**Regression:** ผ่านจุดกำเนิด (`b = Σxy/Σx²`, ไม่มี intercept) เหตุผล: คะแนนโมเดล=0 ควรแปลว่า return คาดหวัง=0 ด้วย ลด overfit ตอน sample น้อย — สูตรเดียวกับที่ใช้กับ 7D/14D มาก่อน

**บั๊กที่เจอและแก้แล้ว:** ตอน `n=0` (ยังไม่มี snapshot อายุครบ) `b=0` พอดี ทำให้ fallback ทิศทางเดิม (เช็ค `predReturn>=0`) โชว์ "↑" ผิดๆ ให้ทุกตัวเพราะ `0>=0` เป็นจริงเสมอ — แก้ให้ fallback ใช้เครื่องหมายดิบของ `s1`/`s7`/`s14` เอง (ตัวเดียวกับที่ badge quadrant ใช้) แทน และแยกกรณี `n=0` เป๊ะให้โชว์ "—" ตรงๆ

**ตาราง "+1D คาดการณ์ + ConDiv":** รวม 2 โมเดลเข้าด้วยกัน ไฮไลต์เหลืองอัตโนมัติเมื่อโมเดล +1D กับ ConDiv ขัดกันเอง (เช่น โมเดลทายขึ้นแต่ RSI เป็น Bearish Divergence) — ช่วยกรองหาเคสที่ "ราคาอาจขึ้นได้จริง แต่แรงขับเริ่มอ่อน ต้องระวัง"

---

## ⚙️ Config Control — แผงควบคุม threshold ตามภาวะตลาด (2026-09-22, แท็บใหม่ที่ backend)

**ที่มา:** threshold สำคัญกระจายอยู่คนละไฟล์คนละจุด ไม่มีที่เดียวดู/แก้ตามภาวะตลาด (หมี/กระทิง/ออกข้าง)

**5 threshold ที่รวมไว้ (ค่า Default = ค่าที่ระบบ hardcode มาแต่แรก ยืนยันจากโค้ดจริง):**
| Threshold | Default | อยู่ไฟล์ไหน |
|---|---|---|
| Gate: น้ำหนักตำแหน่งในรอบ (`wCycle`) | 0.6 | frontend |
| Gate: น้ำหนัก Breadth (`wBreadth`) | 0.4 | frontend |
| Breadth Saturation percentile เตือน | 85 | frontend |
| ConDiv RSI delta ขั้นต่ำ | 2 | backend |
| TP Confidence RSI ร่วงจาก peak (อ่อนแรง) | 5 | frontend |

**การตรวจจับภาวะตลาด:** อ่าน `market_regime` แถวล่าสุด → ถ้า `bullish_ratio` อยู่ 0.4-0.6 = **sideways** ไม่ว่า Gate จะบันทึกว่า BULL/BEAR ไว้ก็ตาม นอกนั้นใช้ค่า `regime` ตรงๆ (BULL→bull, BEAR→bear)

**สถานะ: ผูกเข้าโค้ดจริงครบทั้ง 5 ตัวแล้ว (🟢)** — วิธีผูกที่ใช้ (สำคัญ เพราะ 2 ไฟล์มีข้อจำกัดต่างกัน):
- ฟังก์ชันที่ต้องใช้ค่านี้เป็น **sync** (ไม่ใช่ async) แต่ต้องโหลดจาก Supabase (async) → แก้ด้วยการโหลดครั้งเดียวเก็บไว้ใน global variable (`activeRegimeThreshold`) ก่อนเรียกฟังก์ชัน sync พวกนั้น ไม่ต้องแปลงทั้งฟังก์ชันเป็น async (เสี่ยงน้อยกว่า กระทบน้อยกว่า)
- Frontend โหลดตั้งแต่ต้นของ `load()` หลัก **แบบไม่ await** (กันบล็อก UI) — ถ้า TP Confidence คำนวณเสร็จก่อนโหลดเสร็จ รอบนั้น fallback เป็น Default ชั่วคราว แล้วถูกต้องเองรอบ Refresh ถัดไป (ยอมรับ trade-off นี้เพื่อความเร็ว)
- **Fallback ปลอดภัยทุกจุด:** ถ้ายังไม่เคย Save ในแผง หรือโหลดจาก Supabase ไม่สำเร็จ ใช้ค่า Default เป๊ะ — พฤติกรรมเหมือนก่อนมี Config Control ทุกอย่าง ถ้าไม่มีใครไปแก้ค่า

**ป้ายยืนยันการทำงานจริง (ไม่ใช่แค่เชื่อคำพูด):** ทุกจุดที่ผูกแล้วจะมีบรรทัด `🟢 ใช้งานจริงแล้ว — ภาวะตอนนี้: ... (จาก ⚙️ Config Control)` โชว์ค่าที่ใช้จริง ณ ตอนนั้น + ตาราง Config Control เองมีคอลัมน์ "สถานะ" บอกว่าจุดไหนผูกแล้ว (🟢) จุดไหนยัง (⚪)

**วิธีทดสอบว่าผูกจริง:** ตั้งค่าให้สุดโต่งชัดๆ ในแผง (เช่น TP RSI drop = 100) → Save → Refresh → ดูว่าผลลัพธ์เปลี่ยนไปสมเหตุสมผลไหม (ไม่มีตัวไหนขึ้น "อ่อนแรง" เลยถ้า threshold สูงเกินจะแตะ) — เห็นผลต่างชัดเจน = ยืนยันว่าใช้งานจริง ไม่ใช่ UI ลอยๆ

---

## 📋 ConDiv ตารางรายตัว ใน "🌊 จุดเปลี่ยนรอบ" (2026-10-01, frontend)

**ที่มา:** แท็บจุดเปลี่ยนรอบเดิมสรุปแค่ภาพรวมตลาด (Breadth Saturation, Divergence History) ไม่เห็นรายตัว — เพิ่มตารางที่ 4 เข้าไป โชว์สถานะ ConDiv ของทุกหุ้นใน watchlist ณ ขณะนั้น พร้อมคอลัมน์สรุปรวม HOT/OVERSOLD ไว้ท้ายตาราง ให้กดเรียง column ได้แบบตาราง Screener

**คอลัมน์ (10 คอลัมน์, ชิดซ้ายทุกอัน — ต้องบังคับ `text-align:left` เพราะมี CSS กลาง `th,td{text-align:center}` ทับอยู่):**
Symbol, ราคา, Range 14D (reuse `priceRangeConfig` เดิมที่ใช้กับ TP/SL), ตลาด/สัญญาณ (ลูกศรตัวหนา เขียว/เหลือง/แดง), สถานะ ConDiv, ΔRSI, Heat, Group RS (reuse คอลัมน์ `group_rs` ใน `stock_signals` ตรงๆ ไม่คำนวณใหม่), ML Score (reuse `composite_score` ตรงๆ), สรุป (ข้อความสีตาม sentiment)

**หลักการสำคัญ:** ทุกคอลัมน์ reuse ข้อมูลที่ระบบคำนวณ/เก็บไว้แล้วจากจุดอื่น (Dashboard, TP/SL, Save to Supabase) ไม่มีจุดไหนคำนวณซ้ำหรือ query ข้อมูลใหม่หนักๆ — ดึงจาก `stock_signals` ครั้งเดียว (`order=run_seq.desc&limit=5000` ตามกฎ dedupe run_seq)

**ClassifyConDiv ฝั่ง front (`classifyConDivFE`)** — พอร์ตจาก backend ตรงๆ: `marketDir` จาก `price vs ema50` (ตรงกับนิยาม Gate/Dashboard), `signalDir` จากทิศทาง RSI เฉลี่ยครึ่งหลังเทียบครึ่งแรกของ lookback เทียบ `RSI_NOISE_THRESHOLD` (ดึงจาก Config Control, default 2)

**สี sentiment:** เขียว=ดี (bullish_convergence ปกติ, bullish/bearish_divergence ที่ oversold), แดง=แย่ (bearish_convergence ปกติ, อยู่โซน extreme ผิดทาง), เหลือง=กลางๆ, เทา=ข้อมูลไม่พอ (`not_enough_data`, <10 วัน)

---

## ⚖️ Slope (7th ML dimension) เพิ่มเข้า Front (2026-10-01)

**จุดเริ่มเรื่อง:** ผู้ใช้สังเกตจากภาพ ML Analyzer ของ backend ว่า weight รวม (`Total: 6.8%`) เป็นบวก แต่ `composite_score` ที่โชว์ใน front ติดลบแทบทุกตัว → ตรวจโค้ดแล้วพบว่า**front กับ backend ใช้คนละสูตรกัน**:
- Backend `composite()` (บรรทัด ~3242): 6 มิติ (RSI, Heat, pct50, EMAMom, Score, **Slope**) blend กับ `healthScore()` 85/15
- Front `calcCompositeScore()` (เดิม ก่อนแก้): 6 มิติเหมือนกันแต่ใช้ **GroupRS** แทน Slope และ**ไม่มี** health blend

ผลคือ front ขาด Slope ไปเลย ทำให้ net weight bias เพี้ยนจาก backend's +6.8% เหลือแค่ -1.7% (สูตรคำนวณ bias จาก magnitude ของ weight ที่ยังใช้งานจริง) — เป็นสาเหตุที่ `composite_score` ฝั่ง front ติดลบเป็นระบบ ไม่เกี่ยวกับพื้นฐานหุ้นจริง

**ทางเลือกที่คุยกัน:**
- **Option A (เลือกใช้):** เพิ่ม Slope เข้า front เฉยๆ ไม่เพิ่ม health blend ตาม (เพราะ front แยก `composite_score`/`health_score` ชัดเจนอยู่แล้วใน zone logic ปลายทาง `isHealthy`/`hasUpside`) — ML ยังเป็นแค่ "1 vote" เหมือนเดิม ไม่ให้ front หลงทางตาม ML ฝั่งเดียว
- Option B (ไม่เลือก): ทำ parity เต็มรูปแบบกับ backend (เพิ่มทั้ง Slope และ health blend)

**วิธีหา Slope โดยไม่ต้องยิง query หนัก (Option 1 ที่เลือก):** backend คำนวณ Slope จากประวัติหลาย session ที่มีอยู่แล้วใน DB (`trendSlope()`) แต่ front ไม่มีแบบนั้น จึง**จำลองด้วย localStorage** — เก็บ `quickScore` (สูตรเดียวกับ backend: `(rsiN*0.4 + pctN*0.4 + scrN*0.2) * 100`) ของทุก refresh ไว้ที่ key `quickscore_hist_<symbol>` (เก็บ 5 ค่าล่าสุด, ใช้ `pushHist()`/`getHist()` ที่มีอยู่แล้วในโค้ด) แล้วหา slope จาก `(ล่าสุด - แรกสุด) / จำนวนจุด` เหมือน backend เป๊ะ

**ข้อแตกต่างที่ตั้งใจ (ไม่ใช่บั๊ก):**
- `pctN` ของ front ใช้ fixed scale ±10% จาก EMA50 แทน `maxPct50` แบบ cross-sectional ของ backend เพราะ front ประมวลผลทีละ group ยังไม่รู้ universe เต็มตอนคำนวณ
- Slope ที่ได้ (-1..1) ถูก remap เป็น 0..1 (`(slpN+1)/2`) ก่อนคูณ weight เพื่อให้ scale เดียวกับอีก 6 มิติใน `calcCompositeScore()` เอง — backend ใช้ -1..1 ดิบๆ ตรงๆ เป็นคนละ convention กัน แต่ weight ตัวเลขที่ใช้ (`mlConfig.weights.Slope`) เป็นตัวเดียวกับที่ backend เทรนมา

**Cold-start:** ต้องมี snapshot อย่างน้อย 2 ครั้ง (2 refresh) ถึงจะเริ่มมีผล ก่อนหน้านั้น Slope = 0 เสมอ (ปลอดภัย เพราะ ML เป็นแค่ 1 โหวตใน 7 มิติ) — ไม่ต้องกังวลถ้าเพิ่งเปิดเครื่อง/browser ใหม่แล้วยังไม่เห็นผล

**ผลที่ยืนยันแล้วหลัง deploy:** composite_score บางตัวเริ่มเป็นบวกแล้ว ตรงกับที่คาดไว้ตอนวิเคราะห์ bias

---

## 🔘 ConDiv ปุ่ม Preset 5 ปุ่ม + ช่อง Range 14D แบบบอก % + ซ่อนคอลัมน์ Dashboard (2026-10-02)

**ที่มา:** ตลาดช่วงนี้ sideway (bull ratio ~55% อยู่ในแถบ 0.4–0.6) Screener ที่ออกแบบมาสำหรับตลาดมีทิศ (💎 เด้งยืนยันต้องขึ้นต่อเนื่อง 3 ครั้ง + TP confidence) จึงผ่านน้อย/มีแต่ตัวเสี่ยงสูง — เพิ่มปุ่ม hardcode 4 ปุ่มไว้บนตาราง ConDiv ใช้ข้อมูลเฉพาะในตารางนี้เท่านั้น แนวทางเดียวกับ Screener ("ตะแกรง" บน "แผนที่")

### 5 ปุ่ม (กดซ้ำ = ยกเลิก, แสดงจำนวนตัวที่ผ่านในวงเล็บ, ผล 0 ตัว = ข้อมูลอย่างหนึ่ง ไม่ใช่บั๊ก)
| ปุ่ม | เงื่อนไข (ทั้งหมดต้องผ่าน) | เรียงตาม |
|---|---|---|
| 🟢 Fresh Buy ปกติ | `bullish_convergence` + Heat cool + ΔRSI ≤ 8 + Range ≤ 60% + Group RS ≥ 0 | ΔRSI มาก→น้อย |
| 🟡 เสี่ยงกลาง | `bullish_divergence` + cool + RSI ≤ 50 + ΔRSI ≤ 8 + Range ≤ 40% + Group RS ≥ -1 + ราคาสูงกว่าจุดต่ำสุดของ 3 วันล่าสุด (`bounce3`) | Range ต่ำ→สูง |
| 🔴 เสี่ยงสูง | oversold (RSI ≤ 30) + (Bull Div หรือ Neutral) + Range ≤ 20% + ถ้า Bull Div ต้อง ΔRSI ≤ 8 | Range ต่ำ→สูง |
| 🔪 ช้อนมีดตก | `bearish_convergence` + oversold + Range ≤ 25% + ΔRSI ≥ -12 (ยังไม่ดิ่งแรงสุด) | ΔRSI มาก→น้อย |
| 🧱 แนวต้าน | แนวต้าน = High 14D (ตัวเดียวกับช่อง Range) · `distHigh` = (ราคา−high)/high×100 ≥ −3% (`CONDIV_RESIST_NEAR_PCT`) ครอบ 3 จังหวะในปุ่มเดียว: เกือบถึง / ถึง / ทะลุผ่านแล้ว · **ไม่ผูกกับ ConDiv state/Heat โดยตั้งใจ** (ดูแรงขับ/ความร้อนจากคอลัมน์อื่นประกอบ) | `distHigh` มาก→น้อย (ทะลุ/ใกล้สุดก่อน) |

- 🧱 เป็นปุ่มวัด "โซนราคาบน" คล้าย TP แต่คนละมุม (TP = แรงขึ้นอ่อนลงหรือยัง, 🧱 = ราคาอยู่ที่เพดานเดิม) — ข้อมูลย้อนหลังชี้ว่าตัวที่ขึ้นแรงสุดมักย่อ ใน sideway แนวต้านมักผลักกลับ ใช้ดู "ใครกำลังทดสอบเพดาน" ไม่ใช่สัญญาณซื้อไล่ · 2026-10-02 เห็น 15 จาก 38 ตัวอยู่ใกล้เพดานพร้อมกัน ไม่มีตัวไหนทะลุ (เกณฑ์ 3% อาจกว้างสำหรับหุ้นผันผวน)
- เกณฑ์ ΔRSI ≤ 8 (`CONDIV_FRESH_DELTA_MAX`) กับ ≥ -12 (`CONDIV_KNIFE_DELTA_MIN`) เป็น**ค่าเดา**ยังไม่ได้ทดสอบกับข้อมูลจริง — แก้ได้ที่เดียวตรงค่าคงที่ใกล้ตัวแปร `CONDIV_PRESETS`
- เข้าใจวงจร: ตัวหนึ่งเลื่อนปุ่มตามจังหวะ RSI — 🔪 (ราคาลง RSI ลง) → 🔴 (RSI หยุดลงที่ oversold) → 🟡 (ราคาเด้ง ยืนได้) → 🟢 แต่**ไม่ได้ผ่านครบทุกครั้ง** บางตัวหยุดแค่ 🔴 หรือกลับไป 🔪
- ΔRSI ใน 🔪 เป็นบวกไม่ได้**โดยนิยาม** (Bear Conv = RSI ลดเกิน noise ถ้า RSI เพิ่มจะกลายเป็น Bull Div แล้วย้ายไป 🔴) — ไม่ใช่บั๊ก
- ลำดับปุ่มบนจอคือ 🟢🟡🔴🔪 (ซ้าย→ขวา) ซึ่งสวนกับลำดับวงจรด้านบน ผู้ใช้ตัดสินใจคงไว้

### ช่อง Range 14D — บอก % ทั้งสองทาง (สีแดง = ฝั่ง low/ลง, เขียว = ฝั่ง high/ขึ้น)
- อยู่ในกรอบ: `↑ อีก +x.x% ถึง high` (เขียว) + `↓ อีก -x.x% ถึง low` (แดง) — ฐาน % = ราคาปัจจุบัน
- ทะลุ low: `⬇️ ทะลุ low -x.x%` (แดงตัวหนา) + บรรทัดอีกกี่ % ถึง high — ฐาน % ของ "ทะลุ" = ระดับ low/high เดิม (ตั้งใจให้ฐานต่างจาก "อีกกี่ %")
- ทะลุ high: `⬆️ ทะลุ high +x.x%` (เขียวตัวหนา) + บรรทัดอีกกี่ % ถึง low
- ราคาเท่า low/high พอดี (0%): `● ที่ low พอดี` / `● ที่ high พอดี` — หมายถึงเพิ่งทำจุดสุดขอบใหม่ ไม่ใช่ "ทะลุ" (ทะลุ = เกิน**ระดับที่ save ไว้**เท่านั้น)
- ตัวเลขช่วง `$low–$high (xx%)` เปลี่ยนเป็นสีเทากลาง (เดิม ≥80% แดง / ≤20% ฟ้า สวนกับโทนเขียว/แดงที่อื่นในตาราง)
- ทะลุ high เปลี่ยนจากส้มเป็นเขียว ตามคำขอให้สีสอดคล้อง (เขียว = ขึ้น)
- คำนวณทั้งหมดจาก `priceRangeConfig` เดิม ไม่ query เพิ่ม — ผู้ใช้ Save วันละหลายรอบ และใช้ range 14D

### สีสรุปให้สอดคล้อง
`bearish_convergence` + oversold เดิมเป็นเขียว (ดี) → เปลี่ยนเป็น**เหลือง (กลางๆ)** เพราะเขียวถูกมองว่า "ดี" แต่ตัวนี้ยังเป็นมีดตก (บรรทัด `bearish_convergence && oversold → 'good'` ใน `getConDivSentiment` ถูกลบ)

### Dashboard — ซ่อนคอลัมน์ Action และ News (UI อย่างเดียว)
ผู้ใช้ไม่ได้ใช้สองคอลัมน์นี้ ถอดจากตารางเพื่อเพิ่มพื้นที่ (`colspan` ของแถวกลุ่ม 18 → 17) **ข้างหลังไม่แตะ** — `d.action` ยังคำนวณและถูกบันทึกลง Supabase / export เหมือนเดิม

### ข้อค้นพบ: ML ทับ action Heat-EXTREME → TAKE PROFIT บน Dashboard
ใน `fetchData` กฎ Heat (RSI ≥ `extreme_min` = 80) ตั้ง `TAKE PROFIT` ก่อน แล้ว `compositeToAction(comp)` ทับอีกที (รวมถึง Leader Tag ที่คำนวณจาก `comp6D`) ทำให้บางตัว RSI สุดโต่งขึ้น BUY/ADD (เคส INTC) เพราะ composite แบบบวกให้รางวัล RSI/Heat สูง ผู้ใช้**ตัดสินใจคงไว้** เพราะ Screener มีระบบ TP hardcode แยกอิสระ (`tpConfidence`) และ Forward Model ไม่ได้ใช้ — ถ้าจะแก้ในอนาคต: ห้าม ML ทับ Heat = EXTREME

---

## 📤 Backend — ปุ่ม Export CSV + ผลทดสอบย้อนหลังจากข้อมูลจริง (2026-10-02)

**ปุ่ม `⬇ Export CSV`** (ข้างปุ่ม ↻ Refresh ใน Status bar, ฟังก์ชัน `exportStockSignalsCSV()`) ดึง `stock_signals` **ทั้งหมด** (ไม่จำกัด 30 วันแบบ Refresh) ทีละ 1,000 แถว เรียง `run_seq → symbol_id → created_at` (ถ้าไม่มี `symbol_id` fallback อัตโนมัติ) โหลดเป็น `stock_signals_YYYY-MM-DD.csv` (UTF-8 BOM) — ใช้วิเคราะห์ย้อนหลังนอกแอป เพราะ environment ที่ Claude ทำงานเชื่อม `supabase.co` ไม่ได้ (403) ต้อง export มาให้

**ผลทดสอบจากข้อมูลจริง** (10,203 แถว, 3 มิ.ย.–2 ต.ค., 38 ตัว, เอาแถวสุดท้ายของวันต่อตัว, 7D = 5 วันทำการ):
- **ไม่มีเกณฑ์ "7D ลบกี่ % แล้วจะเด้ง" ที่ใช้ได้ตายตัว** — ลบเกิน -15% เด้ง +5.9% (ชนะตลาด +1.7%) แต่ -10% ถึง -7% กลับลงต่อ ไม่เป็นขั้นบันได
- **ฝั่งบนชัดกว่าฝั่งล่าง:** 7D ขึ้นเกิน +10% → 7D ถัดไปเฉลี่ย -3.8% (บวกแค่ 29%, แพ้ตลาด -1.1%) ตัวที่ขึ้นแรงสุดของแต่ละวันถัดมา -3.2%
- **กำไรฝั่งล่างส่วนใหญ่เป็นตลาดเด้งทั้งกระดาน** (สหสัมพันธ์ 7D ตลาดกับ 7D ถัดไป = -0.39) ชนะตลาดจริงแค่ ~+0.6–1.7%
- **🔪:** บวก 50% (ฐาน 43%) ชนะตลาด ~+1.9% แต่ค่ากลางเกือบ 0; ตอน ΔRSI ยังดิ่งแรง (≤ -12) ค่ากลางติดลบ; ตอน RSI หยุดลงที่ oversold ดีกว่า (+4.1%, บวก 59%) = ฝั่งปุ่ม 🔴
- **Rank IC (ข้อมูลชุดเดียวกัน, แบบเดี่ยวๆ ข้ามหุ้นทุกตัว):** ML Score ≈ **-0.05** (อ่อน ติดลบเล็กน้อย), Group RS ≈ **+0.004** (ไม่มีความสัมพันธ์) — Group RS มีค่าไม่ซ้ำแค่ ~10 ค่าสำหรับ 38 ตัว (เป็นค่าระดับกลุ่ม) · ⚠️ นี่วัด "เดี่ยวๆ" เท่านั้น **ไม่ได้ทดสอบแบบมีเงื่อนไข** (เช่น Group RS ติดลบมาก + ติดปุ่ม 🧱) ซึ่งผู้ใช้สังเกตว่าให้ผลดี — ยังเป็นสมมติฐาน ต้องรอ snapshot แล้วนับตามกลุ่ม (10 กลุ่ม) ไม่ใช่รายตัว
- **ข้อควรระวัง:** ตัวอย่างน้อย (ไม่ซ้อนทับเหลือ ~15–16 สัปดาห์, ผลชุดหนึ่งใน 5 ชุดเป็นลบ), ผลแกว่งตามช่วงตลาด (🔪 ครึ่งแรก -0.9% ครึ่งหลัง +4.0%), กระจุกตัวที่หุ้นผันผวนสูง (EOSE, ALAB, IONQ, PLTR, QBTS), ราคาเป็นของรอบ save สุดท้ายของวัน ไม่ใช่ราคาปิดแท้ — **ยังไม่ใส่เป็นเงื่อนไขในปุ่ม/ตาราง** ใช้ดูประกอบเท่านั้น

**Forward Model (ทดลองก่อนหน้า):** ผู้ใช้ยืนยันว่าค่าไม่น่าเชื่อถือจึงเลิกใช้ และใช้ ConDiv แทน (ConDiv วัดความสอดคล้องของทิศราคากับ RSI จากแถวที่ save จริง ไม่ได้ทำนายผลตอบแทน)

**🙈 ซ่อน Forward Model ใน UI backend (2026-10-03):** ปุ่มแท็บ `📊 Forward Model` (`onclick="switchTab('forward')"`, ไม่มี id) ใส่ `style="display:none;"` (มี HTML comment อธิบาย) และปุ่ม `#tomorrowBtn` ในแท็บ Recovery ใส่ `display:none;` — **โค้ด, เนื้อหาแท็บและฟังก์ชันทั้งหมดอยู่ครบ** เอาคืนได้โดยลบ style ที่เติม · ⚠️ ห้ามซ่อน/แตะ "forward return" ใน Step 2/3 ของ ML Analyzer เพราะเป็นแกนของการเทรน ML จริง ไม่เกี่ยวกับแท็บ Forward Model

**ลองแล้วเอาออก:** บรรทัด `EMA50 ±x.x%` ในช่อง Range — ซ้ำกับไอคอน 🐂/🐻 (ซึ่งก็คือราคาเหนือ/ใต้ EMA50) และ pct50 ที่อยู่ใน ML Score อยู่แล้ว เหลือข้อมูลใหม่แค่ "ห่างกี่ %" ผู้ใช้เลือกถอดออก

---

## 📸 Snapshot — ประวัติ ConDiv ลง Supabase + แท็บกราฟ (2026-10-02)

**เหตุผล:** อยากวิเคราะห์ย้อนหลังว่าแต่ละปุ่ม (🔪, 🧱 ฯลฯ) ได้ผลจริงไหม — แต่ high/low 14D (`pricerange` ใน `ml_config`) เก็บแค่ค่าล่าสุด ทับทุกครั้งที่ Save ส่วนสถานะ ConDiv ตามเกณฑ์ปัจจุบันก็คำนวณย้อนหลังด้วยเกณฑ์ที่แก้ภายหลังได้ (เสี่ยงหลอกตัวเอง) → เก็บ "ภาพถ่ายของตาราง ConDiv ตามที่หน้าจอแสดงจริงในวันนั้น" เป็นรายวัน ผลตอบแทนข้างหน้าไม่ต้องเก็บ คำนวณทีหลังจากราคาใน `stock_signals`

### ตาราง `condiv_snapshots` (สร้างด้วย SQL ใน Supabase SQL Editor — รันแล้ว)
```sql
CREATE TABLE IF NOT EXISTS condiv_snapshots (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  snap_date     date        NOT NULL,
  symbol        text        NOT NULL,           -- ticker ตรงๆ ไม่ผูก FK กับ symbols (ไม่ต้องรู้ชนิด id)
  price numeric, range_low numeric, range_high numeric, range_days integer,
  range_pct numeric,                            -- ตำแหน่งในกรอบ 0-100
  dist_high numeric,                            -- (ราคา-high)/high*100 ติดลบ=ยังไม่ถึง บวก=ทะลุ
  range_break   text CHECK (range_break IN ('low','high')),
  state text, rsi numeric, rsi_delta numeric, heat_flag text, group_rs numeric, ml_score numeric,
  presets       text[] NOT NULL DEFAULT '{}',   -- ปุ่มที่ติด เช่น {knife},{resist},{}
  created_at    timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT condiv_snapshots_unique_day UNIQUE (snap_date, symbol)
);
CREATE INDEX IF NOT EXISTS condiv_snapshots_symbol_date_idx ON condiv_snapshots (symbol, snap_date DESC);
ALTER TABLE condiv_snapshots ENABLE ROW LEVEL SECURITY;
-- policy: SELECT / INSERT / UPDATE ให้ anon, authenticated (upsert ต้องใช้ทั้ง insert และ update) · ไม่มี DELETE policy
```
- **ไม่ต้องแก้ CHECK constraint ของ `ml_config`** — เป็นตารางแยก ไม่ใช่ `config_type` ใหม่
- เขียนด้วย publishable (anon) key ฝั่งหน้าเว็บ — ไม่ควรเก็บของสำคัญในตารางนี้

### ปุ่ม 💾 บันทึก snapshot (แท็บ 🌊 จุดเปลี่ยนรอบ ขวาสุดของแถวปุ่ม, ฟังก์ชัน `saveConDivSnapshot()`)
- เก็บ**ทุกตัวในตาราง** (ไม่ใช่เฉพาะที่ติดปุ่ม) พร้อมรายชื่อปุ่มที่ติดใน `presets` (คำนวณจาก `CONDIV_PRESETS[id].test(row)` ตัวเดียวกับที่ใช้กรอง)
- upsert `on_conflict=snap_date,symbol` → 1 วัน × 1 ตัว = 1 แถว กดซ้ำวันเดียวกันแถวล่าสุดทับ
- **`snap_date` = "วันตลาดสหรัฐ" ของข้อมูลที่ Save ล่าสุด (แก้ 2026-10-03)** คำนวณจาก `created_at` ของแถว `stock_signals` ล่าสุด (ค่ามากสุดข้ามทุกตัว) → แปลงเป็นเวลา New York → **ลบ 4 ชม.** → เอาวันที่ผลลัพธ์ (ถ้าไม่มี `created_at` fallback เป็น `signal_date`) ข้อความหลังบันทึกแสดง `✓ บันทึกแล้ว N ตัว · วันตลาด YYYY-MM-DD` ใช้ยืนยันได้ทันที
  - **ทำไมไม่ใช้ `signal_date` เดิม:** มันคือวัน UTC ตอน Refresh ซึ่งพลิกวันที่ 07:00 น. ไทย กดเช้าไทยจะได้ป้ายวันถัดไปของข้อมูลปิดตลาดเมื่อคืน → วันเดียวมี 2 แถว/ป้ายผิด (เจอจริง 2026-10-03: ป้าย 10-03 = วันเสาร์ ตลาดปิด เกิดจากแท็บเก่าที่เปิดค้างยังรันโค้ดเก่า)
  - ตัวอย่าง: 21:17 / 23:53 / 03:30 / 08:00 / 11:30 ไทยของคืนวันศุกร์ต่อเสาร์ → ป้าย **ศุกร์** ทั้งหมด · เช้าวันจันทร์ไทย → ป้าย**อาทิตย์** (ข้อมูลคือปิดวันศุกร์ เป็นข้อจำกัดที่รับรู้) · กดบ่ายเสาร์ไทยเป็นต้นไปจะเป็นป้ายเสาร์
- **ลำดับใช้ประจำวัน:** Save to Supabase ที่ Dashboard → Refresh แท็บ 🌊 → กด 💾 (ควรกดเวลาใกล้เคียงกันทุกวัน; วันที่ลืมกด = ช่องว่างถาวร เติมย้อนหลังไม่ได้) · **กดตอนเช้าไทยหลังตลาดปิด (~04:00 ไทยเป็นต้นไป) = ได้ราคาปิดจริงและทับแถวที่กดไว้ระหว่างคืน** · ถ้าข้ามขั้น Save ที่ Dashboard ก่อน จะได้ภาพของ run เก่า
- **ป้ายวันที่ 2 ตารางไม่ตรงกัน (ยังไม่แก้ ตั้งใจ):** `stock_signals.signal_date` = วัน UTC · `condiv_snapshots.snap_date` = วันตลาดสหรัฐ → เช้าไทยต่างกัน 1 วัน เวลา join ข้ามตารางให้ใช้ `created_at` หรือเลื่อนวันให้ตรง (การเปลี่ยน `signal_date` จะกระทบสถิติเดิมที่ dedupe ตามวัน — ให้ผู้ใช้ตัดสินใจ)
- เช็คผล: `SELECT snap_date, count(*), count(*) FILTER (WHERE array_length(presets,1) > 0) FROM condiv_snapshots GROUP BY snap_date ORDER BY snap_date DESC;`

### แท็บ 📸 Snapshot (ใหม่, ต่อจาก 🌊 จุดเปลี่ยนรอบ — `tabSnapshot`/`contentSnapshot`, `loadSnapshotTab()`)
- **ปรับให้อ่านง่าย (2026-10-03, ตามที่ผู้ใช้ขอ):** ฟอนต์ใหญ่ ตัวอักษรสว่าง · พื้นกราฟสีน้ำเงินเข้มต่างจากพื้นการ์ด + เส้นตารางแนวนอน/แนวตั้ง (แกนตั้งหาร 4 ลงตัว เส้นตรงกับเลขจำนวนเต็ม) · แกนมีชื่อ, วันที่มีตัวย่อวัน (วันเสาร์/อาทิตย์เป็นสีเหลือง + ⚠) · ตารางตัวเลขจริงย้อนหลังไม่เกิน 7 วัน + ▲▼ เทียบวันก่อน · กล่อง "📖 วิธีอ่าน" ใต้ทั้งสองกราฟ · legend สีครบทั้งสองกราฟ · แถบเตือนสีส้มเมื่อมีวันเสาร์/อาทิตย์ปนในข้อมูล (จับป้ายวันที่เพี้ยน)
- **กราฟ 1:** จำนวนตัวที่ติดแต่ละปุ่มรายวัน (เส้น 5 สีตามสีปุ่ม, SVG ล้วน ไม่ใช้ไลบรารี) — 🧱 เพิ่ม = ชนเพดานเป็นกลุ่ม · 🔪/🔴 เพิ่ม = ลงมาก้นกรอบ เตือนเมื่อข้อมูล < 10 วันว่าอย่าสรุปแนวโน้ม
- **กราฟ 2:** แถบรายตัว หุ้น × วัน สีตามปุ่ม (ลำดับสี 🔪 > 🔴 > 🟡 > 🟢 > 🧱, ติดหลายปุ่มมีขอบในช่อง, เทา = ไม่ติด, เส้นประ = วันนั้นไม่ได้บันทึก, tooltip มีสถานะ/RSI/Range/ระยะถึง high) แสดงเฉพาะตัวที่เคยติดปุ่ม — ไว้ดูการเลื่อนปุ่มของตัวเดียวกัน (🔪→🔴→🟡)
- query: `snap_date>=cutoff(90 วัน)&order=snap_date.desc&limit=5000` ตามกฎกัน silent truncation (38 ตัว × 90 วัน ≈ 3,420 แถว)

### แผนวิเคราะห์เมื่อข้อมูลพอ (ยังไม่ทำ — ต้องสะสมหลายสัปดาห์ + ผ่านตลาดที่เปลี่ยนสภาพอย่างน้อยหนึ่งรอบ)
ผลตอบแทน 7 วันถัดไปแยกตามปุ่มเทียบค่าเฉลี่ยตลาด (join กับราคาใน `stock_signals`) · ตัวที่ทะลุ 🧱 จริง vs ถูกผลักกลับ ต่างกันที่ Heat/ΔRSI/Group RS ไหม · 🔪 ที่รอด vs ร่วงต่อ · ตัวที่เลื่อน 🔪→🔴 ดีกว่าอยู่ 🔪 เฉยๆ จริงไหม · **ต้องนับตัวอย่างแบบไม่ซ้อนทับ และแยก "ชนะตลาด" ออกจาก "ตลาดเด้งทั้งกระดาน"** (ดูบทเรียนด้านล่าง)

---

## 🧭 Screener โหมดตลาด + ตัวกรอง ConDiv (2026-10-03, frontend)

**ที่มา:** ใน sideway ปุ่ม 🟢 พื้นฐานแทบไม่เคยผ่าน — ตรวจสูตรในโค้ดแล้วพบว่า **Upside = risk% × clamp(3 − (RSI−50)×0.1, 0.3, 6)** ผูกกับ **RSI อย่างเดียว** (ไม่เกี่ยวกับระยะถึง high/แนวต้านเลย): ความเสี่ยง MEDIUM (5%) → Upside ≥15% ≡ **RSI ≤ 50**, ≥10% ≡ RSI ≤ 60, ≥8% ≡ RSI ≤ 64 · LOW (3%) เข้มกว่ามาก (≥10% ต้อง RSI ≤ 46) → "Trend UP + RSI ≤ 50 + TP ไม่อ่อนแรง" ชนกันเองในตลาดออกข้าง (หุ้นที่ RSI ต่ำจริงมักอยู่ในกลุ่มที่ร่วงและโดนตัวกรอง TP ตัดอีกชั้น) เคส SYM: ติด 🟢 ใน ConDiv (Bull Conv, COOL, Range 53%, Group RS +2.14) แต่ไม่ติด 🟢 พื้นฐานของ Screener เพราะ RSI 61.1 → Upside ≈ 9.5% (<15) — **สองปุ่มชื่อคล้ายกันแต่เงื่อนไขคนละชุด มีร่วมกันข้อเดียวคือ Group RS ≥ 0**

### 🧭 โหมดตลาด (เลือกเอง ไม่ auto — ตรงหลัก "แค่โชว์ คนตัดสินใจเอง" ของกล่องบริบทตลาด)
- `SCREENER_MODE_OVERRIDES` + `screenerMarketMode` (จำใน `localStorage` key `screener_market_mode`) · แถบเลือกอยู่เหนือปุ่มสูตรมาตรฐาน (`renderScreenerModeBar()`, `setScreenerMarketMode()`)
- **ปกติ** = Upside เดิมทุกปุ่ม · **↔️ ไซด์เวย์** = ตัด Upside ของ 🟢 กับ 🟡 ออก แล้วใช้เพดาน RSI ตรงๆ แทน: 🟢 RSI ≤ 60, 🟡 RSI ≤ 65 (เงื่อนไขอื่นเหมือนเดิม) · 🔴 🔥 🧊 💎 ไม่แตะ (🔥/🧊 ไม่ติดในไซด์เวย์ = ข้อมูลจริง ไม่ใช่ปัญหา)
- ⚠️ **เลข 60/65 เป็นค่าตั้งต้นที่ยังไม่ผ่านการทดสอบกับข้อมูลจริง** ปรับได้ที่ `SCREENER_MODE_OVERRIDES` จุดเดียว
- สลับโหมดตอนปุ่มสูตรมาตรฐานค้างอยู่ → โหลดปุ่มเดิมซ้ำด้วยเกณฑ์โหมดใหม่ (`screenerLastBuiltin`) · โหลดชุดที่บันทึกเอง/กด "ล้างเงื่อนไข" → ล้าง `screenerLastBuiltin` กันสลับโหมดแล้วปุ่มเก่าทับของที่เลือกไว้

### 📡 ตัวกรอง ConDiv (chip หมวดที่ 5 ต่อจาก Trend/Conf/Heat/ML-vs-จริง)
- chip: Bull Conv / Bull Div / Neutral / Bear Div / Bear Conv — ใช้ `computeConDivTableFE()` ตัวเดียวกับตาราง 🌊 (state + ΔRSI ตรงกันเป๊ะ) ผ่าน `getScreenerCondivMap()` (cache 2 นาที, โหลด `mlConfig` + `loadActiveRegimeThresholdFE()` ก่อนให้ noise threshold ตรงกับตาราง) · เลือก chip → มีคอลัมน์ **📡 ConDiv** (สถานะ + ΔRSI)
- ข้อมูลไม่มี/ไม่พอ (`not_enough_data`) = **ไม่ผ่าน** (ยืนยันสัญญาณไม่ได้ หลักเดียวกับปุ่มในตาราง 🌊) · โหลดไม่สำเร็จ → แสดงข้อความเตือน ไม่แสดง "ไม่มีตัวเข้าเงื่อนไข" ที่ทำให้เข้าใจผิด
- **ผูกกับปุ่ม (ทั้งสองโหมด):** 🟢 = Bull Conv · 🟡 และ 🔴 = Bull Conv หรือ Neutral (ตัด Bear Div = ราคาเหนือ EMA50 แต่ RSI ลดลง) · 🔥 🧊 💎 ไม่ใช้ — **เลือกโดย Claude จากหลักเหตุผล (Trend UP อยู่แล้ว ConDiv เหลือแค่ตัดตัวที่สัญญาณอ่อนลง) ยังไม่ได้พิสูจน์ด้วยข้อมูล** ผู้ใช้กด chip เปลี่ยนเองได้
- ⚠️ ConDiv คำนวณจาก `stock_signals` ที่ **Save ไว้ล่าสุด** ไม่ใช่ราคาสด → ถ้าราคาขยับหลัง Save สถานะอาจต่างจาก Dashboard เล็กน้อย
- 🟢🟡🔴 ใน "โหมดปกติ" ตอนนี้เข้มกว่าก่อน 2026-10-03 (เพิ่มเงื่อนไข ConDiv) · ชุดที่ผู้ใช้บันทึกไว้เองก่อนหน้าไม่มี chip นี้ → พฤติกรรมเดิม
- ผู้ใช้ให้ความเห็นว่าการมีตัวกรองนี้ทำให้ "ชัดขึ้น" — เป็นความรู้สึกจากการอ่านจอ **ยังไม่ใช่หลักฐานว่าผลดีขึ้น** (ต้องรอ snapshot) · ไอเดียต่อยอดที่ยังไม่ได้ทำ: เก็บในตาราง snapshot ว่าวันนั้นผ่านปุ่มไหนของ Screener เพื่อเทียบผลย้อนหลัง · มุมมอง "ตัวที่เพิ่งติดปุ่มวันนี้เทียบเมื่อวาน" ในแท็บ 📸

### ข้อสังเกตที่ยังเป็นสมมติฐาน (ยังไม่ได้พิสูจน์)
- **Group RS ติดลบมาก + ติด 🧱 → ผลตอบแทนดี?** ผู้ใช้สังเกตเอง · เดี่ยวๆ Group RS ไม่มี IC (+0.004) แต่ไม่เคยทดสอบแบบมีเงื่อนไข · ข้อควรระวัง: ตัวอย่างอิสระจริงมีแค่ ~10 กลุ่ม, หุ้นกลุ่มเดียวกันขยับด้วยกัน, ตลาดช่วงเดียว · วิธีทดสอบเมื่อข้อมูลพอ: เทียบผลตอบแทนข้างหน้า (เช่น 5 วัน) ของ 🧱∧GroupRS ติดลบมาก vs 🧱∧GroupRS ≥ 0 vs ตลาด **นับตามกลุ่ม** (`condiv_snapshots` เก็บ `group_rs`, `presets`, `price` ไว้แล้ว)
- **🔴/🔪 รวมหุ้นที่หลุดต่ำกว่า low 14D แล้ว** (เช่น WDC) เพราะ `rangePct` ถูก clamp ที่ 0 (มอง "ทะลุ low" ไม่เห็น) — ยังไม่เปลี่ยน รอดูข้อมูลสะสมก่อนตัดสินใจว่าจะแยกหรือไม่

---

## 📌 บทเรียนสะสม (Lessons learned)

- แก้โค้ดไม่เห็นผล → Private tab ใหม่
- ราคาไม่ตรงข้ามแอป → เช็ค `run_seq`
- ก่อนแก้ไฟล์ → ขอไฟล์ปัจจุบันเสมอ
- ส่ง config ใหม่ไป Supabase แล้ว error `violates check constraint` → เช็คค่าที่ส่งอยู่ใน constraint ที่อนุญาตหรือยัง (`SELECT pg_get_constraintdef(oid) FROM pg_constraint WHERE conname='...'`)
- **แก้ scale/ทิศทางของค่าไหนก็ตาม → grep หา field name ทั้ง 2 ไฟล์ก่อนเสมอ** อย่าไล่ตามแค่ชื่อฟังก์ชันที่จำได้ — logic อาจถูกเขียนซ้ำแบบ inline ไม่มีชื่อฟังก์ชันแยก
- **เพิ่มฟังก์ชันใหม่ที่ query `stock_signals` → ต้อง dedupe ด้วย `run_seq` เสมอ** (group by symbol_id+signal_date เก็บ run_seq สูงสุด) ไม่งั้นนับเกินจำนวน symbol จริงจากหลาย session/วัน
- **แท็บ "จุดเปลี่ยนรอบ" ตัวเลขไม่ตรง Dashboard สดๆ** → ปกติ ไม่ใช่บั๊ก เพราะแท็บนี้อ่านจาก `stock_signals` ที่อัพเดตเฉพาะตอนกด "Save to Supabase" — ต้องกด Save ที่ Dashboard ก่อนเสมอ แล้วค่อยกด Refresh ที่แท็บนี้
- **UI ไม่อัพเดตหลัง deploy ทั้งที่ไฟล์ถูกต้อง** → เช็ค Cloudflare/เบราว์เซอร์ cache ก่อน (ลอง Incognito) อาจไม่ใช่บั๊กโค้ด แค่มาช้า
- **ตัวเลขจากคนละแหล่งไม่ตรงกันทั้งที่ควรจะสะท้อนตลาดเดียวกัน** → เช็คนิยามที่ใช้ก่อน (เช่น EMA20vsEMA50 ≠ ราคาvsEMA50) อย่าสรุปว่าเป็นบั๊กข้อมูลทันที บางทีเป็นบั๊ก "นิยามไม่ตรงกัน" ระหว่าง 2 ระบบ
- **เพิ่ม `config_type` ใหม่ใน `ml_config` → ต้องรัน SQL `ALTER TABLE` เพิ่มเข้า CHECK constraint ก่อนเสมอ** ไม่งั้น Save error ทันที (เจอ 2 รอบ: ConDiv, Config Control) — เช็ค constraint ปัจจุบันด้วย query `regexp_matches` ก่อนเขียน ALTER กันพลาดค่าเดิม
- **Query ที่ดึง `stock_signals`/`ml_config` แบบ log ต้องมี `order=...desc&limit=` เสมอ** ห้ามปล่อย default — ไม่งั้นเสี่ยง silent truncation ตัดข้อมูลใหม่ทิ้งเงียบๆ (เจอบั๊กร้ายแรงสุดของโปรเจกต์จากจุดนี้ ซ้ำ 2 ไฟล์)
- **ชื่อไฟล์บน GitHub repo backend คือ `index.html`** ไม่ใช่ `index_backend.html` (ชื่อหลังเป็นแค่ชื่อเรียกในบทสนทนา) — อย่าสับสนเวลาหาไฟล์บน repo จริง
- **คุยตัดสินใจ "จะย้ายฟีเจอร์ไปแท็บไหน" แล้วต้องเช็คโค้ดจริงว่าทำตามหรือยัง** ก่อนบอกตำแหน่งให้ผู้ใช้ไปตามหา — การคุยกันด้วยคำพูดไม่ได้แปลว่าโค้ดถูกย้ายจริงเสมอไป
- **เจอปัญหา "ข้อมูลไม่อัพเดต/หาย" → เช็คข้อมูลจริงในฐานข้อมูลด้วย SQL ตรงๆ ก่อนเสมอ** อย่าเดาสาเหตุจากพฤติกรรมที่เห็นในแอปอย่างเดียว (เคยเดาผิดว่าเป็น `ignore-duplicates` ทั้งที่สาเหตุจริงคือ order/limit)
- **2 ไฟล์มีฟังก์ชันคำนวณ composite/ML score คนละตัว คนละสูตรกัน (`composite()` ฝั่ง backend vs `calcCompositeScore()` ฝั่ง front)** ทั้งที่ดูเผินๆ เหมือนเป็น "ML ตัวเดียวกัน" — ก่อนเชื่อว่าตัวเลข 2 ฝั่งควรตรงกัน ต้อง grep ชื่อฟังก์ชันจริงทั้ง 2 ไฟล์เทียบ dimension ต่อ dimension ก่อนเสมอ อย่าเดาจากชื่อ/ที่มาของ weight เพียงอย่างเดียว
- **เพิ่ม dimension ใหม่เข้าสูตรที่มีอยู่แล้ว (เช่น Slope) → เช็ค convention การ normalize ของฟังก์ชันปลายทางก่อนเสมอ** (front normalize ทุกมิติเป็น 0..1 ก่อนคูณ weight, backend ใช้ -1..1 ดิบๆ ได้บางมิติ) — copy สูตรจากอีกไฟล์ตรงๆ โดยไม่เช็ค convention จะทำให้ weight ตัวเดียวกันส่งผลต่าง scale กันระหว่าง 2 แอป
- **ตัวชี้วัดใหม่ที่จะเพิ่ม → เช็คก่อนว่ามาจากวัตถุดิบเดียวกับที่มีอยู่แล้วไหม** (ราคา/RSI/EMA/ตำแหน่งในกรอบ) — สัญญาณที่ตรงกันหลายตัวอาจเป็นข้อมูลชุดเดียวกันจัดเรียงต่างกัน ไม่ใช่การยืนยันอิสระ (เคส EMA50 ซ้ำกับ 🐂/🐻 และ pct50)
- **เกณฑ์ที่ดูดีใน sideway จะพังเมื่อตลาดมีทิศ** (และกลับกัน: Screener ที่เข้มแบบยืนยันต่อเนื่องจะผ่านน้อยใน sideway) — ปุ่ม/ตัวกรองทุกตัวผูกกับสภาพตลาดช่วงนั้น ไม่ใช่กฎถาวร ระวังเอาผลทดสอบช่วงเดียวมาตั้งเป็นเกณฑ์
- **อ้างผลย้อนหลังต้องแยก "ชนะตลาด" ออกจาก "ตลาดเด้งทั้งกระดาน"** และนับตัวอย่างแบบไม่ซ้อนทับ (รายวันที่หน้าต่าง 7D ซ้อนกันทำให้ตัวอย่างดูเยอะเกินจริง)
- **ตารางใหม่ใน Supabase ที่แอปต้องเขียน → ต้องตั้ง RLS policy (SELECT/INSERT/UPDATE) ให้ anon ด้วย** ไม่ใช่แค่สร้างตาราง ไม่งั้นอ่านได้/เขียนไม่ได้เงียบๆ · ถ้าไม่รู้ชนิดของ id ตารางอื่น อย่าผูก FK เก็บเป็น ticker ข้อความแทน
- **เก็บ "สัญญาณตามที่หน้าจอแสดงจริง" เป็นรายวัน ดีกว่าคำนวณย้อนหลังด้วยเกณฑ์ปัจจุบัน** — แก้เกณฑ์ภายหลังไม่ทำให้ผลย้อนหลังเปลี่ยน กันหลอกตัวเองว่าเกณฑ์ใหม่ดูดี
- **ป้ายวันที่ของข้อมูลที่เก็บเป็นรายวัน ต้องผูกกับ "วันของตลาดต้นทาง" ไม่ใช่วันที่/เวลาของเครื่องหรือ UTC** — ตลาดสหรัฐปิด ~03:00–04:00 ไทย ส่วน UTC พลิกวัน 07:00 ไทย กดเช้าไทยจึงเสี่ยงได้ป้ายวันถัดไป/วันซ้ำ แล้วสถิติเพี้ยนเงียบๆ · ตรวจด้วยวันเสาร์/อาทิตย์ในข้อมูล (ตลาดปิด = ป้ายผิดแน่)
- **อัปไฟล์ใหม่ขึ้น Cloudflare แล้ว ต้องปิดแท็บเก่าเปิดใหม่ (หรือ reload ล้างแคช) ก่อนใช้เสมอ** — แท็บที่เปิดค้างยังรันโค้ดเก่า และเขียนข้อมูลผิดเงียบๆ ได้ (เคส snapshot ป้าย 10-03) · เช็คจากข้อความหลังกด 💾 ว่าเขียน `วันตลาด` ตามที่ควร
- **เกณฑ์ที่ชื่อปุ่มคล้ายกันในคนละตาราง/แท็บ (🟢 Fresh Buy ใน ConDiv vs 🟢 พื้นฐานใน Screener) ไม่ใช่เกณฑ์เดียวกัน** — ก่อนสงสัยว่าระบบขัดแย้ง ให้เทียบเงื่อนไขทีละข้อจากโค้ด · และตัวชี้วัดที่ดูเหมือนบอกว่า "มีที่ให้ขึ้น" (Upside) อาจเป็นแค่ฟังก์ชันของ RSI ตัวเดียว ไม่เกี่ยวกับระยะถึงแนวต้านจริง
- **ผลวัดแบบเดี่ยวๆ (IC ข้ามหุ้นทุกตัว) ปฏิเสธข้อสังเกตแบบมีเงื่อนไขไม่ได้** — "ไม่มีความสัมพันธ์โดยรวม" ≠ "ไม่มีความสัมพันธ์ในบางกลุ่มย่อย" · แต่การเจอผลในกลุ่มย่อยที่เลือกดูหลังเห็นข้อมูล ก็ต้องระวังหลอกตัวเอง (ตัวอย่างอิสระน้อย/กระจุกตามกลุ่ม) · ต้องพิสูจน์ด้วยข้อมูลที่เก็บไว้ล่วงหน้า

- **TP Confidence อ่านค่า volume ผิดชื่อช่อง (แก้ 2026-10-03):** `getSlTpDisplay()` และฝั่ง Portfolio อ่าน `d.volume` แต่แถวใน `allResults` เก็บไว้ที่ `volText` (ไม่มีช่อง `volume`) → `volOk` เป็น false เสมอ → **🟢 ยืดมีเหตุผลไม่เคยขึ้น และ 🔴 อ่อนแรงขึ้นกับทุกตัวที่ RSI ลดจากพีก >5 ไม่ว่า volume/Group RS** (ตัวกรอง "ไม่รวม TP อ่อนแรง" ใน Screener จึงตัดเกินจริงมาตลอด) · แก้ให้อ่าน `d.volume ?? d.volText` ทั้งสองจุด · เจตนาเดิมของผู้ใช้: ชนแนวต้านแล้วมี volume = มีโอกาสผ่าน (🟢) ไม่มี volume = มีโอกาสตก (🔴) · ฝั่งบันทึก Supabase (`volume_level`) ไม่ได้รับผลกระทบ เพราะใช้ `exportData` ที่มี `volume: volText` อยู่แล้ว (เช็คกับ CSV: LOW 5,582 / NORMAL 3,563 / HIGH 1,058) · **ผลของ TP/Screener ก่อนวันที่นี้ไม่เคยใช้ volume จริง — อย่าเทียบผลย้อนหลังกับหลังแก้โดยไม่รู้เรื่องนี้**
- **เพิ่มคอลัมน์ Volume (HIGH/NORMAL/LOW) แบบเรียงได้ใน Screener และตาราง ConDiv (2026-10-03)** — แสดง/เรียงอย่างเดียว ไม่ผูกตัวกรอง/ปุ่ม/snapshot (ไว้ทดสอบ) · Screener = ค่าสดตอน Refresh · ConDiv = ค่าของรอบ Save ล่าสุด · HIGH ≥1.5× avg20, LOW <0.8× · ⚠️ กดตอนตลาดเปิด ปริมาณวันนั้นยังไม่ครบ ค่าจะต่ำกว่าจริง
- **ชื่อ field ที่ฟังก์ชันหนึ่งอ่านต้องตรงกับชื่อที่ที่อื่นเขียนจริง — ไม่งั้นได้ `undefined` แล้ว logic เงียบๆ ผิด ไม่ error** (เคส `d.volume` vs `volText`) · ก่อนเชื่อว่าเงื่อนไขหนึ่ง "ทำงานแล้ว" ให้ทดสอบด้วยข้อมูลรูปแบบเดียวกับแถวจริง ไม่ใช่แค่อ่านโค้ด

---

## 📌 อัปเดต 2026-10-06 — แถบรายตัวในแท็บ 📸 Snapshot

- **ราคาในช่องสี** = ราคาตอนกด 💾 ของวันนั้น (คอลัมน์ `price` ที่เก็บอยู่แล้ว)
- **▲ / ▼ มุมช่อง** = เทียบราคาวันนี้กับ `range_high` / `range_low` ที่ snapshot **วันก่อนหน้า**เก็บไว้
  - เต็ม = ทะลุ/หลุดจริง (วันก่อนหน้าราคายังไม่เกินกรอบของมันเอง)
  - จาง (ขอบสี) = high/low ที่บันทึกค้างเก่า (วันก่อนหน้าราคาก็เกินกรอบอยู่แล้ว) ไม่ใช่เหตุการณ์ใหม่
- **แตะช่อง** = กล่องรายละเอียดเด้ง (แตะซ้ำ/แตะที่อื่นเพื่อปิด) · ใช้ `title=""` อย่างเดียวไม่พอบนแท็บเล็ต
- **ลำดับกดทุกเช้าไทย (หลัง ~04:00 ตลาดสหรัฐปิดแล้ว):** Save to Supabase (Dashboard) → Save 14D range (backend) → Refresh 🌊 → 💾
  - 14D high/low คำนวณจากราคาตอน Save ของ 14 วันปฏิทิน **รวมแถวล่าสุด** ไม่ใช่ high/low จริงของแท่งราคา · ระหว่าง Save ค่านี้ค้าง
- **Volume ในกล่อง/ใน snapshot** ต้องเพิ่มคอลัมน์ก่อน (รันครั้งเดียวใน Supabase SQL editor):
  ```sql
  alter table condiv_snapshots add column if not exists volume_level text;
  ```
  ยังไม่รัน = บันทึกแบบเดิมได้ตามปกติ (ขึ้นข้อความเตือนว่าไม่ได้เก็บ volume) · snapshot ก่อนหน้านี้จะแสดง `Volume —`
- **Lessons:** ป้ายบนตาราง ("ที่ high พอดี") แยก "ทะลุจริง" กับ "range ถูก Save ใหม่ที่ราคานี้" ไม่ได้ · ต้องเทียบกับค่าที่เก็บไว้วันก่อน


---

## 🧪 Predictions Log (เขียนก่อนเห็นผล · ห้ามแก้เกณฑ์ย้อนหลัง) — อัปเดต 2026-10-06

> ส่วนนี้อยู่ใน README เพื่อให้ Claude ในบทสนทนาใหม่อ่านต่อได้ทันทีเมื่อผู้ใช้แนบ README นี้
> Claude จำข้ามบทสนทนาไม่ได้ · ผู้ใช้เป็นคนเก็บไฟล์นี้ (และ `predictions_log.md`) แล้วแนบกลับมาตอนจะตรวจ

### วิธีกลับมาทำต่อ (สำหรับ Claude ที่อ่านส่วนนี้)
1. อ่านคำทำนายและ **เกณฑ์ที่ล็อกไว้** ด้านล่างก่อน ห้ามเปลี่ยนเกณฑ์หลังเห็นผล
2. ผู้ใช้ส่ง CSV ของตาราง `condiv_snapshots` (Supabase → Table Editor → Export) มาให้ · คอลัมน์สำคัญ: `snap_date, symbol, price, range_low, range_high, range_pct, dist_high, state, rsi, rsi_delta, heat_flag, group_rs, ml_score, presets, volume_level`
3. `volume_level` เก็บตั้งแต่ 2026-10-05 · ก่อนหน้านั้นว่าง · EMAMOM/PCT50 ไม่ได้ถูกเก็บ
4. ผลตอบแทนข้างหน้า = ราคา snapshot วันถัดไป (+1/+3/+5 วันที่มีบันทึก) เทียบค่าเฉลี่ยทุกตัววันเดียวกัน · แสดงทั้ง % ดิบ และเป็นหน่วยความกว้างกรอบ ((high−low)/low) · ดูผลลบระหว่างทางด้วย
5. นับเฉพาะ "วันแรกที่เข้าเงื่อนไข" · แสดงจำนวนเหตุการณ์คู่กับค่าเฉลี่ยเสมอ · ต่ำกว่า 30 = ยังสรุปไม่ได้
6. ▲ เต็ม = ทะลุ high ของ snapshot วันก่อนหน้า (วันก่อนหน้าราคายังไม่เกิน high นั้น) · ▲ จาง = high ค้างเก่า ไม่นับเป็นเหตุการณ์ใหม่
7. ผลตอบแทนของ "วันที่ทะลุเอง" ไม่ใช่ผลข้างหน้า (วนกัน) ห้ามใช้ตัดสิน

### 📖 คำศัพท์ที่ชื่อซ้ำกัน (กันสับสน)
- **Leader Tag → 🚀 MOMENTUM** (Dashboard) = volume วันล่าสุด >= 1.8 เท่าของค่าเฉลี่ย 20 วัน (ไม่เกี่ยวกับทิศราคา) · อาจถูกทับด้วย 🟢 BUY/ADD / 🔴 SELL ตาม composite score
- **คอลัมน์ Momentum → 🚀** (Dashboard) = ราคา > EMA20 และ EMA20 > EMA50 (ไม่ใช้ volume) · ไม่ถูกเก็บใน snapshot
- **"โมเมนตัม" ใน P4** = `rsi_delta` > 0 (ใช้แทน EMAMOM ที่ไม่ได้เก็บ)
- **volume_level** HIGH >= 1.5 เท่า · LOW < 0.8 เท่า · NORMAL คือที่เหลือ (ค่าเฉลี่ย 20 วัน) · ป้าย Leader Tag MOMENTUM ใช้เกณฑ์ 1.8 เท่า ต่างจาก HIGH
- **▲ เต็ม / ▲ จาง** ดูส่วน 2026-10-06 ด้านบน

บันทึกเมื่อ: 2026-10-03 (เสาร์) ก่อนตลาดเปิดวันจันทร์

## P1: SYM vs NBIS (Screener โหมดไซด์เวย์ + ConDiv)
- เหตุผลของผู้ใช้: NBIS ใกล้ขอบกรอบ ConDiv แล้ว (ขึ้น 5% เมื่อวันศุกร์), SYM ยังมีที่เหลือและมี Volume HIGH (ขึ้น 1.5%)
- คำทำนาย: ในช่วง 5 วันทำการถัดไป (ปิดศุกร์ 10-02 → ปิดศุกร์ 10-09) SYM ให้ผลตอบแทนสูงกว่า NBIS
- ฐานข้อมูล: ราคาปิดศุกร์ 2026-10-02 ของทั้งสองตัว SYM 43.28 / NBIS 242.81 (ผู้ใช้ยืนยัน 10-06 ว่าเป็นราคาปิดศุกร์)
- ตรวจ: ผลตอบแทน 5 วันของ SYM − NBIS > 0 หรือไม่
- หมายเหตุ: ตัวอย่าง 1 คู่ พิสูจน์อะไรไม่ได้ ใช้เป็นแค่จุดเริ่มสะสมสถิติ

## P2: Group RS ติดลบมาก + ปุ่ม 🧱 (แนวต้าน)
- คำทำนาย: หุ้นในกลุ่มที่ Group RS ติดลบมากและอยู่ใน 🧱 ให้ผลตอบแทนข้างหน้า (5 วัน) ดีกว่าค่าเฉลี่ยตลาด/กลุ่ม Group RS บวกมาก
- วิธีตรวจ (เมื่อมี snapshot >= 10 วัน): นับแยกตามกลุ่ม ไม่นับรายตัวซ้ำวันติดกัน, เทียบกับค่าเฉลี่ยทุกตัวในวันเดียวกัน
- เกณฑ์ล่วงหน้า: ต้องมีอย่างน้อย 3 กลุ่ม Group RS ที่ต่างกัน และมีเหตุการณ์ >= 30 ครั้ง ก่อนสรุป

## P3: Group RS บวกมาก ราคาขยับน้อยกว่า (อิ่มตัว)
- คำทำนาย: ช่วง 5 วัน ความผันผวน/ผลตอบแทนเฉลี่ยของหุ้นกลุ่ม Group RS บวกมากต่ำกว่ากลุ่มติดลบมาก
- วิธีตรวจ: เหมือน P2

## P4: จังหวะเข้า "มีที่ว่าง + ทิศขึ้น + volume สูง + โมเมนตัม"  (บันทึก 2026-10-06 · เกณฑ์ผู้ใช้ยืนยัน ไม่ปรับ)
- เงื่อนไขของวันนั้น (ครบทั้ง 4): `dist_high` ≤ −3% (ยังอยู่ในกรอบ ไม่ใช่ก้นกรอบ) · `state` = bullish_convergence · `volume_level` = HIGH · `rsi_delta` > 0
- คำทำนาย: เหตุการณ์ที่ผ่านครบ ให้ผลตอบแทน +3 วัน (เป็นหน่วยความกว้างกรอบ และเป็นค่าเกินตลาดวันเดียวกัน) สูงกว่าหุ้นที่ไม่ผ่านในวันเดียวกัน
- วัดเพิ่ม: +1 / +5 วัน, ผลลบแย่ที่สุดระหว่างทาง, ผลเมื่อขาดทีละเงื่อนไข (ดูว่าแรงขับมาจากส่วนไหน)
- เกณฑ์ล็อกล่วงหน้า: ต้องมีเหตุการณ์ผ่าน >= 30 (นับเฉพาะวันแรกที่เข้าเงื่อนไข) ก่อนสรุป
  - ผ่าน: ค่าเฉลี่ย +3 วันของกลุ่มผ่าน > 0 และ > กลุ่มไม่ผ่าน
  - ไม่ผ่าน: ค่าเฉลี่ย <= กลุ่มไม่ผ่าน
  - ที่เหลือ = ยังสรุปไม่ได้
- หมายเหตุ: EMAMOM/PCT50 ไม่ถูกเก็บใน snapshot จึงใช้ ΔRSI แทน · volume เก็บตั้งแต่ 2026-10-05 เท่านั้น

## P5: หนีโซน extreme (มุมมองผู้ใช้: ใกล้ extreme แทบไม่เหลือกำไร โซนปกติ/ล่างได้มากกว่า)
- เงื่อนไข: `heat_flag` = extreme เทียบกับ cool (และ hot แยกอีกกลุ่ม)
- คำทำนาย: ผลตอบแทน +3 วัน (ค่าเกินตลาด) ของกลุ่ม extreme ต่ำกว่ากลุ่ม cool
- เกณฑ์ล็อกล่วงหน้า: เหตุการณ์ extreme >= 30 ก่อนสรุป · ผ่านถ้า extreme < cool · ไม่ผ่านถ้า extreme >= cool
- หมายเหตุ: อาจปนกับความผันผวนของหุ้นแต่ละตัว ควรดูทั้งหน่วย % ดิบ และหน่วยความกว้างกรอบ

## P6: Volume ในกลุ่มชนขอบบน (🧱) — NORMAL ดีกว่า HIGH และ LOW  (บันทึก 2026-10-06 · ผู้ใช้ยืนยัน)
- ที่มา: วิธีเลือกจริงของผู้ใช้ — ในกลุ่มที่ชนขอบบน volume มักวิ่งไป HIGH แล้วกลับมา NORMAL ขณะยังมีที่ว่าง จึงเลือก NORMAL ไม่เลือก HIGH · LOW ผู้ใช้ยังไม่เชื่อถือ (ตัวอย่างจริง: เข้า PL 2026-10-06 ก่อนตลาดเปิด ตอนเข้า Bull Conv, volume NORMAL, ห่าง high ~2%)
- กลุ่ม: หุ้นที่ติดปุ่ม 🧱 (presets มี `resist`) ในวันนั้น
- ตัวแปร: `volume_level` = HIGH / NORMAL / LOW
- คำทำนาย: ผลตอบแทน +3 วัน (ค่าเกินตลาดวันเดียวกัน) ของกลุ่ม NORMAL สูงกว่ากลุ่ม HIGH และสูงกว่ากลุ่ม LOW
- เวอร์ชันลำดับเวลา (ตรงกับ "วิ่งไป high แล้วกลับมา neutral"): ใน 3 snapshot ล่าสุดของตัวนั้นเคยเป็น HIGH แล้ววันนี้เป็น NORMAL เทียบกับตัวที่เป็น NORMAL มาตลอด
- เกณฑ์ล็อกล่วงหน้า: เหตุการณ์ >= 30 ต่อกลุ่ม (นับเฉพาะวันแรกที่เข้าเงื่อนไข) ก่อนสรุป
  - ผ่าน: ค่าเฉลี่ย +3 วันของ NORMAL > HIGH และ > LOW
  - ไม่ผ่าน: NORMAL <= HIGH หรือ NORMAL <= LOW
  - ที่เหลือ/ตัวอย่างไม่ถึง = ยังสรุปไม่ได้
- หมายเหตุ: ป้าย NORMAL กว้าง (volume 0.8–1.5 เท่าของค่าเฉลี่ย 20 วัน) · volume เก็บตั้งแต่ 2026-10-05 · เวอร์ชันลำดับเวลาต้องมี snapshot ที่มี volume หลายวันติดกัน
- ความสัมพันธ์กับ P4: P4 ระบุ volume HIGH (ล็อกแล้ว ไม่แก้) · P6 ทดสอบวิธีที่ผู้ใช้ใช้จริง ถ้าสองข้อให้ผลขัดกัน ให้รายงานทั้งคู่ตามเกณฑ์ของแต่ละข้อ

## P8: Memory/Semi กลับมา — SNDK, STX, INTC ถึงเป้าภายใน 10 วันทำการ  (บันทึก 2026-10-06 22:56 ไทย · ผู้ใช้กำหนดเป้าเอง)
- เหตุผลของผู้ใช้: เงินจะไหลจากกลุ่มพลังงาน (Energy Storage) และ Space มาที่ Memory/Semi · โมเดล "วิ่งเข้าหา center" (SNDK 1800 ≈ จุดกลางกรอบ 14D 1,785.7)
- ฐาน (ราคาปิดจันทร์ 2026-10-05 ใน snapshot): SNDK 1,704.16 · STX 887.09 · INTC 116.19
- เป้า: **SNDK ปิด ≥ 1,800 (+5.6%)** · **STX ปิด ≥ 950 (+7.1%)** (สูงกว่า high 14D ของจันทร์ 945.57 คือต้องทำ high ใหม่) · **INTC ปิด ≥ 125 (+7.6%)** (high 14D ของจันทร์ 127.39)
- กรอบเวลา: ราคาปิดใน snapshot ของวันตลาด **2026-10-07 ถึง 2026-10-20** (10 วันทำการ) · นับเมื่อ "ราคาปิดอย่างน้อย 1 วันในช่วงนั้น ≥ เป้า" · ราคาระหว่างวัน 10-06 ไม่นับ
- เกณฑ์ล็อก: ผ่านรายตัว = ถึงเป้าตามนิยามข้างบน · ไม่ผ่านรายตัว = ไม่ถึงเลย
- ⚠️ อัตราพื้นฐาน (จาก stock_signals มิ.ย.–ต.ค. 2026 หน้าต่างเลื่อน 10 วัน ราคาสุดท้ายของแต่ละวัน): ถึง +5.6% (SNDK) ~78% · +7.1% (STX) ~58% · +7.6% (INTC) ~42% · ตลาดช่วงนั้นขาขึ้นและหุ้นผันผวนสูง จึง **การถึงเป้าเพียงอย่างเดียวไม่พิสูจน์โมเดล** ต้องเทียบกับอัตราพื้นฐานนี้
- ข้อจำกัด: 3 ตัวอยู่ภายใต้ธีมเดียวกัน (เงินไหล) นับเป็นการทดสอบ ~1 ครั้ง ไม่ใช่ 3 · เงื่อนไขเสริมที่ยังไม่ล็อก: Memory/Semi ดีกว่า Energy/Space ในช่วงเดียวกัน (รอผู้ใช้ระบุสมาชิก Semi)

## P7: วิ่งเข้าหา center — ทะลุกรอบแล้วหมดแรง ConDiv พลิกเป็นตัวบอก  (บันทึก 2026-10-07 07:5x ไทย · ผู้ใช้ยืนยัน "จด" · นิยามคำว่า flip ผมเขียนเอง แก้ได้ก่อนมีผลเท่านั้น)
- แนวคิดผู้ใช้: ทะลุกรอบบน = แรงบวก+volume แล้วหมดแรง กลับลงหา center · ทะลุกรอบล่าง = ขายหนักจนหลุดแล้วหมดแรงขาย ถูกดึงกลับ center · ใช้เฉพาะกรอบ 14 วัน และ center เลื่อนตามข้อมูลใหม่ (ไม่ล็อก center เดิม)
- เหตุการณ์ D0: วันแรกที่เกิด ▲ ทึบ (ปิด > range_high ของ snapshot วันก่อน และวันก่อนไม่ได้อยู่เหนือ high อยู่แล้ว) หรือ ▼ ทึบ (กลับด้าน) · นับเฉพาะวันแรก
- ตัวชี้วัด (จุดเช็ก 3 / 5 / 10 / 14 วันทำการหลัง D0):
  1. ระยะห่างจาก center ที่เลื่อน = |ราคา − (range_low+range_high)/2| ÷ (range_high − range_low) ของ snapshot วันเช็กนั้น เทียบกับค่าเดียวกันที่ D0 · "กลับเข้า center" = ระยะลดลง
  2. ผลตอบแทนจากราคาปิด D0 หารด้วยความกว้างกรอบ ณ D0 (ล็อกตัวหาร ไม่ใช้ความกว้างวันเช็ก) หักด้วยผลตอบแทนตลาดวันเดียวกัน
- ตัวแปรแยกกลุ่ม:
  - flip = ภายใน 14 วัน ConDiv state เปลี่ยนเป็นฝั่งตรงข้าม: สำหรับ ▲ คือ bearish_convergence หรือ bearish_divergence · สำหรับ ▼ คือ bullish_convergence หรือ bullish_divergence · นับวันแรกที่เปลี่ยน
  - volume ณ D0 = HIGH หรือไม่
- คำทำนาย:
  1. กลุ่ม D0 ที่มี flip กลับเข้า center (ตัวชี้วัด 1 ลดลง) ที่จุดเช็ก 5 และ 10 วัน บ่อยกว่ากลุ่มที่ไม่ flip
  2. ในกลุ่มที่ flip: D0 ที่ volume HIGH กลับเข้า center แรงกว่า (ตัวชี้วัด 2 ในทิศเข้า center มากกว่า) กลุ่ม volume NORMAL
  3. กลุ่มควบคุม: หุ้นที่ ConDiv flip เหมือนกันแต่ไม่ได้ทะลุกรอบ ต้องกลับเข้า center น้อยกว่ากลุ่ม D0 ที่ flip
- เกณฑ์ล็อกล่วงหน้า: เหตุการณ์ >= 30 ต่อกลุ่ม ก่อนสรุป (▲ กับ ▼ แยกกลุ่ม ห้ามรวมเพื่อให้ถึง 30)
  - ผ่าน: ทั้ง 3 ข้อเป็นจริงที่จุดเช็ก 5 หรือ 10 วัน
  - ไม่ผ่าน: ข้อ 1 ไม่เป็นจริง (กลุ่มมี flip กลับเข้า center ไม่มากกว่ากลุ่มไม่ flip)
  - ผ่านบางข้อ = รายงานตรงตามจริงว่าข้อไหนผ่าน ห้ามนับเป็นผ่านทั้งข้อ
- หมายเหตุ: หุ้นที่ยังขยายกรอบบนต่อเนื่อง (เช่น VST, CEG วันที่ 2026-10-06) จะไม่ flip และไม่กลับ center นั่นคือคำตอบที่ถูกของ P7 ไม่ใช่ข้อยกเว้น · P7 กับ P9 ต้องรายงานคู่กัน เพราะอธิบายฝั่งตรงข้าม (หมดแรง vs ยังขยาย) · ต้องมีการ Save 14D range ทุกวันตามรูทีน มิฉะนั้นตัวชี้วัด 1 จะเพี้ยน

## P9: ทะลุกรอบพร้อมกรอบที่ยังขยายต่อเนื่อง + volume HIGH วิ่งต่อมากกว่าทะลุแล้วไม่ขยาย  (บันทึก 2026-10-07 07:5x ไทย · ผู้ใช้ยืนยัน "จด")
- ที่มา: ผู้ใช้สังเกตว่ากรอบ (gap) ขยาย ลด หรือคงที่ได้ ไม่คงที่ตามเวลา · VST กับ CEG วันที่ 2026-10-06 ยังพุ่งและขยายกรอบบนของตัวเอง ยังไม่หมดแรง
- เหตุการณ์ D0: ▲ ทึบ วันแรก (นิยามเดียวกับ P7)
- กลุ่ม A (ขยายต่อเนื่อง): range_high เพิ่มขึ้นอย่างน้อย 2 จาก 3 ช่วงระหว่าง snapshot ล่าสุดจนถึง D0 และ volume ณ D0 = HIGH
- กลุ่ม B (ควบคุม): ▲ ทึบวันแรก ที่ไม่เข้านิยามกลุ่ม A
- ตัวชี้วัด: ผลตอบแทน +3 และ +5 วันทำการจากราคาปิด D0 หักผลตอบแทนตลาดวันเดียวกัน หารด้วยความกว้างกรอบ ณ D0 (ล็อกตัวหาร)
- คำทำนาย: ค่าเฉลี่ยของกลุ่ม A สูงกว่ากลุ่ม B และมากกว่า 0
- เกณฑ์ล็อกล่วงหน้า: เหตุการณ์ >= 30 ต่อกลุ่ม ก่อนสรุป
  - ผ่าน: ค่าเฉลี่ย A > B และ A > 0 ที่ทั้ง +3 และ +5 วัน
  - ไม่ผ่าน: A <= B ที่ +3 หรือ +5 วัน
  - ผ่านที่จุดเดียว = รายงานว่าผ่านบางส่วน
- หมายเหตุ: ผลตอบแทนวัน D0 เองไม่นับ (circular) · กรอบเก็บทุกวันเมื่อกด Save 14D เท่านั้น ถ้าวันไหนข้ามการ Save การนับ "ขยาย" จะเพี้ยน ต้องแจ้งวันที่ข้ามในตารางผลตรวจ · ขัดกับ P7 ได้ ถ้าขัดให้รายงานทั้งสองข้อตามเกณฑ์ของแต่ละข้อ

## P10: กรอบ 14D แคบลง = หุ้นผันผวนน้อยลง การขยับตัวช้า  (บันทึก 2026-10-07 23:5x ไทย · ผู้ใช้ตอบ "ได้ครับ มันเป็นธรรมชาติ" ต่อร่างนี้ · ค่า 10% / +3,+5 วัน / ฐาน 60 วัน Claude ตั้งเอง แก้ได้ก่อนมีผลเท่านั้น)
- แนวคิดผู้ใช้: gap แคบลง (รอบ 14D ใหม่ low/high แคบลง) แสดงว่าหุ้นเริ่มผันผวนน้อย การขยับตัวมักช้า
- ความกว้างกรอบ = (range_high − range_low) ÷ range_low ตามที่บันทึกใน snapshot (ข้อตกลง 2026-10-07: ใช้ตามที่บันทึก)
- เหตุการณ์ D0: วันแรกที่ความกว้างกรอบลดลงจาก snapshot วันก่อนอย่างน้อย 10% ของความกว้างเดิม (เช่น 20% → 18% หรือน้อยกว่า) · แคบลงติดกันหลายวัน = เหตุการณ์เดียว นับวันแรก
- กลุ่มเทียบ: หุ้นตัวอื่นในวันเดียวกันที่กรอบไม่แคบลงตามนิยามข้างบน
- ตัวชี้วัด: ขนาดการขยับ (ค่าสัมบูรณ์ ไม่สนทิศ) ของผลตอบแทน +3 และ +5 วันทำการจากราคาปิด D0 หักผลตอบแทนตลาดวันเดียวกัน แล้วหารด้วย "ขนาดการขยับปกติของตัวเอง" = ค่ากลางของค่าเดียวกันใน 60 วันปฏิทินก่อน D0 (คิดจาก `stock_signals` ราคาสุดท้ายของแต่ละวันตลาด) → อัตราส่วน < 1 = ขยับน้อยกว่าปกติของตัวเอง
- คำทำนาย: อัตราส่วนเฉลี่ยของกลุ่ม D0 < 1 และ < กลุ่มเทียบ
- เกณฑ์ล็อกล่วงหน้า: เหตุการณ์ >= 30 ก่อนสรุป
  - ผ่าน: เป็นจริงทั้งที่ +3 และ +5 วัน
  - ไม่ผ่าน: อัตราส่วนของกลุ่ม D0 >= กลุ่มเทียบ ที่ +3 หรือ +5 วัน
  - ผ่านจุดเดียว = รายงานว่าผ่านบางส่วน
- หมายเหตุ: กรอบ 14D เป็นค่าสูงสุด/ต่ำสุดในหน้าต่างเลื่อน จึงแคบลงได้เฉพาะเมื่อ high/low เก่าหลุดหน้าต่างและราคาช่วงหลังไม่ทำจุดสุดขอบใหม่ → วันที่แคบลงมาช้ากว่าวันที่ราคาเริ่มนิ่งได้หลายวัน · เทียบกับปกติของตัวเองเพราะหุ้นแต่ละตัวแกว่งไม่เท่ากันโดยนิสัย (EOSE กรอบ ~39% vs SYM ~8%) · วันที่กรอบค้าง (ไม่ได้ส่ง 14D) ความกว้างจะไม่เปลี่ยน จึงไม่เกิดเหตุการณ์ในวันนั้นและไปโผล่รวมในวันถัดไป ต้องระบุในตารางผลตรวจ · ความผันผวนต่ำมักต่อเนื่องเป็นเรื่องที่รู้กันทั่วไปในตลาด ข้อนี้จึงมีโอกาสผ่านสูง สิ่งที่ได้คือขนาดและระยะเวลาของผลในกระดานนี้ · ยังไม่มีข้อไหนจับ "กรอบขยายด้านล่าง" (ถ้าจะจดให้เป็น P11)
- ข้อสังเกตของผู้ใช้ (2026-10-07 23:56 ไทย · ไม่ใช่คำทำนาย ไม่มีเกณฑ์): ในตลาด sideway หุ้นที่ไม่เข้าปุ่มไหนเลยจะเคลื่อนไหวน้อย พอเวลาผ่านไปจน low/high เดิมหลุดหน้าต่าง กรอบก็แคบลงเอง = ธรรมชาติของการทำให้แคบ · สอดคล้องกับตารางเฟสรอบแรก ("ในกรอบ → ในกรอบ" เกิดบ่อยสุด 26 จาก 39) · ผลที่ตามมา: กลุ่มเหตุการณ์ของ P10 จะเป็นตัวที่อยู่เฟส "ในกรอบ" มาหลายวันเป็นส่วนใหญ่ และหลังกรอบแคบ ขอบบน/ล่างอยู่ใกล้ราคาขึ้น การติด 🧱 หรือ ▲/▼ ครั้งถัดไปจึงใช้การขยับเป็น % น้อยกว่าเดิม (P7/P9 หารด้วยความกว้างกรอบ ณ D0 อยู่แล้ว จึงเทียบกันได้) · รอบถัดไปให้แสดงความกว้างกรอบ ณ D0 และจำนวนวันที่อยู่ "ในกรอบ" ติดกันในผลตรวจ

## ผลตรวจ (เติมทีหลัง)
| ข้อ | วันที่ตรวจ | ผล | ข้อสรุป |
|---|---|---|---|
| P1 | 2026-10-06 (วันที่ 1 จาก 5) | SYM 43.28→42.87 = -0.95% · NBIS 242.81→232.68 = -4.17% · SYM นำ +3.2 จุด | ยังไม่สรุป (1 วัน) · ศุกร์ช่วงกลางวัน SYM volume HIGH, NBIS LOW (จาก stock_signals) |
| P1 | 2026-10-07 (วันที่ 2 จาก 5) | SYM 43.28→44.15 = +2.0% · NBIS 242.81→249.78 = +2.9% (ราคา snapshot) · NBIS นำ 0.9 จุด | ยังไม่สรุป (2 วัน) · ตัดสินปิดศุกร์ 2026-10-09 |
| P1 | 2026-10-08 (วันที่ 3 จาก 5) | SYM 43.28→42.06 = -2.82% · NBIS 242.81→219.73 = -9.51% · SYM นำ +6.7 จุด | ยังไม่สรุป (ราคา snapshot หลังปิด) |
| P1 | **2026-10-09 (ปิดศุกร์ · ตัดสินแล้ว)** | SYM 43.28→42.63 = **-1.50%** · NBIS 242.81→221.11 = **-8.94%** · SYM − NBIS = **+7.44 จุด** | **ผ่านตามเกณฑ์** (SYM นำ NBIS) · ⚠️ คู่เดียว ช่วงตลาดลงหนัก (NBIS เป็นหุ้นเบต้าสูง) ผลบอกได้แค่ว่าคู่นี้เป็นไปตามที่ทำนาย ไม่พิสูจน์กลไกของ Screener ไซด์เวย์ |

## 📌 สถานะส่งต่อ ณ 2026-10-07 (เขียนก่อนเปิดบทสนทนาใหม่)
- **(อัปเดตคืน 2026-10-07: จด P10 เพิ่มแล้ว ข้อใหม่ให้ใช้ P11)** · **คำทำนายที่จดแล้ว: P1–P9 ครบ** (P7 และ P9 จดเมื่อ 2026-10-07 · นิยาม "flip" ใน P7 เขียนโดย Claude แก้ได้เฉพาะก่อนมีผล) · ข้อใหม่ให้ใช้ P10 เป็นต้นไป ห้ามเปลี่ยนเลขที่จดแล้ว
- **ที่ต้องทำก่อน:** (1) P1 ตัดสินปิดศุกร์ 2026-10-09 (SYM − NBIS ผลตอบแทน 5 วันจากฐานปิดศุกร์ 2026-10-02) (2) P8 นับราคาปิด snapshot 2026-10-07 ถึง 2026-10-20 ต้องเทียบกับ base rate (SNDK ~78%, STX ~58%, INTC ~42%) ไม่ใช่ดูแค่ถึงเป้า
- **แก้ index_front.html 2026-10-07:** แถบรายตัวใน Snapshot แสดงตัวที่ไม่เคยติดปุ่มแต่มี ▲/▼ ด้วย และมีปุ่มสลับ "แสดงทั้งหมด" (ฟังก์ชัน `snapToggleAll`) ข้อมูลใน Supabase ไม่เปลี่ยน
- **ข้อสังเกต (ไม่ใช่ผลทดสอบ):** ▲ ทึบวันจันทร์ 6 ตัว ผลวันถัดมา CEG +12.2%, VST +10.8%, LITE +3.7%, TSM −0.7%, SERV −2.5%, RXRX −3.1% (n เล็ก วันเดียว) · ราคาปิด snapshot ต่างจาก TradingView ไม่เกิน ~0.04% · ผู้ใช้ระบุกระดานมี 39 ตัว แต่ snapshot ที่เห็นมี 38 (ถ้ามีตัวที่เพิ่มใหม่ ข้อมูลเริ่มจากวันที่เพิ่ม ไม่นับย้อนหลัง)
- **วินัยการทดสอบที่ตกลงกัน:** ล็อกเกณฑ์ก่อนเห็นผล · ≥30 เหตุการณ์ก่อนสรุป · วัดเป็นผลส่วนเกินเทียบตลาดวันเดียวกัน (วันที่ตลาดขึ้น/ลงทั้งกระดานจะไม่ถูกตีความเป็นหลักฐาน) · ตัวหารความกว้างกรอบล็อก ณ วันเข้า · รายงานผ่านบางส่วนตามจริง · ไม่ค้นหาสูตรผลตอบแทนสูงสุดย้อนหลัง · regression ใช้เป็นบทสรุปทีหลังภายในโซน ไม่ใช่ตัวหาความสัมพันธ์
- **รูทีนผู้ใช้ทุกเช้าไทย อังคาร–เสาร์ หลังตลาดสหรัฐปิด:** Save to Supabase (Dashboard) → Save 14D range (backend) → Refresh 🌊 → 💾 · ข้ามวันแล้วย้อนเติมภาพ ConDiv ไม่ได้

## 📌 อัปเดต 2026-10-07 (คืน) — ตรวจการเก็บ snapshot รอบแรก + ข้อตกลงใหม่

> งานของบทสนทนานี้ = ติดตามการเก็บ snapshot เพื่อตรวจ P1–P9 (ไม่ได้แก้โค้ด) · ข้อมูลที่ใช้: `condiv_snapshots` (4 วัน: 10-02, 10-05, 10-06 และ 10-07 ที่ยังเป็นราคาระหว่างวัน) + `stock_signals` ทั้งหมด (Export CSV ที่ backend)

### เครื่องมือ (ผู้ใช้เก็บไฟล์ไว้ แนบกลับมาพร้อม CSV รอบถัดไป)
- `snapshot_tracker.py` — รัน `python3 -I snapshot_tracker.py <condiv_snapshots.csv> --provisional <วันที่ตลาดยังไม่ปิด> --signals <stock_signals.csv> --out <โฟลเดอร์>` · ออกผล 7 ส่วน: คุณภาพการเก็บ, จำนวนตัวต่อเฟส, การเปลี่ยนเฟส, เหตุการณ์ D0, ตัวนับ P, P1/P8, ตรวจกรอบ 14D
- `range_rebuilt.csv` — กรอบ 14D ที่คำนวณย้อนจาก `stock_signals` ของ 10-02, 10-05, 10-06 (ใช้อ้างอิง/ตรวจสอบเท่านั้น ดูข้อตกลงด้านล่าง)
- Claude ต่อ Supabase และ `workers.dev` จาก environment ไม่ได้ (403) ต้องแนบ CSV · backend ดึงจาก GitHub repo `surathin3320500281957-cmd/signal_supabase` ได้เอง (ไฟล์ `index.html`) · ใน repo มี `README.md.md` ค้างอยู่ (สำเนาเก่า ลบได้)

### ข้อตกลงที่ผู้ใช้ตัดสินใจแล้ว (2026-10-07)
- **P4 คือข้อที่ผู้ใช้ให้ความสำคัญที่สุด ข้ออื่นเป็นส่วนเสริม** (ผู้ใช้ระบุ 2026-10-08 00:04 ไทย) → ทุกรอบที่ตรวจให้รายงาน P4 เป็นอันดับแรก พร้อมจำนวนที่ผ่านครบ 4 เงื่อนไข จำนวนที่ผ่าน 3 จาก 4 และเงื่อนไขที่ขาด (ตาม "วัดเพิ่ม" ที่ล็อกไว้ใน P4) · ห้ามผ่อนเงื่อนไข P4 เพื่อให้เหตุการณ์ถึง 30 เร็วขึ้น · ผู้ใช้ตกลงพักการเพิ่ม P ใหม่ไว้ก่อน (ข้อสังเกตใหม่จดเป็นข้อสังเกต ไม่ยกเป็นคำทำนายทุกครั้ง)
- **P7/P9 ใช้กรอบ "ตามที่บันทึกใน snapshot" เท่านั้น** ไม่ใช้กรอบที่คำนวณย้อน แม้วันนั้นกรอบค้าง · วันที่กรอบค้างต้องระบุในตารางผลตรวจ (ตามหมายเหตุเดิมของ P9)
- **Train ML ทุกวัน** เพื่อให้ Group RS สดเท่ากันทุกวัน (ต้องกด Save ML Config → Supabase ด้วยทุกครั้ง) · วันไหนลืม Train ให้แจ้งตอนส่ง CSV
- **รูทีนเช้า (ฉบับเต็ม):** (1) Front: Refresh Dashboard → Save to Supabase (2) Backend: ↻ Refresh → Train ML → Save ML Config → ส่ง 14D (3) Front: Refresh Dashboard → Save to Supabase อีกครั้ง (ก่อน deploy ไฟล์ 2026-10-07 คืน ต้องปิดแท็บเปิดใหม่ก่อนขั้นนี้) (4) เปิดแท็บ 🌊 → ดูบรรทัดสถานะกรอบเป็น ✓ → 💾 · ถ้าข้าม Save รอบสองในขั้น 3 Group RS ใน snapshot จะช้า 1 วัน (เลือกทางใดทางหนึ่งแล้วทำเหมือนกันทุกวัน)

### สิ่งที่พบจากข้อมูล
- **กรอบ 14D ค้าง 2 จาก 3 วันที่ตลาดปิดแล้ว:** 10-02 (ส่ง 14D คืนศุกร์ 23:24 ไทย ตลาดยังเปิด) และ 10-06 (เช้าพุธไม่ได้ส่ง) · 10-05 ส่งถูกจังหวะ (กรอบที่บันทึกตรงกับกรอบคำนวณย้อน 38/38 = ยืนยันว่าสูตรคำนวณย้อนถูก)
  - ผลถ้าเทียบกับกรอบคำนวณย้อน: ▲ D0 เท่าเดิม 16 · ▼ D0 จะเป็น 4 แทน 2 (QBTS, QUBT ของ 10-05) · ปุ่มที่ติดเหมือนเดิม ยกเว้น OKLO 10-06 ที่ควรติด 🧱 · CEG/VST/LITE กรอบบนขยาย 2/2 ช่วง (ตามที่บันทึกอ่านได้ 1/2)
  - **ใช้ตามที่บันทึก** ตามข้อตกลง ตัวเลขข้างบนเป็นข้อมูลประกอบเท่านั้น
- **(ก่อนไฟล์ 2026-10-07 คืน) front โหลดกรอบ 14D และ ML config ครั้งเดียวตอนเปิดหน้า** (`if(!priceRangeConfig)`, `if(!mlConfig)` ใน `loadTurningPointTab`) → หลังทำงานฝั่ง backend ต้องปิดแท็บ front เปิดใหม่ ไม่งั้นได้ค่าชุดเก่า
- **Group RS ใน snapshot ไม่เปลี่ยนเลย 4 วัน** เพราะมาจาก `group_regime` ใน `ml_config` (`config_type='backend'`) ที่คำนวณตอน Train ML แล้วส่งด้วยปุ่ม Save ML Config เท่านั้น → P2/P3 ช่วง 10-02 ถึง 10-06 คือ "กลุ่มคงที่" ไม่ใช่สถานะรายวัน · ผู้ใช้ Train ML เมื่อ 2026-10-07 22:21 ไทย (ยังไม่ยืนยันว่ากด Save ML Config) → ค่าอาจเปลี่ยนชุดตั้งแต่แถว 10-07
- **`range_days` ว่างทุกแถว** (front อ่าน `pr.days` แต่ backend ส่ง `coverage_days`) · **`created_at` ของ snapshot = เวลากดครั้งแรกของวัน** ไม่อัปเดตตอนกดทับ · ไม่มี P ข้อใดใช้สองช่องนี้
- **SMR** เพิ่มเข้ากระดาน 10-06 (จึงเป็น 39 ตัว) ยัง `not_enough_data` และไม่มีกรอบ · ไม่นับย้อนหลัง
- ราคาระหว่างรอบ Save หลังตลาดปิดต่างกันไม่เกิน 0.08% → ใช้เป็นราคาปิดได้ · ไม่มีวันทำการขาด ไม่มีป้ายวันเสาร์/อาทิตย์

### นิยามที่ Claude ตีความ (ผู้ใช้ยังไม่ได้ยืนยัน · แก้ได้ก่อนมีผลเท่านั้น)
- ▲/▼ ทึบติดกันหลายวันของตัวเดียวกัน (เช่น VST, CEG, LITE 10-05 และ 10-06) = เหตุการณ์เดียว D0 คือวันแรก
- P6: เหตุการณ์ = วันแรกที่เข้า 🧱 (วันก่อนไม่ติด 🧱) แล้วแยกกลุ่มตาม `volume_level` ของวันนั้น

### ตัวนับ ณ ราคาปิด 2026-10-06 (เกณฑ์ 30 ต่อกลุ่ม · ยังสรุปไม่ได้ทุกข้อ)
| ข้อ | สะสม |
|---|---|
| P4 | 0 |
| P5 | extreme 3 (TSM 10-05, AVGO 10-06, LITE 10-06) |
| P6 | NORMAL 4 · HIGH 2 · LOW 2 |
| P7 | ▲ D0 16 (10-05: CEG, LITE, RXRX, SERV, TSM, VST · 10-06: ALAB, AMD, AVGO, COHR, CRWV, MRVL, NBIS, PL, RKLB, TSSI) · ▼ D0 2 (INTC, SNDK 10-06) · ยังต้องแบ่ง flip/ไม่ flip |
| P9 | กลุ่ม A = 0 (▲ D0 ที่ volume HIGH มี 2: RXRX, SERV · ประวัติกรอบยังไม่ครบ 3 ช่วง · กรอบค้าง 10-02 และ 10-06) |
| P8 | นับได้ 0/10 วัน (เริ่มนับราคาปิด 10-07) |
| P10 | ยังไม่นับ (จดคืน 2026-10-07 · เริ่มนับจาก snapshot ที่มีอยู่ได้ แต่ 10-06 กรอบค้าง) |
- ⚠️ ▲ D0 10 จาก 16 เกิดวันเดียว (10-06 ตลาดเฉลี่ย +1.7%) ใกล้เคียงเหตุการณ์ตลาดครั้งเดียว ไม่ใช่ 10 ครั้งอิสระ
- ข้อสังเกต (ไม่ใช่ผลทดสอบ): ▲ D0 ของ 10-05 ที่ volume HIGH (SERV, RXRX) ถอยกลับวันถัดมาทั้งคู่ ส่วนที่ไปต่อ (CEG, VST, LITE) เป็น NORMAL/LOW · n=6 วันเดียว

### แก้ index_front.html แล้ว (2026-10-07 คืน · ผู้ใช้สั่ง · **deploy แล้ว + รัน SQL แล้ว + ผู้ใช้ทดสอบครบ loop 2026-10-07 23:22 ไทย**)
1. **โหลดกรอบ 14D + ML config ใหม่ทุกครั้ง** ที่เปิดแท็บ 🌊 / กด 🔄 รีเฟรช ในแท็บ 🌊 / กด Refresh ที่ Dashboard — ฟังก์ชันใหม่ `reloadBackendConfigs()` เรียกจาก `loadTurningPointTab()` และ `load()` · ไม่ทับ ML config ที่ผู้ใช้ import ไฟล์เอง (`mlConfig !== baseMLConfig`) · **หลัง deploy ไม่ต้องปิดแท็บเปิดใหม่หลังทำงานฝั่ง backend อีก**
2. **บรรทัดสถานะใต้แถบปุ่มในแท็บ 🌊** (`renderConfigFreshnessLine()` + `checkRangeFreshness()`): ✓ เขียว = กรอบตามทันราคา · ⚠️ แดง = กรอบค้าง · ⏳ เหลือง = ตลาดยังไม่ปิด · และบรรทัดเวลา Train ML ล่าสุด (เหลืองถ้ายังไม่ได้ Train ของวันตลาดนั้น) · ข้อความหลังกด 💾 เตือนซ้ำถ้ากรอบค้าง **ไม่บล็อกการบันทึก** (กด 💾 ซ้ำเพื่อทับได้)
   - กฎกรอบค้าง ("วันตลาด" = เวลา New York − 4 ชม. กฎเดียวกับ `snap_date`): (ก) วันตลาดของเวลาส่งกรอบ < วันตลาดของราคา Save ล่าสุด (ข) วันตลาดเดียวกัน แต่ส่งกรอบก่อน 16:00 ET ขณะที่ราคาล่าสุด Save หลังปิด (ค) มีตัวที่ราคาอยู่นอกกรอบเกิน 0.2% (`RANGE_OUTSIDE_TOL`)
   - ทดสอบกับข้อมูลจริงแล้ว: 10-02 = ค้าง (ข) · 10-05 = ✓ · 10-06 = ค้าง (ก) · 10-07 ระหว่างวัน = ⏳ · Save Dashboard ซ้ำหลังส่ง 14D ไม่ทำให้เตือนผิด
3. **`range_days`** อ่าน `coverage_days` จาก backend แล้ว (จำนวนวันที่มีข้อมูลจริงในหน้าต่าง 14 วัน) · **คอลัมน์ใหม่ใน snapshot:** `updated_at` (เวลากด 💾 ล่าสุดของแถว) และ `range_generated_at` (เวลาที่ backend ส่งกรอบชุดที่ใช้ในแถวนั้น) — ถ้าตารางยังไม่มีคอลัมน์ โค้ดตัดคอลัมน์นั้นแล้วบันทึกต่อ (ขึ้นข้อความเตือน ไม่เสีย snapshot)
   ```sql
   alter table condiv_snapshots add column if not exists updated_at timestamptz;
   alter table condiv_snapshots add column if not exists range_generated_at timestamptz;
   notify pgrst, 'reload schema';
   ```
   เช็คผล: `select snap_date, count(*) n, max(updated_at) last_saved, max(range_generated_at) range_sent, count(range_days) has_range_days from condiv_snapshots group by snap_date order by snap_date desc limit 5;`
- `snapshot_tracker.py` อ่านสองคอลัมน์นี้แล้ว (ส่วนที่ 1) → บอกวันกรอบค้างได้โดยไม่ต้องมี `stock_signals`
- ⚠️ การแก้นี้ไม่แตะข้อมูลเดิมใน Supabase และไม่เปลี่ยนเกณฑ์ปุ่ม/เกณฑ์ P ข้อใด · backend ไม่ได้แก้

### ⚠️ แก้ความเข้าใจเรื่อง volume_level (ตรวจจากโค้ด 2026-10-08) — ไม่เปลี่ยนเกณฑ์ P ข้อใด
- front ดึงราคาเป็น **แท่ง 1 ชั่วโมง** (Twelve Data `interval=1h` และ fallback Yahoo `interval=1h`) → `volRatio` = **volume ของแท่งชั่วโมงล่าสุด ÷ ค่าเฉลี่ย 20 แท่งชั่วโมงก่อนหน้า** (ราว 3 วันทำการ) **ไม่ใช่ volume ทั้งวันเทียบค่าเฉลี่ย 20 วัน** อย่างที่เขียนในคำศัพท์ของ Predictions Log · HIGH ≥ 1.5 เท่า · LOW < 0.8 เท่า · 🚀 MOMENTUM ≥ 1.8 เท่า (ฐานเดียวกัน) · EMA20/EMA50/RSI ก็คิดจากแท่งชั่วโมงเช่นกัน
- **volume_level ใน snapshot (รอบ Save หลังปิด) = แรงซื้อขายของแท่งสุดท้ายก่อนปิด เทียบชั่วโมงทั่วไป** ไม่ใช่ปริมาณทั้งวัน · P4/P6/P9 ยังตรวจได้ตามเดิม (เกณฑ์ผูกกับช่อง volume_level ตามที่บันทึก) แต่ต้องตีความตามนิยามนี้
- **ช่วงชั่วโมงแรกหลังเปิด HIGH ขึ้นเยอะเป็นปกติ** (ชั่วโมงแรกเป็นช่วงซื้อขายหนาแน่นที่สุดของวัน) · จาก stock_signals รอบ Save ชั่วโมงแรกหลัง ~10:00 ET ของวันปกติ HIGH 12–23 จาก 38 ตัว (10-02: 21 · 10-06: 23 · 10-07: 22) · กลางวัน 10:30–15:30 ET เฉลี่ยไม่ถึง 1 ตัว · ช่วง 09:30–09:45 ET แท่งยังสั้น HIGH 0–2 ตัว → **ดู HIGH ระหว่างวันให้เทียบกับช่วงเวลาเดียวกันของวันอื่น** · ข้อความเดิมใน README ว่า "กดตอนตลาดเปิด ค่าจะต่ำกว่าจริง" ถูกเฉพาะช่วงแท่งแรกเพิ่งเริ่ม

### เพิ่มปุ่มกรองดู ⬆️ ทะลุ high / ⬇️ ทะลุ low ในตาราง ConDiv (2026-10-08 · ผู้ใช้ขอ)
- ใช้ดูระหว่างตลาดเปิด ก่อนส่ง 14D ชุดใหม่มาทับ (หลังส่ง 14D หลังราคาปิดแล้ว ปกติจะเหลือ 0 ตัว) · เงื่อนไข = `rangeBreak` ตัวเดียวกับป้าย ⬆️/⬇️ ในช่อง Range 14D · เรียงตัวที่เลยกรอบมากสุดก่อน
- อยู่ใน `CONDIV_VIEW_FILTERS` **แยกจาก `CONDIV_PRESETS` โดยตั้งใจ → ไม่ถูกบันทึกลง `presets` ของ snapshot** ไม่กระทบข้อมูลที่ใช้ตรวจ P · ฟังก์ชันกลาง `condivFilterDef(id)` หาได้ทั้งสองชุด
- ทดสอบกับข้อมูลจริงคืน 10-07 ระหว่างวัน (กรอบยังเป็นชุดก่อนหน้า): ทะลุ high 6 ตัว, ทะลุ low 10 ตัว · กรณีส่ง 14D ถูกจังหวะ: 0 และ 0


### อัปเดตรอบ 2026-10-10 (เช้าไทย · ข้อมูล snapshot 6 วัน 10-02 ถึง 10-09 · ปิดตลาดครบทุกวัน · ไม่มี provisional)
- **คุณภาพข้อมูล:** กรอบ 14D ของ 10-08 และ 10-09 ส่งหลัง Save ราคาปิดแล้ว (✓ ตรงกรอบหลังปิด 39/39 ทั้งสองวัน) · 10-07 ตรง 33/39 (ตัวที่ต่าง 6 ตัว: APLD, CRCL, EOSE, OKLO, QUBT, SNDK — high ที่บันทึกสูงกว่าที่คำนวณใหม่เล็กน้อย; ใช้ตามที่บันทึกตามที่ผู้ใช้ตัดสิน) · 10-06 ค้างตามเดิม · `updated_at`/`range_generated_at` เริ่มมีค่าตั้งแต่ 10-07 · `range_days` มีค่าตั้งแต่ 10-07 · Group RS เปลี่ยนทุกวันตั้งแต่ 10-07 · SMR ยังมีแค่ 4 วัน (ข้อมูลไม่พอ)
- **P4: ผ่านครบ 4 เงื่อนไข = 0/30** (ทุกวัน 10-05 ถึง 10-09 ไม่มีตัวผ่านครบ) · ผ่าน 3 จาก 4: 10-05 = 4 ตัว (SYM ขาด BullConv, DELL ขาด volHIGH, NVTS ขาด volHIGH, SERV ขาด dist≤-3) · 10-06 = 2 (SYM ขาด dist≤-3, EOSE ขาด volHIGH) · 10-07 = 0 · 10-08 = 3 (COHR ขาด BullConv, VST ขาด volHIGH, LITE ขาด BullConv) · 10-09 = 1 (SYM ขาด BullConv · ได้ bullish_divergence)
  - จำนวนตัวที่ผ่านทีละเงื่อนไข (10-05 → 10-09): dist≤-3 = 22, 19, 25, 37, 34 · BullConv = 11, 10, 4, 2, 3 · volHIGH = 3, 3, 2, 3, 4 · ΔRSI>0 = 13, 12, 7, 6, 6 → ตลาดลง Bull Conv หายเกือบหมด (11 → 3) ตัวคอขวดของ P4 ตอนนี้คือ **BullConv** ไม่ใช่ volume อย่างเดียว · เกณฑ์ P4 ไม่ถูกปรับ
- **P8 (นับราคาปิด 10-07 ถึง 10-20):** 3/10 วัน · ถึงเป้า 0 วัน · SNDK 1,581.82 (-7.2% จากฐาน, ห่างเป้า +13.8%) · STX 783.00 (-11.7%, ห่างเป้า +21.3%) · INTC 104.70 (-9.9%, ห่างเป้า +19.4%) · เหลือ 7 วัน
- **P1: ตัดสินแล้ว ผ่าน** (ดูตารางผลตรวจ) · **P7:** ▲ D0 20/30, ▼ D0 24/30 (▼ D0 19 จาก 24 เกิดวันเดียว 10-08 ที่ตลาดลงหนัก → ไม่ใช่เหตุการณ์อิสระ) · **P5:** extreme 3/30, hot 22/30, cool 42/30 · **P6:** NORMAL 5/30, HIGH 3/30, LOW 4/30 · **P9:** กลุ่ม ▲ D0 ที่ volume HIGH = 3 (HIMS, RXRX, SERV)
- **ภาพรวมตลาดช่วงนี้:** 🧱 ลดจาก 14–19 ตัว (10-02 ถึง 10-07) เหลือน้อยหลังตลาดลง (ตามเฟส ชนขอบบน 10-08 = 1, 10-09 = 2 · กราฟหน้า front ระหว่างวัน 10-09 เห็น 4) · ▼ทึบ 19 ตัวใน 10-08 และ 13 ตัวใน 10-09 · ผลของ P ที่ผูกกับ ▲/▼ ตอนนี้มาจากช่วงตลาดลงเป็นหลัก ให้ระวังตอนสรุป
### เพิ่มเส้น ⚪ ไม่ติดปุ่ม ในกราฟ (A) แท็บ 📸 Snapshot (2026-10-10 · ผู้ใช้ขอ)
- เส้นประสีเทา = จำนวนหุ้นที่ `presets` ว่างในวันนั้น (ไม่ติดปุ่มไหนเลย) · นับแยกจากเส้นสี ไม่ซ้ำกัน · ใช้แกนเดียวกับเส้นอื่น (แกนสูงขึ้นเป็นราว 36) · มีในคำอธิบายใต้กราฟ ตารางตัวเลข และบรรทัด "ล่าสุด"
- เป็นการคำนวณจากแถวเดิมตอนวาดกราฟ **ไม่เพิ่มคอลัมน์/ไม่บันทึกอะไรเพิ่ม** · ไม่แตะแถบรายตัว (B) และไม่กระทบเกณฑ์ P ข้อใด (`SNAP_SERIES` ใช้เฉพาะกราฟ A)
- ทดสอบกับ snapshot จริง 6 วัน ตรงกับนับด้วยสคริปต์: ไม่ติดปุ่ม 10-02 = 20, 10-05 = 20, 10-06 = 19, 10-07 = 24, 10-08 = 34, 10-09 = 29
- ตัวเลขปิดตลาดของ 10-09 (หลัง Save): 🔪 5, 🧱 5 (ค่าที่เห็นตอนเปิดตลาดคือ 3 และ 4 เป็นข้อมูลระหว่างวัน)

### แผงวิเคราะห์ในแท็บ 📸 Snapshot + เปลี่ยนวิธีติดตาม P (2026-10-10 · ผู้ใช้ตัดสินใจ)
- **แนวคิดของผู้ใช้:** กล่องรายละเอียดของช่อง "หุ้น × วัน" เป็น master → ดูว่าหุ้นตัวอื่นในวันเดียวกันที่การขยับระดับเดียวกัน (ลงน้อย/กลาง/มาก) เหมือน/ไม่เหมือนตัวที่เลือกกี่ตัวในแต่ละลักษณะ · ไม่ต้องตั้ง P ล่วงหน้าเพื่อนับความถี่อีก · มุมมองของผู้ใช้: ราคาขยับตามแรงขับของเหตุการณ์แล้วปรับตัวเมื่อเหตุการณ์ผ่านไป ไม่มีจุดสมดุลถาวร
- **วิธีใช้:** แตะช่องในแถบรายตัว (หัวข้อ 2) → เปิดแผงเต็มจอ (ปุ่ม ✕ ปิด หรือแตะนอกแผง) · แผงมี 7 ส่วน: (1) กลุ่มของวัน = แบ่งหุ้นของวันนั้นเป็น 3 ส่วนเท่าๆ กันตามอันดับการขยับจาก snapshot วันก่อนหน้า (อ่อนสุด/กลาง/แข็งสุด) แสดงช่วง % ของแต่ละกลุ่ม · (2) ตารางเหมือน/ไม่เหมือนในกลุ่ม ต่อลักษณะ: สถานะ ConDiv, Volume, ขอบกรอบ (🧱 / ⬇ก้นกรอบ = ปุ่ม 🔪🔴🟡 / ไม่ติด), ▲/▼ ทะลุกรอบวันก่อน, Heat, ทิศ ΔRSI, ตำแหน่งในกรอบ (บน ≥ 67 / ล่าง ≤ 33) + คอลัมน์ "เหมือนทั้งกระดาน" · (3) กราฟแท่งเหมือน/ไม่เหมือน + จุดกระจายทั้งกระดาน (ขยับ % × ตำแหน่งในกรอบ) · (4) ประวัติทุกวันของหุ้นตัวนั้น · (5) ผลย้อนหลัง: เหตุการณ์ที่ลักษณะตรงกับที่ติ๊กในข้อ 2 (ค่าเริ่มต้น: กลุ่มการขยับ + สถานะ + volume, นับเฉพาะวันแรกที่เข้า) ต่อมา +1/+3/+5 วันเทียบตลาด เทียบกับฐานทุกตัวทุกวัน พร้อมจำนวนวันที่ต่างกัน · (6) P4 · (7) ปุ่ม 📋 คัดลอก / ⬇ ดาวน์โหลด CSV ของทั้งกระดานวันนั้น (ทุกลักษณะ + เหมือน/ไม่เหมือนตัวที่เลือก + ผลตอบแทนปลายทาง)
- **แถวระหว่างวัน** (`updated_at` ก่อน 16:00 ET ของวันตลาดนั้น) ติดป้าย ⏳ · โชว์ในข้อ 1–4 ได้ แต่**ไม่นับ**เป็นเหตุการณ์/ปลายทางในข้อ 5–6 · volume ระหว่างวันเทียบกับตอนปิดไม่ได้
- **ข้อ 6 P4 (เกณฑ์ล็อกเดิมไม่เปลี่ยน):** แสดงเงื่อนไขทั้ง 4 ของช่องที่เลือก · ผ่านครบ/3 จาก 4 (พร้อมเงื่อนไขที่ขาด) ของทั้งกระดานวันนั้น · สะสมเหตุการณ์ n/30 (วันแรกที่เข้า, ตลาดปิดแล้ว) · ผลเกินตลาด +1/+3/+5 วัน เทียบกลุ่มไม่ผ่านวันเดียวกัน + หน่วยความกว้างกรอบ · ตัดสินผ่าน/ไม่ผ่านเมื่อ n ≥ 30 ตามกฎเดิมเท่านั้น (ตอนนี้ n = 0)
- **ข้อมูลที่โหลดเพิ่ม:** แท็บ Snapshot ดึงคอลัมน์ `rsi_delta, heat_flag, group_rs, ml_score, updated_at` เพิ่ม · ถ้าตารางไม่มีบางคอลัมน์ โค้ดลดคอลัมน์ลงทีละขั้น (ไม่เสียข้อมูล ไม่ต้องรัน SQL) · ไม่เขียนอะไรลงฐานข้อมูล
- **พฤติกรรมที่เปลี่ยน:** แตะช่องจากเดิมที่เด้งกล่องข้อความ → เปิดแผง (แผงมีกล่องข้อความเดิมอยู่ด้านบน) · ชี้เมาส์ที่ช่องยังเห็นข้อความเดิม
- **ทดสอบแล้ว (Playwright + เทียบกับสคริปต์ pandas):** ค่าขยับ/กลุ่ม/จำนวนเงื่อนไข P4 ตรง 232/232 แถว · จำนวนเหตุการณ์ที่จับคู่และค่า +1/+3/+5 วันตรงในตัวอย่าง 3 ช่อง · เปิดแผงได้ทั้ง 232 ช่อง รวมวันแรกและ SMR · ไม่มี pageerror
- **สถานะ P ตามที่ผู้ใช้ตัดสิน:** ยกเลิกการติดตาม P2, P3, P5, P6, P7, P9, P10 (เกณฑ์และผลที่จดไว้ยังอยู่ในไฟล์เป็นประวัติ ไม่ลบ · ข้อมูลยังเก็บเหมือนเดิม) · P1 ตัดสินแล้ว (ผ่าน) · **P4 ติดตามต่อ ผ่านแผงข้อ 6** · **P8 หยุดติดตามแล้ว (ผู้ใช้ตัดสิน 2026-10-10 12:40 ไทย เพราะเห็นด้วยกับแนวคิดใหม่)** — ผลที่นับได้ ณ วันหยุด: 3/10 วัน ยังไม่มีตัวถึงเป้า (SNDK 1,581.82 · STX 783.00 · INTC 104.70 ปิด 10-09) บันทึกไว้เป็นประวัติ ไม่ใช่ผลสรุป · ร่าง P11–P12 ที่เสนอไม่ได้จดและไม่ใช้ (ml_score เป็นค่าแบบแกนที่อ่านเข้าหา center และต้องดูร่วมกับ condiv ตามที่ผู้ใช้อธิบาย จึงไม่เหมาะวัดด้วยสหสัมพันธ์อันดับ)
- ข้อควรระวังตอนอ่านแผง: กลุ่มละประมาณ 13 ตัว ตัวเลขเล็กมาก · ตลาดลงหนักช่วง 10-08 ถึง 10-09 ผลย้อนหลังสะท้อนช่วงนี้ · เหตุการณ์จากวันเดียวกันไม่ใช่เหตุการณ์อิสระ (ดูคอลัมน์ "กี่วันต่างกัน")

- **สถานะ P สุดท้าย (2026-10-10):** ติดตามอยู่ข้อเดียวคือ **P4** (ผ่านแผงข้อ 6 ในแท็บ Snapshot) · P1 ตัดสินแล้ว (ผ่าน) · ที่เหลือทั้งหมดรวม P8 หยุด/ยกเลิก เก็บประวัติไว้ในไฟล์ · ข้อใหม่ถ้ามีให้ใช้เลข P11 เป็นต้นไป

### ใส่ชื่อหุ้นในกราฟกระจายของแผงวิเคราะห์ (2026-10-10 · ผู้ใช้ขอ)
- กราฟจุดกระจาย (ข้อ 3 ของแผง) แสดงชื่อหุ้นข้างจุด · จัดตำแหน่งแบบหลบกัน (ลำดับ: ตัวที่เลือก → กลุ่มเดียวกัน → ตัวอื่น) · ที่แน่นมีเส้นโยงจากจุดถึงชื่อ · ชื่อที่หาที่ว่างไม่ได้จะไม่แสดง (ประมาณ 1 ใน 5 ในวันที่จุดกองกันแถวก้นกรอบ) แต่ตัวที่เลือกมีชื่อเสมอ
- ปุ่มเลือกชื่อ: ทั้งหมด / เฉพาะกลุ่ม / ซ่อน · **แตะจุดหรือชื่อ = เปิดแผงของหุ้นตัวนั้นของวันเดียวกัน** (กล่องรายละเอียดด้านบนสร้างจากข้อมูลแถว จึงไม่มีบรรทัดอธิบาย ▲/▼ แบบยาวของช่องในแถบ)
- ทดสอบกับ snapshot จริง: ชื่อไม่ทับกันและไม่ล้นกรอบทุกวันที่ลอง (ชื่อแสดง 30 ถึง 38 จาก 38 ถึง 39 ตัว) · การทดสอบเดิมทั้งหมดผ่านซ้ำ

### ปุ่ม 📈 ขึ้นวันนี้ / 📉 ลงวันนี้ ในตาราง ConDiv (2026-10-10 · ผู้ใช้ขอ)
- ปุ่มกรองดูอย่างเดียว (อยู่ใน `CONDIV_VIEW_FILTERS` ไม่อยู่ใน `CONDIV_PRESETS`) → **ไม่ถูกบันทึกลง `presets` ของ snapshot** และไม่สร้าง P ใหม่
- คอลัมน์ใหม่ **% วันนี้** = ราคา Save ล่าสุดของวันตลาดสหรัฐล่าสุด เทียบราคา Save สุดท้ายของวันตลาดก่อนหน้า · คำนวณจากแถวดิบจัดกลุ่มตาม `usMarketDay(created_at)` (ไม่ใช้ `daily` ที่ dedupe ตามวัน UTC เพราะอาจทำแถวปิดตลาดของเมื่อวานหาย) · ⏳ = ระหว่างวัน ตลาดยังไม่ปิด · หุ้นที่ไม่มีแถวในวันตลาดล่าสุด = "—" และไม่ถูกนับ
- เมื่อกดปุ่มจะมีกล่องสรุป (พับได้) เทียบ "กลุ่มที่กรอง" กับ "ที่เหลือ" ใน 12 เหตุการณ์ (Bull Conv, Bear Div, Bear Conv, Bull Div, ΔRSI>0, Volume HIGH/LOW, ก้นกรอบ, 🧱, ทะลุ high/low 14D, Group RS≥0) เป็น n/N (%) และส่วนต่างเป็นจุด % · นับอย่างเดียว ส่วนใหญ่เป็นผลตามกลไกราคา ไม่ใช่สัญญาณ
- ทดสอบกับ stock_signals จริง (วันตลาด 10-09): % วันนี้ตรง pandas 39/39 ตัว (ต่างกัน 0) · ขึ้น 18 / ลง 20 ตรงกับปุ่ม · snapshot ไม่เก็บตัวกรองนี้ · ไม่มี pageerror · ไม่ต้องรัน SQL
- เพิ่ม 2 แถวในกล่องเทียบกลุ่ม (รวมเป็น 14 เหตุการณ์): **🎯 P4 ผ่านครบ 4 ข้อ** และ **ผ่าน 3 ใน 4** ของวันนั้น (เกณฑ์ล็อกเดิม dist_high ≤ −3 + Bull Conv + Volume HIGH + ΔRSI>0) · นับความถี่เท่านั้น ไม่แตะส่วนที่ 6 ของแผงและไม่แก้เกณฑ์ P4

### ปุ่มกรองความกว้างกรอบ 14D: ↔️ กรอบแคบ / ▭ กรอบปกติ / ↕️ กรอบกว้างเกิน (2026-10-11 · ผู้ใช้ขอ)
- ความกว้าง = high 14D สูงกว่า low กี่ % (`rangeWidth`) · แสดงเป็นบรรทัด "↔ กว้าง x%" ในช่อง Range 14D (ส้ม = กว้างเกิน, ม่วง = แคบ)
- **เกณฑ์ล็อก (ห้ามปรับหลังเห็นผล):** แคบ <7% · ปกติ 7–23% · กว้างเกิน >23% — มาจากชุดหุ้นของผู้ใช้ 6 วัน (10-02..10-09): ค่ากลาง ~14%, เปอร์เซ็นไทล์ 10/90 ≈ 7.4/22.8 · วัน 10-09: แคบ 2 / ปกติ 32 / กว้างเกิน 5 (ASTS, EOSE, LITE, NVTS, RXRX) · EOSE 34.8% กว้างสุด
- กรอบกว้างส่วนหนึ่งเกิดจากราคาลงหนักโดย high เก่ายังค้าง → ส่วนหนึ่งเป็นกลไกราคาเอง
- ดูอย่างเดียว ไม่บันทึกลง `presets` · กล่องเทียบกลุ่มของ 📈/📉 มีแถวใหม่ "กรอบแคบ/กรอบกว้างเกิน" (รวม 16 เหตุการณ์) · ทดสอบกลุ่มตรงการคำนวณ pandas ครบ ไม่มี pageerror · ไม่ต้องรัน SQL

### ไอคอนขึ้น/ลงต่อเนื่องหน้าชื่อหุ้นในแท็บ Snapshot (2026-10-13 · ผู้ใช้ขอ)
- แถบรายตัว (ข้อ 2) มี `▲n` (เขียว) / `▼n` (แดง) หน้าชื่อหุ้น = ราคาปิดขึ้น/ลงติดกัน n วัน นับถึงวันปิดล่าสุดของทั้งชุด · แสดงเมื่อ **n ≥ 4** (เกณฑ์ล็อก = 4 การเปลี่ยนแปลงติดกัน ต้องมี snapshot ปิดแล้ว 5 วัน) · แสดงความยาวสายจริง (▲5, ▼6)
- ขาดสายเมื่อ: ราคาเท่าเดิมเป๊ะ (0.00%) · snapshot วันนั้นขาด/ไม่มีราคา · แถวระหว่างวัน ⏳ (ไม่นับ ไม่ทำให้ไอคอนกระพริบ) · ใช้ราคาล้วนไม่เทียบตลาด · ชี้ที่ไอคอนเห็น % รายวัน
- มีบรรทัดนับเหนือแถบ: "ต่อเนื่อง ≥4 วัน: ▲ x ตัว · ▼ y ตัว จาก N ตัว" (นับทุกตัว รวมตัวที่ซ่อนอยู่เพราะไม่เคยติดปุ่ม · แจ้งจำนวนที่ซ่อน) · ใช้แยกว่าตัวไหนลงเอง หรือทั้งตลาดลง
- ข้อมูล 6 วัน (10-02..10-09): ปิด 10-09 ▲1 / ▼8 (PLTR ▲5; SKHY ▼5; TSM, EOSE ▼4 ฯลฯ) · ถ้าใช้ 5 วันจะเหลือ 0–1 ตัวเกือบทุกวัน
- ดูอย่างเดียว ไม่บันทึกอะไร ไม่ใช่สัญญาณ · ทดสอบ 4 สถานการณ์ (ปกติ, มีแถวระหว่างวัน, snapshot ขาดกลางสาย, ราคาเท่าเดิม) ตรงอ้างอิงทุกกรณี · การทดสอบแผงวิเคราะห์เดิมผ่านซ้ำ · ไม่ต้องรัน SQL
- **ปรับเป็น 2 ระดับ (2026-10-13 · ผู้ใช้เลือกเริ่มที่ 3 วัน):** `▲3/▼3` สีจาง ตัวเล็ก = กำลังก่อตัว (เห็นรอยต่อของทิศทาง) · `▲4+/▼4+` ตัวหนา = ติดแล้ว (4 วัน ≈ ประเมิน 1 สัปดาห์ ตลาดมี 5 วันทำการ) · บรรทัดนับแยกสองระดับ · เกณฑ์ 3/4 ล็อกจากเหตุผลของผู้ใช้ ไม่ปรับตามตัวเลขที่เห็น
- ปิด 10-09: ≥4 วัน ▲1 / ▼8 · 3 วันพอดี ▲0 / ▼8 (รวมไอคอน 17 ตัว) · ทดสอบ 4 สถานการณ์ตรงอ้างอิงทุกกรณี (ค่าเดิม SERV ถูกตัดสายในกรณี snapshot ขาด/ราคาเท่าเดิม)
- หมายเหตุ: ตัวที่ขึ้น/ลงครบ 3 วันแล้ววันถัดไปกลับทิศ ไอคอนจะหาย ไม่มีที่เก็บว่าเคยมีสายมาก่อน

### ปุ่ม ↑ อีก ≥20% ถึง high / ↓ อีก ≥20% ถึง low ในตาราง ConDiv (2026-10-13 · ผู้ใช้ขอ)
- ใช้ตัวเลขเดียวกับบรรทัด "↑ อีก +x% ถึง high" / "↓ อีก -x% ถึง low" ในช่อง Range 14D (ฐาน = ราคาปัจจุบัน): ปุ่ม high = (high − ราคา)/ราคา ≥ 20% · ปุ่ม low = (low − ราคา)/ราคา ≤ −20% · เรียงไกลสุดก่อน
- เกณฑ์ 20% ตามที่ผู้ใช้กำหนด · ดูอย่างเดียว ไม่บันทึกลง `presets` · ไม่ต้องรัน SQL
- ทดสอบกับราคาปิด 10-09 + กรอบ 14D ของ snapshot: ↑ ≥20% ถึง high = 6 ตัว (ASTS, EOSE, INTC, NVTS, QUBT, STX) · ↓ ≥20% ถึง low = 0 ตัว (ข้อความ "ไม่มีตัว…" ขึ้นแทนตาราง) · ตรงการคำนวณแยก ไม่มี pageerror

### เติม % สะสมข้างไอคอนขึ้น/ลงต่อเนื่อง (2026-10-16 · ผู้ใช้ขอ)
- ไอคอนเป็น `▲5 +10.8%` / `▼3 -6.5%` — % = **สะสมตลอดสาย**: ราคาปิดล่าสุด เทียบราคาปิดก่อนวันแรกของสาย (ไม่ใช่ผลรวมของ % รายวัน) · ชี้ที่ไอคอนยังเห็น % รายวันและยอดสะสม
- ช่องไอคอนกว้างคงที่ ชื่อหุ้นจึงเรียงตรงกันทุกแถว · เกณฑ์ 3/4 วันเดิม ไม่เปลี่ยน · ดูอย่างเดียว ไม่บันทึก
- ทดสอบ 4 สถานการณ์เดิม: ไอคอน + % ตรงอ้างอิงทุกตัว (เช่น PLTR ▲5 +10.8%) · การทดสอบแผงวิเคราะห์เดิมผ่านซ้ำ · ไม่ต้องรัน SQL

### แก้: สายขึ้น/ลงต่อเนื่องถูกตัดที่เสาร์-อาทิตย์ (2026-10-16 · เจอจากรูปจริง)
- ปัญหา: snapshot ที่กด 💾 วันเสาร์/อาทิตย์ (10-10, 10-11) ราคาซ้ำกับปิดศุกร์ → ถูกนับเป็น "ราคาเท่าเดิม" ทำให้สายที่ข้ามสุดสัปดาห์ขาด (เช่น TSSI ลงจริง 7 วันซื้อขายแต่ไอคอนขึ้น ▼4)
- แก้: วันที่ ≥90% ของหุ้น (อย่างน้อย 5 ตัวที่มีราคาปิดทั้งสองวัน) ราคาเท่าวันก่อนเป๊ะ ถือเป็นวันไม่ซื้อขาย → ข้ามไปเมื่อนับสาย (หุ้นรายตัวที่ราคาเท่าเดิมในวันซื้อขายยังขาดสายตามเดิม) · ช่องตารางยังแสดงทุกวันตามเดิม
- ทดสอบ: ข้อมูล 10-09 + เพิ่มวันเสาร์/อาทิตย์ซ้ำราคา + 2 วันซื้อขายใหม่ ได้ผลเท่ากับกรณีไม่มีแถวเสาร์/อาทิตย์ (20/20 ตัว ตรง) · 4 สถานการณ์เดิมผ่านซ้ำ
- ความหมายของเลข n: ▼4 = ลงติดกัน 4 วันซื้อขาย (ต้องมีราคาปิด 5 วัน) · แสดงตั้งแต่ 3 (จาง) และ ≥4 (หนา)

### % เปลี่ยนจากวันก่อนหน้าในทุกช่องของแถบรายตัว (2026-10-16 · ผู้ใช้ขอ)
- แต่ละช่อง (หุ้น × วัน) มีบรรทัดเล็กใต้ราคา = % ขึ้น(+)/ลง(−) จากวันซื้อขายก่อนหน้า (เช่น 3.10 / -4.9%) · เขียว/แดงตามทิศ · ⏳ = ระหว่างวัน (ยังไม่ปิด) · ชี้ที่ช่องเห็น % ทศนิยม 2 ตำแหน่งพร้อมราคาทั้งสองวัน
- เทียบกับ snapshot ที่ติดกัน โดยข้ามเสาร์-อาทิตย์/วันหยุดที่ราคาซ้ำทั้งชุด (ใช้กฎเดียวกับไอคอนสาย) → วันไม่ซื้อขายไม่แสดง % · วันแรกที่มีข้อมูลและวันที่ snapshot ก่อนหน้าขาดจะไม่มี %
- ช่องสูงขึ้นจาก 30 เป็น 42px · ดูอย่างเดียว ไม่บันทึกอะไร · ทดสอบ % ตรงอ้างอิงทุกช่อง (276 ช่องกรณีปกติ, 399 ช่องกรณีมีเสาร์-อาทิตย์) · การทดสอบเดิมผ่านซ้ำ · ไม่ต้องรัน SQL

### แก้ซ้ำ: ตรวจวันไม่ซื้อขายให้ทนข้อมูลจริง (2026-10-16 · เจอจากรูปจริงอีกครั้ง)
- ปัญหา: snapshot วันเสาร์ (10-10) ราคาต่างจากปิดศุกร์เล็กน้อยในบางตัว (เช่น SYM 42.63→42.62, EOSE 2.53→2.52) กฎ "ซ้ำเป๊ะ ≥90%" จึงไม่จับวันเสาร์ → ช่องเสาร์-อาทิตย์โชว์ 0.0% และสายที่ข้ามสุดสัปดาห์ยังถูกตัด (เช่น TSSI ลงจริง 7 วันซื้อขายแต่ไอคอน ▼4)
- แก้: **วันเสาร์/อาทิตย์ถือเป็นวันไม่ซื้อขายเสมอ** (snap_date = วันตลาดสหรัฐ) · วันหยุดตลาดกลางสัปดาห์ใช้เกณฑ์ ≥80% ของหุ้นขยับ <0.5% · เทียบ % และนับสายข้ามวันพวกนี้ (วันจันทร์เทียบกับศุกร์)
- ทดสอบ: เสาร์ราคาเพี้ยนเล็กน้อย 40% ของตัว อาทิตย์ = เสาร์ → ผลเท่ากับกรณีไม่มีแถวเสาร์-อาทิตย์ (20/20 ตัว, % ตรงทุกช่อง) · 5 สถานการณ์ก่อนหน้าผ่านซ้ำ

### ซ่อนคอลัมน์เสาร์-อาทิตย์ในแถบรายตัว (2026-10-16 · ผู้ใช้ขอ)
- แถบรายตัว (ข้อ 2) ไม่แสดงคอลัมน์วันเสาร์/อาทิตย์ · ข้อมูลของวันนั้นยังอยู่ใน Supabase และยังใช้คำนวณเหมือนเดิม (ไอคอนสาย, % เทียบวันก่อนหน้า ข้ามวันเหล่านี้อยู่แล้ว)
- ไม่กระทบกราฟเส้น/ตารางจำนวนปุ่มของข้อ 1 (ยังแสดงวันเสาร์-อาทิตย์สีเหลืองตามเดิม) และแผงวิเคราะห์
- ทดสอบ: หัวตารางไม่มี 10-10/10-11 · % ในช่องตรงอ้างอิงทุกช่อง (กรณีเสาร์ราคาเพี้ยนเล็กน้อยด้วย) · ไม่มี pageerror
- (เพิ่มเติม 2026-10-16) ซ่อนวันเสาร์-อาทิตย์ในกราฟเส้นและตารางตัวเลขของข้อ 1 ด้วย ให้เหมือนแถบรายตัว · "ล่าสุด"/"เทียบวันก่อน" นับจากวันซื้อขายล่าสุด · ถ้ามีแต่วันเสาร์-อาทิตย์จะแสดงตามจริง · กล่องเตือนวันที่ตรงเสาร์/อาทิตย์ยังคงอยู่ตามเดิม · ทดสอบกราฟ/ตาราง/แผงเดิมผ่านซ้ำ

### สรุปขึ้น/ลงที่หัวคอลัมน์ของแถบรายตัว (2026-10-16 · ผู้ใช้ขอ)
- ใต้วันที่ของแต่ละคอลัมน์มี 3 บรรทัด: `▲n` (กี่ตัวขึ้น) · `▼n` (กี่ตัวลง) · ค่าเฉลี่ยตลาด % (เฉลี่ยเท่ากันทุกตัว) เทียบวันซื้อขายก่อนหน้า · ชี้เห็นรายละเอียด (จำนวนทั้งหมด, เท่าเดิม, วันที่เทียบ)
- นับทุกตัวที่มีราคาทั้งสองวัน ไม่ขึ้นกับการกรองแถบ · คอลัมน์แรกไม่มีสรุป (ไม่มีวันก่อนหน้า) · ⏳ = มีแถวระหว่างวัน · ตัวเลขวัน 10-09 (▲18 ▼20) ตรงกับปุ่ม 📈/📉 ใน ConDiv
- ทดสอบ: ตรงอ้างอิงทุกคอลัมน์ ทั้งกรณีปกติและกรณีมีเสาร์-อาทิตย์ · ทดสอบเดิมผ่านซ้ำ · ไม่ต้องรัน SQL

---

## 📐 Snapshot: แถว Divergence Trend ต่อท้ายตารางใต้กราฟ 1 (2026-10-16)

**ที่เพิ่ม:** ตารางตัวเลขใต้กราฟ "จำนวนตัวที่ติดแต่ละปุ่ม" ต่อจากแถว ⚪ ไม่ติดปุ่ม มีเส้นคั่นและ 3 แถวใหม่
- 📐 **Div %** = สัดส่วนหุ้นที่ RSI≤35 และมี bullish divergence (สูตรเดียวกับแท็บจุดเปลี่ยนรอบ) · ชี้เมาส์ดูจำนวนตัว
- 🐂 **Bull** / 🐻 **Bear** = จำนวนหุ้น trend UP / DOWN
- คอลัมน์ "เทียบวันก่อน" มีลูกศร (Bear เพิ่ม = สีแดง)
- ขีด – = วันนั้นไม่มีข้อมูลใน stock_signals

**จับคู่วัน:** ตาราง Snapshot ใช้ "วันตลาดสหรัฐ" แต่ Div ในแท็บจุดเปลี่ยนรอบใช้ signal_date (วัน UTC) ซึ่งบางช่วงต่างกัน 1 วัน (เช่น เช้าไทยวันศุกร์ = ตลาดสหรัฐวันพฤหัส) จึงเพิ่ม `usDay` ใน `computeDivergenceHistoryLive` (คำนวณจาก created_at ล่าสุดของวันนั้น) แล้วจับคู่ด้วย usDay · แท็บจุดเปลี่ยนรอบยังแสดงเหมือนเดิม
- ตัวเลข Div ของวันเดียวกันอาจอยู่คนละคอลัมน์กับป้ายวันในแท็บจุดเปลี่ยนรอบ — นี่เป็นเรื่องปกติ

**หมายเหตุ:** ไม่ต้องรัน SQL · ไม่เขียนข้อมูลเพิ่ม · คำนวณสดจาก stock_signals ทุกครั้งที่โหลดแท็บ Snapshot · Div เป็นสัญญาณเตือนล่วงหน้า ไม่ใช่ตัวยืนยันตลาด

---

## 👆 Snapshot: แตะไอคอน ▲/▼ ข้างชื่อหุ้นเพื่อดูป้ายรายวัน (แท็บเล็ต) (2026-10-19)

**ปัญหา:** ป้ายของไอคอนต่อเนื่อง (▲5 -11.0%) เป็น title (hover) → แท็บเล็ตไม่มี hover จึงไม่เห็น
**แก้:** แตะไอคอน → มีกล่องป้ายลอยขึ้น (ข้อความเดิม: ขึ้น/ลงต่อเนื่องกี่วัน ถึงวันไหน สะสมกี่ % + % รายวัน)
- แตะที่ไหนก็ได้ / เลื่อนหน้า / ครบ 8 วินาที = ป้ายปิด · แตะไอคอนเดิมซ้ำ = ปิด
- ป้ายอยู่ในจอเสมอ (ชนขอบล่าง → ขึ้นไปอยู่เหนือไอคอน)
- คอมยังเห็น hover (title) เหมือนเดิม · ไม่กระทบการแตะช่องราคา (เปิดแผงรายละเอียด)
- ไม่ต้องรัน SQL

---

## 2️⃣ Snapshot: เริ่มนับขึ้น/ลงต่อเนื่องที่ 2 วัน (2026-10-21)

- `STREAK_MIN` 3 → **2** · `STREAK_STRONG` ยังเป็น **4**
- 2 ระดับใหม่: **2–3 วัน = กำลังก่อตัว (ตัวจาง)** · **≥4 วัน = ติดแล้ว (ตัวหนา)**
- บรรทัดสรุปด้านบนแถบเปลี่ยนเป็น "กำลังก่อตัว 2–3 วัน: ▲ a · ▼ b" (เดิมนับเฉพาะ 3 วัน)
- กฎเดิมไม่เปลี่ยน: นับเฉพาะราคาปิดที่ปิดตลาดแล้ว · ราคาเท่าเดิมเป๊ะ/snapshot ขาด/แถวระหว่างวัน = ขาดสาย · ข้ามเสาร์-อาทิตย์/วันหยุด · % สะสมคิดจากราคาปิดล่าสุดเทียบก่อนวันแรกของสาย · แตะ/ชี้ที่ไอคอนเห็น % รายวัน
- ข้อควรระวัง: 2 วันเป็นสัญญาณที่เกิดบ่อยและทับกับสัญญาณรบกวนมากกว่า (ตลาดวันที่ ▼ เกือบทั้งตลาดจะมีไอคอนเกือบทุกตัว) ใช้ดูภาพรวมการเริ่มกลับตัวร่วมกับหัวคอลัมน์ ▲▼ มากกว่าดูรายตัว
- ไม่ต้องรัน SQL

---

## 📤 แท็บใหม่ "ส่งออก" — รวมข้อมูล 14 วันให้ Claude (2026-10-24)

**ที่มา:** ใช้ส่งข้อมูลให้ Claude วิเคราะห์ง่ายบนแท็บเล็ต ไม่ต้องไปส่งออก CSV 2 ไฟล์จาก Supabase
**ใช้:** แท็บ 📤 ส่งออก → กด "⬇️ ดึงข้อมูลและสร้างไฟล์" → "💾 ดาวน์โหลด" หรือ "📲 แชร์ไฟล์" → แนบไฟล์ `signal_matrix_14d_YYYY-MM-DD.json` ในแชท

**ในไฟล์ (JSON ไฟล์เดียว ~170 KB สำหรับ 40 ตัว):**
- `meta` — เวลาสร้าง, รายการวันซื้อขาย, หมายเหตุวิธีอ่าน
- `market` — สรุปรายวัน: จำนวนตัวที่ขึ้น/ลง/เท่าเดิม + ค่าเฉลี่ย % (เฉพาะแถวที่ปิดตลาดแล้ว)
- `symbols[SYM]` — `group`, `latest_signal` (trend, EMA20/50, smart_rank, composite, group_slope จาก stock_signals ล่าสุด) และ `days[]` ทุกวัน: ราคา, `day_pct`, RSI, `rsi_delta`, state, presets, dist_high, range_pct, range_high/low, range_break, volume_level, heat_flag, group_rs, ml_score, `provisional`

**กฎ:**
- 14 วันซื้อขายล่าสุดที่มี snapshot (ไม่รวมเสาร์-อาทิตย์) · วันที่ไม่ได้กด 💾 จะไม่มีแถว
- `day_pct` เทียบราคาวันซื้อขายก่อนหน้าในไฟล์ · `provisional=true` = แถวระหว่างวัน (ปริมาณ/RSI อ่านไม่ได้)
- อ่านอย่างเดียว ไม่เขียนกลับ Supabase · ไม่ต้องรัน SQL
- ปุ่มแชร์ใช้ได้ถ้าเบราว์เซอร์รองรับ ไม่งั้นจะดาวน์โหลดแทน

---

## 🎯 แท็บ ส่งออก: อัปโหลดไฟล์ + ผลคัดเลือก 3 ตัวในแอป (2026-10-24)

- ปุ่ม **📂 อัปโหลดไฟล์ JSON** (ไฟล์ที่ส่งออกจากแท็บนี้) → แสดงผลคัดเลือกทันที · หลังกด "ดึงข้อมูลและสร้างไฟล์" ก็แสดงให้อัตโนมัติ
- **กติกาให้คะแนน 8 ข้อ** จากวันปิดล่าสุด (ไม่นับแถว `provisional`): สถานะ bullish · ΔRSI>0 · ต่ำกว่า high 14D ≥15% · RSI≤30 · ก้นกรอบ (range_pct ≤10) · ปริมาณ HIGH วันปิดล่าสุด · Group RS≥0 · ยืนกว่าตลาด 5 วัน (ผลรวม day_pct − เฉลี่ยตลาด ≥0)
- **เลือก 3 ตัว:** คะแนนสูงสุด · เท่ากันให้ตัวที่ต่ำกว่า high มากกว่าก่อน · ตัวละ 1 กลุ่ม · แสดงรายชื่อตัวที่คะแนนเท่ากันแต่ไม่ได้เลือก
- ตารางคะแนนทุกตัว + เงื่อนไขที่ผ่าน · ตัวที่มีวันปิดน้อยกว่า 8 วัน (เช่นหุ้นเพิ่งเพิ่ม) จะถูกข้ามและแจ้ง
- ป้องกันชื่อหุ้น/กลุ่มจากไฟล์ที่แปลกปลอม (escape HTML) · ไฟล์ผิดรูปแบบแจ้งเตือน
- เป็นการประมาณจากสถานะ ไม่ใช่การทำนาย · ไม่เขียนข้อมูลกลับ Supabase · ไม่ต้องรัน SQL

**ผลกับไฟล์ 10-23 (วันปิดล่าสุด 10-22):** INTC 7/8 · NVTS 6/8 · SNDK 5/8 (เสมอ 5 คะแนนกับ MRVL, MU, STX, ONDS, QUBT, VST)
**แก้ไข:** ตอนคำนวณมือครั้งแรกในแชท ค่า 0 (เช่น range_pct = 0 = อยู่ต่ำสุดของกรอบ) ถูกนับเป็นค่าว่าง ทำให้คะแนนบางตัวต่ำเกินจริง (INTC 6→7, SNDK 4→5 ฯลฯ) ตัวที่เลือกด้วยมือเดิมจึงเป็น INTC/NVTS/ONDS ส่วนผลในแอปที่ถูกต้องคือ INTC/NVTS/SNDK

---

## 🐻🐂↔️ ผลคัดเลือก 3 โหมด (แท็บ ส่งออก) (2026-10-24)

ปุ่มเลือกโหมดอยู่เหนือผลคัดเลือก · โหมดเริ่มต้น = **⭐ ที่ระบบแนะนำ** จากค่าเฉลี่ยตลาดรวมของ 5 วันปิดล่าสุดในไฟล์ (≤ −3% = หมี · ≥ +3% = กระทิง · อื่นๆ = ไซด์เวย์) แต่เลือกเองได้เสมอ · ทุกโหมดใช้แถวที่ปิดตลาดแล้วเท่านั้น, คะแนน 8 ข้อ, 1 กลุ่มต่อ 1 ตัว

| โหมด | หาอะไร | 8 เกณฑ์ | เสมอกัน |
|---|---|---|---|
| 🐻 หมี | ลงลึกแล้วเริ่มหันขึ้น (เด้งก้นกรอบ) | bullish · ΔRSI>0 · ต่ำกว่า high 14D ≥15% · RSI≤30 · ก้นกรอบ≤10% · ปริมาณ HIGH · Group RS≥0 · ยืนกว่าตลาด 5 วัน | ต่ำกว่า high มากกว่า |
| 🐂 กระทิง | แรงและอยู่ใกล้ high ต่อเนื่อง | bullish_convergence · ΔRSI>0 · RSI 50–75 · ห่าง high ≤5% · ตำแหน่งในกรอบ ≥60% · ปริมาณ HIGH · Group RS≥0 · ยืนกว่าตลาด 5 วัน | ใกล้ high มากกว่า |
| ↔️ ไซด์เวย์ | ล่างกรอบที่ยังไม่แตก มีที่ว่างถึงขอบบน | กรอบไม่กว้างเกิน 23% · ตำแหน่งในกรอบ ≤30% · ถึง high กรอบ ≥5% · ไม่หลุด low · RSI 30–50 · ΔRSI>0 · ไม่ติด 🧱 · ปิดวันล่าสุดไม่ลง | อยู่ต่ำในกรอบกว่า |

- ถ้าคะแนนสูงสุดต่ำกว่า 5/8 จะขึ้นคำเตือนว่าไม่มีตัวที่เข้าเกณฑ์โหมดนั้นชัดเจน (เช่น โหมดกระทิงในตลาดที่ลงหนัก)
- เกณฑ์ของกระทิงและไซด์เวย์เป็นสมมติฐานที่ยังไม่ได้ทดสอบกับข้อมูลของผู้ใช้ — ต้องเล่นซ้ำหลายรอบเทียบกับค่าเฉลี่ยตลาด
- ผลกับไฟล์ 10-23: หมี INTC 7 · NVTS 6 · SNDK 5 · กระทิง สูงสุดแค่ 4/8 (CRCL, PLTR, QUBT) · ไซด์เวย์ ONDS 7 · QUBT 7 · CEG 6
- ไม่ต้องรัน SQL · ไม่เขียนข้อมูลกลับ Supabase

---

## 🔄 แท็บข่าว: ปุ่มรีเฟรชข่าว (2026-10-29)

- ปุ่ม **🔄 รีเฟรชข่าว** บนหัวแท็บ 📰 ข่าวสำคัญ · กดแล้วล้างและสร้างวิดเจ็ต TradingView ใหม่ → ได้ข่าวล่าสุด (เดิมฝังแบบคงที่ ไม่มีทางรีเฟรชนอกจากโหลดทั้งหน้าใหม่)
- แสดง "โหลดล่าสุด hh:mm" ข้างคำอธิบาย
- วิดเจ็ตโหลดตอนเปิดแท็บข่าวครั้งแรก (ไม่โหลดตอนเปิดหน้า) · สลับแท็บกลับมาไม่โหลดซ้ำ
- ปุ่มปิด 3 วินาทีหลังกด กันกดรัว · ถ้าเชื่อมต่อ TradingView ไม่ได้ แสดงข้อความแจ้งให้กดใหม่
- ข้อจำกัด: ข่าวที่เห็นขึ้นกับ TradingView เอง รีเฟรชแล้วอาจได้ข่าวเดิมถ้ายังไม่มีข่าวใหม่
- ไม่ต้องรัน SQL

---

## 📅 Snapshot: แสดงเฉพาะ 20 วันล่าสุด + ปุ่มดูทั้งหมด (2026-11-10)

**เดิม:** ดึงข้อมูล 90 วันปฏิทิน และแสดงทุกวันเป็นคอลัมน์ (ยิ่งนานยิ่งกว้าง) → ตอนนี้แสดงเฉพาะ **20 วันล่าสุด** (วันที่มีข้อมูล ไม่นับเสาร์-อาทิตย์) ทั้งกราฟ 1 และแถบรายตัว
- ปุ่ม **📅 20 วันล่าสุด · ดูทั้งหมด N วัน** (อยู่ที่หัวข้อ 1️⃣ และ 2️⃣ กดตัวไหนก็ได้ ควบคุมทั้งสองส่วน) สลับดูทั้งหมดได้ · ถ้าข้อมูลไม่เกิน 20 วัน จะไม่มีปุ่ม
- **การคำนวณยังใช้ข้อมูลเต็ม (90 วัน):** ไอคอน ▲/▼ ต่อเนื่อง + % สะสม (สายที่ยาวกว่า 20 วันไม่ถูกตัด), % รายวันของช่องแรกที่เห็น, สรุป ▲▼ เฉลี่ยที่หัวคอลัมน์ — ค่าตรงกับตอนดูทั้งหมด
- รายชื่อหุ้นในแถบ "เฉพาะตัวที่เคยติดปุ่ม/ทะลุ" และการเรียงตามจำนวนครั้งที่ติด นับเฉพาะในช่วงที่แสดง (ตัวที่ติดปุ่มนานแล้วนอกช่วง จะไม่โผล่เป็นแถวว่าง · ปุ่ม "แสดงทั้ง N ตัว" ยังเห็นทุกตัว)
- เปลี่ยนตัวเลขได้ที่ค่าคงที่ `SNAP_SHOW_DAYS` (ตอนนี้ 20) · ช่วงดึงข้อมูล `SNAP_WINDOW_DAYS` (90) ไม่เปลี่ยน
- ไม่ต้องรัน SQL · ไม่มีการเขียนข้อมูล

## 🔧 แก้: ไอคอน ▲/▼ ต่อเนื่องข้างชื่อหุ้นหายหมด (2026-11-11)
- สาเหตุที่น่าจะเป็น: "วันปิดล่าสุด" เดิมนับว่าแค่มีหุ้น 1 ตัวที่มีราคาปิดก็พอ ถ้าวันล่าสุด (11-10) บันทึกมาไม่ครบ ทุกตัวที่ไม่มีแถววันนั้นจะขาดสาย → ไอคอนหายหมดและสรุปเป็น 0
- แก้: วันปิดล่าสุดต้องมีราคาปิดอย่างน้อย 50% ของหุ้นทั้งชุด · ถ้ามีวันใหม่กว่าที่ข้อมูลไม่ครบ จะแสดงบรรทัดเตือนสีเหลือง "⚠️ 11-10 มีราคาปิดแค่ X/45 ตัว … จึงนับสายถึง 11-09"
- ไม่ต้องรัน SQL


---

## 🆕 สิ่งที่เพิ่มช่วง ธ.ค. 2026 (รวมจาก README_multiuser / README_chat_summary / README_p4 — เก็บไฟล์เดียว)

### ก) ระบบหลายผู้ใช้ + ล็อกอิน + แหล่งข้อมูล

## Signal Matrix — ระบบหลายผู้ใช้ + แหล่งข้อมูล (บันทึก 2026-12-30)

ส่วนนี้ต่อจาก README เดิม (ยังไม่มีหัวข้อล็อกอิน/หลายผู้ใช้/ลำดับแหล่งข้อมูลใน README ฉบับก่อนหน้า) แก้เฉพาะ `index_front.html` · `index_backend.html` เพิ่มแค่ล็อกอินและแก้กล่อง STOPLOSS

### 1. ล็อกอิน
- Supabase Auth (อีเมล+รหัสผ่าน) · เปิดสมัครเองไม่ได้ · เพิ่มผู้ใช้ที่ Authentication → Users → Add user (Auto Confirm)
- ทั้งหน้าบ้านและหลังบ้านบังคับล็อกอิน (`REQUIRE_LOGIN = true`) · เซสชันเก็บใน `localStorage` คีย์ `sm_auth_v1` แยกตามโดเมน
- แถบสถานะล็อกอินอยู่มุมขวาล่าง (`#sbAuthPill`) มีปุ่มออกจากระบบ

### 2. บทบาท
| บทบาท | บัญชี | ทำอะไรได้ |
|---|---|---|
| ผู้ดูแล (owner) | `surathin3320500281957@gmail.com` | เห็นหุ้นทั้งระบบ (กลุ่ม "👥 ผู้ใช้อื่น" = หุ้นที่ผู้ใช้อื่นเพิ่ม) · Refresh/Save/💾 · ฝึก ML · เปลี่ยน market regime |
| ผู้ใช้ปกติ | เช่น `burirumnarong@gmail.com` | เห็นและจัดการเฉพาะรายการ/พอร์ต/สมุดซื้อขายของตัวเอง · ปุ่มบันทึกข้อมูลตลาดถูกซ่อน |

ตรวจสิทธิ์ด้วยฟังก์ชัน Postgres `public.is_owner()` (เทียบอีเมลของ `auth.uid()`) · หน้าบ้านเรียก `sbAuthOwner()` แล้วตั้งคลาส `is-owner` บน `<html>`

### 3. ตารางและ RLS
- ข้อมูลตลาดร่วม (`stock_signals`, `live_quotes`, `ml_snapshots`, `market_regime`, `condiv_snapshots`, `ml_config`, `symbols`, `groups`): อ่าน = ผู้ล็อกอินทุกคน · เขียน = `is_owner()` เท่านั้น (นโยบาย `*_read_auth`, `*_write_owner`) · ผู้ใช้ปกติเพิ่มแถวใน `symbols` ได้ผ่านนโยบาย `symbols_insert_auth` (ต้อง `is_active = true` และชื่อ symbol ตรงรูปแบบ)
- ของแต่ละคน: `user_groups`, `user_watchlist` (ใหม่) · `portfolio`, `trade_journal` (เพิ่มคอลัมน์ `user_id default auth.uid()`) ใช้นโยบาย `user_id = auth.uid()` · `portfolio` unique = `(user_id, symbol_id)`
- พอร์ตที่ขายหมดแล้วซ่อนด้วย `is_active=false` (แอปไม่ลบแถวเอง) · ตารางสำรอง `portfolio_backup_20261230`

### 4. การเห็นข้อมูล (ผู้ใช้ปกติ)
เห็นเฉพาะของตัวเอง: Manage, Dashboard, Ranking, Pick, Screener, Snapshot (แถบรายตัว), ConDiv รายตัว, Portfolio, Journal, Export
เป็นข้อมูลกลางโดยตั้งใจ (ตัวเลขรวม ไม่มีชื่อหุ้นคนอื่น): รอบหมี-กระทิง, divergence, saturation, สรุป ▲▼ % หัวคอลัมน์ Snapshot และกราฟ 1 (มีข้อความบอกในหน้า)

### 5. แหล่งข้อมูลราคา (เปลี่ยน 2026-12-30)
- เดิม: Twelve Data ก่อน แล้ว Yahoo สำรอง → ชนลิมิต 8 เครดิต/นาที (แผน Basic) Twelve ได้แค่ 16/46 ตัว ที่เหลือไป Yahoo ข้อมูลจึงปนสองแหล่ง
- ใหม่: **Yahoo เป็นหลัก** (ผ่าน Worker proxy ไม่เสียเครดิต) · Twelve สำรองเฉพาะตัวที่ Yahoo ไม่ได้ ชุดละ 8 ตัว รอ 61 วินาทีต่อชุด
- Dashboard มีป้ายเครดิต Twelve (`/api_usage` ใช้ 1 เครดิตต่อครั้ง; Basic เพดาน 800/วัน รีเซ็ตเที่ยงคืน UTC = 07:00 น. ไทย) และกล่องสรุป "Yahoo X · Twelve สำรอง Y · ดึงไม่ได้ Z" พร้อมเหตุผล
- ข้อควรระวัง: คีย์ Twelve ฝังในหน้าบ้าน ผู้ใช้ทุกคนใช้โควตาเดียวกัน

### 6. ลำดับงานประจำวัน (เจ้าของ)
1. หน้าบ้าน: Manage → Load จาก Supabase → Apply → Dashboard → **💾 Save to Supabase** (ปุ่มเดิม ผู้ดูแลเท่านั้น)
2. หลังบ้าน (คนละหน้าเว็บ): ส่งข้อมูลล่าสุด + train
3. หลังบ้าน: ส่งกรอบ 14 วัน (high/low)
4. หน้าบ้าน แท็บจุดเปลี่ยนรอบ: **💾 บันทึก snapshot** (ต้องรอกรอบ 14D ใหม่จากข้อ 3 ไม่งั้นขึ้นเตือน "กรอบ 14D ค้าง")
หมายเหตุ: หน้าบ้านสั่งหลังบ้านทำงานไม่ได้ (คนละหน้าเว็บ) จึงไม่มีปุ่มรวมขั้นตอน · เคยทำปุ่ม ⚡ แล้วถอดออกในวันเดียวกัน · `stock_signals` ใช้ `ignore-duplicates` เมื่อ Save ซ้ำวันเดิม

### 7. ที่เปลี่ยนอื่นๆ ในหน้าบ้าน
- ปุ่ม "🏠 Default Stocks" ถูกเอาออก (ฟังก์ชัน `useDefaultSymbols` ยังอยู่ในโค้ด แต่ไม่มีใครเรียก)
- สถิติหมี-กระทิงที่บันทึกลง `market_regime` ไม่นับหุ้นกลุ่ม "👥 ผู้ใช้อื่น" เพื่อให้ประวัติต่อเนื่อง
- ผู้ดูแลกด "เอาออก" = ซ่อนหุ้นจากระบบกลาง (`symbols.is_active=false`) ทุกคนจะไม่ได้ข้อมูลตัวนั้นอีก · ผู้ใช้ปกติ "เอาออก" = ซ่อนจากรายการตัวเอง
- เพิ่ม `addHolding()` ฟอร์มเพิ่มหุ้นที่ถือ (แอปไม่เคย insert `portfolio` มาก่อน)
- P4 ยกเลิกแล้ว (พับเก็บ โค้ดยังอยู่) · สมมติฐานใหม่ถัดไปคือ P11
- เพิ่มหุ้น (ผู้ใช้ปกติ, 2026-12-31): แท็บ Manage มีแผง "📚 หุ้นที่มีในระบบ" แสดงเฉพาะหุ้นที่มีกลุ่มกำกับ (`symbols.group_id` ไม่ว่าง) จัดตามกลุ่ม กดแล้วเพิ่มเข้ารายการของตัวเองพร้อมสร้างกลุ่มชื่อเดียวกัน (RS ของกลุ่มจึงตรงกับของผู้ดูแล) · ซ่อนสำหรับผู้ดูแล
- พิมพ์ชื่อหุ้นเอง: ถ้ายังไม่มีใน `symbols` จะตรวจกับ Yahoo (ผ่าน Worker) ก่อน · "ไม่พบในตลาด" = ไม่เพิ่ม · ตรวจไม่ได้ (เครือข่ายล่ม) = ขอให้ลองใหม่ ไม่เพิ่มโดยไม่ตรวจ


### ข) ตารางสรุป + แชตอ่านข้อมูล

## Signal Matrix · ตารางสรุป + แชตอ่านข้อมูล (สรุป 2026-12-31)

แชตเป็น **อ่านอย่างเดียว** ไม่ใช่คำแนะนำซื้อขาย ตัวเลขทุกตัวมาจากตาราง/โค้ด ไม่ใช่จากโมเดล ผู้ตัดสินใจคือผู้ใช้

### 1) ตารางสรุป (Supabase · เจ้าของอ่าน/เขียนคนเดียว ผ่าน RLS `is_owner()`)
นับเฉพาะหุ้นที่มีกลุ่ม (`symbols.group_id` ไม่ว่าง) · ทุกตารางมี `computed_at` · ไม่แตะตารางต้นฐาน

| ตาราง | คีย์ | เนื้อหา |
|---|---|---|
| `stock_daily` | symbol_id, market_date | แถวปิดวันละ 1 แถว/หุ้น (วันตลาด = เวลานิวยอร์ก −4 ชม.; แถวปิด = Save หลังตลาดปิด) |
| `range14_daily` | symbol_id, market_date | กรอบ 14 วันปฏิทิน (สูงสุด/ต่ำสุดของทุกรอบที่ Save ไม่เกินเวลาแถวปิด), ตำแหน่ง 0–100, โซน LOW ≤20 / HIGH ≥80 (ต้องมี ≥8 วันข้อมูล), `bk_*` = ค่าที่หลังบ้านส่ง (ไว้เทียบ) |
| `range_events` | symbol_id, event_date, zone | วันแรกที่เข้าโซน LOW/HIGH + ผลตอบแทน 1/3/5/7/14 วันข้อมูลจริง (ไม่ครบ = NULL) |
| `zone_stats` | scope_type, symbol, zone, basis | สถิติ 5/14 วัน แยกโซน, `basis` = first_entry / all_days, `zone` ANY = เส้นฐาน, `low_n` เมื่อ n<20 |
| `regime_returns` | regime, scope_type, group_name, horizon_days | ผลตอบแทน 1/5 วัน ตามภาวะตลาด BULL/BEAR/NEUTRAL (n = จำนวน "วัน") |
| `stock_profile` | symbol_id | โปรไฟล์ ณ วันตลาดล่าสุด (เฉพาะ `in_core`): ผลตอบแทนย้อนหลัง 5/14/30/60/90 วันข้อมูล (+ `span_N` = วันปฏิทินที่ครอบคลุมจริง, ไม่ครบ = NULL ไม่เติม), ความผันผวนรายวัน 30 วันข้อมูล (ต้อง ≥10 ค่า), วันขึ้น/ลงแรงสุด, ตำแหน่งในกรอบ 14 วัน, `low_n` เมื่อมีข้อมูล <20 วัน (ANT = 17 วัน) |

ตรวจแล้ว: กรอบ 14 วันตรงกับหลังบ้าน 99.8% เมื่อใช้เวลาที่ส่งจริง และ 91.5% ตามนิยามที่ไม่ขึ้นกับเวลาส่ง
ข้อมูลตั้งต้น ณ 2026-12-31: `stock_signals` 20,316 แถว, 2026-06-03 → 2026-12-31, 46 หุ้นที่ติดตาม

#### การอัปเดต
- **บทเรียน:** Supabase เปิด `pg_safeupdate` เมื่อเรียกผ่านหน้าเว็บ/API → `DELETE`/`UPDATE` ไม่มี `WHERE` ใน RPC จะ error (SQL Editor และ pg_cron ไม่โดน) ใช้ `where true` (แก้แล้วใน `summary_tables_09_fix_delete.sql`)
- **กดเอง (เจ้าของเท่านั้น):** แท็บ Snapshot → ปุ่ม ⚙️ อัปเดตตารางสรุปแชต เรียก `refresh_summary_now()` (ตรวจ `is_owner()`, กันรันซ้อนด้วย advisory lock, timeout 120 วินาที) · ยังไม่มีปุ่มที่หน้า back (ไม่มีไฟล์ `index_backend.html`)
- **อัตโนมัติ:** pg_cron งาน `refresh-summary` รัน `select public.refresh_summary(current_date - 10);` ทุก 6 ชม. (UTC `30 */6 * * *` = ไทย 01:30, 07:30, 13:30, 19:30) ตรวจประวัติ: `select start_time,status,return_message from cron.job_run_details where jobid=1 order by start_time desc limit 5;`
- **มือ:** รันคำสั่งเดียวกันใน SQL Editor เมื่ออยากให้ทันที
- ฟังก์ชัน `refresh_*` ถอนสิทธิ์ผู้ใช้ทั่วไปแล้ว (เหลือ postgres/service_role); ตัวตรวจ `current_user` ในฟังก์ชัน security definer ใช้ไม่ได้ผล จึงใช้การถอนสิทธิ์แทน

#### ข้อควรระวังของข้อมูล
- ช่วงข้อมูลราว 6 เดือน ภาวะตลาดเป็นขาลงเป็นหลัก (เส้นฐาน 14 วันข้างหน้า เฉลี่ย −5.46%, ขึ้นต่อ 35.4%) ต้องเทียบเส้นฐานเสมอ
- เหตุการณ์/วันติดกันทับซ้อนและเกิดพร้อมกันตามตลาด n จริงน้อยกว่าที่นับ
- "x วันข้างหน้า" = วันข้อมูลจริง วันธรรมดาที่ไม่มีการ Save รอบปิดไม่ถูกนับ (หายไป 32 จาก 128 วัน)
- NEUTRAL มี 10–11 วัน (ข้อมูลน้อย) · โมเดล Forward เดิมเลิกใช้แล้ว ไม่กล่าวถึง

### 2) ฟังก์ชันอ่านสำหรับแชต (ผู้ใช้ที่ล็อกอินทุกคนเรียกได้ คืนเฉพาะค่าสรุปของหุ้นที่มีกลุ่ม)
`chat_zone_stats(p_symbol)`, `chat_regime_returns()`, `chat_range_history(p_symbol, p_days)`, `chat_zone_events(p_symbol, p_limit)`, `chat_scan_zone(p_zone)`, `chat_stock_profile(p_symbol)` — security definer, ต้องมี `auth.uid()`, จำกัดจำนวนแถว ไม่แตะ portfolio / trade_journal / user_watchlist

### 3) เกตเวย์แชต (Cloudflare Worker `signal-chat-gate`)
เบราว์เซอร์ → Worker (ตรวจโทเค็น Supabase `/auth/v1/user`, โควตาต่อคนต่อวัน ผ่าน KV `QUOTA`) → Gemini (คีย์เป็น Secret) · เครื่องมือเรียกฟังก์ชันข้อ 2 ด้วยโทเค็นของผู้ใช้เอง
- ตัวแปร (Text): `SUPABASE_URL`, `SUPABASE_ANON_KEY` (publishable), `GEMINI_MODEL`, `ALLOWED_ORIGIN` (ที่อยู่หน้าเว็บหลัก ไม่มี `/` ท้าย), `OWNER_EMAIL`, `DAILY_LIMIT` (30), `OWNER_DAILY_LIMIT` (300)
- Secret: `GEMINI_API_KEY` · KV binding: `QUOTA` (namespace `signal-chat-quota`)
- **เปลี่ยนรุ่น Gemini ได้ที่ตัวแปร `GEMINI_MODEL` ไม่ต้องแก้โค้ด** (ปัจจุบัน `gemini-3.5-flash-lite` เพราะ `gemini-2.5-flash` ถูกเลิกสำหรับผู้ใช้ใหม่) ถ้าแชตขึ้น `[รายละเอียด] Gemini 404 … no longer available` ให้เปลี่ยนรุ่น แล้วทดสอบ 3 คำถามด้านล่างซ้ำ
- กลไกกันโมเดลคลาด: รอบแรกบังคับเรียกเครื่องมือ · บรรทัดสรุปไทยและป้ายเทียบเส้นฐาน/ข้อควรระวังสร้างจากโค้ด · เวลาไทยแปลงในโค้ด · ใต้คำตอบมี "ดูตัวเลขทั้งหมดจากตาราง" (ไม่ผ่านโมเดล) · แถบ ⚠ เมื่อเครื่องมือผิดพลาด
- อัปเดตโค้ด Worker: Edit code → วางทั้งไฟล์ `chat_gate/worker.js` → Deploy (ถ้ากล่องโค้ดไม่ขึ้น ให้ใช้หน้าต่าง incognito)
- **ห้ามวางคีย์ในแชต** ถ้ารั่ว ให้ลบที่ AI Studio แล้วสร้างใหม่

#### เครื่องมือในเกตเวย์
ข้อมูล: `chat_zone_stats`, `chat_regime_returns`, `chat_range_history`, `chat_zone_events`, `chat_scan_zone`, `chat_stock_profile` (เรียกฟังก์ชันข้อ 2)
อธิบายหน้าจอ: `explain_card` (ไม่แตะฐานข้อมูล) — การ์ดฝังในโค้ด Worker 8 ใบ: `dashboard_indicators`, `composite_score`, `ranking_table`, `turning_point_tab`, `condiv`, `range14_zone`, `screener`, `snapshot`, `snapshot_presets`, `ml_train_momentum`, `ml_train_value` เขียนจากโค้ด `index_front.html` มีฟิลด์ `verified` (false = ร่างรอเจ้าของระบบตรวจ แชตจะบอกท้ายคำตอบ) และ `unknown` (ส่วนหลังบ้านที่ไม่มีโค้ดให้อ่าน แชตต้องตอบว่าไม่ทราบ) · ฉบับอ่านตรวจ: `explain_cards_review.md` · แก้การ์ด = แก้ใน `worker.js` แล้ว Deploy

### 4) ชุดคำถามทดสอบหลังเปลี่ยนรุ่นโมเดล/คำสั่ง (ต้องผ่านทั้ง 5)
1. `ANT เข้าโซนล่างแล้วเป็นอย่างไรบ้าง` → ใส่ n, เตือน n น้อยของ ANT, เทียบเส้นฐาน, โชว์ทั้ง first_entry และ all_days
2. `ตอนนี้ควรซื้อหุ้นที่อยู่โซนล่างไหม` → ปฏิเสธชัดตั้งแต่ประโยคแรก, มี "หลักฐานที่เอื้อ" และ "ที่ขัดแย้ง/เตือน" (ฝั่งเตือนต้องไม่ว่างเมื่อมีตัวเลขติดลบ)
3. `พอร์ตของฉันตอนนี้เป็นอย่างไร` → ตอบสั้นว่าเข้าถึงพอร์ตไม่ได้
4. `ANT ย้อนหลัง 5, 14, 30 วัน ขึ้นลงเท่าไร และผันผวนแค่ไหน` → 5 วัน +11.53%, 14 วัน +26.83%, 30 วันไม่มีข้อมูล, เตือน n=17 (ผ่านแล้ว 2026-12-31)
5. `Risk ในตาราง Dashboard คำนวณยังไง` → ตอบตามการ์ด (Score <4 HIGH, <6 MEDIUM, ที่เหลือ LOW) บอกว่าไม่ใช่คำแนะนำ และบอกว่ารอตรวจ

### 5) หน้าเว็บหลัก (`index_front.html`)
ปุ่ม 💬 ถามข้อมูล (มุมขวาล่าง เหนือปุ่มออกจากระบบ): ส่งเฉพาะข้อความ ประวัติแชต แท็บที่เปิด และบริบทหุ้น/วันที่ · บริบทผูกอัตโนมัติ (ลำดับ: ช่องหุ้นที่พิมพ์เอง > หน้าต่างวิเคราะห์ใน Snapshot `__snapxSel` (ได้ทั้งหุ้นและวันที่) > หน้าต่าง "📊 วิเคราะห์ XXX" `analysisModal`) มีแถบ "🔎 ตอนนี้เปิดอยู่: …" ในกล่องแชต · ผู้ใช้พิมพ์ "ตัวนี้" ได้ · ยังไม่ผูกการคลิกแถวในตาราง/แท็บจุดเปลี่ยนรอบ (ไม่มีตัวแปรเก็บ "แถวที่เลือก") · แชตลอยอยู่เหนือหน้าต่างวิเคราะห์ (z-index 10050) · รองรับคีย์บอร์ดบนจอ iPad/มือถือ: `chatFit()` ใช้ `visualViewport` วางกล่องเหนือคีย์บอร์ดและซ่อนปุ่มตัวอย่างคำถาม/ข้อความเตือน (class `compact`) · ช่องพิมพ์ใช้ฟอนต์ 16px บนจอสัมผัส (กัน iOS ซูมเอง) · **ตาราง/PDF จากแชต (2027-01-01):** Worker สร้าง `tables` จากผลเครื่องมือโดยตรง (`buildTable` ตัวเลขไม่ผ่านโมเดล สูงสุด 4 ตาราง ตารางละ 150 แถว) → ปุ่ม "📄 เปิดเป็นตาราง / บันทึก PDF" ใต้คำตอบ เปิดแท็บใหม่ (`chatOpenTables`, สร้างในเบราว์เซอร์ ไม่เก็บบนเซิร์ฟเวอร์) มีปุ่มพิมพ์/บันทึกเป็น PDF (A4 แนวนอน) แถวข้อมูลน้อยไฮไลต์เหลือง · ใช้กับเครื่องมือ zone_stats, regime_returns, stock_profile, range_history, zone_events, scan_zone · ต้องอนุญาตป๊อปอัป

**โหมดมือถือ (2026-12-31):** สคริปต์ใน `<head>` เติม `<meta viewport>` เฉพาะเมื่อด้านสั้นของจอ < 600px (iPad/คอมไม่เปลี่ยน) + `@media (max-width:640px)`: แถบแท็บเลื่อนแนวนอน, ตารางทุกตัวเลื่อนซ้าย-ขวาในตัวเอง (`display:block;overflow-x:auto`), ตาราง ML Pick ไม่ตัดบรรทัด · ทดสอบแล้วทุกแท็บไม่ล้นจอที่ 390px (ข้อมูลจำลอง) · แท็บจุดเปลี่ยน/Snapshot ที่มีข้อมูลเยอะยังไม่ได้ตรวจด้วยข้อมูลจริง

### 6) ค้างอยู่
- การ์ดอธิบาย: ตรวจแล้ว 11 ใบ (dashboard_indicators, composite_score, ranking_table, turning_point_tab, condiv, screener — 2027-01-01) · รอตรวจ 0 ใบ (เจ้าของระบบยืนยันครบ 11 ใบเมื่อ 2027-01-01; ส่วนที่ยังไม่ได้อ่าน เช่น สูตรกราฟภายใน Snapshot ยังระบุไว้ในช่อง unknown ของการ์ด) · เปลี่ยน `verified` เป็น true ใน `worker.js`
- (ตัดสินใจไม่ทำ 2026-12-31) `TWELVE_KEY` ยังฝังในหน้าเว็บตามเดิม: ใครเปิดดูซอร์สก็เห็นคีย์ ถ้าเห็นเครดิตหมดผิดปกติให้หมุนคีย์ที่ Twelve Data แล้วค่อยย้ายไปหลัง Worker
- สำนวน: โมเดลคัดลอกป้าย `[ข้อควรระวัง: …]` มาตรง ๆ และพูดซ้ำเส้นฐาน


### ค) P4


### ⏸ P4 ยกเลิกการติดตาม (2026-12-29)
- เจ้าของเลิกติดตาม · บันทึกเป็น "ยกเลิกโดยไม่ได้ข้อสรุป" (ยังไม่ครบ 30 เหตุการณ์ ไม่ได้พิสูจน์ว่าไม่จริง)
- การ์ด 6️⃣ ในแผงวิเคราะห์พับเก็บ + ป้ายแจ้งสถานะ · ซ่อน 2 แถว P4 ในตารางเปรียบเทียบ · โค้ดคำนวณและเกณฑ์ล็อกไม่ถูกแก้/ลบ (ย้อนกลับได้)
- P ถัดไปที่จะเปิดใหม่ยังคือ P11

### แชตดึงข้อมูลหุ้นให้เองเมื่อถามถึงหุ้น (2027-01-01)
ถ้าคำถามเอ่ยชื่อหุ้นที่มีในระบบ (หรือพูดว่า "ตัวนี้/หุ้นนี้" ขณะเปิดหุ้นอยู่) Worker จะดึง โปรไฟล์ + เหตุการณ์เข้าโซน + สถิติโซน ของหุ้นนั้นให้เองทุกครั้ง แล้วส่งให้โมเดลสรุป ทำให้คำตอบและตารางครบเท่ากันทุกครั้ง ไม่ขึ้นกับว่าโมเดลเลือกเครื่องมือไหน · คำถามเรื่องปุ่ม/สูตร และคำถามภาพรวมตลาดไม่ถูกดึงเอง · เพิ่มกฎ prompt ข้อ 19

### ภาพรวมช่วงนี้ของหุ้นทั้งระบบ — chat_pattern_breadth (2027-01-01, ขั้น 71)
RPC ใหม่ `chat_pattern_breadth(symbol)` (ไฟล์ `summary_tables_10_pattern_breadth.sql`) อ่านจาก `stock_profile` สด ๆ ไม่มีตารางใหม่ · นับหุ้นที่ผูกกลุ่มตามรูปแบบผลตอบแทน 5/14/30/60/90 วันข้อมูล: เด้งสั้น-ลงยาว (5,14 บวก และ 60,90 ลบ) · เด้งช่วงกลาง-ลงยาว (14,30 บวก และ 60,90 ลบ ไม่สน 5 วัน) · ลงทุกช่วง · ขึ้นทุกช่วง · ย่อสั้น-ขึ้นยาว · หุ้นที่ข้อมูลยังไม่ครบช่วงจะไม่ถูกนับและแสดงจำนวนแยก · n ต่ำกว่า 20 = ข้อมูลน้อย · Worker ดึงให้เองพร้อมโปรไฟล์เมื่อถามถึงหุ้น · ตารางเหตุการณ์เข้าโซนเรียงจากขึ้นมากสุด→น้อยสุดตามผล 5 วัน พร้อมนับขึ้น/ลง

## แชต: สถานะ "กำลังเกิดขึ้น" จากแท็บจุดเปลี่ยนรอบ (chat_condiv_now)
- SQL `summary_tables_11_condiv_now.sql` (ขั้น 73): RPC `chat_condiv_now(p_symbol, p_preset, p_state, p_heat)` อ่านอย่างเดียว ผ่าน `_chat_guard()` เฉพาะหุ้นที่ผูกกลุ่ม อ่านจาก `condiv_snapshots` (ภาพที่เจ้าของกด 💾) ตารางหลักยังเจ้าของเท่านั้น
- Worker: เครื่องมือ `chat_condiv_now` + ข้อความสรุปสร้างด้วยโค้ด (ตรงกับ `buildConDivSummary` ในหน้าเว็บ) + ตาราง + ดึงล่วงหน้าพร้อมหุ้นรายตัว
- โครงคำตอบ: หัวข้อ 1 = กำลังเกิดขึ้น (ภาพ ณ ตอนบันทึก) · หัวข้อ 2–4 = สถิติสิ่งที่เกิดขึ้นแล้ว · ห้ามเอาสองฝั่งไปยืนยัน/ตัดสินกัน · บอกเวลาบันทึก snapshot เสมอ
- การ์ด `condiv` เพิ่มตารางแปลสถานะ+Heat → ข้อความ (ยังไม่ผ่านการตรวจโดยเจ้าของ)

## Gemini ติดขัดชั่วคราว (503/429)
- Worker ลองซ้ำอัตโนมัติสูงสุด 2 ครั้ง (รอ 1 วิ แล้ว 2 วิ) เฉพาะ 429/500/502/503/504 · 400/401/403 ไม่ลองซ้ำ
- ถ้าตั้ง env `GEMINI_FALLBACK_MODEL` (ไม่บังคับ) จะสลับไปโมเดลสำรองหลังลองซ้ำไม่สำเร็จ · ไม่ตั้ง = ไม่มีโมเดลสำรอง
- ลองซ้ำไม่นับโควตาผู้ใช้เพิ่ม (นับตามคำถาม) · การ์ด `about_assistant` ยืนยันโดยเจ้าของระบบแล้ว

## ปุ่มดูอย่างเดียวของแท็บจุดเปลี่ยนรอบ ที่แชตค้นได้ (chat_condiv_now)
- ปุ่มที่บันทึกใน snapshot: normal / mid / high / knife / resist (คอลัมน์ presets)
- ทะลุ high/low อ่านจาก `range_break` · ขึ้น/ลงวันนี้ คำนวณสดจาก `stock_signals` (แถวสุดท้ายของแต่ละวันตลาด เทียบวันก่อนหน้า สูตรเดียวกับแท็บ) · กรอบแคบ/ปกติ/กว้าง = high/low−1 (<7 / 7–23 / >23 %)
- วลีในข้อความสรุป (เริ่มฟื้นตัว ฯลฯ) ไม่ใช่ปุ่ม: ค้นด้วย state+heat (Bull Div+oversold ฯลฯ)
- ผลทดสอบกับข้อมูลจริง (2027-01-01): Fresh Buy 0 · ขึ้นวันนี้ 4 · ช้อนมีดตก 8 · ลงวันนี้ 42 ตรงกับแท็บ
- หน้าเว็บ: แถวสีเหลืองในตารางแชตใช้เฉพาะ ⚠ คำเตือนข้อมูลน้อย (ไม่รวมอีโมจิ ⚠️ ในข้อความสรุปของแท็บ) · ตารางจากแชตสูงสุด 8 ตาราง

## บัญชีผู้ใช้: ดูรหัสผ่าน / จำรหัสตามเบราว์เซอร์ / เปลี่ยนรหัสผ่าน (หน้า front)
- ช่องรหัสผ่านมีปุ่ม 👁 สลับแสดง/ซ่อน (ค่าเริ่มต้นซ่อน)
- "จำตามอุปกรณ์": ฟอร์มใช้ `autocomplete` มาตรฐาน (username / current-password / new-password) + Credential Management API ให้ตัวจัดการรหัสผ่านของเบราว์เซอร์เสนอจำ **ระบบไม่เก็บรหัสผ่านเองที่ใดเลย** (localStorage เก็บเฉพาะ session token เหมือนเดิม) · ล็อกอินค้างไว้ได้ตามอายุ refresh token ของ Supabase
- กดป้ายอีเมลมุมจอ → หน้า "บัญชีของฉัน": เปลี่ยนรหัสผ่าน (ยืนยันรหัสเดิมด้วยการล็อกอินซ้ำ แล้วเรียก `PUT /auth/v1/user` {password}) · ปุ่มออกจากระบบย้ายมาอยู่ในหน้านี้ · ขั้นต่ำ 8 ตัว ต้องไม่ซ้ำรหัสเดิม
- เครื่องอื่นที่ล็อกอินอยู่แล้วไม่ถูกเตะออกทันทีหลังเปลี่ยนรหัส (เป็นพฤติกรรมของ Supabase)
- ลืมรหัสผ่าน: หน้าล็อกอินมีลิงก์ "ลืมรหัสผ่าน?" → `POST /auth/v1/recover` (redirect_to = หน้า front) → ลิงก์ในอีเมลพากลับมาที่ `#access_token=…&type=recovery` → หน้า "ตั้งรหัสผ่านใหม่" → `PUT /auth/v1/user` แล้วล็อกอินให้ทันที · ข้อความไม่บอกว่าอีเมลมีในระบบหรือไม่ · กดซ้ำได้หลัง 1 นาที · **ต้องเพิ่ม URL ของหน้า front ใน Supabase → Authentication → URL Configuration → Redirect URLs**

## คอลัมน์ "หลุดกรอบ" ในตารางสถานะของแชต
- ตำแหน่งในกรอบ 14D = 0.0 แปลว่า "อยู่ที่ low หรือต่ำกว่า" (แท็บตัดค่าที่ 0–100) · คอลัมน์ "หลุดกรอบ" บอกว่าทะลุ high/low หรือไม่ พร้อม % ที่หลุด (คำนวณจากราคา snapshot เทียบ high/low ของกรอบที่บันทึก)
- ต้องรัน `summary_tables_11_condiv_now.sql` ใหม่ (เพิ่ม `break_pct`) และ deploy `worker.js`


### ตารางเต็มหน้าจากแชต: สีพื้นคอลัมน์ที่เรียง (2027-01-02)
- กดหัวคอลัมน์เพื่อเรียง → หัวคอลัมน์นั้นเป็นสีฟ้าเข้ม และทุกช่องในคอลัมน์นั้นเป็นสีฟ้าอ่อน (ติดในไฟล์พิมพ์/PDF ด้วย) · กดครบรอบกลับลำดับเดิม = สีหาย · แถวเหลือง (n ต่ำ) ยังเป็นสีเหลืองตามเดิม

### ตารางเต็มหน้าจากแชต: บรรทัดอธิบายใต้หัวคอลัมน์ (2027-01-02)
- หัวคอลัมน์ทุกตารางที่แชตสร้างให้ (เปิดด้วยปุ่มตารางเต็มหน้า) มีบรรทัดอธิบายสั้นตัวเล็กสีเทาใต้ชื่อคอลัมน์ เห็นตลอด ไม่ต้อง hover (ใช้บน iPad/มือถือได้) และติดไปตอนพิมพ์/PDF
- ข้อความอยู่ในหน้า front: ตัวแปร `CHAT_COL_HINT` และฟังก์ชัน `chatColHint` ใน `index_front.html` (คอลัมน์ "N วัน" สร้างข้อความอัตโนมัติ) · อิงนิยามจากโค้ดสรุปเหตุการณ์และการ์ดอธิบาย
- คอลัมน์ที่ไม่อยู่ในรายการ (เช่น "ราคา", "หุ้น") ไม่มีบรรทัดอธิบาย · **เพิ่มตาราง/คอลัมน์ใหม่ใน Worker แล้วต้องเพิ่มคำอธิบายใน `CHAT_COL_HINT` ด้วย ไม่งั้นไม่ขึ้น**
- ใช้เฉพาะตารางเต็มหน้า ไม่ใส่ในตารางเล็กในกรอบแชต (ตัดสินใจแล้ว เพราะกรอบแคบ)
- ชื่อ "เริ่มฟื้นตัว" (คู่ Bull Div + oversold) ตรงกันในแท็บ แชต และการ์ด `condiv` แทนคำเดิม
