## What the instructions want from you

This practice session wants you to learn how to perform temporary firewall changes safely.

You need to:

1. Check that firewalld is running.

2. Identify your VM's active firewalld zone and network interface.

3. Temporarily ensure that SSH is allowed so you do not accidentally lock yourself out.

4. Inspect the active zone and its current rules.

5. Learn how to read the rich-rule manual.

6. Add a temporary rich rule that explicitly rejects ICMP echo requests from `192.168.42.0/24`.

7. Ask another student or use another VM in that subnet to ping your VM.

8. Verify that the ping is explicitly rejected.

9. Remove the rule when finished or allow its timeout to remove it automatically.

10. Examine port translation by forwarding one TCP port to another.

11. Learn what firewalld IP sets are and how they are used.

All firewall changes in this practice session should be temporary.

Do not use:

```bash

--permanent

```

Temporary runtime rules disappear when:

- Their timeout expires, if a timeout was specified.

- Firewalld is reloaded.

- Firewalld is restarted.

- The VM is rebooted.

---

# Part 1: Connect to the course VM

## Step 1: Connect from your own computer

On your own computer, open a terminal and run:

```bash

ssh YOUR_USERNAME@YOUR_VM_IP

```

Replace:

```text

YOUR_USERNAME

```

with your course VM username.

Replace:

```text

YOUR_VM_IP

```

with the IP address of your course VM.

Example:

```bash

ssh student@192.168.42.50

```

## What the command does

```text

ssh

```

Starts an encrypted Secure Shell connection.

```text

YOUR_USERNAME@

```

Specifies the user account on the remote VM.

```text

YOUR_VM_IP

```

Specifies the address of the remote VM.

All remaining commands should be run inside the course VM unless a step explicitly says to use another VM.

---

# Part 2: Inspect firewalld

## Step 2: Check whether firewalld is running

Run inside the course VM:

```bash

sudo firewall-cmd --state

```

## What the command does

```text

sudo

```

Runs the command with administrative privileges.

```text

firewall-cmd

```

Is the command-line client used to manage firewalld.

```text

--state

```

Checks whether the firewalld service is running.

## Expected output

```text

running

```

If it does not say `running`, check the service:

```bash

sudo systemctl status firewalld --no-pager

```

## What this command does

```text

systemctl status firewalld

```

Displays detailed information about the firewalld systemd service.

```text

--no-pager

```

Prints the result directly in the terminal instead of opening it in a separate pager.

Look for:

```text

Active: active (running)

```

---

## Step 3: Display the active zones

Run:

```bash

sudo firewall-cmd --get-active-zones

```

## What the command does

This displays the zones that currently have a network interface or source assigned to them.

## Example output

```text

public

  interfaces: eth0

```

This means:

- `public` is the active zone.

- `eth0` belongs to the `public` zone.

Your interface may have another name, such as:

```text

ens3

```

or:

```text

enp1s0

```

Write down the zone name shown by your VM.

---

## Step 4: Save your active zone in a variable

If your active zone is `public`, run:

```bash

ZONE=public

```

If your active zone has another name, replace `public`.

Example:

```bash

ZONE=internal

```

Check the variable:

```bash

echo "$ZONE"

```

## What the commands do

```text

ZONE=public

```

Creates a shell variable named `ZONE` and gives it the value `public`.

```text

echo "$ZONE"

```

Displays the value stored in the variable.

The quotation marks protect the value from unintended shell interpretation.

## Important

The variable exists only in your current terminal session.

If you disconnect and reconnect, set it again.

All following commands use:

```text

--zone="$ZONE"

```

This ensures that rules are added to the zone you identified.

---

## Step 5: Find your VM's IPv4 address

Run:

```bash

ip -4 address

```

## What the command does

```text

ip

```

Displays or changes network configuration.

```text

-4

```

Limits the output to IPv4 information.

```text

address

```

Displays addresses assigned to network interfaces.

Look for an address in the course subnet, for example:

```text

inet 192.168.42.50/24

```

In this example, the VM's IPv4 address is:

```text

192.168.42.50

```

Do not use:

```text

127.0.0.1

```

That is the loopback address and can only be used from the same machine.

You can display a shorter list with:

```bash

hostname -I

```

## What this command does

This prints IP addresses currently assigned to the host.

If it prints multiple addresses, identify the one belonging to the `192.168.42.0/24` network.

---

# Part 3: Protect the SSH connection temporarily

## Why this step is important

You are connected through SSH while modifying the firewall.

If you accidentally block SSH, you can lose access to the VM.

The practice instructions therefore suggest temporarily allowing the SSH service for 15 minutes.

---

## Step 6: Add temporary SSH access for 15 minutes

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --add-service=ssh --timeout=15m

```

## What the command does

```text

--zone="$ZONE"

```

Adds the rule to the active zone stored in the `ZONE` variable.

```text

--add-service=ssh

```

Allows traffic defined by firewalld's `ssh` service.

The SSH service normally permits the port and protocol needed by the SSH server.

```text

--timeout=15m

```

Automatically removes this newly added runtime rule after 15 minutes.

In this option:

```text

15

```

is the duration.

```text

m

```

means minutes.

## Expected output

```text

success

```

## Important

Do not add `--permanent`.

The purpose of this practice session is to use temporary firewall changes.

---

## Step 7: Confirm that the SSH service is allowed

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --query-service=ssh

```

## What the command does

This asks whether the SSH service is currently allowed in the selected zone.

## Expected output

```text

yes

```

You can also list all allowed services:

```bash

sudo firewall-cmd --zone="$ZONE" --list-services

```

## What this command does

It displays the named firewalld services currently allowed in the runtime configuration of the selected zone.

Example:

```text

cockpit dhcpv6-client ssh

```

---

# Part 4: Inspect the zone

## Step 8: Display all settings for the active zone

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-all

```

## What the command does

This displays the current runtime configuration of the selected zone.

The output can include:

```text

target

interfaces

sources

services

ports

protocols

forward

masquerade

forward-ports

source-ports

icmp-blocks

rich rules

```

## Example output

```text

public (active)

  target: default

  interfaces: eth0

  sources:

  services: cockpit dhcpv6-client ssh

  ports:

  protocols:

  forward: yes

  masquerade: no

  forward-ports:

  source-ports:

  icmp-blocks:

  rich rules:

```

---

## Step 9: List only the rich rules

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

## What the command does

This displays only rich rules in the runtime configuration of the selected zone.

If no rich rules have been added, the command may print nothing.

---

# Part 5: Read the rich-rule documentation

## Step 10: Open the rich-language manual

Run:

```bash

man 5 firewalld.richlanguage

```

## What the command does

```text

man

```

Opens a manual page.

```text

5

```

Selects manual section 5.

Section 5 contains configuration-file formats and syntax documentation.

```text

firewalld.richlanguage

```

Is the manual page explaining firewalld rich-rule syntax.

## Useful controls inside the manual

Move down one line:

```text

Down Arrow

```

Move up one line:

```text

Up Arrow

```

Move down one page:

```text

Space

```

Search for text:

```text

/SEARCH_TERM

```

For example, search for ICMP:

```text

/icmp

```

Press:

```text

Enter

```

Move to the next matching result:

```text

n

```

Move to the previous matching result:

```text

N

```

Exit the manual:

```text

q

```

---

# Part 6: Understand the required rich rule

## What is an ICMP echo request?

The `ping` command normally sends ICMP echo-request packets.

The destination machine normally responds with ICMP echo-reply packets.

The practice task requires the VM to explicitly reject echo requests coming from:

```text

192.168.42.0/24

```

---

## What does `192.168.42.0/24` mean?

The `/24` is CIDR notation.

It represents the IPv4 network containing addresses from:

```text

192.168.42.0

```

through:

```text

192.168.42.255

```

The addresses normally available to hosts are within that network, although the first and last addresses traditionally have special network and broadcast purposes.

---

## What does explicit denial mean?

The rule must use:

```text

reject

```

It should not use:

```text

drop

```

The difference is:

```text

reject

```

Blocks the packet and sends an error response to the sender.

```text

drop

```

Silently discards the packet without sending a rejection response.

The instruction asks for explicit denial, so `reject` is appropriate.

---

## Structure of the rich rule

The rule will be:

```text

rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject

```

Its parts mean:

```text

rule

```

Starts a rich rule.

```text

family="ipv4"

```

Limits the rule to IPv4.

This is required because the rule contains an IPv4 source address.

```text

source address="192.168.42.0/24"

```

Matches packets originating from that subnet.

```text

icmp-type name="echo-request"

```

Matches ICMP echo-request packets, which are used by IPv4 ping.

```text

reject

```

Explicitly denies matching packets and sends a rejection response.

---

# Part 7: Add the temporary ICMP rejection rule

## Step 11: Add the rich rule with a 15-minute timeout

Run this as one complete command:

```bash

sudo firewall-cmd --zone="$ZONE" --add-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject' --timeout=15m

```

## What the command does

```text

sudo

```

Runs the firewall command with administrative privileges.

```text

firewall-cmd

```

Communicates with firewalld.

```text

--zone="$ZONE"

```

Adds the rule to the active zone that you previously stored in the variable.

```text

--add-rich-rule='...'

```

Adds the complete rich rule inside the single quotation marks.

```text

family="ipv4"

```

Makes it an IPv4 rule.

```text

source address="192.168.42.0/24"

```

Limits the rule to traffic coming from that network.

```text

icmp-type name="echo-request"

```

Matches IPv4 ping requests.

```text

reject

```

Explicitly refuses matching packets.

```text

--timeout=15m

```

Automatically removes the rule after 15 minutes.

## Expected output

```text

success

```

## Important

Do not add:

```text

--permanent

```

This must remain a temporary practice rule.

---

# Part 8: Verify that the rich rule exists

## Step 12: List the rich rules

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

## Expected result

You should see a rule equivalent to:

```text

rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject

```

Firewalld may change the spacing or ordering when it displays the rule. That is normal as long as it contains:

```text

family="ipv4"

source address="192.168.42.0/24"

icmp-type name="echo-request"

reject

```

---

## Step 13: Query the exact rule

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --query-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject'

```

## What the command does

```text

--query-rich-rule

```

Asks firewalld whether this exact rich rule currently exists.

## Expected output

```text

yes

```

If it says:

```text

no

```

list the rules again:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

Check the exact rule currently installed.

---

# Part 9: Test the ICMP rejection

## Important testing requirement

Do not test only from the same VM.

The rule matches packets whose source address is in:

```text

192.168.42.0/24

```

The correct test is to ping your VM from another VM in the same subnet.

---

## Step 14: Confirm your VM's address

Inside your VM, run:

```bash

hostname -I

```

Identify the address in the `192.168.42.0/24` subnet.

Example:

```text

192.168.42.50

```

---

## Step 15: Ping your VM from another VM

On another student's VM or another VM in `192.168.42.0/24`, run:

```bash

ping -c 4 YOUR_VM_IP

```

Replace `YOUR_VM_IP` with your VM's actual address.

Example:

```bash

ping -c 4 192.168.42.50

```

## What the command does

```text

ping

```

Sends ICMP echo-request packets to a destination.

```text

-c 4

```

Sends four echo requests and then stops.

```text

YOUR_VM_IP

```

Is the destination being tested.

## Expected result

The ping should not succeed.

Because the rule uses `reject`, the sender may receive an explicit error such as:

```text

Destination Port Unreachable

```

The exact message can depend on the rejection response selected by the system.

You should not receive normal replies such as:

```text

64 bytes from 192.168.42.50

```

---

## Step 16: Try a normal ping to a different machine if needed

From your VM, you can ping another machine:

```bash

ping -c 4 OTHER_VM_IP

```

This tests your VM's ability to send echo requests.

However, it does not directly test whether incoming echo requests to your VM are rejected.

The main test must be:

```text

Another VM -> ping -> your VM

```

---

# Part 10: Watch ICMP traffic while testing

## Optional Step 17: Use tcpdump to observe incoming ICMP packets

On your VM, run:

```bash

sudo tcpdump -ni any icmp

```

## What the command does

```text

tcpdump

```

Captures and displays network packets.

```text

-n

```

Prevents hostname resolution and displays numerical addresses.

```text

-i any

```

Captures packets on all available interfaces.

```text

icmp

```

Limits the capture to ICMP traffic.

While this command is running, ask the other VM to ping your VM.

Stop tcpdump with:

```text

Ctrl+C

```

## Important interpretation

Tcpdump can show an incoming packet even when the firewall rejects it.

Tcpdump observes packets at a low level. Seeing an echo request in tcpdump does not mean the firewall allowed the request to reach an application or produce a normal echo reply.

The actual ping result on the other VM determines whether the firewall rule behaved as expected.

---

# Part 11: Remove the rich rule manually

The rule should disappear automatically after 15 minutes.

If you finish earlier, remove it manually.

## Step 18: Remove the temporary rich rule

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --remove-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject'

```

## What the command does

```text

--remove-rich-rule

```

Removes the exact matching rich rule from the runtime configuration.

The text inside the quotation marks must match the installed rule.

## Expected output

```text

success

```

---

## Step 19: Confirm that the rule is gone

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --query-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject'

```

## Expected output

```text

no

```

Also list all rich rules:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

The ICMP rejection rule should no longer appear.

---

## Step 20: Test ping again

From the other VM, run:

```bash

ping -c 4 YOUR_VM_IP

```

If no other firewall rule blocks ICMP, the VM should now respond.

A successful response looks similar to:

```text

64 bytes from 192.168.42.50

```

If it still does not respond, inspect the zone for other ICMP blocks or rich rules:

```bash

sudo firewall-cmd --zone="$ZONE" --list-all

```

---

# Part 12: Emergency removal of temporary runtime changes

## Option 1: Wait for the timeout

The rule was created with:

```text

--timeout=15m

```

Therefore, firewalld should remove it automatically after 15 minutes.

---

## Option 2: Remove the exact rule

Use:

```bash

sudo firewall-cmd --zone="$ZONE" --remove-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject'

```

This is the safest cleanup method because it removes only the intended rule.

---

## Option 3: Reload the permanent configuration

Run:

```bash

sudo firewall-cmd --reload

```

## What the command does

This replaces the runtime configuration with the stored permanent configuration.

Temporary runtime-only changes are normally lost.

## Warning

This can remove all runtime-only firewall changes, not just the rule created during this exercise.

Use the exact removal command when possible.

---

# Part 13: Port translation demonstration

## What is port translation?

Port translation redirects traffic arriving on one port to another port.

For example:

```text

Incoming TCP port 80 -> local TCP port 8080

```

A client connects to port 80.

Firewalld changes the destination port to 8080.

A program must still be listening on port 8080.

The forwarding rule does not create a listener.

---

## Step 21: Check whether anything is listening on ports 80 or 8080

Run:

```bash

sudo ss -ltnp | grep -E ':(80|8080)\b'

```

## What the command does

```text

ss

```

Displays network sockets.

```text

-l

```

Shows listening sockets.

```text

-t

```

Shows TCP sockets.

```text

-n

```

Shows numerical addresses and port numbers.

```text

-p

```

Shows the process using each socket when permission allows it.

```text

|

```

Sends the output of `ss` into `grep`.

```text

grep -E

```

Uses an extended regular expression.

```text

':(80|8080)\b'

```

Matches port 80 or port 8080.

## Result interpretation

No output means no matching TCP listener was found.

If output appears, inspect the process before attempting to start another listener on the same port.

---

## Step 22: Check whether Ncat is installed

Run:

```bash

command -v ncat

```

## What the command does

```text

command -v

```

Searches for the specified command and prints its executable path.

## Expected output

```text

/usr/bin/ncat

```

If it prints a path, Ncat is installed.

---

## Step 23: Start a temporary listener on port 8080

Run:

```bash

ncat -4 -l -k 8080

```

## What the command does

```text

ncat

```

Starts the Ncat networking utility.

```text

-4

```

Uses IPv4.

```text

-l

```

Runs in listening mode.

```text

-k

```

Keeps the listener open for multiple connections.

```text

8080

```

Is the TCP port on which Ncat listens.

## Important

This command occupies the current terminal.

Leave it running while testing.

To stop it, press:

```text

Ctrl+C

```

If you need to run more commands, open a second SSH connection to the VM.

---

## Step 24: Add temporary port translation

In a second SSH terminal, run:

```bash

sudo firewall-cmd --zone="$ZONE" --add-forward-port=port=80:proto=tcp:toport=8080 --timeout=15m

```

## What the command does

```text

--add-forward-port

```

Adds a port-forwarding rule.

```text

port=80

```

Matches traffic arriving on port 80.

```text

proto=tcp

```

Limits the rule to TCP.

```text

toport=8080

```

Changes the destination port to 8080.

```text

--timeout=15m

```

Removes the rule automatically after 15 minutes.

## Expected output

```text

success

```

---

## Step 25: Verify the forward-port rule

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-forward-ports

```

## Expected output

You should see something similar to:

```text

port=80:proto=tcp:toport=8080:toaddr=

```

An empty `toaddr` means no different destination IP address was specified.

The traffic is redirected to a port on the same VM.

---

## Step 26: Test the port translation from another VM

From another VM, run:

```bash

ncat YOUR_VM_IP 80

```

Replace `YOUR_VM_IP` with the IP address of your VM.

Type some text and press:

```text

Enter

```

The terminal where the listener is running should receive the text.

## What this proves

The client connected to:

```text

YOUR_VM_IP:80

```

Firewalld redirected the traffic to:

```text

YOUR_VM_IP:8080

```

Ncat received it on port 8080.

---

## Step 27: Remove the forwarding rule manually

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --remove-forward-port=port=80:proto=tcp:toport=8080

```

## What the command does

This removes the matching runtime port-forwarding rule.

Stop the Ncat listener with:

```text

Ctrl+C

```

Verify that the forwarding rule is gone:

```bash

sudo firewall-cmd --zone="$ZONE" --list-forward-ports

```

---

# Part 14: IP sets

## What is an IP set?

An IP set is a named collection of network addresses or networks.

Instead of creating many separate rules such as:

```text

Reject 192.168.42.10

Reject 192.168.42.20

Reject 192.168.42.30

```

you can create one IP set containing those addresses and write one rich rule that refers to the set.

Conceptually:

```text

IP set name: practice-blocked

Members:

192.168.42.10

192.168.42.20

192.168.42.30

```

A rich rule can then match:

```text

source ipset="practice-blocked"

```

---

## Step 28: List existing IP sets

Run:

```bash

sudo firewall-cmd --get-ipsets

```

## What the command does

This displays the firewalld IP sets currently available in the runtime configuration.

If no IP sets exist, the command may print nothing.

---

## Step 29: Create a temporary IP set

Run:

```bash

sudo firewall-cmd --new-ipset=practice-blocked --type=hash:ip

```

## What the command does

```text

--new-ipset=practice-blocked

```

Creates an IP set named `practice-blocked`.

```text

--type=hash:ip

```

Configures the set to store individual IP addresses.

## Expected output

```text

success

```

## Important

Do not use `--permanent`.

This keeps the practice IP set in the runtime configuration.

---

## Step 30: Add an address to the IP set

Choose a test address that will not accidentally block your current SSH source.

Do not add the first address from:

```bash

echo "$SSH_CONNECTION"

```

That first address is the client address used by your current SSH session.

For a harmless syntax demonstration, use a documentation-only address such as:

```bash

sudo firewall-cmd --ipset=practice-blocked --add-entry=192.0.2.10

```

## What the command does

```text

--ipset=practice-blocked

```

Selects the IP set.

```text

--add-entry=192.0.2.10

```

Adds the specified IP address as a member.

## Expected output

```text

success

```

---

## Step 31: List the entries in the set

Run:

```bash

sudo firewall-cmd --ipset=practice-blocked --get-entries

```

## What the command does

This displays every address currently stored in the selected IP set.

## Expected output

```text

192.0.2.10

```

---

## Step 32: Display detailed IP-set information

Run:

```bash

sudo firewall-cmd --info-ipset=practice-blocked

```

## What the command does

This displays information about the IP set, including:

- Its name.

- Its type.

- Its options.

- Its entries.

---

## Step 33: Add a temporary rich rule using the IP set

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --add-rich-rule='rule family="ipv4" source ipset="practice-blocked" reject' --timeout=15m

```

## What the command does

```text

rule family="ipv4"

```

Creates an IPv4 rich rule.

```text

source ipset="practice-blocked"

```

Matches traffic from any address stored in the IP set.

```text

reject

```

Explicitly refuses matching traffic.

```text

--timeout=15m

```

Removes the rich rule automatically after 15 minutes.

Because `192.0.2.10` is only being used as a safe syntax example here, this rule should not affect the course subnet.

---

## Step 34: Verify the IP-set rich rule

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

Look for:

```text

source ipset="practice-blocked"

```

---

## Step 35: Remove the IP-set rich rule

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --remove-rich-rule='rule family="ipv4" source ipset="practice-blocked" reject'

```

## What the command does

This removes the rule that uses the IP set.

Remove the rule before deleting the set that it references.

---

## Step 36: Remove the entry from the IP set

Run:

```bash

sudo firewall-cmd --ipset=practice-blocked --remove-entry=192.0.2.10

```

## What the command does

This removes the specified IP address from the selected IP set.

---

## Step 37: Delete the temporary IP set

Run:

```bash

sudo firewall-cmd --delete-ipset=practice-blocked

```

## What the command does

This deletes the runtime IP set named `practice-blocked`.

## Expected output

```text

success

```

Confirm that it is gone:

```bash

sudo firewall-cmd --get-ipsets

```

The name `practice-blocked` should no longer appear.

---

# Part 15: Final cleanup and verification

## Step 38: List all rich rules

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

Confirm that the practice ICMP and IP-set rules are gone.

Do not remove unrelated rules created by the teacher or required by another assignment.

---

## Step 39: List port-forwarding rules

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-forward-ports

```

Confirm that the temporary practice forwarding rule is gone.

Do not remove forwarding rules required by your homework.

---

## Step 40: List available IP sets

Run:

```bash

sudo firewall-cmd --get-ipsets

```

Confirm that:

```text

practice-blocked

```

is gone.

---

## Step 41: Display the complete active-zone configuration

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-all

```

Review:

```text

services

ports

forward-ports

icmp-blocks

rich rules

```

Make sure you did not leave unnecessary practice rules behind.

---

# Command summary

## Check firewalld

```bash

sudo firewall-cmd --state

```

## Find active zones

```bash

sudo firewall-cmd --get-active-zones

```

## Set the zone variable

```bash

ZONE=public

```

Replace `public` if necessary.

## Temporarily allow SSH for 15 minutes

```bash

sudo firewall-cmd --zone="$ZONE" --add-service=ssh --timeout=15m

```

## Inspect the zone

```bash

sudo firewall-cmd --zone="$ZONE" --list-all

```

## Read the rich-rule manual

```bash

man 5 firewalld.richlanguage

```

## Reject IPv4 ping requests from the course subnet

```bash

sudo firewall-cmd --zone="$ZONE" --add-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject' --timeout=15m

```

## List rich rules

```bash

sudo firewall-cmd --zone="$ZONE" --list-rich-rules

```

## Test from another VM

```bash

ping -c 4 YOUR_VM_IP

```

## Remove the ICMP rule

```bash

sudo firewall-cmd --zone="$ZONE" --remove-rich-rule='rule family="ipv4" source address="192.168.42.0/24" icmp-type name="echo-request" reject'

```

## Start a listener on port 8080

```bash

ncat -4 -l -k 8080

```

## Temporarily translate TCP port 80 to port 8080

```bash

sudo firewall-cmd --zone="$ZONE" --add-forward-port=port=80:proto=tcp:toport=8080 --timeout=15m

```

## List forwarding rules

```bash

sudo firewall-cmd --zone="$ZONE" --list-forward-ports

```

## Remove the forwarding rule

```bash

sudo firewall-cmd --zone="$ZONE" --remove-forward-port=port=80:proto=tcp:toport=8080

```

## List IP sets

```bash

sudo firewall-cmd --get-ipsets

```

## Create a temporary IP set

```bash

sudo firewall-cmd --new-ipset=practice-blocked --type=hash:ip

```

## Add an address

```bash

sudo firewall-cmd --ipset=practice-blocked --add-entry=192.0.2.10

```

## List its entries

```bash

sudo firewall-cmd --ipset=practice-blocked --get-entries

```

## Delete the IP set

```bash

sudo firewall-cmd --delete-ipset=practice-blocked

```

---

# Main concepts to remember

## Runtime rule

A runtime rule is active immediately but is not automatically stored as permanent configuration.

## Timeout

A timeout causes firewalld to remove a runtime rule automatically after the specified duration.

Example:

```text

--timeout=15m

```

means 15 minutes.

## Rich rule

A rich rule can match more specific properties such as:

- Source address.

- Destination address.

- Service.

- Port.

- Protocol.

- ICMP type.

- IP set.

It can then apply an action such as:

- `accept`

- `reject`

- `drop`

## Reject

Blocks matching traffic and sends an explicit rejection response.

## Drop

Silently discards matching traffic.

## IP set

A named collection of addresses or networks that can be referenced by firewall rules.

## Port translation

Changes the destination port of incoming traffic, such as:

```text

TCP port 80 -> TCP port 8080

```

## Important safety rule

During remote firewall practice:

1. Use runtime rules.

2. Add a timeout.

3. Keep SSH temporarily allowed.

4. Verify the active zone before adding rules.

5. Avoid `--permanent`.

6. Remove your temporary practice rules when finished.