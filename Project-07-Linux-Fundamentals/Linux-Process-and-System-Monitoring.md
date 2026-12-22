# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.Linux-Process-and-System-Monitoring.md# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.Linux-Process-and-System-Monitoring.md# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.# Linux Process and System Monitoring

## Objective
Learn how to inspect running processes, monitor system resources and identify potential performance problems in Linux.

## 1. View Running Processes

```bash
ps
ps aux
```

- `ps` displays processes associated with the current terminal.
- `ps aux` displays a broader list of running processes.

## 2. Monitor Processes in Real Time

```bash
top
```

Displays running processes and resource usage, including CPU and memory.

If installed, another option is:

```bash
htop
```

## 3. Check Memory Usage

```bash
free -h
```

Displays total, used and available memory in a readable format.

## 4. Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

To inspect directory sizes:

```bash
du -sh *
```

## 5. Check System Uptime

```bash
uptime
```

Displays how long the system has been running and system load averages.

## 6. Inspect Running Services

On systems using systemd:

```bash
systemctl --type=service --state=running
```

This lists services currently running.

Some lightweight Linux environments may not use systemd.

## 7. Inspect System Logs

On systems using systemd:

```bash
journalctl -n 20
```

Displays the most recent 20 log entries available to the current user.

## 8. Basic Troubleshooting Approach

When a Linux system is slow:

1. Check CPU usage with `top`.
2. Check memory with `free -h`.
3. Check disk space with `df -h`.
4. Inspect processes with `ps aux`.
5. Review relevant system logs.
6. Document findings before making changes.

## Practical Exercise
In a Linux learning environment:

1. Run `uptime`.
2. Run `free -h`.
3. Run `df -h`.
4. Run `ps aux`.
5. Open `top` and observe the resource usage.
6. Record the commands and actual results.

## Key Learning Points
- Processes are running programs.
- CPU, memory and disk usage affect system performance.
- Monitoring helps identify resource-related problems.
- Logs provide useful information for troubleshooting.

## Practical Status
Commands and procedures are documented for practice. Actual system readings and observations must be recorded after execution.
