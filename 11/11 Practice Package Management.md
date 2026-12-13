# Package Management

## What the practice session wants from you

You must complete any two of the following three exercises to receive the attendance point:

1. Repair the damaged `figlet` installation.

2. Install the staged `qrencode` RPM and resolve its missing dependency.

3. Identify and undo the instructor's DNF transaction that installed `sl`.

The practice also teaches you how to:

- Inspect Rocky Linux repository configuration.

- Distinguish RPM from DNF installation.

- Find which package owns a file.

- Verify package-owned files against RPM metadata.

- Repair damaged package files.

- Read a failed dependency message.

- Use DNF to resolve dependencies for a local RPM.

- Inspect an RPM without installing it.

- Extract an RPM's payload without installing it.

- Compare ELF shared-library needs with RPM requirements.

- Inspect DNF transaction history.

- Undo one specific DNF transaction.

- Understand DNF's package cache.

## Important requirements

- Work on the course VM.

- Do not guess the transaction ID for the `sl` installation.

- Do not undo unrelated transactions.

- Leave the repaired and installed packages on the VM for grading.

- Do not remove `qrencode` after installing it.

- Do not remove the repaired `figlet` package.

- Complete at least two exercises.

- Completing all three is acceptable.

- Do not use `dnf history rollback` when the task asks you to undo one transaction.

- Use `dnf history undo TRANSACTION_ID` for the specific instructor transaction.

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

with the address of the course VM.

All remaining commands are run inside the course VM unless a step explicitly says otherwise.

---

# Part 2: Confirm the operating system and DNF version

## Step 2: Check the Rocky Linux version

Run:

```bash

cat /etc/rocky-release

```

## What the command is for

This displays the Rocky Linux release installed on the VM.

## Command breakdown

```text

cat

```

Prints the contents of a file.

```text

/etc/rocky-release

```

Contains Rocky Linux release information.

Confirm that the VM is running Rocky Linux 9.

---

## Step 3: Check the DNF version

Run:

```bash

dnf --version

```

## What the command is for

This displays the installed DNF version and supporting library versions.

The course material is designed for DNF 4 on Rocky Linux 9.

---

# Part 3: Inspect repository configuration

## Step 4: List repository configuration files

Run:

```bash

ls -l /etc/yum.repos.d/

```

## What the command is for

This displays repository configuration files installed on the VM.

## Command breakdown

```text

ls

```

Lists files and directories.

```text

-l

```

Uses a detailed listing that includes permissions, ownership, size, and timestamps.

```text

/etc/yum.repos.d/

```

Is the standard directory containing DNF repository definitions.

Repository configuration files normally end in:

```text

.repo

```

---

## Step 5: Display the contents of repository files

Run:

```bash

grep -R -E '^\[|^name=|^baseurl=|^mirrorlist=|^metalink=|^enabled=|^gpgcheck=|^gpgkey=' /etc/yum.repos.d/

```

## What the command is for

This searches repository files for important configuration lines.

## Command breakdown

```text

grep

```

Searches text for matching patterns.

```text

-R

```

Searches files recursively in the specified directory.

```text

-E

```

Enables extended regular expressions.

```text

^

```

Means the beginning of a line.

```text

\[

```

Matches a repository section beginning with `[`.

The remaining alternatives match settings such as:

- Repository name.

- Repository URL.

- Enabled status.

- GPG checking.

- Signing-key location.

```text

|

```

Inside the regular expression, this means "or."

---

## Step 6: List enabled repositories

Run:

```bash

dnf repolist

```

## What the command is for

This displays repositories currently enabled for normal DNF operations.

The output includes repository IDs and names.

---

## Step 7: List enabled and disabled repositories

Run:

```bash

dnf repolist --all

```

## What the command is for

This displays all known repositories, including repositories that are disabled.

## Command breakdown

```text

repolist

```

Lists repositories.

```text

--all

```

Includes both enabled and disabled repositories.

Look for repositories such as:

```text

baseos

appstream

crb

epel

```

The exact set and status depend on the VM configuration.

---

# Part 4: Understand local RPM installation

## RPM installation

A command such as:

```bash

sudo rpm -Uvh ./PACKAGE.rpm

```

uses the low-level RPM tool.

RPM checks dependency requirements, but the dependencies must already be installed.

RPM does not normally download missing packages from enabled repositories.

## DNF installation

A command such as:

```bash

sudo dnf install ./PACKAGE.rpm

```

uses DNF to install a local RPM.

DNF can inspect the local package's requirements, search enabled repositories, download required dependencies, and construct the complete transaction.

## Meaning of `./`

In:

```text

./PACKAGE.rpm

```

the characters:

```text

./

```

mean that the file is in the current directory.

A complete absolute path can also be used:

```text

/var/lib/ics0021-week11/rpms/PACKAGE.rpm

```

---

# Exercise 1: Restore the damaged `figlet` package

## What this exercise wants

The command:

```bash

figlet "Hello"

```

fails because a file belonging to the `figlet` package has probably been damaged, modified, deleted, or replaced.

You must:

1. Reproduce the problem.

2. Locate the `figlet` command.

3. Identify the package that owns it.

4. Verify the installed package files.

5. Read the verification output to find what changed.

6. Reinstall the package.

7. Verify that package files are repaired.

8. Confirm that `figlet "Hello"` works.

Do not manually recreate a damaged package file.

Let the package manager restore the package's official files.

---

## Step 1: Reproduce the problem

Run:

```bash

figlet "Hello"

```

## What the command is for

```text

figlet

```

Displays supplied text using large characters.

```text

"Hello"

```

Is the text passed to the command.

The quotation marks keep the text together as one argument.

## What to do with the result

Read the error carefully.

The error may provide information about:

- A missing file.

- A damaged font.

- An invalid executable.

- A permissions problem.

- Another package-owned resource.

Do not assume which file is broken before checking RPM verification results.

---

## Step 2: Locate the `figlet` executable

Run:

```bash

command -v figlet

```

## What the command is for

This asks the shell where it finds the `figlet` command.

## Expected result

A typical result is:

```text

/usr/bin/figlet

```

Use the actual path printed on your VM in the next command.

---

## Step 3: Identify the package owning the command

If the previous command printed `/usr/bin/figlet`, run:

```bash

rpm -qf /usr/bin/figlet

```

## What the command is for

This asks the installed RPM database which package owns the specified file.

## Command breakdown

```text

rpm

```

Runs the RPM package-management tool.

```text

-q

```

Queries package information.

```text

-f

```

Finds the installed package owning a file.

```text

/usr/bin/figlet

```

Is the file being investigated.

## Expected result

The output should identify an installed `figlet` package, including its version, release, and architecture.

---

## Step 4: Confirm the package is installed

Run:

```bash

rpm -q figlet

```

## What the command is for

This checks the installed RPM database for the package named `figlet`.

## Possible result

If installed, RPM displays a value similar to:

```text

figlet-VERSION-RELEASE.ARCHITECTURE

```

The exact version depends on the VM.

---

## Step 5: List files owned by `figlet`

Run:

```bash

rpm -ql figlet

```

## What the command is for

This lists all files and directories recorded as belonging to the installed `figlet` package.

## Command breakdown

```text

-q

```

Queries an installed package.

```text

-l

```

Lists the package's files.

Look for:

- The executable.

- Font files.

- Documentation.

- Manual pages.

---

## Step 6: Verify the installed package

Run:

```bash

rpm -V figlet

```

## What the command is for

This compares files currently installed on the filesystem with the metadata stored in the RPM database.

RPM may compare properties such as:

- File size.

- Digest.

- Permissions.

- File type.

- Owner.

- Group.

- Modification time.

## Important result

No output normally means RPM found no differences to report.

One or more output lines mean corresponding package files differ from recorded metadata.

---

## Step 7: Understand common verification symbols

The verification output can show characters representing differences.

Common indicators include:

```text

S

```

File size differs.

```text

M

```

Mode or file type differs.

```text

5

```

Digest differs.

```text

D

```

Device information differs.

```text

L

```

Symbolic-link target differs.

```text

U

```

User ownership differs.

```text

G

```

Group ownership differs.

```text

T

```

Modification time differs.

```text

P

```

Capabilities differ.

```text

missing

```

The package-owned file is absent.

The full path at the end of the line identifies the affected file.

Do not manually repair files based solely on one symbol. Reinstall the package in the next step.

---

## Step 8: Display detailed file metadata if needed

Run:

```bash

rpm -qlv figlet

```

## What the command is for

This lists files owned by `figlet` with detailed metadata such as permissions, ownership, size, and filename.

## Command breakdown

```text

-v

```

Requests verbose output.

Use it to compare recorded package permissions and paths with the current filesystem.

---

## Step 9: Reinstall the package

Run:

```bash

sudo dnf reinstall figlet

```

## What the command is for

This downloads the applicable `figlet` RPM and reinstalls its packaged files.

## Why DNF is used

DNF can use enabled repositories and resolve dependencies.

Read the proposed transaction before confirming.

Enter:

```text

y

```

when asked to proceed.

## Important

Do not use:

```bash

sudo dnf remove figlet

```

The task asks you to repair the installed package, not remove it.

---

## Step 10: Verify the repaired package

Run:

```bash

rpm -V figlet

```

## Expected result

Ideally, the command should produce no output.

No output means RPM did not detect differences in the checked package files.

---

## Step 11: Test `figlet`

Run:

```bash

figlet "Hello"

```

## Expected result

The command should display `Hello` in large characters and should not produce the earlier error.

---

## Step 12: Confirm success

Run:

```bash

figlet "Hello" >/dev/null

echo $?

```

## What the commands do

```text

>/dev/null

```

Discards normal command output.

```text

$?

```

Contains the exit status of the most recently executed command.

## Expected output

```text

0

```

An exit status of zero means the command completed successfully.

## Exercise 1 completion checklist

- `rpm -qf` identified the owning package.

- `rpm -V figlet` was used before repair.

- `dnf reinstall figlet` completed successfully.

- `rpm -V figlet` no longer reports the corruption.

- `figlet "Hello"` works.

- `figlet` remains installed.

---

# Exercise 2: Install `qrencode` and resolve its dependency

## What this exercise wants

A `qrencode` RPM has been staged in:

```text

/var/lib/ics0021-week11/rpms/

```

You must:

1. Find the exact RPM filename.

2. Inspect it before installation.

3. Attempt installation using `rpm -i`.

4. Read the dependency error.

5. Identify which requirement is missing.

6. Install the local RPM through DNF so dependencies are resolved.

7. Verify that `qrencode` is installed.

8. Run the required test command.

9. Keep the packages installed for grading.

The exact dependency error must be read from your VM.

Do not guess its name before running the failed RPM installation.

---

## Step 1: List the staged RPMs

Run:

```bash

ls -lh /var/lib/ics0021-week11/rpms/

```

## What the command is for

This displays RPM files staged by the teacher.

## Command breakdown

```text

ls

```

Lists directory contents.

```text

-l

```

Uses a detailed listing.

```text

-h

```

Displays file sizes in a human-readable format.

Look for a filename beginning with:

```text

qrencode-

```

and ending with:

```text

.rpm

```

---

## Step 2: Confirm that exactly one `qrencode` RPM matches

Run:

```bash

find /var/lib/ics0021-week11/rpms -maxdepth 1 -type f -name 'qrencode-*.rpm' -print

```

## What the command is for

This searches the staging directory for matching `qrencode` RPM files.

## Command breakdown

```text

find

```

Searches for filesystem objects.

```text

-maxdepth 1

```

Searches only the specified directory, not deeper subdirectories.

```text

-type f

```

Selects regular files.

```text

-name 'qrencode-*.rpm'

```

Selects filenames beginning with `qrencode-` and ending with `.rpm`.

```text

-print

```

Prints matching paths.

## Important

The wildcard is inside quotation marks so the shell does not expand it before `find` receives it.

---

## Step 3: Save the RPM path in a variable

Run:

```bash

QRENCODE_RPM=$(find /var/lib/ics0021-week11/rpms -maxdepth 1 -type f -name 'qrencode-*.rpm' -print -quit)

```

Check the result:

```bash

printf '%s\n' "$QRENCODE_RPM"

```

## What the commands do

```text

$(...)

```

Runs the command inside the parentheses and captures its output.

```text

-print -quit

```

Prints the first matching file and stops searching.

```text

QRENCODE_RPM=...

```

Stores the path in a shell variable.

```text

printf '%s\n'

```

Prints the variable safely followed by a newline.

## Important

The variable exists only in the current terminal session.

If you disconnect and reconnect, set it again.

---

# Inspect the RPM before installing it

## Step 4: Display the package metadata

Run:

```bash

rpm -qip "$QRENCODE_RPM"

```

## What the command is for

This displays package metadata without installing the RPM.

## Command breakdown

```text

-q

```

Queries package information.

```text

-i

```

Displays general package information.

```text

-p

```

Queries an RPM file instead of the installed RPM database.

Identify:

- Name.

- Version.

- Release.

- Architecture.

- Summary.

- Description.

---

## Step 5: List the RPM payload paths

Run:

```bash

rpm -qpl "$QRENCODE_RPM"

```

## What the command is for

This lists files and directories contained in the RPM.

## Command breakdown

```text

-l

```

Lists package files.

Find:

- The executable.

- Documentation.

- Manual pages.

- Any additional packaged files.

The executable should appear under a path such as:

```text

/usr/bin/qrencode

```

Use the actual output from your RPM.

---

## Step 6: List the package requirements

Run:

```bash

rpm -qp --requires "$QRENCODE_RPM"

```

## What the command is for

This displays capabilities required by the package at runtime.

Requirements can include:

- Package names.

- Interpreter paths.

- Shared-library capabilities.

- RPM feature capabilities.

- Versioned capabilities.

A requirement such as:

```text

libsomething.so.N()(64bit)

```

is a shared-library capability, not necessarily a package name.

DNF can search repository metadata for a package that provides that capability.

---

## Step 7: Inspect package scriptlets

Run:

```bash

rpm -qp --scripts "$QRENCODE_RPM"

```

## What the command is for

This displays scripts that the RPM may execute during installation or removal.

## Result interpretation

No output means this RPM has no scriptlets to display.

That is a valid result.

## Security importance

Package scriptlets may execute with administrative privileges during installation.

Inspecting them helps you understand what a package may do beyond copying files.

---

## Step 8: Verify the RPM signature and digests

Run:

```bash

rpm -K "$QRENCODE_RPM"

```

For more detail:

```bash

rpm -Kv "$QRENCODE_RPM"

```

## What the command is for

This checks the package's signature and digest information.

## Command breakdown

```text

-K

```

Checks signatures and digests.

```text

-v

```

Requests more detailed output.

## Important

A valid signature shows that the package matches a signing key trusted by the RPM database.

You must still consider whether the package source and key owner are appropriate.

---

# Attempt the required RPM installation

## Step 9: Try installing with `rpm -i`

Run:

```bash

sudo rpm -i "$QRENCODE_RPM"

```

## What the command is for

This attempts to install the local RPM directly with the low-level RPM tool.

## Command breakdown

```text

sudo

```

Runs the command with administrative privileges.

```text

rpm

```

Uses the low-level RPM package-management tool.

```text

-i

```

Attempts a new package installation.

## Expected result

The installation should fail with one or more missing dependency requirements.

Read and save the exact error.

Do not add:

```text

--nodeps

```

Do not force the installation.

The dependency failure is the point of this exercise.

---

## Step 10: Read the missing requirement carefully

The error may have a form similar to:

```text

error: Failed dependencies:

    REQUIRED_CAPABILITY is needed by qrencode-...

```

Write down the exact requirement shown on your VM.

If it is a shared-library capability, it may resemble:

```text

library-name.so.VERSION()(64bit)

```

The exact name must come from the actual error.

---

## Step 11: Use DNF to find what provides the missing capability

Replace `EXACT_REQUIREMENT` with the requirement copied from the RPM error:

```bash

dnf provides 'EXACT_REQUIREMENT'

```

## What the command is for

This searches enabled repository metadata for packages that provide the requested capability.

## Why quotation marks are used

They prevent the shell from interpreting special characters such as:

- Parentheses.

- Asterisks.

- Greater-than and less-than signs.

## Alternative

You can also repeat the requirements query:

```bash

rpm -qp --requires "$QRENCODE_RPM"

```

Compare its output with the failed installation message.

---

## Step 12: Install the local RPM using DNF

Run:

```bash

sudo dnf install "$QRENCODE_RPM"

```

## What the command is for

DNF installs the local `qrencode` RPM and resolves its missing dependencies from enabled repositories.

## What to inspect before confirming

DNF should display a proposed transaction containing:

- The local `qrencode` RPM.

- One or more dependencies from repositories.

- Download size.

- Installed size.

Read the entire transaction.

Enter:

```text

y

```

when asked to continue.

## Why this works when `rpm -i` failed

RPM detected the missing requirement but did not download it.

DNF uses repository metadata to locate packages providing the requirement and adds them to the transaction.

---

## Step 13: Verify that `qrencode` is installed

Run:

```bash

rpm -q qrencode

```

## What the command is for

This queries the installed RPM database for the `qrencode` package.

The result should show the installed package's version, release, and architecture.

---

## Step 14: Confirm the executable location

Run:

```bash

command -v qrencode

```

## Expected result

The command should print a path such as:

```text

/usr/bin/qrencode

```

---

## Step 15: Run the required test

Run:

```bash

qrencode -t ANSIUTF8 'Hello'

```

## What the command is for

```text

qrencode

```

Generates a QR code.

```text

-t ANSIUTF8

```

Selects ANSI UTF-8 terminal output.

```text

'Hello'

```

Is the text encoded in the QR code.

## Expected result

A QR code should be displayed directly in the terminal.

The command should not report missing-library errors.

---

## Step 16: Check the exit status

Immediately run:

```bash

echo $?

```

## Expected output

```text

0

```

This indicates that the `qrencode` command completed successfully.

---

## Step 17: Identify the installed dependency package

First review the original missing capability.

Then run:

```bash

dnf provides 'EXACT_REQUIREMENT'

```

Replace the placeholder with the exact dependency shown by RPM.

You can also inspect the DNF installation transaction:

```bash

dnf history

```

Identify the transaction created by the `dnf install` command, then run:

```bash

dnf history info TRANSACTION_ID

```

Replace `TRANSACTION_ID` with the correct number.

This shows which packages were installed in the transaction.

## Important

Do not remove `qrencode` or its dependency.

The instructions say to keep the installed packages for checking.

## Exercise 2 completion checklist

- The staged RPM was inspected.

- `sudo rpm -i` was attempted.

- The missing requirement was identified from the real error.

- DNF installed the local RPM and dependency.

- `rpm -q qrencode` confirms installation.

- `qrencode -t ANSIUTF8 'Hello'` works.

- The installed packages were left on the VM.

---

# Exercise 3: Undo the transaction that installed `sl`

## What this exercise wants

The instructor installed the command-line utility:

```text

sl

```

using DNF.

You must:

1. Confirm that `sl` is installed.

2. Inspect DNF transaction history.

3. Identify the exact instructor transaction that installed `sl`.

4. Inspect the transaction details.

5. Explain what it installed or changed.

6. Undo only that transaction.

7. Confirm that `sl` is no longer installed.

8. Leave the resulting DNF history on the VM.

Do not assume that the transaction is the latest transaction.

Do not assume that its ID is `1`.

Do not undo a transaction merely because its command line contains the word `sl`. Inspect the transaction details and confirm that it installed the package.

---

## Step 1: Check whether `sl` is installed

Run:

```bash

rpm -q sl

```

## What the command is for

This queries the installed RPM database for a package named `sl`.

## Expected result

It should display the installed `sl` package version.

If it says:

```text

package sl is not installed

```

do not install it yourself. Continue by inspecting the DNF history in case it was already removed.

---

## Step 2: Locate the command

Run:

```bash

command -v sl

```

## What the command is for

This displays the path used when the shell runs `sl`.

If installed and available in the command search path, it should print an executable path.

---

## Step 3: Identify the package owning the command

Use the path from the previous command.

For example:

```bash

rpm -qf /usr/bin/sl

```

## What the command is for

This asks which installed RPM package owns the executable.

If `command -v sl` prints a different path, use that exact path.

---

## Step 4: Display DNF transaction history

Run:

```bash

dnf history

```

## What the command is for

This displays recorded DNF transactions.

The output contains columns such as:

- Transaction ID.

- Command line.

- Date and time.

- Actions.

- Number of altered packages.

Look for a transaction associated with installing `sl`.

## Important

The command-line column may be shortened.

Use `dnf history info` to inspect candidates.

---

## Step 5: Search the history for `sl`

Run:

```bash

dnf history | grep -w sl

```

## What the command is for

This filters visible history lines for the separate word `sl`.

## Command breakdown

```text

|

```

Passes DNF history output to `grep`.

```text

grep

```

Searches the text.

```text

-w

```

Matches `sl` as a whole word.

## Important limitation

If the command line is truncated or represented differently, this may show no result.

If that happens, use:

```bash

dnf history

```

and inspect likely installation transactions manually.

---

## Step 6: Inspect a candidate transaction

Run:

```bash

dnf history info TRANSACTION_ID

```

Replace `TRANSACTION_ID` with a candidate ID from the history.

Example only:

```bash

dnf history info 17

```

Do not copy the example ID unless transaction 17 on your VM is actually the correct transaction.

## What the command is for

This displays detailed information about one DNF transaction, including:

- Transaction ID.

- Time.

- User.

- Status.

- Command line.

- Packages altered.

- Whether each package was installed, upgraded, downgraded, or removed.

---

## Step 7: Confirm the correct transaction

The correct transaction must show an action equivalent to:

```text

Install sl-VERSION-RELEASE.ARCHITECTURE

```

It may also show dependencies installed in the same transaction.

Before undoing it, record:

```text

Transaction ID:

Original command:

Transaction status:

Packages installed:

Other packages changed:

```

## Example explanation structure

Write an explanation based on your actual output:

```text

Transaction ID X installed the sl package.

The transaction status was successful.

It also installed PACKAGE_NAME as a dependency.

Undoing transaction X should remove the packages introduced by that transaction, subject to DNF's current dependency calculation.

```

Do not state that it installed another package unless `dnf history info` explicitly shows it.

---

## Step 8: Undo only the confirmed transaction

Run:

```bash

sudo dnf history undo TRANSACTION_ID

```

Replace `TRANSACTION_ID` with the confirmed ID.

Example only:

```bash

sudo dnf history undo 17

```

## What the command is for

This asks DNF to construct a new transaction that reverses the selected transaction.

If the original transaction installed `sl`, the undo should propose removing `sl`.

## What to check before confirming

Read the proposed transaction carefully.

Confirm that it reverses the intended `sl` installation.

If it proposes unrelated or unexpected changes, answer:

```text

n

```

and inspect the history again.

If the proposed changes are correct, enter:

```text

y

```

---

## Step 9: Confirm that `sl` was removed

Run:

```bash

rpm -q sl

```

## Expected result

```text

package sl is not installed

```

Also run:

```bash

command -v sl

```

No output normally means the shell cannot find an executable named `sl`.

---

## Step 10: Inspect the new undo transaction

Run:

```bash

dnf history

```

## What the command is for

This confirms that the undo itself was recorded as a new DNF transaction.

Identify the newest transaction, then inspect it:

```bash

dnf history info NEW_TRANSACTION_ID

```

Replace `NEW_TRANSACTION_ID` with the ID of the undo transaction.

The details should show the changes performed while reversing the original installation.

## Exercise 3 completion checklist

- The installed `sl` package was identified.

- The correct original transaction was found.

- `dnf history info` confirmed that it installed `sl`.

- The transaction's changes were explained.

- Only that transaction was undone.

- `rpm -q sl` confirms removal.

- The undo remains visible in DNF history.

---

# Walkthrough: Inspect the actual `qrencode` payload

## What this section does

The following procedure extracts the RPM into a temporary directory without installing it.

This lets you inspect:

- Executable contents.

- File types.

- ELF metadata.

- Required shared libraries.

The package can be inspected safely as an ordinary user.

---

## Step 1: Recreate the RPM variable if needed

If you opened a new terminal, run:

```bash

QRENCODE_RPM=$(find /var/lib/ics0021-week11/rpms -maxdepth 1 -type f -name 'qrencode-*.rpm' -print -quit)

```

Verify it:

```bash

printf '%s\n' "$QRENCODE_RPM"

```

---

## Step 2: Check for the required inspection commands

Run:

```bash

command -v rpm2cpio

command -v cpio

command -v file

command -v readelf

```

## What the command is for

Each command checks whether the named executable is available.

Typical package relationships are:

```text

rpm2cpio -> rpm-build-libs or RPM-related package

cpio     -> cpio

file     -> file

readelf  -> binutils

```

Do not rely only on this list. If a command is missing, use DNF to identify the provider:

```bash

dnf provides '*/COMMAND'

```

Example:

```bash

dnf provides '*/readelf'

```

Then install the package shown by DNF:

```bash

sudo dnf install PACKAGE_NAME

```

---

## Step 3: Create a temporary directory

Run:

```bash

inspection_dir=$(mktemp -d)

```

Display it:

```bash

printf '%s\n' "$inspection_dir"

```

## What the command does

```text

mktemp

```

Creates a uniquely named temporary filesystem object.

```text

-d

```

Creates a directory.

```text

$(...)

```

Captures the path printed by `mktemp`.

```text

inspection_dir=...

```

Stores that path in a variable.

---

## Step 4: Enter the inspection directory

Run:

```bash

cd "$inspection_dir"

```

## What the command does

```text

cd

```

Changes the current directory.

```text

"$inspection_dir"

```

Expands to the temporary path created in the previous step.

Confirm your location:

```bash

pwd

```

---

## Step 5: Extract the RPM payload

Run:

```bash

rpm2cpio "$QRENCODE_RPM" | cpio -idmv --no-absolute-filenames

```

## What the command is for

This extracts the RPM payload into the current temporary directory without installing it.

## Command breakdown

```text

rpm2cpio

```

Converts the RPM payload into a CPIO archive stream.

```text

|

```

Sends the archive stream to `cpio`.

```text

cpio

```

Reads and extracts the archive.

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

Displays extracted paths.

```text

--no-absolute-filenames

```

Prevents CPIO from extracting files through absolute filesystem paths.

After extraction, an RPM path such as:

```text

/usr/bin/qrencode

```

appears inside the temporary directory as:

```text

usr/bin/qrencode

```

---

## Step 6: List the extracted files

Run:

```bash

find . -type f -o -type l

```

## What the command is for

This lists extracted regular files and symbolic links.

## Command breakdown

```text

.

```

Means the current directory.

```text

-type f

```

Matches regular files.

```text

-o

```

Means "or."

```text

-type l

```

Matches symbolic links.

---

## Step 7: Identify the executable's file type

Run:

```bash

file usr/bin/qrencode

```

## What the command is for

This identifies the type of the extracted executable.

The result should indicate that it is an ELF executable and include architecture information.

---

## Step 8: Inspect the ELF dynamic section

Run:

```bash

readelf -d usr/bin/qrencode

```

## What the command is for

This displays the executable's dynamic section.

## Command breakdown

```text

readelf

```

Displays information about ELF-format files.

```text

-d

```

Displays the dynamic section.

Look for entries marked:

```text

NEEDED

```

These represent shared libraries required by the executable at runtime.

---

## Step 9: Display only `NEEDED` entries

Run:

```bash

readelf -d usr/bin/qrencode | grep NEEDED

```

## What the command is for

This filters the dynamic-section output to shared-library requirements.

The lines may resemble:

```text

Shared library: [library-name.so.VERSION]

```

Use the actual output from your VM.

---

## Step 10: Compare ELF and RPM requirements

Run:

```bash

rpm -qp --requires "$QRENCODE_RPM"

```

Compare this with:

```bash

readelf -d usr/bin/qrencode | grep NEEDED

```

## What to identify

Find the shared library that appears:

1. In the executable's `NEEDED` entries.

2. In the RPM's requirements.

3. In the error produced by `sudo rpm -i`.

That shared-library capability explains why the direct RPM installation failed.

Write the answer using the exact library name shown on your VM.

---

## Step 11: Return to your home directory

Run:

```bash

cd ~

```

## What the command does

This changes the current directory to your home directory.

---

## Step 12: Remove the temporary inspection directory

Run:

```bash

rm -rf "$inspection_dir"

```

## What the command is for

This deletes the temporary extraction directory and everything inside it.

## Command breakdown

```text

rm

```

Removes files.

```text

-r

```

Removes directories recursively.

```text

-f

```

Does not ask for confirmation.

## Important

Run this only after checking:

```bash

printf '%s\n' "$inspection_dir"

```

Make sure it displays the temporary path created by `mktemp`.

---

# More RPM metadata commands

## Display provided capabilities

Run:

```bash

rpm -qp --provides "$QRENCODE_RPM"

```

## What the command is for

This lists capabilities provided by the RPM.

Capabilities may include:

- Package name.

- Versioned package capability.

- Executable or library capabilities.

- Automatically generated RPM capabilities.

---

## Display configuration files in the RPM

Run:

```bash

rpm -qp --configfiles "$QRENCODE_RPM"

```

## What the command is for

This lists files marked as configuration files in RPM metadata.

## Result interpretation

No output means the RPM contains no files marked as configuration files.

---

## Display configuration files from installed `httpd`

Run:

```bash

rpm -q --configfiles httpd

```

## What the command is for

This lists files marked as configuration files in the installed `httpd` package.

## Important

If `httpd` is not installed, RPM reports:

```text

package httpd is not installed

```

Do not install `httpd` merely for this optional query unless the teacher requires it.

---

## Dump detailed file metadata from the RPM

Run:

```bash

rpm -qp --dump "$QRENCODE_RPM"

```

## What the command is for

This prints detailed information for each packaged file.

The output can include fields such as:

- Path.

- Size.

- Modification time.

- Digest.

- Mode.

- Owner.

- Group.

- Configuration status.

- Documentation status.

The output is intended for detailed inspection rather than normal package listing.

---

## Check the package signature again

Run:

```bash

rpm -K "$QRENCODE_RPM"

```

## What the command is for

This verifies the package's digests and available signature information.

---

# Dependency terminology

## Build tools

Build tools are programs used to build software.

Examples include:

```text

GCC

Make

pkg-config

```

They are normally needed on the build system, not necessarily on a system that only runs the finished program.

---

## Compile-time dependencies

Compile-time dependencies are files needed while compiling source code.

An example is a C header:

```text

openssl/crypto.h

```

---

## Link-time dependencies

Link-time dependencies are libraries used while creating the final executable or library.

Examples include:

```text

libcrypto.a

libcrypto.so

```

---

## Runtime dependencies

Runtime dependencies are needed when the installed program executes.

An example is:

```text

libcrypto.so.3

```

An ELF executable records required runtime shared libraries in `NEEDED` entries.

---

## RPM spec-file relationship

Build-related dependencies are normally declared with:

```spec

BuildRequires:

```

Runtime dependencies are declared with:

```spec

Requires:

```

RPM can also automatically discover some runtime requirements, especially shared-library dependencies.

---

# On removal and package caching

## Default behavior

With the default DNF 4 setting:

```text

keepcache=False

```

downloaded RPM files are generally not kept after a successful transaction.

If you later remove a package and try to reinstall it, DNF may need to download the package again.

Reinstallation can fail when:

- The network is unavailable.

- The repository is unavailable.

- The package version was removed from the repository.

- Repository configuration changed.

- Required metadata cannot be retrieved.

---

## Check the current `keepcache` setting

Run:

```bash

grep -E '^[[:space:]]*keepcache=' /etc/dnf/dnf.conf

```

## What the command is for

This searches the main DNF configuration file for an explicitly configured `keepcache` value.

## Result interpretation

If the command prints nothing, the option is not explicitly present in that file and DNF uses its configured default behavior.

---

## Configure DNF to retain downloaded packages

Open the configuration file:

```bash

sudo nano /etc/dnf/dnf.conf

```

Under the existing `[main]` section, add:

```ini

keepcache=True

```

Do not add a second `[main]` section if one already exists.

Save with:

```text

Ctrl+O

```

Press:

```text

Enter

```

Exit with:

```text

Ctrl+X

```

## What the setting does

This tells DNF to retain downloaded package files in its cache after successful transactions.

## Important

This configuration change is not required for the three attendance exercises unless the instructor asks you to make it.

---

## Find cached RPM packages

Run:

```bash

sudo find /var/cache/dnf -type f -name '*.rpm' -print

```

## What the command is for

This searches DNF's cache directories for retained RPM files.

No output means no matching cached RPMs were found.

---

## Clear cached RPM packages

Run only if instructed:

```bash

sudo dnf clean packages

```

## What the command is for

This removes cached RPM package files.

It can clear cached RPMs even when `keepcache=True`.

Do not run it if you are intentionally keeping cached packages for offline reinstallations.

---

# Final attendance verification

## Check Exercise 1

Run:

```bash

rpm -q figlet

rpm -V figlet

figlet "Hello"

```

Required result:

- `figlet` is installed.

- Verification no longer reports the damaged packaged file.

- The command works.

---

## Check Exercise 2

Run:

```bash

rpm -q qrencode

qrencode -t ANSIUTF8 'Hello'

```

Required result:

- `qrencode` is installed.

- Its dependency remains installed.

- The command displays a QR code.

- The command does not produce a missing-library error.

---

## Check Exercise 3

Run:

```bash

rpm -q sl

dnf history

```

Required result:

- `sl` is no longer installed.

- The original installation transaction remains in history.

- The undo appears as a newer transaction.

---

## Verify that you completed at least two exercises

You need any two of:

```text

Exercise 1: Repaired figlet

Exercise 2: Installed qrencode with its dependency

Exercise 3: Undid the specific sl installation transaction

```

Leave the resulting package state and DNF history on the VM.

---

# Feedback after grading

Check the main feedback path:

```bash

cat ~/ics0021/11/lab-feedback.txt

```

## What the command does

This prints the Week 11 practice feedback file.

If it does not exist, run:

```bash

cat ~/week11-lab-feedback.txt

```

To check which file exists first:

```bash

ls -l ~/ics0021/11/lab-feedback.txt ~/week11-lab-feedback.txt 2>/dev/null

```

## Command breakdown

```text

2>/dev/null

```

Hides error messages for paths that do not exist.

---

# Short command summary

## Inspect repositories

```bash

ls -l /etc/yum.repos.d/

dnf repolist --all

```

## Repair `figlet`

```bash

command -v figlet

rpm -qf /usr/bin/figlet

rpm -V figlet

sudo dnf reinstall figlet

rpm -V figlet

figlet "Hello"

```

Use the actual executable path printed by `command -v`.

## Locate the staged `qrencode` RPM

```bash

QRENCODE_RPM=$(find /var/lib/ics0021-week11/rpms -maxdepth 1 -type f -name 'qrencode-*.rpm' -print -quit)

printf '%s\n' "$QRENCODE_RPM"

```

## Inspect `qrencode`

```bash

rpm -qip "$QRENCODE_RPM"

rpm -qpl "$QRENCODE_RPM"

rpm -qp --requires "$QRENCODE_RPM"

rpm -qp --scripts "$QRENCODE_RPM"

rpm -K "$QRENCODE_RPM"

```

## Demonstrate the RPM dependency failure

```bash

sudo rpm -i "$QRENCODE_RPM"

```

## Install with dependency resolution

```bash

sudo dnf install "$QRENCODE_RPM"

```

## Test `qrencode`

```bash

qrencode -t ANSIUTF8 'Hello'

```

## Inspect DNF history

```bash

dnf history

dnf history info TRANSACTION_ID

```

## Undo only the confirmed `sl` installation

```bash

sudo dnf history undo TRANSACTION_ID

```

## Verify `sl` removal

```bash

rpm -q sl

```

## Extract an RPM without installation

```bash

inspection_dir=$(mktemp -d)

cd "$inspection_dir"

rpm2cpio "$QRENCODE_RPM" | cpio -idmv --no-absolute-filenames

file usr/bin/qrencode

readelf -d usr/bin/qrencode | grep NEEDED

cd ~

rm -rf "$inspection_dir"

```

---

# Most important concepts

## `rpm -qf FILE`

Finds which installed package owns a file.

## `rpm -V PACKAGE`

Checks installed package files against RPM metadata.

## `dnf reinstall PACKAGE`

Reinstalls a package and restores its packaged files, subject to configuration-file handling.

## `rpm -i FILE.rpm`

Attempts direct installation but does not download missing dependencies.

## `dnf install FILE.rpm`

Installs a local RPM and can resolve dependencies from enabled repositories.

## `rpm -qp`

Queries an RPM file.

Without `-p`, `rpm -q` queries the installed package database.

## `dnf history`

Lists package-management transactions.

## `dnf history info ID`

Shows exactly which packages a transaction installed, removed, upgraded, or downgraded.

## `dnf history undo ID`

Creates a new transaction that attempts to reverse one selected transaction.

## `rpm2cpio`

Converts an RPM payload into a CPIO archive stream so its contents can be extracted without installation.

## `readelf -d`

Displays an ELF file's dynamic section, including required shared libraries marked as `NEEDED`.