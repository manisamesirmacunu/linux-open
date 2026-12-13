# 2. Where to run the commands

Unless stated otherwise, run every command in a **Linux terminal on your course VM**.

Do not enter these commands:

- Inside Obsidian

- Inside Python

- Inside Vim unless editing a file

- Inside MySQL

- In Windows Command Prompt

If you use SSH to connect to the course VM, run the SSH command on your own computer:

```bash

ssh YOUR_USERNAME@COURSE_VM_ADDRESS

```

After connecting, run the remaining commands inside that SSH session.

---

# 3. Create a safe practice directory

Do not experiment with permissions inside `/etc`, `/usr`, or other system directories.

Create a practice directory in your home directory:

```bash

mkdir -p ~/week4-practice

```

## Where to use it

Run in the course VM terminal.

## What the command does

- `mkdir` creates a directory.

- `-p` prevents an error if it already exists.

- `~` means your home directory.

- `week4-practice` is the practice directory.

Move into it:

```bash

cd ~/week4-practice

```

## What the command does

Changes the current directory to the practice directory.

Confirm your location:

```bash

pwd

```

## What the command does

Displays the absolute path of the current directory.

Expected form:

```text

/home/YOUR_USERNAME/week4-practice

```

---

# 4. Linux file types

Linux uses paths for ordinary files, directories, devices, sockets, pipes, and other system objects.

The first character in `ls -l` identifies the entry type.

| Type | First character | Meaning |

|---|---:|---|

| Regular file | `-` | Text, data, executable code, or other ordinary content |

| Directory | `d` | Contains names referring to files and directories |

| Symbolic link | `l` | Refers to another path |

| Block device | `b` | Block-oriented device, such as a disk |

| Character device | `c` | Character-stream device, such as a terminal |

| Socket | `s` | Local or network inter-process communication endpoint |

| Named pipe | `p` | Communication channel between processes |

---

# 5. Inspect an ordinary file with `ls -l`

Create a practice file:

```bash

touch report.txt

```

## Where to use it

Run inside:

```text

~/week4-practice

```

## What the command does

`touch` creates an empty file if it does not already exist.

If the file already exists, `touch` updates its timestamps without replacing its content.

Inspect it:

```bash

ls -l report.txt

```

## What the command does

Displays detailed information about `report.txt`.

Example format:

```text

-rw-r--r--. 1 student student 0 Dec 10 14:00 report.txt

```

The parts mean:

```text

-          file type

rw-        owner permissions

r--        group permissions

r--        other permissions

1          hard-link count

student    owning user

student    owning group

0          size in bytes

...        modification time

report.txt filename

```

The first character is `-`, so this is a regular file.

---

# 6. Inspect a directory

Create a directory:

```bash

mkdir practice-directory

```

Inspect it:

```bash

ls -ld practice-directory

```

## What the command does

- `ls -l` requests detailed output.

- `-d` displays information about the directory itself.

- Without `-d`, `ls` would list the directory's contents.

Example beginning:

```text

drwxr-xr-x

```

The first character is `d`, so the entry is a directory.

---

# 7. Create and inspect a symbolic link

Create a link:

```bash

ln -s report.txt report-link

```

## What the command does

- `ln` creates links.

- `-s` requests a symbolic link.

- `report.txt` is the target.

- `report-link` is the new link name.

Inspect it:

```bash

ls -l report-link

```

Expected format:

```text

lrwxrwxrwx ... report-link -> report.txt

```

The first character is `l`, indicating a symbolic link.

The arrow shows the stored target path.

Check the link's target:

```bash

readlink report-link

```

## What the command does

Displays the target stored in the symbolic link.

Expected output:

```text

report.txt

```

Resolve the complete path:

```bash

readlink -f report-link

```

## What the command does

- `-f` follows the link and resolves the absolute target path.

- The result should end in `week4-practice/report.txt`.

---

# 8. Inspect device files

List an example character device:

```bash

ls -l /dev/null

```

## What the command does

Displays information about `/dev/null`.

The first character should be:

```text

c

```

This means it is a character device.

List likely block devices:

```bash

ls -l /dev | grep '^b'

```

## What the command does

- `ls -l /dev` lists device entries.

- `|` sends the output to `grep`.

- `grep '^b'` selects lines beginning with `b`.

The result depends on the VM. It may show available block-device files, or it may produce no output in a restricted environment.

> [!warning]

> Inspect device files only.

>

> Do not write to arbitrary block devices because doing so can destroy filesystems or data.

---

# 9. Create and inspect a named pipe

Create a named pipe:

```bash

mkfifo practice-pipe

```

## What the command does

`mkfifo` creates a named pipe, also called a FIFO.

Inspect it:

```bash

ls -l practice-pipe

```

The first character should be:

```text

p

```

Do not use:

```bash

cat practice-pipe

```

by itself during this basic inspection because it can wait for another process to send data.

Remove the practice pipe later with:

```bash

rm practice-pipe

```

---

# 10. Identify sockets

Sockets are often created dynamically by applications or system services.

Search for sockets under `/run`:

```bash

sudo find /run -type s -print 2>/dev/null | head

```

## What the command does

- `sudo` allows inspection of otherwise protected paths.

- `find /run` searches runtime-state directories.

- `-type s` selects sockets.

- `-print` prints their paths.

- `2>/dev/null` hides permission-related error messages.

- `| head` displays only the beginning of the output.

Inspect one returned path with:

```bash

sudo ls -l SOCKET_PATH

```

Replace `SOCKET_PATH` with an actual result.

The first character should be:

```text

s

```

Do not remove or modify system sockets.

---

# 11. Read, write, and execute permissions

Permissions are evaluated for three classes:

| Symbol | Class |

|---|---|

| `u` | User who owns the file |

| `g` | Members of the owning group |

| `o` | Others |

| `a` | All three classes |

The GNU symbolic-mode syntax uses `u`, `g`, `o`, or `a`, followed by an operation and permissions. `+` adds permissions, `-` removes permissions, and `=` replaces that class's current permissions. 【2-fd088d】【3-7d39aa】

Basic permissions:

| Symbol | Number | On a regular file |

|---|---:|---|

| `r` | 4 | Read contents |

| `w` | 2 | Modify contents |

| `x` | 1 | Execute as a program |

---

# 12. Directory permission meanings

Directory permissions have different practical meanings.

| Permission | On a directory |

|---|---|

| `r` | Read or list the names stored in the directory |

| `w` | Create, remove, and rename directory entries |

| `x` | Traverse the directory and access named entries |

Permissions combine.

For example, listing useful metadata for entries normally requires both read and execute access to the directory.

> [!important]

> Whether a user can remove a file is mainly controlled by permissions on the file's parent directory, not the file's own write bit.

---

# 13. Understand a permission string

Example:

```text

-rwxr-xr--

```

Break it into parts:

```text

-    rwx    r-x    r--

|     |      |      |

type owner  group  others

```

Meaning:

- `-` = regular file

- Owner has read, write, and execute

- Group has read and execute

- Others have read only

---

# 14. Numeric permission notation

Each permission has a numeric value:

```text

read    = 4

write   = 2

execute = 1

```

Add the permissions for each class:

| Permission | Calculation | Number |

|---|---:|---:|

| `---` | `0` | 0 |

| `--x` | `1` | 1 |

| `-w-` | `2` | 2 |

| `-wx` | `2 + 1` | 3 |

| `r--` | `4` | 4 |

| `r-x` | `4 + 1` | 5 |

| `rw-` | `4 + 2` | 6 |

| `rwx` | `4 + 2 + 1` | 7 |

Example:

```text

rwxr-xr--

```

becomes:

```text

754

```

because:

- Owner `rwx` = 7

- Group `r-x` = 5

- Others `r--` = 4

---

# 15. Change permissions using symbolic `chmod`

Set the requested mode:

```bash

chmod u=rw,g=r,o= report.txt

```

## Where to use it

Run inside `~/week4-practice`.

## What the command does

- `chmod` changes permission bits.

- `u=rw` gives the owner exactly read and write.

- `g=r` gives the group exactly read.

- `o=` gives others no permissions.

- `report.txt` is the target file.

The `=` operation replaces the permissions for the selected class. An empty permission list after `=` gives that class no access. 【2-fd088d】【3-7d39aa】

Verify:

```bash

ls -l report.txt

```

Expected permission beginning:

```text

-rw-r-----

```

---

# 16. Change permissions using numeric `chmod`

Run:

```bash

chmod 640 report.txt

```

## What the command does

- First digit `6` gives the owner read and write.

- Second digit `4` gives the group read.

- Third digit `0` gives others no permissions.

This produces the same ordinary permission mode as:

```bash

chmod u=rw,g=r,o= report.txt

```

Verify numerically:

```bash

stat -c '%n mode=%a permissions=%A' report.txt

```

## What the command does

- `stat` displays file metadata.

- `%n` displays the filename.

- `%a` displays octal permissions.

- `%A` displays symbolic permissions.

Expected format:

```text

report.txt mode=640 permissions=-rw-r-----

```

---

# 17. Add, remove, and replace permissions

## Add execute permission for the owner

```bash

chmod u+x report.txt

```

## What the command does

Adds owner execute permission without changing the other owner permissions.

## Remove write permission from the group

```bash

chmod g-w report.txt

```

## What the command does

Removes group write permission if it is present.

## Remove all permissions from others

```bash

chmod o= report.txt

```

## What the command does

Replaces the other class's permissions with no permissions.

## Give everyone read permission

```bash

chmod a+r report.txt

```

## What the command does

Adds read permission for owner, group, and others.

Check after each experiment:

```bash

ls -l report.txt

```

---

# 18. View ownership

Run:

```bash

ls -l report.txt

```

In output like:

```text

-rw-r----- 1 student research 0 Dec 10 14:00 report.txt

```

the fields:

```text

student research

```

mean:

- `student` is the owning user.

- `research` is the owning group.

View numeric ownership:

```bash

ls -ln report.txt

```

## What the command does

- `-l` uses long format.

- `-n` displays numeric UID and GID values rather than names.

---

# 19. Change owner and group with `chown`

Example syntax:

```bash

sudo chown alice:research report.txt

```

## Where to use it

Run on the course VM only if the users and groups exist and the exercise authorizes changing the file.

Do not copy this example literally unless `alice` and `research` are intended practice identities.

## What the command does

- `sudo` supplies administrative privileges.

- `chown` changes ownership.

- `alice` becomes the owning user.

- `research` becomes the owning group.

- `:` separates the user and group.

Check whether the user and group exist first:

```bash

getent passwd alice

```

```bash

getent group research

```

Verify the result:

```bash

ls -l report.txt

```

---

# 20. Change only the owner

Syntax:

```bash

sudo chown USERNAME report.txt

```

## What the command does

Changes only the owning user.

The owning group is left unchanged.

Use a real authorized practice username in place of `USERNAME`.

---

# 21. Change only the group using `chown`

Syntax:

```bash

sudo chown :GROUPNAME report.txt

```

## What the command does

The empty user section before `:` leaves the owner unchanged.

`GROUPNAME` becomes the owning group.

---

# 22. Change only the group using `chgrp`

Example syntax:

```bash

sudo chgrp research report.txt

```

## What the command does

- `chgrp` changes the owning group.

- `research` is the new group.

- The owning user is not changed.

Check first:

```bash

getent group research

```

Verify:

```bash

ls -l report.txt

```

---

# 23. Special permissions

The three special permission bits are:

| Bit | Numeric leading digit | Symbolic setting |

|---|---:|---|

| setuid | 4 | `u+s` |

| setgid | 2 | `g+s` |

| sticky | 1 | `o+t` |

A fourth leading octal digit represents these special bits.

Examples:

```text

4755 = setuid plus 755

2750 = setgid plus 750

1777 = sticky plus 777

```

GNU documentation describes setuid as setting the process's effective user ID from the executable's owner, setgid as doing the corresponding group operation, and setgid directories on supporting systems as causing newly created files to use the directory's group. It also describes sticky directories as restricting removal of entries users do not own. 【1-7b2164】

---

# 24. Inspect the sticky bit on `/tmp`

Run:

```bash

ls -ld /tmp

```

## What the command does

Displays detailed information about `/tmp` itself.

A typical permission string is:

```text

drwxrwxrwt

```

The final `t` represents the sticky bit together with execute permission for others.

This allows a shared writable directory while restricting which users may remove or rename entries.

Do not change `/tmp` permissions.

---

# 25. Create a sticky practice directory

Run:

```bash

mkdir sticky-practice

chmod 1777 sticky-practice

```

## What the commands do

### `mkdir sticky-practice`

Creates the directory.

### `chmod 1777 sticky-practice`

- Leading `1` enables the sticky bit.

- First `7` gives the owner full access.

- Second `7` gives the group full access.

- Third `7` gives others full access.

Verify:

```bash

ls -ld sticky-practice

```

Expected permission beginning:

```text

drwxrwxrwt

```

Symbolic alternative:

```bash

chmod a=rwx,o+t sticky-practice

```

---

# 26. Create a setgid group directory

Create the directory:

```bash

mkdir shared-practice

```

Set ordinary permissions and setgid:

```bash

chmod 2770 shared-practice

```

## What the command does

- Leading `2` enables setgid.

- Owner receives `rwx`.

- Group receives `rwx`.

- Others receive no access.

Verify:

```bash

ls -ld shared-practice

```

Expected permission beginning:

```text

drwxrws---

```

The `s` in the group execute position indicates setgid together with group execute permission.

A file created in a setgid directory normally inherits the directory's group rather than using only the creator's normal default group behavior. 【1-7b2164】

---

# 27. Set setgid symbolically

Run:

```bash

chmod g+s shared-practice

```

## What the command does

Adds the setgid bit without replacing the other permission bits.

Remove it later with:

```bash

chmod g-s shared-practice

```

---

# 28. Recognize uppercase and lowercase special-bit letters

You may see:

```text

s

S

t

T

```

Meanings:

- Lowercase `s` means setuid or setgid is present and the corresponding execute bit is also set.

- Uppercase `S` means the special bit is present but the corresponding execute bit is absent.

- Lowercase `t` means sticky is present and others execute is set.

- Uppercase `T` means sticky is present but others execute is absent.

Example:

```bash

touch special-example

chmod 4600 special-example

ls -l special-example

```

This may display an uppercase `S` in the owner's execute position because setuid exists while owner execute does not.

Remove the special bit:

```bash

chmod u-s special-example

```

---

# 29. Setuid caution

The symbolic syntax for adding setuid is:

```bash

chmod u+s EXECUTABLE

```

However, do not set setuid on arbitrary scripts or programs during casual practice.

Setuid executables run with an effective identity derived from the file owner and can create serious security risks if the executable is unsafe. 【1-7b2164】

For this lesson, focus on recognizing setuid.

Search common system locations:

```bash

find /usr/bin -type f -perm -4000 -print 2>/dev/null

```

## What the command does

- Searches under `/usr/bin`.

- `-type f` selects regular files.

- `-perm -4000` requires the setuid bit.

- `-print` displays matching paths.

- `2>/dev/null` hides errors.

Inspect a result:

```bash

ls -l MATCHING_PATH

```

Replace `MATCHING_PATH` with a real result.

A setuid executable usually shows `s` or `S` in the owner's execute position.

---

# 30. Default permissions and `umask`

Programs request a mode when creating an object. The process's `umask` removes selected permissions from that requested mode. Ordinary files are commonly requested with read and write permissions for all classes, while directories commonly allow read, write, and execute before masking. The creation mask disables selected permissions and is inherited by child processes. 【4-e923ad】【5-f97efd】

Typical starting modes:

```text

Regular file: 666

Directory:    777

```

The execute bits are generally absent from the ordinary-file starting mode so newly created data files do not automatically become executable.

---

# 31. Inspect the current `umask`

Run:

```bash

umask

```

## What the command does

Displays the current shell's file-creation mask in octal form.

A common result might be:

```text

0022

```

Display it symbolically:

```bash

umask -S

```

## What the command does

Displays the resulting allowed permissions in symbolic form.

The exact result depends on your current shell configuration.

---

# 32. Save the original `umask` before experimenting

Run:

```bash

old_umask=$(umask)

```

## What the command does

- `$(umask)` runs `umask`.

- Its output is stored in the shell variable `old_umask`.

Display it:

```bash

printf 'Original umask: %s\n' "$old_umask"

```

This allows you to restore the previous mask after practice.

---

# 33. Set `umask 027`

Run:

```bash

umask 027

```

## What the command does

Changes the mask in the current shell.

The mask removes:

- Nothing from the owner class

- Group write permission

- All permissions from others

This affects new objects created by this shell and its child processes. It does not retroactively change existing files.

The creation mask is normally initialized by the login shell and inherited by subprocesses. 【4-e923ad】【5-f97efd】

---

# 34. Test new file permissions

Create a new file:

```bash

touch umask-file

```

Inspect it:

```bash

ls -l umask-file

```

Typical result:

```text

-rw-r-----

```

Calculation:

```text

Requested file mode: 666

Mask:                027

Typical result:      640

```

The `umask` removes permissions. It does not add permissions that the program did not request.

---

# 35. Test new directory permissions

Create a directory:

```bash

mkdir umask-directory

```

Inspect it:

```bash

ls -ld umask-directory

```

Typical result:

```text

drwxr-x---

```

Calculation:

```text

Requested directory mode: 777

Mask:                     027

Typical result:           750

```

---

# 36. Demonstrate that `umask` does not change existing objects

Create a file and inspect it:

```bash

touch existing-file

ls -l existing-file

```

Change the mask:

```bash

umask 077

```

Inspect the old file again:

```bash

ls -l existing-file

```

Its permissions should remain unchanged.

Create a new file:

```bash

touch new-private-file

ls -l new-private-file

```

The newly created file will typically have more restrictive permissions.

---

# 37. Restore the original `umask`

Run:

```bash

umask "$old_umask"

```

## What the command does

Restores the mask that was saved before the experiment.

Confirm:

```bash

umask

```

Do not log out before restoring it unless you are comfortable allowing the session to end with the temporary value.

---

# 38. Make a `umask` persistent

A command such as:

```bash

umask 027

```

changes only the current shell and its children.

To make it persistent for an account, it must be placed in an appropriate startup file used by that account and shell.

Common candidates include:

```text

~/.bashrc

~/.bash_profile

~/.profile

```

Which file is appropriate depends on how the session starts and on the existing configuration.

Inspect before editing:

```bash

grep -n 'umask' ~/.bashrc ~/.bash_profile ~/.profile 2>/dev/null

```

## What the command does

- Searches the listed startup files for `umask`.

- `-n` displays matching line numbers.

- `2>/dev/null` hides errors for files that do not exist.

Back up the chosen file before changing it:

```bash

cp ~/.bashrc ~/.bashrc.backup

```

After editing, verify the result in a new appropriate login or shell session rather than assuming the current shell accurately represents the fresh-login behavior.

---

# 39. Filesystem hierarchy

The Filesystem Hierarchy Standard provides requirements and guidance for placing files and directories on UNIX-like operating systems. Its stated goals include interoperability, consistent administration tools, and uniform documentation. 【6-d75849】【7-e781bb】

Important paths:

| Path | General purpose |

|---|---|

| `/` | Root of the entire directory hierarchy |

| `/etc` | Host-specific system configuration |

| `/home` | Regular users' home directories |

| `/root` | Root user's home directory |

| `/usr` | Most installed programs, libraries, and shared data |

| `/var` | Variable data such as logs, caches, queues, and databases |

| `/tmp` | Temporary files |

| `/run` | Runtime state since boot |

| `/dev` | Device files |

| `/proc` | Kernel-provided process and system information |

| `/sys` | Kernel and hardware subsystem information |

The FHS explicitly describes `/etc` as host-specific system configuration and `/home` as user home directories. 【6-d75849】【7-e781bb】

---

# 40. Inspect the top-level hierarchy

Run:

```bash

ls -ld / /etc /home /root /usr /var /tmp /run /dev /proc /sys

```

## What the command does

- `ls -l` gives detailed information.

- `-d` displays the listed directories themselves.

- It does not list all their contents.

Some directories may be accessible only to privileged users, but their metadata can commonly still be inspected.

---

# 41. Inspect compatibility links

Run:

```bash

ls -ld /bin /sbin

```

## What the command does

Shows whether `/bin` and `/sbin` are directories or symbolic links.

If they are links, output may resemble:

```text

/bin -> usr/bin

/sbin -> usr/sbin

```

Use this command on your actual VM rather than assuming every Linux distribution has the same layout.

Resolve the links:

```bash

readlink -f /bin

readlink -f /sbin

```

---

# 42. Inspect filesystem types

Run:

```bash

findmnt /dev/shm

```

## What the command does

Displays mount information for `/dev/shm`, including the filesystem type.

If it is backed by `tmpfs`, the type field will show:

```text

tmpfs

```

Inspect several virtual filesystem locations:

```bash

findmnt /proc

findmnt /sys

findmnt /run

```

## What the commands do

Show the mount source, target, type, and options associated with each path.

---

# 43. Inspect `/proc`

Display information about your current shell process:

```bash

ls -l "/proc/$$"

```

## What the command does

- `$$` expands to the process ID of the current shell.

- `/proc/$$` is the kernel-provided view of that process.

- `ls -l` shows process-related entries.

Display the shell process command line:

```bash

tr '\0' ' ' < "/proc/$$/cmdline"

echo

```

## What the commands do

- `<` redirects the process command-line data into `tr`.

- The data uses null bytes between arguments.

- `tr '\0' ' '` replaces null bytes with spaces.

- `echo` adds a final newline.

Do not edit files under `/proc`.

---

# 44. Inspect `/sys`

List its top level:

```bash

ls -la /sys

```

## What the command does

Displays kernel-provided hardware and subsystem directories.

Treat `/sys` as a system interface. Do not write to entries unless a specific administrative procedure requires it.

---

# 45. Finding files with `find`

General structure:

```bash

find STARTING_PATH TESTS ACTIONS

```

`find` walks a directory tree starting at the specified path and evaluates its expression for each path.

Use the narrowest sensible starting location.

For example, search `/etc` instead of `/` when looking specifically for configuration files.

---

# 46. Find configuration files

Run:

```bash

find /etc -type f -name '*.conf' -print

```

## What the command does

- `find /etc` searches under `/etc`.

- `-type f` selects regular files.

- `-name '*.conf'` selects names ending in `.conf`.

- The quotation marks prevent the shell from expanding `*.conf` before `find` receives it.

- `-print` displays matching paths.

Because `/etc` can contain protected directories, you may see permission errors.

Hide only error output:

```bash

find /etc -type f -name '*.conf' -print 2>/dev/null

```

`2>/dev/null` sends standard error to the null device.

Use `sudo` if the exercise requires a complete authorized search:

```bash

sudo find /etc -type f -name '*.conf' -print

```

---

# 47. Perform a case-insensitive name search

Run:

```bash

find /etc -type f -iname '*.conf' -print 2>/dev/null

```

## What the command does

`-iname` works like `-name` but ignores uppercase and lowercase differences.

It can match endings such as:

```text

.conf

.CONF

.Conf

```

---

# 48. Find setuid files

Run:

```bash

find /usr/bin -type f -perm -u=s -print 2>/dev/null

```

## What the command does

- Searches `/usr/bin`.

- Selects regular files.

- `-perm -u=s` requires the owner's setuid bit.

- Prints matching paths.

Equivalent octal test:

```bash

find /usr/bin -type f -perm -4000 -print 2>/dev/null

```

Inspect matching files:

```bash

find /usr/bin -type f -perm -4000 -exec ls -l {} \; 2>/dev/null

```

## What the command does

- `-exec` runs a command for each match.

- `ls -l` displays its details.

- `{}` is replaced by the current matching path.

- `\;` ends the `-exec` action.

This only inspects the files.

---

# 49. Find files larger than 10 MiB

Run:

```bash

find /var/log -type f -size +10M -print 2>/dev/null

```

## What the command does

- Searches `/var/log`.

- Selects regular files.

- `-size +10M` selects files larger than 10 units of 1,048,576 bytes.

- Prints matching paths.

- Hides access errors.

Show their human-readable sizes:

```bash

find /var/log -type f -size +10M -exec ls -lh {} \; 2>/dev/null

```

## What the command does

Runs `ls -lh` for each matching file.

- `-l` gives details.

- `-h` displays human-readable sizes.

Do not remove log files merely because they are large.

---

# 50. Find by owner

Search your home directory for files owned by your account:

```bash

find "$HOME" -type f -user "$(whoami)" -print

```

## What the command does

- `$HOME` expands to your home directory.

- `-type f` selects regular files.

- `-user` selects an owner.

- `$(whoami)` is replaced by your username.

- `-print` displays matching paths.

---

# 51. Find by group

Display your primary group:

```bash

id -gn

```

Search for files with that group:

```bash

find "$HOME" -type f -group "$(id -gn)" -print

```

## What the command does

- `$(id -gn)` is replaced by your primary group name.

- `-group` selects files whose owning group matches it.

---

# 52. Find by ordinary permissions

Find files where everyone has write permission:

```bash

find "$HOME" -type f -perm -0002 -print

```

## What the command does

- Searches your home directory.

- Selects regular files.

- `-perm -0002` requires the others-write bit.

- Prints matching paths.

Find directories that have both others-write and the sticky bit:

```bash

find /tmp -maxdepth 1 -type d -perm -1002 -print 2>/dev/null

```

## What the command does

- Searches `/tmp`.

- `-maxdepth 1` limits the search to `/tmp` and its direct children.

- `-type d` selects directories.

- `-perm -1002` requires sticky and others-write bits.

---

# 53. Limit search depth

Create nested directories:

```bash

mkdir -p search-root/level1/level2

touch search-root/top.txt

touch search-root/level1/middle.txt

touch search-root/level1/level2/deep.txt

```

Search everything:

```bash

find search-root -type f -print

```

Search only direct children:

```bash

find search-root -mindepth 1 -maxdepth 1 -type f -print

```

## What the depth options do

- `-mindepth 1` excludes the starting point itself.

- `-maxdepth 1` prevents traversal below direct children.

Only `top.txt` should match the second command.

---

# 54. Use `find` safely

Start with read-only output:

```bash

find PATH TESTS -print

```

Confirm the results before adding a modifying action.

Be especially careful with:

```text

-delete

-exec rm

-exec chmod

-exec chown

```

A broad search combined with a modifying action can affect many files.

Use absolute or clearly understood search roots.

---

# 55. `locate`

`locate` searches a prebuilt filename database rather than walking directories in real time.

Check whether it is installed:

```bash

command -v locate

```

## What the command does

Displays the command path if `locate` is available.

Search for names containing `passwd`:

```bash

locate passwd | head

```

## What the command does

- `locate passwd` searches the database for stored paths containing `passwd`.

- `| head` limits the displayed output.

## Difference from `find`

### `find`

- Searches the filesystem at the time it runs.

- Can test type, ownership, permissions, size, and other metadata.

- Can be slower on large trees.

### `locate`

- Searches an index.

- Usually returns name matches quickly.

- May show stale paths or miss recently created files until the database is updated.

- Does not inspect every file's current permissions as it searches.

---

# 56. `updatedb`

The `locate` database is usually built or refreshed with:

```bash

sudo updatedb

```

## Where to use it

Use it only if the course VM permits it and the instructor asks you to update the database.

## What the command does

Rebuilds or updates the filename database used by `locate`.

This can take time and may scan a large portion of the filesystem.

Do not assume you need to run it merely to use `locate`.

---

# 57. Access Control Lists

Traditional permissions provide:

- One owner entry

- One owning-group entry

- One other entry

An Access Control List can add permissions for specifically named users and groups.

ACLs are helpful when ordinary ownership plus one group cannot express the required policy. Red Hat's ACL overview describes ACLs as a way to apply more specific permissions for additional users or groups without necessarily changing the base ownership. 【8-df5288】

---

# 58. Check whether ACL commands are available

Run:

```bash

command -v getfacl

command -v setfacl

```

## What the commands do

Display the executable paths if the ACL tools are installed.

Typical output:

```text

/usr/bin/getfacl

/usr/bin/setfacl

```

If the commands are missing, do not install software unless the course permits it.

---

# 59. Read ACL documentation

Run:

```bash

man acl

```

```bash

man getfacl

```

```bash

man setfacl

```

## What the commands do

Open the relevant manual pages.

Inside a manual page:

- Use `/mask` to search for `mask`.

- Press `n` for the next match.

- Press `q` to exit.

---

# 60. Create a practice ACL file

Run:

```bash

cd ~/week4-practice

touch acl-report.txt

chmod 640 acl-report.txt

```

## What the commands do

- `touch` creates the practice file.

- `chmod 640` gives the owner read/write, group read, and others no permissions.

Inspect it:

```bash

getfacl acl-report.txt

```

## What the command does

Displays the access ACL.

Initial output may resemble:

```text

# file: acl-report.txt

# owner: yourname

# group: yourgroup

user::rw-

group::r--

other::---

```

With no additional named entries, this represents the same basic permission classes shown by `ls -l`.

---

# 61. Add a named-user ACL

Example syntax:

```bash

setfacl -m u:grace:r-- acl-report.txt

```

## Where to use it

Use this only if a real practice user named `grace` exists.

Check first:

```bash

getent passwd grace

```

If there is no output, do not use that name.

Use an authorized real account from your course exercise.

## What the command does

- `setfacl` changes the ACL.

- `-m` means modify or add entries.

- `u:grace:r--` gives named user `grace` read-only ACL permission.

- `acl-report.txt` is the target.

Inspect:

```bash

getfacl acl-report.txt

```

Red Hat's example uses `getfacl` to view current ACL entries. 【8-df5288】

---

# 62. Add a named-group ACL

Example syntax:

```bash

setfacl -m g:reviewers:r-x shared-practice

```

## Where to use it

Use this only if the `reviewers` group exists.

Check first:

```bash

getent group reviewers

```

## What the command does

- `g:reviewers:r-x` gives the named group read and execute ACL permissions.

- On a directory, read allows listing names and execute allows traversal.

Use a real authorized practice group instead of an invented one.

---

# 63. ACL mask

The ACL mask limits the effective permissions of:

- Named users, except the file owner

- Named groups

- The owning-group entry

The mask does not restrict:

- The owning-user entry

- The other entry

Inspect the ACL:

```bash

getfacl acl-report.txt

```

Possible output:

```text

user::rw-

user:grace:rwx                 #effective:r--

group::r--

mask::r--

other::---

```

This means:

- The named entry requests `rwx`.

- The mask permits only `r--`.

- The effective access is therefore `r--`.

The `getfacl` output is the important place to check actual effective ACL permissions.

---

# 64. Set the ACL mask explicitly

Example:

```bash

setfacl -m m::r-- acl-report.txt

```

## What the command does

- `m::r--` sets the ACL mask to read only.

- Named users and groups cannot have effective write or execute access through the ACL while this mask applies.

Inspect again:

```bash

getfacl acl-report.txt

```

Broaden the mask:

```bash

setfacl -m m::rw- acl-report.txt

```

## What the command does

Allows the affected ACL classes to have effective read and write permissions if their own entries request them.

---

# 65. Why `ls -l` may show a plus sign

After adding an extended ACL, run:

```bash

ls -l acl-report.txt

```

You may see:

```text

-rw-r-----+

```

The `+` indicates that additional access-control information exists.

Use:

```bash

getfacl acl-report.txt

```

to inspect the actual entries.

When an access ACL exists, the group-class bits displayed by `ls -l` correspond to the ACL mask rather than simply representing only the owning-group entry.

---

# 66. Remove one named ACL entry

Example:

```bash

setfacl -x u:grace acl-report.txt

```

## What the command does

- `-x` removes a selected ACL entry.

- `u:grace` selects the named-user entry.

- It does not remove every ACL entry.

Use the actual user named in your practice ACL.

Verify:

```bash

getfacl acl-report.txt

```

---

# 67. Remove extended access ACL entries

Run:

```bash

setfacl -b acl-report.txt

```

## What the command does

Removes extended access ACL entries from the file.

The ordinary owner, group, and other permission classes remain.

Verify:

```bash

getfacl acl-report.txt

```

Do not use this on an assignment file unless the required state specifically calls for removing its ACL.

---

# 68. Default ACLs on directories

An access ACL controls the directory itself.

A default ACL acts as an inheritance template for new children created inside a directory.

Create a practice directory:

```bash

mkdir default-acl-directory

```

Set a default ACL entry for a real practice user:

```bash

setfacl -m d:u:USERNAME:r-- default-acl-directory

```

Replace `USERNAME` with an authorized existing user.

## What the command does

- `d:` marks the entry as a default ACL.

- `u:USERNAME:r--` grants the named user read permission in inherited ACLs.

- This affects newly created children.

- It does not retroactively modify existing children.

Inspect the directory:

```bash

getfacl default-acl-directory

```

Default entries begin with:

```text

default:

```

---

# 69. Test default ACL inheritance

Create a new file after applying the default ACL:

```bash

touch default-acl-directory/new-file

```

Inspect it:

```bash

getfacl default-acl-directory/new-file

```

## What the command does

Shows the ACL inherited by the new file.

Create another file before setting a different default ACL, or inspect a preexisting child, to confirm that changing the directory's default ACL does not retroactively rewrite existing children.

---

# 70. Remove a directory's default ACL

Run:

```bash

setfacl -k default-acl-directory

```

## What the command does

Removes the default ACL from the directory.

It does not remove the directory's ordinary access ACL.

It also does not remove ACL entries that existing children already inherited.

Verify:

```bash

getfacl default-acl-directory

```

---

# 71. Group plus setgid versus ACL

A shared group and setgid directory are often simpler when everyone needs the same access.

Example structure:

```bash

sudo chgrp projectteam shared-practice

chmod 2770 shared-practice

```

This makes the directory group-owned by `projectteam` and enables setgid inheritance.

Use ACLs when you need rules such as:

- One additional person needs read access.

- A second group needs different access.

- The policy cannot be expressed using one owner, one group, and others.

Choose the simplest mechanism that clearly expresses the access policy.

---

# 72. Complete safe practice sequence

Run these inside the course VM.

## Create the practice area

```bash

mkdir -p ~/week4-practice

cd ~/week4-practice

pwd

```

## Inspect file types

```bash

touch report.txt

mkdir practice-directory

ln -s report.txt report-link

mkfifo practice-pipe

ls -l report.txt

ls -ld practice-directory

ls -l report-link

ls -l practice-pipe

ls -l /dev/null

```

## Practice ordinary permissions

```bash

chmod u=rw,g=r,o= report.txt

ls -l report.txt

chmod 640 report.txt

stat -c '%n mode=%a permissions=%A' report.txt

chmod u+x report.txt

chmod g-w report.txt

chmod o= report.txt

ls -l report.txt

```

## Practice special directory permissions

```bash

mkdir sticky-practice

chmod 1777 sticky-practice

ls -ld sticky-practice

mkdir shared-practice

chmod 2770 shared-practice

ls -ld shared-practice

```

## Practice `umask`

```bash

old_umask=$(umask)

printf 'Original umask: %s\n' "$old_umask"

umask 027

touch umask-file

mkdir umask-directory

ls -l umask-file

ls -ld umask-directory

umask "$old_umask"

umask

```

## Inspect the hierarchy

```bash

ls -ld / /etc /home /root /usr /var /tmp /run /dev /proc /sys

ls -ld /bin /sbin

findmnt /dev/shm

findmnt /proc

findmnt /sys

```

## Practice `find`

```bash

find /etc -type f -name '*.conf' -print 2>/dev/null

find /usr/bin -type f -perm -4000 -print 2>/dev/null

find /var/log -type f -size +10M -print 2>/dev/null

find "$HOME" -type f -user "$(whoami)" -print

```

## Check `locate`

```bash

command -v locate

locate passwd | head

```

Run the second command only if `locate` exists.

## Practice ACL inspection

```bash

command -v getfacl

command -v setfacl

touch acl-report.txt

chmod 640 acl-report.txt

getfacl acl-report.txt

```

For named-user and named-group entries, replace examples with accounts and groups that genuinely exist and are authorized for the lab.

---

# 73. Final checklist

## File types

- [ ] I can identify regular files using `-`.

- [ ] I can identify directories using `d`.

- [ ] I can identify symbolic links using `l`.

- [ ] I can recognize block and character devices.

- [ ] I can recognize sockets and named pipes.

- [ ] I know how to inspect a path using `ls -l`.

## Ordinary permissions

- [ ] I understand `u`, `g`, and `o`.

- [ ] I understand `r`, `w`, and `x` on regular files.

- [ ] I understand `r`, `w`, and `x` on directories.

- [ ] I can translate symbolic permissions to octal.

- [ ] I can use symbolic `chmod`.

- [ ] I can use numeric `chmod`.

- [ ] I can inspect numeric and symbolic modes with `stat`.

## Ownership

- [ ] I understand the difference between owner and group.

- [ ] I can inspect ownership with `ls -l`.

- [ ] I can inspect numeric ownership with `ls -ln`.

- [ ] I understand what `chown` changes.

- [ ] I understand what `chgrp` changes.

- [ ] I know that ownership changes may require `sudo`.

## Special permissions

- [ ] I recognize setuid.

- [ ] I recognize setgid.

- [ ] I recognize the sticky bit.

- [ ] I understand the purpose of setgid on a shared directory.

- [ ] I understand why `/tmp` normally uses the sticky bit.

- [ ] I recognize `s`, `S`, `t`, and `T`.

## `umask`

- [ ] I can inspect the current mask with `umask`.

- [ ] I understand that the mask removes requested permissions.

- [ ] I understand why `umask 027` typically produces files with `640`.

- [ ] I understand why `umask 027` typically produces directories with `750`.

- [ ] I know that `umask` does not change existing files.

- [ ] I know that a temporary `umask` applies only to the shell and its children.

## Filesystem hierarchy

- [ ] I understand the general purposes of `/etc`, `/home`, `/usr`, and `/var`.

- [ ] I understand the general purposes of `/tmp`, `/run`, and `/dev`.

- [ ] I understand that `/proc` and `/sys` expose kernel-provided information.

- [ ] I can inspect symbolic compatibility paths with `ls -ld` and `readlink`.

- [ ] I can inspect mount types using `findmnt`.

## Finding files

- [ ] I can search by name.

- [ ] I can search by type.

- [ ] I can search by owner and group.

- [ ] I can search by permissions.

- [ ] I can search by size.

- [ ] I understand why a narrow search root is safer.

- [ ] I understand the difference between `find` and `locate`.

## ACLs

- [ ] I can inspect an ACL using `getfacl`.

- [ ] I can add a named-user ACL using `setfacl -m`.

- [ ] I can add a named-group ACL.

- [ ] I understand the ACL mask.

- [ ] I know how to check effective permissions.

- [ ] I understand what a default ACL does.

- [ ] I understand that default ACL changes do not modify existing children.

- [ ] I know when a shared group and setgid directory may be simpler.