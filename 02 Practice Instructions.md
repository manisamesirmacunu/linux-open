## 1. What the instructions want us to do

This practice session has two parts.

### Part A: Theory and demonstrations

The instructor will go over:

1. Stream redirection

2. Bash loops using `cycles.sh`

3. Pipes

4. Basic `sed`

5. Basic `grep`

6. Basic `tee`

These appear to be lesson demonstrations. Unless the teacher gives you additional files or exercises, the main graded work is probably in the lab section.

### Part B: Lab work

We need to:

1. Test how normal shell variables work.

2. Test how exported environment variables work.

3. Edit the `.bashrc` file on `enos`.

4. Change `PS1` so the shell prompt contains a timestamp.

5. Display the current `PS1` value.

6. Take a screenshot that shows:

   - The timestamped terminal prompt

   - The value of `PS1`

7. Upload the screenshot to the GitLab repository.

8. Run and complete `vimtutor`.

9. Give `vimtutor` enough time and do not use Red Hat Web VNC.

10. Optionally complete a Vim Racer challenge for bonus points.

---

# 2. Important terms

## Shell variable

A shell variable exists in the current shell.

Example:

```bash

a=1

```

There must be **no spaces** around `=`.

Correct:

```bash

a=1

```

Incorrect:

```bash

a = 1

```

The incorrect version makes Bash try to run `a` as a command.

## Environment variable

An environment variable is a variable that has been exported. Exported variables are passed to programs and child shells started from the current shell.

Example:

```bash

export a=1

```

## `PS1`

`PS1` is the Bash variable that controls the appearance of the primary command prompt.

For example, the following prompt displays the current time, username, hostname, and working directory:

```bash

PS1='[\t] \u@\h:\w\$ '

```

The parts mean:

- `\t` = current time in 24-hour `HH:MM:SS` format

- `\u` = current username

- `\h` = hostname

- `\w` = current working directory

- `\$` = `$` for a normal user or `#` for root

- The final space makes the command line easier to read

Example result:

```text

[14:32:15] username@enos:~$

```

---

# 3. Connect to `enos`

## Where to run this

Run this from a terminal on your own computer.

- On Windows, use PowerShell, Windows Terminal, or the terminal specified by your course.

- On Linux, open a normal terminal.

- Do not use the Red Hat Web VNC terminal for the Vim exercise.

## Command

```bash

ssh YOUR_USERNAME@enos.cs.taltech.ee

```

Replace `YOUR_USERNAME` with your actual TalTech username.

Example:

```bash

ssh hhonerge@enos.cs.taltech.ee

```

## What the command does

- `ssh` creates a secure remote terminal connection.

- `YOUR_USERNAME` identifies your account.

- `enos.cs.taltech.ee` identifies the remote server.

Enter your password if requested.

Your password will not appear while you type. This is normal on Linux.

## Confirm that you are on `enos`

Run:

```bash

hostname

```

### What it does

`hostname` displays the name of the computer you are currently using.

You can also run:

```bash

whoami

```

### What it does

`whoami` displays the username of the currently logged-in user.

---

# 4. Test a normal shell variable

## Step 1: Create the variable

Run:

```bash

a=1

```

### What it does

This creates a shell variable named `a` and gives it the value `1`.

The command normally produces no output.

## Step 2: Display its value

Run:

```bash

echo "$a"

```

### What it does

- `$a` retrieves the value stored in `a`.

- `echo` prints the value.

- The output should be:

```text

1

```

Using `"$a"` with quotation marks is a safe way to expand a variable.

## Step 3: Display exported environment variables

Run:

```bash

printenv

```

### What it does

`printenv` displays the environment variables available to programs started by the shell.

The output will probably be long.

Look through the output. The variable `a` should not appear because it has not been exported.

## Step 4: Search specifically for `a`

The instructions show:

```bash

printenv | grep a

```

### What it does

- `printenv` produces a list of environment variables.

- `|` sends that output to the next command.

- `grep a` displays every line containing the letter `a`.

### Important problem

This may display many unrelated variables because lowercase `a` can appear in many values.

A more precise check is:

```bash

printenv | grep '^a='

```

### What this version does

- `^` means the beginning of a line.

- `a=` means the line must begin with `a=`.

- Therefore, it searches specifically for the environment variable named `a`.

At this point, it should produce no output because `a` is only a shell variable.

You can also use:

```bash

printenv a

```

This asks `printenv` to display only the environment variable named `a`.

Before exporting `a`, this command should produce no output.

---

# 5. Test a temporary environment variable

Run:

```bash

a=1 printenv

```

## What the command does

This places `a=1` in the environment of the `printenv` command only.

It does not permanently export `a` in the current shell.

Because `printenv` receives `a=1` in its temporary environment, its output should include:

```text

a=1

```

Since the output is long, use the more focused version:

```bash

a=1 printenv | grep '^a='

```

Expected output:

```text

a=1

```

## Confirm that the temporary assignment did not export `a`

Run:

```bash

printenv a

```

It should still produce no output.

The variable assignment applied only while the previous `printenv` command was running.

---

# 6. Export the variable

## Step 1: Export `a`

Run:

```bash

export a=1

```

### What it does

This performs two actions:

1. Sets the value of `a` to `1`.

2. Marks `a` for export.

Programs and child shells started after this command can receive the variable.

## Step 2: Check all environment variables

Run:

```bash

printenv

```

The output should now contain:

```text

a=1

```

## Step 3: Search specifically for `a`

Run:

```bash

printenv | grep '^a='

```

Expected output:

```text

a=1

```

You can also run:

```bash

printenv a

```

Expected output:

```text

1

```

## Step 4: Confirm that a child Bash shell can see it

Run:

```bash

bash -c 'echo "$a"'

```

### What it does

- `bash -c` starts a child Bash process.

- The quoted text is the command executed inside that child shell.

- Because `a` was exported, the child shell should receive it.

Expected output:

```text

1

```

## Optional cleanup

After completing the experiment, remove the variable with:

```bash

unset a

```

### What it does

`unset` removes the variable from the current shell.

Confirm it is gone:

```bash

echo "$a"

printenv a

```

Both commands should produce an empty result.

---

# 7. Summary of the variable experiment

| Command        | Result                                        |
| -------------- | --------------------------------------------- |
| `a=1`          | Creates `a` as a normal shell variable        |
| `echo "$a"`    | Prints the value from the current shell       |
| `printenv a`   | Shows nothing before the variable is exported |
| `a=1 printenv` | Gives `a=1` to that one command only          |
| `export a=1`   | Creates and exports `a`                       |
| `printenv a`   | Prints `1` after export                       |
| `unset a`      | Removes the variable                          |

The main point is:

> `a=1` creates a shell variable, while `export a=1` makes the variable available to programs and child shells.

---

# 8. Back up the `.bashrc` file

Before modifying `.bashrc`, create a backup.

Run this on `enos`:

```bash

cp ~/.bashrc ~/.bashrc.backup

```

## What the command does

- `cp` copies a file.

- `~/.bashrc` is the original configuration file.

- `~/.bashrc.backup` is the backup copy.

Confirm both files exist:

```bash

ls -la ~/.bashrc ~/.bashrc.backup

```

## What it does

- `ls` lists files.

- `-l` shows detailed information.

- `-a` includes hidden files.

- Files beginning with `.` are hidden files.

Do not skip the backup. If the prompt configuration breaks, you can restore it later.

---

# 9. Check the existing `PS1`

Before making changes, run:

```bash

printf '%s\n' "$PS1"

```

## What the command does

This prints the current value of the `PS1` variable.

`printf` is preferable here because it prints the value more predictably than `echo`.

You may see something similar to:

```text

[\u@\h \W]\$

```

The exact value may be different on `enos`.

---

# 10. Edit `.bashrc` using Vim

Open the file:

```bash

vim ~/.bashrc

```

## What the command does

- `vim` opens the Vim text editor.

- `~/.bashrc` means the `.bashrc` file in your home directory.

## Step-by-step instructions inside Vim

### Step 1: Go to the bottom of the file

Press:

```text

G

```

Use uppercase `G`.

This moves the cursor to the last line.

### Step 2: Open a new line and enter Insert mode

Press:

```text

o

```

This creates a new line below the current line and enters Insert mode.

### Step 3: Add a comment

Type:

```bash

# Custom timestamped prompt

```

Press Enter.

### Step 4: Add the new `PS1`

Type:

```bash

PS1='[\t] \u@\h:\w\$ '

```

### Step 5: Leave Insert mode

Press:

```text

Esc

```

### Step 6: Save and exit

Type:

```vim

:wq

```

Then press Enter.

## What `:wq` means

- `w` = write, meaning save

- `q` = quit

---

# 11. Apply the `.bashrc` change

Run:

```bash

source ~/.bashrc

```

## What the command does

`source` reads and executes the commands in `.bashrc` inside the current shell.

This applies the new prompt without requiring you to disconnect and reconnect.

Your prompt should now look similar to:

```text

[14:32:15] username@enos:~$

```

The time should update whenever Bash displays a new prompt.

---

# 12. Verify the timestamped prompt

Press Enter several times.

You should see a timestamp at the beginning of every new prompt.

You can also run:

```bash

date

```

## What it does

`date` displays the system's current date and time.

The time shown by `date` should be consistent with the timestamp in your prompt.

---

# 13. Display the `PS1` value for the screenshot

Run:

```bash

printf 'PS1=%q\n' "$PS1"

```

## What the command does

This displays the current `PS1` value in a shell-safe representation.

You can also use the simpler command:

```bash

echo "$PS1"

```

However, because sequences such as `\t` can sometimes be displayed differently by different `echo` implementations, the `printf` version is more reliable.

For the assignment screenshot, the terminal should show something similar to:

```text

[14:35:12] username@enos:~$ printf 'PS1=%q\n' "$PS1"

PS1=\[\\t\]\ \\u@\\h:\\w\\\$\

[14:35:18] username@enos:~$

```

The exact escaping in the `printf` output may differ. That is okay.

The important parts are:

- The prompt visibly contains a timestamp.

- The command displays the value of `PS1`.

- The screenshot includes both.

---

# 14. Take the screenshot

Make the terminal window large enough that the following are clearly visible:

1. Your timestamped prompt

2. The command used to print `PS1`

3. The displayed `PS1` value

4. Another timestamped prompt after the output

## Windows screenshot method

Press:

```text

Windows + Shift + S

```

Select the terminal area.

Save the screenshot with a clear name, for example:

```text

timestamped-ps1.png

```

## Linux screenshot method

Depending on the desktop, press:

```text

Print Screen

```

or:

```text

Shift + Print Screen

```

Save it as:

```text

timestamped-ps1.png

```

## Screenshot warning

Check that the screenshot does not show:

- Your password

- SSH private keys

- Access tokens

- Other sensitive information

A username, hostname, prompt, and `PS1` value are normally expected for this task.

---

# 15. Upload the screenshot to the GitLab repository

There are two reasonable ways to do this.

Use the method required by your course. If the instructions do not specify a method, the command-line method below is appropriate.

---

## Method A: Upload using Git commands

### Step 1: Open the repository on your own computer

If your repository is already cloned, open a terminal in its directory.

Example:

```bash

cd PATH_TO_YOUR_REPOSITORY

```

Replace `PATH_TO_YOUR_REPOSITORY` with the actual directory.

Example on Linux:

```bash

cd ~/Documents/linux-course

```

Example in Windows PowerShell:

```powershell

cd C:\Users\YOUR_USERNAME\Documents\linux-course

```

### Step 2: Check that this is the correct repository

Run:

```bash

git status

```

### What it does

`git status` displays:

- The current branch

- Changed files

- New untracked files

- Whether there are files ready to commit

If Git reports that this is not a Git repository, you are in the wrong directory.

### Step 3: Copy the screenshot into the repository

Move or copy `timestamped-ps1.png` into the repository folder.

You can place it in the repository root or in a folder such as:

```text

screenshots/

```

If you want to create that folder on Linux:

```bash

mkdir -p screenshots

```

Then copy the screenshot:

```bash

cp /path/to/timestamped-ps1.png screenshots/

```

Replace `/path/to/timestamped-ps1.png` with the real screenshot location.

### Step 4: Confirm that Git sees the screenshot

Run:

```bash

git status

```

The screenshot should appear under untracked files.

### Step 5: Add the screenshot

If it is in the `screenshots` directory, run:

```bash

git add screenshots/timestamped-ps1.png

```

### What it does

`git add` stages the screenshot so it can be included in the next commit.

### Step 6: Check the staged file

Run:

```bash

git status

```

The screenshot should now appear under:

```text

Changes to be committed

```

### Step 7: Commit the screenshot

Run:

```bash

git commit -m "Add timestamped PS1 screenshot"

```

### What it does

- `git commit` records the staged change.

- `-m` provides a commit message.

- The message explains what was added.

### Step 8: Push the commit to GitLab

Run:

```bash

git push

```

### What it does

`git push` sends your local commit to the remote GitLab repository.

If Git says there is no upstream branch, use the command Git displays. It will commonly look like:

```bash

git push -u origin YOUR_BRANCH_NAME

```

Replace `YOUR_BRANCH_NAME` with your actual current branch.

Check your branch with:

```bash

git branch --show-current

```

### Step 9: Verify the upload

Open the GitLab repository in your browser and confirm that:

1. The commit appears.

2. The screenshot file appears.

3. The screenshot opens correctly.

Do not consider the task complete until you verify the file on GitLab.

---

## Method B: Upload through the GitLab website

Use this only if website uploads are allowed.

1. Open the correct GitLab repository.

2. Open the directory where the screenshot should be stored.

3. Select the option to upload a file.

4. Choose `timestamped-ps1.png`.

5. Enter a commit message such as:

```text

Add timestamped PS1 screenshot

```

6. Commit the change.

7. Open the uploaded file and confirm that the image is visible.

---

# 16. Restore `.bashrc` if the prompt breaks

If the change causes an error or the prompt becomes unusable, restore the backup:

```bash

cp ~/.bashrc.backup ~/.bashrc

```

Then apply it:

```bash

source ~/.bashrc

```

If the current shell is too broken to use, disconnect and reconnect to `enos`, then restore the file.

---

# 17. Complete the Vim lab

The instructions say to run `vimtutor` and give yourself enough time to complete it.

Do this in a proper terminal connection to `enos`.

Do not run it through Red Hat Web VNC because some key combinations may not work correctly.

## Step 1: Start the tutor

Run:

```bash

vimtutor

```

## What it does

`vimtutor` opens an interactive Vim tutorial.

It gives you instructions inside a temporary practice file.

## Step 2: Follow the instructions in order

Do not only read the tutorial. Perform each editing exercise when instructed.

The tutor covers commands such as:

- Moving the cursor

- Deleting text

- Inserting text

- Appending text

- Undoing changes

- Saving files

- Searching

- Replacing text

- Running external commands

## Useful Vim keys

| Key   | Meaning                               |
| ----- | ------------------------------------- |
| `h`   | Move left                             |
| `j`   | Move down                             |
| `k`   | Move up                               |
| `l`   | Move right                            |
| `i`   | Enter Insert mode before the cursor   |
| `a`   | Enter Insert mode after the cursor    |
| `x`   | Delete the character under the cursor |
| `dd`  | Delete the current line               |
| `u`   | Undo                                  |
| `Esc` | Return to Normal mode                 |
| `:w`  | Save                                  |
| `:q`  | Quit                                  |
| `:wq` | Save and quit                         |
| `:q!` | Quit without saving                   |

Follow the commands shown by `vimtutor` itself because the tutorial expects you to edit particular lines.

## Step 3: Record your completion time if required

The instructions say to "give the time to do it."

This likely means you should set aside enough time or possibly record how long completion takes.

You can manually note the starting time:

```bash

date

```

Run `vimtutor`:

```bash

vimtutor

```

After finishing, run:

```bash

date

```

If your instructor specifically asks for proof of completion or elapsed time, keep a note or screenshot of the start and finish times.

The supplied assignment text does not explicitly say that a `vimtutor` screenshot must be uploaded, so do not upload one unless the instructor requests it.

---

# 18. Optional Vim Racer bonus

The final instruction says that bonus points may be awarded for the best time in a chosen Vim Racer challenge.

This is optional unless the instructor says otherwise.

The expected process is:

1. Open the Vim Racer platform or challenge chosen by the instructor.

2. Select a challenge.

3. Complete it using Vim movement and editing commands.

4. Record the completion time.

5. Take a screenshot if proof is required.

6. Submit the result according to the instructor's directions.

The assignment text does not identify a specific challenge or submission method, so use the challenge announced during the lab.

---

# 19. Theory reference: stream redirection

Linux commands normally use three standard streams:

| Stream          | Number | Meaning                     |
| --------------- | -----: | --------------------------- |
| Standard input  |    `0` | Input received by a command |
| Standard output |    `1` | Normal command output       |
| Standard error  |    `2` | Error messages              |

## Redirect normal output to a file

```bash

echo "Hello" > output.txt

```

This writes `Hello` to `output.txt`.

A single `>` overwrites the file.

## Append output to a file

```bash

echo "Another line" >> output.txt

```

A double `>>` adds output to the end of the file.

## Redirect errors to a file

```bash

ls /directory-that-does-not-exist 2> errors.txt

```

`2>` redirects standard error.

## Redirect output and errors separately

```bash

command > output.txt 2> errors.txt

```

## Redirect both output and errors to one file

```bash

command > all-output.txt 2>&1

```

`2>&1` sends standard error to the same destination as standard output.

## Use a file as input

```bash

sort < names.txt

```

`<` uses the contents of `names.txt` as the command's input.

---

# 20. Theory reference: pipes

A pipe sends the standard output of one command to the standard input of another command.

Example:

```bash

printenv | grep '^PATH='

```

This works in two stages:

1. `printenv` produces environment-variable information.

2. `grep` filters that information.

Another example:

```bash

cat /etc/passwd | grep "$USER"

```

A shorter version is:

```bash

grep "$USER" /etc/passwd

```

The second version is simpler because `grep` can read the file directly.

---

# 21. Theory reference: `grep`

`grep` searches text for matching lines.

## Search for a word in a file

```bash

grep "error" logfile.txt

```

## Ignore uppercase and lowercase differences

```bash

grep -i "error" logfile.txt

```

This matches `error`, `Error`, and `ERROR`.

## Display line numbers

```bash

grep -n "error" logfile.txt

```

## Search recursively through directories

```bash

grep -r "error" .

```

The `.` means the current directory.

---

# 22. Theory reference: `sed`

`sed` is a stream editor. It can transform text supplied through a file or pipe.

## Replace the first occurrence on each line

```bash

sed 's/old/new/' file.txt

```

## Replace all occurrences on each line

```bash

sed 's/old/new/g' file.txt

```

The `g` means replace all matches on each line.

By default, this prints the changed text without modifying the original file.

## Modify the file directly

```bash

sed -i 's/old/new/g' file.txt

```

Be careful with `-i` because it changes the file.

Create a backup first if the file is important:

```bash

cp file.txt file.txt.backup

```

---

# 23. Theory reference: `tee`

`tee` reads input, displays it in the terminal, and writes a copy to a file.

Example:

```bash

echo "Hello" | tee output.txt

```

This:

1. Displays `Hello` in the terminal.

2. Writes `Hello` to `output.txt`.

By default, `tee` overwrites the file.

To append instead:

```bash

echo "Another line" | tee -a output.txt

```

The `-a` option means append.

---

# 24. Theory reference: Bash loops

The instructions mention two simple examples in `cycles.sh`.

A common `for` loop looks like this:

```bash

#!/bin/bash

for number in 1 2 3 4 5

do

    echo "$number"

done

```

## What it does

- `for` begins a loop.

- `number` is the loop variable.

- The loop runs once for each listed value.

- `do` begins the commands repeated by the loop.

- `echo "$number"` prints the current value.

- `done` ends the loop.

A common `while` loop looks like this:

```bash

#!/bin/bash

number=1

while [ "$number" -le 5 ]

do

    echo "$number"

    number=$((number + 1))

done

```

## What it does

- `number=1` sets the starting value.

- `while` repeats while a condition is true.

- `-le` means less than or equal to.

- `$((number + 1))` performs arithmetic and increases the value.

- The loop stops after printing `5`.

## Make a script executable

```bash

chmod +x cycles.sh

```

Then run it:

```bash

./cycles.sh

```

Alternatively, run it without changing permissions:

```bash

bash cycles.sh

```

---

# 25. Short command sequence

The commands for the main required terminal work are:

```bash

# Connect from your own computer

ssh hulyao@enos.cs.taltech.ee

# Confirm the remote machine

hostname

whoami

# Test a normal shell variable

a=1

echo "$a"

printenv a

printenv | grep '^a='

# Give a=1 to one command only

a=1 printenv | grep '^a='

printenv a

# Export the variable

export a=1

printenv a

printenv | grep '^a='

bash -c 'echo "$a"'

# Remove the practice variable

unset a

# Back up and edit Bash configuration

cp ~/.bashrc ~/.bashrc.backup

vim ~/.bashrc

# Add this inside .bashrc

PS1='[\t] \u@\h:\w\$ '

# Apply the configuration

source ~/.bashrc

# Display the PS1 value for the screenshot

printf 'PS1=%q\n' "$PS1"

# Start the Vim tutorial

vimtutor

```

The Git commands, run from the cloned repository directory on the computer containing the screenshot, are:

```bash

git status

git add screenshots/timestamped-ps1.png

git status

git commit -m "Add timestamped PS1 screenshot"

git push

```