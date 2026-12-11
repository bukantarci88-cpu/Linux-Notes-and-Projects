# Linux Lab 6. Managing Group Accounts

## **Lab 6.1 Managing Group Accounts**

STEP 1. Open a terminal window.

STEP 2. Display the current user’s ID and group membership. `id **id**` is a command that prints user and group identity information for the current user

STEP 3. Display the group membership of the root account. `id root`

STEP 4. Run the correct command to determine the user owner and group owner of the
/etc/group file. `stat -c "%U %G" /etc/group`

STEP 5. Display the group account information for the games group. `getent group games`

STEP 6. Display the group password information for the games group.  `getent group games | cut -d: -f2`("get entries") queries system administration databases

STEP 7. Run the su - following command to switch to the root account (and provide
the root password when prompted).

Run `su -` and enter the root password when prompted.

```jsx
[burak@burak ~]$ id
uid=1000(burak) gid=1000(burak) groups=1000(burak),998(wheel)
[burak@burak ~]$ id root
uid=0(root) gid=0(root) groups=0(root)
[burak@burak ~]$ stat -c "%U %G" /etc/group
root root
[burak@burak ~]$ getent group games
games:x:50:
[burak@burak ~]$ getent group games | cut -d: -f2
x
[burak@burak ~]$ su -
Password: 
tty: ttyname error: No such device
[root@burak ~]# ^C
```

STEP 8. Create a new group named test.

Create the test group using `groupadd test`

```jsx
[root@burak ~]# groupadd test
[root@burak ~]# getent group
root:x:0:root
test:x:1001:
```

STEP 9. Display the group account information for the test group.

Display the test group record with getent or grep. `getent group test`

The terminal prints the test group line in groupname:password:GID:members format.

```jsx
[root@burak ~]# getent group test 
test:x:1001:
```

STEP 10. Change the group name of the test group to newtest.

`groupmod -n newtest test`

Verification: `getent group newtest` displays the renamed group with the same GID, while `getent group test` returns nothing.

```jsx
[root@burak ~]# groupmod -n newtest test
[root@burak ~]# getent group newtest
newtest:x:1001:
```

STEP 11. Add the burak account as a secondary member of the newtest group without
overriding this user’s current group membership.

Append burak to newtest using `usermod -aG`  so existing secondary groups are preserved.

`usermod -aG newtest burak`

Verification: Running `id burak` lists `newtest` in the `groups=` output alongside the user's previous groups.

```jsx
[root@burak ~]# id burak
uid=1000(burak) gid=1000(burak) groups=1000(burak),998(wheel),1001(newtest)
```

This output shows the user ID, primary group ID, and supplementary group memberships for the `burak` account on your Arch Linux system:

- **`uid=1000(burak)`:** Numeric user ID `1000` (standard first non-root user account), mapped to username `burak`.
- **`gid=1000(burak)`:** Primary group ID `1000`, mapped to group `burak`.
- **`groups=1000(burak),998(wheel),1001(newtest)`:** All groups `burak` belongs to:
    - `burak` (GID `1000`) — primary group.
    - `wheel` (GID `998`) — administrative group typically granted `sudo` privileges on Arch Linux.
    - `newtest` (GID `1001`) — secondary group (matching the renamed `newtest` group from Lab 6.1).

## **Lab 6.2 Managing Group Administrators**

Scenario: In this lab you will be asked to provide a “goal” rather than be told specifically which steps to take. It is up to you to achieve the end result based on what you have learned regarding this topic. Create a new group named eng and add the burak user to this group. Make the burak user a group administrator. To test this, add the bin user to the eng group while logged in as the burak user and then verify this new group membership.

**Managing Group Administrators** on Arch Linux, you use `groupadd` and `gpasswd` as `root` to create the `eng` group, assign `burak` as both a group administrator (`-A`) and a member (`-a`), and then switch to `burak` to add `bin` to `eng`.

**1.Create the eng group and add student as a member:** Switch to `root`, create the `eng` group, and add `burak` to it:

```bash
groupadd eng
gpasswd -a burak eng
```

Running `getent group eng` shows `eng` with `burak` listed as a member.

**2.Make student a group administrator for eng:** Sets group administrators in /etc/gshadow.
Use `gpasswd -A` to designate `burak` as the administrator of `eng` (and verify with `getent gshadow eng`):

```bash
gpasswd -A burak eng
getent gshadow eng
```

`getent gshadow eng` displays `burak` in the administrators field (third colon-separated field) of the `eng` entry.

**3.Add bin to eng as student and verify:** Switch to student and test group administration.
Switch to the `burak` account (`su - burak`), then use `gpasswd -a` to add `bin` to `eng` as a group administrator:

```bash
su - burak
gpasswd -a bin eng
```

`gpasswd -a bin eng` completes without a permission error, and running `getent group eng` or `id bin` shows `bin` as a member of `eng`.

<img width="599" height="331" alt="image" src="https://github.com/user-attachments/assets/f5b0ade0-a8a6-40f2-b3da-72a80b8a7793" />
