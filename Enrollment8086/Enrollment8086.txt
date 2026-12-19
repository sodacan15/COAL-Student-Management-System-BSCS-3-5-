; FILENAME: Enrollment8086.asm
; PROJECT : Student Enrollment System - COAL final project
; PLATFORM: emu8086, Intel 8086 16-bit, DOS console program (.exe)
;
; WHAT IT DOES
;   Registers students (text ID + name), enrolls and drops subjects with
;   unit, duplicate and slot checks, then prints a Certificate of
;   Registration with tuition, misc fee, optional scholarship discount
;   and a master summary.  Every screen starts with a cleared console
;   and a framed title, and every operation waits for a key so the
;   result can be read before the menu returns.
;
; .DATA ARRAYS (offset formulas)
;   STUDENT_IDS   : DB 60 DUP(0)      offset = index * 6   (6 text chars, 0 = empty)
;   STUDENT_NAMES : DB 210 DUP('$')   offset = index * 21  (20 chars + '$')
;   STUDENT_UNITS : DB 10 DUP(0)      offset = index
;   ENROLLED_MASK : DW 10 DUP(0)      offset = index * 2, bit i = course i+1
;   SCHOLAR_FLAG  : DB 10 DUP(0)      offset = index, 1 = has a scholarship
;   SCHOLAR_PCT   : DB 10 DUP(0)      offset = index, discount percent 0-50
;   COURSE_UNITS  : DB 3,4,3,6,...    offset = course number - 1
;   COURSE_SLOTS  : DB 5,5,4,2,...    offset = course number - 1
;   COURSE_CAP    : same as the starting slots, used to rebuild them
;
; REGISTER CONVENTIONS (whole program)
;   DS = ES = data segment, set once at start and never changed.
;   AX = general accumulator and routine return value.
;   DX = string offset argument for PRINT_STR (char for PRINT_CHAR).
;   SI = array / string pointer (index * 6 for ID slots, index * 21 for names).
;   DI = scratch index / pointer.  BX = scratch.  CX = loop count.
;   BP = a plain scratch register, NEVER used for memory addressing
;        (on 8086 [bp] would address the stack segment, not the data).
;   Helpers may clobber AX, and DX where their header says so;
;   callers PUSH what they need to keep.

BOX_WIDTH    EQU 38          ; columns between the frame corners
COURSE_COUNT EQU 5           ; catalog size (the 16-bit mask fits it)
NAME_LEN     EQU 20          ; characters in a name
NAME_SLOT    EQU 21          ; name slot: 20 chars + the '$' terminator
ID_LEN       EQU 6           ; characters in a Student ID field
ID_MIN       EQU 4           ; minimum digits in a Student ID
UNIT_LIMIT   EQU 18          ; maximum units per student

data segment
    ; ---- student tables (parallel arrays, 10 slots) ----
    STUDENT_IDS     DB 60 DUP(0)        ; 10 x 6 text chars, 0 = empty slot
    STUDENT_NAMES   DB 210 DUP('$')     ; 10 x 21-byte name slots (20 + '$')
    STUDENT_UNITS   DB 10 DUP(0)        ; enrolled units per student
    ENROLLED_MASK   DW 10 DUP(0)        ; bit i set = enrolled in course i+1
    SCHOLAR_FLAG    DB 10 DUP(0)        ; 1 = the student has a scholarship
    SCHOLAR_PCT     DB 10 DUP(0)        ; discount percent for scholars (0-50)

    ; ---- course catalog (5 courses per the project spec) ----
    COURSE_UNITS    DB 3, 4, 3, 3, 2, 2, 2, 6, 6, 3   ; units per course
    COURSE_SLOTS    DB 5, 5, 5, 5, 5, 5, 5, 3, 3, 4   ; seats left per course
    COURSE_CAP      DB 5, 5, 5, 5, 5, 5, 5, 3, 3, 4   ; original seats

    ; ---- course text and pointer tables ----
    C1              DB 'CS101$'
    C2              DB 'CS102$'
    C3              DB 'CS103$'
    C4              DB 'CS104$'
    C5              DB 'CS105$'
    C6              DB 'GE101$'
    C7              DB 'PE101$'
    C8              DB 'PHYS101$'
    C9              DB 'CS105$'
    C10             DB 'CS106$'
    T1              DB 'Intro to Computing$'
    T2              DB 'Assembly Language$'
    T3              DB 'Data Structures$'
    T4              DB 'Computer Organization$'
    T5              DB 'Discrete Mathematics$'
    T6              DB 'Purposive Communication$'
    T7              DB 'Physical Education$'
    T8              DB 'Physics for Computing$'
    T9              DB 'Operating Systems$'
    T10             DB 'Database Systems$'
    COURSE_CODE_PTRS  DW C1, C2, C3, C4, C5, C6, C7, C8, C9, C10  ; offset = index * 2
    COURSE_TITLE_PTRS DW T1, T2, T3, T4, T5, T6, T7, T8, T9, T10 ; offset = index * 2

    ; ---- input buffers ----
    CRLF            DB 13, 10, '$'
    NAME_BUF        DB 21, 0, 22 DUP(0) ; DOS 0Ah buffer: max 20, count, chars (1 spare)
    NUM_BUF         DB 7, 0, 8 DUP(0)   ; DOS 0Ah buffer: max 6 digits + CR
    ID_TEMP         DB 8 DUP(' ')      ; typed ID, 6 digits + 1 overflow probe + spare

    ; ---- computation temps (scalars, not arrays) ----
    TEMP_UNITS      DW 0               ; total units shown in the COR
    TEMP_TUITION    DW 0               ; tuition for the COR
    TEMP_MISC       DW 0               ; misc fee for the COR
    TEMP_DISC       DW 0               ; discount for the COR
    YN_PROMPT       DW 0               ; prompt kept for the Y/N retry loop

    ; ---- screen frames ----
    TITLE_MENU      DB '8086 STUDENT ENROLLMENT SYSTEM$'
    TITLE_REGISTER  DB 'REGISTER STUDENT$'
    TITLE_ENROLL    DB 'ENROLL SUBJECT$'
    TITLE_DROP      DB 'DROP SUBJECT$'
    TITLE_COR       DB 'CERTIFICATE OF REGISTRATION$'
    TITLE_SUMMARY   DB 'MASTER SUMMARY$'

    ; ---- menu entries (printed in a loop through the pointer table) ----
    M1              DB '[1]  Register Student$'
    M2              DB '[2]  Enroll Subject$'
    M3              DB '[3]  Drop Subject$'
    M4              DB '[4]  View COR / Fees$'
    M5              DB '[5]  Exit$'
    MENU_ITEM_PTRS  DW M1, M2, M3, M4, M5  ; offset = entry * 2
    MSG_CHOICE      DB 'Enter Choice: $'

    ; ---- messages ----
    MSG_CONTINUE    DB 13, 10, 'Press any key to continue... $'
    MSG_ERR_WAIT    DB 'Press Enter to retry, any other key for menu... $'
    MSG_BAD_CHOICE  DB '[ERROR] Invalid choice', 13, 10, '$'
    MSG_ENTER_ID    DB 'Enter Student ID (4-6 digits): $'
    MSG_ENTER_NAME  DB 'Enter Student Name (Max 20 chars): $'
    MSG_BAD_NAME    DB '[ERROR] Name must be letters, spaces or period only', 13, 10, '$'
    MSG_DUP_NAME    DB '[ERROR] Name already registered', 13, 10, '$'
    MSG_OK          DB '[OK] Operation completed successfully.', 13, 10, '$'
    MSG_BAD_ID      DB '[ERROR] Invalid ID (4-6 digits)', 13, 10, '$'
    MSG_FULL        DB '[ERROR] Student list full', 13, 10, '$'
    MSG_DUP_ID      DB '[ERROR] Duplicate ID', 13, 10, '$'
    MSG_NOT_FOUND   DB '[ERROR] Student not found', 13, 10, '$'
    MSG_BAD_COURSE  DB '[ERROR] Invalid course', 13, 10, '$'
    MSG_NO_SLOTS    DB '[ERROR] No slots left', 13, 10, '$'
    MSG_DUP_SUBJ    DB '[ERROR] Duplicate subject', 13, 10, '$'
    MSG_UNIT_LIMIT  DB '[ERROR] Unit limit exceeded', 13, 10, '$'
    MSG_NOT_ENROLLED DB '[ERROR] Not enrolled', 13, 10, '$'
    MSG_STUDENT_LIST DB 13, 10, '--- REGISTERED STUDENTS ---', 13, 10, '$'
    MSG_NO_STUDENTS DB 'No students registered yet.', 13, 10, '$'
    MSG_TWO_SP      DB '  $'
    MSG_SCHOLAR_MARK DB ' [scholar $'
    MSG_PCT_MARK    DB '%]$'
    MSG_CATALOG     DB 13, 10, '--- AVAILABLE COURSES ---', 13, 10, '$'
    MSG_SELECT      DB 'Select Course Number (1-5): $'
    MSG_SELECT_DROP DB 'Select Course Number to Drop (1-5): $'
    MSG_DASH        DB ' - $'
    MSG_OPEN_NUM    DB '[$'
    MSG_CLOSE_NUM   DB ']  $'
    MSG_OPEN        DB ' ($'
    MSG_U_CLOSE     DB 'u)$'
    MSG_SLOTS       DB ' | Slots: $'
    MSG_ENROLLED    DB '[OK] Enrolled in $'
    MSG_ENROLL_TAIL DB ' units). Current Load: $'
    MSG_LOAD_TAIL   DB '/18 units.', 13, 10, '$'
    MSG_DROPPED     DB '[OK] Dropped $'
    MSG_DROP_TAIL   DB '. Remaining Load: $'
    MSG_ENROLLED_LIST DB 13, 10, '--- ENROLLED SUBJECTS ---', 13, 10, '$'
    MSG_COR_ID      DB 'Student ID   : $'
    MSG_COR_NAME    DB 'Student Name : $'
    MSG_COR_SCHOLAR DB 'Scholarship  : $'
    MSG_SCHOLAR_YES DB 'YES ($'
    MSG_SCHOLAR_NO  DB 'NONE$'
    MSG_PCT_END     DB '% discount)$'
    MSG_SUBJECTS    DB 13, 10, 'ENROLLED SUBJECTS:', 13, 10, '$'
    MSG_TOTAL_UNITS DB 'Total Units  : $'
    MSG_TUITION     DB 'Tuition Fee  : $'
    MSG_TUITION_TAIL DB ' units x 500)', 13, 10, '$'
    MSG_MISC        DB 'Misc. Fee    : $'
    MSG_DISC        DB 'Discount     : $'
    MSG_TOTAL       DB 'TOTAL AMOUNT : $'
    MSG_SCHOLAR     DB 'Scholarship? (Y/N): $'
    MSG_PCT         DB 'Enter discount percent (0-50): $'
    MSG_BAD_PCT     DB '[ERROR] Invalid percent (0-50 only)', 13, 10, '$'
    MSG_BAD_YN      DB '[ERROR] Enter Y or N only.', 13, 10, '$'
    MSG_COR_RULE    DB '----------------------------------------', 13, 10, '$'
    MSG_SUMMARY_Q   DB 'Print master summary? (Y/N): $'
    MSG_TOTAL_STUD  DB 'Students registered : $'
    MSG_SUM_UNITS   DB 'Total enrolled units: $'
    MSG_SUM_TUITION DB 'Total tuition       : $'
    MSG_ENR         DB '  Enr: $'
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    ; set segment registers (DS = ES = data segment)
    mov ax, data
    mov ds, ax
    mov es, ax

MENU_LOOP:
    ; fresh screen with the framed title
    call CLEAR_SCREEN
    mov dx, offset TITLE_MENU
    call PRINT_TITLE
    ; print the 5 entries with a blank line each, through a loop
    mov cx, 5               ; 5 menu entries
    mov si, 0               ; SI = entry * 2
ML_SHOW:
    call PRINT_NEWLINE      ; one blank line per entry
    mov dx, MENU_ITEM_PTRS[si]
    call PRINT_STR
    add si, 2
    loop ML_SHOW            ; repeats for all 5 entries
    call PRINT_NEWLINE
    mov dx, offset MSG_CHOICE
    call PRINT_STR
    call READ_KEY           ; AL = pressed key, no echo
    mov bl, al              ; BL keeps the choice (PRINT_CHAR may change AL)
    call PRINT_CHAR         ; echo the pressed key
    call PRINT_NEWLINE

    ; validate the choice: it must be '1' to '5'
    cmp bl, '1'
    jb BAD_CHOICE           ; taken if the key is below '1'
    cmp bl, '5'
    ja BAD_CHOICE           ; taken if the key is above '5'

    ; dispatch on the choice
    cmp bl, '1'
    je DO_REGISTER          ; taken for choice '1'
    cmp bl, '2'
    je DO_ENROLL            ; taken for choice '2'
    cmp bl, '3'
    je DO_DROP              ; taken for choice '3'
    cmp bl, '4'
    je DO_VIEW_COR          ; taken for choice '4'
    jmp DO_EXIT             ; only '5' is left

BAD_CHOICE:
    mov dx, offset MSG_BAD_CHOICE
    call PRINT_STR
    call WAIT_KEY           ; let the user read the error
    jmp MENU_LOOP           ; redraw the menu

DO_REGISTER:
    call REGISTER_STUDENT
    jmp OP_DONE
DO_ENROLL:
    call ENROLL_SUBJECT
    jmp OP_DONE
DO_DROP:
    call DROP_SUBJECT
    jmp OP_DONE
DO_VIEW_COR:
    call VIEW_COR_FEES
OP_DONE:
    jmp MENU_LOOP           ; back to the menu (a fresh screen)
DO_EXIT:
    mov ax, 4C00h           ; DOS: terminate with errorlevel 0
    int 21h

; REGISTER_STUDENT  (flowchart 02, menu option 1)
; PURPOSE: read and validate an ID (4-6 digits, text), reject duplicates
;          and a full table, read a bounded name, and store the record.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX, SI, DI, BP
; JUMPS: bad ID, full table, duplicate ID, bad name, duplicate name
REGISTER_STUDENT PROC
    call CLEAR_SCREEN
    mov dx, offset TITLE_REGISTER
    call PRINT_TITLE
RS_RETRY_ID:
    mov dx, offset MSG_ENTER_ID
    call PRINT_STR
    call READ_ID
    jc RS_BAD_ID            ; taken if the ID is empty, not digits, or too long
    call COUNT_STUDENTS
    cmp ax, 10
    jae RS_FULL             ; taken if all 10 slots are used
    call FIND_STUDENT
    jnc RS_DUP              ; taken if the ID already exists
    call FIND_FREE_SLOT     ; CF=1 impossible here (count < 10)
    mov ax, bx
    mov cx, NAME_SLOT
    mul cx                  ; AX = index * 21
    mov di, offset STUDENT_NAMES
    add di, ax              ; DI -> this student's name slot
    push bx                 ; keep the index
RS_ASK_NAME:
    mov dx, offset MSG_ENTER_NAME
    call PRINT_STR
    mov cx, NAME_SLOT
    call READ_STRING        ; bounded read into ES:DI
    call TRIM_NAME          ; no leading / repeated spaces
    call VALIDATE_NAME
    jnc RS_NAME_CHARS_OK    ; taken if letters, spaces and '.' only, not empty
    mov dx, offset MSG_BAD_NAME
    call PRINT_STR
    jmp RS_ASK_NAME
RS_NAME_CHARS_OK:
    call CHECK_DUP_NAME
    jnc RS_NAME_OK          ; taken if no other student has that name
    mov dx, offset MSG_DUP_NAME
    call PRINT_STR
    jmp RS_ASK_NAME
RS_NAME_OK:
    pop bx                  ; BX = index
    ; store the ID text exactly as typed (leading zeros are kept)
    mov ax, bx
    mov cx, ID_LEN
    mul cx                  ; AX = index * 6
    mov di, offset STUDENT_IDS
    add di, ax              ; DI -> this student's ID slot
    mov si, offset ID_TEMP
    mov cx, ID_LEN
RS_COPY_ID:
    mov al, [si]
    mov [di], al
    inc si
    inc di
    loop RS_COPY_ID
    ; reset the student's counters
    mov STUDENT_UNITS[bx], 0
    mov ax, bx
    add ax, ax              ; AX = index * 2 = mask offset
    mov si, ax
    mov ENROLLED_MASK[si], 0
    mov SCHOLAR_FLAG[bx], 0
    mov SCHOLAR_PCT[bx], 0
    ; scholarship, asked here and stored with the student
    mov bp, bx              ; BP = index
    mov dx, offset MSG_SCHOLAR
    call READ_YN            ; CF = 0 for yes
    jc RS_DONE              ; taken if the student has no scholarship
RS_ASK_PCT:
    mov dx, offset MSG_PCT
    call PRINT_STR
    call READ_NUM
    jc RS_BAD_PCT           ; taken if not numeric
    cmp ax, 50
    ja RS_BAD_PCT           ; taken if above 50
    mov bx, bp
    mov SCHOLAR_FLAG[bx], 1
    mov SCHOLAR_PCT[bx], al
    jmp RS_DONE
RS_BAD_PCT:
    mov dx, offset MSG_BAD_PCT
    call PRINT_STR
    jmp RS_ASK_PCT          ; ask for the percent again
RS_DONE:
    mov dx, offset MSG_OK
    call PRINT_STR
    call WAIT_KEY           ; let the user read the result
    ret
RS_BAD_ID:
    mov dx, offset MSG_BAD_ID
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc RS_RETRY_ID         ; taken when Enter was pressed
    ret
RS_FULL:
    mov dx, offset MSG_FULL
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc RS_RETRY_ID         ; taken when Enter was pressed
    ret
RS_DUP:
    mov dx, offset MSG_DUP_ID
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc RS_RETRY_ID         ; taken when Enter was pressed
    ret
REGISTER_STUDENT ENDP

; ENROLL_SUBJECT  (flowchart 03, menu option 2)
; PURPOSE: find the student, show the catalog, validate the course,
;          slots, duplicates and the 18-unit limit, then enroll.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX, SI, DI, BP
; JUMPS: student not found, invalid course, no slots, duplicate, unit limit
ENROLL_SUBJECT PROC
    call CLEAR_SCREEN
    mov dx, offset TITLE_ENROLL
    call PRINT_TITLE
    call SHOW_STUDENTS      ; reference list of registered students
ES_RETRY_ID:
    mov dx, offset MSG_ENTER_ID
    call PRINT_STR
    call READ_ID
    jc ES_NOT_FOUND         ; taken if invalid: treated as not found
    call FIND_STUDENT
    jc ES_NOT_FOUND         ; taken if the ID is not registered
    mov bp, bx              ; BP = student index (register use only)
    call PRINT_CATALOG
ES_RETRY_COURSE:
    mov dx, offset MSG_SELECT
    call PRINT_STR
    call READ_NUM
    jc ES_BAD_COURSE        ; taken if not numeric
    cmp ax, 1
    jb ES_BAD_COURSE        ; taken if below 1
    cmp ax, COURSE_COUNT
    ja ES_BAD_COURSE        ; taken if above 10
    mov di, ax
    dec di                  ; DI = course index 0..9
    cmp COURSE_SLOTS[di], 0
    je ES_NO_SLOTS          ; taken if the course has no seats left
    ; duplicate check: TEST the course bit in the student's mask
    mov cx, di
    mov ax, 1
    shl ax, cl              ; AX = bit for this course
    mov bx, bp
    add bx, bx              ; BX = index * 2 = mask offset
    test ENROLLED_MASK[bx], ax
    jnz ES_DUP_SUBJ         ; taken if the bit is already set
    ; unit limit: units + course units must stay 18 or below
    mov bx, bp              ; BX = student index (units offset)
    mov al, STUDENT_UNITS[bx]
    add al, COURSE_UNITS[di] ; AL = new load (max 18 + 6, no byte carry)
    cmp al, UNIT_LIMIT
    ja ES_UNIT_LIMIT        ; taken if the load would pass 18
    ; enroll: set the mask bit, add the units, take a slot
    mov ax, 1
    mov cx, di
    shl ax, cl              ; AX = bit for this course
    mov bx, bp
    add bx, bx              ; BX = mask offset
    or ENROLLED_MASK[bx], ax
    mov bx, bp
    mov al, COURSE_UNITS[di]
    add STUDENT_UNITS[bx], al
    dec COURSE_SLOTS[di]
    ; [OK] Enrolled in CS102 (4 units). Current Load: 4/18 units.
    mov dx, offset MSG_ENROLLED
    call PRINT_STR
    mov bx, di
    call PRINT_COURSE_CODE ; "CSxxx"
    mov dx, offset MSG_OPEN
    call PRINT_STR
    xor ah, ah
    mov al, COURSE_UNITS[di]
    call PRINT_NUM
    mov dx, offset MSG_ENROLL_TAIL
    call PRINT_STR
    mov bx, bp
    xor ah, ah
    mov al, STUDENT_UNITS[bx]
    call PRINT_NUM
    mov dx, offset MSG_LOAD_TAIL
    call PRINT_STR
    call WAIT_KEY           ; let the user read the result
    ret
ES_NOT_FOUND:
    mov dx, offset MSG_NOT_FOUND
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc ES_RETRY_ID         ; taken when Enter was pressed
    ret
ES_BAD_COURSE:
    mov dx, offset MSG_BAD_COURSE
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc ES_RETRY_COURSE     ; taken when Enter was pressed
    ret
ES_NO_SLOTS:
    mov dx, offset MSG_NO_SLOTS
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc ES_RETRY_COURSE     ; taken when Enter was pressed
    ret
ES_DUP_SUBJ:
    mov dx, offset MSG_DUP_SUBJ
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc ES_RETRY_COURSE     ; taken when Enter was pressed
    ret
ES_UNIT_LIMIT:
    mov dx, offset MSG_UNIT_LIMIT
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc ES_RETRY_COURSE     ; taken when Enter was pressed
    ret
ENROLL_SUBJECT ENDP

; DROP_SUBJECT  (flowchart 04, menu option 3)
; PURPOSE: find the student, list enrolled subjects, validate the course,
;          then clear the mask bit, subtract the units and restore the slot.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX, SI, DI, BP
; JUMPS: student not found, invalid course, not enrolled
DROP_SUBJECT PROC
    call CLEAR_SCREEN
    mov dx, offset TITLE_DROP
    call PRINT_TITLE
    call SHOW_STUDENTS      ; reference list of registered students
DS_RETRY_ID:
    mov dx, offset MSG_ENTER_ID
    call PRINT_STR
    call READ_ID
    jc DS_NOT_FOUND         ; taken if invalid: treated as not found
    call FIND_STUDENT
    jc DS_NOT_FOUND         ; taken if the ID is not registered
    mov bp, bx              ; BP = student index
    ; list the enrolled subjects
    mov dx, offset MSG_ENROLLED_LIST
    call PRINT_STR
    mov di, 0               ; DI = course index
DS_SHOW:
    mov cx, di
    mov ax, 1
    shl ax, cl              ; AX = bit for course DI
    mov bx, bp
    add bx, bx              ; BX = mask offset
    test ENROLLED_MASK[bx], ax
    jz DS_SHOW_NEXT         ; taken if this course is not enrolled
    mov dx, offset MSG_OPEN_NUM
    call PRINT_STR
    mov ax, di
    inc ax
    call PRINT_NUM          ; the course number
    mov dx, offset MSG_CLOSE_NUM
    call PRINT_STR
    mov bx, di
    call PRINT_COURSE       ; print "CSxxx - Title (Nu)"
    call PRINT_NEWLINE
DS_SHOW_NEXT:
    inc di
    cmp di, COURSE_COUNT
    jb DS_SHOW              ; repeats for all courses
DS_RETRY_COURSE:
    mov dx, offset MSG_SELECT_DROP
    call PRINT_STR
    call READ_NUM
    jc DS_BAD_COURSE        ; taken if not numeric
    cmp ax, 1
    jb DS_BAD_COURSE        ; taken if below 1
    cmp ax, COURSE_COUNT
    ja DS_BAD_COURSE        ; taken if above 10
    mov di, ax
    dec di                  ; DI = course index
    ; enrolled check
    mov cx, di
    mov ax, 1
    shl ax, cl              ; AX = bit for this course
    mov bx, bp
    add bx, bx              ; BX = mask offset
    test ENROLLED_MASK[bx], ax
    jz DS_NOT_ENROLLED      ; taken if the bit is clear
    ; drop: clear the bit (mask AND NOT bit), subtract units, restore slot
    mov dx, ax
    not dx                  ; DX = everything but this course
    and ENROLLED_MASK[bx], dx
    mov bx, bp              ; BX = student index (units offset)
    mov al, COURSE_UNITS[di]
    sub STUDENT_UNITS[bx], al
    inc COURSE_SLOTS[di]
    ; [OK] Dropped CS102. Remaining Load: 0/18 units.
    mov dx, offset MSG_DROPPED
    call PRINT_STR
    mov bx, di
    call PRINT_COURSE_CODE ; "CSxxx"
    mov dx, offset MSG_DROP_TAIL
    call PRINT_STR
    mov bx, bp
    xor ah, ah
    mov al, STUDENT_UNITS[bx]
    call PRINT_NUM
    mov dx, offset MSG_LOAD_TAIL
    call PRINT_STR
    call WAIT_KEY           ; let the user read the result
    ret
DS_NOT_FOUND:
    mov dx, offset MSG_NOT_FOUND
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc DS_RETRY_ID         ; taken when Enter was pressed
    ret
DS_BAD_COURSE:
    mov dx, offset MSG_BAD_COURSE
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc DS_RETRY_COURSE     ; taken when Enter was pressed
    ret
DS_NOT_ENROLLED:
    mov dx, offset MSG_NOT_ENROLLED
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc DS_RETRY_COURSE     ; taken when Enter was pressed
    ret
DROP_SUBJECT ENDP

; VIEW_COR_FEES  (flowchart 05 and 06, menu option 4)
; PURPOSE: clear the screen, show the student info, the enrolled subjects,
;          then units, tuition, misc fee, scholarship discount and total.
;          Offers the master summary at the end.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX, SI, DI, BP
; JUMPS: student not found, bad percent, yes/no answers
VIEW_COR_FEES PROC
    call CLEAR_SCREEN
    mov dx, offset TITLE_COR
    call PRINT_TITLE
    call SHOW_STUDENTS      ; reference list of registered students
VC_RETRY_ID:
    mov dx, offset MSG_ENTER_ID
    call PRINT_STR
    call READ_ID
    jc VC_NOT_FOUND         ; taken if invalid: treated as not found
    call FIND_STUDENT
    jc VC_NOT_FOUND         ; taken if the ID is not registered
    mov bp, bx              ; BP = student index
    ; ---- the COR gets its own clean screen ----
    call CLEAR_SCREEN
    mov dx, offset TITLE_COR
    call PRINT_TITLE
    ; user info first
    mov dx, offset MSG_COR_ID
    call PRINT_STR
    mov ax, bp
    mov cx, ID_LEN
    mul cx                  ; AX = index * 6 = ID offset
    mov dx, offset STUDENT_IDS
    add dx, ax
    call PRINT_ID
    call PRINT_NEWLINE
    mov dx, offset MSG_COR_NAME
    call PRINT_STR
    mov ax, bp
    mov cx, NAME_SLOT
    mul cx                  ; AX = index * 21 = name offset
    mov dx, offset STUDENT_NAMES
    add dx, ax
    call PRINT_NAME
    call PRINT_NEWLINE
    mov dx, offset MSG_COR_RULE
    call PRINT_STR          ; rule under the student info
    ; subjects next
    mov dx, offset MSG_SUBJECTS
    call PRINT_STR
    mov TEMP_UNITS, 0
    mov di, 0               ; DI = course index
VC_ROWS:
    mov cx, di
    mov ax, 1
    shl ax, cl              ; AX = bit for course DI
    mov bx, bp
    add bx, bx              ; BX = mask offset
    test ENROLLED_MASK[bx], ax
    jz VC_ROWS_NEXT         ; taken if this course is not enrolled
    mov dx, offset MSG_OPEN_NUM
    call PRINT_STR
    mov ax, di
    inc ax
    call PRINT_NUM          ; the course number in the label
    mov dx, offset MSG_CLOSE_NUM
    call PRINT_STR
    mov bx, di
    call PRINT_COURSE       ; print "CSxxx - Title (Nu)"
    call PRINT_NEWLINE
    xor ah, ah
    mov al, COURSE_UNITS[di]
    add TEMP_UNITS, ax      ; add this course to the total
VC_ROWS_NEXT:
    inc di
    cmp di, COURSE_COUNT
    jb VC_ROWS              ; repeats for all courses
    mov dx, offset MSG_COR_RULE
    call PRINT_STR          ; rule before the fee block
    ; tuition = units * 500
    mov ax, TEMP_UNITS
    mov bx, 500
    mul bx                  ; DX:AX = units * 500 (fits 16 bits)
    mov TEMP_TUITION, ax
    ; misc = 1500 if units >= 1, else 0
    mov TEMP_MISC, 1500
    cmp TEMP_UNITS, 0
    jne VC_MISC_DONE        ; taken if at least 1 unit
    mov TEMP_MISC, 0
VC_MISC_DONE:
    ; discount from the scholarship stored at registration
    mov TEMP_DISC, 0
    mov bx, bp
    cmp SCHOLAR_FLAG[bx], 0
    je VC_NO_DISC_CALC      ; taken if the student is not a scholar
    xor ah, ah
    mov al, SCHOLAR_PCT[bx]
    mov bx, ax              ; BX = percent (0-50, validated at registration)
    mov ax, TEMP_TUITION
    add ax, TEMP_MISC       ; AX = base (max 10500)
    mul bx                  ; DX:AX = base * percent (max 525000)
    mov bx, 100
    div bx                  ; AX = DX:AX / 100 = discount
    mov TEMP_DISC, ax
VC_NO_DISC_CALC:
    ; itemized table, numbers right-aligned to 5 columns
    mov dx, offset MSG_TOTAL_UNITS
    call PRINT_STR
    mov ax, TEMP_UNITS
    mov bl, 5
    call PRINT_NUM_PAD
    call PRINT_NEWLINE
    mov dx, offset MSG_TUITION
    call PRINT_STR
    mov ax, TEMP_TUITION
    mov bl, 5
    call PRINT_NUM_PAD
    mov dx, offset MSG_OPEN
    call PRINT_STR
    mov ax, TEMP_UNITS
    call PRINT_NUM
    mov dx, offset MSG_TUITION_TAIL
    call PRINT_STR
    mov dx, offset MSG_MISC
    call PRINT_STR
    mov ax, TEMP_MISC
    mov bl, 5
    call PRINT_NUM_PAD
    call PRINT_NEWLINE
    ; scholarship line
    mov dx, offset MSG_COR_SCHOLAR
    call PRINT_STR
    mov bx, bp
    cmp SCHOLAR_FLAG[bx], 0
    je VC_SCH_NO           ; taken if the student is not a scholar
    mov dx, offset MSG_SCHOLAR_YES
    call PRINT_STR
    xor ah, ah
    mov al, SCHOLAR_PCT[bx]
    call PRINT_NUM
    mov dx, offset MSG_PCT_END
    call PRINT_STR
    call PRINT_NEWLINE
    jmp VC_DISC_LINE
VC_SCH_NO:
    mov dx, offset MSG_SCHOLAR_NO
    call PRINT_STR
    call PRINT_NEWLINE
VC_DISC_LINE:
    mov bx, bp
    cmp SCHOLAR_FLAG[bx], 0
    je VC_NO_DISC_LINE     ; taken if the student is not a scholar
    mov dx, offset MSG_DISC
    call PRINT_STR
    mov ax, TEMP_DISC
    mov bl, 5
    call PRINT_NUM_PAD
    call PRINT_NEWLINE
VC_NO_DISC_LINE:
    mov dx, offset MSG_TOTAL
    call PRINT_STR
    mov ax, TEMP_TUITION
    add ax, TEMP_MISC
    sub ax, TEMP_DISC       ; AX = final total
    mov bl, 5
    call PRINT_NUM_PAD
    call PRINT_NEWLINE
    ; master summary, optional
    mov dx, offset MSG_SUMMARY_Q
    call READ_YN
    jc VC_DONE              ; taken if the answer is no
    call PRINT_MASTER_SUMMARY
VC_DONE:
    call WAIT_KEY           ; let the user read the result
    ret
VC_NOT_FOUND:
    mov dx, offset MSG_NOT_FOUND
    call PRINT_STR
    call ERR_WAIT           ; Enter = retry, other = menu
    jnc VC_RETRY_ID         ; taken when Enter was pressed
    ret
VIEW_COR_FEES ENDP

; PRINT_MASTER_SUMMARY
; PURPOSE: print the overall totals, then a row per course with its
;          remaining / original seats and how many students took it.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX, SI, DI
; JUMPS: course loop, unit sum loop
PRINT_MASTER_SUMMARY PROC
    call CLEAR_SCREEN
    mov dx, offset TITLE_SUMMARY
    call PRINT_TITLE
    ; total students, out of the 10 slots
    mov dx, offset MSG_TOTAL_STUD
    call PRINT_STR
    call COUNT_STUDENTS
    mov bl, 2
    call PRINT_NUM_PAD
    mov al, '/'
    call PRINT_CHAR
    mov ax, 10
    mov bl, 2
    call PRINT_NUM_PAD
    call PRINT_NEWLINE
    ; sum the units of every student
    mov ax, 0               ; AX = total units
    mov cx, 10
    mov si, offset STUDENT_UNITS
PMS_SUM:
    xor bh, bh
    mov bl, [si]
    add ax, bx
    inc si
    loop PMS_SUM            ; repeats for all 10 students
    mov TEMP_UNITS, ax
    mov dx, offset MSG_SUM_UNITS
    call PRINT_STR
    mov ax, TEMP_UNITS
    call PRINT_NUM
    call PRINT_NEWLINE
    ; total tuition = units * 500
    mov ax, TEMP_UNITS
    mov bx, 500
    mul bx
    mov TEMP_TUITION, ax
    mov dx, offset MSG_SUM_TUITION
    call PRINT_STR
    mov ax, TEMP_TUITION
    call PRINT_NUM
    call PRINT_NEWLINE
    call PRINT_NEWLINE
    ; one row per course
    mov di, 0               ; DI = course index
PMS_LOOP:
    mov dx, offset MSG_OPEN_NUM
    call PRINT_STR
    mov ax, di
    inc ax
    call PRINT_NUM          ; the course number
    mov dx, offset MSG_CLOSE_NUM
    call PRINT_STR
    mov bx, di
    call PRINT_COURSE       ; "CSxxx - Title (Nu)"
    mov dx, offset MSG_SLOTS
    call PRINT_STR
    xor ah, ah
    mov al, COURSE_SLOTS[di]
    mov bl, 2
    call PRINT_NUM_PAD
    mov al, '/'
    call PRINT_CHAR
    xor ah, ah
    mov al, COURSE_CAP[di]
    mov bl, 2
    call PRINT_NUM_PAD
    mov dx, offset MSG_ENR
    call PRINT_STR
    xor ah, ah
    mov al, COURSE_CAP[di]
    sub al, COURSE_SLOTS[di] ; enrolled = capacity - slots left
    mov bl, 2
    call PRINT_NUM_PAD
    call PRINT_NEWLINE
    inc di
    cmp di, COURSE_COUNT
    jb PMS_LOOP             ; repeats for all courses
    ret
PRINT_MASTER_SUMMARY ENDP

; CLEAR_SCREEN
; PURPOSE: clear the console and put the cursor at the top-left.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX
; JUMPS: none
CLEAR_SCREEN PROC
    mov ah, 06h             ; BIOS: scroll up window
    mov al, 0               ; 0 = clear the entire window
    mov bh, 07h             ; blank attribute: light gray on black
    mov cx, 0               ; upper left: row 0, column 0
    mov dx, 184Fh           ; lower right: row 24 (18h), column 79 (4Fh)
    int 10h
    mov ah, 02h             ; BIOS: set cursor position
    mov bh, 0               ; page 0
    mov dx, 0               ; row 0, column 0
    int 10h
    ret                     ; back to caller
CLEAR_SCREEN ENDP

; PRINT_BORDER
; PURPOSE: print one frame border line: '+' + the char in AL, BOX_WIDTH
;          times, '+' and a new line.
; IN : AL = border character ('=' or '-')
; OUT: none
; USES: AX, BX, CX
; JUMPS: repeat loop
PRINT_BORDER PROC
    mov bl, al              ; BL keeps the border char (PRINT_CHAR uses DL)
    mov al, '+'
    call PRINT_CHAR
    mov cx, BOX_WIDTH       ; 38 columns between the corners
PB_LOOP:
    mov al, bl
    call PRINT_CHAR
    loop PB_LOOP            ; repeats BOX_WIDTH times
    mov al, '+'
    call PRINT_CHAR
    call PRINT_NEWLINE
    ret                     ; back to caller
PRINT_BORDER ENDP

; PRINT_TITLE
; PURPOSE: print a framed title:
;            +======================================+
;            |  TITLE                               |
;            +--------------------------------------+
; IN : DX = title string ('$'-terminated, up to 36 chars)
; OUT: none
; USES: AX, BX, CX, DX, SI
; JUMPS: title end, padding loop
PRINT_TITLE PROC
    push dx                 ; keep the title offset
    mov al, '='
    call PRINT_BORDER       ; top border
    pop dx
    push dx                 ; keep it again for the length scan
    mov al, '|'
    call PRINT_CHAR
    mov al, ' '
    call PRINT_CHAR
    call PRINT_CHAR         ; two spaces after the bar
    pop dx
    call PRINT_STR          ; the title text
    ; measure the title: CX = its length
    mov si, dx
    mov cx, 0
PT_LEN:
    mov al, [si]
    cmp al, '$'
    je PT_PAD               ; taken at the end of the title
    inc cx
    inc si
    jmp PT_LEN
PT_PAD:
    mov bx, BOX_WIDTH - 2
    sub bx, cx              ; BX = padding spaces left
    jbe PT_RIGHT            ; taken if the title already fills the box
PT_SP:
    mov al, ' '
    call PRINT_CHAR
    dec bx
    jnz PT_SP               ; repeats until the padding is used up
PT_RIGHT:
    mov al, '|'
    call PRINT_CHAR
    call PRINT_NEWLINE
    mov al, '-'
    call PRINT_BORDER       ; bottom border
    ret                     ; back to caller
PRINT_TITLE ENDP

; WAIT_KEY
; PURPOSE: show a continue prompt and wait for one key press.
; IN : none
; OUT: none
; USES: AX, DX
; JUMPS: none
WAIT_KEY PROC
    mov dx, offset MSG_CONTINUE
    call PRINT_STR
    call READ_KEY           ; no echo: the screen clears next anyway
    ret                     ; back to caller
WAIT_KEY ENDP

; ERR_WAIT
; PURPOSE: after an error message, let the user retype or go home.
; IN : none
; OUT: CF = 0 to retry (Enter), CF = 1 for the menu (any other key)
; USES: AX, BX, DX
; JUMPS: retry answer
ERR_WAIT PROC
    mov dx, offset MSG_ERR_WAIT
    call PRINT_STR
    call READ_KEY           ; AL = key, no echo
    mov bl, al              ; BL keeps the key (PRINT_NEWLINE may change AL)
    call PRINT_NEWLINE
    cmp bl, 0Dh
    je EW_RETRY             ; taken when Enter was pressed
    stc                     ; go home
    ret
EW_RETRY:
    clc                     ; retype
    ret
ERR_WAIT ENDP

; PRINT_STR
; PURPOSE: print the '$'-terminated string at DS:DX.
; IN : DX = string offset, DS = data segment
; OUT: none (text appears on screen)
; USES: AX (AH = DOS function 09h)
; JUMPS: none
PRINT_STR PROC
    mov ah, 09h             ; DOS: write string up to '$'
    int 21h
    ret                     ; back to caller
PRINT_STR ENDP

; PRINT_NEWLINE
; PURPOSE: move the cursor to the start of the next line.
; IN : none
; OUT: none
; USES: AX, DX
; JUMPS: none
PRINT_NEWLINE PROC
    mov dx, offset CRLF     ; DS:DX -> CR LF '$'
    call PRINT_STR
    ret                     ; back to caller
PRINT_NEWLINE ENDP

; PRINT_CHAR
; PURPOSE: print the character in AL at the cursor.
; IN : AL = character to print
; OUT: none
; USES: AX, DX (DL = character for DOS function 02h)
; JUMPS: none
PRINT_CHAR PROC
    mov dl, al              ; DOS prints the char in DL
    mov ah, 02h             ; DOS: write one character
    int 21h
    ret                     ; back to caller
PRINT_CHAR ENDP

; READ_KEY
; PURPOSE: wait for a key press and return it without echo.
; IN : none
; OUT: AL = ASCII code of the key
; USES: AX (AH = DOS function 07h)
; JUMPS: none
READ_KEY PROC
    mov ah, 07h             ; DOS: read char, no echo (AH=8 is not documented for emu8086)
    int 21h
    ret                     ; back to caller
READ_KEY ENDP

; READ_STRING
; PURPOSE: read one line with DOS buffered input and store the first CX
;          characters at ES:DI, padding the rest of the slot with spaces.
;          Characters beyond the slot are discarded.
; IN : DI = destination offset, CX = slot size in chars (max 21)
; OUT: the slot is filled (characters then spaces); DI is unchanged
; USES: AX, CX, DX, SI (CX and DI are pushed only around INT 21h)
; JUMPS: CR ends the copy; the slot budget ends or skips the copy
READ_STRING PROC
    push cx                 ; keep the slot size across INT 21h
    push di                 ; keep the destination across INT 21h
    mov NAME_BUF, cl        ; buffer max = slot size
    inc NAME_BUF            ; one more so the CR fits as well
    mov ah, 0Ah             ; DOS: buffered input with echo
    mov dx, offset NAME_BUF
    int 21h
    call PRINT_NEWLINE      ; emu8086 echoes no line break after 0Ah
    pop di                  ; DI = destination slot
    pop cx                  ; CX = slot size again
    push di                 ; keep the slot start: STOSB moves DI on
    mov si, offset NAME_BUF+2 ; SI -> first typed character
    dec cx                  ; CX = chars we may store (slot - '$')
    jcxz COPY_DONE          ; taken if only the '$' fits
COPY_LOOP:
    lodsb                   ; AL = next typed char, SI moves on
    cmp al, 0Dh             ; CR = end of the typed line
    je COPY_DONE            ; taken when Enter was pressed
    stosb                   ; store the char at ES:DI, DI moves on
    loop COPY_LOOP          ; repeats while the slot budget lasts
COPY_DONE:
    jcxz PAD_DONE           ; taken if the slot is already full
PAD_LOOP:
    mov al, ' '
    stosb                   ; pad the rest of the slot with spaces
    loop PAD_LOOP           ; repeats for the remaining bytes
PAD_DONE:
    pop di                  ; DI = slot start again for the caller
    ret                     ; back to caller
READ_STRING ENDP

; READ_ID
; PURPOSE: read a Student ID (4-6 digits) into ID_TEMP.
; IN : none
; OUT: ID_TEMP = 6 chars, space padded; CF = 1 if the ID is invalid
; USES: AX, BX, CX, DX, SI, DI
; JUMPS: validation result
READ_ID PROC
    mov di, offset ID_TEMP
    mov cx, ID_LEN + 2      ; 6 digits + 1 probe digit + the '$' reserve
    call READ_STRING
    call VALIDATE_ID
    ret
READ_ID ENDP

; VALIDATE_ID
; PURPOSE: an ID is 4-6 digits (leading zeros count), nothing else.
;          The probe character catches a 7+ digit entry that the bounded
;          read would otherwise cut down to a valid-looking 6.
; IN : ID_TEMP = the typed field (6 digits + probe)
; OUT: CF = 0 valid, CF = 1 invalid
; USES: AX, BX, CX, DX, SI
; JUMPS: padding started, bad character, no digit, too many digits
VALIDATE_ID PROC
    mov si, offset ID_TEMP
    mov cx, ID_LEN + 1      ; 6 digits + the overflow probe
    mov bx, 0               ; BX = digit count
    mov dx, 0               ; DL = 1 once the padding started
VI_LOOP:
    mov al, [si]
    inc si
    cmp al, ' '
    je VI_SPACE             ; taken at the first padding space
    cmp dl, 0
    jne VI_BAD              ; taken if a digit comes after a space
    cmp al, '0'
    jb VI_BAD               ; taken below '0'
    cmp al, '9'
    ja VI_BAD               ; taken above '9'
    inc bx
    jmp VI_NEXT
VI_SPACE:
    mov dl, 1
VI_NEXT:
    loop VI_LOOP            ; repeats for all 7 chars
    cmp bx, ID_MIN
    jb VI_BAD               ; taken if fewer than 4 digits were typed
    cmp bx, ID_LEN
    ja VI_BAD               ; taken if more than 6 digits were typed
    clc                     ; valid
    ret
VI_BAD:
    stc                     ; invalid
    ret
VALIDATE_ID ENDP

; TRIM_NAME
; PURPOSE: normalize a name slot in place: drop leading spaces and
;          collapse repeated spaces to one, then pad with spaces again.
; IN : DI = name slot offset (20 chars + '$')
; OUT: the slot holds the clean name; DI is unchanged
; USES: AX, BX, CX, DX, SI
; JUMPS: all spaces, copy loop, padding
TRIM_NAME PROC
    push di
    mov si, di              ; SI = read pointer
    mov cx, NAME_LEN
TN_SKIP:
    jcxz TN_DONE
    mov al, [si]
    cmp al, ' '
    jne TN_COPY             ; taken at the first real character
    inc si
    dec cx
    jmp TN_SKIP
TN_COPY:
    mov bx, 0               ; BX = characters written
TN_LOOP:
    mov al, [si]
    inc si
    dec cx
    mov [di], al
    inc di
    inc bx
    cmp al, ' '
    jne TN_MORE             ; taken if the char is not a space
TN_SKIP2:
    jcxz TN_PAD
    mov al, [si]
    cmp al, ' '
    jne TN_MORE             ; taken at the next real character
    inc si
    dec cx
    jmp TN_SKIP2
TN_MORE:
    jcxz TN_PAD
    jmp TN_LOOP
TN_PAD:
    mov cx, NAME_LEN
    sub cx, bx              ; CX = spaces still needed
    jz TN_DONE
TN_PAD_LOOP:
    mov al, ' '
    mov [di], al
    inc di
    loop TN_PAD_LOOP
TN_DONE:
    pop di
    ret
TRIM_NAME ENDP

; VALIDATE_NAME
; PURPOSE: a name must have letters, spaces or '.', and at least one
;          letter (so "." alone or spaces alone are rejected).
; IN : DI = name slot offset
; OUT: CF = 0 valid, CF = 1 invalid
; USES: AX, BX, CX, SI
; JUMPS: bad character, no letter
VALIDATE_NAME PROC
    mov si, di              ; SI = scan pointer
    mov cx, NAME_LEN
    mov bx, 0               ; BX = letter count
VN_LOOP:
    mov al, [si]
    inc si
    cmp al, ' '
    je VN_NEXT              ; space is allowed
    cmp al, '.'
    je VN_NEXT              ; '.' is the one allowed special (Mr. Ms.)
    cmp al, 'A'
    jb VN_BAD               ; taken below 'A' (digits, punctuation)
    cmp al, 'Z'
    jbe VN_LETTER           ; taken for A-Z
    cmp al, 'a'
    jb VN_BAD               ; taken between 'Z' and 'a'
    cmp al, 'z'
    ja VN_BAD               ; taken above 'z'
VN_LETTER:
    inc bx
VN_NEXT:
    loop VN_LOOP            ; repeats for all 20 chars
    cmp bx, 0
    je VN_BAD               ; taken if there is no letter at all
    clc                     ; valid
    ret
VN_BAD:
    stc                     ; invalid
    ret
VALIDATE_NAME ENDP

; CHECK_DUP_NAME
; PURPOSE: check whether a name already exists, ignoring case.
;          The ID does not matter: the same name is rejected even
;          under a different ID.
; IN : DI = candidate name slot offset
; OUT: CF = 1 if the name is already stored for any slot
; USES: AX, BX, CX, DX, SI, DI (BP is saved)
; JUMPS: empty slot, same slot, different name, all slots checked
CHECK_DUP_NAME PROC
    push bp
    mov bp, di              ; BP = candidate offset
    mov bx, 0               ; BX = slot index
CDN_SLOT:
    mov ax, bx
    mov cx, ID_LEN
    mul cx                  ; AX = index * 6
    mov si, offset STUDENT_IDS
    add si, ax
    mov al, [si]
    cmp al, 0
    je CDN_NEXT             ; empty slot: nothing to compare
    mov ax, bx
    mov cx, NAME_SLOT
    mul cx                  ; AX = index * 21
    mov si, offset STUDENT_NAMES
    add si, ax
    cmp si, bp
    je CDN_NEXT             ; don't compare the slot being written
    mov di, bp              ; DI = candidate name
    mov cx, NAME_LEN
CDN_CMP:
    mov al, [si]
    call TO_UPPER
    mov dl, [di]
    push ax
    mov al, dl
    call TO_UPPER
    mov dl, al
    pop ax
    cmp al, dl
    jne CDN_NEXT            ; taken if the names differ
    inc si
    inc di
    loop CDN_CMP            ; repeats for all 20 chars
    stc                     ; all equal: duplicate
    pop bp
    ret
CDN_NEXT:
    inc bx
    cmp bx, 10
    jb CDN_SLOT             ; repeats for all 10 slots
    clc                     ; no duplicate
    pop bp
    ret
CHECK_DUP_NAME ENDP

; TO_UPPER
; PURPOSE: convert a letter to uppercase.
; IN : AL = character
; OUT: AL = uppercase form (only 'a'-'z' change)
; USES: AL
; JUMPS: not a lowercase letter
TO_UPPER PROC
    cmp al, 'a'
    jb TU_DONE              ; taken below 'a'
    cmp al, 'z'
    ja TU_DONE              ; taken above 'z'
    sub al, 20h             ; 'a'-'z' -> 'A'-'Z'
TU_DONE:
    ret                     ; back to caller
TO_UPPER ENDP

; PRINT_NAME
; PURPOSE: print a 20-character name slot.
; IN : DX = name offset
; OUT: none
; USES: AX, CX, SI
; JUMPS: character loop
PRINT_NAME PROC
    mov si, dx
    mov cx, NAME_LEN
PNM_LOOP:
    mov al, [si]
    call PRINT_CHAR
    inc si
    loop PNM_LOOP           ; repeats for all 20 chars
    ret                     ; back to caller
PRINT_NAME ENDP

; PRINT_ID
; PURPOSE: print a 6-character ID field (the trailing spaces keep the
;          columns of the student list aligned).
; IN : DX = ID offset
; OUT: none
; USES: AX, CX, SI
; JUMPS: character loop
PRINT_ID PROC
    mov si, dx
    mov cx, ID_LEN
PI_LOOP:
    mov al, [si]
    call PRINT_CHAR
    inc si
    loop PI_LOOP            ; repeats for all 6 chars
    ret                     ; back to caller
PRINT_ID ENDP

; READ_NUM
; PURPOSE: read a decimal number (up to 6 digits) and convert it.
; IN : none
; OUT: AX = value, CF = 1 if invalid (empty, non-digit, or above 65535)
; USES: AX, BX, CX, DX, SI
; JUMPS: bad character, overflow, end of line
READ_NUM PROC
    mov NUM_BUF, 7          ; max 6 digits + CR
    mov ah, 0Ah             ; DOS: buffered input with echo
    mov dx, offset NUM_BUF
    int 21h
    call PRINT_NEWLINE      ; emu8086 echoes no line break after 0Ah
    mov si, offset NUM_BUF+2 ; SI -> first typed character
    mov bx, 0               ; BX = value built so far
    mov cx, 0               ; CX = digits accepted
RN_NEXT:
    mov al, [si]
    inc si
    cmp al, 0Dh             ; CR = end of the typed line
    je RN_END               ; taken at the end of the line
    sub al, '0'             ; ASCII -> digit value
    cmp al, 9
    ja RN_BAD               ; taken if the char is not a digit
    cmp bx, 6553
    ja RN_BAD               ; taken if *10 would not fit 16 bits
    push ax                 ; keep the digit
    mov ax, bx
    mov dx, 10
    mul dx                  ; DX:AX = BX * 10 (DX = 0 here)
    pop dx                  ; DL = digit
    xor dh, dh              ; DX = digit only
    add ax, dx
    jc RN_BAD               ; taken if the value passes 65535
    mov bx, ax
    inc cx
    jmp RN_NEXT
RN_END:
    cmp cx, 0
    je RN_BAD               ; taken if no digit was typed
    mov ax, bx              ; AX = parsed value
    clc                     ; valid
    ret
RN_BAD:
    stc                     ; invalid
    ret
READ_NUM ENDP

; PRINT_NUM
; PURPOSE: print AX as an unsigned decimal number.
; IN : AX = value
; OUT: none
; USES: AX, CX, DX, SI
; JUMPS: digit loop
PRINT_NUM PROC
    mov si, 10              ; divisor
    mov cx, 0               ; CX = digits pushed
PN_DIV:
    mov dx, 0               ; clear the high word for DIV
    div si                  ; AX = value / 10, DX = last digit
    push dx                 ; keep the digit
    inc cx
    cmp ax, 0               ; more digits?
    jne PN_DIV              ; taken while the quotient is not 0
PN_PRINT:
    pop ax                  ; AL = digit
    add al, '0'             ; digit -> ASCII
    call PRINT_CHAR
    loop PN_PRINT           ; repeats for every pushed digit
    ret
PRINT_NUM ENDP

; PRINT_NUM_PAD
; PURPOSE: print AX right-aligned in a field of BL columns.
; IN : AX = value, BL = field width
; OUT: none
; USES: AX, BX, CX, DX, SI
; JUMPS: padding loop, digit loop
PRINT_NUM_PAD PROC
    mov si, 10              ; divisor
    mov cx, 0               ; CX = digits pushed
PNP_DIV:
    mov dx, 0               ; clear the high word for DIV
    div si                  ; AX = value / 10, DX = last digit
    push dx                 ; keep the digit
    inc cx
    cmp ax, 0               ; more digits?
    jne PNP_DIV             ; taken while the quotient is not 0
    sub bl, cl              ; BL = spaces still needed
    jbe PNP_DIGITS          ; taken if the field is already full
PNP_SPACE:
    mov al, ' '
    call PRINT_CHAR
    dec bl
    jnz PNP_SPACE           ; repeats until the field is filled
PNP_DIGITS:
    pop ax                  ; AL = digit
    add al, '0'             ; digit -> ASCII
    call PRINT_CHAR
    loop PNP_DIGITS         ; repeats for every pushed digit
    ret
PRINT_NUM_PAD ENDP

; FIND_STUDENT
; PURPOSE: search the ID slots for the ID in ID_TEMP (exact text, so
;          01234 and 1234 are different IDs).
; IN : ID_TEMP = ID to find
; OUT: BX = index if found (CF = 0); CF = 1 if not found
; USES: AX, CX, DX, SI, DI
; JUMPS: empty slot, char mismatch, scan end
FIND_STUDENT PROC
    mov bx, 0               ; BX = index
FS_SLOT:
    mov ax, bx
    mov cx, ID_LEN
    mul cx                  ; AX = index * 6
    mov si, offset STUDENT_IDS
    add si, ax              ; SI -> this slot's ID
    mov al, [si]
    cmp al, 0
    je FS_NEXT              ; empty slot: no match
    mov di, offset ID_TEMP
    mov cx, ID_LEN
FS_CMP:
    mov al, [si]
    mov dl, [di]
    cmp al, dl
    jne FS_NEXT             ; taken if the IDs differ
    inc si
    inc di
    loop FS_CMP             ; repeats for all 6 chars
    clc                     ; found, BX = index
    ret
FS_NEXT:
    inc bx
    cmp bx, 10
    jb FS_SLOT              ; repeats for all 10 slots
    stc                     ; not found
    ret
FIND_STUDENT ENDP

; FIND_FREE_SLOT
; PURPOSE: find the first empty student slot (ID first char = 0).
; IN : none
; OUT: BX = index if found (CF = 0); CF = 1 if the table is full
; USES: BX, SI
; JUMPS: empty slot found, scan end
FIND_FREE_SLOT PROC
    mov bx, 0               ; BX = index
    mov si, 0               ; SI = index * 6 = ID offset
FF_LOOP:
    cmp STUDENT_IDS[si], 0
    je FF_FOUND             ; taken at the first empty slot
    add si, ID_LEN
    inc bx
    cmp bx, 10
    jb FF_LOOP              ; repeats for all 10 slots
    stc                     ; no free slot
    ret
FF_FOUND:
    clc                     ; free slot, BX = index
    ret
FIND_FREE_SLOT ENDP

; COUNT_STUDENTS
; PURPOSE: count the registered students (ID first char not 0).
; IN : none
; OUT: AX = count
; USES: AX, CX, SI
; JUMPS: occupied slot found, scan end
COUNT_STUDENTS PROC
    mov ax, 0               ; AX = count
    mov cx, 10              ; 10 slots to scan
    mov si, 0               ; SI = index * 6 = ID offset
CS_LOOP:
    cmp STUDENT_IDS[si], 0
    je CS_SKIP              ; taken if this slot is empty
    inc ax
CS_SKIP:
    add si, ID_LEN
    loop CS_LOOP            ; repeats for all 10 slots
    ret
COUNT_STUDENTS ENDP

; SHOW_STUDENTS
; PURPOSE: print ID and name of every registered student as a
;          reference list, or a note when the list is empty.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX, SI, DI
; JUMPS: empty slot, scan end
SHOW_STUDENTS PROC
    call COUNT_STUDENTS
    cmp ax, 0
    jne SS_SOME             ; taken if at least 1 student exists
    mov dx, offset MSG_NO_STUDENTS
    call PRINT_STR
    ret
SS_SOME:
    mov dx, offset MSG_STUDENT_LIST
    call PRINT_STR
    mov di, 0               ; DI = student index
SS_LOOP:
    mov ax, di
    mov cx, ID_LEN
    mul cx                  ; AX = index * 6
    mov si, ax              ; SI = ID offset
    mov al, STUDENT_IDS[si]
    cmp al, 0
    je SS_NEXT              ; taken if this slot is empty
    mov dx, offset STUDENT_IDS
    add dx, si
    call PRINT_ID           ; the ID
    mov dx, offset MSG_TWO_SP
    call PRINT_STR          ; two spaces
    mov ax, di
    mov cx, NAME_SLOT
    mul cx                  ; AX = index * 21 = name offset
    mov dx, offset STUDENT_NAMES
    add dx, ax
    call PRINT_NAME         ; the name
    cmp SCHOLAR_FLAG[di], 0
    je SS_NO_MARK           ; taken if not a scholar
    mov dx, offset MSG_SCHOLAR_MARK
    call PRINT_STR
    xor ah, ah
    mov al, SCHOLAR_PCT[di]
    call PRINT_NUM
    mov dx, offset MSG_PCT_MARK
    call PRINT_STR
SS_NO_MARK:
    call PRINT_NEWLINE
SS_NEXT:
    inc di
    cmp di, 10
    jb SS_LOOP              ; repeats for all 10 slots
    ret
SHOW_STUDENTS ENDP

; PRINT_CATALOG
; PURPOSE: print the course catalog with units and slots left.
; IN : none
; OUT: none
; USES: AX, BX, DX
; JUMPS: loop over the courses
PRINT_CATALOG PROC
    mov dx, offset MSG_CATALOG
    call PRINT_STR
    mov bx, 0               ; BX = course index
PC_LOOP:
    mov dx, offset MSG_OPEN_NUM
    call PRINT_STR
    mov ax, bx
    inc ax
    call PRINT_NUM          ; the course number label
    mov dx, offset MSG_CLOSE_NUM
    call PRINT_STR
    call PRINT_COURSE       ; "CSxxx - Title (Nu)"
    mov dx, offset MSG_SLOTS
    call PRINT_STR
    xor ah, ah
    mov al, COURSE_SLOTS[bx]
    call PRINT_NUM
    call PRINT_NEWLINE
    inc bx
    cmp bx, COURSE_COUNT
    jb PC_LOOP              ; repeats for all courses
    ret
PRINT_CATALOG ENDP

; PRINT_COURSE
; PURPOSE: print "CSxxx - Title (Nu)" for one course.
; IN : BX = course index 0..9
; OUT: none
; USES: AX, CX, DX, SI
; JUMPS: none
PRINT_COURSE PROC
    mov si, bx
    add si, si              ; SI = index * 2 = word offset of the code
    mov dx, COURSE_CODE_PTRS[si]
    call PRINT_STR          ; the course code
    mov dx, offset MSG_DASH
    call PRINT_STR          ; " - "
    mov dx, COURSE_TITLE_PTRS[si]
    call PRINT_STR          ; the course title
    mov dx, offset MSG_OPEN
    call PRINT_STR          ; " ("
    xor ah, ah
    mov al, COURSE_UNITS[bx]
    call PRINT_NUM          ; the units
    mov dx, offset MSG_U_CLOSE
    call PRINT_STR          ; "u)"
    ret
PRINT_COURSE ENDP

; PRINT_COURSE_CODE
; PURPOSE: print the course code ("CSxxx") of one course.
; IN : BX = course index 0..9
; OUT: none
; USES: AX, DX, SI
; JUMPS: none
PRINT_COURSE_CODE PROC
    mov si, bx
    add si, si              ; SI = index * 2 = word offset of the code
    mov dx, COURSE_CODE_PTRS[si]
    call PRINT_STR          ; the course code
    ret                     ; back to caller
PRINT_COURSE_CODE ENDP

; READ_YN
; PURPOSE: print a prompt and read a yes/no key.  Any key other than
;          Y/y/N/n prints an error and repeats the same prompt.
; IN : DX = prompt offset
; OUT: CF = 0 for yes (Y or y), CF = 1 for no (N or n)
; USES: AX, BX, DX
; JUMPS: yes, no, invalid key retry
READ_YN PROC
    mov YN_PROMPT, dx      ; keep the prompt for the retry loop
RY_READ:
    mov dx, YN_PROMPT
    call PRINT_STR          ; the prompt (again after a bad key)
    call READ_KEY           ; AL = key, no echo
    mov bl, al              ; BL keeps the key
    call PRINT_CHAR         ; echo it
    call PRINT_NEWLINE
    cmp bl, 'y'
    je RY_YES               ; taken for lowercase y
    cmp bl, 'Y'
    je RY_YES               ; taken for uppercase Y
    cmp bl, 'n'
    je RY_NO                ; taken for lowercase n
    cmp bl, 'N'
    je RY_NO                ; taken for uppercase N
    mov dx, offset MSG_BAD_YN
    call PRINT_STR
    jmp RY_READ             ; ask the same question again
RY_NO:
    stc                     ; no
    ret
RY_YES:
    clc                     ; yes
    ret
READ_YN ENDP

code ends
end start
