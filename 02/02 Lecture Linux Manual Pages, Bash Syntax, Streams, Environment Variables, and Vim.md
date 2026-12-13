# 2. Where to run the commands

Unless a section says otherwise, run the commands in a **Linux Bash terminal**.

You may use:

- The terminal on the school Linux machine

- A terminal after connecting to `enos` using SSH

- A terminal on your own Linux virtual machine

Do not enter these commands:

- Inside Python

- Inside Vim unless the instructions specifically say to edit a file

- Inside Windows Command Prompt

- Inside MySQL

- Directly inside Obsidian

Obsidian is only for saving these notes.

If the exercise must be completed on `enos`, connect from your computer with:

```bash

ssh YOUR_USERNAME@enos.cs.taltech.ee

```

Replace `YOUR_USERNAME` with your actual username.

---

# 3. Manual pages

## 3.1 What is a manual page?

A manual page, usually called a **man page**, is Linux documentation that you can open from the terminal.

A standard manual page can contain sections such as:

- `NAME`

- `SYNOPSIS`

- `DESCRIPTION`

- `OPTIONS`

- `EXIT STATUS`

- `ENVIRONMENT`

- `FILES`

- `EXAMPLES`

- `NOTES`

- `BUGS`

- `SEE ALSO`

The exact sections depend on the documented command or feature. 【2-4266c7】

---

## 3.2 Open the manual for `man`

### Where to use it

Run this in a Linux terminal:

```bash

man man

```

### What it does

- The first `man` is the command being executed.

- The second `man` is the page you want to open.

- Therefore, this opens the manual page explaining how the `man` command works.

This is useful when you want to learn how to use manual pages themselves.

Press:

```text

q

```

to leave the manual and return to the shell.

---

# 4. Manual-page sections 1–9

Linux manual pages are divided into numbered sections. 【2-4266c7】

| Section | Contains                                  |
| ------: | ----------------------------------------- |
|     `1` | Executable programs and shell commands    |
|     `2` | System calls provided by the kernel       |
|     `3` | Library functions                         |
|     `4` | Special and device files                  |
|     `5` | File formats and configuration files      |
|     `6` | Games                                     |
|     `7` | Miscellaneous information and conventions |
|     `8` | System-administration commands            |
|     `9` | Kernel routines                           |

The same name can exist in more than one section. That is why a section number can be provided explicitly.

---

# 5. The different `passwd` manual pages

The name `passwd` has more than one meaning:

- `passwd` can be a command for changing passwords.

- `/etc/passwd` is also the name of a system file format.

## 5.1 Open the default `passwd` page

### Where to use it

Run this in a Linux terminal:

```bash

man passwd

```

### What it does

This asks `man` to find the first matching manual page named `passwd`.

It will normally open the command documentation because commands are documented in section 1.

---

## 5.2 Open section 1 explicitly

### Where to use it

Run this in a Linux terminal:

```bash

man 1 passwd

```

### What it does

- `man` opens a manual page.

- `1` selects manual section 1.

- `passwd` is the requested page.

This opens the documentation for the `passwd` executable command.

---

## 5.3 Open section 5 explicitly

### Where to use it

Run this in a Linux terminal:

```bash

man 5 passwd

```

### What it does

- `5` selects the file-format section.

- This page explains the format of the `/etc/passwd` file.

- It does not explain how to run the `passwd` command.

This demonstrates why manual-page section numbers matter.

---

## 5.4 Search manual-page descriptions

### Where to use it

Run this in a Linux terminal:

```bash

man -k passwd

```

### What it does

- `man -k` searches manual-page names and short descriptions.

- `passwd` is the search term.

- The command may return several related pages from different sections.

This is equivalent to using:

```bash

apropos passwd

```

Use `man -k` when you know the topic but do not know the exact command or manual-page name.

If it returns no results, the manual-page description database may not be installed or updated on that system.

---

# 6. Navigating inside a manual page

Manual pages usually open inside a pager such as `less`.

Open a long page for practice:

```bash

man bash

```

### Where to use it

Run this in a Linux terminal.

### What it does

It opens the Bash manual page inside the system's configured pager.

## Navigation keys

| Key                 | Action                           |
| ------------------- | -------------------------------- |
| `Space`             | Move forward one screen          |
| `Page Down`         | Move forward one screen          |
| `b`                 | Move backward one screen         |
| `Page Up`           | Move backward one screen         |
| `Down Arrow` or `j` | Move down one line               |
| `Up Arrow` or `k`   | Move up one line                 |
| `g`                 | Go to the beginning              |
| `G`                 | Go to the end                    |
| `/word`             | Search forward for `word`        |
| `?word`             | Search backward for `word`       |
| `n`                 | Go to the next search result     |
| `N`                 | Go to the previous search result |
| `h`                 | Open help for the pager          |
| `q`                 | Quit                             |

## Search example

While inside:

```bash

man bash

```

type:

```text

/REDIRECTION

```

Then press Enter.

### What it does

It searches forward for the word `REDIRECTION`.

Press:

```text

n

```

to move to the next match.

Press:

```text

N

```

to move to the previous match.

Press:

```text

q

```

to return to the terminal.

---

# 7. `more` and `less`

`more` and `less` are pagers. A pager displays long text one screen at a time instead of printing everything at once.

## 7.1 Open a file using `less`

### Where to use it

Run this in a Linux terminal:

```bash

less /etc/passwd

```

### What it does

- `less` opens text in a scrollable viewer.

- `/etc/passwd` is the file being viewed.

- It does not modify the file.

Use the same navigation keys as with most manual pages:

```text

Space

b

/word

n

G

g

q

```

---

## 7.2 Open a file using `more`

### Where to use it

Run this in a Linux terminal:

```bash

more /etc/passwd

```

### What it does

`more` displays the file one screen at a time.

`more` is simpler and generally provides fewer navigation features than `less`.

Press `q` to quit.

---

## 7.3 Send command output into a pager

### Where to use it

Run this in a Linux terminal:

```bash

ls -la /etc | less

```

### What it does

1. `ls -la /etc` generates a detailed list of files.

2. `|` sends that list to another command.

3. `less` displays the list one screen at a time.

This is useful when a command produces more output than will fit on the screen.

---

# 8. `ls` with useful arguments

`ls` lists files and directories. The GNU Coreutils manual categorizes `ls` as a directory-listing command. 【3-ae25d6】

## 8.1 List visible files

### Where to use it

Run this in a Linux terminal:

```bash

ls

```

### What it does

Lists visible files and directories in the current directory.

---

## 8.2 Long listing

### Where to use it

Run this in a Linux terminal:

```bash

ls -l

```

### What it does

The `-l` option displays detailed information, including:

- File type and permissions

- Link count

- Owner

- Group

- File size

- Modification time

- File name

---

## 8.3 Include hidden files

### Where to use it

Run this in a Linux terminal:

```bash

ls -a

```

### What it does

The `-a` option includes hidden files.

On Linux, hidden filenames usually begin with a dot, such as:

```text

.bashrc

.profile

```

The output also includes:

- `.` meaning the current directory

- `..` meaning the parent directory

---

## 8.4 Detailed output including hidden files

### Where to use it

Run this in a Linux terminal:

```bash

ls -la

```

### What it does

This combines:

- `-l` for detailed output

- `-a` for hidden files

Short options can usually be combined, so `-la` means the same as:

```bash

ls -l -a

```

---

## 8.5 Human-readable sizes

### Where to use it

Run this in a Linux terminal:

```bash

ls -lh

```

### What it does

- `-l` produces a long listing.

- `-h` displays file sizes in a human-readable form, such as `4.0K`, `20M`, or `2G`.

---

## 8.6 Sort by modification time

### Where to use it

Run this in a Linux terminal:

```bash

ls -lt

```

### What it does

- `-l` displays details.

- `-t` sorts by modification time.

- The most recently modified entries usually appear first.

---

## 8.7 Reverse the order

### Where to use it

Run this in a Linux terminal:

```bash

ls -ltr

```

### What it does

- `-l` displays details.

- `-t` sorts by modification time.

- `-r` reverses the order.

Older entries usually appear first.

---

## 8.8 Mark different entry types

### Where to use it

Run this in a Linux terminal:

```bash

ls -F

```

### What it does

Adds indicators to certain entries.

Examples can include:

- `/` after a directory

- `*` after an executable

- `@` after a symbolic link

---

## 8.9 Interactive manual-page task

Open the manual:

```bash

man ls

```

Inside the page, search for an option:

```text

/human-readable

```

Then answer these questions using only the manual:

1. Which option displays hidden files?

2. Which option produces the long format?

3. Which option uses human-readable sizes?

4. Which option sorts by time?

5. Which option reverses the sorting order?

Exit with:

```text

q

```

---

# 9. `head`

`head` displays the beginning of a file. 【3-ae25d6】

## 9.1 Display the default beginning of a file

### Where to use it

Run this in a Linux terminal:

```bash

head /etc/passwd

```

### What it does

Displays the beginning of `/etc/passwd`.

By default, GNU `head` displays the first 10 lines.

---

## 9.2 Display a chosen number of lines

### Where to use it

Run this in a Linux terminal:

```bash

head -n 5 /etc/passwd

```

### What it does

- `-n 5` requests five lines.

- `/etc/passwd` is the input file.

It displays the first five lines.

A common shorter form is:

```bash

head -5 /etc/passwd

```

The explicit `-n 5` form is clearer for learning.

---

# 10. `tail`

`tail` displays the end of a file. 【3-ae25d6】

## 10.1 Display the default end of a file

### Where to use it

Run this in a Linux terminal:

```bash

tail /etc/passwd

```

### What it does

Displays the final part of `/etc/passwd`.

By default, GNU `tail` displays the last 10 lines.

---

## 10.2 Display a chosen number of lines

### Where to use it

Run this in a Linux terminal:

```bash

tail -n 5 /etc/passwd

```

### What it does

Displays the last five lines of `/etc/passwd`.

---

## 10.3 Follow a changing file

### Where to use it

Run this in a Linux terminal when monitoring a log file you have permission to read:

```bash

tail -f example.log

```

### What it does

- Displays the end of `example.log`.

- Continues waiting for new content.

- Newly added lines appear automatically.

Stop it by pressing:

```text

Ctrl+C

```

`Ctrl+C` interrupts the currently running foreground command.

---

# 11. `grep` with useful arguments

`grep` searches input for patterns and prints matching lines. 【4-cb8639】

## 11.1 Basic search

### Where to use it

Run this in a Linux terminal:

```bash

grep "root" /etc/passwd

```

### What it does

Searches `/etc/passwd` and prints lines containing `root`.

The search is case-sensitive by default.

---

## 11.2 Ignore case

### Where to use it

Run this in a Linux terminal:

```bash

grep -i "root" /etc/passwd

```

### What it does

The `-i` option ignores differences between uppercase and lowercase letters. 【4-cb8639】

---

## 11.3 Display line numbers

### Where to use it

Run this in a Linux terminal:

```bash

grep -n "root" /etc/passwd

```

### What it does

The `-n` option displays each matching line's line number.

---

## 11.4 Invert the match

### Where to use it

Run this in a Linux terminal:

```bash

grep -v "root" /etc/passwd

```

### What it does

The `-v` option prints lines that do **not** match the pattern. 【4-cb8639】

---

## 11.5 Match a complete word

### Where to use it

Run this in a Linux terminal:

```bash

grep -w "root" /etc/passwd

```

### What it does

The `-w` option requires the match to form a complete word. 【4-cb8639】

---

## 11.6 Count matching lines

### Where to use it

Run this in a Linux terminal:

```bash

grep -c "bash" /etc/passwd

```

### What it does

Prints the number of matching lines instead of displaying the lines themselves.

---

## 11.7 Search recursively

### Where to use it

Run this inside a directory containing files you want to search:

```bash

grep -r "hello" .

```

### What it does

- `-r` searches recursively through subdirectories.

- `"hello"` is the search pattern.

- `.` means the current directory.

Be careful when using it in a very large directory because it can produce extensive output.

---

## 11.8 Use extended regular expressions

### Where to use it

Run this in a Linux terminal:

```bash

grep -E "bash|nologin" /etc/passwd

```

### What it does

- `-E` enables extended regular expressions.

- `|` inside the quoted pattern means “or.”

- This finds lines containing either `bash` or `nologin`. 【4-cb8639】

The pattern is quoted so that the shell does not interpret its special characters.

---

## 11.9 Interactive manual-page task

Open:

```bash

man grep

```

Use searches such as:

```text

/ignore-case

/invert-match

/line-number

/recursive

```

Find which options:

1. Ignore letter case.

2. Print line numbers.

3. Print nonmatching lines.

4. Search recursively.

5. Count matching lines.

Exit with `q`.

---

# 12. Create a safe practice file

The following text-processing commands need a predictable file.

## Where to use it

Run the entire block in a Linux terminal:

```bash

cat > people.txt <<'EOF'

Alice:Security:90

Bob:Linux:75

Carol:Security:85

Bob:Linux:75

David:Networking:80

EOF

```

## What it does

- `cat` normally copies input to output.

- `>` redirects the output into `people.txt`.

- `<<'EOF'` starts a here-document.

- Every line until the final `EOF` is supplied to `cat`.

- The file `people.txt` is created or overwritten.

Check it:

```bash

cat people.txt

```

### What it does

Displays the entire contents of `people.txt`.

---

# 13. `cut`

`cut` prints selected parts or fields from each input line. 【3-ae25d6】

## 13.1 Extract the first field

### Where to use it

Run this in the directory containing `people.txt`:

```bash

cut -d ':' -f 1 people.txt

```

### What it does

- `-d ':'` sets `:` as the field delimiter.

- `-f 1` selects the first field.

- `people.txt` is the input file.

Expected output:

```text

Alice

Bob

Carol

Bob

David

```

---

## 13.2 Extract multiple fields

### Where to use it

Run this in the directory containing `people.txt`:

```bash

cut -d ':' -f 1,3 people.txt

```

### What it does

Extracts fields 1 and 3.

Expected output:

```text

Alice:90

Bob:75

Carol:85

Bob:75

David:80

```

---

# 14. `awk`

`awk` is a text-processing language that is especially useful for field-based data.

## 14.1 Print the first field

### Where to use it

Run this in the directory containing `people.txt`:

```bash

awk -F ':' '{print $1}' people.txt

```

### What it does

- `awk` starts the text-processing program.

- `-F ':'` selects `:` as the field separator.

- `$1` means the first field.

- `print` displays that field.

---

## 14.2 Print selected fields with formatting

### Where to use it

Run this in the directory containing `people.txt`:

```bash

awk -F ':' '{print $1, $3}' people.txt

```

### What it does

Displays the first and third fields separated by an output space.

Expected output:

```text

Alice 90

Bob 75

Carol 85

Bob 75

David 80

```

---

## 14.3 Filter numeric values

### Where to use it

Run this in the directory containing `people.txt`:

```bash

awk -F ':' '$3 >= 85 {print $1, $3}' people.txt

```

### What it does

- `$3 >= 85` is the condition.

- Only lines where field 3 is at least 85 are processed.

- `{print $1, $3}` displays the person's name and score.

---

# 15. `sed`

`sed` is a stream editor used to transform text.

## 15.1 Replace text in displayed output

### Where to use it

Run this in the directory containing `people.txt`:

```bash

sed 's/Linux/Linux Administration/' people.txt

```

### What it does

- `s` means substitute.

- The first text is the pattern to find.

- The second text is the replacement.

- The original file is not changed because `-i` was not used.

---

## 15.2 Replace every match on each line

### Where to use it

Run this in a Linux terminal:

```bash

printf 'Linux Linux\n' | sed 's/Linux/Unix/g'

```

### What it does

- `printf` produces the input.

- `|` passes the input to `sed`.

- `s/Linux/Unix/g` replaces every occurrence.

- `g` means global within each line.

Expected output:

```text

Unix Unix

```

Without `g`, only the first matching occurrence on each line would be replaced.

---

## 15.3 Modify a file directly

### Where to use it

Only use this on a practice file or after making a backup:

```bash

sed -i 's/Linux/Linux Administration/g' people.txt

```

### What it does

- `-i` edits the file in place.

- The changes are written directly to `people.txt`.

Before using `-i` on an important file, create a backup:

```bash

cp people.txt people.txt.backup

```

---

# 16. `sort`

`sort` sorts text lines. 【3-ae25d6】

## 16.1 Alphabetical sorting

### Where to use it

Run this in the directory containing `people.txt`:

```bash

sort people.txt

```

### What it does

Prints the lines in sorted order.

It does not modify the original file.

---

## 16.2 Reverse sorting

### Where to use it

Run this in a Linux terminal:

```bash

sort -r people.txt

```

### What it does

The `-r` option reverses the sorting order.

---

## 16.3 Numeric sorting

Create a number file:

```bash

printf '10\n2\n30\n5\n' > numbers.txt

```

Then run:

```bash

sort -n numbers.txt

```

### What it does

- `-n` requests numeric sorting.

- Without `-n`, numbers are treated as text.

- Numeric sorting correctly places `2` before `10`.

Expected output:

```text

2

5

10

30

```

---

## 16.4 Sort using a chosen field

### Where to use it

Run this in the directory containing `people.txt`:

```bash

sort -t ':' -k 3,3n people.txt

```

### What it does

- `-t ':'` selects `:` as the field separator.

- `-k 3,3` selects only the third field as the key.

- `n` makes the key numeric.

The lines are sorted by score.

For descending numeric order, use:

```bash

sort -t ':' -k 3,3nr people.txt

```

Here:

- `n` = numeric

- `r` = reverse

---

# 17. `uniq`

`uniq` removes or reports **adjacent** duplicate lines. It is categorized as a utility for operating on sorted files. 【3-ae25d6】

## 17.1 Why `sort` is commonly used first

If identical lines are separated, `uniq` does not treat them as adjacent duplicates.

Use:

```bash

sort people.txt | uniq

```

### Where to use it

Run this in the directory containing `people.txt`.

### What it does

1. `sort` puts identical lines next to each other.

2. `|` passes the sorted lines to `uniq`.

3. `uniq` removes repeated adjacent lines.

A shorter equivalent is:

```bash

sort -u people.txt

```

The `-u` option asks `sort` to output only unique lines.

---

## 17.2 Count duplicate occurrences

### Where to use it

Run this in a Linux terminal:

```bash

sort people.txt | uniq -c

```

### What it does

- Sorts identical lines next to each other.

- `uniq -c` prefixes each line with its occurrence count.

---

## 17.3 Display only repeated lines

### Where to use it

Run this in a Linux terminal:

```bash

sort people.txt | uniq -d

```

### What it does

The `-d` option displays lines that occur more than once.

---

# 18. Bash `if` statements

An `if` statement runs commands only when a condition succeeds.

## 18.1 Basic numeric example

### Where to use it

You can paste this entire block directly into a Bash terminal:

```bash

age=20

if [ "$age" -ge 18 ]; then

    echo "Adult"

else

    echo "Minor"

fi

```

### What each part does

- `age=20` creates a variable.

- `if` begins the conditional statement.

- `[ "$age" -ge 18 ]` tests whether `age` is at least 18.

- `then` begins the commands used when the condition is true.

- `else` begins the alternative commands.

- `fi` ends the `if` statement.

Expected output:

```text

Adult

```

---

## 18.2 Numeric comparisons

| Operator | Meaning               |
| -------- | --------------------- |
| `-eq`    | Equal                 |
| `-ne`    | Not equal             |
| `-lt`    | Less than             |
| `-le`    | Less than or equal    |
| `-gt`    | Greater than          |
| `-ge`    | Greater than or equal |

Example:

```bash

number=5

if [ "$number" -lt 10 ]; then

    echo "The number is below 10"

fi

```

---

## 18.3 String comparisons

| Test           | Meaning               |
| -------------- | --------------------- |
| `"$a" = "$b"`  | Strings are equal     |
| `"$a" != "$b"` | Strings are different |
| `-z "$a"`      | String is empty       |
| `-n "$a"`      | String is not empty   |

Example:

```bash

name="Hulya"

if [ -n "$name" ]; then

    echo "The name is not empty"

fi

```

Variables are quoted to prevent empty values or spaces from breaking the test.

---

## 18.4 File tests

| Test      | Meaning                      |
| --------- | ---------------------------- |
| `-e FILE` | Path exists                  |
| `-f FILE` | Exists and is a regular file |
| `-d FILE` | Exists and is a directory    |
| `-r FILE` | Is readable                  |
| `-w FILE` | Is writable                  |
| `-x FILE` | Is executable                |

Example:

```bash

if [ -f "/etc/passwd" ]; then

    echo "/etc/passwd is a regular file"

fi

```

---

# 19. Bash `for` loops

A `for` loop repeats commands for each item in a list.

## 19.1 Basic loop

### Where to use it

Paste the entire block into a Bash terminal:

```bash

for name in Alice Bob Carol

do

    echo "Hello, $name"

done

```

### What each part does

- `for` starts the loop.

- `name` is the loop variable.

- `in Alice Bob Carol` provides the values.

- `do` starts the block of repeated commands.

- `$name` retrieves the current value.

- `done` ends the loop.

---

## 19.2 Number range

### Where to use it

Run this in a Bash terminal:

```bash

for number in {1..5}

do

    echo "$number"

done

```

### What it does

Repeats the `echo` command for the numbers 1 through 5.

---

## 19.3 Loop through files

### Where to use it

Run this inside a directory containing `.txt` files:

```bash

for file in *.txt

do

    echo "Found: $file"

done

```

### What it does

- `*.txt` is expanded to matching filenames.

- The loop processes each matching file.

- Quoting `"$file"` protects filenames containing spaces.

---

# 20. Bash `while` loops

A `while` loop repeats while its condition remains true.

## 20.1 Counter example

### Where to use it

Paste the entire block into a Bash terminal:

```bash

number=1

while [ "$number" -le 5 ]

do

    echo "$number"

    number=$((number + 1))

done

```

### What each part does

- `number=1` sets the starting value.

- `while` starts the loop.

- `[ "$number" -le 5 ]` checks whether the number is at most 5.

- `echo "$number"` prints the current number.

- `$((number + 1))` performs arithmetic.

- The result is assigned back to `number`.

- `done` ends the loop.

The increment is essential. Without it, the condition would remain true and the loop could continue indefinitely.

Press `Ctrl+C` to interrupt an accidental infinite loop.

---

## 20.2 Read a file line by line

### Where to use it

Run this in the directory containing `people.txt`:

```bash

while IFS= read -r line

do

    echo "Line: $line"

done < people.txt

```

### What it does

- `read -r line` reads one line at a time.

- `IFS=` helps preserve whitespace.

- `-r` prevents backslashes from being treated as escape characters.

- `< people.txt` supplies the file as standard input to the loop.

---

# 21. What are streams?

A stream is a flow of data entering or leaving a program.

Linux programs normally use three standard streams:

| Stream          | File descriptor | Purpose                     |
| --------------- | --------------: | --------------------------- |
| Standard input  |             `0` | Input received by a program |
| Standard output |             `1` | Normal program output       |
| Standard error  |             `2` | Error and diagnostic output |

## Standard input

Standard input is usually connected to the keyboard.

Example:

```bash

read name

```

The shell waits for you to type input.

## Standard output

Standard output is normally displayed in the terminal.

Example:

```bash

echo "Normal output"

```

## Standard error

Standard error is also normally displayed in the terminal, but it is a separate stream.

Example:

```bash

ls /directory-that-does-not-exist

```

The error message is written to standard error.

---

# 22. Stream redirection

Bash supports redirecting input, output, appended output, standard error, and file descriptors. 【1-47e823】

## 22.1 Redirect standard output

### Where to use it

Run this in a directory where you have permission to create files:

```bash

echo "Hello" > output.txt

```

### What it does

- `echo` writes `Hello` to standard output.

- `>` redirects standard output to `output.txt`.

- If the file does not exist, it is created.

- If it already exists, its previous contents are overwritten.

Check the result:

```bash

cat output.txt

```

---

## 22.2 Append standard output

### Where to use it

Run this in the directory containing `output.txt`:

```bash

echo "Second line" >> output.txt

```

### What it does

- `>>` appends output to a file.

- It does not replace the existing contents.

Check it:

```bash

cat output.txt

```

---

## 22.3 Redirect standard error

### Where to use it

Run this in a Linux terminal:

```bash

ls /directory-that-does-not-exist 2> errors.txt

```

### What it does

- `ls` fails because the directory does not exist.

- `2>` redirects file descriptor 2, standard error.

- The error is written into `errors.txt`.

Display it:

```bash

cat errors.txt

```

---

## 22.4 Redirect output and errors separately

### Where to use it

Run this in a Linux terminal:

```bash

ls /etc /directory-that-does-not-exist > output.txt 2> errors.txt

```

### What it does

- Valid listing output goes to `output.txt`.

- The error message goes to `errors.txt`.

- `>` redirects standard output.

- `2>` redirects standard error.

---

## 22.5 Redirect both streams into one file

### Where to use it

Run this in a Bash terminal:

```bash

ls /etc /directory-that-does-not-exist > all-output.txt 2>&1

```

### What it does

1. `> all-output.txt` sends standard output to the file.

2. `2>&1` sends standard error to the current destination of standard output.

3. Both streams are stored in `all-output.txt`.

Bash also supports this shorter form:

```bash

ls /etc /directory-that-does-not-exist &> all-output.txt

```

---

## 22.6 Redirect a file into standard input

### Where to use it

Run this in the directory containing `people.txt`:

```bash

sort < people.txt

```

### What it does

- `< people.txt` connects the file to standard input.

- `sort` reads from standard input.

- The sorted result is printed to the terminal.

---

# 23. Python demonstration of the three streams

This example demonstrates:

- Writing directly to a file

- Writing to standard output

- Writing to standard error

## Step 1: Create the Python program

### Where to use it

Run this block in a Linux terminal, inside a practice directory:

```bash

cat > streams_demo.py <<'PYTHON'

import sys

with open("direct_file.txt", "w") as file:

    file.write("This was written directly to a file.\n")

print("This is standard output.")

print("This is standard error.", file=sys.stderr)

PYTHON

```

### What it does

- Creates a file named `streams_demo.py`.

- `import sys` gives access to `sys.stderr`.

- `open(..., "w")` opens `direct_file.txt` for writing.

- The first message is written directly into `direct_file.txt`.

- The second message is written to standard output.

- The third message is written to standard error.

## Step 2: Run it normally

```bash

python3 streams_demo.py

```

### Expected terminal output

```text

This is standard output.

This is standard error.

```

The order may appear different depending on how the streams are buffered and displayed.

Check the directly written file:

```bash

cat direct_file.txt

```

---

## Step 3: Redirect only standard output

```bash

python3 streams_demo.py > stdout.txt

```

### What happens

- Standard output goes to `stdout.txt`.

- Standard error remains visible in the terminal.

- `direct_file.txt` is still written separately by Python.

Check:

```bash

cat stdout.txt

cat direct_file.txt

```

---

## Step 4: Redirect only standard error

```bash

python3 streams_demo.py 2> stderr.txt

```

### What happens

- Standard output remains in the terminal.

- Standard error goes to `stderr.txt`.

Check:

```bash

cat stderr.txt

```

---

## Step 5: Redirect the streams separately

```bash

python3 streams_demo.py > stdout.txt 2> stderr.txt

```

### What happens

- Standard output goes to `stdout.txt`.

- Standard error goes to `stderr.txt`.

- No program message should remain in the terminal.

- `direct_file.txt` is still created separately.

---

# 24. Pipes

A pipe connects the standard output of the command on the left to the standard input of the command on the right.

The pipe operator is:

```text

|

```

## 24.1 Basic example

### Where to use it

Run this in a Linux terminal:

```bash

printenv | grep '^PATH='

```

### What it does

1. `printenv` prints environment variables.

2. `|` sends that output to the next program.

3. `grep '^PATH='` displays the line beginning with `PATH=`.

The intermediate output is not saved unless you explicitly redirect or use `tee`.

---

## 24.2 Multiple-command pipeline

### Where to use it

Run this in the directory containing `people.txt`:

```bash

cut -d ':' -f 2 people.txt | sort | uniq -c

```

### What it does

1. `cut` extracts the second field.

2. `sort` groups identical field values.

3. `uniq -c` counts the adjacent repeated values.

Each command performs one focused task.

---

# 25. `tee`

`tee` copies standard input to standard output and one or more files. GNU Coreutils categorizes `tee` as a redirection utility. 【3-ae25d6】

## 25.1 Display and save output

### Where to use it

Run this in a directory where you have permission to create files:

```bash

echo "Hello" | tee saved-output.txt

```

### What it does

1. `echo` produces `Hello`.

2. The pipe sends it to `tee`.

3. `tee` displays it in the terminal.

4. `tee` also writes it to `saved-output.txt`.

Without `tee`, ordinary `>` redirection would save the output without displaying it.

---

## 25.2 Append using `tee`

### Where to use it

Run this in the directory containing `saved-output.txt`:

```bash

echo "Another line" | tee -a saved-output.txt

```

### What it does

- `-a` means append.

- The line is displayed.

- The line is added to the existing file.

---

## 25.3 Continue processing after `tee`

### Where to use it

Run this in the directory containing `people.txt`:

```bash

sort people.txt | tee sorted-people.txt | uniq

```

### What it does

1. `sort` sorts the contents.

2. `tee` saves a copy in `sorted-people.txt`.

3. The same sorted data continues through the pipe.

4. `uniq` prints unique adjacent lines.

---

# 26. Bash variables

## 26.1 Create a variable

### Where to use it

Run this in a Bash terminal:

```bash

course="Linux Administration"

```

### What it does

Creates a shell variable named `course`.

There must be no spaces around `=`.

Correct:

```bash

course="Linux Administration"

```

Incorrect:

```bash

course = "Linux Administration"

```

The incorrect form makes Bash interpret `course` as a command.

---

## 26.2 Use a variable

### Where to use it

Run this in the same terminal where you created the variable:

```bash

echo "$course"

```

### What it does

- `$course` expands to the value stored in the variable.

- `echo` displays that value.

- Double quotation marks preserve spaces inside the value.

Expected output:

```text

Linux Administration

```

A shell variable exists only in the current shell unless it is exported or saved in a startup file.

---

## 26.3 Remove a variable

### Where to use it

Run this in the same Bash terminal:

```bash

unset course

```

### What it does

Removes the variable named `course`.

Check it:

```bash

echo "$course"

```

It should produce an empty line.

---

# 27. Exporting variables

An exported variable is included in the environment inherited by commands started from the shell. 【1-47e823】

## 27.1 Create an ordinary shell variable

```bash

message="Hello"

```

### Where to use it

Run this in a Bash terminal.

Check it in the current shell:

```bash

echo "$message"

```

Now start a child Bash shell:

```bash

bash -c 'echo "$message"'

```

The child shell should not display the value because the variable was not exported.

---

## 27.2 Export the variable

```bash

export message

```

### What it does

Marks the existing `message` variable for export.

You can also create and export it in one step:

```bash

export message="Hello"

```

Test the child shell again:

```bash

bash -c 'echo "$message"'

```

Expected output:

```text

Hello

```

The child Bash process receives the exported variable.

---

## 27.3 Remove the variable

```bash

unset message

```

### What it does

Removes it from the current shell and from the environment passed to future child processes.

---

# 28. `env` and `printenv`

Both commands can be used to inspect environment variables.

## 28.1 Display the environment with `env`

### Where to use it

Run this in a Linux terminal:

```bash

env

```

### What it does

Displays the environment supplied to the `env` program.

The output usually contains many `NAME=value` lines.

---

## 28.2 Display the environment with `printenv`

### Where to use it

Run this in a Linux terminal:

```bash

printenv

```

### What it does

Displays environment variables.

---

## 28.3 Display one environment variable

### Where to use it

Run this in a Linux terminal:

```bash

printenv PATH

```

### What it does

Displays only the value of the exported variable named `PATH`.

You can also run:

```bash

echo "$PATH"

```

The difference is that `echo` displays a shell variable after Bash expands it, while `printenv PATH` asks `printenv` to retrieve that variable from its environment.

---

## 28.4 Give a variable to one command only

### Where to use it

Run this in a Bash terminal:

```bash

TEMP_VALUE="temporary" printenv TEMP_VALUE

```

### What it does

- Adds `TEMP_VALUE` to the environment of this one `printenv` process.

- It does not permanently export the variable in the current shell.

Check afterward:

```bash

printenv TEMP_VALUE

```

It should produce no output.

---

# 29. Important configuration variables

## 29.1 `PATH`

`PATH` contains directories that Bash searches when you enter a command without its full path.

Display it:

```bash

echo "$PATH"

```

### Where to use it

Run this in a Bash terminal.

The directories are separated by colons.

Display one directory per line:

```bash

printf '%s\n' "$PATH" | tr ':' '\n'

```

### What it does

- `printf` outputs the value.

- `tr ':' '\n'` replaces each colon with a newline.

Find the executable selected for a command:

```bash

command -v ls

```

### What it does

Displays the command or executable path Bash resolves for `ls`.

## Important warning

Do not replace `PATH` carelessly:

```bash

PATH="/my/directory"

```

That could prevent the shell from finding ordinary commands.

To add a directory while preserving the existing value:

```bash

export PATH="$HOME/bin:$PATH"

```

This adds `$HOME/bin` to the beginning of the search path.

---

## 29.2 `PS1`

`PS1` controls the appearance of the primary interactive Bash prompt.

Display the current value:

```bash

printf '%s\n' "$PS1"

```

### Where to use it

Run this in an interactive Bash terminal.

Temporarily change it:

```bash

PS1='[\t] \u@\h:\w\$ '

```

### What it does

- `\t` shows the current time.

- `\u` shows the username.

- `\h` shows the short hostname.

- `\w` shows the working directory.

- `\$` displays `$` for an ordinary user or `#` for root.

The change lasts only for the current shell unless saved in `.bashrc`.

---

## 29.3 `HISTFILE`

`HISTFILE` identifies the file in which Bash saves command history.

Display it:

```bash

echo "$HISTFILE"

```

### Where to use it

Run this in a Bash terminal.

A common value is:

```text

/home/username/.bash_history

```

Display your recent shell history:

```bash

history

```

Display only the final 10 history entries:

```bash

history | tail -n 10

```

Do not publish your complete history without reviewing it because it may contain private commands or accidentally entered sensitive values.

---

## 29.4 `HISTSIZE` and `HISTFILESIZE`

The instructions mention `HISTLEN`, but Bash commonly uses:

```bash

HISTSIZE

```

and:

```bash

HISTFILESIZE

```

Check all three names:

```bash

printf 'HISTSIZE=%s\n' "$HISTSIZE"

printf 'HISTFILESIZE=%s\n' "$HISTFILESIZE"

printf 'HISTLEN=%s\n' "$HISTLEN"

```

### What they mean

- `HISTSIZE` controls how many commands are retained in the in-memory history list.

- `HISTFILESIZE` controls the maximum history file size in lines.

- `HISTLEN` is not a standard Bash history variable and may be empty unless your environment defines it separately.

Temporarily change the in-memory history size:

```bash

HISTSIZE=2000

```

To make it persistent, place the assignment in `.bashrc`.

---

# 30. `.bashrc`

`.bashrc` is a Bash startup file commonly used for interactive shell configuration.

It can contain:

- Aliases

- Prompt configuration

- Shell options

- Functions

- Environment-related assignments

- Interactive command settings

## 30.1 List the file

### Where to use it

Run this in your home directory or use the full home-relative path:

```bash

ls -l ~/.bashrc

```

### What it does

- `~` refers to your home directory.

- `.bashrc` is a hidden file.

- `ls -l` displays its details.

---

## 30.2 Back it up

### Where to use it

Run this before editing `.bashrc`:

```bash

cp ~/.bashrc ~/.bashrc.backup

```

### What it does

Creates a backup named `.bashrc.backup`.

---

## 30.3 Edit it with Vim

### Where to use it

Run this in a Linux terminal:

```bash

vim ~/.bashrc

```

### What it does

Opens `.bashrc` in Vim.

For example, you could add:

```bash

PS1='[\t] \u@\h:\w\$ '

```

Inside Vim:

1. Press `G` to go to the last line.

2. Press `o` to open a new line and enter Insert mode.

3. Type the configuration.

4. Press `Esc`.

5. Type `:wq`.

6. Press Enter.

---

## 30.4 Apply changes

### Where to use it

Run this after saving `.bashrc`:

```bash

source ~/.bashrc

```

### What it does

Reads and executes `.bashrc` in the current shell.

Without this command, you would normally need to start another appropriate Bash session to observe the new settings.

---

# 31. `.profile`

`.profile` is a startup file traditionally associated with login-shell environment configuration.

It is commonly used for settings that should be established when logging in, such as environment-variable assignments.

## 31.1 Check whether it exists

### Where to use it

Run this in a Linux terminal:

```bash

ls -l ~/.profile

```

### What it does

Displays information about your `.profile` file if it exists.

---

## 31.2 View it without editing

```bash

less ~/.profile

```

### What it does

Opens `.profile` in a pager.

Press `q` to exit.

---

## 31.3 Edit it

```bash

vim ~/.profile

```

### Where to use it

Run this in a Linux terminal only when you need to change your own login configuration.

Back it up first:

```bash

cp ~/.profile ~/.profile.backup

```

## General distinction

- Use `.bashrc` mainly for interactive Bash behavior such as aliases and `PS1`.

- Use `.profile` mainly for login-time environment setup.

- A system may have additional files and may source one file from another, so inspect the existing files before editing them.

---

# 32. What is Vim?

Vim is a terminal-oriented text editor descended from the `vi` editing tradition.

Vim is **modal**, meaning that the same key can perform different actions depending on the current mode.

## Main modes

### Normal mode

Used for:

- Moving

- Deleting

- Copying

- Pasting

- Issuing editing commands

Press:

```text

Esc

```

to return to Normal mode.

### Insert mode

Used for typing text.

From Normal mode, press:

```text

i

```

to enter Insert mode before the cursor.

### Command-line mode

Used for commands such as saving and quitting.

From Normal mode, type:

```text

:

```

---

# 33. Essential Vim commands

| Command | Purpose |
|---|---|
| `h` | Move left |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right |
| `i` | Enter Insert mode |
| `a` | Insert after the cursor |
| `o` | Create a line below |
| `x` | Delete one character |
| `dd` | Delete a line |
| `yy` | Copy a line |
| `p` | Paste |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `/text` | Search forward |
| `n` | Next search result |
| `N` | Previous search result |
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit and discard unsaved changes |

## Safe practice

### Where to use it

Run this in a Linux terminal:

```bash

vim practice.txt

```

### What it does

Opens or creates `practice.txt`.

Practice sequence:

1. Press `i`.

2. Type some text.

3. Press `Esc`.

4. Type `:wq`.

5. Press Enter.

Display the result:

```bash

cat practice.txt

```

---

# 34. Run the Vim tutorial

### Where to use it

Run this in a proper Linux terminal:

```bash

vimtutor

```

### What it does

Starts an interactive tutorial for learning basic Vim commands.

Follow the instructions inside the tutorial in order.

Do not simply read the examples. Perform the requested edits.

The tutorial uses a temporary practice copy, so the original lesson is not overwritten.

---

# 35. Complete practice sequence

Run these commands in a Linux terminal.

## Manual pages

```bash

man man

man passwd

man 1 passwd

man 5 passwd

man -k passwd

```

## Pages and file listing

```bash

man ls

ls

ls -la

ls -lh

ls -ltr

less /etc/passwd

```

## File sections and searching

```bash

head -n 5 /etc/passwd

tail -n 5 /etc/passwd

grep -n "root" /etc/passwd

grep -E "bash|nologin" /etc/passwd

```

## Create practice data

```bash

cat > people.txt <<'EOF'

Alice:Security:90

Bob:Linux:75

Carol:Security:85

Bob:Linux:75

David:Networking:80

EOF

```

## Process the data

```bash

cut -d ':' -f 1 people.txt

awk -F ':' '{print $1, $3}' people.txt

sed 's/Linux/Linux Administration/' people.txt

sort people.txt

sort people.txt | uniq

sort people.txt | uniq -c

cut -d ':' -f 2 people.txt | sort | uniq -c

```

## Test streams

```bash

echo "Normal output" > output.txt

echo "Another line" >> output.txt

ls /does-not-exist 2> errors.txt

cat output.txt

cat errors.txt

```

## Test pipes and `tee`

```bash

printenv | grep '^PATH='

sort people.txt | tee sorted-people.txt | uniq

```

## Test variables

```bash

course="Linux Administration"

echo "$course"

export course

printenv course

bash -c 'echo "$course"'

unset course

```

## Inspect configuration variables

```bash

echo "$PATH"

printf '%s\n' "$PS1"

echo "$HISTFILE"

echo "$HISTSIZE"

echo "$HISTFILESIZE"

```

## Inspect startup files

```bash

ls -la ~/.bashrc ~/.profile

less ~/.bashrc

less ~/.profile

```

## Start the Vim tutorial

```bash

vimtutor

```