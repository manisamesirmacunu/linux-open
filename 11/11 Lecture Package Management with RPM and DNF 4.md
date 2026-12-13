## What this week's instructions want you to understand

This week's material teaches you how software is packaged and managed on Rocky Linux 9.

You need to understand:

1. What a software package contains.

2. The difference between package formats and package managers.

3. How to read an RPM filename.

4. How to inspect an RPM file before installing it.

5. How to query packages that are already installed.

6. How RPM checks dependencies.

7. Why DNF is normally preferred for installing and removing packages.

8. What package repositories are.

9. How to list, add, enable, and temporarily use repositories.

10. How to install EPEL on Rocky Linux 9.

11. How to install, upgrade, remove, and reinstall packages with DNF.

12. How DNF module streams and profiles work.

13. How to switch between module streams.

14. How to lock a package to a version.

15. How to inspect and undo DNF transactions.

16. How to install package groups.

17. How to diagnose package problems before reinstalling software.

These notes focus on:

```text

Rocky Linux 9

RPM

DNF 4

```

Commands that only inspect package information normally do not require `sudo`.

Commands that change installed packages, repositories, keys, or the system package database normally require `sudo`.

---

# 1. Package Formats and Package Managers

## RPM

RPM originally means Red Hat Package Manager.

RPM packages are used by distributions such as:

- Red Hat Enterprise Linux

- Rocky Linux

- AlmaLinux

- Fedora

- CentOS Stream

- SUSE-based distributions, although SUSE normally uses Zypper as its higher-level manager

An RPM package normally has a filename ending in:

```text

.rpm

```

The low-level command used to inspect and manage RPM packages is:

```bash

rpm

```

---

## DEB

DEB is the Debian package format.

It is used by distributions such as:

- Debian

- Ubuntu

- Kali Linux

The higher-level package manager commonly used with DEB packages is:

```bash

apt

```

---

## APK

APK means Alpine Package Keeper.

It is used by Alpine Linux.

Alpine is a lightweight Linux distribution commonly used for containers.

The package-management command is:

```bash

apk

```

---

## Pacman

Pacman is the package manager used by Arch Linux and some Arch-based distributions.

The command is:

```bash

pacman

```

---

## DNF

DNF means Dandified YUM.

It is a higher-level package manager used on Rocky Linux 9 and other RPM-based distributions.

DNF can:

- Search repositories.

- Download RPM packages.

- Resolve dependencies.

- Install packages.

- Remove packages.

- Upgrade packages.

- Reinstall packages.

- Keep transaction history.

- Work with module streams.

- Use plugins such as versionlock.

The command is:

```bash

dnf

```

This course uses DNF 4 on Rocky Linux 9.

DNF 5 has some different plugin and configuration interfaces, so do not assume that DNF 5 instructions apply directly to the course VM.

---

## Alternative application packaging formats

### Flatpak

Flatpak is mainly used for desktop applications.

Flatpak applications are normally separated from the base system more than traditional RPM packages.

### Snap

Snap can be used for desktop and server applications.

It uses a more isolated or container-like packaging approach.

### AppImage

AppImage is designed to provide portable desktop applications.

An AppImage is often downloaded as one executable file and run without a traditional system-wide package installation.

---

# 2. What is inside a package?

A package may contain the following categories of information.

## Software files

Program files are commonly installed under:

```text

/usr

```

Examples include:

```text

/usr/bin

/usr/sbin

/usr/lib

/usr/lib64

/usr/libexec

```

These files are generally managed by the package manager and may be replaced during an update.

---

## Configuration files

System configuration files are commonly stored under:

```text

/etc

```

Configuration files may be modified by administrators.

RPM packages can mark files as configuration files so that upgrades treat them differently from ordinary program files.

A package may use metadata such as:

```text

%config(noreplace)

```

to avoid overwriting a locally modified configuration file during an upgrade.

---

## Documentation

Package documentation is commonly installed under:

```text

/usr/share/doc

```

Manual pages are commonly stored under:

```text

/usr/share/man

```

---

## Package metadata

Package metadata can include:

- Package name.

- Version.

- Release.

- Architecture.

- Summary.

- Description.

- License.

- Vendor.

- Build date.

- Dependencies.

- Package group.

- Source RPM.

- Installation date.

---

## Signatures and checksums

Signatures help confirm who signed a package.

Checksums or digests help detect whether package data has changed or become corrupted.

---

## Scriptlets

RPM packages can contain scripts that run during package operations.

Examples include:

- Before installation.

- After installation.

- Before removal.

- After removal.

- During upgrades.

These are often called RPM scriptlets.

Because package scriptlets can make system-wide changes, installing packages normally requires administrative privileges.

---

# 3. Why package installation normally requires root

Traditional RPM packages install files into system directories such as:

```text

/usr

/etc

/var

```

Ordinary users normally cannot write to those directories.

Package installation also changes the system RPM database.

Therefore, the normal minimum privilege required to install system packages is root access, commonly obtained through:

```bash

sudo

```

Some package systems support per-user installations because they place files inside the user's home directory rather than system directories.

Examples may include user-scoped Flatpak installations or language-specific package managers configured for a user's home directory.

---

# 4. Understanding an RPM filename

Example:

```text

httpd-2.4.57-1.el8.x86_64.rpm

```

This can be divided into the following parts:

```text

httpd

```

Package name.

```text

2.4.57

```

Software version.

```text

1

```

Package release.

```text

el8

```

Distribution tag indicating Enterprise Linux 8 packaging.

```text

x86_64

```

Target processor architecture.

```text

rpm

```

Package-file format.

## Important compatibility warning

A package marked:

```text

el8

```

was built for Enterprise Linux 8.

The course VM uses Rocky Linux 9, so when installing packages manually, you should normally use packages built for:

```text

el9

```

Do not attempt to install the example EL8 package merely because it appears in the notes.

---

# 5. Querying an RPM file before installation

When querying a downloaded RPM file, include:

```text

-p

```

The `-p` option tells RPM that the argument is a package file rather than the name of an installed package.

Assume that the RPM file is in your current directory.

Check your current directory with:

```bash

pwd

```

List its files with:

```bash

ls -l

```

---

## Command: List files contained in an RPM file

```bash

rpm -qpl httpd-2.4.57-1.el8.x86_64.rpm

```

## What the command is for

This lists the files and directories that the RPM would install.

It does not install the package.

## Breaking down the options

```text

-q

```

Query package information.

```text

-p

```

Query an RPM package file rather than the installed RPM database.

```text

-l

```

List the package's files.

## When to use it

Use it before installation to inspect where the package will place files.

---

## Command: Show detailed file information

```bash

rpm -qplv httpd-2.4.57-1.el8.x86_64.rpm

```

## What the command is for

This lists package contents with additional details such as:

- Permissions.

- Owner.

- Group.

- Size.

- Timestamp.

- Path.

## Additional option

```text

-v

```

Requests verbose output.

---

## Command: Display RPM scriptlets

```bash

rpm -qp --scripts httpd-2.4.57-1.el8.x86_64.rpm

```

## What the command is for

This displays scripts that the package may run during installation, upgrade, or removal.

## Breaking down the command

```text

-q

```

Query.

```text

-p

```

Query a package file.

```text

--scripts

```

Display package scriptlets.

## Why this is useful

A package can do more than copy files.

Its scriptlets may:

- Create users.

- Reload systemd.

- Start or stop services.

- Update caches.

- Modify system state.

---

## Command: Display RPM file metadata

Use:

```bash

rpm -qip httpd-2.4.57-1.el8.x86_64.rpm

```

## What the command is for

This displays metadata from an RPM file.

The output may include:

- Name.

- Version.

- Release.

- Architecture.

- Installation size.

- License.

- Signature information.

- Source RPM.

- Build date.

- Summary.

- Description.

## Breaking down the options

```text

-q

```

Query.

```text

-i

```

Display package information.

```text

-p

```

Read from a package file.

## Important correction

This command:

```bash

rpm -qi httpd

```

queries an installed package named `httpd`.

This command:

```bash

rpm -qip ./httpd-file.rpm

```

queries an RPM file.

Do not use a filename with `rpm -qi` unless you also include `-p`.

---

## Command: Check an RPM's signature and digests

```bash

rpm -K httpd-2.4.57-1.el8.x86_64.rpm

```

A more verbose form is:

```bash

rpm -Kv httpd-2.4.57-1.el8.x86_64.rpm

```

## What the command is for

This checks the RPM package's signature and digest information.

## Breaking down the command

```text

-K

```

Checks package signatures and digests.

```text

-v

```

Requests more detailed output.

## Possible result

A successful check may contain:

```text

digests signatures OK

```

The exact output depends on the package, RPM version, and available signing keys.

If the signing key is not imported, RPM may report that a key is missing even when the package has an attached signature.

---

# 6. Querying installed packages with RPM

The following commands query the installed RPM database.

They normally do not require `sudo`.

---

## Command: List all installed packages

```bash

rpm -qa

```

## What the command is for

This lists every package recorded as installed in the RPM database.

## Breaking down the options

```text

-q

```

Query.

```text

-a

```

All installed packages.

The output can be very long.

---

## Sort all installed packages

```bash

rpm -qa | sort

```

## What the command does

```text

rpm -qa

```

Produces the installed-package list.

```text

|

```

Sends the list to another command.

```text

sort

```

Sorts it alphabetically.

---

## Search the installed-package list

```bash

rpm -qa | grep httpd

```

## What the command does

```text

grep httpd

```

Displays lines containing `httpd`.

This is useful when you do not know the package's exact full name.

---

## Command: Find which installed package owns a file

```bash

rpm -qf /usr/bin/bash

```

## What the command is for

This identifies the installed package that owns `/usr/bin/bash`.

## Breaking down the options

```text

-q

```

Query.

```text

-f

```

Query the package that owns a file.

## Example output

The exact version can differ, but the result should identify the Bash package, for example:

```text

bash-5.1.8-9.el9.x86_64

```

## Important

The file must be owned by an installed RPM package.

If it was manually created, RPM may report:

```text

file /path is not owned by any package

```

---

## Command: List files installed by a package

```bash

rpm -ql httpd

```

## What the command is for

This lists files owned by an installed package named `httpd`.

## Breaking down the options

```text

-q

```

Query an installed package.

```text

-l

```

List its files.

## Important

This command works only if `httpd` is installed.

Check first:

```bash

rpm -q httpd

```

---

## Command: Display the installed package version

```bash

rpm -q httpd

```

## What the command is for

This checks whether `httpd` is installed and displays its installed package version and release.

## Possible output when installed

```text

httpd-2.4.62-7.el9_6.6.x86_64

```

The exact version depends on the enabled repositories and current updates.

## Output when not installed

```text

package httpd is not installed

```

---

## Command: Display metadata for an installed package

```bash

rpm -qi httpd

```

## What the command is for

This displays metadata for the installed `httpd` package.

Unlike `rpm -qip`, this does not query an RPM file.

---

## Command: Display installed-package scriptlets

```bash

rpm -q --scripts httpd

```

## What the command is for

This shows scriptlets recorded for the installed package.

---

## Command: List configuration files owned by an installed package

```bash

rpm -qc httpd

```

## What the command is for

This lists files marked as configuration files in the package metadata.

## Breaking down the option

```text

-c

```

Lists configuration files.

---

# 7. Installing and removing with RPM

RPM checks dependency requirements, but it does not normally download missing dependencies from repositories.

DNF is generally preferred for installation because it resolves and downloads dependencies.

---

## Command: Install a local RPM directly

General form:

```bash

sudo rpm -i PACKAGE_FILE.rpm

```

Example from the notes:

```bash

sudo rpm -i httpd-2.4.57-1.el9.x86_64.rpm

```

## What the command is for

This attempts to install the local RPM file.

## Breaking down the command

```text

sudo

```

Runs with administrative privileges.

```text

rpm

```

Uses the low-level RPM program.

```text

-i

```

Installs the package.

## Important limitation

If required dependencies are missing, RPM reports them and refuses the installation.

It does not automatically download those dependencies.

---

## More detailed direct installation

```bash

sudo rpm -ivh PACKAGE_FILE.rpm

```

## Additional options

```text

-v

```

Verbose output.

```text

-h

```

Displays progress marks.

## Recommended alternative

Instead of directly using `rpm -i`, install a local RPM with DNF:

```bash

sudo dnf install ./PACKAGE_FILE.rpm

```

The `./` makes it clear that the argument is a local file.

DNF can resolve dependencies from configured repositories.

---

## Command: Remove an installed package directly with RPM

```bash

sudo rpm -e httpd

```

## What the command is for

This attempts to remove the installed package named `httpd`.

## Breaking down the option

```text

-e

```

Erases an installed package.

## Important limitation

RPM refuses the operation if removing the package would leave installed packages with broken dependency requirements.

DNF is generally preferable:

```bash

sudo dnf remove httpd

```

DNF calculates the complete removal transaction.

---

# 8. Extracting an RPM without installing it

An RPM can be converted into a CPIO archive and extracted.

Create a temporary directory:

```bash

mkdir -p ~/rpm-extract

```

Move into it:

```bash

cd ~/rpm-extract

```

Extract an RPM:

```bash

rpm2cpio /path/to/PACKAGE_FILE.rpm | cpio -idmv

```

## What the command does

```text

rpm2cpio

```

Converts the RPM payload into CPIO archive data.

```text

|

```

Sends the archive to `cpio`.

```text

cpio

```

Reads or writes a CPIO archive.

```text

-i

```

Extracts files.

```text

-d

```

Creates required directories.

```text

-m

```

Preserves modification times.

```text

-v

```

Displays extracted filenames.

## Important

This does not install or register the package.

It only extracts package contents into the current directory.

---

# 9. Package repositories

## What is a repository?

A repository is a collection of packages and associated metadata.

It may be:

- A remote web server.

- A local directory.

- A network-accessible location.

- Installation media.

A repository normally contains package metadata under a directory named:

```text

repodata

```

DNF uses repository metadata to determine:

- Available packages.

- Available versions.

- Dependencies.

- Package groups.

- Module streams.

- Package locations.

- Integrity information.

---

# 10. Repository configuration files

Repository definitions are normally stored under:

```text

/etc/yum.repos.d/

```

Repository files usually end in:

```text

.repo

```

---

## Command: List repository configuration files

```bash

ls -l /etc/yum.repos.d/

```

## What the command is for

This lists repository configuration files stored on the system.

## Breaking down the command

```text

ls

```

Lists directory contents.

```text

-l

```

Uses a detailed listing.

---

## Command: Read a repository file

First list the available files:

```bash

ls /etc/yum.repos.d/

```

Then inspect one:

```bash

cat /etc/yum.repos.d/ROCKY_REPOSITORY_FILE.repo

```

Replace the placeholder with an actual filename.

## What a repository section may contain

Example structure:

```ini

[repository-id]

name=Readable repository name

baseurl=https://example.invalid/repository/

enabled=1

gpgcheck=1

gpgkey=file:///etc/pki/rpm-gpg/REPOSITORY-KEY

```

### Meaning of common settings

```text

[repository-id]

```

Unique repository identifier used by DNF commands.

```text

name

```

Human-readable repository name.

```text

baseurl

```

Location containing repository data.

```text

enabled=1

```

Repository is enabled.

```text

enabled=0

```

Repository is disabled.

```text

gpgcheck=1

```

Package signature checking is enabled.

```text

gpgkey

```

Location of the repository's signing key.

---

# 11. Listing repositories

## Command: List enabled repositories

```bash

dnf repolist

```

## What the command is for

This displays repositories currently enabled for normal DNF operations.

The output generally includes:

- Repository ID.

- Repository name.

---

## Command: List enabled and disabled repositories

```bash

dnf repolist --all

```

## What the command is for

This displays all known repositories and their enabled or disabled status.

## Breaking down the option

```text

--all

```

Includes disabled repositories.

---

## Command: Display detailed repository information

```bash

dnf repoinfo

```

## What the command is for

This displays more detailed information about repositories.

For one repository:

```bash

dnf repoinfo appstream

```

Replace `appstream` with an actual repository ID shown by:

```bash

dnf repolist --all

```

---

# 12. Importing an RPM signing key

## Command from the notes

```bash

sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-rockyofficial

```

## What the command is for

This imports the specified public key into RPM's key database.

The key can then be used when verifying packages signed by the corresponding private key.

## Breaking down the command

```text

rpm --import

```

Imports a key into RPM's database.

```text

/etc/pki/rpm-gpg/RPM-GPG-KEY-rockyofficial

```

Is the local path of the key file.

## Verify the path before importing

```bash

ls -l /etc/pki/rpm-gpg/

```

Check whether the exact key filename exists.

Do not invent or download a key from an untrusted source.

---

## List imported RPM public keys

```bash

rpm -qa 'gpg-pubkey*'

```

## What the command d*es

This queries installed RPM key*entries whose names begin with:

`*`text

gpg-pubkey

```

---

# 13. A*ding a repository with config-mana*er

## Install the required plugin*

```bash

sudo dnf install dnf-plug*ns-core

```

## What the command i* for

This installs DNF plugins, i*cluding `config-manager` on Rocky *inux 9.

---

## General form for *dding a repository

```bash

sudo d*f config-manager --add-repo REPOSI*ORY_URL

```

## What the command i* for

This creates repository conf*guration based on the provided rep*sitory URL.

## Important warning *bout the course example

The suppl*ed example uses a Rocky Linux 8 Ba*eOS URL:

```text

https://dl.rockylinux.org/pub/rocky/8/BaseOS/x86_64/os/

```

Do not add that Rocky 8 repository to a Rocky Linux 9 VM.

Mixing repositories from different major distribution releases can cause dependency conflicts or an unusable system.

Use the built-in Rocky Linux 9 repositories unless the teacher explicitly provides a safe Rocky Linux 9 repository for the exercise.

---

# 14. EPEL and CRB

## What is EPEL?

EPEL means Extra Packages for Enterprise Linux.

It contains additional packages that are not included in the standard Enterprise Linux repositories.

On Rocky Linux 9, some EPEL packages may require packages from CRB.

CRB means CodeReady Builder.

---

## Step 1: Install the DNF plugins and EPEL repository configuration

```bash

sudo dnf install dnf-plugins-core epel-release

```

## What the command does

```text

dnf-plugins-core

```

Provides DNF tools such as `config-manager`.

```text

epel-release

```

Installs EPEL repository configuration and signing-key information.

---

## Step 2: Enable CRB

```bash

sudo dnf config-manager --set-enabled crb

```

## What the command does

```text

config-manager

```

Manages repository configuration.

```text

--set-enabled crb

```

Persistently enables the repository whose ID is `crb`.

Verify it:

```bash

dnf repolist --all | grep -i crb

```

---

## Step 3: Enable EPEL

```bash

sudo dnf config-manager --set-enabled epel

```

## What the command does

This persistently enables the EPEL repository.

Verify it:

```bash

dnf repolist --all | grep -i epel

```

---

## Temporarily enable a repository for one command

```bash

sudo dnf --enablerepo=epel install htop

```

## What the command is for

This enables EPEL only for this DNF operation and installs `htop`.

## Breaking down the option

```text

--enablerepo=epel

```

Makes the repository available for the current command.

It does not itself persistently modify the repository's enabled setting.

If the repository was already enabled before the command, it remains enabled afterward.

---

## Temporarily disable a repository for one command

```bash

sudo dnf --disablerepo=epel install PACKAGE_NAME

```

## What the command does

This excludes EPEL for that single operation.

Replace `PACKAGE_NAME` with the package you intend to install.

---

# 15. Refreshing repository metadata

## Command: Refresh the DNF cache

```bash

sudo dnf makecache --refresh

```

## What the command is for

This downloads fresh repository metadata and rebuilds DNF's local metadata cache.

It does not upgrade installed packages.

## Breaking down the command

```text

makecache

```

Creates or updates local repository metadata caches.

```text

--refresh

```

Forces DNF to treat existing metadata as expired and request current metadata.

---

## Command: Remove cached repository data

```bash

sudo dnf clean all

```

## What the command is for

This removes cached metadata and package data managed by DNF.

Use it when troubleshooting stale or damaged cache information.

After cleaning, rebuild metadata with:

```bash

sudo dnf makecache --refresh

```

---

# 16. DNF package operations

## Search for packages

```bash

dnf search httpd

```

## What the command is for

This searches package names and summaries for `httpd`.

Use this when you do not know the exact package name.

---

## Display package information

```bash

dnf info httpd

```

## What the command is for

This displays information about installed or available `httpd` packages.

---

## List available versions

```bash

dnf list --showduplicates httpd

```

## What the command is for

This displays available matching package versions from enabled repositories.

## Breaking down the option

```text

--showduplicates

```

Shows more than only the newest package candidate.

The actual list depends on currently enabled repositories and retained repository versions.

---

## Install a package

```bash

sudo dnf install httpd

```

## What the command is for

This installs `httpd` and required dependencies from enabled repositories.

Before applying the transaction, DNF displays:

- Packages to install.

- Dependencies.

- Download size.

- Installed size.

- Repository sources.

DNF normally asks for confirmation.

Confirm with:

```text

y

```

Cancel with:

```text

n

```

---

## Install without an interactive confirmation

```bash

sudo dnf install -y httpd

```

## What the command does

```text

-y

```

Automatically answers yes.

Use it carefully because it skips the normal manual confirmation.

---

## Install a local RPM with dependency resolution

```bash

sudo dnf install ./PACKAGE_FILE.rpm

```

## What the command is for

This installs a local RPM and attempts to obtain missing dependencies from enabled repositories.

The `./` means the file is in the current directory.

---

## Upgrade installed packages

```bash

sudo dnf upgrade

```

## What the command is for

This calculates and performs available package upgrades, including necessary dependency changes.

On DNF 4:

```bash

sudo dnf update

```

is an alias for the upgrade behavior.

## Important comparison with APT

With APT:

```bash

sudo apt update

```

refreshes repository metadata.

With DNF:

```bash

sudo dnf makecache --refresh

```

refreshes repository metadata.

With DNF:

```bash

sudo dnf upgrade

```

upgrades installed packages.

---

## Check for available upgrades without installing

```bash

dnf check-update

```

## What the command is for

This checks enabled repositories for available updates.

It does not install the updates.

## Important exit-code detail

The command may use a nonzero exit status to indicate that updates are available, so do not automatically assume every nonzero status from `dnf check-update` means a failure.

---

## Remove a package

```bash

sudo dnf remove httpd

```

## What the command is for

This calculates a transaction to remove `httpd`.

DNF may also remove packages that depend on it or dependencies no longer required, depending on package relationships and configuration.

Always read the proposed transaction before confirming.

---

## Remove unused dependencies

```bash

sudo dnf autoremove

```

## What the command is for

This removes packages that DNF identifies as dependencies no longer required by installed user-requested packages.

## Important warning

Read the proposed removal list before confirming.

Do not assume every package shown is safe to remove without reviewing it.

---

## Reinstall a package

```bash

sudo dnf reinstall httpd

```

## What the command is for

This downloads and reinstalls the currently applicable `httpd` package.

This can restore package-owned program files that are missing or damaged.

## Important configuration-file behavior

A reinstall does not guarantee that an administrator-modified configuration file will be overwritten.

Configuration-file behavior depends on the metadata used by the package, including declarations such as:

```text

%config(noreplace)

```

---

# 17. Module streams

## What is a module stream?

A module can provide multiple streams representing different versions or development branches of related software.

For example, the Node.js module may offer multiple streams.

A stream selects which package content should be used.

A profile selects a collection of packages for a particular purpose.

Repository content can change, so inspect the streams available on your VM rather than assuming a specific list.

---

## Command: List all available modules

```bash

dnf module list

```

## What the command is for

This displays module streams available from enabled repositories.

The output may indicate:

- Default streams.

- Enabled streams.

- Installed streams.

- Profiles.

---

## Command: List Node.js streams

```bash

dnf module list nodejs

```

## What the command is for

This limits module output to the Node.js module.

Use this command before selecting a stream.

---

## Command: Display Node.js module information

```bash

dnf module info nodejs

```

## What the command is for

This displays detailed information about the Node.js module and its streams.

---

## Command: Display profile information for a stream

```bash

dnf module info --profile nodejs:22

```

## What the command is for

This displays profiles associated with the `nodejs:22` stream, if that stream is available.

## General syntax

```text

MODULE:STREAM

```

In this example:

```text

Module: nodejs

Stream: 22

```

---

## Common profile concepts

A Node.js stream may provide profiles such as:

```text

common

```

Runtime and package manager.

```text

minimal

```

Runtime only.

```text

development

```

Runtime, package manager, and development-related files.

```text

s2i

```

Source-to-Image-related tooling.

Always confirm the actual profile contents using:

```bash

dnf module info --profile nodejs:STREAM

```

---

## Enable a module stream

```bash

sudo dnf module enable nodejs:22

```

## What the command is for

This selects the Node.js 22 stream for future modular package operations.

## Important

Enabling a stream does not necessarily install the application.

It selects a stream.

---

## Install a profile

```bash

sudo dnf module install nodejs:22/common

```

## What the command is for

This enables the specified stream if needed and installs packages belonging to the `common` profile.

## General structure

```text

MODULE:STREAM/PROFILE

```

For this command:

```text

Module: nodejs

Stream: 22

Profile: common

```

---

## Check installed Node.js and npm versions

```bash

node --version

```

## What the command does

Displays the installed Node.js version.

```bash

npm --version

```

## What the command does

Displays the installed npm version.

If a command is not installed, the shell reports that it cannot find it.

---

## Switch to another stream

```bash

sudo dnf module switch-to nodejs:24/common

```

## What the command is for

This switches the selected Node.js module stream and synchronizes the modular packages to the target stream and profile.

The transaction may include:

- Installation.

- Upgrades.

- Downgrades.

- Replacement of modular packages.

Read the proposed transaction before confirming.

Afterward, check:

```bash

node --version

npm --version

```

## Important

Only use stream 24 if this command confirms it is available:

```bash

dnf module list nodejs

```

---

## Reset a module

```bash

sudo dnf module reset nodejs

```

## What the command is for

This resets the module's stream-selection state.

It does not necessarily remove already installed packages.

Inspect the transaction before confirming.

---

# 18. Version locks

## What is a version lock?

A version lock prevents matching packages from being upgraded away from a selected version.

This may help when:

- A newer version causes a known compatibility problem.

- An application requires an exact package version.

- Testing must remain on a consistent version.

## Risk of version locking

A locked package may miss:

- Security updates.

- Bug fixes.

- Compatibility updates.

- Dependency changes required by other packages.

Version locks should therefore be documented and reviewed.

---

## Step 1: Install the DNF 4 versionlock plugin

```bash

sudo dnf install python3-dnf-plugin-versionlock

```

## What the command is for

This installs the DNF 4 versionlock plugin.

After installation, DNF gains the:

```text

versionlock

```

subcommand.

---

## Step 2: Install the package before locking it

If `httpd` is not installed:

```bash

sudo dnf install httpd

```

Check it:

```bash

rpm -q httpd

```

---

## Step 3: Lock the installed version

```bash

sudo dnf versionlock add httpd

```

## What the command is for

This creates a version-lock entry that matches the selected `httpd` version.

## Breaking down the command

```text

versionlock

```

Uses the versionlock plugin.

```text

add

```

Creates a lock.

```text

httpd

```

The package being locked.

---

## Step 4: List current locks

```bash

dnf versionlock list

```

## What the command is for

This displays active version-lock entries.

---

## Step 5: Delete the lock

```bash

sudo dnf versionlock delete httpd

```

## What the command is for

This removes the matching `httpd` version lock.

It does not remove the `httpd` package.

---

## Clear all version locks

```bash

sudo dnf versionlock clear

```

## What the command is for

This removes all version-lock entries.

Use it carefully because it does not target only one package.

---

## DNF 4 versionlock files

The plugin configuration is normally associated with:

```text

/etc/dnf/plugins/versionlock.conf

```

Lock entries are normally stored in:

```text

/etc/dnf/plugins/versionlock.list

```

Inspect the list with:

```bash

sudo cat /etc/dnf/plugins/versionlock.list

```

Do not edit it manually unless instructed. Prefer the `dnf versionlock` commands.

---

# 19. DNF transaction history

## What is a transaction?

A transaction is a set of related package operations applied together.

A transaction can include:

- Installing a requested package.

- Installing dependencies.

- Upgrading packages.

- Removing conflicting packages.

- Removing packages and unneeded dependencies.

DNF records transaction history.

---

## Command: List transaction history

```bash

dnf history

```

## What the command is for

This displays previous DNF transactions.

The output can contain:

- Transaction ID.

- Command line.

- Date and time.

- Action.

- Number of changed packages.

- Result.

---

## Command: Show the latest transaction

```bash

dnf history info last

```

## What the command is for

This displays details about the most recent DNF transaction.

---

## Command: Show a specific transaction

```bash

dnf history info TRANSACTION_ID

```

Replace `TRANSACTION_ID` with an ID from:

```bash

dnf history

```

Example:

```bash

dnf history info 12

```

## What the command is for

This displays:

- The original command.

- Start and end time.

- Transaction result.

- Packages installed.

- Packages upgraded.

- Packages removed.

- Packages downgraded.

---

## Command: Attempt to undo a transaction

```bash

sudo dnf history undo TRANSACTION_ID

```

Example:

```bash

sudo dnf history undo 12

```

## What the command is for

This asks DNF to calculate a new transaction that reverses the selected package operations.

Examples may include:

- Removing packages previously installed.

- Reinstalling packages previously removed.

- Returning upgraded packages to earlier versions.

## Important limitation

This is not a filesystem snapshot.

Undo depends on the required package versions still being available from enabled repositories or caches.

It also does not necessarily reverse every external change made by package scripts or applications.

Always inspect the proposed undo transaction before confirming.

---

## Redo a transaction

```bash

sudo dnf history redo TRANSACTION_ID

```

## What the command is for

This attempts to repeat the selected transaction.

The required package content must still be available.

---

# 20. Package groups

## What is a package group?

A package group is a collection of packages for a particular purpose.

An example is:

```text

Development Tools

```

It can include:

- Compilers.

- Build tools.

- Debugging tools.

- Source-control utilities.

- Development libraries or supporting tools.

The exact group contents depend on repository metadata.

---

## Command: List package groups

```bash

dnf group list

```

## What the command is for

This displays available and installed package groups.

---

## Display hidden groups

```bash

dnf group list --hidden

```

## What the command is for

This includes groups that are not displayed in the normal group list.

---

## Display group information

```bash

dnf group info "Development Tools"

```

## What the command is for

This displays packages included in the group.

The quotation marks are required because the group name contains a space.

---

## Install a package group

```bash

sudo dnf group install "Development Tools"

```

## What the command is for

This installs packages included in the Development Tools group.

Review the package list before confirming.

---

## Remove a package group

```bash

sudo dnf group remove "Development Tools"

```

## What the command is for

This calculates a transaction to remove packages associated with the group.

Carefully review the proposed removals because some packages may also be useful for other purposes.

---

# 21. Diagnose before reinstalling

Reinstallation should not always be the first troubleshooting step.

First determine:

1. Whether the file belongs to a package.

2. Whether the installed files differ from RPM metadata.

3. Whether a package providing a missing command is available.

4. Whether installed dependency requirements are consistent.

---

## Command: Verify the installed Bash package

```bash

rpm -V bash

```

## What the command is for

This compares installed files from the `bash` package against metadata stored in the RPM database.

RPM may check properties such as:

- Size.

- Digest.

- Permissions.

- File type.

- Owner.

- Group.

- Modification time.

## Expected result when no differences are detected

No output.

## Important

No output means RPM did not report differences for the checked package files.

Output means one or more recorded properties differ.

---

## Verify all installed packages

```bash

sudo rpm -Va

```

## What the command is for

This verifies all installed packages.

## Warning

The output can be very long.

Many configuration files may legitimately differ because administrators or services modify them.

Do not assume every reported difference indicates corruption or malicious activity.

---

## Command: Identify the owner of Bash

```bash

rpm -qf /usr/bin/bash

```

## What the command is for

This confirms which installed package owns `/usr/bin/bash`.

This should be done before reinstalling a package based on a missing or damaged file.

---

## Command: Find a package providing a missing command

General form:

```bash

dnf provides '*/COMMAND'

```

Replace `COMMAND` with the missing executable name.

Example:

```bash

dnf provides '*/semanage'

```

## What the command is for

This searches enabled repository metadata for packages containing a path ending with the specified command.

## Why quotation marks are used

The shell might otherwise expand:

```text

*

```

before DNF receives it.

Quotation marks ensure the wildcard is passed to DNF.

---

## Search for a complete path

```bash

dnf provides /usr/bin/curl

```

## What the command is for

This asks which available or installed package provides that exact path.

---

## Command: Check installed dependencies

```bash

dnf check

```

## What the command is for

This checks the installed package database for dependency problems.

Possible issues can include:

- Missing dependencies.

- Conflicting packages.

- Duplicate installed package versions.

- Other consistency problems.

No output normally indicates that DNF did not find a problem to report.

---

## Reinstall only after diagnosis

If verification indicates that Bash package files are damaged or missing:

```bash

sudo dnf reinstall bash

```

Check again:

```bash

rpm -V bash

```

Remember that modified configuration files may not be overwritten because their behavior depends on RPM configuration metadata.

---

# 22. Useful RPM query combinations

## List an installed package's files

```bash

rpm -ql PACKAGE_NAME

```

## Show installed-package metadata

```bash

rpm -qi PACKAGE_NAME

```

## Show installed-package scripts

```bash

rpm -q --scripts PACKAGE_NAME

```

## Show installed-package configuration files

```bash

rpm -qc PACKAGE_NAME

```

## Find which installed package owns a file

```bash

rpm -qf /FULL/PATH/TO/FILE

```

## List all installed packages

```bash

rpm -qa

```

## Verify an installed package

```bash

rpm -V PACKAGE_NAME

```

## List an RPM file's contents

```bash

rpm -qpl ./PACKAGE_FILE.rpm

```

## Show RPM file metadata

```bash

rpm -qip ./PACKAGE_FILE.rpm

```

## Show RPM file scriptlets

```bash

rpm -qp --scripts ./PACKAGE_FILE.rpm

```

## Check RPM signatures and digests

```bash

rpm -K ./PACKAGE_FILE.rpm

```

---

# 23. Useful DNF commands

## Display the DNF version

```bash

dnf --version

```

Use this to confirm the installed DNF generation and version.

---

## Search for a package

```bash

dnf search PACKAGE_NAME

```

## Display package information

```bash

dnf info PACKAGE_NAME

```

## List package versions

```bash

dnf list --showduplicates PACKAGE_NAME

```

## Install a package

```bash

sudo dnf install PACKAGE_NAME

```

## Install a local RPM

```bash

sudo dnf install ./PACKAGE_FILE.rpm

```

## Upgrade installed packages

```bash

sudo dnf upgrade

```

## Remove a package

```bash

sudo dnf remove PACKAGE_NAME

```

## Reinstall a package

```bash

sudo dnf reinstall PACKAGE_NAME

```

## Remove unused dependencies

```bash

sudo dnf autoremove

```

## Refresh metadata

```bash

sudo dnf makecache --refresh

```

## List repositories

```bash

dnf repolist --all

```

## List transactions

```bash

dnf history

```

## Check dependencies

```bash

dnf check

```

---

# 24. Common mistakes

## Mistake 1: Querying an RPM file without `-p`

Incorrect:

```bash

rpm -qi package-file.rpm

```

Correct:

```bash

rpm -qip package-file.rpm

```

The `-p` option tells RPM to inspect a package file.

---

## Mistake 2: Running `rpm -ql` on a package file

This queries an installed package:

```bash

rpm -ql httpd

```

This queries an RPM file:

```bash

rpm -qpl ./httpd-package.rpm

```

---

## Mistake 3: Using an EL8 package on Rocky Linux 9

A filename containing:

```text

el8

```

indicates Enterprise Linux 8 packaging.

For Rocky Linux 9, use compatible:

```text

el9

```

packages or install packages from the VM's configured repositories.

---

## Mistake 4: Adding a Rocky 8 repository to Rocky 9

Do not run the Rocky 8 BaseOS repository example on the Rocky 9 course VM.

Mixing major-release repositories can cause package conflicts.

---

## Mistake 5: Expecting RPM to download dependencies

This does not download missing requirements:

```bash

sudo rpm -i PACKAGE_FILE.rpm

```

Use:

```bash

sudo dnf install ./PACKAGE_FILE.rpm

```

when you want dependency resolution through repositories.

---

## Mistake 6: Confusing DNF update behavior with APT

DNF metadata refresh:

```bash

sudo dnf makecache --refresh

```

DNF package upgrade:

```bash

sudo dnf upgrade

```

APT uses the word `update` differently.

---

## Mistake 7: Assuming module enable installs the application

This only selects a stream:

```bash

sudo dnf module enable nodejs:22

```

This installs a profile:

```bash

sudo dnf module install nodejs:22/common

```

---

## Mistake 8: Locking packages forever

Version locks can prevent security and compatibility updates.

List locks regularly:

```bash

dnf versionlock list

```

Remove unneeded locks:

```bash

sudo dnf versionlock delete PACKAGE_NAME

```

---

## Mistake 9: Assuming history undo is a snapshot

This command:

```bash

sudo dnf history undo TRANSACTION_ID

```

creates a reverse package transaction.

It does not restore the entire filesystem to an earlier state.

---

## Mistake 10: Reinstalling without diagnosing

First run:

```bash

rpm -V PACKAGE_NAME

rpm -qf /PATH/TO/FILE

dnf provides '*/COMMAND'

dnf check

```

Then reinstall only if the evidence supports it.

---

# 25. Suggested safe practice sequence

## Step 1: Confirm the operating system

```bash

cat /etc/rocky-release

```

This displays the Rocky Linux release information.

---

## Step 2: Confirm the DNF version

```bash

dnf --version

```

This displays DNF and supporting library versions.

---

## Step 3: List enabled repositories

```bash

dnf repolist

```

This shows which repositories DNF currently uses.

---

## Step 4: Check whether `httpd` is installed

```bash

rpm -q httpd

```

---

## Step 5: Inspect available `httpd` versions

```bash

dnf list --showduplicates httpd

```

---

## Step 6: Display package information

```bash

dnf info httpd

```

---

## Step 7: Install `httpd` if instructed

```bash

sudo dnf install httpd

```

Read the transaction and confirm it.

---

## Step 8: Query the installed package

```bash

rpm -qi httpd

```

---

## Step 9: List installed files

```bash

rpm -ql httpd

```

---

## Step 10: Find the package owning a selected file

For example:

```bash

rpm -qf /usr/sbin/httpd

```

---

## Step 11: Verify the package files

```bash

rpm -V httpd

```

No output means no differences were reported.

---

## Step 12: Review the DNF transaction

```bash

dnf history

```

Find the installation transaction ID.

Then run:

```bash

dnf history info TRANSACTION_ID

```

Replace `TRANSACTION_ID` with the actual number.

---

## Step 13: Remove the practice package if required

```bash

sudo dnf remove httpd

```

Read the proposed transaction before confirming.

---

# 26. Quick comparison

## RPM

Use RPM mainly to:

- Inspect RPM files.

- Query installed packages.

- Find file ownership.

- Verify installed files.

- Check signatures.

- Perform low-level package operations.

Examples:

```bash

rpm -q httpd

rpm -qf /usr/bin/bash

rpm -V bash

rpm -qpl ./package.rpm

rpm -K ./package.rpm

```

---

## DNF

Use DNF mainly to:

- Search repositories.

- Resolve dependencies.

- Install packages.

- Remove packages.

- Upgrade packages.

- Work with modules.

- Work with groups.

- View transaction history.

- Use plugins.

Examples:

```bash

dnf search httpd

sudo dnf install httpd

sudo dnf remove httpd

sudo dnf upgrade

dnf history

```

---

# 27. Final summary

## Query an installed package

```bash

rpm -qi PACKAGE_NAME

```

## Query an RPM file

```bash

rpm -qip ./PACKAGE_FILE.rpm

```

## List files in an RPM file

```bash

rpm -qpl ./PACKAGE_FILE.rpm

```

## List installed packages

```bash

rpm -qa

```

## Find the owner of an installed file

```bash

rpm -qf /FULL/PATH

```

## Verify installed files

```bash

rpm -V PACKAGE_NAME

```

## Install with dependencies

```bash

sudo dnf install PACKAGE_NAME

```

## Install a local RPM with dependency resolution

```bash

sudo dnf install ./PACKAGE_FILE.rpm

```

## Upgrade the system

```bash

sudo dnf upgrade

```

## Refresh repository metadata

```bash

sudo dnf makecache --refresh

```

## List repositories

```bash

dnf repolist --all

```

## List module streams

```bash

dnf module list

```

## Install a module profile

```bash

sudo dnf module install MODULE:STREAM/PROFILE

```

## Add a version lock

```bash

sudo dnf versionlock add PACKAGE_NAME

```

## List package transactions

```bash

dnf history

```

## Inspect a transaction

```bash

dnf history info TRANSACTION_ID

```

## Attempt to reverse a transaction

```bash

sudo dnf history undo TRANSACTION_ID

```

## List package groups

```bash

dnf group list

```

## Install a package group

```bash

sudo dnf group install "GROUP NAME"

```

## Diagnose a missing command

```bash

dnf provides '*/COMMAND'

```

## Check the installed dependency state

```bash

dnf check

```