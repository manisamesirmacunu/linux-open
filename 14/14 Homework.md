## Assignment Objectives

The homework requires the following:

1. Create `/home/hulyao/ics0021/14`.
2. Add the kernel argument `ipv6.disable=1`.
3. Reboot the VM so the kernel argument takes effect.
4. Verify that IPv6 is disabled.
5. Unpack the initramfs for the currently running kernel into:

```text
/home/hulyao/ics0021/14/initramfs-unpacked/
```

6. Verify that the extracted filesystem tree contains directories such as `usr`.
7. Verify that the extracted `init` program exists and is executable.
8. Check the homework feedback.

---

# Current Feedback Explained

The current feedback says:

```text
live kernel command line contains ipv6.disable=1: 0/1
IPv6 disabled by the kernel: 0/1
initramfs filesystem tree unpacked: 0/2
unpacked init program present: 0/1
```

This means:

- `ipv6.disable=1` was not used during the current boot.
- IPv6 is currently enabled.
- The initramfs has not been unpacked.
- The required extracted `init` program does not exist yet.

The current kernel command line is:

```text
BOOT_IMAGE=(hd0,gpt3)/vmlinuz-5.14.0-570.17.1.el9_6.x86_64 console=ttyS0,115200n8 no_timer_check crashkernel=1G-4G:192M,4G-64G:256M,64G-:512M net.ifnames=0 root=UUID=9e80229d-48ee-4412-ae76-c18439c52af8
```

Notice that it does **not** contain:

```text
ipv6.disable=1
```

The current IPv6 disable parameter is:

```text
0
```

- `0` means IPv6 is enabled.
- `1` means IPv6 is disabled.

---

# Important Safety Warning

> [!warning]
> Run all commands in the SSH terminal connected to the school Linux VM.
>
> Be especially careful with the `grubby` command because it changes the VM's boot configuration.
>
> Copy the commands exactly. Do not manually edit `/etc/default/grub` or `grub.cfg`.

---

# Part 1: Create the Homework Directory

## Command

```bash
mkdir -p ~/ics0021/14
```

## Explanation

### `mkdir`

`mkdir` means **make directory**. It creates directories.

### `-p`

The `-p` argument means **parents**.

It tells `mkdir` to:

- Create any missing parent directories.
- Create `ics0021` if it does not exist.
- Create `14` inside `ics0021`.
- Not report an error if the directories already exist.

### `~`

The tilde represents the current user's home directory.

For the user `hulyao`:

```text
~
```

expands to:

```text
/home/hulyao
```

Therefore:

```text
~/ics0021/14
```

means:

```text
/home/hulyao/ics0021/14
```

The assignment says that the feedback file will be created after this directory exists.

## Verify the Directory

```bash
ls -ld ~/ics0021/14
```

### Explanation

- `ls` lists files or directories.
- `-l` uses the long format, showing permissions, owner, group, size, date, and name.
- `-d` displays information about the directory itself instead of displaying its contents.
- `~/ics0021/14` is the directory being inspected.

---

# Part 2: Identify the Running Kernel

## Command

```bash
uname -r
```

## Explanation

### `uname`

`uname` displays information about the operating system and kernel.

### `-r`

The `-r` argument displays the release number of the currently running kernel.

Based on the feedback, the output should currently be similar to:

```text
5.14.0-570.17.1.el9_6.x86_64
```

The assignment requires the initramfs belonging to the **running kernel**, so this command is important.

---

# Part 3: Check the Current Boot State

## Display the Live Kernel Command Line

```bash
cat /proc/cmdline
```

## Explanation

### `cat`

`cat` reads a file and displays its contents.

### `/proc/cmdline`

`/proc/cmdline` is a virtual file created by the kernel.

It shows the arguments that were passed to the currently running kernel during boot.

Before completing the task, `ipv6.disable=1` is missing.

## Check the Current IPv6 Disable Value

```bash
cat /sys/module/ipv6/parameters/disable
```

## Explanation

### `/sys`

`/sys` is a virtual filesystem exposing information about the currently running kernel, modules, devices, and drivers.

### `/sys/module/ipv6`

This directory contains information about the kernel's IPv6 functionality.

### `parameters/disable`

This file contains the current value of the IPv6 `disable` parameter.

Possible values:

```text
0 = IPv6 is not disabled
1 = IPv6 is disabled
```

The current feedback shows:

```text
0
```

---

# Part 4: Inspect the Existing Kernel Boot Entries

## Command

```bash
sudo grubby --info=ALL
```

## Explanation

### `sudo`

`sudo` runs a command with root or administrator privileges.

Bootloader configuration requires administrative privileges.

### `grubby`

`grubby` manages the kernel boot entries used on RHEL-family systems.

It can:

- Display kernel boot entries.
- Add kernel arguments.
- Remove kernel arguments.
- Change the default kernel.

### `--info=ALL`

This argument means:

- `--info` asks `grubby` to display information about kernel boot entries.
- `ALL` asks it to display every installed kernel entry.

Each entry should include information such as:

```text
index=
kernel=
args=
root=
initrd=
title=
```

The important field for this homework is:

```text
args=
```

That field contains the arguments passed to the kernel.

---

# Part 5: Add the IPv6 Disable Argument

## Command

```bash
sudo grubby --update-kernel=ALL --args="ipv6.disable=1"
```

## Explanation

### `sudo`

Runs the command with root privileges.

### `grubby`

Manages the system's kernel boot entries.

### `--update-kernel=ALL`

This consists of:

- `--update-kernel` tells `grubby` to modify kernel boot entries.
- `ALL` means to modify all installed kernel boot entries.

Using `ALL` makes sure the argument is present even if the VM boots another installed kernel entry.

### `--args="ipv6.disable=1"`

The `--args` argument tells `grubby` to add a kernel command-line argument.

The argument being added is:

```text
ipv6.disable=1
```

Its components are:

- `ipv6.disable` is the name of the kernel parameter.
- `=` assigns a value to the parameter.
- `1` tells the kernel to disable IPv6.

### Quotation marks

The quotation marks keep the complete kernel argument together as one shell argument.

> [!important]
> This command changes the configuration used during the next boot.
>
> It does not modify the kernel that is already running. You must reboot before the argument appears in `/proc/cmdline`.

---

# Part 6: Verify the Configuration Before Rebooting

## Show All Boot Entries Again

```bash
sudo grubby --info=ALL
```

Look at each `args=` line. It should contain:

```text
ipv6.disable=1
```

## Focused Verification

```bash
sudo grubby --info=ALL | grep -F 'ipv6.disable=1'
```

## Explanation

### `|`

The vertical bar is called a **pipe**.

It sends the output of the command on the left into the command on the right.

In this command:

1. `grubby` displays all boot entries.
2. The pipe sends that output to `grep`.
3. `grep` searches for `ipv6.disable=1`.

### `grep`

`grep` searches input for matching text.

### `-F`

`-F` means **fixed string**.

It tells `grep` to treat `ipv6.disable=1` as ordinary text rather than as a regular expression.

### `'ipv6.disable=1'`

This is the exact string being searched for.

## Expected Result

One or more lines containing the following should appear:

```text
ipv6.disable=1
```

> [!warning]
> Do not reboot if the verification command produces no output.
>
> First check that the `grubby` command was copied correctly.

---

# Part 7: Reboot the VM

## Command

```bash
sudo reboot
```

## Explanation

### `sudo`

Runs the reboot operation with root privileges.

### `reboot`

Stops the current operating system session and restarts the VM.

The SSH connection will close during the reboot. This is expected.

Wait for the VM to finish booting and reconnect through SSH.

---

# Part 8: Verify IPv6 After Rebooting

Run these commands only after reconnecting to the VM.

## Verify the Live Kernel Command Line

```bash
cat /proc/cmdline
```

The output must contain:

```text
ipv6.disable=1
```

This satisfies the first rubric item:

```text
live kernel command line contains ipv6.disable=1
```

## Search Only for the Required Argument

```bash
grep -o 'ipv6.disable=1' /proc/cmdline
```

## Explanation

### `grep`

Searches a file for matching text.

### `-o`

The `-o` argument means **only matching**.

It displays only the exact text that matched instead of displaying the entire line.

### `'ipv6.disable=1'`

This is the text being searched for.

### `/proc/cmdline`

This is the live command line of the currently running kernel.

## Expected Output

```text
ipv6.disable=1
```

---

## Verify the Kernel IPv6 Parameter

```bash
cat /sys/module/ipv6/parameters/disable
```

## Expected Output

```text
1
```

This satisfies the second rubric item:

```text
IPv6 disabled by the kernel
```

---

## Verify That No IPv6 Addresses Exist

```bash
ip -6 addr
```

## Explanation

### `ip`

`ip` displays and manages networking information.

It can work with:

- Network interfaces.
- IP addresses.
- Routes.
- Neighbours.
- Other network settings.

### `-6`

The `-6` argument restricts the command to the IPv6 address family.

### `addr`

`addr` is short for **address**.

It asks `ip` to display network-interface address information.

## Expected Result

The command should show no IPv6 addresses.

There should be no lines beginning with:

```text
inet6
```

## Additional Focused Check

```bash
ip -6 addr | grep inet6
```

If IPv6 is disabled, this command should produce no output.

- `ip -6 addr` displays IPv6 address information.
- `|` sends that output to `grep`.
- `grep inet6` searches for configured IPv6 address lines.
- No output means no `inet6` address line was found.

---

# Part 9: Locate the Running Kernel's Initramfs

## Display the Required Initramfs Path

```bash
echo "/boot/initramfs-$(uname -r).img"
```

## Explanation

### `echo`

`echo` prints text in the terminal.

### `$(...)`

`$(...)` is called **command substitution**.

The shell:

1. Runs the command inside the parentheses.
2. Captures its output.
3. Inserts that output into the surrounding command.

### `$(uname -r)`

This runs:

```bash
uname -r
```

and inserts the running kernel version.

For example:

```text
/boot/initramfs-5.14.0-570.17.1.el9_6.x86_64.img
```

### `.img`

This is the filename extension used by the initramfs image.

---

## Confirm That the Initramfs Exists

```bash
ls -lh "/boot/initramfs-$(uname -r).img"
```

## Explanation

### `ls`

Lists the specified file.

### `-l`

Uses the long format and shows permissions, owner, group, size, date, and filename.

### `-h`

Means **human-readable**.

It displays the size using units such as kilobytes or megabytes rather than only bytes.

### Quotation marks

The quotation marks ensure the generated path is treated as one argument.

You should see one initramfs image file.

---

# Part 10: Create a Clean Extraction Directory

## Remove the Old Empty or Incomplete Directory

```bash
rm -rf ~/ics0021/14/initramfs-unpacked
```

## Explanation

### `rm`

`rm` removes files and directories.

### `-r`

`-r` means **recursive**.

It allows `rm` to remove a directory and everything inside it.

### `-f`

`-f` means **force**.

It prevents confirmation prompts and does not report an error if the directory does not exist.

### Target path

Only this directory is removed:

```text
/home/hulyao/ics0021/14/initramfs-unpacked
```

> [!danger]
> `rm -rf` can delete large amounts of data if the path is typed incorrectly.
>
> Copy this exact command. Do not replace the path with `/`, `~`, or another directory.

---

## Recreate the Extraction Directory

```bash
mkdir -p ~/ics0021/14/initramfs-unpacked
```

## Explanation

- `mkdir` creates the directory.
- `-p` creates missing parent directories and does not report an error if they already exist.

---

## Enter the Extraction Directory

```bash
cd ~/ics0021/14/initramfs-unpacked
```

## Explanation

### `cd`

`cd` means **change directory**.

It changes the shell's current working directory.

This is important because `lsinitrd --unpack` extracts files into the directory from which it is run.

---

## Verify the Current Directory

```bash
pwd
```

## Explanation

### `pwd`

`pwd` means **print working directory**.

It displays the full path of the current directory.

## Required Output

```text
/home/hulyao/ics0021/14/initramfs-unpacked
```

Do not perform the extraction until `pwd` shows this exact directory.

---

# Part 11: Inspect the Initramfs Before Extracting It

## Command

```bash
lsinitrd "/boot/initramfs-$(uname -r).img" | less
```

## Explanation

### `lsinitrd`

`lsinitrd` is a command designed to inspect initramfs images.

The assignment hints that the image may contain multiple archives, so a tool designed for initramfs images should be used instead of manually piping the image directly into `cpio`.

### `"/boot/initramfs-$(uname -r).img"`

This selects the initramfs belonging to the currently running kernel.

### `|`

The pipe sends the output from `lsinitrd` to `less`.

### `less`

`less` displays long output one screen at a time.

Useful keys inside `less`:

- `Space` moves forward one screen.
- `b` moves backward one screen.
- `/init` searches for `init`.
- `n` goes to the next search result.
- `q` exits `less`.

Press:

```text
q
```

when finished exploring.

---

# Part 12: Unpack the Initramfs

## First Confirm the Current Directory

```bash
pwd
```

The output must be:

```text
/home/hulyao/ics0021/14/initramfs-unpacked
```

## Extraction Command

```bash
lsinitrd --unpack "/boot/initramfs-$(uname -r).img"
```

## Explanation

### `lsinitrd`

Reads and understands the structure of the initramfs image.

### `--unpack`

The `--unpack` argument tells `lsinitrd` to extract the contents instead of only listing them.

The contents are extracted into the **current working directory**.

That is why it was necessary to run:

```bash
cd ~/ics0021/14/initramfs-unpacked
```

before running the extraction.

### `"/boot/initramfs-$(uname -r).img"`

This is the initramfs image for the currently running kernel.

### Why `sudo` Is Not Used

The initramfs should normally be readable by the regular user.

Running the extraction without `sudo` also means the extracted files belong to `hulyao`, making them easier to inspect and remove.

> [!note]
> The extraction command may complete without printing much output.
>
> That does not automatically mean it failed. Use the verification commands below.

---

# Part 13: Verify the Extracted Filesystem Tree

## List the Top-Level Entries

```bash
ls -la ~/ics0021/14/initramfs-unpacked
```

## Explanation

### `ls`

Lists the directory contents.

### `-l`

Uses the detailed long listing format.

### `-a`

Includes hidden items whose names begin with a dot.

## Expected Contents

The exact contents may vary, but the extracted directory should contain a filesystem tree with entries such as:

```text
etc
init
proc
run
sys
sysroot
usr
```

The assignment specifically expects a directory such as:

```text
/home/hulyao/ics0021/14/initramfs-unpacked/usr
```

---

## Verify the `usr` Directory

```bash
ls -ld ~/ics0021/14/initramfs-unpacked/usr
```

## Explanation

- `ls` displays directory information.
- `-l` displays detailed information.
- `-d` displays information about `usr` itself rather than listing everything inside it.

The command should display information about the `usr` directory.

---

## Count the Extracted Entries

```bash
find ~/ics0021/14/initramfs-unpacked | wc -l
```

## Explanation

### `find`

`find` recursively lists:

- The starting directory.
- Files inside it.
- Subdirectories.
- Entries inside those subdirectories.

### `|`

The pipe sends the paths printed by `find` to `wc`.

### `wc`

`wc` means **word count**, but it can count lines, words, and bytes.

### `-l`

`-l` tells `wc` to count lines.

Because `find` prints one path per line, this gives the number of discovered entries.

The result should be much greater than `0`.

---

# Part 14: Verify the Extracted `init` Program

## Display the `init` Entry

```bash
ls -l ~/ics0021/14/initramfs-unpacked/init
```

## Explanation

The `init` program is used during the early part of the Linux boot process.

The homework rubric requires:

```text
unpacked init program present
```

If the path exists, `ls -l` displays information about it.

---

## Check Whether `init` Is Executable

```bash
test -x ~/ics0021/14/initramfs-unpacked/init
```

## Explanation

### `test`

`test` evaluates a condition.

It normally does not print anything. It communicates success or failure through its exit status.

### `-x`

The `-x` argument checks whether the specified path exists and is executable.

---

## Display the Result of the Test

Immediately after `test -x`, run:

```bash
echo $?
```

## Explanation

### `$?`

`$?` contains the exit status of the most recently executed command.

### `echo`

`echo` prints that exit status.

Possible results:

```text
0 = the test succeeded
nonzero = the test failed
```

Expected result:

```text
0
```

---

## Combined Executable Check

```bash
test -x ~/ics0021/14/initramfs-unpacked/init && echo "init exists and is executable"
```

## Explanation

### `&&`

`&&` means:

> Run the command on the right only if the command on the left succeeds.

The command performs these steps:

1. `test -x` checks whether `init` exists and is executable.
2. If the check succeeds, `echo` prints the success message.

Expected output:

```text
init exists and is executable
```

---

## Identify What Kind of File `init` Is

```bash
file ~/ics0021/14/initramfs-unpacked/init
```

## Explanation

### `file`

`file` examines a file and reports its type.

The extracted `init` might be:

- An executable program.
- A shell script.
- A symbolic link.

---

# Part 15: Explore the Extracted Initramfs

The assignment asks you to explore its contents.

## Display the First 50 Paths

```bash
find ~/ics0021/14/initramfs-unpacked | head -n 50
```

## Explanation

### `find`

Recursively lists the extracted filesystem.

### `head`

`head` displays the beginning of input.

### `-n 50`

Displays the first 50 lines.

---

## Explore the `usr` Directory

```bash
ls -la ~/ics0021/14/initramfs-unpacked/usr
```

## Explore Executable Directories

```bash
ls -la ~/ics0021/14/initramfs-unpacked/usr/bin
```

```bash
ls -la ~/ics0021/14/initramfs-unpacked/usr/sbin
```

Some paths may be symbolic links or may differ depending on the installed system.

---

## Explore Configuration Files

```bash
find ~/ics0021/14/initramfs-unpacked/etc -maxdepth 2 -type f | head -n 50
```

## Explanation

### `find .../etc`

Searches inside the extracted `etc` directory.

### `-maxdepth 2`

Searches no more than two directory levels below `etc`.

### `-type f`

Displays only regular files.

### `| head -n 50`

Limits the displayed output to the first 50 paths.

---

## Search for Dracut Files

```bash
find ~/ics0021/14/initramfs-unpacked -iname '*dracut*' | head -n 50
```

## Explanation

### `-iname`

Searches by name without distinguishing between uppercase and lowercase letters.

### `'*dracut*'`

This pattern matches filenames containing `dracut`.

The `*` character is a wildcard:

- The first `*` allows any text before `dracut`.
- The second `*` allows any text after `dracut`.

The pattern is quoted so that the shell passes it directly to `find`.

---

# Part 16: Check the Homework Feedback

## Command

```bash
cat ~/ics0021/14/feedback.txt
```

## Explanation

- `cat` prints the file's contents.
- `~` expands to `/home/hulyao`.
- The full path is `/home/hulyao/ics0021/14/feedback.txt`.

The feedback should eventually change from:

```text
0/5
```

to passing results after the grader checks the system.

## Continuously Monitor the Feedback

```bash
watch -n 2 cat ~/ics0021/14/feedback.txt
```

## Explanation

### `watch`

`watch` repeatedly runs another command and displays its output.

### `-n 2`

Runs the command every two seconds.

### `cat ~/ics0021/14/feedback.txt`

This is the command that `watch` repeats.

Press:

```text
Ctrl+C
```

to stop `watch`.

---

# Complete Command Sequence

## Stage 1: Create the Homework Directory

```bash
mkdir -p ~/ics0021/14
ls -ld ~/ics0021/14
```

## Stage 2: Inspect the Current State

```bash
uname -r
cat /proc/cmdline
cat /sys/module/ipv6/parameters/disable
sudo grubby --info=ALL
```

## Stage 3: Add the Kernel Argument

```bash
sudo grubby --update-kernel=ALL --args="ipv6.disable=1"
sudo grubby --info=ALL | grep -F 'ipv6.disable=1'
```

Only continue if the final command shows `ipv6.disable=1`.

## Stage 4: Reboot

```bash
sudo reboot
```

Wait for the VM to boot and then reconnect through SSH.

## Stage 5: Verify IPv6 After Rebooting

```bash
cat /proc/cmdline
grep -o 'ipv6.disable=1' /proc/cmdline
cat /sys/module/ipv6/parameters/disable
ip -6 addr
```

Required results:

- `/proc/cmdline` contains `ipv6.disable=1`.
- `grep` prints `ipv6.disable=1`.
- The IPv6 disable parameter contains `1`.
- `ip -6 addr` shows no IPv6 addresses.

## Stage 6: Locate the Initramfs

```bash
uname -r
echo "/boot/initramfs-$(uname -r).img"
ls -lh "/boot/initramfs-$(uname -r).img"
```

## Stage 7: Prepare the Extraction Directory

```bash
rm -rf ~/ics0021/14/initramfs-unpacked
mkdir -p ~/ics0021/14/initramfs-unpacked
cd ~/ics0021/14/initramfs-unpacked
pwd
```

Required `pwd` output:

```text
/home/hulyao/ics0021/14/initramfs-unpacked
```

## Stage 8: Unpack the Initramfs

```bash
lsinitrd --unpack "/boot/initramfs-$(uname -r).img"
```

## Stage 9: Verify the Extraction

```bash
ls -la ~/ics0021/14/initramfs-unpacked
ls -ld ~/ics0021/14/initramfs-unpacked/usr
ls -l ~/ics0021/14/initramfs-unpacked/init
test -x ~/ics0021/14/initramfs-unpacked/init && echo "init exists and is executable"
find ~/ics0021/14/initramfs-unpacked | wc -l
```

## Stage 10: Check Feedback

```bash
cat ~/ics0021/14/feedback.txt
```

---

# Final Rubric Checklist

## Live kernel command line contains `ipv6.disable=1`

```bash
grep -o 'ipv6.disable=1' /proc/cmdline
```

Expected:

```text
ipv6.disable=1
```

## IPv6 is disabled by the kernel

```bash
cat /sys/module/ipv6/parameters/disable
```

Expected:

```text
1
```

Also run:

```bash
ip -6 addr
```

Expected: no IPv6 addresses.

## Initramfs filesystem tree is unpacked

```bash
ls -ld ~/ics0021/14/initramfs-unpacked/usr
```

Expected: the `usr` directory exists.

```bash
find ~/ics0021/14/initramfs-unpacked | wc -l
```

Expected: many entries rather than `0`.

## Extracted `init` exists

```bash
ls -l ~/ics0021/14/initramfs-unpacked/init
```

Expected: information about `init` is displayed.

## Extracted `init` is executable

```bash
test -x ~/ics0021/14/initramfs-unpacked/init && echo "init exists and is executable"
```

Expected:

```text
init exists and is executable
```

---

# Removing the Kernel Argument Later

Do not do this until the homework has been graded.

## Remove the Argument

```bash
sudo grubby --update-kernel=ALL --remove-args="ipv6.disable=1"
```

## Explanation

### `--update-kernel=ALL`

Updates all installed kernel boot entries.

### `--remove-args="ipv6.disable=1"`

Removes the specified kernel argument.

## Reboot After Removing It

```bash
sudo reboot
```

The removal takes effect after rebooting.