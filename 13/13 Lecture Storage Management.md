## What this week's material wants you to understand

This week's material introduces the Linux storage stack and the tools used to inspect and manage it.

You need to understand:

1. Why Linux storage is organized into multiple layers.

2. What the page cache is and why Linux uses it.

3. How files and directories relate to filesystems.

4. What partitions are and why a disk may contain several of them.

5. The main differences between MBR and GPT partition tables.

6. How to inspect and manage partitions with `parted`.

7. What udev does when storage devices appear or change.

8. The difference between GPT partition identifiers and filesystem UUIDs.

9. What LUKS encryption does.

10. What `/etc/crypttab` is used for.

11. The relationship between LVM physical volumes, volume groups, and logical volumes.

12. How to inspect LVM storage.

13. What filesystems are and why different filesystem types exist.

14. How to mount filesystems manually.

15. How `/etc/fstab` makes mounts persistent.

16. What filesystem checking does.

17. How filesystems and logical volumes are resized.

18. Why XFS can grow but cannot be shrunk.

19. What swap is.

20. The difference between a swap partition and a swap file.

21. How to create and activate swap.

22. What the `vm.swappiness` parameter influences.

23. How to inspect storage without accidentally modifying it.

---

# Critical storage safety warning

Storage-management commands can permanently destroy data.

Before running a command that creates:

- A partition table.

- A partition.

- A filesystem.

- An LVM physical volume.

- An encrypted LUKS volume.

- A swap signature.

always confirm the correct device using:

```bash

lsblk

```

Never assume a device name.

For example:

```text

/dev/vda

```

may contain the operating system.

A separate device such as:

```text

/dev/vdb

```

may be intended for practice.

Do not copy destructive example commands without first checking your actual VM.

---

# 1. The Linux storage stack

## What is the storage stack?

The storage stack is the set of layers between:

- Physical storage hardware.

- The kernel.

- Block devices.

- Encryption.

- Volume management.

- Filesystems.

- Files and directories.

- User applications.

A simplified example is:

```text

Files and directories

        |

        v

Filesystem

        |

        v

Logical Volume Manager

        |

        v

LUKS encryption

        |

        v

Disk partitions

        |

        v

Device Mapper or multipath

        |

        v

Hardware interface

        |

        v

Physical storage device

```

Not every system uses every layer.

A simple system may use:

```text

Files

  |

Filesystem

  |

Partition

  |

Disk

```

A more complex system may use:

```text

Files

  |

Filesystem

  |

LVM logical volume

  |

LVM volume group

  |

LVM physical volume

  |

LUKS encrypted device

  |

Partition

  |

Multipath device

  |

Storage hardware

```

---

## Storage layers can appear in different orders

There is no single required order for every layer.

For example:

```text

LVM on top of LUKS

```

means the physical volume is created inside an unlocked encrypted device.

Another possibility is:

```text

LUKS on top of an LVM logical volume

```

where an LVM logical volume is encrypted separately.

The design depends on:

- Security requirements.

- Recovery requirements.

- Performance.

- Flexibility.

- Whether multiple volumes need separate encryption.

- Whether storage must be resized.

- Operational complexity.

---

# 2. Different users care about different layers

## Ordinary user

An ordinary user may mainly care about:

- Whether files can be created.

- How much free space remains.

- Whether storage is accessible.

- Whether a device is mounted.

Useful command:

```bash

df -h

```

---

## System administrator

An administrator may care about:

- Physical disks.

- Device discovery.

- Drivers.

- Partition tables.

- Encryption.

- LVM.

- RAID.

- Multipath.

- Filesystems.

- Persistent mounts.

- Swap.

- Filesystem repair.

- Storage performance.

---

## Application developer

A systems programmer may care about:

- File descriptors.

- Buffered input and output.

- Memory mapping.

- Direct I/O.

- Synchronization.

- System calls.

- Filesystem APIs.

- Error handling.

---

## Kernel developer

A kernel developer may care about:

- Block-device drivers.

- I/O schedulers.

- Virtual File System interfaces.

- Page cache implementation.

- Filesystem internals.

- Memory management.

- Device Mapper.

- Storage queues.

- Hardware interfaces.

---

# 3. The page cache

## What is the page cache?

The page cache is memory used by the Linux kernel to cache file data.

When an application reads a file, Linux may keep the file's data in RAM.

If the same data is requested again, Linux may satisfy the request from RAM instead of reading it from slower storage.

This can improve performance.

---

## Cached writes

When an application writes data, the data may initially be stored in memory as dirty pages.

The kernel later writes those pages to the storage device.

This improves performance by combining and scheduling storage operations efficiently.

It also means that a successful application-level write does not always mean every byte has already reached stable storage.

---

## Command: Display memory and cache information

Run:

```bash

free -h

```

## What the command is for

This displays memory and swap usage.

## Command breakdown

```text

free

```

Shows memory statistics.

```text

-h

```

Displays values in human-readable units.

The output includes a column such as:

```text

buff/cache

```

This represents memory used for kernel buffers and cache-related purposes.

Cached memory is normally reclaimable when applications need more RAM.

It is not automatically a sign that the system is running out of memory.

---

## Command: Inspect detailed memory information

Run:

```bash

grep -E '^(MemTotal|MemFree|MemAvailable|Buffers|Cached|Dirty|Writeback|SwapTotal|SwapFree):' /proc/meminfo

```

## What the command is for

This displays selected kernel memory statistics.

## Important fields

```text

MemTotal

```

Total usable RAM.

```text

MemFree

```

Completely unused RAM.

```text

MemAvailable

```

An estimate of memory available for starting new applications without swapping.

```text

Buffers

```

Memory associated with kernel block-device buffers.

```text

Cached

```

Memory used for cached file data.

```text

Dirty

```

Memory containing data that has been modified but not yet written to storage.

```text

Writeback

```

Memory currently being written to storage.

```text

SwapTotal

```

Total configured swap.

```text

SwapFree

```

Unused swap.

---

## Command: Flush pending filesystem writes

Run:

```bash

sync

```

## What the command is for

This asks the kernel to flush pending filesystem writes toward their backing storage.

## Important

`sync` does not unmount the filesystem.

It requests synchronization of cached writes.

It is commonly used before:

- Disconnecting removable storage.

- Performing certain storage maintenance.

- Testing writeback behavior.

You should still unmount removable storage correctly before disconnecting it.

---

# 4. Block devices

## What is a block device?

A block device provides storage through addressable blocks of data.

Examples include:

```text

/dev/vda

/dev/vdb

/dev/sda

/dev/nvme0n1

/dev/mapper/vg_data-lv_files

```

Linux exposes block devices through special files under:

```text

/dev

```

These are interfaces to kernel-managed devices, not ordinary data files.

---

## Common device naming

### Virtio disks

```text

/dev/vda

/dev/vdb

```

Often used in virtual machines.

### SCSI, SATA, or USB-style naming

```text

/dev/sda

/dev/sdb

```

### NVMe naming

```text

/dev/nvme0n1

/dev/nvme0n1p1

```

For NVMe, the partition number is preceded by `p`.

---

# 5. Inspect block devices

## Command: Show block-device hierarchy

Run:

```bash

lsblk

```

## What the command is for

This lists block devices in a tree.

The tree helps show relationships between:

- Disks.

- Partitions.

- Encrypted devices.

- LVM logical volumes.

- Mount points.

---

## Command: Select useful columns

Run:

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS

```

## What the command does

```text

-o

```

Selects output columns.

```text

NAME

```

Short device name.

```text

PATH

```

Complete device path.

```text

SIZE

```

Device size.

```text

TYPE

```

Device type, such as `disk`, `part`, `crypt`, or `lvm`.

```text

FSTYPE

```

Detected filesystem or storage type.

```text

UUID

```

Filesystem or swap UUID where available.

```text

MOUNTPOINTS

```

Locations where the device is mounted.

---

## Command: Show filesystem information

Run:

```bash

lsblk -f

```

## What the command is for

```text

-f

```

Displays filesystem-related information.

This is useful for seeing:

- Filesystem types.

- Labels.

- UUIDs.

- Mount points.

---

## Command: Display block-device metadata

Run:

```bash

sudo blkid

```

## What the command is for

This displays detected metadata such as:

- Filesystem type.

- Filesystem UUID.

- Partition UUID.

- Filesystem label.

To inspect one device:

```bash

sudo blkid /dev/DEVICE

```

Replace `/dev/DEVICE` with the actual path.

---

# 6. Files and directories

## What is a file?

A file is represented by filesystem metadata and data.

The metadata can include:

- File type.

- Owner.

- Group.

- Permissions.

- Timestamps.

- Size.

- Link count.

- Pointers to data.

- Extended attributes.

The filename is stored in a directory entry.

The filesystem internally identifies the file through an inode or a comparable filesystem-specific object.

---

## What is a directory?

A directory is a special filesystem object that associates names with filesystem objects.

Conceptually, a directory contains mappings such as:

```text

filename -> inode

```

This means the filename itself is stored in the directory structure.

A hard link creates another directory entry referring to the same inode.

---

## Command: Display inode numbers

Run:

```bash

ls -li /etc/passwd

```

## What the command is for

```text

-i

```

Displays inode numbers.

```text

-l

```

Uses a detailed listing.

The first value is the inode number used by that filesystem.

---

## Command: Display detailed file metadata

Run:

```bash

stat /etc/passwd

```

## What the command is for

This displays detailed metadata, including:

- File size.

- Inode.

- Links.

- Permissions.

- Owner.

- Group.

- Timestamps.

- Filesystem block information.

---

# 7. Filesystems

## What is a filesystem?

A filesystem defines how files, directories, metadata, and free space are organized on a storage device.

A filesystem provides concepts such as:

- Filenames.

- Directories.

- Permissions.

- Ownership.

- Timestamps.

- Allocation.

- Free-space tracking.

- Journaling.

- Extended attributes.

A raw partition or logical volume cannot normally store accessible files until a filesystem is created on it.

---

## Common filesystem types

### ext2

An older Linux filesystem without a journal.

### ext3

Added journaling to the ext filesystem family.

### ext4

A commonly used Linux filesystem supporting journaling, extended attributes, and large filesystems.

### XFS

A scalable journaling filesystem commonly used by default on Red Hat Enterprise Linux systems.

XFS can be grown but cannot be shrunk.

### FAT32

A broadly compatible filesystem with limitations such as a maximum individual file size of approximately 4 GiB.

### NTFS

A filesystem associated with Windows.

Linux supports NTFS through appropriate drivers.

### ZFS

A filesystem and volume-management system with features such as checksumming, snapshots, pooling, and data-integrity functionality.

Its integration and support differ between Linux distributions.

---

## Command: Identify a filesystem

Run:

```bash

lsblk -f

```

or:

```bash

sudo blkid /dev/DEVICE

```

The output may show:

```text

TYPE="ext4"

```

or:

```text

TYPE="xfs"

```

---

## Command: Create an ext4 filesystem

General form:

```bash

sudo mkfs.ext4 /dev/DEVICE

```

## What the command is for

This creates an ext4 filesystem on the specified block device.

## Warning

This is destructive.

It overwrites existing filesystem metadata on the selected device.

Never use it until you have verified the exact target with:

```bash

lsblk

```

---

## Command: Create an XFS filesystem

General form:

```bash

sudo mkfs.xfs /dev/DEVICE

```

## What the command is for

This creates an XFS filesystem.

If an existing recognizable filesystem is present, `mkfs.xfs` may refuse unless a force option is used.

Do not force formatting unless you are certain the old data may be destroyed.

---

# 8. Partitions

## What is a partition?

A partition is a defined range of sectors on a physical or virtual disk.

A partition table stores information describing where partitions begin and end.

Example:

```text

/dev/vdb

├── /dev/vdb1

└── /dev/vdb2

```

Here:

```text

/dev/vdb

```

is the disk.

```text

/dev/vdb1

```

and:

```text

/dev/vdb2

```

are partitions.

---

## Why use partitions?

Partitions can be useful for:

- Separating operating-system files and user data.

- Creating a dedicated swap area.

- Keeping different filesystems separate.

- Limiting the amount of storage a workload can consume.

- Reducing the area examined by some diagnostic tools.

- Limiting the scope of block-level backups or snapshots.

- Supporting dual-boot configurations.

- Assigning different storage functions to one disk.

Partitions are only one way to divide storage.

LVM can provide more flexible subdivision after a disk or partition is initialized as a physical volume.

---

# 9. MBR and GPT

## MBR

MBR means:

```text

Master Boot Record

```

Traditional MBR partitioning has limitations including:

- Approximately 2 TiB addressable disk size with conventional 512-byte sectors.

- Four primary partition entries.

- More partitions require an extended partition containing logical partitions.

- Partition metadata is concentrated near the beginning of the disk.

MBR is historically associated with BIOS booting.

---

## GPT

GPT means:

```text

GUID Partition Table

```

GPT provides:

- Support for larger disks.

- Many partition entries.

- Unique identifiers for partitions.

- Redundant partition-table headers.

- Partition-table integrity information.

GPT stores a primary header and partition information near the beginning of the disk and backup information near the end.

GPT is commonly associated with UEFI, although GPT can also be used in other boot configurations.

---

## Important correction

The statement:

```text

partition table stored at both beginning and end of disk

```

describes GPT's redundant structure.

It does not describe traditional MBR in the same way.

---

# 10. Inspect partition tables with `parted`

## Command: List partition information for all detected disks

Run:

```bash

sudo parted -l

```

## What the command is for

```text

parted

```

Manages partition tables.

```text

-l

```

Lists partition information for detected devices.

This is an inspection command.

---

## Command: Inspect one disk

Run:

```bash

sudo parted /dev/DEVICE print

```

Example:

```bash

sudo parted /dev/vdb print

```

## What the command is for

This displays:

- Disk size.

- Partition-table type.

- Partitions.

- Start and end positions.

- Filesystem hints.

- Partition names.

- Flags.

Replace the device with the disk you intend to inspect.

---

## Command: Display sizes in GiB

Run:

```bash

sudo parted /dev/vdb unit GiB print

```

## What the command does

```text

unit GiB

```

Selects GiB as the display unit.

```text

print

```

Displays the partition table.

---

# 11. Create a GPT partition table

## General command

```bash

sudo parted -s /dev/DEVICE mklabel gpt

```

Example:

```bash

sudo parted -s /dev/vdb mklabel gpt

```

## What the command does

```text

-s

```

Uses noninteractive script mode.

```text

/dev/vdb

```

Selects the disk.

```text

mklabel gpt

```

Creates a new GPT partition table.

## Warning

This is destructive.

It replaces the existing partition table on the selected disk.

Do not run it on the operating-system disk.

---

# 12. Create a partition

## General command

```bash

sudo parted -s /dev/DEVICE mkpart PARTITION_NAME START END

```

Example:

```bash

sudo parted -s /dev/vdb mkpart primary 1MiB 5GiB

```

## What the command does

```text

mkpart

```

Creates a partition entry.

```text

primary

```

Provides the partition name in this GPT example.

```text

1MiB

```

Starts the partition at 1 MiB.

This commonly provides suitable alignment.

```text

5GiB

```

Ends the partition at the 5 GiB position.

The resulting partition will normally be:

```text

/dev/vdb1

```

---

## Command: Set an LVM flag

```bash

sudo parted -s /dev/vdb set 1 lvm on

```

## What the command does

```text

set 1

```

Selects partition 1.

```text

lvm on

```

Marks the partition for LVM use in the partition table.

The flag does not create an LVM physical volume.

That requires:

```bash

pvcreate

```

---

## Command: Ask the kernel to reread the table

```bash

sudo partprobe /dev/vdb

```

## What the command is for

This asks the kernel to reread the partition table.

---

## Command: Wait for device processing

```bash

sudo udevadm settle

```

## What the command is for

This waits for pending udev events to complete.

It can be useful before immediately accessing newly created partition-device nodes.

---

# 13. Udev

## What is udev?

Udev is the userspace device manager on Linux.

When the kernel discovers or changes a device, udev processes events and can:

- Create device nodes under `/dev`.

- Create symbolic links.

- Apply ownership and permissions.

- Apply device-specific rules.

- Trigger related actions.

For example, after creating a partition, udev helps make a corresponding device node available:

```text

/dev/vdb1

```

---

## Command: Inspect udev information

General form:

```bash

udevadm info --query=all --name=/dev/DEVICE

```

Example:

```bash

udevadm info --query=all --name=/dev/vdb

```

## What the command does

```text

udevadm info

```

Displays udev database information.

```text

--query=all

```

Requests all available properties.

```text

--name=/dev/vdb

```

Selects the device.

The output may include device paths, identifiers, and properties.

---

## Command: Monitor device events

Run:

```bash

sudo udevadm monitor

```

## What the command does

This displays kernel and udev device events as they occur.

Stop it with:

```text

Ctrl+C

```

This is useful during demonstrations of adding, removing, or changing devices.

---

# 14. GPT identifiers and filesystem UUIDs

## GPT partition type GUID

A GPT partition type GUID describes a partition's intended purpose.

Examples include types associated with:

- Linux filesystems.

- Linux swap.

- LVM.

- EFI System Partition.

---

## GPT partition UUID

Each GPT partition can have a unique identifier called a partition UUID.

Tools may display it as:

```text

PARTUUID

```

---

## Filesystem UUID

A filesystem UUID is stored in the filesystem metadata created by tools such as:

```text

mkfs.ext4

mkfs.xfs

mkswap

```

It identifies the filesystem or swap signature, not the GPT partition entry itself.

Tools may display it as:

```text

UUID

```

---

## Display both UUID types

Run:

```bash

lsblk -o NAME,PATH,FSTYPE,UUID,PARTUUID

```

## What the command does

```text

UUID

```

Shows a filesystem or swap UUID.

```text

PARTUUID

```

Shows the partition table's partition identifier.

These identifiers serve different layers and should not be confused.

---

## Command: Display detailed identifiers

Run:

```bash

sudo blkid

```

The output can contain fields such as:

```text

UUID=

PARTUUID=

TYPE=

```

---

# 15. Device Mapper and multipath

## Device Mapper

Device Mapper is a kernel framework used to create virtual block devices.

Linux technologies that use Device Mapper include:

- LVM.

- Device-mapper encryption.

- Multipath.

- Some snapshot and thin-provisioning mechanisms.

Device Mapper devices often appear under:

```text

/dev/mapper/

```

---

## Multipath

Multipath allows multiple hardware paths to the same storage device to be managed as one logical block device.

This is useful in enterprise storage environments where a server may connect to the same storage system through several:

- Controllers.

- Cables.

- Switches.

- Host bus adapters.

Multipath can provide:

- Path redundancy.

- Failover.

- Load distribution, depending on configuration.

A normal course VM may not use multipath.

---

## Command: List Device Mapper devices

Run:

```bash

sudo dmsetup ls

```

## What the command is for

This lists current Device Mapper mappings.

LVM logical volumes may appear in the output.

---

## Display the Device Mapper tree

Run:

```bash

sudo dmsetup ls --tree

```

## What the command does

This displays relationships between Device Mapper devices and their underlying devices.

---

## Inspect multipath devices

If multipath tools are installed and configured:

```bash

sudo multipath -ll

```

## What the command is for

This displays detected multipath devices and their paths.

No useful output is expected on a system without multipath storage.

---

# 16. LUKS encryption

## What is LUKS?

LUKS means:

```text

Linux Unified Key Setup

```

It provides a standardized format for encrypted block devices.

LUKS encrypts blocks below the filesystem layer.

After a LUKS device is unlocked, Linux exposes a mapped block device, often under:

```text

/dev/mapper/

```

A filesystem or another storage layer can then be placed on the unlocked mapping.

---

## Typical LUKS workflow

A simplified workflow is:

```text

Physical disk or partition

        |

        v

LUKS container

        |

        v

Unlocked /dev/mapper device

        |

        v

Filesystem or LVM

```

---

## Command: Check whether a device is LUKS

General form:

```bash

sudo cryptsetup isLuks /dev/DEVICE

```

## What the command is for

This checks whether the selected block device contains a recognizable LUKS header.

Check the exit status:

```bash

echo $?

```

A zero exit status means the command recognized the device as LUKS.

A nonzero result means it was not recognized or could not be inspected.

---

## Command: Display LUKS metadata

General form:

```bash

sudo cryptsetup luksDump /dev/DEVICE

```

## What the command is for

This displays LUKS header information, such as:

- LUKS version.

- Cipher information.

- Key slots.

- Metadata.

It does not reveal the encryption passphrase.

---

## Command: Create a LUKS container

General form:

```bash

sudo cryptsetup luksFormat /dev/DEVICE

```

## What the command is for

This initializes a block device as a LUKS encrypted container.

## Warning

This is destructive.

It overwrites storage metadata on the selected device.

The command normally asks for confirmation and a passphrase.

Do not run it on a device containing needed data.

---

## Command: Open a LUKS container

General form:

```bash

sudo cryptsetup open /dev/DEVICE MAPPING_NAME

```

Example:

```bash

sudo cryptsetup open /dev/vdb1 encrypted_data

```

## What the command does

This unlocks the LUKS device and creates a mapped block device:

```text

/dev/mapper/encrypted_data

```

The selected mapping name is local and can be chosen by the administrator.

---

## Command: Close an unlocked mapping

General form:

```bash

sudo cryptsetup close MAPPING_NAME

```

Example:

```bash

sudo cryptsetup close encrypted_data

```

## What the command does

This removes the unlocked Device Mapper mapping.

The contained filesystem must not be mounted, and the mapping must not be actively used.

---

# 17. `/etc/crypttab`

## What is `/etc/crypttab`?

The file:

```text

/etc/crypttab

```

describes encrypted devices that the system should set up during boot.

A general entry has fields resembling:

```text

mapping-name encrypted-device key-file options

```

Example structure:

```text

encrypted_data UUID=ACTUAL_LUKS_UUID none luks

```

## Meaning of the fields

```text

encrypted_data

```

Name of the resulting `/dev/mapper/` device.

```text

UUID=ACTUAL_LUKS_UUID

```

Identifies the encrypted LUKS device.

```text

none

```

Indicates that no key file path is specified, so another unlocking method may be required.

```text

luks

```

Indicates a LUKS device.

---

## Display the file

Run:

```bash

cat /etc/crypttab

```

## What the command is for

This displays persistent encrypted-device definitions.

The file may be empty or absent if no persistent encrypted volumes are configured.

---

## Read the manual

Run:

```bash

man 5 crypttab

```

## What the command is for

This opens the manual page describing `/etc/crypttab` syntax.

## Useful manual controls

```text

Space

```

Move down one page.

```text

/UUID

```

Search for `UUID`.

```text

n

```

Move to the next result.

```text

q

```

Quit.

---

# 18. LVM overview

## Why use LVM?

LVM provides a flexible storage abstraction between physical storage and filesystems.

It can make it easier to:

- Combine storage devices.

- Create logical volumes of chosen sizes.

- Extend storage pools.

- Extend logical volumes.

- Create snapshots.

- Move allocated data between physical volumes.

- Build thin-provisioned storage.

- Use RAID-like LVM layouts.

---

## LVM hierarchy

```text

Physical device or partition

        |

        v

Physical Volume

        |

        v

Volume Group

        |

        v

Logical Volume

        |

        v

Filesystem

        |

        v

Mount point

```

---

# 19. Physical volumes

## What is a physical volume?

An LVM physical volume is a block device initialized with LVM metadata.

It can be:

- An entire disk.

- A partition.

- An unlocked LUKS mapping.

- Another supported block device.

Example:

```text

/dev/vdb1

```

---

## Command: Create a physical volume

General form:

```bash

sudo pvcreate /dev/DEVICE

```

Example:

```bash

sudo pvcreate /dev/vdb1

```

## What the command does

```text

pvcreate

```

Writes LVM physical-volume metadata to the selected device.

## Warning

Use it only on a device intended for LVM.

Do not use it on an existing filesystem you need.

---

## Command: List physical volumes

Run:

```bash

sudo pvs

```

## What the command is for

This displays a concise list of LVM physical volumes.

The output may include:

- Physical-volume name.

- Volume group.

- Format.

- Attributes.

- Size.

- Free space.

---

## Command: Display detailed PV information

General form:

```bash

sudo pvdisplay /dev/DEVICE

```

Example:

```bash

sudo pvdisplay /dev/vdb1

```

## What the command is for

This displays detailed information about one physical volume.

---

# 20. Volume groups

## What is a volume group?

A volume group combines storage from one or more physical volumes into an allocation pool.

Example:

```text

/dev/vdb1 -> vg_data

```

If more storage is needed later, another physical volume can potentially be added to the volume group.

---

## Command: Create a volume group

General form:

```bash

sudo vgcreate VOLUME_GROUP_NAME /dev/PHYSICAL_VOLUME

```

Example:

```bash

sudo vgcreate vg_data /dev/vdb1

```

## What the command does

```text

vgcreate

```

Creates a volume group.

```text

vg_data

```

Is the chosen name.

```text

/dev/vdb1

```

Is a physical volume added to the group.

---

## Command: List volume groups

Run:

```bash

sudo vgs

```

## What the command is for

This displays concise volume-group information.

The output may include:

- Volume-group name.

- Number of physical volumes.

- Number of logical volumes.

- Total size.

- Free space.

---

## Command: Display detailed VG information

General form:

```bash

sudo vgdisplay VOLUME_GROUP_NAME

```

Example:

```bash

sudo vgdisplay vg_data

```

---

# 21. Logical volumes

## What is a logical volume?

A logical volume is a virtual block device allocated from a volume group.

It can be formatted with a filesystem or used for another storage purpose.

Example path:

```text

/dev/vg_data/lv_files

```

Equivalent Device Mapper path:

```text

/dev/mapper/vg_data-lv_files

```

---

## Command: Create a fixed-size logical volume

General form:

```bash

sudo lvcreate -L SIZE -n LOGICAL_VOLUME_NAME VOLUME_GROUP_NAME

```

Example:

```bash

sudo lvcreate -L 5G -n lv_files vg_data

```

## What the command does

```text

lvcreate

```

Creates a logical volume.

```text

-L 5G

```

Sets the size to 5 GiB.

```text

-n lv_files

```

Names the logical volume.

```text

vg_data

```

Selects the volume group.

---

## Command: Use all free space

General form:

```bash

sudo lvcreate -l 100%FREE -n LOGICAL_VOLUME_NAME VOLUME_GROUP_NAME

```

## What the command does

```text

-l

```

Allocates by logical extents instead of a fixed byte size.

```text

100%FREE

```

Uses all currently unallocated extents in the volume group.

## Important

Using all free space leaves no room for another logical volume or some future LVM operations.

---

## Command: List logical volumes

Run:

```bash

sudo lvs

```

## What the command is for

This displays concise logical-volume information.

---

## Command: Display detailed LV information

General form:

```bash

sudo lvdisplay /dev/VOLUME_GROUP/LOGICAL_VOLUME

```

Example:

```bash

sudo lvdisplay /dev/vg_data/lv_files

```

---

# 22. Inspect the complete LVM structure

Run:

```bash

sudo pvs

sudo vgs

sudo lvs

```

## What the commands show

```text

pvs

```

Physical storage assigned to LVM.

```text

vgs

```

Storage pools created from physical volumes.

```text

lvs

```

Virtual block devices allocated from those pools.

Also run:

```bash

lsblk

```

This presents the relationships as a device tree.

---

# 23. Extending LVM storage

## Extend a volume group

First initialize another device:

```bash

sudo pvcreate /dev/NEW_DEVICE

```

Then add it:

```bash

sudo vgextend VOLUME_GROUP_NAME /dev/NEW_DEVICE

```

## What the command does

```text

vgextend

```

Adds a physical volume to an existing volume group.

---

## Extend a logical volume by a fixed amount

General form:

```bash

sudo lvextend -L +SIZE /dev/VOLUME_GROUP/LOGICAL_VOLUME

```

Example:

```bash

sudo lvextend -L +2G /dev/vg_data/lv_files

```

## What the command does

```text

-L +2G

```

Adds 2 GiB to the logical volume's current size.

The plus sign is important.

Without it, the command requests a final total size instead.

## Important

Extending the logical volume does not always automatically extend the filesystem.

The filesystem may require a separate growth command.

---

## Extend an LV and supported filesystem together

General form:

```bash

sudo lvextend -r -L +SIZE /dev/VOLUME_GROUP/LOGICAL_VOLUME

```

## What the command does

```text

-r

```

Asks LVM to resize the contained supported filesystem along with the logical volume.

Verify the result afterward using:

```bash

lsblk

df -hT

```

---

# 24. XFS resizing

## Important XFS property

XFS supports growing.

XFS does not support shrinking.

If an XFS filesystem must become smaller, the usual high-level process is:

1. Create a smaller replacement filesystem.

2. Copy the data.

3. Update mounts and configuration.

4. Remove or repurpose the old filesystem after verification.

---

## Command: Grow an XFS filesystem

General form:

```bash

sudo xfs_growfs MOUNT_POINT

```

Example:

```bash

sudo xfs_growfs /mnt/data

```

## What the command does

This grows a mounted XFS filesystem to use additional space on its underlying block device.

## Important

The underlying partition or logical volume must be enlarged first.

The command uses the mount point, not normally the raw device path.

---

## Display XFS information

Run:

```bash

sudo xfs_info /mnt/data

```

## What the command is for

This displays information about the XFS filesystem mounted at that location.

Replace the path with an actual XFS mount point.

---

# 25. ext4 resizing

## Grow ext4

General form:

```bash

sudo resize2fs /dev/DEVICE

```

## What the command does

This resizes an ext filesystem to use the available size of its underlying block device when no explicit size is provided.

The underlying partition or logical volume must be large enough first.

---

## Shrink ext4

Ext4 supports shrinking under appropriate conditions, but shrinking is riskier than growing.

The filesystem generally must be unmounted and checked before shrinking.

A typical conceptual order is:

1. Back up the data.

2. Unmount the filesystem.

3. Run a forced filesystem check.

4. Shrink the filesystem.

5. Shrink the underlying logical volume.

6. Remount and verify.

Do not perform an ext4 shrink from generic example commands without a verified backup and an exact size plan.

---

# 26. Mounting filesystems

## What does mounting mean?

A filesystem exists on a block device.

Mounting makes its root directory accessible at a directory in the system's existing directory tree.

Example:

```text

Device:

/dev/vg_data/lv_files

Mount point:

/mnt/data

```

After mounting, the filesystem's contents are accessed through:

```text

/mnt/data

```

---

## Create a mount point

Run:

```bash

sudo mkdir -p /mnt/data

```

## What the command does

This creates the directory that will serve as the mount point.

The directory exists on its current parent filesystem before another filesystem is mounted over it.

---

## Mount a filesystem manually

General form:

```bash

sudo mount /dev/DEVICE /MOUNT/POINT

```

Example:

```bash

sudo mount /dev/vg_data/lv_files /mnt/data

```

## What the command does

This attaches the filesystem to the specified directory.

This manual mount is normally temporary with respect to reboot persistence.

---

## Unmount a filesystem

General form:

```bash

sudo umount /MOUNT/POINT

```

Example:

```bash

sudo umount /mnt/data

```

## What the command does

This detaches the filesystem.

## Common mistake

The command is:

```text

umount

```

not:

```text

unmount

```

---

## Busy filesystem

If unmounting reports that the target is busy, inspect usage:

```bash

sudo fuser -vm /mnt/data

```

## What the command does

```text

fuser

```

Identifies processes using a file or filesystem.

```text

-v

```

Uses verbose output.

```text

-m

```

Treats the provided path as a mounted filesystem.

Do not kill processes until you understand what they are doing.

---

# 27. Inspect mounted filesystems

## Command: `findmnt`

Run:

```bash

findmnt

```

## What the command is for

This displays mounted filesystems as a tree.

Inspect one mount point:

```bash

findmnt /mnt/data

```

---

## Command: `mount`

Run:

```bash

mount

```

## What the command is for

Without arguments, this displays current mounts and options.

The output can be long.

Filter it:

```bash

mount | grep '/mnt/data'

```

---

## Command: `df`

Run:

```bash

df -hT

```

## What the command is for

```text

df

```

Reports filesystem space usage.

```text

-h

```

Uses human-readable sizes.

```text

-T

```

Displays filesystem types.

## Important

`df` reports mounted filesystems.

It does not provide a complete list of all disks or unused partitions.

Use `lsblk` for block devices.

---

## Command: `du`

Run:

```bash

du -sh /var/log

```

## What the command is for

```text

du

```

Estimates space used by files and directories.

```text

-s

```

Shows a summary.

```text

-h

```

Uses human-readable sizes.

## Difference between `df` and `du`

```text

df

```

Reports filesystem-level allocated and available space.

```text

du

```

Sums file sizes reachable under a path.

Their results may differ because of:

- Deleted but still-open files.

- Filesystem metadata.

- Reserved blocks.

- Sparse files.

- Mounts under the inspected path.

- Different accounting methods.

---

# 28. Persistent mounts with `/etc/fstab`

## What is `/etc/fstab`?

The file:

```text

/etc/fstab

```

defines filesystems and swap areas that should be made available automatically.

The name means:

```text

filesystem table

```

---

## Display `/etc/fstab`

Run:

```bash

cat /etc/fstab

```

## What the command is for

This prints the current persistent mount and swap configuration.

Do not remove existing root or boot entries.

---

## Read the manual

Run:

```bash

man 5 fstab

```

## What the command is for

```text

man

```

Opens a manual page.

```text

5

```

Selects the configuration-file format section.

```text

fstab

```

Is the manual-page name.

---

# 29. `/etc/fstab` fields

An entry has six fields:

```text

source mountpoint filesystem-type options dump pass

```

Example:

```text

UUID=1234-5678 /mnt/data ext4 defaults 0 2

```

---

## Field 1: Source

Examples:

```text

/dev/vg_data/lv_files

UUID=1234-5678

LABEL=data

```

Using a UUID is commonly preferable to relying only on a discovery-dependent device name.

---

## Field 2: Mount point

Example:

```text

/mnt/data

```

The directory must normally exist.

For swap, this field is commonly:

```text

none

```

---

## Field 3: Filesystem type

Examples:

```text

ext4

xfs

swap

vfat

```

---

## Field 4: Options

Example:

```text

defaults

```

Other options can control behavior such as:

- Read-only mounting.

- Whether programs can execute.

- Whether device files are interpreted.

- Whether set-user-ID bits are honored.

- Whether the mount is automatic.

Use only options you understand and that fit the filesystem.

---

## Field 5: Dump

Common value:

```text

0

```

This disables the historical dump-backup indicator.

---

## Field 6: Filesystem-check order

For the root filesystem:

```text

1

```

For other filesystems that should be checked:

```text

2

```

To disable automatic checking through this field:

```text

0

```

Swap entries normally use:

```text

0

```

---

# 30. Test `/etc/fstab`

## Verify syntax and references

Run:

```bash

sudo findmnt --verify --verbose

```

## What the command is for

This checks `/etc/fstab` and reports detected issues.

Always run it after editing `/etc/fstab` and before rebooting.

---

## Reload systemd configuration

Run:

```bash

sudo systemctl daemon-reload

```

## What the command does

Systemd generates mount and swap units based on `/etc/fstab`.

This command asks systemd to reread unit configuration.

---

## Mount all eligible entries

Run:

```bash

sudo mount -a

```

## What the command is for

This mounts eligible `/etc/fstab` entries that are not already mounted.

No output normally indicates success.

Fix all errors before rebooting.

---

# 31. Filesystem checking

## What is `fsck`?

`fsck` means:

```text

filesystem check

```

It is a front-end for filesystem-specific checking tools.

Examples include:

```text

fsck.ext4

xfs_repair

```

Different filesystems use different repair procedures.

---

## Journaling

A journaling filesystem records information about pending filesystem changes.

After a crash, the journal can help the filesystem recover to a consistent state more quickly than scanning and reconstructing every structure from scratch.

Journaling reduces recovery time but does not replace backups.

---

## Command: Check an ext filesystem

General form:

```bash

sudo fsck /dev/DEVICE

```

or:

```bash

sudo fsck.ext4 /dev/DEVICE

```

## Warning

Do not normally run filesystem repair on a mounted read-write filesystem.

Unmount it first unless the filesystem-specific documentation explicitly supports the intended operation.

Never run a generic repair command against XFS expecting ext-style behavior.

---

## XFS checking and repair

Check without modifying:

```bash

sudo xfs_repair -n /dev/DEVICE

```

## What the command does

```text

-n

```

Uses no-modify mode.

The filesystem generally must be unmounted for repair operations.

---

# 32. Swap

## What is swap?

Swap is storage used as an extension of virtual memory.

The kernel can move some memory pages from RAM to swap.

This can:

- Free RAM for active workloads.

- Prevent some sudden out-of-memory situations.

- Support hibernation in appropriately configured systems.

- Allow less-active pages to leave RAM.

---

## Swap tradeoff

Storage is much slower than RAM.

Heavy swap usage can cause severe performance degradation.

Swap is not a replacement for sufficient RAM.

A system under constant swap pressure may feel extremely slow.

---

# 33. Inspect swap

## Command: Show active swap

Run:

```bash

swapon --show

```

## What the command is for

This displays active swap devices and files.

The output can include:

- Name.

- Type.

- Size.

- Used amount.

- Priority.

---

## Command: Display memory and swap totals

Run:

```bash

free -h

```

Look at the row:

```text

Swap

```

---

## Command: Read swap from `/proc`

Run:

```bash

cat /proc/swaps

```

## What the command is for

This displays active swap areas using the kernel's proc interface.

---

# 34. Swap partition

## Create a partition

A partition can be created with `parted`.

General example:

```bash

sudo parted -s /dev/vdb mkpart primary linux-swap 5GiB 100%

```

## Warning

The exact start and end points depend on the real disk layout.

Inspect the disk first:

```bash

sudo parted /dev/vdb print free

```

---

## Create the swap signature

General form:

```bash

sudo mkswap /dev/SWAP_PARTITION

```

Example:

```bash

sudo mkswap /dev/vdb2

```

## What the command does

This creates a swap signature and UUID on the selected partition.

It does not activate the swap.

---

## Activate the swap

```bash

sudo swapon /dev/vdb2

```

## What the command does

This begins using the partition as swap immediately.

It does not automatically make activation persistent after reboot.

---

## Deactivate the swap

```bash

sudo swapoff /dev/vdb2

```

## What the command does

This stops using the selected partition as swap.

The kernel must be able to move any swapped pages elsewhere.

---

# 35. Swap file

## Create a swap file

Example sequence:

```bash

sudo fallocate -l 1G /swapfile

sudo chmod 600 /swapfile

sudo mkswap /swapfile

sudo swapon /swapfile

```

---

## Command: Allocate the file

```bash

sudo fallocate -l 1G /swapfile

```

## What the command does

```text

fallocate

```

Allocates space for a file.

```text

-l 1G

```

Requests a size of 1 GiB.

```text

/swapfile

```

Is the output path.

Filesystem support and swap-file restrictions must be considered.

---

## Command: Restrict permissions

```bash

sudo chmod 600 /swapfile

```

## What the command does

This gives read and write permissions only to the owner.

A swap file can contain memory pages, so broad access would be unsafe.

---

## Command: Add a swap signature

```bash

sudo mkswap /swapfile

```

This initializes the file as swap.

---

## Command: Activate it

```bash

sudo swapon /swapfile

```

This starts using the file as swap.

---

## Persistent swap-file entry

A corresponding `/etc/fstab` line can use:

```text

/swapfile none swap defaults 0 0

```

Validate `/etc/fstab` before rebooting.

---

# 36. Swap partition versus swap file

## Swap partition advantages

- Dedicated block-device region.

- Straightforward layout.

- Independent of filesystem allocation.

- Traditional configuration.

## Swap partition disadvantages

- Resizing may require repartitioning.

- Space is reserved even when swap is unused.

- Less flexible than a regular file.

## Swap-file advantages

- Easier to create and remove.

- Easier to resize in many setups.

- Does not require a separate partition.

## Swap-file disadvantages

- Depends on filesystem support and layout.

- Requires careful permissions.

- Some filesystems or configurations impose restrictions.

---

# 37. Swap and SSD wear

Swap writes contribute to storage writes.

On SSDs, all writes contribute to flash wear.

However, whether swap creates a meaningful lifetime concern depends on:

- How much swapping occurs.

- Drive endurance.

- Workload.

- Available RAM.

- Compression and memory-management behavior.

- Storage controller behavior.

The larger practical concern on a heavily swapping interactive system is often performance.

Monitor actual swap usage rather than assuming that any configured swap is automatically harmful.

---

# 38. Persistent swap

## UUID-based fstab entry

Get the swap UUID:

```bash

sudo blkid /dev/SWAP_DEVICE

```

Add an entry resembling:

```text

UUID=ACTUAL_SWAP_UUID none swap defaults 0 0

```

Do not copy an example UUID.

Use the actual value from your VM.

---

## Activate all fstab swap entries

Run:

```bash

sudo swapon -a

```

## What the command does

```text

-a

```

Activates eligible swap entries from `/etc/fstab`.

---

## Disable all swap

Run:

```bash

sudo swapoff -a

```

## What the command does

This attempts to disable all active swap.

## Warning

This may fail or cause severe memory pressure if RAM cannot hold the currently swapped pages.

Do not use it casually on a memory-constrained system.

---

# 39. Swappiness

## What is swappiness?

Swappiness is a virtual-memory tuning parameter that influences the kernel's willingness to move memory pages to swap relative to reclaiming other memory.

It is not a precise percentage of RAM at which swapping begins.

It should not be interpreted as:

```text

Start swapping when RAM usage reaches this percentage.

```

The kernel's decision depends on workload and memory-reclaim conditions.

---

## Read the current value

Run:

```bash

sysctl vm.swappiness

```

## What the command is for

This displays the current swappiness setting.

You can also read it directly:

```bash

cat /proc/sys/vm/swappiness

```

---

## Temporarily change swappiness

General form:

```bash

sudo sysctl -w vm.swappiness=VALUE

```

Example:

```bash

sudo sysctl -w vm.swappiness=20

```

## What the command does

```text

sysctl

```

Reads or modifies kernel parameters.

```text

-w

```

Writes a new value.

```text

vm.swappiness=20

```

Sets the runtime parameter.

## Important

Do not put spaces around the equals sign.

Correct:

```text

vm.swappiness=20

```

Incorrect:

```text

vm.swappiness = 20

```

This runtime setting may be lost after reboot.

---

## Persistent swappiness

Create a configuration file:

```bash

sudo nano /etc/sysctl.d/99-swappiness.conf

```

Add:

```text

vm.swappiness=20

```

Apply sysctl configuration:

```bash

sudo sysctl --system

```

## Important

There is no universally correct swappiness value.

Do not change it merely because a random optimization guide recommends a number.

Measure the workload and understand the tradeoff.

---

# 40. Storage inspection command summary

## Show disks and relationships

```bash

lsblk

```

## Show filesystems and UUIDs

```bash

lsblk -f

sudo blkid

```

## Show mounted filesystems

```bash

findmnt

```

## Show filesystem capacity

```bash

df -hT

```

## Show directory space usage

```bash

du -sh /PATH

```

## Show partition tables

```bash

sudo parted -l

```

## Show LVM physical volumes

```bash

sudo pvs

```

## Show LVM volume groups

```bash

sudo vgs

```

## Show LVM logical volumes

```bash

sudo lvs

```

## Show active swap

```bash

swapon --show

```

## Show memory and swap totals

```bash

free -h

```

## Show Device Mapper devices

```bash

sudo dmsetup ls --tree

```

---

# 41. Safe inspection sequence

Use this sequence before modifying storage.

## Step 1: Identify all block devices

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS

```

## Step 2: Identify the root filesystem

```bash

findmnt /

```

## Step 3: Identify active swap

```bash

swapon --show

```

## Step 4: Inspect partition tables

```bash

sudo parted -l

```

## Step 5: Inspect LVM

```bash

sudo pvs

sudo vgs

sudo lvs

```

## Step 6: Inspect mounted filesystems

```bash

findmnt

df -hT

```

## Step 7: Check persistent configuration

```bash

cat /etc/fstab

cat /etc/crypttab

```

Only after all these checks should you decide which device is safe to modify.

---

# 42. Common mistakes

## Mistake 1: Formatting the wrong device

Incorrect storage assumptions can destroy the root filesystem.

Always check:

```bash

lsblk

findmnt /

```

before running `mkfs`, `pvcreate`, `mkswap`, or `parted mklabel`.

---

## Mistake 2: Confusing a disk with a partition

Example:

```text

/dev/vdb

```

is a disk.

```text

/dev/vdb1

```

is a partition.

Formatting the whole disk when the intention was to format one partition destroys a different layer than intended.

---

## Mistake 3: Confusing UUID and PARTUUID

```text

UUID

```

normally identifies a filesystem or swap signature.

```text

PARTUUID

```

identifies a partition-table entry.

Use the identifier appropriate for the configuration.

---

## Mistake 4: Creating a filesystem on the physical volume

In an LVM layout, the filesystem normally belongs on the logical volume:

```text

/dev/VOLUME_GROUP/LOGICAL_VOLUME

```

not directly on the LVM physical volume.

---

## Mistake 5: Mounting without adding an fstab entry

A manual mount:

```bash

sudo mount /dev/DEVICE /mnt/data

```

does not normally survive reboot.

Persistent mounts require an appropriate `/etc/fstab` entry or another mount-management mechanism.

---

## Mistake 6: Editing `/etc/fstab` without testing

Always run:

```bash

sudo findmnt --verify --verbose

sudo mount -a

```

before rebooting.

---

## Mistake 7: Assuming `mkswap` enables swap

This creates the swap signature:

```bash

sudo mkswap /dev/DEVICE

```

This activates it:

```bash

sudo swapon /dev/DEVICE

```

These are separate steps.

---

## Mistake 8: Assuming `pvcreate` creates a filesystem

`pvcreate` initializes LVM metadata.

It does not create:

- A volume group.

- A logical volume.

- A filesystem.

- A mount point.

---

## Mistake 9: Shrinking XFS

XFS cannot be shrunk.

Do not attempt to reduce an XFS filesystem with generic ext4 procedures.

---

## Mistake 10: Running filesystem repair while mounted

Filesystem repair usually requires the filesystem to be unmounted.

Always consult the filesystem-specific documentation and verify the mount state:

```bash

findmnt /dev/DEVICE

```

---

# 43. Final conceptual summary

## Page cache

RAM used by the kernel for caching file data and buffering some storage operations.

## Partition

A defined range of sectors on a disk.

## MBR

An older partition-table format with significant historical limitations.

## GPT

A modern partition-table format with redundant metadata and partition identifiers.

## Udev

The userspace device manager that responds to device events and manages device nodes and related properties.

## PARTUUID

An identifier for a partition-table entry.

## UUID

An identifier stored in filesystem or swap metadata.

## LUKS

A standardized format for encrypted Linux block devices.

## `/etc/crypttab`

Persistent configuration for encrypted block-device mappings.

## LVM physical volume

A block device initialized for use by LVM.

## LVM volume group

A storage pool made from one or more physical volumes.

## LVM logical volume

A virtual block device allocated from a volume group.

## Filesystem

A structure for storing and organizing files, directories, and metadata.

## Mount point

The directory where a filesystem becomes accessible.

## `/etc/fstab`

Persistent configuration for filesystems and swap.

## `fsck`

A front-end for filesystem checking tools.

## Journaling

A method of recording pending filesystem changes to improve recovery after interruption.

## Swap

Storage used to hold some virtual-memory pages.

## Swappiness

A kernel parameter influencing memory-reclaim and swap behavior.

---

# 44. Most important commands

## Inspect storage

```bash

lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS

```

## Inspect mounts

```bash

findmnt

df -hT

```

## Inspect partitions

```bash

sudo parted -l

```

## Inspect LVM

```bash

sudo pvs

sudo vgs

sudo lvs

```

## Inspect swap

```bash

swapon --show

free -h

```

## Inspect persistent storage configuration

```bash

cat /etc/fstab

cat /etc/crypttab

```

## Validate `/etc/fstab`

```bash

sudo findmnt --verify --verbose

```

## Display swappiness

```bash

sysctl vm.swappiness

```

## Most important safety rule

Before any destructive command, identify the device and confirm that it is not the root disk:

```bash

lsblk

findmnt /

```