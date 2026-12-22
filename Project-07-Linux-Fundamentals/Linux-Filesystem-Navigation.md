# Linux Filesystem Navigation

## Objective
Understand how Linux organises files and directories and how to navigate the filesystem using terminal commands.

## 1. Linux Directory Structure

Important Linux directories:

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | User home directories |
| `/root` | Home directory of the root account |
| `/etc` | System configuration files |
| `/var` | Variable data and logs |
| `/tmp` | Temporary files |
| `/bin` | Essential user commands |
| `/usr` | User applications and utilities |
| `/dev` | Device files |

## 2. Navigation Commands

```bash
pwd
```
Displays the current directory.

```bash
ls
```
Lists files and directories.

```bash
cd /home
```
Changes to the home directory location.

```bash
cd ..
```
Moves one directory up.

```bash
cd ~
```
Returns to the current user's home directory.

## 3. Viewing Directory Details

```bash
ls -l
```
Displays file permissions, ownership, size and modification information.

```bash
ls -a
```
Displays hidden files.

```bash
du -sh *
```
Displays the total size of items in the current directory.

## 4. Absolute and Relative Paths

**Absolute path:** Starts from the root directory, for example `/home/user/documents`.

**Relative path:** Starts from the current working directory, for example `documents/notes.txt`.

## 5. Practical Exercise

In a Linux learning environment:

1. Display the current directory using `pwd`.
2. List files using `ls`.
3. Navigate to a directory using `cd`.
4. Display hidden files using `ls -a`.
5. Return to the home directory using `cd ~`.

## Key Learning Points
- Linux uses a hierarchical filesystem.
- `/` is the starting point of the directory structure.
- Paths identify the location of files and directories.
- Correct navigation helps technicians locate configuration files, logs and user data.

## Practical Status
This document describes exercises to perform. Actual command outputs should be recorded after running them in a Linux environment.
