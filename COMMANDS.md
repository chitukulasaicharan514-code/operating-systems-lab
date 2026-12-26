# Operating Systems Lab: complete code and command guide

Use Linux Bash (Ubuntu/WSL or your college Linux terminal) and Python 3. Run commands in order, in a fresh practice workspace. Capture your own terminal outputs for your record. Commands create and modify practice files under ~/os-lab. Do not execute this whole guide as one script.

For man and top, press q to exit. After fg, press Ctrl+Z before running jobs and bg. Complete the sleep exercise within 120 seconds. At rm -i prompts, confirm only the disposable file shown. If cal is unavailable, record that observation.

## Experiment 1: Linux commands

```bash
whoami
pwd
bash --version
python3 --version
```

```bash
mkdir -p ~/os-lab/s1
cd ~/os-lab/s1
pwd
mkdir notes backup
cd notes
pwd
cd ..
ls
cd /
pwd
cd ~/os-lab/s1
```

```bash
touch notes/a.txt
printf "Linux\nShell\nOS\n" > notes/a.txt
cp notes/a.txt backup/a.txt
mv notes/a.txt notes/report.txt
ls -l notes backup
cat notes/report.txt
mkdir empty
rmdir empty
rm -i backup/a.txt
```

```bash
man ls
```

```bash
cd ~/os-lab/s1
cat notes/report.txt
more notes/report.txt
head -n 2 notes/report.txt
tail -n 1 notes/report.txt
```

```bash
date
cal
who
whoami
echo "Hello OS"
clear
history
wc -l notes/report.txt
sort notes/report.txt
grep -n Shell notes/report.txt
find . -name "*.txt"
```

```bash
cd ~/os-lab/s1
date > log.txt
echo "Session 1 Completed" >> log.txt
cat log.txt
wc -l < log.txt
grep -n Shell notes/report.txt | wc -l
ls missing-file.txt 2> error.txt
cat error.txt
```

Capture the commands and actual output before clearing the screen.

## Experiment 2: Permissions and processes

```bash
mkdir -p ~/os-lab/s2
cd ~/os-lab/s2
printf "Permission demo\n" > access.txt
ls -l access.txt
chmod u=rw,g=r,o= access.txt
ls -l access.txt
chmod 640 access.txt
ls -l access.txt
```

```bash
chmod u+x access.txt
chmod go-w access.txt
chmod 600 access.txt
ls -l access.txt
```

```bash
cd ~/os-lab/s2
id
ls -l access.txt
chown "$(id -un):$(id -gn)" access.txt
ls -l access.txt
```

```bash
(umask 022; mkdir -p mask022; touch mask022/new.txt;
 ls -ld mask022; ls -l mask022/new.txt)
(umask 077; mkdir -p mask077; touch mask077/new.txt;
 ls -ld mask077; ls -l mask077/new.txt)
```

```bash
ps
ps -f
top
```

```bash
sleep 120 &
jobpid=$!
ps -p "$jobpid"
jobs -l
fg
```

After `fg`, press **Ctrl+Z**, then run:

```bash
jobs
bg
jobs
kill "$jobpid"
wait "$jobpid"
jobs
```

Capture the commands and actual output before clearing the screen.

## Experiment 3: Python execution

```bash
python3 process_demo.py
```

```bash
cd ~/os-lab/s3
printf "Linux\nOperating Systems\n" > source.txt
python3 copy_demo.py source.txt destination.txt
cat destination.txt
cmp source.txt destination.txt && echo "Files match"
```

```bash
python3 copy_demo.py missing.txt another.txt
echo $?
python3 copy_demo.py source.txt destination.txt
echo $?
python3 copy_demo.py
echo $?
```

Capture the commands and actual output before clearing the screen.

## Experiment 1 practice
```bash
cd ~/os-lab/s1
mkdir -p lab1/data lab1/archive
touch lab1/data/one.txt lab1/data/two.txt lab1/data/three.txt
ls lab1/data
cp lab1/data/one.txt lab1/archive/
ls lab1/archive
printf "Sai\nArjun\nDivya\nBhavana\nKiran\n" > lab1/data/students.txt
cat lab1/data/students.txt
head -n 2 lab1/data/students.txt
tail -n 2 lab1/data/students.txt
sort lab1/data/students.txt
grep -n Divya lab1/data/students.txt
cd ~/os-lab/s1/lab1
date > activity.txt
whoami >> activity.txt
cat activity.txt
wc -l activity.txt
find . -name "*.txt"
mv data/one.txt data/renamed.txt
rm -i archive/one.txt
mkdir empty
rmdir empty
ls data
ls -la archive
```

## Experiment 2 practice and script execution
Save backup.sh in ~/os-lab/s2/script-lab and backup_logs.sh in ~/os-lab/s2/log-practice using the supplied files or code below.
```bash
cd ~/os-lab/s2
touch data.txt
chmod u=rw,g=r,o= data.txt
ls -l data.txt
chmod 640 data.txt
ls -l data.txt
chmod 644 data.txt
ls -l data.txt
chmod 600 data.txt
ls -l data.txt
chmod 755 data.txt
ls -l data.txt
chmod 640 data.txt
ls -l data.txt
(umask 027; mkdir mask027; touch mask027/new.txt; ls -ld mask027; ls -l mask027/new.txt)
mkdir -p ~/os-lab/s2/script-lab
cd ~/os-lab/s2/script-lab
touch a.txt b.txt
# Save backup.sh here before continuing.
bash -n backup.sh
chmod u+x backup.sh
./backup.sh
ls backup
./backup.sh
mkdir -p ~/os-lab/s2/log-practice
cd ~/os-lab/s2/log-practice
touch first.log second.log ignore.txt
# Save backup_logs.sh here before continuing.
bash -n backup_logs.sh
chmod u+x backup_logs.sh
./backup_logs.sh
ls backup
./backup_logs.sh
```

## Experiment 3 setup and practice
Create ~/os-lab/s3 and save all four supplied Python files there BEFORE running Experiment 3 commands.
```bash
mkdir -p ~/os-lab/s3
cd ~/os-lab/s3
python3 process_demo.py
echo $?
touch empty.txt
python3 copy_demo.py empty.txt empty-copy.txt
cmp empty.txt empty-copy.txt && echo "Empty files match"
wc -c empty-copy.txt
head -c 12000 /dev/zero > big.bin
python3 copy_demo.py big.bin big-copy.bin
cmp big.bin big-copy.bin && echo "Binary files match"
wc -c big-copy.bin
python3 process_pwd.py
echo $?
python3 process_error.py
echo $?
```
Successful process run: 0; nonexistent exec target: 127. File-copy errors: 1. Run echo $? immediately after the tested command, without Ctrl+C. Use fresh destination filenames when repeating successful copies; O_EXCL deliberately refuses to overwrite.

## experiment-2/backup.sh
```bash
#!/usr/bin/env bash
set -u
mkdir -p backup || exit 1
count=0
for file in *.txt; do
    [ -f "$file" ] || continue
    if [ -e "backup/$file" ]; then
        printf 'Skipped: %s (exists)\n' "$file"
    elif cp -- "$file" backup/; then
        printf 'Copied: %s\n' "$file"
        count=$((count + 1))
    else
        printf 'Copy failed: %s\n' "$file" >&2
        exit 1
    fi
done
printf 'Files copied: %d\n' "$count"
```

## experiment-2/backup_logs.sh
```bash
#!/usr/bin/env bash
set -u
mkdir -p backup || exit 1
count=0
skipped=0
for file in *.log; do
    [ -f "$file" ] || continue
    if [ -e "backup/$file" ]; then
        printf 'Skipped: %s (exists)\n' "$file"
        skipped=$((skipped + 1))
    elif cp -- "$file" backup/; then
        printf 'Copied: %s\n' "$file"
        count=$((count + 1))
    else
        printf 'Copy failed: %s\n' "$file" >&2
        exit 1
    fi
done
printf 'Files copied: %d\n' "$count"
printf 'Files skipped: %d\n' "$skipped"

```

## experiment-3/process_demo.py
```python
import os
import sys

def main():
    print(f"Parent PID: {os.getpid()}", flush=True)
    try:
        pid = os.fork()
    except OSError as error:
        print(f"fork failed: {error}", file=sys.stderr)
        return 1

    if pid == 0:
        print(f"Child PID: {os.getpid()}, "
              f"PPID: {os.getppid()}", flush=True)
        try:
            os.execlp("echo", "echo", "Child ran echo via exec")
        except OSError as error:
            print(f"exec failed: {error}", file=sys.stderr,
                  flush=True)
            os._exit(127)

    try:
        child, status = os.wait()
    except OSError as error:
        print(f"wait failed: {error}", file=sys.stderr)
        return 1

    if os.WIFEXITED(status):
        code = os.WEXITSTATUS(status)
        print(f"Child {child} exited with status {code}")
        return code
    print(f"Child {child} did not exit normally")
    return 1

if __name__ == "__main__":
    sys.exit(main())
```

## experiment-3/copy_demo.py
```python
import os
import sys

def copy_file(source, destination):
    src_fd = dst_fd = None
    result = 0
    operation = "open source"

    try:
        src_fd = os.open(source, os.O_RDONLY)
        operation = "open destination"
        flags = os.O_WRONLY | os.O_CREAT | os.O_EXCL
 
        dst_fd = os.open(destination, flags, 0o644)

        while True:
            operation = "read"
            data = os.read(src_fd, 4096)
            if not data:
                break

            offset = 0
            while offset < len(data):
                operation = "write"
                written = os.write(dst_fd, data[offset:])
                if written == 0:
                    raise OSError("write made no progress")
                offset += written

    except OSError as error:
        print(f"{operation}: {error}", file=sys.stderr)
        result = 1

    finally:
        for fd in (src_fd, dst_fd):
            if fd is not None:
                try:
                    os.close(fd)
                except OSError as error:
                    print(f"close: {error}", file=sys.stderr)
                    result = 1

    if result == 0:
        print("File copied successfully.")
    return result

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print("Usage: python3 copy_demo.py source destination",
              file=sys.stderr)
        sys.exit(1)
    sys.exit(copy_file(sys.argv[1], sys.argv[2]))
```

## experiment-3/process_pwd.py
```python
import os
import sys

def main():
    print(f"Parent PID: {os.getpid()}", flush=True)
    try:
        pid = os.fork()
    except OSError as error:
        print(f"fork failed: {error}", file=sys.stderr)
        return 1

    if pid == 0:
        print(f"Child PID: {os.getpid()}, "
              f"PPID: {os.getppid()}", flush=True)
        try:
            os.execlp("pwd", "pwd")
        except OSError as error:
            print(f"exec failed: {error}", file=sys.stderr,
                  flush=True)
            os._exit(127)

    try:
        child, status = os.wait()
    except OSError as error:
        print(f"wait failed: {error}", file=sys.stderr)
        return 1

    if os.WIFEXITED(status):
        code = os.WEXITSTATUS(status)
        print(f"Child {child} exited with status {code}")
        return code
    print(f"Child {child} did not exit normally")
    return 1

if __name__ == "__main__":
    sys.exit(main())
```

## experiment-3/process_error.py
```python
import os
import sys

def main():
    print(f"Parent PID: {os.getpid()}", flush=True)
    try:
        pid = os.fork()
    except OSError as error:
        print(f"fork failed: {error}", file=sys.stderr)
        return 1

    if pid == 0:
        print(f"Child PID: {os.getpid()}, "
              f"PPID: {os.getppid()}", flush=True)
        try:
            os.execlp("os_lab_nonexistent_command", "os_lab_nonexistent_command")
        except OSError as error:
            print(f"exec failed: {error}", file=sys.stderr,
                  flush=True)
            os._exit(127)

    try:
        child, status = os.wait()
    except OSError as error:
        print(f"wait failed: {error}", file=sys.stderr)
        return 1

    if os.WIFEXITED(status):
        code = os.WEXITSTATUS(status)
        print(f"Child {child} exited with status {code}")
        return code
    print(f"Child {child} did not exit normally")
    return 1

if __name__ == "__main__":
    sys.exit(main())
```
