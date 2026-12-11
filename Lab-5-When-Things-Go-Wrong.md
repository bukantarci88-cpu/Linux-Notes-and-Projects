# Linux Lab 5. When Things Go Wrong

## Lab 5.1 Troubleshooting Linux Issues

STEP 1. Open a terminal window.

STEP 2. Execute the command ls /var/logs. `ls /var/logs`

STEP 3. The command from step 2 fails. Review the error message and determine
why.

The terminal returns `ls: cannot access '/var/logs': No such file or directory`. In the Linux Filesystem Hierarchy Standard, system logs are stored in `/var/log` (singular), not `/var/logs` (plural).

STEP 4. What command could you run to determine the correct directory name? `ls /var`

STEP 5. Execute the correct command to view the directory that contains the logs. `ls /var/log`

STEP 6. Run the command head -N 7 /etc/passwd.  `head -N 7 /etc/passwd`

STEP 7. The command from step 6 fails. What command could you use to determine
the right option? `man head`

STEP 8. Execute the correct command, based on what you learned by reading the
documentation. `head -n 7 /etc/passwd`

STEP 9. Execute the following command: cp /etc/passwd /var. `cp /etc/passwd /var`

STEP 10. The command from step 9 fails. What command could you use to determine
the right option? 

The command fails with cp: cannot create regular file '/var/passwd': Permission denied because /var is owned by root and standard users lack write permissions to it. Run ls -ld /var to verify directory ownership and permissions, or check man cp / man sudo if you intended to understand administrative privileges. 

STEP 11. Based on why the command failed, determine a location where you can copy
this file and run the correct command.

Copy /etc/passwd to your user home directory (~), /tmp, or your current working directory (.):
cp /etc/passwd ~

<img width="551" height="302" alt="image" src="https://github.com/user-attachments/assets/01b2eb16-2847-4997-8e99-be70d0623234" />


## Lab 5.2 Configuring User Notifications

STEP 1. Open a terminal window.

STEP 2. Use the su - command to switch to the root user account 

`su -`  Your prompt changes to # (or root@hostname:~#), confirming root privileges.

STEP 3. Modify the correct file to change the command-line login prompt to display
the current date, the node name, and the number of users currently logged in
to the system.

Edit `/etc/issue` to include escape sequences for the current date (`\d`), node/hostname (`\n`), and number of logged-in users (`\u` in `issue` format codes, or check `man issue` on your distribution).

```
echo '\d \n (\u users)' > /etc/issue
```

In order to verify run `cat /etc/issue` and confirm `\d \n (\u users)` is written to the file.

STEP 4. Modify the correct file to change the network login prompt to display the
message Welcome to this system.

Edit /etc/issue.net to display Welcome to this system.

```jsx
echo 'Welcome to this system' > /etc/issue.net
```

In order to verify run cat /etc/issue.net and confirm it outputs Welcome to this system. (It stores the **pre-login banner message** displayed to users connecting over the network (such as via SSH or Telnet) *before* they authenticate.)

<img width="890" height="212" alt="image 1" src="https://github.com/user-attachments/assets/7b3096d8-8450-469c-82f9-487cd2c988fc" />


STEP 5. Modify the correct file to display the network login prompt from step 4 when
an SSH connection is made.

Add or uncomment the Banner directive pointing to /etc/issue.net in /etc/ssh/sshd_config.

```jsx
grep -q '^Banner' /etc/ssh/sshd_config && sed -i 's|^#*Banner.*|Banner /etc/issue.net|' /etc/ssh/sshd_config || echo 'Banner /etc/issue.net' >> /etc/ssh/sshd_config
```

Verification: Run grep '^Banner' /etc/ssh/sshd_config and verify it shows Banner /etc/issue.net. (`/etc/ssh/sshd_config` is the main configuration file for the **OpenSSH server daemon** (`sshd`), which handles incoming SSH connections to a Linux machine.)

STEP 6. Execute the following command to restart the SSH server and enable the
changes made in step 5: service ssh restart.

Apply the SSH configuration change. (`service ssh restart` is a Linux command that stops and starts the OpenSSH server daemon (`ssh` or `sshd`) so it applies changes made to `/etc/ssh/sshd_config` or recovers from a hung state.)

```
service ssh restart
```

*(If your distribution uses `sshd` as the service name or `systemd`, use `service sshd restart` or `systemctl restart ssh` / `systemctl restart sshd`.)Verification:* Run `service ssh status` and confirm the SSH daemon is active and running.

The **OpenSSH server daemon** (`sshd`) is the background service that listens for incoming **SSH (Secure Shell)** network connections on a Linux machine, authenticates users, encrypts traffic, and starts remote sessions or transfers.

STEP 7. Open a new terminal window.

Open a new terminal window as your regular user and keep it open for testing.*Verification:* A second independent terminal window is open and ready for input.

STEP 8. Test the SSH prompt by logging in to the remote system: ssh localhost.

In the second terminal window, connect via SSH.

```
ssh localhost
```

*Verification:* You see `Welcome to this system` before authentication completes, followed by a successful shell session.

STEP 9. Enter the exit command to log out of the SSH connection. (Run this command
only once; running it a second time will result in your terminal window being
closed.)

Run `exit` a single time to close the SSH connection without closing the terminal window itself.

```
exit
```

*Verification:* The SSH connection closes (`Connection to localhost closed.`) and you return to your local shell prompt in that window.

STEP 10. Return to your original window, in which you are logged in as the root user.
(Keep the terminal window from step 7 open.) Create a message-of-the-day
file that displays Restricted server - only log in if you have been
authorized after a user logs in.

Back in the first terminal window (logged in as `root`), write the post-login message to `/etc/motd`.

```
echo 'Restricted server - only log in if you have been authorized' > /etc/motd
```

*Verification:* Run `cat /etc/motd` and confirm the exact message appears. 

`/etc/motd` (**Message of the Day**) is a plain-text configuration file in Linux and Unix-like systems that displays a welcome message or system announcement to users **immediately after they log in** 

STEP 11. Return to the terminal window that you opened in step 7 and run the ssh
localhost command again to test the message-of-the-day file.

In the second terminal window, run `ssh localhost` again.

```
ssh localhost
```

*Verification:* After logging in, `Restricted server - only log in if you have been authorized` is displayed.

STEP 12. Enter the exit command to log out of the SSH connection. (Run this
command only once; running it a second time will result in your terminal
window being closed.)

In the second terminal window, run `exit` once.

```
exit
```

*Verification:* You return to your local shell prompt while keeping the second terminal window open.

STEP 13. Return to your original window in which you are logged in as the root user.
(Keep the terminal window from step 7 open.) Try to send a message to all
terminal windows that says Meeting starts in 5 minutes by executing the
following command: wall Meeting starts in 5 minutes

In the `root` terminal window, run the unquoted command from the lab step:

```
wall Meeting starts in 5 minutes
```

`wall` (**write all**) is a command-line utility that broadcasts a message to the terminals of **all currently logged-in users**.

STEP 14. The command in step 13 fails. Review the output of the command and
documentation. When you have identified the problem, perform the steps
needed to send the wall message to all terminal windows.

If passing arguments directly fails or does not read the full message cleanly, pass the text via standard input (a pipe or here-string) so `wall` reads the entire string as the broadcast message:

```
echo "Meeting starts in 5 minutes" | wall
```

*Verification:* Check the second terminal window to confirm the broadcast message and header banner appear.

STEP 15. Re-send the broadcast message from step 14 without displaying the banner
information.

Use the `-n` (`--nobanner`) flag (check `man wall` to confirm support on your distribution) to suppress the broadcast header.

```
echo "Meeting starts in 5 minutes" | wall -n
```

*Verification:* The second terminal window shows `Meeting starts in 5 minutes` without the usual `Broadcast message from ...` banner line.

<img width="903" height="269" alt="image 2" src="https://github.com/user-attachments/assets/576c155b-9913-4a07-951d-3f44236026d8" />


STEP 16. Return to the other terminal window that you opened in step 7 and stop wall
messages from being displayed.

In the second terminal window, disable incoming write/wall messages using `mesg n` (check `man mesg` if needed).

```
mesg n
```

*Verification:* Run `mesg` to confirm it reports `is n` (messages disabled for your terminal).

STEP 17. In the terminal window that you are logged in to as the root user, issue a
shutdown command but use the option that will not actually cause the system
to shut down.

In the `root` terminal window, use the `-k` flag to simulate shutdown notifications without actually powering off or halting the system (check `man shutdown`).

```
shutdown -k +1 "Simulated shutdown test"
```

*(If a shutdown schedule was queued and you want to cancel any pending schedule, use `shutdown -c`.)Verification:* The command sends the simulated warning without powering down the machine, and the system remains running normally.
