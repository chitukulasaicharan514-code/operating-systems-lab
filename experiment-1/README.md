# Experiment 1: Linux commands and file navigation

Run these blocks in order in Linux Bash. At `rm -i`, confirm only the practice backup file. Capture your own output.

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

## Practice exercises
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

