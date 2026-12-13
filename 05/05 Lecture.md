## 1. What the instructions want from us

There are two parts:

1. Learn briefly about:

   - `tmux`

   - `getopts`, `trap`, `set`, and `source`

   - Special Bash parameters

   - Syntax checking and ShellCheck

   - `crontab` and `anacrontab`

2. Complete the graded cron exercise:

   - Calculate your assigned exercise number.

   - Create `~/ics0021/05/crontab.txt`.

   - Put exactly one matching cron schedule in it.

   - Keep it on the VM.

   - Commit and push it to GitLab.

   - Do **not** install it in your live crontab.

---

# 2. Use `tmux`

Start a named session:

```bash

tmux new -s week5

```

## What it does

Creates a persistent terminal session named `week5`.

Detach without stopping it:

```text

Ctrl+B, then D

```

List sessions:

```bash

tmux ls

```

Reconnect:

```bash

tmux attach -t week5

```

End the session when finished:

```bash

exit

```

Use `tmux` inside the course VM so work can continue if your SSH or VPN connection drops.

---

# 3. `getopts`

`getopts` processes options such as `-v` or `-f filename`. It stores the current option in your chosen variable, option arguments in `OPTARG`, and tracks progress with `OPTIND`. 【1-322058】

Example:

```bash

while getopts "vn:" option

do

    case "$option" in

        v) echo "Verbose enabled" ;;

        n) echo "Name: $OPTARG" ;;

        *) exit 1 ;;

    esac

done

```

Use it like:

```bash

./script.sh -v -n Alice

```

Here:

- `v` requires no value.

- `n:` means `-n` requires a value.

- `$OPTARG` contains that value.

---

# 4. `trap`

```bash

trap 'echo "Script interrupted"; exit 1' INT TERM

```

## What it does

Runs the quoted command if the script receives:

- `INT`, commonly from `Ctrl+C`

- `TERM`, a termination request

A cleanup example:

```bash

trap 'rm -f /tmp/my-temp-file' EXIT

```

This removes the temporary file when the script exits.

---

# 5. `set`

Common safe-script settings:

```bash

set -u

```

Stops the script when it tries to use an unset variable.

```bash

set -e

```

Requests exit when an unhandled command fails. Its behavior has exceptions, so do not treat it as complete error handling.

```bash

set -x

```

Prints commands as Bash executes them, which helps with debugging.

Combined form:

```bash

set -eu

```

Disable tracing with:

```bash

set +x

```

---

# 6. `source`

```bash

source ./settings.sh

```

Short form:

```bash

. ./settings.sh

```

## What it does

Reads and executes the file inside the **current shell**.

Variables and functions created by the sourced file remain available afterward.

This differs from:

```bash

bash settings.sh

```

which runs the file in a child Bash process.

---

# 7. Special Bash parameters

```text

$0    script name

$1    first argument

$2    second argument

$#    number of arguments

"$@"  all arguments, kept separate

$?    previous command's exit status

$$    current shell's process ID

$!    PID of the most recent background process

```

Example:

```bash

echo "Script: $0"

echo "First argument: $1"

echo "Argument count: $#"

printf 'Argument: %s\n' "$@"

```

---

# 8. Validate a script

Check Bash syntax:

```bash

bash -n script.sh

```

## What it does

Checks syntax without running the script.

No output normally means no syntax error was found.

Check with ShellCheck:

```bash

shellcheck script.sh

```

## What it does

Performs static analysis and reports common quoting, variable, and portability mistakes.

Check whether it is installed:

```bash

command -v shellcheck

```

---

# 9. Cron and anacron review

A cron line uses:

```text

minute hour day-of-month month day-of-week command

```

Cron files describe commands to run at specified dates and times. User crontab commands run as the user who owns that crontab. 【2-df2680】【3-97acf0】

Inspect system configuration:

```bash

less /etc/crontab

ls -la /etc/cron.d

less /etc/anacrontab

```

An anacron entry uses:

```text

period-in-days delay-in-minutes job-identifier command

```

---

# 10. Graded lab: calculate your exercise number

## Where to run it

Run as your **normal university user** on the course VM:

```bash

whoami

```

Make sure the result is your university ID.

Then run:

```bash

echo $(( 0x$(printf '%s' "$USER" | sha256sum | cut -c1-15) % 15 + 1 ))

```

## What it does

1. `printf` outputs your username.

2. `sha256sum` hashes it.

3. `cut -c1-15` takes the first 15 hexadecimal characters.

4. `0x...` treats them as a hexadecimal number.

5. `% 15 + 1` converts it to a number from 1 through 15.

6. `echo` displays your assigned exercise.

Write down the result.

If you are not logged in as your normal user, replace `"$USER"` with your literal university ID:

```bash

echo $(( 0x$(printf '%s' "YOUR_UNI_ID" | sha256sum | cut -c1-15) % 15 + 1 ))

```

---

# 11. Create the submission directory

Run:

```bash

mkdir -p ~/ics0021/05

cd ~/ics0021/05

```

## What it does

- Creates the required `05` directory.

- Moves into it.

Confirm:

```bash

pwd

```

Expected form:

```text

/home/YOUR_UNI_ID/ics0021/05

```

---

# 12. Choose your assigned cron schedule

Cron fields:

```text

minute hour day-of-month month day-of-week

```

Use the line matching your assigned number:

```text

1.  0 8 * * *

2.  30 18 * * 1

3.  */15 * * * *

4.  10 * * * *

5.  0 0 1 * *

6.  45 23 * * 5,6

7.  0 9 * * 1-5

8.  */5 9-17 * * *

9.  0 12 * 6-8 *

10. 30 7 1,15 * *

11. */20 8-12 * * 1-5

12. 10 5 * 1,2 0

13. * 3 * * *

14. 5 0 1-31/3 * *

15. */7 9,13,17 * * 1,3,5

```

Meaning of symbols:

```text

*     every value

,     list

-     range

/     step or interval

```

---

# 13. Create `crontab.txt`

Open the file:

```bash

vim ~/ics0021/05/crontab.txt

```

Enter **only your assigned schedule line**.

You may use only the five fields. For example, exercise 1 can contain:

```cron

0 8 * * *

```

Or you may add a command:

```cron

0 8 * * * /usr/bin/date

```

The assignment says the command is optional.

Save and exit:

```text

Esc

:wq

Enter

```

> [!important]

> Do not add a heading, explanation, exercise number, or multiple schedule lines.

---

# 14. Verify the file

Display it:

```bash

cat ~/ics0021/05/crontab.txt

```

Count the lines:

```bash

wc -l ~/ics0021/05/crontab.txt

```

Expected:

```text

1 /home/YOUR_UNI_ID/ics0021/05/crontab.txt

```

Show hidden characters:

```bash

cat -A ~/ics0021/05/crontab.txt

```

There should be one schedule line ending with `$`.

Do **not** run:

```bash

crontab ~/ics0021/05/crontab.txt

```

The assignment explicitly says you do not need to install it.

---

# 15. Commit and push

Go to the repository:

```bash

cd ~/ics0021

```

Check:

```bash

git status

```

Stage only the required file:

```bash

git add 05/crontab.txt

```

Commit:

```bash

git commit -m "Add Week 5 crontab exercise"

```

Push:

```bash

git push

```

## What the commands do

- `git status` shows repository changes.

- `git add` stages the file.

- `git commit` records it locally.

- `git push` uploads it to GitLab.
