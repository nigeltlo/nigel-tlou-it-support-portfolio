# Linux Basic Commands

## Objective
Learn essential Linux terminal commands used in everyday IT support and system administration.

## 1. Display Current Directory

Command:

```bash
pwd
```

Purpose: Displays the current working directory.

## 2. List Files and Directories

Commands:

```bash
ls
ls -l
ls -a
```

Purpose:
- `ls` lists files and directories.
- `ls -l` displays detailed information.
- `ls -a` includes hidden files.

## 3. Navigate Directories

Commands:

```bash
cd /
cd ~
cd ..
```

Purpose:
- `cd /` moves to the root directory.
- `cd ~` moves to the user's home directory.
- `cd ..` moves one directory up.

## 4. Create Files and Directories

Commands:

```bash
mkdir practice
touch notes.txt
```

Purpose:
- `mkdir` creates a directory.
- `touch` creates an empty file.

## 5. Copy, Move and Remove Files

Commands:

```bash
cp notes.txt backup.txt
mv backup.txt old-notes.txt
rm old-notes.txt
```

Purpose:
- `cp` copies files.
- `mv` moves or renames files.
- `rm` removes files.

**Safety:** Check filenames carefully before using `rm`. Deleted files may not be recoverable.

## 6. Display File Contents

Commands:

```bash
cat notes.txt
less notes.txt
```

Purpose:
- `cat` displays file contents.
- `less` allows scrolling through longer files.

## 7. Get Help

Commands:

```bash
man ls
ls --help
```

Purpose: Displays command documentation and available options.

## Key Learning Points
- Linux commands are entered in a terminal.
- Linux filenames are case-sensitive.
- The filesystem begins at `/`.
- Commands can be combined with options to change their behaviour.

## Practical Status
These commands are documented as a learning reference. Practical execution and results will be recorded separately.
