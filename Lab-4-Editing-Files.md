# Linux Lab 4. Editing Files

## **Lab 4.1 Editing Files with the vim Editor**

**`vim`** (**Vi IMproved**) is a powerful, keyboard-driven text editor widely used in Linux and Unix terminals for editing configuration files, scripts, code, and large text documents.

**`vimtutor`** is a built-in, interactive command-line tutorial that teaches you how to use `vim` step by step right inside your terminal.

STEP 1. Open a terminal window.

STEP 2. Copy the /usr/share/doc/git-doc/user-manual.txt file into your current
directory (This file was chosen because it is on the system by default and is a
rather large file.)

`cp /usr/share/doc/git-doc/user-manual.txt`

STEP 3. Open the user-manual.txt file in a vim editor. `vim user-manual.txt`

STEP 4. Move down 12 lines. `12j`

STEP 5. In insert mode, enter the following: ***** `i*****`

STEP 6. Return to the command mode. `<Esc>`

STEP 7. Go to line 43. `43G`

STEP 8. Delete the current line. `dd`

STEP 9. Move down one line. `j`

STEP 10. Open a new line below the current line. `o`

STEP 11. Enter the following text into the document: Review this data

STEP 12. Return to the command mode. `<Esc>`

STEP 13. Go to the top of the file. `gg`

STEP 14. Move forward three sentences. `3)`

STEP 15. Move forward four words. `4w`

STEP 16. Search for the term example. `/example  (Press Enter)`

STEP 17. Continue to the next occurrence of the search term. `n`

STEP 18. Delete the current word. `dw`

STEP 19. Go to the end of the document. `G`

STEP 20. Paste the text from the buffer at the end of the current line. `$p`

STEP 21. Return to the top of the document. `gg`

STEP 22. Replace all occurrences of project with program throughout the document.

`:%s/project/program/g   (Press Enter)`

STEP 23. Save and quit the document. `:wq   (Press Enter)`

STEP 24. Run the vimtutor program and then read and follow all the steps in that
program. `vimtutor`
