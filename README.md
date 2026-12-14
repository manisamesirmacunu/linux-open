# Linux Administration - Homework Contents Page

> [!IMPORTANT]
> Use Ctrl+F to search for a keyword during the exam.
> This page tells you which week's notes to open for detailed commands and explanations.

---

## Week 1-2 - Linux Basics and SSH Setup

**What we covered:**
We learned how to access the Linux course VM through SSH using a gateway. We generated SSH keys, installed public keys on the gateway and VM, and configured key-based authentication. We also worked with basic Linux commands and navigating the filesystem.

**Important commands:**
- `ssh` - Connect to another machine.
- `ssh-keygen` - Generate SSH keys.
- `ssh-copy-id` - Install a public SSH key.
- `ssh -J` - Connect through a jump host.
- `passwd --lock` - Lock password authentication for an account.
- `pwd`, `cd`, `ls` - Navigate directories.
- `mkdir`, `cp`, `mv`, `rm` - Manage files and directories.

**Look here if the exam asks about:**
SSH access, connecting through a gateway, SSH keys, file management, or basic Linux commands.

---

## Week 3-4 - Users, Groups and File Management

**Topics we covered:**
Managing Linux users, groups, file ownership, and permissions. These topics involved understanding which users can access files and how Linux handles ownership.

The exact homework requirements for these weeks were not available in the retrieved conversations.

**Important commands:**
- `useradd` - Create a user.
- `usermod` - Modify a user.
- `userdel` - Delete a user.
- `groupadd` - Create a group.
- `id` - Display user and group information.
- `getent` - Look up users and groups.
- `chown` - Change file ownership.
- `chgrp` - Change group ownership.
- `chmod` - Change permissions.
- `ls -l` - Inspect permissions and ownership.

**Look here if the exam asks about:**
Creating users, modifying group membership, file ownership, access permissions, or user management.

---

## Week 5 - File Permissions and Bash Scripting

**What we covered:**
We worked with Linux file permissions and Bash scripting. One homework-style task involved writing a wrapper around `chmod`, meaning a script that accepts input and uses it to modify permissions.

We also studied symbolic and numeric permissions, directory permissions, and different file types.

**Important commands and concepts:**
- `chmod` - Modify file permissions.
- `chown` - Change file ownership.
- `stat` - Inspect file metadata.
- `find` - Find files matching conditions.
- `test` / `[ ]` - Evaluate conditions.
- `if`, `elif`, `else` - Conditional execution.
- `for`, `while` - Loops.
- `read` - Read input.
- `$1`, `$2`, `$@` - Script arguments.
- `$?` - Previous command's exit status.

**Look here if the exam asks about:**
Writing Bash scripts, processing arguments, changing permissions, loops, conditions, or automating commands.

---

## Week 6 - Processes and Systemd

**Topics we covered:**
Managing running processes and Linux services. We studied how to inspect processes, control services, and understand systemd.

The exact homework requirements were not verified.

**Important commands:**
- `ps` - Display processes.
- `top` - Monitor processes.
- `kill` - Send a signal to a process.
- `pgrep` - Find processes.
- `systemctl status` - Inspect a service.
- `systemctl start` - Start a service.
- `systemctl stop` - Stop a service.
- `systemctl restart` - Restart a service.
- `systemctl enable` - Enable startup at boot.
- `systemctl daemon-reload` - Reload systemd unit definitions.
- `journalctl -u` - View service logs.

**Look here if the exam asks about:**
Processes, signals, services, daemons, systemd units, or services that fail to start.

---

## Week 7 - Logging and Log Management

**What we covered:**
We worked with Linux logging using `logger`, `journalctl`, and `rsyslog`.

In the practice session, we created a custom rsyslog configuration that redirected messages from the `local0` facility into a separate log file.

We also tested log messages with different priorities and inspected them using journalctl.

**Important commands:**
- `logger` - Generate log messages.
- `journalctl` - Read system logs.
- `journalctl -p err` - Show error messages.
- `journalctl -u SERVICE` - Show service logs.
- `journalctl --since` - Filter logs by time.
- `journalctl -t` - Filter by tag.
- `rsyslogd -N1` - Validate rsyslog configuration.
- `systemctl restart rsyslog` - Restart logging service.

**Important configuration:**
- `/etc/rsyslog.conf`
- `/etc/rsyslog.d/`
- `/var/log/`

**Look here if the exam asks about:**
Creating log messages, filtering logs, logging facilities, log priorities, or redirecting logs into files.

---

## Week 8 - Networking

**What we did:**
We inspected network interfaces, IP addresses, routing tables, and NetworkManager connections.

We used `nmcli` to inspect network profiles and `ip route` to understand how traffic is routed.

We also practiced using netcat to establish TCP connections and `ss` to inspect listening and established connections.

There was no separate VM homework that week.

**Important commands:**
- `ip addr` - Show IP addresses.
- `ip route` - Show routing table.
- `ip route get` - Check route to a destination.
- `nmcli dev show` - Show network device information.
- `nmcli con show` - Show network profiles.
- `ss -ltnp` - Show listening TCP ports.
- `ss -tnp` - Show TCP connections.
- `nc` / `ncat` - Create TCP connections.
- `dig` - Query DNS.
- `hostnamectl` - Inspect or modify hostname.

**Important configuration:**
- `/etc/NetworkManager/system-connections/`
- `/etc/hosts`
- `/etc/resolv.conf`
- `/etc/nsswitch.conf`

**Look here if the exam asks about:**
IP addresses, routes, NetworkManager, DNS, listening ports, TCP connections, or network troubleshooting.

---

## Week 9 - SSH Configuration and Security

**What we were asked to do:**
Secure the SSH server on our course VM using the hardening techniques from the lecture.

We also had to create an SSH client configuration containing the username, identity file, authentication method, host key algorithm, jump host, and port.

The configuration files had to be saved in our GitLab repository.

We were specifically told not to change the SSH listening port or ListenAddress.

**Important commands:**
- `ssh` - Connect remotely.
- `ssh -J` - Connect through a jump host.
- `ssh-keygen` - Generate keys.
- `ssh -Q` - List supported algorithms.
- `sshd -t` - Validate SSH server configuration.
- `systemctl restart sshd` - Restart SSH server.
- `journalctl -u sshd` - Inspect SSH logs.

**Important configuration:**
- `/etc/ssh/sshd_config`
- `/etc/ssh/sshd_config.d/`
- `~/.ssh/config`
- `~/.ssh/authorized_keys`

**Look here if the exam asks about:**
SSH hardening, SSH client configuration, jump hosts, key authentication, or troubleshooting SSH connections.

---

## Week 10 - Firewalld and Port Forwarding

**What we were asked to do:**
Configure firewalld to control connections to TCP port 4242.

Connections from the gateway's IP address had to be silently dropped, while connections from other addresses in the specified subnet had to be rejected.

We needed to use rich rules with priorities so that the gateway-specific rule took precedence.

We also had to run a persistent TCP listener on port 8080 and forward incoming connections from port 80 to port 8080.

There must not be a separate listener on port 80.

**Important commands:**
- `firewall-cmd --list-all` - Show firewall configuration.
- `firewall-cmd --list-rich-rules` - Show rich rules.
- `firewall-cmd --add-rich-rule` - Add a rich rule.
- `firewall-cmd --add-forward-port` - Configure port forwarding.
- `firewall-cmd --permanent` - Modify persistent configuration.
- `firewall-cmd --reload` - Apply permanent rules.
- `ss -ltnp` - Check listening ports.
- `ncat` - Test TCP connections.

**Important concepts:**
- DROP vs REJECT
- Rich rule priorities
- Port forwarding
- Persistent firewall configuration
- TCP listeners

**Look here if the exam asks about:**
Firewall rules, blocking IP addresses, allowing ports, port forwarding, NAT, or firewalld troubleshooting.

---

## Week 11 - Package Management and RPM

**What we did:**
We worked with RPM and DNF package management.

In the practice session, we investigated a damaged installation of `figlet` and needed to identify and repair the affected package.

We also investigated a missing dependency preventing an application from being installed.

For homework, we worked with an RPM package that installed a permissions-enforcement service and a systemd timer.

We inspected its configuration and verified that the timer was running.

**Important commands:**
- `dnf install` - Install packages.
- `dnf remove` - Remove packages.
- `dnf reinstall` - Reinstall packages.
- `dnf history` - View transactions.
- `dnf history undo` - Undo a transaction.
- `dnf repolist --all` - Show repositories.
- `rpm -q` - Query installed packages.
- `rpm -qf` - Find package owning a file.
- `rpm -V` - Verify installed package files.
- `rpm -Uvh` - Install or upgrade an RPM.
- `systemctl list-timers` - Inspect timers.

**Important configuration:**
- `/etc/yum.repos.d/`
- RPM package specifications
- systemd service and timer files

**Look here if the exam asks about:**
DNF, RPM, package dependencies, damaged packages, repositories, package verification, version locking, or systemd timers.

---

## Week 12 - SELinux

**What we were asked to do:**
Work with SELinux security contexts and policies.

We investigated an application that failed to start because of SELinux restrictions.

The application used a TCP listener on port 8123 and accessed configuration, log, and state files.

We examined service failures, SELinux contexts, and permissions.

We also worked with an Apache web directory where a particular file needed a different SELinux type to restrict access.

**Important commands:**
- `getenforce` - Show SELinux mode.
- `sestatus` - Show SELinux status.
- `ls -Z` - Display SELinux contexts.
- `ps -eZ` - Display process contexts.
- `semanage fcontext` - Manage file context rules.
- `restorecon` - Restore expected file contexts.
- `semanage port` - Manage SELinux port labels.
- `ausearch` - Search audit logs.
- `journalctl` - Inspect application failures.
- `systemctl status` - Check service status.

**Important concepts:**
- Enforcing, Permissive, Disabled
- SELinux types
- File contexts
- Process domains
- Port labeling
- AVC denials
- SELinux policy rules

**Look here if the exam asks about:**
Permission denied errors despite correct chmod permissions, SELinux contexts, blocked services, port restrictions, or Apache access problems.

---

## Week 13 - Storage, LVM and Swap

**What we were asked to do:**
Configure storage using an additional disk.

We worked with partitions, LVM, filesystems, persistent mounts, and swap.

We created a logical volume, formatted it with ext4, and mounted it persistently at `/mnt/ics0021-data`.

We also configured a swap partition and added its UUID to `/etc/fstab`.

We spent time troubleshooting UUIDs, swap activation, and persistent mounting.

**Important commands:**
- `lsblk -f` - Inspect disks and filesystems.
- `parted` - Manage partitions.
- `pvs` - Show physical volumes.
- `vgs` - Show volume groups.
- `lvs` - Show logical volumes.
- `pvcreate` - Create physical volume.
- `vgcreate` - Create volume group.
- `lvcreate` - Create logical volume.
- `mkfs.ext4` - Create ext4 filesystem.
- `blkid` - Display filesystem UUIDs.
- `mount` - Mount filesystem.
- `umount` - Unmount filesystem.
- `mount -a` - Mount entries from fstab.
- `findmnt --verify` - Verify fstab.
- `mkswap` - Initialize swap.
- `swapon` - Activate swap.
- `swapoff` - Disable swap.
- `swapon --show` - Inspect swap.
- `free -h` - Show memory and swap.

**Important configuration:**
- `/etc/fstab`
- `/etc/crypttab`
- `/dev/mapper/`
- `/dev/disk/by-uuid/`

**Look here if the exam asks about:**
Disks, partitions, LVM, logical volumes, filesystem creation, mounting, UUIDs, swap, or persistent storage.

---

## Week 14 - Boot Process and Initramfs

**What we were asked to do:**
Disable IPv6 at boot by adding a kernel argument.

The change had to survive reboot, and we needed to verify that IPv6 was disabled.

We also had to unpack the initramfs image for the running kernel into a directory and inspect its filesystem structure.

In practice, we studied GRUB configuration, kernel arguments, and emergency boot troubleshooting.

**Important commands:**
- `grubby` - Modify kernel boot arguments.
- `grubby --info=ALL` - Inspect boot entries.
- `cat /proc/cmdline` - Show active kernel arguments.
- `uname -r` - Show running kernel version.
- `ip -6 addr` - Show IPv6 addresses.
- `lsinitrd` - Inspect initramfs.
- `lsinitrd --unpack` - Unpack initramfs.
- `find` - Inspect extracted files.
- `reboot` - Restart the system.

**Important configuration:**
- `/boot/`
- `/boot/grub2/grub.cfg`
- `/boot/loader/entries/`
- `/proc/cmdline`
- `/sys/module/ipv6/parameters/disable`

**Look here if the exam asks about:**
GRUB, kernel arguments, disabling features at boot, initramfs, boot troubleshooting, or emergency mode.

---

# Quick Search Index

## Bash and Automation
- Bash scripts → Week 5
- Script arguments → Week 5
- Loops and conditions → Week 5
- File permissions automation → Week 5
- Scheduled tasks / systemd timers → Week 11

## Users and Permissions
- User creation → Weeks 3-4
- Group management → Weeks 3-4
- chmod → Week 5
- chown → Weeks 3-5
- Permission denied → Weeks 5 and 12

## Services and Processes
- Process management → Week 6
- systemctl → Week 6
- Service troubleshooting → Weeks 6 and 12
- systemd timers → Week 11
- Journal logs → Week 7

## Networking and Security
- IP addresses → Week 8
- Routing → Week 8
- DNS → Week 8
- NetworkManager → Week 8
- TCP listeners → Weeks 8 and 10
- SSH → Weeks 1-2 and 9
- Firewalld → Week 10
- Port forwarding → Week 10
- SELinux → Week 12

## Software Management
- DNF → Week 11
- RPM → Week 11
- Repositories → Week 11
- Dependencies → Week 11
- Package verification → Week 11
- Package version locking → Week 11

## Storage and Boot
- Partitions → Week 13
- LVM → Week 13
- Filesystems → Week 13
- Mounting → Week 13
- /etc/fstab → Week 13
- Swap → Week 13
- GRUB → Week 14
- Kernel arguments → Week 14
- Initramfs → Week 14

---

# General Troubleshooting

If something doesn't work, remember:

1. Inspect the current state.
2. Read the relevant configuration.
3. Check logs and error messages.
4. Find the correct documentation.
5. Make the necessary change.
6. Verify that it works.
7. Check whether the change survives reboot if required.

Useful commands:

- `man COMMAND`
- `COMMAND --help`
- `systemctl status SERVICE`
- `journalctl -u SERVICE`
- `journalctl -xe`
- `ss -ltnp`
- `ls -lZ`
- `findmnt --verify`
- `dnf repolist --all`

# Linux Administration - Homework Contents (Weeks 1–14)

> [!TIP]
> Use Ctrl+F to search for a topic during the exam, then open that week's detailed homework notes.

## Week 1 - Linux Basics
**Homework:** Exact assignment not provided.
**Topics:** Basic Linux commands, navigating directories, creating and managing files.

## Week 2 - SSH and Linux Basics
**Homework:** Exact assignment not provided.
**Topics:** SSH connections, SSH keys, gateway access, and basic Linux configuration.

## Week 3 - Suspicious User Investigation
**Homework:** Find a suspicious user account by examining users, groups, login information, home directories, and login shells. Record the account's name, UID, home directory, and evidence explaining why it is suspicious. Remove the account, its home directory, and private group without affecting unrelated accounts. Document the commands and verify removal.
**Topics:** `/etc/passwd`, `/etc/group`, `getent`, `id`, `last`, `userdel`, `groupdel`, user accounts, UIDs, login shells, and home directories.

## Week 4 - Find, Ownership, Permissions and ACLs
**Homework:** Find five suspicious files matching specific conditions using `find`. Save their paths and the commands used. Change the ownership and permissions of three files according to requirements. Configure named-user ACL permissions on three additional files. Save the ownership and ACL commands in executable Bash scripts.
**Topics:** `find`, file types, file sizes, ownership, `chown`, `chmod`, numeric permissions, `setfacl`, `getfacl`, ACL masks, and Bash scripts.

## Week 5 - Bash Scripting and Anacron
**Homework:** Complete two easy and one medium HackerRank Bash array exercises. Write a Bash script that reads filenames and octal permissions from a file and applies them to files in a specified directory. Handle missing arguments and files correctly. Configure Anacron to run the script daily.
**Topics:** Bash arrays, scripting, arguments, loops, `read`, conditions, exit codes, `chmod`, error handling, `/etc/anacrontab`, and scheduled jobs.

## Week 6 - Process Investigation
**Homework:** Investigate `process-lab.service` without stopping it. Find its PID, process state, two file descriptors, resource usage across two samples, I/O statistics, current working directory, and executable path. Record commands and relevant outputs.
**Topics:** `systemctl`, `ps`, `/proc/PID/`, process states, file descriptors, CPU, memory, I/O statistics, `readlink`, and process monitoring.

## Week 7 - NTP and Log Rotation
**Homework:** Repair the VM's NTP configuration using `0.pool.ntp.org`. Ensure chronyd is running, enabled, and synchronized. Configure firewalld log rotation to run daily, retain seven compressed rotations, handle missing or empty logs, and email rotated logs.
**Topics:** `chronyd`, `chronyc`, NTP, systemd, `/etc/chrony.conf`, `logrotate`, `/etc/logrotate.d/`, compression, and log management.

## Week 8 - Networking
**Homework:** No separate VM homework.
**Topics:** IP addresses, routing, NetworkManager, `nmcli`, `ip`, DNS, `ss`, TCP connections, sockets, and netcat.

## Week 9 - Archiving, Compression and File Transfers
**Homework:** Extract `kaev.zip` and create a complete uncompressed `kaev.tar` and compressed `kaev.tar.gz`. Benchmark six transfers using `time`: copying all three archives with `cp` and transferring all three with `rsync`. Record the timings and compare file transfer methods.
**Topics:** `unzip`, `tar`, `gzip`, `cp`, `rsync`, `time`, compression, archives, file transfers, and filesystem boundaries.

## Week 10 - Firewalld and Panic Mode
**Homework:** Configure firewalld to silently DROP connections from the gateway to port 4242 and REJECT connections from the remaining subnet. Use rich-rule priorities. Run a persistent listener on port 8080 and forward port 80 to it. Write a Bash script that monitors SSH login failures and temporarily activates firewalld panic mode before disabling it.
**Topics:** `firewall-cmd`, rich rules, priorities, DROP, REJECT, port forwarding, TCP listeners, `journalctl`, Bash scripting, and panic mode.

## Week 11 - RPM Packaging and Systemd Timers
**Homework:** Build a Rocky Linux 9-compatible noarch RPM containing the Week 5 permissions script, a configuration file, a systemd service, and a timer. The service must apply configured file permissions, and the timer must run it every minute. Include dependencies, correct file permissions, and RPM configuration metadata.
**Topics:** RPM packaging, `.spec` files, `rpmbuild`, `%files`, `%config(noreplace)`, dependencies, systemd services, timers, `AccuracySec`, and RPM scriptlets.

## Week 12 - SELinux Policy Modules
**Homework:** Fix `ics0021-selinux-app.service` while keeping SELinux enforcing. The application must read its configuration, write request logs, update its state file, and communicate over TCP port 8123. Create a separate SELinux policy module that references existing types and grants the required permissions. Changes must survive `restorecon` and service restarts.
**Topics:** SELinux, AVC denials, `ausearch`, `semodule`, `audit2allow`, policy modules, `.te` files, file contexts, process domains, port types, `restorecon`, and SELinux enforcing mode.

## Week 13 - Storage, LVM and Swap
**Homework:** Partition `/dev/vdb`, create an LVM logical volume using the partition, format it with ext4, and mount it persistently at `/mnt/ics0021-data`. Create a separate 1 GiB swap partition and configure it to activate persistently. Verify the storage configuration.
**Topics:** `parted`, `lsblk`, `pvcreate`, `vgcreate`, `lvcreate`, `mkfs.ext4`, `mount`, `blkid`, `/etc/fstab`, `mkswap`, `swapon`, UUIDs, and LVM.

## Week 14 - Boot Process and Initramfs
**Homework:** Disable IPv6 using a persistent kernel boot argument and verify the change after reboot. Unpack the running kernel's initramfs into `14/initramfs-unpacked/` and inspect its contents.
**Topics:** GRUB, `grubby`, kernel arguments, `/proc/cmdline`, `uname`, `lsinitrd`, initramfs, boot configuration, and reboot verification.

---

# Quick Search Index

- **Users / groups / suspicious accounts** → Week 3
- **find / ownership / chmod / ACLs** → Week 4
- **Bash scripts / arrays / anacron** → Week 5
- **Processes / PID / CPU / memory / I/O** → Week 6
- **NTP / chronyd / logrotate** → Week 7
- **IP / routing / DNS / NetworkManager** → Week 8
- **tar / gzip / zip / rsync / cp / time** → Week 9
- **Firewall / DROP / REJECT / ports / panic mode** → Week 10
- **RPM / spec files / systemd timers / packaging** → Week 11
- **SELinux / policy modules / AVC / contexts** → Week 12
- **Partitions / LVM / swap / fstab / mounting** → Week 13
- **GRUB / kernel arguments / initramfs / boot** → Week 14
