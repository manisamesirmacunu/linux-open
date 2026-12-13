## SSH Basics

### Q: How do you specify a username and host when connecting with SSH?

**A:**

```bash

ssh user@host

```

Example:

```bash

ssh hulya@192.168.1.10

```

---

### Q: How do you run a command on a remote machine without logging in interactively?

**A:**

```bash

ssh user@host 'whoami'

```

Example:

```bash

ssh student@server 'uptime'

```

---

### Q: How do you get detailed troubleshooting information from SSH?

**A:**

```bash

ssh -v user@host

ssh -vv user@host

ssh -vvv user@host

```

Show final configuration:

```bash

ssh -G user@host

```

**Memory trick:** `v = verbose = talk more`

---

### Q: How do you start the SSH agent?

**A:**

```bash

eval "$(ssh-agent -s)"

```

---

### Q: How do you add a key to the SSH agent?

**A:**

```bash

ssh-add ~/.ssh/id_ed25519

```

---

### Q: How do you see which keys are loaded?

**A:**

```bash

ssh-add -l

```

---

### Q: How do you remove a key from the SSH agent?

**A:**

```bash

ssh-add -d ~/.ssh/id_ed25519

```

Remove all keys:

```bash

ssh-add -D

```

---

### Q: What is a jump host?

**A:** A middle machine used to reach another machine.

```bash

ssh -J jumpserver targetserver

```

**Memory trick:** Jump → intermediate hop → destination.

### Q: How do you generate a new SSH key pair?

**A:**

```bash

ssh-keygen -t ed25519

```

Recommended:

```bash

ssh-keygen -t ed25519 -C "your@email.com"

```

---

### Q: How do you copy your public key to a server?

**A:**

```bash

ssh-copy-id user@host

```

Used for passwordless SSH login.

---

# SSH Client Configuration

### Q: Which manual page describes SSH client configuration?

**A:**

```bash

man ssh_config

```

---

### Q: What are the main SSH client configuration files?

**A:**

Per-user:

```bash

~/.ssh/config

```

System-wide:

```bash

/etc/ssh/ssh_config

```

---

### Q: Why use an SSH config file?

**A:** So you don't have to remember long SSH commands.

Example:

```text

Host webserver

    HostName 192.168.1.100

    User student

```

Then connect with:

```bash

ssh webserver

```

---

### Q: How do you create a host shortcut?

**A:**

In `~/.ssh/config`:

```text

Host myvm

    HostName 192.168.42.100

    User student

```

Then:

```bash

ssh myvm

```

---

# Important SSH Client Options

### Q: What does StrictHostKeyChecking do?

**A:** Controls whether SSH trusts unknown hosts automatically.

Example:

```text

StrictHostKeyChecking yes

```

**Memory trick:** Be strict before trusting.

---

### Q: What does HashKnownHosts do?

**A:** Hashes hostnames stored in:

```bash

~/.ssh/known_hosts

```

Improves privacy by hiding hostnames.

Example:

```text

HashKnownHosts yes

```

---

### Q: Why can HashKnownHosts be annoying?

**A:** Hostnames become unreadable and harder to edit manually.

Instead of:

```text

server.example.com

```

you get:

```text

|1|asd...

```

Removing entries usually requires:

```bash

ssh-keygen -R hostname

```

---

# SSH Server Hardening

### Q: Should you change the SSH port?

**A:** On production systems it may reduce automated scans.

For course VMs:

```text

Keep port 22.

```

---

### Q: Should SSH allow empty passwords?

**A:** No.

```text

PermitEmptyPasswords no

```

---

### Q: Should root be allowed to log in directly?

**A:** No.

```text

PermitRootLogin no

```

Log in as a normal user and use:

```bash

sudo

```

---

### Q: How do you allow only specific users to log in?

**A:**

```text

AllowUsers student rocky

```

Only listed users may log in.

---

### Q: How do you allow only members of specific groups to log in?

**A:**

```text

AllowGroups sshusers

```

Verify groups:

```bash

groups student

groups rocky

```

---

### Q: What does `/sbin/nologin` do?

**A:** Prevents a specific account from logging in.

Example account shell:

```text

/sbin/nologin

```

Check with:

```bash

grep username /etc/passwd

```

---

### Q: What does `/etc/nologin` do?

**A:** Prevents almost all users from logging into the entire system.

**Exam favorite:**

| Setting         | Effect        |
| --------------- | ------------- |
| `/sbin/nologin` | One account   |
| `/etc/nologin`  | Entire system |

---

### Q: Which SSH protocol version should be used?

**A:** SSH Protocol 2.

Modern SSH already uses version 2 by default.

---

### Q: How can SSH disconnect inactive users automatically?

**A:**

```text

ClientAliveInterval 300

ClientAliveCountMax 2

```

---

### Q: Does ListenAddress restrict which clients may connect?

**A:** No.

It only specifies which address the SSH server listens on.

---

### Q: Why is `192.168.42.0` a bad ListenAddress?

**A:** It is a network address, not a host address.

SSH may fail to start if configured incorrectly.

---

# Additional SSH Security

### Q: What is SSH 2FA?

**A:** Two-factor authentication for SSH.

Requires:

1. Password or key

2. Second authentication factor (e.g. authenticator app)

---

### Q: What is Fail2Ban?

**A:** Automatically blocks IP addresses that repeatedly fail authentication.

**Memory trick:** Fail login → Ban IP.

---

# Archives and File Transfer

### Q: Why should you compress files before transferring them?

**A:** To save:

- Time

- Bandwidth

- Storage space

Especially useful when transferring many files.

---

### Q: How do you create a compressed tar archive?

**A:**

```bash

tar -czf archive.tar.gz folder/

```

Meaning:

- `c` = create

- `z` = gzip

- `f` = file

**Memory trick:** Create Ze File

---

### Q: How do you extract a compressed tar archive?

**A:**

```bash

tar -xzf archive.tar.gz

```

Meaning:

- `x` = extract

- `z` = gzip

- `f` = file

**Memory trick:** eXtract Ze File

---

### Q: What is a `.tar` file?

**A:** A bundle of files.

A `.tar` archive does not normally compress data.

---

### Q: Which common compression tools are available on Linux?

**A:**

- gzip

- bzip2

- xz

---

### Q: What is a zip bomb?

**A:** A malicious archive that expands into an enormous amount of data when extracted.

Risks:

- Disk exhaustion

- Slow system

- Crashes

---

# Filesystem Concepts

### Q: What is an inode?

**A:** Metadata about a file, including:

- Owner

- Permissions

- Timestamps

- Disk location

It does **not** store the filename.

---

### Q: What is a hard link?

**A:** A second filename pointing to the same inode.

Create:

```bash

ln file hardlink

```

---

### Q: What is a symbolic link?

**A:** A shortcut pointing to another file path.

Create:

```bash

ln -s target shortcut

```

**Memory trick:** Symbolic link = Linux shortcut.

---

# rsync

### Q: What is rsync used for?

**A:** Efficient file synchronization and copying.

Example:

```bash

rsync -av source/ destination/

```

---

# Exam Cheat Sheet

```bash

ssh user@host

ssh user@host 'command'

ssh -vvv user@host

ssh-keygen -t ed25519

ssh-copy-id user@host

ssh -A user@host

ssh -J jumphost target

tar -czf backup.tar.gz folder/

tar -xzf backup.tar.gz

rsync -av src/ dst/

```

Secure SSH configuration:

```text

PermitRootLogin no

PermitEmptyPasswords no

AllowUsers student rocky

AllowGroups sshusers

```

### Most Important Things to Memorize

- `user@host`

- `ssh -vvv`

- `ssh-keygen`

- `ssh-copy-id`

- `ssh -A`

- `ssh -J`

- `tar -czf`

- `tar -xzf`

- rsync trailing slash behavior

- `PermitRootLogin no`

- `AllowUsers`

- `AllowGroups`

- `/sbin/nologin` vs `/etc/nologin`