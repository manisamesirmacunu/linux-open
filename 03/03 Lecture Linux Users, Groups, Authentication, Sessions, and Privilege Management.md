## 1. What these instructions want us to learn

This lesson wants us to understand:

1. What Linux users and groups are.

2. How Linux identifies users and groups using numeric IDs.

3. How users, passwords, and groups are represented locally.

4. What the `root` user is.

5. How to inspect, create, modify, and remove local users and groups.

6. How local passwords and password aging work.

7. Why centralized or stronger authentication methods are often preferred.

8. What PAM does at a high level.

9. What a user session is.

10. How to check who is logged in and what they are doing.

11. How `su` and `sudo` change the user or privilege context.

12. How `sudo` rules are stored and safely edited.

13. How multiple matching `sudoers` rules interact.

> [!important]

> Commands that only display information are safe to practice on the course VM.

>

> Commands such as `useradd`, `usermod`, `userdel`, `groupadd`, `groupmod`, `groupdel`, `passwd`, and `chage` change the system. Run them only when your teacher tells you to, and use only designated practice accounts.

---

# 2. Where to run the commands

Unless stated otherwise, run these commands in a **Linux Bash terminal on the course VM**.

If you must connect through SSH, run the SSH command on your own computer:

```bash

ssh YOUR_USERNAME@COURSE_VM_ADDRESS

```

After connecting, run the Linux commands inside that SSH session.

Commands beginning with `sudo` require administrative permission. If your course account does not have permission, do not attempt to bypass that restriction.

---

# 3. What is a user?

A Linux user is an identity under which:

- A person can log in.

- A service can run.

- A process can execute.

- Files and directories can be owned.

- Permissions can be assigned.

Not every user represents a human.

Linux systems commonly have:

- `root`, the administrative user

- Regular human users

- System or service users used by software

- Accounts that cannot log in interactively

Examples of services that might have separate accounts include web servers, databases, and logging services.

---

# 4. What is a group?

A group is a collection of user identities.

Groups make it possible to give several users the same access without configuring every user individually.

A user has:

1. One **primary group**

2. Zero or more **supplementary groups**

For example, a user might have:

```text

Primary group: student

Supplementary groups: wheel, developers

```

The primary group is normally associated with newly created files. Supplementary groups provide additional access.

---

# 5. UID, GID, and names

Linux internally identifies users and groups primarily using numbers.

- **UID** means User Identifier.

- **GID** means Group Identifier.

- A username is the readable name associated with a UID.

- A group name is the readable name associated with a GID.

Example:

```text

Username: alice

UID: 1001

Primary group: alice

GID: 1001

```

Programs generally use numeric IDs internally, while commands translate those numbers into readable names.

---

# 6. Display your current identity with `id`

## Where to use it

Run in a Linux terminal:

```bash

id

```

## What the command does

`id` displays information about the current user, including:

- UID

- Primary GID

- Supplementary groups

Example format:

```text

uid=1000(student) gid=1000(student) groups=1000(student),10(wheel)

```

Interpretation:

- `uid=1000(student)` means username `student` has UID 1000.

- `gid=1000(student)` means the primary group has GID 1000.

- `groups=...` lists all current group memberships.

---

## Inspect another account

```bash

id root

```

## What the command does

Displays identity information for `root`.

You can replace `root` with another existing username:

```bash

id USERNAME

```

This does not change your identity. It only displays information.

---

## Display only the UID

```bash

id -u

```

## What the command does

Prints only the current user's numeric UID.

Display the username instead:

```bash

id -un

```

- `-u` selects the user ID.

- `-n` displays the corresponding name instead of the number.

---

## Display only the primary GID

```bash

id -g

```

Display the primary group name:

```bash

id -gn

```

---

## Display every group ID

```bash

id -G

```

Display every group name:

```bash

id -Gn

```

---

# 7. Display group memberships with `groups`

## Where to use it

Run in a Linux terminal:

```bash

groups

```

## What the command does

Displays the groups associated with your current account.

Inspect another user:

```bash

groups USERNAME

```

Example:

```bash

groups root

```

`groups` gives a simpler group-membership view than `id`. `id` also shows the UID and primary GID.

---

# 8. UID and GID ranges

UID and GID ranges are distribution and configuration dependent. Do not assume that every Linux system uses exactly the same boundaries.

Common categories are:

- UID `0`: the `root` user

- System UIDs: service and operating-system accounts

- Regular-user UIDs: accounts normally intended for people

- Special high-numbered IDs, such as an unprivileged `nobody` account on some systems

## Check the system's configured ranges

Run:

```bash

grep -E '^(SYS_UID_MIN|SYS_UID_MAX|UID_MIN|UID_MAX|SYS_GID_MIN|SYS_GID_MAX|GID_MIN|GID_MAX)' /etc/login.defs

```

## What the command does

- `grep` searches text.

- `-E` enables an extended regular expression.

- `^` means the beginning of a line.

- The expressions inside parentheses are the configuration names being selected.

- `/etc/login.defs` contains default settings used by account-management tools.

Possible output format:

```text

UID_MIN                  1000

UID_MAX                 60000

SYS_UID_MIN               201

SYS_UID_MAX               999

GID_MIN                  1000

GID_MAX                 60000

SYS_GID_MIN               201

SYS_GID_MAX               999

```

Use the values shown on **your VM**. Do not copy the example values into an assignment without checking.

## Important distinction

The ranges guide account-creation tools. A UID by itself does not prove whether an account is safe, malicious, human, or a service account.

---

# 9. Basic ownership concept

Linux resources can be associated with user and group IDs.

This includes:

- Files

- Directories

- Processes

- Sockets

- Some devices and other system objects

A file normally has:

- One owning user

- One owning group

- Permission bits for the owner, group, and others

A process runs using user and group credentials that affect what it is allowed to access.

---

## Display file ownership

### Where to use it

Run in a Linux terminal:

```bash

ls -l /etc/passwd

```

## What the command does

`ls -l` displays detailed file information.

Example format:

```text

-rw-r--r--. 1 root root 2048 Dec 10 10:00 /etc/passwd

```

The two relevant names are:

```text

root root

```

The first is the owning user. The second is the owning group.

---

## Display numeric ownership

```bash

ls -ln /etc/passwd

```

## What the command does

- `-l` uses the long format.

- `-n` displays numeric UID and GID values rather than translating them into names.

This helps demonstrate that the system stores numeric identifiers.

---

## Display process ownership

```bash

ps -eo user,uid,group,gid,pid,comm | less

```

## What the command does

- `ps` displays process information.

- `-e` selects all processes.

- `-o` chooses the displayed columns.

- `user` and `uid` show process user ownership.

- `group` and `gid` show group information.

- `pid` is the process ID.

- `comm` is the command name.

- `| less` opens the output in a pager.

Press `q` to exit `less`.

---

# 10. Where local account information is stored

The main local account files are:

```text

/etc/passwd

/etc/shadow

/etc/group

```

These are structured text files, but account-management tools should normally be used instead of editing them manually.

The files may not represent every available identity on systems that also use remote sources such as LDAP. Commands such as `getent` consult the system's configured identity sources.

---

# 11. `/etc/passwd`

`/etc/passwd` describes user login accounts. Each entry contains seven colon-separated fields. The password field normally contains `x`, while protected password information is stored separately in `/etc/shadow`. 【1-608a35】【2-e79816】

## View it safely

```bash

less /etc/passwd

```

## What the command does

Opens `/etc/passwd` in a pager without modifying it.

Press:

```text

q

```

to exit.

You can also use:

```bash

getent passwd

```

## What the command does

Displays user entries from the account sources configured through the system's Name Service Switch.

This can include more than the local `/etc/passwd` file.

---

## Understand its format using the manual

```bash

man 5 passwd

```

## What the command does

- `man` opens documentation.

- `5` selects manual section 5, which covers file formats.

- `passwd` opens the documentation for the password-file format.

This is different from:

```bash

man 1 passwd

```

Section 1 documents the `passwd` command.

---

## `/etc/passwd` field format

A line has this structure:

```text

name:password:UID:GID:GECOS:home_directory:login_shell

```

Example format:

```text

alice:x:1001:1001:Alice Example:/home/alice:/bin/bash

```

Fields:

1. `alice`: login name

2. `x`: password information is stored in `/etc/shadow`

3. `1001`: UID

4. `1001`: primary GID

5. `Alice Example`: descriptive GECOS/comment field

6. `/home/alice`: home directory

7. `/bin/bash`: login shell

The `root` account has UID 0. 【1-608a35】【2-e79816】

---

## Display selected fields clearly

```bash

getent passwd | awk -F: '{printf "USER=%-20s UID=%-8s GID=%-8s HOME=%-25s SHELL=%s\n", $1, $3, $4, $6, $7}'

```

## What the command does

- `getent passwd` retrieves account entries.

- `|` passes them to `awk`.

- `-F:` defines `:` as the field separator.

- `$1` is the username.

- `$3` is the UID.

- `$4` is the primary GID.

- `$6` is the home directory.

- `$7` is the login shell.

- `printf` formats the output into readable columns.

---

# 12. `/etc/shadow`

`/etc/shadow` contains protected password information and optional password-aging information. It must not be readable by regular users if password security is to be maintained. 【3-cb37a0】

## Examine its permissions

```bash

ls -l /etc/shadow

```

## What the command does

Displays ownership and permissions without displaying the sensitive contents.

A regular user should not normally be able to read this file directly.

---

## Read its format documentation

```bash

man 5 shadow

```

## What the command does

Opens the section 5 documentation for the `/etc/shadow` format.

The fields cover information such as:

- Login name

- Password hash or password-lock marker

- Last password-change date

- Minimum password age

- Maximum password age

- Warning period

- Inactivity period

- Account expiration

- Reserved field

The file has nine colon-separated fields. 【3-cb37a0】

> [!warning]

> Do not copy, publish, or commit `/etc/shadow` contents.

>

> Password hashes are sensitive even though they are not plain-text passwords.

---

# 13. `/etc/group`

`/etc/group` records local group definitions.

## View it safely

```bash

less /etc/group

```

## What the command does

Opens the file in a pager.

Press `q` to exit.

A better general lookup command is:

```bash

getent group

```

## What the command does

Displays groups from the system's configured group sources.

---

## Read its documentation

```bash

man 5 group

```

## What the command does

Opens the section 5 documentation for the `/etc/group` file format.

---

## `/etc/group` field format

A line normally has this form:

```text

group_name:password:GID:member_list

```

Example format:

```text

developers:x:2000:alice,bob

```

Fields:

1. `developers`: group name

2. `x`: group password placeholder

3. `2000`: GID

4. `alice,bob`: supplementary members listed in the group entry

A user's primary group is identified by the GID in the user's account entry. The member list in `/etc/group` mainly displays supplementary members.

---

## Display groups clearly

```bash

getent group | awk -F: '{printf "GROUP=%-25s GID=%-8s MEMBERS=%s\n", $1, $3, $4}'

```

## What the command does

- Retrieves group entries.

- Uses `:` as the field separator.

- Displays group name, GID, and listed members.

---

# 14. The `root` user

`root` is the superuser account.

The important facts for this lesson are:

- `root` has UID `0`.

- It has complete administrative privileges on the traditional Linux permission model.

- Using it incorrectly can damage the entire system.

Confirm its UID:

```bash

id -u root

```

Expected output:

```text

0

```

Display its account entry:

```bash

getent passwd root

```

The `/etc/passwd` format documentation identifies UID 0 as the privileged root or superuser account. 【1-608a35】【2-e79816】

Privilege escalation will be covered separately. For now, do not remain logged in as `root` unnecessarily.

---

# 15. Read the management-command documentation first

Before practicing account changes, open the relevant manual:

```bash

man useradd

```

```bash

man groupadd

```

```bash

man usermod

```

```bash

man groupmod

```

```bash

man userdel

```

```bash

man groupdel

```

## What these commands do

They open the manual pages for the associated administration commands.

Inside a manual page:

- Press `/` and type a term to search.

- Press `n` for the next match.

- Press `N` for the previous match.

- Press `q` to quit.

For example, inside `man useradd`, search for:

```text

/create-home

```

The `useradd` command creates a new account. Depending on the supplied options and system defaults, it updates system files and may create a home directory and copy initial files. 【4-544894】

---

# 16. Create a local group with `groupadd`

> [!warning]

> Run this only on a designated practice VM where you have permission to create accounts.

## Create a practice group

```bash

sudo groupadd labteam

```

## What the command does

- `sudo` runs the command with administrative privileges.

- `groupadd` creates a local group.

- `labteam` is the new group name.

Verify it:

```bash

getent group labteam

```

Expected format:

```text

labteam:x:SOME_GID:

```

---

## Create a group with a selected GID

```bash

sudo groupadd -g 2500 labteam

```

## What the command does

- `-g 2500` requests GID 2500.

- `labteam` is the group name.

Do this only if GID 2500 is valid and unused.

Check first:

```bash

getent group 2500

```

No output means the configured group database did not find that GID. It does not replace checking course requirements.

---

# 17. Create a local user with `useradd`

> [!warning]

> Use only a clearly designated practice username.

## Recommended practice form

```bash

sudo useradd -m -s /bin/bash labuser

```

## What the command does

- `sudo` supplies administrative privileges.

- `useradd` creates the account.

- `-m` creates the user's home directory.

- `-s /bin/bash` assigns `/bin/bash` as the login shell.

- `labuser` is the new account name.

The `useradd` documentation explains that `-m` creates the home directory and that the home path normally derives from the configured base directory and login name. 【4-544894】

Verify it:

```bash

getent passwd labuser

```

Check its identity:

```bash

id labuser

```

Check its home directory:

```bash

sudo ls -ld /home/labuser

```

---

## Add a comment or full name

```bash

sudo useradd -m -s /bin/bash -c "Laboratory User" labuser

```

## What the command does

- `-c "Laboratory User"` fills the account comment or GECOS field.

- Quotation marks preserve the space.

Do not run this if `labuser` already exists.

---

## Create a service-style system account

```bash

sudo useradd --system --shell /usr/sbin/nologin serviceexample

```

## What the command does

- `--system` requests a system account.

- `--shell /usr/sbin/nologin` assigns a shell that refuses normal interactive login.

- `serviceexample` is the account name.

The exact UID assigned depends on system configuration.

Only create a service account when the exercise specifically requires it.

---

# 18. Modify a user with `usermod`

> [!warning]

> Never experiment on your own active account, `root`, or an unrelated account.

## Change the comment

```bash

sudo usermod -c "Updated Laboratory User" labuser

```

## What the command does

- `usermod` modifies an existing account.

- `-c` changes the comment or GECOS field.

Verify:

```bash

getent passwd labuser

```

---

## Change the login shell

```bash

sudo usermod -s /bin/bash labuser

```

## What the command does

- `-s` changes the login shell.

- `/bin/bash` is the selected shell.

List valid shells known to the system:

```bash

cat /etc/shells

```

---

## Add a user to a supplementary group

```bash

sudo usermod -aG labteam labuser

```

## What the command does

- `-G labteam` sets supplementary group membership.

- `-a` means append to the existing supplementary group list.

- `labuser` is the account being modified.

> [!danger]

> Do not omit `-a` when your intention is to add one supplementary group.

>

> `usermod -G` without `-a` replaces the account's existing supplementary-group list with the list supplied.

Verify:

```bash

id labuser

```

or:

```bash

groups labuser

```

Existing login sessions might not immediately receive changed supplementary memberships. The user generally needs a new session.

---

## Lock an account's password

```bash

sudo usermod -L labuser

```

## What the command does

Locks the account's local password.

This does not necessarily block every possible authentication method. For example, another configured authentication method might still work.

Unlock the password:

```bash

sudo usermod -U labuser

```

---

# 19. Modify a group with `groupmod`

## Rename a practice group

```bash

sudo groupmod -n labteam2 labteam

```

## What the command does

- `groupmod` changes a group.

- `-n labteam2` assigns the new name.

- `labteam` is the current name.

Verify:

```bash

getent group labteam2

```

Do not rename real administrative or system groups.

---

## Change a practice group's GID

```bash

sudo groupmod -g 2501 labteam2

```

## What the command does

Changes the group's numeric GID to 2501.

Check whether the requested GID is already used:

```bash

getent group 2501

```

Changing a GID can leave existing files associated with the old numeric GID. This command should therefore be used only in a controlled exercise.

---

# 20. Remove a user with `userdel`

## Remove only the account

```bash

sudo userdel labuser

```

## What the command does

Removes the user account entry but does not request removal of the user's home directory.

---

## Remove the account and its home directory

```bash

sudo userdel -r labuser

```

## What the command does

- `userdel` removes the account.

- `-r` also requests removal of the user's home directory and mail spool.

Verify:

```bash

getent passwd labuser

```

No output means no matching account was found through the configured account sources.

Check the home path:

```bash

sudo test -e /home/labuser && echo "Still exists" || echo "Home is gone"

```

## What the command does

- `test -e` checks whether the path exists.

- `&&` runs the next command if the test succeeds.

- `||` runs the final command if the test fails.

> [!danger]

> Never use `userdel -r` on an account until you have verified the exact username and home directory.

---

# 21. Remove a group with `groupdel`

```bash

sudo groupdel labteam2

```

## What the command does

Removes the named local group.

Verify it:

```bash

getent group labteam2

```

No output means no matching group was found.

Do not delete a group that is still required by another account.

Check which users have a particular primary GID:

```bash

getent passwd | awk -F: -v gid="GROUP_GID" '$4 == gid {print $1}'

```

Replace `GROUP_GID` with the actual numeric GID.

---

# 22. `passwd`

`passwd` manages local account passwords and related password states.

## Change your own password

```bash

passwd

```

## What the command does

Starts the password-change process for your current account.

It may ask for:

1. Your current password

2. Your new password

3. Confirmation of the new password

The password is not displayed while you type.

---

## Set another user's local password

```bash

sudo passwd labuser

```

## What the command does

Allows an authorized administrator to assign a new local password to `labuser`.

Do not place a password directly on the command line. Command lines may be exposed through process listings, shell history, or logs.

---

## Lock a local password

```bash

sudo passwd -l labuser

```

## What the command does

Locks the account's local password.

Verify the status:

```bash

sudo passwd -S labuser

```

## What the command does

Displays password status information for the account.

Unlock it:

```bash

sudo passwd -u labuser

```

Again, locking a UNIX password does not necessarily disable every other authentication method.

---

# 23. `chage` and password aging

Password aging controls dates and limits related to a local password.

Possible settings include:

- Date of the last password change

- Minimum days between changes

- Maximum password age

- Warning period before expiration

- Inactivity period after expiration

- Entire account expiration date

These values are represented in `/etc/shadow`. 【3-cb37a0】

---

## Display password-aging information

```bash

sudo chage -l labuser

```

## What the command does

- `chage` manages password-aging information.

- `-l` lists the current settings.

- `labuser` is the selected account.

This is a read-only inspection command.

---

## Set an account expiration date

```bash

sudo chage -E 2027-01-31 labuser

```

## What the command does

- `-E` sets the account-expiration date.

- `2027-01-31` is the selected date in `YYYY-MM-DD` form.

This affects the account, not merely when its password must be changed.

---

## Set a maximum password age

```bash

sudo chage -M 90 labuser

```

## What the command does

Sets the maximum password age to 90 days.

This is a demonstration of the mechanism, not a general modern security recommendation.

---

## Set a password-expiration warning

```bash

sudo chage -W 14 labuser

```

## What the command does

Requests a warning beginning 14 days before password expiration.

---

## Force a password change at next login

```bash

sudo chage -d 0 labuser

```

## What the command does

Sets the last-change value so that the user is required to change the password at the next applicable login.

Use this only when the exercise specifically requires it.

---

# 24. Modern guidance on password expiration

Modern guidance does not support forcing periodic password changes simply because a fixed number of days has passed. Current guidance instead emphasizes changing a password when compromise is known or suspected, blocking common or compromised choices, supporting password managers, and combining authentication factors where appropriate. The older NIST SP 800-63B page states that it was superseded by SP 800-63-4 on August 1, 2025, and current summaries of SP 800-63B-4 report that periodic password changes must not be required. 【5-6471f5】【6-98d640】

Why frequent scheduled rotation can be counterproductive:

- Users may make predictable changes.

- Users may choose weaker passwords that are easier to remember.

- It does not directly prove that a password remains secret.

- It increases operational and recovery burden.

Password aging remains technically available because:

- Some organizations or regulations may still require it.

- Temporary accounts may need expiration.

- A compromised password may need immediate replacement.

- Administrators sometimes need to force a change at the next login.

---

# 25. Why local passwords are not ideal by themselves

A local password exists and is managed separately on one computer.

At larger scale, this creates problems:

- Each machine needs account lifecycle management.

- Password reset and revocation are distributed.

- Users may reuse passwords.

- Central auditing is harder.

- A password can be phished or guessed.

- A password alone provides only one authentication factor.

This does not mean local passwords never work. It means they should not automatically be the preferred authentication design for every environment.

Alternatives or supporting systems include:

- LDAP with Kerberos

- SSH keys

- MFA through centralized SSO

- Managed secret platforms such as HashiCorp Vault

---

# 26. LDAP and Kerberos

## LDAP

LDAP is commonly used as a directory service for centrally stored identity information.

It can provide information such as:

- User identities

- Group membership

- Organizational attributes

A machine may use remotely managed identities without storing each complete account only in `/etc/passwd`.

This is one reason to use:

```bash

getent passwd USERNAME

```

instead of only:

```bash

grep '^USERNAME:' /etc/passwd

```

`getent` uses the system's configured identity sources.

## Kerberos

Kerberos is a ticket-based network authentication system.

At a high level:

1. A user authenticates to a trusted Kerberos service.

2. The user receives credentials called tickets.

3. Tickets are used to access participating services.

4. The user's password does not need to be sent independently to every service.

LDAP and Kerberos often serve different roles:

- LDAP can provide identity and directory information.

- Kerberos can provide authentication.

---

# 27. SSH keys

SSH can authenticate using a public and private key pair.

- The private key remains under the user's control.

- The public key is placed on the destination system.

- The server verifies that the connecting client controls the matching private key.

Generate a key only if the exercise requires it:

```bash

ssh-keygen -t ed25519

```

## Where to use it

Run on the client computer from which you connect to remote systems.

## What the command does

- `ssh-keygen` creates SSH keys.

- `-t ed25519` selects the ED25519 key type.

- It asks where to store the key.

- It asks whether to protect the private key with a passphrase.

> [!danger]

> Never publish, email, or commit the private key.

>

> A default private key may be stored in a location such as:

>

> ```text

> ~/.ssh/id_ed25519

> ```

>

> The file ending in `.pub` is the public key.

---

# 28. MFA and SSO

## SSO

Single sign-on allows one central identity system to authenticate users for multiple connected services.

Potential administrative benefits include:

- Central account disablement

- Central policy enforcement

- Central authentication logging

- Fewer separate application credentials

## MFA

Multi-factor authentication requires evidence from more than one factor category.

Common factor categories are:

- Something you know

- Something you have

- Something you are

MFA reduces dependence on a password as the only evidence of identity.

---

# 29. HashiCorp Vault

HashiCorp Vault is a secrets-management system rather than an ordinary replacement for every user login mechanism.

It can be used to protect and control access to sensitive values such as:

- Application credentials

- API tokens

- Certificates

- Encryption keys

- Dynamically generated credentials

The important idea is to avoid placing long-lived shared secrets directly in scripts, source-code repositories, or ordinary configuration files.

---

# 30. PAM

PAM means **Pluggable Authentication Modules**.

PAM provides a common framework through which Linux applications can request authentication and account-related checks without implementing every authentication method themselves.

At a high level:

1. A program such as `login`, `sudo`, or `sshd` requests a PAM operation.

2. PAM reads the relevant service policy.

3. The configured modules perform checks.

4. PAM reports success or failure to the application.

PAM operations are commonly organized around:

- Authentication

- Account restrictions

- Password management

- Session setup and cleanup

This lesson does not require detailed PAM configuration.

---

## Read PAM documentation

```bash

man 7 pam

```

## What the command does

Opens the general PAM documentation if it is installed.

You can also inspect the configuration directories without editing them:

```bash

ls -la /etc/pam.d

```

## What the command does

Lists service-specific PAM configuration files.

> [!danger]

> Do not modify PAM configuration during basic exploration.

>

> An incorrect PAM rule can prevent users or administrators from logging in.

---

# 31. What is a user session?

A session is a period during which a user interacts with the system after beginning an authenticated or otherwise authorized login context.

Sessions can be opened through:

- A local text console

- SSH

- A graphical login screen

- A terminal emulator inside a graphical session

- Other remote-access or service mechanisms

Different sessions belonging to the same user can exist simultaneously.

A session may have:

- A terminal

- Environment variables

- Running processes

- An origin or remote host

- Login and logout times

---

# 32. `whoami`

```bash

whoami

```

## Where to use it

Run in any Linux terminal or user session.

## What the command does

Prints the effective username of the current process.

It answers:

```text

Which user identity am I currently operating as?

```

Compare it with:

```bash

id

```

`id` provides more details, including groups.

---

# 33. `who`

```bash

who

```

## Where to use it

Run in a Linux terminal.

## What the command does

Displays currently recorded login sessions.

The output can contain:

- Username

- Terminal

- Login time

- Remote source

Example format:

```text

student pts/0 2026-12-10 13:15 (192.0.2.10)

```

Do not assume that each line represents a different person. One user can have multiple sessions.

---

# 34. `w`

```bash

w

```

## Where to use it

Run in a Linux terminal.

## What the command does

Shows logged-in users and information about their sessions and current activity.

The output may include:

- Current time

- System uptime

- Number of users

- Load averages

- Username

- Terminal

- Source host

- Login time

- Idle time

- Current process or command

Display one user's entries:

```bash

w USERNAME

```

Replace `USERNAME` with an actual account name.

---

# 35. `last`

```bash

last

```

## Where to use it

Run in a Linux terminal.

## What the command does

Displays login-session history from the system's login records.

The output may include:

- Username

- Terminal

- Source

- Login time

- Logout time

- Session duration

- Reboot records

Use a pager:

```bash

last | less

```

Search one user:

```bash

last USERNAME

```

Limit the amount of output:

```bash

last -n 10

```

The `-n 10` option requests ten entries.

Historical records can be rotated or incomplete. Absence from the output does not necessarily prove that a login never happened.

---

# 36. `lastb`

```bash

sudo lastb

```

## Where to use it

Run on a system where you are authorized to inspect failed-login records.

## What the command does

Displays recorded failed login attempts from the failed-login database.

Limit the output:

```bash

sudo lastb -n 10

```

Search for one username:

```bash

sudo lastb USERNAME

```

> [!note]

> `lastb` may produce no output if the relevant database is absent, empty, inaccessible, or not populated by the system's authentication setup.

---

# 37. Inspect a user's current processes

```bash

ps -u USERNAME -f

```

## Where to use it

Run in a Linux terminal and replace `USERNAME`.

## What the command does

- `ps` displays processes.

- `-u USERNAME` selects processes associated with that user.

- `-f` requests a detailed format.

Inspect your own processes:

```bash

ps -u "$(whoami)" -f

```

## What the command does

- `$(whoami)` runs `whoami`.

- Bash substitutes its output as the username supplied to `ps`.

This helps provide intuition about what a currently active user is running.

---

# 38. `su`

`su` starts a shell or runs a command using another user identity, subject to authentication and system policy.

## Switch to another user with their login environment

```bash

su - USERNAME

```

## Where to use it

Run in a Linux terminal only when you are authorized to become the target account.

## What the command does

- `su` means switch user.

- `-` requests a login-style environment.

- `USERNAME` is the target user.

The `-` matters because it changes to an environment resembling a fresh login for the target user, including items such as:

- Home directory

- Shell environment

- Login startup files

- Environment settings

Without `-`:

```bash

su USERNAME

```

the new shell may retain more of the original session's environment, which can be confusing.

Confirm the new identity:

```bash

whoami

```

Leave the target shell:

```bash

exit

```

---

## Start a root login shell

```bash

su -

```

## What the command does

Attempts to start a root login shell.

This normally requires the root account's authentication credentials and may be disabled by policy.

Use it only when your course explicitly authorizes it.

---

# 39. `sudo`

`sudo` runs an allowed command under another user identity, commonly `root`, according to configured policy.

## Run one authorized administrative command

```bash

sudo COMMAND

```

Example:

```bash

sudo id

```

## What the command does

Runs `id` under the identity selected by the applicable `sudo` rule, commonly `root`.

The output commonly shows:

```text

uid=0(root)

```

This does not permanently change your current shell.

Check afterward:

```bash

whoami

```

Your original shell should still use your original user identity.

---

## Run as a specified user

```bash

sudo -u USERNAME id

```

## What the command does

- `-u USERNAME` selects the target user.

- `id` then runs as that user if policy allows it.

---

## Start a root login-style shell

```bash

sudo -i

```

## What the command does

Requests an interactive login-style shell as the target user, normally root.

Use it carefully and exit when finished:

```bash

exit

```

For routine administration, running one specific command with `sudo` is generally easier to audit and less error-prone than remaining in a root shell.

---

# 40. Compare `su -` and `sudo`

## `su - USERNAME`

- Changes to another user's login-style environment.

- Authentication and authorization depend on system configuration.

- Can create a continuing shell as that user.

## `sudo COMMAND`

- Runs one policy-authorized command.

- Does not normally replace the current shell.

- Can be restricted to specific commands and target users.

- Can provide centralized logging of command use.

## `sudo -i`

- Requests a login-style shell through `sudo`.

- Provides a continuing privileged shell if policy permits.

- Should be used only when needed.

---

# 41. `/etc/sudoers`

`/etc/sudoers` is the main policy file used by `sudo`.

Do not edit it using an ordinary editor.

Inspect its permissions:

```bash

sudo ls -l /etc/sudoers

```

View non-comment lines without changing it:

```bash

sudo grep -Ev '^[[:space:]]*(#|$)' /etc/sudoers

```

## What the command does

- `grep -E` uses an extended expression.

- `-v` displays lines that do not match.

- The pattern excludes blank lines and lines beginning with optional whitespace followed by `#`.

> [!warning]

> Even displaying `sudoers` may reveal administrative policy information. Do it only on a system you are authorized to administer.

---

# 42. `/etc/sudoers.d/` drop-in files

A main `sudoers` file can include configuration from a directory such as:

```text

/etc/sudoers.d/

```

List it:

```bash

sudo ls -la /etc/sudoers.d

```

## What the command does

Displays available drop-in policy files.

Drop-in files allow policy to be separated into smaller files instead of placing every rule in the main file.

Processing order is lexical according to the include behavior and naming conventions used by the local `sudoers` configuration. Therefore, filenames should be intentionally chosen.

A simple course example might use names such as:

```text

10-base-policy

50-operators

90-local-overrides

```

Do not assume that a later file can safely “undo” a command authorization granted by an earlier file. Matching rules can accumulate privileges.

---

# 43. Edit `sudoers` safely with `visudo`

## Edit the main file

```bash

sudo visudo

```

## Where to use it

Run only on a system where you are authorized to change `sudo` policy.

## What the command does

`visudo` safely edits the `sudoers` configuration and performs syntax checking before accepting changes.

This reduces the chance of saving an invalid configuration that blocks administrative access.

---

## Edit a drop-in file

```bash

sudo visudo -f /etc/sudoers.d/operators

```

## What the command does

- `-f` selects a specific policy file.

- `/etc/sudoers.d/operators` is the selected drop-in path.

- Syntax is checked before installation.

Do not create a `sudoers` file with an ordinary text editor unless explicitly instructed and protected by another recovery mechanism.

---

## Validate syntax without editing

```bash

sudo visudo -c

```

## What the command does

Checks the configured `sudoers` policy for syntax errors.

Check a specific file:

```bash

sudo visudo -cf /etc/sudoers.d/operators

```

## What the command does

- `-c` requests validation.

- `-f` identifies the file.

---

# 44. Inspect effective `sudo` permissions

## Check your permissions

```bash

sudo -l

```

## Where to use it

Run in your normal user session.

## What the command does

Lists the commands the current user is permitted or forbidden to run through `sudo`, based on the effective policy.

It can also show relevant defaults and whether authentication is required.

---

## Check another user's permissions

```bash

sudo -l -U USERNAME

```

## What the command does

Requests a listing of `sudo` permissions for `USERNAME`.

This requires sufficient administrative permission.

---

# 45. Basic `sudoers` rule structure

A simplified user rule can look like:

```sudoers

alice ALL=(ALL) /usr/bin/systemctl status httpd

```

General components:

```text

who where=(run-as identity) command list

```

A group is written with `%`:

```sudoers

%operators ALL=(ALL) /usr/bin/systemctl status httpd

```

This applies to members of the `operators` group.

Always use full command paths in `sudoers` rules.

Find a command's selected path:

```bash

command -v systemctl

```

## What the command does

Displays the command path selected by the current shell.

Confirm the path on the actual target system instead of assuming it is identical everywhere.

---

# 46. `PASSWD` and `NOPASSWD`

These tags control whether `sudo` requires authentication for matching command entries.

Example:

```sudoers

%operators ALL=(ALL) NOPASSWD: ALL

```

Meaning:

- `%operators` applies to the `operators` group.

- The rule matches every host in the rule's host position.

- `(ALL)` allows the configured commands to run as any permitted target user in this simplified example.

- `NOPASSWD:` removes the password prompt requirement for the matching command list.

- `ALL` authorizes all commands.

This is extremely broad and should not be used casually.

A second example:

```sudoers

%operators ALL=(ALL) PASSWD: /usr/bin/systemctl restart httpd

```

Meaning:

- Members of `operators` match the rule.

- The specified `systemctl restart httpd` command requires password authentication when this tag is the applicable tag for that matching command.

---

# 47. How the two example rules interact

Given:

```sudoers

%operators ALL=(ALL) NOPASSWD: ALL

%operators ALL=(ALL) PASSWD: /usr/bin/systemctl restart httpd

```

An `operators` member already receives authorization to run every command from the first rule.

The second rule also matches the specific command:

```text

/usr/bin/systemctl restart httpd

```

For conflicting tags on that matching command, the tag in the last matching rule applies. Therefore, that specific command requires password authentication.

However, the second line does **not** remove the command authorization granted by the broader first rule. It changes the applicable authentication tag for the matching command.

The member can still run any command because the earlier rule authorized:

```sudoers

ALL

```

## Main lesson

> Rule ordering should not be treated as a reliable way to remove broad authorization granted by an earlier matching rule.

If a group should run only a narrow set of commands, do not first grant:

```sudoers

NOPASSWD: ALL

```

Instead, authorize only the required commands.

For example:

```sudoers

%operators ALL=(root) /usr/bin/systemctl status httpd

%operators ALL=(root) /usr/bin/systemctl restart httpd

```

Use `visudo` to validate actual policy changes.

---

# 48. Safe practice sequence

## Read-only identity inspection

```bash

whoami

id

id -u

id -g

id -Gn

groups

getent passwd "$(whoami)"

getent group

```

## Inspect configured UID and GID ranges

```bash

grep -E '^(SYS_UID_MIN|SYS_UID_MAX|UID_MIN|UID_MAX|SYS_GID_MIN|SYS_GID_MAX|GID_MIN|GID_MAX)' /etc/login.defs

```

## Inspect local account files safely

```bash

less /etc/passwd

less /etc/group

ls -l /etc/passwd /etc/shadow /etc/group

man 5 passwd

man 5 shadow

man 5 group

```

## Inspect ownership

```bash

ls -l /etc/passwd

ls -ln /etc/passwd

ps -eo user,uid,group,gid,pid,comm | less

```

## Inspect sessions

```bash

who

w

last -n 10

sudo lastb -n 10

ps -u "$(whoami)" -f

```

## Inspect privilege policy

```bash

sudo -l

sudo ls -l /etc/sudoers

sudo ls -la /etc/sudoers.d

sudo visudo -c

```

---

# 49. Controlled user-management exercise

> [!danger]

> Run this section only if the teacher authorizes creating and deleting practice accounts on the course VM.

## Step 1: Create a practice group

```bash

sudo groupadd labteam

```

Verify:

```bash

getent group labteam

```

## Step 2: Create a practice user

```bash

sudo useradd -m -s /bin/bash -c "Laboratory User" labuser

```

Verify:

```bash

getent passwd labuser

id labuser

sudo ls -ld /home/labuser

```

## Step 3: Add the user to the group

```bash

sudo usermod -aG labteam labuser

```

Verify:

```bash

id labuser

```

## Step 4: Set a password only if required

```bash

sudo passwd labuser

```

Do not write the password in notes, scripts, screenshots, Git, or shell commands.

## Step 5: Inspect password-aging information

```bash

sudo chage -l labuser

```

## Step 6: Inspect sessions and processes

```bash

who

w

ps -u labuser -f

```

The practice account might have no session or running processes if it has not logged in.

## Step 7: Remove the user and home directory

```bash

sudo userdel -r labuser

```

Verify:

```bash

getent passwd labuser

sudo test -e /home/labuser && echo "Home still exists" || echo "Home removed"

```

## Step 8: Remove the practice group

```bash

sudo groupdel labteam

```

Verify:

```bash

getent group labteam

```

No output from the final `getent` commands indicates that the entries were not found.

---

# 50. Important warnings

## Do not edit account files manually

Avoid manually changing:

```text

/etc/passwd

/etc/shadow

/etc/group

```

Use account-management commands because they perform validation and coordinate related system data.

## Do not expose password hashes

Never copy `/etc/shadow` into:

- Git

- Reports

- Screenshots

- Chat messages

- Shared notes

## Do not experiment on important accounts

Do not modify or delete:

- `root`

- Your own active account

- The instructor's account

- Service accounts

- Accounts you do not understand

## Do not grant broad `sudo` permission unnecessarily

This rule is extremely powerful:

```sudoers

%operators ALL=(ALL) NOPASSWD: ALL

```

It effectively allows members of the group to run any command through `sudo` without a password prompt.

## Always use `visudo`

Use:

```bash

sudo visudo

```

or:

```bash

sudo visudo -f /etc/sudoers.d/FILENAME

```

Never assume an unvalidated `sudoers` edit is safe.