- Explain the difference between `~/.ssh/config` and `/etc/ssh/ssh_config`

Both are **SSH client configuration files**, but they apply at different scopes.

### `/etc/ssh/ssh_config`

System-wide configuration.

- Applies to all users on the machine.
- Managed by administrators.
- Provides default SSH client settings.

Example:

```
Host *
ServerAliveInterval 60
```

affects every user.

### `~/.ssh/config`

User-specific configuration.

- Applies only to one user.
- Overrides system defaults when there is a conflict.
- Used for personal SSH settings.

Example:

```
Host server
	HostName 192.168.1.50
	User alice
```

Now:

```
ssh server
```

works as a shortcut.

- `/etc/ssh/ssh_config` = system-wide client settings.
- `~/.ssh/config` = per-user client settings that can override the system configuration.

- What is the purpose of `ssh-agent`, and what does agent forwarding allow a remote host to do?

### `ssh-agent`

`ssh-agent` stores decrypted private keys in memory.

Without it, you may get asked for your key passphrase every time.

With `ssh-agent`:

- Enter passphrase once.
- Agent remembers the key.
- Future SSH connections use the cached key.

### Agent forwarding

Allows a remote server to use your local agent for authentication to another machine.

Example:

```
Laptop → Server A → Server B
```

With agent forwarding enabled:

```
ssh -A serverA
```
- the **`-A`** flag enables **SSH agent forwarding**, which allows `serverA` to temporarily use your local machine's SSH keys so you can jump from `serverA` to a second server (`serverB`) without copying your private keys onto `serverA`.

Server A can authenticate to Server B using your local SSH agent.

The private key itself is **not copied** to Server A.

However, Server A can request the agent to perform authentication operations, which is why agent forwarding should only be used with trusted hosts.

- What problem does `ProxyJump` solve?

`ProxyJump` allows you to reach a machine that is not directly accessible.

Example:

```
Laptop
↓
Bastion server
↓
Internal server
```

Without `ProxyJump`, you would often:

```
ssh bastion
ssh internal-server
```

With `ProxyJump`:

```
ssh -J bastion internal-server
```

SSH automatically goes through the jump host.

It provides secure access to machines located behind firewalls or inside private networks.

- What is the difference between a user's public key, private key, and a server's host key?
### Private key

Stored on the user's machine.

Example:

```
~/.ssh/id_ed25519
```

Used to prove your identity.

Must be kept secret.

### Public key

Example:

```
~/.ssh/id_ed25519.pub
```

Copied to servers.

The server uses it to verify that you possess the matching private key.

Can be shared freely.

### Host key

Belongs to the server, not the user.

Examples:

```
/etc/ssh/ssh_host_ed25519_key
```

Used by the server to prove:

> "I really am server.example.com."

Host keys authenticate servers; user keys authenticate users.

- User private key → proves who YOU are
- User public key → installed on server
- Host key → proves who the SERVER is

- What is the purpose of `known_hosts`, and when is a changed host-key warning expected?

### Purpose of `known_hosts`

File:

```
~/.ssh/known_hosts
```

Stores host keys of servers you've connected to before.

When you reconnect, SSH checks whether it's still the same server or not.

This protects against man-in-the-middle attacks.
### When is a changed host-key warning expected?

Sometimes the warning is legitimate.

Examples:

- server reinstalled
- operating system reinstalled
- SSH host keys regenerated
- server replaced with new hardware
- administrator intentionally changed host keys

In these cases a changed key may be expected.

If no change was expected, treat the warning seriously because it could indicate an attack or misconfiguration.

- What does local SSH port forwarding provide?

Local port forwarding creates a local port that securely tunnels traffic through SSH to a remote service.

Example:

```
ssh -L 8080:localhost:80 server
```
- the **`-L`** flag sets up **local port forwarding** (an encrypted SSH tunnel), allowing you to access a service running on port `80` of the remote server by connecting to port `8080` on your own local computer.

Now:

```
localhost:8080
```

on your computer forwards traffic to:

```
server:80
```

through the encrypted SSH connection.

Commonly used for accessing internal services securely:

- Web server
- Database
- Admin interface

without exposing them directly to the network.

Think:

```
Local port → SSH tunnel → Remote service
```

- Why should compatibility options for obsolete (outdated, no longer in use) host-key or key-exchange algorithms be scoped to one host rather than configured globally?

Suppose one old server only supports weak algorithms.

You might configure:

```
Host oldserver
	HostKeyAlgorithms +ssh-rsa
```

### Why only for that host?

Because weak algorithms are less secure.

If configured globally:

```
Host *
```

or in global SSH settings, every SSH connection could use weaker security than necessary.

Limit the compatibility setting to only the legacy server that requires it.

This follows the principle of least privilege:

- Use weaker security only where absolutely necessary.

Compatibility options for obsolete algorithms should be configured per-host so that only the legacy server uses the weaker algorithm. Configuring them globally unnecessarily reduces security for all SSH connections.
- This statement means that if you must connect to an **old server** that only supports outdated, weaker encryption methods, you should enable those weak settings **only for that one specific server** in your `~/.ssh/config` file rather than turning them on for every server you connect to.

- Briefly comment the contents of an `~/.ssh/config` file.

```
# Normal jump host using modern SSH defaults.
Host router-gateway
    HostName gateway.example.org
    User admin
    IdentityFile ~/.ssh/router_admin

# Compatibility exception for one legacy router.
Host old-router
    HostName 192.0.2.10
    User admin
    Port 22
    ProxyJump router-gateway
    IdentityFile ~/.ssh/router_admin
    HostKeyAlgorithms +ssh-rsa
    KexAlgorithms +diffie-hellman-group14-sha256
```

### `Host router-gateway`

Creates a shortcut called:

```
ssh router-gateway
```

instead of typing the full hostname every time.

### `HostName gateway.example.org`

Actual server address to connect to.

### `User admin`

SSH will log in as:

```
admin
```

unless another username is specified.

### `IdentityFile ~/.ssh/router_admin`

Use this specific private key when authenticating.

```
# Compatibility exception for one legacy router.
Host old-router
```

Creates another shortcut:

```
ssh old-router
```

```
HostName 192.0.2.10
```

IP address of the old router.

```
User admin
```

Log in as admin.

```
Port 22
```

Use SSH port 22.

```
ProxyJump router-gateway
```

Connect through the jump host first.

Connection path:

```
Your PC
↓
router-gateway
↓
old-router
```

Useful when the router is not directly reachable.

```
IdentityFile ~/.ssh/router_admin
```

Use the specified key for authentication.

```
HostKeyAlgorithms +ssh-rsa
```

Temporarily enable the older RSA host-key algorithm for this host only.

Modern SSH clients often disable it by default.

```
KexAlgorithms +diffie-hellman-group14-sha256
```

Enable an older key-exchange method needed by the legacy router.

The important thing is that these weaker compatibility settings apply **only to `old-router`**, not every SSH connection.

- Explain the practical difference between `AllowUsers`/`AllowGroups`, and `/etc/nologin`.

### `AllowUsers`

Example:

```
AllowUsers alice bob
```

Only those users may log in via SSH.

Everyone else is denied.

### `AllowGroups`

Example:

```
AllowGroups admins
```

Only members of the specified group may log in.

### `/etc/nologin`

Works differently.

If the file exists:

```
/etc/nologin
```

almost all normal users are prevented from logging in regardless of their username or group.

Typically used during:

- maintenance
- shutdown preparation
- emergency situations

Root is usually still allowed access.

- `AllowUsers` / `AllowGroups` decide **which accounts may use SSH**.
- `/etc/nologin` temporarily blocks **nearly all user logins system-wide**.

- Why is disabling direct root login useful even when administrators can use `sudo`?

Even if admins can become root using `sudo`, disabling direct root SSH login provides several benefits:

### Better accountability

Logs show:

```
alice used sudo
```

instead of:

```
root logged in
```

You know exactly who performed an action.

### Reduced attack surface

Attackers already know the username:

```
root
```

They only need to guess the password or key.

With root login disabled they must first compromise a valid user account.

### Safer administration

Admins spend most of their time as normal users and use root privileges only when needed. This reduces accidents.

Disabling direct root login improves security and auditing because administrators must log in using individual accounts and then use `sudo`.

- What is the difference between a tar archive and a gzip-compressed tar archive?

### Tar archive

```
tar -cf backup.tar files/
```

`tar` only bundles files together.

Think:

```
Many files → One file
```

No compression occurs.

### Gzip-compressed tar archive

```
tar -czf backup.tar.gz files/
```

Files are bundled and then compressed.

Think:

```
Many files → One file → Smaller file
```

- `.tar` = archive only.
- `.tar.gz` = archive plus gzip compression.

- Why can archiving many files before transferring them improve performance even without compression?

Imagine:

```
100,000 small files
```

Each file requires:

- opening
- reading metadata
- creating network requests

This overhead is expensive.

If you first create `backup.tar`, then only one large file must be transferred.

Benefits:

- less filesystem overhead
- fewer network operations
- often faster transfer

Even if no compression is used.

- What is the difference between copying and moving a file within one filesystem? What changes when the destination is on another filesystem?

### Within the same filesystem

#### Copy (`cp`)

```
cp file1 file2
```

The system creates a **new file** and copies the file's contents into it.

Result:

- Two separate files exist.
- Data is duplicated.
- Takes time proportional to file size.

#### Move (`mv`)

```
mv file1 dir/
```

If source and destination are on the **same filesystem**, Linux usually does **not copy the data**.

Instead, it simply updates the directory entries to point to the existing inode.

Result:

- Very fast.
- File contents stay where they are on disk.
- Only the filename/path changes.

Think:

```
cp = duplicate the book
mv = move the book's label to a different shelf
```

### Across different filesystems

Example:

```
mv file1 /mnt/usb/
```

where `/mnt/usb` is a different filesystem.

Now the original inode cannot simply be reused because inodes belong to a specific filesystem.

Therefore `mv` must:

1. Copy the file to the destination filesystem.
2. Verify the copy succeeded.
3. Delete the original file.

So across filesystems:

```
mv ≈ copy + delete
```

and becomes much slower for large files.

- **Copy (`cp`)** always creates a new file and duplicates the data.
- **Move (`mv`)** within the same filesystem only changes directory entries and is usually very fast.
- When moving to a different filesystem, `mv` must copy the file to the new filesystem and then remove the original, effectively performing a copy followed by a delete.


- Compare how ordinary `cp` and `cp -a` handle symbolic links and hard-link relationships.

### Ordinary `cp`

Copies file contents.

May not preserve all metadata and relationships.

Hard-link relationships are usually lost.

Example:

```
fileA ─┐
├ same inode
fileB ─┘
```

After normal copy:

```
copyA
copyB
```

become separate files.

### `cp -a`

Archive mode.

Preserves:

- permissions
- ownership
- timestamps
- symbolic links
- hard-link relationships

A symbolic link remains a symbolic link instead of becoming a copy of the target.

`cp -a` preserves filesystem metadata and link relationships; ordinary `cp` generally creates independent copies.

- What does the trailing slash on a source directory change in `rsync`?

### Without slash

```
rsync -av dir destination/
```
Copies the directory itself. This copies the entire `dir` folder and all of its contents into `destination/`, while preserving all file permissions, timestamps, and ownerships, and printing a list of every file transferred.

Unlike a standard `cp` command, `rsync` checks file sizes and modification times first so it only transfers new or changed files.

- **`rsync` (Remote Sync):** A fast file-transfer and synchronization utility used for local backups or syncing files across servers over SSH.
- **`-a` (Archive Mode):** A shortcut flag (equivalent to `-rlptgoD`) that copies subdirectories recursively and preserves almost everything about the original files—including permissions, modification timestamps, symbolic links, group, and owner.
- **`-v` (Verbose):** Displays the exact names of the files being copied to your screen as the transfer runs.
- **`dir` vs. `dir/` (Crucial Trailing Slash Rule):**
    - **Without a trailing slash (`dir`):** Copies the **`dir` folder itself** inside `destination/`, creating **`destination/dir/...`**.
    - **With a trailing slash (`dir/`):** Copies **only the contents** inside `dir` directly into `destination/` without creating a `dir` subfolder.

Result:

```
destination/
└── dir/
├── file1
└── file2
```

### With slash

```
rsync -av dir/ destination/
```

Copies only the contents.

Result:

```
destination/
├── file1
└── file2
```


```
dir = copy the directory
dir/ = copy what's inside the directory
```

- Why is enabling rsync compression usually unhelpful for files that are already compressed?

Examples:

```
.zip
.jpg
.png
.mp4
.gz
```

These formats are already compressed.

When rsync tries to compress them again:

```
compression → almost no size reduction
```

but CPU time is still spent attempting compression.

Possible result:
- same amount of data sent
- higher CPU usage
- slower transfer

Files that are already compressed typically cannot be compressed much further, so `rsync` compression wastes CPU time while providing little or no reduction in transferred data.