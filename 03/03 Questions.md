- What is the difference between a user's primary group and supplementary groups? Know how to inspect them.

Every user has **one primary group** and can belong to **multiple supplementary groups**.

- **Primary group**: the user's default group. Files the user creates normally get this group ownership.
- **Supplementary groups**: additional groups that grant extra permissions.

Example:

```
alice
```

- Primary group: `alice`
- Supplementary groups: `sudo`, `docker`, `developers`

The user gets permissions from **all** groups they belong to.

### How to inspect them

```
id alice
```

Shows UID, primary GID, and all groups.

```
groups alice
```

Shows group memberships only.

```
id
```

Shows information for the current user.

- What information is stored in `/etc/passwd`, `/etc/shadow`, and `/etc/group`? Why is password information kept separately?

### `/etc/passwd`

Stores basic user account information:

```
username:x:UID:GID:comment:home:shell
```

Example:

```
alice:x:1001:1001:Alice:/home/alice:/bin/bash
```

Contains:

- username
- user ID (UID)
- primary group ID (GID)
- home directory
- login shell

### `/etc/shadow`

Stores password-related information:

```
alice:$y$j9...:19900:0:99999:7:::
```

Contains:

- hashed password
- password aging settings
- password expiration information

### `/etc/group`

Stores group information:

```
sudo:x:27:alice,bob
```

Contains:

- group name
- GID
- supplementary group members

### Why separate password information?

`/etc/passwd` must be readable by normal users because many programs need user information.

If password hashes were stored there, everyone could read them and attempt offline password cracking.

Therefore:

- `/etc/passwd` = world-readable
- `/etc/shadow` = only root can read

This improves security.

- Why might a service need a user account even though no person logs in with it? What clue(s) would you inspect to distinguish a service account from a regular user’s account?

Services and daemons run as users too.

Examples:

```
www-data
mysql
postgres
nginx
```

A dedicated account lets the service:

- own files
- run with limited permissions
- be isolated from other services

### How to spot a service account?

Check:

```
cat /etc/passwd
```

Common clues:

- very low UID (often below 1000)
- no home directory or unusual home directory
- login shell such as:

```
/usr/sbin/nologin
```

or

```
/bin/false
```

These prevent interactive logins.

A normal user usually has:

```
/home/username
/bin/bash
```

- What is the difference between password expiration and account expiration?

### Password expiration

The account still exists, but the password is no longer valid.

The user must change their password before continuing.

Example:

```
Password expired.
Change password now.
```

### Account expiration

The entire account becomes disabled.

The user cannot log in even with the correct password.

Think:

- Password expiration → password is expired.
- Account expiration → account itself is expired.

- What do `whoami`, `who`, and `w` tell you? How do `last` and `lastb` differ from them?

### `whoami`

Output:

```
alice
```

It tells you **who you are right now**.

### `who`

Shows currently logged-in users.

Example:

```
alice pts/0
bob pts/1
```

### `w`

Like `who`, but includes activity.

Example:

```
USER TTY IDLE JCPU PCPU WHAT
alice pts/0 1:00 0.10 0.01 vim notes.txt
```

### `last`

Shows login history, and previous successful logins.

Answering:

> Who logged in before?

### `lastb`

Shows failed login attempts.

Answering:

> Who tried and failed to log in?

Unlike `who` and `w`, `last` and `lastb` show **historical information**, not the current state.

- What is the difference between `su alice` and `su - alice`?

### `su alice`

Changes user identity only.

You become Alice, but keep much of your current environment.

```
su alice
```

Things like:

- current directory
- environment variables

may remain from your old account.

### `su - alice`

Starts a full login session as Alice.

Loads Alice's environment:

- home directory
- PATH
- shell startup files

Think:

- `su alice` = switch user
- `su - alice` = log in as that user

- How does `sudo` differ from `su`?

### `su`

Becomes another user.

```
su -
```

Usually requires the **target user's password** (often root's password).

### `sudo`

Runs a specific command as another user.

```
sudo apt update
```

Usually requires **your own password**.

After the command finishes you remain yourself.

- `su` = become another user
- `sudo` = run one command as another user

- Why use `visudo` when editing sudo rules? What is the purpose of `/etc/sudoers.d/`?

### Why use `visudo`?

Never edit `/etc/sudoers` directly. Use `visudo` instead.

because it:

- locks the file against concurrent edits
- checks syntax before saving
- prevents broken sudo configurations

A bad sudoers file could lock administrators out.

### `/etc/sudoers.d/`

Directory containing additional sudo configuration files.

Instead of editing one large file like `/etc/sudoers`, you create smaller files:

```
/etc/sudoers.d/alice
/etc/sudoers.d/admins
```

This is cleaner and easier to manage.

- Does `NOPASSWD` in the sudoers configuration remove the need to authenticate when logging in over SSH?

No. `NOPASSWD` only affects **sudo**.

```
alice ALL=(ALL) NOPASSWD: /usr/bin/systemctl
```

means Alice can run:

```
sudo systemctl restart apache2
```

without entering a password.

SSH login authentication is completely separate.

You must still successfully authenticate via:

- password
- SSH key
- other configured method

before you can log in.

- Before removing a suspicious account, what evidence would you collect?

Possible evidence:

### Account details

```
id username
cat /etc/passwd
```

### Login history

```
last username
lastb
```

### Running processes

```
ps -u username
```
- **`ps` (Process Status):** This utility takes a snapshot of the programs currently running on your Linux system.
- **`-u` (User Filter):** This flag tells `ps` to select processes based on the effective user ID or username you provide next.
- **`username`:** The account name you want to inspect (for example, `ps -u operator1` or `ps -u root`).

### Scheduled tasks

```
crontab -u username -l
```
- **`crontab`:** The Linux utility used to view, create, edit, or delete scheduled recurring tasks.
- **`-u username`:** Specifies which user's crontab you want to inspect (for example, `crontab -u operator1 -l`). If you omit `-u`, it defaults to your own logged-in account.
- **`-l` (List):** Tells `crontab` to print the current schedule to your screen.

### Files owned by the user

```
find / -user username
```
- **`find`:** The Linux command-line utility for searching files and directories.
- **`/`:** The starting directory for the search. Using `/` tells `find` to scan the entire system from top to bottom.
- **`-user username`:** The search filter. It tells `find` to only match files or directories owned by `username` (for example, `find / -user operator1`).

### SSH access

```
ls -la ~/.ssh
```

### Relevant logs

```
journalctl
```
- When you run **`journalctl`** by itself, it displays the complete system log history stored in the `systemd` journal, starting with the oldest entries.

or authentication logs.

The goal is to understand:

- what the account did
- whether it was compromised
- what files or services depend on it

before deleting evidence.

- What does `userdel` remove, and what does `userdel -r` additionally remove? What would you verify separately about the user's group and files elsewhere on the system?

### `userdel`

```
userdel alice
```

Removes the account entry from system account databases.

The user can no longer log in.

However, the home directory and files usually remain.

### `userdel -r`

```
userdel -r alice
```

Removes:

- user account
- home directory
- mail spool

This is more thorough.

### What should be checked separately?

#### Group

If there is a dedicated group:

```
grep alice /etc/group
```

verify whether it should also be removed.

The group may remain after account deletion.

#### Files elsewhere

Users can own files outside their home directory.

Check:

```
find / -user alice
```

Examples:

```
/var/www/
/srv/
/opt/
/shared/
```

Deleting the account does not automatically remove all such files.

You should verify ownership and decide whether those files should be:

- deleted
- archived
- reassigned to another user

before considering the cleanup complete.