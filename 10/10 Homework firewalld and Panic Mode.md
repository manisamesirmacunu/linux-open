## What the homework wants from you

This homework has three main parts.

### Part 1: Drop and reject connections to port 4242

A TCP listener on port 4242 is already running. Do not stop it or replace it.

You must create two firewalld rich rules:

1. Connections from the gateway IP address to TCP port 4242 must be silently dropped.

2. Connections from every other address in the 192.168.42.0/24 subnet must be explicitly rejected.

The gateway belongs to the same subnet, so both rules technically match it. The gateway-specific drop rule must therefore have a higher precedence than the subnet-wide reject rule.

In firewalld, a lower priority number is processed first. For example:

- Priority -20 runs before priority -10.

- The gateway drop rule will use priority -20.

- The subnet reject rule will use priority -10.

### Part 2: Translate port 80 to port 8080

You must:

1. Run a persistent TCP listener on port 8080.

2. Configure firewalld so connections arriving on TCP port 80 are redirected to TCP port 8080.

3. Make sure nothing listens directly on port 80.

4. Make sure the port 8080 listener remains running after you disconnect.

A systemd service will be used because it is persistent and automatically restarts if the listener stops.

### Part 3: Panic-mode script

You must create this executable script:

```text

~/ics0021/10/panic-mode.sh

```

The script must:

1. Monitor new SSH log messages.

2. Detect a new failed SSH login attempt.

3. Enable firewalld panic mode.

4. Wait 8 seconds.

5. Disable panic mode.

6. Continue monitoring until the script is terminated.

7. Require no user input.

The grader will run the script as root. You do not need to start it or create a systemd service for it.

---

# Important warning

Panic mode interrupts all network communication, including your current SSH connection.

Do not manually test the panic-mode script over SSH unless you have console access to the VM or another reliable way to recover it.

The script includes cleanup protection, but your SSH connection will still be interrupted while panic mode is active.

---

# Step 1: Connect to your course VM

Run the SSH command from your own computer.

```bash

ssh your-username@your-vm-address

```

Replace `your-username` and `your-vm-address` with your actual course VM information.

All remaining commands in this guide are run inside the course VM.

---

# Step 2: Create the homework directory

Run:

```bash

mkdir -p ~/ics0021/10

```

What this command does:

- `mkdir` creates a directory.

- `-p` also creates missing parent directories.

- It does not report an error if the directory already exists.

- `~` means your home directory.

Verify it:

```bash

ls -ld ~/ics0021/10

```

You should see the directory listed.

---

# Part 1: Drop and reject connections to port 4242

## Step 3: Confirm the gateway IP address

Run:

```bash

echo "$SSH_CONNECTION"

```

The output normally contains four values:

```text

client_IP client_port server_IP server_port

```

For example:

```text

192.168.42.166 53120 192.168.42.50 22

```

The first value is the IP address from which your SSH connection originated.

Store the first value in a variable:

```bash

GATEWAY_IP=$(echo "$SSH_CONNECTION" | awk '{print $1}')

```

What this command does:

- `echo "$SSH_CONNECTION"` prints information about the current SSH connection.

- `awk '{print $1}'` selects the first value.

- `GATEWAY_IP=$(...)` saves that value in a shell variable.

Check the value:

```bash

echo "$GATEWAY_IP"

```

If the assignment information is still correct, it should print:

```text

192.168.42.166

```

Do not continue if it prints nothing or shows an unexpected address. Check the original `echo "$SSH_CONNECTION"` output first.

---

## Step 4: Check that firewalld is running

Run:

```bash

sudo systemctl status firewalld --no-pager

```

What this command does:

- `systemctl status firewalld` displays the firewalld service status.

- `--no-pager` prints the information directly instead of opening it in a pager.

Look for:

```text

Active: active (running)

```

If firewalld is not running, start and enable it:

```bash

sudo systemctl enable --now firewalld

```

What this command does:

- `enable` configures firewalld to start during boot.

- `--now` starts it immediately.

---

## Step 5: Find the active firewalld zone

Run:

```bash

sudo firewall-cmd --get-active-zones

```

Example output:

```text

public

  interfaces: eth0

```

The zone name in this example is `public`.

Save your active zone in a variable.

If your zone is `public`, run:

```bash

ZONE=public

```

If your output shows a different zone, replace `public` with that zone name.

Check the variable:

```bash

echo "$ZONE"

```

Important:

The `ZONE` variable exists only in the current terminal session. If you disconnect and reconnect before finishing, set it again.

---

## Step 6: Verify that the teacher's listener is running on port 4242

Run:

```bash

sudo ss -ltnp | grep ':4242'

```

What this command does:

- `ss` displays network sockets.

- `-l` shows listening sockets.

- `-t` shows TCP sockets.

- `-n` shows numerical addresses and ports.

- `-p` shows the process using the socket.

- `grep ':4242'` displays only the port 4242 entry.

You should see a listening TCP socket.

Do not stop, restart, or replace this listener.

---

## Step 7: Add the gateway-specific drop rule

Run:

```bash

sudo firewall-cmd --permanent --zone="$ZONE" --add-rich-rule="rule family=\"ipv4\" priority=\"-20\" source address=\"$GATEWAY_IP/32\" port port=\"4242\" protocol=\"tcp\" drop"

```

What this command does:

- `--permanent` saves the rule permanently.

- `--zone="$ZONE"` adds it to your active zone.

- `family="ipv4"` makes it an IPv4 rule.

- `priority="-20"` gives this rule higher precedence than the subnet rule.

- `source address="$GATEWAY_IP/32"` matches only the gateway IP.

- `/32` means one exact IPv4 address.

- `port port="4242" protocol="tcp"` matches TCP port 4242.

- `drop` silently discards matching packets.

A dropped connection normally waits and eventually times out because no rejection response is sent.

You should receive:

```text

success

```

---

## Step 8: Add the subnet-wide reject rule

Run:

```bash

sudo firewall-cmd --permanent --zone="$ZONE" --add-rich-rule='rule family="ipv4" priority="-10" source address="192.168.42.0/24" port port="4242" protocol="tcp" reject'

```

What this command does:

- `source address="192.168.42.0/24"` matches addresses in the 192.168.42.0/24 subnet.

- `priority="-10"` makes it run after the gateway-specific priority -20 rule.

- `reject` refuses the connection and sends a rejection response.

You should receive:

```text

success

```

Why the priorities matter:

- The gateway matches both rules.

- Priority -20 is checked before priority -10.

- Therefore, the gateway connection is dropped before it reaches the reject rule.

- Other addresses in the subnet do not match the exact gateway rule, so they reach the reject rule.

---

## Step 9: Reload firewalld

Run:

```bash

sudo firewall-cmd --reload

```

What this command does:

- Loads the permanent configuration into the currently running firewall.

- Makes the new permanent rules active.

You should receive:

```text

success

```

---

## Step 10: Verify the rich rules

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

You should see rules equivalent to:

```text

rule family="ipv4" priority="-20" source address="192.168.42.166/32" port port="4242" protocol="tcp" drop

rule family="ipv4" priority="-10" source address="192.168.42.0/24" port port="4242" protocol="tcp" reject

```

Your gateway address may be different if `SSH_CONNECTION` showed a different address.

Check both the runtime and permanent configurations:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

sudo firewall-cmd --permanent --zone="$ZONE" --list-rich-rules

```

Both commands should show the two rules.

---

# Part 2: Persistent listener on port 8080

## Step 11: Confirm that ncat is installed

Run:

```bash

command -v ncat

```

What this command does:

- Searches for the `ncat` executable.

- Prints its complete location.

Expected result:

```text

/usr/bin/ncat

```

You can also check its help information:

```bash

ncat --help

```

The important options are:

- `-4` uses IPv4.

- `-l` runs in listen mode.

- `-k` keeps accepting additional connections.

- `--exec /usr/bin/cat` starts `cat` for each connection so received data is sent back to the client.

---

## Step 12: Check that ports 80 and 8080 are currently free

Run:

```bash

sudo ss -ltnp | grep -E ':(80|8080)\b'

```

No output means no listener is currently using those ports.

If port 80 already has a listener, identify it:

```bash

sudo ss -ltnp 'sport = :80'

```

The homework requires that there must not be a separate listener directly on port 80.

Do not randomly stop an unknown service. First identify the process shown by `ss`.

---

## Step 13: Create a systemd service for the port 8080 listener

Open the service file:

```bash

sudo nano /etc/systemd/system/ncat-8080.service

```

Paste this exact content:

```ini

[Unit]

Description=Persistent TCP listener on port 8080

After=network.target

[Service]

Type=simple

ExecStart=/usr/bin/ncat -4 -l -k 8080 --exec /usr/bin/cat

Restart=always

RestartSec=2

[Install]

WantedBy=multi-user.target

```

Save and exit Nano:

1. Press `Ctrl+O`.

2. Press `Enter`.

3. Press `Ctrl+X`.

What the service file does:

- `[Unit]` describes the service and its ordering.

- `After=network.target` starts it after basic networking becomes available.

- `Type=simple` tells systemd that the started command is the service process.

- `ExecStart` starts Ncat on TCP port 8080.

- `-l` means listen.

- `-k` means continue accepting new connections.

- `--exec /usr/bin/cat` echoes received data back to the connecting client.

- `Restart=always` restarts the listener if it stops.

- `RestartSec=2` waits two seconds before restarting.

- `WantedBy=multi-user.target` allows it to start automatically during normal boot.

---

## Step 14: Reload systemd

Run:

```bash

sudo systemctl daemon-reload

```

What this command does:

- Makes systemd reread its service files.

- This is required after creating or modifying a unit file.

---

## Step 15: Enable and start the listener

Run:

```bash

sudo systemctl enable --now ncat-8080.service

```

What this command does:

- `enable` configures the service to start automatically during boot.

- `--now` starts it immediately.

Check the service:

```bash

sudo systemctl status ncat-8080.service --no-pager

```

Look for:

```text

Active: active (running)

```

If it failed, inspect its logs:

```bash

sudo journalctl -u ncat-8080.service --no-pager -n 30

```

---

## Step 16: Verify that port 8080 has a listener

Run:

```bash

sudo ss -ltnp | grep ':8080'

```

You should see `ncat` listening on port 8080.

You can also run:

```bash

sudo ss -ltnp 'sport = :8080'

```

---

## Step 17: Test the listener locally

Run:

```bash

printf '8080 test\n' | ncat 127.0.0.1 8080

```

What this command does:

- `printf` creates the text `8080 test`.

- The pipe sends it into Ncat.

- Ncat connects to local TCP port 8080.

- The listener runs `cat`, which sends the text back.

Expected output:

```text

8080 test

```

---

## Step 18: Add the port-forwarding rule

Run:

```bash

sudo firewall-cmd --permanent --zone="$ZONE" --add-forward-port=port=80:proto=tcp:toport=8080

```

What this command does:

- Matches incoming TCP connections to port 80.

- Redirects those connections to port 8080 on the same VM.

- Does not create a separate listener on port 80.

- Saves the rule permanently.

You should receive:

```text

success

```

---

## Step 19: Reload firewalld

Run:

```bash

sudo firewall-cmd --reload

```

You should receive:

```text

success

```

---

## Step 20: Verify the forwarding rule

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-forward-ports

```

Expected output:

```text

port=80:proto=tcp:toport=8080:toaddr=

```

Also check the permanent configuration:

```bash

sudo firewall-cmd --permanent --zone="$ZONE" --list-forward-ports

```

It should show the same rule.

---

## Step 21: Confirm there is no listener directly on port 80

Run:

```bash

sudo ss -ltnp 'sport = :80'

```

This command should produce no listener entry.

This is correct because firewalld performs the redirection. A process should listen only on port 8080.

---

## Step 22: Test port 80 from another machine

The best test should be performed from another VM in the same network.

From the other VM, run:

```bash

printf 'port 80 forwarding test\n' | ncat YOUR_VM_IP 80

```

Replace `YOUR_VM_IP` with the IP address of your course VM.

Find your VM address with:

```bash

ip -4 address

```

If forwarding works, the response should be:

```text

port 80 forwarding test

```

The connection arrived on port 80, firewalld redirected it, and the Ncat listener received it on port 8080.

Testing from another VM is preferable because the grader will connect to your VM from outside the VM.

---

# Part 3: Panic-mode script

## Step 23: Inspect existing SSH failure messages

Run:

```bash

sudo journalctl -u sshd --no-pager | grep -E 'Failed (password|publickey|keyboard-interactive)' | tail -n 20

```

What this command does:

- `journalctl -u sshd` reads messages from the SSH server service.

- `--no-pager` prints them directly.

- `grep -E` selects common final SSH authentication failure messages.

- `tail -n 20` shows the latest 20 matching messages.

Typical messages include text such as:

```text

Failed password for username from 192.168.42.x port 12345 ssh2

```

or:

```text

Failed password for invalid user username from 192.168.42.x port 12345 ssh2

```

If this command gives no output, inspect recent SSH logs without filtering:

```bash

sudo journalctl -u sshd --no-pager -n 50

```

Confirm that the SSH service is named `sshd`:

```bash

systemctl status sshd --no-pager

```

On the course VM, the expected service name is normally `sshd`.

---

## Step 24: Create the panic-mode script

Open the required file:

```bash

nano ~/ics0021/10/panic-mode.sh

```

Paste this exact content:

```bash

#!/usr/bin/env bash

cleanup() {

    firewall-cmd --panic-off >/dev/null 2>&1 || true

}

trap cleanup EXIT INT TERM

journalctl -u sshd -f -n 0 -o cat | while IFS= read -r line

do

    if printf '%s\n' "$line" | grep -Eq 'Failed (password|publickey|keyboard-interactive)'

    then

        firewall-cmd --panic-on

        sleep 8

        firewall-cmd --panic-off

    fi

done

```

Save and exit Nano:

1. Press `Ctrl+O`.

2. Press `Enter`.

3. Press `Ctrl+X`.

---

## Step 25: Understand what the script does

### Interpreter line

```bash

#!/usr/bin/env bash

```

This tells Linux to execute the file using Bash.

### Cleanup function

```bash

cleanup() {

    firewall-cmd --panic-off >/dev/null 2>&1 || true

}

```

This function attempts to disable panic mode when the script exits.

- `>/dev/null` hides normal output.

- `2>&1` hides error output.

- `|| true` prevents the cleanup command from causing another error if panic mode is already disabled.

### Trap

```bash

trap cleanup EXIT INT TERM

```

This tells Bash to run the cleanup function when:

- The script exits normally.

- It receives an interrupt.

- It receives a termination signal.

This reduces the possibility of leaving panic mode enabled if the script is stopped while it is running.

### Journal monitoring

```bash

journalctl -u sshd -f -n 0 -o cat

```

The options mean:

- `-u sshd` reads SSH server messages.

- `-f` follows new messages continuously.

- `-n 0` prevents old messages from triggering panic mode when the script starts.

- `-o cat` prints only the log message text.

### Reading each new message

```bash

while IFS= read -r line

```

This continuously reads new journal messages one line at a time.

### Detecting a failed login

```bash

grep -Eq 'Failed (password|publickey|keyboard-interactive)'

```

This detects common final SSH authentication failure messages.

It intentionally does not match the separate `Invalid user` message because one failed login can produce both an `Invalid user` message and a `Failed password` message. Matching both could enable panic mode twice for the same attempt and keep the network unavailable for too long.

### Enabling panic mode

```bash

firewall-cmd --panic-on

```

This enables panic mode and interrupts network communication.

### Waiting eight seconds

```bash

sleep 8

```

This keeps panic mode active for eight seconds.

### Disabling panic mode

```bash

firewall-cmd --panic-off

```

This restores network communication.

The script then returns to monitoring new SSH journal messages.

---

## Step 26: Make the script executable

Run:

```bash

chmod +x ~/ics0021/10/panic-mode.sh

```

What this command does:

- `chmod` changes file permissions.

- `+x` adds executable permission.

Verify the permissions:

```bash

ls -l ~/ics0021/10/panic-mode.sh

```

The permissions should contain `x`, for example:

```text

-rwxr-xr-x

```

---

## Step 27: Check the script syntax without running it

Run:

```bash

bash -n ~/ics0021/10/panic-mode.sh

```

What this command does:

- Checks the Bash syntax.

- Does not execute the script.

- Does not enable panic mode.

No output means that Bash found no syntax errors.

---

## Step 28: Confirm the script begins monitoring without old failures

Warning:

The grader will run the script as root. You do not need to run it yourself for submission.

If you have console access and decide to test it, the correct command is:

```bash

sudo ~/ics0021/10/panic-mode.sh

```

The script should remain running and wait silently for new SSH failure events.

Stop it with:

```text

Ctrl+C

```

Do not deliberately generate a failed SSH login while relying only on SSH access. Panic mode will interrupt the connection.

---

# Final verification checklist

## Check the firewalld service

```bash

sudo systemctl is-active firewalld

```

Expected output:

```text

active

```

---

## Check the active zone again

```bash

sudo firewall-cmd --get-active-zones

```

Confirm that the interface is still assigned to the zone used in the commands.

If necessary, reset the variable:

```bash

ZONE=public

```

Replace `public` if your active zone has another name.

---

## Check the port 4242 rules

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

You need both:

```text

priority="-20" ... gateway-address/32 ... port="4242" ... drop

priority="-10" ... 192.168.42.0/24 ... port="4242" ... reject

```

---

## Check the permanent port 4242 rules

```bash

sudo firewall-cmd --permanent --zone="$ZONE" --list-rich-rules

```

The same two rules should appear.

---

## Check the teacher's port 4242 listener

```bash

sudo ss -ltnp | grep ':4242'

```

A listener must still be running.

---

## Check the port 8080 service

```bash

sudo systemctl is-enabled ncat-8080.service

sudo systemctl is-active ncat-8080.service

```

Expected output:

```text

enabled

active

```

---

## Check the port 8080 listener

```bash

sudo ss -ltnp 'sport = :8080'

```

You should see Ncat listening on port 8080.

---

## Make sure nothing listens directly on port 80

```bash

sudo ss -ltnp 'sport = :80'

```

There should be no listener entry.

---

## Check the port-forwarding rule

```bash

sudo firewall-cmd --zone="$ZONE" --list-forward-ports

```

Expected rule:

```text

port=80:proto=tcp:toport=8080:toaddr=

```

---

## Check the permanent port-forwarding rule

```bash

sudo firewall-cmd --permanent --zone="$ZONE" --list-forward-ports

```

The same rule should appear.

---

## Check the panic-mode script

```bash

ls -l ~/ics0021/10/panic-mode.sh

bash -n ~/ics0021/10/panic-mode.sh

```

Requirements:

- The file exists in the exact required location.

- The file has executable permission.

- `bash -n` produces no errors.

- The script uses `journalctl -f` to monitor new messages.

- The script uses `-n 0` so old failures do not trigger it.

- The script turns panic mode on.

- The script waits eight seconds.

- The script turns panic mode off.

- The script continues monitoring afterward.

- The script requires no interactive input.

---

# Optional: Check whether panic mode is currently disabled

Run:

```bash

sudo firewall-cmd --query-panic

```

Expected output before grading:

```text

no

```

If it unexpectedly says `yes` and you have console access, disable it:

```bash

sudo firewall-cmd --panic-off

```

---

# Optional: Reboot persistence test

Only do this after confirming all permanent rules and the systemd service are correct.

Reboot:

```bash

sudo reboot

```

Reconnect to the VM and run:

```bash

sudo systemctl is-active firewalld

sudo systemctl is-active ncat-8080.service

sudo ss -ltnp 'sport = :8080'

sudo firewall-cmd --get-active-zones

```

Set the zone variable again:

```bash

ZONE=public

```

Replace `public` if necessary.

Then verify:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

sudo firewall-cmd --zone="$ZONE" --list-forward-ports

sudo ss -ltnp 'sport = :80'

```

The firewall rules should still exist, the listener should still be running on port 8080, and there should still be no direct listener on port 80.

---

# Grading requirements summary

The finished VM must have:

1. An exact gateway rule that silently drops gateway connections to TCP port 4242.

2. A subnet rule that explicitly rejects other 192.168.42.0/24 connections to TCP port 4242.

3. A persistent service listening on TCP port 8080.

4. A permanent firewalld rule forwarding TCP port 80 to TCP port 8080.

5. No process listening directly on TCP port 80.

6. An executable script at `~/ics0021/10/panic-mode.sh`.

7. A script that reacts only to new failed SSH login events.

8. Panic mode enabled after a failed login.

9. Panic mode disabled again after eight seconds.

10. All required firewall rules and the port 8080 listener left active until grading is complete.

---

# Feedback file

After grading, automated feedback should be written to:

```text

~/ics0021/10/feedback.txt

```

Check it with:

```bash

cat ~/ics0021/10/feedback.txt

```

If that file does not exist, check:

```bash

cat ~/week10-feedback.txt

```