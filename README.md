# PM2.5 Explorer

ระบบสำรวจคุณภาพอากาศ PM2.5 ของประเทศไทย (รายวิชา 1145100 Data Science Toolbox)

## วิธีติดตั้ง
uv sync pyproject.toml

## วิธีดึงข้อมูล
```
uv run python src/fetch_air4thai.py
```
บันทึก JSON ดิบเป็น `data/raw/air4thai_YYYYMMDDTHHMMSS.json` และ log ที่ `data/raw/fetch.log` (โฟลเดอร์ `data/` ไม่ถูก commit)

## วิธีโหลดเข้าฐานข้อมูล
```
uv run python src/load_duckdb.py --sample   # ครั้งแรก: โหลดไฟล์ตัวอย่างของรายวิชาใน data/sample/ ด้วย
uv run python src/load_duckdb.py            # หลังดึงข้อมูลทุกครั้ง: โหลด data/raw/ เพิ่ม (รันซ้ำได้ ไม่เกิดแถวซ้ำ)
```
สร้าง `data/pm25.duckdb` มีตาราง `stations`, `measurements` (ค่ารายชั่วโมง primary key `(station_id, ts)`), `aqi_latest` (ค่าล่าสุดที่ดึงเอง เป็นค่าเฉลี่ยเคลื่อนที่ 24 ชม. พร้อม `fetched_at`) และ view `daily_pm25` (ค่ารายวันตามเวลาไทย `n_hours` = จำนวนชั่วโมงที่มีค่า) ตรวจข้อมูลและ SQL อยู่ใน `notebooks/04_sql.ipynb` และ `notebooks/05_wrangling.ipynb`

## การแบ่งภาค (`src/province_region.csv`)
- **ระบบที่ใช้:** 6 ภาคตามราชบัณฑิตยสถาน ได้แก่ `เหนือ` `ตะวันออกเฉียงเหนือ` `กลาง` `ตะวันออก` `ตะวันตก` `ใต้` (ใช้ระบบเดียวทั้งโครงการ และตรงกับคอลัมน์ `region` ใน `stations_sample.csv` ของรายวิชา)
- ครบ 77 จังหวัด สะกดตามคอลัมน์ `province` ใน `stations_sample.csv` (เช่น `กรุงเทพฯ`)
- CSV มีเฉพาะชื่อจังหวัดที่สะกดถูก ชื่อที่สะกดต่างกันซึ่งพบจริงใน `areaTH` ของ Air4Thai (เช่น `จ.ชุมพร` `กาฬสินธ์ุ` `ประจวบคิรีขันธ์` `กรุงเทพมหานคร`) แก้ใน `to_province()` / `PROVINCE_ALIASES` ของ `src/load_duckdb.py` (สัปดาห์ที่ 5) ไม่เพิ่มคำสะกดผิดลง CSV
- สถานีเครือข่าย กทม. (`stationType = 'BKK'`) ไม่มีจุลภาคใน `areaTH` จึงแยกชื่อจังหวัดไม่ได้ `to_province()` กำหนด `province = 'กรุงเทพฯ'` ให้สถานีกลุ่มนี้

## แหล่งข้อมูล
- **แหล่งที่มา:** Air4Thai กรมควบคุมมลพิษ (http://air4thai.pcd.go.th) endpoint `services/getNewAQI_JSON.php` ให้ค่าตรวจวัดล่าสุดของทุกสถานี
- **ผลตรวจ robots.txt (25 พ.ย. 2569):** `robots.txt` ของเว็บไซต์ตอบกลับ HTTP 404 (ไม่มีไฟล์) `RobotFileParser.can_fetch` จึงคืนค่า `True` คือไม่มีข้อห้ามสำหรับ endpoint นี้
- **เงื่อนไขการใช้ข้อมูล:** หน้าเว็บ Air4Thai ไม่มีหน้าข้อตกลงการใช้ข้อมูลแยกต่างหาก ระบุเพียง "Copyright © 2013-Present กรมควบคุมมลพิษ" และมีหน้า "ขั้นตอนการขอข้อมูลคุณภาพอากาศและเสียง" สำหรับขอข้อมูลอย่างเป็นทางการ โครงการนี้ใช้ข้อมูลเพื่อการศึกษาเท่านั้น ดึงไม่เกินชั่วโมงละ 1 ครั้ง และระบุตัวตนใน User-Agent
- **การอ้างอิง:** ข้อมูลคุณภาพอากาศจาก กรมควบคุมมลพิษ, Air4Thai (http://air4thai.pcd.go.th) เข้าถึงระหว่าง พ.ย. 2569

## ผู้จัดทำ
ธีรพล พูพวง 67114540277
