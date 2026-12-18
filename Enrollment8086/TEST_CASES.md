# Enrollment8086 input test matrix

Status: prepared from the source; not yet executed in emu8086. Student records live only in memory for the current run.

Catalog used below: 10 courses, `[n]` is the number to type.

| # | Code | Title | Units | Slots |
|---|---|---|---|---|
| 1 | CS101 | Intro to Computing | 3 | 5 |
| 2 | CS102 | Assembly Language | 4 | 5 |
| 3 | CS103 | Data Structures | 3 | 4 |
| 4 | CS104 | Computer Organization | 6 | 2 |
| 5 | MATH101 | Discrete Mathematics | 3 | 5 |
| 6 | GE101 | Purposive Communication | 2 | 5 |
| 7 | PE101 | Physical Education | 2 | 5 |
| 8 | PHYS101 | Physics for Computing | 6 | 3 |
| 9 | CS105 | Operating Systems | 6 | 3 |
| 10 | CS106 | Database Systems | 3 | 4 |

## Menu

| Case | Keys / input | Expected result |
|---|---|---|
| M1 valid options | `1`, `2`, `3`, `4`, `5` in separate menu returns | Each option opens the matching operation; `5` exits. |
| M2 low invalid choice | `0` | Invalid choice message, menu returns. |
| M3 high / non-digit choice | `6`, then `A` | Invalid choice message for each; menu stays usable. |
| M4 extended key | Arrow key | Invalid choice; no crash (verify emulator behavior for extended keys). |

## Student ID input

Rule: 1-6 digits as text. Leading zeros count, so `01234`, `1234`, `0`, `0000` and `00000` are five different IDs. `0` is a valid ID. Empty, non-digit and 7+ digit entries are rejected. No 16-bit limit: `999999` is valid.

| Case | Input | Expected result |
|---|---|---|
| I1 ordinary | `1234` | Accepted if unused. |
| I2 zero | `0` | Accepted if unused. |
| I3 zero forms | `0000`, `00000` | Both accepted and stored as different students. |
| I4 leading zero | `01234`, then `1234` | Both accepted; duplicate check treats them as different. |
| I5 maximum | `999999` | Accepted if unused. |
| I6 seven digits | `1234567` | Invalid ID error (overflow probe), asks again. |
| I7 non-digit | `12A4` | Invalid ID error. |
| I8 blank | Enter only | Invalid ID error. |
| I9 space inside | `12 34` | Invalid ID error. |
| I10 duplicate | Register `1234`, then `1234` again | Duplicate ID error. |

## Name input

Rule: up to 20 characters, letters, spaces and `.` only, at least one letter. Leading and repeated spaces are normalized. A name already stored under another ID is rejected (case-insensitive).

| Case | Name | Expected result |
|---|---|---|
| N1 ordinary | `Juan Dela Cruz` | Accepted. |
| N2 title punctuation | `Mr. Juan Cruz` | Accepted. |
| N3 20 characters | `ABCDEFGHIJKLMNOPQRST` | Accepted without touching the next record. |
| N4 21+ characters | `ABCDEFGHIJKLMNOPQRSTU` | Bounded to 20 characters. |
| N5 empty | Enter only | Rejected; asks again. |
| N6 spaces only | `   ` | Rejected; asks again. |
| N7 digits | `Juan2 Cruz` | Rejected; asks again. |
| N8 other punctuation | `Juan-Cruz`, `Juan,Cruz`, `Juan!` | Rejected; asks again. |
| N9 duplicate name | Register `Juan Cruz`, then `juan cruz` under another ID | Rejected as a duplicate name. |
| N10 spacing | `  Juan   Cruz  ` | Accepted and stored as `Juan Cruz`. |

## Y/N and scholarship

`READ_YN` accepts `Y`/`y` and `N`/`n`; any other key prints an error and repeats the same prompt.

| Case | Input | Expected result |
|---|---|---|
| Y1 yes | `Y` | Yes branch. |
| Y2 no | `N` | No branch. |
| Y3 lowercase | `y`, `n` | Same branches as uppercase. |
| Y4 unrelated key | `X`, then `N` | Error, prompt repeats, then no branch. |
| S1 minimum | `Y`, `0` | Scholarship stored at 0%; COR discount is 0. |
| S2 maximum | `Y`, `50` | Accepted; discount is half of tuition plus misc fee. |
| S3 too high | `Y`, `51`, then `50` | Error and retry; then accepted. |
| S4 non-numeric | `Y`, `ABC`, then `0` | Error and retry; then accepted. |
| S5 none | `N` | No percent prompt, no discount line. |

## Enrollment / drop

| Case | Input sequence | Expected result |
|---|---|---|
| E1 valid enrollment | Register, Enroll, ID, course `1` | CS101 enrolled, +3 units, one slot used. |
| E2 last course | Register, Enroll, ID, course `10` | CS106 enrolled. |
| E3 below range | `0` | Invalid course. |
| E4 above range | `11` | Invalid course. |
| E5 alphabetic | `A` | Invalid course. |
| E6 blank | Enter | Invalid course. |
| E7 unknown student | Enter an unregistered ID | Student not found. |
| E8 duplicate | Enroll the same course twice while slots remain | Duplicate subject. |
| E9 no slots | Enroll 2 students in course `4`, try a third | No slots left (CS104 has 2 seats). |
| E10 exactly 18 | Enroll courses `4`, `8`, `9` (6+6+6) | Accepted, load 18/18. |
| E11 over 18 | From 18 units, enroll any course | Unit limit exceeded; units and slots unchanged. |
| D1 valid drop | Drop an enrolled course | Course removed, units decrease by its units, one slot returns. |
| D2 not enrolled | Drop a course not on the list | Not enrolled; totals unchanged. |
| D3 invalid drop | `0`, `11`, `A`, blank | Invalid course. |
| D4 drop-then-reenroll | Drop a course, enroll it again | Works; units and slots return to the prior values. |

## COR and master summary

| Case | Input / state | Expected result |
|---|---|---|
| C1 layout | Student with ID `20261`, name `Juan Dela Cruz`, courses CS101 + CS102 | Clean screen, framed `CERTIFICATE OF REGISTRATION`; ID and name; rule; numbered subject rows; rule; units, tuition, misc fee, scholarship, discount, total. |
| C2 no courses | Registered student, no subjects | 0 units, tuition 0, misc 0, total 0. |
| C3 arithmetic | 10 units, no scholarship | Tuition 5000, misc 1500, total 6500. |
| C4 scholarship | 10 units, 50% | Discount 3250, total 3250. |
| C5 summary yes | Answer `Y` | Student count, total units, total tuition, and all 10 course rows with slots and enrolled counts. |
| C6 summary no | Answer `N` | Skip summary, pause, return. |
| C7 invalid key | `X`, then `N` | Error and repeated prompt, then no branch. |
| C8 unknown COR student | Unregistered ID | Student not found; no COR printed. |

## Capacity and boundary checks

| Case | Input sequence | Expected result |
|---|---|---|
| B1 ten records | Register ten unique IDs | All ten fit. |
| B2 eleventh record | Register another | Student list full. |
| B3 retry after an error | Press Enter at the error prompt | Retry the current field/operation. |
| B4 leave the error flow | Press another key | Return to the menu. |
| B5 relaunch | Exit and run again | Records are gone: the program is in-memory only by design. |
| B6 slots | After several enroll / drop cycles | Slot counts stay between 0 and the starting capacity. |
| B7 units | After any enroll / drop mix | Total units never exceed 18. |

## Known gaps

- The program has not been assembled or run in emu8086 yet (agent self-test mode B: desk-checked only).
- Deliverables still pending on the human's side: the `.pdf` technical documentation (flowchart is done, screenshots are not) and the submission zip.
- Intentional deviations from the PDF's suggested layout: text IDs instead of `DW`, 21-byte name slots, `DW` course mask, and a 10-course catalog.
