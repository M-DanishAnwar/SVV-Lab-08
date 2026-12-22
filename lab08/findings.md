# Agreed Findings (MediTrack SRS)

Meeting time: 12:35 PM to 12:55 PM (20 minutes)
Pair: Student A (Muhammad Danish Anwar, Sp2024-BSSE-016) and Student B

## Comparison of Runs

Both students gave the same Yes or No on all 18 items (2 Yes, 16 No). We talked about four items marked with "?". For CL-001, we agreed R-07 mixes three actions and needs splitting. For CL-011, we agreed R-10 desk booking is not a clear help rule for old patients inside R-08. For CL-014, we agreed a later reminder (R-06) is not an instant booking slip. For CL-018, we agreed R-09 does not tell how long old files stay saved.

## Agreed Real Problems

| Problem ID | Req ID | Problem | What Must Change |
| :--- | :--- | :--- | :--- |
| F-01 | R-07 | Three actions sit in one rule and cancel has no cutoff time. | Split into three rules and add a cancel cutoff hour. |
| F-02 | R-02 | "Quickly" has no number or seconds unit. | Write an exact reply time in seconds. |
| F-03 | R-04, R-05 | Visit length clashes (15 min vs 10 to 30 min). | Keep one clear rule for visit length. |
| F-04 | R-13 | Overdue payment policy words are missing. | Put the exact late payment rules inside this file. |
| F-05 | R-12 | "Normal working hours" has no days or clock times. | Write exact open days and clock hours. |
| F-06 | R-03 | Same-second booking lock rule is missing. | Write how two clicks at once stop a double booking. |
| F-07 | R-06 | Reminder send time is missing. | Write exact hours before a visit and message type. |
| F-08 | R-09 | "Securely" lacks role limits, lock rules, and save years. | Write who reads files, lock rule, and save years. |
| F-09 | R-08 | "User-friendly" has no test rule for old patients. | Write clear help rules like big text or phone booking. |
| F-10 | R-10 | Urgent walk-in patients have no first-turn rule. | Add a priority rule for urgent walk-ins. |
| F-11 | R-02, R-12 | Monday morning rush load is missing. | Write the top user count for Monday mornings. |
| F-12 | R-01 | Instant booking slip is missing after online booking. | Write how a patient gets instant proof after booking. |
| F-13 | Missing | Clinic admin has zero requirements. | Add rules for the admin to set clinic hours and staff. |

## Changes for Checklist v0.2

Add one item checking if R-11 counts urgent walk-ins inside the 3 booking limit.
Add one item checking if R-09 names a clear data lock method.
Rewrite CL-001 so it says "one action" clearly and removes doubt on R-07.

## Advice to CityCare Clinic

Do not sign the contract yet. Ask the software company to fix F-01 to F-13 first, then check the new SRS again.
