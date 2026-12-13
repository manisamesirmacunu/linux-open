## What the homework wants from you

The VM has a separate empty 10 GiB disk:

```text

/dev/vdb

```

You must configure that disk without modifying:

```text

/dev/vda

```

or the root filesystem.

The required result is:

1. Create at least two partitions on `/dev/vdb`.

2. Use one partition as an LVM physical volume.

3. Create an LVM volume group on that physical volume.

4. Create an LVM logical volume of at least 5 GiB.

5. Create an ext4 filesystem on the logical volume.

6. Mount it at:

```text

/mnt/ics0021-data

```

7. Make the filesystem mount persistently after reboot.

8. Use a different `/dev/vdb` partition for at least 1 GiB of swap.

9. Format that partition as swap.

10. Enable the swap.

11. Make the swap activation persistent after reboot.

12. Verify everything before finishing.

This guide uses the following layout:

```text

/dev/vdb1

Size: approximately 8 GiB

Purpose: LVM physical volume

/dev/vdb2

Size: the remaining space, approximately 2 GiB

Purpose: swap

```

The LVM names used in this guide are:

```text

Physical volume: /dev/vdb1

Volume group:    vg_ics0021

Logical volume:  lv_data

Logical volume path: /dev/vg_ics0021/lv_data

Logical volume size: 6 GiB

Filesystem:      ext4

Mount point:     /mnt/ics0021-data

```

A 6 GiB logical volume satisfies the requirement that the logical volume must be at least 5 GiB.

The volume group will retain approximately 2 GiB of free LVM space. Leaving some free space is allowed and can be useful for future expansion.

---

# Critical safety warning

The commands that create a partition table and filesystems destroy existing data on the selected device.

You must work only with:

```text

/dev/vdb

```

Do not substitute:

```text

/dev/vda

```

Do not modify a device merely because its name looks similar.

Before running a destructive command, verify the disk name and size with:

```bash

lsblk

```

The root filesystem will normally be somewhere under `/dev/vda`.

If any command shows that `/dev/vdb` contains important data, is mounted, or is being used by the root filesystem, stop and investigate before continuing.

---

# Storage structure used in this homework

The completed storage structure will look like this:

```text

/dev/vdb

├── /dev/vdb1

│   └── LVM physical volume

│       └── vg_ics0021

│           └── lv_data

│               └── ext4 filesystem

│                   └── /mnt/ics0021-data

└── /dev/vdb2

    └── swap

```

---

# Important terminology

## Disk

A disk is a block device such as:

```text

/dev/vdb

```

The disk can contain a partition table and partitions.

---

## Partition

A partition is a defined region of a disk.

Examples:

```text

/dev/vdb1

/dev/vdb2

```

The number at the end identifies the partition.

---

## LVM physical volume

An LVM physical volume is a disk or partition initialized for use by LVM.

In this guide:

```text

/dev/vdb1

```

becomes the physical volume.

---

## LVM volume group

A volume group combines storage from one or more physical volumes into an LVM storage pool.

In this guide:

```text

vg_ics0021

```

is the volume group.

---

## LVM logical volume

A logical volume is storage allocated from a volume group.

It behaves like a block device and can contain a filesystem.

In this guide:

```text

lv_data

```

is the logical volume.

Its path is:

```text

/dev/vg_ics0021/lv_data

```

---

## Filesystem

A filesystem organizes files and directories on a block device.

The homework requires:

```text

ext4

```

---

## Mount point

A mount point is a directory through which a mounted filesystem becomes accessible.

The required mount point is:

```text

/mnt/ics0021-data

```

---

## Swap

Swap is disk space that Linux can use as additional virtual memory.

The homework requires at least 1 GiB of active swap on a different partition from the LVM partition.

---

## `/etc/fstab`

The file:

```text

/etc/fstab

```

defines filesystems and swap areas that should be made available automatically.

The homework requires entries for:

- The ext4 logical volume.

- The swap partition.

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

# Part 2: Create the homework directory

## Step 2: Create the Week 13 directory

Run:

```bash

mkdir -p ~/ics0021/13

```

## What the command does

```text

mkdir

```

Creates a directory.

```text

-p

```

Creates missing parent directories and does not report an error if the directory already exists.

```text

~/ics0021/13

```

Is the homework and feedback directory.

Verify it:

```bash

ls -ld ~/ics0021/13

```

---

# Part 3: Install the required tools

## Step 3: Install LVM, partitioning, and filesystem tools

Run:

```bash

sudo dnf install -y \

    lvm2 \

    parted \

    e2fsprogs \

    util-linux

```

## What the command does

```text

sudo

```

Runs the operation with administrative privileges.

```text

dnf install

```

Installs software packages and required dependencies.

```text

-y

```

Automatically confirms the installation transaction.

```text

lvm2

```

Provides LVM commands such as:

```text

pvcreate

pvs

vgcreate

vgs

lvcreate

lvs

```

```text

parted

```

Provides tools for creating and editing partition tables.

```text

e2fsprogs

```

Provides ext2, ext3, and ext4 filesystem tools, including `mkfs.ext4`.

```text

util-linux

```

Provides commands such as:

```text

lsblk

blkid

mkswap

swapon

swapoff

findmnt

```

---

# Part 4: Inspect the disks carefully

## Step 4: Display all block devices

Run:

```bash

lsblk

```

## What the command does

```text

lsblk

```

Means list block devices.

It displays disks, partitions, LVM devices, mount points, and sizes in a tree.

Look for:

```text

vda

```

and:

```text

vdb

```

The expected result is approximately:

```text

vda    system disk

vdb    10G additional disk

```

Do not continue until you have clearly identified `/dev/vdb`.

---

## Step 5: Display useful device columns

Run:

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,MOUNTPOINTS

```

## What the command does

```text

-o

```

Selects output columns.

```text

NAME

```

Shows the short device name.

```text

PATH

```

Shows the complete device path.

```text

SIZE

```

Shows the device size.

```text

TYPE

```

Shows whether the object is a disk, partition, LVM volume, or another type.

```text

FSTYPE

```

Shows a detected filesystem or storage type.

```text

MOUNTPOINTS

```

Shows where the device is mounted.

## What to verify

Confirm all of the following:

- `/dev/vdb` is approximately 10 GiB.

- `/dev/vdb` is not the root disk.

- The root filesystem is not on `/dev/vdb`.

- No `/dev/vdb` partition is mounted.

- `/dev/vdb` does not contain data you need.

---

## Step 6: Check the root filesystem's device

Run:

```bash

findmnt /

```

## What the command does

```text

findmnt

```

Displays mounted filesystems.

```text

/

```

Selects the root filesystem.

The source should not be `/dev/vdb` or an LVM volume backed by `/dev/vdb`.

---

## Step 7: Check current swap devices

Run:

```bash

swapon --show

```

## What the command does

```text

swapon

```

Manages swap devices.

```text

--show

```

Lists currently active swap areas.

Confirm that no existing `/dev/vdb` partition is active as swap before destroying its partition table.

---

## Step 8: Inspect the current partition table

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

Selects the additional disk.

```text

print

```

Displays the current partition table and partitions.

Possible results include:

- No recognized partition table.

- An empty partition table.

- Old practice partitions.

If the disk has old practice data that you are allowed to destroy, the guide below replaces its partition table.

---

# Part 5: Handle old `/dev/vdb` usage if necessary

## Important

Only use this cleanup section if `/dev/vdb` contains old Week 13 practice work that you are allowed to destroy.

If `/dev/vdb` is already empty, continue to the partition-creation section.

---

## Step 9: Unmount old `/dev/vdb` filesystems if present

Check:

```bash

findmnt | grep '/dev/vdb'

```

If an old `/dev/vdb` partition is mounted, unmount its actual mount point:

```bash

sudo umount /ACTUAL/MOUNT/POINT

```

## What the command does

```text

umount

```

Disconnects a filesystem from its mount point.

Replace the placeholder with the actual mount point shown by `findmnt`.

Do not unmount the root filesystem.

---

## Step 10: Disable old `/dev/vdb` swap if present

Check:

```bash

swapon --show

```

If an old `/dev/vdb` partition is listed, disable that exact swap device:

```bash

sudo swapoff /dev/vdbPARTITION_NUMBER

```

Example:

```bash

sudo swapoff /dev/vdb2

```

## What the command does

```text

swapoff

```

Stops using a device as swap.

Use the actual device shown by `swapon --show`.

---

## Step 11: Check whether `/dev/vdb` belongs to LVM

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

If an old practice volume group uses `/dev/vdb`, remove its logical volumes and volume group before replacing the partition table.

Do not remove the root system's volume group.

Only remove an old volume group after confirming that its physical volume belongs to `/dev/vdb`.

General cleanup commands are:

```bash

sudo lvremove /dev/OLD_VG/OLD_LV

sudo vgremove OLD_VG

sudo pvremove /dev/vdbOLD_PARTITION

```

## What they do

```text

lvremove

```

Removes an LVM logical volume.

```text

vgremove

```

Removes an LVM volume group.

```text

pvremove

```

Removes LVM metadata from a physical volume.

These commands are destructive.

Do not use placeholder names literally.

---

# Part 6: Create the partition table

## Planned layout

This guide creates:

```text

/dev/vdb1

Start: 1 MiB

End:   8 GiB

Purpose: LVM

/dev/vdb2

Start: 8 GiB

End:   end of disk

Purpose: swap

```

The first partition is large enough to hold a 6 GiB logical volume.

The second partition is approximately 2 GiB, satisfying the requirement for at least 1 GiB of swap.

---

## Step 12: Create a new GPT partition table

Run:

```bash

sudo parted -s /dev/vdb mklabel gpt

```

## What the command does

```text

parted

```

Runs the partition editor.

```text

-s

```

Uses script mode and does not open the interactive prompt.

```text

/dev/vdb

```

Selects the additional 10 GiB disk.

```text

mklabel gpt

```

Creates a new GPT partition table.

## Warning

This destroys the old partition table on `/dev/vdb`.

It does not modify `/dev/vda`.

Verify the device name again before pressing Enter.

---

## Step 13: Create the LVM partition

Run:

```bash

sudo parted -s /dev/vdb mkpart primary 1MiB 8GiB

```

## What the command does

```text

mkpart

```

Creates a partition entry.

```text

primary

```

Is the partition name used in this command.

With GPT, it is a partition name rather than an MBR primary-partition limitation.

```text

1MiB

```

Starts the partition at 1 MiB, leaving room for partition metadata and providing suitable alignment.

```text

8GiB

```

Ends the partition at the 8 GiB position.

The resulting partition should be:

```text

/dev/vdb1

```

---

## Step 14: Mark partition 1 for LVM

Run:

```bash

sudo parted -s /dev/vdb set 1 lvm on

```

## What the command does

```text

set 1

```

Selects partition number 1.

```text

lvm on

```

Enables the LVM partition flag.

This describes the partition's intended use.

The `pvcreate` command later writes the actual LVM physical-volume metadata.

---

## Step 15: Create the swap partition

Run:

```bash

sudo parted -s /dev/vdb mkpart primary linux-swap 8GiB 100%

```

## What the command does

```text

mkpart

```

Creates another partition.

```text

primary

```

Provides the partition name.

```text

linux-swap

```

Specifies the intended filesystem type for partitioning metadata.

```text

8GiB

```

Starts the partition after the first partition.

```text

100%

```

Extends it to the end of the disk.

The resulting partition should be:

```text

/dev/vdb2

```

---

## Step 16: Mark partition 2 as swap

Run:

```bash

sudo parted -s /dev/vdb set 2 swap on

```

## What the command does

```text

set 2

```

Selects partition number 2.

```text

swap on

```

Enables the swap flag.

The `mkswap` command later writes the actual swap-space signature.

---

## Step 17: Ask the kernel to reread the partition table

Run:

```bash

sudo partprobe /dev/vdb

```

## What the command does

```text

partprobe

```

Asks the kernel to reread partition-table information.

This helps make the new partition devices visible without rebooting.

---

## Step 18: Wait for device events to finish

Run:

```bash

sudo udevadm settle

```

## What the command does

```text

udevadm settle

```

Waits until current udev device-processing events finish.

This helps ensure that `/dev/vdb1` and `/dev/vdb2` are available before the next commands run.

---

## Step 19: Verify the partition table

Run:

```bash

sudo parted /dev/vdb unit GiB print

```

## What the command does

```text

unit GiB

```

Displays sizes using GiB units.

```text

print

```

Displays the partition table.

You should see two partitions:

```text

Partition 1: approximately 8 GiB, LVM flag

Partition 2: approximately 2 GiB, swap flag

```

Also run:

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,MOUNTPOINTS /dev/vdb

```

You should see:

```text

/dev/vdb

/dev/vdb1

/dev/vdb2

```

---

# Part 7: Create the LVM physical volume

## Step 20: Initialize `/dev/vdb1` as an LVM physical volume

Run:

```bash

sudo pvcreate /dev/vdb1

```

## What the command does

```text

pvcreate

```

Initializes a block device for use by LVM.

```text

/dev/vdb1

```

Is the first partition on the extra disk.

The command writes LVM physical-volume metadata to the partition.

## Expected result

A message should say that the physical volume was successfully created.

---

## Step 21: Verify the physical volume

Run:

```bash

sudo pvs

```

## What the command does

This shows a concise list of LVM physical volumes.

Look for:

```text

/dev/vdb1

```

For detailed information:

```bash

sudo pvdisplay /dev/vdb1

```

## What `pvdisplay` does

It displays details such as:

- Physical-volume name.

- Volume-group membership.

- Physical-volume size.

- Allocatable space.

- Physical extent size.

At this stage, it may not belong to a volume group yet.

---

# Part 8: Create the volume group

## Step 22: Create the volume group

Run:

```bash

sudo vgcreate vg_ics0021 /dev/vdb1

```

## What the command does

```text

vgcreate

```

Creates an LVM volume group.

```text

vg_ics0021

```

Is the chosen volume-group name.

```text

/dev/vdb1

```

Is the physical volume added to the group.

## Expected result

A message should say that volume group `vg_ics0021` was successfully created.

---

## Step 23: Verify the volume group

Run:

```bash

sudo vgs

```

## What the command does

This displays concise volume-group information.

Look for:

```text

vg_ics0021

```

For detailed information:

```bash

sudo vgdisplay vg_ics0021

```

## What to check

The volume group should have enough free space for a 6 GiB logical volume.

---

# Part 9: Create the logical volume

## Step 24: Create a 6 GiB logical volume

Run:

```bash

sudo lvcreate -L 6G -n lv_data vg_ics0021

```

## What the command does

```text

lvcreate

```

Creates an LVM logical volume.

```text

-L 6G

```

Sets the logical volume size to 6 GiB.

```text

-n lv_data

```

Names the logical volume `lv_data`.

```text

vg_ics0021

```

Selects the volume group from which storage is allocated.

## Expected result

The command should report that logical volume `lv_data` was created.

---

## Step 25: Verify the logical volume

Run:

```bash

sudo lvs

```

## What the command does

This shows a concise list of logical volumes.

Look for:

```text

LV: lv_data

VG: vg_ics0021

Size: 6.00g

```

For detailed information:

```bash

sudo lvdisplay /dev/vg_ics0021/lv_data

```

## Logical volume paths

The logical volume can normally be accessed through:

```text

/dev/vg_ics0021/lv_data

```

It may also appear through a device-mapper path:

```text

/dev/mapper/vg_ics0021-lv_data

```

Both identify the same logical volume.

---

## Step 26: Confirm the complete LVM structure

Run:

```bash

lsblk -f /dev/vdb

```

## What the command does

```text

-f

```

Displays filesystem and storage-type information.

At this stage, you should see:

```text

/dev/vdb1

└── vg_ics0021-lv_data

```

The logical volume does not yet have a filesystem.

---

# Part 10: Create the ext4 filesystem

## Step 27: Create ext4 on the logical volume

Run:

```bash

sudo mkfs.ext4 /dev/vg_ics0021/lv_data

```

## What the command does

```text

mkfs.ext4

```

Creates an ext4 filesystem.

```text

/dev/vg_ics0021/lv_data

```

Is the logical volume being formatted.

## Warning

Never run `mkfs.ext4` on:

```text

/dev/vda

```

or on a device containing data you need.

Formatting removes access to existing filesystem contents on the selected device.

---

## Step 28: Verify the filesystem type

Run:

```bash

sudo blkid /dev/vg_ics0021/lv_data

```

## What the command does

```text

blkid

```

Displays block-device attributes.

The output should contain:

```text

TYPE="ext4"

```

It should also show a filesystem UUID.

---

# Part 11: Create and use the mount point

## Step 29: Create the required mount-point directory

Run:

```bash

sudo mkdir -p /mnt/ics0021-data

```

## What the command does

```text

mkdir

```

Creates a directory.

```text

-p

```

Avoids an error if the directory already exists.

```text

/mnt/ics0021-data

```

Is the exact mount point required by the homework.

---

## Step 30: Mount the logical volume temporarily

Run:

```bash

sudo mount /dev/vg_ics0021/lv_data /mnt/ics0021-data

```

## What the command does

```text

mount

```

Attaches a filesystem to the directory tree.

```text

/dev/vg_ics0021/lv_data

```

Is the source filesystem.

```text

/mnt/ics0021-data

```

Is where its contents become accessible.

This manual mount proves the filesystem works, but it does not by itself make the mount persistent.

---

## Step 31: Verify the mount

Run:

```bash

findmnt /mnt/ics0021-data

```

## What the command does

This displays the filesystem mounted at the specified path.

The result should show:

```text

SOURCE: /dev/mapper/vg_ics0021-lv_data

TARGET: /mnt/ics0021-data

FSTYPE: ext4

```

The exact source presentation may use the `/dev/mapper/` path.

---

## Step 32: Check filesystem capacity

Run:

```bash

df -hT /mnt/ics0021-data

```

## What the command does

```text

df

```

Reports filesystem space.

```text

-h

```

Uses human-readable sizes.

```text

-T

```

Displays the filesystem type.

The result should show:

- Filesystem type `ext4`.

- Capacity of approximately 6 GiB.

- Mount point `/mnt/ics0021-data`.

The available space will be somewhat less than the volume's full size because the filesystem uses space for metadata.

---

## Step 33: Test writing to the filesystem

Run:

```bash

echo "Week 13 LVM filesystem test" | sudo tee /mnt/ics0021-data/test.txt

```

## What the command does

```text

echo

```

Produces test text.

```text

|

```

Sends the text to the next command.

```text

sudo tee

```

Writes the text into a root-owned location while also displaying it.

```text

/mnt/ics0021-data/test.txt

```

Is a file on the new ext4 filesystem.

Verify it:

```bash

cat /mnt/ics0021-data/test.txt

```

---

# Part 12: Create the swap space

## Step 34: Format `/dev/vdb2` as swap

Run:

```bash

sudo mkswap /dev/vdb2

```

## What the command does

```text

mkswap

```

Creates a Linux swap-space signature on a block device.

```text

/dev/vdb2

```

Is the second partition, separate from the LVM partition.

## Expected result

The output should show:

- Swap-space size.

- Swap UUID.

---

## Step 35: Verify the swap signature

Run:

```bash

sudo blkid /dev/vdb2

```

## What the command does

This displays block-device metadata.

The output should contain:

```text

TYPE="swap"

```

and a UUID.

---

## Step 36: Enable the swap immediately

Run:

```bash

sudo swapon /dev/vdb2

```

## What the command does

```text

swapon

```

Activates the selected device as swap.

This makes the swap usable immediately.

The command alone does not make activation persistent after reboot.

---

## Step 37: Verify the active swap

Run:

```bash

swapon --show

```

## What the command does

This displays active swap devices.

Look for:

```text

/dev/vdb2

```

Check memory and swap totals:

```bash

free -h

```

## What `free -h` does

```text

free

```

Displays memory and swap usage.

```text

-h

```

Uses human-readable sizes.

The swap total should include the new partition.

---

# Part 13: Obtain UUIDs

## Why use UUIDs?

Device names such as `/dev/vdb2` are based on device discovery.

UUIDs identify the filesystem or swap signature directly and are commonly used in `/etc/fstab`.

You need:

- The ext4 filesystem UUID.

- The swap UUID.

---

## Step 38: Display both UUIDs

Run:

```bash

sudo blkid /dev/vg_ics0021/lv_data /dev/vdb2

```

## Expected structure

The output should resemble:

```text

/dev/mapper/vg_ics0021-lv_data: UUID="EXT4_UUID" TYPE="ext4"

/dev/vdb2: UUID="SWAP_UUID" TYPE="swap"

```

Your UUID values will be different.

Do not copy UUID values from an example or another VM.

---

## Step 39: Save the ext4 UUID in a shell variable

Run:

```bash

DATA_UUID=$(sudo blkid -s UUID -o value /dev/vg_ics0021/lv_data)

```

Check it:

```bash

printf '%s\n' "$DATA_UUID"

```

## What the command does

```text

blkid

```

Reads block-device metadata.

```text

-s UUID

```

Selects the UUID field.

```text

-o value

```

Prints only the value.

```text

$(...)

```

Captures command output.

```text

DATA_UUID=...

```

Stores the result in a shell variable.

---

## Step 40: Save the swap UUID

Run:

```bash

SWAP_UUID=$(sudo blkid -s UUID -o value /dev/vdb2)

```

Check it:

```bash

printf '%s\n' "$SWAP_UUID"

```

## Important

The shell variables exist only in the current terminal session.

Use them now while adding `/etc/fstab` entries.

---

# Part 14: Back up `/etc/fstab`

## Step 41: Create a backup

Run:

```bash

sudo cp -a /etc/fstab /etc/fstab.before-week13

```

## What the command does

```text

cp

```

Copies a file.

```text

-a

```

Uses archive mode, preserving metadata.

The backup is:

```text

/etc/fstab.before-week13

```

If you make a serious mistake before rebooting, you can compare or restore the original file.

---

## Step 42: Display the current file

Run:

```bash

cat /etc/fstab

```

## What the command does

This lets you inspect existing mount entries before adding anything.

Do not remove or alter existing root filesystem entries.

---

# Part 15: Add persistent entries safely

## `/etc/fstab` field structure

A filesystem entry contains six fields:

```text

source mountpoint filesystem options dump pass

```

The ext4 entry will use:

```text

UUID=EXT4_UUID /mnt/ics0021-data ext4 defaults 0 2

```

The swap entry will use:

```text

UUID=SWAP_UUID none swap defaults 0 0

```

## Meaning of the ext4 fields

```text

UUID=EXT4_UUID

```

Identifies the ext4 filesystem.

```text

/mnt/ics0021-data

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

Disables the old `dump` backup flag.

```text

2

```

Allows filesystem checking after the root filesystem's priority.

## Meaning of the swap fields

```text

UUID=SWAP_UUID

```

Identifies the swap area.

```text

none

```

Swap does not use a normal directory mount point.

```text

swap

```

Identifies this as swap.

```text

defaults

```

Uses standard swap options.

```text

0 0

```

Disables dump and filesystem checking for the swap entry.

---

## Step 43: Verify the UUID variables are not empty

Run:

```bash

printf 'DATA_UUID=%s\nSWAP_UUID=%s\n' "$DATA_UUID" "$SWAP_UUID"

```

Both values must contain UUIDs.

Do not continue if either value is empty.

Recreate the variables if needed:

```bash

DATA_UUID=$(sudo blkid -s UUID -o value /dev/vg_ics0021/lv_data)

SWAP_UUID=$(sudo blkid -s UUID -o value /dev/vdb2)

```

---

## Step 44: Add the ext4 entry

Run:

```bash

printf 'UUID=%s /mnt/ics0021-data ext4 defaults 0 2\n' "$DATA_UUID" |

    sudo tee -a /etc/fstab

```

## What the command does

```text

printf

```

Creates a correctly formatted line.

```text

%s

```

Is replaced by the UUID variable.

```text

|

```

Sends the line to `tee`.

```text

sudo tee -a

```

Appends the line to the root-owned file.

```text

-a

```

Means append rather than overwrite.

## Important

Do not use a single `>` redirection with `sudo`, because the shell performs redirection before `sudo` applies to `tee`.

---

## Step 45: Add the swap entry

Run:

```bash

printf 'UUID=%s none swap defaults 0 0\n' "$SWAP_UUID" |

    sudo tee -a /etc/fstab

```

## What the command does

This appends a persistent swap entry using the swap UUID.

---

## Step 46: Inspect the final `/etc/fstab`

Run:

```bash

cat /etc/fstab

```

Check that:

- Existing entries are still present.

- The `/mnt/ics0021-data` entry appears exactly once.

- The swap UUID entry appears exactly once.

- The two UUIDs are different.

- There are no placeholders such as `EXT4_UUID` or `SWAP_UUID`.

---

## Alternative editing method

Instead of appending with `tee`, you can edit the file manually:

```bash

sudo nano /etc/fstab

```

Add:

```text

UUID=ACTUAL_EXT4_UUID /mnt/ics0021-data ext4 defaults 0 2

UUID=ACTUAL_SWAP_UUID none swap defaults 0 0

```

Replace both placeholders with the actual UUIDs from `blkid`.

Save:

```text

Ctrl+O

```

Confirm:

```text

Enter

```

Exit:

```text

Ctrl+X

```

Do not use both the `tee` method and the Nano method, or you will create duplicate entries.

---

# Part 16: Validate `/etc/fstab` before rebooting

## This step is essential

An incorrect `/etc/fstab` can cause boot or mount problems.

Test it before rebooting.

---

## Step 47: Check for duplicate homework entries

Run:

```bash

grep -nE 'ics0021-data|swap' /etc/fstab

```

## What the command does

```text

grep

```

Searches text.

```text

-n

```

Shows line numbers.

```text

-E

```

Uses an extended regular expression.

Review the output carefully.

There may be pre-existing swap entries for other devices. That is acceptable.

Your new filesystem and `/dev/vdb2` swap entries should each appear once.

---

## Step 48: Ask systemd to reread `/etc/fstab`

Run:

```bash

sudo systemctl daemon-reload

```

## What the command does

This makes systemd reread unit and mount information generated from `/etc/fstab`.

---

## Step 49: Validate the ext4 fstab entry with `findmnt`

Run:

```bash

sudo findmnt --verify --verbose

```

## What the command does

```text

findmnt

```

Inspects mount definitions.

```text

--verify

```

Checks `/etc/fstab` for problems.

```text

--verbose

```

Provides detailed information.

Read all reported errors before continuing.

A warning about an unrelated existing entry may need separate investigation, but your two new entries must be valid.

---

# Part 17: Test filesystem persistence without rebooting

## Step 50: Unmount the ext4 filesystem

Run:

```bash

sudo umount /mnt/ics0021-data

```

## What the command does

This detaches the filesystem from the directory.

The data remains stored on the logical volume.

Verify that it is unmounted:

```bash

findmnt /mnt/ics0021-data

```

No output means no filesystem is currently mounted there.

---

## Step 51: Mount all fstab entries

Run:

```bash

sudo mount -a

```

## What the command does

```text

mount

```

Manages mounted filesystems.

```text

-a

```

Mounts entries from `/etc/fstab` that are not already mounted and are eligible for automatic mounting.

## Expected result

No output normally means no error occurred.

If an error appears, fix `/etc/fstab` before rebooting.

---

## Step 52: Verify the restored mount

Run:

```bash

findmnt /mnt/ics0021-data

```

The ext4 logical volume should be mounted again.

Check that the test file still exists:

```bash

cat /mnt/ics0021-data/test.txt

```

This confirms that unmounting and remounting did not remove the data.

---

# Part 18: Test persistent swap activation without rebooting

## Step 53: Disable only the new swap partition

Run:

```bash

sudo swapoff /dev/vdb2

```

## What the command does

This disables swap only on `/dev/vdb2`.

It does not disable unrelated swap devices.

Check:

```bash

swapon --show

```

The `/dev/vdb2` entry should temporarily disappear.

---

## Step 54: Activate swap entries from `/etc/fstab`

Run:

```bash

sudo swapon -a

```

## What the command does

```text

swapon

```

Activates swap.

```text

-a

```

Activates eligible swap entries from `/etc/fstab`.

## Expected result

No output normally means success.

---

## Step 55: Confirm swap was reactivated

Run:

```bash

swapon --show

```

The output should again include:

```text

/dev/vdb2

```

Depending on how the system resolves the UUID, the source may be displayed through the device path.

---

# Part 19: Verify the complete result

## Step 56: Display the block-device tree

Run:

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS /dev/vdb

```

## Expected structure

You should see something resembling:

```text

vdb

├─vdb1

│ └─vg_ics0021-lv_data  6G  lvm  ext4  UUID  /mnt/ics0021-data

└─vdb2                  2G  part swap  UUID  [SWAP]

```

The exact displayed sizes may differ slightly.

---

## Step 57: Display the LVM physical volume

Run:

```bash

sudo pvs

```

Required:

```text

/dev/vdb1

```

must appear as a physical volume belonging to:

```text

vg_ics0021

```

---

## Step 58: Display the volume group

Run:

```bash

sudo vgs

```

Required:

```text

vg_ics0021

```

must appear.

---

## Step 59: Display the logical volume

Run:

```bash

sudo lvs

```

Required:

```text

lv_data

```

must appear in:

```text

vg_ics0021

```

Its size must be at least:

```text

5 GiB

```

This guide creates it as 6 GiB.

---

## Step 60: Verify the filesystem

Run:

```bash

df -hT /mnt/ics0021-data

```

Required:

```text

Filesystem type: ext4

Mount point: /mnt/ics0021-data

```

---

## Step 61: Verify the mount source and options

Run:

```bash

findmnt -no SOURCE,FSTYPE,OPTIONS /mnt/ics0021-data

```

## What the command does

```text

-n

```

Hides column headings.

```text

-o SOURCE,FSTYPE,OPTIONS

```

Displays only selected fields.

The result should identify:

- The logical volume as the source.

- `ext4` as the filesystem.

- Active mount options.

---

## Step 62: Verify swap

Run:

```bash

swapon --show --bytes

```

## What the command does

This lists active swap areas and reports sizes in bytes.

Confirm that `/dev/vdb2` supplies at least 1 GiB of swap.

For an easier human-readable view:

```bash

swapon --show

free -h

```

---

## Step 63: Verify both persistent entries

Run:

```bash

grep -n '/mnt/ics0021-data' /etc/fstab

```

Run:

```bash

grep -n "$SWAP_UUID" /etc/fstab

```

## What the commands do

They confirm that `/etc/fstab` contains:

- The required filesystem mount.

- The swap UUID.

---

# Part 20: Optional reboot test

The no-reboot tests using `mount -a` and `swapon -a` should be completed first.

After those tests pass, you can verify actual boot persistence.

## Step 64: Reboot the VM

Run:

```bash

sudo reboot

```

## What the command does

This restarts the VM.

Your SSH connection will close.

Wait for the VM to start, then reconnect from your own computer:

```bash

ssh YOUR_USERNAME@YOUR_VM_ADDRESS

```

---

## Step 65: Verify the mount after reboot

Run:

```bash

findmnt /mnt/ics0021-data

```

Then:

```bash

df -hT /mnt/ics0021-data

```

Required:

- The filesystem is mounted.

- The type is ext4.

- The source is the logical volume.

Check the test file:

```bash

cat /mnt/ics0021-data/test.txt

```

---

## Step 66: Verify swap after reboot

Run:

```bash

swapon --show

```

Required:

```text

/dev/vdb2

```

or the corresponding resolved swap device must appear.

Also run:

```bash

free -h

```

The new swap capacity should be included.

---

## Step 67: Verify LVM after reboot

Run:

```bash

sudo pvs

sudo vgs

sudo lvs

```

The physical volume, volume group, and logical volume should all remain available.

---

# Part 21: Final grading checklist

## Correct disk

Run:

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,MOUNTPOINTS

```

Confirm:

- Homework storage is on `/dev/vdb`.

- `/dev/vda` and the root filesystem were not modified.

---

## At least two partitions

Run:

```bash

sudo parted /dev/vdb print

```

Required:

- At least two partitions.

- One partition for LVM.

- A different partition for swap.

---

## Physical volume

Run:

```bash

sudo pvs

```

Required:

```text

/dev/vdb1

```

---

## Volume group

Run:

```bash

sudo vgs

```

Required:

```text

vg_ics0021

```

---

## Logical volume of at least 5 GiB

Run:

```bash

sudo lvs

```

Required:

```text

lv_data

```

with size at least 5 GiB.

This guide uses 6 GiB.

---

## ext4 filesystem

Run:

```bash

lsblk -f /dev/vdb

```

Required:

The logical volume has:

```text

ext4

```

---

## Correct mount point

Run:

```bash

findmnt /mnt/ics0021-data

```

Required:

The logical volume is mounted at exactly:

```text

/mnt/ics0021-data

```

---

## Persistent mount

Run:

```bash

grep -n '/mnt/ics0021-data' /etc/fstab

sudo findmnt --verify --verbose

```

Required:

A valid UUID-based ext4 entry exists.

---

## At least 1 GiB swap on a different partition

Run:

```bash

swapon --show

```

Required:

A `/dev/vdb` partition different from the LVM partition is active as swap.

This guide uses:

```text

/dev/vdb2

```

---

## Persistent swap

Run:

```bash

sudo blkid /dev/vdb2

grep -n 'swap' /etc/fstab

```

Required:

The swap UUID is recorded in `/etc/fstab`.

---

## Test both fstab functions

Run:

```bash

sudo mount -a

sudo swapon -a

```

Neither command should report an error.

---

# Feedback after grading

The expected feedback path is:

```text

/home/UNI_ID/ics0021/13/feedback.txt

```

Because `~` normally expands to your home directory, check it with:

```bash

cat ~/ics0021/13/feedback.txt

```

## What the command does

This displays the automated feedback file.

If it does not exist yet, check:

```bash

ls -l ~/ics0021/13

```

The grader may not have run yet.

---

# Short command summary

## Inspect disks

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,MOUNTPOINTS

findmnt /

sudo parted /dev/vdb print

```

## Create the partition table

```bash

sudo parted -s /dev/vdb mklabel gpt

sudo parted -s /dev/vdb mkpart primary 1MiB 8GiB

sudo parted -s /dev/vdb set 1 lvm on

sudo parted -s /dev/vdb mkpart primary linux-swap 8GiB 100%

sudo parted -s /dev/vdb set 2 swap on

sudo partprobe /dev/vdb

sudo udevadm settle

```

## Create LVM

```bash

sudo pvcreate /dev/vdb1

sudo vgcreate vg_ics0021 /dev/vdb1

sudo lvcreate -L 6G -n lv_data vg_ics0021

```

## Create ext4

```bash

sudo mkfs.ext4 /dev/vg_ics0021/lv_data

```

## Mount it

```bash

sudo mkdir -p /mnt/ics0021-data

sudo mount /dev/vg_ics0021/lv_data /mnt/ics0021-data

```

## Create and activate swap

```bash

sudo mkswap /dev/vdb2

sudo swapon /dev/vdb2

```

## Get UUIDs

```bash

DATA_UUID=$(sudo blkid -s UUID -o value /dev/vg_ics0021/lv_data)

SWAP_UUID=$(sudo blkid -s UUID -o value /dev/vdb2)

```

## Back up fstab

```bash

sudo cp -a /etc/fstab /etc/fstab.before-week13

```

## Add persistent entries

```bash

printf 'UUID=%s /mnt/ics0021-data ext4 defaults 0 2\n' "$DATA_UUID" |

    sudo tee -a /etc/fstab

printf 'UUID=%s none swap defaults 0 0\n' "$SWAP_UUID" |

    sudo tee -a /etc/fstab

```

## Validate persistence

```bash

sudo systemctl daemon-reload

sudo findmnt --verify --verbose

sudo umount /mnt/ics0021-data

sudo mount -a

sudo swapoff /dev/vdb2

sudo swapon -a

```

## Final checks

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS /dev/vdb

sudo pvs

sudo vgs

sudo lvs

findmnt /mnt/ics0021-data

df -hT /mnt/ics0021-data

swapon --show

free -h

```

---

# Main concepts to remember

## Partition

A defined region of a physical disk.

## Physical volume

A disk or partition initialized for LVM.

## Volume group

A pool of storage created from one or more physical volumes.

## Logical volume

A virtual block device allocated from a volume group.

## ext4

The filesystem required for the logical volume.

## Mount point

The directory where a filesystem becomes accessible.

## Swap

Disk space used as virtual memory.

## UUID

A persistent identifier for a filesystem or swap area.

## `/etc/fstab`

Defines filesystems and swap areas that should be activated automatically.

## Most important safety rule

Before every destructive storage command, confirm that the target is:

```text

/dev/vdb

```

and never:

```text

/dev/vda

```