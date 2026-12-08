# Storyboard: คืนของ (Check in an item and record its condition)

Story: [#3 Check in an item and record its condition](https://github.com/kamol-deeyeangyang/se-team-16/issues/3) (S6 ใน `docs/ai/backlog-draft.md`)
ผู้ใช้: เจ้าหน้าที่เทคนิค (technical staff) ที่เคาน์เตอร์ห้องอุปกรณ์
สถานะ story: รอ proxy ยืนยัน

> As a technical staff member
> So that the next borrower gets a working item and damage is on record
> I want to check in a returned item and record its condition (good, damaged)

ข้อมูลในภาพเป็นข้อมูลสมมติทั้งหมด รหัสผู้ยืม 6800000001

## Happy path: คืนโน้ตบุ๊กในสภาพดี

### Frame 1: ผู้ยืมนำของมาคืน

ผู้ยืมนำโน้ตบุ๊ก `NB-012` มาคืนที่เคาน์เตอร์ เจ้าหน้าที่เปิดหน้า Check in แล้วสแกน asset tag

```
+------------------------------------------------+
| Equipment Room > Check in                      |
|------------------------------------------------|
| Asset tag : [ NB-012            ] [Find]       |
|------------------------------------------------|
| Item      : NB-012  Laptop                     |
| Borrower  : 6800000001                         |
| Due       : end of semester 2/2569 (on time)   |
+------------------------------------------------+
```

### Frame 2: ตรวจสภาพและเลือก "good"

เจ้าหน้าที่เปิดเครื่อง ตรวจคีย์บอร์ด จอ และอแดปเตอร์ แล้วเลือกสภาพ

```
+------------------------------------------------+
| Condition : (o) good   ( ) damaged             |
| Note      : [                              ]   |
|                                                |
|                                  [Check in]    |
+------------------------------------------------+
```

### Frame 3: บันทึกการคืน

ระบบปิดการยืม เปลี่ยนสถานะเป็น "available" และ NB-012 ยืมต่อได้ทันที

```
+------------------------------------------------+
|  [OK] NB-012 checked in (good)                 |
|       Status : available                       |
|       Borrower 6800000001 now holds 0 items    |
|                                  [Next item]   |
+------------------------------------------------+
```

### Frame 4: ผลที่คนอื่นเห็น

ในหน้ารายการอุปกรณ์ (story #1) NB-012 แสดง "available" ผู้ยืมคนถัดไปเห็นว่ามีโน้ตบุ๊กว่างโดยไม่ต้องเดินมาถาม

## Sad path: คืนของที่ชำรุด

### Frame S1: เจอคีย์บอร์ดเสีย

ตอนตรวจสภาพ เจ้าหน้าที่พบว่าคีย์บอร์ดบางปุ่มไม่ทำงาน จึงเลือก "damaged" และเขียนหมายเหตุ

```
+------------------------------------------------+
| Condition : ( ) good   (o) damaged             |
| Note      : [ keyboard fails               ]   |
|                                                |
|                                  [Check in]    |
+------------------------------------------------+
```

### Frame S2: ของเข้าสถานะซ่อม

ระบบปิดการยืม บันทึกสภาพและหมายเหตุไว้กับการยืมครั้งนี้ และเปลี่ยนสถานะเป็น "under repair"

```
+------------------------------------------------+
|  [OK] NB-012 checked in (damaged)              |
|       Status : under repair                    |
|       Note   : keyboard fails                  |
|  NB-012 cannot be checked out until repaired.  |
+------------------------------------------------+
```

### Frame S3: ไม่มีใครยืมของเสียไปได้

ถ้าเจ้าหน้าที่คนอื่นสแกน NB-012 ในหน้า Check out (storyboard `checkout.md`) ระบบจะแสดง "Item is not available" เพราะสถานะไม่ใช่ "available" และหน้ารายการอุปกรณ์แสดง NB-012 เป็น "under repair"

## สิ่งที่ storyboard นี้ยังไม่ตัดสิน

- ใครเปลี่ยนสถานะจาก "under repair" กลับเป็น "available" หลังซ่อมเสร็จ ยังไม่มี story
- ผู้ยืมต้องรับผิดชอบความเสียหายหรือไม่ intent ระบุแค่ว่าไม่มีค่าปรับกรณีคืนช้า ต้องถาม proxy
- ถ้าคืนช้า การปลดระงับสิทธิ์เมื่อคืนครบเป็นของ story #5
