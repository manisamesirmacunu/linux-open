## 1. What the instructions want from us

Complete the work on the course VM.

You need to:

1. Generate test log messages with different priorities and tags.

2. Search journald by time, priority, tag, service, command, and facility.

3. Configure rsyslog to route `local0` messages to a file.

4. Complete at least the attendance option assigned by the instructor:

   - Investigate failed login attempts and write `~/ics0021/07/lab.md`, or

   - Forward `authpriv.info` and more severe messages to `ics0021-logs` using TCP port 601.

5. Enable persistent journald storage.

6. Confirm a message survives a reboot.

7. Investigate and repair `week7-greeter.service`.

8. Inspect NTP synchronization.

> [!important]

> Validate configuration before restarting services.

>

> Do not copy example IP addresses or outputs into your report. Use the actual results from your VM.

---

# 2. Understanding priority and facility

The `logger` priority syntax is:

```text

facility.severity

```

A **facility** indicates the message category or subsystem.

Examples:

```text

authpriv    private authentication messages

cron        scheduled-task messages

daemon      daemon messages

kern        kernel messages

user        ordinary user messages

local0-7    available for locally defined applications

```

Severity levels are:

```text

0 emerg

1 alert

2 crit

3 err

4 warning

5 notice

6 info

7 debug

```

Lower numbers mean greater severity.

---

# 3. Generate messages with `logger`

Run as your normal user:

```bash

logger -p user.info "week7 information"

```

## What it does

- `logger` sends a message to the logging system.

- `-p` selects priority.

- `user` is the facility.

- `info` is severity 6.

- Without `-t`, the default tag is normally based on the username.

Generate an error:

```bash

logger -p user.err "week7 error"

```

Use a numeric severity:

```bash

logger -p user.3 "week7 numeric error"

```

Severity `3` means `err`.

Add a custom tag:

```bash

logger -p user.warning -t test "week7 warning"

```

## What it does

`-t test` assigns the tag `test`, which can later be searched with `journalctl -t test`.

> [!note]

> The lecture examples omit the facility, but using `user.info`, `user.err`, or another explicit `facility.severity` pair is clearer and more portable.

---

# 4. Search recent journal messages

```bash

journalctl --since "5 minutes ago" --no-pager

```

## What it does

Shows journal entries from the last five minutes.

Search only errors and more severe messages:

```bash

journalctl -p err --since "5 minutes ago" --no-pager

```

## What it does

Shows priorities from `err` through `emerg`:

```text

err

crit

alert

emerg

```

Search by tag:

```bash

journalctl -t test --since "5 minutes ago" --no-pager

```

Search one service:

```bash

journalctl -u chronyd.service --no-pager

```

Search entries created by the `logger` executable:

```bash

journalctl _COMM=logger --since "5 minutes ago" --no-pager

```

Search by facility:

```bash

journalctl --facility=cron --no-pager

```

Journald supports structured filtering by service, severity, time, boot, and other metadata. 【1-eae544】【2-24322a】

---

# 5. Route `local0` messages into a file

Create the rsyslog configuration:

```bash

sudo vim /etc/rsyslog.d/10-ics0021-week7.conf

```

Add exactly:

```text

local0.*    /var/log/ics0021-week7.log

```

## What the rule means

- `local0` selects facility `local0`.

- `*` selects every severity.

- `/var/log/ics0021-week7.log` is the destination file.

Save with:

```text

Esc

:wq

Enter

```

---

# 6. Validate and restart rsyslog

Validate first:

```bash

sudo rsyslogd -N1

```

## What it does

Checks the complete rsyslog configuration for syntax errors without starting another normal daemon.

If validation succeeds, restart rsyslog:

```bash

sudo systemctl restart rsyslog

```

Check it:

```bash

systemctl status rsyslog --no-pager

```

The service should show:

```text

active (running)

```

---

# 7. Test the rsyslog rule

Generate two `local0` messages:

```bash

logger -p local0.info "Week 7 informational message"

logger -p local0.err "Week 7 error message"

```

Read the destination:

```bash

sudo tail -n 10 /var/log/ics0021-week7.log

```

## What it does

Displays the final ten lines of the routed log file.

Both test messages should appear.

If not, inspect rsyslog logs:

```bash

sudo journalctl -u rsyslog -n 30 --no-pager

```

---

# 8. Attendance option 1: Investigate failed logins

Check SSH-related failures:

```bash

sudo journalctl -u sshd.service --since "today" --no-pager |

grep -Ei 'failed|failure|invalid user|authentication'

```

## What it does

- Selects today's `sshd` logs.

- Sends them to `grep`.

- Searches case-insensitively for common failure wording.

If the course logs are older, broaden the search:

```bash

sudo journalctl -u sshd.service --no-pager |

grep -Ei 'failed password|invalid user|authentication failure'

```

Look for information such as:

- Timestamp

- Attempted username

- Source IP address

- Source port

- Authentication method

---

# 9. Count failed login attempts

Use a pattern matching the actual failed-login entries shown on your VM.

A common OpenSSH example is:

```bash

sudo journalctl -u sshd.service --no-pager |

grep -c 'Failed password'

```

## What it does

Counts lines containing `Failed password`.

If the logs use different wording, adapt the pattern to the actual entries rather than claiming that this count includes every possible authentication failure.

Display failed attempts with line numbers:

```bash

sudo journalctl -u sshd.service --no-pager |

grep -n 'Failed password'

```

---

# 10. Extract source IP addresses

For common `Failed password` messages:

```bash

sudo journalctl -u sshd.service --no-pager |

grep 'Failed password' |

sed -n 's/.* from \([^ ]*\) port.*/\1/p' |

sort |

uniq -c

```

## What it does

1. Selects failed-password entries.

2. Extracts text between `from` and `port`.

3. Sorts the IP addresses.

4. Counts identical addresses.

Check the full original lines before relying on the extracted result.

---

# 11. Write `lab.md`

Create the directory:

```bash

mkdir -p ~/ics0021/07

```

Open the file:

```bash

vim ~/ics0021/07/lab.md

```

Use this short template:

```markdown

# Week 7 failed-login investigation

- Failed attempts found: ACTUAL_COUNT

- Source IP address: ACTUAL_IP

- Attempted username: ACTUAL_USERNAME

- Time observed: ACTUAL_TIMESTAMP

- Command used:

```bash

PASTE_THE_COMMAND

```

- Relevant output:

```text

PASTE_RELEVANT_REAL_OUTPUT

```

```

Replace every placeholder with real evidence.

Save with:

```text

Esc

:wq

Enter

```

---

# 12. Enable persistent journald storage

Create the drop-in directory:

```bash

sudo mkdir -p /etc/systemd/journald.conf.d

```

Create the configuration:

```bash

sudo vim /etc/systemd/journald.conf.d/10-persistent.conf

```

Add:

```ini

[Journal]

Storage=persistent

```

## What it does

Requests persistent journal storage under:

```text

/var/log/journal

```

`Storage=persistent` stores journal data on disk, while volatile storage uses `/run/log/journal` and does not survive reboots. 【3-1cb90f】【4-0db912】

---

# 13. Prepare the journal directory

```bash

sudo mkdir -p /var/log/journal

```

Creates the persistent directory.

Apply the system's expected ownership and permissions:

```bash

sudo systemd-tmpfiles --create --prefix /var/log/journal

```

Restart journald:

```bash

sudo systemctl restart systemd-journald

```

Flush runtime data:

```bash

sudo journalctl --flush

```

## What `--flush` does

Moves available runtime journal data into persistent storage when persistent logging is configured. 【2-24322a】【4-0db912】

Verify:

```bash

sudo ls -la /var/log/journal

```

---

# 14. Test persistence across a reboot

Write a recognizable message:

```bash

logger -t week7-persistence "This message must survive a reboot"

```

Confirm it exists before rebooting:

```bash

journalctl -t week7-persistence --no-pager

```

Reboot:

```bash

sudo reboot

```

## What it does

Restarts the VM.

Your SSH connection will close. Wait for the VM to return, then reconnect normally.

---

# 15. Verify the previous boot

List recorded boots:

```bash

journalctl --list-boots

```

## What it does

Lists boot IDs and time ranges available in the journal.

Search the previous boot:

```bash

journalctl -b -1 -t week7-persistence --no-pager

```

## What it does

- `-b -1` selects the previous boot.

- `-t week7-persistence` selects the test tag.

Expected message:

```text

This message must survive a reboot

```

---

# 16. Troubleshoot `week7-greeter.service`

Do not guess the solution. Gather evidence first.

Check status:

```bash

systemctl status week7-greeter.service --no-pager

```

Read logs:

```bash

sudo journalctl -u week7-greeter.service -b --no-pager

```

Inspect the unit:

```bash

systemctl cat week7-greeter.service

```

Show important properties:

```bash

systemctl show week7-greeter.service \

-p FragmentPath \

-p ExecStart \

-p User \

-p Group \

-p WorkingDirectory

```

## What to check

Look for:

- Missing executable or file

- Incorrect path

- Permission denied

- Invalid user or group

- Bad working directory

- Incorrect unit syntax

- Failed dependency

- Script syntax error

If a referenced script exists, inspect it:

```bash

ls -l ACTUAL_SCRIPT_PATH

file ACTUAL_SCRIPT_PATH

bash -n ACTUAL_SCRIPT_PATH

```

Replace `ACTUAL_SCRIPT_PATH` with the path from the unit.

---

# 17. Repair and verify the service

If the unit file itself must be overridden, use:

```bash

sudo systemctl edit week7-greeter.service

```

If an external script or file is broken, correct that actual file instead.

After changing a unit definition:

```bash

sudo systemctl daemon-reload

```

Start or restart the service:

```bash

sudo systemctl restart week7-greeter.service

```

Verify:

```bash

systemctl status week7-greeter.service --no-pager

```

Check recent logs:

```bash

sudo journalctl -u week7-greeter.service -n 20 --no-pager

```

The service must start successfully. Record the actual cause and fix in your own notes.

---

# 18. Attendance option 2: Forward authentication logs

The requirement is:

```text

Facility: authpriv

Minimum severity: info

Destination: ics0021-logs

Protocol: TCP

Port: 601

```

Create a separate rsyslog file:

```bash

sudo vim /etc/rsyslog.d/20-ics0021-auth-forwarding.conf

```

Use the legacy TCP forwarding form:

```text

authpriv.info    @@ics0021-logs:601

```

## What the rule means

- `authpriv.info` selects authentication-private messages at `info` or greater severity.

- `@@` selects TCP forwarding.

- `ics0021-logs` is the destination.

- `601` is the destination port.

Do not use one `@`, because that indicates UDP in legacy syntax.

---

# 19. Validate forwarding configuration

Check DNS resolution:

```bash

getent hosts ics0021-logs

```

Validate rsyslog:

```bash

sudo rsyslogd -N1

```

Restart only after validation succeeds:

```bash

sudo systemctl restart rsyslog

```

Check:

```bash

systemctl is-active rsyslog

```

Expected:

```text

active

```

---

# 20. Generate an `authpriv.err` test message

```bash

logger -p authpriv.err -t week7-shipping \

"Week 7 authpriv forwarding test"

```

## What it does

- Uses facility `authpriv`.

- Uses severity `err`.

- `err` is more severe than `info`, so it matches `authpriv.info`.

- Assigns tag `week7-shipping`.

Confirm it locally:

```bash

journalctl -t week7-shipping --no-pager

```

Check rsyslog for forwarding errors:

```bash

sudo journalctl -u rsyslog -n 30 --no-pager

```

Confirmation on the receiving server must use the method provided by the instructor.

---

# 21. Check NTP

```bash

timedatectl

```

## What it does

Displays system time, time zone, NTP status, and synchronization status.

```bash

chronyc sources -v

```

## What it does

Displays available time sources.

A source marked with `*` is the currently selected source.

```bash

chronyc tracking

```

## What it does

Displays details about the current reference source and clock synchronization.

`chronyc tracking` and `chronyc sources` are standard commands for checking Chrony synchronization. 【5-eac32f】【6-ef4431】

---

# 22. Final checks

## Logging test

```bash

sudo tail -n 10 /var/log/ics0021-week7.log

```

## Persistent journal

```bash

journalctl --list-boots

journalctl -b -1 -t week7-persistence --no-pager

```

## Greeter service

```bash

systemctl is-active week7-greeter.service

```

## Rsyslog

```bash

sudo rsyslogd -N1

systemctl is-active rsyslog

```

## NTP

```bash

systemctl is-active chronyd

chronyc tracking

```

## Attendance report

```bash

cat ~/ics0021/07/lab.md

```

---

# 23. Final checklist

- [ ] I generated messages with different priorities.

- [ ] I filtered logs by time, priority, tag, service, command, and facility.

- [ ] `local0` messages appear in `/var/log/ics0021-week7.log`.

- [ ] `rsyslogd -N1` reports valid configuration.

- [ ] I completed the assigned attendance option.

- [ ] `lab.md` includes the actual failed-login IP address if using option 1.

- [ ] Persistent journal storage is enabled.

- [ ] The test message survived a reboot.

- [ ] I found and repaired the actual `week7-greeter.service` problem.

- [ ] The greeter service starts successfully.

- [ ] `authpriv.info` forwarding uses TCP port 601 if using option 2.

- [ ] I generated an `authpriv.err` test message.

- [ ] Chrony reports synchronization.

- [ ] I checked `Homework.md` for the authoritative homework requirements.