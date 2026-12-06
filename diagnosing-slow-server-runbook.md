# Runbook: Diagnosing a Slow Linux Server

## 1. Purpose

Provide a repeatable, step-by-step way to find out **why a Linux server feels slow or unresponsive**, using tools available on almost every system: `top`, `uptime`, `free`, `df`, `ps`, `iostat`/`vmstat`, `ss`, and `journalctl`.

**Audience:** Engineers on call or anyone with SSH access and sudo rights.

**Scope:** Diagnosis only. Remediation steps are listed briefly at the end of each section, but anything that restarts services or kills processes should follow your team's change process.

## 2. Prerequisites

- SSH access to the server (see `ssh-openssh-guide.md`)
- `sudo` rights (some commands need them to show all data)
- Optional tools: `htop`, `iostat` (package `sysstat`), `iotop`

## 3. The Approach: Check the Four Resources

A slow server is almost always starved of one of four things. Check them in order:

| # | Resource | Main tools | Typical symptom |
|---|---|---|---|
| 1 | **CPU** | `top`, `uptime` | High load, `%Cpu` busy |
| 2 | **Memory** | `free`, `top` | Swap growing, OOM kills |
| 3 | **Disk** (space and I/O) | `df`, `iostat`, `top` (`wa`) | "No space left", high I/O wait |
| 4 | **Network** | `ss`, `ping` | Slow remote calls, many connections |

Then confirm with **logs** (`journalctl`).

## 4. Step 0: Get a Quick Overview

```bash
uptime
```

Example output:

```
14:02:11 up 12 days,  3:41,  2 users,  load average: 6.20, 4.80, 2.10
```

- The three numbers are the **load average** for the last 1, 5, and 15 minutes.
- Compare to the CPU core count:
  ```bash
  nproc
  ```
- Rule of thumb: load **at or below** the core count is fine; load **well above** it means processes are queuing for CPU or waiting on I/O.
- **Trend matters:** `6.20, 4.80, 2.10` is rising (getting worse). `2.10, 4.80, 6.20` is falling (recovering).

## 5. Step 1: Read `top`

```bash
top
```

Quit with `q`. For a one-time snapshot you can save to a ticket:

```bash
top -b -n 1 | head -20
```

### 5.1 The header

```
top - 14:02:11 up 12 days,  load average: 6.20, 4.80, 2.10
Tasks: 180 total,   3 running, 176 sleeping,   0 stopped,   1 zombie
%Cpu(s): 70.0 us, 10.0 sy,  0.0 ni, 10.0 id, 10.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :  7900.0 total,   300.0 free,  6800.0 used,   800.0 buff/cache
MiB Swap:  2048.0 total,   400.0 free,  1648.0 used.   600.0 avail Mem
```

| Field | What it tells you | Concern when |
|---|---|---|
| `load average` | Processes wanting CPU or waiting on I/O | Consistently above core count |
| `zombie` | Finished processes not cleaned up by their parent | Count keeps growing |
| `us` | CPU used by user programs | Very high: an application is busy |
| `sy` | CPU used by the kernel | High: heavy I/O or network activity, many context switches |
| `id` | Idle CPU | Near 0: CPU saturated |
| `wa` | CPU waiting on disk I/O | Above ~10 to 20%: **disk bottleneck** |
| `st` | CPU stolen by the hypervisor (VMs) | Above a few %: noisy neighbor on the host |
| `avail Mem` | Memory actually available to programs | Very low: memory pressure |
| `Swap used` | Memory pushed to disk | Growing: RAM shortage (swapping is slow) |

> **Tip:** Ignore the `free` memory number on its own. Linux uses spare RAM as cache (`buff/cache`), so low "free" is normal. Watch **avail Mem** instead.

### 5.2 Sort the process list

| Key | Action |
|---|---|
| `P` | Sort by **CPU** |
| `M` | Sort by **memory** |
| `T` | Sort by running time |
| `1` | Show each CPU core separately |
| `c` | Show the full command line |
| `u` | Filter by user |
| `k` | Kill a process (asks for PID, then signal) |
| `h` | Help |
| `q` | Quit |

### 5.3 Process columns

| Column | Meaning |
|---|---|
| `PID` | Process ID |
| `USER` | Owner |
| `NI` | Nice value (lower = higher priority) |
| `VIRT` / `RES` / `SHR` | Virtual / resident (real RAM) / shared memory. **`RES`** is the one to watch |
| `S` | State: `R` running, `S` sleeping, `D` waiting on I/O (uninterruptible), `Z` zombie |
| `%CPU` / `%MEM` | Share of CPU / RAM used |
| `TIME+` | Total CPU time consumed |
| `COMMAND` | Program name |

**Reading it:** press `P`, then look at the top few rows. If one process uses most of the CPU, note its `PID` and `COMMAND`. Many processes in state `D` point to a storage problem.

## 6. Step 2: Memory

```bash
free -h
```

Example:

```
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       6.6Gi       300Mi        50Mi       800Mi       600Mi
Swap:          2.0Gi       1.6Gi       400Mi
```

- Focus on **available**. If it is a small fraction of total and swap is heavily used, the server is short of RAM.
- Find the biggest memory users:
  ```bash
  ps aux --sort=-%mem | head -10
  ```
- Check whether the kernel has killed processes for lack of memory (OOM killer):
  ```bash
  sudo journalctl -k | grep -i -E 'out of memory|oom|killed process'
  ```
- Watch swapping activity live (columns `si` and `so` should be near 0):
  ```bash
  vmstat 2 5
  ```

**Common causes:** memory leak in an application, too many worker processes, an undersized server, a runaway cache.

## 7. Step 3: Disk Space and Disk I/O

### 7.1 Disk space

```bash
df -h
```

- Look for any filesystem at **90% or more** in `Use%`. A full `/` or `/var` can break logging, databases, and logins.
- Also check **inodes** (a disk can be "full" of tiny files while showing free space):
  ```bash
  df -i
  ```
- Find what is using the space:
  ```bash
  sudo du -xh /var --max-depth=2 | sort -h | tail -15
  ```

### 7.2 Disk I/O

If `top` showed high `wa`:

```bash
iostat -x 2 3        # from the sysstat package
```

- `%util` near 100% means the device is saturated.
- High `await` (milliseconds per request) means requests are waiting long.
- See which process is doing the I/O:
  ```bash
  sudo iotop -o
  ```

**Common causes:** runaway logging, backups or batch jobs running during peak hours, a failing disk, a database doing large scans.

## 8. Step 4: Network

```bash
ss -s                      # summary of sockets
ss -tulpn                  # what is listening, and which process owns it
ss -tn state established | wc -l    # count of active connections
```

- An unusually large number of connections can indicate a traffic spike, an attack, or a connection leak.
- Many SSH-related processes from repeated failed logins? Check the auth log (section 9) and review `MaxAuthTries`, `MaxStartups`, and `AllowUsers` in `sshd_config`.
- Test reachability and latency to a dependency:
  ```bash
  ping -c 4 <host>
  ```

## 9. Step 5: Confirm with Logs

```bash
sudo journalctl -p err -n 50 --no-pager        # recent errors
sudo journalctl --since "30 min ago" --no-pager # everything in the last 30 minutes
sudo journalctl -u sshd -n 50 --no-pager        # one service (unit may be "ssh" on Debian/Ubuntu)
sudo journalctl -k -n 50 --no-pager             # kernel messages (OOM, disk errors)
```

Also useful:

```bash
dmesg -T | tail -30                  # kernel ring buffer with readable timestamps
sudo tail -n 50 /var/log/auth.log    # logins (Debian/Ubuntu); /var/log/secure on RHEL-based systems
```

Look for: repeated service restarts, out-of-memory kills, disk or filesystem errors, and bursts of failed logins.

## 10. Decision Table: Symptom to Likely Cause

| What you see | Likely cause | Next step |
|---|---|---|
| High load, `us` high, one process at top of `%CPU` | Busy or runaway application | Inspect that process and its logs; consider restart or scaling |
| High load, `wa` high, low CPU use | Disk I/O bottleneck | `iostat -x`, `iotop`; find heavy writers or readers |
| Low `avail Mem`, swap growing | Memory shortage or leak | `ps aux --sort=-%mem`; check OOM logs |
| `df -h` shows 100% | Full filesystem | `du` to find large directories; clean logs or expand disk |
| `st` consistently high (VM) | Noisy neighbor or oversold host | Raise with the hosting provider; consider migrating |
| Many `Z` zombies | Parent process not reaping children | Identify and fix or restart the parent |
| Many connections, high `sy` | Traffic spike or attack | `ss` analysis, firewall or rate limiting |

## 11. Handling a Problem Process Safely

1. **Identify it first:**
   ```bash
   ps -p <PID> -o pid,user,etime,cmd
   ```
2. **Ask politely before forcing.** Send `SIGTERM` (graceful) and give it time:
   ```bash
   kill <PID>
   ```
3. **Force only if needed** (`SIGKILL` cannot be handled and may lose data):
   ```bash
   kill -9 <PID>
   ```
4. **Lower priority instead of killing**, when a heavy job must keep running:
   ```bash
   sudo renice +10 -p <PID>
   ```
5. For managed services, prefer the service manager:
   ```bash
   sudo systemctl restart <service>
   ```

> Never kill `sshd` while connected through it unless you know a second session or console is open. Killing the daemon that serves your session can lock you out.

## 12. Verification

After any fix, confirm recovery:

- `uptime`: the load average is trending down.
- `top`: no single process dominating; `wa` and `st` low.
- `free -h`: healthy `available` memory; swap not growing.
- `df -h`: sufficient free space.
- The affected application or endpoint responds normally.

## 13. Capturing Evidence for an Incident Report

Save a snapshot before and after you change anything:

```bash
{
  date
  uptime
  top -b -n 1 | head -25
  free -h
  df -h
  ss -s
  sudo journalctl -p err --since "1 hour ago" --no-pager | tail -50
} > /tmp/slow-server-$(hostname)-$(date +%F-%H%M).txt
```

## 14. Quick Reference

```bash
uptime                                   # load average
nproc                                    # number of CPU cores
top                                      # live view (P = CPU, M = memory, q = quit)
htop                                     # friendlier top, if installed
free -h                                  # memory and swap
df -h && df -i                           # disk space and inodes
iostat -x 2 3                            # disk I/O
vmstat 2 5                               # CPU, memory, swap, I/O overview
ps aux --sort=-%cpu | head               # top CPU users
ps aux --sort=-%mem | head               # top memory users
ss -s                                    # network summary
sudo journalctl -p err -n 50 --no-pager  # recent errors
```
