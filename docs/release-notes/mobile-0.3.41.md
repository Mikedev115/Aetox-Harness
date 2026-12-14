# Aetox Mobile Android 0.3.41

วันที่ 14 ธันวาคม 2026

ไฟล์ Markdown (.md) บนมือถือวาดภาพได้เหมือนแชทแล้ว — เปิดเอกสารที่มีไดอะแกรม SVG การ์ด panel หรือกล่องพับ `<details>` เห็นครบแบบเดียวกับบน PC

แอปเช็กอัปเดตเองจาก `mobile-latest.json` วันละครั้ง ไม่ผูกกับรุ่น Windows

## แก้

- **ไฟล์ .md ไม่ถูกกรองเหลือข้อความล้วน** — ทางเปิดไฟล์ยังใช้ allowlist เก่าที่ตัด svg
  panel และ details ทิ้ง ตอนนี้เดินท่อเดียวกับแชท (liftDrawings, confineDrawing,
  inkUnpaintedText) และยังกันลิงก์ รูป และฟอร์มที่โหลดเองได้เหมือนเดิม
- **ไดอะแกรมเส้นกล่องในไฟล์ไม่ขาดช่วง** — บล็อกที่มีตัวอักษร box-drawing ได้ line-height
  1.22 และปิด ligature ให้เส้น │ ├ └ ต่อกัน

## ต้องใช้

Android 10 ขึ้นไป · ติดตั้งทับ 0.3.40 ได้ (คีย์เซ็นเดิม `c6330d76…`)

## APK

`aetox-mobile-android-test.apk` — SHA-256
`34E629F2AB7974F0D57C43064B94AB2DA890AACC11083E00754EE3B2FFEA252D`
