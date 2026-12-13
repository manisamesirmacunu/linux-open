## What this week's material wants you to understand

This week's material explains how a Linux system moves from power-on to a usable login prompt.

You need to understand:

1. What firmware does when a machine starts.

2. The difference between UEFI and legacy BIOS booting.

3. What POST is.

4. What the EFI System Partition is.

5. What Secure Boot and `shim` do.

6. How GRUB2 is loaded.

7. How GRUB selects and loads a Linux kernel.

8. What `vmlinuz` is.

9. What an initramfs is and why Linux needs it.

10. How the real root filesystem is found and mounted.

11. How control passes from the initramfs to the real system.

12. Why systemd becomes process ID 1.

13. What systemd targets are.

14. How to inspect and change the default target.

15. How to rebuild an initramfs with `dracut` on Rocky Linux.

16. How to inspect initramfs contents with `lsinitrd`.

17. How to analyze boot time with `systemd-analyze`.

18. How to inspect boot logs with `journalctl`.

19. How to inspect GRUB boot entries and kernel command-line options.

20. How to determine whether a system booted through UEFI or legacy BIOS.

21. Why `efibootmgr` does not work on the legacy-BIOS course VM.

22. What automated RHEL installation with Kickstart can configure.

---

# Important course VM distinction

The lecture primarily explains a typical UEFI boot process.

The course VMs use:

```text

SeaBIOS

```

and boot in:

```text

legacy BIOS mode

```

Therefore, your VM does not follow the exact EFI sequence involving:

```text

EFI System Partition

shimx64.efi

grubx64.efi

UEFI NVRAM boot entries

```

The later parts of the process are still relevant:

```text

GRUB

  |

  v

Linux kernel and initramfs

  |

  v

Early userspace

  |

  v

Real root filesystem

  |

  v

systemd

  |

  v

default.target

```

Commands that specifically require UEFI firmware may fail on the course VM. That is expected.

---

# 1. High-level boot sequence

A typical UEFI RHEL-style boot can be summarized as:

```text

1. Machine powers on

2. CPU starts executing firmware

3. Firmware performs POST

4. UEFI chooses a boot entry

5. UEFI locates the EFI System Partition

6. UEFI loads shim

7. shim validates and loads GRUB

8. GRUB reads configuration

9. GRUB loads the kernel and initramfs

10. Kernel initializes

11. Kernel extracts the initramfs

12. Early userspace locates the real root filesystem

13. Real root is mounted at /sysroot

14. Root filesystem is switched

15. Real systemd starts as PID 1

16. systemd activates default.target and its dependencies

17. Login services become available

```

On a legacy BIOS system, the firmware-to-GRUB steps differ, but GRUB still loads the kernel and initramfs.

---

# 2. Power-on and firmware

## Machine powers on

When the machine receives power, the processor begins executing instructions from a predefined location.

These first instructions belong to the system firmware.

Firmware is software stored in nonvolatile memory on the motherboard or supplied by the virtualization platform.

Examples include:

```text

UEFI firmware

Legacy BIOS

SeaBIOS

OVMF

```

---

## CPU fetch-execute cycle

When one piece of software passes control to another, the CPU begins fetching and executing instructions belonging to the next program.

For example:

```text

Firmware -> bootloader

Bootloader -> kernel

Kernel -> initramfs /init

Initramfs -> real /sbin/init

```

Passing control does not mean physically transferring anything special. It means execution continues at the next program's entry point.

---

# 3. POST

POST means:

```text

Power-On Self Test

```

During POST, firmware performs initial hardware checks and initialization.

This can include:

- Processor initialization.

- Memory detection.

- Storage-controller detection.

- Keyboard or console initialization.

- Basic device enumeration.

- Firmware-level error checks.

If critical hardware cannot be initialized, booting may stop before the bootloader is reached.

---

# 4. Firmware boot selection

Firmware determines which boot option to use.

Possible options may include:

- A local disk.

- An EFI executable.

- Network boot.

- Removable media.

- An optical drive.

- A virtual ISO.

- Another configured boot entry.

The selected entry depends on firmware configuration and boot priority.

On UEFI systems, boot entries can be stored in firmware NVRAM.

On legacy BIOS systems, firmware normally selects a boot disk and executes boot code associated with that disk.

---

# 5. EFI System Partition

The EFI System Partition is commonly abbreviated as:

```text

ESP

```

It is a FAT-formatted partition containing EFI executables used during UEFI boot.

Linux commonly mounts it at:

```text

/boot/efi

```

A typical RHEL-family ESP may contain paths such as:

```text

/boot/efi/EFI/redhat/shimx64.efi

/boot/efi/EFI/redhat/grubx64.efi

/boot/efi/EFI/redhat/grub.cfg

```

These paths may differ depending on:

- Distribution.

- CPU architecture.

- Installed bootloader.

- Secure Boot configuration.

- Firmware boot mode.

The legacy-BIOS course VM may not have a mounted ESP.

---

# 6. Check whether `/boot/efi` is mounted

Run:

```bash

findmnt /boot/efi

```

## What the command is for

```text

findmnt

```

Displays mounted filesystem information.

```text

/boot/efi

```

Selects the expected EFI System Partition mount point.

## Result interpretation

If the system booted in UEFI mode and uses an ESP, the command may show a mounted filesystem.

If the command produces no output, `/boot/efi` is not currently a mount point.

That alone does not provide every detail about the bootloader, so also inspect `/sys/firmware/efi`.

---

# 7. Determine whether the system booted with UEFI

Run:

```bash

test -d /sys/firmware/efi &&

    echo "Booted in UEFI mode" ||

    echo "Booted in legacy BIOS mode"

```

## What the command does

```text

test -d /sys/firmware/efi

```

Checks whether `/sys/firmware/efi` exists as a directory.

```text

&&

```

Runs the next command if the test succeeded.

```text

||

```

Runs the following command if the test failed.

## Expected result on the course VM

```text

Booted in legacy BIOS mode

```

Because the course VM uses SeaBIOS, `/sys/firmware/efi` should normally not exist.

---

## Simpler inspection

Run:

```bash

ls /sys/firmware/efi

```

## What the command does

This attempts to list the kernel's EFI firmware information directory.

## Expected result on the course VM

An error similar to:

```text

ls: cannot access '/sys/firmware/efi': No such file or directory

```

This indicates that the currently running kernel was not booted through UEFI.

---

# 8. Secure Boot and `shim`

## What is Secure Boot?

Secure Boot is a UEFI security mechanism that validates boot components before executing them.

The aim is to prevent untrusted or modified boot software from being executed during the trusted boot path.

A simplified trust chain can look like:

```text

Firmware trusts a signing key

        |

        v

Firmware validates shim

        |

        v

shim validates GRUB

        |

        v

GRUB validates the kernel

        |

        v

Kernel enforces relevant signature policies

```

The exact chain depends on system and distribution configuration.

---

## What is `shim`?

`shim` is a small first-stage EFI bootloader.

It is commonly used to bridge the firmware's Secure Boot trust store and a Linux distribution's bootloader and signing keys.

A typical path is:

```text

/boot/efi/EFI/redhat/shimx64.efi

```

`shim` can then hand control to:

```text

/boot/efi/EFI/redhat/grubx64.efi

```

A system without Secure Boot may use a different path or may load GRUB directly.

Legacy BIOS systems do not follow this EFI `shim` sequence.

---

# 9. GRUB2

GRUB means:

```text

GRand Unified Bootloader

```

GRUB2 is the bootloader used on many Linux systems.

Its responsibilities include:

- Presenting a boot menu.

- Selecting a boot entry.

- Loading the kernel.

- Loading the initramfs.

- Supplying kernel command-line options.

- Passing control to the kernel.

---

# 10. GRUB configuration locations

On a RHEL-family UEFI system, this file may be present:

```text

/boot/efi/EFI/redhat/grub.cfg

```

It may redirect GRUB to its primary configuration.

The main generated GRUB configuration is commonly:

```text

/boot/grub2/grub.cfg

```

Do not manually edit generated `grub.cfg` files unless the documentation for the exact task tells you to do so.

Persistent administrator defaults commonly live in:

```text

/etc/default/grub

```

Boot Loader Specification entry files commonly live in:

```text

/boot/loader/entries/

```

---

# 11. Inspect boot-related directories

Run:

```bash

ls -lh /boot

```

## What the command is for

This displays boot-related files and their sizes.

You may see:

- Kernel files.

- Initramfs files.

- GRUB directories.

- Loader entries.

- Symbol maps.

- Kernel configuration files.

---

## Inspect the GRUB directory

Run:

```bash

sudo ls -l /boot/grub2

```

## What the command does

This lists GRUB2 files, which may include:

```text

grub.cfg

grubenv

```

---

## Inspect the generated GRUB configuration

Run:

```bash

sudo less /boot/grub2/grub.cfg

```

## What the command is for

This opens the generated configuration in a read-only pager.

## Useful controls

```text

Space

```

Move down one page.

```text

b

```

Move back one page.

```text

/menuentry

```

Search for `menuentry`.

```text

n

```

Move to the next match.

```text

q

```

Quit.

## Important

Do not edit this generated file directly during ordinary configuration.

---

# 12. Inspect GRUB defaults

Run:

```bash

cat /etc/default/grub

```

## What the command is for

This displays administrator-configurable GRUB variables.

Possible settings include:

```text

GRUB_TIMEOUT

GRUB_DEFAULT

GRUB_CMDLINE_LINUX

GRUB_DISABLE_RECOVERY

```

The exact file depends on the system configuration.

---

## Meaning of common variables

### `GRUB_TIMEOUT`

Controls how long the GRUB menu waits before automatically selecting an entry.

### `GRUB_DEFAULT`

Controls the default menu entry.

### `GRUB_CMDLINE_LINUX`

Provides kernel command-line options included in generated entries.

## Important

On modern RHEL-family systems using Boot Loader Specification entries, kernel arguments are often managed with `grubby`.

Do not assume editing `/etc/default/grub` alone immediately updates all existing entries.

---

# 13. Inspect Boot Loader Specification entries

Run:

```bash

sudo ls -l /boot/loader/entries/

```

## What the command is for

This lists boot-entry configuration files.

Each file can represent an installed kernel entry.

---

## Read every entry

Run:

```bash

sudo grep -H -E '^(title|version|linux|initrd|options)' \

    /boot/loader/entries/*.conf

```

## What the command does

```text

grep

```

Searches text.

```text

-H

```

Shows the filename for every match.

```text

-E

```

Uses an extended regular expression.

The search displays fields such as:

```text

title

version

linux

initrd

options

```

---

# 14. Inspect boot entries with `grubby`

Run:

```bash

sudo grubby --info=ALL

```

## What the command is for

`grubby` displays information about all known kernel boot entries.

The output may include:

- Entry index.

- Kernel path.

- Kernel arguments.

- Root device.

- Initramfs path.

- Entry title.

- Entry identifier.

## Command breakdown

```text

grubby

```

Manages and queries bootloader entries on RHEL-family systems.

```text

--info=ALL

```

Displays all entries.

---

## Inspect the default kernel

Run:

```bash

sudo grubby --default-kernel

```

## What the command does

This displays the kernel image selected as the default.

---

## Inspect the default entry's index

Run:

```bash

sudo grubby --default-index

```

## What the command does

This prints the numerical index of the default boot entry.

---

# 15. Kernel and `vmlinuz`

## What is `vmlinuz`?

A file named with the pattern:

```text

vmlinuz-KERNEL_VERSION

```

is a compressed Linux kernel image.

GRUB loads the selected kernel into memory.

The kernel then:

- Decompresses and initializes itself.

- Initializes architecture-specific facilities.

- Sets up memory management.

- Initializes built-in drivers.

- Processes kernel command-line arguments.

- Uses the initramfs to reach the real root filesystem when needed.

---

## Display the running kernel version

Run:

```bash

uname -r

```

## What the command is for

```text

uname

```

Displays system information.

```text

-r

```

Displays the kernel release.

---

## Match the running kernel to its file

Run:

```bash

ls -lh "/boot/vmlinuz-$(uname -r)"

```

## What the command does

```text

$(uname -r)

```

Runs `uname -r` and substitutes the running kernel version into the path.

The result identifies the kernel image corresponding to the running kernel.

---

## List all installed kernel images

Run:

```bash

ls -lh /boot/vmlinuz-*

```

## What the command is for

This lists kernel images available under `/boot`.

Several kernel versions may be installed at the same time.

Keeping an older working kernel can provide a recovery option if a new kernel fails.

---

# 16. Initramfs

## What is an initramfs?

An initramfs is a compressed archive that the kernel extracts into a temporary memory-backed root filesystem during early boot.

It can contain:

- Early userspace tools.

- Storage drivers.

- Filesystem drivers.

- LVM support.

- LUKS support.

- RAID support.

- Multipath support.

- Device discovery rules.

- systemd units.

- Scripts needed to locate and mount the real root filesystem.

---

## Why is initramfs needed?

The real root filesystem may depend on technology that the kernel cannot access using only its built-in drivers.

For example, the root filesystem may be inside:

```text

LVM

LUKS

RAID

Multipath

A filesystem driver built as a module

A storage-controller driver built as a module

```

Those drivers and tools must be available before the real root filesystem can be mounted.

The initramfs supplies that early environment.

---

# 17. Inspect initramfs files

Run:

```bash

ls -lh /boot/initramfs-*

```

## What the command is for

This lists initramfs images and their sizes.

A typical filename looks like:

```text

/boot/initramfs-KERNEL_VERSION.img

```

There may also be rescue images.

---

## Inspect the current kernel's initramfs

Run:

```bash

lsinitrd "/boot/initramfs-$(uname -r).img"

```

## What the command does

```text

lsinitrd

```

Displays information about a dracut-generated initramfs.

It can show:

- Included modules.

- Included files.

- Configuration.

- Kernel modules.

- Early userspace components.

The output can be very long.

---

## View the first part only

Run:

```bash

lsinitrd "/boot/initramfs-$(uname -r).img" | head -n 50

```

## What the command does

```text

head -n 50

```

Shows the first 50 lines.

---

## Search the initramfs for a component

Example:

```bash

lsinitrd "/boot/initramfs-$(uname -r).img" | grep -i lvm

```

## What the command does

This searches the initramfs listing for entries containing `lvm`.

Other useful search terms can include:

```text

crypt

multipath

xfs

ext4

```

Use search results as indicators, not as the only proof of complete boot support.

---

# 18. `/init` in the temporary root

After the kernel extracts the initramfs, it executes the initramfs's initial program.

This program is conceptually:

```text

/init

```

In a systemd-based initramfs, early userspace can use systemd to start initrd-related targets and units.

Early userspace is responsible for making the real root filesystem available.

---

# 19. Mounting the real root at `/sysroot`

The initramfs locates and mounts the real root filesystem.

During early boot, the real root may be mounted under:

```text

/sysroot

```

The early userspace environment can then prepare to replace the temporary root with the real root.

---

# 20. `switch_root`, `pivot_root`, and `chroot`

## `switch_root`

`switch_root` changes from the temporary initramfs root to the real root filesystem and discards the old temporary root environment.

It is suited to transferring from initramfs into the installed operating system.

---

## `pivot_root`

`pivot_root` changes the root mount while preserving access to the former root at another mount location.

Its use involves mount-tree requirements and is more general than the normal administrative `chroot` use case.

---

## `chroot`

`chroot` changes the apparent root directory for a process and its descendants.

Unlike `switch_root`, it does not replace the machine's global boot root or destroy the previous root environment.

Administrators often use it for repair work.

---

## General `chroot` command

```bash

sudo chroot /MOUNTED/ROOT

```

## What the command does

This starts a command or shell with the selected directory treated as `/`.

## Important

A useful recovery chroot often requires mounting:

- The real root filesystem.

- `/boot`, if separate.

- `/boot/efi`, if applicable.

- `/dev`.

- `/proc`.

- `/sys`.

- `/run`.

Do not run a generic recovery procedure without checking the actual storage layout.

---

# 21. Real init and PID 1

After switching to the real root filesystem, the system starts the real init program.

On a modern Rocky Linux system:

```text

/sbin/init

```

is normally a symbolic link to:

```text

/usr/lib/systemd/systemd

```

---

## Inspect `/sbin/init`

Run:

```bash

ls -l /sbin/init

```

## What the command does

This displays the symbolic link and its target.

---

## Resolve the final target

Run:

```bash

readlink -f /sbin/init

```

## What the command does

```text

readlink

```

Reads a symbolic link.

```text

-f

```

Follows the complete link chain and prints the final canonical path.

Expected output on a systemd-based Rocky Linux system:

```text

/usr/lib/systemd/systemd

```

---

## Inspect process ID 1

Run:

```bash

ps -p 1 -o pid,comm,args

```

## What the command does

```text

ps

```

Displays process information.

```text

-p 1

```

Selects process ID 1.

```text

-o pid,comm,args

```

Displays the process ID, command name, and full command arguments.

The command should identify systemd.

---

# 22. Systemd targets

## What is a target?

A systemd target is a unit used to group and synchronize other units.

Targets replace many uses of traditional SysV runlevels.

Examples include:

```text

multi-user.target

graphical.target

rescue.target

emergency.target

default.target

getty.target

```

---

## `default.target`

`default.target` identifies the target systemd starts toward during a normal boot.

It is often a symbolic link to:

```text

multi-user.target

```

or:

```text

graphical.target

```

---

# 23. Inspect `default.target`

Run:

```bash

systemctl status default.target

```

## What the command is for

This displays the status of `default.target`.

It may show whether the target is:

- Loaded.

- Active.

- A symbolic alias.

- Reached during boot.

---

## Inspect its link

Run:

```bash

ls -l /etc/systemd/system/default.target

```

## What the command does

This shows which target the default target points to.

Possible results include:

```text

/usr/lib/systemd/system/multi-user.target

```

or:

```text

/usr/lib/systemd/system/graphical.target

```

---

# 24. Display the configured default target

Run:

```bash

systemctl get-default

```

## What the command is for

This prints the target used for normal boots.

Possible output:

```text

multi-user.target

```

or:

```text

graphical.target

```

---

# 25. Change the default target

Run:

```bash

sudo systemctl set-default graphical.target

```

## What the command does

```text

systemctl set-default

```

Changes the persistent target selected for future normal boots.

```text

graphical.target

```

Requests the graphical target.

The command normally updates the `default.target` symbolic link.

## Important

This does not guarantee that a graphical desktop is installed.

If the graphical packages are absent, selecting `graphical.target` does not create a desktop environment.

---

## Set a text-based default

Run:

```bash

sudo systemctl set-default multi-user.target

```

## What the command does

This configures future normal boots to use the non-graphical multi-user target.

---

## Verify the change

Run:

```bash

systemctl get-default

```

---

# 26. Switch target immediately

Changing the default target affects future boots.

To request a target immediately, use:

```bash

sudo systemctl isolate multi-user.target

```

or:

```bash

sudo systemctl isolate graphical.target

```

## What `isolate` does

`isolate` starts the selected target and stops units that are not required by that target.

## Warning

This can:

- Stop the graphical session.

- Terminate services.

- Disconnect users.

- Affect remote access.

Do not use it casually on a remote course VM.

Use `set-default` when you only intend to change the next boot's default.

---

# 27. List target dependencies

Run:

```bash

systemctl list-dependencies default.target

```

## What the command is for

This displays units pulled in through `default.target` dependencies.

The output is presented as a tree.

---

## Show all dependency directions

Run:

```bash

systemctl list-dependencies --all default.target

```

## What the command does

```text

--all

```

Includes additional units that may otherwise be omitted.

---

## Reverse dependencies

Run:

```bash

systemctl list-dependencies --reverse default.target

```

## What the command does

```text

--reverse

```

Shows units that depend on the target rather than units the target depends upon.

---

# 28. `getty.target`

`getty.target` groups local text-login services.

A getty service normally provides a login prompt on a terminal.

Examples include:

```text

getty@tty1.service

serial-getty@ttyS0.service

```

---

## Inspect the target

Run:

```bash

systemctl status getty.target

```

---

## List dependencies

Run:

```bash

systemctl list-dependencies getty.target

```

---

## Inspect a local terminal service

Run:

```bash

systemctl status getty@tty1.service

```

The unit may be inactive in environments that primarily use serial or remote access.

---

# 29. Rebuild initramfs on Rocky Linux

## Native Rocky/RHEL command

Run:

```bash

sudo dracut --force

```

## What the command is for

`dracut` creates initramfs images.

```text

--force

```

Allows the existing initramfs image to be replaced.

Without an explicit output file or kernel version, the command normally works with the current kernel's expected image.

## When rebuilding may be necessary

Examples include:

- Adding an early boot storage driver.

- Changing LUKS root configuration.

- Changing LVM root requirements.

- Changing RAID or multipath configuration.

- Adding dracut modules.

- Repairing a damaged initramfs.

## Warning

A broken initramfs can prevent the machine from finding its root filesystem.

Do not rebuild it casually without understanding the change.

---

# 30. Rebuild a specific kernel's initramfs

Run:

```bash

sudo dracut --force \

    "/boot/initramfs-$(uname -r).img" \

    "$(uname -r)"

```

## What the command does

The first substituted command provides the current kernel's initramfs path.

The second provides the kernel version.

This explicitly rebuilds the initramfs for the currently running kernel.

---

## Verify the file afterward

Run:

```bash

ls -lh "/boot/initramfs-$(uname -r).img"

```

---

# 31. `update-initramfs`

The command:

```bash

sudo update-initramfs -u

```

is common on Debian and Ubuntu systems.

## Command meaning

```text

update-initramfs

```

Maintains initramfs images on Debian-family systems.

```text

-u

```

Updates an existing initramfs.

## Rocky Linux note

On Rocky Linux and other RHEL-family systems, use:

```bash

sudo dracut --force

```

The `update-initramfs` command may not be installed because it belongs to a different distribution family.

Do not install a Debian-specific tool merely to replace Rocky Linux's native dracut workflow.

---

# 32. Kernel package upgrades

When the kernel is installed or upgraded through the package manager, package scripts normally create the corresponding initramfs and boot entry.

You should still verify:

```bash

ls -lh /boot/vmlinuz-*

ls -lh /boot/initramfs-*

sudo grubby --info=ALL

```

before removing older kernels or performing bootloader maintenance.

---

# 33. Analyze boot time

## Display overall boot timing

Run:

```bash

systemd-analyze time

```

## What the command is for

This reports time spent in major boot phases.

The output can include:

```text

kernel

initrd

userspace

```

and the time when the target was reached.

## Important

On virtual machines, firmware timing may not appear in the same way as on physical UEFI systems.

---

## Show the critical chain

Run:

```bash

systemd-analyze critical-chain

```

## What the command is for

This displays the time-critical chain of units leading to the default boot target.

It helps identify units that delayed units depending on them.

## Important interpretation

A unit's activation duration is not always the same as the amount by which it delayed the entire boot.

Boot is parallelized.

The critical chain is more useful than simply looking for the longest single service.

---

## Analyze a specific unit

Run:

```bash

systemd-analyze critical-chain UNIT_NAME

```

Example:

```bash

systemd-analyze critical-chain sshd.service

```

This shows the ordering path leading to that unit.

---

## List units by activation time

Run:

```bash

systemd-analyze blame

```

## What the command does

This sorts units by the time they spent activating.

## Limitation

A slow unit in `blame` may have run in parallel and may not have delayed the overall boot.

Use it together with:

```bash

systemd-analyze critical-chain

```

---

## Verify systemd units

Run:

```bash

systemd-analyze verify /PATH/TO/UNIT

```

## What the command does

This checks a unit file for syntax and structural issues.

This is useful before installing a custom unit.

---

# 34. Inspect boot logs

## Current boot

Run:

```bash

sudo journalctl -b

```

## What the command is for

```text

journalctl

```

Reads the systemd journal.

```text

-b

```

Selects the current boot.

Use:

```text

q

```

to exit the pager.

---

## Previous boot

Run:

```bash

sudo journalctl -b -1

```

## What the command does

```text

-1

```

Selects the previous boot.

This works only if logs from the previous boot are available.

---

## List recorded boots

Run:

```bash

journalctl --list-boots

```

## What the command is for

This displays boots known to the journal.

The output can include:

- Boot index.

- Boot ID.

- First timestamp.

- Last timestamp.

---

## Show kernel messages for the current boot

Run:

```bash

sudo journalctl -k -b

```

## What the command does

```text

-k

```

Shows kernel messages.

```text

-b

```

Limits them to the selected boot.

This is useful for:

- Driver initialization.

- Storage discovery.

- Kernel warnings.

- Filesystem messages.

- Kernel command-line information.

---

## Show errors from the current boot

Run:

```bash

sudo journalctl -b -p err

```

## What the command does

```text

-p err

```

Filters messages by error priority and more severe levels.

## Important

Not every error-level message explains a user-visible boot problem.

Read the context around the message.

---

## Follow logs live

Run:

```bash

sudo journalctl -f

```

## What the command does

```text

-f

```

Follows new messages as they arrive.

Stop with:

```text

Ctrl+C

```

---

# 35. Inspect the running kernel command line

Run:

```bash

cat /proc/cmdline

```

## What the command is for

This displays the exact kernel command-line parameters used for the current boot.

The file is provided by the kernel through the `/proc` virtual filesystem.

---

# 36. Common kernel command-line parameters

## `root=`

Specifies how the real root filesystem should be found.

It may use:

```text

UUID=

/dev/mapper/...

/dev/disk/by-...

```

Example structure:

```text

root=/dev/mapper/rocky-root

```

The exact value depends on the storage configuration.

---

## `ro`

Initially mounts the root filesystem read-only during early boot.

The system can later remount it read-write.

---

## `rw`

Requests a read-write root mount.

---

## `quiet`

Reduces boot messages displayed on the console.

---

## `rhgb`

Enables Red Hat graphical boot presentation when the relevant software is available.

---

## `console=`

Specifies a console used for kernel messages and potentially login services.

Examples can include:

```text

console=tty0

console=ttyS0,115200n8

```

### `console=tty0`

Uses the active virtual terminal console.

### `console=ttyS0,115200n8`

Uses the first serial port with:

```text

115200 baud

No parity

8 data bits

```

Serial console settings are especially important for:

- Virtual machines.

- Cloud systems.

- Headless servers.

- Remote hardware management.

- Boot troubleshooting.

More than one `console=` option can appear.

---

## `rd.*` parameters

Parameters beginning with:

```text

rd.

```

are often interpreted by early userspace and dracut.

They can control areas such as:

- LVM activation.

- LUKS.

- RAID.

- Multipath.

- Root-device discovery.

Do not remove an unfamiliar `rd.*` parameter from a system that requires it to find the root filesystem.

---

## `selinux=0`

Disables SELinux during boot.

This should not be used as a normal SELinux troubleshooting solution.

---

## `enforcing=0`

Starts SELinux in permissive mode for that boot.

Policy is loaded, but denials are not enforced.

---

# 37. Inspect unusual boot parameters

Display one parameter per line:

```bash

tr ' ' '\n' < /proc/cmdline

```

## What the command does

```text

tr

```

Translates characters.

```text

' '

```

Selects spaces.

```text

'\n'

```

Replaces each space with a newline.

```text

< /proc/cmdline

```

Uses the kernel command line as input.

This makes long command lines easier to inspect.

---

# 38. Modify kernel arguments with `grubby`

## Add a parameter to all boot entries

General form:

```bash

sudo grubby --update-kernel=ALL --args="PARAMETER"

```

Example:

```bash

sudo grubby --update-kernel=ALL --args="console=ttyS0,115200n8"

```

## What the command does

```text

--update-kernel=ALL

```

Updates all managed kernel entries.

```text

--args=

```

Adds the selected kernel argument.

## Warning

An incorrect kernel argument can affect every boot entry.

Inspect current entries and keep a recovery path before changing them.

---

## Remove a parameter from all entries

General form:

```bash

sudo grubby --update-kernel=ALL --remove-args="PARAMETER"

```

Example:

```bash

sudo grubby --update-kernel=ALL \

    --remove-args="console=ttyS0,115200n8"

```

## What the command does

This removes the matching command-line argument from managed entries.

---

## Verify changes

Run:

```bash

sudo grubby --info=ALL

```

The running kernel's `/proc/cmdline` does not change until the system boots using an updated entry.

---

# 39. Inspect EFI boot entries

Run:

```bash

sudo efibootmgr -v

```

## What the command is for

On a system booted through UEFI, `efibootmgr` reads and manages firmware boot entries.

```text

-v

```

Displays verbose entry information.

The output can include:

- Boot order.

- Boot entry numbers.

- Labels.

- Device paths.

- EFI executable paths.

---

## Expected result on the course VM

Because the VM uses SeaBIOS and legacy mode, the command may report that EFI variables are not supported.

That is expected.

Do not treat it as a broken package or bootloader.

---

## Check whether the command exists

Run:

```bash

command -v efibootmgr

```

If the command is absent and you are studying it on an actual UEFI system, the package can be installed with:

```bash

sudo dnf install efibootmgr

```

Installing the command does not make a legacy-BIOS machine into a UEFI-booted machine.

---

# 40. UEFI versus legacy BIOS comparison

## UEFI path

A simplified UEFI path is:

```text

Power on

  |

UEFI firmware

  |

UEFI NVRAM boot entry

  |

EFI System Partition

  |

shimx64.efi

  |

grubx64.efi

  |

GRUB configuration

  |

Kernel and initramfs

```

---

## Legacy BIOS path

A simplified legacy path is:

```text

Power on

  |

BIOS firmware

  |

Boot disk boot code

  |

GRUB bootloader stages

  |

GRUB configuration

  |

Kernel and initramfs

```

After GRUB loads the kernel and initramfs, much of the later boot process is shared.

---

# 41. Boot troubleshooting by stage

## Firmware cannot find a boot device

Investigate:

- Virtual-machine boot order.

- Disk attachment.

- Firmware configuration.

- Whether the disk is bootable.

- BIOS versus UEFI mismatch.

- EFI System Partition on UEFI systems.

---

## GRUB does not appear

Investigate:

- Bootloader installation.

- Boot disk selection.

- GRUB boot code.

- ESP contents on UEFI.

- Firmware boot entry.

- GRUB package integrity.

---

## GRUB appears but cannot load the kernel

Investigate:

- `/boot` availability.

- Kernel files.

- Boot-entry paths.

- GRUB configuration.

- Deleted or damaged kernel packages.

- Filesystem damage.

Useful commands from a rescue environment can include:

```bash

ls -lh /boot

sudo grubby --info=ALL

rpm -q kernel-core

```

---

## Kernel starts but cannot find root

This means the machine has progressed past firmware and GRUB into the kernel and early userspace stage.

Investigate:

- `root=` kernel parameter.

- Initramfs contents.

- Storage-controller drivers.

- LVM support.

- LUKS support.

- RAID support.

- Multipath support.

- Filesystem drivers.

- Device UUIDs.

- Broken `/etc/fstab` or `/etc/crypttab`.

- Missing dracut modules.

Useful commands include:

```bash

cat /proc/cmdline

lsinitrd "/boot/initramfs-$(uname -r).img"

lsblk -f

sudo blkid

sudo pvs

sudo vgs

sudo lvs

```

---

## Root mounts but the system enters emergency mode

Investigate:

- Invalid `/etc/fstab` entries.

- Required filesystems that are missing.

- Failed systemd mount units.

- Filesystem errors.

- Failed essential services.

- Incorrect permissions or labels.

- Dependency or ordering failures.

Useful commands:

```bash

systemctl --failed

journalctl -b -p err

sudo findmnt --verify --verbose

```

---

## Boot completes but is slow

Use:

```bash

systemd-analyze time

systemd-analyze critical-chain

systemd-analyze blame

journalctl -b

```

Focus on the critical ordering path, not only the longest isolated activation time.

---

# 42. Rescue and emergency targets

## Rescue target

`rescue.target` provides a limited single-user environment with more services and filesystems than emergency mode.

To switch immediately:

```bash

sudo systemctl isolate rescue.target

```

## Warning

This can stop services and disconnect sessions.

Do not run it casually over SSH.

---

## Emergency target

`emergency.target` provides a very minimal maintenance environment.

To switch immediately:

```bash

sudo systemctl isolate emergency.target

```

## Warning

This is disruptive and can leave only a minimal shell.

Use console access rather than relying on SSH.

---

## Temporary boot target through GRUB

At the GRUB menu, a kernel command line can be edited temporarily for one boot.

A systemd target can be requested with an argument such as:

```text

systemd.unit=rescue.target

```

or:

```text

systemd.unit=emergency.target

```

This affects only that boot unless the boot entry is persistently modified.

---

# 43. Default target versus current target

## Configured future default

```bash

systemctl get-default

```

This shows what a normal future boot aims to activate.

## Current active targets

```bash

systemctl list-units --type=target

```

This shows targets currently loaded and active.

Multiple targets can be active simultaneously.

A target is not simply a single mutually exclusive run mode.

---

# 44. Installing RHEL

## Boot ISO

A boot ISO is small and normally obtains installation packages from another source, often a network repository.

It is useful when:

- Network installation is available.

- A current package source is preferred.

- Minimal installation media is desired.

---

## Minimal ISO

A minimal installation image contains enough packages for a basic system installation.

The exact image naming and contents depend on the release.

---

## DVD ISO

A DVD ISO contains a larger package set and can support installation without downloading the main package payload from the network.

It uses more storage and takes longer to download.

---

# 45. Anaconda installer

Anaconda is the installer used by RHEL and related distributions.

It can configure:

- Installation source.

- Package selection.

- Storage.

- Partitioning.

- Filesystems.

- LVM.

- Encryption.

- Network.

- Users.

- Root account.

- Time zone.

- Locale.

- Bootloader.

- Security settings.

---

# 46. Kickstart

Kickstart is a configuration format used to automate installations performed by Anaconda.

A Kickstart file can define areas such as:

- Installation source.

- Package groups.

- Individual packages.

- Modules.

- Users.

- Root password configuration.

- Partitions.

- Filesystems.

- LVM.

- Encryption.

- Network devices.

- Hostname.

- Firewall.

- SELinux mode.

- Time zone.

- Keyboard layout.

- Locale.

- Logging destinations.

- Pre-installation scripts.

- Post-installation scripts.

Kickstart supports repeatable installation across multiple machines.

---

## Typical Kickstart sections

A Kickstart file can contain command-style configuration followed by sections such as:

```text

%packages

%pre

%post

```

### `%packages`

Defines packages and groups to install.

### `%pre`

Runs scripts before installation storage and package operations are completed.

### `%post`

Runs scripts after package installation, with behavior depending on supplied options and environment.

---

## Important Kickstart warning

A Kickstart file can automatically repartition disks.

Always review storage directives carefully before using it.

An incorrect automated partitioning command can erase the wrong disk without the same interactive safeguards as a manual installation.

---

# 47. Practical read-only inspection sequence

The following sequence inspects the current boot without modifying anything.

## Step 1: Determine boot mode

```bash

test -d /sys/firmware/efi &&

    echo "UEFI" ||

    echo "Legacy BIOS"

```

---

## Step 2: Inspect the running kernel

```bash

uname -r

cat /proc/cmdline

```

---

## Step 3: Inspect kernel and initramfs files

```bash

ls -lh /boot/vmlinuz-*

ls -lh /boot/initramfs-*

```

---

## Step 4: Inspect boot entries

```bash

sudo grubby --info=ALL

sudo ls -l /boot/loader/entries/

```

---

## Step 5: Inspect the active init system

```bash

ps -p 1 -o pid,comm,args

readlink -f /sbin/init

```

---

## Step 6: Inspect the target configuration

```bash

systemctl get-default

systemctl status default.target

systemctl list-dependencies default.target

```

---

## Step 7: Analyze boot time

```bash

systemd-analyze time

systemd-analyze critical-chain

systemd-analyze blame

```

---

## Step 8: Inspect boot logs

```bash

journalctl --list-boots

sudo journalctl -b

sudo journalctl -k -b

```

---

# 48. Common mistakes

## Mistake 1: Assuming the course VM uses UEFI

The lecture describes UEFI, but the VM uses SeaBIOS in legacy mode.

Check:

```bash

test -d /sys/firmware/efi &&

    echo UEFI ||

    echo BIOS

```

---

## Mistake 2: Treating `efibootmgr` failure as a package problem

Even if the command is installed, it cannot access UEFI variables when the machine was booted in legacy BIOS mode.

---

## Mistake 3: Editing `/boot/grub2/grub.cfg` directly

This is a generated file.

Use the supported configuration mechanism for the intended task, such as:

```text

grubby

/etc/default/grub

Boot Loader Specification entries

```

depending on the required change.

---

## Mistake 4: Rebuilding initramfs with a Debian command on Rocky Linux

Debian-family command:

```bash

sudo update-initramfs -u

```

Rocky/RHEL command:

```bash

sudo dracut --force

```

---

## Mistake 5: Rebuilding initramfs without a reason

A broken initramfs can prevent root filesystem discovery.

Inspect it before changing it:

```bash

lsinitrd "/boot/initramfs-$(uname -r).img"

```

---

## Mistake 6: Confusing kernel arguments and runtime sysctl settings

Kernel command-line arguments are supplied at boot:

```bash

cat /proc/cmdline

```

Runtime kernel parameters are commonly viewed with:

```bash

sysctl PARAMETER

```

They are related to kernel behavior but are managed through different mechanisms.

---

## Mistake 7: Changing the default target and expecting an immediate switch

This changes future boots:

```bash

sudo systemctl set-default graphical.target

```

This changes the current target environment immediately:

```bash

sudo systemctl isolate graphical.target

```

The second command is more disruptive.

---

## Mistake 8: Using `systemd-analyze blame` alone

A long activation does not necessarily mean a unit delayed boot because units can run concurrently.

Also inspect:

```bash

systemd-analyze critical-chain

```

---

## Mistake 9: Assuming all errors in the boot journal caused a failed boot

Some error messages may relate to unavailable optional devices or recoverable conditions.

Read:

- The unit involved.

- The timestamp.

- Related messages.

- Whether the unit is required.

- Whether boot actually waited for it.

---

# 49. Quick command reference

## Check boot mode

```bash

test -d /sys/firmware/efi &&

    echo "UEFI" ||

    echo "Legacy BIOS"

```

## Show current kernel

```bash

uname -r

```

## Show current kernel arguments

```bash

cat /proc/cmdline

```

## Show kernel images

```bash

ls -lh /boot/vmlinuz-*

```

## Show initramfs images

```bash

ls -lh /boot/initramfs-*

```

## Inspect initramfs

```bash

lsinitrd "/boot/initramfs-$(uname -r).img"

```

## Rebuild current initramfs on Rocky Linux

```bash

sudo dracut --force

```

## Inspect boot entries

```bash

sudo grubby --info=ALL

```

## List Boot Loader Specification entries

```bash

sudo ls -l /boot/loader/entries/

```

## Inspect GRUB defaults

```bash

cat /etc/default/grub

```

## Show the default target

```bash

systemctl get-default

```

## Change the future default target

```bash

sudo systemctl set-default graphical.target

```

## List target dependencies

```bash

systemctl list-dependencies default.target

```

## Analyze overall boot time

```bash

systemd-analyze time

```

## Show the critical boot chain

```bash

systemd-analyze critical-chain

```

## Show activation times

```bash

systemd-analyze blame

```

## List recorded boots

```bash

journalctl --list-boots

```

## Read current boot logs

```bash

sudo journalctl -b

```

## Read current kernel logs

```bash

sudo journalctl -k -b

```

## Read previous boot logs

```bash

sudo journalctl -b -1

```

## Inspect PID 1

```bash

ps -p 1 -o pid,comm,args

```

## Resolve `/sbin/init`

```bash

readlink -f /sbin/init

```

## Inspect EFI entries on a UEFI system

```bash

sudo efibootmgr -v

```

## Check for EFI firmware information

```bash

ls /sys/firmware/efi

```

---

# 50. Final conceptual summary

## Firmware

The first software executed after power-on.

It initializes enough hardware to select and start a bootloader.

## POST

Initial firmware hardware testing and initialization.

## EFI System Partition

A FAT-formatted partition containing EFI boot programs.

## Secure Boot

A UEFI mechanism for validating components in the boot chain.

## `shim`

A small EFI loader used in the Secure Boot trust chain on many Linux distributions.

## GRUB2

The bootloader that selects and loads the kernel and initramfs.

## `vmlinuz`

The compressed Linux kernel image.

## Initramfs

A temporary early userspace filesystem containing tools and drivers needed to find and mount the real root filesystem.

## `/sysroot`

The location where early userspace commonly mounts the real root before switching to it.

## `switch_root`

Replaces the temporary initramfs root with the real root filesystem.

## `/sbin/init`

The program started as the real system's init process.

On Rocky Linux it normally resolves to systemd.

## PID 1

The first userspace process on the real system and the ancestor or manager of other system services.

## `default.target`

The target systemd follows during a normal boot.

## `dracut`

The native RHEL and Rocky Linux tool for generating initramfs images.

## `systemd-analyze`

A tool for analyzing boot timing and unit ordering.

## `journalctl -b`

Displays logs from a selected boot.

## `grubby`

A RHEL-family tool for inspecting and updating kernel boot entries.

## `/proc/cmdline`

Displays the kernel command line used for the current boot.

## `efibootmgr`

Reads and manages UEFI firmware boot entries.

It requires a UEFI-booted system and will not work normally on the legacy-BIOS course VM.

## Kickstart

An Anaconda automation format for repeatable RHEL-family installations.