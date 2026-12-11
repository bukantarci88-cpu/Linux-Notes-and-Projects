# Linux Lab 2. Working on the Command Line

## Lab 2.1. Manage Files

STEP 1. Open a terminal window.

STEP 2. Display your current directory. `pwd`

STEP 3. Using an absolute pathname, switch to the /etc directory. `cd /etc` (The main system-wide configuration directory in Linux that holds settings, startup scripts, and administrative files for the operating system and installed applications.)

STEP 4. Using a relative pathname, move to the /etc/skel directory. `cd skel` (A template directory containing default configuration files automatically copied into every newly created user's home directory.)

STEP 5. Using a relative pathname, move up one directory. `cd ..`

STEP 6. List the files in the current directory. `ls`

STEP 7. Perform a “long display” listing of the files in the current directory. `ls -l`

STEP 8. List all the files in the current directory that begin with the letter s. `ls s*`

STEP 9. Run the command that will determine the type of contents in the /etc/group
file. `file /etc/group`

STEP 10. Display only the last five lines of the /etc/group file. `tail -n 5 /etc/group`

STEP 11. Execute the command to return to your home directory.  `cd ~`

STEP 12. Make a directory named data in the current directory. `mkdir data`

STEP 13. Copy the /etc/passwd file into the data directory.  `cp /etc/passwd data/`

STEP 14. Copy the /etc/ppp directory into the current directory (and ignore any
“Permission denied” error messages). `cp -r /etc/ppp . 2>/dev/null`

STEP 15. Rename the ppp directory that is located in the current directory to peers. `mv ppp peers`

STEP 16. Update the timestamp of the data/passwd file to the current date and time. `touch data/passwd`

STEP 17. Create a new empty file named test in the data directory. `touch data/test`

STEP 18. Delete the data/passwd file. `rm data/passwd`

STEP 19. Delete the peers directory. `rm -r peers`

## Lab 2.2. Using Shell Features

STEP 1. Open a terminal window.

STEP 2. Display the value of the HOME variable.  `echo $HOME`

STEP 3. Display all the shell variables and values. `set`

STEP 4. Display the value of the TEST variable. (Note that this variable currently has
no value.)  `echo $TEST`

STEP 5. Change the current shell so that an error message will be displayed when an
undefined variable is used. `set -u`

STEP 6. Modify the PATH variable to include the /opt directory.  `export PATH="$PATH:/opt”`

STEP 7. Create a new environment variable named EVENT and set it to the value
“now” by using a single command.  `export EVENT="now”`

STEP 8. Display all the environment variables.  `env`

STEP 9. Create an alias in the current shell for the ls command so it will run the
command ls -a.  `alias ls='ls -a’`

STEP 10. Display all the aliases for the current shell.  `alias` (A custom shell shortcut that maps a short word or name to a longer Linux command or sequence of commands.)

STEP 11. Remove the fgrep alias from the current shell.  `unalias fgrep`

STEP 12. Display a list of previously executed commands.   `history`

STEP 13. Re-execute the last ls command from the history list. `!ls`

STEP 14. Change the maximum number of commands stored in the history list for the
current shell to a value of 2000.  `HISTSIZE=2000`

STEP 15. Execute the ps -fe command and pipe the output to the less command.  `ps -fe | less`

STEP 16. List all filenames in the /etc directory structure (including subdirectories) that
are group owned by the lp group. `find /etc -group lp 2>/dev/null`

STEP 17. Display all the files in the /etc/passwd file that contain at least three
sequential numbers. `grep -E '[0-9]{3,}' /etc/passwd` 

STEP 18. Display the /etc/passwd file with all occurrences of root replaced with
XXXX. `sed 's/root/XXXX/g' /etc/passwd`   (sed is stream editor used to filter and transform text line by line.)

## Lab 2.3. Compressing Files

STEP 1. Open a terminal window.

STEP 2. While using the verbose feature, create a tar file named ppp.tar that contains
the contents of the /etc/ppp directory. (Ignore any error messages.) 

`tar -cvf ppp.tar /etc/ppp 2>/dev/null`

STEP 3. List the contents of the ppp.tar file. 

`tar -tvf ppp.tar`

STEP 4. Create a directory named tar_data in the current directory.

`mkdir tar_data`

STEP 5. Extract the contents of the ppp.tar file into the tar_data directory.

`tar -xvf ppp.tar -C tar_data`

STEP 6. Compress the ppp.tar file by using the gzip command but don’t overwrite the
existing ppp.tar file; rather, create a new file named ppp.tar.gz.

`gzip -k ppp.tar`

STEP 7. Compress the ppp.tar file with the bzip2 command but don’t overwrite the
existing ppp.tar file; rather, create a new file named ppp.tar.bz2.

`bzip2 -k ppp.tar`

STEP 8. Compare the size of the ppp.tar.gz and ppp.tar.bz2 files to determine which
one is smaller.

`ls -lh ppp.tar.gz ppp.tar.bz2`

STEP 9. Delete the ppp.tar file.

`rm ppp.tar`

STEP 10. Unzip the ppp.tar.gz file.

`gunzip ppp.tar.gz`

| **Feature** | **tar (Tape Archive)** | **gzip (GNU Zip)** |
| --- | --- | --- |
| **Primary job** | Combines multiple files & directories into one file | Compresses a single file/stream to reduce size |
| **Compresses data?** | No (by default; can invoke `gzip` with `-z`) | Yes (uses DEFLATE compression) |
| **Preserves directory structure & permissions?** | Yes (folders, file modes, ownership, timestamps) | No (operates on a byte stream/single file, not a folder tree) |
| **Common file extensions** | `.tar` | `.gz` (or `.tar.gz` / `.tgz` when combined with `tar`) |
