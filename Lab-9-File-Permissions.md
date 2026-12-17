# Linux Lab 9. File Permissions

### **Lab 9.1 Managing File Permissions**

STEP 1. Open a terminal window.

STEP 2. Execute the correct command to display the permissions on the
/etc/chrony.keys file. `ls -l /etc/chrony.keys`

`chrony` is a lightweight Network Time Protocol (NTP) client and server available in Arch Linux's extra repository

```bash
[root@burak burak]# pacman -S chrony 
[root@burak burak]# touch /etc/chrony.keys
chown root:chrony /etc/chrony.keys #set file owner to root
chmod 640 /etc/chrony.keys 
[root@burak burak]# ls -l /etc/chrony.keys
-rw-r----- 1 root chrony 0 Dec 15 12:51 /etc/chrony.keys
```

STEP 3. Based on the output of the command from step 2, which user owns the
/etc/chrony.keys file? `root`

STEP 4. Based on the output of the command from step 2, which group owns the
/etc/chrony.keys file? `chrony`

STEP 5. Execute the more/etc/chrony.keys command and then explain why the
command failed.  `**no space** between the command and its argument` 

STEP 6. Switch to the root account using the su command.  `su -`

STEP 7. Execute the correct command to add the burak user to the chrony group. 

`usermod -aG chrony burak` usermod modify an existing user account

STEP 8. Log out of the system. (Note that this is necessary for the group ownership to take effect.) `exit`

STEP 9. Log in as the burak user.

STEP 10. Open a terminal window.

STEP 11. Execute the correct command to display the current user’s groups.  `groups`

STEP 12. Execute the more/etc/chrony.keys command to verify that this file’s contents can now be displayed by the burak user.

```bash
[root@burak burak]# su burak
[burak@burak ~]$ cp /etc/chrony.keys .
[burak@burak ~]$ ls -l chrony.keys
-rw-r----- 1 burak burak 0 Dec 15 13:18 chrony.keys
[burak@burak ~]$ 

```

STEP 13. Copy the /etc/chrony.keys file to the current directory.

STEP 14. Using octal notation, change the permissions of the chrony.keys file that is in the current directory to -r---------.  `chmod 400 chrony.keys`

STEP 15. Using symbolic notation, change the permissions of the chrony.keys file that is in the current directory to allow group members the read permission.

`chmod g+r chrony.keys` Run `ls -l chrony.keys` and confirm the permissions are now `-r--r-----`.

STEP 16. Using octal notation, try to change the permissions of the chrony.keys file
that is in the /etc directory to -r---------. Explain why this command fails. 

`chmod 400 /etc/chrony.keys` **Why it fails:** As the regular user burak, you are **not the file owner** (`root` owns `/etc/chrony.keys`) and you do not have `root` privileges. Only the file's owner or `root` can change a file's permission bits, so the system rejects it with `chmod: changing permissions of '/etc/chrony.keys': Operation not permitted`

STEP 17. Change the mask value for the current shell so any new directory would
have the following permissions: drwxr-x---

`umask 027`

- Desired directory permissions: `rwxr-x---` = **`750`** in octal (`rwx`=7, `r-x`=5, `---`=0).
- Maximum base permissions for directories = `777`.
- Subtract desired permissions from `777`: `777 - 750 = 027`.

Test with `mkdir testdir && ls -ld testdir` to see `drwxr-x---` 

STEP 18. Based on the mask value from step 17, what permissions would all new
files that are created in this shell have?

- Linux starts new regular files with a maximum base of `666` (`rw-rw-rw-`, no execute bit by default) and subtracts the active `umask` (`027`):
    - **Owner:** `6 - 0 = 6` (`rw-`)
    - **Group:** `6 - 2 = 4` (`r--`)
    - **Others:** `6 - 7 = 0` (`---`, clamped at `0`)

### **Lab 9.2 Managing Special Permissions**

Scenario 1: You are concerned about SUID permissions on this system. Start by running the command to find all files that have SUID permissions set. Then change the newgrp command so it is not a SUID file.

(**Set User ID**) is a special Linux file permission bit on an executable file that makes the program run with the **file owner's privileges**

To find SUID files and remove the SUID bit from `newgrp` on your Linux/Arch Linux system,

`newgrp` is a Linux command that starts a **new shell session** with a specified group set as your **current (active) group**

1. Find all files with SUID permissions

Run `find / -perm -4000 -type f 2>/dev/null` to search the filesystem for regular files with the SUID bit (`4000`) set. A list of executable paths appears (such as `/usr/bin/sudo` or `/usr/bin/newgrp`).

1. Locate and inspect the newgrp binary

Run `which newgrp && ls -l $(which newgrp)` to find the exact binary path and view its current mode. The output shows the path (typically `/usr/bin/newgrp`) and an `s` in the owner execute position (such as `-rwsr-xr-x`).

1. Remove the SUID bit from newgrp 

Run `chmod u-s $(which newgrp)` (or `chmod 0755 $(which newgrp)` if you want explicit `rwxr-xr-x` mode) as `root` or via `sudo`.

Run ls -l $(which newgrp) and confirm the owner's s has changed to x or - (for example, -rwxr-xr-x).

Scenario 2: Three users need to share files on the system, but no other user can have access to these files. Create user accounts for sophia, olivia, and emma, using default values for account parameters. Create a common group named shared, which will be used to allow these three users to share files with each other. Finally, create a directory named /home/shared for only these three users to access and to also automatically give group ownership of all new files to the shared group.

To set up `sophia`, `olivia`, and `emma` with a shared group and a `/home/shared` directory that automatically assigns new files to the `shared` group (with **setgid**), run the following commands as `root` (or with `sudo`).

**`-m`:** Using default account parameters while passing `-m` creates each user's home directory (such as `/home/sophia`) along with standard default settings from `/etc/default/useradd` and `/etc/login.defs`.

**1. Create the `shared` group**

```bash
groupadd shared
```

- **Verification:** Run `getent group shared` to confirm the `shared` group exists.

**2. Create user accounts for `sophia`, `olivia`, and `emma`**

```bash
useradd -m sophia
useradd -m olivia
useradd -m emma
```

- **Why `-m`:** Using default account parameters while passing `-m` creates each user's home directory (such as `/home/sophia`) along with standard default settings from `/etc/default/useradd` and `/etc/login.defs`.
- *(Optional)* Set passwords if you plan to log in as them: `passwd sophia`, `passwd olivia`, `passwd emma`.

**3. Add all three users to the `shared` group**

```bash
usermod -aG shared sophia
usermod -aG shared olivia
usermod -aG shared emma
```

- **Verification:** Run `getent group shared` — the output should list `sophia`, `olivia`, and `emma` as members.

**4. Create and configure `/home/shared`**

```bash
mkdir /home/shared
chown root:shared /home/shared
chmod 2770 /home/shared
```

- **Why `2770` (setgid + `rwxrwx---`):**
    - **`2` (setgid bit):** Causes new files and subdirectories created inside `/home/shared` to inherit the directory's group (`shared`) instead of the creating user's primary group.
    - **`7` (owner `rwx`):** Full access for `root`.
    - **`7` (group `rwx`):** Allows members of `shared` (`sophia`, `olivia`, `emma`) to list, read, create, and modify files in `/home/shared`.
    - **`0` (`---` for others):** Blocks all other users from accessing `/home/shared`.
- **Verification:** Run `ls -ld /home/shared` you should see permissions like `drwxrws---` with owner `root` and group `shared` (the `s` in the group execute slot indicates **setgid**).

```bash
[root@burak burak]# groupadd shared
[root@burak burak]# getent group shared
shared:x:1004:
[root@burak burak]# useradd -m sophia
useradd -m olivia
useradd -m emma
[root@burak burak]# usermod -aG shared sophia
usermod -aG shared olivia
usermod -aG shared emma
[root@burak burak]# getent group shared
shared:x:1004:sophia,olivia,emma
[root@burak burak]# mkdir /home/shared
chown root:shared /home/shared
chmod 2770 /home/shared
[root@burak burak]# ls -ld /home/shared
drwxrws--- 2 root shared 4096 Dec 15 15:17 /home/shared
```

Scenario 3: Create a directory named /data in which all users can add files to share with others. This directory should only allow a file to be deleted by the owner of the file (and the root user).

To create `/data` so any user can add files while only a file's owner or `root` can delete or rename it, combine world-writable permissions with the **sticky bit** (`1777` or `o+wt`).

**1. Create and configure `/data`**

Run as `root` (or with `sudo`):

```bash
mkdir /data
chmod 1777 /data
```

- **Why `1777` (sticky bit + `rwxrwxrwx`):**
    - **`1` (sticky bit):** Restricts file deletion and renaming inside `/data` so only the file's owner, the directory's owner (`root`), or `root` can remove or rename a file even though everyone has write access to `/data`.
    - **`7` (owner `rwx`):** Full read, write, and execute/traverse access for `root`.
    - **`7` (group `rwx`):** Full access for group members.
    - **`7` (others `rwx`):** Allows all users to create and share files in `/data`.

**2. Verify the permissions**

```bash
ls -ld /data
```

- **Expected output:** `drwxrwxrwt 2 root root ... /data` (the trailing `t` in the other execute position confirms the **sticky bit** is set).

**Symbolic Alternative**

If you prefer symbolic notation after creating `/data`:

```bash
chmod a+rwx,+t /data
```

### **Lab 9.3 Enabling Access Control Lists**

On Arch Linux, POSIX Access Control Lists (`getfacl` and `setfacl`) are supported on standard filesystems like `ext4` and `btrfs`, and provided by the `acl` package (`sudo pacman -S acl` if `getfacl` or `setfacl` is not already installed). 

STEP 1. Open a terminal window.

STEP 2. Copy the /etc/hosts file to the student user’s home directory.

cp /etc/hosts ~ **Verification:** Run `ls -l ~/hosts` and confirm `hosts` now exists in `/home/burak`.

STEP 3. Set an access control list (ACL) for the games group that allows read and write permissions for that group on the hosts file.

`setfacl -m g:games:rw ~/hosts` adds or modifies an **Access Control List (ACL)** entry on the file `~/hosts` (in your home directory) so that members of the **`games`** group get **read and write (`rw`)** permission on that file.

STEP 4. Display the ACLs for the hosts file. `getfacl ~/hosts`  The output lists `# file: ...`, `# owner:`, `# group:`, base `user::`, `group::`, `other::` entries, a `group:games:rw-` entry, and a `mask::rw-` entry.

STEP 5. Change the ACLmask value to read-only for the hosts file.

setfacl -m m::r ~/hosts 

- Setting the mask (`m::r`) caps the maximum effective permissions for named users, named groups, and the owning group to read-only (`r--`).
- **Verification:** The command completes with no error output, capping `group:games`'s effective permission to `r--` even though the entry itself still records `rw-`.

STEP 6. Display the ACLs for the hosts file to verify the ACLmask. getfacl ~/hosts

**Verification:** You see `mask::r--` and `group:games:rw-   #effective:r--`.

```bash
[burak@burak ~]$ getfacl ~/hosts
getfacl: Removing leading '/' from absolute path names
# file: home/burak/hosts
# owner: burak
# group: burak
user::rw-
group::r--
group:games:rw-                 #effective:r--
mask::r--
other::---
```

STEP 7. Create a directory called test_acl. `mkdir ~/test_acl` **Verification:** Run `ls -ld ~/test_acl` and confirm the `test_acl` directory exists in your home directory.

STEP 8. Create a default ACLfor the test_acl directory so the adm user has read and write permissions for all new files and directories created in the test_acl directory.

`setfacl -d -m u:adm:rw ~/test_acl`

STEP 9. Use the touch command to create a new file named test_file in the test_acl directory.

`touch ~/test_acl/test_file`

STEP 10. Verify the default ACLs by viewing the ACLs for the test_file file.

`getfacl ~/test_acl/test_file`

**Verification:** The output includes `user:adm:rw-` (and `mask::rw-`), showing `test_file` inherited the default ACL configured on `test_acl`. *(Note: Regular files do not keep `default:` entries themselves; they receive the inherited access ACL entries.)*

### **Lab 9.4 Managing File Ownership and Attributes**

On Arch Linux (and Linux in general), file ownership is managed with `chown` and extended file attributes (`+i` / `-i` for immutability) are managed with `chattr` and viewed with `lsattr`  

STEP 1. Open a terminal window.

STEP 2. Use the su command to switch to the root account.

STEP 3. Copy the /etc/group file to the /tmp directory.

Run `cp /etc/group /tmp` to place a working copy at /tmp/group.
Verification: Run ls -l /tmp/group and confirm /tmp/group exists.

STEP 4. Change the user ownership of the /tmp/group file to the student user.

Run `chown burak /tmp/group` 

Verification: Run `ls -l /tmp/group` and check that the third column (user owner) is student.

**`chown`** ("change owner") is a Linux command used to change the **user owner** and/or **group owner** of files or directories. 

STEP 5. Change the group ownership of the /tmp/group file to the bin group.

Run `chown :bin /tmp/group`

Verification: Run `ls -l /tmp/group` and check that the fourth column (group owner) is bin.

STEP 6. Make the /tmp/group file immutable.

Run `chattr +i /tmp/group` to set the immutable attribute (`i`).

*Verification:* The command exits cleanly with no error output.

STEP 7. Run the correct command to display the file attributes of the /tmp/group file. 

Run `lsattr /tmp/group` to list extended file attributes.

Verification: Output shows an i flag in the attribute string before /tmp/group (for example, ----i--------- /tmp/group).

STEP 8. Attempt to remove the /tmp/group file. Explain why this fails.

Run `rm /tmp/group` (or rm -f /tmp/group). It fails with `rm: cannot remove '/tmp/group': Operation not permitted` because the immutable (+i) attribute prevents any modification, rename, link change, or deletion—even for root—until the attribute is cleared.
Verification: rm returns Operation not permitted and ls -l /tmp/group confirms the file still exists.

STEP 9. Remove the immutable attribute from the /tmp/group file. 

Run `chattr -i /tmp/group` to clear the immutable flag.
Verification: Run `lsattr /tmp/group` and confirm the i flag is no longer present.

STEP 10. Remove the /tmp/group file.

Run `rm /tmp/group` now that the file is no longer immutable.
Verification: Run ls /tmp/group and confirm it reports No such file or directory.
