- Explain two needs for precise system time synchronization
### Log analysis and troubleshooting

Suppose three servers are involved in a web request:

```
Web server → Application server → Database server
```

If their clocks differ by even a few minutes, the logs may appear in the wrong order.

Example:

```
12:00:05 Database error
11:59:58 Web request received
12:00:01 Application forwarded request
```

This makes troubleshooting very difficult because events no longer form a correct timeline.
### Security and authentication

Many security systems depend on accurate time.

Examples:

- Kerberos authentication
- TLS certificates
- One-time passwords (OTP)
- Token expiration

If clocks differ too much, authentication can fail because one machine believes a ticket or certificate is already expired while another thinks it is still valid.

- What is the purpose of UTC in a multi-host environment?

Different computers may be in different countries and time zones.

If each machine stored its own local time:

```
Server A: 14:00 (Estonia)
Server B: 13:00 (Germany)
Server C: 07:00 (US East Coast)
```

Comparing logs becomes confusing.

Instead, systems commonly store time using **UTC (Coordinated Universal Time)**.

Example:

```
UTC = 12:00
```

Every machine agrees on the same reference time and can display local time for users if necessary.

Think of UTC as the **common language of time** between computers.

- What does the _stratum_ of an NTP time source represent?

Stratum indicates **how far a time source is from the original reference clock**. **stratum strictly counts how many servers the time signal has passed through** to reach you.

Example hierarchy:

```
GPS/atomic clock
↓
Stratum 1 server
↓
Stratum 2 server
↓
Stratum 3 server
```

Lower stratum generally means closer to the original source and usually more accurate.

Examples:

- Stratum 1 = directly connected to a reference clock
- Stratum 2 = synchronizes with stratum 1
- Stratum 3 = synchronizes with stratum 2

Think of it as the number of "hops" away from the authoritative clock.

- What roles do `chronyd` and `chronyc` play in a Linux time-synchronization setup?

### `chronyd`

The daemon (background service).

Its job is to:

- contact NTP servers
- calculate clock drift
- adjust the system clock
- keep the machine synchronized
### `chronyc`

The command-line client.

You use it to communicate with `chronyd`.

Example:

```
chronyc sources
```

shows where time information is coming from.

```
chronyc tracking
```

shows synchronization status.

chronyd = engine
chronyc = dashboard

- Why is log rotation necessary?

Logs continuously grow.

Without rotation:

```
10 MB
100 MB
1 GB
10 GB
...
```

Eventually they may fill the filesystem.

Problems:

- disk space runs out
- performance may degrade
- backups become larger
- logs become harder to manage

Log rotation typically:

1. Renames the old log
2. Creates a new empty log
3. Compresses older logs
4. Deletes very old logs

This keeps logging manageable while preserving history.

- What can happen if a log is rotated while its writer still has the old file open?

**Rotated** means deleted or renamed. If a log file is rotated (renamed or deleted) while the running application still holds the old file open, the application will keep writing new logs into the renamed or deleted file, leaving the newly created log file completely empty.

When a process opens a file, it keeps a file descriptor pointing to that file.

Suppose:

```
app.log
```

is rotated:

```
app.log -> app.log.1
```

new `app.log` created

If the application hasn't reopened its log file, it may continue writing to:

```
app.log.1
```

instead of the new log.

The app.log is empty because logging is still going into the old rotated file.

This is why many services must be:

- signaled
- restarted
- instructed to reopen logs

after rotation.

A filename in Linux is just a human-readable label inside a directory that points to an inode, which is the actual metadata structure storing the file's permissions, ownership, and physical disk block locations. When a program first opens `app.log`, the Linux kernel looks up the filename once, finds its inode number, and hands the program an open file descriptor tied directly to that specific inode. From that moment on, the running program completely ignores the directory and filename, so even if you rename `app.log` to `app.log.1`—or delete the filename altogether—the open file descriptor still points straight to the original inode and keeps writing data to those exact same disk blocks until the program closes the file.

- Explain the issue with the filesystem mounted on `/run` when it comes to logging.

`/run` is usually a **tmpfs** filesystem.

A tmpfs exists in RAM, not permanently on disk.
### What happens on reboot?

Everything inside:

```
/run
```

is removed.

Example:

```
/run/myapp/log.txt
```

may exist now but disappear after restarting the machine.

### Why is this a problem for logging?

Logs are usually kept for:

- troubleshooting
- security investigations
- auditing
- historical analysis

If logs are stored in `/run` and a reboot happens, then the logs would disappear.

So important logs can be lost.

`/run` is a temporary RAM-based filesystem that is cleared on boot. Logs written there are not persistent and will be lost after a reboot, making it unsuitable for long-term log storage.
