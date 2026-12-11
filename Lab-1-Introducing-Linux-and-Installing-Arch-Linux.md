# Linux Lab 1. Introducing Linux and Installing Arch Linux

## 1. Introducing Linux

**Unix:** multitasking operating system created at AT&T's Bell Labs in the late 1960s. Written primarily in C for hardware portability, it pioneered core computing concepts such as a single root filesystem (`/`), treating hardware as files, strict user permissions, and chaining small command-line tools with pipes (`|`) that directly inspired **Linux**, **BSD**, and **macOS**.

**Linux:** A Unix-like kernel (created by Linus Torvalds in 1991) paired with GNU tools and system software to form complete distributions; it isn't derived from proprietary Unix source code, though it closely mirrors Unix interfaces and behavior. **Linux** is a family of free and open-source software Unix-like operating systems based on the Linux kernel.

**Kernel:** The core program at the center of Linux that talks directly to your hardware (CPU, memory, disks, network). It schedules processes, manages RAM and storage, loads device drivers, and enforces security/permissions between hardware and software.

**Shell:** A command-line interpreter (such as **Bash**, **Zsh**, or **Fish**) that acts as an interface between you and the operating system. You type commands or run shell scripts, and the shell parses them, expands variables/wildcards, runs programs, and hands system requests to the kernel.

| **Family** | **Package Format & Manager** | **Release Style** | **Notable Distributions** |
| --- | --- | --- | --- |
| **Debian** | `.deb` (`apt`) | Fixed, slow-moving, heavily tested | **Debian**, **Ubuntu**, **Linux Mint**, **Pop!_OS**, **MX Linux**, **Kali Linux** |
| **Red Hat** | `.rpm` (`dnf`) | Fixed enterprise or fast upstream | **Red Hat Enterprise Linux (RHEL)**, **Fedora**, **Rocky Linux**, **AlmaLinux** |
| **Arch** | `.pkg.tar.zst` (`pacman`) | Rolling release (always latest packages) | **Arch Linux**, **Manjaro**, **EndeavourOS**, **CachyOS** |
| **SUSE / Independent** | `.rpm` (`zypper`) or custom | Fixed, rolling, or declarative | **openSUSE** (Leap & Tumbleweed), **NixOS**, **Alpine Linux**, **Gentoo** |

A **Linux distribution (distro)** is a complete operating system built around the **Linux kernel**, combined with system utilities, a package manager, libraries, and an optional desktop environment tailored for specific needs. Popular Distributions by Use Case

- **Everyday Desktops & Beginners**
    - **Linux Mint:** Built on Ubuntu LTS with a traditional, Windows-like desktop (Cinnamon) that requires very little setup.
    - **Ubuntu:** Widely supported across desktops and the cloud, featuring predictable Long-Term Support (LTS) releases every two years.
    - **Zorin OS & elementary OS:** Polished desktop distributions geared toward users transitioning from Windows or macOS.
- **Developers & Power Users**
    - **Fedora Workstation:** Sponsored by Red Hat; delivers fresh kernels, modern developer tools, and new desktop features quickly while staying reliable.
    - **Arch Linux:** A minimal, do-it-yourself rolling-release distro where you assemble only the packages you want, backed by the extensive Arch User Repository (AUR).
- **Servers & Enterprise Infrastructure**
    - **Debian:** Renowned for conservative updates and long-term stability in server environments.
    - **RHEL, Rocky Linux, & AlmaLinux:** Industry standards for corporate infrastructure requiring multi-year support cycles and enterprise compatibility.
- **Specialized & Lightweight Workloads**
    - **MX Linux:** Lightweight Debian-based distro designed to run smoothly on older hardware.
    - **Alpine Linux:** Ultra-small, security-focused distro widely used as a base image for Docker containers.
    - **Kali Linux:** Debian-based distribution pre-loaded with penetration-testing and security-auditing tools.

<img width="1728" height="2304" alt="Gemini_Generated_Image_z9kv0cz9kv0cz9kv" src="https://github.com/user-attachments/assets/8590abbc-6f39-44e5-9c07-9de831f477b6" />


- **`/`**: The single top-level root directory from which the entire filesystem branches.
- **`/bin`**: Essential user command binaries needed in single-user mode.
- **`/boot`**: Static files required to boot the system, such as the kernel and bootloader.
- **`/dev`**: Device files representing physical and virtual hardware interfaces.
- **`/etc`**: Host-specific system configuration files and startup scripts.
- **`/home`**: Personal directories for regular users.
- **`/lib`**: Shared libraries and kernel modules essential for binaries in `/bin` and `/sbin`.
- **`/media`**: Mount points for removable media like USB drives and optical discs.
- **`/mnt`**: Temporary mount point for manually mounted filesystems.
- **`/opt`**: Add-on and third-party application software packages.
- **`/proc`**: Virtual pseudo-filesystem exposing running process and kernel information.
- **`/root`**: Home directory for the root administrator user.
- **`/run`**: Volatile runtime data created since the last boot, such as PIDs and sockets.
- **`/sbin`**: Essential system administration and maintenance binaries.
- **`/srv`**: Site-specific data served by the system, such as web or FTP content.
- **`/sys`**: Virtual filesystem exposing kernel objects, devices, and driver attributes.
- **`/tmp`**: Temporary files created by programs, often cleared across reboots.
- **`/usr`**: Secondary hierarchy for multi-user utilities, libraries, and read-only program data.
- **`/var`**: Variable data that changes during normal operation, such as logs, caches, and spools.

## 2. Installing Arch Linux

**Arch Linux** is a lightweight, independently developed Linux distribution for `x86-64` systems built around **simplicity** and **user centrality**. Created by Judd Vinet in 2002, it starts as a minimal command-line base. Arch Linux is an **independent** Linux distribution and several popular distributions are based directly on Arch Linux.

Arch Linux does not use a graphical installer. After booting the live ISO, you get a text console where you can run the guided `archinstall` script to set up **GNOME**, create the user, and configure networking.  

`archinstall` is the official guided installer script included on the Arch Linux live ISO. Instead of typing every partitioning, formatting, `pacstrap`, bootloader, and user-creation command manually, you run `archinstall` from the live command prompt and navigate an interactive terminal menu to configure and install the system automatically.

Since I use Arch Linux on my own laptop, I installed it in a VM to demonstrate how the installation works.

### Phase 1: Download the Arch Linux ISO

1. Go to [**https://archlinux.org/download/**](https://archlinux.org/download/) and download **`archlinux-2026.12.01-x86_64.iso`** 
2. Wait until the download finishes completely, make sure the file name ends in `.iso`  

### Phase 2: Create and Boot the VirtualBox VM

<img width="834" height="487" alt="image" src="https://github.com/user-attachments/assets/f948b6e0-ffa5-4f61-ba53-73bdeb4e6f42" />


1. Select: OS - Linux , OS Distribution - Oracle Linux , OS Version - Oracle Linux (64-bit)

<img width="834" height="487" alt="image 1" src="https://github.com/user-attachments/assets/0fd1969e-a70d-4cb6-a153-5cc9cc9923fe" />


1. On the **Specify virtual hardware** screen, set **Base Memory** to `4096`(Arch Linux itself can boot in under 512 MB, running the **GNOME** desktop environment smoothly without swapping or freezing requires at least 2–4 GB of RAM). Increase **Number of CPUs** to `2` ( Allocating `2` cores lets the guest OS handle background tasks and desktop rendering in parallel without slowing down your host system.) and set **Disk Size** to `10.00 GB` to match the lab's disk size (though 15–20 GB is better if you plan to install large apps or keep many cached updates later). 

<img width="906" height="1149" alt="image 2" src="https://github.com/user-attachments/assets/1ed261a5-cdef-485d-bcac-47475ee335c0" />


### Phase 3: Network Verification and Guided Installation (`archinstall`)

1. Once the command prompt appears, verify your internet connection by running:

```jsx
[iwd]# iwctl 
[iwd]# device list
[iwd]# station wlan0 scan
[iwd]# station wlan0 get-networks
```

<img width="637" height="293" alt="image 3" src="https://github.com/user-attachments/assets/8371f5fa-03de-4d95-b175-7eadcf60b858" />


`[iwd]#` is the interactive command prompt inside **`iwctl`**, the command-line client for **iwd** (iNet Wireless Daemon) a lightweight Wi-Fi daemon commonly used on Arch Linux (including the Arch Linux live ISO) to scan for, connect to, and manage wireless networks. 

<img width="695" height="449" alt="image 4" src="https://github.com/user-attachments/assets/57556169-3f3b-4594-a5fa-bb221405915f" />


I skipped this step because I'm installing in a virtual machine, but if you don't install this before the installation process, your Wi-Fi won't work after the installation finishes.

Then confirm to ping google: 

```jsx
root@archiso ~ # ping google.com
```

1. Launch the guided installer by typing:

```
root@archiso ~ # archinstall
```

<img width="751" height="400" alt="image 5" src="https://github.com/user-attachments/assets/6c485bdc-fe0c-4fb6-925f-4aff0586dc31" />


1. Configure the following options in the `archinstall` menu:
    - **Mirrors / Region:** Choose a mirror region close to you. (A **mirror** is a remote server (usually hosted by universities, data centers, or open-source organizations worldwide) that stores an exact copy of Arch Linux's official software repositories )
    - **Locales:** Set your keyboard layout and locale.
    - **Disk configuration:** Select **Partitioning > Use a best-effort default partition layout**, select your **10.00 GB** virtual disk (`/dev/sda` or `/dev/vda`), and choose **ext4**.
        
                  (**`/dev/sda`:** The first **SATA / SCSI / IDE** disk) (**`/dev/vda`:** The first **virtio** disk)
        
    - **Bootloader:** Select **systemd-boot** if using UEFI.
    - **Hostname:** Enter any hostname you prefer.
    - **Root password:** Set a password for the `root` account.
    - **User account:** Choose **Add a user**, enter  any name you prefer. as the username, set a password, and select **No** for **Superuser (sudo)** so the account is a standard user.
    - **Profile:** Select **Type > Desktop**, then choose KDE Plasma. (**KDE Plasma** is a modern, lightweight, and highly customizable open-source desktop environment for Linux and Unix-like systems.)
    - **Graphic Driver:** Choose your graphic card. Choose Greeter as sddm. (**SDDM** (Simple Desktop Display Manager) is the graphical login screen (**greeter** / display manager) that appears after Arch Linux boots, letting you enter your password and choose which desktop session (such as KDE Plasma or GNOME) to launch. )
    - **Audio:** pipewire (**PipeWire** is the modern multimedia server used in Arch Linux to handle audio and video streams across applications and hardware.)
    - **Network configuration:** Select **Copy ISO network configuration to installation** so Ethernet (`enp0s3`) connects automatically on boot.
    - **Timezone** and Automatic time sync choose Enabled.
2. Select **Install** on the main menu and confirm to begin installing Arch Linux.

### Phase 4: First Boot, GNOME Setup, and Suspending

1. When installation finishes, select **Reboot**.
2. At the login screen, select name and enter your user password.

<img width="976" height="183" alt="image 6" src="https://github.com/user-attachments/assets/7200511d-b9e3-47d2-a0b3-dc2ea176694f" />

<img width="976" height="183" alt="image 7" src="https://github.com/user-attachments/assets/48b7b19c-682e-413b-b02c-2ab0814ac593" />


Arch updates continuously. One installation stays current indefinitely through regular `pacman -Syu` updates, and monthly ISO images simply serve as fresh installation snapshots.

<img width="1277" height="730" alt="image 8" src="https://github.com/user-attachments/assets/dbe817ea-3eeb-48d2-b681-6486bd7751a8" />
