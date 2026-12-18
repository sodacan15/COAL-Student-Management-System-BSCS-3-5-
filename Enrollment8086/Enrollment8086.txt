; FILENAME: Enrollment8086.asm
; PROJECT : Student Enrollment System - COAL final project
; PLATFORM: emu8086, Intel 8086 16-bit, DOS console program (.exe)
;
; WHAT IT DOES
;   Registers students (ID + name), enrolls and drops subjects with
;   unit, duplicate and slot checks, then prints a Certificate of
;   Registration with tuition, misc fee, optional scholarship discount
;   and a master summary.  Every screen starts with a cleared console
;   and a framed title, and every operation waits for a key so the
;   result can be read before the menu returns.
;
; .DATA ARRAYS (offset formulas)
;   STUDENT_IDS   : DW 10 DUP(0)      offset = index * 2   (0 = empty slot)
;   STUDENT_NAMES : DB 210 DUP('$')   offset = index * 21  (20 chars + terminator)
;   STUDENT_UNITS : DB 10 DUP(0)      offset = index
;   ENROLLED_MASK : DB 10 DUP(0)      offset = index, bit i = course i+1
;   COURSE_UNITS  : DB 3, 4, 3, 3, 2, 6, 6, 4  offset = course number - 1
;   COURSE_SLOTS  : DB 5, 5, 5, 5, 5  offset = course number - 1
;   SCHOLAR_FLAG  : DB 10 DUP(0)      offset = index, 1 = has a scholarship
;   SCHOLAR_PCT   : DB 10 DUP(0)      offset = index, discount percent 0-50
;
; REGISTER CONVENTIONS (whole program)
;   DS = ES = data segment, set once at start and never changed.
;   AX = general accumulator and routine return value.
;   DX = string offset argument for PRINT_STR (char for PRINT_CHAR).
;   SI = array / string pointer (index * 21 for name slots).
;   DI = scratch index / pointer.  BX = scratch.  CX = loop count.
;   BP = a plain scratch register, NEVER used for memory addressing
;        (on 8086 [bp] would address the stack segment, not the data).
;   Helpers may clobber AX, and DX where their header says so;
;   callers PUSH what they need to keep.

BOX_WIDTH EQU 38            ; columns between the frame corners

data segment
    ; ---- student tables (parallel arrays, 10 slots) ----
    STUDENT_IDS     DW 10 DUP(0)        ; 16-bit IDs, 0 = empty slot
    STUDENT_NAMES   DB 210 DUP('$')     ; 10 x 21-byte slots, 20 chars + terminator
    STUDENT_UNITS   DB 10 DUP(0)        ; enrolled units per student
    ENROLLED_MASK   DB 10 DUP(0)        ; bit i set = enrolled in course i+1
    SCHOLAR_FLAG    DB 10 DUP(0)        ; 1 = the student has a scholarship
    SCHOLAR_PCT     DB 10 DUP(0)        ; discount percent for scholars (0-50)

    ; ---- course catalog (8 courses) ----
    COURSE_UNITS    DB 3, 4, 3, 3, 2, 6, 6, 4 ; units per course
    COURSE_SLOTS    DB 5, 5, 5, 5, 5, 5, 5, 5 ; seats left per course

    ; ---- course text and pointer tables ----
    C1              DB 'CS101$'
    C2              DB 'CS102$'
    C3              DB 'CS103$'
    C4              DB 'CS104$'
    C5              DB 'CS105$'
    C6              DB 'CS106$'
    C7              DB 'CS107$'
    C8              DB 'CS108$'
    T1              DB 'Intro to Computing$'
    T2              DB 'Assembly Lang$'
    T3              DB 'Data Structures$'
    T4              DB 'Computer Org$'
    T5              DB 'Discrete Math$'
    T6              DB 'Algorithms$'
    T7              DB 'Database Systems$'
    T8              DB 'Networking$'
    COURSE_CODE_PTRS  DW C1, C2, C3, C4, C5, C6, C7, C8 ; offset = course index * 2
    COURSE_TITLE_PTRS DW T1, T2, T3, T4, T5, T6, T7, T8 ; offset = course index * 2

    ; ---- input buffers ----
    CRLF            DB 13, 10, '$'
    NAME_BUF        DB 21, 0, 22 DUP(0) ; DOS 0Ah: 20 chars plus carriage return
    NUM_BUF         DB 7, 0, 8 DUP(0)   ; DOS 0Ah buffer: max 6 digits + CR

    ; ---- computation temps (scalars, not arrays) ----
    TEMP_UNITS      DW 0               ; total units shown in the COR
    TEMP_TUITION    DW 0               ; tuition for the COR
    TEMP_MISC       DW 0               ; misc fee for the COR
    TEMP_DISC       DW 0               ; discount for the COR
    YN_PROMPT       DW 0               ; prompt offset retained for strict Y/N retries

    ; ---- screen frames ----
    TITLE_MENU      DB '8086 STUDENT ENROLLMENT SYSTEM$'
    TITLE_REGISTER  DB 'REGISTER STUDENT$'
    TITLE_ENROLL    DB 'ENROLL SUBJECT$'
    TITLE_DROP      DB 'DROP SUBJECT$'
    TITLE_COR       DB 'CERTIFICATE OF REGISTRATION$'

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
    MSG_ENTER_ID    DB 'Enter Student ID (1-65535): $'
    MSG_ENTER_NAME  DB 'Enter Student Name (Max 20 chars): $'
    MSG_BAD_NAME    DB '[ERROR] Use letters, spaces and periods only.', 13, 10, '$'
    MSG_OK          DB '[OK] Operation completed successfully.', 13, 10, '$'
    MSG_BAD_ID      DB '[ERROR] Invalid ID', 13, 10, '$'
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
    MSG_SELECT      DB 'Select Course Number (1-8): $'
    MSG_SELECT_DROP DB 'Select Course Number to Drop (1-8): $'
    MSG_DASH        DB ' - $'
    MSG_OPEN        DB ' ($'
    MSG_U_CLOSE     DB ' units)$'
    MSG_SLOTS       DB ' | Slots: $'
    MSG_ENROLLED    DB '[OK] Enrolled in $'
    MSG_ENROLL_TAIL DB ' units). Current Load: $'
    MSG_LOAD_TAIL   DB '/18 units.', 13, 10, '$'
    MSG_DROPPED     DB '[OK] Dropped $'
    MSG_DROP_TAIL   DB '. Remaining Load: $'
    MSG_ENROLLED_LIST DB 13, 10, '--- ENROLLED SUBJECTS ---', 13, 10, '$'
    MSG_COR_ID      DB 'Student ID   : $'
    MSG_COR_NAME    DB 'Student Name : $'
    MSG_SCHOLAR_STATUS DB 'Scholarship  : $'
    MSG_YES_TEXT   DB 'Yes$'
    MSG_NO_TEXT    DB 'No$'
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
    MSG_COR_LINE    DB ' - $'
    MSG_NUM_CLOSE   DB ') $'
    MSG_SUMMARY_Q   DB 'Print master summary? (Y/N): $'
    MSG_TOTAL_STUD  DB 'Total students : $'
    MSG_SLOTS_LEFT  DB ' slots left: $'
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
; PURPOSE: read and validate an ID, reject duplicates and a full table,
;          read a bounded name, and store the new record.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX, SI, DI, BP
; JUMPS: bad ID, full table, duplicate ID
REGISTER_STUDENT PROC
    call CLEAR_SCREEN
    mov dx, offset TITLE_REGISTER
    call PRINT_TITLE
RS_RETRY_ID:
    mov dx, offset MSG_ENTER_ID
    call PRINT_STR
    call READ_NUM
    jc RS_BAD_ID            ; taken if the ID is not numeric or too big
    cmp ax, 1000
    jb RS_BAD_ID            ; taken if the ID has fewer than 4 digits
    mov bp, ax              ; BP keeps the ID
    call COUNT_STUDENTS
    cmp ax, 10
    jae RS_FULL             ; taken if all 10 slots are used
    mov ax, bp
    call FIND_STUDENT
    jnc RS_DUP              ; taken if the ID already exists
    call FIND_FREE_SLOT     ; CF=1 impossible here (count < 10)
    mov ax, bx
    mov cx, 21
    mul cx                  ; AX = index * 21
    mov di, offset STUDENT_NAMES
    add di, ax              ; DI -> this student's name slot
    push bx                 ; keep the index
RS_ASK_NAME:
    mov dx, offset MSG_ENTER_NAME
    call PRINT_STR
    mov cx, 21              ; slot size (20 chars + terminator)
    push di                 ; keep the slot start for a retry
    call READ_STRING        ; bounded read into ES:DI
    pop si                  ; SI = slot start
    ; reject an empty or all-space name
    mov di, si
RS_CHECK_NAME:
    mov al, [di]
    cmp al, ' '
    jne RS_CHECKED          ; taken at the first non-space char
    inc di
    jmp RS_CHECK_NAME
RS_CHECKED:
    cmp al, '$'
    je RS_BAD_NAME          ; reject an empty or all-space name
    mov di, si              ; DI scans the bounded name slot
RS_NAME_SCAN:
    mov al, [di]
    cmp al, '$'
    je RS_NAME_OK           ; accept after every character passes
    cmp al, 'A'
    jb RS_NAME_OTHER
    cmp al, 'Z'
    jbe RS_NAME_NEXT
    cmp al, 'a'
    jb RS_NAME_OTHER
    cmp al, 'z'
    jbe RS_NAME_NEXT
RS_NAME_OTHER:
    cmp al, ' '
    je RS_NAME_NEXT         ; spaces are allowed
    cmp al, '.'
    jne RS_BAD_NAME         ; reject digits and punctuation except period
RS_NAME_NEXT:
    inc di
    jmp RS_NAME_SCAN
RS_BAD_NAME:
    mov dx, offset MSG_BAD_NAME
    call PRINT_STR
    mov di, si              ; back to the slot start
    jmp RS_ASK_NAME
RS_NAME_OK:
    pop bx                  ; BX = index again
    ; store the ID and reset the student's counters
    mov ax, bp              ; AX = ID
    mov si, bx
    add si, si              ; SI = index * 2 = ID offset
    mov STUDENT_IDS[si], ax
    mov STUDENT_UNITS[bx], 0
    mov ENROLLED_MASK[bx], 0
    mov SCHOLAR_FLAG[bx], 0
    mov SCHOLAR_PCT[bx], 0
    mov bp, bx              ; BP = index (the ID is stored now)
    ; scholarship, asked here and stored with the student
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
    call READ_NUM
    jc ES_NOT_FOUND         ; taken if not numeric: treated as not found
    cmp ax, 1000
    jb ES_NOT_FOUND         ; taken if fewer than 4 digits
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
    cmp ax, 8
    ja ES_BAD_COURSE        ; taken if above 5
    mov di, ax
    dec di                  ; DI = course index 0..4
    cmp COURSE_SLOTS[di], 0
    je ES_NO_SLOTS          ; taken if the course has no seats left
    ; duplicate check: TEST the course bit in the student's mask
    mov cx, di
    mov al, 1
    shl al, cl              ; AL = bit for this course
    mov bx, bp
    test ENROLLED_MASK[bx], al
    jnz ES_DUP_SUBJ         ; taken if the bit is already set
    ; unit limit: units + course units must stay 18 or below
    mov al, STUDENT_UNITS[bx]
    add al, COURSE_UNITS[di] ; AL = new load (max 18 + 6, no byte carry)
    cmp al, 18
    ja ES_UNIT_LIMIT        ; taken if the load would pass 18
    ; enroll: set the mask bit, add the units, take a slot
    mov al, 1
    mov cx, di
    shl al, cl              ; AL = bit for this course
    or ENROLLED_MASK[bx], al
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
    call READ_NUM
    jc DS_NOT_FOUND         ; taken if not numeric: treated as not found
    cmp ax, 1000
    jb DS_NOT_FOUND         ; taken if fewer than 4 digits
    call FIND_STUDENT
    jc DS_NOT_FOUND         ; taken if the ID is not registered
    mov bp, bx              ; BP = student index
    ; list the enrolled subjects
    mov dx, offset MSG_ENROLLED_LIST
    call PRINT_STR
    mov di, 0               ; DI = course index
DS_SHOW:
    mov cx, di
    mov al, 1
    shl al, cl              ; AL = bit for course DI
    mov bx, bp
    test ENROLLED_MASK[bx], al
    jz DS_SHOW_NEXT         ; taken if this course is not enrolled
    mov bx, di
    call PRINT_COURSE       ; print "CSxxx - Title (Nu)"
    call PRINT_NEWLINE
DS_SHOW_NEXT:
    inc di
    cmp di, 8
    jb DS_SHOW              ; repeats for all 8 courses
DS_RETRY_COURSE:
    mov dx, offset MSG_SELECT_DROP
    call PRINT_STR
    call READ_NUM
    jc DS_BAD_COURSE        ; taken if not numeric
    cmp ax, 1
    jb DS_BAD_COURSE        ; taken if below 1
    cmp ax, 8
    ja DS_BAD_COURSE        ; taken if above 5
    mov di, ax
    dec di                  ; DI = course index
    ; enrolled check
    mov cx, di
    mov al, 1
    shl al, cl              ; AL = bit for this course
    mov bx, bp
    test ENROLLED_MASK[bx], al
    jz DS_NOT_ENROLLED      ; taken if the bit is clear
    ; drop: clear the bit (mask AND NOT bit), subtract units, restore slot
    mov ah, al
    not ah                  ; AH = everything but this course
    and ENROLLED_MASK[bx], ah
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
; PURPOSE: print the COR table (courses, units, tuition, misc, discount,
;          total) and optionally the master summary.
; IN : none
; OUT: none
; USES: AX, BX, CX, DX, SI, DI, BP
; JUMPS: student not found, invalid percent, yes/no answers
VIEW_COR_FEES PROC
    call CLEAR_SCREEN
    mov dx, offset TITLE_COR
    call PRINT_TITLE
    call SHOW_STUDENTS      ; reference list of registered students
VC_RETRY_ID:
    mov dx, offset MSG_ENTER_ID
    call PRINT_STR
    call READ_NUM
    jc VC_NOT_FOUND         ; taken if not numeric: treated as not found
    cmp ax, 1000
    jb VC_NOT_FOUND         ; taken if fewer than 4 digits
    call FIND_STUDENT
    jc VC_NOT_FOUND         ; taken if the ID is not registered
    mov bp, bx              ; BP = student index
    call CLEAR_SCREEN       ; start the COR on a clean page
    mov dx, offset TITLE_COR
    call PRINT_TITLE
    ; header: ID and name
    mov dx, offset MSG_COR_ID
    call PRINT_STR
    mov si, bp
    add si, si              ; SI = index * 2 = ID offset
    mov ax, STUDENT_IDS[si]
    call PRINT_NUM
    call PRINT_NEWLINE
    mov dx, offset MSG_COR_NAME
    call PRINT_STR
    mov ax, bp
    mov cx, 21
    mul cx                  ; AX = index * 21 = name offset
    mov dx, offset STUDENT_NAMES
    add dx, ax
    call PRINT_STR
    call PRINT_NEWLINE
    mov dx, offset MSG_COR_RULE
    call PRINT_STR
    ; subject rows, and the total units
    mov dx, offset MSG_SUBJECTS
    call PRINT_STR
    mov TEMP_UNITS, 0
    mov di, 0               ; DI = course index
VC_ROWS:
    mov cx, di
    mov al, 1
    shl al, cl              ; AL = bit for course DI
    mov bx, bp
    test ENROLLED_MASK[bx], al
    jz VC_ROWS_NEXT         ; taken if this course is not enrolled
    mov dx, offset MSG_COR_LINE
    call PRINT_STR
    mov bx, di
    call PRINT_COURSE       ; print code, title and units
    call PRINT_NEWLINE
    xor ah, ah
    mov al, COURSE_UNITS[di]
    add TEMP_UNITS, ax      ; add this course to the total
VC_ROWS_NEXT:
    inc di
    cmp di, 8
    jb VC_ROWS              ; repeats for all 8 courses
    mov dx, offset MSG_COR_RULE
    call PRINT_STR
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
    je VC_PRINT             ; taken if the student is not a scholar
    xor ah, ah
    mov al, SCHOLAR_PCT[bx]
    mov bx, ax              ; BX = percent (0-50, validated at registration)
    mov ax, TEMP_TUITION
    add ax, TEMP_MISC       ; AX = base (max 10500)
    mul bx                  ; DX:AX = base * percent (max 525000)
    mov bx, 100
    div bx                  ; AX = DX:AX / 100 = discount
    mov TEMP_DISC, ax
VC_PRINT:
    ; show scholarship status before the fee rows
    mov dx, offset MSG_SCHOLAR_STATUS
    call PRINT_STR
    mov bx, bp
    cmp SCHOLAR_FLAG[bx], 0
    je VC_PRINT_NO_SCHOLAR
    mov dx, offset MSG_YES_TEXT
    jmp VC_PRINT_SCHOLAR_TEXT
VC_PRINT_NO_SCHOLAR:
    mov dx, offset MSG_NO_TEXT
VC_PRINT_SCHOLAR_TEXT:
    call PRINT_STR
    call PRINT_NEWLINE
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
    mov bx, bp
    cmp SCHOLAR_FLAG[bx], 0
    je VC_NO_DISC_LINE      ; taken if the student is not a scholar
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
    mov dx, offset MSG_TOTAL_STUD
    call PRINT_STR
    call COUNT_STUDENTS
    call PRINT_NUM
    call PRINT_NEWLINE
    mov di, 0
VC_SUM:
    mov bx, di
    call PRINT_COURSE_CODE ; "CSxxx"
    mov dx, offset MSG_SLOTS_LEFT
    call PRINT_STR
    xor ah, ah
    mov al, COURSE_SLOTS[di]
    call PRINT_NUM
    call PRINT_NEWLINE
    inc di
    cmp di, 8
    jb VC_SUM               ; repeats for all 8 courses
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
; PURPOSE: read one line with DOS buffered input and store it
;          '$'-terminated at ES:DI, bounded by the slot size.
;          Characters beyond the slot are discarded.
; IN : DI = destination offset, CX = slot size in bytes (incl '$', max 20)
; OUT: string stored at ES:DI; DI ends one past the '$'
; USES: AX, CX, DX, SI, DI (CX and DI are pushed only around INT 21h)
; JUMPS: CR ends the copy; the slot budget ends or skips the copy
READ_STRING PROC
    push cx                 ; keep the slot size across INT 21h
    push di                 ; keep the destination across INT 21h
    mov NAME_BUF, cl        ; buffer max = slot size (DOS counts the CR)
    mov ah, 0Ah             ; DOS: buffered input with echo
    mov dx, offset NAME_BUF
    int 21h
    call PRINT_NEWLINE      ; emu8086 echoes no line break after 0Ah
    pop di                  ; DI = destination slot
    pop cx                  ; CX = slot size again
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
    mov al, '$'
    stosb                   ; terminate the stored string
    ret                     ; back to caller
READ_STRING ENDP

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
; PURPOSE: search STUDENT_IDS for an ID.
; IN : AX = ID to find (never 0)
; OUT: BX = index if found (CF = 0); CF = 1 if not found
; USES: BX, CX, SI
; JUMPS: match found, scan end
FIND_STUDENT PROC
    mov bx, 0               ; BX = index
    mov cx, 10              ; 10 slots to scan
    mov si, 0               ; SI = index * 2 = ID offset
FS_LOOP:
    cmp ax, STUDENT_IDS[si]
    je FS_FOUND             ; taken if the ID matches this slot
    add si, 2
    inc bx
    loop FS_LOOP            ; repeats for all 10 slots
    stc                     ; not found
    ret
FS_FOUND:
    clc                     ; found, BX = index
    ret
FIND_STUDENT ENDP

; FIND_FREE_SLOT
; PURPOSE: find the first empty student slot (ID = 0).
; IN : none
; OUT: BX = index if found (CF = 0); CF = 1 if the table is full
; USES: BX, CX, SI
; JUMPS: empty slot found, scan end
FIND_FREE_SLOT PROC
    mov bx, 0               ; BX = index
    mov cx, 10              ; 10 slots to scan
    mov si, 0               ; SI = index * 2 = ID offset
FF_LOOP:
    cmp STUDENT_IDS[si], 0
    je FF_FOUND             ; taken at the first empty slot
    add si, 2
    inc bx
    loop FF_LOOP            ; repeats for all 10 slots
    stc                     ; no free slot
    ret
FF_FOUND:
    clc                     ; free slot, BX = index
    ret
FIND_FREE_SLOT ENDP

; COUNT_STUDENTS
; PURPOSE: count the registered students (non-zero IDs).
; IN : none
; OUT: AX = count
; USES: AX, CX, SI
; JUMPS: occupied slot found, scan end
COUNT_STUDENTS PROC
    mov ax, 0               ; AX = count
    mov cx, 10              ; 10 slots to scan
    mov si, 0               ; SI = index * 2 = ID offset
CS_LOOP:
    cmp STUDENT_IDS[si], 0
    je CS_SKIP              ; taken if this slot is empty
    inc ax
CS_SKIP:
    add si, 2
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
    mov si, di
    add si, si              ; SI = index * 2 = ID offset
    cmp STUDENT_IDS[si], 0
    je SS_NEXT              ; taken if this slot is empty
    mov ax, STUDENT_IDS[si]
    mov bl, 5
    call PRINT_NUM_PAD      ; the ID, 5 columns
    mov dx, offset MSG_TWO_SP
    call PRINT_STR          ; two spaces
    mov ax, di
    mov cx, 21
    mul cx                  ; AX = index * 21 = name offset
    mov dx, offset STUDENT_NAMES
    add dx, ax
    call PRINT_STR          ; the name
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
; JUMPS: loop over the 8 courses
PRINT_CATALOG PROC
    mov dx, offset MSG_CATALOG
    call PRINT_STR
    mov bx, 0               ; BX = course index
PC_LOOP:
    mov ax, bx
    inc ax                  ; AX = visible course number
    call PRINT_NUM
    mov dx, offset MSG_NUM_CLOSE
    call PRINT_STR
    call PRINT_COURSE       ; print selected course details
    mov dx, offset MSG_SLOTS
    call PRINT_STR
    xor ah, ah
    mov al, COURSE_SLOTS[bx]
    call PRINT_NUM
    call PRINT_NEWLINE
    inc bx
    cmp bx, 8
    jb PC_LOOP              ; repeats for all 8 courses
    ret
PRINT_CATALOG ENDP

; PRINT_COURSE
; PURPOSE: print "CSxxx - Title (Nu)" for one course.
; IN : BX = course index 0..4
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
; IN : BX = course index 0..4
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
; PURPOSE: print a prompt and read a yes/no key.
; IN : DX = prompt offset
; OUT: CF = 0 for yes (Y or y), CF = 1 for no
; USES: AX, BX, DX
; JUMPS: yes answers
READ_YN PROC
    mov YN_PROMPT, dx       ; save prompt before the retry loop
RY_READ:
    mov dx, YN_PROMPT       ; restore prompt for every attempt
    call PRINT_STR
    call READ_KEY           ; AL = key, no echo
    mov bl, al              ; BL keeps the answer
    call PRINT_CHAR         ; echo the answer
    call PRINT_NEWLINE
    cmp bl, 'Y'
    je RY_YES               ; taken only for uppercase Y
    cmp bl, 'N'
    je RY_NO                ; taken only for uppercase N
    mov dx, offset MSG_BAD_YN
    call PRINT_STR
    jmp RY_READ             ; retry until exact uppercase Y or N
RY_NO:
    stc                     ; uppercase N means no
    ret
RY_YES:
    clc                     ; uppercase Y means yes
    ret
READ_YN ENDP

code ends
end start
