# PCAT PM2.5 — วัดประสิทธิภาพเครื่องกรองอากาศ

ใช้ PMS7003 สองตัวบนบอร์ด ESP32-S3 (Smart-PCAT V.3.1.0) วัดฝุ่นที่**ขาเข้า**และ**ขาออก**ของเครื่องกรองอากาศ แล้วส่งค่าผ่าน MQTT ไปแสดงบนแดชบอร์ด ซึ่งคำนวณ % การกรองให้

**แดชบอร์ด:** https://iot.pcat.in.th/PM2.5

## โครงสร้าง

| โฟลเดอร์ | คืออะไร |
|---|---|
| `pcat_pm25/` | เฟิร์มแวร์หลัก (FW 1.2.1) |
| `pcat_pm25_web/` | แอปแดชบอร์ด Node.js + PostgreSQL (Docker) |
| `pms7003_test/` | โปรแกรมทดสอบอ่าน PMS7003 ตัวเดียว |
| `pin_probe/` | นับสัญญาณในแต่ละ GPIO เพื่อหาว่าสาย TX ของเซนเซอร์ต่ออยู่ขาไหน |

## การต่อสาย

| เซนเซอร์ | ESP รับ (RX) | ESP ส่ง (TX) | ไฟเลี้ยง |
|---|---|---|---|
| 1 — ขาเข้า | GPIO21 | GPIO47 | 5V, GND |
| 2 — ขาออก | GPIO39 | GPIO38 | 5V, GND |

ป้ายบนบอร์ด (TX21, RX47, 38RX, 39TX) นับจากฝั่งเซนเซอร์ เช่น ป้าย "TX21" หมายถึงต่อกับขา TX ของ PMS ส่วน ESP รับข้อมูลที่ GPIO21

ขาอื่นที่ใช้: GPIO6 = ปุ่มเข้าโหมดตั้งค่า, GPIO13 = LED, GPIO12 = DONE ของ watchdog TPL5010

## คอมไพล์และอัปโหลด

```
arduino-cli compile --fqbn esp32:esp32:esp32s3:CDCOnBoot=cdc -u -p COM9 pcat_pm25
```

ใช้ไลบรารี PubSubClient ถ้าหลังอัปโหลดบอร์ดค้างอยู่ในโหมดดาวน์โหลด (`boot:0x30`) ให้กดปุ่ม RST

## ตั้งค่าเครื่อง

เครื่องจะเปิดจุด Wi-Fi ชื่อ `PCAT-PM25-<MAC>` (ไม่มีรหัส) เมื่อเกิดกรณีใดกรณีหนึ่ง:
- กดปุ่ม GPIO6 ค้างไว้ตอนเปิดเครื่อง
- ยังไม่เคยตั้ง Wi-Fi
- ต่อ Wi-Fi ไม่ได้

ต่อ Wi-Fi นั้นแล้วเปิด http://192.168.4.1 จะตั้งค่าได้ดังนี้:
- รหัสเครื่อง และชื่อที่แสดงบนแดชบอร์ด
- รอบการส่งข้อมูล (ค่าเริ่มต้น 60 วินาที)
- Wi-Fi
- MQTT: host, port, user, password, topic

เมื่อเครื่องต่อ Wi-Fi ได้แล้ว เปิด `http://<IP เครื่อง>` เพื่อดูค่าสดหรือแก้ค่าได้ และดูข้อมูลแบบ JSON ได้ที่ `/data.json`

## MQTT

| Topic | ข้อมูล |
|---|---|
| `PCAT_PM25/<dev>/data` | ขาเข้า: ค่าเฉลี่ยในรอบ (JSON) |
| `PCAT_PM25/<dev>-2/data` | ขาออก |
| `PCAT_PM25/<dev>/status` | `online` / `offline` (retained) |

ตัวอย่าง payload:

```json
{"dev":"PMC8C9F2","name":"PMC8C9F2 ขาเข้า","pair":"PMC8C9F2","role":"in",
 "pm1":28.8,"pm25":43.6,"pm10":54.3,"cf1":[38,57,62],"cnt":[2323,1875,372,0,0,0],"samples":56}
```

## แดชบอร์ด (`pcat_pm25_web`)

- แอปจะ subscribe `PCAT_PM25/+/data` แล้วบันทึกลงตาราง `pm25_readings` (สร้างให้เอง)
- เครื่องที่ส่ง `pair` และ `role` ตรงกันจะรวมเป็นการ์ดเครื่องกรองใบเดียว % การกรองคำนวณจาก (ขาเข้า − ขาออก) ÷ ขาเข้า
- สีระดับฝุ่นใช้เกณฑ์ PM2.5 ของกรมควบคุมมลพิษ
- API: `GET /PM2.5/api/devices` และ `GET /PM2.5/api/history?dev=&hours=`

ค่า environment ที่ต้องตั้ง: `MQTT_URL`, `MQTT_USERNAME`, `MQTT_PASSWORD`, `MQTT_PREFIX` (ค่าเริ่มต้น `PCAT_PM25`), `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`, `PORT` (ค่าเริ่มต้น 3102), `SWAP_PAIRS` (รหัสเครื่องคั่นด้วย `,` ที่ติดเซนเซอร์สลับกัน ระบบจะสลับขาเข้า/ขาออกตอนแสดงผล รวมถึงข้อมูลย้อนหลังด้วย)

```
docker build -t pcat-pm25-web:1.0 pcat_pm25_web
docker run -d --name pcat-pm25-web --restart unless-stopped -p 127.0.0.1:3102:3102 --env-file .env pcat-pm25-web:1.0
```

ฝั่ง Apache ต้องเพิ่ม `ProxyPass /PM2.5 http://127.0.0.1:3102/PM2.5` ไว้**ก่อน**บรรทัด `ProxyPass /`
