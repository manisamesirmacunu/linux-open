## 1. What this lesson wants us to learn

This week covers:

1. What the operating system and kernel do with network traffic.

2. How to inspect physical or link-layer connectivity with `ethtool`.

3. How Linux names network interfaces.

4. How to inspect IP addresses and routes using `ip`.

5. What binding, listening, and connecting to ports mean.

6. How to inspect sockets and ports using `ss`.

7. How NetworkManager stores and manages connection profiles.

8. How to use `nmcli`.

9. How hostnames, `/etc/hosts`, and DNS resolution work.

10. How to inspect DNS settings and query DNS using `dig`.

> [!warning]

> Run inspection commands freely, but do not change the active network connection over SSH unless the exercise explicitly requires it. A wrong IP address, route, or connection change can disconnect you from the VM.

---

# 2. Networking layers in Linux

A simplified model:

| Layer       | Examples           | Linux responsibility                                            |
| ----------- | ------------------ | --------------------------------------------------------------- |
| Application | SSH, HTTP, DNS     | Applications use sockets and protocols                          |
| Transport   | TCP, UDP           | Kernel manages ports, connections, retransmission, and delivery |
| Network     | IPv4, IPv6         | Kernel manages IP addresses and routing                         |
| Link        | Ethernet, MAC      | Kernel driver and network interface handle local network frames |
| Physical    | Cable, virtual NIC | Hardware or VM platform carries signals                         |

Applications normally do not directly control the network card. They ask the kernel to create sockets, bind addresses, listen, connect, send, and receive.

---

# 3. List network interfaces

```bash

ip link show

```

## What it does

Displays network interfaces and link-layer information.

Useful fields include:

- Interface index

- Interface name

- State such as `UP` or `DOWN`

- MTU

- MAC address

Short form:

```bash

ip link

```

List names only:

```bash

ls /sys/class/net

```

Typical names include:

```text

lo       loopback

enp1s0   Ethernet interface

ens3     Ethernet interface

eth0     traditional Ethernet name

```

Modern distributions use consistent interface naming based on hardware or firmware information. Red Hat documentation includes policies and schemes for consistent interface names. 【1-a7adb5】

---

# 4. Inspect one interface

First identify the interface:

```bash

ip -br link

```

## What it does

- `-br` requests brief output.

- Shows interface names, states, and MAC addresses.

Store the interface name if needed:

```bash

INTERFACE=ens3

```

Replace `ens3` with the actual interface on your VM.

Inspect it:

```bash

ip link show "$INTERFACE"

```

---

# 5. Inspect link connectivity with `ethtool`

```bash

sudo ethtool "$INTERFACE"

```

## What it does

Displays supported and active link settings, which may include:

- Link detected

- Speed

- Duplex mode

- Auto-negotiation

- Supported link modes

Look for:

```text

Link detected: yes

```

On a virtual machine, some fields may be unavailable or reported differently because the interface is virtual.

Show the driver:

```bash

sudo ethtool -i "$INTERFACE"

```

## What it does

Displays driver and device information.

NetworkManager connection profiles can also store certain `ethtool` settings. 【1-a7adb5】

---

# 6. Inspect IP addresses

```bash

ip address show

```

Short form:

```bash

ip addr

```

## What it does

Displays IPv4 and IPv6 addresses assigned to interfaces.

Brief form:

```bash

ip -br address

```

Show one interface:

```bash

ip address show dev "$INTERFACE"

```

Important fields:

```text

inet      IPv4 address

inet6     IPv6 address

/24       prefix length

scope     address scope

```

---

# 7. Inspect routes

```bash

ip route show

```

## What it does

Displays the IPv4 routing table.

A default route may look like:

```text

default via 192.0.2.1 dev ens3

```

This means traffic for destinations without a more specific route is sent to the gateway through that interface.

Inspect IPv6 routes:

```bash

ip -6 route show

```

Ask the kernel how it would reach an address:

```bash

ip route get 1.1.1.1

```

## What it does

Displays the route, source address, interface, and gateway the kernel would use.

It does not send a packet.

---

# 8. Temporarily change an interface with `ip`

The general commands are:

```bash

sudo ip link set dev INTERFACE up

sudo ip link set dev INTERFACE down

```

## What they do

- `up` enables the interface.

- `down` disables it.

> [!danger]

> Do not bring down the interface used by your SSH connection.

Add a temporary IP address:

```bash

sudo ip address add ADDRESS/PREFIX dev INTERFACE

```

Remove it:

```bash

sudo ip address del ADDRESS/PREFIX dev INTERFACE

```

Changes made directly with `ip` are generally runtime changes rather than persistent NetworkManager profile configuration.

Use these only with values supplied by the instructor.

---

# 9. Binding, listening, and connecting

## Binding

An application binds a socket to a local address and port.

Example concept:

```text

127.0.0.1:8080

```

This means only local connections can reach it.

Binding to:

```text

0.0.0.0:8080

```

means the application accepts IPv4 connections through any suitable local interface, subject to firewall and other controls.

## Listening

A TCP server listens for incoming connection requests.

## Connecting

A client connects from a local address and usually an automatically selected source port to a server's destination address and port.

A listening socket does not prove that the service is reachable remotely. Firewall rules, routing, interface binding, and network policy also matter.

---

# 10. Inspect listening ports with `ss`

```bash

ss -tuln

```

## What it does

- `ss` displays socket information.

- `-t` selects TCP.

- `-u` selects UDP.

- `-l` selects listening sockets.

- `-n` avoids translating port numbers into service names.

Show associated processes:

```bash

sudo ss -tulpn

```

Additional `-p` displays process information when permitted.

---

# 11. Inspect TCP connections

```bash

ss -tn

```

## What it does

Displays TCP sockets numerically.

Show established TCP connections:

```bash

ss -tn state established

```

Show listening TCP sockets:

```bash

ss -ltn

```

Filter by port:

```bash

ss -ltn 'sport = :22'

```

## What it does

Displays TCP listening sockets whose source or local port is 22.

---

# 12. Check NetworkManager

```bash

systemctl status NetworkManager --no-pager

```

## What it does

Displays whether NetworkManager is running.

Check only the active state:

```bash

systemctl is-active NetworkManager

```

Expected result:

```text

active

```

Red Hat documentation covers NetworkManager status, tools, connection creation, modification, and activation. 【2-9cba35】【3-96c0d8】

---

# 13. NetworkManager devices and connections

Show devices:

```bash

nmcli device status

```

## What it does

Displays:

- Device name

- Type

- State

- Active connection profile

Show all connection profiles:

```bash

nmcli connection show

```

Show only active profiles:

```bash

nmcli connection show --active

```

Important distinction:

- A **device** is the network interface.

- A **connection** is a stored configuration profile.

---

# 14. Inspect a connection profile

Find the active connection name:

```bash

nmcli -t -f NAME,DEVICE connection show --active

```

Inspect one profile:

```bash

nmcli connection show "CONNECTION_NAME"

```

Replace `CONNECTION_NAME` with the real profile name.

Show selected fields:

```bash

nmcli -f connection.id,connection.interface-name,ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns connection show "CONNECTION_NAME"

```

## What it does

Displays the connection name, interface, IPv4 configuration method, addresses, gateway, and DNS servers.

---

# 15. Inspect NetworkManager configuration files

```bash

sudo ls -la /etc/NetworkManager/system-connections/

```

## What it does

Lists saved system connection profiles.

Files commonly end with:

```text

.nmconnection

```

Inspect one safely:

```bash

sudo cat "/etc/NetworkManager/system-connections/PROFILE.nmconnection"

```

Replace the profile filename.

> [!warning]

> These files can contain sensitive connection information.

>

> Do not commit or publish them.

NetworkManager supports connection management through `nmcli`, interactive editing, and stored profiles. 【2-9cba35】【4-99659b】

---

# 16. Modify a connection using `nmcli`

It is safer to use `nmcli` than to manually edit a live profile.

Example syntax:

```bash

sudo nmcli connection modify "CONNECTION_NAME" ipv4.dns "1.1.1.1 8.8.8.8"

```

## What it does

Sets the profile's IPv4 DNS servers.

Set a static IPv4 configuration:

```bash

sudo nmcli connection modify "CONNECTION_NAME" \

ipv4.method manual \

ipv4.addresses "ADDRESS/PREFIX" \

ipv4.gateway "GATEWAY" \

ipv4.dns "DNS_SERVER"

```

Use only values supplied for your VM.

Apply the profile:

```bash

sudo nmcli connection up "CONNECTION_NAME"

```

> [!danger]

> Bringing up changed settings can disconnect SSH. Verify every address, gateway, and DNS value before applying.

Red Hat documentation includes creating, modifying, starting, and stopping connections with `nmcli`. 【2-9cba35】【5-02163e】

---

# 17. Edit a connection interactively

```bash

sudo nmcli connection edit "CONNECTION_NAME"

```

## What it does

Opens the interactive connection editor.

Useful commands inside:

```text

print

set ipv4.method auto

save

activate

quit

```

Use:

```text

help

```

to display available commands.

---

# 18. Check NetworkManager permissions

```bash

nmcli general permissions

```

Short form:

```bash

nmcli gen permissions

```

## What it does

Displays which NetworkManager operations the current user is permitted to perform.

Possible results include:

```text

yes

no

auth

```

`auth` means authorization may be requested.

---

# 19. Reload manually edited profiles

If the instructor specifically requires editing a `.nmconnection` file:

```bash

sudo vim "/etc/NetworkManager/system-connections/PROFILE.nmconnection"

```

After saving, set restrictive ownership and permissions:

```bash

sudo chown root:root "/etc/NetworkManager/system-connections/PROFILE.nmconnection"

sudo chmod 600 "/etc/NetworkManager/system-connections/PROFILE.nmconnection"

```

Reload profile files:

```bash

sudo nmcli connection reload

```

Then activate the relevant profile:

```bash

sudo nmcli connection up "CONNECTION_NAME"

```

Do not manually edit a live remote connection without a recovery plan.

---

# 20. Check the hostname

```bash

hostname

```

## What it does

Displays the system's current hostname.

Show detailed hostname information:

```bash

hostnamectl status

```

Show the fully qualified name if configured:

```bash

hostname -f

```

The result depends on local hostname and name-resolution configuration.

---

# 21. Inspect `/etc/hosts`

```bash

cat /etc/hosts

```

## What it does

Displays static hostname-to-address mappings.

Example format:

```text

127.0.0.1 localhost

192.0.2.10 server.example.test server

```

Here:

- `server.example.test` is a fully qualified name.

- `server` is a short alias.

Check resolution through the system resolver:

```bash

getent hosts localhost

```

```bash

getent hosts HOSTNAME

```

`getent` is useful because it follows the system's configured name-service order, which can include `/etc/hosts` and DNS.

---

# 22. Inspect name-service order

```bash

grep '^hosts:' /etc/nsswitch.conf

```

## What it does

Shows which sources are checked for hostname resolution and in what order.

A line might include sources such as:

```text

files

dns

myhostname

```

`files` refers to local files such as `/etc/hosts`.

---

# 23. Inspect DNS resolver configuration

```bash

cat /etc/resolv.conf

```

## What it does

Displays resolver settings such as:

```text

nameserver

search

options

```

Example:

```text

nameserver 192.0.2.53

search example.test

```

Important concepts:

- `nameserver` identifies a DNS resolver to query.

- `search` supplies suffixes that may be tried for short names.

On NetworkManager systems, `/etc/resolv.conf` may be generated automatically. Check:

```bash

ls -l /etc/resolv.conf

```

Do not manually edit a generated file unless the exercise specifically requires it.

Configuring a DNS server address does not guarantee that the server permits queries from your network.

---

# 24. Inspect DNS configuration through NetworkManager

```bash

nmcli device show "$INTERFACE" | grep -E 'IP4.DNS|IP6.DNS|IP4.DOMAIN|IP6.DOMAIN'

```

## What it does

Displays DNS servers and domains currently associated with the interface.

Inspect the profile's saved DNS settings:

```bash

nmcli -f ipv4.dns,ipv4.ignore-auto-dns,ipv6.dns,ipv6.ignore-auto-dns connection show "CONNECTION_NAME"

```

---

# 25. Query DNS using `dig`

Query an IPv4 address:

```bash

dig example.com A

```

## What it does

Requests the `A` record for the fully qualified domain name.

Query IPv6:

```bash

dig example.com AAAA

```

Query mail servers:

```bash

dig example.com MX

```

Show a short answer:

```bash

dig +short example.com A

```

Query a specific DNS server:

```bash

dig @DNS_SERVER example.com A

```

Replace `DNS_SERVER` with an authorized resolver address.

`dig` sends DNS queries directly. It does not necessarily use `/etc/hosts`, and short names may fail without a complete domain name or suitable search handling.

---

# 26. Compare `dig` and system resolution

System resolver:

```bash

getent hosts example.com

```

Direct DNS query:

```bash

dig +short example.com

```

## Difference

- `getent` follows the system's configured name-service order.

- `dig` queries DNS directly.

- A name present only in `/etc/hosts` can work with `getent` but not with `dig`.

Test with:

```bash

getent hosts localhost

dig localhost

```

The results may differ because `localhost` is commonly defined in `/etc/hosts`.

---

# 27. Basic connectivity checks

Check local addressing:

```bash

ip -br address

```

Check routing:

```bash

ip route

```

Test whether the gateway responds:

```bash

ping -c 4 GATEWAY_ADDRESS

```

Test DNS resolution:

```bash

getent hosts example.com

```

Test DNS directly:

```bash

dig +short example.com

```

Inspect listening ports:

```bash

sudo ss -tulpn

```

## Troubleshooting order

1. Is the interface up?

2. Does it have the expected IP address?

3. Is there a valid route?

4. Is the gateway reachable?

5. Does DNS resolution work?

6. Is the service listening on the expected port?

A failed ping does not always prove a host is down because ICMP may be filtered.

---

# 28. Compact practice sequence

```bash

# Interfaces and link layer

ip -br link

ip -br address

INTERFACE=YOUR_INTERFACE

sudo ethtool "$INTERFACE"

sudo ethtool -i "$INTERFACE"

# Routes

ip route

ip -6 route

ip route get 1.1.1.1

# Ports and sockets

ss -tuln

sudo ss -tulpn

ss -tn state established

# NetworkManager

systemctl status NetworkManager --no-pager

nmcli device status

nmcli connection show

nmcli connection show --active

nmcli general permissions

# Hostname and local resolution

hostname

hostnamectl status

cat /etc/hosts

grep '^hosts:' /etc/nsswitch.conf

getent hosts localhost

# DNS

cat /etc/resolv.conf

ls -l /etc/resolv.conf

nmcli device show "$INTERFACE" | grep -E 'IP4.DNS|IP6.DNS'

dig example.com A

dig +short example.com

```

---

# 29. Final checklist

## Interfaces and routing

- [ ] I understand which networking tasks are handled by applications and the kernel.

- [ ] I can list interfaces using `ip link`.

- [ ] I can inspect link status using `ethtool`.

- [ ] I can inspect IP addresses using `ip address`.

- [ ] I can inspect IPv4 and IPv6 routes.

- [ ] I can ask the kernel which route it would use.

## Ports

- [ ] I understand binding, listening, and connecting.

- [ ] I can list TCP and UDP listening sockets.

- [ ] I can display processes associated with sockets.

- [ ] I understand that a listening socket may still be blocked remotely.

## NetworkManager

- [ ] I understand the difference between a device and a connection profile.

- [ ] I can list devices and profiles with `nmcli`.

- [ ] I can inspect saved profile properties.

- [ ] I know where `.nmconnection` files are stored.

- [ ] I can check NetworkManager permissions.

- [ ] I know that applying a bad profile can disconnect SSH.

## DNS

- [ ] I can inspect the hostname.

- [ ] I understand `/etc/hosts`.

- [ ] I can inspect `/etc/resolv.conf`.

- [ ] I can inspect per-interface DNS settings in NetworkManager.

- [ ] I understand the difference between `getent` and `dig`.

- [ ] I know that `dig` normally expects a DNS name, preferably an FQDN.