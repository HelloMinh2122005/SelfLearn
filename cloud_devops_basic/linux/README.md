# 🐧 Linux Systems Realization: Architecture & Diagnostics Roadmap

> **Domain**: Linux Kernel Internals & Practical Systems Engineering  
> **Tracker Link**: [Return to Master Checklist](../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items)  
> **Authoritative References**: [Linux Kernel Documentation](https://docs.kernel.org/) | [Linux Manual Pages (man7.org)](https://man7.org/linux/man-pages/) | [systemd Manual Pages](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) | [roadmap.sh/linux](https://roadmap.sh/linux)

> **Scope note**: Modules 1, 2, 7 and 8 are the day-to-day administration skills a DevOps engineer uses on every Linux server. Modules 3 to 6 show how the theory from [os/README.md](../os/README.md) is implemented in the Linux kernel. Module 9 ties everything together for troubleshooting. Network configuration and the SSH protocol itself are taught in [network/README.md](../network/README.md); this course covers only the server-side administration of `sshd`.

> **Merged with the OS course (05-12-2026)**: this course is the hands-on half of [Domain 1](../os/README.md). Each Linux lesson links back to the OS theory lesson it implements, and the former OS module 1.8 (Storage & File Systems) is now taught in Module 6. See [the merged path](#lộ-trình-gộp-os--linux-ôn-phỏng-vấn) below. Several administration topics are owned by the infrastructure track (`cloud_devops_basic/infra/`, planned): LVM, RAID and filesystem choice (10_1, 10_2), NFS/iSCSI (10_4), network configuration with NetworkManager, bonding and bridges (13_1), chrony (13_5_4), Podman services (12_4), and SELinux, firewalld, auditd, LUKS and patching (15_1).

---

## 🗺️ Visual Curriculum Roadmap

```mermaid
flowchart TD
    L1["<b>1. Command Line, FHS & Packages</b><br/>Directory layout, Bash, pipes & redirection, find/grep/sed/awk, Bash scripting, tar/rsync, apt/dnf & offline repos"] --> L2["<b>2. Users, Permissions & Remote Access</b><br/>UID/GID, /etc/passwd & shadow, rwx & umask, setuid/sticky, sudo, sshd, ACLs, PAM/SSSD, capabilities"]
    L2 --> L3["<b>3. Process & Thread Implementation</b><br/>task_struct, clone() flags, NPTL pthreads, Process States, CFS/EEVDF, nice/chrt/ionice"]
    L3 --> L4["<b>4. Signals & IPC Mechanics</b><br/>SIGINT, SIGKILL, SIGTERM, Pipes, Unix Domain Sockets"]
    L4 --> L5["<b>5. Memory & /proc Subsystem</b><br/>/proc/meminfo, Page Cache, Swap, Swappiness, OOM Killer, writeback, THP, NUMA"]
    L5 --> L6["<b>6. Virtual Filesystem (VFS) & Storage</b><br/>Ext4 Layout, Inodes, File Descriptors, ulimits, lsblk, mount, fstab, tmpfs/bind/autofs, quotas, udev"]
    L6 --> L7["<b>7. Boot, systemd & Logging</b><br/>Firmware → GRUB → kernel → PID 1, units, systemctl, journalctl, rsyslog, cron & timers, GRUB/initramfs, modules & sysctl, rescue mode"]
    L7 --> L8["<b>8. Resource Control</b><br/>cgroups v2 (cpu.max, memory.max), Namespaces (pid, net, mnt, uts, user)"]
    L8 --> L9["<b>9. Practical Diagnostics Toolkit</b><br/>ps, top, free, vmstat, iostat, strace, lsof, dmesg, PSI/sar, perf & eBPF, kdump/coredumps, troubleshooting scenarios"]
```

---

## Lộ Trình Gộp OS + Linux (Ôn Phỏng Vấn)

OS (Domain 1) là **lý thuyết**, Linux (Domain 3) là **cách Linux hiện thực lý thuyết đó và cách vận hành nó**. Khi ôn, học theo từng hàng: đọc bài OS (phần "Phải nắm" trước), rồi học module Linux tương ứng.

| Module Linux | Lý thuyết OS nền tảng | OS: phải nắm cho phỏng vấn | OS: đọc lướt |
| :--- | :--- | :--- | :--- |
| 1. Command line, scripting, packages | [1_1 OS Architecture](<../os/1 Domain 1 - Operating System Core Fundamentals/1_1 OS Architecture and Hardware Privilege Modes/README.md>) | 1_1_3 (syscall), 1_2_4 (fork/exec) | 1_1_1 |
| 2. Users, permissions, PAM, capabilities | [1_1 OS Architecture](<../os/1 Domain 1 - Operating System Core Fundamentals/1_1 OS Architecture and Hardware Privilege Modes/README.md>) | 1_1_2 (user vs kernel mode) | 1_1_4 |
| 3. Process & thread implementation | [1_2 Process](<../os/1 Domain 1 - Operating System Core Fundamentals/1_2 Process Management and Anatomy/README.md>) · [1_3 Thread](<../os/1 Domain 1 - Operating System Core Fundamentals/1_3 Thread Management and Multithreading/README.md>) · [1_6 CPU Scheduling](<../os/1 Domain 1 - Operating System Core Fundamentals/1_6 CPU Scheduling/README.md>) | 1_2_1, 1_2_2, 1_2_5, 1_2_6, 1_3_1, 1_6_2 | 1_2_3, 1_3_2, 1_3_3, 1_6_1, 1_6_3 → 1_6_7 |
| 4. Signals & IPC | [1_4 Synchronization](<../os/1 Domain 1 - Operating System Core Fundamentals/1_4 Process Synchronization and Concurrency/README.md>) | 1_4_1, 1_4_4, 1_4_5 | 1_4_2, 1_4_3, 1_4_6 → 1_4_8 |
| 5. Memory, swap, OOM, page cache | 1_7 Memory Management and Virtual Memory | 1_7_1, 1_7_3, 1_7_4, 1_7_5, 1_7_6, 1_7_7 | 1_7_2 |
| 6. VFS, inodes, mounts, quotas, udev | (1.8 cũ đã gộp vào module này) | 3_6_1 thay cho 1_8_1, 1_8_2 | |
| 7. Boot, systemd, kernel modules, rescue | [1_1 OS Architecture](<../os/1 Domain 1 - Operating System Core Fundamentals/1_1 OS Architecture and Hardware Privilege Modes/README.md>) | 1_1_4 (monolithic kernel + loadable modules) | |
| 8. cgroups & namespaces | 1_6 (CPU share), 1_7 (memory) | | |
| 9. Diagnostics & troubleshooting | [1_5 Deadlock](<../os/1 Domain 1 - Operating System Core Fundamentals/1_5 Deadlock Deep Dive/README.md>) · 1_7_7 Thrashing | 1_5_1, 1_5_2, 1_2_2 (state `D`), 1_7_7 | 1_5_3 → 1_5_7 |

"Đọc lướt" nghĩa là chỉ cần định nghĩa và một ví dụ; các thuật toán chấm điểm bằng tay (Banker's, SJF, MLFQ, Peterson) hiếm khi được hỏi ở vị trí vận hành hạ tầng.

---

## 📚 Detailed Study Modules

### Module 1: Linux Command-Line Foundations, Filesystem Hierarchy and Packages
1. **Filesystem Hierarchy Standard (FHS) & "Everything is a File"**:
   - The FHS (version 3.0, published by the Linux Foundation) defines where things live: `/etc` (host-specific configuration), `/var` (variable data such as `/var/log` and `/var/lib`), `/home` and `/root` (user homes), `/tmp` (temporary files), `/usr` (shareable read-only programs and libraries), `/opt` (add-on software), `/boot` (kernel and bootloader files), `/dev` (device files), `/run` (runtime data since boot).
   - `/proc` and `/sys` are virtual filesystems generated by the kernel (see Module 5).
   - Devices, pipes and sockets are exposed through the same file API. `ls -l` shows the file type in the first column: `-` regular file, `d` directory, `l` symbolic link, `c` character device, `b` block device, `p` FIFO/pipe, `s` socket.
2. **Shell Fundamentals (Bash)**:
   - Standard streams: stdin (`0`), stdout (`1`), stderr (`2`).
   - Redirection: `>` (overwrite), `>>` (append), `<` (input), `2>` (stderr), `2>&1` (send stderr to wherever stdout goes).
   - Login vs non-login shells (`.bash_profile` vs `.bashrc`) and why a variable set in one is missing in cron or systemd.
   - Job control (`&`, `jobs`, `fg`, `bg`), `nohup`, and `tmux` for long-running jobs over SSH.
   - Pipelines (`cmd1 | cmd2`) connect stdout of one command to stdin of the next. `set -o pipefail` makes a pipeline fail if any command in it fails.
   - Exit status: `0` means success, non-zero means failure; read it with `$?`; chain with `&&` (run if success) and `||` (run if failure).
   - Variables and environment: `export`, `env`, `PATH`; single quotes vs double quotes; the shebang line (`#!/usr/bin/env bash`) and `chmod +x` to run a script.
3. **Text Search & Processing**:
   - `find` (search by name, type, size, modification time; `-exec` to act on results).
   - `grep` (search text by pattern: `-r`, `-i`, `-n`, `-v`, `-E`).
   - `sed` (stream editor, for example `s/old/new/g`; `-i` edits in place).
   - `awk` (field-based processing: `$1`, `-F`).
   - Composing them: `sort`, `uniq -c`, `head`, `tail -f`, `wc -l`, `cut`, `xargs` to answer real questions from log files.
4. **Software Package Management**:
   - Debian/Ubuntu: `apt` on top of `dpkg` (`.deb` packages; repository lists in `/etc/apt/sources.list.d/`). `apt update` refreshes package indexes; `apt upgrade` installs newer versions.
   - RHEL/Fedora: `dnf` on top of `rpm` (`.rpm` packages; repositories in `/etc/yum.repos.d/`).
   - Repositories are signed with GPG keys; query installed packages (`dpkg -l`, `rpm -qa`) and which package owns a file (`dpkg -S`, `rpm -qf`).
5. **Bash Scripting for Automation**:
   - Quoting rules, `[[ ]]` tests, `case`, loops, functions with `local`, arrays, `getopts` for options.
   - Strict mode (`set -euo pipefail`) and where it surprises you; `trap` for cleanup on exit or signal; meaningful exit codes.
   - Writing idempotent scripts (safe to run twice), logging, and linting with `shellcheck`.
6. **Archiving, Compression & Data Transfer**:
   - `tar` with gzip, xz or zstd; `rsync` (archive mode, `--delete`, `--partial`, resuming, bandwidth limits, over SSH); `scp` vs `sftp`.
   - Verifying large dataset transfers with `sha256sum`; `dd` and why a wrong `of=` destroys a disk.
7. **Package Repositories, Mirrors & Offline Installs**:
   - Repository definition files and signing keys; building a local repository or mirror (`reposync`, `createrepo_c`, Debian mirror tools).
   - Pinning versions (`dnf versionlock`, `apt-mark hold`), security-only updates, and installing software in an air-gapped network.

---

### Module 2: Users, Permissions and Remote Access
1. **Users, Groups & Identity**:
   - Every user has a numeric UID and a primary GID; `root` is UID `0`. Processes carry real and effective user and group IDs (see `credentials(7)`).
   - `/etc/passwd` (one line per account: name, UID, GID, comment, home directory, login shell), `/etc/shadow` (password hashes, readable only by root), `/etc/group` (group membership).
   - Primary vs supplementary groups; system accounts vs regular users (UID ranges are distribution-specific, set in `/etc/login.defs`).
   - Commands: `id`, `whoami`, `groups`, `useradd`, `usermod -aG`, `passwd`.
2. **File Permissions, Ownership & umask**:
   - Three permission sets (user/owner, group, other) of `r`, `w`, `x`. On a directory, `r` lists entries, `w` creates/deletes entries, `x` allows entering (traversing) it.
   - Octal notation (`r=4`, `w=2`, `x=1`, for example `755`, `644`); `chmod` (symbolic and octal), `chown user:group`, `chgrp`.
   - `umask` removes permission bits from the mode of newly created files and directories.
3. **Special Permission Bits & `sudo`**:
   - **setuid** (`4000`): an executable runs with the file owner's effective UID (example: `passwd`).
   - **setgid** (`2000`): on an executable, runs with the file's group; on a directory, new files inherit the directory's group.
   - **sticky bit** (`1000`): on a directory such as `/tmp`, only a file's owner can delete or rename it.
   - Auditing: `find / -perm -4000 -type f`.
   - `sudo`: privilege escalation controlled by `/etc/sudoers` and `/etc/sudoers.d/` (always edit with `visudo`); `sudo -l` lists what a user may run; least privilege instead of logging in as root.
4. **Remote Access with OpenSSH (Server Side)**:
   - The `sshd` daemon and `/etc/ssh/sshd_config`: `PermitRootLogin`, `PasswordAuthentication`, `PubkeyAuthentication`, `AllowUsers`/`AllowGroups`; validate config with `sshd -t` before restarting.
   - Key-based login: `ssh-keygen -t ed25519`, `ssh-copy-id`, `~/.ssh/authorized_keys`, and why wrong permissions on `~/.ssh` make `sshd` refuse keys (`StrictModes`).
   - Server host keys in `/etc/ssh/ssh_host_*`. The protocol (key exchange, channels, port forwarding) is covered in the network course.
5. **POSIX ACLs & Shared Directories**:
   - `getfacl`/`setfacl`, the ACL mask, default ACLs inherited by new files; shared team directories with setgid + default ACLs; ACLs over NFS.
6. **PAM, NSS & Centralized Identity**:
   - PAM stacks (`auth`, `account`, `password`, `session`) and control flags; `/etc/nsswitch.conf` and `getent`.
   - SSSD as the client for LDAP, FreeIPA or Active Directory; `authselect` on RHEL; account lockout with `faillock`; creating home directories at first login.
7. **Linux Capabilities**:
   - Capabilities split root's power into units (`capabilities(7)`); file and process capability sets; `getcap`/`setcap`, `capsh`.
   - systemd `CapabilityBoundingSet=` / `AmbientCapabilities=`; why containers drop most capabilities.

---

### Module 3: Process & Thread Implementation in the Linux Kernel
1. **The Unified Task Representation (`task_struct`)**:
   - In the Linux kernel, there is no separate data structure for a "thread" vs a "process". Both are represented by the unified `task_struct` structure (defined in `include/linux/sched.h`).
   - Every `task_struct` possesses its own unique Thread ID (`pid_t pid` in kernel terminology, which matches `TID` in user-space).
   - A traditional process is simply a thread group where all member tasks share the same Thread Group ID (`tgid`), which corresponds to the process PID exposed to user space.
2. **Process and Thread Creation via `clone()`**:
   - Both `fork()` and `pthread_create()` are wrappers around the underlying `clone()` system call (`sys_clone`), differentiated by bit flags passed in `clone_flags`:
     - **Process Creation (`fork`)**: `clone(SIGCHLD, ...)` without shared memory flags. Triggers Copy-on-Write (CoW).
     - **Thread Creation (`pthread_create`)**: `clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD, ...)`. Shares virtual address space (`CLONE_VM`), filesystem root (`CLONE_FS`), file descriptor table (`CLONE_FILES`), and signal handlers (`CLONE_SIGHAND`).
3. **Deciphering Linux Process States in `ps` and `top`**:
   - **`R` (Running / Runnable)**: Process is executing on a CPU core or sitting in the run queue ready to execute.
   - **`S` (Interruptible Sleep)**: Waiting for an event or signal (e.g., waiting for network socket data or timer). Can be interrupted by any signal.
   - **`D` (Uninterruptible Sleep - Disk Sleep)**: Blocked waiting directly on hardware I/O (typically disk I/O, paging, or hung NFS shares). **Cannot be killed by any signal, including `SIGKILL` (kill -9)**. Process will only wake up when the hardware controller returns an interrupt.
   - **`Z` (Zombie)**: Process finished execution, but its parent hasn't reaped its return code via `waitpid()`. Consumes no RAM or CPU, only a slot in the kernel PID table.
   - **`T` (Stopped / Traced)**: Suspended by a job control signal (`SIGSTOP`, `Ctrl+Z`) or attached to by a debugger (`ptrace`).
4. **The Linux Fair Scheduler (CFS → EEVDF)**:
   - The Completely Fair Scheduler (CFS) tracks each task's virtual runtime (`vruntime`) and keeps runnable tasks in a red-black tree.
   - Per `docs.kernel.org`, the kernel began transitioning to the Earliest Eligible Virtual Deadline First (EEVDF) scheduler in version 6.6. Always state the kernel version (`uname -r`) when describing scheduler behaviour.
   - Nice values (`-20` highest priority to `+19` lowest) set a task's weight; `nice` and `renice` change them.
   - Real-time scheduling policies (`chrt`) and I/O priority classes (`ionice`).

---

### Module 4: Linux Signals & Inter-Process Communication (IPC)
1. **Linux Signals Architecture**:
   - Asynchronous software notifications delivered by the kernel to a process.
   - **Key Standard Signals**:
     - `SIGHUP` (1): Hangup; traditionally sent when terminal disconnects; commonly used by daemons to trigger configuration reloads without restarting.
     - `SIGINT` (2): Interrupt from keyboard (`Ctrl+C`); graceful cancel request.
     - `SIGQUIT` (3): Quit from keyboard (`Ctrl+\`); terminates process and generates core dump.
     - `SIGKILL` (9): Unconditional immediate termination. Handled directly by kernel; **cannot be caught, blocked, or ignored** by the process.
     - `SIGTERM` (15): Polite termination request (default signal for `kill <PID>`). Can be caught by the process to execute cleanup routines and flush buffers.
     - `SIGCHLD` (17): Sent to parent process whenever a child process terminates or stops.
2. **Inter-Process Communication (IPC) Primitives**:
   - **Pipes (`|`)**: Unidirectional byte stream connecting stdout of one process to stdin of another. Implemented as a circular ring buffer in kernel memory.
   - **Named FIFOs (`mkfifo`)**: Persistent filesystem entry functioning as an IPC pipe accessible across unrelated processes.
   - **Unix Domain Sockets (`AF_UNIX` / `AF_LOCAL`)**: High-performance bidirectional byte or datagram stream. Bypasses the network stack (no IP headers, no TCP checksums, no routing logic), achieving 2x throughput of loopback TCP.
   - **POSIX Shared Memory (`shm_open`, `mmap`)**: Fastest IPC mechanism; maps the same physical RAM pages into the virtual address spaces of two different processes. Requires mutex/semaphore synchronization to prevent race conditions.

---

### Module 5: Linux Virtual Memory & The `/proc` Subsystem
1. **The `/proc` Virtual Pseudo-Filesystem**:
   - `/proc` does not exist on disk; it is an in-memory pseudo-filesystem generated dynamically by the kernel to expose runtime kernel and process state.
   - **System Memory (`/proc/meminfo`)**:
     - `MemTotal`: Total usable physical RAM.
     - `MemFree`: Memory completely untouched and empty.
     - `MemAvailable`: Estimated amount of RAM available for starting new applications without swapping (includes reclaimable Page Cache).
     - `Buffers`: In-memory storage for raw disk blocks.
     - `Cached (Page Cache)`: In-memory copy of recently read/written files. Can be dropped immediately if user applications request more RAM.
   - **Per-Process Memory Maps (`/proc/[pid]/maps` and `smaps`)**:
     - Displays virtual memory address ranges, permissions (`r-xp`, `rw-p`), offset, device, and backing file (shared libraries, heap, stack).
2. **Swap Mechanics & Swappiness**:
   - Swapping moves inactive anonymous pages from physical RAM to a dedicated disk partition or swapfile.
   - `vm.swappiness` (range 0–200, default 60): Dictates the kernel's aggressiveness in swapping out anonymous memory vs reclaiming file-backed Page Cache.
   - Inspecting and managing swap: `swapon --show`, `free -h`, `sysctl vm.swappiness`.
3. **Memory Overcommit & The OOM Killer**:
   - Linux lets processes allocate more virtual memory than physically exists; the policy is `vm.overcommit_memory` (`0` heuristic, `1` always overcommit, `2` strict accounting).
   - When memory cannot be reclaimed, the Out-Of-Memory (OOM) killer selects a victim by its `oom_score` and kills it with `SIGKILL`; administrators bias the choice with `/proc/[pid]/oom_score_adj` (`-1000` to `1000`).
   - Evidence of an OOM kill appears in the kernel log (`dmesg`, `journalctl -k`).
4. **Page Cache Writeback, Huge Pages & NUMA**:
   - Dirty pages and background vs blocking writeback (`vm.dirty_background_ratio`, `vm.dirty_ratio`); why `drop_caches` is a diagnostic, not a fix.
   - Transparent Huge Pages modes and why some databases ask to disable them (theory: TLB in OS 1_7_4).
   - NUMA balancing and per-node memory with `numastat`.

---

### Module 6: Virtual Filesystem (VFS) & Storage Internals
> 📂 **Bài học chi tiết**: [3_6 Virtual Filesystem and Storage Internals](<./3 Domain 3 - Linux Systems Realization and Diagnostics/3_6 Virtual Filesystem and Storage Internals/README.md>)
1. **Virtual Filesystem (VFS) Abstraction**:
   - Kernel software layer that provides standard POSIX filesystem system calls (`read`, `write`, `open`) across heterogeneous filesystem formats (Ext4, XFS, Btrfs, NFS, procfs).
2. **Ext4 Filesystem Layout**:
   - **Superblock**: Stores global filesystem metadata (total blocks, free blocks, block size, filesystem state, mount count).
   - **Inode Table**: Stores fixed-size Inode structures (typically 256 bytes each).
   - **Data Blocks**: Physical storage blocks holding actual file contents.
3. **Inodes & Links**:
   - An **Inode (Index Node)** stores everything about a file *except* its name and file contents:
     - File type, permissions, owner UID, group GID, file size, timestamps (atime, mtime, ctime), link count, and pointers to data blocks.
   - **Absorbed from the former OS 1.8**: classic direct/single/double/triple indirect block pointers vs ext4 extents; contiguous, linked and indexed allocation as background; the dentry and inode caches. (Disk scheduling algorithms became the Linux I/O scheduler lesson in the infrastructure track, 10_1_1.)
   - **Hard Links**: A directory entry pointing directly to an existing Inode number. Deleting one hard link decrements the Inode's link count; data is only deleted when link count reaches zero. Cannot cross filesystem boundaries.
   - **Soft / Symbolic Links**: A distinct file with its own Inode containing a path string pointing to another file. If the target file is moved or deleted, the symlink breaks ("dangling link").
4. **File Descriptors & Resource Limits**:
   - File descriptors (`FD`) are non-negative integers referencing entries in the process's open file table.
   - Inspecting open FDs: `ls -l /proc/[pid]/fd/`.
   - Managing limits: `ulimit -n` (per-shell limit) and `/proc/sys/fs/file-max` (system-wide kernel limit).
5. **Block Devices, Mounting & `/etc/fstab`**:
   - Discovering disks and partitions: `lsblk`, `blkid`; partition tables (GPT vs MBR) with `fdisk` / `parted`; creating filesystems with `mkfs.ext4` / `mkfs.xfs`.
   - Attaching a filesystem to the tree: `mount`, `umount`, `findmnt`.
   - Persistent mounts in `/etc/fstab` (fields: device, mount point, type, options, dump, pass); prefer `UUID=` over `/dev/sdX` names; test with `mount -a` before rebooting; the `nofail` option for disks that may be absent (common with cloud data disks).
6. **Special Mounts: tmpfs, Bind Mounts, Loop Devices & autofs**:
   - `tmpfs`; bind mounts; mount propagation (shared, private, slave) and why container runtimes depend on it; loop devices; on-demand NFS mounts with autofs or systemd `.automount` units.
7. **Disk Quotas**:
   - User and group quotas on ext4; XFS user, group and project quotas with `xfs_quota`; soft vs hard limits and grace periods; `repquota`.
8. **Devices, sysfs & udev**:
   - devtmpfs + udev populate `/dev`; udev rules (match keys, `SYMLINK`, `ENV`, `RUN`); `udevadm info`, `monitor`, `trigger`.
   - Persistent disk names (`/dev/disk/by-*`) and predictable network interface names; reading device attributes in `/sys`.

---

### Module 7: Boot Process, systemd and Logging
1. **The Linux Boot Sequence**:
   - Firmware (UEFI or legacy BIOS) → bootloader (commonly GRUB 2) loads the kernel and the initramfs → the kernel initializes hardware and uses the initramfs to find and mount the real root filesystem → the kernel starts PID 1 (systemd on most current distributions) → systemd starts units until the default target is reached.
   - Inspection: `cat /proc/cmdline`, `systemctl get-default`, `systemd-analyze blame`, `journalctl -b`.
2. **systemd Units & `systemctl`**:
   - Unit types: `.service`, `.socket`, `.target`, `.timer`, `.mount`, `.path`, `.slice`, `.scope`, `.device`, `.swap`, `.automount`.
   - Vendor unit files vs administrator overrides in `/etc/systemd/system/`; drop-ins with `systemctl edit`; `systemctl daemon-reload` after changes.
   - Unit file sections: `[Unit]` (`Description`, `After`, `Wants`, `Requires`), `[Service]` (`Type`, `ExecStart`, `Restart`, `User`), `[Install]` (`WantedBy`).
   - Lifecycle: `start`/`stop`/`restart`/`reload`/`status`; `enable` (start at boot) vs `start` (start now); how `stop` sends `SIGTERM` and then `SIGKILL` after a timeout (link to Module 4).
3. **Logging with journald**:
   - The systemd journal stores structured log entries; query with `journalctl -u <unit>`, `-f` (follow), `-b` (this boot), `-p err` (priority), `--since "1 hour ago"`, `-k` (kernel messages).
   - Persistent vs volatile storage (`/var/log/journal` vs `/run/log/journal`); classic text logs in `/var/log/` and `logrotate`.
   - Forwarding logs to a central log server with rsyslog.
4. **Scheduled Jobs: cron & systemd Timers**:
   - crontab syntax (minute, hour, day of month, month, day of week); `crontab -e` / `crontab -l`; system crontabs in `/etc/crontab` and `/etc/cron.d/`; the minimal environment cron jobs run with.
   - systemd timers: `OnCalendar=`, `Persistent=`, a timer activates a matching service; `systemctl list-timers`.
5. **GRUB, Kernel Command Line & initramfs**:
   - How GRUB 2 configuration is generated (`grub2-mkconfig` / `update-grub`; `grubby` and Boot Loader Spec entries on RHEL); adding kernel parameters persistently; choosing the default kernel.
   - Rebuilding the initramfs (`dracut`, `update-initramfs`) and when it is required (storage drivers, md RAID, LUKS).
6. **Kernel Modules, sysctl & Kernel Updates**:
   - `lsmod`, `modinfo`, `modprobe`; options and blacklists in `/etc/modprobe.d/`; `/etc/modules-load.d/`; DKMS for out-of-tree modules (ZFS, GPU drivers).
   - `sysctl` and `/etc/sysctl.d/`; installing a new kernel, keeping older ones, rolling back.
7. **Rescue Mode & Boot Troubleshooting**:
   - `rescue.target` vs `emergency.target`; choosing a target on the kernel command line; the initramfs (dracut) shell.
   - Resetting a lost root password, SELinux relabel after offline changes, recovering from a broken `/etc/fstab`, and repairing from install media with `chroot`.

---

### Module 8: Resource Control with cgroups v2 and Namespaces
1. **Control Groups v2 (cgroups)**:
   - A unified hierarchy mounted at `/sys/fs/cgroup` that groups processes and applies resource limits through controllers (`cpu`, `memory`, `io`, `pids`).
   - Interface files: `memory.max`, `memory.current`, `memory.events`, `cpu.max`, `cpu.weight`, `pids.max`.
   - systemd places every service in a cgroup under slices (`system.slice`, `user.slice`); inspect with `systemd-cgls` and `systemd-cgtop`; set limits with unit directives such as `MemoryMax=` and `CPUQuota=`.
2. **Linux Namespaces**:
   - Namespaces limit what a process can *see*: mount, PID, network, UTS (hostname), IPC, user, cgroup and time namespaces (`namespaces(7)`).
   - Inspect with `lsns` and `/proc/[pid]/ns/`; experiment with `unshare` and enter an existing namespace with `nsenter`.
   - Bridge to the cloud: container runtimes combine namespaces (isolation of view) with cgroups (limits on usage). This course stops at the kernel primitives; container tooling is out of scope.

---

### Module 9: Practical Linux Diagnostics & Performance Toolkit

| Tool | Essential Command | Key Metrics / Diagnostic Purpose |
| :--- | :--- | :--- |
| **`ps`** | `ps aux --sort=-%cpu` | Displays active processes, PIDs, terminal, CPU/memory percentage, and state codes (`R`, `S`, `D`, `Z`). |
| **`top` / `htop`** | `top -b -n 1 \| head -n 20` | Real-time CPU utilization breakdown: `%us` (user), `%sy` (kernel), `%wa` (disk I/O wait), `%si` (softirq); load averages over 1, 5, 15 min. |
| **`kill` / `pkill`** | `kill -TERM <PID>` / `pkill -HUP nginx` | Sends a signal to a process by PID or by name (graceful stop, reload, or forced kill). |
| **`free`** | `free -h` | Summarizes physical RAM and Swap; distinguish between `free` (completely unallocated) and `available` (truly usable memory). |
| **`vmstat`** | `vmstat 1 5` | Reports run queue processes (`r`), blocked processes (`b`), swap in/out rates (`si`/`so`), context switches (`cs`), and interrupts (`in`). |
| **`df` / `du`** | `df -h` / `df -i` / `du -sh *` | Filesystem space usage, inode usage, and per-directory space accounting. |
| **`iostat`** | `iostat -xz 1 5` | Measures disk I/O performance: `%util` (disk saturation percentage) and `await` (average I/O response time in milliseconds). |
| **`strace`** | `strace -p <PID> -c -T` | Traces and profiles system calls; identifies which syscalls are failing or consuming excessive latency. |
| **`lsof`** | `lsof -p <PID>` / `lsof -i :80` | Lists open file handles, established sockets, and mapped libraries for a given process or port. |
| **`dmesg`** | `dmesg -T \| grep -i oom` | Inspects kernel ring buffer logs for hardware errors, device detection, and Kernel OOM Killer invocations. |

**Deeper analysis (new lessons 3_9_7 to 3_9_9)**:
- CPU load and pressure: what load average counts, `mpstat`, `pidstat`, Pressure Stall Information (`/proc/pressure/*`), history with `sysstat`/`sar`, the USE method.
- Profiling and tracing: `perf top` / `perf record`, flame graphs, eBPF tools (bcc, `bpftrace`).
- Crashes: kernel oops vs panic, `kdump`, application core dumps with `systemd-coredump` / `coredumpctl`, Magic SysRq, hung task warnings.

**Troubleshooting Scenarios (lesson 3_9_10, combining the tools above)**:
- High load average but idle CPU → look for tasks in `D` state and high `%wa` (`ps`, `vmstat`, `iostat`).
- A process disappeared → check for an OOM kill (`dmesg -T`, `journalctl -k`, the cgroup's `memory.events`).
- "No space left on device" while `df -h` shows free space → inode exhaustion (`df -i`) or a deleted file still held open (`lsof +L1`).
- "Address already in use" → find the owner of the port (`ss -tulpn`, `lsof -i :<port>`).
- A service will not start → `systemctl status <unit>` and `journalctl -u <unit>`.
- A filesystem was remounted read-only after I/O errors → kernel log, then `fsck`/`xfs_repair` from rescue mode.
- A kernel update fails because `/boot` is full → list and remove old kernels with the package manager.
- "Permission denied" → walk the path permissions (`namei -l <path>`) and the user's groups (`id`).

---

## 📚 Tier-1 Canonical References
- [Linux Kernel Documentation](https://docs.kernel.org/) - Official source documentation for scheduler, VFS, and memory.
- [Linux Manual Pages (man7.org)](https://man7.org/linux/man-pages/) - Canonical POSIX standards (`clone(2)`, `fork(2)`, `signal(7)`, `sched(7)`).
- [Filesystem Hierarchy Standard 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) - Linux Foundation specification of the directory layout.
- [GNU Bash Reference Manual: Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) - Official description of stream redirection.
- [credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) - Process user and group identifiers.
- [inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) - File type and permission bits, including setuid, setgid, and sticky.
- [sshd_config(5)](https://man.openbsd.org/sshd_config) - OpenSSH server configuration directives.
- [bootup(7)](https://man7.org/linux/man-pages/man7/bootup.7.html) - The systemd system boot process.
- [systemd.unit(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) - Unit file syntax and unit types.
- [journalctl(1)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) - Querying the systemd journal.
- [Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) - Kernel documentation for the unified cgroup hierarchy.
- [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html) - Overview of Linux namespaces.
- [EEVDF Scheduler](https://docs.kernel.org/scheduler/sched-eevdf.html) - Kernel documentation of the transition from CFS.
- [Documentation for /proc/sys/vm](https://docs.kernel.org/admin-guide/sysctl/vm.html) - `swappiness`, `overcommit_memory`, and OOM tunables.
- [Roadmap.sh Linux Roadmap](https://roadmap.sh/linux) - Interactive learning guide for Linux systems engineering.
- *Understanding the Linux Kernel* (3rd Edition) - Daniel P. Bovet, Marco Cesati (O'Reilly).
