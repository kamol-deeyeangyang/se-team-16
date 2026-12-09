# Review of docs/ai/backlog-draft.md
Reviewer: M.Kamol Deeyeangyang (product owner). Checked against docs/intent/product.md, the proxy interview and SMART.
Claude commented on its own draft first; the decisions below are the product owner's. Naruechit Boonyoung to read and confirm.

## ตรวจทีละ story

| บรรทัดในร่าง | ปัญหา | ตัดสิน: แก้ ตัด หรือเก็บ |
|---|---|---|
| 11: S1 See what equipment is available now | ตรงกับลำดับ 1 ที่ proxy อยากได้ (สต็อกและสถานะแบบ real-time) วัดผลได้ | เก็บ |
| 19–24: S2 See who holds an item | ตัวอย่างบรรทัด 24 ใช้รหัสนักศึกษาจริง (6810301004) ขัดกับ constraint เรื่องข้อมูลส่วนบุคคล | แก้: เปลี่ยนเป็นรหัสสมมติ 6800000001 |
| 27: S3 Check out an item to a borrower | ตรงกับลำดับ 2 ที่ proxy อยากได้ (ยืมคืนแทน Excel) | เก็บ |
| 35: S4 Enforce the borrowing limits | ตรงกับ Constraints ที่จำกัดโน้ตบุ๊ก 1 เครื่องและอุปกรณ์เสริม 2–3 ชิ้น แต่ intent ยังไม่ได้ตัดสินว่าจำกัด 2 หรือ 3 ชิ้น | เก็บ แต่ถาม proxy ว่าจำกัดอุปกรณ์เสริมกี่ชิ้นแน่ |
| 44: S5 State the purpose for a laptop or expensive board | คำว่า "expensive" ยังไม่มีตัวเลข (Open question ข้อ 1) ทดสอบไม่ได้ ไม่ผ่าน M ของ SMART | แก้: ย้ายไป Icebox จนกว่า proxy จะกำหนดมูลค่า |
| 52: S6 Check in a returned item and record its condition | ตรงกับลำดับ 2 ของ proxy และปัญหาของคืนมาชำรุด | เก็บ |
| 60–66: S7 Email reminder before the due date | assumption ข้อ 3 ตัดสินแทน proxy ว่าเตือนก่อน 1 วัน แต่ proxy บอก 1–2 วัน และ sad path บรรทัด 66 (ส่งซ้ำเมื่อ email service ล่ม) proxy ไม่ได้ขอ | แก้: ใช้ "1–2 วันก่อนครบกำหนด" ตามที่ proxy พูด และเปลี่ยน sad path เป็นกรณีผู้ยืมไม่มีอีเมลสถาบัน |
| 68: S8 Overdue notice and suspension | ตรงกับ Constraints เรื่องระงับสิทธิ์ และลำดับ 3 ของ proxy | เก็บ |
| 76: S9 Reserve an item in advance | ตรงกับ Problem เรื่องไม่มีระบบจอง แต่ assumption ข้อ 5 (กันของจองไว้ 1 วัน) AI คิดเอง | เก็บ แต่ถาม proxy ว่ากันของจองไว้นานเท่าไร |
| 84: S10 Join the waiting list | ร่างทำเครื่องหมายเองว่า NOT IN INTENT เพราะ intent มีแค่ Open question | ตัด: ย้ายไป Icebox |
| 93: S11 Sign in with the institutional account | external integration หลัก (SSO) ตรงกับ Affected users and systems | เก็บ |
| 101: S12 Instructor approval | ขึ้นกับ "high-value" ที่ยังไม่มีตัวเลข เหมือน S5 | แก้: ย้ายไป Icebox จนกว่า proxy จะตอบ |

## ตรวจ assumption

| บรรทัดในร่าง | ตัดสิน |
|---|---|
| 110: asset tag ไม่ซ้ำ | เก็บ ตรงกับคำตอบ proxy ว่าเช็ก Serial/Asset Tag |
| 111: ระยะยืม 3 หรือ 7 วันยังไม่ตัดสิน | เก็บ เป็น Open question อยู่แล้ว |
| 112: เตือนก่อน 1 วัน | แก้ เป็น 1–2 วันตาม proxy |
| 113: ปลดระงับสิทธิ์อัตโนมัติเมื่อคืนครบ | เก็บ ตรงกับ Constraints |
| 114: กันของจองไว้ 1 วัน | ถาม proxy |
| 115: expensive = high-value | ถาม proxy |
| 116: อาจารย์ใช้ลิมิตเดียวกับนักศึกษา | ถาม proxy (Open question ข้อ 5) |

## สรุป
- เก็บ 7 (S1, S3, S4, S6, S8, S9, S11 โดย S4 และ S9 ต้องถาม proxy เพิ่ม), แก้ 2 (S2, S7), ย้ายไป Icebox 3 (S5, S10, S12) รวมแก้ ตัด และย้าย 5 ข้อ เกินขั้นต่ำ 3 ข้อ
- story ที่เข้า Backlog รอ proxy ยืนยัน: 9 ข้อ (S1–S4, S6–S9, S11)
- ลำดับตามคุณค่าต่อลูกค้า: S1, S3, S6, S4, S8, S7, S11, S2, S9
- ครอบคลุม entity (อุปกรณ์ หมวดหมู่ การยืม ผู้ยืม การจอง) บทบาท 2 แบบ (ผู้ยืม เจ้าหน้าที่) และ external integration 2 จุด (SSO และอีเมลสถาบัน)

## คำตอบของ customer proxy (2026-12-09)

ถามตอนยื่น story และเปิด storyboard #2 กับ #3 ให้ดู ไม่จดชื่อจริงของ proxy

| คำถาม | คำตอบของ proxy | ผลต่อ backlog |
|---|---|---|
| S4 (#4): ยืมอุปกรณ์เสริมได้ 2 หรือ 3 ชิ้น | 3 ชิ้น | แก้ sad path ของ #4 เป็นลิมิต 3 ชิ้น |
| S9 (#9): กันของที่จองไว้นานเท่าไร | 7 วัน นับจากวันนัดรับ | แทน assumption ข้อ 5 (1 วัน) ด้วย 7 วัน |
| storyboard #3: ใครเปลี่ยนสถานะ under repair กลับเป็น available | เจ้าหน้าที่เป็นคนตรวจและรับของคืน | story ใหม่ #13 ให้เจ้าหน้าที่ปลดสถานะซ่อม proxy ยืนยันแล้ว เข้า Backlog |
| storyboard #3: ผู้ยืมต้องรับผิดชอบของที่ชำรุดหรือไม่ | ผู้ยืมจ่ายค่าซ่อมเมื่อเสียหายเพราะใช้งานประมาท ถ้าเสื่อมตามสภาพคณะฯ จ่าย ตรงกับที่ proxy ตอบในการสัมภาษณ์ครั้งแรก | เพิ่มใน #3 ว่าการคืนชำรุดบันทึกผู้ยืมและสาเหตุ และเพิ่มใน Constraints ของ intent |

ยังไม่ได้คำตอบ: อาจารย์ใช้ลิมิตเดียวกับนักศึกษาหรือไม่, ระยะยืม 3 หรือ 7 วันขึ้นกับอะไร, มูลค่าที่นับเป็น high-value

ยืนยันแล้ว: customer proxy ยืนยัน story ทั้ง 9 ข้อ (#1–#9) และ story ใหม่ Mark a repaired item available เมื่อ 2026-12-09
