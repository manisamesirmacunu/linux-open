## Permissions script

Write an executable Bash script at:

```
/home/hulyao/ics0021/05/homework-permissions.sh
```

The script must accept exactly two arguments:

```
./homework-permissions.sh PERMISSIONS_FILE DIRECTORY
```

`PERMISSIONS_FILE` contains one filename and one octal mode per line:

```
file1.txt 644
file2.txt 600
```

For each line, the script must set the requested permissions on the corresponding file inside `DIRECTORY`.

The script must:

- print an error and exit with a non-zero status when the required arguments are missing;
- report (print) a missing target file by name (the error message must contain the filename) and continue processing the remaining lines;
- finish successfully when valid files were processed even if some listed target files were missing.
## Answer

1. Shebang & Argument Validation
```

#!/bin/bash

# Check that exactly 2 arguments are provided
if [ "$#" -ne 2 ]; then
    echo "Usage: $0 PERMISSIONS_FILE DIRECTORY" >&2
    exit 1
fi

```

-  `#!/bin/bash`: Tells Linux to execute the script using Bash.
- `"$#"`: Holds the total number of arguments passed when running the script.
- `-ne 2`: Checks if that count is **n**ot **e**qual to 2.
- `echo ... >&2`: Prints a usage guide to standard error (`>&2`) instead of standard output.
- `$0`: Bash sets `$0` to the exact **command or path used to invoke the script**, rather than strictly just the bare filename (e.g. `./homework-permissions.sh, or ./grader.sh`).
- `exit 1`: Stops the script immediately and returns exit code `1` to signal an error.

2. Assigning Positional Arguments

```

permissions_file="$1"
directory="$2"

```

When you run `./homework-permissions.sh perms.txt /var/www` (PERMISSIONS_FILE DIRECTORY), Bash assigns your inputs to numbered variables:

- **`$1` (`permissions_file`)**: The first argument—the path to the text file containing your list of filenames and permissions.
- **`$2` (`directory`)**: The second argument—the path to the folder holding the files you want to modify.

3. Reading the Permissions File Line-by-Line

```

while read -r filename mode; do
    ...
done < "$permissions_file"

```

- `read -r filename mode`: Splits each line by whitespace into two variables: the first word goes into `filename`, and the second goes into `mode`. The `-r` flag prevents backslashes (`\`) from being treated as escape characters.
- `< "$permissions_file"`: Redirects the contents of your permissions file into the `while` loop so it reads one line at a time.
- `mode` is a generic placeholder (variable name) that holds the permission numbers (`644`, `600`), while `filename` is the placeholder that holds `file1.txt` and `file2.txt`.
- Every `while` loop in Bash must be wrapped between `do` and `done`.
- The `<` symbol is **input redirection**. Placing `< "$permissions_file"` right after `done` tells Bash to connect that file as the input source for the whole `while` loop.
- **Example input file (`perms.txt`):**

    ```
    
    file1.txt 644
    file2.txt 600
    
    ```
    On line 1, `filename` becomes `index.html` and `mode` becomes `644`.

4. Checking File Existence & Applying Permissions

```

    target_file="$directory/$filename"

    if [ ! -e "$target_file" ]; then
        echo "Error: file '$filename' not found"
        continue
    fi

    chmod "$mode" "$target_file"

```

- `target_file="$directory/$filename"`: Combines the directory path and filename into a full path (e.g., `/var/www/index.html`).
- `[ ! -e "$target_file" ]`: Tests whether `target_file` does **not** (`!`) **e**xist (`-e`).
- `continue`: If the file is missing, it prints an error and skips straight to the next line in the file without running `chmod`.
- `chmod "$mode" "$target_file"`: Applies the permission mode (e.g., `chmod 644 /home/hulyao/ics0021/05/file1.txt`).

5. Clean Exit

```
exit 0
```

- Exits the script cleanly with status code `0`, telling the system the script finished without critical failures.

6. Make the Script Executable

```
chmod +x /home/hulyao/ics0021/05/homework-permissions.sh
```

Make the script executable and commit and push it to GitLab.

P.S. both stderr and stdout work fine for printing errors, from the grader's perspective; but in real life, please use either proper logging interfaces (e.g. `logger`) or the right stream (i.e. `stderr`).

## Watch Out

- **Missing trailing newline:** In Bash, `while read` ignores the very last line of a file if it doesn't end with a newline character (`\n`).
- **Blank lines or comments:** Empty lines or `#` comments in the permissions file will trigger false `"file '' not found"` errors unless filtered out.
- **Input file validation:** The script checks if the target files exist, but doesn't check if `$permissions_file` itself exists before trying to read it.

## Full Script 

```

#!/bin/bash

# Check that exactly 2 arguments are provided

if [ "$#" -ne 2 ]; then

    echo "Usage: $0 PERMISSIONS_FILE DIRECTORY" >&2

    exit 1

fi

permissions_file="$1"

directory="$2"

# Read permissions file line by line

while read -r filename mode
do
    target_file="$directory/$filename"

    # Check if target file exists

    if [ ! -e "$target_file" ]; then

        echo "Error: file '$filename' not found"

        continue

    fi

    # Set permissions

    chmod "$mode" "$target_file"

done < "$1"

exit 0

```

## Anacron

Add an entry to `/etc/anacrontab` that runs the script at least once every day. Make it execute once a day, choose any delay in minutes and a unique job identifier, and run it with `/home/hulyao/ics0021/05/sample.txt` as the permissions file and `/home/hulyao/ics0021/05/files` as the target directory.
## Anacron Answer

**Anacron syntax** is: `period delay job-identifier command`

```

# period delay job-identifier command
1 5 anacron.perms /home/hulyao/ics0021/05/homework-permissions.sh /home/hulyao/ics0021/05/sample.txt /home/hulyao/ics0021/05/files     

```

- Why script, permissions file, and directory in order for the anacron syntax?

Because, your script expects `./homework-permissions.sh PERMISSIONS_FILE DIRECTORY`, given that inside your script, there is `permissions_file="$1"` and `directory="$2"`. Which means that the first argument is the permissions file and the second argument is the target directory. If it was, for example, `./homework-permissions.sh DIRECTORY PERMISSIONS_FILE`, it would be script, directory, and permission file in order.

```

vim /etc/anacrontab

```

## Checking Result 

```

grep anacron.daily /etc/anacrontab

```
