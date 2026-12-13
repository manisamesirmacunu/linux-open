## What the practice session wants from you

This practice session teaches you to work through several layers of the Linux storage stack.

You will:

1. Inspect disks, partitions, filesystems, mounts, and storage controllers.

2. Confirm which device contains the root filesystem.

3. Inspect `/etc/fstab` and `/etc/crypttab`.

4. Create a GPT partition table on the separate practice disk `/dev/vdb`.

5. Create two partitions:

   - `/dev/vdb1` for the LUKS demonstration.

   - `/dev/vdb2` for the LVM demonstration.

6. Observe storage-related udev events.

7. Encrypt `/dev/vdb1` with LUKS.

8. Open the LUKS container as `/dev/mapper/week13-crypt`.

9. Create ext4 inside the unlocked encrypted mapping.

10. Mount, test, unmount, and close the encrypted device.

11. Turn `/dev/vdb2` into an LVM physical volume.

12. Create a volume group named `week13vg`.

13. Create a logical volume named `data`.

14. Create an ext4 filesystem on the logical volume.

15. Mount it at `/mnt/week13-lvm`.

16. Create a test file so you can verify that shrinking does not destroy it.

17. Shrink the ext4 filesystem to 1 GiB.

18. Shrink the logical volume to 1 GiB only after shrinking the filesystem.

19. Remount it and verify that the test file still exists.

20. Create a persistent `/etc/fstab` entry.

21. Test the entry using `mount -a` before considering a reboot.

22. Understand the purpose and risks of `nofail`.

---

# Final layout used in this guide

```text

/dev/vdb

├── /dev/vdb1

│   └── LUKS container

│       └── /dev/mapper/week13-crypt

│           └── ext4

│               └── /mnt/week13-crypt

│

└── /dev/vdb2

    └── LVM physical volume

        └── week13vg

            └── data

                └── ext4

                    └── /mnt/week13-lvm

```

The encrypted filesystem is only a temporary demonstration.

The LVM filesystem is made persistent through `/etc/fstab`.

---

# Critical safety warning

The partitioning, encryption, LVM, and filesystem-creation commands in this guide destroy existing data on the selected device.

You must use:

```text

/dev/vdb

```

Do not modify:

```text

/dev/vda

```

The operating system and root filesystem are normally on `/dev/vda`.

Before every destructive command, verify the device with:

```bash

lsblk

findmnt /

```

If `/dev/vdb` contains data you need, is mounted, or backs the root filesystem, stop.

---

# Part 1: Connect to the course VM

## Step 1: Connect from your own computer

Run this on your own computer:

```bash

ssh YOUR_USERNAME@YOUR_VM_ADDRESS

```

Replace:

```text

YOUR_USERNAME

```

with your course VM username.

Replace:

```text

YOUR_VM_ADDRESS

```

with the VM address.

All remaining commands are run inside the course VM.

---

# Part 2: Install the necessary tools

## Step 2: Install storage-management packages

Run:

```bash

sudo dnf install -y \

    parted \

    cryptsetup \

    lvm2 \

    e2fsprogs \

    util-linux \

    pciutils

```

## What the command does

```text

sudo

```

Runs the operation with administrative privileges.

```text

dnf install

```

Installs packages and their dependencies.

```text

-y

```

Automatically confirms the installation transaction.

```text

parted

```

Provides partition-table management.

```text

cryptsetup

```

Provides LUKS encryption management.

```text

lvm2

```

Provides LVM commands such as `pvcreate`, `vgcreate`, and `lvcreate`.

```text

e2fsprogs

```

Provides ext4 tools such as `mkfs.ext4`, `e2fsck`, and `resize2fs`.

```text

util-linux

```

Provides tools such as `lsblk`, `blkid`, `findmnt`, and `mount`.

```text

pciutils

```

Provides `lspci`.

---

# Part 3: Storage reconnaissance

## Step 3: Display block devices

Run:

```bash

lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS

```

## What the command does

```text

lsblk

```

Lists block devices in a tree.

```text

-o

```

Selects output columns.

```text

NAME

```

Shows the device name.

```text

SIZE

```

Shows device size.

```text

TYPE

```

Shows whether an entry is a disk, partition, encrypted mapping, or LVM volume.

```text

FSTYPE

```

Shows detected filesystem or storage type.

```text

MOUNTPOINTS

```

Shows where the device is mounted.

## What to verify

Confirm that:

- `/dev/vda` contains the root filesystem.

- `/dev/vdb` is the separate practice disk.

- `/dev/vdb` is approximately 10 GiB.

- Nothing important on `/dev/vdb` is mounted.

---

## Step 4: Display filesystem information

Run:

```bash

lsblk --fs

```

## What the command does

```text

--fs

```

Displays filesystem-related information, including:

- Filesystem type.

- Filesystem label.

- UUID.

- Available space.

- Mount points.

This is equivalent in purpose to:

```bash

lsblk -f

```

---

## Step 5: Find the root filesystem

Run:

```bash

findmnt /

```

## What the command does

```text

findmnt

```

Displays mounted filesystem information.

```text

/

```

Selects the root filesystem.

The result identifies the block device containing the operating system.

It must not be `/dev/vdb`.

---

## Step 6: Read `/etc/fstab`

Run:

```bash

cat /etc/fstab

```

## What the command does

This displays persistent filesystem and swap definitions.

Do not remove or change existing root, boot, or swap entries.

---

## Step 7: Read `/etc/crypttab`

Run:

```bash

cat /etc/crypttab

```

## What the command does

This displays encrypted block devices configured to be opened during boot.

The file may be empty.

A typical entry has this structure:

```text

mapping-name encrypted-device key-file options

```

---

## Step 8: Inspect storage-related PCI devices

Run:

```bash

lspci | grep -i -E 'storage|scsi|virtio'

```

## What the command does

```text

lspci

```

Lists PCI devices.

```text

|

```

Sends the output to `grep`.

```text

-i

```

Uses case-insensitive matching.

```text

-E

```

Uses an extended regular expression.

```text

storage|scsi|virtio

```

Matches any line containing one of those terms.

The VM may show a Virtio, SCSI, SATA, NVMe, or another virtual storage controller.

---

## Step 9: Inspect `/dev`

Run:

```bash

ls /dev

```

## What the command does

This lists device nodes and related directories under `/dev`.

The output is long.

To inspect only the main disks:

```bash

ls -l /dev/vd*

```

---

## Step 10: Inspect persistent device links

Use:

```bash

ls -l /dev/disk/by-id/

```

Also inspect:

```bash

ls -l /dev/disk/by-uuid/

ls -l /dev/disk/by-partuuid/

```

## What the commands do

```text

/dev/disk/by-id/

```

Contains persistent links based on device identifiers.

```text

/dev/disk/by-uuid/

```

Contains links based on filesystem or swap UUIDs.

```text

/dev/disk/by-partuuid/

```

Contains links based on partition UUIDs.

## Important correction

The standard path is:

```text

/dev/disk/by-id/

```

not normally:

```text

/dev/*/by-id/

```

---

# Part 4: Inspect old `/dev/vdb` usage

## Step 11: Inspect the current partition table

Run:

```bash

sudo parted /dev/vdb print

```

## What the command does

```text

parted

```

Manages partition tables.

```text

/dev/vdb

```

Selects the practice disk.

```text

print

```

Displays its partition table.

The disk may:

- Have no recognized partition table.

- Have an empty partition table.

- Contain old practice partitions.

The next partition-table command destroys old partition information on `/dev/vdb`.

---

## Step 12: Check whether `/dev/vdb` is mounted

Run:

```bash

findmnt | grep '/dev/vdb'

```

## What the command does

This searches active mounts for `/dev/vdb` devices.

No output means no matching mounted filesystem was found.

If output appears, unmount the actual mount point before replacing the partition table:

```bash

sudo umount /ACTUAL/MOUNT/POINT

```

Do not copy the placeholder literally.

---

## Step 13: Check whether `/dev/vdb` is active swap

Run:

```bash

swapon --show

```

If `/dev/vdb` or one of its partitions is listed, disable that exact swap device:

```bash

sudo swapoff /dev/vdbPARTITION_NUMBER

```

Example:

```bash

sudo swapoff /dev/vdb2

```

---

## Step 14: Check whether `/dev/vdb` belongs to LVM

Run:

```bash

sudo pvs

sudo vgs

sudo lvs

```

## What the commands do

```text

pvs

```

Lists LVM physical volumes.

```text

vgs

```

Lists LVM volume groups.

```text

lvs

```

Lists LVM logical volumes.

If old practice LVM exists on `/dev/vdb`, remove only that old practice stack before repartitioning.

Do not remove the root system's volume group.

---

# Part 5: Partition `/dev/vdb`

## Planned partition layout

```text

/dev/vdb1

Start: 1 MiB

End: 2049 MiB

Approximate size: 2 GiB

Purpose: LUKS demonstration

/dev/vdb2

Start: 2049 MiB

End: 8193 MiB

Approximate size: 6 GiB

Purpose: LVM demonstration

```

The space after 8193 MiB remains unallocated.

That is acceptable for this practice session.

---

## Step 15: Create a GPT partition table

Run:

```bash

sudo parted /dev/vdb mklabel gpt

```

## What the command does

```text

mklabel gpt

```

Creates a new GPT partition table.

## Warning

This destroys the old partition table on `/dev/vdb`.

Before confirming, verify that the command says:

```text

/dev/vdb

```

and not `/dev/vda`.

Parted may ask for confirmation if the disk is in use.

---

## Step 16: Create the LUKS demonstration partition

Run:

```bash

sudo parted /dev/vdb mkpart crypt-demo 1MiB 2049MiB

```

## What the command does

```text

mkpart

```

Creates a partition entry.

```text

crypt-demo

```

Is the GPT partition name.

```text

1MiB

```

Is the starting position.

Starting at 1 MiB normally provides suitable alignment.

```text

2049MiB

```

Is the ending position.

The resulting partition should be:

```text

/dev/vdb1

```

---

## Step 17: Create the LVM demonstration partition

Run:

```bash

sudo parted /dev/vdb mkpart lvm-demo 2049MiB 8193MiB

```

## What the command does

This creates the second partition.

Its approximate size is:

```text

6 GiB

```

The resulting partition should be:

```text

/dev/vdb2

```

---

## Step 18: Mark partition 2 for LVM

Run:

```bash

sudo parted /dev/vdb set 2 lvm on

```

## What the command does

```text

set 2

```

Selects partition 2.

```text

lvm on

```

Enables the LVM flag.

This records the intended partition purpose.

It does not create an LVM physical volume.

---

## Step 19: Wait for udev

Run:

```bash

sudo udevadm settle

```

## What the command does

This waits for pending device events to finish.

After the partition table changes, the kernel and udev need to create or update:

```text

/dev/vdb1

/dev/vdb2

```

---

## Step 20: Display the partition table in MiB

Run:

```bash

sudo parted /dev/vdb unit MiB print

```

## What the command does

```text

unit MiB

```

Displays positions and sizes in mebibytes.

```text

print

```

Displays the partition table.

You should see:

```text

Partition 1: crypt-demo

Partition 2: lvm-demo

```

---

## Step 21: Verify with `lsblk`

Run:

```bash

lsblk /dev/vdb

```

A more detailed form is:

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,MOUNTPOINTS /dev/vdb

```

You should see:

```text

vdb

├─vdb1

└─vdb2

```

---

# Part 6: Parted sectors versus byte units

## Sector units

To display sector positions:

```bash

sudo parted /dev/vdb unit s print

```

## What the command does

```text

unit s

```

Uses sectors.

A sector is a block-sized unit used by the storage device and partition table.

---

## Byte-based units

Display in decimal bytes:

```bash

sudo parted /dev/vdb unit B print

```

Display in MiB:

```bash

sudo parted /dev/vdb unit MiB print

```

Display in GiB:

```bash

sudo parted /dev/vdb unit GiB print

```

## Important

```text

MB and GB

```

are decimal units.

```text

MiB and GiB

```

are binary units.

For example:

```text

1 GiB = 1024 MiB

```

Using MiB boundaries commonly produces suitable alignment.

---

# Part 7: Remove and resize partitions

## Remove a partition

General form:

```bash

sudo parted /dev/DEVICE rm PARTITION_NUMBER

```

Example:

```bash

sudo parted /dev/vdb rm 2

```

## What the command does

This deletes partition 2 from the partition table.

## Warning

Do not run this example after creating the practice LVM unless you intend to destroy it.

Deleting the partition entry does not safely preserve the data structures inside it.

---

## Resize a partition boundary

General form:

```bash

sudo parted /dev/DEVICE resizepart PARTITION_NUMBER NEW_END

```

Example syntax:

```bash

sudo parted /dev/vdb resizepart 2 9GiB

```

## What the command does

This changes the partition's ending boundary.

## Critical warning

Changing a partition boundary does not automatically resize:

- A LUKS container.

- An LVM physical volume.

- A logical volume.

- A filesystem.

The correct sequence depends on whether storage is growing or shrinking.

Shrinking is especially dangerous because inner layers must normally be shrunk before outer block-device boundaries.

Do not resize the practice partitions unless explicitly instructed.

---

# Part 8: Observe udev events

## Step 22: Open a second SSH session

Keep your current session open.

From your own computer, connect to the VM again:

```bash

ssh YOUR_USERNAME@YOUR_VM_ADDRESS

```

Use one terminal for monitoring and another for triggering device changes.

---

## Step 23: Monitor udev events

In the first VM terminal, run:

```bash

sudo udevadm monitor

```

## What the command does

This displays kernel and udev events as they occur.

You may see event categories such as:

```text

KERNEL

UDEV

```

Stop monitoring with:

```text

Ctrl+C

```

---

## Step 24: Trigger a partition reread

In the second VM terminal, run:

```bash

sudo partprobe /dev/vdb

```

Then:

```bash

sudo udevadm settle

```

## What the commands do

```text

partprobe

```

Asks the kernel to reread the partition table.

```text

udevadm settle

```

Waits for resulting udev processing to finish.

Watch the monitor terminal for events.

---

## Step 25: Inspect properties for `/dev/vdb1`

Run:

```bash

udevadm info --query=property --name=/dev/vdb1

```

## What the command does

```text

udevadm info

```

Displays information stored in the udev database.

```text

--query=property

```

Shows device properties.

```text

--name=/dev/vdb1

```

Selects the first partition.

The output may include:

- Device path.

- Partition number.

- Partition UUID.

- Filesystem information after a filesystem is created.

- Device links.

---

# Part 9: LUKS demonstration

## What the LUKS steps do

The first partition becomes an encrypted LUKS container.

When unlocked, it appears as:

```text

/dev/mapper/week13-crypt

```

The unlocked mapping behaves like another block device.

You create ext4 on that mapping, not directly on the encrypted raw partition.

---

## Step 26: Confirm `/dev/vdb1` is not mounted

Run:

```bash

findmnt /dev/vdb1

```

No output should appear.

Check existing signatures:

```bash

sudo wipefs -n /dev/vdb1

```

## What `wipefs -n` does

```text

wipefs

```

Examines filesystem, RAID, partition, and related signatures.

```text

-n

```

Uses no-act mode and does not erase anything.

---

## Step 27: Create the LUKS container

Run:

```bash

sudo cryptsetup luksFormat /dev/vdb1

```

## What the command does

```text

cryptsetup

```

Manages encrypted block devices.

```text

luksFormat

```

Initializes the device as a LUKS encrypted container.

```text

/dev/vdb1

```

Is the target partition.

## Warning

This destroys existing data on `/dev/vdb1`.

The command asks for confirmation.

Enter the confirmation exactly as requested.

It then asks you to create a passphrase.

Remember the passphrase for the remainder of the demonstration.

---

## Step 28: Verify that the partition contains LUKS

Run:

```bash

sudo cryptsetup isLuks /dev/vdb1

echo $?

```

## What the commands do

```text

cryptsetup isLuks

```

Checks for a recognizable LUKS header.

```text

echo $?

```

Displays the previous command's exit status.

Expected result:

```text

0

```

---

## Step 29: Display LUKS metadata

Run:

```bash

sudo cryptsetup luksDump /dev/vdb1

```

## What the command does

This displays LUKS metadata, including:

- LUKS version.

- Cipher information.

- Metadata information.

- Key slots.

It does not reveal the passphrase.

---

## Step 30: Open the encrypted partition

Run:

```bash

sudo cryptsetup open /dev/vdb1 week13-crypt

```

## What the command does

```text

open

```

Unlocks the encrypted device.

```text

/dev/vdb1

```

Is the LUKS container.

```text

week13-crypt

```

Is the mapping name.

After entering the correct passphrase, the unlocked device appears at:

```text

/dev/mapper/week13-crypt

```

---

## Step 31: Verify the mapping

Run:

```bash

lsblk --fs

```

You should see a structure similar to:

```text

vdb1

└─week13-crypt

```

Also run:

```bash

sudo cryptsetup status week13-crypt

```

## What the command does

This displays information about the active mapping, including:

- Underlying device.

- Mapping status.

- Cipher.

- Size.

---

## Step 32: Create ext4 inside the unlocked mapping

Run:

```bash

sudo mkfs.ext4 /dev/mapper/week13-crypt

```

## What the command does

```text

mkfs.ext4

```

Creates an ext4 filesystem.

The filesystem is created on the unlocked mapping.

It is not created directly on `/dev/vdb1`.

---

## Step 33: Create the mount point

Run:

```bash

sudo mkdir -p /mnt/week13-crypt

```

## What the command does

This creates the directory where the encrypted filesystem will be mounted.

---

## Step 34: Mount the encrypted filesystem

Run:

```bash

sudo mount /dev/mapper/week13-crypt /mnt/week13-crypt

```

## What the command does

This makes the ext4 filesystem accessible at:

```text

/mnt/week13-crypt

```

---

## Step 35: Verify the mount

Run:

```bash

findmnt /mnt/week13-crypt

```

Also run:

```bash

df -hT /mnt/week13-crypt

```

## What the commands show

```text

findmnt

```

Shows the source and mount point.

```text

df -hT

```

Shows:

- Filesystem size.

- Used and free space.

- Filesystem type.

- Mount point.

---

## Step 36: Create a test file

Run:

```bash

echo "encrypted test" |

    sudo tee /mnt/week13-crypt/encrypted-test.txt

```

Read it:

```bash

cat /mnt/week13-crypt/encrypted-test.txt

```

This proves the filesystem is writable while unlocked and mounted.

---

## Step 37: Unmount the encrypted filesystem

Run:

```bash

sudo umount /mnt/week13-crypt

```

## What the command does

This disconnects the filesystem from the directory tree.

Verify:

```bash

findmnt /mnt/week13-crypt

```

No output means the filesystem is no longer mounted.

---

## Step 38: Close the encrypted mapping

Run:

```bash

sudo cryptsetup close week13-crypt

```

## What the command does

This removes:

```text

/dev/mapper/week13-crypt

```

The encrypted data remains on `/dev/vdb1`.

It must be reopened with the passphrase to access the filesystem again.

Verify:

```bash

lsblk --fs

```

The unlocked mapping should no longer appear.

---

# Part 10: `/etc/crypttab`

## What `/etc/crypttab` does

`/etc/crypttab` can define encrypted devices that should be opened during boot.

A general entry looks like:

```text

mapping-name encrypted-device key-file options

```

For this demonstration, a possible structure would be:

```text

week13-crypt UUID=ACTUAL_LUKS_UUID none luks

```

Do not add this unless the instructor asks you to make the encrypted demonstration persistent.

Using `none` commonly means that an unlocking prompt or another configured mechanism is required.

---

## Get the LUKS UUID

Run:

```bash

sudo cryptsetup luksUUID /dev/vdb1

```

## What the command does

This displays the UUID stored in the LUKS header.

This is the LUKS container UUID.

It is different from the ext4 filesystem UUID inside the unlocked mapping.

---

## Read the crypttab manual

Run:

```bash

man 5 crypttab

```

Useful controls:

```text

Space

```

Move down.

```text

/UUID

```

Search.

```text

n

```

Next result.

```text

q

```

Quit.

---

# Part 11: Create the LVM stack

## Required names

Use:

```text

Volume group: week13vg

Logical volume: data

```

The resulting logical volume path is:

```text

/dev/week13vg/data

```

The guide initially creates a 4 GiB logical volume.

That gives you enough space to demonstrate shrinking it to 1 GiB.

---

## Step 39: Confirm `/dev/vdb2` is unused

Run:

```bash

findmnt /dev/vdb2

```

Check for old LVM metadata:

```bash

sudo pvs

```

Inspect signatures without changing anything:

```bash

sudo wipefs -n /dev/vdb2

```

Do not continue if `/dev/vdb2` contains data you need.

---

## Step 40: Create the physical volume

Run:

```bash

sudo pvcreate /dev/vdb2

```

## What the command does

```text

pvcreate

```

Writes LVM physical-volume metadata to `/dev/vdb2`.

The partition can now contribute storage to a volume group.

---

## Step 41: Verify the physical volume

Run:

```bash

sudo pvs

```

Look for:

```text

/dev/vdb2

```

For detailed information:

```bash

sudo pvdisplay /dev/vdb2

```

---

## Step 42: Create the volume group

Run:

```bash

sudo vgcreate week13vg /dev/vdb2

```

## What the command does

```text

vgcreate

```

Creates an LVM storage pool.

```text

week13vg

```

Is the volume-group name.

```text

/dev/vdb2

```

Is the physical volume added to it.

---

## Step 43: Verify the volume group

Run:

```bash

sudo vgs

```

Look for:

```text

week13vg

```

For details:

```bash

sudo vgdisplay week13vg

```

---

## Step 44: Create the logical volume

Run:

```bash

sudo lvcreate -L 4G -n data week13vg

```

## What the command does

```text

lvcreate

```

Creates a logical volume.

```text

-L 4G

```

Allocates 4 GiB.

```text

-n data

```

Names the logical volume `data`.

```text

week13vg

```

Selects the volume group.

The device appears as:

```text

/dev/week13vg/data

```

---

## Step 45: Verify the logical volume

Run:

```bash

sudo lvs

```

For more detail:

```bash

sudo lvdisplay /dev/week13vg/data

```

Also inspect the storage tree:

```bash

lsblk

```

You should see:

```text

vdb2

└─week13vg-data

```

---

# Part 12: Create ext4 on the logical volume

## Step 46: Create the ext4 filesystem

Run:

```bash

sudo mkfs.ext4 /dev/week13vg/data

```

## What the command does

This creates ext4 on the logical volume.

The homework notes specify an ext2, ext3, or ext4 filesystem because `resize2fs` works with the ext filesystem family.

This guide uses ext4.

---

## Step 47: Verify the filesystem

Run:

```bash

sudo blkid /dev/week13vg/data

```

Look for:

```text

TYPE="ext4"

```

The output also includes a filesystem UUID.

---

## Step 48: Create the mount point

Run:

```bash

sudo mkdir -p /mnt/week13-lvm

```

---

## Step 49: Mount the filesystem

Run:

```bash

sudo mount /dev/week13vg/data /mnt/week13-lvm

```

## What the command does

This makes the ext4 filesystem available at:

```text

/mnt/week13-lvm

```

---

## Step 50: Verify the mount

Run:

```bash

findmnt /mnt/week13-lvm

```

Then:

```bash

df -hT /mnt/week13-lvm

```

The filesystem should be ext4 and approximately 4 GiB before shrinking.

---

## Step 51: Create the required test file

Run:

```bash

echo "This file must survive the resize" |

    sudo tee /mnt/week13-lvm/example.txt

```

Read it:

```bash

cat /mnt/week13-lvm/example.txt

```

## Why this matters

After shrinking the filesystem and logical volume, you will read this file again to confirm that the data survived.

---

# Part 13: Back up and inspect before shrinking

## Critical warning

The safe conceptual shrink order is:

```text

Unmount filesystem

        |

        v

Check filesystem

        |

        v

Shrink filesystem

        |

        v

Shrink logical volume

        |

        v

Check filesystem again

        |

        v

Mount and verify

```

Never shrink the logical volume before shrinking the filesystem.

Doing so can cut away blocks that belong to the filesystem and cause data loss.

A real production shrink should be preceded by a verified backup.

---

## Step 52: Record the current sizes

Run:

```bash

df -hT /mnt/week13-lvm

sudo lvs

```

## What the commands do

`df` shows the mounted filesystem size.

`lvs` shows the logical volume size.

Before shrinking, both should be approximately 4 GiB.

---

## Step 53: Confirm the test file

Run:

```bash

sudo sha256sum /mnt/week13-lvm/example.txt

```

## What the command does

```text

sha256sum

```

Calculates a SHA-256 digest of the file.

Save the displayed digest in your notes.

After resizing, calculate it again and compare the values.

Matching values provide evidence that the file's contents did not change.

---

# Part 14: Shrink the ext4 filesystem and logical volume

## Step 54: Unmount the filesystem

Run:

```bash

sudo umount /mnt/week13-lvm

```

## What the command does

This detaches the filesystem.

Ext4 shrinking must be done while the filesystem is unmounted.

Verify:

```bash

findmnt /mnt/week13-lvm

```

No output means it is not mounted.

If the filesystem is busy:

```bash

sudo fuser -vm /mnt/week13-lvm

```

Investigate the processes before stopping anything.

---

## Step 55: Check and repair the ext4 filesystem

Run:

```bash

sudo e2fsck -f /dev/week13vg/data

```

## What the command does

```text

e2fsck

```

Checks an ext2, ext3, or ext4 filesystem.

```text

-f

```

Forces a complete check even if the filesystem appears clean.

```text

/dev/week13vg/data

```

Is the unmounted ext4 filesystem.

The check must complete successfully before shrinking.

---

## Step 56: Shrink the filesystem to 1 GiB

Run:

```bash

sudo resize2fs /dev/week13vg/data 1G

```

## What the command does

```text

resize2fs

```

Resizes an ext filesystem.

```text

/dev/week13vg/data

```

Is the filesystem-containing logical volume.

```text

1G

```

Requests a filesystem size of 1 GiB.

## Important

At this moment:

- The filesystem is approximately 1 GiB.

- The logical volume is still 4 GiB.

This temporary mismatch is safe because the block device is larger than the filesystem.

---

## Step 57: Shrink the logical volume to 1 GiB

Run:

```bash

sudo lvreduce -L 1G /dev/week13vg/data

```

## What the command does

```text

lvreduce

```

Reduces a logical volume.

```text

-L 1G

```

Sets the final logical-volume size to 1 GiB.

```text

/dev/week13vg/data

```

Is the logical volume.

## Warning

`lvreduce` is destructive if the contained filesystem is larger than the new logical volume.

Confirm only after verifying that `resize2fs` completed successfully.

Read the confirmation prompt carefully.

---

## Step 58: Check the filesystem again

Run:

```bash

sudo e2fsck -f /dev/week13vg/data

```

## What the command does

This confirms that the filesystem remains structurally consistent after the logical volume was reduced.

The check should complete without unrepaired errors.

---

## Step 59: Mount the filesystem again

Run:

```bash

sudo mount /dev/week13vg/data /mnt/week13-lvm

```

---

## Step 60: Verify the test file

Run:

```bash

cat /mnt/week13-lvm/example.txt

```

Expected content:

```text

This file must survive the resize

```

Calculate the digest again:

```bash

sudo sha256sum /mnt/week13-lvm/example.txt

```

It should match the digest recorded before shrinking.

---

## Step 61: Verify the new filesystem size

Run:

```bash

df -hT /mnt/week13-lvm

```

The ext4 filesystem should now be approximately 1 GiB.

---

## Step 62: Verify the new logical-volume size

Run:

```bash

sudo lvs

```

The logical volume should be approximately:

```text

1.00 GiB

```

---

# Part 15: Obtain the filesystem UUID

## Step 63: Display the logical volume's filesystem metadata

Run:

```bash

sudo blkid /dev/week13vg/data

```

## What the command does

This displays fields including:

```text

UUID=

TYPE="ext4"

```

For this purpose, the UUID identifies the ext4 filesystem stored on the logical volume.

The LVM logical volume also has LVM metadata and identifiers, but `/etc/fstab` commonly uses the filesystem UUID.

---

## Step 64: Save the UUID in a shell variable

Run:

```bash

LVM_UUID=$(sudo blkid -s UUID -o value /dev/week13vg/data)

```

Check it:

```bash

printf '%s\n' "$LVM_UUID"

```

## What the command does

```text

-s UUID

```

Selects the UUID field.

```text

-o value

```

Prints only the UUID value.

```text

$(...)

```

Captures command output.

```text

LVM_UUID=...

```

Stores it in a shell variable.

The variable exists only in the current terminal session.

---

# Part 16: Inspect `/etc/fstab`

## Step 65: Display parsed fstab entries

Run:

```bash

findmnt --fstab

```

## What the command does

```text

--fstab

```

Reads and displays entries from `/etc/fstab` rather than only showing currently mounted filesystems.

---

## Step 66: Read the fstab manual

Run:

```bash

man 5 fstab

```

## What the command does

This opens the manual for `/etc/fstab`.

The six fields are:

```text

source mountpoint filesystem-type options dump pass

```

Useful controls:

```text

Space

```

Move down.

```text

/options

```

Search for `options`.

```text

n

```

Next match.

```text

q

```

Quit.

---

# Part 17: Make the LVM mount persistent

## Step 67: Back up `/etc/fstab`

Run:

```bash

sudo cp -a /etc/fstab /etc/fstab.before-week13-practice

```

## What the command does

This creates a metadata-preserving backup before editing.

---

## Step 68: Check for an existing entry

Run:

```bash

grep -n '/mnt/week13-lvm' /etc/fstab

```

## What the command does

This searches for an existing entry using the mount point.

No output means no matching entry exists.

Do not add a duplicate if an entry already exists.

---

## Step 69: Add the persistent entry

First confirm the variable:

```bash

printf 'LVM_UUID=%s\n' "$LVM_UUID"

```

It must not be empty.

Then append the entry:

```bash

printf 'UUID=%s /mnt/week13-lvm ext4 defaults 0 2\n' "$LVM_UUID" |

    sudo tee -a /etc/fstab

```

## What the command does

```text

printf

```

Creates a correctly formatted line.

```text

UUID=%s

```

Uses the actual filesystem UUID.

```text

/mnt/week13-lvm

```

Is the mount point.

```text

ext4

```

Is the filesystem type.

```text

defaults

```

Uses normal default mount options.

```text

0

```

Disables the historical dump flag.

```text

2

```

Gives this non-root filesystem the normal secondary filesystem-check order.

```text

sudo tee -a

```

Appends the line to `/etc/fstab`.

---

## Step 70: Inspect the final file

Run:

```bash

tail -n 5 /etc/fstab

```

## What the command does

```text

tail -n 5

```

Displays the final five lines.

Confirm that:

- The UUID is present.

- The mount point is correct.

- `ext4` is correct.

- The entry appears only once.

- No placeholder remains.

---

# Part 18: Validate the persistent mount

## Step 71: Validate `/etc/fstab`

Run:

```bash

sudo findmnt --verify --verbose

```

## What the command does

This checks `/etc/fstab` for errors.

Fix reported problems before rebooting.

---

## Step 72: Reload systemd configuration

Run:

```bash

sudo systemctl daemon-reload

```

## What the command does

Systemd generates mount units from `/etc/fstab`.

This command asks systemd to reread unit configuration.

---

## Step 73: Unmount the LVM filesystem

Run:

```bash

sudo umount /mnt/week13-lvm

```

Verify:

```bash

findmnt /mnt/week13-lvm

```

No output means it is unmounted.

---

## Step 74: Mount entries from `/etc/fstab`

Run:

```bash

sudo mount -a

```

## What the command does

```text

-a

```

Mounts eligible `/etc/fstab` entries that are not already mounted.

No output normally indicates success.

Do not reboot until this command succeeds.

---

## Step 75: Confirm the persistent mount works

Run:

```bash

findmnt /mnt/week13-lvm

```

Read the test file:

```bash

cat /mnt/week13-lvm/example.txt

```

The mount and file should both still work.

---

# Part 19: Optional filesystems and `nofail`

## What `nofail` does

A normal required `/etc/fstab` mount can affect boot when its device is missing or cannot be mounted.

The option:

```text

nofail

```

allows boot to continue without treating failure of that mount as fatal.

Example:

```fstab

UUID=ACTUAL_UUID /mnt/optional ext4 defaults,nofail,x-systemd.device-timeout=5s 0 2

```

---

## Meaning of the options

```text

defaults

```

Uses normal default mount options.

```text

nofail

```

Allows boot to proceed if the filesystem cannot be mounted.

```text

x-systemd.device-timeout=5s

```

Limits how long systemd waits for the device to appear.

---

## Important consequence

If the optional filesystem is missing, the directory:

```text

/mnt/optional

```

still exists on the parent filesystem.

Applications may write data into that empty mount-point directory.

If the optional device later mounts there, those files become hidden by the mounted filesystem.

Therefore, do not add `nofail` to every server filesystem merely for convenience.

Use it only when the storage is genuinely optional and applications can safely handle its absence.

---

# Part 20: Inspect an optional fstab entry

## Display an entry for one target

Run:

```bash

findmnt --fstab --target /mnt/optional

```

## What the command does

```text

--fstab

```

Reads `/etc/fstab`.

```text

--target /mnt/optional

```

Selects the entry whose target is `/mnt/optional`.

If no such entry exists, the command may produce no result.

---

## Derive the systemd mount-unit name

Run:

```bash

systemd-escape --path --suffix=mount /mnt/optional

```

## What the command does

```text

systemd-escape

```

Converts a filesystem path into a systemd-compatible unit name.

```text

--path

```

Treats the input as a path.

```text

--suffix=mount

```

Adds the `.mount` suffix.

Expected result:

```text

mnt-optional.mount

```

---

## Check the generated mount unit

Run:

```bash

systemctl status mnt-optional.mount

```

## What the command does

This displays the status of the mount unit systemd derives from `/etc/fstab`.

If `/mnt/optional` is not defined, the unit may not exist.

---

# Part 21: Final verification

## Check the partition table

Run:

```bash

sudo parted /dev/vdb unit MiB print

```

Expected:

```text

Partition 1: crypt-demo

Partition 2: lvm-demo

```

---

## Check the closed LUKS partition

Run:

```bash

sudo cryptsetup isLuks /dev/vdb1

echo $?

```

Expected exit status:

```text

0

```

The mapping can remain closed after the demonstration unless instructed otherwise.

---

## Check the LVM stack

Run:

```bash

sudo pvs

sudo vgs

sudo lvs

```

Expected:

```text

PV: /dev/vdb2

VG: week13vg

LV: data

LV size: approximately 1 GiB

```

---

## Check the filesystem

Run:

```bash

lsblk --fs

```

Expected:

```text

/dev/week13vg/data

Filesystem: ext4

Mount point: /mnt/week13-lvm

```

---

## Check the mount

Run:

```bash

findmnt /mnt/week13-lvm

df -hT /mnt/week13-lvm

```

---

## Check the saved file

Run:

```bash

cat /mnt/week13-lvm/example.txt

```

Expected:

```text

This file must survive the resize

```

---

## Check the fstab entry

Run:

```bash

grep -n '/mnt/week13-lvm' /etc/fstab

```

The entry should appear exactly once.

---

## Validate fstab again

Run:

```bash

sudo findmnt --verify --verbose

```

There should be no error associated with `/mnt/week13-lvm`.

---

# Command summary

## Reconnaissance

```bash

lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS

lsblk --fs

findmnt /

cat /etc/fstab

cat /etc/crypttab

lspci | grep -i -E 'storage|scsi|virtio'

ls -l /dev/disk/by-id/

```

## Partitioning

```bash

sudo parted /dev/vdb print

sudo parted /dev/vdb mklabel gpt

sudo parted /dev/vdb mkpart crypt-demo 1MiB 2049MiB

sudo parted /dev/vdb mkpart lvm-demo 2049MiB 8193MiB

sudo parted /dev/vdb set 2 lvm on

sudo udevadm settle

sudo parted /dev/vdb unit MiB print

lsblk /dev/vdb

```

## Udev

```bash

sudo udevadm monitor

udevadm info --query=property --name=/dev/vdb1

```

## LUKS

```bash

sudo cryptsetup luksFormat /dev/vdb1

sudo cryptsetup open /dev/vdb1 week13-crypt

sudo mkfs.ext4 /dev/mapper/week13-crypt

sudo mkdir -p /mnt/week13-crypt

sudo mount /dev/mapper/week13-crypt /mnt/week13-crypt

lsblk --fs

sudo umount /mnt/week13-crypt

sudo cryptsetup close week13-crypt

```

## LVM

```bash

sudo pvcreate /dev/vdb2

sudo vgcreate week13vg /dev/vdb2

sudo lvcreate -L 4G -n data week13vg

sudo mkfs.ext4 /dev/week13vg/data

sudo mkdir -p /mnt/week13-lvm

sudo mount /dev/week13vg/data /mnt/week13-lvm

```

## Create test data

```bash

echo "This file must survive the resize" |

    sudo tee /mnt/week13-lvm/example.txt

sudo sha256sum /mnt/week13-lvm/example.txt

```

## Shrink safely

```bash

sudo umount /mnt/week13-lvm

sudo e2fsck -f /dev/week13vg/data

sudo resize2fs /dev/week13vg/data 1G

sudo lvreduce -L 1G /dev/week13vg/data

sudo e2fsck -f /dev/week13vg/data

sudo mount /dev/week13vg/data /mnt/week13-lvm

```

## Verify after shrinking

```bash

cat /mnt/week13-lvm/example.txt

df -hT /mnt/week13-lvm

sudo lvs

```

## Make the mount persistent

```bash

LVM_UUID=$(sudo blkid -s UUID -o value /dev/week13vg/data)

printf 'UUID=%s /mnt/week13-lvm ext4 defaults 0 2\n' "$LVM_UUID" |

    sudo tee -a /etc/fstab

```

## Test fstab

```bash

sudo findmnt --verify --verbose

sudo systemctl daemon-reload

sudo umount /mnt/week13-lvm

sudo mount -a

findmnt /mnt/week13-lvm

cat /mnt/week13-lvm/example.txt

```

---

# Main concepts to remember

## `lsblk`

Shows disks, partitions, encryption mappings, LVM volumes, filesystems, and mounts in a tree.

## `parted`

Creates and modifies partition tables and partition boundaries.

## `udevadm settle`

Waits for pending device events to finish.

## `udevadm monitor`

Displays device events as they occur.

## `cryptsetup luksFormat`

Creates a LUKS encrypted container.

## `cryptsetup open`

Unlocks a LUKS container and creates a mapped block device.

## `pvcreate`

Initializes a block device for LVM.

## `vgcreate`

Creates an LVM storage pool.

## `lvcreate`

Allocates a logical volume from the volume group.

## `e2fsck`

Checks an ext2, ext3, or ext4 filesystem.

## `resize2fs`

Resizes an ext filesystem.

## `lvreduce`

Reduces the block-device size of a logical volume.

## Safe shrinking order

Always shrink the filesystem before shrinking the logical volume:

```text

Unmount

e2fsck

resize2fs

lvreduce

e2fsck

mount

verify data

```

## `/etc/fstab`

Defines persistent filesystem mounts.

## `nofail`

Allows boot to continue if an optional mount cannot be completed.

## Most important safety rule

Before every destructive storage operation, verify that the target is:

```text

/dev/vdb

```

and not:

```text

/dev/vda

```