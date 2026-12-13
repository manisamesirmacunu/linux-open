## 1. What the instructions want from us

There is no homework this week.

During the practice session, we need to:

1. Inspect network interfaces using `nmcli`.

2. Understand the difference between:

   - A network device

   - A NetworkManager connection profile

3. Inspect the routing table with `ip route`.

4. Ask Linux which route it would use for a specific destination.

5. Use `tmux` with two side-by-side terminal panes.

6. Use Netcat to communicate with a classmate.

7. Use `ss` to verify:

   - Which port is listening

   - What changes after a connection is established

8. Avoid changing IP addresses because OpenStack's anti-spoofing controls may reject unapproved addressing.

> [!warning]

> Do not change the VM's IP address, subnet mask, gateway, or active NetworkManager profile unless the instructor explicitly tells you to.

>

> A wrong change may disconnect your VM or be blocked by OpenStack.

---

# 2. Start a `tmux` session

## Where to run it

Run on your course VM:

```bash

tmux new -s week8

```

## What it does

Creates and enters a persistent `tmux` session named `week8`.

`tmux` allows one terminal window to contain multiple panes and preserves the session if SSH disconnects. Its default command prefix is `Ctrl+B`. 【1-c2d073】【2-000d30】

---

# 3. Split `tmux` into side-by-side panes

Press:

```text

Ctrl+B, then %

```

## What it does

Splits the current window vertically into left and right panes.

Press `Ctrl+B`, release the keys, and then press `%`.

Move between panes with:

```text

Ctrl+B, then Left Arrow

Ctrl+B, then Right Arrow

```

Useful controls:

```text

Ctrl+B, then %     split left and right

Ctrl+B, then "     split top and bottom

Ctrl+B, then z     zoom or unzoom current pane

Ctrl+B, then d     detach from tmux

```

Side-by-side panes are useful because one pane can run Netcat while the other monitors sockets using `ss`. 【1-c2d073】【3-3b5354】

---

# 4. Reconnect to `tmux` if disconnected

List sessions:

```bash

tmux ls

```

Reconnect:

```bash

tmux attach -t week8

```

## What the commands do

- `tmux ls` lists existing sessions.

- `tmux attach -t week8` reconnects to the named session.

---

# 5. Inspect NetworkManager devices

In either pane, run:

```bash

nmcli device show

```

Short form:

```bash

nmcli dev show

```

## What it does

Displays information for network devices, including:

- Interface name

- Device type

- State

- IP addresses

- Gateway

- DNS servers

- Routes

A **device** is the actual network interface visible to Linux.

For shorter output:

```bash

nmcli device status

```

This shows each device's name, type, state, and active profile.

---

# 6. Inspect NetworkManager connections

```bash

nmcli connection show

```

Short form:

```bash

nmcli con show

```

## What it does

Lists saved NetworkManager connection profiles.

A **connection** is a profile or ruleset describing how a device connects to a network.

It can contain:

- IP method

- Addresses

- Gateway

- DNS servers

- Route settings

- Interface association

Show only active profiles:

```bash

nmcli connection show --active

```

Red Hat's NetworkManager documentation covers device management, creating and modifying connection profiles, and activating connections with `nmcli`. 【4-19aadf】【5-19765c】

---

# 7. Compare devices and connection profiles

Run:

```bash

nmcli -f DEVICE,TYPE,STATE,CONNECTION device status

```

Then:

```bash

nmcli -f NAME,TYPE,DEVICE connection show

```

## Difference

- `DEVICE` is the Linux interface, such as `ens3`.

- `CONNECTION` or `NAME` is the saved NetworkManager profile.

- One device may use different profiles at different times.

- A saved profile may exist without currently being active.

Inspect the active profile in detail:

```bash

nmcli connection show "CONNECTION_NAME"

```

Replace `CONNECTION_NAME` with the exact profile name.

---

# 8. Inspect the routing table

```bash

ip route

```

Short form:

```bash

ip r

```

## What it does

Displays the IPv4 routing table.

Example:

```text

default via 192.0.2.1 dev ens3

192.0.2.0/24 dev ens3 proto kernel scope link src 192.0.2.10

```

Meaning:

- `default via 192.0.2.1` is the default gateway.

- `192.0.2.0/24` is a directly connected network.

- `dev ens3` is the interface.

- `src 192.0.2.10` is the preferred source address.

Do not copy the example addresses. Use the actual output from your VM.

---

# 9. Why incorrect subnet masks break routing

The subnet mask or prefix length tells the kernel which destinations are directly reachable on the local network.

For example:

```text

192.0.2.10/24

```

means the kernel treats:

```text

192.0.2.0 through 192.0.2.255

```

as local to that interface.

If the prefix is wrong:

- Linux may treat a remote host as local and try direct link-layer resolution.

- Linux may treat a local host as remote and incorrectly send traffic through a gateway.

- The expected route may not be selected.

Inspect the current prefixes:

```bash

ip -br address

```

## What it does

Shows interfaces and assigned addresses in brief form.

---

# 10. Ask Linux which route it will use

```bash

ip route get DESTINATION_IP

```

Replace `DESTINATION_IP` with your classmate's assigned address.

Example format only:

```bash

ip route get 192.0.2.20

```

## What it does

Displays:

- Selected interface

- Gateway, if required

- Source address

- Routing decision

This command does not send network traffic. It only asks the kernel to calculate the route.

You can also test a public destination:

```bash

ip route get 1.1.1.1

```

---

# 11. Check whether Netcat is installed

```bash

command -v nc

```

## What it does

Displays the path to the `nc` command if installed.

On RHEL-family systems, `nc` may be provided by Nmap's Ncat package. Red Hat documents Ncat as a utility for exchanging data through network connections. 【6-8d7888】

Check its version and syntax:

```bash

nc --help

```

The exact supported options depend on the installed Netcat implementation.

---

# 12. Choose roles and a port

One student is the **listener**.

The other is the **client**.

Choose an unused high-numbered port, for example:

```text

25000

```

Before using it, check:

```bash

ss -ltn 'sport = :25000'

```

## What it does

Searches for TCP listening sockets using local port 25000.

If there is no output, no TCP listener is currently shown on that port.

Use only a port agreed upon for the class exercise.

---

# 13. Listener: start Netcat

## Where to run it

The student acting as the listener runs this in the **left tmux pane**:

```bash

nc -l 25000

```

## What it does

- `nc` starts Netcat.

- `-l` enables listening mode.

- `25000` is the listening TCP port.

Depending on the implementation, this form may instead be:

```bash

nc -l -p 25000

```

Check:

```bash

nc --help

```

if the first form reports an error.

Leave Netcat running.

---

# 14. Listener: verify the port with `ss`

Move to the right tmux pane:

```text

Ctrl+B, then Right Arrow

```

Run:

```bash

ss -ltn 'sport = :25000'

```

## What it does

- `-l` selects listening sockets.

- `-t` selects TCP.

- `-n` displays numeric ports.

- The filter selects local port 25000.

Show process information:

```bash

sudo ss -ltnp 'sport = :25000'

```

The output should show:

- State `LISTEN`

- Local address and port

- The `nc` or `ncat` process

---

# 15. Understand the listening address

Possible local-address results include:

```text

0.0.0.0:25000

```

Listening on all suitable local IPv4 addresses.

```text

[::]:25000

```

Listening on an IPv6 wildcard address. Depending on system settings, this may also accept IPv4-mapped connections.

```text

127.0.0.1:25000

```

Listening only on loopback. A classmate cannot connect from another VM.

If the listener is loopback-only, use the Netcat help page to select an appropriate bind address supported by your installed implementation.

---

# 16. Client: connect to the listener

The classmate acting as the client runs:

```bash

nc CLASSMATE_IP 25000

```

Replace `CLASSMATE_IP` with the listener's assigned reachable address.

## What it does

Creates a TCP connection to:

- Destination address: the classmate's VM

- Destination port: 25000

Type a message and press Enter:

```text

Hello from my VM

```

The listener should see the text.

The listener can type a reply and press Enter.

The client should see the reply.

---

# 17. Verify the established connection with `ss`

While both sides remain connected, run in a separate pane:

```bash

ss -tn 'sport = :25000 or dport = :25000'

```

## What it does

Displays TCP sockets where the local or remote port is 25000.

Before the client connects, the listener has a socket in:

```text

LISTEN

```

After the client connects, you should also see:

```text

ESTAB

```

`ESTAB` means an established TCP connection.

Show process information:

```bash

sudo ss -tnp 'sport = :25000 or dport = :25000'

```

---

# 18. What changes after connection?

Before the connection:

```text

The listener has a LISTEN socket.

```

After the connection:

```text

The original listener remains available while an ESTAB socket represents the connected client session.

```

The established entry includes:

- Local IP and port

- Remote IP and port

- TCP state

- Associated process when visible

The client's source port is usually selected automatically and will normally differ from destination port 25000.

---

# 19. End the Netcat session

In either Netcat pane, press:

```text

Ctrl+C

```

## What it does

Sends `SIGINT` to the foreground Netcat process and terminates it.

Check the port:

```bash

ss -ltn 'sport = :25000'

```

If there is no output, the listener is no longer active.

Some Netcat implementations exit after one client disconnects. Others may be configured to continue accepting connections.

---

# 20. Optional local test before working with a classmate

Use the left pane as the listener:

```bash

nc -l 25000

```

Use the right pane as the client:

```bash

nc 127.0.0.1 25000

```

## What it does

Tests Netcat using the loopback interface on the same VM.

This confirms the command syntax, but it does not prove that another VM can reach the port.

---

# 21. Useful troubleshooting checks

## Check the listener

```bash

sudo ss -ltnp 'sport = :25000'

```

## Check the routing decision

```bash

ip route get CLASSMATE_IP

```

## Check your addresses

```bash

ip -br address

```

## Check NetworkManager state

```bash

nmcli device status

```

## Check whether the hostname resolves

```bash

getent hosts CLASSMATE_HOSTNAME

```

## Interpret errors

```text

Connection refused

```

Usually means the host was reachable but nothing accepted the connection on that port, or the connection was actively rejected.

```text

No route to host

```

Indicates a routing or reachability problem, though firewall rejection can sometimes produce similar messages.

```text

Timeout or no response

```

May indicate filtering, an unreachable destination, an incorrect address, or a service not responding.

Do not perform broad port scans against classmates' VMs. Test only the agreed lab port.

---

# 22. Do not change VM addressing

Do not run commands such as:

```bash

sudo ip address add ...

sudo ip address del ...

sudo nmcli connection modify ... ipv4.addresses ...

sudo nmcli connection down ...

```

unless the instructor explicitly asks.

OpenStack Neutron port security may reject traffic whose addressing does not match the permitted port configuration, and changing the active connection can also disconnect SSH.

Use the preassigned addresses for the class exercise.

---

# 23. Compact practice sequence

## Start tmux

```bash

tmux new -s week8

```

Split side by side:

```text

Ctrl+B, then %

```

## Inspect networking

```bash

nmcli device status

nmcli device show

nmcli connection show

nmcli connection show --active

ip -br address

ip route

ip route get CLASSMATE_IP

```

## Listener, left pane

```bash

nc -l 25000

```

## Monitor, right pane

```bash

sudo ss -ltnp 'sport = :25000'

```

## Client, on the classmate's VM

```bash

nc CLASSMATE_IP 25000

```

## Inspect the connection

```bash

ss -tn 'sport = :25000 or dport = :25000'

```

## Stop

```text

Ctrl+C

```

---

# 24. Final checklist

- [ ] I understand the difference between a device and a connection profile.

- [ ] I inspected the VM with `nmcli device show`.

- [ ] I inspected connection profiles with `nmcli connection show`.

- [ ] I inspected the routing table with `ip route`.

- [ ] I used `ip route get` for a destination.

- [ ] I understand why an incorrect prefix can break routing.

- [ ] I created side-by-side panes in `tmux`.

- [ ] I used Netcat as a listener or client.

- [ ] I verified the listening port with `ss`.

- [ ] I observed an established connection with `ss`.

- [ ] I did not change the VM's IP addressing.

- [ ] I understand that there is no hometask this week.