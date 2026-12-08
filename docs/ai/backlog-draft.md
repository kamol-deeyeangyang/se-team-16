Tool: Claude Opus 5.5 (Claude Code, desktop app)
Date: 2026-12-08
Prompt: docs/ai/backlog-prompt.txt

# Product backlog draft: faculty equipment borrowing

Source: docs/intent/product.md (draft). Stories marked **[NOT IN INTENT]** go beyond what the intent asks for.

## Stories

### S1. See what equipment is available now
As a borrower
So that I do not walk to the equipment room only to find nothing left
I want to see every item with its category and status (available, on loan, under repair)

- Happy: Given 3 laptops, 1 on loan and 1 under repair, when I open the equipment list, then I see 1 laptop as available.
- Sad: Given every laptop is on loan, when I open the list, then every laptop shows "on loan" with its due date and none shows "available".

### S2. See who holds an item
As a technical staff member
So that I can answer "where is this laptop?" without opening Excel
I want to look up an item by its asset tag and see the current borrower and due date

- Happy: Given laptop "NB-012" is on loan to student 6810301004 due 15 Dec, when I look up "NB-012", then I see that borrower and that due date.
- Sad: Given no item has tag "NB-999", when I look up "NB-999", then I see "No item with this asset tag".

### S3. Check out an item to a borrower
As a technical staff member
So that every loan is recorded without a spreadsheet
I want to check out an available item to a borrower with a due date set by the item's category

- Happy: Given an available Raspberry Pi, when I check it out to a student, then its status becomes "on loan" and the due date is within 3–7 days.
- Sad: Given the item is already on loan, when I try to check it out, then the system refuses with "Item is not available".

### S4. Enforce the borrowing limits
As a technical staff member
So that the faculty's rules apply to every loan without me counting by hand
I want the system to refuse a loan that breaks the laptop or accessory limit

- Happy: Given a student holds no laptop, when I check out one laptop to them, then the loan is accepted.
- Sad: Given a student already holds 1 laptop, when I check out a second laptop, then the system refuses with "Only one laptop per student".
- Sad: Given a student already holds 3 accessories, when I check out a fourth, then the system refuses with "Accessory limit reached".

### S5. State the purpose for a laptop or expensive board
As a student borrower
So that staff know why I need a costly item
I want to enter the purpose of use when I borrow a laptop or an expensive development board

- Happy: Given I borrow a laptop with purpose "Course 310-2205 project", when staff check it out, then the loan stores that purpose.
- Sad: Given I leave the purpose empty, when staff check out a laptop, then the system refuses with "Purpose is required".

### S6. Check in a returned item and record its condition
As a technical staff member
So that the next borrower gets a working item and damage is on record
I want to check in a returned item and record its condition (good, damaged)

- Happy: Given a laptop on loan, when I check it in as "good", then its status becomes "available".
- Sad: Given a laptop on loan, when I check it in as "damaged" with the note "keyboard fails", then its status becomes "under repair" and it is not available to borrow.

### S7. Email reminder before the due date
As a borrower
So that I return equipment on time
I want an email to my institutional address before my loan is due

- Happy: Given my loan is due on 15 Dec, when the reminder job runs on the reminder day, then one email is sent to my institutional address.
- Sad: Given the email service is down, when the reminder job runs, then the failure is logged and the reminder is retried on the next run.

### S8. Overdue notice and suspension
As a technical staff member
So that I stop chasing overdue borrowers by chat
I want an overdue borrower to get an email notice and lose borrowing rights until every item is back

- Happy: Given a loan is one day past due, when the overdue job runs, then the borrower gets an overdue email and is marked suspended.
- Sad: Given a suspended borrower, when I try to check out any item to them, then the system refuses with "Borrower is suspended until all items are returned".

### S9. Reserve an item in advance
As a borrower
So that I am sure the equipment is there when I come
I want to reserve an available item for a pickup date

- Happy: Given an available Raspberry Pi, when I reserve it for tomorrow, then it shows "reserved" and no one else can check it out.
- Sad: Given the item is on loan until 20 Dec, when I try to reserve it for 18 Dec, then I see "Not available until 20 Dec".

### S10. Join the waiting list for an unavailable item
As a borrower
So that I get the item as soon as someone returns it
I want to join a waiting list when the item I need is on loan

- Happy: Given every laptop is on loan, when I join the waiting list, then I see my position in the queue.
- Sad: Given I am already on the waiting list for laptops, when I join again, then I see "You are already on the waiting list".
- **[NOT IN INTENT]** The intent lists the waiting list only as an open question.

### S11. Sign in with the institutional account
As a borrower
So that only faculty members can borrow and I do not create a new account
I want to sign in with my institutional Google or Microsoft account

- Happy: Given I have an institutional account, when I sign in through SSO, then I see the equipment list.
- Sad: Given I sign in with a personal (non-institutional) account, when SSO returns, then I see "Only institutional accounts may borrow equipment".

### S12. Instructor approval for off-campus or high-value loans
As an approving instructor
So that costly equipment leaves the room only for a sound reason
I want to approve or reject a loan request for off-campus use or high-value equipment

- Happy: Given a student requests a high-value board for off-campus use, when I approve, then staff can check it out.
- Sad: Given the request has no approval, when staff try to check it out, then the system refuses with "Instructor approval required".

## Assumptions not in the intent
1. Each item has a unique asset tag that staff can type in (S2).
2. The due date is set automatically from the item's category; the exact length of 3 or 7 days is not decided (S3).
3. The reminder is sent once, one day before the due date (S7); the intent does not say how far ahead.
4. Suspension ends automatically when the last overdue item is returned (S8).
5. A reservation is held for one day after the pickup date and then released (S9).
6. "Expensive" and "high-value" mean the same group of items, flagged by staff (S5, S12).
7. Instructors and faculty personnel follow the same limits as students unless told otherwise (S4).

## Areas of concern
- The value that makes an item "high-value" is an open question, so S5 and S12 cannot be tested until the proxy decides it.
- The intent mentions a web application but also plain Java like L3; the first iteration should test the rules through domain classes before any web page.
- SSO (S11) and email (S7, S8) are external services; tests need fakes for both, and the team must not commit real credentials.
- Only institutional IDs and emails may be stored; the borrower's name and phone number must not appear in any record.
- S1 and S2 depend on S3 and S6 to change an item's status, so they should be estimated and ordered with that in mind.
