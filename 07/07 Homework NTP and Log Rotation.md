## 1. What the instructions want from us

Complete everything on the course VM.

### NTP

Configure `chronyd` so it uses:

```text

0.pool.ntp.org

```

Then ensure:

- `chronyd` is running

- `chronyd` starts automatically at boot

- The VM successfully synchronizes its clock

### Log rotation

Create:

```text

/etc/logrotate.d/firewalld

```

It must manage a firewalld log under:

```text

/var/log/firewalld/

```

The configuration must:

- Rotate daily

- Keep seven rotations

- Compress rotated logs

- Ignore a missing log

- Skip empty logs

- Email the just-rotated log to a nonempty address

- Pass a syntax check

Leave the configuration and log directory on the VM.

---

# 2. Check the current NTP setup

Run on the course VM:

```bash

systemctl status chronyd --no-pager

```

## What it does

Shows whether `chronyd` is loaded, running, and enabled.

Check the configuration file used by the service:

```bash

systemctl cat chronyd.service | grep -E 'ExecStart|EnvironmentFile'

```

Check common Chrony configuration locations:

```bash

ls -l /etc/chrony.conf /etc/chrony.d 2>/dev/null

```

On Rocky Linux, the main file is commonly:

```text

/etc/chrony.conf

```

---

# 3. Back up the Chrony configuration

```bash

sudo cp -a /etc/chrony.conf /etc/chrony.conf.before-week7

```

## What it does

Creates a backup while preserving metadata.

Do this before editing the damaged configuration.

---

# 4. Edit `/etc/chrony.conf`

Open it:

```bash

sudo vim /etc/chrony.conf

```

## What it does

Opens the Chrony configuration with administrative permission.

Find existing active `server` or `pool` lines and disable or replace the damaged source configuration.

Add this line:

```text

pool 0.pool.ntp.org iburst

```

## What the line means

- `pool` allows Chrony to resolve and use members of the named NTP pool.

- `0.pool.ntp.org` is the required pool.

- `iburst` allows faster initial sampling when the source becomes reachable.

Save and exit:

```text

Esc

:wq

Enter

```

Confirm the active source lines:

```bash

grep -E '^[[:space:]]*(server|pool)[[:space:]]' /etc/chrony.conf

```

The output must include:

```text

pool 0.pool.ntp.org iburst

```

---

# 5. Check the Chrony configuration

Run:

```bash

sudo chronyd -Q -f /etc/chrony.conf

```

## What it does

Starts a one-shot Chrony check using the selected configuration and reports clock information before exiting.

It does not replace the normally running service.

If the command reports a configuration error, correct the indicated line before continuing.

---

# 6. Enable and restart `chronyd`

```bash

sudo systemctl enable --now chronyd

```

## What it does

- `enable` configures the service to start at boot.

- `--now` also starts it immediately.

Because you changed its configuration, restart it:

```bash

sudo systemctl restart chronyd

```

## What it does

Stops and starts `chronyd` so it rereads `/etc/chrony.conf`.

Check:

```bash

systemctl is-active chronyd

systemctl is-enabled chronyd

```

Expected output:

```text

active

enabled

```

---

# 7. Check NTP sources and synchronization

Run:

```bash

chronyc sources -v

```

## What it does

Displays time sources and their selection status.

Look for a source marked:

```text

^*

```

The `*` indicates the currently selected synchronization source.

Check tracking:

```bash

chronyc tracking

```

## What it does

Displays the daemon's current synchronization and clock-tracking information.

`chronyc` is the command-line interface used to monitor `chronyd`; its monitoring commands include `sources`, `tracking`, and `waitsync`. 【1-9fe07f】【2-ae3913】

Wait for synchronization:

```bash

chronyc waitsync 60

```

## What it does

Waits for Chrony to report synchronization, checking multiple times.

Also check:

```bash

timedatectl

```

Look for:

```text

System clock synchronized: yes

NTP service: active

```

Synchronization can take some time if the VM was just started or the configuration was just repaired.

---

# 8. Troubleshoot Chrony if it does not synchronize

Check recent logs:

```bash

sudo journalctl -u chronyd -n 30 --no-pager

```

## What it does

Shows the most recent 30 messages from `chronyd`.

Check DNS resolution:

```bash

getent ahosts 0.pool.ntp.org

```

## What it does

Checks whether the pool hostname resolves to network addresses.

Do not continue until:

```bash

systemctl is-active chronyd

systemctl is-enabled chronyd

chronyc tracking

```

show a running, enabled, synchronized setup.

---

# 9. Determine the firewalld log filename

The assignment says the log must be stored under:

```text

/var/log/firewalld/

```

First check whether the homework initialization created a log:

```bash

sudo find /var/log/firewalld -maxdepth 1 -type f -print 2>/dev/null

```

## What it does

Searches directly inside `/var/log/firewalld` for existing regular files.

If a planted log exists, use its exact absolute path in the configuration.

If the directory or log does not exist yet, use this straightforward path:

```text

/var/log/firewalld/firewalld.log

```

---

# 10. Create the log directory

```bash

sudo mkdir -p /var/log/firewalld

```

## What it does

- Creates the required directory.

- `-p` prevents an error if it already exists.

Set standard root ownership:

```bash

sudo chown root:root /var/log/firewalld

```

Set directory permissions:

```bash

sudo chmod 755 /var/log/firewalld

```

Verify:

```bash

sudo ls -ld /var/log/firewalld

```

---

# 11. Create the logrotate configuration

Open:

```bash

sudo vim /etc/logrotate.d/firewalld

```

Add:

```text

/var/log/firewalld/firewalld.log {

    daily

    rotate 7

    compress

    missingok

    notifempty

    mail root@localhost

    mailfirst

}

```

Save and exit:

```text

Esc

:wq

Enter

```

## What each line does

```text

/var/log/firewalld/firewalld.log

```

Selects the firewalld log to manage.

```text

daily

```

Makes the log eligible for daily rotation.

```text

rotate 7

```

Retains seven rotated versions.

```text

compress

```

Compresses old rotated logs.

```text

missingok

```

Does not report an error if the log is missing.

```text

notifempty

```

Does not rotate an empty log.

```text

mail root@localhost

```

Provides a nonempty email recipient address.

```text

mailfirst

```

Mails the just-rotated log rather than the oldest log being removed.

Logrotate supports rotation, compression, and mailing, and can manage logs on a daily schedule. 【3-b3a0fe】【4-176f7f】

> [!important]

> If the initialization created a different filename under `/var/log/firewalld/`, replace `firewalld.log` with that exact filename.

>

> Do not create a second unrelated log path.

---

# 12. Set safe configuration permissions

```bash

sudo chown root:root /etc/logrotate.d/firewalld

sudo chmod 644 /etc/logrotate.d/firewalld

```

## What it does

- Makes `root` the owner and group.

- Allows everyone to read the configuration.

- Allows only the owner to modify it.

Verify:

```bash

sudo ls -l /etc/logrotate.d/firewalld

```

---

# 13. Validate the logrotate syntax safely

Run:

```bash

sudo logrotate --debug /etc/logrotate.d/firewalld

```

## What it does

Parses the configuration and displays what logrotate would do without changing logs or updating its state file. The logrotate manual explicitly states that debug mode makes no changes. 【3-b3a0fe】【5-cd2f87】

Check the exit status immediately:

```bash

echo "$?"

```

Expected:

```text

0

```

If an error is shown, edit the configuration and test again.

> [!warning]

> Do not use `--force` merely to test syntax.

>

> `--force` performs a rotation, while `--debug` does not modify logs. 【3-b3a0fe】【5-cd2f87】

---

# 14. Verify every required directive

Run:

```bash

sudo cat /etc/logrotate.d/firewalld

```

Check that it contains:

```text

daily

rotate 7

compress

missingok

notifempty

mail root@localhost

mailfirst

```

Check the directory:

```bash

sudo test -d /var/log/firewalld &&

echo "OK: log directory exists"

```

Check syntax again:

```bash

sudo logrotate --debug /etc/logrotate.d/firewalld >/dev/null

echo "logrotate exit status: $?"

```

Expected:

```text

logrotate exit status: 0

```

---

# 15. Final combined verification

Run:

```bash

printf '%s\n' '--- Chrony service ---'

systemctl is-active chronyd

systemctl is-enabled chronyd

printf '%s\n' '--- Chrony source ---'

grep -E '^[[:space:]]*(server|pool)[[:space:]]' /etc/chrony.conf

chronyc tracking

printf '%s\n' '--- Logrotate directory ---'

sudo ls -ld /var/log/firewalld

printf '%s\n' '--- Logrotate configuration ---'

sudo cat /etc/logrotate.d/firewalld

printf '%s\n' '--- Logrotate syntax ---'

sudo logrotate --debug /etc/logrotate.d/firewalld >/dev/null

echo "Exit status: $?"

```

Required results:

- `chronyd` is active.

- `chronyd` is enabled.

- `/etc/chrony.conf` includes `0.pool.ntp.org`.

- `chronyc tracking` indicates synchronization.

- `/var/log/firewalld` exists.

- `/etc/logrotate.d/firewalld` contains all required directives.

- Logrotate exits with status `0`.

---

# 16. Check automated feedback

Check the main location:

```bash

cat ~/ics0021/07/feedback.txt

```

If it does not exist, check:

```bash

cat ~/week7-feedback.txt

```

## What it does

Displays automated grading feedback.

Do not remove the required Chrony configuration, logrotate file, or log directory after checking.

---

# 17. Final checklist

## NTP

- [ ] `/etc/chrony.conf` contains `pool 0.pool.ntp.org iburst`.

- [ ] Damaged conflicting source lines were removed or commented out.

- [ ] `chronyd` is active.

- [ ] `chronyd` is enabled.

- [ ] `chronyc sources -v` shows a usable selected source.

- [ ] `chronyc tracking` shows synchronization.

- [ ] `timedatectl` reports the clock synchronized.

## Log rotation

- [ ] `/var/log/firewalld/` exists.

- [ ] `/etc/logrotate.d/firewalld` exists.

- [ ] The configuration points to a log under `/var/log/firewalld/`.

- [ ] It contains `daily`.

- [ ] It contains `rotate 7`.

- [ ] It contains `compress`.

- [ ] It contains `missingok`.

- [ ] It contains `notifempty`.

- [ ] It contains a nonempty `mail` address.

- [ ] It contains `mailfirst`.

- [ ] `logrotate --debug` reports no syntax error.

- [ ] The configuration and directory remain on the VM.