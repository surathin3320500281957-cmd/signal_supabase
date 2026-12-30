# Signal Matrix — ระบบหลายผู้ใช้ + แหล่งข้อมูล (บันทึก 2026-12-30)

ส่วนนี้ต่อจาก README เดิม (ยังไม่มีหัวข้อล็อกอิน/หลายผู้ใช้/ลำดับแหล่งข้อมูลใน README ฉบับก่อนหน้า) แก้เฉพาะ `index_front.html` · `index_backend.html` เพิ่มแค่ล็อกอินและแก้กล่อง STOPLOSS

## 1. ล็อกอิน
- Supabase Auth (อีเมล+รหัสผ่าน) · เปิดสมัครเองไม่ได้ · เพิ่มผู้ใช้ที่ Authentication → Users → Add user (Auto Confirm)
- ทั้งหน้าบ้านและหลังบ้านบังคับล็อกอิน (`REQUIRE_LOGIN = true`) · เซสชันเก็บใน `localStorage` คีย์ `sm_auth_v1` แยกตามโดเมน
- แถบสถานะล็อกอินอยู่มุมขวาล่าง (`#sbAuthPill`) มีปุ่มออกจากระบบ

## 2. บทบาท
| บทบาท | บัญชี | ทำอะไรได้ |
|---|---|---|
| ผู้ดูแล (owner) | `surathin3320500281957@gmail.com` | เห็นหุ้นทั้งระบบ (กลุ่ม "👥 ผู้ใช้อื่น" = หุ้นที่ผู้ใช้อื่นเพิ่ม) · Refresh/Save/💾 · ฝึก ML · เปลี่ยน market regime |
| ผู้ใช้ปกติ | เช่น `burirumnarong@gmail.com` | เห็นและจัดการเฉพาะรายการ/พอร์ต/สมุดซื้อขายของตัวเอง · ปุ่มบันทึกข้อมูลตลาดถูกซ่อน |

ตรวจสิทธิ์ด้วยฟังก์ชัน Postgres `public.is_owner()` (เทียบอีเมลของ `auth.uid()`) · หน้าบ้านเรียก `sbAuthOwner()` แล้วตั้งคลาส `is-owner` บน `<html>`

## 3. ตารางและ RLS
- ข้อมูลตลาดร่วม (`stock_signals`, `live_quotes`, `ml_snapshots`, `market_regime`, `condiv_snapshots`, `ml_config`, `symbols`, `groups`): อ่าน = ผู้ล็อกอินทุกคน · เขียน = `is_owner()` เท่านั้น (นโยบาย `*_read_auth`, `*_write_owner`) · ผู้ใช้ปกติเพิ่มแถวใน `symbols` ได้ผ่านนโยบาย `symbols_insert_auth` (ต้อง `is_active = true` และชื่อ symbol ตรงรูปแบบ)
- ของแต่ละคน: `user_groups`, `user_watchlist` (ใหม่) · `portfolio`, `trade_journal` (เพิ่มคอลัมน์ `user_id default auth.uid()`) ใช้นโยบาย `user_id = auth.uid()` · `portfolio` unique = `(user_id, symbol_id)`
- พอร์ตที่ขายหมดแล้วซ่อนด้วย `is_active=false` (แอปไม่ลบแถวเอง) · ตารางสำรอง `portfolio_backup_20261230`

## 4. การเห็นข้อมูล (ผู้ใช้ปกติ)
เห็นเฉพาะของตัวเอง: Manage, Dashboard, Ranking, Pick, Screener, Snapshot (แถบรายตัว), ConDiv รายตัว, Portfolio, Journal, Export
เป็นข้อมูลกลางโดยตั้งใจ (ตัวเลขรวม ไม่มีชื่อหุ้นคนอื่น): รอบหมี-กระทิง, divergence, saturation, สรุป ▲▼ % หัวคอลัมน์ Snapshot และกราฟ 1 (มีข้อความบอกในหน้า)

## 5. แหล่งข้อมูลราคา (เปลี่ยน 2026-12-30)
- เดิม: Twelve Data ก่อน แล้ว Yahoo สำรอง → ชนลิมิต 8 เครดิต/นาที (แผน Basic) Twelve ได้แค่ 16/46 ตัว ที่เหลือไป Yahoo ข้อมูลจึงปนสองแหล่ง
- ใหม่: **Yahoo เป็นหลัก** (ผ่าน Worker proxy ไม่เสียเครดิต) · Twelve สำรองเฉพาะตัวที่ Yahoo ไม่ได้ ชุดละ 8 ตัว รอ 61 วินาทีต่อชุด
- Dashboard มีป้ายเครดิต Twelve (`/api_usage` ใช้ 1 เครดิตต่อครั้ง; Basic เพดาน 800/วัน รีเซ็ตเที่ยงคืน UTC = 07:00 น. ไทย) และกล่องสรุป "Yahoo X · Twelve สำรอง Y · ดึงไม่ได้ Z" พร้อมเหตุผล
- ข้อควรระวัง: คีย์ Twelve ฝังในหน้าบ้าน ผู้ใช้ทุกคนใช้โควตาเดียวกัน

## 6. ปุ่ม ⚡ ดึง + Save + 💾 (เจ้าของเท่านั้น)
เรียงขั้น: (1) `load()` ดึงราคา → (2) `exportCSV()` Save ลง `stock_signals` → (3) `loadTurningPointTab()` + `saveConDivSnapshot()` · หยุดทันทีถ้าขั้นใดล้มเหลวและบอกว่าหยุดที่ขั้นไหน · มีกล่องยืนยันก่อนเริ่ม · ปุ่มเดิม (Refresh / Save / 💾) ยังใช้แยกได้
หมายเหตุ: ข้อมูลที่ Save ซ้ำในวันเดิมใช้ `ignore-duplicates` สำหรับ `stock_signals`

## 7. ที่เปลี่ยนอื่นๆ ในหน้าบ้าน
- ปุ่ม "🏠 Default Stocks" ถูกเอาออก (ฟังก์ชัน `useDefaultSymbols` ยังอยู่ในโค้ด แต่ไม่มีใครเรียก)
- สถิติหมี-กระทิงที่บันทึกลง `market_regime` ไม่นับหุ้นกลุ่ม "👥 ผู้ใช้อื่น" เพื่อให้ประวัติต่อเนื่อง
- ผู้ดูแลกด "เอาออก" = ซ่อนหุ้นจากระบบกลาง (`symbols.is_active=false`) ทุกคนจะไม่ได้ข้อมูลตัวนั้นอีก · ผู้ใช้ปกติ "เอาออก" = ซ่อนจากรายการตัวเอง
- เพิ่ม `addHolding()` ฟอร์มเพิ่มหุ้นที่ถือ (แอปไม่เคย insert `portfolio` มาก่อน)
- P4 ยกเลิกแล้ว (พับเก็บ โค้ดยังอยู่) · สมมติฐานใหม่ถัดไปคือ P11
