- What is the difference between a network interface being up and having an IP address?

These are two separate things.
### Interface is up

The interface is enabled and ready to send/receive traffic.

Example:

```
ip link set eth0 up
```

The network card is active, but it may still have no IP address.

### Interface has an IP address

An address has been assigned:

```
192.168.1.10/24
```

Now the interface can participate in IP communication.

An interface can be:

```
UP + no IP
```

Use cases:

- waiting for DHCP
- layer-2 networking only

Or:

```
UP + IP assigned
```

which is normally needed for network communication.

- Explain what information a prefix such as `/24` provides.

The prefix length tells us **which bits belong to the network part of the address**.

Example:

```
192.168.1.10/24
```

means:

```
255.255.255.0
```

subnet mask.

The first 24 bits identify the network, the remaining bits identify hosts.

It determines:

- which addresses are on the same subnet
- which destinations can be reached directly
- which destinations require a router

- What may happen if a subnet mask is misconfigured on an interface?

The host may incorrectly decide whether another machine is local or remote.

Correct:

```
192.168.1.10/24
192.168.1.20/24
```

Host knows:

- same network
and sends directly.

If the mask is wrong:

```
192.168.1.10/30
```

the machine may think nearby hosts are on different networks and try to use a router.

Possible symptoms:

- unreachable hosts
- intermittent connectivity
- inability to reach some systems
- routing problems

- What is the purpose of a default route, and why does the Week 8 interface not need one?

**The default route** acts as a **"gateway of last resort"** that tells your computer where to send network traffic when the destination IP address does not match any specific local subnet in its routing table.

Usually this is the network's router.

Example:

```
default via 192.168.1.1
```

When accessing:

```
google.com
```

the system uses the default route.

### Why didn't the Week 8 interface need one?

Because communication was only within a local network.

If every destination is directly reachable on the same subnet, no router is needed.

A default route becomes necessary only when traffic must leave the local network.

- What is the difference between configuration made with `ip` and configuration stored by NetworkManager?

### Using `ip`

Example:

```
ip addr add 192.168.1.10/24 dev eth0
```

Changes take effect immediately.

However, they are usually temporary

and disappear after reboot or reconnect.

### NetworkManager

Stores network configuration persistently.

Example:

```
nmcli
```

or graphical tools.

Settings survive:

- reboot
- reconnect
- restart

`ip` changes the running configuration; NetworkManager stores and manages persistent configuration.

- What does it mean for a process to listen on a network port?

A listening process is waiting for incoming connections.

Example:

```
sshd listening on port 22
```

means the process is ready to accept SSH connections.

You can think of a listening port as an open door waiting for someone to knock.

- What is the difference between binding to `127.0.0.1`, one interface address, and `0.0.0.0`?

### `127.0.0.1`

Loopback only.

Example:

```
127.0.0.1:8080
```

Only programs on the same machine can connect.

External hosts cannot.

### Specific interface address

Example:

```
192.168.1.10:8080
```

Only connections arriving on that address are accepted.

### `0.0.0.0`

Means:

```
all local IPv4 addresses
```

The service listens on every interface.

Example:

```
127.0.0.1
192.168.1.10
10.0.0.5
```

all accepted.

- Can multiple processes listen on the same port?

Usually no. 

Only one process can bind to a particular IP address and port combination.

Example:

```
Process A -> 0.0.0.0:80
```

Then:

```
Process B -> 0.0.0.0:80
```

will usually fail with:

```
Address already in use
```

- Can multiple processes listen on the same port but on different addresses?

Yes.

Example:

```
Process A -> 127.0.0.1:8080
Process B -> 192.168.1.10:8080
```

This works because the complete binding is:

```
IP address + port
```

The addresses differ.

- Mention three pieces of information that can be obtained with `ss`.

The **`ss`** (Socket Statistics) command inspects network sockets on a Linux system and can show you **listening ports**, **active network connections**, and the **exact programs (processes) using those sockets**.

Example:

```
ss -tulpn
```
- **`-t` (TCP):** Shows TCP sockets.
- **`-u` (UDP):** Shows UDP sockets.
- **`-l` (Listening):** Displays only sockets that are actively listening for incoming connections (hiding active outbound connections).
- **`-p` (Processes):** Prints the program name and Process ID (`PID`) that owns each socket. Run with **`sudo`** to see processes owned by `root` or other users.
- **`-n` (Numeric):** Shows raw port numbers (like `:22` or `:80`) instead of translating them into service names (like `:ssh` or `:http`), which also makes the command run faster.

Local address and port:

```
0.0.0.0:22
```

### Connection state

```
LISTEN
ESTABLISHED
TIME-WAIT
```

### Owning process

```
users:(("sshd",pid=1234))
```

Other valid answers:

- Remote address
- Protocol (TCP/UDP)
- PID
- Process name

- What do a successful connection, `Connection refused`, and a timeout usually indicate?

### Successful connection

The host responded and a service accepted the connection.

- Network works
- Service is listening

### Connection refused

The destination host was reached, but no process is listening on that port.

Example:

- Host reachable ✓
- Service listening ✗

Often means:

- service stopped
- wrong port

### Timeout

No reply was received.

Often indicates:

- Packet blocked
- Host unreachable
- Firewall dropping traffic
- Network problem

Unlike "Connection refused", the system didn't receive a definite "no".

- In what order are `/etc/hosts` and DNS consulted on these systems, and where is that order configured?

On standard Linux systems, `/etc/hosts` is consulted first, followed by DNS, and that exact lookup order is configured on the **`hosts:`** line inside **`/etc/nsswitch.conf`**.

On most Linux systems:

```
/etc/hosts
↓
DNS
```

is checked first.

### Where is the order configured?

In:

```
/etc/nsswitch.conf
```

Example:

```
hosts: files dns
```

Meaning:

1. Check local files (`/etc/hosts`)
2. If not found, query DNS

If reversed:

```
hosts: dns files
```
- **`files`:** Tells the system to look inside local static files first—specifically **`/etc/hosts`**—for a matching hostname-to-IP mapping.
- **`dns`:** Tells the system to query external **Domain Name System (DNS)** servers (listed in `/etc/resolv.conf`) second, only if no match was found in `/etc/hosts`.

DNS would be consulted before `/etc/hosts`

If `/etc/hosts` contains:

```
127.0.0.1 example.com
```

then:

```
ping example.com
```

uses that entry and DNS is never queried.

