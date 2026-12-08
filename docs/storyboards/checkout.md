# Storyboard: ยืมของ (Check out an item)

Story: [#2 Check out an item](https://github.com/kamol-deeyeangyang/se-team-16/issues/2) (S3 ใน `docs/ai/backlog-draft.md`)
ผู้ใช้: เจ้าหน้าที่เทคนิค (technical staff) ที่เคาน์เตอร์ห้องอุปกรณ์
สถานะ story: รอ proxy ยืนยัน

> As a technical staff member
> So that every loan is recorded without a spreadsheet
> I want to check out an available item to a borrower with a due date set by the item's category

ข้อมูลในภาพเป็นข้อมูลสมมติทั้งหมด รหัสผู้ยืม 6800000001 ตามที่ `backlog-review.md` กำหนด และเก็บแค่รหัสกับอีเมลสถาบันตาม Constraints

## Happy path: ยืม Raspberry Pi ที่ว่างอยู่

### Frame 1: นักศึกษามาที่เคาน์เตอร์

นักศึกษายื่นบัตรและบอกว่าต้องการยืม Raspberry Pi เจ้าหน้าที่เปิดหน้า Check out

```
+------------------------------------------------+
| Equipment Room > Check out                     |
|------------------------------------------------|
| Borrower ID : [ 6800000001        ] [Find]     |
| Asset tag   : [                   ] [Find]     |
|                                                |
|                                  [Check out]   |
+------------------------------------------------+
```

### Frame 2: ระบบแสดงผู้ยืมและของ

เจ้าหน้าที่กรอกรหัสผู้ยืมและสแกน asset tag `RPI-004` ระบบดึงข้อมูลผู้ยืม (ชื่อไม่แสดง เก็บแค่รหัสและอีเมลสถาบัน) และสถานะของ

```
+------------------------------------------------+
| Borrower : 6800000001                          |
|            6800000001@<institution email>      |
|            Holding: 0 laptop, 1 accessory      |
|------------------------------------------------|
| Item     : RPI-004  Raspberry Pi 5             |
| Category : Development board                   |
| Status   : (o) available                       |
| Due date : 15 Dec 2026  (set by category)      |
|                                  [Check out]   |
+------------------------------------------------+
```

### Frame 3: กด Check out

ระบบบันทึกการยืม เปลี่ยนสถานะเป็น "on loan" และแสดงวันคืน ไม่ต้องเปิด Excel

```
+------------------------------------------------+
|  [OK] RPI-004 checked out to 6800000001        |
|       Status : on loan                         |
|       Due    : 15 Dec 2026                     |
|                                                |
|                               [Next borrower]  |
+------------------------------------------------+
```

### Frame 4: ผลที่คนอื่นเห็น

ในหน้ารายการอุปกรณ์ (story #1) RPI-004 แสดง "on loan, due 15 Dec" ทันที ผู้ยืมได้อีเมลยืนยันการยืมที่อีเมลสถาบัน

## Sad path: ของถูกยืมไปแล้ว

### Frame S1: สแกนของที่ไม่ว่าง

เจ้าหน้าที่สแกน `RPI-002` ซึ่งมีคนยืมอยู่

```
+------------------------------------------------+
| Item     : RPI-002  Raspberry Pi 5             |
| Status   : (x) on loan, due 12 Dec 2026        |
|------------------------------------------------|
|  [!] Item is not available                     |
|                                                |
|                       [Check out] (disabled)   |
+------------------------------------------------+
```

### Frame S2: เลือกของชิ้นอื่น

ระบบไม่บันทึกการยืม สถานะของ RPI-002 ไม่เปลี่ยน เจ้าหน้าที่ดูรายการ (story #1) แล้วเลือก Raspberry Pi ชิ้นที่ว่าง แล้วกลับไป Frame 2

## สิ่งที่ storyboard นี้ยังไม่ตัดสิน

- ระยะยืม 3 หรือ 7 วันขึ้นกับอะไร (Open question ใน intent) ในภาพใช้ 7 วันเป็นตัวอย่างเท่านั้น
- การเช็กลิมิตโน้ตบุ๊ก/อุปกรณ์เสริมเป็นของ story #4 และการปฏิเสธผู้ยืมที่ถูกระงับสิทธิ์เป็นของ story #5 จึงไม่อยู่ในภาพนี้
- การยืมผ่านการจองล่วงหน้าเป็นของ story #9
