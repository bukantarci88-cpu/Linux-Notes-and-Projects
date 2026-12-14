# Linux Lab 8. Develop an Account Security Policy

## **Lab 8.1 Testing the Security of Accounts**

Scenario: Create five user accounts, with a different password for each account. Make some of the passwords very simple, such as simple words, and some of the passwords more complex. Then run the johnny password attack tool on these new accounts and see which passwords were compromised by the tool.

**Step 1: Attempting to Install `johnny-git` as `root`**

- **What I ran:** `yay -S johnny-git` while logged in as `root` (`[root@burak burak]#`).
- **What happened:** `yay` was not installed (`command not found`). In addition, Arch Linux's `makepkg` blocks building AUR packages as `root` for security reasons.
- **User switch mix-up:** When I pasted `su - burak` together with `pacman`, `usermod`, and `sed` commands, `su - burak` switched my shell to the non-root user `burak` first, so the admin commands ran as `burak` and failed with `Permission denied`. I also saw `burak is not in the sudoers file`, so I switched back to `root` using `su`.

**Step 2: Creating the Five Test Users (`useradd`)**

- **What I ran:**
    
    ```bash
    for u in testuser1 testuser2 testuser3 testuser4 testuser5; do
      sudo useradd -m -s /bin/bash "$u"
    done
    ```
    
- **What happened:** This succeeded. Arch Linux created five local user accounts (`testuser1` through `testuser5`), each with its own home directory (`/home/testuser1` to `/home/testuser5`) and `/bin/bash` as its login shell.

**Step 3: Setting Passwords (`chpasswd`) First Attempt vs. Fixed Attempt**

- **First attempt (Failed):** I ran `printf ... | sudo chpasswd` with `"testuser5:x9#Lm2\$vQ7!pR4@zK8wT"` inside double quotes. In interactive Bash, `!` triggers **history expansion**, causing `bash: !pR4@zK8wT: event not found` and aborting the command.
- **Cleanup & recreate:** I deleted the five users (`userdel -r`) and recreated them cleanly.
- **Second attempt (Succeeded):** I wrapped the passwords containing `!` inside single quotes (`'testuser3:Summer2026!'` and `'testuser5:x9#Lm2$vQ7!pR4@zK8wT'`) so Bash treated `!` literally:
    - `testuser1`: `password` (weak dictionary word)
    - `testuser2`: `sunshine123` (common word + numbers)
    - `testuser3`: `Summer2026!` (predictable word + year + symbol)
    - `testuser4`: `correct-horse-battery-staple-99` (long multi-word passphrase)
    - `testuser5`: `x9#Lm2$vQ7!pR4@zK8wT` (high-entropy random password)

**Step 4: Extracting Password Hashes (`unshadow`)**

- **What I ran:**
    
    ```bash
    unshadow \
      <(grep -E "^testuser[1-5]:" /etc/passwd) \
      <(grep -E "^testuser[1-5]:" /etc/shadow) > ~/test_users_hashes.txt
    ```
    
- **What happened:** Linux stores account metadata in `/etc/passwd` and encrypted password hashes in `/etc/shadow`. `unshadow` merged the two files for `testuser1`–`testuser5` into a single file (`/root/test_users_hashes.txt`) formatted for John the Ripper.

**Step 5: Diagnosing the `yescrypt` (`$y$`) Hash Format Issue**

- **What happened initially:** When I ran `john --wordlist=/tmp/sample_wordlist.txt ~/test_users_hashes.txt`, John output `No password hashes loaded (see FAQ)`.
- **Root cause:** Inspecting `~/test_users_hashes.txt` revealed that Arch Linux hashed the passwords using **`yescrypt` (`$y$`)**, which my installed build of `john` could not parse natively without `crypt` or `yescrypt` format support.
- **How I fixed it:** I re-ran `chpasswd -c SHA512` to store the five passwords using **SHA-512 (`$6$`)** (`sha512crypt`), and regenerated `~/test_users_hashes.txt`.

**Step 6: Running the Dictionary Attack with John the Ripper**

- **What you ran:**
    
    ```bash
    printf '%s\n' password sunshine123 Summer2026! > /tmp/sample_wordlist.txt
    john --wordlist=/tmp/sample_wordlist.txt ~/test_users_hashes.txt
    ```
    
- **What happened:** John loaded all 5 SHA-512 hashes across 20 threads and tested candidates from my wordlist:
    - **Compromised (3 accounts):** `testuser1` (`password`), `testuser2` (`sunshine123`), and `testuser3` (`Summer2026!`) were cracked immediately.
    - **Uncompromised (2 accounts):** `testuser4` (`correct-horse-battery-staple-99`) and `testuser5` (`x9#Lm2$vQ7!pR4@zK8wT`) resisted the attack because they were neither in the wordlist nor short enough to guess trivially.

**Step 7: Cleaning Up The System**

- **What you ran:**
    
    ```bash
    for u in testuser1 testuser2 testuser3 testuser4 testuser5; do
      userdel -r "$u"
    done
    rm -f ~/test_users_hashes.txt /home/burak/test_users_hashes.txt /tmp/sample_wordlist.txt
    ```
    
- **What happened:** All five temporary users, their home directories, the exported password hash file, and the sample wordlist were deleted so no test credentials or sensitive shadow hashes remained on my system.

## **Lab 8.2 Developing an Account Security Policy**

This lab does not have a specific correct answer. The goal is to use what you learned in Chapters 6, 7, and 8 of Linux Essentials for Cybersecurity to develop security policies for user and group accounts.

As a starting point, you can make use of some excellent sample security policies located at  [https://www.sans.org/security-resources/policies](https://www.sans.org/security-resources/policies). You may find some policies on this site very useful, as some are specific to accounts. For example, there is a policy called Password Protection Policy. While you can make use of some of the policies on this site and make use of the format of the policies, you should also include original work that you create, based on what you have learned in Chapters 6, 7, and 8 of Linux Essentials for Cybersecurity

**Linux User, Group, and Privileged Account Security Policy**

- **Policy ID:** SEC-ACCT-008
- **Scope:** All Linux servers, workstations, virtual machines, user accounts, group memberships, and privilege-escalation configurations (`sudo`, `/etc/passwd`, `/etc/shadow`, `/etc/group`).
- **Enforcement:** System administrators, security engineers, and account owners.

**1. Purpose and Objectives**

This policy defines baseline security controls for creating, configuring, restricting, auditing, and retiring Linux user and group accounts. Following these standards reduces unauthorized access, privilege escalation, shared-credential risk, and weak password compromise.

**2. User and Group Account Lifecycle**

- **Named Individual Accounts:** Every human user must have a unique account; shared generic accounts are prohibited unless formally approved and logged.
- **Home Directories and Shells:** User accounts must have explicit, properly owned home directories and appropriate login shells. Service or system accounts that do not require interactive login should use `/usr/sbin/nologin` or `/bin/false`.
- **Group Membership Hygiene:**
    - Primary groups must reflect the user's baseline role.
    - Secondary groups (`-G`) must follow least privilege, users are added only to groups required for authorized tasks.
    - Privileged administrative groups (such as `sudo` or `wheel`) must be restricted to authorized administrators and reviewed regularly.
- **Account Expiration and Offboarding:** Temporary, contractor, or test accounts must have an explicit expiration date (`chage -E`). Accounts for departed or role-changed personnel must be locked or removed promptly (`usermod -L` or `userdel -r` after data review).

**3. Password and Authentication Standards**

- **Minimum Length and Complexity:** Passwords must be at least **12 characters** long (enforced via PAM / `pwquality` `minlen = 12`) and avoid dictionary words, easily guessed patterns, or reused credentials.
- **Password Aging Controls (`chage` / `/etc/login.defs`):**
    - **Maximum age (`-M`):** Passwords must rotate at least every **60 days** (or per organizational standard).
    - **Minimum age (`-m`):** Enforce a **2-day** minimum interval between password changes to prevent rapid cycling back to a prior password.
    - **Warning period (`-W`):** Warn users at least **10 days** before password expiration.
    - **Inactivity lock (`-I`):** Lock accounts inactive for **60 days** after password expiration.
- **Protected Credential Storage:** Encrypted password hashes must remain restricted to `/etc/shadow` (`root:shadow` or `root:root` with restrictive permissions) and must never be world-readable or stored in plain text in scripts or configuration files.

**4. Privilege Escalation (`sudo`) Controls**

- **Least-Privilege Command Scoping:** Grant `sudo` access for specific administrative commands (such as `/usr/bin/apt-get` or `/usr/bin/systemctl`) rather than unrestricted `ALL` access whenever possible.
- **Safe Sudoers Editing:** All changes to `/etc/sudoers` or `/etc/sudoers.d/*` must be made with `visudo` so syntax is validated before saving.
- **Authentication and Accountability:** Require password re-authentication (`sudo`) by default; use `NOPASSWD` only for documented automation with strict command scoping. All `sudo` usage must be logged.

**5. Security Auditing, Monitoring, and Exceptions**

- **Periodic Credential Auditing:** Administrators may run authorized password-auditing tools (such as John the Ripper / `unshadow`) only on systems and test accounts owned or approved by the organization, using strong test passwords to verify policy enforcement and remediating weak credentials immediately.
- **Log Review:** Monitor authentication, account modification, group change, and `sudo` logs for unexpected privilege changes or repeated failed logins.
- **Exceptions:** Any deviation from this policy requires documented business justification, compensating controls, an expiration date, and security approval.
