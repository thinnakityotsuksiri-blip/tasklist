# แผนปรับโครงสร้างสเต็ป

## เป้าหมาย
ลดจุดเพิ่มงานที่ทำหน้าที่ซ้ำกัน และเปลี่ยนแอปจากหน้า dashboard เดียวเป็น workspace ที่มีมุมมองชัดเจน ได้แก่ ภาพรวม ปฏิทิน รายงานเดือนนี้ และกิจวัตรจันทร์–ศุกร์ โดยยังใช้ข้อมูลใน browser เดิมและรักษาภาษาไทย/สไตล์ editorial ของโปรเจกต์

## ข้อค้นพบจากการศึกษา
- หมวด To-do ของ Notion มีเทมเพลตจำนวนมากและเน้นระบบที่ประกอบจากฐานข้อมูลเดียวซึ่งกรอง/เชื่อม/แสดงได้หลายมุมมอง มากกว่าการสร้างรายการซ้ำหลายชุด [1]
- เทมเพลต Weekly Recurring Tasks Agenda ให้ผู้ใช้กำหนดกิจกรรม วันในสัปดาห์ และความถี่ซ้ำ แล้วสร้าง agenda จากข้อมูลนั้น [2]
- เทมเพลต Daily & Weekly To-do เน้นการดูรายการรายวัน/รายสัปดาห์และการทำซ้ำของงาน [3]
- หมวด Habit Tracking แสดงแนวทางแยกกิจวัตรออกจาก task ครั้งเดียว และใช้ตัวติดตามรายวัน/สัปดาห์/เดือนเพื่อสรุปความสม่ำเสมอ [4]

## การออกแบบที่เลือก
ใช้สไตล์เดิมของโปรเจกต์: editorial productivity dashboard ที่สงบ กระชับ และมีลำดับชั้นข้อมูลชัดเจน

- **หลักการ:** หนึ่งการกระทำหลักต่อบริบท, ข้อมูลชุดเดียวหลายมุมมอง, สรุปจากข้อมูลจริง, mobile-friendly
- **สี:** ใช้ forest/sage/coral เดิม โดย coral สงวนไว้สำหรับ overdue และสิ่งที่ต้องติดตาม
- **โครงหน้า:** sidebar เป็นตัวเปลี่ยน workspace; ภาพรวมแสดงเฉพาะสิ่งที่ต้องทำตอนนี้; รายงานและกิจวัตรเป็นหน้าของตัวเอง
- **ปฏิสัมพันธ์:** มีปุ่มเพิ่มงานหลักเพียงจุดเดียวในภาพรวม; ถ้าเลือกวันที่ในปฏิทินแล้วกดปุ่มหลัก งานใหม่จะใช้วันที่นั้น; รายการ agenda มีแก้ไขและลบ
- **แอนิเมชัน:** คง motion ที่ละเอียดอ่อนเดิม และปิดทั้ง transition/animation/scroll smooth เมื่อ `prefers-reduced-motion` เป็น reduce
- **โปรไฟล์:** user chip เปิด dialog สำหรับชื่อ รูป avatar และประวัติ/คำแนะนำตัว เก็บใน localStorage

## โครงสร้างและพฤติกรรมที่จะทำ
- `index.html`: เพิ่ม navigation สำหรับ รายงาน และกิจวัตร, แยก report view, routine view, profile dialog และ routine dialog; ลบปุ่มเพิ่มงานซ้ำใน agenda/empty state
- `app.js`: เพิ่ม view switching, monthly report aggregation, profile persistence, routine CRUD/check-off, notification-to-agenda navigation และ `completedAt` สำหรับข้อมูลสรุป
- `styles.css`: เพิ่ม layout สำหรับ report KPI/chart, profile, routine weekday grid และ responsive states โดยใช้โทนเดิม
- `TODO.md`: บันทึก acceptance outcomes ของการปรับโครงสร้างชุดนี้
- `public/manus-routes.json`: คง route `/` เพราะเป็น SPA static route เดียว

## ขอบเขตข้อมูล
ข้อมูล task และ profile/routine เก็บใน localStorage ตามความสามารถเดิมของโปรเจกต์ ไม่เพิ่ม backend หรือ dependency ใหม่ รายงานเดือนนี้คำนวณจาก task ที่มีวันครบกำหนดหรือวันที่สร้างอยู่ในเดือนปัจจุบัน และใช้ `completedAt` เมื่อมีข้อมูลใหม่; ข้อมูลเก่าที่ไม่มี `completedAt` ใช้วันที่ครบกำหนด/วันที่สร้างเป็น fallback

## แหล่งอ้างอิง
[1]: https://www.notion.com/th/templates/category/to-do-lists "รายการสิ่งที่ต้องทำ เทมเพลต — Notion"
[2]: https://www.notion.com/templates/weekly-recurring-tasks-agenda "Weekly Recurring Tasks Agenda — Notion"
[3]: https://www.notion.com/templates/daily-weekly-to-do-312 "Daily & Weekly To-Do — Notion"
[4]: https://www.notion.com/templates/category/habit-tracking "Habit Tracking Templates — Notion"
