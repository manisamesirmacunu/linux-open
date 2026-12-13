## What the practice session wants from you

This practice session has three main parts.

## Part 1: Nginx static web server

You must:

1. Install Nginx.

2. Start and enable the Nginx service.

3. Create a simple HTML page.

4. Configure Nginx to serve the page through HTTP port 80.

5. Allow HTTP through firewalld.

6. Test the page locally and from another machine.

## Part 2: Container lifecycle

You must practice how to:

1. Pull a container image.

2. Build an image from a `Containerfile`.

3. Start containers.

4. Inspect running containers.

5. View container logs.

6. Stop containers.

7. Start stopped containers again.

8. Remove containers.

9. Remove images, networks, and volumes when they are no longer needed.

## Part 3: HedgeDoc reverse proxy

You must:

1. Run a PostgreSQL container for HedgeDoc.

2. Run a HedgeDoc container.

3. Make HedgeDoc listen on container port 3000.

4. Publish port 3000 only on:

```text

127.0.0.1:3000

```

5. Confirm that port 3000 is not publicly reachable.

6. Configure HedgeDoc for the `/hedgedoc/` URL path.

7. Configure Nginx to proxy:

```text

http://VM_ADDRESS/hedgedoc/

```

to:

```text

http://127.0.0.1:3000/hedgedoc/

```

8. Forward ordinary reverse-proxy headers.

9. Forward WebSocket upgrade headers.

10. Keep the existing static page available through `/`.

11. Confirm that Nginx serves port 80 publicly while HedgeDoc port 3000 remains local-only.

---

# Target architecture

The final design should look like this:

```text

Remote client

     |

     | HTTP port 80

     v

Nginx on the Rocky Linux VM

     |

     | Local connection

     v

127.0.0.1:3000

     |

     v

HedgeDoc container

     |

     | Private container network

     v

PostgreSQL container

```

The public URLs will be:

```text

Static page:

http://VM_ADDRESS/

HedgeDoc:

http://VM_ADDRESS/hedgedoc/

```

The backend will be:

```text

http://127.0.0.1:3000/hedgedoc/

```

Port 3000 must not be published on all interfaces.

Correct:

```text

127.0.0.1:3000

```

Incorrect:

```text

0.0.0.0:3000

```

---

# Important notes

## Commands are run on the course VM

Run all commands in this guide inside the Rocky Linux course VM unless a step explicitly says to test from another computer.

## This guide uses Podman

Rocky Linux commonly provides Podman for Open Container Initiative compatible containers.

The basic lifecycle commands are similar to Docker:

```text

podman pull

podman build

podman run

podman ps

podman stop

podman start

podman rm

podman rmi

```

## This is a practice configuration

The database credentials in this guide are easy to read so you can understand how the containers connect.

Do not reuse these example credentials in a real production deployment.

## HedgeDoc version

This guide pins the application image to:

```text

quay.io/hedgedoc/hedgedoc:1.12.3

```

Pinning an explicit version avoids silently receiving a different application version when rebuilding the image.

---

# Part 1: Connect to the VM

## Step 1: Connect from your own computer

On your own computer, run:

```bash

ssh YOUR_USERNAME@YOUR_VM_ADDRESS

```

Replace:

```text

YOUR_USERNAME

```

with your course VM username.

Replace:

```text

YOUR_VM_ADDRESS

```

with the VM address.

---

# Part 2: Create a practice directory

## Step 2: Create the Week 15 directory

Run inside the VM:

```bash

mkdir -p ~/ics0021/15

```

## What the command does

```text

mkdir

```

Creates a directory.

```text

-p

```

Creates missing parent directories and does not report an error if the directory already exists.

Move into it:

```bash

cd ~/ics0021/15

```

Confirm your location:

```bash

pwd

```

---

# Part 3: Install the required packages

## Step 3: Install Nginx, Podman, curl, and SELinux tools

Run:

```bash

sudo dnf install -y \

    nginx \

    podman \

    curl \

    policycoreutils-python-utils

```

## What the command does

```text

sudo

```

Runs the operation with administrative privileges.

```text

dnf install

```

Installs software and its required dependencies.

```text

-y

```

Automatically confirms the installation transaction.

```text

nginx

```

Provides the Nginx web server and reverse proxy.

```text

podman

```

Provides container image and container management.

```text

curl

```

Provides an HTTP client for testing.

```text

policycoreutils-python-utils

```

Provides SELinux management commands such as `semanage`.

---

## Step 4: Verify the commands

Run:

```bash

nginx -v

podman --version

curl --version

```

## What the commands do

```text

nginx -v

```

Displays the installed Nginx version.

```text

podman --version

```

Displays the installed Podman version.

```text

curl --version

```

Displays curl version and supported features.

---

# Part 4: Set up Nginx static content

## Step 5: Check Nginx before starting it

Run:

```bash

sudo systemctl status nginx --no-pager

```

## What the command does

```text

systemctl status nginx

```

Displays the Nginx service state.

```text

--no-pager

```

Prints the result directly instead of opening a pager.

It is acceptable for Nginx to be inactive before you start it.

---

## Step 6: Create the static-content directory

Run:

```bash

sudo mkdir -p /var/www/week15

```

## What the command does

This creates a directory for the static website.

---

## Step 7: Create the HTML page

Run:

```bash

sudo nano /var/www/week15/index.html

```

Paste:

```html

<!doctype html>

<html lang="en">

<head>

    <meta charset="utf-8">

    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>ICS0021 Week 15</title>

</head>

<body>

    <h1>Week 15 Nginx server works</h1>

    <p>This page is static content served directly by Nginx.</p>

    <p><a href="/hedgedoc/">Open HedgeDoc</a></p>

</body>

</html>

```

Save and exit Nano:

1. Press `Ctrl+O`.

2. Press `Enter`.

3. Press `Ctrl+X`.

---

## What the HTML does

```html

<!doctype html>

```

Declares an HTML5 document.

```html

<meta charset="utf-8">

```

Selects UTF-8 character encoding.

```html

<meta name="viewport" ...>

```

Helps the page display properly on mobile devices.

```html

<a href="/hedgedoc/">

```

Creates a link to the HedgeDoc reverse-proxy path.

---

# Part 5: Configure Nginx for static content

## Step 8: Back up the original Nginx configuration

Run:

```bash

sudo cp -a /etc/nginx/nginx.conf \

    /etc/nginx/nginx.conf.before-week15

```

## What the command does

```text

cp

```

Copies a file.

```text

-a

```

Preserves file metadata.

This gives you a backup before editing Nginx configuration.

---

## Step 9: Inspect the main configuration

Run:

```bash

sudo less /etc/nginx/nginx.conf

```

## What the command does

This opens the main configuration in a scrollable viewer.

Look for a line similar to:

```nginx

include /etc/nginx/conf.d/*.conf;

```

That line makes Nginx load additional configuration files from:

```text

/etc/nginx/conf.d/

```

Exit with:

```text

q

```

---

## Step 10: Create the Week 15 Nginx configuration

Run:

```bash

sudo nano /etc/nginx/conf.d/week15.conf

```

Paste:

```nginx

server {

    listen 80 default_server;

    listen [::]:80 default_server;

    server_name _;

    root /var/www/week15;

    index index.html;

    location / {

        try_files $uri $uri/ =404;

    }

}

```

Save and exit Nano.

---

## What the Nginx configuration does

```nginx

server {

```

Begins a virtual-server configuration.

```nginx

listen 80 default_server;

```

Makes this server block listen for IPv4 HTTP traffic on port 80.

```nginx

listen [::]:80 default_server;

```

Makes it listen for IPv6 HTTP traffic on port 80.

```nginx

server_name _;

```

Creates a catch-all server name for this practice setup.

```nginx

root /var/www/week15;

```

Sets the static-content directory.

```nginx

index index.html;

```

Sets the default index filename.

```nginx

location / {

```

Handles requests under `/`.

```nginx

try_files $uri $uri/ =404;

```

Checks for a matching file or directory.

If no matching resource exists, Nginx returns HTTP 404.

---

## Step 11: Check for another default server block

Run:

```bash

sudo nginx -T 2>/dev/null |

    grep -nE 'listen .*80|default_server'

```

## What the command does

```text

nginx -T

```

Tests and prints the complete effective Nginx configuration.

```text

2>/dev/null

```

Hides standard error for this search command.

```text

grep

```

Searches for port 80 and default-server declarations.

## Important

If another configuration already contains:

```nginx

listen 80 default_server;

```

Nginx may report a duplicate default-server error.

On the standard Rocky Linux Nginx package, the original server block may be inside:

```text

/etc/nginx/nginx.conf

```

If necessary, edit the existing server block instead of defining a second default server.

Do not delete unrelated configuration blindly.

---

## Step 12: Test Nginx syntax

Run:

```bash

sudo nginx -t

```

## What the command does

```text

nginx

```

Runs the Nginx executable.

```text

-t

```

Checks configuration syntax and referenced files without starting or reloading the service.

Required result:

```text

syntax is ok

test is successful

```

Fix all errors before continuing.

---

## Step 13: Enable and start Nginx

Run:

```bash

sudo systemctl enable --now nginx

```

## What the command does

```text

enable

```

Configures Nginx to start automatically during boot.

```text

--now

```

Starts it immediately.

---

## Step 14: Check the service

Run:

```bash

sudo systemctl status nginx --no-pager

```

Look for:

```text

Active: active (running)

```

---

## Step 15: Test the static page locally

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

http://127.0.0.1/

```

Connects to local HTTP port 80.

Look for:

```text

HTTP/1.1 200 OK

```

and:

```text

Week 15 Nginx server works

```

---

# Part 6: Configure firewalld

## Step 16: Check whether firewalld is active

Run:

```bash

sudo firewall-cmd --state

```

## Expected result

```text

running

```

If it is not running, inspect it:

```bash

sudo systemctl status firewalld --no-pager

```

---

## Step 17: Find the active zone

Run:

```bash

sudo firewall-cmd --get-active-zones

```

Write down the active zone.

If it is `public`, set:

```bash

ZONE=public

```

If it is another zone, replace `public`.

Verify:

```bash

printf '%s\n' "$ZONE"

```

---

## Step 18: Allow HTTP permanently

Run:

```bash

sudo firewall-cmd \

    --permanent \

    --zone="$ZONE" \

    --add-service=http

```

## What the command does

```text

--permanent

```

Writes the rule to persistent firewalld configuration.

```text

--zone="$ZONE"

```

Selects the active zone.

```text

--add-service=http

```

Allows the ports and protocols defined by firewalld's HTTP service.

---

## Step 19: Apply the permanent rule

Run:

```bash

sudo firewall-cmd --reload

```

## What the command does

This replaces runtime firewalld configuration with the stored permanent configuration.

---

## Step 20: Verify HTTP access

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --query-service=http

```

Expected output:

```text

yes

```

Do not open port 3000 in firewalld.

HedgeDoc must only be reachable locally through Nginx.

---

# Part 7: Identify the VM address

## Step 21: Display VM IPv4 addresses

Run:

```bash

hostname -I

```

## What the command does

This displays IP addresses assigned to the VM.

You can also use:

```bash

ip -4 address

```

Identify the address used by other machines to reach the VM.

Do not use:

```text

127.0.0.1

```

from another computer, because that address always refers to the computer on which the request is made.

---

## Step 22: Test from another computer

From your own computer or another VM, run:

```bash

curl -i http://VM_ADDRESS/

```

Replace `VM_ADDRESS` with the course VM's actual address.

Look for:

```text

HTTP/1.1 200 OK

```

---

# Part 8: Learn the container lifecycle with a small image

## Step 23: Pull a small Nginx container image

Run:

```bash

sudo podman pull docker.io/library/nginx:alpine

```

## What the command does

```text

podman pull

```

Downloads a container image.

```text

docker.io

```

Is the registry.

```text

library/nginx

```

Is the image repository.

```text

alpine

```

Is the image tag.

---

## Step 24: List local images

Run:

```bash

sudo podman images

```

## What the command does

This lists locally stored container images.

The output includes:

- Repository.

- Tag.

- Image ID.

- Creation time.

- Size.

---

## Step 25: Create a simple container build directory

Run:

```bash

mkdir -p ~/ics0021/15/cute-web

cd ~/ics0021/15/cute-web

```

---

## Step 26: Create a container HTML page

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

    <title>Cute Container</title>

</head>

<body>

    <h1>Hello from a container</h1>

    <p>The image was built locally with Podman.</p>

</body>

</html>

```

Save and exit Nano.

---

## Step 27: Create a `Containerfile`

Run:

```bash

nano Containerfile

```

Paste:

```dockerfile

FROM docker.io/library/nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

```

Save and exit Nano.

---

## What the `Containerfile` does

```dockerfile

FROM docker.io/library/nginx:alpine

```

Uses the downloaded Nginx Alpine image as the base.

```dockerfile

COPY index.html /usr/share/nginx/html/index.html

```

Copies your page into the container image's default Nginx content directory.

---

## Step 28: Build the custom image

Run:

```bash

sudo podman build -t cute-web:1.0 .

```

## What the command does

```text

podman build

```

Builds an image from a `Containerfile`.

```text

-t cute-web:1.0

```

Assigns the image name `cute-web` and tag `1.0`.

```text

.

```

Uses the current directory as the build context.

---

## Step 29: Verify the image

Run:

```bash

sudo podman images

```

Look for:

```text

cute-web

1.0

```

---

## Step 30: Start the custom container

Run:

```bash

sudo podman run \

    -d \

    --name cute-web \

    -p 127.0.0.1:8080:80 \

    cute-web:1.0

```

## What the command does

```text

podman run

```

Creates and starts a container.

```text

-d

```

Runs it in detached mode.

```text

--name cute-web

```

Assigns the container name.

```text

-p 127.0.0.1:8080:80

```

Maps host loopback port 8080 to container port 80.

The format is:

```text

HOST_ADDRESS:HOST_PORT:CONTAINER_PORT

```

```text

cute-web:1.0

```

Selects the image.

---

## Step 31: List running containers

Run:

```bash

sudo podman ps

```

## What the command does

This lists running containers.

To include stopped containers:

```bash

sudo podman ps -a

```

---

## Step 32: Test the container

Run:

```bash

curl -i http://127.0.0.1:8080/

```

Look for:

```text

Hello from a container

```

---

## Step 33: View container logs

Run:

```bash

sudo podman logs cute-web

```

## What the command does

This displays standard output and standard error produced by the container.

Follow logs in real time:

```bash

sudo podman logs -f cute-web

```

Stop following with:

```text

Ctrl+C

```

---

## Step 34: Stop the container

Run:

```bash

sudo podman stop cute-web

```

## What the command does

This sends the container's normal stop signal and waits for it to exit.

---

## Step 35: Confirm it stopped

Run:

```bash

sudo podman ps -a

```

Its status should show that it has exited.

---

## Step 36: Start it again

Run:

```bash

sudo podman start cute-web

```

## What the command does

This starts the existing stopped container.

It does not create a new container.

---

## Step 37: Remove the container

First stop it:

```bash

sudo podman stop cute-web

```

Then remove it:

```bash

sudo podman rm cute-web

```

## What the command does

```text

podman rm

```

Removes the container object.

The image remains available.

---

## Step 38: Remove the custom image

Run:

```bash

sudo podman rmi cute-web:1.0

```

## What the command does

```text

podman rmi

```

Removes a locally stored image.

If a container still depends on the image, Podman may refuse.

Remove dependent containers first.

---

# Part 9: Prepare the HedgeDoc deployment

## Step 39: Create the HedgeDoc directory

Run:

```bash

mkdir -p ~/ics0021/15/hedgedoc

cd ~/ics0021/15/hedgedoc

```

---

## Step 40: Create a private container network

Run:

```bash

sudo podman network create hedgedoc-net

```

## What the command does

```text

podman network create

```

Creates a network for container-to-container communication.

```text

hedgedoc-net

```

Is the network name.

Containers on this network can communicate using their container names.

---

## Step 41: Verify the network

Run:

```bash

sudo podman network ls

```

Look for:

```text

hedgedoc-net

```

Inspect it:

```bash

sudo podman network inspect hedgedoc-net

```

---

# Part 10: Pull and build the HedgeDoc image

## Step 42: Pull the official HedgeDoc image

Run:

```bash

sudo podman pull quay.io/hedgedoc/hedgedoc:1.12.3

```

## What the command does

This downloads the pinned HedgeDoc application image.

---

## Step 43: Create a HedgeDoc `Containerfile`

Run:

```bash

nano Containerfile

```

Paste:

```dockerfile

FROM quay.io/hedgedoc/hedgedoc:1.12.3

```

Save and exit Nano.

---

## Why build a local image?

The practice instructions include both:

```text

pull the image

build it

```

This `Containerfile` builds a locally named image from the pinned official image without changing the application.

---

## Step 44: Build the local HedgeDoc image

Run:

```bash

sudo podman build \

    -t localhost/week15-hedgedoc:1.0 \

    .

```

## What the command does

```text

-t localhost/week15-hedgedoc:1.0

```

Assigns a local image name and tag.

```text

.

```

Uses the current directory as the build context.

---

## Step 45: Confirm the image exists

Run:

```bash

sudo podman images

```

Look for:

```text

localhost/week15-hedgedoc

1.0

```

---

# Part 11: Create persistent volumes

## Step 46: Create the PostgreSQL data volume

Run:

```bash

sudo podman volume create hedgedoc-db

```

## What the command does

This creates a named volume for PostgreSQL database files.

The data remains after an individual database container is removed.

---

## Step 47: Create the HedgeDoc uploads volume

Run:

```bash

sudo podman volume create hedgedoc-uploads

```

## What the command does

This creates a named volume for HedgeDoc uploads.

---

## Step 48: List volumes

Run:

```bash

sudo podman volume ls

```

You should see:

```text

hedgedoc-db

hedgedoc-uploads

```

---

# Part 12: Start PostgreSQL

## Step 49: Pull PostgreSQL

Run:

```bash

sudo podman pull docker.io/library/postgres:16-alpine

```

## What the command does

This downloads the PostgreSQL 16 Alpine image.

---

## Step 50: Start the database container

Run:

```bash

sudo podman run \

    -d \

    --name hedgedoc-db \

    --network hedgedoc-net \

    -e POSTGRES_USER=hedgedoc \

    -e POSTGRES_PASSWORD=week15-db-password \

    -e POSTGRES_DB=hedgedoc \

    -v hedgedoc-db:/var/lib/postgresql/data \

    --restart=always \

    docker.io/library/postgres:16-alpine

```

## What the command does

```text

-d

```

Runs the container in the background.

```text

--name hedgedoc-db

```

Names the database container.

```text

--network hedgedoc-net

```

Connects it to the private network.

```text

-e

```

Sets environment variables inside the container.

```text

POSTGRES_USER

```

Creates the database user.

```text

POSTGRES_PASSWORD

```

Sets its password.

```text

POSTGRES_DB

```

Creates the HedgeDoc database.

```text

-v hedgedoc-db:/var/lib/postgresql/data

```

Mounts the named volume at PostgreSQL's data directory.

```text

--restart=always

```

Requests automatic restart according to the container engine's restart handling.

```text

docker.io/library/postgres:16-alpine

```

Selects the database image.

## Security note

The example password is for a course practice VM.

Use a strong secret in a real deployment.

---

## Step 51: Check the database logs

Run:

```bash

sudo podman logs hedgedoc-db

```

Look for a message indicating that PostgreSQL is ready to accept connections.

Follow the logs if needed:

```bash

sudo podman logs -f hedgedoc-db

```

Stop following with:

```text

Ctrl+C

```

---

# Part 13: Start HedgeDoc

## Step 52: Identify the hostname or address users will enter

Run:

```bash

hostname -f

```

Also run:

```bash

hostname -I

```

For this course setup, HedgeDoc can use the VM's reachable IPv4 address as `CMD_DOMAIN`.

Set it in a variable:

```bash

VM_ADDRESS=$(hostname -I | awk '{print $1}')

```

Display it:

```bash

printf '%s\n' "$VM_ADDRESS"

```

## What the command does

```text

hostname -I

```

Prints assigned IP addresses.

```text

awk '{print $1}'

```

Selects the first address.

Verify that this is the correct address for your course network before continuing.

If it is not, set the variable manually:

```bash

VM_ADDRESS=ACTUAL_VM_ADDRESS

```

---

## Step 53: Start the HedgeDoc container

Run:

```bash

sudo podman run \

    -d \

    --name hedgedoc \

    --network hedgedoc-net \

    -p 127.0.0.1:3000:3000 \

    -e CMD_DB_URL='postgres://hedgedoc:week15-db-password@hedgedoc-db:5432/hedgedoc' \

    -e CMD_DOMAIN="$VM_ADDRESS" \

    -e CMD_PORT=3000 \

    -e CMD_URL_ADDPORT=false \

    -e CMD_PROTOCOL_USESSL=false \

    -e CMD_URL_PATH=hedgedoc \

    -e CMD_ALLOW_ANONYMOUS=true \

    -e CMD_ALLOW_ANONYMOUS_EDITS=true \

    -e CMD_ALLOW_FREEURL=true \

    -e CMD_DEFAULT_PERMISSION=freely \

    -v hedgedoc-uploads:/hedgedoc/public/uploads \

    --restart=always \

    localhost/week15-hedgedoc:1.0

```

## What the command does

```text

--name hedgedoc

```

Names the application container.

```text

--network hedgedoc-net

```

Places it on the same private network as PostgreSQL.

```text

-p 127.0.0.1:3000:3000

```

Publishes container port 3000 on host loopback port 3000.

This is the key setting that prevents direct remote access.

```text

CMD_DB_URL

```

Tells HedgeDoc how to connect to PostgreSQL.

The hostname:

```text

hedgedoc-db

```

resolves through the private container network.

```text

CMD_DOMAIN

```

Sets the public hostname or address used in generated URLs.

```text

CMD_PORT=3000

```

Sets the service's internal listening port.

```text

CMD_URL_ADDPORT=false

```

Prevents HedgeDoc from adding backend port 3000 to public URLs.

Users reach it through Nginx on standard HTTP port 80.

```text

CMD_PROTOCOL_USESSL=false

```

Tells HedgeDoc that public URLs use ordinary HTTP.

```text

CMD_URL_PATH=hedgedoc

```

Configures HedgeDoc to run under:

```text

/hedgedoc/

```

The environment value does not begin or end with `/`.

```text

CMD_ALLOW_ANONYMOUS=true

```

Allows anonymous access.

```text

CMD_ALLOW_ANONYMOUS_EDITS=true

```

Allows anonymous editing for permitted notes.

```text

CMD_ALLOW_FREEURL=true

```

Allows freely chosen note paths where supported.

```text

CMD_DEFAULT_PERMISSION=freely

```

Sets the example's default note permission.

```text

-v hedgedoc-uploads:/hedgedoc/public/uploads

```

Provides persistent upload storage.

---

## Step 54: Check the containers

Run:

```bash

sudo podman ps

```

You should see:

```text

hedgedoc-db

hedgedoc

```

---

## Step 55: Inspect HedgeDoc logs

Run:

```bash

sudo podman logs hedgedoc

```

Follow them:

```bash

sudo podman logs -f hedgedoc

```

Stop with:

```text

Ctrl+C

```

Look for database connection errors, startup failures, or configuration errors.

---

# Part 14: Verify port 3000 is local-only

## Step 56: Inspect the listening socket

Run:

```bash

sudo ss -ltnp 'sport = :3000'

```

## Required result

The local address should be:

```text

127.0.0.1:3000

```

It must not be:

```text

0.0.0.0:3000

```

and must not be:

```text

[::]:3000

```

---

## Step 57: Inspect Podman port mappings

Run:

```bash

sudo podman port hedgedoc

```

## Expected output

A mapping equivalent to:

```text

3000/tcp -> 127.0.0.1:3000

```

---

## Step 58: Test HedgeDoc directly from the VM

Run:

```bash

curl -I http://127.0.0.1:3000/hedgedoc/

```

## What the command does

```text

-I

```

Requests response headers only.

A successful result may be:

```text

HTTP/1.1 200 OK

```

or a redirect such as:

```text

HTTP/1.1 302 Found

```

Both show that the backend is responding.

---

## Step 59: Do not add a firewalld rule for port 3000

Check the zone:

```bash

sudo firewall-cmd --zone="$ZONE" --list-ports

```

Port 3000 should not be listed.

Also check services:

```bash

sudo firewall-cmd --zone="$ZONE" --list-services

```

Only HTTP port 80 needs to be public for this exercise.

---

# Part 15: Allow Nginx to connect under SELinux

## Step 60: Check SELinux status

Run:

```bash

getenforce

```

Expected:

```text

Enforcing

```

---

## Step 61: Inspect the relevant boolean

Run:

```bash

getsebool httpd_can_network_connect

```

## What the command does

This displays whether web-server domains may initiate network connections.

Nginx normally runs under the SELinux web-server domain.

---

## Step 62: Enable proxy connections persistently

Run:

```bash

sudo setsebool -P httpd_can_network_connect on

```

## What the command does

```text

setsebool

```

Changes an SELinux boolean.

```text

-P

```

Makes the change persistent.

```text

httpd_can_network_connect

```

Controls whether web-server domains may initiate network connections.

```text

on

```

Enables the conditional policy.

This is needed because Nginx must connect to:

```text

127.0.0.1:3000

```

---

## Step 63: Verify the boolean

Run:

```bash

getsebool httpd_can_network_connect

```

Expected output:

```text

httpd_can_network_connect --> on

```

---

# Part 16: Configure the Nginx reverse proxy

## Step 64: Open the Week 15 configuration

Run:

```bash

sudo nano /etc/nginx/conf.d/week15.conf

```

Replace its contents with:

```nginx

map $http_upgrade $connection_upgrade {

    default upgrade;

    ''      close;

}

server {

    listen 80 default_server;

    listen [::]:80 default_server;

    server_name _;

    root /var/www/week15;

    index index.html;

    location = /hedgedoc {

        return 301 /hedgedoc/;

    }

    location /hedgedoc/ {

        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;

        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 300s;

    }

    location / {

        try_files $uri $uri/ =404;

    }

}

```

Save and exit Nano.

---

## What the reverse-proxy configuration does

### WebSocket connection map

```nginx

map $http_upgrade $connection_upgrade {

    default upgrade;

    ''      close;

}

```

This creates a variable named:

```text

$connection_upgrade

```

If the client requests a protocol upgrade, it becomes:

```text

upgrade

```

Otherwise, it becomes:

```text

close

```

This supports both ordinary HTTP and WebSocket connections.

---

### Redirect the path without a final slash

```nginx

location = /hedgedoc {

    return 301 /hedgedoc/;

}

```

This matches exactly:

```text

/hedgedoc

```

and redirects it to:

```text

/hedgedoc/

```

The final slash helps relative paths and application routing work consistently.

---

### Proxy the HedgeDoc path

```nginx

location /hedgedoc/ {

```

This matches requests beginning with:

```text

/hedgedoc/

```

---

### Backend target

```nginx

proxy_pass http://127.0.0.1:3000;

```

This forwards the request to HedgeDoc on the local-only backend port.

Because `proxy_pass` does not contain a URI after the host and port, Nginx preserves the complete request URI.

For example:

```text

/hedgedoc/example

```

is forwarded as:

```text

/hedgedoc/example

```

This matches `CMD_URL_PATH=hedgedoc`.

---

### HTTP version

```nginx

proxy_http_version 1.1;

```

Uses HTTP/1.1 toward the backend.

This is needed for standard WebSocket upgrade behavior on commonly deployed Nginx versions.

---

### Host header

```nginx

proxy_set_header Host $host;

```

Passes the client-requested host to HedgeDoc.

---

### Client address

```nginx

proxy_set_header X-Real-IP $remote_addr;

```

Passes the direct client's IP address.

---

### Forwarding chain

```nginx

proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

```

Passes the existing forwarding chain and adds the current client address.

---

### Original protocol

```nginx

proxy_set_header X-Forwarded-Proto $scheme;

```

Tells HedgeDoc whether the client used HTTP or HTTPS.

For this exercise, the value is:

```text

http

```

---

### WebSocket headers

```nginx

proxy_set_header Upgrade $http_upgrade;

proxy_set_header Connection $connection_upgrade;

```

Passes the headers required for a WebSocket protocol upgrade.

These headers are important for HedgeDoc's real-time collaboration functions.

---

### Proxy read timeout

```nginx

proxy_read_timeout 300s;

```

Allows a proxied connection to remain idle longer before Nginx closes it.

---

# Part 17: Test and reload Nginx

## Step 65: Test configuration syntax

Run:

```bash

sudo nginx -t

```

Required result:

```text

syntax is ok

test is successful

```

Do not reload Nginx if this command fails.

---

## Step 66: Reload Nginx

Run:

```bash

sudo systemctl reload nginx

```

## What the command does

This makes the running Nginx service reread its configuration while avoiding a complete service stop.

---

## Step 67: Check service status

Run:

```bash

sudo systemctl status nginx --no-pager

```

Look for:

```text

Active: active (running)

```

---

# Part 18: Test the completed setup locally

## Step 68: Test the static page

Run:

```bash

curl -s -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1/

```

Expected output:

```text

200

```

---

## Step 69: Test the redirect

Run:

```bash

curl -I http://127.0.0.1/hedgedoc

```

Expected result:

```text

301

```

and a location header pointing to:

```text

/hedgedoc/

```

---

## Step 70: Test HedgeDoc through Nginx

Run:

```bash

curl -I http://127.0.0.1/hedgedoc/

```

Expected result:

```text

200

```

or an expected application redirect.

The important point is that the response comes through Nginx port 80.

---

## Step 71: Follow redirects and inspect the page

Run:

```bash

curl -L http://127.0.0.1/hedgedoc/ |

    head -n 20

```

## What the command does

```text

-L

```

Follows redirects.

```text

head -n 20

```

Shows only the first 20 response lines.

Look for HTML associated with HedgeDoc.

---

## Step 72: Check for broken generated paths

Run:

```bash

curl -sL http://127.0.0.1/hedgedoc/ |

    grep -Eo '(src|href)="[^"]+"' |

    head -n 20

```

## What the command does

This extracts some `src` and `href` attributes from the HTML.

Generated application assets should normally use the configured HedgeDoc path rather than pointing to the backend port 3000.

---

# Part 19: Test from another machine

## Step 73: Test Nginx from your own computer

Run from your own computer:

```bash

curl -I http://VM_ADDRESS/

```

Expected:

```text

HTTP 200

```

---

## Step 74: Test HedgeDoc from your own computer

Run:

```bash

curl -I http://VM_ADDRESS/hedgedoc/

```

Expected:

```text

HTTP 200

```

or an application redirect.

Open this in a browser:

```text

http://VM_ADDRESS/hedgedoc/

```

---

## Step 75: Confirm direct port 3000 is unavailable remotely

From your own computer, try:

```bash

curl --connect-timeout 5 http://VM_ADDRESS:3000/hedgedoc/

```

## Expected result

The direct connection should fail because:

- Podman publishes port 3000 only on `127.0.0.1`.

- Firewalld does not expose port 3000.

This is the required result.

Do not change the mapping to:

```text

0.0.0.0:3000

```

---

# Part 20: Inspect the complete system

## Step 76: Inspect listeners

Run on the VM:

```bash

sudo ss -ltnp |

    grep -E ':(80|3000)\b'

```

## Required result

Port 80 should listen publicly through Nginx:

```text

0.0.0.0:80

```

and possibly:

```text

[::]:80

```

Port 3000 should listen only on:

```text

127.0.0.1:3000

```

---

## Step 77: Inspect Nginx processes

Run:

```bash

ps -ef | grep '[n]ginx'

```

## What the command does

This displays Nginx master and worker processes.

The brackets prevent the `grep` command from matching itself in the usual way.

---

## Step 78: Inspect container processes

Run:

```bash

sudo podman ps

```

You should see:

```text

hedgedoc-db

hedgedoc

```

---

## Step 79: Inspect container resource use

Run:

```bash

sudo podman stats --no-stream

```

## What the command does

This displays one snapshot of container CPU, memory, network, and process information.

```text

--no-stream

```

Prevents continuous updating.

---

## Step 80: Inspect Nginx logs

Run:

```bash

sudo tail -n 50 /var/log/nginx/access.log

```

## What the command does

This displays the most recent 50 access-log lines.

Check errors:

```bash

sudo tail -n 50 /var/log/nginx/error.log

```

---

## Step 81: Inspect service journal logs

Run:

```bash

sudo journalctl -u nginx --no-pager -n 50

```

## What the command does

This displays the latest Nginx service messages from the systemd journal.

---

# Part 21: Stop and start HedgeDoc

## Step 82: Stop the application container

Run:

```bash

sudo podman stop hedgedoc

```

Check:

```bash

sudo podman ps -a

```

---

## Step 83: Observe the reverse-proxy failure

Run:

```bash

curl -I http://127.0.0.1/hedgedoc/

```

Nginx should be running, but it cannot reach the stopped backend.

A likely result is:

```text

502 Bad Gateway

```

This demonstrates that Nginx and HedgeDoc are separate services.

---

## Step 84: Start HedgeDoc again

Run:

```bash

sudo podman start hedgedoc

```

Follow the logs:

```bash

sudo podman logs -f hedgedoc

```

Stop following with:

```text

Ctrl+C

```

Test again:

```bash

curl -I http://127.0.0.1/hedgedoc/

```

---

## Step 85: Stop the complete application stack

Run:

```bash

sudo podman stop hedgedoc hedgedoc-db

```

## Why this order matters

HedgeDoc should normally stop before its database.

This avoids the application attempting database operations after the database has already stopped.

---

## Step 86: Start the complete stack

Start the database first:

```bash

sudo podman start hedgedoc-db

```

Then start HedgeDoc:

```bash

sudo podman start hedgedoc

```

Check:

```bash

sudo podman ps

```

---

# Part 22: Remove containers without deleting data

## Step 87: Stop both containers

Run:

```bash

sudo podman stop hedgedoc hedgedoc-db

```

---

## Step 88: Remove both container objects

Run:

```bash

sudo podman rm hedgedoc hedgedoc-db

```

## What the command does

This removes the containers.

The named volumes remain:

```text

hedgedoc-db

hedgedoc-uploads

```

Therefore, persisted database and upload data are not removed by this command.

---

## Step 89: Verify the remaining volumes

Run:

```bash

sudo podman volume ls

```

---

# Part 23: Recreate containers from persistent data

To recreate the database container:

```bash

sudo podman run \

    -d \

    --name hedgedoc-db \

    --network hedgedoc-net \

    -e POSTGRES_USER=hedgedoc \

    -e POSTGRES_PASSWORD=week15-db-password \

    -e POSTGRES_DB=hedgedoc \

    -v hedgedoc-db:/var/lib/postgresql/data \

    --restart=always \

    docker.io/library/postgres:16-alpine

```

Then recreate HedgeDoc:

```bash

sudo podman run \

    -d \

    --name hedgedoc \

    --network hedgedoc-net \

    -p 127.0.0.1:3000:3000 \

    -e CMD_DB_URL='postgres://hedgedoc:week15-db-password@hedgedoc-db:5432/hedgedoc' \

    -e CMD_DOMAIN="$VM_ADDRESS" \

    -e CMD_PORT=3000 \

    -e CMD_URL_ADDPORT=false \

    -e CMD_PROTOCOL_USESSL=false \

    -e CMD_URL_PATH=hedgedoc \

    -e CMD_ALLOW_ANONYMOUS=true \

    -e CMD_ALLOW_ANONYMOUS_EDITS=true \

    -e CMD_ALLOW_FREEURL=true \

    -e CMD_DEFAULT_PERMISSION=freely \

    -v hedgedoc-uploads:/hedgedoc/public/uploads \

    --restart=always \

    localhost/week15-hedgedoc:1.0

```

Because the same named volumes are reused, container data should remain available.

---

# Part 24: Purge all HedgeDoc resources

## Warning

The commands in this section permanently delete the database and uploaded files.

Do not run them if the teacher expects the running setup to remain available.

Use this only when the practice session specifically asks you to purge all resources.

---

## Step 90: Stop the containers

Run:

```bash

sudo podman stop hedgedoc hedgedoc-db

```

If one is already stopped, Podman may report that condition.

---

## Step 91: Remove the containers

Run:

```bash

sudo podman rm hedgedoc hedgedoc-db

```

---

## Step 92: Remove the named volumes

Run:

```bash

sudo podman volume rm \

    hedgedoc-uploads \

    hedgedoc-db

```

## What the command does

This permanently removes:

- HedgeDoc uploads.

- PostgreSQL database contents.

---

## Step 93: Remove the network

Run:

```bash

sudo podman network rm hedgedoc-net

```

## What the command does

This removes the custom container network.

All containers must first be disconnected or removed.

---

## Step 94: Remove the local application image

Run:

```bash

sudo podman rmi localhost/week15-hedgedoc:1.0

```

---

## Step 95: Remove the pulled images if no longer needed

Run:

```bash

sudo podman rmi \

    quay.io/hedgedoc/hedgedoc:1.12.3 \

    docker.io/library/postgres:16-alpine

```

Podman may refuse if another container or image depends on them.

---

## Step 96: Remove unused resources carefully

Inspect first:

```bash

sudo podman system df

```

To remove unused images, containers, and networks:

```bash

sudo podman system prune

```

## Warning

Read the confirmation prompt carefully.

Do not add volume-removal options unless you intentionally want to delete unused volume data.

---

# Part 25: Final verification checklist

## Nginx is active

Run:

```bash

sudo systemctl is-active nginx

```

Required:

```text

active

```

---

## Nginx starts during boot

Run:

```bash

sudo systemctl is-enabled nginx

```

Required:

```text

enabled

```

---

## Nginx configuration is valid

Run:

```bash

sudo nginx -t

```

Required:

```text

syntax is ok

test is successful

```

---

## Static content works

Run:

```bash

curl -s -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1/

```

Required:

```text

200

```

---

## HedgeDoc containers are running

Run:

```bash

sudo podman ps

```

Required containers:

```text

hedgedoc-db

hedgedoc

```

---

## HedgeDoc backend works locally

Run:

```bash

curl -I http://127.0.0.1:3000/hedgedoc/

```

Required:

A valid HTTP response or application redirect.

---

## Nginx proxy works

Run:

```bash

curl -I http://127.0.0.1/hedgedoc/

```

Required:

A valid HTTP response or application redirect.

---

## Public HTTP is open

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --query-service=http

```

Required:

```text

yes

```

---

## Port 3000 is not opened in firewalld

Run:

```bash

sudo firewall-cmd --zone="$ZONE" --list-ports

```

Required:

Port 3000 is absent.

---

## Port 3000 is loopback-only

Run:

```bash

sudo ss -ltnp 'sport = :3000'

```

Required address:

```text

127.0.0.1:3000

```

Forbidden addresses:

```text

0.0.0.0:3000

[::]:3000

```

---

## Port 80 is publicly listening

Run:

```bash

sudo ss -ltnp 'sport = :80'

```

Nginx should listen on the VM's public interfaces.

---

## SELinux permits Nginx proxying

Run:

```bash

getsebool httpd_can_network_connect

```

Required:

```text

httpd_can_network_connect --> on

```

---

## Final combined test

Run:

```bash

printf 'Static page: '

curl -s -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1/

printf 'HedgeDoc through Nginx: '

curl -s -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1/hedgedoc/

printf 'HedgeDoc backend: '

curl -s -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1:3000/hedgedoc/

```

Expected structure:

```text

Static page: 200

HedgeDoc through Nginx: 200

HedgeDoc backend: 200

```

A HedgeDoc redirect code may appear instead of `200` in some responses. Follow it with:

```bash

curl -sL -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1/hedgedoc/

```

---

# Troubleshooting

## Nginx reports duplicate default server

Check:

```bash

sudo nginx -T 2>/dev/null |

    grep -nE 'listen .*80|default_server'

```

Remove `default_server` from one conflicting block or modify the existing block rather than creating a duplicate.

Always test afterward:

```bash

sudo nginx -t

```

---

## Nginx returns 502 Bad Gateway

Check whether HedgeDoc is running:

```bash

sudo podman ps

```

Check local backend access:

```bash

curl -I http://127.0.0.1:3000/hedgedoc/

```

Check logs:

```bash

sudo podman logs hedgedoc

sudo tail -n 50 /var/log/nginx/error.log

```

Check SELinux:

```bash

getsebool httpd_can_network_connect

```

Search for denials:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c nginx

```

---

## HedgeDoc cannot connect to PostgreSQL

Check both containers:

```bash

sudo podman ps -a

```

Check the database logs:

```bash

sudo podman logs hedgedoc-db

```

Check HedgeDoc logs:

```bash

sudo podman logs hedgedoc

```

Verify both use the same network:

```bash

sudo podman inspect hedgedoc-db |

    grep -A 10 -B 2 hedgedoc-net

sudo podman inspect hedgedoc |

    grep -A 10 -B 2 hedgedoc-net

```

Verify the database URL contains:

```text

@hedgedoc-db:5432/hedgedoc

```

---

## HedgeDoc HTML loads but assets fail

Confirm that HedgeDoc was started with:

```text

CMD_URL_PATH=hedgedoc

CMD_URL_ADDPORT=false

CMD_PROTOCOL_USESSL=false

```

Check the generated HTML:

```bash

curl -sL http://127.0.0.1/hedgedoc/ |

    grep -Eo '(src|href)="[^"]+"' |

    head -n 30

```

Check Nginx's proxy location:

```nginx

location /hedgedoc/ {

    proxy_pass http://127.0.0.1:3000;

}

```

The absence of a URI after port 3000 preserves the original `/hedgedoc/` request path.

---

## Real-time collaboration does not work

Check that Nginx includes:

```nginx

proxy_http_version 1.1;

proxy_set_header Upgrade $http_upgrade;

proxy_set_header Connection $connection_upgrade;

```

Also confirm the `map` block exists at the top level of the HTTP configuration:

```nginx

map $http_upgrade $connection_upgrade {

    default upgrade;

    ''      close;

}

```

Then test and reload:

```bash

sudo nginx -t

sudo systemctl reload nginx

```

---

# Quick command reference

## Install tools

```bash

sudo dnf install -y nginx podman curl policycoreutils-python-utils

```

## Start Nginx

```bash

sudo systemctl enable --now nginx

```

## Test Nginx configuration

```bash

sudo nginx -t

```

## Reload Nginx

```bash

sudo systemctl reload nginx

```

## Pull an image

```bash

sudo podman pull IMAGE

```

## Build an image

```bash

sudo podman build -t IMAGE_NAME:TAG .

```

## Start a container

```bash

sudo podman run -d --name NAME IMAGE

```

## List containers

```bash

sudo podman ps

sudo podman ps -a

```

## View logs

```bash

sudo podman logs CONTAINER

```

## Stop a container

```bash

sudo podman stop CONTAINER

```

## Start an existing container

```bash

sudo podman start CONTAINER

```

## Remove a container

```bash

sudo podman rm CONTAINER

```

## Remove an image

```bash

sudo podman rmi IMAGE

```

## Create a network

```bash

sudo podman network create NETWORK

```

## Create a volume

```bash

sudo podman volume create VOLUME

```

## Inspect local listeners

```bash

sudo ss -ltnp

```

## Allow Nginx to connect to upstream services

```bash

sudo setsebool -P httpd_can_network_connect on

```

---

# Main concepts to remember

## Static web server

Nginx reads files from a configured document root and returns them directly to clients.

## Container image

A read-only template used to create containers.

## Container

A running or stopped instance created from an image.

## Container network

A virtual network allowing containers to communicate.

## Container volume

Persistent storage whose lifecycle is separate from an individual container.

## Port publishing

Connects a host address and port to a container port.

```text

127.0.0.1:3000:3000

```

means:

```text

Host loopback port 3000 -> container port 3000

```

## Reverse proxy

Nginx accepts a client request, passes it to HedgeDoc, receives the response, and returns it to the client.

## Local-only backend

HedgeDoc is bound to:

```text

127.0.0.1:3000

```

so remote clients must use Nginx.

## Public frontend

Nginx listens on:

```text

port 80

```

and exposes:

```text

/hedgedoc/

```

## WebSocket proxying

Real-time connections need Nginx to pass the `Upgrade` and `Connection` headers explicitly.

## Most important final requirement

The correct exposure is:

```text

Remote clients -> Nginx port 80 -> /hedgedoc/ -> local HedgeDoc port 3000

```

Remote clients must not connect directly to:

```text

VM_ADDRESS:3000

```