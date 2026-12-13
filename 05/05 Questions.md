- What does a script's shebang do? What happens when you run a script with `bash script.sh` instead of `./script.sh`?

The **shebang** is the first line of a script:

```
#!/bin/bash
```

It tells the operating system **which interpreter should run the script** when you execute it directly.

Example:

```
./script.sh
```

The kernel reads the shebang and runs:

```
/bin/bash script.sh
```

### Difference between:

```
./script.sh
```

and

```
bash script.sh
```

- `./script.sh` uses the interpreter specified in the shebang.
- `bash script.sh` ignores the shebang and explicitly runs the script with Bash.

Example:

```
#!/usr/bin/python3
```

```
./script.py
```

→ runs with Python

```
bash script.py
```

→ Bash tries to interpret Python code and likely fails.

- What does `source script.sh` do differently from running `./script.sh`?

`source script.sh` runs the script inside your current shell session, whereas `./script.sh` launches a separate child subshell to run the script and destroys that subshell once it finishes.

### `./script.sh`

Runs the script in a **new child shell**. Changes made by the script disappear when it finishes.

Example:

```
# script.sh
cd /tmp
```

```
./script.sh
pwd
```

You stay in your original directory.

### `source script.sh`

or

```
. script.sh
```

Runs the commands in the **current shell**.

Changes remain after execution.

Example:

```
source script.sh
pwd
```

Now you're in `/tmp`.

This is why `.bashrc` is sourced rather than executed.

Suppose `setup.sh` contains two lines:

```
cd /tmp
MY_VAR="hello"
```
- **If you run `./setup.sh`:** The subshell moves to `/tmp`, sets `MY_VAR`, and exits. Your terminal stays in your old directory, and `echo $MY_VAR` prints nothing.
- **If you run `source setup.sh`:** Your current terminal moves into `/tmp`, and `echo $MY_VAR` prints `hello`. This is why you use `source ~/.bashrc` when updating your `umask` or aliases.

- What do `$#`, `$1`, `$2`, `$@`, and `$?` mean in a Bash script?
    - tip: do you know the equivalent to some of them in C?

Assume:

```
./script.sh hello world
```

### `$#`

Number of arguments.

```
echo $#
```

Output:

```
2
```

### `echo $1`

First argument.

```
hello
```

### `echo $2`

Second argument.

```
world
```

### `echo $@`

All arguments separately.

```
for arg in "$@"
do
	echo "$arg"
done
```

Output:

```
hello
world
```

### `echo $?`

Exit status of the previous command.

```
ls file.txt
echo $?
```

Common values:

- 0 = success
- nonzero = failure

### C equivalents

Many people remember:

|Bash|Rough C equivalent|
|---|---|
|`$#`|`argc - 1`|
|`$1`|`argv[1]`|
|`$2`|`argv[2]`|
|`$@`|`argv[]`|
|`$?`|return code from previous function/process|

- ShellCheck tells you to write `"$directory"` instead of `'$directory'` or `$directory`, why?

```
'$directory'
```

Single quotes prevent expansion.

Result:

```
$directory
```

Not the variable's value.

### No quotes

```
$directory
```

Variable expands, but word-splitting occurs.

Example:

```
directory="My Files"
```

becomes:

```
My
Files
```

as two separate arguments.

This often breaks commands.

### Double quotes

```
"$directory"
```

Variable expands and stays one argument.

```
"My Files"
```

ShellCheck recommends this because it is usually the safest choice.

- What is the difference between `cron` and `anacron`?

**`cron`** runs scheduled tasks at exact times and **skips** any job if the computer was powered off when it was due, whereas **`anacron`** tracks missed jobs and **runs them automatically** after the system boots back up.

Because of this difference, `cron` is designed for servers that run 24/7, while `anacron` is designed for laptops, desktops, and machines that get turned off or put to sleep.

`cron` runs jobs at exact scheduled times.

Example:

```
0 2 * * * backup.sh
```

```
0   2   *   *   *   backup.sh
│   │   │   │   │
│   │   │   │   └── Day of Week (0–7, where 0 and 7 = Sunday)  -> * (every day)
│   │   │   └────── Month (1–12)                                -> * (every month)
│   │   └────────── Day of Month (1–31)                         -> * (every day)
│   └────────────── Hour (0–23, 24-hour clock)                  -> 2 (2 AM)
└────────────────── Minute (0–59)                               -> 0 (on the hour)
```

Runs at exactly 02:00 every day.

If the machine is off at 02:00:
- Job is missed.

`anacron` designed for systems that are not always running.

If the machine was off when the job should have run:

Run it later when the machine starts.

Example:

A laptop turned off overnight can still run daily maintenance when booted.

Instead of five time fields (`0 2 * * *`), entries in `/etc/anacrontab` use **four fields** based on days and delay minutes:

```
period_in_days   delay_in_minutes   job_identifier   command
1                5                  daily-backup     /usr/local/bin/backup.sh
```
- **If the computer is off at 2:00 AM:** When you turn the computer on at 9:00 AM, `anacron` sees the job hasn't run today, waits the configured delay (e.g., `5` minutes), and runs `backup.sh` at **9:05 AM**.
- Even if it on at 2:00 AM: **`anacron` still will NOT run at 2:00 AM.** Because `anacron` has **no clock-time setting**, it does not know what "2:00 AM" is. Instead, it runs whenever the system wakes `anacron` up to check its daily list.
- Here is what happens on a computer that stays powered on 24/7:
	- **Allowed Hours (`START_HOURS_RANGE`):** Inside `/etc/anacrontab`, there is a setting called `START_HOURS_RANGE=3-22` (which defaults to **3:00 AM through 10:00 PM**).
	- **At 1:00 AM and 2:00 AM:** `anacron` wakes up, checks the clock, sees it is outside the `3-22` window, and **does nothing**.
	- **At 3:01 AM:** Once the clock enters the allowed `3-22` window, `anacron` sees the daily job hasn't run today, waits its configured delay (for example, `5` minutes), and runs `backup.sh` around **3:06 AM** (plus a random minute offset if `RANDOM_DELAY` is set).
### Simple comparison

|cron|anacron|
|---|---|
|Exact times|Not exact|
|Missed jobs stay missed|Missed jobs run later|
|Good for servers|Good for desktops/laptops|

- What do the period, delay, job identifier, and command fields mean in `/etc/anacrontab`?

Example:

```
1 5 cron.daily run-parts /etc/cron.daily
```

Period:

```
1
```

How often to run the job.

```
1 = daily
7 = weekly
30 = monthly
```

Delay:

```
5
```

Wait 5 minutes after `anacron` starts before running.

This prevents many jobs from starting immediately at boot.

 Job identifier:

```
cron.daily
```

A unique label (name) you assign to a scheduled task, so `anacron` can create a matching timestamp file to remember the last date that specific job ran.

Command:

```
run-parts /etc/cron.daily
```

The command that gets executed.

- Bonus: you are a visiting professor and you have to run the automated grader for your students at midnight today; however, you would like to go to sleep: what command could help you achieve both goals?

Use **`at`**.

Example:

```
at midnight
```
Then enter:

```
./grader.sh
```

Finish with: **Ctrl+D**.

or in one line:

```
echo ./grader.sh | at midnight
```

`at` schedules a command to run **once at a specified time**, making it ideal for a one-off task like an automated grading run at midnight.

NOTE: This "`echo ./grader.sh | at midnight`" doesn't need double quotes for `./grader.sh`. Wrap commands in quotes when the command includes arguments, spaces, redirection (`>`), or variables: