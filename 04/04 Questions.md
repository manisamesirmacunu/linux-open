- What information does the first character of `ls -l` output provide? Name at least four file types.

The first character shows the **file type**.

Example:

```
-rw-r--r-- file.txt
drwxr-xr-x Documents
```

Common file types:

|Character|Type|
|---|---|
|`-`|Regular file|
|`d`|Directory|
|`l`|Symbolic link|
|`c`|Character device|
|`b`|Block device|
|`p`|Named pipe (FIFO)|
|`s`|Socket|

The rest of the permission string describes permissions.

- How do `r`, `w`, and `x` affect a directory differently from a regular file?

For a **regular file**:

- `r` = read file contents
- `w` = modify file contents
- `x` = execute the file as a program

For a **directory**:

- `r` = list directory contents (`ls`)
- `w` = create, delete, or rename entries inside the directory
- `x` = enter/traverse the directory (`cd`)

Important:

A user can delete a file if they have write permission on the **directory**, even if they cannot write to the file itself.

- How are owner, group, and other permissions selected for a process accessing a file?

The system checks permissions in this order:

1. Is the process's effective UID the file owner?
    - Use **owner** permissions.

2. Otherwise, is the process a member of the file's group?
    - Use **group** permissions.

3. Otherwise:
    - Use **other** permissions.

Whenever you run a command or open a file in Linux, you are starting a **process** (a running program) under your user account. Before Linux lets that program touch a file, it asks: **"Which set of rules applies to this user?"**

Every file in Linux has three separate sets of rules (permissions) attached to it:

1. **Owner** (the single person who owns the file)
2. **Group** (a team or group of users assigned to the file)
3. **Other** (everyone else on the computer)

The question is simply asking: **If a user fits into more than one category (for example, you are the Owner AND you are also a member of the Group), how does Linux pick which rule to follow?**

Only **one category** is applied, not a combination.

- Translate `rwxr-xr--` to octal.

Break into groups:

```
rwx r-x r--
```

Values:

```
rwx = 7
r-x = 5
r-- = 4
```

Answer:

```
754
```

- Translate `755` to "rwx notation".

Digit conversion:

```
7 = rwx
5 = r-x
5 = r-x
```

Result:

```
rwxr-xr-x
```

- What is the effect of setgid on a directory? Why is it useful for a collaborative directory?

Setgid on a directory causes newly created files and subdirectories to inherit the directory's group.

Example:

```
drwxrwsr-x project
```

Without setgid, new files usually get the creator's primary group.

With setgid, new files get the group's directory: `project-team` group.

### Why useful?

In a shared directory:

```
/project
```

all newly created files automatically belong to the same group, making collaboration easier.

You use **`setgid`** (Set Group ID) with the **`chmod`** command by adding **`g+s`** (symbolic mode) or prepending a **`2`** to the standard numeric permissions (octal mode).

- Add `setgid` to a directory or file:
```
chmod g+s /shared_folder
```
- **`g` (Group):** Targets the group permission category.
- **`+` (Add):** Turns the permission on.
- **`s` (Set-ID):** Activates the **setgid** special permission.

- Remove `setgid`:

```
chmod g-s /shared_folder
```

- What does the sticky bit protect in a shared writable directory such as `/tmp`?

The sticky bit prevents users from deleting or renaming files they do not own in a shared writable directory.

Example:

```
drwxrwxrwt /tmp
```
- `t` is the sticky bit indicator.

Even though everyone can write to `/tmp`, user Bob cannot delete Alice's files.

Without the sticky bit, users could remove each other's files.

- Why does changing only a directory's group not make subsequent files inherit that group? What do they get their group from, when created?

Normally, new files inherit their group from the **creating process's current group** (usually the user's primary group), not from the directory.

So:

```
chgrp developers shared/
```

alone is not enough.

To force inheritance, setgid must be enabled:

```
chmod g+s shared/
```

Then new files inherit the directory's group.

- What does `umask` do? What typical modes result from `umask 027` for a new regular file and a new directory?

`umask` removes permissions from the default permissions given to newly created files and directories.

Default creation modes:

- Files: 666
- Directories: 777

```
umask 027
```

Files:

```
666 - 027 = 640
```

Result:

```
rw-r-----
```

Directories:

```
777 - 027 = 750
```

Result:

```
rwxr-x---
```

The mask removes:

- group write
- all permissions for others

- Why should a persistent `umask` be checked from a fresh login shell?

Checking a persistent `umask` from a **fresh login shell** verifies that your configuration actually runs automatically when a user logs in, rather than relying on temporary settings or manual reloads in your current session.

Because startup files can change it.

Examples:

```
.profile
.bashrc
/etc/profile
```
in order to make a umask persistent you need to write the changes to these files.

If you only run:

```
umask 027
```

manually, that affects only the current shell.

To verify the permanent configuration works, start a **new login session** and check:

```
umask
```

This confirms the intended startup files actually set it.

- When would an ACL be preferable to changing traditional owner, group, and other permissions?

Traditional permissions give only:

- owner
- group
- other

ACLs allow permissions for specific users and groups.

Example:

Suppose:

```
report.txt
```

belongs to Alice, but Bob also needs access.

Instead of changing ownership or creating a new group, you can grant Bob permissions directly:

```
setfacl -m u:bob:r report.txt
```
- **`setfacl`:** Stands for **Set File Access Control List**. It lets you assign fine-grained permissions to specific users or groups beyond the standard three Linux permission categories (Owner, Group, Other).
- **`-m` (Modify):** Tells `setfacl` to add or update an ACL rule on the target file without wiping out existing rules.
- **`u:bob:r`:** The rule itself, separated by colons:
    - **`u`** = User (use `g` for a group).
    - **`bob`** = The exact username receiving the rule.
    - **`r`** = Read permission (`w` for write, `x` for execute, or `-` for no access).
- **`report.txt`:** The target file receiving the custom permission.

ACLs are best when permissions do not fit the simple owner/group/other model.

- What does the ACL mask limit? Which ACL entries does it affect?

The ACL mask acts as a **maximum permission limit**. Even if you grant a user full `rwx` access with `setfacl`, they cannot use any permission that is blocked by the mask.

It affects:

- named users
- named groups
- owning group

It does **not** affect:

- file owner
- others

Example:

```
bob:rwx
mask:r-x
```

Bob's effective permissions become:

```
r-x
```

because the mask removes write permission.

**Shows Up in `ls -l`.** On a file with ACLs (marked by a `+` sign), the middle three permission characters in `ls -l` actually display the **mask**, not the owning group's permissions.

```
-rw-rw----+ 1 alice developers 0 Nov 16 19:04 report.txt
```


Think of the mask as a ceiling that certain ACL entries cannot exceed.

- What is the difference between an access ACL and a default ACL on a directory?
### Access ACL

Controls access to an existing file or directory.

Show who can access it right now:

```
getfacl project.txt
```
- **`getfacl`** stands for Get File Access Control List and displays the complete ownership, standard permissions, and custom ACL rules for a file or directory.

### Default ACL

Exists only on directories.

It provides ACL permissions that newly created files and subdirectories inherit.

Example:

```
setfacl -d -m g:developers:rwx shared/
```

Any new file created in `shared/` automatically receives those ACL settings.

- Access ACL = permissions on the current object.
- Default ACL = template for future objects inside a directory.

- What does `find` search recursively? Give examples of criteria it can test.

`find` recursively searches a directory tree, meaning it examines the starting directory and all subdirectories beneath it.

Example:

```
find /home
```

Criteria include:

### Name


```
find . -name "*.txt"
```

### Type

```
find . -type f
```

(files)

```
find . -type d
```

(directories)

### Owner

```
find . -user alice
```

### Group

```
find . -group developers
```

### Size

```
find . -size +100M
```

### Permissions

```
find . -perm 777
```

### Modification time

```
find . -mtime -7
```
- -7 means less than 7 days. If it was 7 it would mean exactly 7

- Why can `locate` be faster than `find`, and why might its result be outdated?

### Why faster?

`find` searches the filesystem live:

```
Disk → directories → subdirectories → files
```

every time you run it.

`locate` searches a prebuilt database:

```
filename database
```

which is much faster.

Think:

- `find` = inspect filesystem now
- `locate` = search a catalog

### Why outdated?

The database is updated periodically (often by `updatedb`). It relies on a **pre-built database that misses brand-new files** unless manually updated.

If a file was:

- recently created
- recently renamed
- recently deleted

then `locate` may not know yet.

Therefore:

```
locate report.pdf
```

might show a file that no longer exists or miss a newly created one.

That's the trade-off: **speed vs freshness**.