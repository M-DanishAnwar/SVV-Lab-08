# Individual Checklist Run A

Student: Student A (Muhammad Danish Anwar, Sp2024-BSSE-016)
Start time: 12:00 PM
End time: 12:25 PM

| ID | Item | Answer | Evidence | Where question came from |
| :--- | :--- | :--- | :--- | :--- |
| CL-001 | Does each requirement contain only one "shall" or "may" statement? | No | R-07 has three actions (cancel, update schedule, notify). | Rule: Clear |
| CL-002 | Is every requirement free of vague words like "quickly", "user-friendly", "securely", "normal", "policy"? | No | R-02, R-08, R-09, R-12, R-13 use vague words. | Rule: Clear |
| CL-003 | Does every time rule state an exact number with a clock unit? | No | R-02 has no number; R-12 has no hours; R-06 has no hours. | Rule: Testable |
| CL-004 | Could a pass/fail test be written for every requirement? | No | R-02, R-08, R-09, R-12, R-13 cannot be tested cleanly. | Rule: Testable |
| CL-005 | Does the document give only one rule for how long each visit lasts? | No | R-04 says 15 minutes but R-05 says 10 to 30 minutes. | Rule: Free of contradictions |
| CL-006 | Does the document include the real overdue payment rules named in R-13? | No | R-13 names a clinic policy but gives no policy words. | Rule: Complete |
| CL-007 | Does the document explain how same-second clicks stop double bookings? | No | R-03 gives no lock rule for two clicks at the same second. | Risk: Double bookings |
| CL-008 | Does the document say how many hours before a visit a reminder goes out? | No | R-06 says "before appointments" with no hours number. | Risk: Forgotten appointments |
| CL-009 | Does the document give a cutoff time for canceling a visit? | No | R-07 lets a patient cancel at any time with no limit. | Risk: Missed visit money loss |
| CL-010 | Does the document list which user roles can open private medical records? | No | R-09 does not name who can read medical files. | Risk: Private medical info |
| CL-011 | Does the document give a testable help rule for old patients? | No | R-08 says "user-friendly" with no real help rule. | Risk: Old patients left out |
| CL-012 | Does the document let urgent walk-in patients jump ahead of normal visits? | No | R-10 allows walk-ins but gives no urgent priority rule. | Risk: Urgent walk-ins left out |
| CL-013 | Does the document give a peak user count for busy Monday mornings? | No | Missing: no rule says how many users click on Monday morning. | Risk: Busy Monday mornings |
| CL-014 | Does the document say how a patient gets a booking slip right after booking? | No ? | R-01 leaves out booking slip; unsure if R-06 counts. | User: Patient |
| CL-015 | Does the document let doctors see their own day plan? | Yes | R-14 lets doctors view their daily schedule. | User: Doctor |
| CL-016 | Does the document let reception staff book visits for walk-in patients? | Yes | R-10 lets receptionists book walk-in patients. | User: Receptionist |
| CL-017 | Does the document let the clinic admin change the clinic open times? | No | Missing: no rule mentions the clinic admin at all. | User: Clinic administrator |
| CL-018 | Does the document say how long old patient records stay saved? | No | R-09 says "stored" but gives no years or delete date. | User: Data protection officer |
