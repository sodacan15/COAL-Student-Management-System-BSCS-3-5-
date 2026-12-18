# Enrollment8086 input test matrix

Status: test scripts prepared; not executed in emu8086. Run each scenario using the menu; student records are kept only for the current program run.

## Menu

| Case | Keys / input | Expected result |
|---|---|---|
| M1 valid options | `1`, `2`, `3`, `4`, `5` in separate menu returns | Each option opens the matching operation; `5` exits. |
| M2 low invalid choice | `0` | Invalid choice message, then menu returns. |
| M3 high/non-digit choice | `6`, then `A` | Invalid choice message for each; menu remains usable. |
| M4 extended key | Arrow key | Invalid choice; no crash. Verify emulator behavior for extended keys. |

## Student ID input (current implementation limit)

The current source parses IDs into a 16-bit word and accepts numeric values 1000 through 65535. It does not preserve leading zeroes and cannot accept 65536 through 999999. These tests expose the remaining mismatch with the requested 000000–999999 digit-string IDs.

| Case | Input | Expected/current behavior |
|---|---|---|
| I1 smallest accepted value | `1000` | Accepted if unused. |
| I2 too few digits | `999` | Invalid ID. |
| I3 non-digit | `12A4` | Invalid ID. |
| I4 blank | Enter | Invalid ID. |
| I5 upper word boundary | `65535` | Accepted if unused. |
| I6 above current word range | `65536` | Invalid ID; full requested range is not yet implemented. |
| I7 leading zero form | `01234` then `1234` | Current numeric storage treats these as the same value; exact digit-string uniqueness is not implemented. |
| I8 requested zero forms | `0000`, `00000`, `000000` | Current code rejects values below 1000; these requested IDs are not supported. |
| I9 duplicate | Register ID `1234`, then `1234` | Duplicate ID error. |
| I10 too many digits | `1234567` | Input should be rejected; verify DOS 0Ah truncation behavior in emu8086. |

## Name input

Allowed characters in the revised source: A-Z, a-z, spaces, and periods. Maximum length is 20 characters. The current program does not yet reject a name already stored under a different ID.

| Case | Name | Expected result |
|---|---|---|
| N1 ordinary name | `Juan Dela Cruz` | Accepted. |
| N2 title punctuation | `Mr. Juan Cruz` | Accepted. |
| N3 20 characters | `ABCDEFGHIJKLMNOPQRST` | Accepted without overwriting the next record. |
| N4 21+ characters | `ABCDEFGHIJKLMNOPQRSTU` | Stored name is bounded to 20 characters; confirm exact truncation in emu8086. |
| N5 empty | Enter only | Rejected; asks again. |
| N6 spaces only | `   ` | Rejected; asks again. |
| N7 digits | `Juan2 Cruz` | Rejected; asks again. |
| N8 punctuation | `Juan-Cruz`, `Juan,Cruz`, `Juan!` | Rejected; asks again. |
| N9 duplicate name | Register `Juan Cruz` under two different IDs | Current code accepts the second name; duplicate-name check remains to be implemented. |

## Y/N and scholarship

`READ_YN` accepts only uppercase `Y` or `N`; every other key prints an error and repeats the same prompt.

| Case | Input | Expected result |
|---|---|---|
| Y1 uppercase yes | `Y` | Yes branch. |
| Y2 uppercase no | `N` | No branch. |
| Y3 lowercase | `y`, then `Y` | Error, prompt repeats, then yes branch. |
| Y4 unrelated key | `X`, then `N` | Error, prompt repeats, then no branch. |
| S1 minimum scholarship percent | `Y`, `0` | Scholarship stored at 0%; COR discount is 0. |
| S2 maximum scholarship percent | `Y`, `50` | Accepted; discount is half of tuition plus misc fee. |
| S3 invalid high percent | `Y`, `51`, then `50` | Error and retry; then accepted. |
| S4 nonnumeric percent | `Y`, `ABC`, then `0` | Error and retry; then accepted. |
| S5 no scholarship | `N` | No percent prompt; no discount line. |

## Enrollment / drop

The catalog is numbered 1 through 8 and lists each course number beside its code, title, units, and remaining slots.

| Case | Input sequence | Expected result |
|---|---|---|
| E1 valid enrollment | Register student, choose Enroll, enter ID, choose `1` | CS101 enrollment succeeds; units increase by 3; one slot is used. |
| E2 last catalog item | Enroll course `8` | CS108 can be selected and enrollment updates by 4 units. |
| E3 course below range | `0` | Invalid course; retry/menu choice per error prompt. |
| E4 course above range | `9` | Invalid course. |
| E5 alphabetic course | `A` | Invalid course. |
| E6 blank course | Enter | Invalid course. |
| E7 unknown student | Enter an unregistered valid-range ID | Student not found. |
| E8 duplicate enrollment | Enroll the same course twice while slots remain | Duplicate subject. |
| E9 no slots | Enroll a course for five students, then try it for a sixth | No slots left. |
| E10 exactly 18 units | Enroll courses with units totaling 18 (e.g. 6 + 6 + 6 is not present; use 6 + 6 + 4 + 2 if available) | Accepted only while total stays at or below 18. Current catalog has 6, 6, 4, 3, 3, 3, 3, 2; use 6 + 6 + 4 + 2. |
| E11 over 18 units | From 16 units, select a 3- or 4-unit course | Unit limit exceeded; no slot or unit totals change. |
| D1 valid drop | Drop an enrolled course | Course removed, units decrease, available slots increase. |
| D2 not enrolled | Drop a course not on the student's list | Not enrolled; totals/slots unchanged. |
| D3 invalid drop selection | `0`, `9`, `A`, blank | Invalid course. |

## COR and master summary

| Case | Input/state | Expected result |
|---|---|---|
| C1 COR layout | Student with ID `20261`, name `Juan Dela Cruz`, courses CS101, CS102, CS104 | Clean screen; framed CERTIFICATE OF REGISTRATION heading; ID/name; ruled enrolled-subject list; course rows with unit labels; total units, tuition, misc fee and total. |
| C2 no courses | Registered student with no enrolled subjects | Empty subject list, 0 units, tuition 0, misc 0, total 0. |
| C3 fee arithmetic | 10 units, no scholarship | Tuition 5000, misc 1500, total 6500. |
| C4 scholarship arithmetic | 10 units, 50% scholarship | Discount 3250 on tuition + misc; total 3250. |
| C5 summary yes | Answer `Y` to master summary | Student count and slots left for all eight courses. |
| C6 summary no | Answer `N` | Skip summary and return after pause. |
| C7 summary invalid key | `y`, then `N` | Error and repeated prompt; no branch after uppercase N. |
| C8 unknown COR student | Search unregistered ID | Student not found; no COR printed. |

## Capacity and boundary checks

| Case | Input sequence | Expected result |
|---|---|---|
| B1 ten student records | Register ten unique IDs | All ten fit. |
| B2 eleventh record | Attempt another registration | Student list full. |
| B3 retry after input error | At an error prompt press Enter | Retry current field/operation. |
| B4 leave error flow | At an error prompt press another key | Return to menu. |
| B5 repeated session | Exit and relaunch after registration | Records are lost. Plain-text disk persistence is not implemented. |

## Known gaps before these cases can all pass

- IDs are numeric words limited to 1000..65535; leading-zero spelling and 000000..999999 are not preserved.
- Duplicate names are not rejected.
- Data is memory-only; no TXT load/save is implemented.
- The current implementation must still be assembled and run in emu8086. These are expected outcomes for the test plan, not observed run results.
