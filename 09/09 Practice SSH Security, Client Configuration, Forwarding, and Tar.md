## 1. What the instructions want from us

Complete these tasks:

1. Apply the **SSH hardening settings provided during the lecture**.

2. Do **not** change:

   - The SSH port

   - `ListenAddress`

3. Keep your current SSH connection open while testing the new configuration.

4. Copy the SSH server configuration and its `.d` drop-ins into `~/ics0021/09/`.

5. Do **not** copy any private SSH keys.

6. Create an SSH client host entry containing:

   - Username

   - Identity file

   - Preferred authentication

   - Host-key algorithm

   - Jump host

   - Port

7. Save that client entry as `09/config` or `09/ssh_config`.

8. Explore SSH local, remote, and dynamic forwarding.

9. Understand why a tar archive should not be placed inside the directory being archived.

10. Commit and push the configuration files to GitLab.

> [!danger]

> Keep your current SSH connection open until a second connection successfully logs in.

>

> Do not invent hardening settings that were not given in the lecture.

---

# 2. Prepare the repository directory

## Run on the course VM

```bash

mkdir -p ~/ics0021/09

cd ~/ics0021/09

```

## What it does

Creates the Week 9 directory and moves into it.

Check Git:

```bash

git status

```

---

# 3. Inspect the current SSH server configuration

```bash

sudo sshd -T | less

```

## What it does

Shows the effective SSH server configuration, including settings loaded from drop-in files.

Press `q` to exit.

Show important settings:

```bash

sudo sshd -T |

grep -Ei '^(port|listenaddress|permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|maxauthtries|x11forwarding)[[:space:]]'

```

OpenSSH generally uses the first obtained value for a keyword, so file and drop-in order can matter. 【1-ad25d1】【2-cee60c】

---

# 4. Inspect configuration files and drop-ins

```bash

sudo grep -Ev '^[[:space:]]*(#|$)' /etc/ssh/sshd_config

```

## What it does

Displays active lines from the main server configuration.

List drop-ins:

```bash

sudo find /etc/ssh/sshd_config.d \

-maxdepth 1 -type f -name '*.conf' -print

```

Display their active lines:

```bash

sudo grep -HnEv '^[[:space:]]*(#|$)' \

/etc/ssh/sshd_config.d/*.conf 2>/dev/null

```

---

# 5. Back up configuration outside Git

```bash

sudo mkdir -p /root/week9-ssh-backup

sudo cp -a /etc/ssh/sshd_config /root/week9-ssh-backup/

sudo cp -a /etc/ssh/sshd_config.d /root/week9-ssh-backup/

```

## What it does

Creates an administrator-only backup of the SSH configuration and drop-ins.

Do **not** back up these into Git:

```text

/etc/ssh/ssh_host_ed25519_key

/etc/ssh/ssh_host_rsa_key

/etc/ssh/ssh_host_ecdsa_key

```

Files matching `ssh_host_*_key` without `.pub` are private host keys.

---

# 6. Confirm key authentication works first

## Run on your personal computer in a second terminal

```bash

ssh -i ~/.ssh/YOUR_PRIVATE_KEY UNI_ID@COURSE_VM

```

Replace:

- `YOUR_PRIVATE_KEY` with your key filename

- `UNI_ID` with your university ID

- `COURSE_VM` with the VM address

Do not disable passwords until public-key authentication works.

Do not close your original connection.

---

# 7. Apply the lecture's hardening settings

## Run on the course VM

Create a drop-in:

```bash

sudo vim /etc/ssh/sshd_config.d/10-week9-hardening.conf

```

Enter the **exact hardening directives from the lecture**.

Do not add either of these:

```conf

Port

ListenAddress

```

Save with:

```text

Esc

:wq

Enter

```

> [!important]

> If the lecture instructed you to disable password authentication, first confirm that your key login works.

---

# 8. Validate before reloading

```bash

sudo sshd -t

```

## What it does

Checks the SSH server configuration for syntax errors.

Expected result:

```text

No output

```

If an error appears, fix it before continuing.

Check the effective settings again:

```bash

sudo sshd -T |

grep -Ei '^(port|listenaddress|permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|maxauthtries|x11forwarding)[[:space:]]'

```

Confirm that:

- The hardening settings are effective.

- The port remains unchanged.

- `ListenAddress` remains unchanged.

---

# 9. Reload SSH safely

```bash

sudo systemctl reload sshd.service

```

## What it does

Makes `sshd` reread its validated configuration without closing existing connections.

Check status:

```bash

systemctl status sshd.service --no-pager

```

Check recent logs:

```bash

sudo journalctl -u sshd.service -n 20 --no-pager

```

---

# 10. Test a new login before closing the old one

## Run on your personal computer in a new terminal

```bash

ssh -i ~/.ssh/YOUR_PRIVATE_KEY UNI_ID@COURSE_VM

```

After connecting:

```bash

whoami

```

If this succeeds, the changes did not lock you out.

If it fails, use the original connection to restore the backup before logging out.

---

# 11. Copy server configuration into the repository

## Run on the course VM

```bash

mkdir -p ~/ics0021/09/sshd_config.d

```

Copy the main configuration:

```bash

sudo cp /etc/ssh/sshd_config ~/ics0021/09/sshd_config

```

Copy the drop-ins:

```bash

sudo cp /etc/ssh/sshd_config.d/*.conf \

~/ics0021/09/sshd_config.d/ 2>/dev/null

```

Give your account ownership of the copies:

```bash

sudo chown -R "$USER":"$(id -gn)" \

~/ics0021/09/sshd_config \

~/ics0021/09/sshd_config.d

```

These are copies for Git. The active configuration remains under `/etc/ssh/`.

---

# 12. Verify that no private keys were copied

```bash

find ~/ics0021/09 -type f -name 'ssh_host_*_key' -print

```

Expected result:

```text

No output

```

Search for private-key headers:

```bash

grep -R -l 'BEGIN.*PRIVATE KEY' ~/ics0021/09 2>/dev/n*ll

```

Expected result:

```text

*o output

```

If either command fi*ds something, remove that private *ey from the repository immediately*

---

# 13. Create your SSH clien* configuration

## Run on your per*onal computer

Open:

```bash

vim */.ssh/config

```

Add:

```sshconf*g

Host course-vm

    HostName COUR*E_VM_ADDRESS

    User UNI_ID

    P*rt 22

    IdentityFile ~/.ssh/YOUR*PRIVATE_KEY

    PreferredAuthentic*tions publickey

    HostKeyAlgorit*ms ssh-ed25519

    ProxyJump JUMP_*OST

*``

Replace every placeholder with*real values*

## What the settings do

-*`Host`: creates*a short alias*

- `HostName`: gives*the real destination.

- `User`:*selects*the remote account*

- `Port`: selects the SSH*port.

- `IdentityFile`: selects*your private key on*your computer.

- `PreferredAuthent*cations*: prefers*public-key authentication.

- `Host*ey*lgorithms`: selects*acceptable server host-key algorit*ms.

- `*roxyJump`: connects through the*jump host.

>*[!warning]

> The configuration may*reference the private key's*path.*Never copy the private key itself.*

---

* 14. Check supported algorithms

*``bash

ssh -Q key

*``

## What it does

Lists*supported key types.

List availab*e*query categories:

```bash

ssh -* help

```

Show every category*

```bash

for F in $(*sh -Q help)

do

   *printf '=== %s ===\n* "$F"

    ssh -Q*"$F"

    echo

done

*``

Check key-ex*hange algorithms directly:

```bas*

ssh*-Q kex

```

---

* 15. Validate*the client host*entry

```bash

ssh -G*course-vm |

*rep -E '^(hostname|user*port|identityfile|preferredauth*ntications|hostkeyalgorithms|*roxyjump) '

```

## What*it does

- `ssh -G* prints*the effective client*configuration without connecting.

* `*rep` shows the important values.

*est*it*

```bash

ssh course-vm*```

---

# 16.*Copy the client entry*into the repository

##*Run on the course VM

Create:

*``bash

vim ~/ics0021*09/ssh_config

```

*aste only the completed host entry*

```*shconfig

Host course-vm

*   HostName COURSE_VM_ADDRESS

   *User UNI_ID

    Port 22*    IdentityFile ~/.ssh/YOUR*PRIVATE_KEY

    PreferredAuthentic*tions public*ey

    HostKeyAlgorithms ssh-ed*5519

    ProxyJump JUMP*HOST

```

Do not paste*

- The private key

- Password*

- Tokens

- Unrelated*personal*host entries

---

# 17.*Legacy algorithms for*old devices

Use*legacy algorithms only for a devic**that requires them:

*``sshconfig

Host old-router

*   HostName 192.0.*.10

    HostKeyAlgorithms*+ssh-rsa

    Pubkey*cceptedAlgorithms +ssh-rsa

   *KexAlgorithms +diffie-hell*an-group14-sha256

``*

##*What it*does

Adds weaker*or*older algorithms*only for `old-router`.

Do not con*igure them under:

*``sshconfig

Host *

```

*void this*unless absolutely required:

```ss*config

KexAlgorithms +diffie-hellm*n-group1-sha1

```

It is obsolete *nd should remain scoped to a speci*ic authorized legacy device.

---

*# 18. Local forwarding with `-L`

*# Run on your personal computer

`*`bash

ssh -N -L 8080:internal-web:*0 course-vm

```

## What it does

* Opens port `8080` on your compute*.

- Sends traffic through `course-*m`.

- Connects from there to `inte*nal-web` port `80`.

- `-N` opens n* remote shell.

You would access t*e tunnel through:

```text

localho*t:8080

```

Stop it with:

```text*Ctrl+C

```

Configuration-file equ*valent:

```sshconfig

LocalForward*8080 internal-web:80

```

---

# 1*. Remote forwarding with `-R`

```*ash

ssh -N -R 8080:localhost:3000 *ourse-vm

```

## What it does

- O*ens port `8080` on the remote SSH *erver.

- Sends its traffic through*SSH.

- Connects to port `3000` on your personal computer.

Stop it with:

```text

Ctrl+C

```

Whether other hosts can reach the remote listener depends on the server's SSH and bind configuration.

---

# 20. Dynamic forwarding with `-D`

```bash

ssh -N -D 1080 course-vm

```

## What it does

Creates a local SOCKS proxy at:

```text

localhost:1080

```

Applications configured to use that proxy can choose destinations dynamically and reach them through the SSH server.

Stop it with:

```text

Ctrl+C

```

---

# 21. Verify forwarding ports

While a tunnel is active, open another terminal.

For local forwarding:

```bash

ss -ltn 'sport = :8080'

```

For dynamic forwarding:

```bash

ss -ltn 'sport = :1080'

```

## What it does

Shows whether SSH created the expected local listening socket.

---

# 22. Tar archive placement

Unsafe example:

```bash

tar -cf data/archive.tar data/

```

This places `archive.tar` inside the directory being archived.

GNU tar may detect this and report that an archive cannot contain itself. 【3-3c5024】【4-cc163b】

Create the archive outside the source directory:

```bash

tar -cf data.tar data/

```

## What it does

- `-c` creates an archive.

- `-f data.tar` sets the archive filename.

- `data/` is the source directory.

Another safe form:

```bash

tar -C /path/to/parent \

-cf /path/to/output/data.tar \

data

```

`-C` changes tar's working directory before collecting files.

Verify:

```bash

tar -tf data.tar | head

```

`-t` lists archive contents without extracting them.

---

# 23. Review before committing

## Run on the course VM

```bash

cd ~/ics0021

git status --short

```

List the copied files:

```bash

find 09 -maxdepth 3 -type f -print

```

Check again for secrets:

```bash

find 09 -type f -name 'ssh_host_*_key' -print

grep -R -l 'BEGIN.*PRIVATE KEY' 09 2>/dev/null

```

Both checks must produce no output.

---

# 24. Commit and push

Stage the relevant files:

```bash

git add \

09/sshd_config \

09/sshd_config.d \

09/ssh_config

```

Review exactly what is staged:

```bash

git diff --cached

```

Commit:

```bash

git commit -m "Add Week 9 SSH configuration"

```

Push:

```bash

git push

```

Check:

```bash

git status

```

---

# 25. Final checklist

- [ ] I followed the exact lecture hardening settings.

- [ ] I did not change the SSH port.

- [ ] I did not change `ListenAddress`.

- [ ] I kept the original SSH session open.

- [ ] `sudo sshd -t` reported no error.

- [ ] I checked effective settings with `sudo sshd -T`.

- [ ] A second SSH login succeeded before I closed the original.

- [ ] I copied `sshd_config` and the `.d` files under `09/`.

- [ ] I did not copy or commit any private host key.

- [ ] The client configuration includes all six requested settings.

- [ ] I copied only the client host entry into Git.

- [ ] I understand `-L`, `-R`, and `-D`.

- [ ] Legacy algorithms are restricted to one host.

- [ ] I understand why tar output belongs outside the archived directory.

- [ ] I reviewed the staged diff before pushing.