## What the homework wants from you

A systemd service named:

```text

ics0021-selinux-app.service

```

runs a TCP application on:

```text

127.0.0.1:8123

```

The application is already installed, but SELinux initially prevents parts of it from working.

You must keep SELinux in:

```text

Enforcing

```

and create a separate SELinux policy module that gives the confined application only the permissions it needs.

The supplied module:

```text

ics0021_week12_base

```

already defines:

- The application process domain.

- The executable file type.

- The configuration file type.

- The log file type.

- The state-data file type.

- The TCP port type.

- File-context mappings.

- The systemd domain transition.

Your module must reference those existing types.

Your module must not redeclare them with new `type` statements.

The finished service must be able to:

1. Bind to and listen on `127.0.0.1:8123`.

2. Read the reply prefix from:

```text

/etc/ics0021-selinux/response.txt

```

3. Append each normal request to:

```text

/var/log/ics0021-selinux/requests.log

```

4. Write the latest normal request to:

```text

/var/lib/ics0021-selinux/last-request

```

5. Reply with:

```text

PREFIX request=REQUEST

```

6. Process `STATE` by reading the saved last request.

7. Process `LOG TOKEN` by checking whether the token was logged.

8. Continue working after:

```bash

restorecon

```

9. Continue working after restarting the service.

10. Continue working while SELinux is enforcing.

The optional port task is to associate the supplied custom port type with TCP port 8123.

Full points are still possible if TCP port 8123 remains labeled:

```text

http_cache_port_t

```

as long as the application works.

---

# What you must not do

Do not disable SELinux.

Do not run:

```bash

sudo setenforce 0

```

Do not make the application domain permissive.

Do not run the service in an unconfined domain.

Do not relabel files using only `chcon`.

Do not redeclare the types already present in the supplied base module.

Do not install an unreviewed policy generated from every denial on the system.

Do not use unfiltered audit logs because unrelated system denials are also visible.

---

# Important SELinux concepts

## SELinux domain

A running process has an SELinux type that acts as its domain.

The application should run in the custom domain defined by the supplied base module.

A policy rule uses the source domain to describe:

```text

Which process is requesting access?

```

---

## SELinux object type

Files, directories, sockets, and ports have SELinux types.

A policy rule uses a target type to describe:

```text

What protected object is the process trying to access?

```

---

## Object class

The object class describes what kind of object is involved.

Examples include:

```text

file

dir

tcp_socket

```

---

## Permission

A permission describes the requested operation.

Examples include:

```text

read

open

getattr

write

append

create

add_name

search

name_bind

```

---

## Example rule structure

A rule can look like:

```text

allow SOURCE_DOMAIN TARGET_TYPE:OBJECT_CLASS { PERMISSIONS };

```

This means:

```text

Allow a process in SOURCE_DOMAIN

to perform PERMISSIONS

on an object of TARGET_TYPE

whose class is OBJECT_CLASS.

```

The actual type names must come from the supplied base policy and your AVC records.

---

# Part 1: Connect to the course VM

## Step 1: Connect from your own computer

Run this on your own computer:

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

All remaining commands are run inside the course VM.

---

# Part 2: Create a homework workspace

## Step 2: Create the Week 12 directory

Run:

```bash

mkdir -p ~/ics0021/12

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

```text

~/ics0021/12

```

Is your Week 12 homework directory.

Move into it:

```bash

cd ~/ics0021/12

```

Confirm your location:

```bash

pwd

```

Expected path:

```text

/home/YOUR_USERNAME/ics0021/12

```

---

# Part 3: Confirm SELinux is enforcing

## Step 3: Check the current SELinux mode

Run:

```bash

getenforce

```

## What the command does

This prints the current SELinux enforcement mode.

## Required output

```text

Enforcing

```

Possible modes are:

```text

Enforcing

Permissive

Disabled

```

The homework must be completed in `Enforcing` mode.

---

## Step 4: Display detailed SELinux status

Run:

```bash

sestatus

```

## What the command does

This displays detailed SELinux information, including:

- Whether SELinux is enabled.

- Current mode.

- Configured mode.

- Loaded policy name.

- Policy MLS status.

Confirm that the current mode is enforcing.

---

## Step 5: Check the persistent SELinux configuration

Run:

```bash

grep '^SELINUX=' /etc/selinux/config

```

## What the command does

```text

grep

```

Searches a text file.

```text

^SELINUX=

```

Matches a line beginning with `SELINUX=`.

```text

/etc/selinux/config

```

Contains persistent SELinux mode configuration.

The desired line is:

```text

SELINUX=enforcing

```

Do not edit this file to disable SELinux.

---

# Part 4: Install the policy-development tools

## Step 6: Install the required packages

Run:

```bash

sudo dnf install -y \

    policycoreutils \

    policycoreutils-python-utils \

    selinux-policy-devel \

    checkpolicy \

    setools-console \

    audit \

    nmap-ncat

```

## What the command does

```text

sudo

```

Runs the command with administrative privileges.

```text

dnf install

```

Installs packages and their dependencies.

```text

-y

```

Automatically confirms the installation transaction.

```text

policycoreutils

```

Provides core SELinux utilities such as `semodule` and `restorecon`.

```text

policycoreutils-python-utils

```

Provides management and analysis tools such as `semanage` and `audit2allow`.

```text

selinux-policy-devel

```

Provides the SELinux policy development build environment and reference-policy interfaces.

```text

checkpolicy

```

Provides SELinux policy compilation tools.

```text

setools-console

```

Provides policy-query tools such as `seinfo` and `sesearch`.

```text

audit

```

Provides audit tools such as `ausearch`.

```text

nmap-ncat

```

Provides `ncat`, which can connect to the TCP service.

---

## Step 7: Confirm the important commands exist

Run:

```bash

command -v getenforce

command -v ausearch

command -v audit2allow

command -v semodule

command -v restorecon

command -v semanage

command -v seinfo

command -v sesearch

command -v ncat

```

## What the command does

```text

command -v

```

Displays the executable that the shell will use for a command.

Each command should print a path.

---

# Part 5: Inspect the supplied base policy

## Step 8: List the supplied policy files

Run:

```bash

sudo find /usr/local/src/ics0021-week12 -maxdepth 2 -type f -printf '%p\n' | sort

```

## What the command does

```text

find

```

Searches the filesystem.

```text

/usr/local/src/ics0021-week12

```

Is the supplied policy directory.

```text

-maxdepth 2

```

Limits the search depth.

```text

-type f

```

Shows regular files.

```text

-printf '%p\n'

```

Prints each complete path.

```text

sort

```

Sorts the paths alphabetically.

Look for files ending in:

```text

.te

.if

.fc

.pp

cil

```

The most important readable files are normally:

```text

.te

.fc

```

---

## Step 9: Display the readable policy files

Run:

```bash

sudo grep -R -n -E \

'^(policy_module|type |typeattribute|files_type|logging_log_file|corenet_port|/|gen_context|interface)' \

/usr/local/src/ics0021-week12

```

## What the command does

This searches the supplied policy for important definitions.

```text

-R

```

Searches recursively.

```text

-n

```

Shows line numbers.

```text

-E

```

Uses an extended regular expression.

The search attempts to show:

- Module declarations.

- Type declarations.

- Type attributes.

- File-type definitions.

- Log-type definitions.

- Port-type definitions.

- File-context mappings.

- Interface definitions.

---

## Step 10: Read the complete type-enforcement file

First locate it:

```bash

sudo find /usr/local/src/ics0021-week12 -type f -name '*.te' -print

```

Then display the actual file:

```bash

sudo less /usr/local/src/ics0021-week12/NAME_OF_BASE_FILE.te

```

Replace:

```text

NAME_OF_BASE_FILE.te

```

with the filename shown by `find`.

## What the command does

```text

less

```

Opens a file in a scrollable viewer.

Useful controls:

```text

Space

```

Move down one page.

```text

b

```

Move back one page.

```text

/word

```

Search for `word`.

```text

n

```

Move to the next occurrence.

```text

q

```

Exit.

## What to identify

Write down the actual names of:

```text

Application domain:

Executable type:

Configuration type:

Log type:

State-data type:

TCP port type:

```

Do not guess them.

Do not create new types with similar names.

---

## Step 11: Read the file-context mappings

Locate the `.fc` file:

```bash

sudo find /usr/local/src/ics0021-week12 -type f -name '*.fc' -print

```

Display it:

```bash

sudo cat /usr/local/src/ics0021-week12/NAME_OF_BASE_FILE.fc

```

Replace the placeholder with the actual filename.

## What the command does

The `.fc` file contains path patterns and the SELinux types assigned to those paths.

Look for mappings covering:

```text

/etc/ics0021-selinux

/var/log/ics0021-selinux

/var/lib/ics0021-selinux

```

Also identify the executable path used by the service.

---

## Step 12: Copy the supplied policy into your homework directory

Run:

```bash

cp -a /usr/local/src/ics0021-week12 ~/ics0021/12/supplied-policy

```

## What the command does

```text

cp

```

Copies files.

```text

-a

```

Uses archive mode, preserving directory structure and metadata where possible.

This gives you a local reference copy.

Do not edit and reinstall the teacher's base module as your solution.

---

# Part 6: Inspect the installed base module

## Step 13: Confirm that the base module is installed

Run:

```bash

sudo semodule -l | grep '^ics0021_week12_base'

```

## What the command does

```text

semodule -l

```

Lists installed SELinux policy modules.

```text

grep '^ics0021_week12_base'

```

Shows the supplied base module.

## Expected result

A line beginning with:

```text

ics0021_week12_base

```

should appear.

---

## Step 14: Inspect matching SELinux types

Run:

```bash

seinfo -t | grep ics0021

```

## What the command does

```text

seinfo

```

Queries the loaded SELinux policy.

```text

-t

```

Lists types.

```text

grep ics0021

```

Filters the output for course-related type names.

Compare these names with the supplied `.te` and `.fc` files.

---

# Part 7: Inspect the service and installed paths

## Step 15: Display the service definition

Run:

```bash

systemctl cat ics0021-selinux-app.service

```

## What the command does

This displays the complete systemd unit definition, including any drop-in configuration.

Identify:

- The executable path.

- The service user, if specified.

- The command line.

- Any working directory.

- Restart behavior.

---

## Step 16: Check the current service status

Run:

```bash

sudo systemctl status ics0021-selinux-app.service --no-pager -l

```

## What the command does

```text

systemctl status

```

Displays the service state and recent messages.

```text

--no-pager

```

Prints directly to the terminal.

```text

-l

```

Prevents long lines from being shortened.

The service may currently be failed because of SELinux.

That is expected at the beginning.

---

## Step 17: Display recent service logs

Run:

```bash

sudo journalctl -u ics0021-selinux-app.service --no-pager -n 50

```

## What the command does

```text

journalctl

```

Reads systemd journal logs.

```text

-u ics0021-selinux-app.service

```

Filters by this unit.

```text

-n 50

```

Shows the latest 50 messages.

Look for application errors, but remember that the detailed SELinux denial is normally found in the audit log.

---

## Step 18: Inspect the protected files and directories

Run:

```bash

sudo find \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux \

    -maxdepth 2 \

    -printf '%M %u:%g %p\n'

```

## What the command does

This displays standard Linux permissions and ownership.

```text

%M

```

Shows symbolic permissions.

```text

%u:%g

```

Shows owner and group.

```text

%p

```

Shows the path.

SELinux permissions are separate from these normal Unix permissions.

Both access-control systems must permit the operation.

---

## Step 19: Inspect SELinux contexts

Run:

```bash

sudo ls -ldZ \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

Then run:

```bash

sudo ls -lZ \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

## What the command does

```text

ls -Z

```

Displays SELinux contexts.

A context generally contains:

```text

SELinux user:role:type:level

```

The most important part for this homework is the type.

Confirm that:

- The response file has the supplied configuration type.

- The request log has the supplied log type.

- The state file has the supplied state-data type.

- The directories have their expected supplied types.

---

# Part 8: Restore the supplied file contexts

## Step 20: Preview what `restorecon` would change

Run:

```bash

sudo restorecon -nRv \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

## What the command does

```text

restorecon

```

Restores SELinux contexts according to installed file-context mappings.

```text

-n

```

Uses no-change mode.

It reports proposed changes without applying them.

```text

-R

```

Processes directories recursively.

```text

-v

```

Uses verbose output.

Review the output before applying changes.

---

## Step 21: Apply the persistent mapped contexts

Run:

```bash

sudo restorecon -Rv \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

## What the command does

This applies the labels defined by the installed SELinux file-context mappings.

## Why this survives later `restorecon`

The labels come from policy mappings rather than a one-time `chcon` operation.

When `restorecon` runs again, it reads the same mappings and restores the same expected types.

---

## Step 22: Restore the executable's context

Use the executable path shown by:

```bash

systemctl cat ics0021-selinux-app.service

```

Then run:

```bash

sudo restorecon -v /ACTUAL/PATH/TO/APPLICATION

```

Replace the placeholder with the actual path.

## What the command does

This restores the executable type defined by the supplied base policy.

Do not guess the executable path.

---

# Part 9: Verify the service domain transition

## Step 23: Restart the service

Run:

```bash

sudo systemctl restart ics0021-selinux-app.service

```

## What the command does

This stops and starts the service.

A failure is possible at this stage because the custom allow rules do not yet exist.

---

## Step 24: Check whether the process exists

Run:

```bash

pgrep -a -f ics0021-selinux

```

## What the command does

```text

pgrep

```

Searches running processes.

```text

-a

```

Displays the command line.

```text

-f

```

Matches against the complete command line.

If no process appears, inspect the service and audit logs.

---

## Step 25: Inspect the process domain

Run:

```bash

ps -eZ | grep ics0021-selinux

```

## What the command does

```text

ps -eZ

```

Displays all processes with SELinux contexts.

```text

grep ics0021-selinux

```

Filters for the application.

## Required result

The process type should be the custom application domain supplied by:

```text

ics0021_week12_base

```

It must not run as an unconfined type.

If the process does not start, collect the startup denials first and build the initial policy module as explained below.

---

# Part 10: Check the TCP port label

## Step 26: Check TCP port 8123

Run:

```bash

sudo semanage port -l | grep -w 8123

```

## What the command does

```text

semanage port -l

```

Lists persistent SELinux port-type associations.

```text

grep -w 8123

```

Selects entries containing port 8123 as a whole word.

The assignment says the port may currently be associated with:

```text

http_cache_port_t

```

That is accepted if the application works.

---

## Step 27: Check whether anything is listening

Run:

```bash

sudo ss -ltnp 'sport = :8123'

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

Shows numerical addresses and ports.

```text

-p

```

Shows associated processes when permissions allow.

```text

sport = :8123

```

Filters for a local source port of 8123.

The expected listening address is:

```text

127.0.0.1:8123

```

If the service is not listening yet, continue with denial collection.

---

# Part 11: Clear the time boundary for testing

## Step 28: Record the current audit time

Run:

```bash

date

```

## What the command does

This prints the current date and time.

You will use the keyword:

```text

recent

```

with `ausearch`, but recording the time helps distinguish new tests from older events.

---

## Step 29: Restart the service to generate a fresh startup denial

Run:

```bash

sudo systemctl restart ics0021-selinux-app.service

```

Then immediately inspect filtered denials:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux

```

## What the search command does

```text

ausearch

```

Searches Linux audit records.

```text

-m AVC,USER_AVC

```

Selects SELinux access-vector denial types.

```text

-ts recent

```

Selects recent records.

```text

-c ics0021-selinux

```

Filters by the application's command name.

## Important

Use this filtered command throughout the homework.

The setup exposes normally suppressed denials, so unrelated system denials may exist.

---

# Part 12: Build an initial policy from startup denials

## Why this may require more than one iteration

If SELinux prevents the program from binding to its port, the process may exit before it attempts to read or write its files.

You may therefore need to:

1. Add the permission needed for startup.

2. Restart the service.

3. Exercise the file behavior.

4. Collect the next denials.

5. Update the policy.

This is normal for an enforcing-mode workflow.

---

## Step 30: Save the current filtered denial records

Run:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux \

    > ~/ics0021/12/ics0021-startup.avc

```

## What the command does

```text

>

```

Redirects command output into a file.

The saved file contains only recently filtered application denials.

Check it:

```bash

cat ~/ics0021/12/ics0021-startup.avc

```

If the file contains no AVC records, check:

```bash

sudo journalctl -u ics0021-selinux-app.service --no-pager -n 50

```

and verify the process command name used in audit records.

---

## Step 31: Ask `audit2allow` for an explanation

Run:

```bash

audit2allow -w -i ~/ics0021/12/ics0021-startup.avc

```

## What the command does

```text

audit2allow

```

Analyzes SELinux AVC records.

```text

-w

```

Produces a human-readable explanation.

```text

-i

```

Reads audit records from the specified input file.

This does not install a policy.

---

## Step 32: Generate a candidate module source

Run:

```bash

audit2allow -m ics0021_week12_local \

    -i ~/ics0021/12/ics0021-startup.avc \

    > ~/ics0021/12/ics0021_week12_local.te

```

## What the command does

```text

-m ics0021_week12_local

```

Generates policy source for a module with that name.

```text

-i

```

Reads the saved AVC records.

```text

>

```

Writes the generated type-enforcement source to a `.te` file.

This still does not install the module.

---

## Step 33: Review the generated policy source

Run:

```bash

cat ~/ics0021/12/ics0021_week12_local.te

```

## What to check

The file should contain a module declaration similar to:

```text

module ics0021_week12_local 1.0;

```

or another valid generated format.

It should contain a `require` block naming types that already exist.

It should contain `allow` rules based on the denials.

It must not contain declarations such as:

```text

type EXISTING_TYPE;

```

outside a `require` block.

## Important distinction

This is correct:

```text

require {

    type EXISTING_TYPE;

}

```

Inside a `require` block, the line means:

```text

This module requires a type defined by another module.

```

This would be incorrect outside `require`:

```text

type EXISTING_TYPE;

```

Outside the block, that would attempt to declare the type again.

---

# Part 13: Compile and install the initial module

## Step 34: Generate a complete candidate package

Run:

```bash

cd ~/ics0021/12

```

Then run:

```bash

sudo audit2allow -M ics0021_week12_local \

    -i ~/ics0021/12/ics0021-startup.avc

```

## What the command does

```text

-M ics0021_week12_local

```

Builds a loadable policy package.

The command normally creates:

```text

ics0021_week12_local.te

ics0021_week12_local.pp

```

## Important

Review the generated `.te` file again before installing the `.pp` file:

```bash

cat ~/ics0021/12/ics0021_week12_local.te

```

Do not install it if it contains rules for unrelated source domains or unrelated objects.

---

## Step 35: Install the reviewed policy module

Run:

```bash

sudo semodule -i ~/ics0021/12/ics0021_week12_local.pp

```

## What the command does

```text

semodule

```

Manages installed SELinux policy modules.

```text

-i

```

Installs or upgrades the specified module.

```text

.pp

```

Is the compiled SELinux policy package.

---

## Step 36: Confirm that the module is installed

Run:

```bash

sudo semodule -l | grep '^ics0021_week12_local'

```

## Expected result

A line beginning with:

```text

ics0021_week12_local

```

should appear.

---

## Step 37: Restart the service

Run:

```bash

sudo systemctl restart ics0021-selinux-app.service

```

Check its status:

```bash

sudo systemctl status ics0021-selinux-app.service --no-pager -l

```

Check the listener:

```bash

sudo ss -ltnp 'sport = :8123'

```

If the service now listens, continue to application testing.

If it still fails, collect fresh filtered AVC records and repeat the review and rebuild process.

---

# Part 14: Test every application behavior

## Important

You must trigger every required behavior.

A policy generated only from startup may allow the socket but still lack file permissions.

Use a unique token so you can test logging and state.

Set a shell variable:

```bash

TOKEN="week12-$(date +%s)"

```

Display it:

```bash

printf '%s\n' "$TOKEN"

```

## What the command does

```text

date +%s

```

Prints the current Unix timestamp.

This makes the test token unlikely to match an older request.

---

## Step 38: Send a normal request

Run:

```bash

printf '%s\n' "$TOKEN" | ncat 127.0.0.1 8123

```

## What the command does

```text

printf '%s\n' "$TOKEN"

```

Prints the token and a newline.

```text

|

```

Sends it to Ncat.

```text

ncat

```

Creates a TCP connection.

```text

127.0.0.1

```

Connects to the loopback address.

```text

8123

```

Connects to the application's TCP port.

## Expected response

The response should have this structure:

```text

PREFIX request=TOKEN

```

The actual prefix comes from:

```text

/etc/ics0021-selinux/response.txt

```

If the command fails or hangs, inspect:

```bash

sudo systemctl status ics0021-selinux-app.service --no-pager -l

sudo journalctl -u ics0021-selinux-app.service --no-pager -n 50

sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux

```

---

## Step 39: Test the `STATE` command

Run:

```bash

printf 'STATE\n' | ncat 127.0.0.1 8123

```

## What the command does

This asks the application to read and return information from its saved state file.

The result should contain the latest normal request token.

The `STATE` command is a control command. The exact output format is determined by the application, so verify that your token appears.

---

## Step 40: Test the `LOG TOKEN` command

Run:

```bash

printf 'LOG %s\n' "$TOKEN" | ncat 127.0.0.1 8123

```

## What the command does

This asks the application to check whether the token is present in its request log.

The result should indicate that the request was logged.

The exact response wording is determined by the supplied application.

---

# Part 15: Collect the file-access denials

## Step 41: Save new filtered AVC records

Run:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux \

    > ~/ics0021/12/ics0021-all.avc

```

Inspect them:

```bash

cat ~/ics0021/12/ics0021-all.avc

```

## What to look for

Look for denials involving:

- The supplied application domain.

- The supplied configuration type.

- The supplied log type.

- The supplied state-data type.

- The supplied port type or current port type.

- Classes such as `file`, `dir`, and `tcp_socket`.

- Requested permissions such as `read`, `open`, `append`, `write`, `create`, or `name_bind`.

Do not copy type names from this guide.

Use the actual names visible in your policy and audit records.

---

## Step 42: Ask for a human-readable analysis

Run:

```bash

audit2allow -w -i ~/ics0021/12/ics0021-all.avc

```

## What the command does

This explains the AVC records without installing a policy.

---

## Step 43: Generate the updated candidate module

Run:

```bash

cd ~/ics0021/12

```

Then run:

```bash

sudo audit2allow -M ics0021_week12_local \

    -i ~/ics0021/12/ics0021-all.avc

```

## What the command does

This rebuilds:

```text

ics0021_week12_local.te

ics0021_week12_local.pp

```

using the full set of filtered denials.

---

## Step 44: Review the complete generated source

Run:

```bash

less ~/ics0021/12/ics0021_week12_local.te

```

Verify all of the following:

- The source domain is the supplied application domain.

- The target types belong to this application or are directly required for its socket operation.

- Existing types appear in the `require` block.

- Existing types are not redeclared outside the `require` block.

- The rules correspond to behavior you tested.

- The module does not contain unrelated domains.

- The module does not grant broad access to generic types without evidence.

- The module does not make the domain permissive.

Exit with:

```text

q

```

---

# Part 16: Understand the expected categories of permissions

The exact rules depend on your VM's AVC records.

Do not paste placeholder rules into the policy.

The finished module will normally need to cover these categories.

## Configuration access

The application must be able to:

- Search the configuration directory.

- Open the response file.

- Read it.

- Read its attributes.

Conceptually:

```text

Application domain -> configuration directory: search

Application domain -> configuration file: open, read, getattr

```

---

## Log access

The application must be able to:

- Search the log directory.

- Open the request log.

- Append to or write the log.

- Read the log for `LOG TOKEN`.

- Read attributes.

If the application creates the log itself, it may also need:

- Directory write.

- Directory add-name.

- File create.

Only grant creation permissions if the AVC records show that the application creates the file.

---

## State-data access

The application must be able to:

- Search the state directory.

- Open the state file.

- Write the latest request.

- Read the file for `STATE`.

- Read attributes.

If the application creates or replaces the file, the AVC records may show additional requirements such as:

- Directory write.

- Directory add-name.

- File create.

- File unlink.

- File rename.

Grant only operations demonstrated by the application's real behavior.

---

## TCP socket access

The application must be able to:

- Create or use its TCP socket.

- Bind to the correct address and port.

- Listen.

- Accept client connections.

- Communicate through accepted sockets.

Some socket operations may already be permitted by existing interfaces or attributes.

Use the AVC records and generated policy as evidence.

---

# Part 17: Install the reviewed final module

## Step 45: Install the updated module

After reviewing the `.te` source, run:

```bash

sudo semodule -i ~/ics0021/12/ics0021_week12_local.pp

```

## What the command does

This replaces the previously installed version of the module with the updated version.

---

## Step 46: Rebuild policy state if necessary

Normally, `semodule -i` applies the module automatically.

Confirm it remains installed:

```bash

sudo semodule -l | grep '^ics0021_week12_local'

```

---

# Part 18: Restore contexts and restart

## Step 47: Restore all relevant contexts again

Run:

```bash

sudo restorecon -Rv \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

Also restore the executable using its real path:

```bash

sudo restorecon -v /ACTUAL/PATH/TO/APPLICATION

```

## What this proves

If the application works afterward, the solution is not depending on temporary `chcon` labels.

---

## Step 48: Restart the service

Run:

```bash

sudo systemctl restart ics0021-selinux-app.service

```

Check it:

```bash

sudo systemctl status ics0021-selinux-app.service --no-pager -l

```

Check the listener:

```bash

sudo ss -ltnp 'sport = :8123'

```

---

## Step 49: Reconfirm enforcing mode

Run:

```bash

getenforce

```

Required output:

```text

Enforcing

```

---

# Part 19: Perform the final functional test

## Step 50: Create a fresh token

Run:

```bash

FINAL_TOKEN="final-$(date +%s)"

```

Display it:

```bash

printf '%s\n' "$FINAL_TOKEN"

```

---

## Step 51: Send the final normal request

Run:

```bash

printf '%s\n' "$FINAL_TOKEN" | ncat 127.0.0.1 8123

```

The response must have the structure:

```text

PREFIX request=FINAL_TOKEN

```

---

## Step 52: Verify the saved state through the application

Run:

```bash

printf 'STATE\n' | ncat 127.0.0.1 8123

```

The output should contain:

```text

FINAL_TOKEN

```

---

## Step 53: Verify the log through the application

Run:

```bash

printf 'LOG %s\n' "$FINAL_TOKEN" | ncat 127.0.0.1 8123

```

The application's response should indicate that the token was logged.

---

## Step 54: Check for remaining denials

Run:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux

```

## Expected result

There should be no new denial preventing required application behavior.

If new denials appear:

1. Identify which required test caused them.

2. Save the filtered records.

3. Analyze them with `audit2allow -w`.

4. Update the candidate policy.

5. Review the `.te` file.

6. Compile and install the updated module.

7. Repeat the functional tests.

Do not solve a denial by disabling enforcement.

---

# Part 20: Optional custom port-type association

## Important

This part is optional.

The assignment allows TCP port 8123 to remain:

```text

http_cache_port_t

```

as long as the complete application works.

Only attempt this after the required behavior is working.

---

## Step 55: Identify the supplied port type

Read it from the supplied policy:

```bash

sudo grep -R -n -E 'port_type|corenet_port|_port_t' \

    /usr/local/src/ics0021-week12

```

Also compare it with:

```bash

seinfo -t | grep ics0021

```

Write down the exact supplied port type.

---

## Step 56: Inspect the current port association

Run:

```bash

sudo semanage port -l | grep -w 8123

```

Do not continue until you know:

- The current type.

- The supplied custom port type.

- Whether another range entry covers TCP port 8123.

---

## Step 57: Modify the existing association if appropriate

General form:

```bash

sudo semanage port -m -t SUPPLIED_PORT_TYPE -p tcp 8123

```

Replace:

```text

SUPPLIED_PORT_TYPE

```

with the exact port type from the supplied module.

## What the command does

```text

semanage port

```

Manages persistent SELinux port-type mappings.

```text

-m

```

Modifies an existing mapping.

```text

-t SUPPLIED_PORT_TYPE

```

Assigns the selected SELinux port type.

```text

-p tcp

```

Selects the TCP protocol.

```text

8123

```

Is the port number.

## Important

If there is no modifiable exact entry, `-m` may fail.

Do not blindly switch to `-a`.

First inspect:

```bash

sudo semanage port -l | grep -E '(^|[ ,])8123([ ,]|$)'

```

Because this task is optional, leave the original working association in place if modifying it would risk breaking the service.

---

## Step 58: Verify the optional mapping

Run:

```bash

sudo semanage port -l | grep -w 8123

```

Restart the service:

```bash

sudo systemctl restart ics0021-selinux-app.service

```

Test it:

```bash

printf 'port-test\n' | ncat 127.0.0.1 8123

```

If it produces a new `name_bind` denial, your separate policy may need to reference the supplied port type.

Use the actual denial as evidence.

---

# Part 21: Restore normal `dontaudit` behavior

## What `dontaudit` means here

The setup disabled the effect of `dontaudit` rules so normally hidden denials are visible.

This makes troubleshooting easier but also produces more unrelated audit output.

After finishing, you may restore normal behavior.

---

## Step 59: Restore normal `dontaudit` behavior

Run:

```bash

sudo semodule -B

```

## What the command does

```text

semodule

```

Manages SELinux policy modules.

```text

-B

```

Rebuilds and reloads the policy.

In this exercise, it restores the normal handling of `dontaudit` rules.

## Important

This does not disable SELinux.

Check afterward:

```bash

getenforce

```

It must still print:

```text

Enforcing

```

Restart and retest the service after rebuilding:

```bash

sudo systemctl restart ics0021-selinux-app.service

printf 'post-rebuild-test\n' | ncat 127.0.0.1 8123

```

---

# Part 22: Query the installed allow rules

## Step 60: Find the real application domain

Use the process listing:

```bash

ps -eZ | grep ics0021-selinux

```

Copy the process type from the SELinux context.

---

## Step 61: Query rules for the application domain

General form:

```bash

sesearch -A -s ACTUAL_APPLICATION_DOMAIN

```

Replace:

```text

ACTUAL_APPLICATION_DOMAIN

```

with the actual type.

## What the command does

```text

sesearch

```

Searches the loaded SELinux policy.

```text

-A

```

Searches allow rules.

```text

-s

```

Selects a source type or domain.

This can produce a large amount of output.

Filter it for course-specific types:

```bash

sesearch -A -s ACTUAL_APPLICATION_DOMAIN | grep ics0021

```

---

# Part 23: Test persistence explicitly

## Step 62: Restore contexts one more time

Run:

```bash

sudo restorecon -Rv \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

---

## Step 63: Restart the service one more time

Run:

```bash

sudo systemctl restart ics0021-selinux-app.service

```

---

## Step 64: Create a persistence-test token

Run:

```bash

PERSIST_TOKEN="persist-$(date +%s)"

```

---

## Step 65: Test all behavior after `restorecon` and restart

Run:

```bash

printf '%s\n' "$PERSIST_TOKEN" | ncat 127.0.0.1 8123

```

Run:

```bash

printf 'STATE\n' | ncat 127.0.0.1 8123

```

Run:

```bash

printf 'LOG %s\n' "$PERSIST_TOKEN" | ncat 127.0.0.1 8123

```

Confirm that:

- The normal reply contains the configured prefix.

- The normal reply contains the request.

- `STATE` finds the last request.

- `LOG TOKEN` confirms that it was written to the log.

---

## Step 66: Check the final mode and status

Run:

```bash

getenforce

```

Required:

```text

Enforcing

```

Run:

```bash

sudo systemctl is-active ics0021-selinux-app.service

```

Required:

```text

active

```

Run:

```bash

sudo ss -ltnp 'sport = :8123'

```

Required:

A listener on:

```text

127.0.0.1:8123

```

---

# Part 24: Keep the final policy source

## Step 67: Confirm your homework files

Run:

```bash

ls -l ~/ics0021/12

```

Keep at least:

```text

ics0021_week12_local.te

ics0021_week12_local.pp

```

The `.te` file is the readable policy source.

The `.pp` file is the compiled module installed with `semodule`.

Also keep the saved AVC files if useful:

```text

ics0021-startup.avc

ics0021-all.avc

```

---

## Step 68: Save a final module listing

Run:

```bash

sudo semodule -l | grep -E '^ics0021_week12_(base|local)'

```

## Expected result

Both the supplied base module and your separate local module should appear.

Your solution should not replace or modify the identity of the supplied base module.

---

# Final checklist

## SELinux mode

```bash

getenforce

```

Required:

```text

Enforcing

```

---

## Supplied module installed

```bash

sudo semodule -l | grep '^ics0021_week12_base'

```

---

## Separate local module installed

```bash

sudo semodule -l | grep '^ics0021_week12_local'

```

---

## Correct service domain

```bash

ps -eZ | grep ics0021-selinux

```

Required:

- The process uses the supplied custom application domain.

- It is not unconfined.

- It has not been made permissive.

---

## Correct file contexts

```bash

sudo ls -ldZ \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

```bash

sudo ls -lZ \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

Required:

- Configuration paths use supplied configuration labels.

- Log paths use supplied log labels.

- State paths use supplied state-data labels.

---

## Service active

```bash

sudo systemctl is-active ics0021-selinux-app.service

```

Required:

```text

active

```

---

## Listener active

```bash

sudo ss -ltnp 'sport = :8123'

```

Required:

```text

127.0.0.1:8123

```

---

## Normal request works

```bash

CHECK_TOKEN="check-$(date +%s)"

printf '%s\n' "$CHECK_TOKEN" | ncat 127.0.0.1 8123

```

Required format:

```text

PREFIX request=CHECK_TOKEN

```

---

## State works

```bash

printf 'STATE\n' | ncat 127.0.0.1 8123

```

Required:

The output includes the most recent normal request.

---

## Log check works

```bash

printf 'LOG %s\n' "$CHECK_TOKEN" | ncat 127.0.0.1 8123

```

Required:

The application confirms that the token was logged.

---

## Survives context restoration

```bash

sudo restorecon -Rv \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

The application must still work afterward.

---

## Survives restart

```bash

sudo systemctl restart ics0021-selinux-app.service

```

The application must still work afterward.

---

## No forbidden shortcuts

Confirm that you did not:

- Disable SELinux.

- Switch the system to permissive mode.

- Make the application domain permissive.

- Run the application unconfined.

- Depend on temporary `chcon` labels.

- Redeclare supplied types.

- Replace the supplied base module.

- Install rules from unrelated AVC messages.

---

# Troubleshooting commands

## Show service status

```bash

sudo systemctl status ics0021-selinux-app.service --no-pager -l

```

## Show service logs

```bash

sudo journalctl -u ics0021-selinux-app.service --no-pager -n 50

```

## Show filtered SELinux denials

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux

```

## Show file labels

```bash

sudo ls -lZ \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

## Show process labels

```bash

ps -eZ | grep ics0021-selinux

```

## Show port labels

```bash

sudo semanage port -l | grep -w 8123

```

## Show installed course modules

```bash

sudo semodule -l | grep ics0021

```

## Restore persistent labels

```bash

sudo restorecon -Rv \

    /etc/ics0021-selinux \

    /var/log/ics0021-selinux \

    /var/lib/ics0021-selinux

```

## Explain saved AVC records

```bash

audit2allow -w -i ~/ics0021/12/ics0021-all.avc

```

## Rebuild the local candidate module

```bash

cd ~/ics0021/12

sudo audit2allow -M ics0021_week12_local \

    -i ~/ics0021/12/ics0021-all.avc

```

## Install the reviewed module

```bash

sudo semodule -i ~/ics0021/12/ics0021_week12_local.pp

```

---

# Most important concepts to remember

## SELinux must remain enforcing

```bash

getenforce

```

must show:

```text

Enforcing

```

## The supplied module defines the types

Your module references them inside a `require` block.

It must not redeclare them.

## AVC records are evidence

Use the filtered audit search:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c ics0021-selinux

```

## `audit2allow` produces a candidate

It does not replace understanding or review.

Always inspect the generated `.te` source before installing the module.

## `restorecon` verifies persistent labeling

A correct solution continues to work after:

```bash

sudo restorecon -Rv PATHS

```

## Restart verifies persistent policy

A correct solution continues to work after:

```bash

sudo systemctl restart ics0021-selinux-app.service

```

## Application commands verify protected file behavior

```text

Normal request -> reads prefix, appends log, writes state

STATE          -> reads state

LOG TOKEN      -> reads and searches the log

```