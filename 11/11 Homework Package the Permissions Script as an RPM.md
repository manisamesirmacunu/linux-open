## What the homework wants from you

You must build one Rocky Linux 9-compatible RPM package.

The package must be architecture-independent, meaning the finished filename must end with:

```text

.noarch.rpm

```

The package must install these required files:

```text

/usr/libexec/ics0021-permissions.sh

/etc/ics0021-permissions.conf

/usr/lib/systemd/system/ics0021-permissions.service

/usr/lib/systemd/system/ics0021-permissions.timer

```

The installed script must:

1. Be a Bash script.

2. Be executable.

3. Accept two command-line arguments:

   - A permissions configuration file.

   - A target directory.

4. Read `filename mode` entries from the configuration file.

5. Apply each mode to the corresponding file in the target directory.

6. Exit successfully when the configuration is valid and the target files exist.

The configuration file must:

1. Be installed at `/etc/ics0021-permissions.conf`.

2. Contain valid `filename mode` entries.

3. Have mode `0644`.

4. Be marked with `%config(noreplace)` in the RPM.

5. Not be overwritten during a package upgrade if the administrator modified it.

The systemd service must:

1. Be installed at `/usr/lib/systemd/system/ics0021-permissions.service`.

2. Have mode `0644`.

3. Run this exact command:

```text

/usr/libexec/ics0021-permissions.sh /etc/ics0021-permissions.conf /var/lib/ics0021-permissions/files

```

4. Finish successfully after applying the permissions.

The systemd timer must:

1. Be installed at `/usr/lib/systemd/system/ics0021-permissions.timer`.

2. Have mode `0644`.

3. Run the service every minute.

4. Use `AccuracySec` so that systemd does not delay execution too far.

5. Be installable under `timers.target`.

6. Have the necessary RPM systemd scriptlets.

The RPM must declare runtime dependencies for commands used by the package.

The final submission directory must contain exactly one RPM:

```text

~/ics0021/11/

```

Do not put the source RPM, spec file, scripts, or multiple binary RPMs in that directory.

---

# What we will create

The RPM package will be named:

```text

ics0021-permissions

```

The RPM build sources will contain:

```text

ics0021-permissions.sh

ics0021-permissions.conf

ics0021-permissions.service

ics0021-permissions.timer

ics0021-permissions.preset

```

The preset file is included so the `%systemd_post` RPM macro can enable the timer through systemd's preset mechanism.

The RPM will also create this directory:

```text

/var/lib/ics0021-permissions/files

```

The grader can then place test files inside that directory.

---

# Part 1: Work on the correct machine

## Step 1: Connect to the course VM

Run the SSH command on your own computer:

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

All remaining commands in this guide must be run inside the course VM.

---

# Part 2: Create the homework and RPM build directories

## Step 2: Create the submission directory

Run inside the course VM:

```bash

mkdir -p ~/ics0021/11

```

## What this command does

```text

mkdir

```

Creates a directory.

```text

-p

```

Creates any missing parent directories and does not report an error if the directory already exists.

```text

~/ics0021/11

```

Is the Week 11 homework submission directory inside your home directory.

Verify it:

```bash

ls -ld ~/ics0021/11

```

---

## Step 3: Install the RPM-building tools

Run:

```bash

sudo dnf install -y rpm-build rpmdevtools rpmlint systemd-rpm-macros

```

## What this command does

```text

sudo

```

Runs the command with administrative privileges.

```text

dnf install

```

Installs software packages.

```text

-y

```

Automatically answers yes to the installation confirmation.

```text

rpm-build

```

Provides the `rpmbuild` command.

```text

rpmdevtools

```

Provides RPM development utilities such as `rpmdev-setuptree`.

```text

rpmlint

```

Checks RPM packages and spec files for common packaging problems.

```text

systemd-rpm-macros

```

Provides RPM macros such as `%systemd_post`, `%systemd_preun`, and `%systemd_postun_with_restart`.

---

## Step 4: Create the standard RPM build tree

Run:

```bash

rpmdev-setuptree

```

## What this command does

This creates the standard RPM build directories under:

```text

~/rpmbuild/

```

The important directories are:

```text

~/rpmbuild/BUILD

~/rpmbuild/BUILDROOT

~/rpmbuild/RPMS

~/rpmbuild/SOURCES

~/rpmbuild/SPECS

~/rpmbuild/SRPMS

```

Their purposes are:

```text

BUILD

```

Temporary working area used during a build.

```text

BUILDROOT

```

Temporary representation of the filesystem that will be packaged.

```text

RPMS

```

Contains finished binary RPMs.

```text

SOURCES

```

Contains source scripts, configuration files, unit files, archives, and patches.

```text

SPECS

```

Contains RPM spec files.

```text

SRPMS

```

Contains source RPMs.

Verify the directories:

```bash

find ~/rpmbuild -maxdepth 1 -type d | sort

```

## What this command does

```text

find ~/rpmbuild

```

Searches inside the RPM build directory.

```text

-maxdepth 1

```

Limits the search to the top level.

```text

-type d

```

Shows only directories.

```text

|

```

Sends the output to the next command.

```text

sort

```

Sorts the output alphabetically.

---

# Part 3: Create the permissions script

## Step 5: Create the Bash script in the SOURCES directory

Run:

```bash

nano ~/rpmbuild/SOURCES/ics0021-permissions.sh

```

Paste this exact content:

```bash

#!/usr/bin/bash

set -euo pipefail

if [[ $# -ne 2 ]]; then

    echo "Usage: $0 PERMISSIONS_FILE TARGET_DIRECTORY" >&2

    exit 2

fi

permissions_file=$1

target_directory=$2

if [[ ! -r "$permissions_file" ]]; then

    echo "Cannot read permissions file: $permissions_file" >&2

    exit 1

fi

if [[ ! -d "$target_directory" ]]; then

    echo "Target directory does not exist: $target_directory" >&2

    exit 1

fi

while read -r filename mode extra; do

    if [[ -z "${filename:-}" || "$filename" == \#* ]]; then

        continue

    fi

    if [[ -z "${mode:-}" || -n "${extra:-}" ]]; then

        echo "Invalid configuration entry: $filename ${mode:-} ${extra:-}" >&2

        exit 1

    fi

    if [[ ! "$mode" =~ ^[0-7]{3,4}$ ]]; then

        echo "Invalid mode for $filename: $mode" >&2

        exit 1

    fi

    if [[ "$filename" == */* || "$filename" == "." || "$filename" == ".." ]]; then

        echo "Invalid filename: $filename" >&2

        exit 1

    fi

    if [[ ! -e "$target_directory/$filename" ]]; then

        echo "Target file does not exist: $target_directory/$filename" >&2

        exit 1

    fi

    chmod "$mode" -- "$target_directory/$filename"

done < "$permissions_file"

```

Save and exit Nano:

1. Press `Ctrl+O`.

2. Press `Enter`.

3. Press `Ctrl+X`.

---

## What the script does

### Interpreter line

```bash

#!/usr/bin/bash

```

This tells Linux to execute the file using Bash from the fixed Rocky Linux path:

```text

/usr/bin/bash

```

---

### Strict Bash behavior

```bash

set -euo pipefail

```

This makes the script stop when it encounters important errors.

```text

-e

```

Exits when an unhandled command fails.

```text

-u

```

Treats the use of an unset variable as an error.

```text

-o pipefail

```

Makes a pipeline fail when one of its commands fails.

---

### Check the number of arguments

```bash

if [[ $# -ne 2 ]]; then

```

```text

$#

```

Contains the number of arguments passed to the script.

```text

-ne 2

```

Means not numerically equal to two.

The script requires exactly:

```text

Argument 1: permissions configuration file

Argument 2: target directory

```

---

### Store the arguments

```bash

permissions_file=$1

target_directory=$2

```

```text

$1

```

Is the first argument.

```text

$2

```

Is the second argument.

For the systemd service, those values will be:

```text

/etc/ics0021-permissions.conf

/var/lib/ics0021-permissions/files

```

---

### Check the configuration file

```bash

if [[ ! -r "$permissions_file" ]]; then

```

```text

-r

```

Tests whether the file exists and is readable.

```text

!

```

Negates the test.

The condition therefore means:

```text

If the permissions file is not readable, report an error.

```

---

### Check the target directory

```bash

if [[ ! -d "$target_directory" ]]; then

```

```text

-d

```

Checks whether the path exists and is a directory.

---

### Read the configuration

```bash

while read -r filename mode extra; do

```

This reads the configuration one line at a time.

The first field is stored in:

```text

filename

```

The second field is stored in:

```text

mode

```

Anything additional is stored in:

```text

extra

```

This lets the script reject entries containing unexpected extra fields.

---

### Ignore empty lines and comments

```bash

if [[ -z "${filename:-}" || "$filename" == \#* ]]; then

    continue

fi

```

```text

-z

```

Checks whether a value is empty.

```text

"$filename" == \#*

```

Checks whether the first field begins with `#`.

```text

continue

```

Skips the rest of the current loop iteration and proceeds to the next configuration line.

---

### Validate the number of fields

```bash

if [[ -z "${mode:-}" || -n "${extra:-}" ]]; then

```

This rejects:

- A filename without a mode.

- A line containing more than two fields.

```text

-n

```

Checks whether a value is non-empty.

---

### Validate the permission mode

```bash

if [[ ! "$mode" =~ ^[0-7]{3,4}$ ]]; then

```

This checks whether the mode consists of three or four octal digits.

Allowed digits are:

```text

0 1 2 3 4 5 6 7

```

Examples of valid modes:

```text

600

0640

644

0755

```

Examples of invalid modes:

```text

999

rwxr-xr-x

hello

```

---

### Validate the filename

```bash

if [[ "$filename" == */* || "$filename" == "." || "$filename" == ".." ]]; then

```

This rejects:

- Filenames containing `/`.

- The current-directory name `.`.

- The parent-directory name `..`.

The configuration is intended to identify files directly inside the target directory.

---

### Check whether the target file exists

```bash

if [[ ! -e "$target_directory/$filename" ]]; then

```

```text

-e

```

Checks whether the path exists.

If the configured file does not exist, the script reports an error and exits unsuccessfully.

---

### Apply the permissions

```bash

chmod "$mode" -- "$target_directory/$filename"

```

```text

chmod

```

Changes file permissions.

```text

"$mode"

```

Is the configured octal permission mode.

```text

--

```

Marks the end of command options.

This prevents a filename beginning with `-` from being interpreted as a `chmod` option.

```text

"$target_directory/$filename"

```

Is the complete path to the target file.

---

## Step 6: Make the source script executable

Run:

```bash

chmod 0755 ~/rpmbuild/SOURCES/ics0021-permissions.sh

```

## What this command does

```text

chmod

```

Changes permissions.

```text

0755

```

Sets these permissions:

```text

Owner: read, write, execute

Group: read, execute

Others: read, execute

```

The RPM spec will also explicitly install the final script with mode `0755`.

---

## Step 7: Check the script syntax

Run:

```bash

bash -n ~/rpmbuild/SOURCES/ics0021-permissions.sh

```

## What this command does

```text

bash -n

```

Checks Bash syntax without running the script.

## Expected result

No output means Bash found no syntax errors.

---

# Part 4: Create the example configuration

## Step 8: Create the configuration file

Run:

```bash

nano ~/rpmbuild/SOURCES/ics0021-permissions.conf

```

Paste:

```text

example-public.txt 0644

example-private.txt 0600

example-script.sh 0755

```

Save and exit Nano.

---

## What the configuration means

Each line has exactly two fields:

```text

filename mode

```

For example:

```text

example-private.txt 0600

```

means:

```text

Filename: example-private.txt

Mode: 0600

```

The mode `0600` means:

```text

Owner: read and write

Group: no permissions

Others: no permissions

```

The package will install this as an example configuration.

The grader may replace or modify it with test entries.

---

# Part 5: Create the systemd service

## Step 9: Create the service unit

Run:

```bash

nano ~/rpmbuild/SOURCES/ics0021-permissions.service

```

Paste this exact content:

```ini

[Unit]

Description=Apply configured permissions to ICS0021 files

Documentation=man:chmod(1)

[Service]

Type=oneshot

ExecStart=/usr/libexec/ics0021-permissions.sh /etc/ics0021-permissions.conf /var/lib/ics0021-permissions/files

```

Save and exit Nano.

---

## What the service does

### Unit section

```ini

[Unit]

```

Contains general service metadata.

```ini

Description=Apply configured permissions to ICS0021 files

```

Provides a readable description.

```ini

Documentation=man:chmod(1)

```

Points administrators to the `chmod` manual page.

---

### Service section

```ini

[Service]

```

Defines how systemd runs the service.

```ini

Type=oneshot

```

Tells systemd that this service performs one task and then exits.

The script is not supposed to remain running.

```ini

ExecStart=/usr/libexec/ics0021-permissions.sh /etc/ics0021-permissions.conf /var/lib/ics0021-permissions/files

```

This is the exact command required by the assignment.

The arguments are:

```text

Permissions file:

/etc/ics0021-permissions.conf

```

```text

Target directory:

/var/lib/ics0021-permissions/files

```

---

# Part 6: Create the systemd timer

## Step 10: Create the timer unit

Run:

```bash

nano ~/rpmbuild/SOURCES/ics0021-permissions.timer

```

Paste:

```ini

[Unit]

Description=Run the ICS0021 permissions service every minute

[Timer]

OnBootSec=1min

OnUnitActiveSec=1min

AccuracySec=1s

Unit=ics0021-permissions.service

[Install]

WantedBy=timers.target

```

Save and exit Nano.

---

## What the timer does

### Timer section

```ini

[Timer]

```

Contains timer-specific settings.

```ini

OnBootSec=1min

```

Schedules the first execution one minute after the system starts.

```ini

OnUnitActiveSec=1min

```

Schedules another activation one minute after the service's previous activation.

This causes the service to run repeatedly.

```ini

AccuracySec=1s

```

Limits the amount of time systemd may coalesce or delay the timer relative to its planned activation.

The homework expects permissions to be corrected within 95 seconds, so a one-second accuracy window avoids a large timer delay.

```ini

Unit=ics0021-permissions.service

```

Explicitly identifies the service activated by the timer.

---

### Install section

```ini

[Install]

```

Defines how the timer is enabled.

```ini

WantedBy=timers.target

```

Allows:

```bash

systemctl enable ics0021-permissions.timer

```

to create the appropriate link under `timers.target`.

---

# Part 7: Create a systemd preset

## Step 11: Create the preset file

Run:

```bash

nano ~/rpmbuild/SOURCES/ics0021-permissions.preset

```

Paste:

```text

enable ics0021-permissions.timer

```

Save and exit Nano.

---

## What the preset does

A systemd preset describes whether a unit should be enabled or disabled when a package asks systemd to apply preset policy.

The line:

```text

enable ics0021-permissions.timer

```

tells systemd's preset mechanism to enable this timer.

The spec file will run:

```text

%systemd_post ics0021-permissions.timer

```

after installation.

---

# Part 8: Create the RPM spec file

## Step 12: Create the spec file

Run:

```bash

nano ~/rpmbuild/SPECS/ics0021-permissions.spec

```

Paste this complete spec file:

```spec

Name:           ics0021-permissions

Version:        1.0

Release:        1%{?dist}

Summary:        Apply configured permissions to ICS0021 files

License:        MIT

BuildArch:      noarch

Source0:        ics0021-permissions.sh

Source1:        ics0021-permissions.conf

Source2:        ics0021-permissions.service

Source3:        ics0021-permissions.timer

Source4:        ics0021-permissions.preset

BuildRequires:  systemd-rpm-macros

Requires:       bash

Requires:       coreutils

Requires:       systemd

%{?systemd_requires}

%description

The ics0021-permissions package installs a Bash script that reads

filename and mode entries from a configuration file and applies the

configured permissions to files in a target directory. A systemd timer

runs the service every minute.

%prep

%build

%install

rm -rf %{buildroot}

install -D -p -m 0755 %{SOURCE0} \

    %{buildroot}%{_libexecdir}/ics0021-permissions.sh

install -D -p -m 0644 %{SOURCE1} \

    %{buildroot}%{_sysconfdir}/ics0021-permissions.conf

install -D -p -m 0644 %{SOURCE2} \

    %{buildroot}%{_unitdir}/ics0021-permissions.service

install -D -p -m 0644 %{SOURCE3} \

    %{buildroot}%{_unitdir}/ics0021-permissions.timer

install -D -p -m 0644 %{SOURCE4} \

    %{buildroot}%{_presetdir}/90-ics0021-permissions.preset

install -d -m 0755 \

    %{buildroot}%{_sharedstatedir}/ics0021-permissions/files

%post

%systemd_post ics0021-permissions.timer

if [ "$1" -eq 1 ]; then

    systemctl start ics0021-permissions.timer >/dev/null 2>&1 || :

fi

%preun

%systemd_preun ics0021-permissions.timer

%postun

%systemd_postun_with_restart ics0021-permissions.timer

%files

%attr(0755,root,root) %{_libexecdir}/ics0021-permissions.sh

%config(noreplace) %attr(0644,root,root) %{_sysconfdir}/ics0021-permissions.conf

%attr(0644,root,root) %{_unitdir}/ics0021-permissions.service

%attr(0644,root,root) %{_unitdir}/ics0021-permissions.timer

%attr(0644,root,root) %{_presetdir}/90-ics0021-permissions.preset

%dir %attr(0755,root,root) %{_sharedstatedir}/ics0021-permissions

%dir %attr(0755,root,root) %{_sharedstatedir}/ics0021-permissions/files

%changelog

* Thu Dec 10 2026 Student Name <student@example.com> - 1.0-1

- Initial package

```

Replace:

```text

Student Name

```

and:

```text

student@example.com

```

with your own name and email if required by the course.

Save and exit Nano.

---

# Part 9: Understand the spec file

## Package metadata

```spec

Name: ics0021-permissions

```

Defines the package name.

```spec

Version: 1.0

```

Defines the software version.

```spec

Release: 1%{?dist}

```

Defines the RPM package release.

```text

%{?dist}

```

Adds the distribution tag when it is available.

On Rocky Linux 9, the filename may contain a tag such as:

```text

.el9

```

---

## Summary and license

```spec

Summary: Apply configured permissions to ICS0021 files

```

Provides a short package description.

```spec

License: MIT

```

Declares the package license metadata.

This homework package is not being distributed publicly, but an RPM still requires license metadata.

---

## Architecture

```spec

BuildArch: noarch

```

Marks the package as architecture-independent.

The package contains:

- A Bash script.

- Text configuration.

- systemd unit files.

It does not contain compiled architecture-specific machine code.

This is what causes the finished binary package to end in:

```text

.noarch.rpm

```

---

## Source files

```spec

Source0: ics0021-permissions.sh

Source1: ics0021-permissions.conf

Source2: ics0021-permissions.service

Source3: ics0021-permissions.timer

Source4: ics0021-permissions.preset

```

These identify files stored in:

```text

~/rpmbuild/SOURCES/

```

Inside the spec, they can be referenced as:

```text

%{SOURCE0}

%{SOURCE1}

%{SOURCE2}

%{SOURCE3}

%{SOURCE4}

```

---

## Build dependency

```spec

BuildRequires: systemd-rpm-macros

```

Declares that the RPM build needs the systemd RPM macros.

This includes macros such as:

```text

%systemd_post

%systemd_preun

%systemd_postun_with_restart

```

---

## Runtime dependencies

```spec

Requires: bash

Requires: coreutils

Requires: systemd

```

These declare software required on the machine where the RPM is installed.

```text

bash

```

Provides the Bash interpreter.

```text

coreutils

```

Provides `chmod`.

```text

systemd

```

Provides the system and service manager used by the service and timer.

The homework specifically says to declare runtime dependencies because the testing container might not already include everything available on your VM.

---

## Conditional systemd requirement macro

```spec

%{?systemd_requires}

```

This expands to systemd-related package requirements when the macro is available.

The `?` means the line expands safely only if the macro exists.

---

## Description

```spec

%description

```

Begins the longer package description.

---

## Preparation and build sections

```spec

%prep

```

Normally prepares source code, such as unpacking an archive.

This homework uses individual source files, so no preparation is needed.

```spec

%build

```

Normally compiles source code.

This package contains a Bash script and text files, so no compilation is needed.

---

## Install section

```spec

%install

```

Creates the temporary filesystem tree that will be packaged.

It does not install the package onto your actual VM.

---

## Build root cleanup

```spec

rm -rf %{buildroot}

```

Removes remnants from the package's temporary installation area.

```text

%{buildroot}

```

Represents a temporary root directory used to assemble package contents.

---

## The `install` command

Example:

```spec

install -D -p -m 0755 %{SOURCE0} \

    %{buildroot}%{_libexecdir}/ics0021-permissions.sh

```

```text

install

```

Copies a file while setting ownership or permissions as instructed.

```text

-D

```

Creates missing parent directories.

```text

-p

```

Preserves the source file's timestamps.

```text

-m 0755

```

Sets the installed file's mode.

```text

\

```

Continues the command on the following line.

---

## RPM directory macros

```text

%{_libexecdir}

```

Expands to:

```text

/usr/libexec

```

```text

%{_sysconfdir}

```

Expands to:

```text

/etc

```

```text

%{_unitdir}

```

Expands to the systemd unit directory:

```text

/usr/lib/systemd/system

```

```text

%{_presetdir}

```

Expands to the systemd preset directory.

```text

%{_sharedstatedir}

```

Expands to:

```text

/var/lib

```

---

## Creating the target directory

```spec

install -d -m 0755 \

    %{buildroot}%{_sharedstatedir}/ics0021-permissions/files

```

```text

-d

```

Creates a directory instead of copying a file.

```text

-m 0755

```

Sets the directory permissions.

This creates:

```text

/var/lib/ics0021-permissions/files

```

when the RPM is installed.

---

## Post-install script

```spec

%post

```

Contains commands run after the package is installed.

```spec

%systemd_post ics0021-permissions.timer

```

Applies systemd preset handling for the timer.

The preset file says:

```text

enable ics0021-permissions.timer

```

The additional block attempts to start the timer after a new installation:

```spec

if [ "$1" -eq 1 ]; then

    systemctl start ics0021-permissions.timer >/dev/null 2>&1 || :

fi

```

In a `%post` scriptlet:

```text

$1 = 1

```

normally indicates a new installation.

```text

>/dev/null 2>&1

```

Hides normal and error output.

```text

|| :

```

Prevents installation from failing if systemd is not running inside a build or test container.

---

## Pre-uninstall script

```spec

%preun

%systemd_preun ics0021-permissions.timer

```

This performs appropriate systemd handling before package removal.

---

## Post-uninstall script

```spec

%postun

%systemd_postun_with_restart ics0021-permissions.timer

```

This performs systemd cleanup or restart handling after uninstalling or upgrading the package.

---

## Configuration metadata

```spec

%config(noreplace) %attr(0644,root,root) %{_sysconfdir}/ics0021-permissions.conf

```

```text

%config

```

Marks the file as configuration.

```text

noreplace

```

Tells RPM not to overwrite an administrator-modified configuration file during a normal upgrade.

A newer package version may instead create an `.rpmnew` file.

```text

%attr(0644,root,root)

```

Declares:

```text

Mode: 0644

Owner: root

Group: root

```

---

## File list

```spec

%files

```

Lists files and directories owned by the package.

If you install a file into the build root but do not account for it under `%files`, the build can fail with an unpackaged-files error.

---

# Part 10: Confirm that all source files exist

## Step 13: List the source files

Run:

```bash

ls -l ~/rpmbuild/SOURCES

```

You should see:

```text

ics0021-permissions.conf

ics0021-permissions.preset

ics0021-permissions.service

ics0021-permissions.sh

ics0021-permissions.timer

```

Check the spec:

```bash

ls -l ~/rpmbuild/SPECS/ics0021-permissions.spec

```

---

# Part 11: Validate the script before building

## Step 14: Create a local test area

Run:

```bash

mkdir -p ~/week11-script-test/files

```

Create test files:

```bash

touch ~/week11-script-test/files/example-public.txt

touch ~/week11-script-test/files/example-private.txt

touch ~/week11-script-test/files/example-script.sh

```

## What these commands do

```text

touch

```

Creates an empty file if it does not exist.

If the file already exists, `touch` updates its timestamp.

---

## Step 15: Give the test files an incorrect starting mode

Run:

```bash

chmod 0777 ~/week11-script-test/files/*

```

## What this command does

This gives all three test files read, write, and execute permissions for everyone.

This is intentionally incorrect so you can verify that the script changes the files.

---

## Step 16: Run the script manually

Run:

```bash

~/rpmbuild/SOURCES/ics0021-permissions.sh \

    ~/rpmbuild/SOURCES/ics0021-permissions.conf \

    ~/week11-script-test/files

```

## What this command does

Argument 1 is:

```text

~/rpmbuild/SOURCES/ics0021-permissions.conf

```

Argument 2 is:

```text

~/week11-script-test/files

```

The script reads each configuration entry and runs the equivalent `chmod` operation on the matching file.

## Expected result

The script should produce no output and exit successfully.

Check the exit status immediately:

```bash

echo $?

```

Expected output:

```text

0

```

In shell commands, exit status `0` means success.

---

## Step 17: Check the resulting permissions

Run:

```bash

stat -c '%a %n' ~/week11-script-test/files/*

```

## What this command does

```text

stat

```

Displays file metadata.

```text

-c

```

Uses a custom output format.

```text

%a

```

Shows permissions in octal notation.

```text

%n

```

Shows the filename.

## Expected result

The output should contain:

```text

600 /home/YOUR_USERNAME/week11-script-test/files/example-private.txt

644 /home/YOUR_USERNAME/week11-script-test/files/example-public.txt

755 /home/YOUR_USERNAME/week11-script-test/files/example-script.sh

```

The order may differ.

---

# Part 12: Validate the systemd files before building

## Step 18: Verify the service and timer

Run:

```bash

systemd-analyze verify \

    ~/rpmbuild/SOURCES/ics0021-permissions.service \

    ~/rpmbuild/SOURCES/ics0021-permissions.timer

```

## What this command does

```text

systemd-analyze verify

```

Checks systemd unit files for syntax and structural problems.

The backslashes allow one command to continue across several lines.

## Expected result

No output normally means no errors were found.

Warnings relating to the command not yet existing at its final installed path may appear before the RPM is installed. Carefully read any output rather than assuming every message is fatal.

---

# Part 13: Build the RPM

## Step 19: Build the binary and source RPM

Run:

```bash

rpmbuild -ba ~/rpmbuild/SPECS/ics0021-permissions.spec

```

## What this command does

```text

rpmbuild

```

Builds RPM packages.

```text

-ba

```

Means build all.

It creates:

- A binary RPM.

- A source RPM.

```text

~/rpmbuild/SPECS/ics0021-permissions.spec

```

Is the spec file containing the package instructions.

## Expected result

Near the end, you should see lines beginning with:

```text

Wrote:

```

One path should be similar to:

```text

/home/YOUR_USERNAME/rpmbuild/RPMS/noarch/ics0021-permissions-1.0-1.el9.noarch.rpm

```

---

## Step 20: Find the binary RPM

Run:

```bash

find ~/rpmbuild/RPMS -type f -name '*.noarch.rpm' -print

```

## What this command does

```text

find ~/rpmbuild/RPMS

```

Searches the binary RPM output directory.

```text

-type f

```

Shows regular files.

```text

-name '*.noarch.rpm'

```

Selects files ending in `.noarch.rpm`.

```text

-print

```

Prints matching paths.

You should see one RPM for this package.

---

# Part 14: Inspect the built RPM

## Step 21: Store the RPM path in a variable

Run:

```bash

RPM_FILE=$(find ~/rpmbuild/RPMS/noarch -maxdepth 1 -type f -name 'ics0021-permissions-*.noarch.rpm' | sort | tail -n 1)

```

Check it:

```bash

echo "$RPM_FILE"

```

## What the command does

```text

$(...)

```

Runs commands and stores their output.

```text

find

```

Locates matching RPM files.

```text

sort

```

Sorts the results.

```text

tail -n 1

```

Selects the final result.

```text

RPM_FILE=...

```

Stores the path in a shell variable.

---

## Step 22: Verify that the package architecture is `noarch`

Run:

```bash

rpm -qp --qf 'Name: %{NAME}\nVersion: %{VERSION}\nRelease: %{RELEASE}\nArchitecture: %{ARCH}\n' "$RPM_FILE"

```

## What this command does

```text

rpm

```

Runs the RPM package-management tool.

```text

-q

```

Queries package information.

```text

-p

```

Queries a package file rather than an installed package.

```text

--qf

```

Specifies a custom query format.

## Expected output

The architecture must be:

```text

Architecture: noarch

```

---

## Step 23: List the files inside the RPM

Run:

```bash

rpm -qpl "$RPM_FILE"

```

## What this command does

```text

-q

```

Queries RPM information.

```text

-p

```

Queries the package file.

```text

-l

```

Lists files in the package.

## Required paths

Confirm that the output includes:

```text

/usr/libexec/ics0021-permissions.sh

/etc/ics0021-permissions.conf

/usr/lib/systemd/system/ics0021-permissions.service

/usr/lib/systemd/system/ics0021-permissions.timer

```

It should also include the preset and target directories.

---

## Step 24: Check package file permissions and ownership

Run:

```bash

rpm -qplv "$RPM_FILE"

```

## What this command does

```text

-v

```

Produces a detailed file listing, including permissions and ownership.

Look for:

```text

-rwxr-xr-x

```

for:

```text

/usr/libexec/ics0021-permissions.sh

```

Look for:

```text

-rw-r--r--

```

for:

```text

/etc/ics0021-permissions.conf

/usr/lib/systemd/system/ics0021-permissions.service

/usr/lib/systemd/system/ics0021-permissions.timer

```

---

## Step 25: Check configuration-file metadata

Run:

```bash

rpm -qp --configfiles "$RPM_FILE"

```

## What this command does

This lists files marked as configuration files in RPM metadata.

## Expected output

```text

/etc/ics0021-permissions.conf

```

If the configuration file does not appear, the `%config(noreplace)` declaration is missing or incorrect.

---

## Step 26: Check runtime dependencies

Run:

```bash

rpm -qpR "$RPM_FILE"

```

## What this command does

```text

-R

```

Lists the package's runtime requirements.

Look for requirements involving:

```text

bash

coreutils

systemd

```

Additional automatically generated requirements are normal.

---

## Step 27: Inspect package installation scriptlets

Run:

```bash

rpm -qp --scripts "$RPM_FILE"

```

## What this command does

This displays the package's:

- Post-install script.

- Pre-uninstall script.

- Post-uninstall script.

Confirm that systemd-related scriptlets appear.

---

## Step 28: Run rpmlint

Run:

```bash

rpmlint ~/rpmbuild/SPECS/ics0021-permissions.spec "$RPM_FILE"

```

## What this command does

Checks the spec and binary RPM for common packaging problems.

Read every error.

Warnings should also be reviewed, although a warning is not automatically a build failure.

Do not ignore errors concerning:

- Missing dependencies.

- Invalid permissions.

- Incorrect unit files.

- Missing configuration metadata.

- Script problems.

---

# Part 15: Optional local installation test

The assignment does not require the RPM to remain installed on your VM.

However, testing it before submission can reveal packaging mistakes.

## Step 29: Install the RPM locally

Run:

```bash

sudo dnf install -y "$RPM_FILE"

```

## What this command does

This installs the RPM and resolves its declared dependencies.

Using `dnf` is preferable to forcing installation with `rpm` because `dnf` handles dependencies.

---

## Step 30: Verify the installed files

Run:

```bash

rpm -ql ics0021-permissions

```

Check permissions:

```bash

stat -c '%a %U %G %n' \

    /usr/libexec/ics0021-permissions.sh \

    /etc/ics0021-permissions.conf \

    /usr/lib/systemd/system/ics0021-permissions.service \

    /usr/lib/systemd/system/ics0021-permissions.timer

```

## Expected modes

```text

755 root root /usr/libexec/ics0021-permissions.sh

644 root root /etc/ics0021-permissions.conf

644 root root /usr/lib/systemd/system/ics0021-permissions.service

644 root root /usr/lib/systemd/system/ics0021-permissions.timer

```

---

## Step 31: Verify the installed unit files

Run:

```bash

sudo systemd-analyze verify \

    /usr/lib/systemd/system/ics0021-permissions.service \

    /usr/lib/systemd/system/ics0021-permissions.timer

```

No output normally means no validation errors.

---

## Step 32: Check whether the timer is enabled

Run:

```bash

systemctl is-enabled ics0021-permissions.timer

```

Expected output:

```text

enabled

```

Check whether it is active:

```bash

systemctl is-active ics0021-permissions.timer

```

Expected output:

```text

active

```

If it is enabled but not running, start it:

```bash

sudo systemctl start ics0021-permissions.timer

```

---

## Step 33: Display timer information

Run:

```bash

systemctl status ics0021-permissions.timer --no-pager

```

List timers:

```bash

systemctl list-timers ics0021-permissions.timer --all

```

## What these commands do

The status command shows whether the timer is loaded, active, and waiting.

The list command shows:

- Last activation.

- Next activation.

- Which service it triggers.

---

## Step 34: Prepare installed test files

Because the example configuration refers to three files, create them:

```bash

sudo touch /var/lib/ics0021-permissions/files/example-public.txt

sudo touch /var/lib/ics0021-permissions/files/example-private.txt

sudo touch /var/lib/ics0021-permissions/files/example-script.sh

```

Give them incorrect permissions:

```bash

sudo chmod 0777 /var/lib/ics0021-permissions/files/*

```

---

## Step 35: Test the service directly

Run:

```bash

sudo systemctl start ics0021-permissions.service

```

Check whether it succeeded:

```bash

systemctl status ics0021-permissions.service --no-pager

```

For a successful oneshot service, the status can show:

```text

inactive (dead)

```

This does not necessarily mean failure.

Because `Type=oneshot` performs its task and exits, a successful service can become inactive after completion.

The important result is:

```text

Result: success

```

or a successful exit status.

Check the exact result:

```bash

systemctl show ics0021-permissions.service -p Result -p ExecMainStatus

```

Expected output:

```text

Result=success

ExecMainStatus=0

```

---

## Step 36: Check the test file permissions

Run:

```bash

stat -c '%a %n' /var/lib/ics0021-permissions/files/*

```

Expected modes:

```text

600 /var/lib/ics0021-permissions/files/example-private.txt

644 /var/lib/ics0021-permissions/files/example-public.txt

755 /var/lib/ics0021-permissions/files/example-script.sh

```

---

## Step 37: Test the timer

Set all target files to the wrong permission again:

```bash

sudo chmod 0777 /var/lib/ics0021-permissions/files/*

```

Make sure the timer is running:

```bash

sudo systemctl enable --now ics0021-permissions.timer

```

Wait up to approximately 95 seconds, then run:

```bash

stat -c '%a %n' /var/lib/ics0021-permissions/files/*

```

The timer should have triggered the service and restored the configured permissions.

Check recent service logs:

```bash

sudo journalctl -u ics0021-permissions.service --no-pager -n 20

```

---

## Step 38: Test `%config(noreplace)`

Make a change to the installed configuration:

```bash

echo '# local administrator change' | sudo tee -a /etc/ics0021-permissions.conf

```

## What this command does

```text

echo

```

Produces the text.

```text

|

```

Sends the text to the next command.

```text

sudo tee -a

```

Appends the text to a root-owned file.

Reinstall the same RPM:

```bash

sudo dnf reinstall -y "$RPM_FILE"

```

Check the file:

```bash

tail -n 3 /etc/ics0021-permissions.conf

```

Your local change should remain because the file is marked:

```text

%config(noreplace)

```

---

# Part 16: Remove the local test installation if desired

## Step 39: Remove the package

Run:

```bash

sudo dnf remove -y ics0021-permissions

```

## What this command does

This uninstalls the local test package.

The built RPM under `~/rpmbuild/RPMS/noarch/` remains available.

Because the configuration file was modified during testing, RPM may preserve it as a leftover configuration file. This does not affect the RPM you submit.

---

# Part 17: Prepare the submission

## Step 40: Remove old RPM files from the submission directory

Run:

```bash

rm -f ~/ics0021/11/*.rpm

```

## What this command does

```text

rm

```

Removes files.

```text

-f

```

Does not ask for confirmation and does not report an error if no matching file exists.

```text

~/ics0021/11/*.rpm

```

Matches RPM files in the submission directory.

This does not remove RPMs from `~/rpmbuild/`.

---

## Step 41: Copy only the final noarch RPM

Run:

```bash

cp "$RPM_FILE" ~/ics0021/11/

```

## What this command does

Copies the finished binary RPM into the submission directory.

---

## Step 42: Verify that exactly one RPM exists

Run:

```bash

find ~/ics0021/11 -maxdepth 1 -type f -name '*.rpm' -printf '%f\n'

```

You should see exactly one filename ending in:

```text

.noarch.rpm

```

Count the RPM files:

```bash

find ~/ics0021/11 -maxdepth 1 -type f -name '*.rpm' | wc -l

```

## Expected output

```text

1

```

```text

wc -l

```

Counts output lines.

Each matching RPM produces one line, so the result must be one.

---

## Step 43: Verify that the submitted package is noarch

Run:

```bash

rpm -qp --qf '%{NAME} %{VERSION}-%{RELEASE} %{ARCH}\n' ~/ics0021/11/*.noarch.rpm

```

Expected architecture:

```text

noarch

```

---

## Step 44: Perform the final package checks

Run:

```bash

rpm -qpl ~/ics0021/11/*.noarch.rpm

```

Confirm the required paths.

Run:

```bash

rpm -qp --configfiles ~/ics0021/11/*.noarch.rpm

```

Expected:

```text

/etc/ics0021-permissions.conf

```

Run:

```bash

rpm -qpR ~/ics0021/11/*.noarch.rpm

```

Confirm that runtime requirements exist.

Run:

```bash

rpm -qp --scripts ~/ics0021/11/*.noarch.rpm

```

Confirm that the systemd scriptlets exist.

---

# Final grading checklist

## Point 1: Installable noarch RPM

Check:

```bash

rpm -qp --qf '%{ARCH}\n' ~/ics0021/11/*.noarch.rpm

```

Required result:

```text

noarch

```

There must be exactly one RPM:

```bash

find ~/ics0021/11 -maxdepth 1 -type f -name '*.rpm' | wc -l

```

Required result:

```text

1

```

---

## Point 2: Required files and configuration metadata

List files:

```bash

rpm -qpl ~/ics0021/11/*.noarch.rpm

```

Required:

```text

/usr/libexec/ics0021-permissions.sh

/etc/ics0021-permissions.conf

/usr/lib/systemd/system/ics0021-permissions.service

/usr/lib/systemd/system/ics0021-permissions.timer

```

Check configuration metadata:

```bash

rpm -qp --configfiles ~/ics0021/11/*.noarch.rpm

```

Required:

```text

/etc/ics0021-permissions.conf

```

Check modes:

```bash

rpm -qplv ~/ics0021/11/*.noarch.rpm

```

Required modes:

```text

Script: 0755

Configuration: 0644

Service: 0644

Timer: 0644

```

---

## Point 3: Correct permissions within 95 seconds

The timer runs the service every minute.

The service reads:

```text

/etc/ics0021-permissions.conf

```

and applies modes to files under:

```text

/var/lib/ics0021-permissions/files

```

The timer contains:

```ini

OnBootSec=1min

OnUnitActiveSec=1min

AccuracySec=1s

```

---

## Point 4: Successful service execution through the timer

The service contains the exact required command:

```ini

ExecStart=/usr/libexec/ics0021-permissions.sh /etc/ics0021-permissions.conf /var/lib/ics0021-permissions/files

```

The timer identifies the service:

```ini

Unit=ics0021-permissions.service

```

The script exits successfully when the configuration and target files are valid.

---

## Point 5: Timer validates, enables, and starts

Validate:

```bash

systemd-analyze verify \

    /usr/lib/systemd/system/ics0021-permissions.service \

    /usr/lib/systemd/system/ics0021-permissions.timer

```

Check enabled:

```bash

systemctl is-enabled ics0021-permissions.timer

```

Check active:

```bash

systemctl is-active ics0021-permissions.timer

```

The timer contains:

```ini

[Install]

WantedBy=timers.target

```

The RPM contains:

```spec

%systemd_post ics0021-permissions.timer

```

and a preset requesting that the timer be enabled.

---

# Feedback after grading

Check the main feedback path:

```bash

cat ~/ics0021/11/feedback.txt

```

If that file does not exist, check:

```bash

cat ~/week11-feedback.txt

```

---

# Short command summary

## Install tools

```bash

sudo dnf install -y rpm-build rpmdevtools rpmlint systemd-rpm-macros

```

## Create the RPM tree

```bash

rpmdev-setuptree

```

## Check the script syntax

```bash

bash -n ~/rpmbuild/SOURCES/ics0021-permissions.sh

```

## Verify the unit files

```bash

systemd-analyze verify \

    ~/rpmbuild/SOURCES/ics0021-permissions.service \

    ~/rpmbuild/SOURCES/ics0021-permissions.timer

```

## Build

```bash

rpmbuild -ba ~/rpmbuild/SPECS/ics0021-permissions.spec

```

## Find the RPM

```bash

find ~/rpmbuild/RPMS -type f -name '*.noarch.rpm' -print

```

## Inspect files

```bash

rpm -qpl "$RPM_FILE"

```

## Inspect detailed permissions

```bash

rpm -qplv "$RPM_FILE"

```

## Inspect configuration metadata

```bash

rpm -qp --configfiles "$RPM_FILE"

```

## Inspect dependencies

```bash

rpm -qpR "$RPM_FILE"

```

## Inspect scriptlets

```bash

rpm -qp --scripts "$RPM_FILE"

```

## Copy for submission

```bash

rm -f ~/ics0021/11/*.rpm

cp "$RPM_FILE" ~/ics0021/11/

```

## Confirm exactly one RPM

```bash

find ~/ics0021/11 -maxdepth 1 -type f -name '*.rpm' | wc -l

```

Required output:

```text

1

```