## What the practice session wants from you

This session teaches you how to:

1. Check whether SELinux is enabled and enforcing.

2. Inspect SELinux contexts on files, processes, ports, and users.

3. Temporarily change a file's SELinux type with `chcon`.

4. Find the type that policy expects for a path with `matchpathcon`.

5. Restore policy-defined labels with `restorecon`.

6. Create persistent file-context mappings with `semanage fcontext`.

7. Understand how copying and moving files affect SELinux contexts.

8. Read SELinux denials with `ausearch` and `sealert`.

9. Generate candidate policy rules with `audit2allow`.

10. Make an individual domain permissive for testing.

11. Enable or disable SELinux booleans.

12. Build and install a custom SELinux policy module.

13. Use a `.fc` file to associate a type with a filesystem path.

14. Inspect loaded policy using `seinfo` and `sesearch`.

The one-point practice exercise requires you to:

1. Declare a new SELinux file type.

2. Assign that type persistently to:

```text

/srv/week12-web/policy.txt

```

3. Keep SELinux enforcing.

4. Ensure the Apache domain `httpd_t` is not permissive.

5. Confirm that this URL returns HTTP 403:

```text

http://127.0.0.1:18081/policy.txt

```

6. Confirm that this URL still returns HTTP 200:

```text

http://127.0.0.1:18081/index.html

```

You do not need to create a deny rule.

SELinux follows a whitelist model. If there is no policy rule permitting `httpd_t` to read your new type, the request is denied automatically.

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

with your course VM address.

All remaining commands are run inside the course VM.

---

# Part 2: Install the required tools

## Step 2: Install SELinux development and troubleshooting tools

Run:

```bash

sudo dnf install -y \

    policycoreutils \

    policycoreutils-python-utils \

    selinux-policy-devel \

    checkpolicy \

    setools-console \

    setroubleshoot-server \

    audit \

    curl

```

## What the command does

```text

sudo

```

Runs the operation with administrative privileges.

```text

dnf install

```

Installs software packages and their dependencies.

```text

-y

```

Automatically confirms the proposed transaction.

```text

policycoreutils

```

Provides fundamental SELinux utilities such as `restorecon` and `semodule`.

```text

policycoreutils-python-utils

```

Provides management tools such as `semanage` and analysis tools such as `audit2allow`.

```text

selinux-policy-devel

```

Provides the Makefile and macros needed to build reference-policy-style SELinux modules.

```text

checkpolicy

```

Provides low-level SELinux policy compilation tools.

```text

setools-console

```

Provides policy-query tools such as `seinfo` and `sesearch`.

```text

setroubleshoot-server

```

Provides SELinux troubleshooting and `sealert` support.

```text

audit

```

Provides audit-log tools such as `ausearch`.

```text

curl

```

Provides an HTTP client for testing the web server.

---

# Part 3: Check SELinux status

## Step 3: Check the current enforcement mode

Run:

```bash

getenforce

```

## What the command does

This prints the current SELinux mode.

Possible results are:

```text

Enforcing

Permissive

Disabled

```

The required mode for the exercise is:

```text

Enforcing

```

---

## Step 4: Display detailed SELinux status

Run:

```bash

sestatus

```

## What the command does

This displays:

- Whether SELinux is enabled.

- Current enforcement mode.

- Configured mode.

- Loaded policy.

- Policy version.

- MLS status.

Look for:

```text

Current mode: enforcing

Loaded policy name: targeted

```

---

## Step 5: Read the persistent SELinux configuration

Run:

```bash

cat /etc/selinux/config

```

## What the command does

```text

cat

```

Prints the contents of a file.

```text

/etc/selinux/config

```

Contains persistent SELinux mode and policy-store settings.

Look for:

```text

SELINUX=enforcing

SELINUXTYPE=targeted

```

Do not change SELinux to permissive or disabled for the final exercise.

---

# Part 4: Inspect files and the web service

## Step 6: List the exercise files with their contexts

Run:

```bash

ls -lZ /srv/week12-web

```

## What the command does

```text

ls

```

Lists files.

```text

-l

```

Uses a detailed listing.

```text

-Z

```

Displays SELinux contexts.

You should see at least:

```text

index.html

policy.txt

```

A context has this general structure:

```text

SELinux_user:role:type:level

```

The type is usually the most important component in this exercise.

---

## Step 7: Check the expected contexts

Run:

```bash

matchpathcon /srv/week12-web

matchpathcon /srv/week12-web/index.html

matchpathcon /srv/week12-web/policy.txt

```

## What the command does

```text

matchpathcon

```

Consults SELinux file-context mappings and displays the context that policy expects for a path.

This does not change the file.

Before you create the custom module, both web files may be expected to use a normal web-content type such as:

```text

httpd_sys_content_t

```

The exact initial output depends on the VM setup.

---

## Step 8: Check the web listener

Run:

```bash

sudo ss -ltnp 'sport = :18081'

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

Shows the associated process when permissions allow it.

```text

sport = :18081

```

Filters the results for local TCP port 18081.

You should see a listener associated with the exercise web service.

---

## Step 9: Find the web server process domain

Run:

```bash

ps -eZ | grep httpd

```

## What the command does

```text

ps -eZ

```

Lists all processes with SELinux contexts.

```text

grep httpd

```

Displays only lines containing `httpd`.

The Apache processes should run in the domain:

```text

httpd_t

```

They must not run as `unconfined_t`.

---

# Part 5: Test the original web pages

## Step 10: Test `index.html`

Run:

```bash

curl -i http://127.0.0.1:18081/index.html

```

## What the command does

```text

curl

```

Sends an HTTP request.

```text

-i

```

Includes HTTP response headers.

```text

127.0.0.1

```

Is the local loopback address.

```text

18081

```

Is the exercise web-server port.

```text

/index.html

```

Is the requested path.

Look for:

```text

HTTP/1.1 200 OK

```

The HTTP version may differ, but the status code should be `200`.

---

## Step 11: Test `policy.txt` before changing its type

Run:

```bash

curl -i http://127.0.0.1:18081/policy.txt

```

Before creating the custom type, this may return:

```text

HTTP/1.1 200 OK

```

This gives you a baseline for comparison.

---

## Display only the HTTP status code

Run:

```bash

curl -s -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1:18081/index.html

```

## What the command does

```text

-s

```

Uses silent mode.

```text

-o /dev/null

```

Discards the response body.

```text

-w '%{http_code}\n'

```

Prints only the HTTP status code.

Expected result:

```text

200

```

---

# Part 6: Temporary context changes

## Step 12: Temporarily label the web directory as web content

The lecture example is:

```bash

sudo chcon -R -t httpd_sys_content_t /srv/week12-web

```

## What the command does

```text

chcon

```

Changes the current SELinux context of a filesystem object.

```text

-R

```

Processes the directory recursively.

```text

-t httpd_sys_content_t

```

Changes the type component to `httpd_sys_content_t`.

```text

/srv/week12-web

```

Is the target directory.

## Important limitation

This is an ephemeral labeling method.

It changes the current labels, but it does not add a persistent path-to-type rule to SELinux policy.

A later `restorecon` can replace the labels.

Use `chcon` for temporary testing, not as the final persistent exercise solution.

---

## Step 13: Check the changed labels

Run:

```bash

ls -lZ /srv/week12-web

```

The types should now contain:

```text

httpd_sys_content_t

```

---

## Step 14: Compare the current and expected label

Run:

```bash

matchpathcon /srv/week12-web/index.html

```

This displays the context expected from policy mappings.

Run:

```bash

restorecon -nV /srv/week12-web/index.html

```

## What the command does

```text

restorecon

```

Compares or restores contexts according to policy mappings.

```text

-n

```

Uses no-change mode.

No label is changed.

```text

-V

```

Reports a difference between the current context and expected context.

---

## Step 15: Restore the expected labels

Run:

```bash

sudo restorecon -Rv /srv/week12-web

```

## What the command does

```text

-R

```

Processes the directory recursively.

```text

-v

```

Displays files whose contexts are changed.

This restores the labels expected by current policy mappings.

---

# Part 7: List local context customizations

## Step 16: List locally added file-context rules

Run:

```bash

sudo semanage fcontext -l -C

```

## What the command does

```text

semanage fcontext

```

Manages persistent file-context mappings.

```text

-l

```

Lists mappings.

```text

-C

```

Shows local customizations.

The instructor informally calls these:

```text

semanage overwrites

```

They are local path-label customizations stored in the SELinux policy configuration.

---

# Part 8: Copying and moving files

## Important behavior

A file's SELinux context is attached to the filesystem object, not simply recalculated from its pathname on every access.

Moving and copying can therefore produce different results.

---

## Step 17: Create a temporary test directory

Run:

```bash

mkdir -p ~/week12-context-test

cd ~/week12-context-test

```

## What the commands do

```text

mkdir -p

```

Creates the directory if needed.

```text

cd

```

Changes into that directory.

---

## Step 18: Create a file

Run:

```bash

touch original.txt

```

## What the command does

Creates an empty file if it does not already exist.

Check its context:

```bash

ls -lZ original.txt

```

---

## Step 19: Copy the file normally

Run:

```bash

cp original.txt copied.txt

```

## What the command does

Creates a new file named `copied.txt`.

Because a new filesystem object is created, it normally receives a context based on the destination directory and active labeling behavior.

Check:

```bash

ls -lZ original.txt copied.txt

```

---

## Step 20: Copy while preserving the context

Run:

```bash

cp --preserve=context original.txt preserved.txt

```

## What the command does

```text

--preserve=context

```

Attempts to preserve the source file's SELinux context on the newly copied file.

Check:

```bash

ls -lZ original.txt preserved.txt

```

The operation requires permission to assign the preserved context.

---

## Step 21: Move a file

Run:

```bash

mv original.txt moved.txt

```

## What the command does

Within the same filesystem, `mv` normally renames the existing filesystem object instead of creating a new one.

Its existing SELinux context is therefore normally retained.

Check:

```bash

ls -lZ moved.txt

```

## Important

Moving across filesystems may act more like copying and deleting, so behavior can differ.

---

# Part 9: Read SELinux denials

## Step 22: Search raw Apache AVC records

Run:

```bash

sudo ausearch -m AVC,USER_AVC -c httpd --raw

```

## What the command does

```text

ausearch

```

Searches audit records.

```text

-m AVC,USER_AVC

```

Selects SELinux access-vector denial records.

```text

-c httpd

```

Filters records by the command name `httpd`.

```text

--raw

```

Prints the records in their raw audit format.

---

## Step 23: Search interpreted Apache AVC records

Run:

```bash

sudo ausearch -m AVC,USER_AVC -c httpd

```

## What the command does

This performs the same basic search without requesting raw output.

The output can be easier to read.

Useful fields include:

```text

scontext

```

Source context, normally including `httpd_t`.

```text

tcontext

```

Target object's context.

```text

tclass

```

Target object class, such as `file` or `dir`.

```text

denied

```

Shows that the operation was blocked.

```text

{ read }

```

The permission Apache attempted to use.

---

## Search only recent denials

Use:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c httpd

```

## What the command does

```text

-ts recent

```

Limits the results to recent records.

This is useful after performing a specific test.

---

# Part 10: Use `sealert`

## Step 24: List recent SELinux alerts

Run:

```bash

sudo sealert -a /var/log/audit/audit.log

```

## What the command does

```text

sealert

```

Analyzes SELinux denial records and generates human-readable reports.

```text

-a

```

Analyzes the supplied audit log.

The output may include an alert identifier.

---

## Step 25: Display one alert

General form:

```bash

sudo sealert -l ALERT_ID

```

Example syntax:

```bash

sudo sealert -l 9689286e-f324-44a7-81e7-fee6395dd27d

```

## What the command does

```text

-l

```

Looks up one stored alert by its identifier.

Use an identifier that actually exists on your VM.

Do not assume the example identifier exists.

---

# Part 11: Generate candidate policy with `audit2allow`

## Step 26: Generate a policy candidate from Apache denials

Run inside a temporary working directory:

```bash

mkdir -p ~/week12-audit2allow

cd ~/week12-audit2allow

```

Then run:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c httpd --raw |

    audit2allow -M mypolicymodule

```

## What the command does

```text

ausearch

```

Retrieves recent raw Apache denials.

```text

|

```

Sends them to `audit2allow`.

```text

audit2allow`

```

Converts recorded denials into candidate policy rules.

```text

-M mypolicymodule

```

Creates a module named `mypolicymodule`.

The command normally produces:

```text

mypolicymodule.te

mypolicymodule.pp

```

The `.te` file is readable policy source.

The `.pp` file is the compiled policy package.

---

## Step 27: Review the generated policy

Run:

```bash

cat mypolicymodule.te

```

## Important warning

Do not automatically install the generated module.

`audit2allow` does not know whether an attempted operation is:

- Required.

- Caused by a bad file label.

- Caused by incorrect configuration.

- Excessive application behavior.

- Part of an attack.

It generates rules that would allow the recorded operations.

It does not design secure types or decide whether the operations should be permitted.

---

# Part 12: Domain permissive mode

## List permissive domains

Run:

```bash

sudo semanage permissive -l

```

## What the command does

This displays domains that have been individually made permissive.

An individually permissive domain has its SELinux denials logged but not enforced, even when the rest of the system is enforcing.

---

## Temporarily make a domain permissive

General form:

```bash

sudo semanage permissive -a DOMAIN_TYPE

```

Example:

```bash

sudo semanage permissive -a httpd_t

```

## What the command does

```text

-a

```

Adds the domain to the permissive-domain list.

## Warning

Do not leave `httpd_t` permissive for the practice exercise.

If `httpd_t` is permissive, Apache may be able to read `policy.txt`, causing the exercise to fail.

---

## Remove a permissive-domain setting

Run:

```bash

sudo semanage permissive -d httpd_t

```

## What the command does

```text

-d

```

Deletes `httpd_t` from the permissive-domain list.

The domain becomes enforced again when the system is in enforcing mode.

Confirm:

```bash

sudo semanage permissive -l

```

The output must not contain:

```text

httpd_t

```

---

# Part 13: SELinux booleans

## List booleans

Run:

```bash

getsebool -a

```

## What the command does

This displays SELinux booleans and their current states.

---

## Search for Apache booleans

Run:

```bash

getsebool -a | grep httpd

```

## What the command does

This filters the boolean list for names containing `httpd`.

---

## Temporarily change a boolean

General form:

```bash

sudo setsebool BOOLEAN_NAME on

```

Example:

```bash

sudo setsebool httpd_can_network_connect on

```

## What the command does

This enables a boolean in the currently running policy.

Without `-P`, the change is not persistent.

---

## Persistently change a boolean

General form:

```bash

sudo setsebool -P BOOLEAN_NAME on

```

## What the command does

```text

-P

```

Stores the change persistently.

## Important

Do not enable unrelated booleans merely to make a denial disappear.

First check the boolean's purpose:

```bash

semanage boolean -l | grep BOOLEAN_NAME

```

---

# Part 14: Inspect contexts and policy components

## File contexts

```bash

ls -lZ /srv/week12-web

```

Shows file contexts.

---

## Process contexts

```bash

ps -eZ

```

Shows process contexts.

---

## Port contexts

```bash

sudo semanage port -l

```

Shows SELinux port-type mappings.

Search for port 18081:

```bash

sudo semanage port -l | grep -w 18081

```

---

## Login mappings

```bash

sudo semanage login -l

```

Shows how Linux login names map to SELinux users.

---

## Roles

```bash

seinfo -r

```

Lists roles defined in the loaded SELinux policy.

---

## Types

```bash

seinfo -t

```

Lists types.

Filter the list:

```bash

seinfo -t | grep httpd

```

---

# Part 15: Full filesystem relabeling

## What is `/.autorelabel`?

Creating:

```text

/.autorelabel

```

requests a filesystem relabel on a later boot.

The system then applies expected SELinux labels broadly across the filesystem.

---

## Command

```bash

sudo touch /.autorelabel

```

## What the command does

Creates the marker file:

```text

/.autorelabel

```

On the next suitable boot, the operating system can perform a filesystem relabel.

## Warning

Do not run this during an ordinary practice session unless instructed.

A complete relabel can take a long time, especially when:

- The system has many files.

- Storage is slow.

- Large mounted filesystems are included.

- The VM has limited resources.

The next boot can take substantially longer.

For a specific path, prefer:

```bash

sudo restorecon -Rv /SPECIFIC/PATH

```

---

# Part 16: Compile a basic policy module manually

A simple low-level module can use standard module syntax without reference-policy macros.

Example source:

```te

module my-httpd 1.0;

require {

    type httpd_t;

    type var_t;

    class file getattr;

}

allow httpd_t var_t:file getattr;

```

## Meaning of the policy

```text

module my-httpd 1.0;

```

Defines the module name and version.

```text

require

```

Lists definitions that already exist in another loaded policy module.

```text

type httpd_t;

```

References the existing Apache domain.

```text

type var_t;

```

References the existing target file type.

```text

class file getattr;

```

References the `file` object class and its `getattr` permission.

```text

allow httpd_t var_t:file getattr;

```

Allows processes in `httpd_t` to retrieve attributes from files labeled `var_t`.

## Warning

This policy is an educational syntax example.

Do not install broad rules merely because they compile.

---

## Compile a `.te` file

```bash

checkmodule -M -m -o mypolicymodule.mod mypolicymodule.te

```

## What the command does

```text

checkmodule

```

Checks and compiles policy source.

```text

-M

```

Builds an MLS-aware module.

```text

-m

```

Builds a policy module rather than a complete base policy.

```text

-o mypolicymodule.mod

```

Writes the compiled module to the specified output file.

```text

mypolicymodule.te

```

Is the input source.

---

## Package the module

If there is no `.fc` file:

```bash

semodule_package -o mypolicymodule.pp -m mypolicymodule.mod

```

If there is a compiled file-context file:

```bash

semodule_package \

    -o mypolicymodule.pp \

    -m mypolicymodule.mod \

    -f mypolicymodule.fc

```

## What the command does

```text

semodule_package

```

Creates an installable SELinux policy package.

```text

-o mypolicymodule.pp

```

Sets the output package.

```text

-m mypolicymodule.mod

```

Includes the compiled policy module.

```text

-f mypolicymodule.fc

```

Includes compiled file-context information.

---

## Install a policy package

```bash

sudo semodule -i mypolicymodule.pp

```

## What the command does

```text

semodule

```

Manages policy modules.

```text

-i

```

Installs or updates a module.

---

# Part 17: Build a reference-policy-style module

If the `.te` file uses macros such as:

```text

policy_module

gen_require

files_type

```

use the SELinux development Makefile.

General command:

```bash

make -f /usr/share/selinux/devel/Makefile MODULE_NAME.pp

```

Example:

```bash

make -f /usr/share/selinux/devel/Makefile week12_demo.pp

```

## What the command does

```text

make

```

Runs build instructions.

```text

-f /usr/share/selinux/devel/Makefile

```

Uses the SELinux policy development build system.

```text

week12_demo.pp

```

Is the requested compiled policy package.

This build system expands policy macros and processes matching `.te`, `.if`, and `.fc` files.

---

# Practice Exercise: Protect `policy.txt`

## What you will create

You will create a module named:

```text

week12_policy

```

It will define a new file type:

```text

week12_policy_t

```

It will persistently assign that type to:

```text

/srv/week12-web/policy.txt

```

It will not add an allow rule for:

```text

httpd_t

```

Therefore:

```text

index.html  -> normal web-content type -> HTTP 200

policy.txt  -> new protected type      -> HTTP 403

```

---

# Part 18: Prepare the exercise

## Step 28: Confirm SELinux is enforcing

Run:

```bash

getenforce

```

Required output:

```text

Enforcing

```

If the system is permissive, return it to enforcing:

```bash

sudo setenforce 1

```

Check again:

```bash

getenforce

```

---

## Step 29: Make sure `httpd_t` is not individually permissive

Run:

```bash

sudo semanage permissive -l

```

If the output includes:

```text

httpd_t

```

remove it:

```bash

sudo semanage permissive -d httpd_t

```

Verify again:

```bash

sudo semanage permissive -l

```

---

## Step 30: Confirm both files exist

Run:

```bash

ls -lZ \

    /srv/week12-web/index.html \

    /srv/week12-web/policy.txt

```

If either file is missing, do not invent its content unless instructed by the teacher.

Check the exercise setup or service logs.

---

## Step 31: Confirm the starting HTTP results

Run:

```bash

curl -s -o /dev/null -w 'index.html: %{http_code}\n' \

    http://127.0.0.1:18081/index.html

```

Run:

```bash

curl -s -o /dev/null -w 'policy.txt: %{http_code}\n' \

    http://127.0.0.1:18081/policy.txt

```

Before your custom type is applied, both may be readable.

---

# Part 19: Create the custom policy source

## Step 32: Create a working directory

Run:

```bash

mkdir -p ~/ics0021/12/practice-policy

cd ~/ics0021/12/practice-policy

```

## What the commands do

The first command creates a dedicated policy-development directory.

The second changes into it.

Confirm:

```bash

pwd

```

---

## Step 33: Create the `.te` file

Run:

```bash

nano week12_policy.te

```

Paste:

```te

policy_module(week12_policy, 1.0)

type week12_policy_t;

files_type(week12_policy_t)

```

Save and exit:

1. Press `Ctrl+O`.

2. Press `Enter`.

3. Press `Ctrl+X`.

---

## What the `.te` file does

```te

policy_module(week12_policy, 1.0)

```

Declares a module named `week12_policy` with version `1.0`.

```te

type week12_policy_t;

```

Declares a new SELinux type.

```te

files_type(week12_policy_t)

```

Marks the new type as an appropriate type for filesystem objects.

## Important

There is deliberately no rule such as:

```te

allow httpd_t week12_policy_t:file read;

```

Without a matching allow rule, `httpd_t` cannot read the protected file.

---

# Part 20: Create the file-context mapping

## Step 34: Create the `.fc` file

Run:

```bash

nano week12_policy.fc

```

Paste:

```fc

/srv/week12-web/policy\.txt    --    gen_context(system_u:object_r:week12_policy_t,s0)

```

Save and exit Nano.

---

## What the `.fc` entry does

```text

/srv/week12-web/policy\.txt

```

Matches only:

```text

/srv/week12-web/policy.txt

```

The period is written as:

```text

\.

```

because the path pattern is interpreted as a regular expression.

An unescaped period would match any single character.

```text

--

```

Means the mapping applies to a regular file.

```text

gen_context(system_u:object_r:week12_policy_t,s0)

```

Generates the expected SELinux context using:

```text

User: system_u

Role: object_r

Type: week12_policy_t

Level: s0

```

---

# Part 21: Build the module

## Step 35: Compile with the SELinux development Makefile

Run:

```bash

make -f /usr/share/selinux/devel/Makefile week12_policy.pp

```

## What the command does

This processes:

```text

week12_policy.te

week12_policy.fc

```

and creates:

```text

week12_policy.pp

```

The development Makefile is required because the source uses macros such as:

```text

policy_module

files_type

gen_context

```

---

## Step 36: Confirm the package was created

Run:

```bash

ls -l week12_policy.*

```

You should see files including:

```text

week12_policy.te

week12_policy.fc

week12_policy.pp

```

Additional intermediate files are normal.

---

# Part 22: Install the module

## Step 37: Install the policy package

Run:

```bash

sudo semodule -i week12_policy.pp

```

## What the command does

This installs the module into the local SELinux policy store.

The new type and file-context mapping become part of the loaded policy.

---

## Step 38: Confirm that the module is installed

Run:

```bash

sudo semodule -l | grep '^week12_policy'

```

Expected output includes:

```text

week12_policy

```

---

## Step 39: Confirm that the type exists

Run:

```bash

seinfo -tweek12_policy_t

```

## What the command does

This queries the loaded policy for the type named:

```text

week12_policy_t

```

The output should indicate that the type exists.

An alternative is:

```bash

seinfo -t | grep '^   week12_policy_t$'

```

---

# Part 23: Apply the new label

## Step 40: Check the context now expected for `policy.txt`

Run:

```bash

matchpathcon /srv/week12-web/policy.txt

```

## Expected result

The expected context should contain:

```text

week12_policy_t

```

This proves that the `.fc` mapping was installed.

---

## Step 41: Preview the change

Run:

```bash

restorecon -nV /srv/week12-web/policy.txt

```

## What the command does

This reports whether the current context differs from the newly expected context.

It does not make the change because `-n` is used.

---

## Step 42: Apply the new context

Run:

```bash

sudo restorecon -v /srv/week12-web/policy.txt

```

## What the command does

This applies the context defined by your installed file-context mapping.

---

## Step 43: Verify the labels

Run:

```bash

ls -lZ \

    /srv/week12-web/index.html \

    /srv/week12-web/policy.txt

```

Required result:

```text

index.html

```

should keep the ordinary web-content type.

```text

policy.txt

```

should have:

```text

week12_policy_t

```

---

# Part 24: Test the required HTTP behavior

## Step 44: Test `index.html`

Run:

```bash

curl -s -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1:18081/index.html

```

Required output:

```text

200

```

This proves that the ordinary web content remains readable.

---

## Step 45: Test `policy.txt`

Run:

```bash

curl -s -o /dev/null -w '%{http_code}\n' \

    http://127.0.0.1:18081/policy.txt

```

Required output:

```text

403

```

This proves that Apache is forbidden from reading the file with the new type.

---

## Step 46: Display the full forbidden response

Run:

```bash

curl -i http://127.0.0.1:18081/policy.txt

```

Look for:

```text

HTTP/1.1 403 Forbidden

```

---

# Part 25: Confirm the SELinux denial

## Step 47: Search for the recent Apache denial

Run:

```bash

sudo ausearch -m AVC,USER_AVC -ts recent -c httpd

```

## What to look for

The denial should show information such as:

```text

scontext=...:httpd_t:...

```

The source domain is Apache.

```text

tcontext=...:week12_policy_t:...

```

The target file uses your new type.

```text

tclass=file

```

The target is a file.

```text

{ read }

```

or related operations such as:

```text

open

getattr

```

Apache attempted to access the file.

---

## Step 48: Confirm the denial is from SELinux, not DAC

Run:

```bash

ls -l /srv/week12-web/policy.txt

```

The file should have normal Unix permissions that would otherwise allow Apache to read it.

For example, it may be readable by everyone:

```text

-rw-r--r--

```

If DAC permissions allow reading but the HTTP request still returns 403 and an AVC exists, SELinux is providing the denial.

Do not change the file to mode `000` to force the HTTP 403. That would demonstrate a DAC denial instead of the required SELinux type enforcement.

---

# Part 26: Verify no allow rule exists

## Step 49: Search for allow rules from Apache to the new type

Run:

```bash

sesearch -A \

    -s httpd_t \

    -t week12_policy_t \

    -c file

```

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

-s httpd_t

```

Selects `httpd_t` as the source domain.

```text

-t week12_policy_t

```

Selects your new type as the target.

```text

-c file

```

Limits the search to the `file` object class.

## Expected result

There should be no allow rule permitting Apache to read the new type.

No output is the expected result.

---

# Part 27: Test persistence

## Step 50: Run `restorecon` again

Run:

```bash

sudo restorecon -v /srv/week12-web/policy.txt

```

Check the context:

```bash

ls -lZ /srv/week12-web/policy.txt

```

It should still contain:

```text

week12_policy_t

```

This proves that the label is supported by a persistent mapping.

---

## Step 51: Find the Apache service name

Run:

```bash

systemctl list-units --type=service --all | grep -E 'httpd|week12'

```

## What the command does

This searches service units for names related to Apache or the Week 12 setup.

Use the actual service name found on your VM.

If the setup uses the standard Apache service, it will normally be:

```text

httpd.service

```

---

## Step 52: Restart the correct service

If the service is `httpd.service`, run:

```bash

sudo systemctl restart httpd.service

```

Check it:

```bash

sudo systemctl status httpd.service --no-pager

```

If the setup uses a different unit, replace `httpd.service` with the actual name.

---

## Step 53: Retest after restart

Run:

```bash

curl -s -o /dev/null -w 'index.html: %{http_code}\n' \

    http://127.0.0.1:18081/index.html

```

Required:

```text

index.html: 200

```

Run:

```bash

curl -s -o /dev/null -w 'policy.txt: %{http_code}\n' \

    http://127.0.0.1:18081/policy.txt

```

Required:

```text

policy.txt: 403

```

---

# Part 28: Final checks

## Check SELinux mode

```bash

getenforce

```

Required:

```text

Enforcing

```

---

## Check the system mode in detail

```bash

sestatus

```

Required:

```text

Current mode: enforcing

```

---

## Check that Apache is not permissive

```bash

sudo semanage permissive -l

```

Required:

The list must not include:

```text

httpd_t

```

---

## Check the module

```bash

sudo semodule -l | grep '^week12_policy'

```

Required:

```text

week12_policy

```

---

## Check the type

```bash

seinfo -tweek12_policy_t

```

The type must exist.

---

## Check the expected mapping

```bash

matchpathcon /srv/week12-web/policy.txt

```

Required type:

```text

week12_policy_t

```

---

## Check the current context

```bash

ls -lZ /srv/week12-web/policy.txt

```

Required type:

```text

week12_policy_t

```

---

## Check local HTTP behavior

```bash

curl -s -o /dev/null -w 'index.html: %{http_code}\n' \

    http://127.0.0.1:18081/index.html

curl -s -o /dev/null -w 'policy.txt: %{http_code}\n' \

    http://127.0.0.1:18081/policy.txt

```

Required:

```text

index.html: 200

policy.txt: 403

```

---

# Answer to the exercise question

## Do you need to create a policy rule so `httpd_t` cannot read the new type?

No.

SELinux uses whitelist-style allow rules.

When you declare:

```te

type week12_policy_t;

files_type(week12_policy_t)

```

but do not create an allow rule from:

```text

httpd_t

```

to:

```text

week12_policy_t

```

Apache does not have permission to read the file.

You do not need an explicit deny rule.

The absence of an allow rule causes the access to be denied while SELinux is enforcing.

---

# Removing the exercise module if instructed

Do not remove the module before grading.

If the teacher later asks you to clean it up, use the following procedure.

## Remove the module

```bash

sudo semodule -r week12_policy

```

## What the command does

```text

-r

```

Removes the selected installed policy module.

---

## Restore the standard label

```bash

sudo restorecon -v /srv/week12-web/policy.txt

```

Because the custom module and its `.fc` mapping are gone, `restorecon` applies the remaining standard mapping.

---

## Verify cleanup

```bash

matchpathcon /srv/week12-web/policy.txt

ls -lZ /srv/week12-web/policy.txt

```

The file should no longer have:

```text

week12_policy_t

```

---

# Practice exercise command summary

## Create the working directory

```bash

mkdir -p ~/ics0021/12/practice-policy

cd ~/ics0021/12/practice-policy

```

## Create `week12_policy.te`

```te

policy_module(week12_policy, 1.0)

type week12_policy_t;

files_type(week12_policy_t)

```

## Create `week12_policy.fc`

```fc

/srv/week12-web/policy\.txt    --    gen_context(system_u:object_r:week12_policy_t,s0)

```

## Build

```bash

make -f /usr/share/selinux/devel/Makefile week12_policy.pp

```

## Install

```bash

sudo semodule -i week12_policy.pp

```

## Apply the persistent label

```bash

sudo restorecon -v /srv/week12-web/policy.txt

```

## Verify

```bash

ls -lZ /srv/week12-web/policy.txt

matchpathcon /srv/week12-web/policy.txt

```

## Confirm SELinux is enforcing

```bash

getenforce

```

## Confirm Apache is not permissive

```bash

sudo semanage permissive -l

```

## Test

```bash

curl -s -o /dev/null -w 'index.html: %{http_code}\n' \

    http://127.0.0.1:18081/index.html

curl -s -o /dev/null -w 'policy.txt: %{http_code}\n' \

    http://127.0.0.1:18081/policy.txt

```

Required result:

```text

index.html: 200

policy.txt: 403

```

---

# Main concepts to remember

## `chcon`

Changes a current context temporarily.

A later `restorecon` can undo the change.

## `matchpathcon`

Shows the context that policy mappings expect for a path.

## `restorecon`

Applies the context expected by policy mappings.

## `semanage fcontext`

Creates persistent local path-to-context mappings.

## `.te`

Contains type declarations and type-enforcement rules.

## `.fc`

Contains persistent file-context path mappings.

## `.pp`

Is the compiled and installable policy module.

## `semodule`

Installs, lists, and removes policy modules.

## `ausearch`

Finds SELinux AVC denial records.

## `sealert`

Produces a human-readable analysis of SELinux denials.

## `audit2allow`

Generates candidate allow rules based on recorded denials.

Its output must be reviewed before installation.

## `seinfo`

Displays policy components such as types and roles.

## `sesearch`

Searches the loaded policy for rules.

## Default denial

SELinux does not require an explicit deny rule.

If policy does not contain a matching allow rule, the operation is denied while enforcement is active.