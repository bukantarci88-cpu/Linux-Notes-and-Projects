# Linux Lab 3. Getting Help

## **Lab 3.1 Getting Help with man**

`man` (short for **manual**) is the built-in command-line documentation system in Linux and Unix-like operating systems. It displays reference pages ("man pages") for commands, system calls, library functions, configuration files, and file formats.

STEP 1. Open a terminal window.

STEP 2. Display the man page for the ls command. (man command calls sytem files from terminal) `man ls`

STEP 3. Search for the term sort.

`While viewing the man page in less/pager, type /sort and press Enter.`

STEP 4. Continue the search until you find the option to sort by file size.

`Press n to jump to the next match; -S sorts by file size.`

<img width="874" height="424" alt="image" src="https://github.com/user-attachments/assets/31a0d319-bd9d-49b7-bad6-ff0df5d67b33" />

STEP 5. Quit the man page. `q`

STEP 6. Determine which sections the ls command is in. `man -f ls`

STEP 7. Search the man pages for the keyword list and pipe the output to the less
command. `man -k list | less`

STEP 8. Execute the su - command to switch to the root account. (Enter the root
password when prompted.) `su -`

STEP 9. Run the command to update the man page databases. `mandb`

STEP 10. Run the exit command to return to the account. `exit`

STEP 11. Change the MANPATH variable to include the /var/man directory.

`export MANPATH=$MANPATH:/var/man`

STEP 12. Execute the ls command with the option to display help information for the
command. `ls --helpcd` 

STEP 13. Use the help command to display information about the umask command.

Instead of setting permissions directly, `umask` acts as a filter subtracted or masked from a baseline set of permissions: `help umask`

## **Lab 3.2 Getting Help with info**

`info` is the GNU Project's hyperlinked documentation reader in Linux. While `man` gives you a single flat reference page, `info` organizes documentation into a tree of interlinked pages called **nodes,** functioning like a text-based web browser inside your terminal.

STEP 1. Open a terminal window.

STEP 2. Execute the info command with no arguments. `info`

STEP 3. Go to the File permissions section.

Type `m`, then type `File permissions` and press Enter: mFile permissions

<img width="904" height="289" alt="image 1" src="https://github.com/user-attachments/assets/3b03d9a3-08a6-4ac1-af4b-88856e69eade" />

STEP 4. Go to the Mode Structure section.

Type `m`, then type "`Mode Structure`" and press Enter: mMode Structure

STEP 5. Enter the command to move to the next node (which should be node 27.2).

Enter the command to move to the next node (which should be node 27.2). Press: n

STEP 6. Enter the command to return to the previous node (which should be node
27.1). 

Enter the command to return to the previous node. Press: p  

STEP 7. Enter the command to return to the parent node (which should be node 27).

Enter the command to return to the parent node. Press: u

STEP 8. Enter the command to return to the node you were last in (which should be
27.1).

Enter the command to return to the node you were last in. Press: l 

STEP 9. Quit the info pages. Note From this point on, you may need to view man or info pages in order to complete the labs.

Quit the info pages. Press: q 

| **Feature** | **man** | **info** |
| --- | --- | --- |
| **Structure** | Single flat page per command/topic | Multi-page hyperlinked manual (chapters & nodes) |
| **Best For** | Quick flag lookups and syntax checks | Deep dives, tutorials, and full GNU tool manuals |
| **Primary Origin** | Traditional Unix / POSIX standard | GNU Project |
| **Default Pager** | `less` | Built-in `info` viewer (or `pinfo`) |
