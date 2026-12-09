# Intent: Manage faculty equipment borrowing and returns with real-time availability, reservations, and automated reminders
Author: Kamol Deeyeangyang and Naruechit Boonyoung, for the customer proxy (equipment staff of the faculty). Status: draft.

## Problem
Currently, equipment borrowing and returns are managed through Google Forms or paper records alongside Excel spreadsheets. Staff must manually check Excel to determine equipment availability, making real-time tracking difficult.
Overdue returns are common, requiring staff to follow up manually through chat or ask instructors for assistance. There is also no reservation system, so borrowers may arrive only to discover that the equipment they need is unavailable.

## Proposed outcome
Users can view equipment availability in real time and identify who currently holds each item.
Technical staff can process borrowing and return transactions, record equipment conditions, and manage reservations without relying on manual spreadsheets.
Borrowers receive email reminders before the due date and notifications when their equipment is overdue.

## Affected users and systems
- Borrowers: Students, instructors, and faculty personnel. External individuals are not permitted to borrow equipment.
- Technical Staff: Responsible for approving borrowing requests, managing equipment records, and processing returns.
- Approving Instructors: Provide authorization when equipment is borrowed for off-campus use or when borrowing high-value equipment.
- Institutional SSO: Google or Microsoft authentication for institutional account verification.
- Institutional Email: Used to send borrowing confirmations, due-date reminders, and overdue notifications.
- Application: A web-based application is expected, although the implementation may initially follow a basic Java-based approach similar to L3.

## Constraints
- General equipment can be borrowed for 3–7 days.
- Laptops can be borrowed for one academic semester.
- Each student may borrow only one laptop at a time.
- Students may borrow 2–3 accessory items at a time.
- Students borrowing laptops or expensive development boards must specify the purpose of use.
- Overdue borrowers are temporarily suspended from borrowing privileges until all outstanding equipment is returned.
- No monetary fines are imposed for overdue returns.
- Borrowers pay the repair cost of damage caused by careless use; normal wear is repaired by the faculty.
- Personal information collection must be minimized. Only institutional student/staff IDs and institutional email addresses should be stored.
- External individuals are not eligible to borrow equipment.

## Open questions
- What monetary value defines expensive or high-value equipment, and when is instructor approval required?
- What determines whether general equipment can be borrowed for 3 or 7 days?
- How long does borrowing suspension last, and who is authorized to reinstate borrowing privileges?
- Should the waiting list apply to all equipment categories or only laptops?
- How many items may instructors borrow at a time?
- Should reservations require staff approval before being confirmed?
- How far in advance should email reminders be sent before the due date?
