- What is the "target architecture" of a package? Give two examples.

The **target architecture** tells you which CPU architecture a package was built for.

Examples:

```
x86_64
aarch64
```

Other examples:

```
i686
ppc64le
```

This matters because compiled machine code is usually architecture-specific.

For example, a package built for:

```
x86_64
```

normally cannot run on:

```
aarch64
```

without emulation.

- What does `noarch` mean, and why is it appropriate for the homework RPM?

`noarch` means: No architecture dependency.

The package contains files that work the same on any CPU architecture.

Typical examples:

- shell scripts
- Python scripts
- documentation
- configuration files

### Why appropriate for the homework RPM?

If the homework RPM only contains shell scripts or other non-compiled files, there is nothing architecture-specific inside the package.

Therefore:

```
noarch
```

is the correct target architecture.

- For what type of packages does a target architecture not matter?

Packages that contain:

- scripts
- text files
- documentation
- configuration files
- architecture-independent resources

In other words, packages that do not contain compiled machine code.

- What information and files can an RPM contain besides a main executable?

An **RPM** (short for **RPM Package Manager**, originally _Red Hat Package Manager_) is both a **software package file format** (ending in `.rpm`) and the **low-level command-line tool (`rpm`)** used to install, query, verify, and remove software on Red Hat-based Linux distributions (such as RHEL, Rocky Linux, AlmaLinux, Fedora, and CentOS).

Think of an `.rpm` file like a `.msi` or `.exe` installer on Windows—except instead of running a visual setup wizard, it contains pre-compiled program files alongside metadata telling Linux exactly where those files go and what other software they require.

An RPM can contain much more than a program binary.

Examples:

### Configuration files

```
/etc/myapp.conf
```

### Documentation

```
/usr/share/doc/
```

### Libraries

```
*.so files
```

### Systemd service files

```
myapp.service

```
### Man pages

```
/usr/share/man/
```

### Scripts

RPMs may also contain installation scripts that run during:

- install
- upgrade
- removal

### Metadata

RPM stores:

- package name
- version
- dependencies
- architecture
- description

- What does `rpm -V` compare? Does a reported difference necessarily mean corruption?

```
rpm -V package_name
```
- Checks whether any files installed by an RPM package have been **modified, corrupted, deleted, or had their permissions changed** since the package was originally installed.

Verifies installed files against RPM metadata.

It checks things such as:

- file size
- permissions
- ownership
- timestamps
- checksums

### Does a difference mean corruption?

No.

A difference simply means the file differs from what was originally installed.

Example:

An administrator edits:

```
/etc/httpd/httpd.conf
```

The file changes.

`rpm -V` reports a difference even though the file is perfectly valid.

- What can ELF `NEEDED` entries tell you, and how do they relate to RPM dependencies?

**ELF** (short for **Executable and Linkable Format**) is the standard binary file format used by Linux and most Unix-like operating systems for **executable programs, shared libraries, object files, and core dumps**.

Think of ELF as the Linux equivalent of Windows' `.exe` and `.dll` file formats—it defines the exact blueprint that tells the Linux kernel how to load a compiled program into memory and start running it.

An ELF executable contains entries such as:

```
NEEDED libc.so.6
NEEDED libssl.so.3
```

These indicate which shared libraries the program needs at runtime.

### Relation to RPM dependencies

RPM can inspect ELF files and automatically generate dependency information.

Example:

If a program needs:

```
libssl.so.3
```

RPM can create a dependency requiring a package that provides that library.

ELF `NEEDED` entries show which shared libraries a program requires. RPM uses this information to generate runtime dependencies automatically.

- What happens when `rpm -i` encounters a missing dependency? How does `dnf install ./package.rpm` differ?

### `rpm -i`

Example:

```
rpm -i package.rpm
```
- **`rpm`:** The RPM Package Manager command-line tool.
- **`-i` (`--install`):** Tells `rpm` to install the specified package file.
- **`package.rpm`:** The path to the local `.rpm` installer file on your disk.
The command **`rpm -i package.rpm`** installs a local `.rpm` software package file directly onto your Linux system using the low-level RPM package manager.

If a dependency is missing, then installation fails.

RPM reports the missing dependency and stops.

RPM does not automatically download required packages.

### `dnf install ./package.rpm`

Example:

```
dnf install ./package.rpm
```
- **`dnf`:** The high-level package manager (Dandified YUM) that handles software repositories and dependency resolution.
- **`install`:** The subcommand that installs the specified software onto your system.
- **`./package.rpm`:** The path to the local `.rpm` file sitting in your current directory.

The command **`dnf install ./package.rpm`** installs a local `.rpm` package file onto your system while automatically finding, downloading, and installing any missing dependencies from your online repositories.

DNF checks configured repositories and attempts to automatically install missing dependencies.

`rpm -i` only checks dependencies and fails if they are missing. `dnf install` can automatically resolve and install required dependencies from repositories.

- Distinguish between build dependencies, compile-time dependencies and runtime dependencies.

### Build dependencies

Needed to build the package.

Examples:

```
gcc
make
rpm-build
```

Without them, package creation may fail.

### Compile-time dependencies

Needed while compiling source code.

Examples:

```
openssl-devel
zlib-devel
```

These provide headers and development libraries.

### Runtime dependencies

Needed when the installed program is actually executed.

Example:

```
libssl.so
```

The program may compile successfully but will not run if the runtime dependency is missing.

```
Build dependency → needed to build package
Compile dependency → needed during compilation
Runtime dependency → needed when program runs
```

- What is a package repository?

A package repository is a collection of software packages and metadata that a package manager can access.

Examples:

```
BaseOS repository
AppStream repository
EPEL repository
```

The repository contains:

- RPM packages
- package metadata
- dependency information
- updates

Package managers such as:

```
dnf
```

use repositories to:

- install software
- resolve dependencies
- download updates

A package repository is a server or collection of packages and metadata used by package managers to install, update, and resolve software dependencies.

- What does a valid package signature establish? What does it not establish?

A valid package signature proves:

- The package was signed by the holder of the signing key.
- The package has not been modified since it was signed (integrity).
- The package came from the expected publisher, assuming you trust the signing key (authenticity).

### It does NOT prove:

- The software is bug-free.
- The software is secure.
- The package is the newest version.
- The package does what you expect.

A valid signature proves the package's authenticity and integrity. It does not guarantee that the software is safe, bug-free, or trustworthy.

- How do refreshing repository metadata and upgrading installed packages differ?

### Refresh metadata

```
dnf makecache
```

or

```
dnf check-update
```

Downloads updated repository information:

- Available packages
- Versions
- Dependencies

No installed packages are changed.

### Upgrade packages

```
dnf upgrade
```

Actually downloads and installs newer package versions.

Refreshing metadata updates information about available packages. Upgrading packages actually installs newer software versions.

- Can you think of a case in which you would need to enable a repository on a per-transaction basis and not permanently?

Suppose you need one package from:

```
EPEL
```

or a testing repository.

You might run:

```
dnf --enablerepo=epel install package
```

for a single transaction.

This avoids accidentally installing future packages or updates from that repository.

Suppose you need one specific monitoring tool or utility from a third-party repository that also contains newer, unverified versions of core libraries (like `openssl`, `php`, or `python`). Leaving that repository permanently enabled could cause `dnf upgrade` to overwrite stable system packages with incompatible versions. Enabling it for just one command keeps your system clean.

A repository may be enabled temporarily when only one package is needed from it and you do not want future updates to come from that repository.

- What is the difference between a module stream and a profile?

In DNF Application Streams (Modularity), a **module stream** chooses **which version** of an application you want (such as `nodejs:18` vs. `nodejs:20`), whereas a **module profile** chooses **which bundle of packages** for that version gets installed based on your use case (such as `default`, `minimal`, or `devel`).

### Module stream

A stream selects a particular version of software.

Example:

```
Node.js 18
Node.js 20
```

The stream determines which version family you want.

### Profile

A profile selects which package set within that stream is installed.

Examples:

```
minimal
development
server
```

One profile may install only runtime packages, while another installs development tools as well.

A module stream chooses a software version, while a profile chooses which packages from that version should be installed.

- What does a version lock do, and why might you need one?

A version lock prevents a package from being upgraded beyond a specific version.

Example:

```
nginx-1.24
```

stays installed even when newer versions become available.

### Why use it?

- Application compatibility requirements
- Vendor certification requirements
- Avoiding a known bug in newer releases

A version lock prevents package upgrades past a specified version. It is used when software depends on a known-working version.

- You are offline and you issue `dnf remove` on a package; will you normally be able to reinstall it?

Usually no. Once removed, DNF would normally need access to a repository to download the package again.

If you're offline and do not already have the RPM available locally, reinstalling may not be possible.

After removing the package, reinstalling it usually requires access to a repository or a local copy of the RPM. Because you have no network connection, your computer cannot reach the online software repositories over the internet, and DNF deletes downloaded installer files after installing them.

- How could you - theoretically - both uninstall a package and retain the ability to reinstall it later?

### Keep a copy of the RPM

```
dnf download package
```

before removal.

Then later:

```
dnf install package.rpm
```

### Keep a local repository

Store packages on local media:

- USB drive
- Local repository
- Network share

### Preserve DNF cache

If the RPM remains in:

```
/var/cache/dnf
```

it may still be available for reinstallation.

You could save the RPM package beforehand, maintain a local repository, or keep the package in a local cache so it remains available after removal.

- Why should an RPM normally be built as an unprivileged user?

RPMs are normally built as a **regular user, not root**, for security and reliability reasons.
### Security

The build process may execute:

- build scripts
- Makefiles
- package scripts
- downloaded source code

If something malicious or broken runs during the build, it would only have the permissions of a normal user.

If you build as root, a bad build script could:

- modify system files
- delete important data
- compromise the machine

### Correct packaging

A package should explicitly specify ownership and permissions in the RPM metadata.

Building as a normal user helps detect mistakes where the build process incorrectly relies on root privileges.

RPMs should normally be built as an unprivileged user to reduce security risks and ensure the build process does not accidentally modify the system or depend on root privileges.

- What is the difference between `BuildRequires` and `Requires`?

### `BuildRequires`

Dependencies needed to **build** the RPM.

Example:

```
BuildRequires: gcc
BuildRequires: make
BuildRequires: python3-devel
```

Without them, RPM creation may fail.

Users installing the finished package do **not** necessarily need these packages.

### `Requires`

Dependencies needed when the package is **installed or executed**.

Example:

```
Requires: python3
```

The software needs Python to run after installation.

- BuildRequires = needed to create the package
- Requires = needed to use the package

`BuildRequires` specifies packages required during package building, while `Requires` specifies packages needed by the installed package at runtime.

- Why does installing a systemd unit file not necessarily enable or start it?

Installing a unit file only places it on disk.

Example:

```
/usr/lib/systemd/system/myapp.service
```

Systemd now knows about the service, but it does not automatically mean:

"Start now" or "Start on boot", because those are separate administrative decisions.

You must explicitly run commands such as:

```
systemctl enable myapp
systemctl start myapp
```

Installing a unit file only makes the service available to systemd. Whether it should start now or automatically at boot is a separate decision.

- When do you think you would not want a service to come already enabled?

### Server preparation

You may want to:

1. Install software
2. Edit configuration files
3. Test settings
4. Only then start the service

Starting immediately could fail due to incomplete configuration.

### Security reasons

A newly installed service might:

- Open network ports
- Accept connections

before you are ready.

### Optional software

You might install software for occasional use only and not want it consuming resources all the time.

Example:

- Database
- Web server
- Development tools

that should run only when needed.

A service may be installed before it is configured, tested, or intended for use. Keeping it disabled prevents it from starting automatically before the administrator is ready.
