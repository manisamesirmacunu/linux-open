Use manual pages when needed.

- What is the difference between `man 1 passwd` and `man 5 passwd`? Why can the same name appear in different manual sections?
The manual is divided into sections.

|Section|Contents|
|---|---|
|1|User commands|
|2|System calls|
|3|Library functions|
|4|Devices|
|5|File formats/configuration files|
|6|Games|
|7|Miscellaneous|
|8|System administration commands|

### `man 1 passwd`

Shows the manual page for the **passwd command**, which changes a user's password.

```
passwd
```

### `man 5 passwd`

Shows the manual page for the **/etc/passwd file format**.

```
cat /etc/passwd
```

### Why can the same name appear in different sections?

Because different things can have the same name.

Example:

```
man printf
```

might be ambiguous because:

```
man 1 printf
```

describes the command,

while

```
man 3 printf
```

describes the C library function.

The section number tells `man` which one you want.

- You pipe into `head`, `grep` or `tail` to inspect the output of a command, however (part of) the output appears "unfiltered": how do you explain that? Why does it happen?

```
command | grep error
```

You expect only matching lines, but other text still appears.

### Explanation

Many programs write messages to **standard error (stderr)** instead of **standard output (stdout)**.

A normal pipe only connects stdout.

```
stdout ──► pipe ──► grep

stderr ──► terminal
```

So error messages bypass the pipe and appear directly on the screen.
### Example

```
ls existing missing | grep txt
```

Output:

```
ls: cannot access 'missing': No such file or directory
```

The error message was sent to stderr, not through grep.

To filter both:

```
ls existing missing 2>&1 | grep missing
```

- What does a pipe connect? Does `command | grep pattern` normally filter the command's error messages too?

A pipe connects:

```
stdout of command

↓

stdin of next command
```

Example:

```
command | grep pattern
```

means:

```
command stdout ─► grep stdin
```

### Are error messages filtered?

Normally, **no**.

Because stderr is separate.

```
stdout ─► grep

stderr ─► terminal
```

To include stderr:

```
command 2>&1 | grep pattern
```

Now stdout and stderr both go through grep.

- Why might `uniq` leave repeated lines in its output? When would you put `sort` before it?

`uniq` only removes **adjacent** duplicates.

Example:

Input:

```
apple
banana
apple
```

Run: `uniq`

Output:

```
apple
banana
apple
```

Nothing removed because duplicates are not next to each other.

### Common solution

```
sort file | uniq
```

After sorting:

```
apple
apple
banana
```

Then:

```
apple
banana
```

Use `sort` before `uniq` whenever duplicate lines may be scattered throughout the file.

- Explain what standard input, standard output, and standard error are.

Every process starts with three standard streams.

|Name|Number|Purpose|
|---|---|---|
|stdin|0|Input to program|
|stdout|1|Normal output|
|stderr|2|Error messages|

Example:

```
cat
```
- Reads from stdin (keyboard)
- Writes to stdout (screen)

Example:

```
ls missing
```

- Error sent to stderr

The separation allows redirecting normal output without losing errors.

- What is the difference between `>`, `>>`, and `2>`? What happens to an existing destination file in each case?

`>` redirects `stdout` and overwrites file.

```
echo hello > file.txt
```

If file exists:

```
old content
```

becomes

```
hello
```

Everything is replaced.

`>>` appends to `stdout`.

```
echo "hello" >> file.txt
```

Existing content stays.

```
old content
hello
```

`2>` redirects stderr.

```
ls missing 2> errors.txt
```

Error goes into `errors.txt`.

Existing file behavior:

|Operator|Effect|
|---|---|
|`>`|Creates or overwrites|
|`>>`|Creates or appends|
|`2>`|Creates or overwrites error file|

- What is the difference between a shell variable and an environment variable? What does `export` change?

**Shell variable**: Exists only in the current shell.

```
a=1
```

Current shell sees it.

Child processes do not.

**Environment variable**: Inherited by child processes.

```
export a=1
```

Now subprocesses can use it.

Example:

```
bash
```

New shell receives `a`.

	What does export change?

It marks a shell variable for inclusion in the shell's environment, making it visible to child processes, making a shell variable an environment variable.

- Compare `a=1`, `export a=1`, and `a=1 printenv a`. Which makes the value available to a child process, and for how long?

```
a=1
```
Creates shell variable only.

Current shell sees it, children do not.

```
export a=1
```
Creates environment variable.

Current shell sees it, children also see it.

Until:

```
unset a # completely removes the variable and its value from memory.
```

or shell exits.

```
a=1 printenv a
```

Temporary environment variable.

Equivalent idea:

```
Run printenv with a=1 in its environment
```

Current command sees it but after the command finishes, the variable disappears.

Current shell is unchanged.

- Why is `printenv | grep a` an unreliable way to check specifically for a variable named `a`? What would you use instead?

Because grep searches for the letter **a anywhere**.

Example:

```
PATH=...
LANG=en_US
JAVA_HOME=...
```

All contain `a`.

So:

```
printenv | grep a
```

matches many variables.

### Better methods

Exact match:

```
printenv a
```
- `printenv a` prints the value of the environment variable `a` to the screen, or outputs nothing if `a` is not exported or does not exist.

or

```
env | grep '^a='
```

The `^a=` ensures the variable name is exactly `a`.

- Explain what the `PATH` variable affects and why/for what we use it.

`PATH` tells the shell where to look for executables.

Example:

```
PATH=/usr/bin:/bin:/usr/local/bin
```

When you type:

```
ls
```

the shell searches:

```
/usr/bin/ls
/bin/ls
/usr/local/bin/ls
```

until it finds one.

Without PATH you'd need:

```
/usr/bin/ls
```

every time.

### Why useful?

- Convenience
- Lets custom programs be run by name
- Allows system-wide command discovery

View PATH:

```
echo $PATH
```

- What is the difference between `.bashrc` and `.profile`? How does the type of Bash session affect which startup files are read?

`.profile` is read once when you log into your system (a login shell), while `.bashrc` is read every time you open a new terminal window (an interactive non-login shell).

Because Bash treats login sessions and regular terminal windows differently, putting settings in the wrong file can prevent them from loading—or cause them to run multiple times unnecessarily.

`.profile` is read by a **login shell**.

Examples:

- Logging in on a text console
- SSH login
- Initial desktop login

Usually is used for PATH changes, environment variables, and startup environment.

**WHY IT MATTERS**: Exported variables are inherited by all child windows automatically, so they only need to be set once.

`.bashrc` is read by an **interactive non-login Bash shell**.

Examples:

```
bash
```

opened inside an existing session.

Usually contains aliases, shell options, prompt settings, and functions.

**WHY IT MATTERS**: Aliases and functions are not inherited by child shells, so they must be reloaded in every new window.

### Which gets read?

|Session Type|Reads|
|---|---|
|Login shell|`.profile`|
|Interactive non-login shell|`.bashrc`|
|Non-interactive shell (scripts)|Usually neither|
|Login Bash configured to source `.bashrc`|Both|

A common setup is:

```
# in .profile
if [ -f ~/.bashrc ]; then
	. ~/.bashrc

fi
```

so login shells also load `.bashrc`.

### Short exam-style summary

- `man 1 passwd` = passwd command; `man 5 passwd` = `/etc/passwd` file format.
- Pipes connect stdout of one command to stdin of another.
- Error messages usually use stderr and bypass pipes.
- `uniq` removes only adjacent duplicates; use `sort | uniq` to remove all duplicates.
- stdin = input, stdout = normal output, stderr = error output.
- `>` overwrite stdout, `>>` append stdout, `2>` redirect stderr.
- Shell variables are local; environment variables are inherited by child processes.
- `export` makes a variable part of the environment.
- `a=1` local variable; `export a=1` inherited by children; `a=1 printenv a` temporary for one command.
- `printenv | grep a` matches many variables; use `printenv a` or `grep '^a='`.
- `PATH` determines where commands are searched for.
- `.profile` is for login shells; `.bashrc` is for interactive non-login shells.