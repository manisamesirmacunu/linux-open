## What the practice session wants from you

This practice session teaches you how to recover a Rocky Linux or RHEL system that cannot boot normally.

You need to understand how to:

1. Inspect the current kernel arguments.

2. Inspect all GRUB boot entries.

3. Add a persistent kernel argument with `grubby`.

4. Remove a persistent kernel argument with `grubby`.

5. Understand why changing an entry does not affect the currently running kernel.

6. Temporarily edit one GRUB entry for one boot.

7. Boot directly into `emergency.target`.

8. Inspect whether the real root filesystem is read-only.

9. Remount the real root filesystem read-write.

10. Diagnose and repair a boot problem from emergency mode.

11. Use `rd.break` to stop inside the dracut initramfs.

12. Find the installed root filesystem under `/sysroot`.

13. Remount `/sysroot` read-write.

14. Enter the installed system using `chroot`.

15. Repair files in the installed system.

16. Schedule an SELinux relabel when necessary.

17. Exit the chroot and dracut shell correctly.

18. Diagnose broken files such as `/etc/fstab`.

19. Understand the difference between emergency mode and an initramfs breakpoint.

20. Avoid directly editing the generated GRUB configuration.

---

# Critical safety warnings

Boot recovery changes the real operating system.

An incorrect command can:

- Prevent the VM from booting.

- Damage `/etc/fstab`.

- Disable SELinux.

- Break kernel boot entries.

- Remove important files.

- Cause permanent data loss.

Before practicing:

1. Make sure you have VM console access.

2. Do not rely only on SSH.

3. Make sure you know the root password.

4. Save any important work.

5. Do not experiment on a production system.

6. Do not permanently disable SELinux unless the exercise explicitly requires it.

7. Do not modify the generated GRUB configuration directly.

The GRUB menu and recovery shells are normally accessed through the VM console, not through SSH.

---

# Part 1: Understand the two recovery environments

## Emergency target

Appending:

```text

systemd.unit=emergency.target

```

asks the installed systemd instance to start a minimal emergency environment.

At this point:

- The kernel has started.

- The initramfs has located the real root filesystem.

- The system has switched to the installed root filesystem.

- The installed systemd is running.

- Very few services are started.

- Networking is normally unavailable.

- The root filesystem may be read-only.

In this environment, the real root filesystem is:

```text

/

```

---

## Dracut breakpoint

Appending:

```text

rd.break

```

stops the boot inside the initramfs.

At this point:

- GRUB has loaded the kernel and initramfs.

- The kernel is running.

- Dracut early userspace is running.

- The installed system is not yet the current root environment.

- The installed root filesystem is normally mounted under `/sysroot`.

- The shell contains only tools included in the initramfs.

In this environment:

```text

/

```

is the temporary initramfs root.

The installed operating system is normally under:

```text

/sysroot

```

---

## Main difference

```text

emergency.target

```

works in the installed system after the root switch.

```text

rd.break

```

stops earlier in the initramfs before normal control is transferred to the installed system.

---

# Part 2: Inspect the current system before changing anything

## Step 1: Display the running kernel

Run inside the normally running VM:

```bash

uname -r

```

## What the command does

```text

uname

```

Displays system information.

```text

-r

```

Displays the running kernel release.

Example structure:

```text

5.14.0-VERSION.el9.x86_64

```

The exact version depends on the VM.

---

## Step 2: Display the current kernel command line

Run:

```bash

cat /proc/cmdline

```

## What the command does

```text

cat

```

Prints a file.

```text

/proc/cmdline

```

Is a virtual file provided by the kernel that contains the arguments used for the current boot.

Common arguments may include:

```text

root=

ro

quiet

console=

crashkernel=

resume=

rd.lvm.lv=

```

---

## Step 3: Display one argument per line

Run:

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

Provides the kernel command line as input.

This makes long kernel arguments easier to inspect.

---

## Step 4: Check SELinux before making changes

Run:

```bash

getenforce

```

## What the command does

This prints the current SELinux mode.

Possible output:

```text

Enforcing

Permissive

Disabled

```

The normal desired state is:

```text

Enforcing

```

Also run:

```bash

sestatus

```

This provides more detailed SELinux status information.

---

# Part 3: Inspect boot entries with `grubby`

## Step 5: Display all boot entries

Run:

```bash

sudo grubby --info=ALL

```

## What the command does

```text

sudo

```

Runs the command with administrative privileges.

```text

grubby

```

Inspects and modifies kernel boot entries on Rocky Linux and RHEL systems.

```text

--info=ALL

```

Displays all managed kernel entries.

The output can include:

```text

index

kernel

args

root

initrd

title

id

```

---

## Meaning of important fields

### `index`

The entry's numerical position.

### `kernel`

The kernel image loaded by the entry.

Example structure:

```text

/boot/vmlinuz-KERNEL_VERSION

```

### `args`

The kernel arguments passed by the entry.

### `root`

The configured root device.

### `initrd`

The initramfs loaded with the kernel.

### `title`

The human-readable boot-entry title.

### `id`

A unique boot-entry identifier.

---

## Step 6: Display the default kernel

Run:

```bash

sudo grubby --default-kernel

```

## What the command does

This displays the kernel image selected as the default.

---

## Step 7: Display the default entry index

Run:

```bash

sudo grubby --default-index

```

## What the command does

This prints the numerical index of the default GRUB entry.

---

## Step 8: Inspect Boot Loader Specification entries

Run:

```bash

sudo ls -l /boot/loader/entries/

```

## What the command does

This lists Boot Loader Specification entry files.

Inspect their important lines:

```bash

sudo grep -H -E '^(title|version|linux|initrd|options)' \

    /boot/loader/entries/*.conf

```

## What the command does

```text

-H

```

Prints the filename for every match.

```text

-E

```

Uses an extended regular expression.

The command displays the entry title, kernel, initramfs, and kernel arguments.

---

# Part 4: Do not edit generated GRUB configuration directly

The generated GRUB configuration may be stored at:

```text

/boot/grub2/grub.cfg

```

Inspect it with:

```bash

sudo less /boot/grub2/grub.cfg

```

## What the command does

```text

less

```

Opens the file in a scrollable viewer.

Useful controls:

```text

Space

```

Move down one page.

```text

b

```

Move back one page.

```text

/linux

```

Search for `linux`.

```text

n

```

Next match.

```text

q

```

Quit.

## Important

Do not edit this generated file directly.

Use:

```text

grubby

```

to modify kernel arguments.

Generated configuration can be overwritten by package operations or configuration regeneration.

---

# Part 5: Add a persistent kernel argument

## Demonstration warning

The supplied example permanently adds:

```text

selinux=0

```

to all kernel entries.

That disables SELinux after reboot.

This is educational and should be removed after the demonstration.

Do not leave the VM with SELinux disabled if it is required by another assignment.

---

## Step 9: Record the current SELinux state

Run:

```bash

getenforce

```

Also inspect the current command line:

```bash

cat /proc/cmdline

```

At this point, `selinux=0` should not normally appear.

---

## Step 10: Add `selinux=0` to all managed kernel entries

Run:

```bash

sudo grubby --update-kernel=ALL --args="selinux=0"

```

## What the command does

```text

--update-kernel=ALL

```

Updates every managed kernel boot entry.

```text

--args="selinux=0"

```

Adds the kernel argument `selinux=0`.

## Important

This changes stored boot entries.

It does not change the currently running kernel.

---

## Step 11: Verify the stored entries

Run:

```bash

sudo grubby --info=ALL | grep -E '^(index|kernel|args)'

```

## What the command does

This filters the entry information to show:

- Entry index.

- Kernel path.

- Kernel arguments.

Look for:

```text

selinux=0

```

inside each relevant `args` line.

---

## Step 12: Confirm the current kernel is unchanged

Run:

```bash

cat /proc/cmdline

```

`selinux=0` should not appear until the machine boots using an updated entry.

This demonstrates the difference between:

- Stored arguments for a future boot.

- Arguments used by the currently running kernel.

---

## Step 13: Reboot

Run:

```bash

sudo reboot

```

## What the command does

This restarts the VM.

Your SSH connection closes.

Reconnect after the VM starts:

```bash

ssh YOUR_USERNAME@YOUR_VM_ADDRESS

```

---

## Step 14: Confirm the argument was used

Run:

```bash

cat /proc/cmdline

```

Look for:

```text

selinux=0

```

Check SELinux:

```bash

getenforce

```

The result should indicate that SELinux is disabled.

---

# Part 6: Remove the persistent argument

## Step 15: Remove `selinux=0` from all entries

Run:

```bash

sudo grubby --update-kernel=ALL --remove-args="selinux=0"

```

## What the command does

```text

--remove-args="selinux=0"

```

Removes the matching argument from all managed entries.

## Important

This changes future boot entries.

It does not re-enable SELinux in the currently running kernel.

---

## Step 16: Verify the stored entries

Run:

```bash

sudo grubby --info=ALL | grep -E '^(index|kernel|args)'

```

Confirm that `selinux=0` is absent.

---

## Step 17: Reboot to apply the removal

Run:

```bash

sudo reboot

```

Reconnect, then run:

```bash

cat /proc/cmdline

getenforce

```

Required normal result:

```text

selinux=0 is absent

SELinux is Enforcing

```

If SELinux configuration was changed separately, inspect:

```bash

grep -E '^(SELINUX|SELINUXTYPE)=' /etc/selinux/config

```

---

# Part 7: Temporary GRUB editing

A temporary GRUB edit affects one boot only.

It does not permanently update the stored entry.

This is useful for:

- Boot troubleshooting.

- Emergency mode.

- Rescue mode.

- Dracut breakpoints.

- Temporary SELinux options.

- Testing a kernel argument.

---

## Step 18: Open the VM console

Use the VM platform's console window.

Do not rely only on SSH because recovery modes normally do not start networking.

---

## Step 19: Reboot to the GRUB menu

From a normal shell:

```bash

sudo reboot

```

At the GRUB menu:

1. Select the desired kernel entry.

2. Press `e`.

3. Find the line beginning with `linux`.

Depending on platform and release, related documentation may mention `linuxefi`, but on the course VM you should edit the actual kernel line displayed by GRUB.

---

## Step 20: Understand the GRUB edit screen

The kernel line contains:

- Kernel path.

- Root device.

- Storage discovery options.

- Console configuration.

- SELinux options.

- Other kernel and initramfs arguments.

Do not delete existing arguments unless the recovery procedure requires it.

Add your temporary argument at the end of the kernel line.

---

## Step 21: Boot the edited entry

Press:

```text

Ctrl+x

```

or:

```text

F10

```

The modified arguments apply only to this boot.

After the next normal reboot, GRUB uses the stored entry again.

---

# Part 8: Boot into `emergency.target`

## What emergency mode provides

Emergency mode gives you a minimal installed-system environment.

Normally:

- The real root filesystem is `/`.

- Few services are active.

- Networking is not started.

- Other filesystems may not be mounted.

- Root may be read-only.

- A root password may be requested.

Use console access.

---

## Step 22: Add the emergency target argument

At the GRUB menu:

1. Select a boot entry.

2. Press `e`.

3. Find the `linux` line.

4. Append:

```text

systemd.unit=emergency.target

```

5. Press `Ctrl+x` or `F10`.

This edit applies to this boot only.

---

## Step 23: Log in at the emergency prompt

Enter the root password when requested.

Commands in this shell normally run as root.

You therefore usually do not need `sudo`.

Confirm your identity:

```bash

id

```

## What the command does

This displays the current user ID and group information.

Expected user:

```text

uid=0(root)

```

---

## Step 24: Check the real root mount

Run:

```bash

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /

```

## What the command does

```text

findmnt

```

Displays mount information.

```text

-n

```

Hides column headings.

```text

-o TARGET,SOURCE,FSTYPE,OPTIONS

```

Selects only these output fields.

```text

/

```

Selects the root filesystem.

## Fields

```text

TARGET

```

The mount point.

```text

SOURCE

```

The backing block device or logical volume.

```text

FSTYPE

```

The filesystem type.

```text

OPTIONS

```

Active mount options.

Look for:

```text

ro

```

or:

```text

rw

```

---

## Step 25: Understand `ro` and `rw`

```text

ro

```

Means read-only.

Files cannot be modified.

```text

rw

```

Means read-write.

Files can be modified, subject to normal permissions and other security controls.

---

## Step 26: Remount the root filesystem read-write

Only if the root options contain `ro`, run:

```bash

mount -o remount,rw /

```

## What the command does

```text

mount

```

Manages mounted filesystems.

```text

-o

```

Provides mount options.

```text

remount

```

Changes options on an existing mount.

```text

rw

```

Requests read-write access.

```text

/

```

Selects the real root filesystem.

---

## Step 27: Verify the new mount options

Run:

```bash

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /

```

Confirm that the options now include:

```text

rw

```

Do not edit files until this check succeeds.

---

# Part 9: Diagnose a boot problem from emergency mode

## Step 28: Display failed units

Run:

```bash

systemctl --failed

```

## What the command does

This lists systemd units in a failed state.

Possible failed units include:

- Mount units.

- Filesystem-check units.

- Device units.

- Services.

- Swap units.

---

## Step 29: Read current boot errors

Run:

```bash

journalctl -b -p err --no-pager

```

## What the command does

```text

journalctl

```

Reads systemd journal logs.

```text

-b

```

Selects the current boot.

```text

-p err

```

Shows error-priority and more severe messages.

```text

--no-pager

```

Prints directly to the terminal.

---

## Step 30: Read the full current boot journal

Run:

```bash

journalctl -b --no-pager

```

Use this when the error-only view lacks enough context.

To inspect the final messages:

```bash

journalctl -b --no-pager | tail -n 100

```

---

## Step 31: Inspect the kernel command line

Run:

```bash

cat /proc/cmdline

```

Confirm that it contains:

```text

systemd.unit=emergency.target

```

---

# Part 10: Diagnose broken `/etc/fstab`

A broken `/etc/fstab` entry is a common reason for reaching emergency mode.

## Step 32: Display `/etc/fstab`

Run:

```bash

cat /etc/fstab

```

## What the command does

This displays persistent mount and swap configuration.

Look for:

- Incorrect UUIDs.

- Missing devices.

- Typing errors.

- Invalid filesystem types.

- Invalid mount options.

- Missing mount points.

- Required disks that are no longer connected.

---

## Step 33: Display available devices and UUIDs

Run:

```bash

lsblk -f

```

Also run:

```bash

blkid

```

## What the commands do

```text

lsblk -f

```

Displays the storage hierarchy, filesystem types, UUIDs, and mounts.

```text

blkid

```

Displays block-device metadata.

Compare these values with `/etc/fstab`.

---

## Step 34: Validate `/etc/fstab`

Run:

```bash

findmnt --verify --verbose

```

## What the command does

This checks `/etc/fstab` for problems and displays detailed diagnostics.

Use the output to identify the specific broken entry.

---

## Step 35: Back up `/etc/fstab`

Before editing, run:

```bash

cp -a /etc/fstab /etc/fstab.emergency-backup

```

## What the command does

This creates a metadata-preserving backup.

Because you are already root in emergency mode, `sudo` is not normally required.

---

## Step 36: Edit `/etc/fstab`

Run:

```bash

vi /etc/fstab

```

or, if available:

```bash

nano /etc/fstab

```

## What to fix

Make only the change supported by your evidence.

Examples include:

- Correcting a UUID.

- Correcting a mount point.

- Correcting a filesystem type.

- Commenting out a genuinely obsolete entry.

- Adding `nofail` only when the storage is truly optional.

Do not delete unrelated entries.

---

## Step 37: Validate again

Run:

```bash

findmnt --verify --verbose

```

Correct all relevant errors before rebooting.

---

## Step 38: Test mounts

Run:

```bash

mount -a

```

## What the command does

This attempts to mount eligible `/etc/fstab` entries.

No output normally indicates success.

If an error remains, do not reboot yet.

---

## Step 39: Reload systemd configuration

Run:

```bash

systemctl daemon-reload

```

## What the command does

This makes systemd reread units and configuration generated from files such as `/etc/fstab`.

---

# Part 11: Leave emergency mode

## Option 1: Continue toward the normal target

Run:

```bash

systemctl default

```

## What the command does

This asks systemd to start the configured default target.

Use it only after repairing the problem.

---

## Option 2: Reboot

Run:

```bash

systemctl reboot

```

or:

```bash

reboot

```

The temporary GRUB argument disappears after reboot because it was not stored persistently.

---

# Part 12: Use `rd.break`

## What `rd.break` does

`rd.break` asks dracut to stop in an initramfs shell.

This happens before normal control is handed to the installed system.

At this point:

```text

/

```

is the temporary initramfs root.

The installed system is normally mounted at:

```text

/sysroot

```

---

## Step 40: Add `rd.break` at GRUB

At the GRUB menu:

1. Select a boot entry.

2. Press `e`.

3. Find the `linux` line.

4. Append:

```text

rd.break

```

5. Press `Ctrl+x` or `F10`.

The edit applies only to this boot.

---

## Step 41: Confirm the dracut environment

At the shell, run:

```bash

cat /proc/cmdline

```

Look for:

```text

rd.break

```

Check the current root:

```bash

findmnt /

```

This root belongs to the temporary initramfs environment.

---

## Step 42: Inspect `/sysroot`

Run:

```bash

mount | grep ' /sysroot '

```

## What the command does

```text

mount

```

Displays mounted filesystems.

```text

grep ' /sysroot '

```

Selects the line for `/sysroot`.

The spaces help avoid matching unrelated strings.

---

## Step 43: Inspect the installed-system files

Run:

```bash

ls /sysroot

```

## What the command does

This displays the root directories of the installed operating system.

Expected directories may include:

```text

etc

usr

var

home

root

boot

```

If `/sysroot` is empty or not mounted, investigate:

```bash

lsblk -f

blkid

cat /proc/cmdline

```

For LVM systems:

```bash

lvm pvs

lvm vgs

lvm lvs

```

---

## Step 44: Inspect `/sysroot` mount options

Run:

```bash

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /sysroot

```

Look for:

```text

ro

```

The installed root is often read-only at this stage.

---

## Step 45: Remount `/sysroot` read-write

Run:

```bash

mount -o remount,rw /sysroot

```

## What the command does

This remounts the installed root filesystem read-write.

It does not change the initramfs root mounted at `/`.

---

## Step 46: Verify the change

Run:

```bash

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /sysroot

```

Confirm that the options include:

```text

rw

```

---

# Part 13: Enter the installed system with `chroot`

## Step 47: Enter the installed root

Run:

```bash

chroot /sysroot

```

## What the command does

```text

chroot

```

Changes the apparent root directory for the new shell.

```text

/sysroot

```

Becomes `/` inside that shell.

Before `chroot`:

```text

/sysroot/etc/fstab

```

After `chroot`:

```text

/etc/fstab

```

Both refer to the installed system's file.

---

## Step 48: Confirm you are in the chroot

Run:

```bash

pwd

```

Expected:

```text

/

```

Run:

```bash

ls

```

You should see installed-system directories.

---

## Important limitation of `chroot`

`chroot` changes path resolution for the process.

It does not:

- Boot the installed system.

- Start all services.

- Create full container isolation.

- Automatically mount every virtual filesystem.

- Switch the global system root.

Commands that need `/proc`, `/sys`, `/dev`, or `/run` may require those filesystems to be available.

The default `rd.break` environment often prepares enough for basic tasks, but this depends on the repair.

---

# Part 14: Repair files inside the chroot

## Inspect fstab

Run:

```bash

cat /etc/fstab

```

## Inspect installed boot entries

Run:

```bash

grubby --info=ALL

```

## Inspect SELinux configuration

Run:

```bash

cat /etc/selinux/config

```

## Inspect installed packages

Example:

```bash

rpm -q bash systemd kernel-core

```

## Important

Use the command appropriate to the confirmed problem.

Do not make unrelated changes merely because you are in a recovery shell.

---

# Part 15: Resetting a root password

This is a common recovery task, but only perform it on a VM you are authorized to administer.

Inside the chroot:

```bash

passwd root

```

## What the command does

```text

passwd

```

Changes an account password.

```text

root

```

Selects the root account.

Enter the new password twice when prompted.

The command normally produces no visible characters while the password is typed.

---

## Why SELinux relabeling matters

Changing authentication files from an early recovery environment can produce incorrect SELinux labels or otherwise require label restoration.

Schedule a relabel before rebooting:

```bash

touch /.autorelabel

```

This path refers to the installed root because you are inside the chroot.

---

# Part 16: Schedule an SELinux relabel

## Step 49: Create the relabel marker

Inside the chroot, run:

```bash

touch /.autorelabel

```

## What the command does

```text

touch

```

Creates an empty file if it does not exist.

```text

/.autorelabel

```

Is a marker recognized during boot.

The system can relabel files according to SELinux policy during the next boot.

## Important

A full relabel can:

- Take considerable time.

- Make the next boot appear slow.

- Trigger another reboot.

- Be expensive on large filesystems.

Use it when recovery changes may have produced incorrect labels.

For one known file in a normally booted system, `restorecon` is usually more targeted.

---

## Verify the marker

Run:

```bash

ls -l /.autorelabel

```

---

# Part 17: Exit correctly

## Step 50: Leave the chroot

Run:

```bash

exit

```

You return to the dracut shell.

At this point, `/` again refers to the initramfs root.

The installed system is again visible under:

```text

/sysroot

```

---

## Step 51: Leave the dracut shell

Run:

```bash

exit

```

Dracut attempts to continue the boot process.

If the problem was corrected, the system may continue booting normally.

If the system does not continue safely, reboot from the console.

---

# Part 18: Compare emergency mode and `rd.break`

## Emergency target

Kernel argument:

```text

systemd.unit=emergency.target

```

Real root location:

```text

/

```

Environment:

```text

Installed system

```

Service manager:

```text

Installed systemd

```

Useful for:

- Broken `/etc/fstab`.

- Failed normal services.

- Minimal installed-system troubleshooting.

- Repairs after root has been found.

---

## Dracut breakpoint

Kernel argument:

```text

rd.break

```

Real root location:

```text

/sysroot

```

Environment:

```text

Initramfs

```

Service manager:

```text

Early userspace or dracut environment

```

Useful for:

- Root password recovery.

- Root-device discovery problems.

- Early storage problems.

- LVM, LUKS, RAID, or initramfs troubleshooting.

- Repairs before the installed system starts.

---

# Part 19: Additional dracut breakpoints

Different dracut stages can be targeted.

A commonly documented form is:

```text

rd.break=pre-mount

```

This stops before the real root is mounted.

Other stage-specific breakpoints may exist depending on dracut version.

Use:

```bash

man dracut.cmdline

```

from a normally running system to inspect supported dracut kernel options.

Do not assume every breakpoint behaves identically across versions.

---

# Part 20: Inspect dracut failure information

When dracut cannot find or mount root, it may create a diagnostic report.

Check:

```bash

test -f /run/initramfs/rdsosreport.txt &&

    cat /run/initramfs/rdsosreport.txt

```

## What the command does

```text

test -f

```

Checks whether the report exists as a regular file.

```text

&&

```

Runs `cat` only if the file exists.

The report can contain information about:

- Storage discovery.

- LVM.

- LUKS.

- Device timeouts.

- Root-mount failures.

- Dracut modules.

- Kernel messages.

---

# Part 21: Diagnose root-device problems in dracut

## Display block devices

```bash

lsblk -f

```

## Display filesystem and device UUIDs

```bash

blkid

```

## Display the requested root device

```bash

cat /proc/cmdline

```

Look for:

```text

root=

```

Compare the configured root identifier with the devices shown by `blkid`.

---

## Inspect LVM

Run:

```bash

lvm pvs

lvm vgs

lvm lvs

```

## What the commands do

These call LVM operations through the `lvm` command, which is often available in initramfs.

If volume groups are not active:

```bash

lvm vgscan

lvm vgchange -ay

```

## What these commands do

```text

vgscan

```

Scans for LVM volume groups.

```text

vgchange -ay

```

Activates discovered volume groups.

Do not activate unknown storage blindly on a production system.

---

## Inspect encrypted devices

Run:

```bash

cryptsetup status MAPPING_NAME

```

or inspect available devices:

```bash

ls -l /dev/mapper/

```

If the root storage is encrypted, make sure the required mapping exists before attempting to mount the root filesystem.

---

# Part 22: Find a broken mount entry

## Display installed fstab without entering chroot

From the dracut shell:

```bash

cat /sysroot/etc/fstab

```

## What the command does

This displays the installed system's fstab using the initramfs path.

After `chroot /sysroot`, the same file is:

```text

/etc/fstab

```

---

## Compare UUIDs

Run:

```bash

blkid

cat /sysroot/etc/fstab

```

Look for a UUID in fstab that does not match an available filesystem.

---

## Back up before repair

Run:

```bash

cp -a /sysroot/etc/fstab \

    /sysroot/etc/fstab.rd-break-backup

```

Then edit only the confirmed broken line.

---

# Part 23: Recovery report for the group exercise

After repairing the assigned VM, explain the issue using this structure:

```text

Observed symptom:

The exact error shown on the console.

Failed boot stage:

Firmware, GRUB, kernel, initramfs, root mount, or systemd.

Evidence:

The commands and outputs that identified the problem.

Root cause:

The incorrect file, option, UUID, password state, service, or storage configuration.

Repair:

The exact change made.

Verification:

How normal boot and the repaired functionality were confirmed.

```

---

# Part 24: Common recovery scenarios

## Broken `/etc/fstab`

Symptoms can include:

- Emergency mode.

- Failed mount units.

- Dependency failure for `local-fs.target`.

- Device timeout.

Useful commands:

```bash

systemctl --failed

journalctl -b -p err --no-pager

lsblk -f

blkid

cat /etc/fstab

findmnt --verify --verbose

```

---

## Broken `/etc/crypttab`

Symptoms can include:

- Failure to unlock an encrypted device.

- Missing `/dev/mapper/` device.

- Dependent filesystem mount failure.

- Password prompt or timeout.

Useful commands:

```bash

cat /etc/crypttab

blkid

ls -l /dev/mapper/

cryptsetup status MAPPING_NAME

journalctl -b -p err --no-pager

```

---

## LVM configuration problem

Symptoms can include:

- Missing logical volume.

- Root or data filesystem unavailable.

- LVM device not active.

Useful commands:

```bash

pvs

vgs

lvs

vgscan

vgchange -ay

cat /etc/lvm/lvm.conf

```

Do not replace `/etc/lvm/lvm.conf` without understanding the actual error.

---

## Missing or damaged initramfs

Symptoms can include:

- Kernel starts but cannot locate root.

- Missing storage driver.

- Dracut emergency shell.

- Root logical volume or encrypted device is not found.

From a properly prepared recovery environment or chroot, a RHEL-family initramfs can be rebuilt with:

```bash

dracut --force

```

For a specific kernel:

```bash

dracut --force \

    "/boot/initramfs-$(uname -r).img" \

    "$(uname -r)"

```

## Important

Inside a chroot, `uname -r` reports the currently running recovery kernel, which may not match the installed kernel you intend to repair.

Inspect installed kernels first:

```bash

ls -lh /boot/vmlinuz-*

rpm -q kernel-core

```

Then supply the intended kernel version explicitly.

---

# Part 25: Verify recovery after a normal reboot

After the VM boots normally, run:

```bash

systemctl --failed

```

## Expected result

No failure directly related to the repaired problem.

---

## Check the current target

```bash

systemctl get-default

systemctl is-active default.target

```

---

## Check the boot journal

```bash

sudo journalctl -b -p err --no-pager

```

Review related errors instead of assuming every logged error is fatal.

---

## Check mounts

```bash

findmnt

sudo findmnt --verify --verbose

```

---

## Check the current kernel arguments

```bash

cat /proc/cmdline

```

Verify that temporary recovery parameters are absent:

```text

systemd.unit=emergency.target

rd.break

```

They should disappear automatically because the GRUB edit was temporary.

---

## Check SELinux

```bash

getenforce

sestatus

```

Required normal state:

```text

Enforcing

```

If `/.autorelabel` was used, confirm that boot completed after relabeling.

---

# Part 26: Important command explanations

## `grubby --update-kernel=ALL`

Applies a boot-entry change to every managed kernel entry.

Use it carefully because a bad argument can affect all entries.

---

## `--args="..."`

Adds a kernel command-line argument.

---

## `--remove-args="..."`

Removes a matching kernel command-line argument.

---

## `systemd.unit=emergency.target`

Temporarily asks systemd to start emergency mode for that boot.

---

## `rd.break`

Stops boot in a dracut initramfs shell.

---

## `findmnt -no ...`

Displays selected mount fields without headings.

---

## `mount -o remount,rw`

Changes an existing mount to read-write without first unmounting it.

---

## `chroot /sysroot`

Makes the installed root filesystem appear as `/` to the new shell.

---

## `touch /.autorelabel`

Schedules a broad SELinux relabel during a later boot.

---

## `exit`

Leaves the current shell.

In the `rd.break` workflow:

1. First `exit` leaves the chroot.

2. Second `exit` leaves the dracut shell and attempts to continue booting.

---

# Part 27: Common mistakes

## Mistake 1: Editing `/boot/grub2/grub.cfg`

This file is generated.

Use:

```bash

grubby

```

for kernel arguments.

---

## Mistake 2: Forgetting that persistent changes need a reboot

This updates stored entries:

```bash

sudo grubby --update-kernel=ALL --args="selinux=0"

```

The currently running kernel remains unchanged until reboot.

---

## Mistake 3: Leaving `selinux=0` enabled

Remove it:

```bash

sudo grubby --update-kernel=ALL --remove-args="selinux=0"

```

Then reboot and verify:

```bash

getenforce

```

---

## Mistake 4: Editing `/sysroot` while it is read-only

First run:

```bash

mount -o remount,rw /sysroot

```

Then verify:

```bash

findmnt -no OPTIONS /sysroot

```

---

## Mistake 5: Editing the wrong root

In emergency mode, the installed root is:

```text

/

```

In an `rd.break` shell, the installed root is normally:

```text

/sysroot

```

---

## Mistake 6: Forgetting to enter the chroot

Without `chroot`, the installed fstab is:

```text

/sysroot/etc/fstab

```

Inside the chroot, it becomes:

```text

/etc/fstab

```

---

## Mistake 7: Forgetting SELinux relabeling

Early recovery changes can create labeling issues.

When appropriate, inside the chroot run:

```bash

touch /.autorelabel

```

---

## Mistake 8: Relying on SSH in recovery mode

Emergency and dracut recovery environments normally do not provide networking or SSH.

Use the VM console.

---

## Mistake 9: Undoing evidence before investigating it

Before changing anything, record:

```bash

cat /proc/cmdline

systemctl --failed

journalctl -b -p err --no-pager

lsblk -f

blkid

```

Diagnosis should come before repair.

---

# Part 28: Quick command reference

## Inspect kernel arguments

```bash

cat /proc/cmdline

```

## Inspect all boot entries

```bash

sudo grubby --info=ALL

```

## Add a persistent argument

```bash

sudo grubby --update-kernel=ALL --args="ARGUMENT"

```

## Remove a persistent argument

```bash

sudo grubby --update-kernel=ALL --remove-args="ARGUMENT"

```

## Inspect root mount

```bash

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /

```

## Remount root read-write

```bash

mount -o remount,rw /

```

## Inspect `/sysroot`

```bash

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /sysroot

```

## Remount `/sysroot` read-write

```bash

mount -o remount,rw /sysroot

```

## Enter the installed system

```bash

chroot /sysroot

```

## Schedule SELinux relabeling

```bash

touch /.autorelabel

```

## Display failed units

```bash

systemctl --failed

```

## Read boot errors

```bash

journalctl -b -p err --no-pager

```

## Inspect storage

```bash

lsblk -f

blkid

```

## Validate fstab

```bash

findmnt --verify --verbose

```

## Test fstab mounts

```bash

mount -a

```

## Continue normal systemd boot

```bash

systemctl default

```

## Reboot

```bash

systemctl reboot

```

---

# Part 29: Complete emergency-mode sequence

At GRUB:

```text

Press e

Append systemd.unit=emergency.target to the linux line

Press Ctrl+x or F10

```

At the emergency shell:

```bash

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /

mount -o remount,rw /

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /

systemctl --failed

journalctl -b -p err --no-pager

lsblk -f

blkid

cat /etc/fstab

findmnt --verify --verbose

```

After repairing the confirmed issue:

```bash

mount -a

systemctl daemon-reload

systemctl reboot

```

---

# Part 30: Complete `rd.break` sequence

At GRUB:

```text

Press e

Append rd.break to the linux line

Press Ctrl+x or F10

```

At the dracut prompt:

```bash

cat /proc/cmdline

mount | grep ' /sysroot '

ls /sysroot

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /sysroot

mount -o remount,rw /sysroot

findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /sysroot

chroot /sysroot

```

Inside the chroot, perform only the required repair.

If SELinux relabeling is needed:

```bash

touch /.autorelabel

```

Leave the chroot:

```bash

exit

```

Leave the dracut shell:

```bash

exit

```

---

# Final conceptual summary

## Temporary GRUB edit

A change made by pressing `e` in GRUB applies to one boot only.

## `grubby`

The supported RHEL-family tool for querying and changing kernel boot-entry arguments.

## Emergency target

A minimal installed-system environment reached after the real root filesystem has been found.

## `rd.break`

A dracut breakpoint reached inside the initramfs before normal installed-system startup.

## `/sysroot`

The usual mount point for the installed root filesystem inside the initramfs environment.

## `chroot`

Makes the installed root appear as `/` to a new shell.

## Read-only root

Protects the filesystem from modifications until it is deliberately remounted read-write.

## `/.autorelabel`

Requests SELinux relabeling during boot.

## Most important troubleshooting principle

Collect evidence first:

```bash

cat /proc/cmdline

systemctl --failed

journalctl -b -p err --no-pager

lsblk -f

blkid

```

Then repair only the confirmed problem.