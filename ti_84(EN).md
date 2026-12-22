# TI-84 `AI-CALC` Programming, Editing & Backup Guide

This guide is designed for TI-84 Plus / TI-84 Plus CE graphing calculators. It covers the **complete source code** for the `AI-CALC` program, a **key-by-key manual entry tutorial**, **how to insert new lines into existing code**, and **how to archive and duplicate programs** to prevent data loss on power failure.

## 1. Complete Source Code

```ti-basic
:ClrHome
:Disp "AI-CALC READY"
:0→S
:0→A
:{1}→L₁
:Send(L₁)
:While A<5
:Get(A)
:If A=0:Then
:For(I,1,150):End
:Send(L₁)
:End
:If A≠S:Then
:A→S
:If A=1:Disp "CAPTURING..."
:If A=2:Disp "PHOTO OK!"
:If A=3:Disp "WAITING AI..."
:If A=4:Disp "PUSHING WATCH"
:If A=5:Disp "DONE! SEE WATCH"
:If A≥90:Then
:Disp "ERR CODE:",A
:Stop
:End
:End
:For(I,1,150):End
:End
```

## 2. Essential Shortcuts & Symbol Reference

When typing strings, press **`2nd` + `ALPHA`** to turn on Alpha-Lock (`A-LOCK`), and press **`ALPHA`** again to turn it off.

> **Important Note**: While `A-LOCK` is active, `+` types `"`, `0` types a space, and `.` types `:`. However, before typing a **minus sign `-`**, a **period `.`**, an **exclamation mark `!`**, or opening the **`MATH` menu**, you **must press `ALPHA` to turn off `A-LOCK`**.

| Symbol / Function | Key Combination | Description |
| :--- | :--- | :--- |
| **`→`** (Store arrow) | `STO►` | Variable assignment |
| **`=` / `≠` / `≥` / `<`** | `2nd` + `MATH` (`TEST`) → `1` / `2` / `4` / `5` | Relational operators |
| **`{`** / **`}`** | `2nd` + `(` / `2nd` + `)` | List braces |
| **`L₁`** | `2nd` + `1` | List 1 variable (do not type `L` and `1` separately) |
| **`"`** (Double quote) | `ALPHA` + `+` | String quotation mark |
| **`:`** (Inline colon) | `ALPHA` + `.` | Separates multiple commands on one line |
| **`!`** (Exclamation mark) | `MATH` → `◄` → `4` | Turn off `A-LOCK` first |
| **Space** | `ALPHA` + `0` | Space inside strings |
| **Insert Mode (`INS`)** | `2nd` + `DEL` | Insert characters or new lines in the middle of code |

## 3. Manual Key-by-Key Entry Tutorial

### Preparation: Create a New Program

1. Press **`PRGM`**, then press **`►`** twice to switch to the **`NEW`** tab.
2. Press **`ENTER`** (select `1:Create New`).
3. Type a program name (up to 8 characters, e.g., `AICALC`) and press **`ENTER`** to open the program editor.

### Part 1: Clear Screen, Initialization & Initial Send (Lines 1–6)

1. `:ClrHome` : `PRGM` → `►` (`I/O`) → `8` → `ENTER`
2. `:Disp "AI-CALC READY"` : `PRGM` → `►` → `3` (`Disp `) → `A-LOCK` (`2nd` + `ALPHA`) → `+` (`"`) → type `AI` → **unlock (`ALPHA`)** → press minus **`-`** (not the negative key `(-)`) → re-enable `A-LOCK` → type `CALC` → `0` (space) → type `READY` → `+` (`"`) → **unlock** → `ENTER`
3. `:0→S` : `0` → `STO►` → `ALPHA` + `LN` (`S`) → `ENTER`
4. `:0→A` : `0` → `STO►` → `ALPHA` + `MATH` (`A`) → `ENTER`
5. `:{1}→L₁` : `2nd` + `(` → `1` → `2nd` + `)` → `STO►` → `2nd` + `1` (`L₁`) → `ENTER`
6. `:Send(L₁)` : `PRGM` → `►` → press `▲` to scroll to the bottom and select **`Send(`** → `ENTER` → `2nd` + `1` (`L₁`) → `)` → `ENTER`

### Part 2: Main Loop & Auto-Resend (Lines 7–12)

7. `:While A<5` : `PRGM` → `5` (`While `) → `ALPHA` + `MATH` (`A`) → `2nd` + `MATH` → `5` (`<`) → `5` → `ENTER`
8. `:Get(A)` : `PRGM` → `►` → press `▲` to find **`Get(`** → `ENTER` → `ALPHA` + `MATH` (`A`) → `)` → `ENTER`
9. `:If A=0:Then` : `PRGM` → `1` (`If `) → `ALPHA` + `MATH` (`A`) → `2nd` + `MATH` → `1` (`=`) → `0` → `ALPHA` + `.` (`:`) → `PRGM` → `2` (`Then`) → `ENTER`
10. `:For(I,1,150):End` : `PRGM` → `4` (`For(`) → `ALPHA` + `x²` (`I`) → `,` → `1` → `,` → `1` `5` `0` → `)` → `ALPHA` + `.` (`:`) → `PRGM` → `7` (`End`) → `ENTER`
11. `:Send(L₁)` : `PRGM` → `►` → press `▲` to select **`Send(`** → `ENTER` → `2nd` + `1` (`L₁`) → `)` → `ENTER`
12. `:End` : `PRGM` → `7` (`End`) → `ENTER`

### Part 3: Status Updates & Display Messages (Lines 13–19)

13. `:If A≠S:Then` : `PRGM` → `1` → `ALPHA` + `MATH` (`A`) → `2nd` + `MATH` → `2` (`≠`) → `ALPHA` + `LN` (`S`) → `ALPHA` + `.` (`:`) → `PRGM` → `2` (`Then`) → `ENTER`
14. `:A→S` : `ALPHA` + `MATH` (`A`) → `STO►` → `ALPHA` + `LN` (`S`) → `ENTER`
15. **Lines 15–19** share the same prefix: `PRGM` `1` → `ALPHA` `MATH` (`A`) → `2nd` `MATH` `1` (`=`) → digit **`1`–`5`** → `ALPHA` `.` (`:`) → `PRGM` `►` `3` (`Disp `), followed by each string below:
    * **Line 15 (`"CAPTURING..."`)**: `A-LOCK` → `+` → `CAPTURING` → **unlock** → press `.` three times → `ALPHA` + `+` → `ENTER`
    * **Line 16 (`"PHOTO OK!"`)**: `A-LOCK` → `+` → `PHOTO` → `0` → `OK` → **unlock** → `MATH` → `◄` → `4` (`!`) → `ALPHA` + `+` → `ENTER`
    * **Line 17 (`"WAITING AI..."`)**: `A-LOCK` → `+` → `WAITING` → `0` → `AI` → **unlock** → press `.` three times → `ALPHA` + `+` → `ENTER`
    * **Line 18 (`"PUSHING WATCH"`)**: `A-LOCK` → `+` → `PUSHING` → `0` → `WATCH` → `+` → **unlock** → `ENTER`
    * **Line 19 (`"DONE! SEE WATCH"`)**: `A-LOCK` → `+` → `DONE` → **unlock** → `MATH` → `◄` → `4` (`!`) → `A-LOCK` → `0` → `SEE` → `0` → `WATCH` → `+` → **unlock** → `ENTER`

### Part 4: Error Handling & Loop Closing (Lines 20–26)

20. `:If A≥90:Then` : `PRGM` → `1` → `ALPHA` + `MATH` (`A`) → `2nd` + `MATH` → `4` (`≥`) → `9` `0` → `ALPHA` + `.` (`:`) → `PRGM` → `2` (`Then`) → `ENTER`
21. `:Disp "ERR CODE:",A` : `PRGM` → `►` → `3` → `A-LOCK` → `+` → `ERR` → `0` → `CODE` → `.` (`:`) → `+` → **unlock** → `,` → `ALPHA` + `MATH` (`A`) → `ENTER`
22. `:Stop` : `PRGM` → scroll down to **`Stop`** → `ENTER` → `ENTER`
23. `:End` : `PRGM` → `7` → `ENTER`
24. `:End` : `PRGM` → `7` → `ENTER`
25. `:For(I,1,150):End` : `PRGM` → `4` → `ALPHA` + `x²` (`I`) → `,` → `1` → `,` → `1` `5` `0` → `)` → `ALPHA` + `.` (`:`) → `PRGM` → `7` → `ENTER`
26. `:End` : `PRGM` → `7` (no need to press `ENTER` on the last line)

When finished, press **`2nd` + `MODE`** (`QUIT`) to exit. All changes are saved automatically.

## 4. Archiving & Unarchiving (Adding/Removing `*`)

Programs stored in RAM will be wiped if the calculator loses power or resets. Archiving a program moves it to Flash ROM (indicated by an asterisk `*` next to its name), protecting it from power loss. Note that archived programs cannot be run, edited, or copied until unarchived.

1. Press **`2nd` + `+`** (`MEM`) to open the Memory menu.
2. Press **`2`** (`Mem Management/Delete...`), then press **`7`** (`Prgm...`).
3. Use **`▲` / `▼`** to highlight the target program and press **`ENTER`**:
   * **`*` appears**: Program is archived (protected from RAM clears).
   * **`*` disappears**: Program is unarchived (ready to run, edit, or copy).
4. Press **`2nd` + `MODE`** (`QUIT`) to return to the home screen.

## 5. Duplicating a Program (`RCL` Method)

It is strongly recommended to create a backup copy (e.g., `AIBAK`) and archive it immediately after typing the code:

1. **Ensure the source program is unarchived** (no `*` next to its name).
2. Press **`PRGM`** → **`►`** twice (`NEW`) → **`ENTER`** → type the new program name (e.g., `AIBAK`) → **`ENTER`**.
3. Inside the blank editor, press **`2nd` + `STO►`** (`RCL`). `Rcl` will appear at the bottom of the screen.
4. Press **`PRGM`**, use **`▲` / `▼`** to select the source program, press **`ENTER`** to choose it, and **press `ENTER` a second time** to paste the entire code.
5. Press **`2nd` + `MODE`** (`QUIT`) to exit.

## 6. Inserting New Lines into Existing Code

To insert new lines in the middle of an existing program (for example, adding the auto-resend block after `:Get(A)`), **do not just press `ENTER`** (which only moves the cursor down):

1. Press **`PRGM`** → **`►`** (`EDIT`) → select your program → `ENTER`.
2. Move the cursor to the **end of the line** above where you want to insert (e.g., right after the `)` in `:Get(A)`).
3. Press **`2nd` + `DEL`** (`INS`, the cursor changes to an underscore), then press **`ENTER`**. A new blank line `:` will appear below.
4. Type your new line of code. Repeat **`2nd` + `DEL`** → **`ENTER`** for each additional line you need to insert.

## 7. Tips & Best Practices

* **Deleting mistakes**: Press **`DEL`** to delete a single character or token. Avoid accidentally pressing **`CLEAR`**, which erases the entire line.
* **Dual-copy strategy**: Keep an unarchived main program (e.g., `AICALC`) for daily use, and maintain an archived backup (e.g., `*AIBAK`). If RAM is ever cleared, simply unarchive the backup and restore it using `RCL`.
