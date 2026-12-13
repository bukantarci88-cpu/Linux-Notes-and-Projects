# Linux Lab 7. Managing Group Accounts

These labs should be performed on the Ubuntu operating system that you installed in Chapter 1, “Distributions and Key Components.” Before you begin this lab, log in to the burak account that you created during the installation process.

## Lab 7.1 Managing User Accounts

STEP 1. Open a terminal window.

STEP 2. Execute the correct command to display user account information (including the login shell and home directory) for the bin account. `grep "^bin:" /etc/passwd` or `getent passwd bin`

STEP 3. Execute the correct command to display user password information (including the encrypted password and password aging) for the bin account. `sudo grep "^bin:" /etc/shadow`

STEP 4. The command in step 3 should have failed. Execute the correct su command to change your account so the command from step 3 will be successful when executed. `su -` Once logged in as `root`, run `grep "^bin:" /etc/shadow`.

STEP 5. Create a new user named jake and explicitly use options to create the home directory /home/jake for this user. `useradd -m -d /home/jake jake`

STEP 6. Set a password for the jake user to a password of your choosing. passwd jake

STEP 7. Run the correct command to display the default values used when a new account is created. `useradd -D`

STEP 8. Using the less command, display the file that contains the password aging defaults. less `/etc/login.defs`

STEP 9. Using the less command, display the file that contains the default login shell. `less /etc/default/useradd`

STEP 10. Delete the jake user and his home directory, using a single command. `userdel -r jake`

```bash
[burak@burak ~]grep "^bin:" /etc/passwd 
bin:x:1:1::/:/usr/bin/nologin
[burak@burak ~]sudo grep "^bin:" /etc/shadow
[sudo] password for burak: 
burak is not in the sudoers file.
[burak@burak ~] su
Password:
[root@burak burak]# grep "^bin:" /etc/shadow
bin:!*:20784:::::1:
[root@burak burak]#  useradd -m -d /home/jake jake
[root@burak burak]# passwd jake
New password:
Retype new password:
passwd: password updated successfully
[root@burak burak]# useradd -D
GROUP=982
GROUPS=
HOME=/home
INACTIVE=-1
EXPIRE=
SHELL=/usr/bin/bash
SKEL=/etc/skel
USRSKEL=/usr/etc/skel
CREATE_MAIL_SPOOL=no
BTRFS_SUBVOLUME_HOME=no
BTRFS_SUBVOLUME_SYSTEM=no
LOG_INIT=yes
[root@burak burak]# /etc/login.defs
bash: /etc/login.defs: Permission denied
[root@burak burak]# less /etc/login.defs [1]+  Stopped                    less /etc/login.defs
[root@burak burak]# userdel -r jake
userdel: jake mail spool (/var/spool/mail/jake) not found
[root@burak burak]#
```

## **Lab 7.2 Securing User Accounts**

Scenario: Create a user account named sue with the following restrictions:

Warning: With Ubuntu, some of the options for user account commands are different from the standard options provided in the book. 

For this lab you need to explore the documentation for the specific Ubuntu distro you installed to discover the correct answer.

The account should have a strong, randomly generated password (consider using  [https://passwordsgenerator.net](https://passwordsgenerator.net/) or a similar site to create the password).

The user should be a secondary member of the games group.

The user’s home directory should be explicitly set as /home/sue.

The user should be forced to change her password every 60 days.

The user should not be allowed to change her password for 2 days after it has
been set.

The password warning field should be set to 10.

The password inactivity period should be set to 60.

The account should be set to expire on January 1, 2025.

This user (and all others) should have a minimum password length of 12
characters.

To complete **Lab 7.2 (Securing User Accounts)** on Ubuntu, use `useradd` with `-m -d` and `-G` to create `sue` with `/home/sue` and secondary membership in `games`, apply the password aging, inactivity, and expiration settings with `chage`, and set the system-wide minimum password length to `12` in `pwquality` configuration. 

**1.Create User sue with Home Directory and Secondary Group:** Run `useradd` with `sudo` to create `sue`, explicitly set `/home/sue` as the home directory, and add `sue` to the `games` secondary group without changing her primary group:

```bash
sudo useradd -m -d /home/sue -G games sue
```

*Verification:* Run `id sue` and confirm `/home/sue` is listed as the home directory and `games` appears in supplementary groups.

**2.Configure Minimum Password Length of 12 Characters:** Ensure `libpam-pwquality` is installed and set `minlen = 12` in `/etc/security/pwquality.conf` so `sue` and other users must use at least 12 characters when setting or changing passwords:

```bash
sudo apt-get update && sudo apt-get install -y libpam-pwquality
sudo sed -i 's/^#\s*minlen\s*=.*/minlen = 12/' /etc/security/pwquality.conf
grep -E '^\s*minlen' /etc/security/pwquality.conf
```

*Verification:* The output shows `minlen = 12` (uncommented) in `/etc/security/pwquality.conf`.

**3.Set a Strong Random Password for sue:** Generate a strong random password (for example, 16+ characters with mixed case, numbers, and symbols) and assign it to `sue`:

```bash
sudo passwd sue
```

*Verification:* `passwd` accepts the password without a length error and reports that the authentication token was updated successfully.

**4.Apply Password Aging, Inactivity, and Expiration Rules:** Use `chage` to set maximum password age (`-M 60`), minimum days before password change (`-m 2`), warning days (`-W 10`), inactivity days (`-I 60`), and account expiration date (`-E 2025-01-01`):

```bash
sudo chage -M 60 -m 2 -W 10 -I 60 -E 2025-01-01 sue
sudo chage -l sue
```

*Verification:* `chage -l sue` displays `Maximum number of days between password change: 60`, `Minimum number of days between password change: 2`, `Number of days of warning before password expires: 10`, `Number of days of inactivity after a password has expired: 60`, and `Account expires: Jan 01, 2025`.

```bash
[burak@burak ~]$ groupadd eng
[burak@burak ~]$ sudo useradd -m -d /home/sue -G games sue
[sudo] password for burak: 
burak is not in the sudoers file.
[burak@burak ~]$ su
Password: 
[root@burak burak]# sudo useradd -m -d /home/sue -G games sue
[root@burak burak]# id sue
uid=1001(sue) gid=1003(sue) groups=1003(sue),50(games)
[root@burak burak]# sudo apt-get update && sudo apt-get install -y libpam-pwquality
sudo: apt-get: command not found
[root@burak burak]# pacman -Syu libpwquality
:: Synchronizing package databases...
 core                                128.0 KiB  35.4 KiB/s 00:04 [###################################] 100%
 extra                                 8.7 MiB   285 KiB/s 00:31 [###################################] 100%
:: Starting full system upgrade...
resolving dependencies...
looking for conflicting packages...

[root@burak burak]# cat /etc/os-release
NAME="Arch Linux"
PRETTY_NAME="Arch Linux"
ID=arch
BUILD_ID=rolling
ANSI_COLOR="38;2;23;147;209"
HOME_URL="https://archlinux.org/"
DOCUMENTATION_URL="https://wiki.archlinux.org/"
SUPPORT_URL="https://bbs.archlinux.org/"
BUG_REPORT_URL="https://gitlab.archlinux.org/groups/archlinux/-/issues"
PRIVACY_POLICY_URL="https://terms.archlinux.org/docs/privacy-policy/"
LOGO=archlinux-logo

[root@burak burak]# ls -l /usr/lib/security/pam_pwquality.so /etc/security/pwquality.conf
-rw-r--r-- 1 root root  2674 Dec 14  2025 /etc/security/pwquality.conf
-rwxr-xr-x 1 root root 14200 Dec 14  2025 /usr/lib/security/pam_pwquality.so
[root@burak burak]# sudo apt-get update && sudo apt-get install -y libpam-pwquality
sudo: apt-get: command not found
[root@burak burak]# sudo sed -i 's/^#\s*minlen\s*=.*/minlen = 12/' /etc/security/pwquality.conf
[root@burak burak]# grep -E '^\s*minlen' /etc/security/pwquality.conf
minlen = 12
[root@burak burak]# sudo passwd sue
New password: 
Retype new password: 
passwd: password updated successfully
[root@burak burak]# sudo chage -M 60 -m 2 -W 10 -I 60 -E 2025-01-01 sue
Usage: chage [options] LOGIN

Options:
  -d, --lastday LAST_DAY        set date of last password change to LAST_DAY
  -E, --expiredate EXPIRE_DATE  set account expiration date to EXPIRE_DATE
  -h, --help                    display this help message and exit
  -i, --iso8601                 use YYYY-MM-DD when printing dates
  -I, --inactive INACTIVE       set password inactive after expiration
                                to INACTIVE
  -l, --list                    show account aging information
  -M, --maxdays MAX_DAYS        set maximum number of days before password
                                change to MAX_DAYS
  -R, --root CHROOT_DIR         directory to chroot into
  -P, --prefix PREFIX_DIR       directory prefix
  -W, --warndays WARN_DAYS      set expiration warning days to WARN_DAYS

[root@burak burak]# sudo chage -l sue
Last password change                                    : Dec 12, 2026
Password expires                                        : never
Password inactive                                       : never
Account expires                                         : never
Maximum number of days between password change          : -1
Number of days of warning before password expires       : -1
[root@burak burak]# 

```

## **Lab 7.3 Configuring sudo**

Scenario: Allow the sue user the ability to use the apt-get command. Verify this ability by installing the joe package as the sue user.

On **Arch Linux**, the package manager is **`pacman`** (not `apt-get`), and drop-in `sudo` files in `/etc/sudoers.d/` should avoid dots in filenames (Arch skips filenames containing `.` or `~`). The `joe` package is available in Arch's `extra` repository.

### Step-by-Step Guide for Arch Linux

1. **Open a root shell.**
    
    Switch to the root user by running `su -` and entering the root password (or run `sudo -i` if you already have `sudo` access).
    
    *Verification:* Your prompt shows `root` or ends with `#`.
    
2. **Open `visudo` for a drop-in file for `sue`.**
    
    Run `visudo /etc/sudoers.d/10-sue` (use `EDITOR=nano visudo /etc/sudoers.d/10-sue` if you prefer `nano`). Using `visudo` checks syntax before saving so a typo does not break `sudo`.
    *Verification:* The editor opens with no syntax errors.
    
3. **Add the `sudo` rule for `pacman`.**
    
    Add this line to allow `sue` to run `pacman` with `root` privileges:
    
    `sue ALL=(ALL) NOPASSWD: /usr/bin/pacman`
    
    *(Remove `NOPASSWD:` if `sue` must enter her password: `sue ALL=(ALL) /usr/bin/pacman`. You can check the path with `which pacman`.)*
    
    *Verification:* The line is present with no typos in `sue` or `/usr/bin/pacman`.
    
4. **Save and exit.**
    
    In `nano`, press `Ctrl+O`, press `Enter`, then press `Ctrl+X`. If `visudo` warns about a syntax error, press `e` to fix it before exiting.
    
    *Verification:* You return to the shell prompt with no error messages.
    
5. **Switch to the `sue` user.**
    
    Run `su - sue`.
    
    *Verification:* Running `whoami` prints `sue`.
    
6. **Sync package lists and install `joe` using `sudo pacman`.**
    
    On Arch, refresh package databases and update before installing a package with `sudo pacman -Syu joe` (or install directly with `sudo pacman -S joe` if the system is already up to date).
    
    *Verification:* `pacman` finishes without errors, and `joe --version` or `which joe` confirms `joe` is installed.
    

```bash
root@burak burak]# visudo /etc/sudoers.d/10-sue
visudo: no editor found (editor path = /usr/bin/vi)
[root@burak burak]# EDITOR=nano visudo /etc/sudoers.d/10-sue
[root@burak burak]# visudo /etc/sudoers.d/10-sue
visudo: no editor found (editor path = /usr/bin/vi)
[root@burak burak]# sue ALL=(ALL) NOPASSWD: /usr/bin/pacman
bash: syntax error near unexpected token `('

[root@burak burak]# cat /etc/sudoers.d/10-sue
sue ALL=(ALL) NOPASSWD: /usr/bin/pacman
[root@burak burak]# visudo -c
/etc/sudoers: parsed OK
/etc/sudoers.d/10-sue: bad permissions, should be mode 0440
/etc/sudoers.d/sue: parsed OK

[sue@burak ~]$ sudo pacman -S joe
[sudo] password for sue: 
resolving dependencies...
looking for conflicting packages...

Packages (1) joe-4.8-1

Total Download Size:   0.56 MiB
Total Installed Size:  2.10 MiB

[sue@burak ~]$ sudo pacman -S joe
warning: joe-4.8-1 is up to date -- reinstalling
resolving dependencies...
looking for conflicting packages...

Packages (1) joe-4.8-1

Total Installed Size:  2.10 MiB
Net Upgrade Size:      0.00 MiB

[sue@burak ~]$ which joe
/usr/bin/joe
[sue@burak ~]$ joe --version
Joe's Own Editor v4.8

[sue@burak ~]$ sue ALL=(ALL) /usr/bin/pacman
-bash: syntax error near unexpected token `('
[sue@burak ~]$ sudo pacman -S joe
warning: joe-4.8-1 is up to date -- reinstalling
resolving dependencies...
looking for conflicting packages...

Packages (1) joe-4.8-1
 

```
