## 1. What the instructions want from us

Complete the work on the course VM using:

```text

~/ics0021/09/kaev.zip

```

You need to:

1. Extract the ZIP into:

```text

~/ics0021/09/kaev/

```

2. Create:

   - An uncompressed archive: `kaev.tar`

   - A gzip-compressed archive: `kaev.tar.gz`

3. Confirm both archives are readable and contain the complete dataset.

4. Use `time` to measure transfers with:

   - `cp` for all three archives

   - `rsync` for all three archives

5. Transfer each archive from the VM to your computer and back with `rsync`.

6. Record clearly labeled results in:

```text

~/ics0021/09/benchmarks.txt

```

7. Commit and push **only**:

```text

09/benchmarks.txt

```

Keep the ZIP, extracted directory, and generated archives on the VM for grading.

> [!important]

> Do not enable rsync compression. Therefore, do not use `rsync -z`.

>

> Do not delete `kaev.zip`, `kaev/`, `kaev.tar`, or `kaev.tar.gz`.

---

# 2. Go to the homework directory

## Run on the course VM

```bash

cd ~/ics0021/09

```

## What it does

Moves into the homework directory.

Confirm:

```bash

pwd

ls -lh

```

- `pwd` shows the current directory.

- `ls -lh` lists files with human-readable sizes.

Check the ZIP:

```bash

unzip -t kaev.zip

```

## What it does

Tests whether the ZIP archive is readable without extracting it.

The final output should indicate that no errors were detected.

---

# 3. Extract the ZIP into `kaev`

Make sure an old extraction will not be mixed with the new one:

```bash

ls -ld kaev 2>/dev/null

```

If `kaev` does not already contain required work, create it:

```bash

mkdir -p kaev

```

Extract:

```bash

unzip kaev.zip -d kaev

```

## What it does

- `unzip` extracts the ZIP.

- `-d kaev` selects `kaev` as the destination directory.

Check the result:

```bash

find kaev -type f | head

```

## What it does

Shows the first few extracted regular-file paths.

Count the extracted files:

```bash

find kaev -type f | wc -l

```

Record this number temporarily because it will help verify the tar archives.

---

# 4. Create the uncompressed tar archive

Run from:

```text

~/ics0021/09

```

```bash

tar -cf kaev.tar kaev

```

## What it does

- `tar` creates or reads tar archives.

- `-c` means create.

- `-f kaev.tar` gives the output archive name.

- `kaev` is the directory placed into the archive.

GNU tar supports creating, listing, and extracting archive contents. 【1-65dd0c】【2-41b3aa】

Check its size:

```bash

ls -lh kaev.tar

```

---

# 5. Create the gzip-compressed tar archive

```bash

tar -czf kaev.tar.gz kaev

```

## What it does

- `-c` creates an archive.

- `-z` compresses it with gzip.

- `-f kaev.tar.gz` sets the archive filename.

- `kaev` is the complete directory being archived.

Check both sizes:

```bash

ls -lh kaev.tar kaev.tar.gz

```

The compressed archive must be smaller than `kaev.tar`.

Check exact byte sizes:

```bash

stat -c '%n %s bytes' kaev.tar kaev.tar.gz

```

---

# 6. Verify that both archives are readable

Test the uncompressed archive:

```bash

tar -tf kaev.tar >/dev/null

echo "kaev.tar status: $?"

```

Test the compressed archive:

```bash

tar -tzf kaev.tar.gz >/dev/null

echo "kaev.tar.gz status: $?"

```

## What the commands do

- `-t` lists archive contents.

- `-f` selects an archive.

- `-z` reads gzip compression.

- `>/dev/null` hides the long file listing.

- Exit status `0` means the command succeeded.

Both status values should be:

```text

0

```

---

# 7. Verify that the contents are complete

Count regular files in the extracted dataset:

```bash

find kaev -type f | wc -l

```

Count regular-file entries in `kaev.tar`:

```bash

tar -tf kaev.tar | grep -v '/$' | wc -l

```

Count regular-file entries in `kaev.tar.gz`:

```bash

tar -tzf kaev.tar.gz | grep -v '/$' | wc -l

```

## What it does

- `tar -t` lists archive entries.

- `grep -v '/$'` excludes directory entries ending in `/`.

- `wc -l` counts the remaining entries.

All three counts should match.

For a stronger check, extract test copies:

```bash

rm -rf /tmp/kaev-tar-test /tmp/kaev-targz-test

mkdir /tmp/kaev-tar-test /tmp/kaev-targz-test

tar -xf kaev.tar -C /tmp/kaev-tar-test

tar -xzf kaev.tar.gz -C /tmp/kaev-targz-test

diff -qr kaev /tmp/kaev-tar-test/kaev

diff -qr kaev /tmp/kaev-targz-test/kaev

```

## What it does

- Extracts each archive into a temporary test directory.

- `diff -qr` compares the original and test copies recursively.

- No output means no differences were found.

---

# 8. Prepare `benchmarks.txt`

Run on the course VM:

```bash

printf '# Week 9 transfer benchmarks\n\n' > benchmarks.txt

```

## What it does

Creates or overwrites `benchmarks.txt` with a heading.

Unlike the archive files, this text file must be committed.

---

# 9. Benchmark `cp` for `kaev.zip`

Create a temporary destination:

```bash

mkdir -p /tmp/week9-cp

```

Run:

```bash

{

    echo "=== cp: kaev.zip ==="

    time cp kaev.zip /tmp/week9-cp/kaev.zip

    echo

} 2>&1 | tee -a benchmarks.txt

```

## What it does

- `echo` labels the result.

- `time` measures the `cp` command.

- `cp` copies the ZIP into `/tmp/week9-cp`.

- `2>&1` combines timing output and normal output.

- `tee -a` displays and appends the result to `benchmarks.txt`.

The output includes:

```text

real

user

sys

```

---

# 10. Benchmark `cp` for `kaev.tar`

Remove the previous destination copy:

```bash

rm -f /tmp/week9-cp/kaev.tar

```

Measure:

```bash

{

    echo "=== cp: kaev.tar ==="

    time cp kaev.tar /tmp/week9-cp/kaev.tar

    echo

} 2>&1 | tee -a benchmarks.txt

```

---

# 11. Benchmark `cp` for `kaev.tar.gz`

```bash

rm -f /tmp/week9-cp/kaev.tar.gz

```

Measure:

```bash

{

    echo "=== cp: kaev.tar.gz ==="

    time cp kaev.tar.gz /tmp/week9-cp/kaev.tar.gz

    echo

} 2>&1 | tee -a benchmarks.txt

```

Confirm the copies:

```bash

ls -lh /tmp/week9-cp

```

At this point, `benchmarks.txt` contains three clearly labeled `cp` measurements.

---

# 12. Prepare for rsync measurements

## Run on your personal computer

Open a terminal that supports `rsync`.

Create a local destination:

```bash

mkdir -p ~/week9-rsync

cd ~/week9-rsync

```

Create a local timing file:

```bash

printf '# rsync measurements\n\n' > week9-rsync-benchmarks.txt

```

You need the VM's SSH address:

```text

UNI_ID@VM_ADDRESS

```

Replace:

- `UNI_ID` with your university ID

- `VM_ADDRESS` with the course VM hostname or SSH alias

If your SSH configuration has a VM alias, you may use:

```text

VM_ALIAS:

```

instead.

---

# 13. Pull `kaev.zip` from the VM with rsync

## Run on your personal computer

```bash

rm -f kaev.zip

{

    echo "=== rsync VM to personal computer: kaev.zip ==="

    time rsync -a --info=progress2 \

    UNI_ID@VM_ADDRESS:~/ics0021/09/kaev.zip \

    ./kaev.zip

    echo

} 2>&1 | tee -a week9-rsync-benchmarks.txt

```

## What it does

- `rsync` transfers the file.

- `-a` preserves common metadata and copies recursively when needed.

- `--info=progress2` displays overall progress.

- The remote path is the source.

- `./kaev.zip` is the local destination.

- `time` measures the transfer.

Do not add `-z` or `--compress`.

---

# 14. Pull `kaev.tar` from the VM

```bash

rm -f kaev.tar

{

    echo "=== rsync VM to personal computer: kaev.tar ==="

    time rsync -a --info=progress2 \

    UNI_ID@VM_ADDRESS:~/ics0021/09/kaev.tar \

    ./kaev.tar

    echo

} 2>&1 | tee -a week9-rsync-benchmarks.txt

```

---

# 15. Pull `kaev.tar.gz` from the VM

```bash

rm -f kaev.tar.gz

{

    echo "=== rsync VM to personal computer: kaev.tar.gz ==="

    time rsync -a --info=progress2 \

    UNI_ID@VM_ADDRESS:~/ics0021/09/kaev.tar.gz \

    ./kaev.tar.gz

    echo

} 2>&1 | tee -a week9-rsync-benchmarks.txt

```

Confirm:

```bash

ls -lh kaev.zip kaev.tar kaev.tar.gz

```

These are the three required rsync archive measurements.

---

# 16. Transfer each archive back to the VM

The assignment also asks you to send each one back.

Use temporary filenames so the original grading archives are not overwritten.

## Return `kaev.zip`

```bash

{

    echo "=== rsync personal computer to VM: kaev.zip ==="

    time rsync -a --info=progress2 \

    ./kaev.zip \

    UNI_ID@VM_ADDRESS:/tmp/week9-return-kaev.zip

    echo

} 2>&1 | tee -a week9-rsync-benchmarks.txt

```

## Return `kaev.tar`

```bash

{

    echo "=== rsync personal computer to VM: kaev.tar ==="

    time rsync -a --info=progress2 \

    ./kaev.tar \

    UNI_ID@VM_ADDRESS:/tmp/week9-return-kaev.tar

    echo

} 2>&1 | tee -a week9-rsync-benchmarks.txt

```

## Return `kaev.tar.gz`

```bash

{

    echo "=== rsync personal computer to VM: kaev.tar.gz ==="

    time rsync -a --info=progress2 \

    ./kaev.tar.gz \

    UNI_ID@VM_ADDRESS:/tmp/week9-return-kaev.tar.gz

    echo

} 2>&1 | tee -a week9-rsync-benchmarks.txt

```

These additional measurements demonstrate both transfer directions.

---

# 17. Copy the rsync results to the VM

## Run on your personal computer

```bash

rsync -a week9-rsync-benchmarks.txt \

UNI_ID@VM_ADDRESS:~/ics0021/09/

```

## What it does

Copies the local benchmark text file to the VM.

This extra transfer does not need to be included as one of the six required archive benchmarks.

---

# 18. Add the rsync results to `benchmarks.txt`

## Return to the course VM

```bash

cd ~/ics0021/09

cat week9-rsync-benchmarks.txt >> benchmarks.txt

```

## What it does

Appends the rsync measurements to the report.

Review:

```bash

cat benchmarks.txt

```

The report should clearly contain at least:

```text

cp: kaev.zip

cp: kaev.tar

cp: kaev.tar.gz

rsync: kaev.zip

rsync: kaev.tar

rsync: kaev.tar.gz

```

It may also include the three return-transfer timings.

---

# 19. If your computer cannot run rsync

The assignment permits rsync between two VM locations.

Run on the course VM:

```bash

mkdir -p /tmp/week9-rsync

```

Example for the ZIP:

```bash

rm -f /tmp/week9-rsync/kaev.zip

{

    echo "=== rsync on VM: kaev.zip ==="

    time rsync -a --info=progress2 \

    ~/ics0021/09/kaev.zip \

    /tmp/week9-rsync/kaev.zip

    echo

} 2>&1 | tee -a ~/ics0021/09/benchmarks.txt

```

Repeat with `kaev.tar` and `kaev.tar.gz`.

Do not use rsync compression.

---

# 20. Reflection: `mv` versus copying

If source and destination are on the same filesystem, `mv` can often rename the directory entry without copying all file data.

If moving to another filesystem, the data generally needs to be copied to the destination and removed from the source afterward, so it can take much longer.

Check filesystems with:

```bash

findmnt -T ~/ics0021/09/kaev.tar

findmnt -T /tmp

```

## What it does

`findmnt -T` reports the filesystem containing the given path.

You can also compare device IDs:

```bash

stat -c '%d %n' ~/ics0021/09 /tmp

```

If the device numbers differ, the paths are on different filesystems.

Do not move the required archives away from their grading location.

---

# 21. Verify the final required files

Run on the course VM:

```bash

cd ~/ics0021/09

ls -lh kaev.zip kaev.tar kaev.tar.gz benchmarks.txt

```

Test both tar archives again:

```bash

tar -tf kaev.tar >/dev/null &&

echo "OK: kaev.tar is readable"

tar -tzf kaev.tar.gz >/dev/null &&

echo "OK: kaev.tar.gz is readable"

```

Confirm compression made it smaller:

```bash

if [ "$(stat -c %s kaev.tar.gz)" -lt "$(stat -c %s kaev.tar)" ]; then

    echo "OK: kaev.tar.gz is smaller"

else

    echo "ERROR: kaev.tar.gz is not smaller"

fi

```

---

# 22. Check what Git will include

```bash

cd ~/ics0021

git status --short

```

The intended submission is:

```text

09/benchmarks.txt

```

Check that ignored artifacts really are ignored:

```bash

git check-ignore -v \

09/kaev.zip \

09/kaev \

09/kaev.tar \

09/kaev.tar.gz

```

## What it does

Shows which ignore rule excludes each artifact.

Do not force-add them with `git add -f`.

---

# 23. Commit and push only `benchmarks.txt`

```bash

git add 09/benchmarks.txt

git status

```

Ensure the ZIP, extracted directory, and archives are not staged.

Commit:

```bash

git commit -m "Add Week 9 transfer benchmarks"

```

Push:

```bash

git push

```

## What the commands do

- `git add` stages only the report.

- `git commit` records it locally.

- `git push` uploads it to GitLab.

---

# 24. If large artifacts were accidentally committed

Before pushing, inspect the latest commit:

```bash

git show --stat --oneline HEAD

```

If the latest commit accidentally includes the large artifacts:

```bash

git reset --soft HEAD~1

```

## What it does

Removes the latest commit while keeping its changes staged and present on disk.

Unstage everything:

```bash

git reset

```

Then stage only:

```bash

git add 09/benchmarks.txt

git commit -m "Add Week 9 transfer benchmarks"

```

Do not run the reset commands unless your latest local commit actually contains the unwanted artifacts.

---

# 25. Check automated feedback

```bash

cat ~/ics0021/09/feedback.txt

```

If it does not exist:

```bash

cat ~/week9-feedback.txt

```

Do not delete the ZIP, extracted directory, or generated archives after checking feedback.

---

# 26. Final checklist

- [ ] `kaev.zip` remains on the VM.

- [ ] The dataset was extracted into `09/kaev/`.

- [ ] `09/kaev.tar` exists and is readable.

- [ ] `09/kaev.tar.gz` exists and is readable.

- [ ] Both archives contain the complete dataset.

- [ ] `kaev.tar.gz` is smaller than `kaev.tar`.

- [ ] `cp` was timed for all three archives.

- [ ] `rsync` was timed for all three archives.

- [ ] Rsync compression was not enabled.

- [ ] Archives transferred to the personal computer and back, or the permitted VM-only alternative was used.

- [ ] Every result is clearly labeled in `09/benchmarks.txt`.

- [ ] Only `09/benchmarks.txt` was committed.

- [ ] The commit was pushed to GitLab.

- [ ] The ZIP, extracted directory, and tar archives remain on the VM.