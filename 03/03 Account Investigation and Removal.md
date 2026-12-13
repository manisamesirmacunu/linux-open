## 1. What the instructions want from us

A suspicious user account has been added to the course VM. We must:

1. Investigate the VM's:

   - Users

   - Groups

   - Login information

   - Home directories

   - Login shells

2. Identify the suspicious account.

3. **Before deleting anything**, record:

   - Account name

   - UID

   - Home directory

4. Record at least one specific reason why the account is suspicious.

5. Include:

   - The command that revealed the evidence

   - The relevant part of its output

6. Remove only:

   - The suspicious user account

   - Its home directory

   - Its private group

7. Verify that all three are gone.

8. Save the report at:

```text

~/ics0021/03/account-investigation.md

```

9. Commit and push that report to the GitLab repository.

10. Keep the report in the required location on the course VM for grading.

## Marking

- **1 point:** Correct account name, UID, and home directory

- **1 point:** Explained suspicious finding with a command and relevant output

- **1 point:** Correct removal of the user, home directory, and private group without affecting unrelated accounts

> [!danger] Important

> Do not run any removal command until you have positively identified the suspicious account and recorded its information in the report.


> Replace every placeholder such as `SUSPICIOUS_USERNAME` with the real value before running a command.


> Do not literally run a destructive command containing the placeholder.

---

# 2. Important account-file structure

When we inspect an account, its entry usually looks like this:

```text

username:x:UID:GID:comment:home_directory:login_shell

```

For example:

```text

student:x:1001:1001:Student Account:/home/student:/bin/bash

```

The fields are:

1. `student` = account name

2. `x` = password information is stored separately

3. `1001` = UID

4. `1001` = primary GID

5. `Student Account` = description or comment

6. `/home/student` = home directory

7. `/bin/bash` = login shell

We need to record fields 1, 3, and 6 for the suspicious account.

---

# 3. Step 1: Log in to the course VM

## Where to run this

Connect to the course VM using the normal method required by the course.

Once connected, run all investigation and removal commands **inside the course VM terminal**.

Confirm the machine:

```bash

hostname

```

## What the command does

`hostname` displays the name of the current machine.

Confirm the current user:

```bash

whoami

```

## What the command does

`whoami` displays the account with which you are currently logged in.

Do not investigate or remove your own course account.

---

# 4. Step 2: Go to the repository

## Where to run this

Run this inside the course VM terminal:

```bash

cd ~/ics0021

```

## What the command does

- `cd` changes the current directory.

- `~` means your home directory.

- `~/ics0021` should be the local copy of your GitLab repository.

Check your location:

```bash

pwd

```

## What the command does

`pwd` prints the full path of the current working directory.

Expected form:

```text

/home/YOUR_USERNAME/ics0021

```

Check the repository:

```bash

git status

```

## What the command does

`git status` shows:

- The current Git branch

- Modified files

- Untracked files

- Whether commits are ready to push

If it says this is not a Git repository, stop and locate the correct repository before continuing.

---

# 5. Step 3: Create the required directory and report

## Create directory `03`

Run inside `~/ics0021`:

```bash

mkdir -p 03

```

## What the command does

- `mkdir` creates a directory.

- `-p` prevents an error if `03` already exists.

- It creates the directory required for the homework.

Move into it:

```bash

cd 03

```

Confirm the location:

```bash

pwd

```

Expected form:

```text

/home/YOUR_USERNAME/ics0021/03

```

## Create the report from the required template

Run:

```bash

cat > account-investigation.md <<'EOF'

# Account investigation

## Suspected account

- Account name:

- UID:

- Home directory:

## Evidence

### 1. Finding

- Finding:

- Command:

```text

```

- Relevant output:

```text

```

## Remediation

### Commands used

```bash

```

### How I verified that the suspicious account, its home directory, and its private group no longer exist

```text

```

EOF

```

## What the command does

- `cat` receives the template text.

- `>` writes the text to `account-investigation.md`.

- `<<'EOF'` begins a here-document.

- The final `EOF` ends the text.

- The file is created or overwritten.

> [!warning]

> If `account-investigation.md` already contains work you need, do not run the command above because `>` overwrites it. Open the existing file instead.

Confirm the file exists:

```bash

ls -l account-investigation.md

```

Open it in Vim:

```bash

vim account-investigation.md

```

## What the command does

Opens the report in Vim so that you can fill it in as you investigate.

Useful Vim commands:

- `i` = enter Insert mode

- `Esc` = leave Insert mode

- `:w` = save

- `:wq` = save and quit

- `:q!` = quit without saving

---

# 6. Step 4: Examine all user accounts

Return to the terminal and run:

```bash

getent passwd

```

## What the command does

`getent passwd` displays entries from the system's configured account database.

Each line contains:

```text

account:password:UID:GID:comment:home:shell

```

`getent` can retrieve entries from system databases such as `passwd` and `group`, and it can either enumerate the database or retrieve one matching key. 【1-897afa】

## What to look for

Look for an account that appears unusual compared with the expected VM accounts.

Possible suspicious signs include:

- An unfamiliar interactive account

- An unusual username

- A normal-user UID that does not belong to you or the expected course account

- An unexpected home directory under `/home`

- An interactive shell such as `/bin/bash`

- Recent login activity for an unknown account

- An account with unexpected group membership

- An account that appears to have its own private group

Do not decide based on only one weak sign. Compare several pieces of information.

---

# 7. Step 5: Display likely human or interactive accounts

Run:

```bash

getent passwd | awk -F: '$3 >= 1000 {printf "USER=%-20s UID=%-8s GID=%-8s HOME=%-25s SHELL=%s\n", $1, $3, $4, $6, $7}'

```

## What the command does

- `getent passwd` displays account entries.

- `|` sends the output to `awk`.

- `-F:` tells `awk` that fields are separated by colons.

- `$1` is the account name.

- `$3` is the UID.

- `$4` is the primary GID.

- `$6` is the home directory.

- `$7` is the login shell.

- `$3 >= 1000` selects accounts with UIDs of at least 1000.

- `printf` formats the result into readable columns.

## Important limitation

A UID of at least 1000 is a useful investigation filter on many Linux systems, but it does not automatically prove an account is suspicious.

Do not remove every account shown by this command.

Your own account will probably appear and must not be deleted.

---

# 8. Step 6: Examine login-capable accounts

Run:

```bash

getent passwd | grep -Ev '(/sbin/nologin|/usr/sbin/nologin|/bin/false)$'

```

## What the command does

- `getent passwd` displays account entries.

- `grep -E` uses an extended pattern.

- `-v` inverts the match.

- The pattern matches common non-login shells.

- The command excludes accounts ending in:

  - `/sbin/nologin`

  - `/usr/sbin/nologin`

  - `/bin/false`

The remaining accounts have some other shell, potentially an interactive shell.

## Important limitation

An interactive login shell alone does not prove that the account is malicious.

Expected users, administrators, and your own account may also use `/bin/bash`.

Use this command together with home-directory, group, and login evidence.

---

# 9. Step 7: Examine home directories

Run:

```bash

sudo ls -la /home

```

## What the command does

- `sudo` runs the command with administrative privileges.

- `ls` lists directory entries.

- `-l` shows ownership, permissions, and other details.

- `-a` includes hidden entries.

- `/home` is the usual location for normal users' home directories.

## What to look for

Compare the directories under `/home` with the users from `getent passwd`.

Look for:

- A home directory belonging to an unfamiliar account

- A directory that was created unexpectedly

- A directory whose owner matches the suspicious candidate

- An unexplained home directory not belonging to your account

Do not delete anything yet.

---

# 10. Step 8: Examine groups

Run:

```bash

getent group

```

## What the command does

Displays entries from the configured group database.

A group entry normally looks like:

```text

group_name:x:GID:member1,member2

```

The fields are:

1. Group name

2. Password placeholder

3. GID

4. Supplementary members

## Display groups with higher GIDs

Run:

```bash

getent group | awk -F: '$3 >= 1000 {printf "GROUP=%-20s GID=%-8s MEMBERS=%s\n", $1, $3, $4}'

```

## What the command does

- Reads the group database.

- Selects groups whose GID is at least 1000.

- Displays the group name, GID, and listed supplementary members.

A private group often has the same name as its user.

However, matching names alone do not prove that an account is suspicious.

---

# 11. Step 9: Examine login activity

Run:

```bash

lastlog

```

## What the command does

Displays the most recent login information recorded for users.

The output can include:

- Username

- Terminal

- Source host

- Last login time

- `Never logged in`

## Narrow it to a candidate later

After identifying a possible username, run:

```bash

lastlog -u SUSPICIOUS_USERNAME

```

Replace `SUSPICIOUS_USERNAME` with the real username.

## What the command does

Displays the last-login record for only that account.

If the command needs administrative privileges, use:

```bash

sudo lastlog -u SUSPICIOUS_USERNAME

```

## What to look for

Potentially useful evidence includes:

- An unexpected account with a recorded login

- A recent login by an account you do not recognize

- A source host that is relevant to your investigation

`Never logged in` is not automatically suspicious because legitimate system and newly created accounts may never have logged in.

---

# 12. Step 10: Optionally inspect broader login history

Run:

```bash

last

```

## What the command does

Displays recorded login sessions from the system login-history database.

You can search for the candidate account:

```bash

last SUSPICIOUS_USERNAME

```

## What the command does

Displays recorded sessions associated with that username.

The absence of results does not prove that the account is legitimate or suspicious. Use it as one piece of evidence.

---

# 13. Step 11: Investigate one candidate precisely

Once you have a likely suspicious username, do not delete it immediately.

Set a temporary shell variable:

```bash

suspect='SUSPICIOUS_USERNAME'

```

Replace `SUSPICIOUS_USERNAME` with the real account name.

Example only:

```text

suspect='exampleuser'

```

## What the command does

Creates a shell variable named `suspect`.

Using the variable reduces the chance of typing different account names in later read-only commands.

Print it before continuing:

```bash

printf 'Candidate account: %s\n' "$suspect"

```

## What the command does

Displays the exact value stored in `suspect`.

Confirm that it is not:

- Your account

- `root`

- An expected course account

- A known system account

Check the full account entry:

```bash

getent passwd "$suspect"

```

## What the command does

Retrieves only the matching account from the account database.

Record this output before making changes.

---

# 14. Step 12: Extract the required account facts

Run:

```bash

getent passwd "$suspect" | awk -F: '{printf "Account name: %s\nUID: %s\nPrimary GID: %s\nHome directory: %s\nLogin shell: %s\n", $1, $3, $4, $6, $7}'

```

## What the command does

Extracts and labels:

- Account name

- UID

- Primary GID

- Home directory

- Login shell

Example output format:

```text

Account name: suspiciousname

UID: 1002

Primary GID: 1002

Home directory: /home/suspiciousname

Login shell: /bin/bash

```

Copy the **real output** into the report.

Do not copy the example above.

---

# 15. Step 13: Save important values before deletion

The account entry will no longer be available after deletion, so save its details in shell variables.

Run:

```bash

account_entry=$(getent passwd "$suspect")

```

## What the command does

- Runs `getent passwd` for the candidate.

- Stores the complete result in `account_entry`.

Confirm that the account was found:

```bash

printf '%s\n' "$account_entry"

```

If this prints nothing, stop. The username is wrong or the account is not available from the account database.

Extract the UID:

```bash

suspect_uid=$(printf '%s\n' "$account_entry" | cut -d: -f3)

```

Extract the primary GID:

```bash

suspect_gid=$(printf '%s\n' "$account_entry" | cut -d: -f4)

```

Extract the home directory:

```bash

suspect_home=$(printf '%s\n' "$account_entry" | cut -d: -f6)

```

Extract the primary group name:

```bash

suspect_group=$(getent group "$suspect_gid" | cut -d: -f1)

```

## What these commands do

- `cut -d: -f3` extracts the UID.

- `cut -d: -f4` extracts the primary GID.

- `cut -d: -f6` extracts the home directory.

- `getent group "$suspect_gid"` finds the group using its GID.

- The group name is stored in `suspect_group`.

Display everything:

```bash

printf 'Account: %s\nUID: %s\nPrimary GID: %s\nPrimary group: %s\nHome: %s\n' \

"$suspect" "$suspect_uid" "$suspect_gid" "$suspect_group" "$suspect_home"

```

Verify every value carefully.

---

# 16. Step 14: Confirm that the group is private

Run:

```bash

getent group "$suspect_group"

```

## What the command does

Displays the group entry for the candidate's primary group.

Check whether the group name belongs specifically to the suspicious account.

Now check whether another account uses the same primary GID:

```bash

getent passwd | awk -F: -v gid="$suspect_gid" '$4 == gid {print $1 ":" $3 ":" $4 ":" $6 ":" $7}'

```

## What the command does

- Reads all account entries.

- Selects accounts whose primary GID equals the candidate's primary GID.

- Displays their names, UIDs, GIDs, home directories, and shells.

## How to interpret it

If the output contains only the suspicious account, that supports the conclusion that the group is private to that account.

If another account uses the same GID:

> [!danger]

> Stop. Do not delete the group until you understand why it is shared.

The assignment says to remove the suspicious account's **private group**, not a shared group.

---

# 17. Step 15: Inspect the candidate's group memberships

Run:

```bash

id "$suspect"

```

## What the command does

Displays:

- The user's UID

- Primary GID

- Supplementary group memberships

Save this output as evidence if it helps explain why the account is suspicious.

For example, membership in an unexpected administrative group could be significant, but only state that if your actual output proves it.

You can also run:

```bash

groups "$suspect"

```

## What the command does

Lists the groups associated with the account.

---

# 18. Step 16: Inspect the candidate's home directory

Run:

```bash

sudo ls -la "$suspect_home"

```

## What the command does

Lists the contents, ownership, and permissions of the candidate's home directory, including hidden files.

You can also examine only ownership information:

```bash

sudo stat "$suspect_home"

```

## What the command does

Displays detailed metadata for the home directory, such as:

- Owner

- Group

- Permissions

- Inode information

- Timestamps

Do not change or remove the directory manually at this point.

---

# 19. Step 17: Check whether the candidate is currently logged in

Run:

```bash

who

```

## What the command does

Shows users currently logged into the system.

Search for the exact candidate name:

```bash

who | awk -v user="$suspect" '$1 == user'

```

## What the command does

Displays only active login entries whose first field exactly matches the suspicious username.

You can also check processes owned by the account:

```bash

ps -u "$suspect" -f

```

## What the command does

- `ps` displays processes.

- `-u "$suspect"` selects processes owned by the account.

- `-f` displays detailed information.

If the account is currently logged in or running important processes, do not use `userdel --force`. Recheck that you selected the correct account and follow any course-specific process for handling an active planted account.

The `--force` option skips safety checks and is described as dangerous, so it should not be used for this task. 【2-2745a9】

---

# 20. Step 18: Decide what your evidence is

You need at least one explained finding.

A strong finding combines multiple related facts.

Possible structures include:

## Example structure A: Unexpected interactive account

```text

Finding: The account was an unfamiliar normal user with UID _____, a home directory under /home, and the interactive shell /bin/bash. It was not my course account or an expected system account.

```

Possible command:

```bash

getent passwd "$suspect"

```

Relevant output:

```text

PASTE THE REAL MATCHING LINE HERE

```

## Example structure B: Unexpected login activity

```text

Finding: The unfamiliar account had recorded login activity even though it was not an expected user on the course VM.

```

Possible command:

```bash

lastlog -u "$suspect"

```

Relevant output:

```text

PASTE THE REAL OUTPUT HERE

```

## Example structure C: Private account and home directory

```text

Finding: The unknown account had its own UID, primary private group, home directory, and interactive shell.

```

Possible commands:

```bash

getent passwd "$suspect"

getent group "$suspect_group"

```

Relevant output:

```text

PASTE THE REAL OUTPUT HERE

```

## Example structure D: Unexpected privileged group membership

Use this only if the real output supports it:

```text

Finding: The unknown account belonged to the unexpected group ______, which gave it additional access.

```

Possible command:

```bash

id "$suspect"

```

Relevant output:

```text

PASTE THE REAL OUTPUT HERE

```

> [!important]

> Do not invent evidence.

>

> Your finding must describe what your actual command output proves.

---

# 21. Step 19: Record the investigation before deletion

Open the report:

```bash

vim ~/ics0021/03/account-investigation.md

```

Fill in:

```markdown

# Account investigation

## Suspected account

- Account name: REAL_USERNAME

- UID: REAL_UID

- Home directory: REAL_HOME_DIRECTORY

## Evidence

### 1. Finding

- Finding: Explain specifically why this account is suspicious.

- Command:

```text

Paste the exact investigation command.

```

- Relevant output:

```text

Paste only the relevant real output.

```

```

Save and exit:

```text

Esc

:wq

Enter

```

Verify the report before deleting anything:

```bash

cat ~/ics0021/03/account-investigation.md

```

# 22. Step 20: Perform a final safety check

Display the selected values one last time:

```bash

printf 'ABOUT TO REMOVE:\nAccount: %s\nUID: %s\nGroup: %s\nGID: %s\nHome: %s\n' \

"$suspect" "$suspect_uid" "$suspect_group" "$suspect_gid" "$suspect_home"

```

Check the current account again:

```bash

whoami

```

Ensure:

```text

$suspect is not the output of whoami

```

Check that the home directory is a specific home under `/home`:

```bash

printf '%s\n' "$suspect_home"

```

Expected type of value:

```text

/home/specific-username

```

> [!danger]

> Do not proceed if the saved home is empty, `/`, `/home`, your home directory, or another unrelated location.

Check that all required variables are nonempty:

```bash

test -n "$suspect" &&

test -n "$suspect_uid" &&

test -n "$suspect_gid" &&

test -n "$suspect_group" &&

test -n "$suspect_home" &&

echo "Required values are present"

```

## What the command does

Each `test -n` verifies that a value is not empty.

Only if every test succeeds will it print:

```text

Required values are present

```

This does not prove that the account choice is correct. It only prevents an empty variable from being used.

---

# 23. Step 21: Remove the suspicious user and home directory

## Where to run this

Run on the course VM only after completing and checking the report.

```bash

sudo userdel -r "$suspect"

```

## What the command does

- `sudo` runs the account-management command with administrative privileges.

- `userdel` removes the selected user account.

- `-r` removes the user's home directory and mail spool along with the account.

- `"$suspect"` identifies the exact account stored in the variable.

The `userdel` documentation states that `-r` removes files in the user's home directory, the home directory itself, and the user's mail spool. Files on other file systems are not automatically removed. 【2-2745a9】

> [!warning]

> Do not add `-f` or `--force`.

>

> Do not replace this with a broad `rm -rf` command.

>

> The assignment requires removing one specific planted account without changing unrelated accounts.

Record the exact command in the report without pretending that the variable name is the account name. For example, record both:

```text

suspect='ACTUAL_USERNAME'

sudo userdel -r "$suspect"

```

or record the expanded command:

```text

sudo userdel -r ACTUAL_USERNAME

```

---

# 24. Step 22: Check whether the private group still exists

Run:

```bash

getent group "$suspect_group"

```

## What the command does

Looks for the saved private group name.

There are two possible results:

### Result A: No output

The group no longer exists.

On some systems, the private group may be removed automatically when its user is removed.

Do not run `groupdel` against a group that is already gone.

### Result B: A group entry is displayed

The private group still exists.

Before removing it, check again that no remaining account uses its GID:

```bash

getent passwd | awk -F: -v gid="$suspect_gid" '$4 == gid {print $1 ":" $3 ":" $4 ":" $6 ":" $7}'

```

If this prints no accounts and you already confirmed that it was the suspicious account's private group, remove it:

```bash

sudo groupdel "$suspect_group"

```

## What the command does

- `sudo` provides administrative privileges.

- `groupdel` removes the specific group.

- `"$suspect_group"` uses the saved group name.

> [!danger]

> If another user has the same primary GID, do not delete the group.

---

# 25. Step 23: Verify that the account is gone

Run:

```bash

getent passwd "$suspect"

```

## What the command does

Searches for the removed account.

Expected result:

```text

No output

```

For a clearer verification message, run:

```bash

if getent passwd "$suspect" >/dev/null; then

    echo "FAIL: account still exists"

else

    echo "OK: account no longer exists"

fi

```

## What it does

- `getent passwd "$suspect"` searches for the account.

- `>/dev/null` hides ordinary output.

- If the account exists, it prints `FAIL`.

- If it does not exist, it prints `OK`.

Expected output:

```text

OK: account no longer exists

```

---

# 26. Step 24: Verify that the home directory is gone

Run:

```bash

sudo test -e "$suspect_home"

```

## What the command does

Tests whether the saved home-directory path still exists.

This command normally prints nothing, so use a readable conditional:

```bash

if sudo test -e "$suspect_home"; then

    echo "FAIL: home directory still exists: $suspect_home"

else

    echo "OK: home directory no longer exists: $suspect_home"

fi

```

Expected output:

```text

OK: home directory no longer exists: /home/REAL_USERNAME

```

You can also check the parent directory:

```bash

sudo ls -la /home

```

The suspicious user's directory should no longer appear.

---

# 27. Step 25: Verify that the private group is gone

Run:

```bash

getent group "$suspect_group"

```

Expected result:

```text

No output

```

For a clear result, run:

```bash

if getent group "$suspect_group" >/dev/null; then

    echo "FAIL: private group still exists"

else

    echo "OK: private group no longer exists"

fi

```

Expected output:

```text

OK: private group no longer exists

```

---

# 28. Step 26: Run one combined verification

Run:

```bash

printf '%s\n' '--- Account check ---'

if getent passwd "$suspect" >/dev/null; then

    echo "FAIL: account still exists"

else

    echo "OK: account no longer exists"

fi

printf '%s\n' '--- Home-directory check ---'

if sudo test -e "$suspect_home"; then

    echo "FAIL: home directory still exists: $suspect_home"

else

    echo "OK: home directory no longer exists: $suspect_home"

fi

printf '%s\n' '--- Private-group check ---'

if getent group "$suspect_group" >/dev/null; then

    echo "FAIL: private group still exists"

else

    echo "OK: private group no longer exists"

fi

```

## What the command does

Runs three independent checks for:

1. The account

2. The home directory

3. The private group

Copy this command and its actual output into the verification section of the report.

Do not write that removal succeeded unless all three checks print `OK`.

---

# 29. Step 27: Complete the remediation section

Open the report:

```bash

vim ~/ics0021/03/account-investigation.md

```

Complete it in this form:

```markdown

## Remediation

### Commands used

```bash

suspect='ACTUAL_USERNAME'

sudo userdel -r "$suspect"

getent group ACTUAL_PRIVATE_GROUP

sudo groupdel ACTUAL_PRIVATE_GROUP

```

If `userdel` automatically removed the private group, do not claim that you ran `groupdel`.

Instead, write:

```bash

suspect='ACTUAL_USERNAME'

sudo userdel -r "$suspect"

getent group ACTUAL_PRIVATE_GROUP

```

Then explain that `getent group` returned no output because the private group had already been removed.

### How I verified that the suspicious account, its home directory, and its private group no longer exist

I searched for the account and private group using `getent`, and I tested the saved home-directory path with `test -e`. All three checks confirmed that the objects no longer existed.

```text

PASTE YOUR REAL VERIFICATION COMMANDS AND OUTPUT HERE

```

```

> [!important]

> Record only commands you actually ran.

>

> If `sudo groupdel` was unnecessary because the group was already gone, do not include it under commands used.

Save and quit:

```text

Esc

:wq

Enter

```

---

# 30. Step 28: Review the final report

Display it:

```bash

cat ~/ics0021/03/account-investigation.md

```

Check that it follows this structure:

```markdown

# Account investigation

## Suspected account

- Account name: ...

- UID: ...

- Home directory: ...

## Evidence

### 1. Finding

- Finding: ...

- Command:

```text

...

```

- Relevant output:

```text

...

```

## Remediation

### Commands used

```bash

...

```

### How I verified that the suspicious account, its home directory, and its private group no longer exist

...

```

Check the permanent grading location:

```bash

ls -l ~/ics0021/03/account-investigation.md

```

## What the command does

Confirms that the report remains at the exact required path.

---

# 31. Step 29: Check the Git changes

Move to the repository:

```bash

cd ~/ics0021

```

Check Git:

```bash

git status

```

## What the command does

The report should appear as a new or modified file:

```text

03/account-investigation.md

```

Review the changes:

```bash

git diff -- 03/account-investigation.md

```

## What the command does

Shows changes to the report that have not yet been staged.

If the file is new and `git diff` shows nothing, use:

```bash

cat 03/account-investigation.md

```

---

# 32. Step 30: Stage the report

Run:

```bash

git add 03/account-investigation.md

```

## What the command does

Stages only the required report.

This is safer than `git add .` because it avoids accidentally submitting unrelated files.

Check:

```bash

git status

```

The file should appear under:

```text

Changes to be committed

```

---

# 33. Step 31: Commit the report

Run:

```bash

git commit -m "Add account investigation report"

```

## What the command does

- `git commit` records the staged report in the local repository.

- `-m` supplies the commit message.

Expected result:

```text

1 file changed

```

The exact number of inserted lines will depend on your report.

---

# 34. Step 32: Push to GitLab

Run:

```bash

git push

```

## What the command does

Uploads your local commit to the GitLab remote repository.

If Git says that the branch has no upstream, use the command Git suggests. It may look like:

```bash

git push -u origin BRANCH_NAME

```

Find your current branch with:

```bash

git branch --show-current

```

Do not guess the branch name.

---

# 35. Step 33: Final verification

Check Git again:

```bash

git status

```

Ideally, it should say that the branch is up to date and the working tree is clean.

Confirm the grading copy still exists:

```bash

test -f ~/ics0021/03/account-investigation.md &&

echo "OK: grading copy exists"

```

Expected output:

```text

OK: grading copy exists

```

Display the final report one last time:

```bash

cat ~/ics0021/03/account-investigation.md

```

Also open the GitLab repository and confirm that this file appears:

```text

03/account-investigation.md

```

---

# 36. Compact command sequence

> [!danger]

> This is a summary, not a substitute for carefully examining the output.


> Do not run the deletion section until the candidate is confirmed and the report is completed.

## Prepare the report

```bash

cd ~/ics0021

mkdir -p 03

vim 03/account-investigation.md

```

## Investigate accounts

```bash

getent passwd

getent passwd | awk -F: '$3 >= 1000 {printf "USER=%-20s UID=%-8s GID=%-8s HOME=%-25s SHELL=%s\n", $1, $3, $4, $6, $7}'

getent passwd | grep -Ev '(/sbin/nologin|/usr/sbin/nologin|/bin/false)$'

sudo ls -la /home

getent group

getent group | awk -F: '$3 >= 1000 {printf "GROUP=%-20s GID=%-8s MEMBERS=%s\n", $1, $3, $4}'

lastlog

last

```

## Set and investigate the candidate

```bash

suspect='ACTUAL_SUSPICIOUS_USERNAME'

getent passwd "$suspect"

lastlog -u "$suspect"

id "$suspect"

groups "$suspect"

account_entry=$(getent passwd "$suspect")

suspect_uid=$(printf '%s\n' "$account_entry" | cut -d: -f3)

suspect_gid=$(printf '%s\n' "$account_entry" | cut -d: -f4)

suspect_home=$(printf '%s\n' "$account_entry" | cut -d: -f6)

suspect_group=$(getent group "$suspect_gid" | cut -d: -f1)

printf 'Account: %s\nUID: %s\nGID: %s\nGroup: %s\nHome: %s\n' \

"$suspect" "$suspect_uid" "$suspect_gid" "$suspect_group" "$suspect_home"

getent group "$suspect_group"

getent passwd | awk -F: -v gid="$suspect_gid" '$4 == gid {print $1 ":" $3 ":" $4 ":" $6 ":" $7}'

sudo ls -la "$suspect_home"

who | awk -v user="$suspect" '$1 == user'

ps -u "$suspect" -f

```

## Record before deletion

```bash

vim ~/ics0021/03/account-investigation.md

cat ~/ics0021/03/account-investigation.md

```

## Remove the account and home

```bash

sudo userdel -r "$suspect"

```

## Remove the private group only if it remains and is not shared

```bash

getent group "$suspect_group"

getent passwd | awk -F: -v gid="$suspect_gid" '$4 == gid {print $1 ":" $3 ":" $4 ":" $6 ":" $7}'

sudo groupdel "$suspect_group"

```

Do not run `groupdel` if `getent group "$suspect_group"` already returns no output.

## Verify

```bash

if getent passwd "$suspect" >/dev/null; then

    echo "FAIL: account still exists"

else

    echo "OK: account no longer exists"

fi

if sudo test -e "$suspect_home"; then

    echo "FAIL: home directory still exists: $suspect_home"

else

    echo "OK: home directory no longer exists: $suspect_home"

fi

if getent group "$suspect_group" >/dev/null; then

    echo "FAIL: private group still exists"

else

    echo "OK: private group no longer exists"

fi

```

## Finish and submit

```bash

vim ~/ics0021/03/account-investigation.md

cd ~/ics0021

git status

git diff -- 03/account-investigation.md

git add 03/account-investigation.md

git commit -m "Add account investigation report"

git push

git status

test -f ~/ics0021/03/account-investigation.md &&

echo "OK: grading copy exists"

```