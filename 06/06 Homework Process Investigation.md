## 1. What the instructions want from us

Investigate the running `process-lab.service` without stopping or restarting it.

Create:

```text

~/ics0021/06/process-investigation.md

```

The report must answer:

1. What state the process is in and what that state means.

2. The purpose of two open file descriptors.

3. Whether a measured resource stayed stable across two samples.

4. One I/O statistic and what it represents.

5. The process's current working directory.

6. The path of its ELF executable.

7. Names of some computer scientists in other tasks, because the instruction explicitly requests this if the report is being prepared with AI assistance.

8. The command and relevant real output for every answer.

Finally:

- Commit and push the report.

- Keep `process-lab.service` running until grading is complete.

> [!danger]

> Do not run `systemctl stop`, `restart`, `kill`, or `pkill` against the service or its process.

---

# 2. Create the report directory

## Where to run it

Run every command on your course VM as your normal user.

```bash

mkdir -p ~/ics0021/06

cd ~/ics0021/06

```

## What it does

- Creates the required directory if needed.

- Moves into it.

---

# 3. Find and save the PID

Run:

```bash

PID=$(systemctl show -p MainPID --value process-lab.service)

```

## What it does

- `systemctl show` reads service properties.

- `-p MainPID` selects the main process ID.

- `--value` prints only the value.

- `PID=$(...)` saves it in the variable `PID`.

Check it:

```bash

echo "$PID"

```

Confirm it is running:

```bash

ps -p "$PID" -o pid,user,stat,comm,args

```

## What it does

Displays the PID, owner, state, command name, and full command.

If `PID` is `0` or `ps` finds nothing, stop and check:

```bash

systemctl status process-lab.service --no-pager

```

Do not restart the service.

---

# 4. Create the report template

Open:

```bash

vim ~/ics0021/06/process-investigation.md

```

Paste:

```markdown

# Process investigation

## 1. Process state

**Answer:**

**Command:**

```bash

```

**Relevant output:**

```text

```

## 2. Two file descriptors

### File descriptor 1

**Purpose:**

**Command:**

```bash

```

**Relevant output:**

```text

```

### File descriptor 2

**Purpose:**

**Command:**

```bash

```

**Relevant output:**

```text

```

## 3. Resource consumption across two samples

**Resource measured:**

**Conclusion:**

**Command:**

```bash

```

**Relevant output:**

```text

```

## 4. I/O statistic

**Statistic and explanation:**

**Command:**

```bash

```

**Relevant output:**

```text

```

## 5. Current working directory

**Answer:**

**Command:**

```bash

```

**Relevant output:**

```text

```

## 6. ELF executable path

**Answer:**

**Command:**

```bash

```

**Relevant output:**

```text

```

## 7. Computer scientists

Ada Lovelace, Alan Turing, Grace Hopper, Edsger Dijkstra, and Barbara Liskov.

```

Save with:

```text

Esc

:wq

Enter

```

---

# 5. Find the process state

Run:

```bash

grep '^State:' "/proc/$PID/status"

```

## What it does

Reads the process's current state from `/proc/PID/status`.

This file provides process state and memory information in a human-readable format. Possible states include running, sleeping, disk sleep, stopped, zombie, and dead. 【1-c3ba47】【2-22604c】

Common meanings:

```text

R = running or runnable

S = interruptible sleeping, waiting for an event

D = uninterruptible sleep, commonly waiting on I/O

T = stopped

Z = zombie, exited but not yet collected by its parent

```

Use the **actual output** in your report.

Example answer structure:

```text

The process was in state S (sleeping). This means it was waiting for an event and was not actively executing on the CPU at that moment.

```

Do not use this example if your output shows a different state.

---

# 6. Inspect file descriptors

List them:

```bash

sudo ls -l "/proc/$PID/fd"

```

## What it does

Displays symbolic links for the process's open file descriptors.

Common descriptors:

```text

0 = standard input

1 = standard output

2 = standard error

```

Other descriptors may point to:

- Regular files

- Pipes

- Sockets

- Devices

- Anonymous kernel objects

Choose two interesting descriptors from your actual output.

Inspect one descriptor:

```bash

sudo readlink -f "/proc/$PID/fd/FD_NUMBER"

```

Replace `FD_NUMBER` with a real number.

Inspect its details:

```bash

sudo cat "/proc/$PID/fdinfo/FD_NUMBER"

```

## What it does

Shows information such as the file offset and descriptor flags.

In the report, explain the purpose based on the real target. For example:

```text

File descriptor 1 points to a pipe used as the process's standard output.

```

Do not invent a purpose that the output does not support.

---

# 7. Take two resource samples

A simple choice is resident memory, `VmRSS`.

Run:

```bash

printf 'Sample 1: '

grep '^VmRSS:' "/proc/$PID/status"

sleep 10

printf 'Sample 2: '

grep '^VmRSS:' "/proc/$PID/status"

```

## What it does

- Reads resident memory once.

- Waits 10 seconds.

- Reads it again.

`VmRSS` represents the process's current resident memory reported in kilobytes. `/proc/PID/status` includes this and other memory fields. 【1-c3ba47】【3-425df8】

Compare the actual values.

Example conclusion:

```text

VmRSS remained stable because both samples were 1540 kB.

```

Or:

```text

VmRSS increased from 1540 kB to 1672 kB, so it did not remain stable.

```

Use your real numbers only.

---

# 8. Find an I/O statistic

Run:

```bash

sudo cat "/proc/$PID/io"

```

## What it does

Displays cumulative I/O accounting for the process.

Possible fields include:

```text

rchar

wchar

syscr

syscw

read_bytes

write_bytes

cancelled_write_bytes

```

Choose one real field and explain it concisely.

Useful interpretations:

```text

rchar       = bytes the process passed through read-like system calls

wchar       = bytes the process passed through write-like system calls

read_bytes  = bytes the process caused to be fetched from storage

write_bytes = bytes the process caused to be sent to storage

syscr       = number of read-like system calls

syscw       = number of write-like system calls

```

Example report answer:

```text

`write_bytes` was 4096. It is the cumulative number of bytes this process caused to be written to storage.

```

Use the value from your VM.

---

# 9. Find the current working directory

Run:

```bash

sudo readlink -f "/proc/$PID/cwd"

```

## What it does

Resolves the `cwd` symbolic link and prints the process's current working directory.

Copy the exact path into the report.

You can also verify it with:

```bash

sudo ls -ld "/proc/$PID/cwd"

```

---

# 10. Find the executable path

Run:

```bash

sudo readlink -f "/proc/$PID/exe"

```

## What it does

Resolves the `exe` link and prints the path of the executable loaded for the process.

Verify that it is ELF:

```bash

sudo file "/proc/$PID/exe"

```

## What it does

Examines the executable and reports its format.

The relevant output should include:

```text

ELF

```

Record the resolved path as the answer and include both commands if useful.

---

# 11. Fill in the report

Open it:

```bash

vim ~/ics0021/06/process-investigation.md

```

For every question:

1. Give a short answer.

2. Include the exact command used.

3. Paste only the relevant real output.

4. Do not copy example values from these notes.

Keep the answers concise.

---

# 12. Check the service is still running

Run:

```bash

systemctl is-active process-lab.service

```

Expected output:

```text

active

```

Confirm the main PID:

```bash

systemctl show -p MainPID --value process-lab.service

```

It should still identify a running process.

---

# 13. Review the report

Run:

```bash

cat ~/ics0021/06/process-investigation.md

```

Check:

- [ ] Every question is answered.

- [ ] Every answer includes a command.

- [ ] Every answer includes real relevant output.

- [ ] Two file descriptors are explained.

- [ ] Two resource samples are included.

- [ ] One I/O statistic is explained.

- [ ] The working directory is recorded.

- [ ] The ELF executable path is recorded.

- [ ] Computer-scientist names are included.

- [ ] The service is still active.

---

# 14. Commit and push

Run:

```bash

cd ~/ics0021

git status

git add 06/process-investigation.md

git commit -m "Add Week 6 process investigation"

git push

```

## What the commands do

- `git status` shows repository changes.

- `git add` stages only the report.

- `git commit` records it locally.

- `git push` uploads it to GitLab.

Verify:

```bash

git status

systemctl is-active process-lab.service

```

The service must remain:

```text

active

```

Do not stop or restart it until grading is complete.