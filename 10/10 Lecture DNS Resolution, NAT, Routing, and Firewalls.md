# More on Networking and Firewalls

## What this week's material wants you to understand

This week's material covers the following topics:

1. How Linux decides where to look when resolving a hostname.

2. How local files, mDNS, containers, and DNS participate in hostname resolution.

3. What NAT is and why it is used.

4. How to allow a Linux machine to route IPv4 packets between network interfaces.

5. The main concepts used by Linux firewalls.

6. The relationship between Netfilter, nftables, iptables, and firewalld.

7. How firewalld organizes rules into zones.

8. How to inspect active zones and their interfaces.

9. How to inspect the rules currently assigned to a zone.

10. How to open ports temporarily and permanently.

11. How to configure port forwarding.

12. The difference between dropping and rejecting network traffic.

13. How NetworkManager and firewalld work together.

---

# 1. Hostname Resolution

## What is hostname resolution?

Hostname resolution is the process of converting a hostname into an IP address.

For example, a program may need to convert:

```text

server.example.com

```

into an address such as:

```text

192.0.2.10

```

Linux can use several sources to perform this lookup, including:

- `/etc/hosts`

- mDNS

- locally managed containers

- DNS servers

The order in which these sources are checked is controlled by:

```text

/etc/nsswitch.conf

```

---

## The `/etc/nsswitch.conf` file

NSS means Name Service Switch.

The `/etc/nsswitch.conf` file tells Linux which sources should be used for different types of lookups.

These lookups can include:

- Hostnames

- User accounts

- Groups

- Networks

- Services

The `hosts:` line controls hostname resolution.

Example:

```text

hosts:          files mdns4_minimal [NOTFOUND=return] mymachines dns

```

Linux reads this line from left to right.

That means Linux tries the hostname-resolution methods in this order:

1. `files`

2. `mdns4_minimal`

3. `mymachines`

4. `dns`

---

## Command: Display the hostname-resolution order

Run this command inside the Linux VM:

```bash

grep '^hosts:' /etc/nsswitch.conf

```

### What the command is for

This command displays only the `hosts:` line from `/etc/nsswitch.conf`.

It lets you check the order Linux uses for hostname resolution.

### Breaking down the command

```text

grep

```

Searches text for a matching pattern.

```text

'^hosts:'

```

This is the search pattern.

- `^` means the beginning of a line.

- `hosts:` means the line must begin with the text `hosts:`.

```text

/etc/nsswitch.conf

```

This is the file being searched.

### Example output

```text

hosts:      files mdns4_minimal [NOTFOUND=return] mymachines dns

```

---

## Command: View the complete NSS configuration

Run:

```bash

cat /etc/nsswitch.conf

```

### What the command is for

This displays the complete contents of `/etc/nsswitch.conf`.

### Breaking down the command

```text

cat

```

Prints the contents of a file.

```text

/etc/nsswitch.conf

```

The file to display.

### When to use it

Use this when you want to inspect all configured lookup types, not only hostname resolution.

---

## Command: Open the NSS configuration safely

Run:

```bash

sudo nano /etc/nsswitch.conf

```

### What the command is for

This opens `/etc/nsswitch.conf` in the Nano text editor with administrative privileges.

### Breaking down the command

```text

sudo

```

Runs the following command with administrative privileges.

```text

nano

```

Opens the Nano text editor.

```text

/etc/nsswitch.conf

```

The file that Nano should open.

### Important warning

Do not change this file unless the exercise explicitly tells you to do so.

Incorrect changes can stop hostname resolution from working correctly.

### Nano controls

Save the file:

```text

Ctrl+O

```

Confirm the filename:

```text

Enter

```

Exit Nano:

```text

Ctrl+X

```

Exit without saving:

```text

Ctrl+X

N

```

---

## Meaning of the `hosts:` entries

### `files`

```text

files

```

This tells Linux to check the local `/etc/hosts` file.

View that file with:

```bash

cat /etc/hosts

```

Example content:

```text

127.0.0.1 localhost

192.168.42.50 course-vm

```

If an application tries to resolve `course-vm`, Linux can find its address in `/etc/hosts`.

Because `files` appears first, `/etc/hosts` is checked before mDNS or normal DNS.

---

### `mdns4_minimal`

```text

mdns4_minimal

```

This provides minimal multicast DNS resolution for IPv4.

mDNS is commonly used for names ending in:

```text

.local

```

For example:

```text

printer.local

```

Unlike normal DNS, mDNS can resolve names on the local network without requiring a traditional DNS server.

---

### `[NOTFOUND=return]`

```text

[NOTFOUND=return]

```

This is an action rule associated with the previous lookup method.

It means that when the lookup returns the `NOTFOUND` status, Linux should stop going through the remaining methods and return the result.

The exact effect depends on the status returned by the preceding NSS module.

This syntax is not a separate hostname source. It controls what Linux does after a lookup result.

---

### `mymachines`

```text

mymachines

```

This is used to resolve the names of local containers registered with `systemd-machined`.

It is mainly relevant when the machine runs local systemd-managed containers.

It is normally placed before `dns` so local container names can be resolved before querying an external DNS server.

---

### `dns`

```text

dns

```

This tells Linux to use configured DNS servers.

Because it is last in the example, Linux reaches normal DNS only after trying the earlier methods.

---

## Command: Test hostname resolution

Run:

```bash

getent hosts localhost

```

### What the command is for

This resolves `localhost` using the system's configured NSS resolution order.

Unlike tools that query DNS directly, `getent` follows `/etc/nsswitch.conf`.

### Breaking down the command

```text

getent

```

Retrieves entries using the system's configured name-service databases.

```text

hosts

```

Tells `getent` to perform a hostname lookup.

```text

localhost

```

The hostname to resolve.

### Example output

```text

::1 localhost

```

or:

```text

127.0.0.1 localhost

```

The exact output depends on the VM's IPv4 and IPv6 configuration.

---

## Command: Resolve another hostname

Use:

```bash

getent hosts HOSTNAME

```

Replace `HOSTNAME` with an actual hostname.

Example:

```bash

getent hosts example.com

```

If resolution is successful, the command prints one or more matching IP addresses.

No output normally means that the name could not be resolved through the configured NSS sources.

---

# 2. NAT

## What is NAT?

NAT means Network Address Translation.

NAT changes address or port information in network packets as they pass through a system.

It is commonly used for:

- Allowing private machines to access another network through one gateway.

- Translating private addresses into a public or external address.

- Redirecting traffic from one port to another port.

- Forwarding traffic to another machine.

- Hiding an internal network's addressing structure.

---

## Source NAT

Source NAT changes the source address of a packet.

For example:

```text

Private machine:

192.168.1.20

Gateway external address:

203.0.113.10

```

When the private machine sends traffic through the gateway, the gateway can replace:

```text

Source: 192.168.1.20

```

with:

```text

Source: 203.0.113.10

```

The gateway keeps track of the connection so that returning packets can be sent back to the correct internal machine.

---

## Destination NAT

Destination NAT changes the destination address or destination port.

For example, traffic arriving at:

```text

TCP port 80

```

can be translated to:

```text

TCP port 8080

```

This is a form of port forwarding.

The client connects to port 80, but the service actually listens on port 8080.

---

## NAT and routing are related but different

Routing determines where a packet should go.

NAT changes address or port information in the packet.

A Linux machine acting as a NAT gateway usually needs both:

1. IPv4 forwarding enabled.

2. Appropriate firewall and NAT rules.

---

# 3. Routing and IPv4 Forwarding

## What is routing?

Routing is the process of sending a packet toward its destination.

A normal host primarily receives packets addressed to itself and sends packets originating from itself.

A router can receive a packet on one interface and forward it out through another interface.

For example:

```text

Interface 1: Internal network

Interface 2: External network

```

A packet may enter through Interface 1 and leave through Interface 2.

---

## Command: Check the current IPv4 forwarding setting

Run:

```bash

sysctl net.ipv4.ip_forward

```

### What the command is for

This displays whether IPv4 packet forwarding is currently enabled.

### Breaking down the command

```text

sysctl

```

Reads or modifies kernel parameters while Linux is running.

```text

net.ipv4.ip_forward

```

The kernel parameter controlling IPv4 packet forwarding.

### Possible output when disabled

```text

net.ipv4.ip_forward = 0

```

The value `0` means forwarding is disabled.

### Possible output when enabled

```text

net.ipv4.ip_forward = 1

```

The value `1` means forwarding is enabled.

---

## Command: Enable IPv4 forwarding temporarily

Run:

```bash

sudo sysctl -w net.ipv4.ip_forward=1

```

### Important syntax correction

Use:

```text

net.ipv4.ip_forward=1

```

Do not put spaces around the equals sign.

This is incorrect:

```bash

sudo sysctl -w net.ipv4.ip_forward = 1

```

This is correct:

```bash

sudo sysctl -w net.ipv4.ip_forward=1

```

### What the command is for

This immediately tells the Linux kernel to forward IPv4 packets between network interfaces.

### Breaking down the command

```text

sudo

```

Runs the command with administrative privileges.

```text

sysctl

```

Inspects or changes kernel parameters.

```text

-w

```

Means write a new value.

```text

net.ipv4.ip_forward

```

The IPv4 forwarding parameter.

```text

=1

```

Sets the parameter to enabled.

### Expected output

```text

net.ipv4.ip_forward = 1

```

### Is this permanent?

No.

A change made using `sysctl -w` normally applies to the currently running system. It may be lost after a reboot unless it is also stored in a sysctl configuration file.

---

## Command: Disable IPv4 forwarding temporarily

Run:

```bash

sudo sysctl -w net.ipv4.ip_forward=0

```

### What the command is for

This immediately disables IPv4 forwarding.

The machine will no longer forward IPv4 packets between interfaces.

---

## Making IPv4 forwarding persistent

Create a dedicated sysctl configuration file:

```bash

sudo nano /etc/sysctl.d/99-ip-forward.conf

```

Add:

```text

net.ipv4.ip_forward=1

```

Save and exit Nano:

1. Press `Ctrl+O`.

2. Press `Enter`.

3. Press `Ctrl+X`.

### What this configuration does

The setting stored in `/etc/sysctl.d/99-ip-forward.conf` can be loaded during system startup.

This makes the intended value persistent instead of relying only on a temporary runtime change.

---

## Command: Load all system sysctl configuration files

Run:

```bash

sudo sysctl --system

```

### What the command is for

This reads and applies sysctl configuration files from the standard configuration locations.

This is the preferred command when the setting is placed in `/etc/sysctl.d/`.

### Expected output

The command normally prints the configuration files and settings it loads.

Look for a line similar to:

```text

net.ipv4.ip_forward = 1

```

---

## Command: Load `/etc/sysctl.conf`

Run:

```bash

sudo sysctl -p

```

### What the command is for

This loads kernel settings from:

```text

/etc/sysctl.conf

```

### Breaking down the command

```text

sysctl

```

Reads or changes kernel parameters.

```text

-p

```

Loads settings from a configuration file.

Without another filename, the default file is:

```text

/etc/sysctl.conf

```

### Important distinction

If you placed the setting in:

```text

/etc/sysctl.conf

```

use:

```bash

sudo sysctl -p

```

If you placed the setting in:

```text

/etc/sysctl.d/99-ip-forward.conf

```

use:

```bash

sudo sysctl --system

```

---

## Command: Load a specific sysctl file

Run:

```bash

sudo sysctl -p /etc/sysctl.d/99-ip-forward.conf

```

### What the command is for

This loads settings from one specific configuration file.

### When to use it

Use it when you want to apply only the file you just created instead of loading every sysctl configuration file.

---

## Command: Verify forwarding after loading the configuration

Run:

```bash

sysctl net.ipv4.ip_forward

```

Expected output:

```text

net.ipv4.ip_forward = 1

```

You can also check the kernel value directly:

```bash

cat /proc/sys/net/ipv4/ip_forward

```

Expected output:

```text

1

```

### What the direct command does

The file under `/proc/sys/` represents the currently active kernel setting.

- `0` means forwarding is disabled.

- `1` means forwarding is enabled.

---

# 4. Firewall Concepts

## What is a firewall?

A firewall examines network traffic and applies configured rules to it.

Depending on the rules, the firewall may:

- Accept traffic.

- Reject traffic.

- Drop traffic.

- Log traffic.

- Forward traffic.

- Translate addresses or ports.

- Mark traffic for later processing.

---

## Zones and interfaces

A firewalld zone represents a level of trust.

A network interface or source network can be assigned to a zone.

For example:

```text

public zone

```

may contain stricter rules for an untrusted public network.

```text

trusted zone

```

normally permits much more traffic.

A VM's network interface may be assigned to the `public` zone.

Rules added to `public` then apply to traffic associated with that zone.

---

## Zone-based rules versus sequential access lists

In a sequential access-control list, rules are generally processed as an ordered list.

With firewalld, configuration is organized around zones.

You first determine:

1. Which interface, connection, or source belongs to a zone.

2. Which services, ports, forwarding rules, and policies apply to that zone.

Rich rules can provide more specific matching and ordering when needed.

---

## Tables

A table groups rules according to a general purpose.

With nftables, examples can include tables used for:

- Packet filtering.

- NAT.

- Other packet-processing tasks.

The exact table structure depends on how the firewall rules are configured and managed.

---

## Chains

A chain is a collection of rules evaluated at a particular packet-processing point.

Conceptually, different chains can handle traffic that:

- Enters the local machine.

- Leaves the local machine.

- Passes through the machine.

- Requires address translation.

---

## Rules

A rule defines:

1. What traffic should be matched.

2. What action should be taken.

A rule may match:

- A source address.

- A destination address.

- A protocol.

- A source port.

- A destination port.

- A network interface.

- A connection state.

Example idea:

```text

Match TCP traffic arriving on port 80, then accept it.

```

---

## Policies

A policy describes how traffic should be handled, frequently between zones or when no more specific rule determines the result.

A policy is broader than a single port rule.

---

## Targets and actions

An action tells the firewall what to do when a rule matches.

Common actions include:

- `accept`

- `reject`

- `drop`

A zone target defines the default handling associated with traffic that reaches the zone's target behavior.

A zone and a target are not the same thing, even when similar names such as `drop` or `block` are used.

---

## Accept

Accept allows the matching traffic to continue.

Conceptually:

```text

Packet matches rule -> packet is allowed

```

---

## Reject

Reject blocks the traffic and sends a response indicating that it was refused or unreachable.

Conceptually:

```text

Packet matches rule -> packet is blocked -> rejection response is sent

```

From the client's perspective, the connection normally fails quickly.

---

## Drop

Drop silently discards the traffic.

Conceptually:

```text

Packet matches rule -> packet disappears -> no rejection response

```

From the client's perspective, the connection usually waits until it times out.

---

## Difference between drop and block zones

The `drop` zone silently discards incoming traffic that is not otherwise allowed.

The `block` zone rejects incoming traffic that is not otherwise allowed.

The central difference is:

```text

drop  -> no rejection response

block -> explicit rejection response

```

---

## Stateful firewall

A stateful firewall tracks network connections.

It can recognize traffic associated with an already established connection.

For example:

1. A client starts an allowed connection.

2. The firewall records the connection state.

3. Reply traffic associated with that connection can be recognized.

---

## Stateless firewall

A stateless firewall evaluates packets without using the history of the whole connection.

Each packet is considered primarily according to the rules and information available in that packet.

---

# 5. Linux Firewall Tool Layers

## Netfilter

Netfilter is the packet-processing framework in the Linux kernel.

It provides the kernel-level mechanisms used to:

- Filter packets.

- Translate network addresses.

- Modify packets.

- Make decisions about network traffic.

Netfilter itself is part of the kernel.

---

## nftables

nftables is a modern userspace interface and rules system for configuring Linux packet filtering.

The corresponding command is:

```bash

nft

```

Firewalld commonly uses nftables as its backend on modern systems.

---

## iptables

iptables is an older userspace command-line interface for managing Netfilter firewall behavior.

The command is:

```bash

iptables

```

Some current systems provide compatibility implementations in which iptables commands operate through an nftables-based backend.

---

## firewalld

Firewalld is a higher-level firewall-management service.

Its command-line client is:

```bash

firewall-cmd

```

Firewalld provides concepts such as:

- Zones.

- Services.

- Runtime configuration.

- Permanent configuration.

- Port rules.

- Rich rules.

- Forwarding rules.

- Policies.

A simplified relationship is:

```text

User

  |

  v

firewall-cmd

  |

  v

firewalld

  |

  v

nftables or another supported backend

  |

  v

Netfilter in the Linux kernel

```

---

# 6. Firewalld Commands

## Where to run these commands

Run the following commands inside the Linux VM.

Commands that inspect available information might work without `sudo`.

Commands that change firewall configuration normally require `sudo`.

---

## Command: Read the firewalld manual

Run:

```bash

man firewall-cmd

```

### What the command is for

This opens the manual page for `firewall-cmd`.

### Useful controls inside `man`

Move down:

```text

Down Arrow

```

Move up:

```text

Up Arrow

```

Move one page down:

```text

Space

```

Search:

```text

/word

```

For example:

```text

/forward-port

```

Move to the next search result:

```text

n

```

Quit:

```text

q

```

---

## Command: Display short command help

Run:

```bash

firewall-cmd --help

```

### What the command is for

This prints a list of supported command options.

Use it when you need a quick reminder without opening the full manual.

---

## Command: Check whether firewalld is running

Run:

```bash

sudo firewall-cmd --state

```

### What the command is for

This checks whether the firewalld daemon is running.

### Expected output

```text

running

```

If it is not running, the output or exit status indicates that firewalld is unavailable.

---

## Command: Check firewalld through systemd

Run:

```bash

sudo systemctl status firewalld --no-pager

```

### What the command is for

This displays detailed information about the firewalld service.

### Breaking down the command

```text

systemctl

```

Manages and inspects systemd services.

```text

status firewalld

```

Displays the status of the firewalld service.

```text

--no-pager

```

Prints the result directly instead of opening a separate pager.

### What to look for

```text

Active: active (running)

```

---

## Command: Start and enable firewalld

Run:

```bash

sudo systemctl enable --now firewalld

```

### What the command is for

This both starts firewalld immediately and enables it to start during future boots.

### Breaking down the command

```text

enable

```

Configures the service to start automatically during boot.

```text

--now

```

Also performs the relevant start action immediately.

```text

firewalld

```

The service being managed.

---

# 7. Firewalld Zones

## Command: List all available zones

Run:

```bash

sudo firewall-cmd --get-zones

```

### What the command is for

This displays the names of all zones available on the system.

### Example output

```text

block dmz drop external home internal public trusted work

```

This does not mean all of those zones are currently active.

It only shows that they are available.

---

## Command: Display the default zone

Run:

```bash

sudo firewall-cmd --get-default-zone

```

### What the command is for

This displays the default zone.

### Example output

```text

public

```

The default zone is used when a connection or interface has not been explicitly assigned another zone.

---

## Command: Display active zones

Run:

```bash

sudo firewall-cmd --get-active-zones

```

### What the command is for

This shows zones that currently have interfaces or sources assigned to them.

### Example output

```text

public

  interfaces: eth0

```

This means:

- `public` is an active zone.

- Network interface `eth0` belongs to the `public` zone.

The interface name might instead be something such as:

```text

ens3

```

or:

```text

enp1s0

```

---

## Command: Check which zone contains an interface

Run:

```bash

sudo firewall-cmd --get-zone-of-interface=eth0

```

### What the command is for

This displays the zone associated with `eth0`.

### Important

Replace `eth0` with the actual interface name from:

```bash

sudo firewall-cmd --get-active-zones

```

Example:

```bash

sudo firewall-cmd --get-zone-of-interface=ens3

```

---

## Command: List all settings in the default zone

Run:

```bash

sudo firewall-cmd --list-all

```

### What the command is for

This displays the configuration of the default zone.

### Possible information shown

- Target.

- Interfaces.

- Sources.

- Services.

- Ports.

- Protocols.

- Forwarding.

- Masquerading.

- Forward ports.

- Source ports.

- ICMP blocks.

- Rich rules.

---

## Command: List all settings in a specific zone

Run:

```bash

sudo firewall-cmd --zone=public --list-all

```

### What the command is for

This displays all runtime rules and settings assigned to the `public` zone.

### Breaking down the command

```text

--zone=public

```

Selects the `public` zone.

```text

--list-all

```

Displays all configuration categories for that zone.

### Important

If your active zone is not `public`, replace `public` with the actual zone.

Example:

```bash

sudo firewall-cmd --zone=internal --list-all

```

---

## Command: List the configuration of every zone

Run:

```bash

sudo firewall-cmd --list-all-zones

```

### What the command is for

This displays the runtime configuration of all available zones.

The output can be long.

---

# 8. Runtime and Permanent Configurations

## Runtime configuration

Runtime configuration is the firewall configuration currently active in memory.

A runtime-only change:

- Takes effect immediately.

- Is useful for testing.

- Can be lost after firewalld restarts or the machine reboots.

- Can be replaced when the permanent configuration is reloaded.

---

## Permanent configuration

Permanent configuration is stored on disk.

A permanent change:

- Survives a reboot.

- Does not necessarily become active immediately.

- Usually requires a reload before it appears in the runtime configuration.

---

## Safe configuration approach

A useful approach is:

1. Make a runtime change.

2. Test that it works.

3. Save the tested runtime configuration permanently.

This reduces the risk of permanently saving a broken firewall rule.

---

# 9. Opening a Port

## Command: Open TCP port 80 temporarily

Run:

```bash

sudo firewall-cmd --zone=public --add-port=80/tcp

```

### What the command is for

This permits incoming TCP traffic to port 80 in the runtime configuration of the `public` zone.

### Breaking down the command

```text

--zone=public

```

Selects the `public` zone.

```text

--add-port=80/tcp

```

Allows destination port 80 using TCP.

### Expected output

```text

success

```

### Is it permanent?

No.

Because the command does not contain `--permanent`, the rule affects only the runtime configuration.

---

## Command: Confirm port 80 is allowed at runtime

Run:

```bash

sudo firewall-cmd --zone=public --query-port=80/tcp

```

### What the command is for

This checks whether TCP port 80 is currently allowed in the runtime configuration.

### Possible output

```text

yes

```

The port is allowed.

```text

no

```

The port is not allowed.

---

## Command: Open TCP port 80 permanently

Run:

```bash

sudo firewall-cmd --permanent --zone=public --add-port=80/tcp

```

### What the command is for

This stores a rule permitting TCP port 80 in the permanent configuration.

### Breaking down the command

```text

--permanent

```

Modifies the stored permanent configuration instead of only the running configuration.

```text

--zone=public

```

Selects the `public` zone.

```text

--add-port=80/tcp

```

Adds TCP port 80.

### Does it become active immediately?

Not necessarily.

Reload firewalld to make the permanent configuration become the runtime configuration.

---

## Command: Reload firewalld

Run:

```bash

sudo firewall-cmd --reload

```

### What the command is for

This reloads the firewall and applies the permanent configuration to the runtime configuration.

### Important effect

Runtime-only changes that were not saved permanently can be lost when the permanent configuration is reloaded.

### Expected output

```text

success

```

---

## Command: List allowed ports

Run:

```bash

sudo firewall-cmd --zone=public --list-ports

```

### What the command is for

This displays ports explicitly permitted in the runtime configuration of the selected zone.

### Example output

```text

80/tcp 8080/tcp

```

---

## Command: List permanently allowed ports

Run:

```bash

sudo firewall-cmd --permanent --zone=public --list-ports

```

### What the command is for

This displays the ports stored in the permanent configuration.

Comparing this output with the runtime output can reveal whether the two configurations are different.

---

## Command: Remove TCP port 80 temporarily

Run:

```bash

sudo firewall-cmd --zone=public --remove-port=80/tcp

```

### What the command is for

This removes TCP port 80 from the runtime configuration.

It does not remove a separate permanent rule.

---

## Command: Remove TCP port 80 permanently

Run:

```bash

sudo firewall-cmd --permanent --zone=public --remove-port=80/tcp

```

Then apply the permanent configuration:

```bash

sudo firewall-cmd --reload

```

### What these commands do

The first command deletes the rule from the permanent configuration.

The second makes that permanent change active.

---

# 10. Saving Tested Runtime Rules

## Command: Save the runtime configuration permanently

Run:

```bash

sudo firewall-cmd --runtime-to-permanent

```

### What the command is for

This saves the current runtime configuration as the permanent configuration.

### When to use it

Use it after:

1. Adding and testing runtime rules.

2. Confirming that network access still works.

3. Confirming that the intended service is reachable.

### Important warning

This operation copies the current runtime configuration into the permanent configuration.

Make sure the runtime rules are correct before using it.

---

# 11. Firewalld Services

## What is a firewalld service?

A firewalld service is a named definition containing one or more ports and protocols associated with a network service.

For example, the `http` service normally represents HTTP traffic.

Using a service name can be easier to understand than manually specifying individual ports.

---

## Command: List available service definitions

Run:

```bash

sudo firewall-cmd --get-services

```

### What the command is for

This lists the service definitions known to firewalld.

The output may include names such as:

```text

ssh http https dns

```

---

## Command: List services allowed in a zone

Run:

```bash

sudo firewall-cmd --zone=public --list-services

```

### What the command is for

This displays the named services currently allowed in the runtime configuration of the `public` zone.

---

## Command: Allow HTTP temporarily

Run:

```bash

sudo firewall-cmd --zone=public --add-service=http

```

### What the command is for

This allows the ports and protocols defined by the firewalld `http` service in the runtime configuration.

---

## Command: Allow HTTP permanently

Run:

```bash

sudo firewall-cmd --permanent --zone=public --add-service=http

```

Then reload:

```bash

sudo firewall-cmd --reload

```

### What these commands do

The first stores the service rule permanently.

The second applies the permanent configuration.

---

## Command: Remove the HTTP service permanently

Run:

```bash

sudo firewall-cmd --permanent --zone=public --remove-service=http

```

Then run:

```bash

sudo firewall-cmd --reload

```

---

# 12. Port Forwarding

## What is port forwarding?

Port forwarding changes where incoming traffic is delivered.

Example:

```text

Incoming TCP port: 80

Forwarded TCP port: 8080

```

A client connects to port 80, but the traffic is redirected to port 8080.

The service itself can listen on port 8080.

---

## Command: Add a temporary same-machine port-forwarding rule

Run:

```bash

sudo firewall-cmd --zone=public --add-forward-port=port=80:proto=tcp:toport=8080

```

### What the command is for

This redirects incoming TCP traffic from port 80 to port 8080.

### Breaking down the command

```text

--zone=public

```

Selects the zone.

```text

--add-forward-port=

```

Adds a forwarding rule.

```text

port=80

```

Matches traffic arriving on port 80.

```text

proto=tcp

```

Matches the TCP protocol.

```text

toport=8080

```

Redirects the traffic to port 8080.

### Is it permanent?

No.

Without `--permanent`, it is a runtime rule.

---

## Command: Add a permanent port-forwarding rule

Run:

```bash

sudo firewall-cmd --permanent --zone=public --add-forward-port=port=80:proto=tcp:toport=8080

```

Then apply it:

```bash

sudo firewall-cmd --reload

```

### What these commands do

The first stores the port-forwarding rule permanently.

The second loads the permanent configuration into the runtime firewall.

---

## Command: List active port-forwarding rules

Run:

```bash

sudo firewall-cmd --zone=public --list-forward-ports

```

### What the command is for

This displays active port-forwarding rules in the runtime configuration.

### Example output

```text

port=80:proto=tcp:toport=8080:toaddr=

```

An empty `toaddr` means no separate destination address was specified.

---

## Command: List permanent port-forwarding rules

Run:

```bash

sudo firewall-cmd --permanent --zone=public --list-forward-ports

```

### What the command is for

This displays the port-forwarding rules stored in the permanent configuration.

---

## Command: Remove a temporary forwarding rule

Run:

```bash

sudo firewall-cmd --zone=public --remove-forward-port=port=80:proto=tcp:toport=8080

```

### What the command is for

This removes the matching forwarding rule from the runtime configuration.

---

## Command: Remove a permanent forwarding rule

Run:

```bash

sudo firewall-cmd --permanent --zone=public --remove-forward-port=port=80:proto=tcp:toport=8080

```

Then reload:

```bash

sudo firewall-cmd --reload

```

---

## Forwarding to another IP address

The syntax for forwarding to another address includes `toaddr`.

General form:

```bash

sudo firewall-cmd --zone=ZONE --add-forward-port=port=INCOMING_PORT:proto=PROTOCOL:toport=DESTINATION_PORT:toaddr=DESTINATION_IP

```

Example:

```bash

sudo firewall-cmd --zone=public --add-forward-port=port=80:proto=tcp:toport=8080:toaddr=192.168.42.50

```

### Meaning

Traffic arriving at TCP port 80 is forwarded to:

```text

192.168.42.50:8080

```

Forwarding traffic to another machine can require additional routing, forwarding, and firewall configuration.

---

# 13. Checking Listening Ports

## Important distinction

Opening a firewall port does not start a service.

These are two separate requirements:

1. A program must listen on the port.

2. The firewall must permit or forward the traffic.

If port 8080 is allowed but no service listens on port 8080, a connection still cannot be handled by an application.

---

## Command: List listening TCP sockets

Run:

```bash

sudo ss -ltnp

```

### What the command is for

This displays listening TCP sockets and, when available, the programs using them.

### Breaking down the options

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

Displays numerical addresses and ports instead of resolving service names.

```text

-p

```

Attempts to display the process using each socket.

---

## Command: Check for a listener on port 8080

Run:

```bash

sudo ss -ltnp | grep ':8080'

```

### What the command is for

This filters the listening TCP socket list for entries containing port 8080.

### Breaking down the command

```text

|

```

The pipe sends the output of the command on the left into the command on the right.

```text

grep ':8080'

```

Displays lines containing `:8080`.

### Result interpretation

If output appears, a process is probably listening on port 8080.

If no output appears, no matching listening TCP socket was found.

---

# 14. Network Interfaces and NetworkManager

## Why NetworkManager matters

NetworkManager manages network connections and interfaces.

Firewalld can associate NetworkManager connections with firewall zones.

This helps ensure that an interface is placed into the intended zone when its connection is activated.

---

## Command: List NetworkManager devices

Run:

```bash

nmcli device status

```

### What the command is for

This displays network devices and their current NetworkManager status.

### Information shown may include

- Device name.

- Device type.

- State.

- Active connection name.

### Example

```text

DEVICE  TYPE      STATE      CONNECTION

ens3    ethernet  connected  System ens3

lo      loopback  connected  lo

```

---

## Command: List NetworkManager connections

Run:

```bash

nmcli connection show

```

### What the command is for

This displays connection profiles known to NetworkManager.

### Important distinction

A device is a network interface such as:

```text

ens3

```

A connection is a NetworkManager configuration profile associated with a device.

---

## Command: Display detailed information about an active connection

First identify the connection name:

```bash

nmcli connection show

```

Then run:

```bash

nmcli connection show "CONNECTION_NAME"

```

Example:

```bash

nmcli connection show "System ens3"

```

### What the command is for

This displays detailed settings stored in the selected NetworkManager connection profile.

The quotation marks are important when the connection name contains spaces.

---

## Command: Display a connection's firewalld zone

Run:

```bash

nmcli -g connection.zone connection show "CONNECTION_NAME"

```

Example:

```bash

nmcli -g connection.zone connection show "System ens3"

```

### What the command is for

This prints the firewalld zone explicitly assigned to that NetworkManager connection.

### Breaking down the command

```text

-g connection.zone

```

Requests only the value of the `connection.zone` property.

```text

connection show

```

Reads a NetworkManager connection profile.

```text

"CONNECTION_NAME"

```

The name of the profile.

If the command prints nothing, the profile may not have an explicit zone stored in that property.

---

## Command: Assign a NetworkManager connection to the public zone

General form:

```bash

sudo nmcli connection modify "CONNECTION_NAME" connection.zone public

```

Example:

```bash

sudo nmcli connection modify "System ens3" connection.zone public

```

### What the command is for

This stores `public` as the firewalld zone for the selected NetworkManager connection.

### Breaking down the command

```text

connection modify

```

Changes a stored NetworkManager connection profile.

```text

"System ens3"

```

The connection profile being modified.

```text

connection.zone public

```

Sets its zone property to `public`.

### Important warning

Changing or reactivating a network connection over SSH can interrupt your SSH session.

Do not reactivate the connection remotely unless you understand the risk and have a recovery method.

---

## Command: Check the interface's effective firewalld zone

Run:

```bash

sudo firewall-cmd --get-active-zones

```

You can also query a specific interface:

```bash

sudo firewall-cmd --get-zone-of-interface=ens3

```

Replace `ens3` with the real interface name.

---

# 15. Useful Firewalld Verification Commands

## Check whether firewalld is running

```bash

sudo firewall-cmd --state

```

## Show active zones and interfaces

```bash

sudo firewall-cmd --get-active-zones

```

## Show the default zone

```bash

sudo firewall-cmd --get-default-zone

```

## Show all runtime settings for the public zone

```bash

sudo firewall-cmd --zone=public --list-all

```

## Show all permanent settings for the public zone

```bash

sudo firewall-cmd --permanent --zone=public --list-all

```

## Show runtime ports

```bash

sudo firewall-cmd --zone=public --list-ports

```

## Show permanent ports

```bash

sudo firewall-cmd --permanent --zone=public --list-ports

```

## Show runtime services

```bash

sudo firewall-cmd --zone=public --list-services

```

## Show runtime forwarding rules

```bash

sudo firewall-cmd --zone=public --list-forward-ports

```

## Show permanent forwarding rules

```bash

sudo firewall-cmd --permanent --zone=public --list-forward-ports

```

## Reload permanent configuration

```bash

sudo firewall-cmd --reload

```

## Save the current runtime configuration permanently

```bash

sudo firewall-cmd --runtime-to-permanent

```

---

# 16. Suggested Practice Sequence

The following sequence lets you inspect the VM before changing anything.

## Step 1: Check firewalld

```bash

sudo firewall-cmd --state

```

Purpose:

Confirm that firewalld is running.

---

## Step 2: Identify the active zone and interface

```bash

sudo firewall-cmd --get-active-zones

```

Purpose:

Find the zone and network interface currently in use.

---

## Step 3: Inspect that zone

If the active zone is `public`, run:

```bash

sudo firewall-cmd --zone=public --list-all

```

Purpose:

See the current services, ports, forwarding rules, and other settings.

---

## Step 4: Add a temporary test port

```bash

sudo firewall-cmd --zone=public --add-port=8080/tcp

```

Purpose:

Temporarily allow incoming TCP traffic to port 8080.

---

## Step 5: Verify the rule

```bash

sudo firewall-cmd --zone=public --query-port=8080/tcp

```

Expected output:

```text

yes

```

---

## Step 6: List allowed ports

```bash

sudo firewall-cmd --zone=public --list-ports

```

The output should include:

```text

8080/tcp

```

---

## Step 7: Check whether a program listens on the port

```bash

sudo ss -ltnp | grep ':8080'

```

Purpose:

Determine whether an application actually listens on port 8080.

Remember that allowing a port does not create a listener.

---

## Step 8: Remove the temporary test rule

```bash

sudo firewall-cmd --zone=public --remove-port=8080/tcp

```

Purpose:

Remove the runtime rule after testing.

---

## Step 9: Confirm removal

```bash

sudo firewall-cmd --zone=public --query-port=8080/tcp

```

Expected output:

```text

no

```

---

# 17. Common Mistakes

## Mistake 1: Using spaces around `=` with `sysctl -w`

Incorrect:

```bash

sudo sysctl -w net.ipv4.ip_forward = 1

```

Correct:

```bash

sudo sysctl -w net.ipv4.ip_forward=1

```

---

## Mistake 2: Assuming a permanent rule is active immediately

This stores the rule:

```bash

sudo firewall-cmd --permanent --zone=public --add-port=80/tcp

```

This applies the permanent configuration:

```bash

sudo firewall-cmd --reload

```

---

## Mistake 3: Assuming a runtime rule survives a reboot

This is runtime-only:

```bash

sudo firewall-cmd --zone=public --add-port=80/tcp

```

It can be lost when firewalld restarts or reloads.

---

## Mistake 4: Adding a rule to the wrong zone

Always identify the active zone first:

```bash

sudo firewall-cmd --get-active-zones

```

A rule in an inactive or unrelated zone may not affect traffic arriving through your actual network interface.

---

## Mistake 5: Confusing an open firewall port with a listening service

This permits traffic:

```bash

sudo firewall-cmd --zone=public --add-port=8080/tcp

```

It does not start an application on port 8080.

Check for a listener with:

```bash

sudo ss -ltnp | grep ':8080'

```

---

## Mistake 6: Forgetting that reload can remove runtime-only changes

Running:

```bash

sudo firewall-cmd --reload

```

replaces the runtime configuration with the permanent configuration.

A runtime-only rule may disappear.

---

## Mistake 7: Editing NetworkManager remotely without considering SSH

Reactivating or changing the active network connection can interrupt the network and disconnect SSH.

Before changing an active connection, ensure that you know:

- Which interface is being used.

- Which connection profile controls it.

- Which zone it should use.

- How to recover if the connection is lost.

---

# 18. Quick Summary

## Hostname resolution

The `hosts:` line in `/etc/nsswitch.conf` determines hostname-resolution order.

Example:

```text

hosts: files mdns4_minimal [NOTFOUND=return] mymachines dns

```

Check it with:

```bash

grep '^hosts:' /etc/nsswitch.conf

```

Test resolution with:

```bash

getent hosts HOSTNAME

```

---

## IPv4 forwarding

Check it:

```bash

sysctl net.ipv4.ip_forward

```

Enable it temporarily:

```bash

sudo sysctl -w net.ipv4.ip_forward=1

```

Store it persistently:

```text

net.ipv4.ip_forward=1

```

in:

```text

/etc/sysctl.d/99-ip-forward.conf

```

Load all sysctl configuration:

```bash

sudo sysctl --system

```

---

## Firewalld layers

```text

firewall-cmd -> firewalld -> nftables/backend -> Netfilter kernel framework

```

---

## Active zones

```bash

sudo firewall-cmd --get-active-zones

```

---

## List zone configuration

```bash

sudo firewall-cmd --zone=public --list-all

```

---

## Temporarily open a port

```bash

sudo firewall-cmd --zone=public --add-port=80/tcp

```

---

## Permanently open a port

```bash

sudo firewall-cmd --permanent --zone=public --add-port=80/tcp

sudo firewall-cmd --reload

```

---

## Add port forwarding

```bash

sudo firewall-cmd --permanent --zone=public --add-forward-port=port=80:proto=tcp:toport=8080

sudo firewall-cmd --reload

```

---

## Check listening TCP ports

```bash

sudo ss -ltnp

```

---

## Drop versus reject

```text

drop   = discard silently

reject = block and send a rejection response

```

---

## Runtime versus permanent

```text

Runtime configuration:

- Active immediately

- Useful for testing

- Can disappear after reload, restart, or reboot

Permanent configuration:

- Stored on disk

- Survives reboot

- Normally requires firewall-cmd --reload to become active

```