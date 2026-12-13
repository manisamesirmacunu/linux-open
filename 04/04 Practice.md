## 1. What the instructions want us to do

### Part 1: Inspect files

We need to learn how to inspect a path using:

- `file` to identify its likely content or type

- `stat` to display detailed metadata

- `ls -l` to display type, permissions, ownership, size, and modification time

- `chown --from` to change ownership only when the current ownership matches an expected value

### Part 2: Find different kinds of files

We need to:

1. Find examples of different Linux file types.

2. Verify each result with `ls -l`.

3. Read the `EXPRESSION` section of `man find`.

4. Practice combining:

   - Type tests

   - Permission tests

   - Ownership tests

   - Negation

   - Grouping

   - `-prune`

   - `-print`

GNU `find` expressions include tests for names, paths, types, ownership, file modes, size, and directories, along with operators for combining those tests. 【1-efcac0】【2-91b8da】

### Part 3: Practice ACLs

We need to:

1. Make sure the required practice users and groups exist.

2. Create directories under `/tmp`.

3. Add named-user and named-group ACL entries.

4. Inspect the ACL after every change.

5. Modify entries.

6. Remove individual entries.

7. Remove all extended ACL entries.

8. Set ACL masks and `other` permissions.

9. Configure a default ACL.

10. Verify that new files and directories inherit the default ACL.

`setfacl -m` modifies ACL entries, `setfacl -x` removes selected entries, and `setfacl -b` removes extended ACL entries while retaining the base owner, group, and other entries. 【3-de7198】【4-b4884e】

### Part 4: Complete the graded lab

We must leave the following objects on the course VM:

- Group `operators`

- User `operator1`

- `/tmp/shared`

- `/tmp/shared/initial.txt`

- `/tmp/shared/group-only.txt`

- `/tmp/shared/inherited.txt`

- `/tmp/shared/restricted.txt`

We must demonstrate:

1. `operator1` belongs to `operators`.

2. Changing only the directory group does not make new files inherit that group.

3. Setting setgid on the directory causes later files to inherit `operators`.

4. A temporary `umask 027` creates a typical regular file with mode `0640`.

5. The temporary mask disappears in a fresh login shell.

6. A persistent `umask 007` is loaded in a fresh login shell.

> [!danger]

> Do not remove the `operator1` account, `operators` group, `/tmp/shared`, or the test files after completing the lab.

>

> They must remain for automatic checking.

---

# 2. Where to run the commands

Unless a step says otherwise, run commands in a terminal on the **course VM**.

Some steps require switching identities:

- **Your normal course account** means the account you use to administer the VM.

- **`operator1` login shell** means commands must be entered after switching to `operator1`.

- Commands beginning with `sudo` must be run from an account authorized to use `sudo`.

Always check your current identity when switching users:

```bash

whoami

```

## What the command does

Displays the username associated with the current effective user identity.

---

# 3. Inspect a path using `file`, `stat`, and `ls -l`

Create a safe practice file first.

## Where to run this

Run as your normal course account:

```bash

mkdir -p ~/week4-practice

cd ~/week4-practice

printf 'Linux administration practice\n' > example.txt

```

## What the commands do

### `mkdir -p ~/week4-practice`

- Creates a practice directory in your home directory.

- `-p` prevents an error if it already exists.

### `cd ~/week4-practice`

Changes the current directory to the practice directory.

### `printf ... > example.txt`

- `printf` produces the text.

- `>` redirects the output into `example.txt`.

- The file is created or overwritten.

---

## Inspect with `file`

```bash

file example.txt

```

## What the command does

Examines the file's contents and reports its likely type.

Expected form:

```text

example.txt: ASCII text

```

The exact description may differ.

`file` is especially useful when a filename extension is missing or misleading.

---

## Inspect with `stat`

```bash

stat example.txt

```

## What the command does

Displays detailed metadata, such as:

- File size

- Number of blocks

- Inode number

- File type

- Permission mode

- Owner UID and name

- Group GID and name

- Access timestamp

- Modification timestamp

- Status-change timestamp

A more focused form is:

```bash

stat -c 'Path: %n

Type: %F

Size: %s bytes

Owner: %U (%u)

Group: %G (%g)

Mode: %a

Permissions: %A

Access: %x

Modify: %y

Change: %z' example.txt

```

## What the command does

- `-c` supplies a custom output format.

- `%n` displays the path.

- `%F` displays the file type.

- `%s` displays size in bytes.

- `%U` and `%u` display owner name and UID.

- `%G` and `%g` display group name and GID.

- `%a` displays octal permissions.

- `%A` displays symbolic permissions.

- `%x` displays the access time.

- `%y` displays the modification time.

- `%z` displays the metadata-change time.

---

## Inspect with `ls -l`

```bash

ls -l example.txt

```

## What the command does

Displays:

- File type

- Permission bits

- Hard-link count

- Owning user

- Owning group

- Size

- Modification time

- Filename

Example:

```text

-rw-r--r--. 1 student student 30 Dec 10 14:00 example.txt

```

Inspect using numeric UID and GID:

```bash

ls -ln example.txt

```

## What the command does

The `-n` option displays numeric UID and GID values rather than translating them into names.

---

# 4. Important note about metadata as evidence

Metadata can help establish:

- Who currently owns a file

- Its current group

- Its current permission mode

- Its current size

- Recorded timestamps

However, metadata is not necessarily permanent evidence.

A user with sufficient access may be able to change:

- Ownership

- Permissions

- Timestamps

- Contents

- Filename

- Location

Therefore, record relevant metadata promptly during an investigation and avoid assuming that one metadata field proves the entire history of the file.

---

# 5. Understand `chown --from`

Example from the instructions:

```bash

chown --from=lfs -R root:root /mnt/lfs/{var,usr,etc}

```

## Where this command would be used

This is an explanatory example associated with a Linux From Scratch-style filesystem tree.

Do not run it on the course VM unless those exact paths and ownership changes are part of an authorized exercise.

## What the command does

- `chown` changes ownership.

- `--from=lfs` changes an entry only if its current owner is `lfs`.

- `-R` applies the operation recursively.

- `root:root` sets the new owner and group to `root`.

- `/mnt/lfs/{var,usr,etc}` is expanded by Bash into:

```text

/mnt/lfs/var

/mnt/lfs/usr

/mnt/lfs/etc

```

The purpose of `--from` is to add a safety condition. GNU documentation states that `--from=old-owner` changes ownership only when a file currently has the specified ownership, narrowing the opportunity to change unintended files. 【5-9730a9】

---

## Safe practice with `chown --from`

Create a practice file:

```bash

cd ~/week4-practice

touch ownership-test

ls -l ownership-test

```

Store your current user and primary group:

```bash

current_user=$(whoami)

current_group=$(id -gn)

```

Display them:

```bash

printf 'User: %s\nGroup: %s\n' "$current_user" "$current_group"

```

Test a conditional ownership change that keeps the same ownership:

```bash

sudo chown --from="$current_user:$current_group" \

"$current_user:$current_group" ownership-test

```

## What the command does

- Checks whether the file is currently owned by the expected user and group.

- If it matches, `chown` applies the requested ownership.

- In this safe example, the new ownership is the same as the existing ownership.

Verify:

```bash

ls -l ownership-test

```

---

# 6. Read the `find` expression documentation

## Where to run this

Run in the course VM terminal:

```bash

man find

```

## What the command does

Opens the manual page for `find`.

Search inside the page:

```text

/EXPRESSION

```

Press Enter.

Then use:

- `n` for the next match

- `N` for the previous match

- `Space` to move forward

- `b` to move backward

- `q` to exit

The `find` expression system includes starting points, tests, actions, and operators. Expressions are particularly important because `-o`, negation, parentheses, `-prune`, and `-print` affect how a search is evaluated. 【1-efcac0】【6-c6e494】

---

# 7. Find examples of Linux file types

## Regular files

```bash

find /etc -type f -print 2>/dev/null | head

```

## What the command does

- Searches under `/etc`.

- `-type f` selects regular files.

- `-print` prints their paths.

- `2>/dev/null` hides permission-related errors.

- `head` displays only the first ten results.

Verify one result:

```bash

ls -l PATH_FROM_OUTPUT

```

The first character should be:

```text

-

```

---

## Directories

```bash

find /etc -type d -print 2>/dev/null | head

```

Verify one:

```bash

ls -ld PATH_FROM_OUTPUT

```

The first character should be:

```text

d

```

The `-d` option displays the directory itself instead of listing its contents.

---

## Symbolic links

The example from the exercise is:

```bash

ls -l /usr/bin | grep '^l'

```

## What the command does

- `ls -l /usr/bin` displays detailed entries.

- `|` sends that output to `grep`.

- `grep '^l'` selects lines beginning with `l`.

- `l` at the start means symbolic link.

A direct `find` alternative is:

```bash

find /usr/bin -maxdepth 1 -type l -print

```

Verify one:

```bash

ls -l PATH_FROM_OUTPUT

```

---

## Character devices

```bash

find /dev -maxdepth 2 -type c -print 2>/dev/null | head

```

Verify one:

```bash

ls -l PATH_FROM_OUTPUT

```

The first character should be:

```text

c

```

---

## Block devices

```bash

find /dev -maxdepth 2 -type b -print 2>/dev/null | head

```

Verify one:

```bash

ls -l PATH_FROM_OUTPUT

```

The first character should be:

```text

b

```

The VM may show no block-device paths in a restricted environment.

---

## Sockets

```bash

sudo find /run -type s -print 2>/dev/null | head

```

Verify one:

```bash

sudo ls -l PATH_FROM_OUTPUT

```

The first character should be:

```text

s

```

Do not remove system sockets.

---

## Named pipes

Create a safe example:

```bash

mkfifo ~/week4-practice/example-pipe

```

Inspect it:

```bash

ls -l ~/week4-practice/example-pipe

```

The first character should be:

```text

p

```

---

# 8. Understanding `find -perm`

The three forms used in this exercise are important.

## Exact mode

```bash

-perm 0644

```

The file's permission mode must match `0644` exactly, excluding special bits.

## All specified bits must be present

```bash

-perm -MODE

```

The leading hyphen means every bit specified in `MODE` must exist.

Example:

```bash

-perm -4100

```

requires:

- setuid: `4000`

- owner execute: `0100`

Other permission bits may also be present.

## Any specified bit may be present

```bash

-perm /MODE

```

The leading `/` means at least one of the specified bits must exist.

Example:

```bash

-perm /111

```

matches when at least one execute bit is set.

---

# 9. Find regular files in `/etc` readable by everyone

Run:

```bash

find /etc -type f -perm -o=r -print 2>/dev/null

```

## What the command does

- `find /etc` searches below `/etc`.

- `-type f` selects regular files.

- `-perm -o=r` requires the other-read permission bit.

- `-print` displays matching paths.

- `2>/dev/null` hides access errors.

In this context, “readable by everyone” means the `other` class has read permission.

Verify a result:

```bash

ls -l PATH_FROM_OUTPUT

```

The final permission group should contain `r`:

```text

...r..

```

---

# 10. Find directories in `/tmp` with the sticky bit

Run:

```bash

find /tmp -type d -perm -1000 -print 2>/dev/null

```

## What the command does

- Searches below `/tmp`.

- `-type d` selects directories.

- `-perm -1000` requires the sticky bit.

- Other permission bits may also exist.

- Prints matching paths.

Verify:

```bash

ls -ld PATH_FROM_OUTPUT

```

A sticky directory commonly shows `t` or `T` in the final execute position.

For `/tmp`, you will usually see something resembling:

```text

drwxrwxrwt

```

---

# 11. Find files executable by the owner but not writable by the group

Run:

```bash

find /usr/bin -type f -perm -u=x ! -perm -g=w -print

```

## What the command does

- Searches `/usr/bin`.

- `-type f` selects regular files.

- `-perm -u=x` requires owner execute.

- `!` negates the next test.

- `-perm -g=w` tests for group write.

- Therefore, `! -perm -g=w` requires group write to be absent.

- `-print` prints matches.

Verify:

```bash

ls -l PATH_FROM_OUTPUT

```

The owner permission section should include `x`.

The group permission section should not include `w`.

---

# 12. Find files under `/var` owned by `root` and group-writable

Run:

```bash

sudo find /var -type f -user root -perm -g=w -print

```

## What the command does

- `sudo` allows a more complete search.

- `find /var` searches below `/var`.

- `-type f` selects regular files.

- `-user root` selects files owned by `root`.

- `-perm -g=w` requires group write permission.

- `-print` prints matching paths.

Verify:

```bash

sudo ls -l PATH_FROM_OUTPUT

```

The owner field must be:

```text

root

```

The group permission triplet must include `w`.

---

# 13. Find files in `/home` with exactly mode `0644`

Run:

```bash

sudo find /home -type f -perm 0644 -print

```

## What the command does

- Searches under `/home`.

- Selects regular files.

- `-perm 0644` requires exactly:

  - Owner read/write

  - Group read

  - Others read

  - No special bits

- Prints matching paths.

Verify:

```bash

sudo stat -c '%a %A %n' PATH_FROM_OUTPUT

```

Expected mode:

```text

644

```

---

# 14. Find files where any execute bit is set

Run:

```bash

find /usr/bin -type f -perm /111 -print

```

## What the command does

- Searches `/usr/bin`.

- Selects regular files.

- `111` represents owner, group, and other execute bits.

- The leading `/` means any one or more of those bits can match.

Verify:

```bash

ls -l PATH_FROM_OUTPUT

```

At least one execute position must contain:

```text

x

```

or a special-bit representation such as:

```text

s

t

```

---

# 15. Find files with setuid and owner-execute

Run:

```bash

find /usr/bin -type f -perm -4100 -print

```

## What the command does

- `4000` represents setuid.

- `0100` represents owner execute.

- Together they form `4100`.

- The leading `-` means both requested bits must be set.

- Other bits may also be present.

Verify:

```bash

ls -l PATH_FROM_OUTPUT

```

A matching executable will usually show lowercase `s` in the owner execute position.

---

# 16. Find files not readable by their owner

Run:

```bash

sudo find /usr -type f ! -perm -u=r -print

```

## What the command does

- Searches under `/usr`.

- Selects regular files.

- `-perm -u=r` tests whether owner read is present.

- `!` negates that result.

- Therefore, the owner read bit must be absent.

Verify:

```bash

sudo ls -l PATH_FROM_OUTPUT

```

The owner permission triplet must not contain `r`.

> [!important]

> This tests the owner's permission bit.

>

> It is not the same as `! -readable`, which tests whether the account running `find` can currently read the file.

---

# 17. Find executable files under `/var`, excluding `/var/log` and `/var/cache`

Run:

```bash

sudo find /var \

\( -path /var/log -o -path /var/cache \) -prune \

-o -type f -perm /111 -print

```

## What the command does

### Grouped exclusion

```bash

\( -path /var/log -o -path /var/cache \)

```

- `\(` and `\)` group conditions.

- The backslashes stop Bash from interpreting the parentheses.

- `-o` means logical OR.

- The group matches `/var/log` or `/var/cache`.

### Pruning

```bash

-prune

```

Prevents `find` from descending into the matched directories.

### Search branch

```bash

-o -type f -perm /111 -print

```

If an entry was not pruned:

- Select regular files.

- Require at least one execute bit.

- Print the result.

The GNU `find` documentation treats operators, file-mode tests, directory traversal, and actions as parts of the expression language, so their order matters. 【1-efcac0】【2-91b8da】

---

# 18. Find world-writable files under `/usr`, excluding `/usr/share/doc`

Run:

```bash

sudo find /usr \

-path /usr/share/doc -prune \

-o -type f -perm -o=w -print

```

## What the command does

- Starts under `/usr`.

- Matches `/usr/share/doc` and prunes it.

- Searches elsewhere for regular files.

- `-perm -o=w` requires other-write permission.

- Prints matching paths.

Verify:

```bash

sudo ls -l PATH_FROM_OUTPUT

```

The final permission triplet must contain `w`.

---

# 19. Find files owned by a user, excluding `.cache` directories

First choose an actual username.

Display your username:

```bash

whoami

```

Store it:

```bash

USER_TO_FIND=$(whoami)

```

Confirm it:

```bash

printf 'Searching for files owned by: %s\n' "$USER_TO_FIND"

```

Run:

```bash

sudo find /home \

-type d -name .cache -prune \

-o -type f -user "$USER_TO_FIND" -print

```

## What the command does

- Searches under `/home`.

- Matches directories named `.cache`.

- `-prune` prevents descent into those directories.

- Searches other paths for regular files.

- `-user "$USER_TO_FIND"` selects files owned by that account.

- Prints matching paths.

Verify:

```bash

sudo ls -l PATH_FROM_OUTPUT

```

The owner must match the selected username.

---

# 20. ACL practice preparation

The ACL examples require:

- User `alice`

- User `bob`

- User `charlie`

- Group `developers`

First check whether they already exist.

## Where to run this

Run as your normal administrative course account:

```bash

getent passwd alice

getent passwd bob

getent passwd charlie

getent group developers

```

## What the commands do

- `getent passwd NAME` checks the configured user database.

- `getent group NAME` checks the configured group database.

- An existing entry is printed.

- No output means no matching entry was found.

---

# 21. Create missing ACL practice identities

> [!warning]

> Run these only on the course VM and only if the corresponding identity does not already exist.

Use conditional commands:

```bash

getent passwd alice >/dev/null || sudo useradd -m alice

getent passwd bob >/dev/null || sudo useradd -m bob

getent passwd charlie >/dev/null || sudo useradd -m charlie

getent group developers >/dev/null || sudo groupadd developers

```

## What the commands do

### `getent ... >/dev/null`

Checks for the identity while hiding ordinary output.

### `||`

Runs the command on the right only when the command on the left fails.

### `sudo useradd -m alice`

Creates `alice` and requests a home directory.

### `sudo groupadd developers`

Creates the `developers` group.

Verify:

```bash

id alice

id bob

id charlie

getent group developers

```

Do not remove these identities if the instructor expects the practice environment to remain available.

---

# 22. Check ACL tools

Run:

```bash

command -v getfacl

command -v setfacl

```

## What the commands do

Display the executable paths of the ACL tools.

Typical output:

```text

/usr/bin/getfacl

/usr/bin/setfacl

```

---

# 23. Create the first ACL practice directory

Remove an old practice directory only if it belongs to this exercise:

```bash

sudo rm -rf /tmp/acl_test

```

## What the command does

Removes the previous `/tmp/acl_test` tree so that the exercise starts cleanly.

> [!danger]

> Check the path carefully before pressing Enter.

>

> It must be exactly:

>

> ```text

> /tmp/acl_test

> ```

Create it:

```bash

sudo mkdir /tmp/acl_test

```

Inspect its initial ACL:

```bash

sudo getfacl /tmp/acl_test

```

---

# 24. Give `alice` full access

Run:

```bash

sudo setfacl -m u:alice:rwx /tmp/acl_test

```

## What the command does

- `setfacl` changes ACLs.

- `-m` modifies or adds an entry.

- `u:alice:rwx` gives named user `alice` read, write, and execute.

- `/tmp/acl_test` is the target.

Inspect immediately:

```bash

sudo getfacl /tmp/acl_test

```

The `setfacl` manual states that `-m` modifies an ACL and requires permissions in the supplied entry. 【3-de7198】【4-b4884e】

---

# 25. Give `bob` read and execute

Run:

```bash

sudo setfacl -m u:bob:r-x /tmp/acl_test

```

The shorter form from the exercise is also valid:

```bash

sudo setfacl -m u:bob:rx /tmp/acl_test

```

## What the command does

Gives `bob`:

- Read access

- Execute or traversal access

- No write access

Inspect:

```bash

sudo getfacl /tmp/acl_test

```

---

# 26. Give `charlie` no access

Run:

```bash

sudo setfacl -m u:charlie:--- /tmp/acl_test

```

## What the command does

Creates a named-user entry for `charlie` with no ACL permissions.

Inspect:

```bash

sudo getfacl /tmp/acl_test

```

Look for:

```text

user:alice:rwx

user:bob:r-x

user:charlie:---

```

Also inspect the mask:

```text

mask::...

```

The mask limits effective permissions for named users, the owning group, and named groups. By default, `setfacl` recalculates the mask unless an explicit mask is supplied or mask recalculation is disabled. 【3-de7198】【7-8de6f0】

---

# 27. Modify `charlie`'s ACL

Run:

```bash

sudo setfacl -m u:charlie:r-x /tmp/acl_test

```

## What the command does

Replaces `charlie`'s named-user ACL entry with read and execute permission.

Inspect:

```bash

sudo getfacl /tmp/acl_test

```

Expected relevant entry:

```text

user:charlie:r-x

```

---

# 28. Remove only `charlie`'s ACL entry

Run:

```bash

sudo setfacl -x u:charlie /tmp/acl_test

```

## What the command does

- `-x` removes a selected ACL entry.

- `u:charlie` identifies the named-user entry.

- Permissions are not included with `-x`.

The `setfacl` documentation specifies that `-x` removes entries and accepts the entry identity without a permissions field. 【3-de7198】【4-b4884e】

Inspect:

```bash

sudo getfacl /tmp/acl_test

```

`charlie` should no longer have a named entry.

---

# 29. Remove all extended ACL entries

Run:

```bash

sudo setfacl -b /tmp/acl_test

```

## What the command does

Removes all extended ACL entries while retaining the base entries for:

- File owner

- Owning group

- Others

This does not mean “restore the original historical mode.” It removes extended entries and leaves the resulting base ACL and mode.

The `setfacl` documentation defines `-b` as removing all extended ACL entries while retaining the base owner, group, and other entries. 【3-de7198】【7-8de6f0】

Inspect:

```bash

sudo getfacl /tmp/acl_test

```

You should no longer see named entries for `alice`, `bob`, or `charlie`.

---

# 30. Create the second ACL practice directory

Start clean:

```bash

sudo rm -rf /tmp/acl_test2

sudo mkdir /tmp/acl_test2

```

Inspect:

```bash

sudo getfacl /tmp/acl_test2

```

---

# 31. Add a named-user entry to `acl_test2`

```bash

sudo setfacl -m u:alice:rwx /tmp/acl_test2

```

Inspect:

```bash

sudo getfacl /tmp/acl_test2

```

---

# 32. Add a named-group entry

```bash

sudo setfacl -m g:developers:r-x /tmp/acl_test2

```

## What the command does

Gives members of the named group `developers` read and execute ACL permissions.

Inspect:

```bash

sudo getfacl /tmp/acl_test2

```

---

# 33. Set the ACL mask

Run:

```bash

sudo setfacl -m m::r-x /tmp/acl_test2

```

## What the command does

Sets the ACL mask to:

```text

r-x

```

This limits the maximum effective ACL permissions of:

- Named users

- Named groups

- The owning-group entry

For example, `alice` may have an entry showing `rwx`, but write will not be effective while the mask is only `r-x`.

Inspect:

```bash

sudo getfacl /tmp/acl_test2

```

You may see:

```text

user:alice:rwx                 #effective:r-x

```

---

# 34. Remove access for others

Run:

```bash

sudo setfacl -m o::--- /tmp/acl_test2

```

## What the command does

Sets the base `other` ACL entry to no permissions.

Inspect:

```bash

sudo getfacl /tmp/acl_test2

```

The relevant result should include:

```text

other::---

```

Run:

```bash

ls -ld /tmp/acl_test2

```

A `+` after the mode indicates extended ACL information.

---

# 35. Create the third ACL practice directory

Start clean:

```bash

sudo rm -rf /tmp/acl_test3

sudo mkdir /tmp/acl_test3

```

Inspect:

```bash

sudo getfacl /tmp/acl_test3

```

---

# 36. Add an access ACL for `alice`

Run:

```bash

sudo setfacl -m u:alice:r-x /tmp/acl_test3

```

## What the command does

Gives `alice` read and execute access to the directory itself.

Inspect:

```bash

sudo getfacl /tmp/acl_test3

```

---

# 37. Add a default ACL for `alice`

Run:

```bash

sudo setfacl -d -m u:alice:r-x /tmp/acl_test3

```

## What the command does

- `-d` applies the operation to the default ACL.

- `-m` modifies or adds an entry.

- `u:alice:r-x` adds a default named-user entry.

- New children can inherit access ACL entries based on this default ACL.

The `setfacl` documentation states that `-d` makes operations apply to the default ACL. 【8-1e6253】【9-a4702d】

Inspect:

```bash

sudo getfacl /tmp/acl_test3

```

Look for both:

```text

user:alice:r-x

default:user:alice:r-x

```

The first is an access ACL on the directory.

The second is an inheritance template for new children.

---

# 38. Create new children to test inheritance

Run:

```bash

sudo touch /tmp/acl_test3/inherited_file

sudo mkdir /tmp/acl_test3/inherited_directory

```

## What the commands do

- `touch` creates a new regular file.

- `mkdir` creates a new directory.

- Because they are created after the default ACL, they inherit appropriate ACL entries.

Inspect the parent:

```bash

sudo getfacl /tmp/acl_test3

```

Inspect the file:

```bash

sudo getfacl /tmp/acl_test3/inherited_file

```

Inspect the child directory:

```bash

sudo getfacl /tmp/acl_test3/inherited_directory

```

## Important difference

The new regular file receives inherited access ACL entries, but execute permissions can be restricted by the mode requested when creating an ordinary file.

The new directory can also inherit a default ACL, allowing inheritance to continue to later descendants.

---

# 39. Graded lab: final required state

The following steps create the objects required for automatic checking.

Do not delete them afterward.

The required objects are:

```text

operators

operator1

/tmp/shared

/tmp/shared/initial.txt

/tmp/shared/group-only.txt

/tmp/shared/inherited.txt

/tmp/shared/restricted.txt

```

---

# 40. Lab Step 1: Return to your administrative account

Check:

```bash

whoami

```

If the output is not your normal course account, leave the current subshell:

```bash

exit

```

Run `whoami` again.

All account-creation commands in the next steps must be run from your authorized administrative account.

---

# 41. Lab Step 2: Create the `operators` group

Check first:

```bash

getent group operators

```

## What the command does

Searches for the `operators` group.

If it prints an entry, the group already exists. Do not create a duplicate.

If it prints nothing, create it:

```bash

sudo groupadd operators

```

## What the command does

Creates a local group named `operators`.

Verify:

```bash

getent group operators

```

Expected format:

```text

operators:x:SOME_GID:

```

---

# 42. Lab Step 3: Create `operator1` with a home directory

Check first:

```bash

getent passwd operator1

```

If no account is returned, create it:

```bash

sudo useradd -m -s /bin/bash operator1

```

## What the command does

- `sudo` supplies administrative privileges.

- `useradd` creates the account.

- `-m` creates `/home/operator1`.

- `-s /bin/bash` sets Bash as the login shell.

- `operator1` is the account name.

Verify:

```bash

getent passwd operator1

```

Check its home:

```bash

sudo ls -ld /home/operator1

```

---

# 43. Lab Step 4: Add `operator1` to `operators`

Run:

```bash

sudo usermod -aG operators operator1

```

## What the command does

- `usermod` modifies an existing account.

- `-G operators` specifies a supplementary group.

- `-a` means append instead of replacing existing supplementary memberships.

- `operator1` is the account being modified.

> [!danger]

> Do not omit `-a`.

>

> `usermod -G` without `-a` can replace the existing supplementary-group list.

Verify:

```bash

id operator1

```

The output should include:

```text

operators

```

You can also use:

```bash

groups operator1

```

---

# 44. Lab Step 5: Open a login shell as `operator1`

From your administrative account, run:

```bash

sudo -iu operator1

```

## What the command does

- `sudo` uses the configured privilege policy.

- `-i` requests a login-style environment.

- `-u operator1` selects `operator1` as the target user.

This is appropriate even if `operator1` does not have a local password.

An alternative, if authorized, is:

```bash

sudo su - operator1

```

The `-` requests the target user's login environment.

Confirm the identity:

```bash

whoami

```

Expected output:

```text

operator1

```

Confirm the home directory:

```bash

printf '%s\n' "$HOME"

```

Expected output:

```text

/home/operator1

```

---

# 45. Lab Step 6: Inspect the initial `umask`

## Run as `operator1`

```bash

umask

```

## What the command does

Displays the current login shell's file-creation mask in octal form.

Record the result in your notes.

Also display it symbolically:

```bash

umask -S

```

Do not change it yet.

---

# 46. Lab Step 7: Create `/tmp/shared`

## Run as `operator1`

First check whether an old lab directory exists:

```bash

ls -ld /tmp/shared 2>/dev/null

```

If this is your first attempt and no output is shown, create it:

```bash

mkdir /tmp/shared

```

## What the command does

Creates `/tmp/shared` with permissions derived from:

- The mode requested by `mkdir`

- `operator1`'s current `umask`

Inspect it:

```bash

ls -ld /tmp/shared

```

Inspect numeric ownership and mode:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' /tmp/shared

```

At this point, `operator1` should own the directory.

Its initial group will normally be `operator1`'s primary group, not automatically the supplementary `operators` group.

---

# 47. Lab Step 8: Create `initial.txt`

## Run as `operator1`

```bash

touch /tmp/shared/initial.txt

```

## What the command does

Creates an empty file using the current shell's `umask`.

Inspect:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/initial.txt

```

Record:

- Owner

- Group

- Mode

The file should normally belong to `operator1` and its primary group.

---

# 48. Lab Step 9: Leave the `operator1` shell temporarily

Run:

```bash

exit

```

## What the command does

Closes the `operator1` login shell and returns to your administrative shell.

Confirm:

```bash

whoami

```

The output should be your normal course account.

---

# 49. Lab Step 10: Change `/tmp/shared` to group `operators`

## Run as your administrative account

```bash

sudo chgrp operators /tmp/shared

```

## What the command does

- `sudo` provides administrative permission.

- `chgrp` changes group ownership.

- `operators` becomes the directory's owning group.

- The owning user remains `operator1`.

Inspect:

```bash

ls -ld /tmp/shared

```

More precise output:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' /tmp/shared

```

Expected owner and group:

```text

owner=operator1

group=operators

```

At this point, the directory does not necessarily have setgid.

---

# 50. Lab Step 11: Re-enter `operator1`'s login shell

Run:

```bash

sudo -iu operator1

```

Confirm:

```bash

whoami

id

```

Expected user:

```text

operator1

```

The `id` output should include supplementary group `operators`.

---

# 51. Lab Step 12: Create `group-only.txt`

## Run as `operator1`

```bash

touch /tmp/shared/group-only.txt

```

## What the command does

Creates a new file in the group-owned directory.

Inspect:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/group-only.txt

```

## What this demonstrates

Changing only the directory's group does not, by itself, require new files to inherit that group.

Without setgid on the directory, `group-only.txt` will normally use the creating process's effective or filesystem group, commonly `operator1`'s primary group.

Record the actual group shown by `stat`.

---

# 52. Lab Step 13: Set setgid on `/tmp/shared`

## Run as `operator1`

Because `operator1` owns `/tmp/shared` and is a member of its group, it should be able to add setgid:

```bash

chmod g+s /tmp/shared

```

## What the command does

- `chmod` changes permission bits.

- `g+s` adds the setgid bit.

- On a directory, setgid causes newly created children to inherit the directory's group.

Inspect:

```bash

ls -ld /tmp/shared

```

Look for `s` in the group execute position:

```text

drwxr-s...

```

Display the octal mode:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' /tmp/shared

```

The octal mode should now include a leading `2`, such as:

```text

2755

```

The exact ordinary permission digits depend on the initial `umask`.

---

# 53. Lab Step 14: Create `inherited.txt`

## Run as `operator1`

```bash

touch /tmp/shared/inherited.txt

```

Inspect:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/inherited.txt

```

## Expected group

The group should now be:

```text

operators

```

This demonstrates group inheritance through the setgid directory.

Compare the two files:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/group-only.txt \

/tmp/shared/inherited.txt

```

Expected conceptual difference:

```text

group-only.txt  -> original primary group

inherited.txt   -> operators

```

---

# 54. Lab Step 15: Temporarily set `umask 027`

## Run as `operator1`

First display the current mask:

```bash

umask

```

Now change it:

```bash

umask 027

```

## What the command does

Changes the mask for:

- The current `operator1` shell

- Processes started from this shell

It does not automatically make the change persistent.

Confirm:

```bash

umask

```

Expected output:

```text

0027

```

Some shells may display it without the leading zero.

---

# 55. Lab Step 16: Create `restricted.txt`

## Run as `operator1`

```bash

touch /tmp/shared/restricted.txt

```

## What the command does

Creates a regular file while the current `umask` is `027`.

An ordinary file is commonly requested with mode `0666`.

The mask removes:

- Group write

- All permissions for others

The typical result is:

```text

0640

```

Inspect:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/restricted.txt

```

Expected important values:

```text

owner=operator1

group=operators

mode=640

```

The group is inherited because `/tmp/shared` has setgid.

The mode is restricted by `umask 027`.

---

# 56. Lab Step 17: Leave the shell

Run:

```bash

exit

```

## What the command does

Closes the `operator1` login shell.

The temporary `umask 027` disappears with that shell.

Confirm your administrative identity:

```bash

whoami

```

---

# 57. Lab Step 18: Open a fresh login shell as `operator1`

Run:

```bash

sudo -iu operator1

```

Confirm:

```bash

whoami

umask

```

## What this verifies

The mask should return to the value supplied by `operator1`'s login configuration.

It should not remain `027` solely because it was set in the previous shell.

Record the actual result.

Leave again:

```bash

exit

```

---

# 58. Lab Step 19: Determine which startup file is used

## Run as your administrative account

Inspect the files:

```bash

sudo ls -la /home/operator1

```

Check for existing mask configuration:

```bash

sudo grep -n '^[[:space:]]*umask' \

/home/operator1/.bash_profile \

/home/operator1/.bash_login \

/home/operator1/.profile \

/home/operator1/.bashrc \

2>/dev/null

```

## What the command does

- Searches common Bash startup files.

- `-n` includes line numbers.

- The pattern selects lines beginning with optional whitespace followed by `umask`.

- `2>/dev/null` hides messages for files that do not exist.

For a Bash login shell, Bash normally checks login startup files in this order:

```text

~/.bash_profile

~/.bash_login

~/.profile

```

and uses the first applicable one it finds.

On Rocky Linux, a created user's `.bash_profile` commonly loads `.bashrc`, but inspect the actual files instead of assuming.

---

# 59. Lab Step 20: Back up the startup files

Run:

```bash

sudo cp -a /home/operator1/.bash_profile \

/home/operator1/.bash_profile.before-week4

```

## What the command does

- `cp` copies the file.

- `-a` preserves metadata as much as possible.

- Creates a backup before editing.

If `.bash_profile` does not exist, create it carefully instead:

```bash

sudo touch /home/operator1/.bash_profile

sudo chown operator1:operator1 /home/operator1/.bash_profile

```

Do not overwrite an existing startup file with a new blank file.

---

# 60. Lab Step 21: Configure persistent `umask 007`

## Recommended approach on the course VM

Edit `operator1`'s `.bash_profile`:

```bash

sudo vim /home/operator1/.bash_profile

```

## What the command does

Opens the login startup file with administrative permission.

Inside Vim:

1. Press `G` to go to the last line.

2. Press `o` to open a new line.

3. Type:

```bash

umask 007

```

4. Press `Esc`.

5. Type:

```text

:wq

```

6. Press Enter.

## Why this location is used

A login shell reads login startup configuration. The exercise specifically requires verifying the value in a fresh login shell.

If `.bash_profile` already contains a `umask` line, update the relevant line instead of adding multiple conflicting lines.

---

# 61. Noninteractive alternative for adding the mask

If there is no existing `umask` line and you are certain that appending is appropriate, run:

```bash

printf '\numask 007\n' | sudo tee -a /home/operator1/.bash_profile >/dev/null

```

## What the command does

- `printf` produces a newline and `umask 007`.

- `|` sends it to `tee`.

- `sudo tee -a` appends with administrative privileges.

- `>/dev/null` hides the copy printed by `tee`.

Then restore the correct file owner:

```bash

sudo chown operator1:operator1 /home/operator1/.bash_profile

```

Do not use the append command repeatedly because it would create duplicate lines.

---

# 62. Verify the saved configuration

Run:

```bash

sudo tail -n 10 /home/operator1/.bash_profile

```

## What the command does

Displays the final ten lines of the file.

Confirm that the relevant line is:

```bash

umask 007

```

Check ownership:

```bash

sudo ls -l /home/operator1/.bash_profile

```

The file should belong to `operator1`.

---

# 63. Lab Step 22: Open another fresh login shell

Run:

```bash

sudo -iu operator1

```

Confirm:

```bash

whoami

umask

umask -S

```

Expected numeric result:

```text

0007

```

Possible symbolic result:

```text

u=rwx,g=rwx,o=

```

This confirms that the persistent value was loaded in a fresh login shell.

---

# 64. Verify the final graded objects

## Run as `operator1` or your administrative account

Inspect identity:

```bash

id operator1

```

The output must include:

```text

operators

```

Inspect the directory and all files:

```bash

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared \

/tmp/shared/initial.txt \

/tmp/shared/group-only.txt \

/tmp/shared/inherited.txt \

/tmp/shared/restricted.txt

```

## What to check

### `/tmp/shared`

- Owner should be `operator1`.

- Group should be `operators`.

- Mode should include setgid.

### `initial.txt`

- Must exist.

- It was created before the directory's group was changed.

### `group-only.txt`

- Must exist.

- It was created after changing the directory's group but before setgid.

- Its group should demonstrate that an ordinary group change alone did not force inheritance.

### `inherited.txt`

- Must exist.

- Its group should be `operators`.

### `restricted.txt`

- Must exist.

- Its group should be `operators`.

- Its mode should be `640`.

---

# 65. Final combined verification

Run:

```bash

printf '%s\n' '--- Group ---'

getent group operators

printf '%s\n' '--- User ---'

getent passwd operator1

id operator1

printf '%s\n' '--- Directory and files ---'

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared \

/tmp/shared/initial.txt \

/tmp/shared/group-only.txt \

/tmp/shared/inherited.txt \

/tmp/shared/restricted.txt

printf '%s\n' '--- Fresh login umask ---'

sudo -iu operator1 bash -c 'printf "user=%s home=%s umask=" "$(whoami)" "$HOME"; umask'

```

## What the final command does

```bash

sudo -iu operator1 bash -c '...'

```

- Starts a login-style session as `operator1`.

- Runs a Bash command.

- Prints the user, home directory, and mask.

- The mask should be `0007` or an equivalent displayed form.

---

# 66. Do not clean up the graded lab

Do not run:

```bash

sudo userdel -r operator1

```

Do not run:

```bash

sudo groupdel operators

```

Do not run:

```bash

sudo rm -rf /tmp/shared

```

The instructions explicitly require keeping the account, group, directory, and test files for automatic checking.

The separate ACL practice directories are not listed as graded final objects, but leave them in place unless the instructor says to remove them.

---

# 67. Compact lab command order

> [!warning]

> This is a summary. Read the detailed steps before running it so that you understand which identity should execute each command.

## Run as your normal administrative account

```bash

getent group operators >/dev/null || sudo groupadd operators

getent passwd operator1 >/dev/null || sudo useradd -m -s /bin/bash operator1

sudo usermod -aG operators operator1

id operator1

sudo -iu operator1

```

## Run inside the first `operator1` login shell

```bash

whoami

umask

umask -S

mkdir /tmp/shared

stat -c '%n owner=%U group=%G mode=%a permissions=%A' /tmp/shared

touch /tmp/shared/initial.txt

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/initial.txt

exit

```

## Run as your administrative account

```bash

sudo chgrp operators /tmp/shared

stat -c '%n owner=%U group=%G mode=%a permissions=%A' /tmp/shared

sudo -iu operator1

```

## Run inside the second `operator1` login shell

```bash

whoami

touch /tmp/shared/group-only.txt

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/group-only.txt

chmod g+s /tmp/shared

stat -c '%n owner=%U group=%G mode=%a permissions=%A' /tmp/shared

touch /tmp/shared/inherited.txt

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/inherited.txt

umask 027

touch /tmp/shared/restricted.txt

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared/restricted.txt

exit

```

## Run as your administrative account

```bash

sudo -iu operator1

```

## Run inside the fresh `operator1` shell

```bash

whoami

umask

exit

```

## Run as your administrative account

```bash

sudo cp -a /home/operator1/.bash_profile \

/home/operator1/.bash_profile.before-week4

sudo vim /home/operator1/.bash_profile

```

Add:

```bash

umask 007

```

Then verify:

```bash

sudo tail -n 10 /home/operator1/.bash_profile

sudo chown operator1:operator1 /home/operator1/.bash_profile

sudo -iu operator1

```

## Run inside the final fresh `operator1` login shell

```bash

whoami

umask

umask -S

```

Expected numeric mask:

```text

0007

```

Leave the shell:

```bash

exit

```

## Final verification from the administrative account

```bash

getent group operators

getent passwd operator1

id operator1

stat -c '%n owner=%U group=%G mode=%a permissions=%A' \

/tmp/shared \

/tmp/shared/initial.txt \

/tmp/shared/group-only.txt \

/tmp/shared/inherited.txt \

/tmp/shared/restricted.txt

sudo -iu operator1 bash -c 'printf "Fresh login umask: "; umask'

```