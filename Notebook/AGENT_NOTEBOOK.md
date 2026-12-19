# Student Enrollment System (emu8086) - Living Document

**Version:** 0.7.1 | **Last updated:** 2026-12-20 (rev 10)
**Maintained by:** AI and human, both | **Curated by:** Lawrence (final say on every decision)

---

## Agent Instructions: read this first, every session

You are helping build a class project. The human designs and decides; you write the assembly.

> **This is your notebook.** You don't remember anything between sessions. This file is the only memory you have. Whatever isn't written here is lost to the next session.
> - Update it as you work, not just at the end.
> - Write for a stranger. Name labels, arrays and offsets exactly.
> - Record every decision and why.
> - Keep it tidy: fix stale lines, prune noise, never let it contradict itself.

1. **Read this whole file first**, then do only the next step in Anchor 5.
2. **Order of authority** (higher wins): (1) the guidelines PDF, (2) this notebook including the human's decisions, (3) the flowchart for control flow and the sample screenshots for wording/layout. If sources disagree, follow the higher one and log it. Don't settle an Open Question yourself. Ask.
3. **Work one routine at a time**, never the whole program at once.
4. **Per routine:** say in plain words what it does (registers in/out, data touched, jumps that matter) → write it → write a short test script (exact keys, expected output, one bad input) → self-test → hand it over with the result → fix only what failed → tick it and update `CODE_GUIDE.md`.
5. **Self-test (mode A, see Anchor 1):** the agent can now assemble and run the program itself. Save real evidence (screenshot or pasted output). When a test matches a deliverable (registration, enrollment, unit limit error, drop, fee calculation), screenshot it into `screenshots/`, named for the test (`shot-register-ok`, `shot-unit-limit`, ...). Never edit or fake output.
6. **Hard rules:**
   - Follow the data layout in Anchor 1. Don't add, rename or resize an array without asking.
   - Integer arithmetic only (`MUL`, `ADD`, `SUB`, `SHR` for the 50% discount).
   - Every string read is bounded by its slot. Every input is validated before it is stored.
   - One `.asm` file. No drive-by rewrites or renames.
   - Don't state emu8086 or 8086 behavior as fact unless verified. Mark it `to verify`.
   - The `.asm` and the `.txt` stay identical: after any change, regenerate the `.txt` as an exact copy.
7. **Signals:** `GO` = start the next phase; `FIX: <what>` = fix only that, then a new test script; `HOLD` = stop; `FINAL` = last checks and bump this doc to 1.0.0. Anything else is not a signal.

### Scope: the agent only codes
In scope: the `.asm`/`.txt`, comments, `CODE_GUIDE.md`, test scripts, self-tests, keeping this notebook current. Out of scope: the PDF report and the zip (the human makes those). The agent can capture screenshots on request; the human places them in the report.

### Keep it human (plain, student-style assembly)
Short everyday names, one job per routine. Comments per the standard below. Plain instructions over tricks, no macros. Add nothing the guidelines didn't ask for. The human decides on AI-assistance rules.

### Commenting standard
File header (arrays, offset formulas, register conventions), routine header (`PURPOSE`/`IN`/`OUT`/`USES`/`JUMPS`), a comment on every jump (when taken), every address calculation (formula), every bit operation (mask meaning), and every register that changes job. Short, present tense, no banner lines.

### Code guide (`CODE_GUIDE.md`)
Still missing. When written: program overview, data map, register conventions, one entry per routine (walk-through + register/memory trace table with real values), and scenario walk-throughs for the five deliverable tests.

---

## Anchor 1 - Identity & Context

### Who and what
- COAL final project: Student Enrollment System in 8086 assembly. Zip name: `Lastname_Firstname_Enrollment8086.zip`.
- Authority: `Final Project Guidelines - BATCH 2.pdf` in `Notebook\`. The meeting notes (kept in the earlier revisions) add: duplicate prevention, error handling, validation, no buffer overflow, 18-unit cap, discount guard, certificates as a table, and "how to not break the format".

### Hard constraints (from the guidelines)
- emu8086, Intel 8086, 16-bit, DOS console program with a continuous menu, entirely in memory.
- Low-level x86 only: BIOS/DOS interrupts and structured subroutines. Fees with integer arithmetic.
- Exit with `INT 21h`, `AH = 4Ch`.
- Parallel arrays with predictable offset math. The PDF suggests: `STUDENT_IDS DW 10 DUP(0)`, `STUDENT_NAMES DB 200 DUP('$')`, `STUDENT_UNITS DB 10 DUP(0)`, `ENROLLED_MASK DB 10 DUP(0)`, `COURSE_UNITS DB 3, 4, 3, 3, 2`, `COURSE_SLOTS DB 5, 5, 5, 5, 5`.

### Current data layout (approved deviations from the PDF layout)
- `STUDENT_IDS DB 60 DUP(0)` - 6 text chars per ID, offset = index * 6, empty slot = first byte 0.
- `STUDENT_NAMES DB 210 DUP('$')` - 21-byte slots (20 chars + `$`), offset = index * 21.
- `STUDENT_UNITS DB 10 DUP(0)`, `ENROLLED_MASK DW 10 DUP(0)` (bit i = course i+1), `SCHOLAR_FLAG`/`SCHOLAR_PCT DB 10 DUP(0)`.
- Catalog: `COURSE_COUNT EQU 5` (see Anchor 2). `COURSE_UNITS`, `COURSE_SLOTS`, `COURSE_CAP` are 10-byte arrays, only the first 5 entries are used.

### Assembler and environment
- **emu8086 4.08** at `C:\emu8086` (default templates in `C:\emu8086\inc\`). Build output: `C:\emu8086\MyBuild\Enrollment8086.exe` plus `.list`, `.symbol`, `.debug`, `.~asm`.
- **DOSBox-X** at `C:\DOSBox-X\dosbox-x.exe` (SDL1 build) to run the built `.exe` like a normal DOS machine.
- **Self-test mode: A (agent can build and run)** - verified 2026-12-20:
  - *Assemble:* launch `emu8086.exe <file.asm>`, then trigger `assembler -> compile` by sending `WM_COMMAND` (menu item id 114) to the editor window with `SendMessage`. It takes ~47 s (6 passes for 1600+ lines) and opens a modal `assembler status` dialog. Click its `run` button, then `Save` in the Save As dialog; that writes the `.exe` to `MyBuild`.
  - The dialog warns `entry point not set!` - **bogus**, the MZ header has `CS:IP` set (verified). Ignore it.
  - *Run in DOSBox-X:* `dosbox-x.exe -conf <conf> -c "mount c <folder>" -c "c:" -c "ENROLL.EXE"`.
  - *Capture:* `PrintWindow` cannot capture the DOSBox SDL surface; `CopyFromScreen` works only while the window is raised (`SetWindowPos HWND_TOPMOST`). Posted key messages do NOT reach DOSBox-X (SDL1); real `SendKeys` do, once the window has focus (a mouse click gives it focus).
  - The emu8086 emulator's `emulator screen (80x25 chars)` window CAN be captured with `PrintWindow`.
- **Previous mode B history:** before 2026-12-20 the agent could not run the program and desk-checked with a hand-written 8086 interpreter (Node, INT 21h/10h stubs - NOT emu8086).

### Deliverables
One zip `Lastname_Firstname_Enrollment8086.zip` with: (1) the `.asm` (clean, modular, commented), (2) the `.txt` copy (human's added requirement, identical content), (3) the `.pdf` technical documentation: flowchart + sample test screenshots (registration, enrollment, unit limit error, drop, fee calculation). Working doc: `CODE_GUIDE.md`.

### Project files and folders
- `Notebook\` - guidelines PDF, test checklist PDF, this notebook, `SYSTEM FLOWCHART PICS\` (six PNGs made by the human).
- `Enrollment8086\` - `Enrollment8086.asm`, `Enrollment8086.txt` (identical copy), `TEST_CASES.md` (agent's input matrix), `screenshots\` (the human's), `CODE_GUIDE.md` (missing).
- `Screenshots\` - the human's test captures from DOSBox-X (2026-12-20), one subfolder per LMS sheet: `Register\` (0-6), `Catalog\` (1), `Drop Subject\` (1, 2, 3+4, 5.1, 5.2), `COR\` (1-5).
- **Repository:** `https://github.com/sodacan15/COAL-Student-Management-System-BSCS-3-5-`. Branch `main` = submission deliverables only; `developmentFiles` = the whole folder (notebook, flowchart, guidelines, sources). Local folder stays on `developmentFiles`.

---

## Anchor 2 - Concept & Living Narrative

### What this is
A console Student Enrollment System in 8086 assembly: register students (text ID + name), enroll and drop subjects (unit cap, duplicates, slots), compute tuition/misc/scholarship discount, print a Certificate of Registration (COR) and an optional Master Summary. Every screen clears first, shows a framed title, and waits for a key after each operation.

### Current program spec (2026-12-20)
- **Catalog (5 courses, 5 slots each)** - matches the LMS catalog table:

| # | Code | Subject | Units | Slots |
|---|---|---|---|---|
| 1 | CS101 | Introduction to Computing | 3 | 5 |
| 2 | CS102 | Assembly Language | 4 | 5 |
| 3 | CS103 | Data Structures | 3 | 5 |
| 4 | CS104 | Computer Organization | 3 | 5 |
| 5 | CS105 | Discrete Mathematics | 2 | 5 |

- **Student ID:** text, **4-6 digits**, leading zeros significant (`0000`, `00000` and `0` are different IDs; `0` is now rejected, `0000` is valid). Empty slot = zero first byte.
- **Name:** up to 20 chars, letters/space/`.` only, at least one letter, spaces normalized, duplicates rejected case-insensitively regardless of ID.
- **Check order:** register = valid ID -> under 10 records -> duplicate ID -> name. Enroll = student found -> valid course -> slots left -> not duplicate -> units + course <= 18. Drop = student found -> valid course -> was enrolled.
- **Fees:** tuition = units x 500; misc = 1500 if units >= 1; scholarship flag + percent (0-50) stored at registration; discount = (tuition + misc) x pct / 100 (32-bit `MUL`/`DIV`); total = tuition + misc - discount.
- **COR:** clear screen, framed title, ID/name, rule, numbered subject rows, rule, units, tuition, misc, scholarship, discount, total. Then the optional Master Summary.
- **Errors** keep the screen and offer `Press Enter to retry, any other key for menu...`.
- **⚠ Unit-limit risk:** with this catalog a student can hold at most 3+4+3+3+2 = 15 units, so the 18-unit error is UNREACHABLE. The deliverable screenshot for "unit limit error handling" cannot be produced unless the catalog or the cap changes. Tell the human.
- **⚠ Test-sheet note:** an LMS test row asks for ID `123` to be rejected "if the implementation enforces the 4-6 digit requirement" - with the 4-6 rule it IS rejected, as intended.

### Required operations (guidelines checklist)
All six are implemented (menu, register, enroll, drop, fees/COR, exit). The menu was human-verified in emu8086 on 2026-12-16 and agent-run on 2026-12-20.

### Flowchart (six PNGs, the human's)
- **01 Main loop:** init, menu 1-5, invalid -> message, dispatch, 5 exits via `INT 21h` `AH=4Ch`.
- **02 Register:** ID 4-6 digits -> records < 10 -> no duplicate -> name (bounded) -> store -> OK.
- **03 Enroll:** found -> catalog -> valid course -> slots -> no duplicate -> unit cap -> commit.
- **04 Drop:** found -> list enrolled -> valid course -> enrolled -> reverse commit.
- **05 COR/Fees:** found -> COR header -> rows per mask bit -> units, tuition, misc, scholarship/discount -> total -> optional summary.
- **06 Fees/Exit:** tuition = units x 500, misc only if units >= 1, discount = total x pct / 100 (pct 0-50), fixed-width right-aligned table.

### Reference sample output (guidelines, condensed)
Menu header `8086 STUDENT ENROLLMENT SYSTEM`, entries `[1]`-`[5]`, prompt `Enter Choice:`. Register: ID + name prompts then `[OK] Operation completed successfully.` Enroll: `--- AVAILABLE COURSES ---`, `CS102 - Assembly Lang (4u) | Slots: 5`, `Select Course Number (1-5):`, `[OK] Enrolled in CS102 (4 units). Current Load: 4/18 units.` Drop: `[OK] Dropped CS102. Remaining Load: 0/18 units.` COR: ID, name, subjects, `Total Units : 10`, `Tuition Fee : 5000 (10 units x 500)`, `Misc. Fee : 1500`, `TOTAL AMOUNT : 6500`. Arithmetic: 10 x 500 + 1500 = 6500; worst case 18 x 500 + 1500 = 10500 fits a 16-bit word.

### Open Questions
1. **Format breaking:** partly addressed by fixed-width right-aligned COR columns. Other hypotheses (missing CR LF, missing `$`, stray buffered input) untested.
2. **Zip contents:** the PDF lists `.asm` and `.pdf`; the `.txt` is assumed to go in too.
3. **Drop screen:** the flowchart lists enrolled subjects before the prompt; the sample screenshot goes straight to the prompt. The program follows the flowchart.
4. **Error wording:** no wording is specified; the program uses `[ERROR] <label>` mirroring `[OK]`.

### Decisions in force
- 2026-12-15: submission needs the `.txt` copy. Names: `Enrollment8086.asm` / `.txt`.
- 2026-12-16: name up to 19 chars by the flowchart; now 20 chars, 21-byte slots (2026-12-18).
- 2026-12-16: Master Summary is the Y/N step at the end of option 4; menu stays at 5 items.
- 2026-12-16: check orders as listed above (flowchart).
- 2026-12-16: fee constants 500/unit, misc 1500, pct 0-50; COR fixed-width right-aligned.
- 2026-12-16: scholarship is asked at registration and stored per student (`SCHOLAR_FLAG`, `SCHOLAR_PCT`); the COR applies it.
- 2026-12-16: UI uses loops (`PRINT_BORDER`, `MENU_ITEM_PTRS`).
- 2026-12-18: text IDs, leading zeros significant, empty slot = zero first byte.
- 2026-12-18: names allow letters, spaces, `.`; duplicate names rejected across IDs.
- 2026-12-18: TXT persistence was added and removed the same day (in-memory only, as the PDF requires).
- 2026-12-18: COR clears the screen, then user info, subjects, fees, improved summary.
- **2026-12-20: the ID rule is 4-6 digits again (guidelines), on the human's request. This supersedes the 2026-12-18 decision that any 1-6 digit ID is accepted. Text IDs and leading zeros stay.**
- **2026-12-20: the catalog is the 5-course table above (CS101-CS105, 5 slots each), per the LMS catalog screenshot. This supersedes the 10-course varied catalog of 2026-12-18.**

### Build plan
Phases 1-4 (helpers, menu/register, enroll/drop, fees/COR): done. Phase 5 (documentation): comment pass done, flowchart done, screenshots received for the 4 LMS sheets (the unit-limit one is blocked), zip open.

### Test status
- Interpreter tests T1-T21 passed on 2026-12-18 (hand-written 8086 interpreter, NOT emu8086).
- 2026-12-20: assembled in emu8086 (6 passes) and run: menu displays in the emu8086 emulator and in DOSBox-X. No full test sheet executed in a real emulator yet.
- Official test sheets (LMS form): Register Student Profile (6 rows), Course Catalog table, Drop Subject (5 rows), COR/Summary (5 rows). `TEST_CASES.md` is the agent's own matrix and still says "1-6 digits" for IDs - update it if the human wants.
- 2026-12-20: the human ran and captured all four official sheets in DOSBox-X; the PNGs are in `Screenshots\` (spot-checked by the agent: Register 1, Catalog 1 and COR 1 match their rows).

---

## Anchor 3 - Erratum Log

*Fact corrections, newest first.*

```
#### [ERR-01] catalog size - 2026-12-20
- Prior Claim: the catalog has 10 varied courses
- Ground Truth: the project spec requires 5 courses (CS101-CS105, 5 slots each); the program now uses them
- Source: LMS catalog table screenshot (human-provided) + GUIDELINES §2.2
```

## Anchor 4 - Pivot Log

*Direction or scope changes, newest first.*

- **2026-12-20:** ID rule 1-6 -> **4-6 digits** (guidelines); catalog 10 -> **5 courses**. Trigger: human request to match the guidelines and the LMS catalog.
- **2026-12-18:** TXT memory removed (in-memory only again). Trigger: human request.
- **2026-12-18:** text IDs, 20-char names, varied catalog, reordered COR, improved Master Summary. Trigger: human revision list.
- **2026-12-16:** scholarship moved to registration. Trigger: human request.
- **2026-12-16:** UI/UX overhaul (cleared screens, frames, loops, pauses, retry). Trigger: human requests.

## Anchor 5 - Continuity Handoff

- **Current state:** Notebook v0.7.1 (2026-12-20). The program has a 5-course catalog and the 4-6 digit ID rule, is assembled successfully and runs in both the emu8086 emulator and DOSBox-X. The human's test screenshots for all four LMS sheets are in `Screenshots\`. `CODE_GUIDE.md` is still missing. Phase 5: zip and PDF are the open items. Anchor 8: 5 of 26 achieved.
- **Known caveat:** with 5 courses the max load is 15 units, so the 18-unit error cannot be triggered - the unit-limit deliverable screenshot is blocked unless the human changes the catalog or the cap.
- **Next step:** finish the PDF report with the screenshots and make the zip. After that: `CODE_GUIDE.md` and Open Questions 1-4.

## Anchor 6 - Denoise Log

| Date | What was pruned | Why |
|------|-----------------|-----|
| 2026-12-20 | Superseded MEMORY.TXT section condensed to one pivot line; repeated interpreter-test paragraphs merged; settled Open Questions cut; flowchart transcription compressed; changelog oldest entries shortened | v0.7.0 denoise pass requested by the human, stale 1-6/10-course text removed |
| 2026-12-18 | Pending change request replaced by the implemented summary; settled numeric ID-range question marked superseded | request done, stale to-dos mislead |
| 2026-12-17 | Five repeated test-checklist paragraphs merged; stale placeholders replaced; unused template block removed | readability |

## Anchor 7 - Changelog

- **v0.7.1 (2026-12-20):** Recorded the human's test screenshots for the four LMS sheets (`Screenshots\`).
- **v0.7.0 (2026-12-20):** ID rule back to 4-6 digits; 5-course catalog; real build/run recorded (mode A); DOSBox-X and emu8086 automation steps documented; denoise pass.
- **v0.6.2 (2026-12-19):** remote revision compared and merged (strict Y/N, COR styling, test matrix); 7+ digit ID truncation fixed; `TEST_CASES.md` added.
- **v0.6.1 (2026-12-18):** TXT memory removed.
- **v0.6.0 (2026-12-18):** program revision (text IDs, 20-char names, varied courses, COR, summary, TXT memory), interpreter test results.
- **v0.5.0 (2026-12-17):** denoise, checklist ticks, repo recorded, pivot entries.
- **v0.4.0 (2026-12-16):** flowchart added and transcribed, decisions from it.
- **v0.3.0 (2026-12-15):** self-test modes, commenting standard, code guide rules, environment details.
- **v0.2.0 (2026-12-15):** agent instructions, decisions, test data, Anchor 8.
- **v0.1.0 (2026-12-15):** initial fill from the guidelines and meeting notes.

## Anchor 8 - Requirements Checklist

Status: ⬜ open · 🔶 agent-tested (own run) · ✅ verified (human confirmed). Source: guidelines PDF and meeting notes.

| # | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| 1 | Continuous main menu (5 options) | Guidelines §2 | ✅ | Human ran it in emu8086 (12-16); agent ran it (12-20, emu8086 + DOSBox-X) |
| 2 | Register: ID + name up to 20 chars | Guidelines §2.1 | ✅ | Human ran it in emu8086 (12-16) |
| 3 | 5 to 10 student records in parallel arrays | Guidelines §2.1 | ⬜ | |
| 4 | Duplicate Student IDs rejected | Guidelines §2.1 | ⬜ | |
| 5 | String input bounded, no overflow | Guidelines §2.1 | ⬜ | |
| 6 | Catalog shows 5 subjects with code, units, slots | Guidelines §2.2 | 🔶 | Agent run 12-20: catalog screen lists all 5 |
| 7 | Enroll by course index | Guidelines §2.2 | ⬜ | |
| 8 | Max 18 units enforced | Guidelines §2.2 | ⬜ | Code is in place but unreachable with the 5-course catalog (max 15) |
| 9 | No duplicate enrollment | Guidelines §2.2 | ⬜ | |
| 10 | Slots decrement; blocked at 0 | Guidelines §2.2 | ⬜ | |
| 11 | Drop restores slot, deducts units | Guidelines §2.3 | ⬜ | |
| 12 | Tuition = units x rate | Guidelines §2.4 | ⬜ | |
| 13 | Misc fee only if >= 1 subject | Guidelines §2.4 | ⬜ | |
| 14 | Scholarship discount guarded | Guidelines §2.4 | ⬜ | |
| 15 | COR table by Student ID | Guidelines §2.5 | ⬜ | |
| 16 | Master Summary | Guidelines §2.5 | ⬜ | |
| 17 | Exit INT 21h AH=4Ch | Guidelines §2.6 | ⬜ | |
| 18 | Source commented per standard | Guidelines §4.1 | ⬜ | |
| 19 | System flowchart | Guidelines §4.2 | ✅ | Six PNGs received 12-16 |
| 20 | Test screenshots (5 deliverables) | Guidelines §4.2 | 🔶 | Human's captures 2026-12-20 for register, catalog, drop, COR (`Screenshots\`); unit-limit one is blocked (see Anchor 2) |
| 21 | Zip with .asm, .txt, .pdf | Guidelines §4 | ⬜ | |
| 22 | `.txt` copy identical to `.asm` | Human 12-15 | ✅ | SHA-256 match check, agent (re-verify after every edit) |
| 23 | Assembler/environment details | Human 12-15 | ✅ | emu8086 4.08 at `C:\emu8086`, templates in `inc` |
| 24 | `CODE_GUIDE.md` per routine with trace | Human 12-15 | ⬜ | Missing |
| 25 | Scenario walk-throughs for 5 tests | Human 12-15 | ⬜ | |
| 26 | Code matches the flowchart (routines, order, error returns) | Flowchart | ⬜ | |

**Summary: 5 of 26 achieved.**
