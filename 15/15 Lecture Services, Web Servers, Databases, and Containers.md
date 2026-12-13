## What this week's material wants you to understand

This week's material introduces common IT services and container technology.

You need to understand:

1. What an IT service is.

2. Examples of common network and infrastructure services.

3. What web servers do.

4. What databases do.

5. What CRUD means.

6. What authentication, authorization, and accounting mean.

7. How a container differs from a virtual machine.

8. How containers use the host kernel.

9. Why container images improve reproducibility.

10. The relationship between images and containers.

11. How containers communicate through virtual networks.

12. How host ports are published to containers.

13. How persistent container volumes work.

14. What a `Containerfile` or `Dockerfile` does.

15. What Docker Compose and Podman Compose do.

16. What container orchestration means.

17. What Kubernetes and Docker Swarm do.

18. Why containers are not automatically secure.

19. What rootless containers are.

20. How to inspect and manage containers safely.

The practical commands in these notes use:

```text

Rocky Linux

systemd

Nginx

Podman

```

---

# 1. What is a service?

A service is a program that provides functionality to users, applications, or other systems.

A service often:

- Runs in the background.

- Listens for network connections.

- Waits for requests.

- Performs an operation.

- Returns a response.

- Records activity in logs.

- Starts automatically during boot.

- Runs under a dedicated user account.

- Has access to specific files and resources.

On a systemd-based Linux distribution, services are commonly managed through:

```bash

systemctl

```

---

# 2. Common IT services

## Web service

A web service accepts HTTP or HTTPS requests.

Examples include:

```text

Nginx

Apache HTTP Server

Caddy

Microsoft IIS

```

Web servers can provide:

- Static web pages.

- Images and downloadable files.

- Reverse proxying.

- Load balancing.

- TLS termination.

- Application-gateway functionality.

---

## Database service

A database stores and retrieves structured or unstructured information.

Examples include:

```text

PostgreSQL

MariaDB

MySQL

Microsoft SQL Server

MongoDB

Redis

```

---

## DNS service

DNS means:

```text

Domain Name System

```

DNS translates names such as:

```text

example.com

```

into information such as IP addresses.

Examples include:

```text

BIND

Unbound

dnsmasq

systemd-resolved

```

---

## DHCP service

DHCP means:

```text

Dynamic Host Configuration Protocol

```

A DHCP service can provide clients with:

- IP addresses.

- Network masks.

- Default gateways.

- DNS server addresses.

- Lease times.

- Other network settings.

---

## LDAP service

LDAP means:

```text

Lightweight Directory Access Protocol

```

LDAP is used to access hierarchical directory information.

It can store information about:

- Users.

- Groups.

- Computers.

- Organizations.

- Contact information.

- Authentication-related attributes.

---

## Kerberos service

Kerberos is a network authentication protocol based on tickets.

It allows users and services to prove their identities without repeatedly transmitting passwords to every service.

---

## NAS service

NAS means:

```text

Network-Attached Storage

```

A NAS provides file storage over a network.

Common protocols include:

```text

NFS

SMB

```

---

## SSH service

SSH means:

```text

Secure Shell

```

SSH provides encrypted remote access.

It can support:

- Remote command execution.

- Interactive shells.

- File transfers.

- Port forwarding.

- Tunneling.

- Administrative access.

---

# 3. Inspect systemd services

## List running services

Run:

```bash

systemctl list-units --type=service --state=running

```

## What the command does

```text

systemctl

```

Manages and inspects systemd units.

```text

list-units

```

Lists units currently loaded by systemd.

```text

--type=service

```

Limits the output to service units.

```text

--state=running

```

Displays running services.

---

## List all installed service unit files

Run:

```bash

systemctl list-unit-files --type=service

```

## What the command does

This lists service unit files and their enablement state.

Possible states include:

```text

enabled

disabled

static

masked

indirect

```

---

## Inspect one service

General form:

```bash

systemctl status SERVICE_NAME

```

Example:

```bash

systemctl status sshd

```

## What the command does

This displays:

- Whether the service is loaded.

- Whether it is active.

- Its process ID.

- Recent log messages.

- Its unit-file path.

- Its enablement state.

Use:

```bash

systemctl status sshd --no-pager

```

to print the output directly.

---

## Start a service

General form:

```bash

sudo systemctl start SERVICE_NAME

```

Example:

```bash

sudo systemctl start nginx

```

## What the command does

This starts the service immediately.

It does not automatically configure the service to start during future boots.

---

## Stop a service

General form:

```bash

sudo systemctl stop SERVICE_NAME

```

Example:

```bash

sudo systemctl stop nginx

```

This stops the running service.

---

## Restart a service

General form:

```bash

sudo systemctl restart SERVICE_NAME

```

Example:

```bash

sudo systemctl restart nginx

```

This stops and starts the service.

Active connections may be interrupted.

---

## Reload a service

General form:

```bash

sudo systemctl reload SERVICE_NAME

```

Example:

```bash

sudo systemctl reload nginx

```

This asks a service to reread its configuration without performing a full restart.

The service must support reloading.

---

## Enable a service

General form:

```bash

sudo systemctl enable SERVICE_NAME

```

Example:

```bash

sudo systemctl enable nginx

```

This configures the service to start during future boots.

It does not necessarily start it immediately.

---

## Enable and start together

General form:

```bash

sudo systemctl enable --now SERVICE_NAME

```

Example:

```bash

sudo systemctl enable --now nginx

```

## What the command does

```text

enable

```

Configures future automatic startup.

```text

--now

```

Also starts the service immediately.

---

## Check whether a service is active

```bash

systemctl is-active nginx

```

Expected output when running:

```text

active

```

---

## Check whether a service is enabled

```bash

systemctl is-enabled nginx

```

Expected output when configured for boot:

```text

enabled

```

---

# 4. Web servers

## What does a web server do?

A web server usually listens for incoming HTTP or HTTPS connections.

A simplified request is:

```text

Client sends HTTP request

        |

        v

Web server receives request

        |

        v

Web server selects content or backend

        |

        v

Web server returns HTTP response

```

Example request:

```http

GET /index.html HTTP/1.1

Host: example.com

```

Example response:

```http

HTTP/1.1 200 OK

Content-Type: text/html

```

---

# 5. Static content

Static content is returned from stored files without executing application logic for every request.

Examples include:

```text

HTML files

CSS stylesheets

JavaScript files

Images

Documents

Downloadable archives

```

A request such as:

```text

GET /index.html

```

may cause the web server to read:

```text

/var/www/example/index.html

```

and return it to the client.

---

# 6. Dynamic content

A web server may pass a request to an application that generates a response dynamically.

The application may:

- Run program code.

- Query a database.

- Authenticate a user.

- Process submitted data.

- Generate HTML or JSON.

- Read or update stored information.

Common application technologies include:

```text

PHP

Python

Java

JavaScript with Node.js

Go

Ruby

.NET

```

A server such as Nginx usually does not directly execute all these languages. It commonly forwards requests to another application service.

---

# 7. Directory listings and file browsing

A web server can be configured to display the contents of a directory.

For example, visiting:

```text

http://server.example/files/

```

may display filenames under a configured directory.

## Security warning

Directory listing can expose:

- Backup files.

- Configuration files.

- Source code.

- Temporary files.

- Database exports.

- Names of sensitive documents.

It should be enabled only where intentionally required.

---

# 8. TLS certificates

HTTPS uses TLS to protect traffic between a client and server.

A web server may be responsible for:

- Loading a certificate.

- Loading the corresponding private key.

- Negotiating TLS.

- Encrypting traffic.

- Selecting supported ciphers and protocol versions.

- Redirecting HTTP clients to HTTPS.

The certificate is normally public.

The private key must remain protected.

---

# 9. Listening for connections

A web service binds to an address and port.

Common ports include:

```text

80/tcp  = HTTP

443/tcp = HTTPS

```

A service can listen on:

```text

127.0.0.1

```

Only local connections.

```text

0.0.0.0

```

All IPv4 interfaces.

```text

[::]

```

All IPv6 interfaces, subject to system behavior and configuration.

```text

Specific IP address

```

Only that interface or address.

---

## Inspect listening TCP ports

Run:

```bash

sudo ss -ltnp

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

Uses numerical addresses and ports.

```text

-p

```

Displays the associated process when permissions allow it.

---

## Filter for HTTP and HTTPS

Run:

```bash

sudo ss -ltnp | grep -E ':(80|443)\b'

```

## What the command does

This displays matching listeners on ports 80 or 443.

---

# 10. Reverse proxy

A reverse proxy accepts client requests and forwards them to backend application servers.

Example:

```text

Client

  |

  | HTTP port 80

  v

Nginx reverse proxy

  |

  | Local port 3000

  v

Application server

```

The client interacts with Nginx.

The application may remain reachable only from localhost or a private network.

---

## Why use a reverse proxy?

A reverse proxy can provide:

- One public entry point.

- TLS termination.

- Request logging.

- Backend address hiding.

- Load balancing.

- Compression.

- Caching.

- Request-size limits.

- Security headers.

- Access control.

- Multiple applications under one domain.

- Static content and application content from one server.

---

## Basic Nginx proxy configuration

Example:

```nginx

server {

    listen 80;

    server_name example.com;

    location /app/ {

        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

    }

}

```

## Meaning

```nginx

listen 80;

```

Listens for HTTP connections.

```nginx

location /app/ {

```

Handles requests beginning with `/app/`.

```nginx

proxy_pass http://127.0.0.1:3000;

```

Forwards the request to a local backend.

```nginx

proxy_set_header Host $host;

```

Passes the requested host.

```nginx

X-Real-IP

```

Passes the client's address.

```nginx

X-Forwarded-For

```

Maintains a forwarding chain.

```nginx

X-Forwarded-Proto

```

Tells the backend whether the original request used HTTP or HTTPS.

---

# 11. Load balancing

A web server or reverse proxy can distribute requests among several backend servers.

Conceptual example:

```text

                    +-> Application 1

Client -> Nginx ----+-> Application 2

                    +-> Application 3

```

This can support:

- Increased capacity.

- Maintenance of one backend while others remain active.

- Redundancy.

- Health-based request routing.

A load balancer does not automatically make every application highly available. The database, session storage, uploaded files, and other dependencies must also be designed appropriately.

---

# 12. Web-server security risks

## Path traversal

A path-traversal vulnerability allows a request to escape an intended directory.

A malicious path may contain patterns such as:

```text

../

```

Possible impact includes reading:

- Configuration files.

- Password files.

- Application secrets.

- Source code.

- Private keys.

Mitigations include:

- Safe path normalization.

- Correct document-root configuration.

- Application input validation.

- Least-privilege filesystem access.

- SELinux confinement.

---

## SSRF

SSRF means:

```text

Server-Side Request Forgery

```

A vulnerable application may be tricked into making network requests chosen by an attacker.

Possible targets include:

- Internal services.

- Cloud metadata services.

- Localhost-only administration interfaces.

- Other container services.

- Databases.

Mitigations include:

- Validating destinations.

- Restricting outbound access.

- Blocking sensitive address ranges where appropriate.

- Using network segmentation.

- Applying least privilege.

---

## Denial of Service

A denial-of-service attack attempts to exhaust resources or prevent legitimate use.

Resources can include:

- CPU.

- Memory.

- Disk space.

- Network capacity.

- Worker processes.

- File descriptors.

- Database connections.

Mitigations can include:

- Rate limiting.

- Request-size limits.

- Timeouts.

- Resource limits.

- Capacity planning.

- Monitoring.

- Upstream protection.

---

## Remote Code Execution

Remote Code Execution means that an attacker causes a service to run unintended commands or code.

Possible causes include:

- Vulnerable software.

- Unsafe input handling.

- Command injection.

- Deserialization flaws.

- Unsafe uploaded files.

- Misconfigured administrative interfaces.

Mitigations include:

- Security updates.

- Least privilege.

- SELinux.

- Container isolation.

- Safe coding.

- Reduced attack surface.

- Restricted network access.

---

# 13. Install and inspect Nginx

## Install Nginx

Run:

```bash

sudo dnf install nginx

```

## What the command does

This installs the Nginx package and its required dependencies.

---

## Start and enable Nginx

Run:

```bash

sudo systemctl enable --now nginx

```

---

## Test the configuration

Run:

```bash

sudo nginx -t

```

## What the command does

```text

-t

```

Checks configuration syntax and referenced files without performing a reload.

Required successful result:

```text

syntax is ok

test is successful

```

---

## Reload the configuration

Run:

```bash

sudo systemctl reload nginx

```

Always test first with:

```bash

sudo nginx -t

```

---

## Test locally

Run:

```bash

curl -i http://127.0.0.1/

```

## What the command does

```text

curl

```

Sends an HTTP request.

```text

-i

```

Includes response headers.

```text

127.0.0.1

```

Connects to the local machine.

---

## Inspect Nginx logs

Run:

```bash

sudo tail -n 50 /var/log/nginx/access.log

```

## What the command does

This displays the most recent 50 access-log lines.

For errors:

```bash

sudo tail -n 50 /var/log/nginx/error.log

```

For systemd service logs:

```bash

sudo journalctl -u nginx --no-pager -n 50

```

---

# 14. Databases

## What does a database do?

A database stores information in a form that applications can retrieve and manipulate.

A database-management system commonly provides:

- Data storage.

- Queries.

- Indexes.

- Transactions.

- Concurrency control.

- Constraints.

- User authentication.

- Authorization.

- Logging.

- Backup and recovery tools.

- Network access.

---

# 15. Relational databases

A relational database organizes data into tables.

A table contains:

- Columns.

- Rows.

- Data types.

- Keys.

- Constraints.

Example:

```text

users

--------------------------------

id | username | email

1  | hulya    | user@example.com

```

Tables can be related through keys.

For example:

```text

users.id

```

can be referenced from another table using a foreign key.

---

# 16. CRUD

CRUD describes four common data operations.

## Create

Add new information.

SQL example:

```sql

INSERT INTO users (username, email)

VALUES ('hulya', 'user@example.com');

```

---

## Read

Retrieve information.

```sql

SELECT id, username, email

FROM users;

```

---

## Update

Modify existing information.

```sql

UPDATE users

SET email = 'new@example.com'

WHERE username = 'hulya';

```

---

## Delete

Remove information.

```sql

DELETE FROM users

WHERE username = 'hulya';

```

## Important

A `DELETE` or `UPDATE` without an appropriate `WHERE` condition may affect every row.

Review the query carefully before executing it.

---

# 17. Database transactions

A transaction groups operations into a logical unit.

Conceptually:

```sql

BEGIN;

UPDATE accounts

SET balance = balance - 100

WHERE id = 1;

UPDATE accounts

SET balance = balance + 100

WHERE id = 2;

COMMIT;

```

If an operation fails, the transaction can be rolled back:

```sql

ROLLBACK;

```

Transactions help maintain consistency when several related changes must succeed or fail together.

---

# 18. Database AAA

AAA commonly means:

```text

Authentication

Authorization

Accounting

```

## Authentication

Answers:

```text

Who are you?

```

Examples:

- Username and password.

- Certificate.

- Kerberos credentials.

- External identity provider.

---

## Authorization

Answers:

```text

What are you allowed to do?

```

Database permissions can control:

- Connecting to a database.

- Reading tables.

- Inserting rows.

- Updating rows.

- Deleting rows.

- Creating tables.

- Creating users.

- Administrative operations.

---

## Accounting

Answers:

```text

What happened, and who performed it?

```

Accounting can involve:

- Connection logs.

- Query logs.

- Authentication failures.

- Administrative changes.

- Audit trails.

- Transaction records.

Accounting does not automatically mean that every SQL statement is logged. Logging depends on database configuration.

---

# 19. Inspect a database service

Example using MariaDB:

```bash

sudo systemctl status mariadb --no-pager

```

Example using PostgreSQL:

```bash

sudo systemctl status postgresql --no-pager

```

The exact service name depends on the installed package and version.

Find related unit files:

```bash

systemctl list-unit-files --type=service |

    grep -Ei 'maria|mysql|postgres'

```

---

## Inspect database listeners

Common ports include:

```text

3306 = MySQL or MariaDB

5432 = PostgreSQL

```

Run:

```bash

sudo ss -ltnp | grep -E ':(3306|5432)\b'

```

## Security principle

A database used only by a local application should not necessarily listen publicly.

Possible safer bindings include:

```text

127.0.0.1

```

or a private container network.

---

# 20. Containers

## What is a container?

A container is an isolated process environment.

A container normally uses the host's Linux kernel while receiving isolated views of resources such as:

- Processes.

- Networking.

- Mounts.

- Hostnames.

- User identities.

- Interprocess communication.

- Control groups.

A container image supplies user-space files such as:

- Executables.

- Libraries.

- Configuration defaults.

- Application files.

- Package-manager data.

---

## Important correction

A container does not emulate an entire operating system in the same way as a traditional virtual machine.

It normally:

- Shares the host kernel.

- Runs one or more processes.

- Supplies an isolated user-space filesystem.

- Uses namespaces and control groups.

- May use additional security controls.

The container's primary application is still a normal process from the host kernel's perspective.

---

# 21. Container versus virtual machine

## Container

```text

Physical hardware

    |

Host kernel

    |

Container runtime

    |

Isolated processes and user space

```

Characteristics:

- Shares the host kernel.

- Usually starts quickly.

- Usually requires less storage and memory.

- Cannot run an arbitrary incompatible guest kernel directly.

- Isolation depends strongly on the host kernel and runtime configuration.

---

## Virtual machine

```text

Physical hardware

    |

Hypervisor

    |

Virtual hardware

    |

Guest kernel

    |

Guest operating-system processes

```

Characteristics:

- Runs its own guest kernel.

- Emulates or virtualizes hardware.

- Can run another operating system.

- Usually uses more resources.

- Provides a stronger separation boundary in many threat models.

---

## Important security conclusion

Containers and virtual machines provide different isolation boundaries.

A container is not automatically equivalent to a VM.

The correct choice depends on:

- Threat model.

- Workload.

- Required operating system.

- Performance.

- Management.

- Isolation requirements.

- Available infrastructure.

---

# 22. Why containers are useful

The original practical goal of containers is to package an application with a predictable user-space environment.

An image can include:

- The application.

- Required libraries.

- Runtime files.

- Default configuration.

- Startup command.

- Metadata.

This reduces differences between environments.

Instead of saying:

```text

Install these 20 dependencies manually.

```

a developer can provide an image specifying the required environment.

## Important limitation

Containers do not eliminate every dependency.

They still depend on:

- The host kernel.

- CPU architecture.

- Container runtime.

- Storage.

- Networking.

- Image registry.

- External databases or services.

- Runtime secrets and configuration.

---

# 23. Container image

An image is a read-only template used to create containers.

An image may contain multiple filesystem layers.

Images are commonly identified by:

```text

REGISTRY/REPOSITORY:TAG

```

Example:

```text

docker.io/library/nginx:alpine

```

Its parts are:

```text

docker.io

```

Registry.

```text

library/nginx

```

Repository.

```text

alpine

```

Tag.

---

# 24. Container

A container is a runtime instance created from an image.

One image can create multiple containers:

```text

Image

  |

  +-> Container 1

  +-> Container 2

  +-> Container 3

```

Each container receives its own writable layer and runtime configuration.

Removing a container does not normally remove its image.

Removing a container may destroy data stored only in its writable layer.

Persistent application data should normally use a volume or another external storage mechanism.

---

# 25. Install Podman

Run:

```bash

sudo dnf install podman

```

## What the command does

This installs the Podman container engine and required dependencies.

---

## Display the version

Run:

```bash

podman --version

```

---

## Display general help

Run:

```bash

podman --help

```

---

## Display help for one subcommand

Example:

```bash

podman run --help

```

This describes options accepted by `podman run`.

---

# 26. Search for images

General form:

```bash

podman search SEARCH_TERM

```

Example:

```bash

podman search nginx

```

## What the command does

This searches configured container registries for matching image repositories.

## Security note

A matching image name does not prove that the image is official or trustworthy.

Consider:

- Registry.

- Publisher.

- Image source.

- Documentation.

- Version tag.

- Update history.

- Signature or provenance mechanisms where available.

---

# 27. Pull an image

Run:

```bash

podman pull docker.io/library/nginx:alpine

```

## What the command does

```text

podman pull

```

Downloads an image.

Using the complete image name avoids ambiguity about which registry is used.

---

## List local images

Run:

```bash

podman images

```

## What the command does

This displays local images.

The output includes:

- Repository.

- Tag.

- Image ID.

- Creation time.

- Size.

---

## Inspect an image

Run:

```bash

podman image inspect docker.io/library/nginx:alpine

```

## What the command does

This displays detailed JSON metadata, such as:

- Architecture.

- Environment variables.

- Entrypoint.

- Command.

- Labels.

- Layers.

- Creation time.

The output can be long.

---

# 28. Run a container

Run:

```bash

podman run \

    -d \

    --name week15-nginx \

    -p 127.0.0.1:8080:80 \

    docker.io/library/nginx:alpine

```

## What the command does

```text

podman run

```

Creates and starts a container.

```text

-d

```

Uses detached mode.

```text

--name week15-nginx

```

Assigns a readable container name.

```text

-p 127.0.0.1:8080:80

```

Publishes host loopback port 8080 to container port 80.

The format is:

```text

HOST_ADDRESS:HOST_PORT:CONTAINER_PORT

```

```text

docker.io/library/nginx:alpine

```

Selects the image.

---

## Test the container

Run:

```bash

curl -i http://127.0.0.1:8080/

```

The request reaches:

```text

Host loopback port 8080

        |

        v

Container port 80

        |

        v

Nginx inside the container

```

---

# 29. Inspect containers

## List running containers

```bash

podman ps

```

## List all containers

```bash

podman ps -a

```

## Difference

```text

podman ps

```

Shows running containers.

```text

podman ps -a

```

Also shows stopped and exited containers.

---

## Inspect one container

```bash

podman inspect week15-nginx

```

This displays detailed JSON metadata.

---

## Display the container's processes

```bash

podman top week15-nginx

```

## What the command does

This displays processes running inside the container's namespaces.

Those processes are still managed by the host kernel.

---

## Display related host processes

Run:

```bash

ps -ef | grep '[n]ginx'

```

This can show Nginx processes visible from the host.

The exact user IDs and process details depend on rootless or rootful operation.

---

# 30. Container logs

Run:

```bash

podman logs week15-nginx

```

## What the command does

This displays data written to the container's standard output and standard error.

---

## Follow logs

```bash

podman logs -f week15-nginx

```

```text

-f

```

Follows new log output.

Stop with:

```text

Ctrl+C

```

---

## Display recent log lines

```bash

podman logs --tail 20 week15-nginx

```

This displays the most recent 20 lines.

---

# 31. Stop and start containers

## Stop

```bash

podman stop week15-nginx

```

This asks the main container process to stop.

---

## Start again

```bash

podman start week15-nginx

```

This starts the existing stopped container.

It does not create a new container.

---

## Restart

```bash

podman restart week15-nginx

```

This stops and starts the container.

---

## Remove

First stop it:

```bash

podman stop week15-nginx

```

Then remove it:

```bash

podman rm week15-nginx

```

Removing the container does not normally remove the image.

---

## Remove a running container forcibly

```bash

podman rm -f week15-nginx

```

## Warning

```text

-f

```

Forcibly stops and removes the container.

Use the normal stop-and-remove sequence when possible.

---

# 32. Build an image

## Create a working directory

Run:

```bash

mkdir -p ~/week15-container

cd ~/week15-container

```

---

## Create an HTML file

Run:

```bash

nano index.html

```

Paste:

```html

<!doctype html>

<html lang="en">

<head>

    <meta charset="utf-8">

    <title>Week 15 Container</title>

</head>

<body>

    <h1>Container image works</h1>

</body>

</html>

```

Save and exit.

---

## Create a `Containerfile`

Run:

```bash

nano Containerfile

```

Paste:

```dockerfile

FROM docker.io/library/nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

```

Save and exit.

---

## Build the image

Run:

```bash

podman build -t week15-web:1.0 .

```

## What the command does

```text

podman build

```

Builds an image.

```text

-t week15-web:1.0

```

Names and tags the image.

```text

.

```

Uses the current directory as the build context.

---

## Run the built image

```bash

podman run \

    -d \

    --name week15-built-web \

    -p 127.0.0.1:8081:80 \

    week15-web:1.0

```

Test it:

```bash

curl http://127.0.0.1:8081/

```

---

# 33. Internal container networking

Containers can communicate through a container network.

Create a network:

```bash

podman network create week15-net

```

## What the command does

This creates a virtual network managed by Podman.

---

## List networks

```bash

podman network ls

```

---

## Inspect the network

```bash

podman network inspect week15-net

```

---

## Start a container on the network

```bash

podman run \

    -d \

    --name internal-web \

    --network week15-net \

    docker.io/library/nginx:alpine

```

This container has no published host port.

It can communicate with other containers on the same network but is not made directly reachable through a host port by this command.

---

# 34. Published port versus container network

## Published port

Example:

```bash

podman run -p 127.0.0.1:8080:80 IMAGE

```

Creates a host-side listener that forwards traffic into the container.

---

## Internal network

Example:

```bash

podman run --network week15-net IMAGE

```

Connects the container to a virtual container network.

Other containers on that network can communicate using configured names and addresses.

No host port is automatically exposed.

---

## Security principle

Publish only the ports that other systems genuinely need.

For example:

```text

Nginx reverse proxy:

public port 80 or 443

Application backend:

private container network or 127.0.0.1

Database:

private container network

```

Do not publish a database publicly merely because the container supports a port.

---

# 35. Container volumes

A volume stores data separately from the lifecycle of an individual container.

Create a volume:

```bash

podman volume create week15-data

```

List volumes:

```bash

podman volume ls

```

Inspect it:

```bash

podman volume inspect week15-data

```

---

## Mount a volume in a container

General form:

```bash

podman run \

    -d \

    --name APPLICATION \

    -v week15-data:/var/lib/application \

    IMAGE

```

## What the command does

```text

-v week15-data:/var/lib/application

```

Mounts the named volume inside the container.

Data written there remains after the container is removed, provided the volume itself is not removed.

---

## Remove a volume

```bash

podman volume rm week15-data

```

## Warning

Removing the volume deletes the data stored in it.

Stop and remove containers that use the volume first.

---

# 36. Bind mounts and SELinux

A bind mount connects a host path to a container path.

Example:

```bash

podman run \

    -v /srv/application:/data:Z \

    IMAGE

```

## Meaning

```text

/srv/application

```

Host path.

```text

/data

```

Container path.

```text

:Z

```

Requests private SELinux relabeling appropriate for one container.

A lowercase form:

```text

:z

```

requests labeling suitable for sharing among multiple containers.

## Warning

SELinux relabeling changes labels on the host path.

Do not apply `:Z` or `:z` to sensitive system directories without understanding the effect.

Named volumes are often simpler for practice deployments.

---

# 37. Rootful and rootless containers

## Rootful container

A rootful container is managed by a container engine running with root privileges.

Example:

```bash

sudo podman run IMAGE

```

Rootful containers can carry greater host risk if they are misconfigured or compromised.

---

## Rootless container

A rootless container is run by an ordinary user:

```bash

podman run IMAGE

```

Rootless operation maps container identities into the user's subordinate UID and GID ranges and uses unprivileged kernel mechanisms.

It reduces the host privileges available to a compromised container.

---

## Check subordinate ID ranges

Run:

```bash

grep "^$(id -un):" /etc/subuid /etc/subgid

```

## What the command does

```text

id -un

```

Prints the current username.

```text

grep

```

Finds that user's subordinate UID and GID ranges.

Typical output contains a starting ID and range size.

---

## Display Podman information

Run:

```bash

podman info

```

Filter for rootless information:

```bash

podman info --format '{{.Host.Security.Rootless}}'

```

Expected output for rootless Podman:

```text

true

```

---

## Important correction

It is too broad to say:

```text

Docker always runs containers as root, while Podman does not.

```

A more accurate summary is:

- Docker is commonly operated through a privileged daemon, although rootless Docker modes exist.

- Podman is daemonless and supports both rootful and rootless operation.

- Using `sudo podman` is rootful.

- Using `podman` as an ordinary user is rootless when properly configured.

- The process user inside a container and the host privileges of the container engine are related but separate issues.

---

# 38. Container security risks

## Shared kernel

Containers share the host kernel.

A kernel vulnerability may affect the isolation boundary.

Keep the host kernel updated.

---

## Excessive privileges

Dangerous options can weaken isolation.

Examples include:

```text

--privileged

--network=host

Mounting sensitive host directories

Passing host devices

Adding unnecessary capabilities

```

Avoid them unless the workload genuinely requires them.

---

## Root inside the container

A process may run as root inside a container.

In a rootless container, that identity is mapped to an unprivileged host identity.

In a rootful container, misconfiguration or a security vulnerability can make the consequences more serious.

Prefer images designed to run as a non-root application user where practical.

---

## Container escape

A container escape occurs when a process breaks out of intended isolation and affects the host or other containers.

Possible contributing factors include:

- Kernel vulnerabilities.

- Runtime vulnerabilities.

- Privileged containers.

- Mounted container-engine sockets.

- Dangerous host-path mounts.

- Excessive capabilities.

- Exposed devices.

---

## Image supply-chain risk

Container images may contain:

- Vulnerable packages.

- Malware.

- Unnecessary services.

- Embedded credentials.

- Old dependencies.

- Unsafe startup scripts.

Use trusted registries, explicit tags or digests, updates, scanning, and review.

---

## Secrets in images

Do not place passwords directly in a `Containerfile`.

Image layers and metadata may preserve them.

Prefer appropriate runtime secret-management mechanisms.

Environment variables are convenient for practice but can also be observable through container metadata and process environments.

---

## Resource exhaustion

Without limits, a container may consume excessive:

- CPU.

- Memory.

- Processes.

- Disk space.

- Network capacity.

- File descriptors.

Example resource limits:

```bash

podman run \

    --memory=512m \

    --cpus=1 \

    --pids-limit=200 \

    IMAGE

```

## What the options do

```text

--memory=512m

```

Limits memory.

```text

--cpus=1

```

Limits available CPU time approximately to one CPU's capacity.

```text

--pids-limit=200

```

Limits process creation.

---

# 39. Docker Compose and Podman Compose

## What does Compose do?

Compose defines a multi-container application in a YAML file.

A Compose project can describe:

- Services.

- Images.

- Builds.

- Networks.

- Volumes.

- Environment variables.

- Port mappings.

- Startup dependencies.

- Restart behavior.

Example application:

```text

Reverse proxy

Application

Database

Cache

```

Instead of starting each container manually, Compose describes the entire set.

---

## Simplified Compose example

```yaml

services:

  database:

    image: docker.io/library/postgres:16-alpine

    environment:

      POSTGRES_USER: application

      POSTGRES_PASSWORD: example-password

      POSTGRES_DB: application

    volumes:

      - database-data:/var/lib/postgresql/data

  application:

    image: example/application:1.0

    depends_on:

      - database

    ports:

      - "127.0.0.1:3000:3000"

volumes:

  database-data:

```

## Explanation

```yaml

services:

```

Begins service definitions.

```yaml

database:

```

Defines the database container.

```yaml

application:

```

Defines the application container.

```yaml

depends_on:

```

Describes a startup relationship.

It does not necessarily prove that the dependency is fully ready to accept application traffic.

```yaml

ports:

```

Publishes a host port.

```yaml

volumes:

```

Defines persistent storage.

---

## Start a Compose project

Depending on installed tooling:

```bash

podman compose up -d

```

or:

```bash

podman-compose up -d

```

## What the command does

```text

up

```

Creates and starts the defined services.

```text

-d

```

Uses detached mode.

---

## Stop and remove project containers

```bash

podman compose down

```

This normally removes project containers and networks.

Volumes may remain unless explicitly requested for removal.

## Destructive volume removal

```bash

podman compose down -v

```

```text

-v

```

also removes project volumes.

This can permanently delete database and application data.

---

# 40. Container orchestration

## What is orchestration?

Orchestration manages containers across infrastructure rather than only on one manually managed host.

An orchestrator can handle:

- Scheduling.

- Replicas.

- Service discovery.

- Networking.

- Configuration.

- Secrets.

- Rolling updates.

- Health checks.

- Failure recovery.

- Resource requests and limits.

- Placement rules.

- Persistent storage integration.

---

# 41. Kubernetes

Kubernetes is a container-orchestration system.

Important concepts include:

```text

Cluster

Node

Pod

Deployment

Service

ConfigMap

Secret

Namespace

PersistentVolume

Ingress

```

## Pod

A pod is Kubernetes's basic scheduling unit.

It contains one or more closely related containers sharing certain resources.

## Deployment

A deployment manages desired application replicas and updates.

## Service

A service provides stable access to selected pods.

## Ingress

Ingress can route HTTP traffic to services, usually through an ingress controller.

## Important

Kubernetes does not automatically make an insecure application secure.

The application, images, identities, network policy, secrets, and cluster configuration must still be secured.

---

# 42. Docker Swarm

Docker Swarm provides clustering and orchestration integrated with Docker.

It can manage:

- Services.

- Replicas.

- Nodes.

- Overlay networks.

- Secrets.

- Rolling updates.

It addresses a similar general problem to Kubernetes but uses a different model and ecosystem.

---

# 43. Compose versus orchestration

## Compose

Primarily describes and starts a related application stack, commonly on one host or in development and simple deployment environments.

## Orchestrator

Manages desired application state across one or more nodes.

Conceptually:

```text

Compose:

Run these related containers.

Orchestration:

Keep this many application instances running across this infrastructure and update or replace them according to policy.

```

---

# 44. Podman troubleshooting commands

## Display all containers

```bash

podman ps -a

```

## Display recent logs

```bash

podman logs --tail 50 CONTAINER_NAME

```

## Inspect configuration

```bash

podman inspect CONTAINER_NAME

```

## Inspect port mappings

```bash

podman port CONTAINER_NAME

```

## Display processes

```bash

podman top CONTAINER_NAME

```

## Display resource use

```bash

podman stats --no-stream

```

## Inspect networks

```bash

podman network ls

podman network inspect NETWORK_NAME

```

## Inspect volumes

```bash

podman volume ls

podman volume inspect VOLUME_NAME

```

## Inspect disk use

```bash

podman system df

```

---

# 45. Remove unused container resources

## Remove a stopped container

```bash

podman rm CONTAINER_NAME

```

## Remove an image

```bash

podman rmi IMAGE_NAME

```

## Remove a network

```bash

podman network rm NETWORK_NAME

```

## Remove a volume

```bash

podman volume rm VOLUME_NAME

```

## Remove unused resources interactively

```bash

podman system prune

```

## Warning

Review the proposed cleanup.

Do not remove volumes unless you intend to delete persistent application data.

---

# 46. Useful Nginx and container inspection sequence

## Step 1: Check Nginx

```bash

sudo systemctl status nginx --no-pager

sudo nginx -t

```

## Step 2: Check listeners

```bash

sudo ss -ltnp

```

## Step 3: Test HTTP locally

```bash

curl -i http://127.0.0.1/

```

## Step 4: Check containers

```bash

podman ps -a

```

## Step 5: Check application logs

```bash

podman logs --tail 50 CONTAINER_NAME

```

## Step 6: Check published ports

```bash

podman port CONTAINER_NAME

```

## Step 7: Check Nginx errors

```bash

sudo tail -n 50 /var/log/nginx/error.log

```

## Step 8: Check SELinux denials

```bash

sudo ausearch -m AVC,USER_AVC -ts recent

```

## Step 9: Check the firewall

```bash

sudo firewall-cmd --get-active-zones

sudo firewall-cmd --list-all

```

---

# 47. Common mistakes

## Mistake 1: Confusing an image with a container

An image is the template.

A container is an instance created from that template.

```bash

podman images

```

lists images.

```bash

podman ps -a

```

lists containers.

---

## Mistake 2: Expecting container data to survive removal automatically

Data in a container's writable layer may disappear when the container is removed.

Use:

```text

Named volume

Bind mount

External database

Network storage

```

for persistent data.

---

## Mistake 3: Publishing the database publicly

A database used only by another local container should usually remain on a private container network.

Do not add:

```text

-p 0.0.0.0:5432:5432

```

without a real requirement and proper security controls.

---

## Mistake 4: Assuming rootless and rootful resources are the same

These commands:

```bash

podman ps

```

and:

```bash

sudo podman ps

```

use different container-storage and management contexts.

A container created rootlessly does not normally appear in the rootful list, and vice versa.

Use the same mode consistently.

---

## Mistake 5: Using `latest` without considering reproducibility

A tag such as:

```text

latest

```

can point to different image contents over time.

For reproducible deployments, use an explicit version tag or digest when appropriate.

---

## Mistake 6: Treating containers as a complete security boundary

Containers reduce and organize process access, but they share the host kernel.

Use:

- Rootless operation.

- Non-root application users.

- Minimal images.

- Updates.

- SELinux.

- Capability reduction.

- Resource limits.

- Private networks.

- Restricted mounts.

- Trusted images.

---

## Mistake 7: Exposing every application port

A reverse proxy may be the only public service needed.

Backend services can use:

```text

127.0.0.1

```

or a private container network.

---

## Mistake 8: Editing Nginx and reloading without testing

Always run:

```bash

sudo nginx -t

```

before:

```bash

sudo systemctl reload nginx

```

---

# 48. Quick command reference

## Inspect running services

```bash

systemctl list-units --type=service --state=running

```

## Start and enable a service

```bash

sudo systemctl enable --now SERVICE_NAME

```

## Check listening TCP ports

```bash

sudo ss -ltnp

```

## Install Nginx

```bash

sudo dnf install nginx

```

## Check Nginx configuration

```bash

sudo nginx -t

```

## Reload Nginx

```bash

sudo systemctl reload nginx

```

## Test HTTP

```bash

curl -i http://127.0.0.1/

```

## Install Podman

```bash

sudo dnf install podman

```

## Pull an image

```bash

podman pull FULL_IMAGE_NAME

```

## List images

```bash

podman images

```

## Build an image

```bash

podman build -t IMAGE_NAME:TAG .

```

## Run a container

```bash

podman run -d --name CONTAINER_NAME IMAGE_NAME

```

## Publish a local-only port

```bash

podman run \

    -p 127.0.0.1:HOST_PORT:CONTAINER_PORT \

    IMAGE_NAME

```

## List running containers

```bash

podman ps

```

## List all containers

```bash

podman ps -a

```

## View logs

```bash

podman logs CONTAINER_NAME

```

## Inspect a container

```bash

podman inspect CONTAINER_NAME

```

## Stop a container

```bash

podman stop CONTAINER_NAME

```

## Start a stopped container

```bash

podman start CONTAINER_NAME

```

## Remove a container

```bash

podman rm CONTAINER_NAME

```

## Remove an image

```bash

podman rmi IMAGE_NAME

```

## Create a network

```bash

podman network create NETWORK_NAME

```

## List networks

```bash

podman network ls

```

## Create a volume

```bash

podman volume create VOLUME_NAME

```

## List volumes

```bash

podman volume ls

```

## Display resource usage

```bash

podman stats --no-stream

```

## Display container disk usage

```bash

podman system df

```

---

# 49. Final conceptual summary

## Service

A running program that provides functionality to users, applications, or other systems.

## Web server

A service that accepts HTTP or HTTPS requests and returns static content or forwards requests to applications.

## Reverse proxy

A public-facing server that forwards requests to backend services.

## Database

A system that stores, retrieves, and changes information.

## CRUD

```text

Create

Read

Update

Delete

```

## AAA

```text

Authentication

Authorization

Accounting

```

## Container image

A read-only application and user-space template.

## Container

A process environment created from an image.

## Container network

A virtual network used for container communication.

## Container volume

Persistent storage managed separately from an individual container.

## Rootless container

A container managed by an ordinary user without giving the container engine root privileges.

## Compose

A declarative description of a multi-container application.

## Orchestration

Management of containerized workloads across infrastructure.

## Kubernetes

A container-orchestration platform based on resources such as pods, deployments, and services.

## Docker Swarm

Docker's integrated clustering and orchestration system.

## Most important container principle

Containers share the host kernel.

They are lighter than full virtual machines, but they are not automatically equivalent to virtual machines as a security boundary.