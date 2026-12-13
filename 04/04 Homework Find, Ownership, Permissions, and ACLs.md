# 2. Important distinction: commands and output

Two files contain commands:

```text

homework-find.sh

homework-ownership.sh

homework-acl.sh

```

One file contains only meaningful output:

```text

homework-find.txt

```

Do not put commands, explanations, or headings in `homework-find.txt`.

---

# 3. Step 1: Connect to the course VM

## Where to use the command

Run the SSH command on your own computer if SSH is how you access the course VM:

```bash

ssh UNI_ID@COURSE_VM_ADDRESS

```

Replace:

- `UNI_ID` with your university ID

- `COURSE_VM_ADDRESS` with the VM address provided by the course

After connecting, every remaining command should be run inside the course VM terminal.

Confirm your identity:

```bash

whoami

```

## What the command does

`whoami` displays the username of the current session.

The output should be your university ID.

Confirm the machine:

```bash

hostname

```

## What the command does

`hostname` displays the name of the current computer.

---

# 4. Step 2: Define your university ID

## Where to use the command

Run this inside the course VM terminal:

```bash

UNI_ID='YOUR_REAL_UNIVERSITY_ID'

```

Replace `YOUR_REAL_UNIVERSITY_ID` with your actual ID.

Example only:

```text

UNI_ID='abc123'

```

## What the command does

Creates a shell variable named `UNI_ID`.

The variable exists in the current terminal session and can be used as:

```bash

"$UNI_ID"

```

Confirm it:

```bash

printf 'University ID: %s\n' "$UNI_ID"

```

## What the command does

Prints the value stored in `UNI_ID`.

Do not continue if the displayed value is wrong.

---

# 5. Step 3: Go to the Git repository

## Where to use the command

Run inside the course VM:

```bash

cd "/home/$UNI_ID/ics0021"

```

## What the command does

- `cd` changes the current directory.

- `"/home/$UNI_ID/ics0021"` resolves to your repository path.

- Quotation marks protect the path from shell parsing problems.

Confirm your location:

```bash

pwd

```

## What the command does

Prints the full path of the current directory.

Expected format:

```text

/home/YOUR_REAL_ID/ics0021

```

Check Git:

```bash

git status

```

## What the command does

Displays:

- The current branch

- Modified files

- Untracked files

- Files ready to commit

If Git reports that this is not a repository, stop and locate the correct `ics0021` directory.

---

# 6. Step 4: Create the homework directory

Run:

```bash

mkdir -p "/home/$UNI_ID/ics0021/04"

```

## What the command does

- `mkdir` creates a directory.

- `-p` prevents an error if the directory already exists.

- It creates the required `04` directory.

Move into it:

```bash

cd "/home/$UNI_ID/ics0021/04"

```

Confirm:

```bash

pwd

```

Expected format:

```text

/home/YOUR_REAL_ID/ics0021/04

```

List its current contents:

```bash

ls -la

```

## What the command does

Displays all entries, including hidden files.

> [!warning]

> If homework files already exist, inspect them before overwriting them.

---

# 7. Step 5: Learn the relevant `find` structure

The general form is:

```bash

find STARTING_PATH CONDITIONS ACTION

```

For this assignment:

- `STARTING_PATH` tells `find` where to search.

- Conditions select matching paths.

- `-print` prints the matching absolute paths.

GNU `find` searches the directory hierarchy starting at the supplied path and evaluates its expression for each path. If no action is supplied, `-print` is normally implied, but this assignment should use explicit `-print` for clarity. 【1-e3e689】【2-640ceb】

Useful tests:

```text

-type f

```

Select regular files.

```text

-type d

```

Select directories.

```text

-name 'PATTERN'

```

Match a filename using a shell-style pattern.

```text

-user USERNAME

```

Match a particular owner.

```text

-group GROUPNAME

```

Match a particular group.

```text

-nogroup

```

Match paths whose numeric GID has no corresponding known group name.

```text

-perm /111

```

Match paths on which at least one execute bit is set.

```text

-maxdepth 1

```

Inspect only the starting directory and entries directly under it.

```text

-mindepth 1

```

Do not consider the starting path itself.

```text

-path PATTERN

```

Match a complete path.

```text

-prune

```

Do not descend into a matching directory.

```text

-size +1048575c

```

Match files larger than 1,048,575 bytes, which means at least 1,048,576 bytes or 1 MiB.

```text

-print

```

Print a matching path.

Absolute starting paths are useful here because the assignment requires absolute output paths. The `find` documentation also recommends absolute starting paths as a safe way to avoid ambiguity in how path arguments are interpreted. 【1-e3e689】【2-640ceb】

---

# 8. Part 1: Find the five suspicious paths

## Important workflow

For each condition:

1. Run the proposed command in the terminal.

2. Examine its output.

3. Confirm that exactly one intended path matches.

4. Save the command in `homework-find.sh`.

5. Save only its matching path in `homework-find.txt`.

Do not redirect all commands immediately into the final file before checking their output.

---

# 9. Find path 1: Executable in a temporary memory-backed filesystem with an unknown group

The common temporary memory-backed filesystem is:

```text

/dev/shm

```

The intended command is:

```bash

sudo find /dev/shm -type f -nogroup -perm /111 -print

```

## Where to use the command

Run it in the course VM terminal.

## What the command does

- `sudo` allows access to entries that your normal account may not be able to inspect.

- `find /dev/shm` searches under `/dev/shm`.

- `-type f` selects regular files.

- `-nogroup` selects files whose numeric GID has no known group name.

- `-perm /111` selects files with at least one execute bit set.

- `-print` prints each matching absolute path.

## Expected result

The assignment expects one planted path.

If the command prints one path, inspect it:

```bash

sudo ls -ln ABSOLUTE_PATH

```

Replace `ABSOLUTE_PATH` with the actual result.

## What the verification command does

- `ls -l` displays detailed information.

- `-n` displays numeric UID and GID values.

- This lets you see the numeric group that has no corresponding group name.

Also check its type:

```bash

sudo file ABSOLUTE_PATH

```

## What the command does

Examines the file's contents and reports its likely file type.

For the homework, the path itself is what goes into `homework-find.txt`.

---

# 10. Find path 2: Directory directly under `/etc` containing your university ID

Run:

```bash

sudo find /etc -mindepth 1 -maxdepth 1 -type d -name "*${UNI_ID}*" -print

```

## Where to use the command

Run it in the course VM terminal.

## What the command does

- `find /etc` searches starting at `/etc`.

- `-mindepth 1` excludes `/etc` itself.

- `-maxdepth 1` prevents searching below entries directly inside `/etc`.

- `-type d` selects directories.

- `-name "*${UNI_ID}*"` selects names containing your university ID.

- `-print` prints the matching absolute path.

The asterisks mean that other characters may appear before or after your university ID.

Verify the result:

```bash

sudo ls -ld ABSOLUTE_PATH

```

## What the command does

Displays details about the directory itself without listing its contents.

---

# 11. Find path 3: File under `/usr`, excluding `/usr/local`, whose owner cannot read it

Run:

```bash

sudo find /usr -path /usr/local -prune -o -type f ! -perm -u=r -print

```

## Where to use the command

Run it in the course VM terminal.

## What the command does

This expression has two parts.

### Exclusion part

```bash

-path /usr/local -prune

```

- `-path /usr/local` matches the `/usr/local` directory.

- `-prune` prevents `find` from descending into it.

### Search part

```bash

-type f ! -perm -u=r -print

```

- `-type f` selects regular files.

- `!` negates the next condition.

- `-perm -u=r` normally means the owner read bit is set.

- `! -perm -u=r` therefore selects files where the owner read bit is not set.

- `-print` prints matching absolute paths.

The `-o` means “or” and connects the prune expression with the real search expression.

> [!important]

> Do not replace this with `! -readable`.

>

> `-readable` tests whether the account running `find` can read the file. The assignment specifically asks for a file that **its owner** cannot read, so the owner read permission bit must be tested.

Verify the result:

```bash

sudo ls -l ABSOLUTE_PATH

```

Look at the first three permission characters after the file-type character.

For example:

```text

--w-------

```

The first character is the file type. The next three characters are the owner's permissions.

The owner's section must not contain `r`.

---

# 12. Find path 4: File directly under `/var` with the required name format

The filename must:

1. Begin with exactly three digits before the remaining name.

2. Contain your university ID.

3. End in a five-letter extension.

4. Be directly under `/var`.

Run:

```bash

sudo find /var -regextype posix-extended -mindepth 1 -maxdepth 1 -type f -regex "/var/[0-9]{3}[^/]*${UNI_ID}[^/]*\.[[:alpha:]]{5}" -print

```

## Where to use the command

Run it in the course VM terminal.

## What the command does

- `find /var` searches `/var`.

- `-regextype posix-extended` enables extended regular-expression syntax.

- `-mindepth 1` excludes `/var` itself.

- `-maxdepth 1` limits the search to files directly under `/var`.

- `-type f` selects regular files.

- `-regex` matches the entire absolute path.

- `/var/` matches the required parent directory.

- `[0-9]{3}` requires the filename to begin with three digits.

- `[^/]*` matches any number of non-slash *haracters.

- `${UNI_ID}` requires *our university ID in the filename.*- `\.` matches the dot before the *xtension.

- `[[:alpha:]]{5}` requi*es exactly five alphabetic extensi*n characters.

- `-print` prints th* matching absolute path.

Verify i*:

```bash

sudo ls -l ABSOLUTE_PAT*

```

Check that:

- It is directl* inside `/var`.

- The filename beg*ns with three digits.

- It contain* your real university ID.

- The ex*ension has five letters.

---

# 1*. Find path 5: File under `/usr`, *xcluding `/usr/local`, at least 1 *iB in size

Run:

```bash

sudo fin* /usr -path /usr/local -prune -o -*ype f -size +1048575c -print

```

*# Where to use the command

Run it*in the course VM terminal.

## Wha* the command does

- `find /usr` s*arches under `/usr`.

- `-path /usr*local -prune` excludes `/usr/local* and its contents.

- `-o` separate* the prune expression from the sea*ch expression.

- `-type f` selects*regular files.

- `-size +1048575c`*selects files larger than 1,048,57* bytes.

- `c` means the size is me*sured in bytes.

- Therefore, the m*nimum matching size is 1,048,576 b*tes, which is 1 MiB.

- `-print` pr*nts matching absolute paths.

## I*portant issue

A normal Linux inst*llation may contain many files und*r `/usr` that are at least 1 MiB.

*The course VM may have been design*d so that the planted file is iden*ifiable among the results, but thi* command may produce several paths*

Inspect the output carefully and*compare unusual files, ownership, *ermissions, names, and locations.

*To show sizes in bytes, use:

```b*sh

sudo find /usr -path /usr/local*-prune -o -type f -size +1048575c *printf '%s %p\n'

```

## What the *ommand does

- `%s` prints the siz* in bytes.

- `%p` prints the absol*te path.

- `\n` starts a new outpu* line.

To sort by size:

```bash

*udo find /usr -path /usr/local -pr*ne -o -type f -size +1048575c -pri*tf '%s %p\n' | sort -n

```

## Wha* the command does

- `find` prints*file sizes and paths.

- `|` sends *hat output to `sort`.

- `sort -n` *orts numerically by the initial si*e value.

> [!warning]

> The submi*ted `homework-find.sh` must still *ontain one `find` command for this*condition.

>

> Do not put the diag*ostic `find | sort` pipeline into *he submission if the instructor re*uires specifically one `find` comm*nd per line.

Verify a selected pa*h:

```bash

sudo stat -c 'Path: %n*nSize: %s bytes%nOwner: %U%nGroup:*%G%nPermissions: %A' ABSOLUTE_PATH*```

## What the command does

`st*t` displays selected metadata:

- *%n` = path

- `%s` = size in bytes

* `%U` = owner name

- `%G` = group *ame

- `%A` = symbolic permissions

*The size must be at least:

```tex*

1048576 bytes

```

---

# 14. Ste* 6: Create `homework-find.sh`

The*file must contain the five `find` *ommands in the same order as the f*ve paths in `homework-find.txt`.

*se your real university ID directl* in the submitted commands instead*of depending on an interactive she*l variable.

Open the file:

```ba*h

vim "/home/$UNI_ID/ics0021/04/ho*ework-find.sh"

```

## What the co*mand does

Opens the required comm*nd file in Vim.

Insert these comm*nds, replacing `YOUR_REAL_UNIVERSI*Y_ID`:

```bash

sudo find /dev/shm*-type f -nogroup -perm /111 -print*sudo find /etc -mindepth 1 -maxdep*h 1 -type d -name "*YOUR_REAL_UNIV*RSITY_ID*" -print

sudo find /usr -*ath /usr/local -prune -o -type f !*-perm -u=r -print

sudo find /var -*egextype posix-extended -mindepth * -maxdepth 1 -type f -regex "/var/*0-9]{3}[^/]*YOUR_REAL_UNIVERSITY_I*[^/]*\.[[:alpha:]]{5}" -print

sudo*find /usr -path /usr/local -prune *o -type f -size +1048575c -print

`*`

Inside Vim:

1. Press `i`.

2. P*ste the commands.

3. Press `Esc`.

*. Type `:wq`.

5. Press Enter.

## *ritical format requirements

The f*rst line must begin immediately wi*h:

```text

sudo find

```

Do not *dd:

```bash

#!/bin/bash

```

Do n*t add:

```text

# Find commands

``*

Do not add a blank first line.

*heck the file with line numbers:

*``bash

cat -n "/home/$UNI_ID/ics00*1/04/homework-find.sh"

```

## Wha* the command does

Displays the fi*e with line numbers.

It should ha*e exactly five nonempty lines.

Co*firm the line count:

```bash

wc -* "/home/$UNI_ID/ics0021/04/homewor*-find.sh"

```

Expected result:

`*`text

5 /home/YOUR_ID/ics0021/04/h*mework-find.sh

```

---

# 15. Ste* 7: Test the saved find commands

*un:

```bash

cd "/home/$UNI_ID/ics*021/04"

```

Then:

```bash

bash h*mework-find.sh

```

## What the co*mand does

Starts Bash and execute* each saved command in order.

Do *ot use:

```bash

./homework-find.s*

```

for this file because the in*tructions explicitly say not to in*lude a shebang. Running it with `b*sh` is clear and reliable.

Review*the output carefully.

The first l*ne of output should correspond to *he first command, the second inten*ed path to the second command, and*so on.

If a command produces seve*al paths, do not blindly copy all *f them. Determine which path satis*ies the planted-file requirement.

*---

# 16. Step 8: Create `homewor*-find.txt`

Open the file:

```bas*

vim "/home/$UNI_ID/ics0021/04/hom*work-find.txt"

```

Enter exactly *he five confirmed absolute paths:

*```text

/PATH/FOR/CONDITION/1

/PAT*/FOR/CONDITION/2

/PATH/FOR/CONDITI*N/3

/PATH/FOR/CONDITION/4

/PATH/FO*/CONDITION/5

```

Replace every pl*ceholder with the real path.

## R*quired order

Use the same order a* the commands:

1. Executable unde* the memory-backed temporary files*stem with an unknown group

2. Dire*tory directly under `/etc` contain*ng your university ID

3. File unde* `/usr`, excluding `/usr/local`, w*ose owner lacks read permission

4.*Direct child of `/var` with the re*uired filename

5. File under `/usr*, excluding `/usr/local`, at least*1 MiB

The instructions allow any *ath order, but the commands and pa*hs must use the same order. Keepin* the assignment's original order i* the simplest approach.

## Do not*include

Do not include:

```text

*uspicious paths

```

Do not includ*:

```text

1.

```

Do not include *ommand output metadata.

Do not in*lude blank lines.

Do not include *xplanations.

---

# 17. Step 9: V*lidate `homework-find.txt`

Displa* it with line numbers:

```bash

ca* -n "/home/$UNI_ID/ics0021/04/home*ork-find.txt"

```

It must show ex*ctly five lines.

Count them:

```*ash

wc -l "/home/$UNI_ID/ics0021/0*/homework-find.txt"

```

Expected:*

```text

5 /home/YOUR_ID/ics0021/0*/homework-find.txt

```

Check for *lank lines:

```bash

grep -n '^$' */home/$UNI_ID/ics0021/04/homework-*ind.txt"

```

## What the command *oes

Searches for empty lines.

Ex*ected result:

```text

No output

`*`

Check that every line begins wi*h `/`:

```bash

awk 'substr($0,1,1* != "/" {print "Invalid non-absolu*e path on line " NR ": " $0}' "/ho*e/$UNI_ID/ics0021/04/homework-find*txt"

```

## What the command does*

Prints a warning for any line tha* does not begin with `/`.

Expecte* result:

```text

No output

```

C*eck that every submitted path curr*ntly exists:

```bash

while IFS= r*ad -r path

do

    if sudo test -e *$path"; then

        echo "OK: $pa*h"

    else

        echo "MISSING:*$path"

    fi

done < "/home/$UNI_I*/ics0021/04/homework-find.txt"

```*

Every result should begin with:

*``text

OK:

```

---

# 18. Part 2:*Understand the required ownership *nd permissions

The assignment req*ires:

## `file1`

Path:

```text

*home/UNI_ID/file1

```

Ownership:

*```text

User: hwuser1

Group: hwgro*p1

```

Permissions:

```text

Owne*: read and write

Group: read only

*thers: no access

```

Symbolic mod*:

```text

rw-r-----

```

Numeric *ode:

```text

640

```

---

## `fi*e2`

Path:

```text

/home/UNI_ID/f*le2

```

Ownership:

```text

User:*hwuser2

Group: hwgroup2

```

Permi*sions:

```text

Owner: read and ex*cute

Group: read, write, and execu*e

Others: no access

```

Symbolic *ode:

```text

r-xrwx---

```

Numer*c mode:

```text

570

```

Explanat*on:

- Owner `r-x` = `4 + 1 = 5`

-*Group `rwx` = `4 + 2 + 1 = 7`

- Ot*ers `---` = `0`

---

## `file3`

*ath:

```text

/home/UNI_ID/file3

`*`

Ownership:

```text

User: hwuse*3

Group: hwgroup3

```

Permissions*

```text

Everyone: read, write, a*d execute

```

Symbolic mode:

```*ext

rwxrwxrwx

```

Numeric mode:

*``text

777

```

---

# 19. Step 10* Confirm the users, groups, and fi*es exist

Check the users:

```bas*

getent passwd hwuser1

getent pass*d hwuser2

getent passwd hwuser3

``*

## What the commands do

Each co*mand checks whether the specified *ser exists in the system's configu*ed account database.

Each should *rint one account entry.

Check the*groups:

```bash

getent group hwgr*up1

getent group hwgroup2

getent g*oup hwgroup3

```

## What the comm*nds do

Each command checks whethe* the specified group exists.

Each*should print one group entry.

Che*k the files:

```bash

ls -l "/home*$UNI_ID/file1" "/home/$UNI_ID/file*" "/home/$UNI_ID/file3"

```

## Wh*t the command does

Displays the e*isting ownership and permissions.

*> [!danger]

> If a required user, *roup, or file is missing, do not c*eate or remove unrelated objects. *echeck that you are on the correct*course VM and that `UNI_ID` is cor*ect.

---

# 20. Step 11: Create `*omework-ownership.sh`

Unlike `hom*work-find.sh`, this must be an exe*utable Bash script. Therefore, it *hould have a shebang.

Open it:

`*`bash

vim "/home/$UNI_ID/ics0021/0*/homework-ownership.sh"

```

Inser* this content, replacing `YOUR_REA*_UNIVERSITY_ID`:

```bash

#!/bin/b*sh

chown hwuser1:hwgroup1 /home/Y*UR_REAL_UNIVERSITY_ID/file1

chmod *40 /home/YOUR_REAL_UNIVERSITY_ID/f*le1

chown hwuser2:hwgroup2 /home/*OUR_REAL_UNIVERSITY_ID/file2

chmod*570 /home/YOUR_REAL_UNIVERSITY_ID/*ile2

chown hwuser3:hwgroup3 /home*YOUR_REAL_UNIVERSITY_ID/file3

chmo* 777 /home/YOUR_REAL_UNIVERSITY_ID*file3

```

## What each command do*s

### File 1 ownership

```bash

c*own hwuser1:hwgroup1 /home/YOUR_RE*L_UNIVERSITY_ID/file1

```

- `chow*` changes ownership.

- `hwuser1` b*comes the owning user.

- `hwgroup1* becomes the owning group.

- The c*lon separates the user and group.

*### File 1 permissions

```bash

ch*od 640 /home/YOUR_REAL_UNIVERSITY_*D/file1

```

- `chmod` changes sta*dard permission bits.

- `6` gives *he owner read and write.

- `4` giv*s the group read only.

- `0` gives*others no access.

### File 2 owne*ship

```bash

chown hwuser2:hwgrou*2 /home/YOUR_REAL_UNIVERSITY_ID/fi*e2

```

Assigns user `hwuser2` and*group `hwgroup2`.

### File 2 perm*ssions

```bash

chmod 570 /home/YO*R_REAL_UNIVERSITY_ID/file2

```

- *5` gives the owner read and execut*.

- `7` gives the group full acces*.

- `0` gives others no access.

#*# File 3 ownership

```bash

chown *wuser3:hwgroup3 /home/YOUR_REAL_UN*VERSITY_ID/file3

```

Assigns user*`hwuser3` and group `hwgroup3`.

#*# File 3 permissions

```bash

chmo* 777 /home/YOUR_REAL_UNIVERSITY_ID*file3

```

Gives read, write, and *xecute permission to the owner, gr*up, and others.

## Why this scrip* can be rerun

`chown` and `chmod`*set the requested state directly.

*Running the same commands again le*ves the files in the same ownershi* and permission state.

---

# 21.*Step 12: Check and enable the owne*ship script

Check the syntax:

``*bash

bash -n "/home/$UNI_ID/ics002*/04/homework-ownership.sh"

```

##*What the command does

- `bash -n`*checks Bash syntax.

- It does not *xecute the ownership changes.

Exp*cted result:

```text

No output

``*

Make the script executable:

```*ash

chmod 700 "/home/$UNI_ID/ics00*1/04/homework-ownership.sh"

```

#* What the command does

Gives the *epository owner permission to:

- *ead the script

- Modify the script*- Execute the script

It gives no *cript-file access to the group or *thers.

Check:

```bash

ls -l "/ho*e/$UNI_ID/ics0021/04/homework-owne*ship.sh"

```

Expected permission *eginning:

```text

-rwx------

```

---

# 22. Step 13: Run the ownership script

Because changing file ownership requires administrative privileges, run:

```bash

sudo "/home/$UNI_ID/ics0021/04/homework-ownership.sh"

```

## What the command does

- `sudo` runs the script with administrative privileges.

- The script applies all three `chown` commands.

- The script applies all three `chmod` commands.

If it completes successfully, it may print no output.

---

# 23. Step 14: Verify ownership and permissions

Run:

```bash

ls -l "/home/$UNI_ID/file1" "/home/$UNI_ID/file2" "/home/$UNI_ID/file3"

```

Expected structure:

```text

-rw-r----- ... hwuser1 hwgroup1 ... /home/UNI_ID/file1

-r-xrwx--- ... hwuser2 hwgroup2 ... /home/UNI_ID/file2

-rwxrwxrwx ... hwuser3 hwgroup3 ... /home/UNI_ID/file3

```

Check numeric modes and ownership exactly:

```bash

stat -c '%n user=%U group=%G mode=%a permissions=%A' \

"/home/$UNI_ID/file1" \

"/home/$UNI_ID/file2" \

"/home/$UNI_ID/file3"

```

## What the command does

- `stat` displays file metadata.

- `%n` displays the path.

- `%U` displays the owner name.

- `%G` displays the group name.

- `%a` displays numeric permissions.

- `%A` displays symbolic permissions.

Expected important values:

```text

file1 user=hwuser1 group=hwgroup1 mode=640

file2 user=hwuser2 group=hwgroup2 mode=570

file3 user=hwuser3 group=hwgroup3 mode=777

```

---

# 24. Part 3: Understand the required ACLs

An ACL allows permissions to be assigned to specifically named users in addition to the ordinary owner, group, and others entries.

ACL permission letters:

```text

r = read

w = write

x = execute

- = permission absent

```

Named-user ACL syntax:

```text

u:USERNAME:PERMISSIONS

```

Examples:

```text

u:hwuser1:r--

u:hwuser2:rw-

u:hwuser3:r-x

u:hwuser3:---

```

The ACL mask controls the maximum effective permissions available through named-user and group entries.

We will set the masks explicitly so the requested permissions remain effective.

---

# 25. Required ACL entries

## `acl-file1`

```text

hwuser1: read

hwuser2: read

hwuser3: no access

```

Entries:

```text

u:hwuser1:r--

u:hwuser2:r--

u:hwuser3:---

```

Required mask:

```text

m::r--

```

---

## `acl-file2`

```text

hwuser1: read and write

hwuser2: read only

hwuser3: read and write

```

Entries:

```text

u:hwuser1:rw-

u:hwuser2:r--

u:hwuser3:rw-

```

Required mask:

```text

m::rw-

```

---

## `acl-file3`

```text

hwuser1: read only

hwuser2: read and execute

hwuser3: read and execute

```

Entries:

```text

u:hwuser1:r--

u:hwuser2:r-x

u:hwuser3:r-x

```

Required mask:

```text

m::r-x

```

---

# 26. Step 15: Confirm ACL tools and files exist

Check the command:

```bash

command -v setfacl

```

## What the command does

Shows the path to the `setfacl` program.

Expected form:

```text

/usr/bin/setfacl

```

Check the inspection command:

```bash

command -v getfacl

```

Check the files:

```bash

ls -l \

"/home/$UNI_ID/acl-file1" \

"/home/$UNI_ID/acl-file2" \

"/home/$UNI_ID/acl-file3"

```

If a command or file is missing, do not invent a replacement. Recheck the course VM and assignment setup.

---

# 27. Step 16: Create `homework-acl.sh`

Open the script:

```bash

vim "/home/$UNI_ID/ics0021/04/homework-acl.sh"

```

Insert this content, replacing `YOUR_REAL_UNIVERSITY_ID`:

```bash

#!/bin/bash

setfacl -m u:hwuser1:r--,u:hwuser2:r--,u:hwuser3:---,m::r-- /home/YOUR_REAL_UNIVERSITY_ID/acl-file1

setfacl -m u:hwuser1:rw-,u:hwuser2:r--,u:hwuser3:rw-,m::rw- /home/YOUR_REAL_UNIVERSITY_ID/acl-file2

setfacl -m u:hwuser1:r--,u:hwuser2:r-x,u:hwuser3:r-x,m::r-x /home/YOUR_REAL_UNIVERSITY_ID/acl-file3

```

## What the first command does

```bash

setfacl -m u:hwuser1:r--,u:hwuser2:r--,u:hwuser3:---,m::r-- /home/UNI_ID/acl-file1

```

- `setfacl` changes ACL entries.

- `-m` means modify or add entries.

- `u:hwuser1:r--` gives `hwuser1` read access.

- `u:hwuser2:r--` gives `hwuser2` read access.

- `u:hwuser3:---` gives `hwuser3` no access.

- `m::r--` sets the ACL mask to read access.

## What the second command does

```bash

setfacl -m u:hwuser1:rw-,u:hwuser2:r--,u:hwuser3:rw-,m::rw- /home/UNI_ID/acl-file2

```

- Gives `hwuser1` read and write.

- Gives `hwuser2` read only.

- Gives `hwuser3` read and write.

- Sets the mask to read and write.

## What the third command does

```bash

setfacl -m u:hwuser1:r--,u:hwuser2:r-x,u:hwuser3:r-x,m::r-x /home/UNI_ID/acl-file3

```

- Gives `hwuser1` read only.

- Gives `hwuser2` read and execute.

- Gives `hwuser3` read and execute.

- Sets the mask to read and execute.

## Why the script can be run again

`setfacl -m` sets the named entries to the specified values.

Running the same commands again reproduces the same named-user entries and masks instead of adding duplicate entries.

---

# 28. Step 17: Check and enable the ACL script

Check Bash syntax:

```bash

bash -n "/home/$UNI_ID/ics0021/04/homework-acl.sh"

```

Expected result:

```text

No output

```

Make it executable:

```bash

chmod 700 "/home/$UNI_ID/ics0021/04/homework-acl.sh"

```

Verify:

```bash

ls -l "/home/$UNI_ID/ics0021/04/homework-acl.sh"

```

Expected permission beginning:

```text

-rwx------

```

---

# 29. Step 18: Run the ACL script

Run:

```bash

sudo "/home/$UNI_ID/ics0021/04/homework-acl.sh"

```

## What the command does

Executes all three `setfacl` commands with administrative privileges.

If it succeeds, it may print no output.

---

# 30. Step 19: Verify `acl-file1`

Run:

```bash

getfacl "/home/$UNI_ID/acl-file1"

```

## What the command does

Displays the file's ACL.

Look for:

```text

user:hwuser1:r--

user:hwuser2:r--

user:hwuser3:---

mask::r--

```

The exact output also contains base entries such as:

```text

user::...

group::...

other::...

```

Those entries are normal.

---

# 31. Step 20: Verify `acl-file2`

Run:

```bash

getfacl "/home/$UNI_ID/acl-file2"

```

Look for:

```text

user:hwuser1:rw-

user:hwuser2:r--

user:hwuser3:rw-

mask::rw-

```

---

# 32. Step 21: Verify `acl-file3`

Run:

```bash

getfacl "/home/$UNI_ID/acl-file3"

```

Look for:

```text

user:hwuser1:r--

user:hwuser2:r-x

user:hwuser3:r-x

mask::r-x

```

---

# 33. Step 22: Test script reproducibility

The assignment says the ownership and ACL scripts must reproduce the submitted state when run again.

Run both scripts a second time:

```bash

sudo "/home/$UNI_ID/ics0021/04/homework-ownership.sh"

sudo "/home/$UNI_ID/ics0021/04/homework-acl.sh"

```

## What the commands do

Reapply the exact ownership, standard permissions, named-user ACL entries, and ACL masks.

Verify ownership again:

```bash

stat -c '%n user=%U group=%G mode=%a permissions=%A' \

"/home/$UNI_ID/file1" \

"/home/$UNI_ID/file2" \

"/home/$UNI_ID/file3"

```

Verify ACLs again:

```bash

getfacl \

"/home/$UNI_ID/acl-file1" \

"/home/$UNI_ID/acl-file2" \

"/home/$UNI_ID/acl-file3"

```

The required state should still be present.

---

# 34. Step 23: Inspect all four submission files

Run:

```bash

cd "/home/$UNI_ID/ics0021"

```

Display `homework-find.txt`:

```bash

cat -n 04/homework-find.txt

```

It must have exactly five absolute paths.

Display `homework-find.sh`:

```bash

cat -n 04/homework-find.sh

```

It must have exactly five `find` commands and no shebang.

Display the ownership script:

```bash

cat -n 04/homework-ownership.sh

```

Display the ACL script:

```bash

cat -n 04/homework-acl.sh

```

Check script permissions:

```bash

ls -l \

04/homework-find.txt \

04/homework-find.sh \

04/homework-ownership.sh \

04/homework-acl.sh

```

The required executable scripts are:

```text

homework-ownership.sh

homework-acl.sh

```

The assignment does not require `homework-find.sh` to be executable because it explicitly contains no shebang and can be run with Bash.

---

# 35. Step 24: Check for placeholders

Run:

```bash

grep -R -n 'UNI_ID\|YOUR_REAL_UNIVERSITY_ID\|PATH/FOR/CONDITION' \

04/homework-find.txt \

04/homework-find.sh \

04/homework-ownership.sh \

04/homework-acl.sh

```

## What the command does

Searches all four files for placeholder text that should have been replaced.

Expected result:

```text

No output

```

If there is output, edit the affected file and replace the placeholder with your real university ID or real path.

---

# 36. Step 25: Check for Windows line endings

Run:

```bash

file \

04/homework-find.txt \

04/homework-find.sh \

04/homework-ownership.sh \

04/homework-acl.sh

```

## What the command does

Reports information about each file.

If it mentions:

```text

CRLF line terminators

```

convert the file to Linux line endings if `dos2unix` is available:

```bash

dos2unix \

04/homework-find.txt \

04/homework-find.sh \

04/homework-ownership.sh \

04/homework-acl.sh

```

This may not be necessary when files are created directly on the course VM.

---

# 37. Step 26: Check Git status

Run:

```bash

git status

```

## What the command does

Shows which files are untracked or modified.

The four required files should appear:

```text

04/homework-find.txt

04/homework-find.sh

04/homework-ownership.sh

04/homework-acl.sh

```

Do not stage `feedback.txt` unless the course explicitly asks you to submit it.

---

# 38. Step 27: Review the changes

For tracked files, run:

```bash

git diff -- \

04/homework-find.txt \

04/homework-find.sh \

04/homework-ownership.sh \

04/homework-acl.sh

```

## What the command does

Shows unstaged changes in the four files.

For new untracked files, use `cat` as shown earlier because ordinary `git diff` may not display them yet.

---

# 39. Step 28: Stage exactly the four required files

Run:

```bash

git add \

04/homework-find.txt \

04/homework-find.sh \

04/homework-ownership.sh \

04/homework-acl.sh

```

## What the command does

Stages exactly the four required submission files.

This is safer than:

```bash

git add .

```

because `git add .` could accidentally stage feedback or unrelated work.

Check:

```bash

git status

```

The files should appear under:

```text

Changes to be committed

```

---

# 40. Step 29: Review the staged submission

Run:

```bash

git diff --cached -- \

04/homework-find.txt \

04/homework-find.sh \

04/homework-ownership.sh \

04/homework-acl.sh

```

## What the command does

Displays the exact content currently staged for the next commit.

Check carefully that:

- `homework-find.txt` has exactly five paths.

- `homework-find.sh` has exactly five `find` commands.

- `homework-ownership.sh` contains the required `chown` and `chmod` commands.

- `homework-acl.sh` contains the required `setfacl` commands.

- Your real university ID is used.

- No placeholder remains.

- No unrelated file is staged.

---

# 41. Step 30: Commit the files

Run:

```bash

git commit -m "Complete week 4 permissions homework"

```

## What the command does

Creates a local Git commit containing the four staged files.

---

# 42. Step 31: Push to GitLab

Run:

```bash

git push

```

## What the command does

Uploads the local commit to the GitLab remote repository.

If Git says that the branch has no upstream, check the branch:

```bash

git branch --show-current

```

Then use the upstream command Git suggests, commonly:

```bash

git push -u origin BRANCH_NAME

```

Replace `BRANCH_NAME` with the actual branch shown by Git.

---

# 43. Step 32: Check automated feedback

Check the homework directory:

```bash

ls -l "/home/$UNI_ID/ics0021/04/feedback.txt"

```

If it exists, display it:

```bash

cat "/home/$UNI_ID/ics0021/04/feedback.txt"

```

If it does not exist, check the alternate location:

```bash

ls -l "/home/$UNI_ID/week4-feedback.txt"

```

If that exists:

```bash

cat "/home/$UNI_ID/week4-feedback.txt"

```

## What these commands do

- `ls -l` checks whether the feedback file exists.

- `cat` displays its contents.

The instructions say feedback may initially appear in:

```text

~/week4-feedback.txt

```

if the homework directory had not yet been touched.

Do not edit the feedback file.

---

# 44. Final state verification

## Verify the submitted files remain on the VM

```bash

ls -l \

"/home/$UNI_ID/ics0021/04/homework-find.txt" \

"/home/$UNI_ID/ics0021/04/homework-find.sh" \

"/home/$UNI_ID/ics0021/04/homework-ownership.sh" \

"/home/$UNI_ID/ics0021/04/homework-acl.sh"

```

## Verify ownership and permissions

```bash

stat -c '%n user=%U group=%G mode=%a permissions=%A' \

"/home/$UNI_ID/file1" \

"/home/$UNI_ID/file2" \

"/home/$UNI_ID/file3"

```

The required values are:

```text

file1: hwuser1 hwgroup1 640

file2: hwuser2 hwgroup2 570

file3: hwuser3 hwgroup3 777

```

## Verify ACLs

```bash

getfacl \

"/home/$UNI_ID/acl-file1" \

"/home/$UNI_ID/acl-file2" \

"/home/$UNI_ID/acl-file3"

```

## Verify Git

```bash

cd "/home/$UNI_ID/ics0021"

git status

git log -1 --oneline

```

## What the commands do

- `git status` checks the current repository state.

- `git log -1 --oneline` shows the latest commit.

Ideally, Git should report that the working tree is clean and the local branch is synchronized after the push.