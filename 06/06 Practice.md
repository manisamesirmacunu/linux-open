## 1. What the instructions want from us

Complete the lab on the course VM as your **normal user**.

You need to practice:

1. Suspending and continuing shell jobs.

2. Moving jobs between foreground and background.

3. Finding a process's PID.

4. Inspecting its PID, parent PID, nice value, state, and command.

5. Finding it in `pstree`, `top`, or `htop`.

6. Pausing and continuing it with signals.

7. Terminating it with `SIGTERM`.

8. Leaving these two processes for automatic grading:

   - `sleep 6h`, stopped

   - `sleep 7h`, running with nice value `15`

9. Ensuring no `sleep 600` remains.

`ps` takes a snapshot of processes, while `top` and `htop` provide interactive monitoring. `nice` sets priority when starting a process, and `renice` changes a running process's nice value. 【1-5b9c35】【2-74f6d2】

> [!important]

> Use one terminal for the whole lab so that Bash job numbers remain available.

>

> Using `tmux` is recommended so the final processes survive an SSH or VPN disconnection.

---

# 2. Start a `tmux` session

```bash

tmux new -s week6

```

## What it does

Creates a persistent terminal session named `week6`.

If disconnected, reconnect with:

```bash

tmux attach -t week6

```

Do not exit the `tmux` session after creating the two processes needed for grading. Detach with:

```text

Ctrl+B, then D

```

---

# 3. Brief theory: `nice` and `renice`

Linux nice values normally range from:

```text

-20 to 19

```

- Lower value means a higher scheduling priority.

- Higher value means the process is being “nicer” to other processes.

- A normal user can increase the nice value of their own process.

- Decreasing it normally requires additional privileges.

Start a command with nice value 10:

```bash

nice -n 10 COMMAND

```

Change a running process to nice value 15:

```bash

renice -n 15 -p PID

```

`nice` starts a command with an adjusted priority, while `renice` adjusts an existing process. 【1-5b9c35】【3-bb27b7】

---

# 4. Brief theory: `htop`

Start it with:

```bash

htop

```

## What it does

Opens an interactive process viewer.

Useful controls:

```text

F3    search

F5    process tree

F6    choose sorting

F9    send a signal

q     quit

```

If `htop` is unavailable, use:

```bash

top

```

In `top`:

```text

P     sort by CPU

M     sort by memory

k     send a signal

r     renice a process

q     quit

```

---

# 5. Step 1: Run `sleep 600` in the foreground

```bash

sleep 600

```

## What it does

Starts a process that waits for 600 seconds.

It runs in the foreground, so the terminal will not show a new prompt while it is running.

Suspend it by pressing:

```text

Ctrl+Z

```

## What `Ctrl+Z` does

Sends a terminal stop signal and suspends the foreground process.

You should return to the shell prompt.

---

# 6. Inspect the suspended job

```bash

jobs

```

## What it does

Lists jobs managed by the current shell.

Expected form:

```text

[1]+  Stopped    sleep 600

```

Show its PID as well:

```bash

jobs -l

```

## What it does

Adds the process ID to the job listing.

The number in brackets, such as `[1]`, is the **job number**, not the PID.

---

# 7. Step 2: Continue it in the background

```bash

bg %1

```

## What it does

- `bg` continues a suspended job in the background.

- `%1` means shell job number 1.

If `jobs` shows a different job number, use that number instead.

Check:

```bash

jobs

```

The job should now show as running.

---

# 8. Bring it back to the foreground

```bash

fg %1

```

## What it does

Moves job 1 back to the foreground.

Terminate it by pressing:

```text

Ctrl+C

```

## What `Ctrl+C` does

Sends `SIGINT` to the foreground process, normally terminating `sleep`.

Confirm:

```bash

jobs

```

The first `sleep 600` job should no longer be running.

---

# 9. Step 3: Start another `sleep 600`

```bash

sleep 600 &

```

## What it does

- Starts another 600-second sleep.

- `&` runs it in the background.

- Bash prints a job number and PID.

Immediately save its PID:

```bash

PID600=$!

```

## What it does

`$!` contains the PID of the most recently started background process.

Display it:

```bash

echo "$PID600"

```

Confirm:

```bash

jobs -l

```

---

# 10. Step 4: Inspect it with `ps`

```bash

ps -p "$PID600" -o pid,ppid,ni,stat,comm,args

```

## What it does

- `-p "$PID600"` selects that process.

- `-o` selects the displayed columns.

- `pid` is the process ID.

- `ppid` is the parent process ID.

- `ni` is the nice value.

- `stat` is the process state and flags.

- `comm` is the executable name.

- `args` is the complete command line.

A normal sleeping process will generally show state `S`.

---

# 11. Find it in a process tree

```bash

pstree -p "$$"

```

## What it does

- `pstree` displays parent-child relationships.

- `-p` includes PIDs.

- `$$` is the PID of your current shell.

Look for:

```text

sleep(PID)

```

You can also use:

```bash

ps -ef --forest

```

This displays a hierarchical process listing.

---

# 12. Find it in `top`

```bash

top -p "$PID600"

```

## What it does

Opens `top` and limits the display to the selected PID.

Check:

- PID

- Nice value in the `NI` column

- State in the `S` column

- CPU and memory usage

- Command

Press:

```text

q

```

to quit.

Alternatively:

```bash

htop -p "$PID600"

```

Use `q` to leave `htop`.

---

# 13. Inspect it through `/proc`

```bash

ls "/proc/$PID600"

```

## What it does

Lists kernel-provided process information.

Show its status:

```bash

grep -E '^(Name|State|Pid|PPid):' "/proc/$PID600/status"

```

Show its command line:

```bash

tr '\0' ' ' < "/proc/$PID600/cmdline"

echo

```

## What it does

The command line in `/proc` uses null characters between arguments. `tr` changes them to spaces.

---

# 14. Step 5: Stop the process with `SIGSTOP`

```bash

kill -STOP "$PID600"

```

## What it does

Sends `SIGSTOP`, which pauses the process.

Verify:

```bash

ps -p "$PID600" -o pid,stat,comm,args

```

The state should contain:

```text

T

```

`T` means stopped.

---

# 15. Continue it with `SIGCONT`

```bash

kill -CONT "$PID600"

```

## What it does

Sends `SIGCONT`, allowing the stopped process to continue.

Verify:

```bash

ps -p "$PID600" -o pid,stat,comm,args

```

For `sleep`, the state will normally return to:

```text

S

```

---

# 16. Step 6: Terminate it with `SIGTERM`

```bash

kill -TERM "$PID600"

```

## What it does

Sends a normal termination request.

`SIGTERM` is also the default signal for:

```bash

kill "$PID600"

```

Verify that it no longer exists:

```bash

ps -p "$PID600"

```

Expected result:

```text

Only the header, or no matching process

```

You can also use:

```bash

if kill -0 "$PID600" 2>/dev/null; then

    echo "Process still exists"

else

    echo "Process is gone"

fi

```

## What it does

`kill -0` does not send a terminating signal. It checks whether the process exists and whether you can signal it.

---

# 17. Step 7: Start `sleep 6h`

```bash

sleep 6h &

```

## What it does

Starts a six-hour sleep in the background.

Save its PID:

```bash

PID6H=$!

echo "$PID6H"

```

Stop it:

```bash

kill -STOP "$PID6H"

```

Verify:

```bash

ps -p "$PID6H" -o pid,ppid,ni,stat,comm,args

```

Required result:

- Command is `sleep 6h`.

- State contains `T`.

> [!important]

> Leave this process stopped for automatic checking.

>

> Do not send it `SIGCONT` or terminate it.

---

# 18. Step 8: Start `sleep 7h` with nice value 10

```bash

nice -n 10 sleep 7h &

```

## What it does

- `nice -n 10` starts the command with nice value 10.

- `sleep 7h` waits for seven hours.

- `&` runs it in the background.

Save its PID:

```bash

PID7H=$!

echo "$PID7H"

```

Verify the initial value:

```bash

ps -p "$PID7H" -o pid,ppid,ni,stat,comm,args

```

The `NI` column should show:

```text

10

```

---

# 19. Change the nice value to 15

```bash

renice -n 15 -p "$PID7H"

```

## What it does

- `renice` changes scheduling priority.

- `-n 15` sets nice value 15.

- `-p "$PID7H"` selects the process by PID.

Verify:

```bash

ps -p "$PID7H" -o pid,ppid,ni,stat,comm,args

```

Required result:

- Command is `sleep 7h`.

- Nice value is `15`.

- State is normally sleeping, commonly `S`.

Leave it running for automatic checking.

---

# 20. Step 9: Confirm no `sleep 600` remains

```bash

pgrep -a -u "$USER" sleep

```

## What it does

- `pgrep` searches for processes.

- `-a` displays the full command line.

- `-u "$USER"` limits results to your user.

- `sleep` is the process name.

You should see:

```text

PID sleep 6h

PID sleep 7h

```

You should not see:

```text

sleep 600

```

If a `sleep 600` remains, terminate only that PID:

```bash

kill -TERM PID_OF_SLEEP_600

```

Replace `PID_OF_SLEEP_600` with the actual PID.

Do not use a broad command such as:

```bash

pkill sleep

```

That would also terminate the two processes required for grading.

---

# 21. Final verification

Run:

```bash

ps -u "$USER" -o pid,ppid,ni,stat,comm,args | grep '[s]leep'

```

## What it does

- Displays your processes with selected fields.

- `grep '[s]leep'` selects sleep processes without matching the `grep` command itself.

Required final state:

```text

sleep 6h    nice value usually 0    state T

sleep 7h    nice value 15           state S

```

The exact PIDs and parent PIDs will be different.

Check specifically:

```bash

ps -p "$PID6H" -o pid,ni,stat,args

ps -p "$PID7H" -o pid,ni,stat,args

```

---

# 22. Detach from `tmux`

Do not type `exit`, because that could close the shell associated with your background jobs.

Detach with:

```text

Ctrl+B, then D

```

Reconnect later with:

```bash

tmux attach -t week6

```

Use `ps` after reconnecting to confirm both processes remain.

---

# 23. Important warnings

Do not run:

```bash

pkill sleep

```

Do not run:

```bash

killall sleep

```

Do not terminate:

```text

sleep 6h

sleep 7h

```

Do not continue the stopped `sleep 6h`.

Do not change the nice value of `sleep 7h` after setting it to 15.

Leave both processes until grading is complete.

---

# 24. Final checklist

- [ ] I ran `sleep 600` in the foreground.

- [ ] I suspended it with `Ctrl+Z`.

- [ ] I inspected it with `jobs`.

- [ ] I continued it using `bg`.

- [ ] I foregrounded it using `fg`.

- [ ] I terminated it with `Ctrl+C`.

- [ ] I started another `sleep 600` and saved its PID.

- [ ] I inspected its PID, PPID, nice value, state, and command.

- [ ] I found it in a process tree.

- [ ] I found it in `top` or `htop`.

- [ ] I stopped it with `SIGSTOP`.

- [ ] I continued it with `SIGCONT`.

- [ ] I terminated it with `SIGTERM`.

- [ ] `sleep 6h` remains stopped in state `T`.

- [ ] `sleep 7h` remains running with nice value `15`.

- [ ] No `sleep 600` process remains.

- [ ] I detached from `tmux` without ending the session.