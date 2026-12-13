## 1. What this lesson wants us to learn

This week covers:

1. What a process is and what information it has.

2. How to investigate processes with `/proc`, `ps`, and `pstree`.

3. How foreground and background shell jobs work.

4. How to send signals with `kill`, `pkill`, and `killall`.

5. How systemd manages services and other units.

6. How to inspect and modify systemd units safely.

7. How systemd timers schedule services.

8. How to inspect logs using `journalctl`.

A process is a running instance of a program, but it also has resources and attributes such as a PID, memory, threads, open files, environment variables, a state, and a working directory. Linux exposes information about each process through its numeric `/proc/PID` directory. 【1-e473c4】【2-729861】

Run these commands in a terminal on your course VM. Only modify services specifically designated for practice.

---

# 2. Inspect processes with `ps`

Show processes connected to your current terminal:

```bash

ps

```

## What it does

Displays information such as:

- `PID`: process ID

- `TTY`: associated terminal

- `TIME`: accumulated CPU time

- `CMD`: command name

Show all processes with details:

```bash

ps -ef

```

## What it does

- `-e` selects all processes.

- `-f` displays a detailed format.

The ordinary `ps` command generally shows processes in the current terminal, while `ps -ef` lists all processes in detailed form. 【1-e473c4】

---

# 3. Inspect the `/proc` directory for a process

Inspect PID 1:

```bash

ls /proc/1

```

## What it does

Displays kernel-provided information for process 1.

Useful entries include:

```text

cmdline      command-line arguments

cwd          current working directory

environ      environment variables

exe          executable path

fd           open file descriptors

status       human-readable process status

```

Inspect another process by replacing `1` with its PID:

```bash

ls /proc/PID

```

---

# 4. Inspect process status

```bash

cat /proc/1/status

```

## What it does

Displays process information such as:

- Name

- State

- PID and parent PID

- User and group IDs

- Memory usage

- Thread count

- Context switches

Show only the state:

```bash

grep '^State:' /proc/1/status

```

Common states:

```text

R = running or ready to run

S = interruptible sleep

D = uninterruptible sleep, often waiting for I/O

T = stopped

Z = zombie

```

---

# 5. Show process state using `ps`

```bash

ps -eo pid,ppid,user,stat,comm

```

## What it does

- `-e` selects all processes.

- `-o` chooses output columns.

- `pid` is the process ID.

- `ppid` is the parent PID.

- `user` is the owner.

- `stat` shows state and flags.

- `comm` shows the command name.

Read the detailed explanation with:

```bash

man ps

```

Inside the manual, search for process states:

```text

/PROCESS STATE CODES

```

Press `q` to exit.

---

# 6. Show only running processes

```bash

ps -eo pid,user,state,comm | awk '$3 == "R"'

```

## What it does

- `ps` prints the selected columns.

- `|` sends the output to `awk`.

- `$3 == "R"` selects rows whose third field is state `R`.

The `ps` command itself may appear because it is running while the process table is inspected.

---

# 7. Display processes hierarchically

```bash

ps -ef --forest

```

## What it does

Displays all processes in a tree-like form showing parent-child relationships.

A dedicated alternative is:

```bash

pstree

```

Show PIDs as well:

```bash

pstree -p

```

## What it does

- `pstree` displays the process hierarchy.

- `-p` includes process IDs.

---

# 8. Inspect process attributes

Choose a PID:

```bash

PID=1

```

Show its working directory:

```bash

sudo readlink -f "/proc/$PID/cwd"

```

Show its executable:

```bash

sudo readlink -f "/proc/$PID/exe"

```

Show open file descriptors:

```bash

sudo ls -l "/proc/$PID/fd"

```

Show environment variables:

```bash

sudo tr '\0' '\n' < "/proc/$PID/environ"

```

## What the commands do

- `cwd` links to the current working directory.

- `exe` links to the loaded executable.

- `fd` contains links for open file descriptors.

- `environ` stores null-separated environment entries.

- `tr` changes null characters into newlines.

Access can be restricted by process ownership or system security settings.

---

# 9. Start a background job

```bash

sleep 300 &

```

## What it does

- `sleep 300` waits for 300 seconds.

- `&` starts it as a background job.

- The terminal remains available.

List shell jobs:

```bash

jobs

```

Show job numbers and PIDs:

```bash

jobs -l

```

---

# 10. Return a job to the foreground

```bash

fg %1

```

## What it does

- `fg` brings a background or stopped job to the foreground.

- `%1` selects job number 1.

Suspend the foreground job with:

```text

Ctrl+Z

```

Continue the suspended job in the background:

```bash

bg %1

```

---

# 11. Terminate a background job

```bash

kill %1

```

## What it does

Sends `SIGTERM` to shell job 1.

You can also use its PID:

```bash

kill -TERM PID

```

Check afterward:

```bash

jobs

```

Use `SIGTERM` first because it allows the process to perform cleanup.

---

# 12. Investigate signals

Open the signal manual:

```bash

man 7 signal

```

Search for signal 28:

```text

/28

```

## What it does

Shows the signal assigned to number 28 on your VM.

Signal numbers may differ across architectures, so prefer names:

```bash

kill -TERM PID

```

rather than:

```bash

kill -15 PID

```

---

# 13. Compare common signals

Start a practice process:

```bash

sleep 600 &

PID=$!

echo "$PID"

```

## What it does

- Starts `sleep` in the background.

- `$!` is the PID of the latest background process.

- Saves it in `PID`.

### `SIGSTOP`

```bash

kill -STOP "$PID"

```

Stops or pauses the process.

Check:

```bash

ps -p "$PID" -o pid,stat,comm

```

State `T` means stopped.

### `SIGCONT`

```bash

kill -CONT "$PID"

```

Continues the stopped process.

### `SIGTERM`

```bash

kill -TERM "$PID"

```

Requests graceful termination.

### `SIGKILL`

```bash

kill -KILL "$PID"

```

Immediately terminates the process. It cannot catch or ignore `SIGKILL`, so use it only when normal termination fails.

---

# 14. `kill`, `pkill`, and `killall`

## `kill`

```bash

kill -TERM PID

```

Sends a signal to one PID.

## `pkill`

```bash

pkill -TERM -x sleep

```

Sends a signal to processes matching a name.

- `-x` requires an exact name match.

## `killall`

```bash

killall -TERM sleep

```

Sends the signal to matching process names.

> [!warning]

> `pkill` and `killall` may affect multiple processes.

>

> Check first with:

>

> ```bash

> pgrep -a -x sleep

> ```

---

# 15. What is a daemon?

A daemon is a background process that provides a service, commonly without being attached to a terminal.

Examples include:

```text

sshd

crond

systemd-journald

```

A command started with `&` is a background shell job, but that alone does not make it a properly managed daemon.

---

# 16. List systemd services

```bash

systemctl list-units --type=service

```

## What it does

Lists currently loaded service units and their states.

Include inactive units:

```bash

systemctl list-units --type=service --all

```

List installed service unit files:

```bash

systemctl list-unit-files --type=service

```

---

# 17. Check service status

```bash

systemctl status sshd.service --no-pager

```

## What it does

Displays:

- Whether the service is loaded

- Active state

- Main PID

- Recent log messages

- Unit-file path

`--no-pager` prints directly instead of opening a pager.

---

# 18. Start, stop, restart, and reload services

Use these only on a service you are allowed to modify.

```bash

sudo systemctl start UNIT.service

```

Starts it now.

```bash

sudo systemctl stop UNIT.service

```

Stops it now.

```bash

sudo systemctl restart UNIT.service

```

Stops and starts it again.

```bash

sudo systemctl reload UNIT.service

```

Asks it to reload configuration without a full restart, if the service supports reload.

Replace `UNIT` with the actual unit name.

---

# 19. Enable and disable services

```bash

sudo systemctl enable UNIT.service

```

Configures it to start through the appropriate boot target dependencies.

```bash

sudo systemctl disable UNIT.service

```

Removes that automatic-start configuration.

Start now and enable for boot:

```bash

sudo systemctl enable --now UNIT.service

```

Disable and stop now:

```bash

sudo systemctl disable --now UNIT.service

```

Enabling and starting are related but separate operations.

---

# 20. Mask and unmask a unit

```bash

sudo systemctl mask UNIT.service

```

## What it does

Prevents the unit from being started manually or as a dependency.

Attempting to start a masked unit should fail.

Undo it:

```bash

sudo systemctl unmask UNIT.service

```

> [!warning]

> Mask only a designated practice unit. Masking an essential service can break the system.

---

# 21. Inspect a unit

```bash

systemctl cat sshd.service

```

## What it does

Displays the service's unit configuration and applicable drop-in files.

Show important properties:

```bash

systemctl show sshd.service \

-p Wants \

-p Requires \

-p After \

-p StandardOutput \

-p StandardError

```

## What the fields mean

- `Wants=` declares a weaker dependency.

- `Requires=` declares a stronger dependency.

- `After=` controls ordering, not dependency by itself.

- `StandardOutput=` controls standard output handling.

- `StandardError=` controls standard error handling.

---

# 22. Edit a systemd unit safely

For an authorized practice unit:

```bash

sudo systemctl edit UNIT.service

```

## What it does

Creates or edits a drop-in override without replacing the vendor unit.

To edit a full replacement:

```bash

sudo systemctl edit --full UNIT.service

```

## What it does

Opens a complete editable unit definition.

Prefer a drop-in for small changes because it preserves the original unit and records only the override.

---

# 23. Reload systemd unit definitions

After creating or changing unit files:

```bash

sudo systemctl daemon-reload

```

## What it does

Makes the systemd manager reread unit files and rebuild its unit dependency information.

It does not automatically restart the affected service.

If required, restart the specific authorized service afterward:

```bash

sudo systemctl restart UNIT.service

```

---

# 24. Systemd timers

A timer defines **when** work runs.

A service defines **what** work runs.

Example timer:

```ini

[Unit]

Description=Run the example report every five minutes

[Timer]

OnBootSec=5min

OnUnitActiveSec=5min

Unit=example-report.service

[Install]

WantedBy=timers.target

```

Meanings:

- `OnBootSec=5min` schedules the first activation five minutes after boot.

- `OnUnitActiveSec=5min` schedules another activation five minutes after the last activation.

- `Unit=` selects the service to activate.

- `WantedBy=timers.target` allows normal timer enablement.

A timer normally activates a corresponding service unit. If the activated service is already active when the timer elapses, it is not started again. 【3-9cfdac】

---

# 25. Inspect timers

```bash

systemctl list-timers --all

```

## What it does

Lists system timers, including:

- Next run

- Last run

- Timer unit

- Activated service

Inspect one timer:

```bash

systemctl status TIMER.timer --no-pager

```

View its definition:

```bash

systemctl cat TIMER.timer

```

---

# 26. Cron versus systemd timers

Use a user crontab when:

- The schedule is simple.

- The command belongs to one user.

- You do not need a separate service unit.

Use a systemd timer when:

- The task should be managed as a service.

- You want journal integration.

- You need dependencies or ordering.

- You need intervals relative to boot or the previous activation.

Systemd timers support service activation and scheduling relative to startup or prior activations through timer settings. 【3-9cfdac】

---

# 27. Per-user services

List services managed by your user session:

```bash

systemctl --user list-units --type=service

```

Check one user service:

```bash

systemctl --user status UNIT.service

```

Start an installed user service:

```bash

systemctl --user start UNIT.service

```

Stop it:

```bash

systemctl --user stop UNIT.service

```

Do not use `sudo` with `systemctl --user` for your own user manager.

---

# 28. Inspect logs with `journalctl`

Show logs for SSH:

```bash

sudo journalctl -u sshd.service

```

## What it does

Displays journal entries associated with `sshd.service`.

The systemd journal collects messages from services, the kernel, and user processes, while `journalctl` queries those entries. 【4-7cbe10】【5-35e171】

Show only warnings and more serious messages:

```bash

sudo journalctl -u sshd.service -p warning

```

Show recent entries without a pager:

```bash

sudo journalctl -u sshd.service -n 20 --no-pager

```

Follow new messages:

```bash

sudo journalctl -u sshd.service -f

```

Stop following with:

```text

Ctrl+C

```

---

# 29. Compact practice sequence

```bash

# Process inspection

ps

ps -ef

ps -eo pid,ppid,user,stat,comm

ps -ef --forest

pstree -p

# Inspect PID 1

ls /proc/1

grep '^State:' /proc/1/status

sudo readlink -f /proc/1/cwd

sudo readlink -f /proc/1/exe

sudo ls -l /proc/1/fd

# Background job

sleep 300 &

jobs -l

fg %1

# Signals

sleep 600 &

PID=$!

kill -STOP "$PID"

ps -p "$PID" -o pid,stat,comm

kill -CONT "$PID"

kill -TERM "$PID"

# Services

systemctl list-units --type=service

systemctl status sshd.service --no-pager

systemctl cat sshd.service

# Timers and logs

systemctl list-timers --all

sudo journalctl -u sshd.service -n 20 --no-pager

# User services

systemctl --user list-units --type=service

```

---

# 30. Final checklist

- [ ] I can define a process.

- [ ] I can inspect processes with `ps`.

- [ ] I understand basic process states.

- [ ] I can inspect a process under `/proc/PID`.

- [ ] I can display process hierarchy with `--forest` and `pstree`.

- [ ] I can start, list, foreground, and terminate shell jobs.

- [ ] I understand `SIGTERM`, `SIGKILL`, `SIGSTOP`, and `SIGCONT`.

- [ ] I understand the difference between `kill`, `pkill`, and `killall`.

- [ ] I can inspect service status with `systemctl`.

- [ ] I understand start, stop, restart, reload, enable, disable, and mask.

- [ ] I can inspect a unit using `systemctl cat`.

- [ ] I understand why `daemon-reload` is needed after unit-file changes.

- [ ] I understand the difference between a timer and its service.

- [ ] I can inspect system and per-user services.

- [ ] I can filter service logs with `journalctl`.