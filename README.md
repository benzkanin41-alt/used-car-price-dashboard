# Dashboard ราคารถยนต์มือสอง

Static dashboard สำหรับติดตามดัชนีราคารถมือสองจาก Bank of Thailand report `EC_EI_040_S2`.

## Online Dashboard

เปิดไฟล์หลัก:

```text
used_car_price_dashboard.html
```

## Source

Bank of Thailand:

```text
https://app.bot.or.th/BTWS_STAT/statistics/BOTWEBSTAT.aspx?reportID=1036&language=TH
```

คำอธิบายวิธีคำนวณและรอบเผยแพร่ของ ธปท.: https://app.bot.or.th/BTWS_STAT/statistics/DownloadFile.aspx?file=EC_EI_040_S2_TH.PDF

Coverage ใน dashboard ชุดนี้:

```text
ม.ค. 2560 - ต.ค. 2569
```

BOT ระบุฐานดัชนี:

```text
ปี 2564 = 100
```

ตรวจ CSV สดเมื่อ 12 ธ.ค. 2569 ข้อมูลล่าสุดเป็น ต.ค. 2569 โดย ธปท. อัปเดตเมื่อ 30 พ.ย. 2569 เวลา 14:32 น. ค่าดัชนีทั้ง 354 รายการตรงกับรอบตรวจ 9 ธ.ค. 2569 ตาราง `EC_EI_040_S2` ใช้วิธีคำนวณและปีอ้างอิงต่างจาก `EC_EI_040` และมีข้อมูลย้อนหลังถึง ม.ค. 2560.

Q4/2569 มีข้อมูลเดือน ต.ค. เดือนเดียว จึงแสดงเป็นไตรมาสไม่ครบและเว้นค่า QoQ/YoY ของไตรมาสนี้ ส่วน YoY รายปีเทียบช่วง ม.ค.–ต.ค. กับช่วงเดียวกันของปีก่อน.

การอัปเดตครั้งต่อไปใน workspace ต้นฉบับ (สคริปต์ `work/` อยู่เหนือโฟลเดอร์ repository นี้): รัน `python work/fetch_bot_919.py 1036` จากโฟลเดอร์หลัก แล้วรัน `python work/build_used_car_dashboard.py --through 2026-10` (ระบุงวดที่ต้องการในรูป YYYY-MM), ตรวจด้วย `python work/validate_dashboard.py` และ browser QA ก่อนคัดลอก outputs ไปยังไฟล์ชื่อเดียวกันในโฟลเดอร์นี้.

## Files

```text
index.html
used_car_price_dashboard.html
used_car_price_data.json
used_car_price_monthly.csv
used_car_price_quarterly.csv
used_car_price_yearly.csv
Dashboard ราคารถมือสอง.md
screenshots/
```

## Interaction Rules

- รายเดือน: แสดง `MoM` และ `YoY` เท่านั้น
- รายไตรมาส: แสดง `QoQ` และ `YoY` เท่านั้น
- รายปี: แสดงเฉพาะ `YoY`
- กดจุดบนกราฟแล้วรายละเอียดจะแสดงใต้กราฟนั้น

## Validation

Validated locally on 2026-12-12 (BOT source updated 2026-11-30):

```text
monthly rows: 354
quarterly rows: 120
yearly rows: 30
latest passenger Oct 2026: 82.03
latest truck Oct 2026: 80.20
```
