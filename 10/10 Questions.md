
- Explain the relationship between netfilter, nftables, and firewalld.

Think of them as three layers:

```
firewalld
↓
nftables
↓
netfilter
```

### Netfilter

Netfilter is the **firewall framework built into the Linux kernel**.

It is the component that actually:

- examines packets
- accepts packets
- drops packets
- performs NAT

Netfilter does the real work.

### nftables

`nftables` is the modern userspace tool used to configure Netfilter.

It provides rules such as:

```
nft add rule ...
```

Instead of editing kernel firewall behavior directly, you configure it through nftables.

### firewalld

`firewalld` is a higher-level firewall management tool.

Instead of writing nftables rules manually, you work with concepts such as:

- Zones
- Services
- Ports

Example:

```
firewall-cmd --add-service=ssh
```

Firewalld then creates the necessary nftables rules, which configure Netfilter.

- **Netfilter** = firewall engine inside the kernel.
- **nftables** = rule system used to configure Netfilter.
- **firewalld** = user-friendly firewall manager that configures nftables.

- How does firewalld decide which zone handles an incoming packet?

Firewalld first checks whether the packet arrived on:

- an interface assigned to a zone
- a source network assigned to a zone

Example:

```
eth0 → public zone
eth1 → internal zone
```

A packet arriving on `eth0` is handled by the **public** zone.

If no more specific match exists, firewalld uses the **default zone**.

A packet is matched to a zone based on its source address or incoming interface. If no match exists, the default zone is used.

- Explain the concepts of zone and target.

### Zone

A zone is a collection of firewall rules representing a trust level.

Examples:

- public
- home
- internal
- trusted
- drop

Each zone can allow:

- services
- ports
- protocols

Example:

```
home:
	SSH allowed
	HTTP allowed
```
### Target

The target defines what happens to packets that do not match an explicit allow rule.

Common targets:

```
ACCEPT
DROP
REJECT
default
```

Think of the target as the zone's "fallback decision".

- A **zone** groups firewall rules and represents a trust level.
- A **target** determines what happens to packets that don't match any specific rule.

- What is the difference between the _"default zone"_ and a zone whose target is `default`?

These are completely different meanings of "default".

### Default zone

Example:

```
public
```

configured as:

```
DefaultZone=public
```

This answers:

> Which zone is used if no zone assignment matches?

### Target = default

This answers:

> What should this zone do with packets that don't match any service or port rule?

A target of:

```
default
```

means firewalld uses its standard zone behavior rather than forcing ACCEPT, DROP, or REJECT.

- **Default zone** = zone used when no zone matches a packet.
- **Target=default** = fallback action within a particular zone.

- How does the zone target affect services and ports listed in said zone?

Services and ports that are explicitly allowed are still allowed.

Example:

```
Service: SSH
Port 22
```

remains accessible.

The target mainly affects traffic that **does not match** one of those allowed rules.

### Example: target=DROP

```
SSH → allowed
Everything else → dropped
```

### Example: target=REJECT

```
SSH → allowed
Everything else → rejected
```

### Example: target=ACCEPT

```
SSH → allowed
Everything else → accepted
```

The target only affects packets that do not match an explicit service, port, or rule in the zone.

- What (modest) security benefit(s) can dropping ICMP traffic have over rejecting it? What advantages can rejecting it explicitly bring? Explain in which cases you would choose one over the other.

### DROP

The firewall silently ignores the packet.

```
Client: Hello?
Firewall: ...
```

The sender receives no reply.

Effects:

- Host appears less responsive.
- Makes simple scanning slightly harder.
- Attacker cannot immediately distinguish between:
    - host down
    - packet filtered
    - network problem

### REJECT

The firewall actively replies.

Example:

```
ICMP destination unreachable
```

or

```
connection refused
```

The sender immediately knows access is denied.

### Security benefit of DROP

A small amount of information is hidden.

Attackers receive less feedback.

However, this is generally only a modest benefit.

### Advantages of REJECT

Users and administrators get immediate feedback.

Connections fail quickly instead of waiting for timeouts.

This makes:

- troubleshooting easier
- applications fail faster
- legitimate users get clearer error messages

### When would you choose each?

#### Choose DROP when:

You want to reveal as little information as possible.

Examples:

- Internet-facing firewall
- Untrusted network
- Security-sensitive systems

#### Choose REJECT when:

You want quick feedback and easier troubleshooting.

Examples:

- Internal networks
- Corporate environments
- Administrative services

- **DROP** silently discards traffic, providing a small security benefit by revealing less information.
- **REJECT** explicitly informs the sender that access is denied, making troubleshooting and connection handling faster.
- DROP is often preferred on hostile networks; REJECT is often preferred on trusted internal networks.

- Describe a usecase for IP sets in firewall frontends (e.g. in firewalld) and what benefit it brings over the naive approach.
### Use case

Suppose you want to allow SSH access from **500 company IP addresses**.

If you create 500 separate firewall rules:

```
Allow 192.0.2.1
Allow 192.0.2.2
Allow 192.0.2.3
...
```

This becomes:

- harder to manage
- slower to process
- more error-prone

### IP set approach

Create one IP set:

```
company_offices
```

containing all 500 addresses.

Then create one firewall rule:

```
Allow SSH from company_offices
```

### Benefits

- Easier administration
- Fewer firewall rules
- Better performance
- Add/remove addresses without changing firewall rules

An IP set allows many IP addresses or networks to be grouped together and referenced by a single firewall rule. This is easier to manage and more efficient than creating a separate rule for each address.

- Why can an established connection continue working after a firewall rule blocks new connections?

Modern firewalls are **stateful**.

They track connection state:

```
NEW
ESTABLISHED
RELATED
```

Example:

1. SSH connection already exists.
2. Firewall rule is added blocking new SSH connections.
3. Existing SSH session continues working.

Because the connection is already marked as **ESTABLISHED**, and stateful firewall rules usually allow established traffic.

Only new connection attempts are blocked.

A stateful firewall tracks existing connections. Blocking new connections only affects packets in the NEW state; packets belonging to already established connections are usually still allowed.

- A port is allowed through Firewalld for a source. What could cause connections to that port to still fail?

Allowing a port in the firewall is only one requirement.

Other possible causes:

### No service is listening

Example:

```
ss -tln
```

shows nothing on port 8080.

The firewall allows it, but nothing accepts the connection.

### Service bound to wrong address

Example:

```
127.0.0.1:8080
```

The service only accepts local connections.

Remote clients cannot connect.

### Routing problems

Packets may never reach the host or responses may not return correctly.

### Wrong zone

Traffic may arrive through an interface assigned to a different zone.

### SELinux restrictions

On RHEL systems, SELinux may block access even if the firewall allows it.

Connections can still fail if no process is listening, the service is bound to the wrong address, routing is incorrect, the wrong firewall zone is being used, or another security mechanism such as SELinux blocks access.

- When is IP forwarding required, and why is it not necessarily required for redirecting one local port to another?

Required when the machine acts as a router. **IP forwarding** is a network setting that allows a Linux computer with multiple network interfaces to act like a **router**, passing network packets received on one network interface out through another interface toward their final destination.

Example:

```
Network A
↓
Linux Host
↓
Network B
```

The machine receives packets on one interface and forwards them out another.

### Local port redirection

Example:

```
Port 80 → Port 8080
```

on the same host.

The packet never needs to be forwarded to another machine.

The kernel simply rewrites the destination port locally and delivers it to another local socket.

IP forwarding is required when packets must pass through a host to another network. Redirecting one local port to another usually stays on the same machine and therefore does not require routing or IP forwarding.

- Why can assigning a source to the `block` zone affect SSH as well as ping?
**NOTE**: A **source** is the **origin of incoming network traffic**—most commonly a specific **IP address** (like `192.168.10.50`) or an **entire IP subnet** (like `10.0.1.0/24`)—that is trying to connect to your server.

The block zone does not target only ICMP.

It applies to **all traffic from that source**.

Example:

- Client → SSH (TCP)
- Client → Ping (ICMP)
- Client → HTTP (TCP)

If the source is assigned to the block zone: All may be blocked.

So SSH fails for the same reason ping fails.

The block zone applies firewall policy to all traffic from the matching source, not only ICMP. Therefore protocols such as SSH, HTTP, and ping can all be blocked.

- In RHEL 9 and derivates, what other software/daemon other than Firewalld manages the association of network interfaces to firewall zones?

NetworkManager.

NetworkManager can store the zone associated with a network connection.

Example:

```
nmcli connection show
```
- The **`nmcli`** command (short for **NetworkManager Command-Line Interface**) is the primary terminal tool used to view, create, edit, enable, and troubleshoot network connections and hardware devices on modern Linux systems.

or

```
nmcli connection modify ... connection.zone public
```

When the connection becomes active, NetworkManager informs Firewalld which zone should be associated with that interface.

In RHEL 9, **NetworkManager** commonly manages the association between network interfaces and Firewalld zones. When a connection is activated, NetworkManager applies the configured zone assignment to Firewalld.