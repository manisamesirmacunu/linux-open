## 1. What this lesson wants us to learn

This week covers:

1. Why accurate system time is important.

2. How NTP and Chrony synchronize time.

3. How to inspect `chronyd`.

4. Why systems produce logs.

5. The difference between journald and traditional syslog.

6. How to write and filter messages by priority.

7. How logrotate manages growing log files.

8. How journald stores and protects logs.

9. How rsyslog routes and forwards messages.

10. How journald rate limiting reduces log flooding.

Run the commands on your course VM. Do not edit system configuration unless the instructor asks you to.

---

# 2. Why time synchronization matters

Accurate time is important for:

- Comparing events between different logs

- Reconstructing incidents

- Distributed systems

- Authentication tokens

- Certificate validation

- Scheduled jobs

- Database transactions

An inaccurate clock can make certificates appear expired or not yet valid, cause authentication-token rejection, and make incident timelines difficult to reconstruct. 【1-a25855】

---

# 3. What is NTP?

NTP means **Network Time Protocol**.

An NTP client obtains time information from NTP servers and adjusts its local system clock.

## Stratum

Stratum represents distance from a reference clock:

```text

Stratum 0: physical reference clock, such as GPS or an atomic clock

Stratum 1: server directly connected to stratum 0

Stratum 2: server synchronized to stratum 1

Stratum 3: server synchronized to stratum 2

```

A lower number is closer to the reference clock, but stratum alone does not prove that a source is healthy. 【1-a25855】【2-136dba】

---

# 4. Check whether Chrony is installed

```bash

rpm -q chrony

```

## What it does

Asks the RPM package manager whether the `chrony` package is installed.

Show relevant commands:

```bash

command -v chronyd

command -v chronyc

```

- `chronyd` is the background daemon.

- `chronyc` is its command-line monitoring and control tool. 【3-e40ded】

---

# 5. Check the `chronyd` service

```bash

systemctl status chronyd --no-pager

```

## What it does

Displays:

- Whether the service is loaded

- Whether it is active

- Whether it is enabled

- Main process information

- Recent log messages

Check only whether it is running:

```bash

systemctl is-active chronyd

```

Expected healthy result:

```text

active

```

Check whether it starts at boot:

```bash

systemctl is-enabled chronyd

```

Expected result:

```text

enabled

```

---

# 6. Start and enable Chrony

Use this only when required:

```bash

sudo systemctl enable --now chronyd

```

## What it does

- `enable` configures automatic startup.

- `--now` also starts it immediately.

After editing its configuration, restart it:

```bash

sudo systemctl restart chronyd

```

This causes `chronyd` to reread its configuration.

---

# 7. Inspect Chrony configuration

On RHEL-family systems, inspect:

```bash

less /etc/chrony.conf

```

## What it does

Opens the configuration in a pager without modifying it.

Press:

```text

q

```

to exit.

Show only active server and pool lines:

```bash

grep -E '^[[:space:]]*(server|pool)[[:space:]]' /etc/chrony.conf

```

A pool entry can look like:

```text

pool 0.pool.ntp.org iburst

```

- `pool` means Chrony may use multiple resolved pool members.

- `iburst` speeds up initial measurements when a source becomes reachable.

---

# 8. Check synchronization with `chronyc tracking`

```bash

chronyc tracking

```

## What it does

Displays the local clock's synchronization status, including:

- Selected reference

- Stratum

- Reference time

- Clock offset

- Frequency adjustment

- Leap status

A healthy synchronized result normally shows:

```text

Leap status : Normal

```

The `tracking`, `sources`, and `sourcestats` commands are specifically used to verify Chrony synchronization. 【4-2b90d2】

---

# 9. Inspect NTP sources

```bash

chronyc sources -v

```

## What it does

Shows available NTP sources and source-selection information.

Important markers include:

```text

^*    selected NTP source

^+    acceptable combined source

^-    acceptable source not currently selected

^?    source not currently selectable

```

A selected source uses `*`. 【3-e40ded】【4-2b90d2】

Use numeric addresses if reverse DNS is slow:

```bash

chronyc -n sources -v

```

---

# 10. Inspect source statistics

```bash

chronyc sourcestats -v

```

## What it does

Shows measurement statistics for sources, including offset and frequency estimates.

This is useful for diagnosing whether a source is stable over time. 【4-2b90d2】

---

# 11. Check system time status

```bash

timedatectl status

```

## What it does

Displays:

- Local time

- Universal time

- Time zone

- Whether the system clock is synchronized

- Whether an NTP service is active

Look for:

```text

System clock synchronized: yes

NTP service: active

```

`timedatectl status` and `chronyc tracking` can both be used to inspect time synchronization. 【5-669a36】【6-be1453】

---

# 12. Check Chrony logs

```bash

sudo journalctl -u chronyd -n 30 --no-pager

```

## What it does

- `journalctl` reads the systemd journal.

- `-u chronyd` selects the Chrony unit.

- `-n 30` shows the latest 30 entries.

- `--no-pager` prints directly.

Use this when `chronyc` reports that the machine is not synchronized.

---

# 13. Firewall note for NTP

NTP normally uses UDP port 123.

A client that only synchronizes outward may not require the same inbound firewall rule as a machine serving NTP to other clients.

Do not alter firewall configuration until the course covers it or the instructor specifically requests it.

---

# 14. Why logging matters

Logs are useful for:

- Troubleshooting failures

- Monitoring services

- Security monitoring

- Auditing

- Incident response

- Understanding system changes

Logs can include service activity, kernel and networking events, authentication events, user actions, and unexpected exceptions. 【7-fe2e78】

---

# 15. Syslog and journald

## Traditional syslog

Syslog is a logging protocol and logging model commonly associated with text files.

Implementations include:

- `rsyslog`

- `syslog-ng`

- Traditional `syslogd`

## journald

`systemd-journald` collects structured journal data from sources such as:

- Services

- Kernel

- Authentication components

- Applications

- Standard output and error of systemd services

The journal is queried with:

```bash

journalctl

```

journald can coexist with rsyslog, which can create traditional files and forward logs elsewhere. 【8-e4ffe7】【9-e498a0】

---

# 16. Check logging services

```bash

systemctl status systemd-journald --no-pager

```

Checks the journal service.

```bash

systemctl status rsyslog --no-pager

```

Checks the rsyslog service if installed.

Check the package:

```bash

rpm -q rsyslog

```

---

# 17. Log priority levels

| Number | Name      | Meaning                   |
| -----: | --------- | ------------------------- |
|      0 | `emerg`   | System is unusable        |
|      1 | `alert`   | Immediate action required |
|      2 | `crit`    | Critical condition        |
|      3 | `err`     | Error                     |
|      4 | `warning` | Warning                   |
|      5 | `notice`  | Normal but noteworthy     |
|      6 | `info`    | Informational             |
|      7 | `debug`   | Debug information         |

Lower numbers indicate more severe messages.

A selector such as `info` generally includes that level and more severe levels. 【8-e4ffe7】

---

# 18. Write logs using `logger`

```bash

logger -p local0.info "This is an informational message"

```

## What it does

- `logger` submits a message to the system logging system.

- `-p` sets facility and priority.

- `local0` is an application-defined facility.

- `info` is informational priority.

Write an error message:

```bash

logger -p local0.err "This is an error message"

```

Add a tag:

```bash

logger -t week7-practice -p local0.warning "Practice warning"

```

## What it does

`-t week7-practice` assigns a searchable tag.

Find it:

```bash

journalctl -t week7-practice --no-pager

```

---

# 19. Filter journal messages by priority

Show warnings and more severe messages:

```bash

sudo journalctl -p warning --no-pager

```

Numeric equivalent:

```bash

sudo journalctl -p 4 --no-pager

```

For one service:

```bash

sudo journalctl -u chronyd.service -p warning --no-pager

```

## What it does

Displays messages from priority 4 through priority 0:

```text

warning

err

crit

alert

emerg

```

---

# 20. Useful `journalctl` filters

Current boot:

```bash

sudo journalctl -b

```

Latest 20 entries:

```bash

sudo journalctl -n 20 --no-pager

```

One service:

```bash

sudo journalctl -u sshd.service

```

Follow new messages:

```bash

sudo journalctl -f

```

Stop following with:

```text

Ctrl+C

```

Journal filtering supports unit, severity, time, boot, and other metadata. 【7-fe2e78】【9-e498a0】

---

# 21. Log rotation with logrotate

Logrotate helps prevent text logs from growing indefinitely by:

- Rotating current logs

- Compressing old logs

- Retaining a configured number

- Removing sufficiently old rotations

- Optionally mailing rotated logs

Read its manual:

```bash

man logrotate

```

Inspect configuration:

```bash

less /etc/logrotate.conf

```

List application-specific rules:

```bash

ls -la /etc/logrotate.d

```

---

# 22. Test logrotate configuration safely

```bash

sudo logrotate --debug /etc/logrotate.conf

```

## What it does

Parses the configuration and explains what it would do without modifying logs or its state file.

Do not confuse it with:

```bash

sudo logrotate --force /etc/logrotate.conf

```

`--force` performs rotations even when logrotate would not normally consider them due.

---

# 23. Why services receive `SIGHUP` after rotation

A logging service may keep an open file descriptor pointing to its current log file.

After logrotate renames that file, the service may continue writing through the old descriptor.

A post-rotation command such as:

```bash

killall -HUP SERVICE_NAME

```

sends `SIGHUP` to matching processes.

Many daemons interpret `SIGHUP` as a request to:

- Reload configuration

- Close old log files

- Reopen log destinations

> [!warning]

> Signal behavior depends on the program.

>

> Check the service's documentation before sending `SIGHUP`.

>

> `killall` can affect multiple matching processes.

For systemd-managed services, a documented reload operation may be clearer:

```bash

sudo systemctl reload SERVICE.service

```

---

# 24. Inspect journald storage configuration

Read the manual:

```bash

man 5 journald.conf

```

Search the active configuration:

```bash

grep -R '^[[:space:]]*Storage=' \

/etc/systemd/journald.conf \

/etc/systemd/journald.conf.d 2>/dev/null

```

Storage values include:

```text

volatile

persistent

auto

none

```

Meanings:

- `volatile`: store under `/run/log/journal`

- `persistent`: prefer `/var/log/journal`

- `auto`: persistent if `/var/log/journal` exists, otherwise volatile

- `none`: discard storage while forwarding may still operate

These behaviors are defined by the journald configuration documentation. 【10-13f5d8】【11-123b23】

---

# 25. Check where journals exist

```bash

sudo ls -ld /var/log/journal /run/log/journal 2>/dev/null

```

## What it does

Checks whether persistent or runtime journal directories exist.

Display journal disk use:

```bash

journalctl --disk-usage

```

## What it does

Shows the current disk space used by journal files.

---

# 26. Configure persistent journal storage

Only do this if instructed.

Create a drop-in directory:

```bash

sudo mkdir -p /etc/systemd/journald.conf.d

```

Create a configuration file:

```bash

sudo vim /etc/systemd/journald.conf.d/storage.conf

```

Add:

```ini

[Journal]

Storage=persistent

```

Save, then restart journald:

```bash

sudo systemctl restart systemd-journald

```

`Storage=persistent` stores journal data under `/var/log/journal`, with runtime fallback where applicable. 【10-13f5d8】【9-e498a0】

---

# 27. Forward Secure Sealing

Forward Secure Sealing makes persistent journal history tamper-evident when sealing keys are configured.

Check the setting:

```bash

grep -R '^[[:space:]]*Seal=' \

/etc/systemd/journald.conf \

/etc/systemd/journald.conf.d 2>/dev/null

```

Generate keys only if instructed:

```bash

sudo journalctl --setup-keys

```

## What it does

Creates sealing material and prints a verification key.

Store the verification key somewhere off the VM.

Verify using that key:

```bash

sudo journalctl --verify --verify-key=VERIFICATION_KEY

```

## What it does

Checks sealed journal files for detectable alteration.

`Seal=yes` requires a sealing key and persistent journal files. The documentation describes FSS as protection against unnoticed alteration. 【12-dede62】【13-96799e】

FSS does not stop someone from deleting the logs, so remote forwarding remains important.

---

# 28. Inspect rsyslog configuration

Read the manual:

```bash

man 5 rsyslog.conf

```

View the main configuration:

```bash

less /etc/rsyslog.conf

```

List drop-ins:

```bash

ls -la /etc/rsyslog.d

```

Test configuration syntax:

```bash

sudo rsyslogd -N1

```

## What it does

Checks configuration without starting a second normal rsyslog daemon.

Correct syntax normally ends without a configuration error.

---

# 29. Rsyslog selectors

Traditional rules have this form:

```text

facility.priority    destination

```

Examples:

```text

local0.info    /var/log/local0.log

authpriv.*     /var/log/secure

*.emerg        :omusrmsg:*

```

Meanings:

- `local0.info`: informational and more severe local0 messages

- `authpriv.*`: all authentication-private messages

- `*.emerg`: emergency messages from every facility

Rsyslog selectors combine a facility and priority, then route matching messages to a destination. 【8-e4ffe7】【14-e95f56】

---

# 30. Conditional rule by message content

A modern rsyslog example:

```text

if ($msg contains "FAILED") then {

    action(type="omfile" file="/var/log/failed-events.log")

}

```

## What it does

Writes messages containing `FAILED` into a selected file.

Place custom rules in an authorized file under:

```text

/etc/rsyslog.d/

```

After editing:

```bash

sudo rsyslogd -N1

sudo systemctl restart rsyslog

```

---

# 31. Forward logs to another server

Legacy UDP syntax:

```text

*.* @server.example:514

```

Legacy TCP syntax:

```text

*.* @@server.example:601

```

Meaning:

- `@` forwards with UDP.

- `@@` forwards with TCP.

- `*.*` selects every facility and priority.

The course practice uses TCP port 601, so its legacy form is:

```text

*.* @@SERVER_ADDRESS:601

```

Replace `SERVER_ADDRESS` with the real destination.

> [!warning]

> Do not send logs to an arbitrary server.

>

> Configure forwarding only to a course-provided or authorized collector.

Modern rsyslog configuration can use an `omfwd` action with an explicit target, port, and protocol. 【15-351323】【14-e95f56】

---

# 32. Journald rate limiting

Read current configured values:

```bash

grep -R -E '^[[:space:]]*RateLimit(IntervalSec|Burst)=' \

/etc/systemd/journald.conf \

/etc/systemd/journald.conf.d 2>/dev/null

```

A drop-in could contain:

```ini

[Journal]

RateLimitIntervalSec=30s

RateLimitBurst=1000

```

Meaning:

- `RateLimitIntervalSec=30s`: use a 30-second window.

- `RateLimitBurst=1000`: allow up to 1000 messages from a service during that window before further messages are suppressed.

Journald applies rate limiting per service and reports dropped messages after the limit is exceeded. 【10-13f5d8】【12-dede62】

After an authorized change:

```bash

sudo systemctl restart systemd-journald

```

---

# 33. Compact practice sequence

```bash

# Time synchronization

systemctl status chronyd --no-pager

systemctl is-active chronyd

systemctl is-enabled chronyd

chronyc tracking

chronyc sources -v

chronyc sourcestats -v

timedatectl status

# Write and inspect logs

logger -t week7-practice -p local0.info "Informational test"

logger -t week7-practice -p local0.err "Error test"

journalctl -t week7-practice --no-pager

sudo journalctl -p warning -n 20 --no-pager

# Inspect log management

less /etc/logrotate.conf

sudo logrotate --debug /etc/logrotate.conf

# Inspect journal storage

man 5 journald.conf

journalctl --disk-usage

sudo ls -ld /var/log/journal /run/log/journal 2>/dev/null

# Inspect rsyslog

systemctl status rsyslog --no-pager

less /etc/rsyslog.conf

ls -la /etc/rsyslog.d

sudo rsyslogd -N1

```

---

# 34. Final checklist

## NTP

- [ ] I understand why accurate time matters.

- [ ] I understand NTP clients, servers, and stratum.

- [ ] I can check whether `chronyd` is active and enabled.

- [ ] I can use `chronyc tracking`.

- [ ] I can use `chronyc sources -v`.

- [ ] I can use `chronyc sourcestats -v`.

- [ ] I can inspect system time with `timedatectl`.

## Logging

- [ ] I understand why operating systems need logs.

- [ ] I understand the basic difference between journald and syslog.

- [ ] I know the eight priority levels.

- [ ] I can write a message with `logger`.

- [ ] I can filter messages with `journalctl -p`.

- [ ] I understand what logrotate does.

- [ ] I understand why a daemon may receive `SIGHUP` after rotation.

- [ ] I understand volatile and persistent journal storage.

- [ ] I understand the purpose and limitation of FSS.

- [ ] I understand rsyslog selectors and forwarding.

- [ ] I understand journald rate limiting.