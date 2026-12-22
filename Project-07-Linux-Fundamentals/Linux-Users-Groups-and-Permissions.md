# Linux Users, Groups and Permissions

## Objective
Understand how Linux manages user accounts, groups and file permissions to protect system resources.

## 1. User Information

```bash
whoami
id
who
```

- `whoami` displays the current username.
- `id` displays the user's ID and group memberships.
- `who` displays users currently logged in.

## 2. User and Group Information

```bash
cat /etc/passwd
cat /etc/group
```

These files contain user account and group information.

Note: `/etc/passwd` normally contains account information, not users' actual passwords.

## 3. File Permissions

Linux permissions apply to three categories:

- **User:** The file owner.
- **Group:** Members of the file's group.
- **Others:** Everyone else.

Three basic permissions:

| Permission | Meaning | Numeric value |
|---|---|---:|
| Read (r) | View contents | 4 |
| Write (w) | Modify contents | 2 |
| Execute (x) | Run a file or access a directory | 1 |

## 4. View Permissions

```bash
ls -l
```

Example:

```text
-rwxr-xr-- 1 user staff 1200 notes.sh
```

This example represents:
- Owner: read, write and execute.
- Group: read and execute.
- Others: read only.

## 5. Change Permissions

```bash
chmod 755 script.sh
chmod 644 notes.txt
```

- `755` gives the owner full permissions and others read and execute permissions.
- `644` gives the owner read and write permissions and others read permission.

## 6. Change Ownership

```bash
chown user:staff notes.txt
```

Changes the file owner and group. This normally requires appropriate privileges.

## 7. Security Practices
- Follow the principle of least privilege.
- Avoid giving unnecessary administrator access.
- Review user and group memberships.
- Protect sensitive configuration files.
- Check permissions before sharing files.

## Practical Exercise
In a Linux learning environment:

1. Run `whoami`.
2. Run `id`.
3. Create a practice file.
4. Inspect its permissions using `ls -l`.
5. Change its permissions using `chmod`.
6. Inspect the permissions again.

Only change ownership or system permissions when you have a safe learning environment and the necessary privileges.

## Practical Status
This document provides command references and exercises. Actual command execution and results must be recorded separately.
