# Linux Basic Troubleshooting

## Objective
Understand how to identify and investigate common Linux operating system problems using basic command-line tools.

## 1. System Running Slowly

Possible causes:
- High CPU usage.
- Insufficient memory.
- Too many running processes.
- Low disk space.

Useful commands:

```bash
top
free -h
df -h
ps aux
```

## 2. Network Connectivity Problems

Possible causes:
- Network interface is disconnected.
- Incorrect IP configuration.
- DNS resolution failure.
- Gateway or routing problems.

Useful commands:

```bash
ip addr
ip route
ping -c 4 8.8.8.8
nslookup google.com
```

## 3. Disk Space Problems

Check available storage:

```bash
df -h
```

Check directory sizes:

```bash
du -sh *
```

Possible solutions include identifying unnecessary files and safely removing approved temporary files.

Never delete system files without understanding their purpose.

## 4. Permission Problems

Check permissions:

```bash
ls -l
```

Check current user:

```bash
whoami
```

Inspect group membership:

```bash
id
```

Investigate whether the user has the required access before changing permissions.

## 5. Software Installation Problems

Useful commands:

```bash
sudo apt update
apt list --installed
```

On Debian or Ubuntu systems, these help refresh package information and inspect installed packages.

Check error messages carefully before attempting repairs.

## 6. Service Problems

On systems using systemd:

```bash
systemctl --failed
systemctl status service-name
```

These commands help identify failed services and inspect an individual service.

Not every Linux environment uses systemd.

## 7. Log Investigation

On systems using systemd:

```bash
journalctl -p err -n 20
```

Displays recent error-level log entries available to the current user.

Logs can help identify software, service and system problems.

## 8. Troubleshooting Method

Follow this process:

1. Identify the reported problem.
2. Gather information from the user.
3. Check relevant system information.
4. Run appropriate diagnostic commands.
5. Review command output and error messages.
6. Identify the likely cause.
7. Apply an approved solution.
8. Test whether the issue is resolved.
9. Document the outcome.

## Practical Exercise

In a Linux learning environment, investigate:

- Current memory usage.
- Available disk space.
- Network interface information.
- Running processes.
- Recent system errors, where logs are available.

Record the actual outputs and explain what each result tells you.

## Key Learning Points
- Troubleshooting should follow a logical process.
- Diagnostic commands help identify possible causes.
- Error messages and logs provide useful evidence.
- Changes should be tested and documented.
- Destructive commands should be avoided unless necessary and authorised.

## Practical Status
This document describes troubleshooting procedures. Practical results must be recorded after performing the exercise s. The problem in your example 
