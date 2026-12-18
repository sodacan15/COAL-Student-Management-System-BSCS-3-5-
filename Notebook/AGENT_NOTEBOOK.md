# Student Enrollment System (emu8086) - Living Document

**Version:** 0.6.0 | **Last updated:** 2026-12-18 (rev 6)
**Maintained by:** AI and human, both | **Curated by:** Lawrence (final say on every decision)

---

## Agent Instructions: read this first, every session

You are helping build a class project. The human designs and decides; you write the assembly.

> **This is your notebook.** You don't remember anything between sessions. This file is the only memory you have. Whatever isn't written here is lost to the next session.
> - Update it as you work, not just at the end. Never end a session with Anchor 5 out of date.
> - Write for a stranger. State facts plainly and name labels, arrays and offsets exactly.
> - Record every decision and why, especially anything the guidelines didn't specify.
> - Keep it tidy. Fix stale lines, prune through Anchor 6, never let it contradict itself.

1. **Read this whole file first.** Then read Anchor 5 and do only its Next step.
   - **Reading Check, before any code (first session only).** Without writing code: (a) quote the six operations from Section 2 of the guidelines word for word; (b) list the six arrays from Section 3 with their exact definitions; (c) list the deliverables from Section 4; (d) say which files you could and could not open (the PDF text, the sample screenshots, the meeting notes image); (e) read all six flowchart images, restate each subroutine's control flow in your own words, compare it with the text transcription in Anchor 2, and report any difference. If you can't open a file, say so plainly. Never paraphrase from memory or guess. Then stop and wait. The human checks your answer against the originals.
   - **Setup Check, after the Reading Check passes (first session only).** Find out whether you can run emu8086 yourself: is it installed, can you launch it, and can you assemble and run a blank program and read the console output? Report exactly what worked and what didn't. Don't assume emu8086 has a command-line or automation mode. Mark it `to verify` and tell the human to check emu8086's documentation. Also ask the human for the emu8086 version and the folder holding the `.asm` file. Record the result in Anchor 1 as **Self-test mode A** (you can run it) or **Self-test mode B** (you can't, so you hand-trace). Propose, don't act, on anything that needs a decision.
2. **Order of authority** (higher wins): (1) the guidelines PDF, (2) this notebook, including the human's decisions on the Open Questions, (3) the flowchart for control flow (which checks run, in what order, where each error returns) and the sample output screenshots for message wording and layout. When sources disagree, follow the higher one and log it in Anchor 3. If the flowchart and the screenshots disagree on something the user sees, tell the human. If the code and the flowchart disagree, tell the human and don't redraw or silently change either one. Don't settle an Open Question yourself. Ask.
3. **Work one phase at a time**, in the order in Anchor 2. Inside a phase, work one routine at a time (for example `PRINT_STR`, then `READ_NUM`), never the whole program at once.
4. **The vibe loop, for every routine:**
   1. Say in plain words what it does, which registers carry its input and output, which variables it touches, and which jumps matter. Wait for the human's nod only if you are making a choice the guidelines don't cover.
   2. Write the routine (and any new `.DATA` lines) as a block the human can paste into the `.asm`. Say exactly where it goes.
   3. Write a short test script: the exact keys to press and the exact output expected, including one bad input.
   4. **Self-test before handing over.**
      - **Mode A:** assemble and run the routine in emu8086 with the test script. Save the real console output (text or screenshot). If it fails, fix it and retest. Don't hand over code that failed its own test. After 3 failed attempts on the same routine, stop and report what you tried.
      - **Mode B:** walk through the code by hand for each test input, showing register and memory values step by step. Label the result "desk-checked, not run" so the human knows it was never executed.
   5. Hand the routine to the human with the test script and your self-test result, stating the mode. Never describe a desk-check as a run. The human runs it in emu8086 and reports the real result (exact error text or a screenshot).
   6. If it failed on the human's run, fix only that routine and repeat from step 3. If it passed: tick the box, write or update the routine's entry in `CODE_GUIDE.md`, refresh the `.txt` copy, and move on.
5. **After every phase:** overwrite Anchor 5, append to any log that applies (Anchors 3, 4, 7), update Anchor 8, check that every finished routine has a `CODE_GUIDE.md` entry and that the `.txt` matches the `.asm`, then stop and wait for a signal. Don't start the next phase on your own.
   - Mode A: after your own passing run, mark the item 🔶 (agent-tested). It becomes ✅ only after the human confirms a passing run. Mode B: leave it ⬜ until the human confirms. Never mark an item you haven't verified. Unfinished items go in Anchor 5.
   - Output you cite as evidence must be real and pasted as it appeared. Never edit, trim to look cleaner, or invent console output.
   - When a test matches a deliverable (registration, enrollment, unit limit error, drop, fee calculation), tell the human to screenshot it into a `screenshots/` folder, named for the test (`shot-register-ok`, `shot-unit-limit`, ...). Never edit or fake output.
6. **Hard rules:**
   - Follow the data layout in Anchor 1. Don't add, rename or resize an array without asking.
   - Integer arithmetic only (`MUL`, `ADD`, `SUB`, and `SHR` for the optional 50% discount).
   - Every string read is bounded by the slot size. Every input is validated before it is stored.
   - One `.asm` file. Don't touch anything outside the current phase's routines. No drive-by rewrites or renames.
   - Don't state emu8086 or 8086 behavior as fact unless the guidelines say it. Mark it `to verify` and say where the human can check (emu8086's help, the `INT 21h` function list, the 8086 instruction reference).
   - No preloaded student records unless the human asks. Test data is typed in through the menu.
   - The `.asm` and the `.txt` stay identical. After any change to the `.asm`, regenerate the `.txt` as an exact copy. Never edit them separately.
   - One routine per flowchart subroutine (Register Student, Enroll Subject, Drop Subject, View COR/Fees), named to match, so the code and the code guide line up with the flowchart. Helper routines (print, read, number conversion) aren't in the flowchart and don't need to be. Each red error box in the flowchart prints its own message and then returns to the main menu.

### Scope: the agent only codes
The human is here to code, and the agent's job is the code side only.
- **In scope:** the `.asm` file, the `.txt` copy, the comments, `CODE_GUIDE.md`, the test scripts, self-tests, and keeping this notebook current.
- **Out of scope:** the flowchart, the PDF report, the screenshots and the zip. The human makes those. The agent says what to screenshot (rule 5) and keeps `CODE_GUIDE.md` ready for the report, but doesn't produce the report itself.

### Keep it human (plain, student-style assembly)
This is a graded student project, not a showcase.
- Short, everyday names: `READ_NUM`, `FIND_STUDENT`, `CALC_FEES`. One job per routine.
- Comment by the Commenting standard below. Skip only the trivial lines it names in point 7.
- Plain instructions over tricks. No macros or unusual directives unless the human asks.
- Add nothing the guidelines didn't ask for (no extra menu items, sorting, sound).
- Check your course's rules on AI assistance. That call is the human's, not the agent's.

### Commenting standard
The guidelines grade the comments: register usage, memory offsets and jump conditions must be explained. Comments start with `;` and use plain wording.
1. **File header** at the top of the `.asm`: project name, what the program does in two or three lines, platform (emu8086, 8086), the `.DATA` arrays with their offset formulas (for example `STUDENT_NAMES: offset = index * 20`), and the register conventions the whole program follows.
2. **Routine header** above every routine, with these labels: `PURPOSE`, `IN` (registers and variables read), `OUT` (registers and variables written), `USES` (registers it changes, and whether it saves them with `PUSH`/`POP`), `JUMPS` (the conditions it branches on, in words).
3. **Every jump gets a comment** saying when it is taken, for example `JNE NEXT ; taken if the course is not already enrolled`.
4. **Every address calculation gets a comment** with the formula and what it points to, for example `; SI = index * 20 = start of this student's name slot`.
5. **Every bit operation gets a comment** with the mask and its meaning, for example `TEST AL, 04h ; bit 2 set means enrolled in course 3`.
6. **When a register takes a new job, say so**, for example `; CX now counts the characters left to read`.
7. Plain moves and increments need no comment unless the value matters for the explanation.
8. Short, present tense, no filler, no decorative banner lines.

### Code guide (`CODE_GUIDE.md`)
A working document the agent keeps beside the `.asm`. It explains how the program works so the human can write the report and explain the mechanism. Write each entry when its routine passes, not at the end.

**File structure**
1. Program overview: the main loop in plain words, matching the flowchart.
2. Data map: one entry per `.DATA` item with its purpose, size, offset formula and a worked example with real numbers.
3. Register conventions: what each register carries across routines.
4. Routine entries (format below).
5. Scenario walk-throughs: an end-to-end trace for each of the five deliverable tests (registration, enrollment, unit limit error, drop, fee calculation).

**Routine entry format**
- Name, label, and the purpose in one or two plain sentences
- Inputs, outputs, registers changed
- Data touched (arrays and offsets)
- Step-by-step walk-through: numbered, each step tied to an instruction or a small group of instructions, saying in words what changed
- Register and memory trace: a table for one worked example with concrete numbers
- Jumps: what each conditional jump tests and what happens each way
- Edge cases handled (duplicate ID, full table, 0 slots, overflow)

**Trace rules**
- One row per instruction that moves or changes a value. Show the destination register's new value, the flags that matter (`ZF`, `CF`, `SF`), and any memory cell that changed.
- Write each move as a direction in words: `AX <- STUDENT_IDS[2]` means the word at index 2 is copied into AX.
- Show values in hex and decimal together, for example `4F25h (20261)`. Show masks in binary, for example `ENROLLED_MASK[0]: 00000000b -> 00000010b`.
- Call out implicit register use: `MUL` and `DIV` touch `AX` and `DX`.
- Every value must be real. Mode A: read from the emu8086 run, and say it came from the run. If emu8086 has a step view that shows registers and flags (to verify in its documentation), use it. Mode B, or any value worked out by hand: label it `hand-computed`. Never invent a value.
- Format example only, not the required algorithm:

| Step | Instruction | Register change | Note |
|---|---|---|---|
| 1 | `INT 21h` (after `MOV AH, 01h`) | `AL = 32h` | key '2' arrives as its ASCII code |
| 2 | `SUB AL, 30h` | `AL = 02h (2)` | ASCII digit becomes the number 2 |

### Signals
The human ends a phase or approves a step with one of these exact messages. Anything else ("looks good", "next") is not a signal. Keep waiting. If unsure, ask.

| Signal | What you do |
|---|---|
| `GO` | Start the next phase or routine in the build plan |
| `FIX: <what>` | Fix only what the human named, then give a new test script |
| `HOLD` | Don't continue. The human wants to change something first |
| `FINAL` | Run the last checks (comment pass, Anchor 8 complete, deliverables list) and bump this doc to 1.0.0 |

### How to maintain this doc
- Anchors 1 and 2: editable notes, update freely.
- Anchors 3, 4, 6, 7: append-only logs, newest first. Never delete an entry, mark it superseded.
- Anchor 5: overwritten every phase. It is "you are here", not history.
- Anchor 8: tick items as they are verified (rule 5).

---

## Anchor 1 - Identity & Context

*Continuously maintained blob. Append, edit and reorganize freely as new notes come in. Not a form to fill once.*

### Who and what
- Student final project for the COAL course (named "coal project" in the meeting notes). Individual submission as far as the guidelines show: the zip name is `Lastname_Firstname_Enrollment8086.zip`.
- Source of the requirements: `Final_Project_Guidelines_-_BATCH_2.pdf` (titled "FINAL PROJECT GUIDELINES: STUDENT ENROLLMENT SYSTEM (EMU8086)"). It is the strict spec. Where this notebook and the PDF disagree, the PDF wins until the instructor says otherwise.
- Meeting notes (verbatim, from a screenshot), kept here so nothing gets smoothed over:

```
coal project notes
- duplicate prevention
- error handling
- validate
- prevent buffer overflow from reading strings

course catalog
- max unit load (3-4-6 units)
- per subj (4-4)
- max 18 units overall
- slot availability (capacity - 1)

other stuffs:
- error proof for discount part (scholarship)
- store in other registers, calculate discount

certificates
- table (for easier viewing)

problem
- how to not break the format (format breaking)
```

### Hard constraints (from the guidelines)
- Target platform: emu8086 microprocessor emulator, Intel 8086, 16-bit.
- Console program with a continuous main menu, entirely in memory (no files, no database).
- Low-level x86 only: BIOS/DOS interrupts and structured subroutines. Fees use integer arithmetic (`MUL`, `ADD`, `SUB`); `SHR` is the suggested way to do a 50% discount.
- Exit must return to DOS with `INT 21h`, `AH = 4Ch`.
- Data segment uses parallel arrays (or fixed-width blocks) for predictable offset math. The guidelines suggest this layout:

| Array | Definition | Purpose |
|---|---|---|
| STUDENT_IDS | `DW 10 DUP(0)` | Up to 10 16-bit IDs, 0 = empty slot |
| STUDENT_NAMES | `DB 200 DUP('$')` | 10 records x 20 bytes, offset = index * 20 |
| STUDENT_UNITS | `DB 10 DUP(0)` | Total enrolled units per student |
| ENROLLED_MASK | `DB 10 DUP(0)` | Bitmask of enrolled courses (bits 0 to 4 = courses 1 to 5) |
| COURSE_UNITS | `DB 3, 4, 3, 3, 2` | Units for 5 predefined courses |
| COURSE_SLOTS | `DB 5, 5, 5, 5, 5` | Available seats per course |

- Tip from the guidelines: the 8-bit bitmask with `TEST`, `OR`, `AND` makes check, add and drop fast.

### Assembler and environment
- **Tool:** emu8086, the 8086 microprocessor emulator named in the guidelines. The human is using emu8086, not MASM, TASM or NASM. Don't use syntax or directives from another assembler unless it is verified for emu8086.
- **Target CPU:** Intel 8086, 16-bit. Use only 8086 registers (`AX BX CX DX SI DI BP SP` and their 8-bit halves). No 32-bit registers. If you want an instruction that might not exist on the 8086, mark it `to verify` first.
- **Number range:** a 16-bit register holds 0 to 65535 unsigned. A 16-bit `MUL` leaves the 32-bit product in `DX:AX`, and a 16-bit `DIV` leaves the quotient in `AX` and the remainder in `DX`. Watch these implicit registers and show them in the code guide.
- **emu8086 version:** 4.08, installed at `C:\emu8086` (found 2026-12-16; the human should confirm)
- **Default source header:** emu8086's default templates are in `C:\emu8086\inc\`: `0_com_template.txt` (`org 100h` ... `ret`), `1_exe_template.txt` (`data segment` / `stack segment dw 128 dup(0)` / `code segment`, sets DS and ES, exits with `mov ax, 4c00h / int 21h`, `end start`), plus bin and boot templates. The project will likely use the exe-style multi-segment template.
- **Self-test mode:** **B** (hand trace). emu8086's integrated assembler has no documented command-line mode (`to verify` in emu8086's docs), and the agent cannot read the emulator's GUI screen output in this session. The agent desk-checks; the human runs emu8086 and reports the real result.
- **Source files:** one `.asm` file plus a `.txt` copy (see Deliverables).

### Deliverables
One zip named `Lastname_Firstname_Enrollment8086.zip` containing:
1. Source code (`.asm`): cleanly formatted, modular, thoroughly commented. Comments must explain register usage, memory offsets and jump conditions.
2. A `.txt` copy of the same source (the human's added requirement, 2026-12-15). Identical content to the `.asm`.
3. Technical documentation (`.pdf`): a system flowchart (main menu and subroutines, high level, made by the human) and sample test case screenshots of emu8086 console output covering registration, enrollment, unit limit error handling, dropping a course, and fee calculation.

Working document, not a separate submission unless the human says so: `CODE_GUIDE.md`, the explanation of how the program works, which feeds the PDF report.

### Project files and folders
- **`Notebook/` folder:** holds the guidelines PDF (`Final Project Guidelines - BATCH 2.pdf`), which is the instruction guide for this project. Path: `C:\Users\admin\Desktop\COAL SMS\Notebook\`
- **Flowchart:** made by the human, not the agent. Status: added (2026-12-16). Six PNGs: `01_Main_Program_Loop.png`, `02_Register_Student.png`, `03_Enroll_Subject.png`, `04_Drop_Subject.png`, `05_View_COR_and_Fees.png`, `06_Fee_Computation_and_Exit.png`. Path: `C:\Users\admin\Desktop\COAL SMS\Notebook\SYSTEM FLOWCHART PICS\`. A text transcription is in Anchor 2.
- **Repository:** `https://github.com/sodacan15/COAL-Student-Management-System-BSCS-3-5-` (2026-12-16). Branch `main` holds only the submission deliverables (the `.asm` at the root, the `.pdf` when ready); branch `developmentFiles` holds the whole folder (notebook, flowchart, guidelines, `.txt`). Local folder stays on `developmentFiles`.
- **Source:** `C:\Users\admin\Desktop\COAL SMS\Enrollment8086\Enrollment8086.asm` and its `.txt` copy
- **`CODE_GUIDE.md`:** beside the `.asm` in `Enrollment8086\`
- **`screenshots/`:** the human's emu8086 screenshots and the agent's saved run output, in `Enrollment8086\screenshots\`

---

## Anchor 2 - Concept & Living Narrative

*Continuously maintained blob. Add sub-sections as the subject reveals them. Strike through old text instead of deleting it, and log meaningful changes in Anchor 4.*

### What this is
A console Student Enrollment System in 8086 assembly. It registers students, lets them add and drop subjects under rules (unit cap, no duplicates, slot capacity), computes tuition and fees, and prints a Certificate of Registration (COR) and an optional Master Summary.

### Required operations (checklist, from the guidelines)
- [x] **Main menu**: continuous loop. The sample output shows 5 options: Register, Enroll, Drop, View COR, Exit. (human-run in emu8086)
- [x] **1. Register Student Profile**: Student ID plus name (up to 20 characters), 5 to 10 records, reject duplicate IDs, prevent buffer overflow on string input. (human-run in emu8086)
- [ ] **2. Enroll**: show at least 5 subjects, each with course code, unit count, slot capacity. Enforce max 18 units, no duplicate enrollment, decrement slots, block at 0 slots.
- [ ] **3. Drop**: remove a previously added subject, restore the slot, deduct the units.
- [ ] **4. Tuition and fees**: tuition = total units x rate per unit (e.g. 500); misc fee = flat (e.g. 1500) only if at least 1 enrolled subject; optional discount or scholarship flag (flat deduction or `SHR` for 50%).
- [ ] **5. View COR / summary**: search by Student ID; show name, enrolled course codes, total units, itemized fees. Include an option for a Master Summary (total enrolled students, remaining slots per subject).
- [ ] **6. Exit**: `INT 21h`, `AH = 4Ch`.

### Lawrence's own requirements from the meeting notes
- **Validation and safety**: duplicate prevention, error handling, validate inputs, prevent buffer overflow when reading strings.
- **Course catalog rules**: his notes read "max unit load (3-4-6 units)", "per subj (4-4)", "max 18 units overall", "slot availability (capacity - 1)". The first two lines are not fully clear yet, see Open Questions.
- **Discount**: "error proof for discount part (scholarship)" and "store in other registers, calculate discount". Current reading: keep the tuition subtotal intact, work the discount out in separate registers, and guard every path so a bad or missing scholarship flag cannot corrupt the fee. Confirm this reading with Lawrence.
- **Certificates**: show them as a "table (for easier viewing)".
- **Known problem**: "how to not break the format (format breaking)". Output alignment is the concern, most likely on the COR and the course list.

### Reference sample output (from the guidelines)
The sample screens set the expected look and wording. Keep them as the target format:
- Menu header: `8086 STUDENT ENROLLMENT SYSTEM` between `====` rules, options `[1]` to `[5]`, prompt `Enter Choice:`.
- Register: `Enter Student ID (1-65535):`, `Enter Student Name (Max 19 chars):`, then `[OK] Operation completed successfully.`
- Enroll: `--- AVAILABLE COURSES ---` listing `CS101 - Intro to Computing (3u) | Slots: 5`, `CS102 - Assembly Lang (4u)`, `CS103 - Data Structures (3u)`, `CS104 - Computer Org (3u)`, `CS105 - Discrete Math (2u)`; then `Select Course Number (1-5):` and `[OK] Enrolled in CS102 (4 units). Current Load: 4/18 units.`
- Drop: `Select Course Number to Drop (1-5):` then `[OK] Dropped CS102. Remaining Load: 0/18 units.`
- COR: Student ID, Student Name, ENROLLED SUBJECTS list, then `Total Units : 10`, `Tuition Fee : 5000 (10 units x 500)`, `Misc. Fee : 1500`, `TOTAL AMOUNT : 6500`.

Arithmetic check against the sample: 10 x 500 = 5000, plus 1500 = 6500. Worst case with the 18 unit cap: 18 x 500 = 9000, plus 1500 = 10500, which fits in an unsigned 16-bit register (max 65535), so a single word is enough for the total.

### Flowchart (text transcription)
Transcribed from the six PNGs on 2026-12-16 so the agent can work from text. The PNGs win if this differs. In the diagrams, numbered circles are connectors for the menu choice and R means return to the main menu. The yes/no labels on the decisions are not drawn. Error branches leave to the right.

**01 Main Program Loop.** START. Initialize the data segment, zero the student arrays, set the catalog (units 3, 4, 3, 3, 2; slots 5 each). Display MAIN MENU, read choice (1 to 5). Not valid: "Invalid choice", back to the menu. Valid: dispatch 1 Register, 2 Enroll, 3 Drop, 4 View COR/Fees, 5 Exit (`INT 21h`, `AH = 4Ch`, then END). Every subroutine ends at R.

**02 Register Student (1).** Prompt and read Student ID, validate (numeric, 4 to 6 digits). Valid ID? no: "Invalid ID", R. Records < 10? no: "Student list full", R. Search the ID in the existing records. Duplicate ID? yes: "Duplicate ID", R. Prompt and read Name (up to 19 chars), bounded read that discards overflow. Store ID and name, units = 0, mask = 0. "[OK] Operation completed", R.

**03 Enroll Subject (2).** Prompt and read Student ID. Student found? no: "Student not found", R. Display course catalog, read course number (1 to 5). Valid course? no: "Invalid course", R. Slots > 0? no: "No slots left", R. Already enrolled? yes: "Duplicate subject", R. Units + course <= 18? no: "Unit limit exceeded", R. Enroll: mask OR bit, units added, slots minus 1. "[OK] Enrolled", show load, R.

**04 Drop Subject (3).** Prompt and read Student ID. Student found? no: "Student not found", R. Show enrolled subjects, read course number to drop. Valid course? no: "Invalid course", R. Enrolled in it? no: "Not enrolled", R. Drop: mask AND NOT bit, units subtracted, slots plus 1. "[OK] Dropped", show load, R.

**05 View COR / Fees (4).** Prompt and read Student ID. Student found? no: "Student not found", R. Print COR header (ID, name). Loop i = 0 to 4: if mask bit i is set, print the course row. Total units = sum of enrolled units. Tuition = units x 500 (`MUL`). Misc = 1500 if units >= 1, else 0. Scholarship? (my reading: the left branch is no and skips to the total, the down branch is yes.) Yes: 0 <= pct <= 50? no: "Invalid, ignore" (where this goes is unclear, see Open Question 5). Yes: discount = total x pct / 100. TOTAL = tuition + misc - discount. Print the itemized table and total. Master summary? (my reading: down is yes): print students and slots left. Then R.

**06 Fee Computation and Exit (5).** Formulas as drawn: TUITION = UNITS x 500 (MUL); MISC = (UNITS >= 1) ? 1500 : 0; DISC = SCHOLAR ? TOTAL x PCT / 100 : 0; PCT must be 0 to 50 (`SHR AX, 1` for 50%); TOTAL = TUITION + MISC - DISC. COR table: fixed-width columns, right-align all numbers, which prevents format breaking. Connector 5 leads to `INT 21h`, `AH = 4Ch`, back to DOS, END.

### Open Questions (to settle before coding the affected part)
1. **(settled 2026-12-16)** **"max unit load (3-4-6 units)" and "per subj (4-4)"**: the human first said a subject can be 3, 4 or 6 units, then decided to follow the PDF and disregard the meeting note: the catalog is 3, 4, 3, 3, 2 with 5 slots each, as the guidelines and flowchart show. "(4-4)" is disregarded with the rest of that line.
2. **(settled 2026-12-16)** **Student ID range**: the guidelines say "4-6 digits", the sample prompt says `(1-65535)`, and a `DW` holds at most 65535. Human: "the id can be 65535 so yes your instinct is good". Decision: an ID must be 4-6 digits, fit a 16-bit word, and be non-zero (1000-65535). ID 0 stays invalid because 0 marks an empty slot.
3. (settled, see Decisions: up to 19 characters)
4. (settled, see Decisions: Master Summary inside option 4)
5. **(settled 2026-12-16, human)** **Discount eligibility**: the scholarship is asked at registration (Y/N, then a percent 0-50 with a retry on bad input) and stored per student in two new arrays, `SCHOLAR_FLAG` and `SCHOLAR_PCT`. The COR applies it automatically and no longer asks. The base for the percent is tuition + misc (the flowchart's "TOTAL x PCT" is circular, so it is read as the pre-discount total).
6. **Format breaking**: what exactly breaks (misaligned columns, missing line breaks, leftover input characters)? Hypotheses to test, not facts: missing `13, 10` between prints, a string without its `$` terminator, or buffered input leaving stray characters. To verify in emu8086 and the `INT 21h` references (function `09h` prints until `$`, `0Ah` is buffered input).
   Partly addressed by the flowchart's COR rule (fixed-width columns, right-aligned numbers). The other hypotheses stay to test.
7. **Zip contents and file names:** the guidelines list only the `.asm` and the `.pdf` in the zip. I assumed the `.txt` goes in the zip too and that the source files use the names in Decisions. Confirm or change.
8. **Drop screen:** the flowchart shows the enrolled subjects before asking which course to drop, but the sample screenshot goes straight to "Select Course Number to Drop". Which should the program follow?
9. **Error message wording:** the flowchart names each error (Invalid ID, Student list full, Duplicate ID, Student not found, Invalid course, No slots left, Duplicate subject, Unit limit exceeded, Not enrolled, Invalid choice) but no wording is specified. Suggestion: `[ERROR] ` plus the box label, mirroring `[OK]`.

### Build plan (phases, each with a checklist)
**Phase 1 - Skeleton and helpers**
- [x] `.DATA` layout from the table above, plus message strings
- [x] Print string, print newline, read key helpers
- [x] Safe string input (bounded by the name slot size)
- [x] Number input with validation, and number output (multi-digit) for IDs, units, fees

**Phase 2 - Menu and registration** (flowchart 01, 02)
- [x] Menu loop with invalid choice handling
- [x] Register: validate, reject duplicate ID, handle a full table, store ID and name

**Phase 3 - Enroll and drop** (flowchart 03, 04)
- [x] Find student by ID
- [x] Enroll: unit cap, duplicate (bitmask `TEST`), slots, update mask, units, slots
- [x] Drop: reverse of the above, with a check that the course was actually enrolled

**Phase 4 - Fees and COR** (flowchart 05, 06)
- [x] Tuition and misc fee, misc only when at least 1 subject
- [x] Discount from the stored scholarship, guarded at registration
- [x] COR table layout, Master Summary

**Phase 5 - Documentation**
- [x] Comment pass (register usage, offsets, jump conditions)
- [x] Flowchart (made by the human)
- [ ] Test screenshots: registration, enrollment, unit limit error, drop, fee calculation
- [ ] Zip named correctly

### Decisions made where the guidelines are silent
- **2026-12-15, human:** the submission needs a `.txt` copy of the source besides the `.asm`. Proposed names: `Enrollment8086.asm` and `Enrollment8086.txt`.
- **2026-12-16, human, via the flowchart:** name is up to 19 characters, read with a bounded read that discards the overflow, stored in a 20 byte slot. Settles Open Question 3.
- **2026-12-16, human, via the flowchart:** Master Summary is a yes/no step at the end of option 4, after the COR. Settles Open Question 4. Consequence: it is only reachable after entering an existing Student ID. The menu stays at 5 items: 1 Register, 2 Enroll, 3 Drop, 4 View COR/Fees, 5 Exit.
- **2026-12-16, human, via the flowchart:** Register check order is valid ID, then records < 10, then duplicate search. Consequence: with a full list, a duplicate ID is reported as "Student list full".
- **2026-12-16, human, via the flowchart:** Enroll check order is student found, valid course, slots > 0, already enrolled, then units + course <= 18. Consequence: a student already enrolled in a course whose slots are all taken sees "No slots left", not "Duplicate subject".
- **2026-12-16, human, via the flowchart:** fee constants are 500 per unit, misc fee 1500 only when units >= 1, scholarship percent 0 to 50 (the guidelines gave the first two as examples, the flowchart fixes them).
- **2026-12-16, human, via the flowchart:** COR layout uses fixed-width columns with all numbers right-aligned, to prevent format breaking.
- **2026-12-16, human:** subject unit counts can be 3, 4 or 6 (explains the meeting note "max unit load (3-4-6 units)").
- **2026-12-16, human:** for unit counts, follow the PDF and disregard the meeting notes. The catalog stays `3, 4, 3, 3, 2` with 5 slots each. Settles Open Question 1.
- **2026-12-16, human:** student IDs may go up to 65535, so the ID rule is 4-6 digits AND a 16-bit value AND non-zero (1000-65535). Settles Open Question 2.
- **2026-12-16, human:** the agent chooses the project folder. Chosen: `C:\Users\admin\Desktop\COAL SMS\Enrollment8086\` for `Enrollment8086.asm`, `Enrollment8086.txt`, and later `CODE_GUIDE.md` and `screenshots\`.
- **2026-12-16, human:** scholarship is entered at registration, so two arrays were added to the guidelines layout: `SCHOLAR_FLAG DB 10 DUP(0)` and `SCHOLAR_PCT DB 10 DUP(0)` (offset = index). The COR applies the stored discount instead of asking. Settles Open Question 5.
- **2026-12-16, human:** the UI should use loops. `PRINT_BORDER` draws the frame from `BOX_WIDTH EQU 38`, and the menu entries are printed in a loop through `MENU_ITEM_PTRS`.


- **2026-12-18, human:** Y/N answers must be uppercase Y or N only; invalid keys print an error and repeat the same prompt. The COR screen should follow the supplied image: clear before the certificate, framed title, student data, ruled subject rows with unit labels, then units and itemized fees. Catalog expanded to eight courses with visible numeric labels. Name limit raised to 20 and allowed characters are letters, spaces, and periods. TXT persistence is requested but not implemented; it conflicts with the earlier memory-only guideline.

### Test Data
The guidelines give no minimums. The human types test data through the menu. Agent: do not preload records.

### Test checklist (desk-checks, mode B)

Phase 1 console helpers (`PRINT_STR`, `PRINT_NEWLINE`, `PRINT_CHAR`, `READ_KEY`, `READ_STRING`) in `Enrollment8086.asm`. Status: desk-checked 2026-12-16, **not run** - the human runs it in emu8086. INT behavior quoted from emu8086's `8086_bios_and_dos_interrupts.html`: 09h prints a `'$'`-terminated string at DS:DX; 02h writes DL and leaves AL = DL; 07h waits for a key and returns it in AL without echo; 0Ah reads into DS:DX (byte 0 = buffer size, byte 1 = chars read, no `'$'` added); 4Ch stops the program.

Fixes this checklist forced (2026-12-16): READ_KEY uses AH=07h instead of AH=08h (AH=8 is not in emu8086's supported interrupt list); `NAME_BUF` got one spare byte (`DB 20, 0, 21 DUP(0)`) because the doc doesn't say whether the CR counts in "buffer size"; READ_STRING got a `jcxz` guard so a slot size of 1 can't make `loop` run away.

Hand-computed offsets: `CRLF=00FAh`, `NAME_BUF=00FDh`, `MSG_TEST=0114h`, `MSG_NAME=011Ah`, `STUDENT_NAMES[0]=0014h`.

1. Run: expect `HELLO`, newline. Press `A`: echoes `A`, newline. Bad input: an arrow key returns 0 first (extended-key prefix, to verify), nothing visible, no crash.
2. Type `ANA`, Enter at `Name: `: expect echo-back `ANA`. Trace: DI=0014h, CX=14h, NAME_BUF max byte set to 14h; DOS stores count 04h and chars `A,N,A,0Dh` at 00FFh..0102h (count including CR is an assumption, the loop never reads it); copy loop `lodsb`/`cmp al,0Dh`/`stosb`/`loop` stops on the CR (ZF=1) with slot `ANA$` at 0014h..0017h.
3. Bad input, Enter only: count 01h, first char is CR, `je` taken at once, slot = `$`, echo-back line empty.
4. Bad input, 25+ chars: DOS bounds what it stores; the copy loop stops after 19 chars (CX reaches 0), `'$'` is written at slot byte 19, so the slot is 19 chars + `'$'` and the next student's slot is untouched.

**2026-12-16, executed in a hand-written 8086 interpreter (NOT emu8086):** all four steps pass with INT 21h stubbed per the documentation: `A`,`ANA` -> `HELLO / A / Name: ANA / ANA`; empty Enter -> empty echo-back line; 25+ chars -> 19 chars stored, slot = 19 chars + `'$'`. The human's emu8086 run still did not show the expected result, cause unknown - waiting for the exact assembler error text or screen content.

**2026-12-16, full system, executed in the same interpreter (NOT emu8086):** the complete program (menu, register, enroll, drop, COR/fees, discount, master summary) was built and all scenarios pass:
- T1 register: valid -> OK; ID 12 -> Invalid ID; ID 1234 again -> Duplicate ID.
- T2 register: 10 students stored, 11th -> Student list full.
- T3 enroll: CS102 -> 4/18 units; again -> Duplicate subject; course 6 -> Invalid course; unknown ID -> Student not found.
- T4 enroll: 5 students take CS105, 6th -> No slots left.
- T5 unit limit: branch proven with the catalog patched to 6-unit courses (18 OK, 24 -> Unit limit exceeded). With the real catalog the max load is 15, so the 18-unit error is UNREACHABLE - the deliverable screenshot for it cannot be produced unless the catalog or the cap changes (tell the human).
- T6 drop: CS102 dropped (0/18), again -> Not enrolled, course 9 -> Invalid course, unknown ID -> Student not found.
- T7 COR: 7 units -> tuition 3500, misc 1500, total 5000; 50% scholarship -> discount 2500, total 2500; percent 60 -> error ignored, total 5000; master summary lists student count and slots.
- Bug found and fixed by the run: REGISTER_STUDENT computed the name slot as index*20 without adding `offset STUDENT_NAMES`, so names overwrote STUDENT_IDS.
- Still NOT run in emu8086 by anyone.

**2026-12-16, later passes (all in the interpreter, never in emu8086):**
- UI pass: clear screen, framed titles, spaced menu, pause after each operation, student list before ID searches. The log marks each INT 10h clear with `<CLEAR>`.
- Fixes from the first real emu8086 screenshot (human): emu8086's 0Ah echoes no line break (READ_NUM/READ_STRING now print one), empty or all-space names are rejected, and the frame strings were measured at exactly 40 chars.
- Scholarship entered at registration and stored (SCHOLAR_FLAG/SCHOLAR_PCT), applied by the COR; the frame and menu are drawn with loops (`PRINT_BORDER`, `MENU_ITEM_PTRS`).
- Optimizations: shared `OP_DONE` tail, AL byte math for the unit check, `PRINT_COURSE_CODE` reused in three places.
- Retry UX: errors keep the screen and offer `Press Enter to retry, any other key for menu...` (`ERR_WAIT`); the screen clears only on page entry or menu redraw.
- Tests T0-T13 plus the patched-catalog unit-limit test all pass; the `.txt` copy is regenerated after every change.

### Detail as it accumulates
*Technique notes, what was tried, what worked, what didn't.*

- **Arithmetic note (from the flowchart):** the largest subtotal is 18 x 500 + 1500 = 10500, and 10500 x 50 = 525000 is above 65535. So `DISC = TOTAL x PCT / 100` needs the 32-bit product in `DX:AX` and a 32-bit by 16-bit `DIV` (to verify in the 8086 instruction reference), or another ordering of the steps. Show whichever is chosen in the code guide trace.

**Inline annotation convention** (adds context without touching existing text):
> **[ANNOTATION - date, rev n]** New understanding or a later connection. Additive only, never edits the original line.

---

## Anchor 3 - Erratum Log

*Fact corrections. Newest first. Never delete a superseded entry, mark it superseded.*

```
#### [ERR-code] [subject] - YYYY-MM-DD
- Prior Claim: [what the record said]
- Ground Truth: [the correction, verified]
- Source: [citation, test, transcript]
```

*No entries yet.*

## Anchor 4 - Pivot Log

*Newest first.*

#### [PIVOT] validation and COR revision - 2026-12-18
- From: five courses, generic COR title and yes/no helper treating every non-Y key as no.
- To: eight numbered courses; certificate screen starts clean and has separators and unit labels; uppercase Y/N only with invalid-key retry; names accept letters, spaces and periods up to 20 characters.
- Trigger: human request with reference COR image and revised requirements.
- Verification: source updated; emu8086 run not performed. Full test scripts are in TEST_CASES.md.
- Remaining scope: numeric ID width/leading zeroes, duplicate-name prevention, and TXT persistence.



*Direction or scope changes. Newest first.*

#### [PIVOT] scholarship at registration - 2026-12-16
- From: scholarship percent asked inside the COR flow (flowchart 05)
- To: scholarship flag and percent stored per student at registration; the COR applies them
- Trigger: human request ("improve the registration to add scholarship availability")
- Carried forward: discount math (tuition + misc) x pct / 100 with 32-bit MUL/DIV
- Dropped: the COR-time scholarship prompts
- Version: notebook 0.4.0 -> 0.5.0

#### [PIVOT] UI/UX overhaul - 2026-12-16
- From: plain sequential console output, no pauses
- To: cleared screens per page, framed titles, looped menu, pause after each operation, student reference lists, error retry via ERR_WAIT
- Trigger: human requests ("make the UI more square and stylish", "use loop", "allow first to press enter to retype or go home")
- Carried forward: the same menu options and check order
- Dropped: the plain one-string menu and the immediate return to menu on errors
- Version: notebook 0.4.0 -> 0.5.0

## Anchor 5 - Continuity Handoff

*Overwritten each session. Current state after the 2026-12-18 user changes.*

- Current workspace: C:/Users/User/Desktop/CODING/COAL/Student Enrollment System/Enrollment8086.asm and matching Enrollment8086.txt. Screenshot reference: C:/Users/User/Downloads/image.png. Notebook: C:/Users/User/Downloads/AGENT_NOTEBOOK (1).md.
- Implemented in this revision: uppercase-only Y/N with invalid-answer retry; eight courses (CS101-CS108) with visible 1-8 labels; COR starts on a clean screen and uses the certificate title, separator lines and ?units? course labels; name storage expanded to 20 characters and validation allows ASCII letters, spaces and periods; input test matrix added as TEST_CASES.md; TXT copy refreshed from ASM.
- Not verified: emu8086 assembly and interactive output. Self-test mode B; no emulator run was performed. Do not mark new requirements complete until the human runs them.
- Known remaining gaps: IDs remain 16-bit numeric values 1000-65535, so leading-zero forms and IDs through 999999 are unsupported; duplicate names are not checked; TXT persistence/load/save is not implemented. Persistence also conflicts with the original memory-only guideline. Eight courses make the 18-unit boundary reachable with 6+6+4+2.
- Next step: run TEST_CASES.md in emu8086, report any assembly/runtime output, then address ID representation, duplicate-name search and persistence design.

## Anchor 6 - Denoise Log

*When the blobs (Anchors 1 and 2) were last pruned, and what got cut.*

| Date | What was pruned | Why |
|------|-----------------|-----|
| 2026-12-17 | Anchor 2: five repeated test-checklist paragraphs merged into one bulleted entry (all facts kept) | repeated "still not in emu8086" tails were hard to read |
| 2026-12-17 | Anchor 1: stale `[human fills in]` placeholders replaced with real paths; repository bullet added | the paths are known now |
| 2026-12-17 | Anchor 4: unused template block removed once real entries were added | keep the log readable |

## Anchor 7 - Changelog

- **v0.6.0 (2026-12-18):** Logged strict uppercase Y/N retry, eight numbered subjects, 20-character constrained names, image-matched COR layout, updated test matrix, and explicit unverified/remaining items (IDs, duplicate names, TXT persistence). No emu8086 run was done.


*Every version bump: what changed in the document itself, and why.*

- **v0.5.0 (2026-12-17):** Denoise pass (Anchor 2 test checklist merged, Anchor 1 placeholders filled, Anchor 4 template removed), build plan and required-operations checkboxes ticked for completed work, Anchor 8 rows 1, 2, 22 and 23 marked ✅ from the human's emu8086 run and agent file checks, GitHub repository recorded in Anchor 1, and Pivot Log entries for the scholarship move and the UI overhaul.
- **v0.4.0 (2026-12-16):** Added the flowchart as a project file with a text transcription in Anchor 2, decisions taken from it, settled Open Questions 3 and 4, narrowed 2, 5 and 6, added 8 and 9, the one-routine-per-subroutine rule, the arithmetic note, build plan tags, and Anchor 8 row 26.
- **v0.3.0 (2026-12-15):** Added agent self-testing (modes A and B, 🔶 status), the Commenting standard, the Code guide rules with register trace format, assembler and environment details, the `.txt` deliverable, the agent scope rule, the Project files and folders subsection (guidelines PDF in `notebook/`, flowchart handled by the human), Anchor 8 rows 22 to 25, and fixed the Deliverables numbering.
- **v0.2.0 (2026-12-15):** Added the Agent Instructions section (Reading Check, Setup Check, order of authority, vibe loop, hard rules, plain-code rules, signals, maintenance rules), Decisions and Test Data subsections in Anchor 2, and Anchor 8. Removed the Tooling reality block from Anchor 1 because rules 4 and 6 now cover it.
- **v0.1.0 (2026-12-15):** Initial fill of the living document template with the guidelines, meeting notes, sample output, requirements checklist, open questions, and build plan.

## Anchor 8 - Requirements Checklist

Status: ⬜ open · 🔶 agent-tested (own run in emu8086, mode A) · ✅ verified (human confirmed). Evidence is the saved console output or screenshot name, plus who ran it. Source: the guidelines PDF and the meeting notes.

| # | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| 1 | Continuous main menu (sample shows 5 options) | Guidelines §2 | ✅ | Human ran it in emu8086 (screenshot 2026-12-16): the menu displays and loops |
| 2 | Register: Student ID plus name up to 20 characters | Guidelines §2.1 | ✅ | Human ran it in emu8086 (screenshot 2026-12-16): ID 12234 and a name accepted, `[OK]` shown |
| 3 | 5 to 10 student records stored in parallel arrays | Guidelines §2.1 | ⬜ | |
| 4 | Duplicate Student IDs rejected | Guidelines §2.1 | ⬜ | |
| 5 | String input bounded, no buffer overflow | Guidelines §2.1, meeting notes | ⬜ | |
| 6 | Catalog shows at least 5 subjects with code, units, slots | Guidelines §2.2 | ⬜ | |
| 7 | Enroll by menu option or course index | Guidelines §2.2 | ⬜ | |
| 8 | Max 18 units enforced | Guidelines §2.2 | ⬜ | |
| 9 | No duplicate enrollment in the same subject | Guidelines §2.2 | ⬜ | |
| 10 | Slots decrement on enroll, enrollment blocked at 0 | Guidelines §2.2 | ⬜ | |
| 11 | Drop restores the slot and deducts the units | Guidelines §2.3 | ⬜ | |
| 12 | Tuition = total units x rate, integer arithmetic | Guidelines §2.4 | ⬜ | |
| 13 | Misc fee only if at least 1 enrolled subject | Guidelines §2.4 | ⬜ | |
| 14 | Discount or scholarship (optional) guarded against bad input | Guidelines §2.4, meeting notes | ⬜ | |
| 15 | COR by Student ID: name, course codes, total units, itemized fees, shown as a table | Guidelines §2.5, meeting notes | ⬜ | |
| 16 | Master Summary: total enrolled students, remaining slots per subject | Guidelines §2.5 | ⬜ | |
| 17 | Exit through INT 21h, AH = 4Ch | Guidelines §2.6 | ⬜ | |
| 18 | Source commented: register usage, memory offsets, jump conditions | Guidelines §4.1 | ⬜ | |
| 19 | System flowchart of the menu and subroutines (made by the human) | Guidelines §4.2 | ✅ | Six PNGs received 2026-12-16 (still to be placed in the PDF by the human) |
| 20 | Test screenshots: registration, enrollment, unit limit error, drop, fee calculation | Guidelines §4.2 | ⬜ | |
| 21 | Zip named Lastname_Firstname_Enrollment8086.zip with the .asm, .txt and .pdf | Guidelines §4, human | ⬜ | |
| 22 | `.txt` copy of the source, identical to the `.asm` | Human, 2026-12-15 | ✅ | Hashes of `.asm` and `.txt` identical (agent check, 2026-12-17) |
| 23 | Assembler and environment details filled in (emu8086 version, default header) | Human, 2026-12-15 | ✅ | emu8086 4.08 at `C:\emu8086`, templates in `C:\emu8086\inc` (agent, 2026-12-16) |
| 24 | `CODE_GUIDE.md` entry for every routine, with a register and memory trace | Human, 2026-12-15 | ⬜ | |
| 25 | Scenario walk-throughs for the five deliverable tests | Human, 2026-12-15 | ⬜ | |
| 26 | Code matches the flowchart: one routine per subroutine, same check order, each error exit returns to the menu | Flowchart | ⬜ | |


| 27 | Yes/no prompts accept only uppercase Y or N and retry after invalid keys | Human, 2026-12-18 | ⬜ | Source changed; emu8086 run pending |
| 28 | COR clears the screen and follows the supplied certificate layout, including student, subjects, units, fees and scholarship status | Human image, 2026-12-18 | ⬜ | Source changed; screenshot/run pending |
| 29 | Catalog includes eight numbered selectable courses | Human, 2026-12-18 | ⬜ | Source changed; emu8086 run pending |
| 30 | Names are at most 20 characters and allow only letters, spaces and periods | Human, 2026-12-18 | ⬜ | Source changed; emu8086 run pending |
| 31 | Duplicate names are rejected even when IDs differ | Human, prior request | ⬜ | Not implemented |
| 32 | IDs preserve 4-6 digit spelling from 000000 through 999999 | Human, prior request | ⬜ | Not implemented; current IDs are 16-bit numeric values 1000-65535 |
| 33 | Student records persist through a TXT file across restarts | Human, prior request | ⬜ | Not implemented; original guidelines specify memory-only storage |

**Summary: 5 of 33 achieved.**
