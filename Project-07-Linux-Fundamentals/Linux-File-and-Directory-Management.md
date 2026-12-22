# Linux File and Directory Management

## Objective
Learn how to create, inspect, copy, move, rename and remove files and directories in Linux.

## 1. Create Directories

```bash
mkdir projects
mkdir -p projects/reports/2026
```

- `mkdir` creates a directory.
- `mkdir -p` creates parent directories when necessary.

## 2. Create Files

```bash
touch notes.txt
```

Creates an empty file if it does not already exist.

## 3. View File Information

```bash
ls -l
file notes.txt
stat notes.txt
```

These commands display directory details, file type and file metadata.

## 4. Copy Files

```bash
cp notes.txt notes-backup.txt
```

Creates a copy of a file.

To copy a directory and its contents:

```bash
cp -r projects projects-backup
```

## 5. Move and Rename Files

```bash
mv notes.txt reports.txt
mv reports.txt projects/
```

The `mv` command renames files or moves them to another directory.

## 6. Remove Files and Directories

```bash
rm notes-backup.txt
rmdir empty-folder
```

- `rm` removes files.
- `rmdir` removes empty directories.

**Important:** Avoid using `rm -rf` unless you fully understand the consequences. It can permanently remove large directory trees without prompting.

## 7. Search for Files

```bash
find . -name "notes.txt"
```

Searches the current directory and its subdirectories for a file named `notes.txt`.

## Practical Exercise

In a Linux learning environment:

1. Create a directory named `IT-Practice`.
2. Create a file named `inventory.txt` inside it.
3. Copy the file to `inventory-backup.txt`.
4. Rename the backup to `inventory-old.txt`.
5. Use `ls -l` to inspect the files.
6. Remove the old backup after confirming the correct filename.

## Key Learning Points
- File management is a core Linux administration skill.
- Always verify file paths before copying or deleting.
- Recursive commands can affect many files and directories.
- Backups help protect important information.

## Practical Status
Commands are documented for practice. Actual execution results will be recorded separately.
