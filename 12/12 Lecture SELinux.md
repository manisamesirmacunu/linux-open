## What this week's material wants you to understand

This week's material introduces SELinux and expects you to understand:

1. The difference between Discretionary Access Control and Mandatory Access Control.

2. How normal Linux permissions and SELinux work together.

3. Why SELinux is described as a whitelist-based security system.

4. The advantages of restricting processes with detailed policies.

5. The basic SELinux architecture.

6. The meaning of subjects, objects, actions, types, contexts, domains, policies, booleans, and modules.

7. How to inspect SELinux contexts on users, processes, and files.

8. The difference between SELinux users, Linux users, roles, types, and levels.

9. What the targeted policy is.

10. The basic ideas behind MLS and MCS.

11. The difference between enforcing, permissive, and disabled modes.

12. How to check and temporarily change SELinux enforcement mode.

13. How SELinux file labels work.

14. Why persistent labels should be configured through policy mappings rather than only with `chcon`.

15. How to inspect available SELinux types, users, roles, booleans, and modules.

16. Why disabling SELinux is not normally a proper solution to an access denial.

The practical commands in this guide are intended for a Rocky Linux 9 course VM.

---

# 1. Discretionary Access Control

## What is DAC?

DAC means:

```text

Discretionary Access Control

```

Traditional Linux file permissions are an example of DAC.

A file's owner can normally control permissions through commands such as:

```bash

chmod

```

The system uses information such as:

- File owner.

- File group.

- User identity.

- Group membership.

- Read permission.

- Write permission.

- Execute permission.

- Access Control Lists.

Example:

```text

-rw-r----- alice developers report.txt

```

This means:

```text

Owner alice:

read and write

Group developers:

read

Other users:

no access

```

The owner can often change these permissions.

---

## Command: Inspect ordinary Linux permissions

Run:

```bash

ls -l /etc/passwd

```

## What the command is for

This displays traditional Linux permissions, ownership, size, date, and filename.

## Command breakdown

```text

ls

```

Lists files.

```text

-l

```

Uses a detailed listing.

```text

/etc/passwd

```

Is the file being inspected.

## Example output

```text

-rw-r--r--. 1 root root 2150 Dec 10 12:00 /etc/passwd

```

The permission string is:

```text

-rw-r--r--

```

Its sections mean:

```text

-

```

Regular file.

```text

rw-

```

Owner can read and write.

```text

r--

```

Group can read.

```text

r--

```

Others can read.

The dot after the permission string can indicate that additional security information, such as an SELinux context, exists.

---

# 2. Mandatory Access Control

## What is MAC?

MAC means:

```text

Mandatory Access Control

```

Under MAC, access is controlled through a centrally defined security policy.

The file owner cannot bypass the SELinux policy just by changing ordinary file permissions.

SELinux uses:

- Security contexts.

- Types.

- Domains.

- Policy rules.

- Object classes.

- Fine-grained permissions.

SELinux asks a question in this general form:

```text

May subject perform action on object?

```

Example:

```text

May the web server process read a file in a user's home directory?

```

---

## DAC and SELinux work together

For an action to succeed, the relevant security checks must permit it.

Conceptually:

```text

Traditional Linux DAC permissions must allow the action.

SELinux policy must also allow the action.

```

If DAC denies access, adding an SELinux policy rule does not fix the ordinary Unix permission problem.

If DAC allows access but SELinux denies it, changing the file to mode `0777` does not necessarily fix the SELinux denial.

Both control systems matter.

---

## Example

Suppose a process wants to read:

```text

/srv/example/data.txt

```

The file has:

```text

-rw-r--r--

```

The traditional permissions may allow the process to read the file.

However, if the process domain is:

```text

httpd_t

```

and the file type is not one that `httpd_t` may read, SELinux can still deny access.

---

# 3. Whitelisting and blacklisting

## Blacklisting

A blacklist-based system allows actions by default and creates rules to block known unwanted behavior.

Conceptually:

```text

Allow everything except the listed forbidden operations.

```

The limitation is that unknown unwanted operations may remain allowed.

---

## Whitelisting

A whitelist-based system denies operations unless they are explicitly permitted.

Conceptually:

```text

Deny everything except operations allowed by policy.

```

SELinux policy follows this general approach.

A process cannot access an object merely because no rule explicitly denies it.

A policy rule must permit the interaction.

---

# 4. AppArmor and Linux Security Modules

AppArmor is another Mandatory Access Control system commonly associated with Debian and Ubuntu systems.

SELinux and AppArmor are implemented through the Linux Security Modules framework.

The Linux Security Modules framework provides security hooks inside the kernel that security modules can use when access decisions are made.

SELinux commonly bases policy decisions on labels and types.

AppArmor commonly uses path-oriented profiles.

They solve similar confinement problems using different policy models.

---

# 5. Advantages of SELinux

## Fine-grained actions

Traditional permissions primarily provide:

```text

read

write

execute

```

SELinux can distinguish more specific operations, such as:

```text

open a file

read a file

append to a file

create a file

remove a filename

search a directory

bind to a network port

connect to a network port

transition into another domain

signal another process

```

---

## Fine-grained subject-to-object rules

SELinux can specify:

```text

A process in domain X may perform action Y on objects with type Z.

```

Example:

```text

A web server process may read web-content files.

```

This does not automatically mean that it can read:

- User home files.

- SSH private keys.

- System password hashes.

- Database files.

- Arbitrary log files.

---

## Restrictions can apply to root-owned processes

A process running under Linux user `root` can still be confined by an SELinux domain.

Root privileges do not automatically eliminate SELinux policy checks.

This limits the actions available to a compromised privileged service.

---

## Auditing

SELinux denials can be recorded through the Linux audit system.

The records can help identify:

- The source process.

- The source domain.

- The target type.

- The object class.

- The requested operation.

- Whether SELinux denied it.

---

## Development support

SELinux can reveal when an application attempts an unexpected operation.

For example, an application that should only read a configuration file may unexpectedly attempt to:

- Modify another file.

- Connect to an external server.

- Read a user's home directory.

- Execute another program.

The denial can expose behavior that the developer did not expect.

---

# 6. Examples of attacks SELinux can limit

SELinux is not a replacement for securely configuring an application.

It can reduce the damage after an application is compromised or misconfigured.

## DNS service example

A DNS service may become vulnerable because dynamic updates are configured too broadly.

SELinux can restrict which files, sockets, and resources the DNS service process may access.

---

## Web path traversal

A vulnerable web application may allow a request containing path traversal such as:

```text

../../../../etc/shadow

```

Traditional application logic should prevent this.

SELinux can provide an additional layer by preventing the web-server domain from reading types outside the web content it is allowed to access.

---

## Memory-related attacks

SELinux policy and related memory-execution restrictions can reduce some dangerous process behaviors.

The exact protection depends on:

- The active policy.

- Kernel support.

- Process domain.

- Executable labeling.

- SELinux booleans.

- Other system-hardening features.

---

# 7. SELinux architecture

## High-level access decision

When a process requests an operation, the kernel evaluates the security information.

Conceptually:

```text

Process requests an operation

        |

        v

Traditional Linux permission checks

        |

        v

SELinux policy decision

        |

        +---- allowed ----> operation proceeds

        |

        +---- denied -----> operation fails and may be logged

```

---

## Security server

The SELinux security server contains the policy logic used to make access decisions.

It evaluates:

- Source context.

- Target context.

- Object class.

- Requested permission.

- Loaded policy.

---

## Access Vector Cache

The Access Vector Cache is commonly abbreviated as:

```text

AVC

```

It caches recent SELinux access decisions.

This avoids recalculating the complete policy decision for every repeated operation.

SELinux denial records are often referred to as:

```text

AVC denials

```

---

## Policy

The SELinux policy defines permitted interactions.

It can contain:

- Types.

- Domains.

- Roles.

- Users.

- Type transitions.

- File-context mappings.

- Port mappings.

- Allow rules.

- Conditional rules controlled by booleans.

- Policy modules.

---

# 8. SELinux terminology

## Subject

A subject is the active entity attempting an operation.

Usually, the subject is a process.

Example:

```text

Apache web server process

```

Its domain may be:

```text

httpd_t

```

---

## Object

An object is the resource the subject is attempting to access.

Objects can include:

- Files.

- Directories.

- Sockets.

- Ports.

- Processes.

- Devices.

- Filesystems.

- Symbolic links.

Example:

```text

A web page stored on disk

```

Its type may be:

```text

httpd_sys_content_t

```

---

## Action

The action is what the subject wants to do to the object.

Examples include:

```text

read

write

append

execute

create

unlink

search

connect

name_bind

transition

```

---

## SELinux access question

The main policy question is:

```text

May SUBJECT perform ACTION on OBJECT?

```

Example:

```text

May a process in httpd_t read a file labeled home_t?

```

SELinux evaluates the loaded policy to answer the question.

---

# 9. Type

A type is the primary SELinux policy label used for Type Enforcement.

Examples include:

```text

httpd_t

```

A process domain used by the web server.

```text

httpd_sys_content_t

```

A type for web content.

```text

home_root_t

```

A type associated with home-directory roots.

```text

ssh_home_t

```

A type associated with SSH files in home directories.

Types commonly end in:

```text

_t

```

This is a naming convention, not a shell command requirement.

---

# 10. Domain

A domain is a type applied to a process.

For example:

```text

httpd_t

```

is a type, but when it labels a process it is described as the process's domain.

The domain determines what the process may do under SELinux policy.

---

## Command: Display process contexts

Run:

```bash

ps axZ

```

## What the command is for

This displays running processes with their SELinux contexts.

## Command breakdown

```text

ps

```

Displays process information.

```text

a

```

Shows processes associated with terminals from all users.

```text

x

```

Includes processes without a controlling terminal.

```text

Z

```

Displays SELinux contexts.

## Example structure

```text

system_u:system_r:sshd_t:s0  1234 ?  Ss  0:00 /usr/sbin/sshd

```

The process domain is:

```text

sshd_t

```

---

## Alternative command

Run:

```bash

ps -eZ

```

## What the command does

```text

-e

```

Shows all processes.

```text

-Z

```

Shows SELinux contexts.

This is often easier to read when filtering a process.

---

## Filter for a service

Example:

```bash

ps -eZ | grep httpd

```

## What the command does

```text

|

```

Sends the process list to `grep`.

```text

grep httpd

```

Displays lines containing `httpd`.

If Apache is running in its expected confined domain, its context should normally contain:

```text

httpd_t

```

---

# 11. SELinux context

A context is also called a security context or label.

A common context format is:

```text

user:role:type:level

```

Example process context:

```text

system_u:system_r:httpd_t:s0

```

The components are:

```text

system_u

```

SELinux user.

```text

system_r

```

SELinux role.

```text

httpd_t

```

SELinux type or process domain.

```text

s0

```

Security level.

For Type Enforcement in the targeted policy, the type is usually the most important component during ordinary service troubleshooting.

---

# 12. Inspect your own context

## Command: Display the current process's SELinux context

Run:

```bash

id -Z

```

## What the command is for

This displays the SELinux context associated with your current shell.

## Example

An unconfined login may look similar to:

```text

unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

```

Its parts are:

```text

unconfined_u

```

SELinux user.

```text

unconfined_r

```

SELinux role.

```text

unconfined_t

```

Process domain.

```text

s0-s0:c0.c1023

```

Level and category range.

The exact result depends on the system and user mapping.

---

## Command: Display normal Linux identity information

Run:

```bash

id

```

## What the command is for

This displays the ordinary Linux identity:

- User ID.

- Primary group.

- Supplementary groups.

Compare:

```bash

id

```

with:

```bash

id -Z

```

The first displays Linux account information.

The second displays the SELinux context.

---

# 13. Inspect file contexts

## Command: Display a file's SELinux context

Run:

```bash

ls -lZ /etc/passwd

```

## What the command is for

This displays both ordinary file information and the SELinux context.

## Example structure

```text

-rw-r--r--. root root system_u:object_r:passwd_file_t:s0 /etc/passwd

```

The type is:

```text

passwd_file_t

```

---

## Command: Display only the SELinux context

Run:

```bash

stat -c '%C %n' /etc/passwd

```

## What the command is for

```text

stat

```

Displays file metadata.

```text

-c

```

Uses a custom output format.

```text

%C

```

Displays the SELinux security context.

```text

%n

```

Displays the filename.

---

## Command: Inspect a directory recursively

Run:

```bash

ls -lZR /var/www

```

## What the command does

```text

-Z

```

Shows SELinux contexts.

```text

-R

```

Lists directories recursively.

## Warning

Recursive output can be very long.

Use it only for a reasonably small directory.

---

# 14. Policy

A policy is the entire set of SELinux security rules and definitions.

A policy can define:

- Which domains exist.

- Which object types exist.

- Which domains can access which object types.

- Which operations are allowed.

- Which domain transitions occur.

- How files should be labeled.

- Which ports have which types.

- Conditional rules controlled by booleans.

An allow rule has a general structure like:

```text

allow SOURCE_TYPE TARGET_TYPE:OBJECT_CLASS PERMISSION;

```

Example concept:

```text

Allow a web-server domain to read web-content files.

```

The loaded policy contains many rules, not only one rule.

---

# 15. Boolean

A boolean is a toggle that enables or disables optional conditional policy rules.

Changing a boolean does not create an arbitrary new rule.

It activates or deactivates rules already designed into the policy.

---

## Command: List SELinux booleans

Run:

```bash

getsebool -a

```

## What the command is for

This displays SELinux booleans and their current states.

Possible values are:

```text

on

off

```

The output can be long.

---

## Search for web-server booleans

Run:

```bash

getsebool -a | grep httpd

```

## What the command does

This displays booleans whose names or lines contain `httpd`.

---

## Query one boolean

Run:

```bash

getsebool httpd_can_network_connect

```

## What the command is for

This displays the current state of the selected boolean.

Possible output:

```text

httpd_can_network_connect --> off

```

or:

```text

httpd_can_network_connect --> on

```

---

## Temporarily enable a boolean

Run:

```bash

sudo setsebool httpd_can_network_connect on

```

## What the command is for

This enables the boolean in the currently running policy.

## Command breakdown

```text

sudo

```

Runs with administrative privileges.

```text

setsebool

```

Changes an SELinux boolean.

```text

httpd_can_network_connect

```

Is the boolean name.

```text

on

```

Enables it.

## Is this persistent?

No.

Without `-P`, the change may not survive a reboot or policy reload.

---

## Persistently enable a boolean

Run:

```bash

sudo setsebool -P httpd_can_network_connect on

```

## What the command is for

This enables the boolean and stores the change persistently.

## Command breakdown

```text

-P

```

Makes the change persistent.

## Important warning

Persistent boolean changes can take longer because the policy store must be updated.

Do not enable a boolean merely because its name appears related.

First check its description and whether it is appropriate.

---

## Display a boolean's description

Run:

```bash

semanage boolean -l | grep httpd_can_network_connect

```

## What the command is for

This displays information about the specified SELinux boolean.

The output includes its current and default state and a description.

---

# 16. Policy module

A module is a collection of SELinux policy rules and definitions that can be installed into or removed from the policy store.

Different software packages can provide separate policy modules.

A local administrator can also create a custom module for a local application.

Modules make policy easier to organize and maintain.

---

## Command: List installed policy modules

Run:

```bash

sudo semodule -l

```

## What the command is for

This lists installed SELinux policy modules.

## Command breakdown

```text

semodule

```

Manages SELinux policy modules.

```text

-l

```

Lists modules.

The output can be long.

---

## Search for one module

Example:

```bash

sudo semodule -l | grep httpd

```

This filters the module list for entries containing `httpd`.

No output does not necessarily mean Apache has no SELinux policy. Rules can be organized under a differently named module.

---

## Display full module information

Run:

```bash

sudo semodule -lfull

```

## What the command is for

This displays more detailed module information, including priorities.

---

# 17. SELinux users

An SELinux user is not the same thing as a Linux login user.

SELinux users can include names such as:

```text

unconfined_u

user_u

staff_u

sysadm_u

xguest_u

```

A Linux login account can be mapped to an SELinux user.

That mapping influences which roles and domains are available to the login.

---

## Correct command: List SELinux users from policy

Run:

```bash

seinfo -u

```

## What the command is for

This lists SELinux users defined in the loaded policy.

## Important correction

The command is:

```bash

seinfo -u

```

It is not:

```bash

selinux -u

```

The `seinfo` command is supplied by SELinux policy-analysis tools.

---

## List Linux-to-SELinux user mappings

Run:

```bash

sudo semanage login -l

```

## What the command is for

This displays mappings from Linux login names to SELinux users.

The output can contain entries such as:

```text

Login Name

SELinux User

MLS/MCS Range

Service

```

A mapping for:

```text

__default__

```

applies to login accounts without a more specific mapping.

---

## Display SELinux user definitions

Run:

```bash

sudo semanage user -l

```

## What the command is for

This displays SELinux users and information such as:

- Labeling prefix.

- MLS or MCS level.

- Allowed roles.

---

# 18. SELinux roles

A role connects SELinux users to domains.

Examples can include:

```text

system_r

staff_r

sysadm_r

webadm_r

dbadm_r

secadm_r

```

Roles are particularly important in Role-Based Access Control and confined administrator configurations.

---

## Correct command: List roles

Run:

```bash

seinfo -r

```

## What the command is for

This displays SELinux roles defined in the loaded policy.

## Important correction

Use:

```bash

seinfo -r

```

Do not use:

```bash

selinux -r

```

---

# 19. List SELinux types

## Command

Run:

```bash

seinfo -t

```

## What the command is for

This lists SELinux types defined in the loaded policy.

The output can be extremely long.

Filter it:

```bash

seinfo -t | grep httpd

```

This displays type names containing `httpd`.

---

# 20. Targeted policy

A Linux system can contain different SELinux policy stores, but only one policy is active at a time.

On Rocky Linux and Red Hat Enterprise Linux systems, the active policy is commonly:

```text

targeted

```

The targeted policy confines selected services and domains while also supporting unconfined users and processes where policy permits them.

It should not be understood as meaning that SELinux only has rules for a tiny list of daemons.

The loaded targeted policy contains extensive rules, types, attributes, and interfaces.

---

## Command: Show the active policy type

Run:

```bash

sestatus

```

Look for a line similar to:

```text

Loaded policy name: targeted

```

---

## Read the configured policy type

Run:

```bash

grep '^SELINUXTYPE=' /etc/selinux/config

```

## What the command does

This displays the persistent policy-store selection.

Typical output:

```text

SELINUXTYPE=targeted

```

---

## List policy stores

Run:

```bash

ls -l /etc/selinux/

```

## What the command is for

This lists SELinux configuration and policy-store directories.

You may see a directory named:

```text

targeted

```

The presence of a policy directory does not by itself prove it is active.

Use `sestatus` to identify the active policy.

---

# 21. MLS and MCS

## MLS

MLS means:

```text

Multi-Level Security

```

MLS uses sensitivity levels.

Conceptual examples are:

```text

Unclassified

Confidential

Secret

Top Secret

```

SELinux sensitivity levels use values such as:

```text

s0

s1

s2

```

The supported numeric range depends on policy configuration.

A level may look like:

```text

s0

```

or:

```text

s0-s0

```

---

## Bell-LaPadula concept

A simplified confidentiality model is often described as:

```text

No read up

No write down

```

This is intended to prevent subjects with lower clearance from reading higher-sensitivity information and to prevent higher-sensitivity information from being written into lower-sensitivity objects.

The exact active SELinux policy behavior depends on its configured MLS rules.

---

## MCS

MCS means:

```text

Multi-Category Security

```

MCS uses categories.

Examples:

```text

c0

c1

c2

```

A category set can look like:

```text

c0,c3,c7

```

A category range can look like:

```text

c0.c1023

```

Categories can be used to isolate resources that otherwise have the same SELinux type.

Containers commonly use categories for isolation.

---

## Example context with categories

```text

system_u:system_r:container_t:s0:c10,c20

```

The components are:

```text

system_u

```

SELinux user.

```text

system_r

```

Role.

```text

container_t

```

Type or domain.

```text

s0:c10,c20

```

Sensitivity level and categories.

---

## Inspect contexts containing level information

Run:

```bash

id -Z

```

For files:

```bash

ls -lZ /etc/passwd

```

For processes:

```bash

ps -eZ | head

```

## What `head` does

Without options, `head` prints the first ten lines.

It limits long output.

---

# 22. SELinux enforcement modes

SELinux has three main states or modes:

```text

Enforcing

Permissive

Disabled

```

---

## Enforcing

In enforcing mode:

- SELinux policy is loaded.

- Policy rules are enforced.

- Disallowed operations are blocked.

- Denials are normally logged.

This is the normal secure operating mode.

---

## Permissive

In permissive mode:

- SELinux policy is loaded.

- SELinux evaluates requests.

- Operations that SELinux would deny are generally allowed.

- Denials are logged.

Permissive mode can help during policy development because the application can continue beyond its first denial and reveal additional required operations.

Permissive mode reduces protection and should not be treated as the final solution to a policy problem.

---

## Disabled

When SELinux is fully disabled:

- SELinux policy is not enforced.

- SELinux access decisions are not performed normally.

- SELinux denials are not generated in the same useful way.

- Files created while disabled may lack correct SELinux labeling.

Re-enabling SELinux after it has been disabled can require relabeling.

---

# 23. Check the current enforcement mode

## Command: `getenforce`

Run:

```bash

getenforce

```

## What the command is for

This prints the current SELinux mode.

Possible output:

```text

Enforcing

```

```text

Permissive

```

```text

Disabled

```

This is the quickest command for checking the current mode.

---

## Command: `sestatus`

Run:

```bash

sestatus

```

## What the command is for

This displays a more detailed SELinux status report.

Information can include:

- SELinux status.

- Mount point.

- Configuration-file mode.

- Current mode.

- Policy mode.

- Loaded policy name.

- MLS status.

- Policy version.

Use `getenforce` for a quick check and `sestatus` for detail.

---

# 24. Temporarily change enforcement mode

## Temporarily switch to enforcing

Run:

```bash

sudo setenforce 1

```

## What the command is for

This changes a running SELinux system from permissive to enforcing mode.

## Command breakdown

```text

setenforce

```

Changes SELinux enforcement mode at runtime.

```text

1

```

Means enforcing.

Confirm:

```bash

getenforce

```

Expected:

```text

Enforcing

```

---

## Temporarily switch to permissive

Run:

```bash

sudo setenforce 0

```

## What the command is for

This changes a running SELinux system from enforcing to permissive mode.

```text

0

```

Means permissive.

Confirm:

```bash

getenforce

```

Expected:

```text

Permissive

```

## Important

This does not work if SELinux is fully disabled.

It also does not permanently update `/etc/selinux/config`.

## Course safety note

Do not use permissive mode to bypass a Week 12 task that explicitly requires enforcing mode.

Use it only when the exercise or troubleshooting method specifically allows it.

---

# 25. Persistent SELinux mode

## Inspect the configuration file

Run:

```bash

grep -E '^(SELINUX|SELINUXTYPE)=' /etc/selinux/config

```

## What the command is for

This displays persistent SELinux mode and policy selection.

Typical output:

```text

SELINUX=enforcing

SELINUXTYPE=targeted

```

---

## Open the configuration file

Run:

```bash

sudo nano /etc/selinux/config

```

## What the command is for

This opens the persistent SELinux configuration.

## Nano controls

Save:

```text

Ctrl+O

```

Confirm the filename:

```text

Enter

```

Exit:

```text

Ctrl+X

```

## Important

Do not change this file unless the exercise explicitly requires it.

An incorrect change can reduce security or create labeling problems.

---

# 26. Boot parameters

SELinux behavior can also be influenced through kernel command-line parameters.

## `enforcing=0`

This starts SELinux in permissive mode for that boot.

Policy is loaded, and denials can still be logged.

This can be useful when troubleshooting a boot failure caused by policy enforcement.

---

## `selinux=0`

This fully disables SELinux for that boot.

Policy enforcement and normal SELinux denial logging are unavailable.

Files created while SELinux is disabled may require relabeling later.

---

## Inspect the current kernel command line

Run:

```bash

cat /proc/cmdline

```

## What the command is for

This displays the kernel parameters used for the current boot.

Look for parameters such as:

```text

enforcing=0

selinux=0

```

If neither appears, SELinux startup behavior follows the normal configuration and system setup.

---

## Persistent disabling with `grubby`

A command such as:

```bash

sudo grubby --update-kernel ALL --args selinux=0

```

adds `selinux=0` to kernel command lines managed by `grubby`.

## Command breakdown

```text

grubby

```

Manages bootloader kernel entries.

```text

--update-kernel ALL

```

Updates all known kernel boot entries.

```text

--args selinux=0

```

Adds the kernel argument.

## Strong warning

Do not run this as a normal SELinux troubleshooting step.

It persistently alters boot configuration and fully disables SELinux after reboot.

The Week 12 work requires SELinux, so this command is informational only unless a future boot-recovery exercise explicitly instructs you to use it.

---

# 27. SELinux labeling

## Labels are stored with filesystem objects

SELinux file contexts are associated with filesystem objects, commonly through extended attributes.

They are not simply recalculated from the pathname every time a file is accessed.

This matters because:

- Moving a file may preserve its old context.

- Copying a file can create a new inode and produce different labeling behavior.

- Two paths can refer to the same inode through hard links.

- A file can have an unexpected context even if its pathname looks correct.

---

## Command: Inspect extended attributes

Run:

```bash

getfattr -n security.selinux /etc/passwd

```

## What the command is for

This reads the `security.selinux` extended attribute.

## If the command is missing

Install its package:

```bash

sudo dnf install attr

```

Then retry the command.

## Result

The output should contain the file's raw SELinux context.

---

# 28. Temporary label changes with `chcon`

## Command: Change a file's type temporarily

General form:

```bash

sudo chcon -t TYPE_NAME FILE_PATH

```

Example educational syntax:

```bash

sudo chcon -t httpd_sys_content_t /srv/example/index.html

```

## What the command is for

```text

chcon

```

Changes an object's current SELinux context.

```text

-t

```

Changes only the type component.

```text

httpd_sys_content_t

```

Is the desired type.

```text

/srv/example/index.html

```

Is the target file.

## Important limitation

A `chcon` change does not add a persistent file-context mapping.

A later `restorecon` can replace it with the context expected by policy.

Use `chcon` for temporary testing, not as the preferred persistent solution.

---

# 29. Inspect persistent file-context mappings

## Command: Show the expected label for a path

Run:

```bash

matchpathcon /etc/passwd

```

## What the command is for

This shows the SELinux context that policy file-context mappings expect for the path.

Compare it with:

```bash

ls -lZ /etc/passwd

```

If the current and expected types differ, the file may be mislabeled.

---

## Verify a path without changing it

Run:

```bash

restorecon -nV /etc/passwd

```

## What the command is for

```text

restorecon

```

Restores expected file contexts.

```text

-n

```

No-change mode.

It reports what would be changed without applying the change.

```text

-V

```

Reports differences between current and expected contexts.

---

## Restore the expected context

Run:

```bash

sudo restorecon -v /etc/passwd

```

## What the command is for

This applies the context expected by the installed policy's file-context mappings.

```text

-v

```

Uses verbose output.

For a directory tree:

```bash

sudo restorecon -Rv /PATH/TO/DIRECTORY

```

```text

-R

```

Processes contents recursively.

## Important

Always verify the intended path before using a recursive operation.

---

# 30. Persistent custom file-context mappings

## General command

```bash

sudo semanage fcontext -a -t TYPE_NAME '/custom/path(/.*)?'

```

## What the command is for

This adds a persistent file-context mapping.

## Command breakdown

```text

semanage fcontext

```

Manages persistent file-context rules.

```text

-a

```

Adds a mapping.

```text

-t TYPE_NAME

```

Assigns the selected SELinux type.

```text

'/custom/path(/.*)?'

```

Matches the directory and everything underneath it.

The quotation marks protect the regular expression from the shell.

---

## Apply the mapping

Run:

```bash

sudo restorecon -Rv /custom/path

```

## What the commands accomplish together

The first command defines what the labels should be.

The second applies those expected labels to existing filesystem objects.

This survives future `restorecon` operations because the mapping is stored persistently.

---

## List local file-context customizations

Run:

```bash

sudo semanage fcontext -l -C

```

## What the command is for

```text

-l

```

Lists file-context entries.

```text

-C

```

Shows local customizations.

---

## Delete a local mapping

General form:

```bash

sudo semanage fcontext -d '/custom/path(/.*)?'

```

Then restore the path according to the remaining policy mappings:

```bash

sudo restorecon -Rv /custom/path

```

---

# 31. Port labels

SELinux can assign types to network ports.

A process domain may be allowed to bind only to ports with particular SELinux port types.

---

## List port-type mappings

Run:

```bash

sudo semanage port -l

```

## What the command is for

This displays protocols, SELinux port types, and associated port numbers or ranges.

The output can be long.

---

## Search for a port

Example:

```bash

sudo semanage port -l | grep -w 80

```

## What the command does

This searches the port mappings for the complete word `80`.

---

## Add a persistent port mapping

General form:

```bash

sudo semanage port -a -t TYPE_NAME -p tcp PORT_NUMBER

```

Example:

```bash

sudo semanage port -a -t http_port_t -p tcp 8080

```

## What the command is for

```text

-a

```

Adds a new mapping.

```text

-t http_port_t

```

Assigns the SELinux port type.

```text

-p tcp

```

Selects TCP.

```text

8080

```

Is the port number.

## Important

Only add a mapping when the port is not already assigned in a conflicting way.

Check first:

```bash

sudo semanage port -l | grep -w 8080

```

---

## Modify a port mapping

General form:

```bash

sudo semanage port -m -t TYPE_NAME -p tcp PORT_NUMBER

```

```text

-m

```

Modifies an existing mapping.

---

## Delete a local port mapping

General form:

```bash

sudo semanage port -d -t TYPE_NAME -p tcp PORT_NUMBER

```

Use the actual type, protocol, and port belonging to your local mapping.

---

# 32. Diagnose SELinux denials

## Check the system journal

Run:

```bash

sudo journalctl -t setroubleshoot --since recent

```

## What the command is for

This displays recent journal messages tagged by SELinux troubleshooting components, if those components are installed and generated messages.

No output is possible.

---

## Search audit records

Run:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent

```

## What the command is for

```text

ausearch

```

Searches audit records.

```text

-m AVC,USER_AVC

```

Selects SELinux access-denial record types.

```text

-ts recent

```

Limits the search to recent events.

The output can contain unrelated denials, so filter by process or service when possible.

---

## Search for one command

General form:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c COMMAND_NAME

```

## What the command does

```text

-c COMMAND_NAME

```

Filters by the command name recorded in audit events.

Use the command name shown in the AVC records, which may be shorter than the application's full filename.

---

## Explain recent denials

Run:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent | audit2why

```

## What the command is for

```text

audit2why

```

Attempts to explain why the recorded access was denied.

This does not modify SELinux policy.

---

## Generate candidate allow rules

Run:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent | audit2allow

```

## What the command is for

```text

audit2allow

```

Converts AVC records into candidate SELinux allow rules.

## Important warning

Generated rules are suggestions based on recorded behavior.

Do not blindly install them.

A denial may be caused by:

- Incorrect ordinary permissions.

- Incorrect file labels.

- A disabled boolean.

- A misconfigured service.

- An actual attack.

- Application behavior that should remain forbidden.

First understand the denial and correct its root cause.

---

# 33. Reading an AVC denial

An AVC denial can contain information such as:

```text

scontext=

```

Source context.

This identifies the requesting process's SELinux context.

```text

tcontext=

```

Target context.

This identifies the protected object's context.

```text

tclass=

```

Target object class.

Examples include `file`, `dir`, and `tcp_socket`.

```text

denied

```

Indicates that SELinux blocked the action.

```text

{ read }

```

The requested permission.

```text

comm=

```

Command name.

```text

name=

```

Object name, when available.

The denial answers:

```text

Which domain attempted which action against which target type and class?

```

---

# 34. Safe SELinux troubleshooting order

When an application fails, use this order.

## Step 1: Check ordinary Linux permissions

```bash

ls -l /PATH/TO/OBJECT

```

Confirm:

- Owner.

- Group.

- Permission mode.

- Parent-directory traversal permissions.

---

## Step 2: Check SELinux labels

```bash

ls -lZ /PATH/TO/OBJECT

```

Compare the current context with:

```bash

matchpathcon /PATH/TO/OBJECT

```

---

## Step 3: Restore expected labels if they are wrong

Preview:

```bash

restorecon -nV /PATH/TO/OBJECT

```

Apply:

```bash

sudo restorecon -v /PATH/TO/OBJECT

```

---

## Step 4: Check relevant booleans

```bash

getsebool -a | grep RELEVANT_TERM

```

Read descriptions:

```bash

semanage boolean -l | grep RELEVANT_TERM

```

---

## Step 5: Check the service domain

```bash

ps -eZ | grep PROCESS_NAME

```

Make sure the service runs in the intended confined domain.

---

## Step 6: Read filtered audit denials

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c COMMAND_NAME

```

---

## Step 7: Consider a custom policy only after review

Use `audit2why` and `audit2allow` for analysis:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c COMMAND_NAME | audit2why

```

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c COMMAND_NAME | audit2allow

```

Review each proposed permission before building a module.

---

# 35. Common mistakes

## Mistake 1: Setting permissions to `0777`

Running:

```bash

chmod 0777 FILE

```

does not guarantee that SELinux will permit access.

It also unnecessarily grants broad DAC permissions.

Fix the actual permission or labeling problem.

---

## Mistake 2: Using `chcon` as a permanent solution

This changes the current label:

```bash

sudo chcon -t TYPE FILE

```

A later `restorecon` may undo it.

For persistent custom mappings, use:

```bash

sudo semanage fcontext -a -t TYPE 'PATH_PATTERN'

sudo restorecon -Rv PATH

```

---

## Mistake 3: Disabling SELinux

Disabling SELinux removes the security layer rather than fixing the configuration or policy problem.

Instead:

1. Check DAC permissions.

2. Check labels.

3. Check booleans.

4. Check the process domain.

5. Read audit records.

6. Add a carefully reviewed local policy only if necessary.

---

## Mistake 4: Confusing Linux users with SELinux users

Linux account information:

```bash

id

```

SELinux context:

```bash

id -Z

```

Linux-to-SELinux login mappings:

```bash

sudo semanage login -l

```

SELinux users:

```bash

seinfo -u

```

---

## Mistake 5: Looking only at the type name

A full SELinux context contains:

```text

user:role:type:level

```

The type is usually central to Type Enforcement, but the other components can matter in user confinement, RBAC, MLS, and MCS.

---

## Mistake 6: Blindly installing `audit2allow` output

`audit2allow` reports rules that would permit recorded operations.

It does not determine whether those operations should be allowed.

Always investigate why the application attempted the action.

---

# 36. Suggested practice sequence

## Step 1: Check SELinux status

```bash

getenforce

sestatus

```

Purpose:

Confirm that SELinux is enabled and identify its current mode and loaded policy.

---

## Step 2: Inspect your own identity

```bash

id

id -Z

```

Purpose:

Compare the Linux account identity with the SELinux context.

---

## Step 3: Inspect process contexts

```bash

ps -eZ | head -n 20

```

Purpose:

See SELinux domains on running processes.

```text

-n 20

```

Limits output to the first 20 lines.

---

## Step 4: Inspect a file context

```bash

ls -lZ /etc/passwd

```

Purpose:

See traditional permissions and the SELinux context together.

---

## Step 5: Compare current and expected context

```bash

matchpathcon /etc/passwd

restorecon -nV /etc/passwd

```

Purpose:

Check whether the current label matches policy expectations without changing it.

---

## Step 6: List booleans

```bash

getsebool -a | head -n 20

```

Purpose:

See examples of SELinux feature toggles.

---

## Step 7: List policy components

```bash

seinfo -u

seinfo -r

seinfo -t | head -n 20

```

Purpose:

Display SELinux users, roles, and some types.

---

## Step 8: List installed modules

```bash

sudo semodule -l | head -n 20

```

Purpose:

See examples of installed policy modules.

---

## Step 9: List login mappings

```bash

sudo semanage login -l

```

Purpose:

See how Linux login names map to SELinux users.

---

## Step 10: Search recent denials

```bash

sudo ausearch -m AVC,USER_AVC -ts recent

```

Purpose:

Check the audit log for recent SELinux access denials.

No output is possible when no recent matching denial exists.

---

# 37. Quick command reference

## Check SELinux mode

```bash

getenforce

```

## Show detailed SELinux status

```bash

sestatus

```

## Switch temporarily to enforcing

```bash

sudo setenforce 1

```

## Switch temporarily to permissive

```bash

sudo setenforce 0

```

## Show your SELinux context

```bash

id -Z

```

## Show process contexts

```bash

ps -eZ

```

## Show file contexts

```bash

ls -lZ /PATH

```

## Show expected context

```bash

matchpathcon /PATH

```

## Preview context restoration

```bash

restorecon -nV /PATH

```

## Restore expected context

```bash

sudo restorecon -v /PATH

```

## Restore recursively

```bash

sudo restorecon -Rv /DIRECTORY

```

## List booleans

```bash

getsebool -a

```

## Query one boolean

```bash

getsebool BOOLEAN_NAME

```

## Temporarily change a boolean

```bash

sudo setsebool BOOLEAN_NAME on

```

## Persistently change a boolean

```bash

sudo setsebool -P BOOLEAN_NAME on

```

## List policy modules

```bash

sudo semodule -l

```

## List SELinux users

```bash

seinfo -u

```

## List SELinux roles

```bash

seinfo -r

```

## List SELinux types

```bash

seinfo -t

```

## List login mappings

```bash

sudo semanage login -l

```

## List persistent local file-context mappings

```bash

sudo semanage fcontext -l -C

```

## List port mappings

```bash

sudo semanage port -l

```

## Search recent denials

```bash

sudo ausearch -m AVC,USER_AVC -ts recent

```

## Explain denials

```bash

sudo ausearch -m AVC,USER_AVC -ts recent | audit2why

```

## Generate candidate rules

```bash

sudo ausearch -m AVC,USER_AVC -ts recent | audit2allow

```

---

# 38. Final summary

## DAC

Traditional Linux permissions based on:

- User.

- Group.

- Other.

- Read.

- Write.

- Execute.

- ACLs.

## MAC

Central security policy enforced in addition to ordinary permissions.

## Subject

The process requesting an operation.

## Object

The resource being accessed.

## Action

The requested operation.

## Type

The SELinux label used heavily by Type Enforcement.

## Domain

A type assigned to a process.

## Context

A security label with the structure:

```text

user:role:type:level

```

## Policy

The complete set of SELinux rules and definitions.

## Boolean

A switch controlling predefined conditional policy rules.

## Module

An installable and removable collection of policy rules.

## Enforcing

Policy is enforced and denials are blocked.

## Permissive

Policy is evaluated and denials are logged, but normally not blocked.

## Disabled

SELinux policy enforcement is not active.

## Persistent file labeling

Use:

```bash

sudo semanage fcontext -a -t TYPE 'PATH_PATTERN'

sudo restorecon -Rv PATH

```

## Main troubleshooting principle

Do not disable SELinux immediately.

Check:

1. Traditional Linux permissions.

2. Current SELinux context.

3. Expected SELinux context.

4. Relevant booleans.

5. Process domain.

6. Filtered audit denials.

7. Whether a carefully reviewed local policy is actually necessary.