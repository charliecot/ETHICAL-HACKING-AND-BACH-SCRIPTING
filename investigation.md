# Linux System, Network and Security Investigation Reference

## 1. Introduction

Linux provides command-line tools that help system administrators and cybersecurity professionals investigate the operating system.

These tools help answer questions such as:

- Which network ports are open?
- Which processes are running?
- Which services are active?
- Which services are prevented from starting?
- What are the default file permissions?
- Who is accessing a particular file?
- What happened in the system?
- Which errors have been recorded in system logs?
- Which users have logged into the system?

---

# 2. Network Investigation

## 2.1 ss (Socket Statistics)

**Purpose:** Investigates network sockets and connections.

A socket is an endpoint used by programs to communicate over a network or locally.

### Commands

Display all TCP sockets:

```bash
ss -t -a
```

Display listening TCP ports:

```bash
ss -t -l
```

Display listening UDP ports:

```bash
ss -u -l
```

Display all listening TCP and UDP ports:

```bash
ss -tuln
```

Display processes associated with sockets:

```bash
sudo ss -tulnp
```

Display established connections:

```bash
ss -t state established
```

### Important options

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Show associated processes |
| `-a` | All sockets |
| `-4` | IPv4 sockets |
| `-6` | IPv6 sockets |

### Investigation example

```bash
sudo ss -tulnp
```

Possible output:

```text
Netid  State   Local Address:Port
tcp    LISTEN  0.0.0.0:22
tcp    LISTEN  0.0.0.0:80
tcp    LISTEN  127.0.0.1:5432
```

Interpretation:

- Port 22: SSH is listening.
- Port 80: An HTTP service is listening.
- Port 5432: PostgreSQL is listening on localhost.

---

## 2.2 ip (Network Configuration)

**Purpose:** Investigates network interfaces, IP addresses and routing.

```bash
ip link
```
Displays network interfaces.

```bash
ip addr
```
Displays IP addresses.

```bash
ip route
```
Displays routing information.

```bash
ip -s link
```
Displays interface statistics, including transmitted and received packets.

## 2.3 ping

Tests network reachability.

```bash
ping 8.8.8.8
```

```bash
ping google.com
```

## 2.4 traceroute

Investigates the network path packets take to reach a destination.

Install:

```bash
sudo apt install traceroute
```

Run:

```bash
traceroute google.com
```

## 2.5 tcpdump

Captures and investigates network packets.

Install:

```bash
sudo apt install tcpdump
```

List interfaces:

```bash
sudo tcpdump -D
```

Capture traffic:

```bash
sudo tcpdump -i any
```

Capture traffic on port 80:

```bash
sudo tcpdump -i any port 80
```

Capture DNS traffic:

```bash
sudo tcpdump -i any port 53
```

Save captured traffic:

```bash
sudo tcpdump -i any -w capture.pcap
```

Read saved traffic:

```bash
tcpdump -r capture.pcap
```

---

# 3. Process Investigation

A process is an executing instance of a program.

## 3.1 ps

Displays running processes.

```bash
ps aux
```

Search for a process:

```bash
ps aux | grep nginx
```

Display process IDs, parent IDs and users:

```bash
ps -eo pid,ppid,user,comm
```

## 3.2 top

Monitors processes and system resource usage in real time.

```bash
top
```

## 3.3 htop

Provides an interactive process-monitoring interface.

Install:

```bash
sudo apt install htop
```

Run:

```bash
htop
```

## 3.4 lsof

**Meaning:** List Open Files.

Investigates files and network resources currently being used by processes.

```bash
sudo lsof
```

Identify the process using port 80:

```bash
sudo lsof -i :80
```

Display network connections:

```bash
sudo lsof -i
```

Investigate files opened by a process:

```bash
sudo lsof -p 1234
```

## 3.5 fuser

Identifies processes using a particular file, directory or socket.

```bash
sudo fuser -v 8080/tcp
```

---

# 4. Service Investigation and Management

A service is a program that provides a function, often running in the background.

Linux systems using systemd use `systemctl` to manage services.

## 4.1 systemctl

Check a service:

```bash
systemctl status nginx
```

Start a service:

```bash
sudo systemctl start nginx
```

Stop a service:

```bash
sudo systemctl stop nginx
```

Restart a service:

```bash
sudo systemctl restart nginx
```

List running services:

```bash
systemctl list-units --type=service --state=running
```

List failed services:

```bash
systemctl --failed
```

Check whether a service is enabled:

```bash
systemctl is-enabled nginx
```

Enable a service at boot:

```bash
sudo systemctl enable nginx
```

Disable automatic startup:

```bash
sudo systemctl disable nginx
```

## 4.2 Understanding mask and unmask

These are important systemd commands.

### What is systemctl mask?

`mask` prevents a service from being started.

It is stronger than `disable`.

For example:

```bash
sudo systemctl mask nginx
```

This prevents Nginx from being started normally, including manually or through dependencies.

### What happens when you mask a service?

Systemd creates a link for the service unit pointing to:

```text
/dev/null
```

This effectively makes the service unit unavailable for normal activation.

Check the service:

```bash
systemctl status nginx
```

You may see:

```text
Loaded: masked
```

### What is systemctl unmask?

`unmask` removes the masking restriction.

```bash
sudo systemctl unmask nginx
```

Now the service can be started again.

Start it:

```bash
sudo systemctl start nginx
```

### Difference between enable, disable, mask and unmask

| Command | Function |
|---|---|
| `enable` | Configure service to start automatically at boot |
| `disable` | Remove automatic startup configuration |
| `mask` | Prevent normal service activation |
| `unmask` | Remove the restriction created by mask |
| `start` | Start the service now |
| `stop` | Stop the service now |
| `restart` | Restart the service |
| `status` | Display service information |

### Practical example

Suppose you want to prevent SSH from starting.

First, inspect it:

```bash
systemctl status ssh
```

Stop it:

```bash
sudo systemctl stop ssh
```

Prevent automatic startup:

```bash
sudo systemctl disable ssh
```

Completely block normal activation:

```bash
sudo systemctl mask ssh
```

Allow activation again:

```bash
sudo systemctl unmask ssh
```

Start SSH:

```bash
sudo systemctl start ssh
```

**Security warning:** Do not experiment with masking SSH on a remote server unless you have another way to access the machine. You could lock yourself out.

---

# 5. File Permissions and umask

## 5.1 Understanding Linux permissions

Linux uses three main permission categories:

- User (u): The file owner.
- Group (g): Members of the file's group.
- Others (o): Everyone else.

Three main permissions:

| Permission | Symbol | Numeric value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

Example:

```text
-rwxr-xr--
```

Interpretation:

- Owner: Read, write and execute.
- Group: Read and execute.
- Others: Read only.

## 5.2 umask (User File Creation Mask)

**Purpose:** Controls the default permissions removed when new files and directories are created.

Check the current umask:

```bash
umask
```

Display symbolic permissions:

```bash
umask -S
```

Example output:

```text
0022
```

### Understanding how umask works

Linux normally starts with these default permission bases:

| Object | Base permission |
|---|---|
| Files | 666 |
| Directories | 777 |

The umask removes permissions from these defaults.

For a umask of 022:

File:

```text
666 - 022 = 644
```

Directory:

```text
777 - 022 = 755
```

Result:

| Object | Permission | Meaning |
|---|---|---|
| File | 644 | Owner reads/writes; group and others read |
| Directory | 755 | Owner has full access; group and others can read and enter |

### Common umask values

| umask | New file | New directory |
|---|---|---|
| 000 | 666 | 777 |
| 022 | 644 | 755 |
| 027 | 640 | 750 |
| 077 | 600 | 700 |

These examples assume ordinary regular-file and directory creation without additional application-specific restrictions.

### Change umask

```bash
umask 077
```

New files will normally receive 600 permissions, while directories receive 700.

Check again:

```bash
umask
```

### Where is umask configured?

You can configure a default umask in shell configuration files such as:

```text
/etc/profile
```

```text
~/.profile
```

```text
~/.bashrc
```

The appropriate location depends on whether you want the setting to apply to login shells, interactive shells or a particular user session.

**Important:** umask does not modify the permissions of existing files.

---

# 6. journalctl – System and Service Log Investigation

## 6.1 What is journalctl?

`journalctl` is a Linux command used to view and investigate logs collected by systemd's logging service, called `systemd-journald`.

Logs are records of events that occur in the operating system.

They can contain information about:

- System startup and shutdown.
- Service startup and failure.
- Authentication events.
- Kernel messages.
- Application errors.
- Hardware problems.
- Network-related events.

The `journalctl` command helps administrators investigate what happened and when it happened.

## 6.2 Display all available logs

```bash
sudo journalctl
```

Displays journal entries available to your user.

## 6.3 Important journalctl options

### -n (Number of recent log entries)

Displays a specified number of recent log entries.

```bash
sudo journalctl -n 20
```

Displays the latest 20 entries.

### -f (Follow logs)

Continuously displays new log entries as they arrive.

```bash
sudo journalctl -f
```

Useful when monitoring a system in real time.

Stop with:

```text
Ctrl + C
```

### -u (Unit or service)

Filters logs belonging to a particular systemd unit.

```bash
sudo journalctl -u nginx
```

Investigate SSH logs:

```bash
sudo journalctl -u ssh
```

Follow Nginx logs:

```bash
sudo journalctl -u nginx -f
```

### -b (Current boot)

Displays logs from the current system boot.

```bash
sudo journalctl -b
```

### -b -1 (Previous boot)

Displays logs from the previous boot.

```bash
sudo journalctl -b -1
```

Useful when investigating a problem that happened before the machine restarted.

### -k (Kernel messages)

Displays kernel-related logs.

```bash
sudo journalctl -k
```

### -p (Priority)

Filters log entries by priority.

```bash
sudo journalctl -p err
```

Displays error-level logs and more severe messages.

### -e (End)

Jumps to the end of the available logs.

```bash
sudo journalctl -e
```

### -r (Reverse)

Displays logs in reverse chronological order, newest first.

```bash
sudo journalctl -r
```

### -x (Explanatory information)

Adds available explanatory messages to log entries.

```bash
sudo journalctl -x
```

You can combine it with other options:

```bash
sudo journalctl -xe
```

This displays recent log entries with explanatory information and jumps towards the end.

### --since (Start time)

Displays logs recorded after a specified time.

```bash
sudo journalctl --since "2026-12-12 08:00:00"
```

Display logs from the last hour:

```bash
sudo journalctl --since "1 hour ago"
```

### --until (End time)

Displays logs up to a specified time.

```bash
sudo journalctl --until "2026-12-12 12:00:00"
```

Combine since and until:

```bash
sudo journalctl --since "2026-12-12 08:00:00" --until "2026-12-12 12:00:00"
```

### --no-pager

Displays logs directly in the terminal instead of opening the default pager.

```bash
sudo journalctl --no-pager
```

Useful when you want output that is easier to redirect or process.

### -o (Output format)

Controls how log entries are displayed.

```bash
sudo journalctl -o short
```

Other useful formats:

| Format | Purpose |
|---|---|
| `short` | Traditional readable log format |
| `short-iso` | Displays ISO-style timestamps |
| `short-precise` | Includes more precise timestamps |
| `json` | Displays entries in JSON format |
| `json-pretty` | Displays formatted JSON |
| `verbose` | Displays detailed entry metadata |

Example:

```bash
sudo journalctl -o json-pretty -n 5
```

## 6.4 Understanding log priorities

Systemd uses priority levels to classify messages.

| Priority | Name | Meaning |
|---|---|---|
| 0 | emerg | Emergency condition |
| 1 | alert | Immediate action required |
| 2 | crit | Critical condition |
| 3 | err | Error condition |
| 4 | warning | Warning condition |
| 5 | notice | Significant normal event |
| 6 | info | Informational message |
| 7 | debug | Debugging information |

Examples:

Display emergency messages:

```bash
sudo journalctl -p emerg
```

Display errors:

```bash
sudo journalctl -p err
```

Display warnings and more severe messages:

```bash
sudo journalctl -p warning
```

**Important:** When filtering with `-p`, the selected priority and more severe priorities are included.

## 6.5 Practical journalctl investigation examples

### Investigate SSH activity

```bash
sudo journalctl -u ssh
```

### Investigate system startup

```bash
sudo journalctl -b
```

### Investigate the previous boot

```bash
sudo journalctl -b -1
```

### Investigate errors

```bash
sudo journalctl -p err
```

### Monitor logs continuously

```bash
sudo journalctl -f
```

### Investigate logs from the last 30 minutes

```bash
sudo journalctl --since "30 minutes ago"
```

### Investigate a service during a particular period

```bash
sudo journalctl -u nginx --since "today"
```

### Investigate kernel errors

```bash
sudo journalctl -k -p err
```

### Combine options

```bash
sudo journalctl -u ssh -p warning -n 50
```

Displays up to 50 recent SSH journal entries at warning priority and above.

---

# 7. User and Authentication Investigation

## who

Displays users currently logged in.

```bash
who
```

## w

Displays logged-in users and their activities.

```bash
w
```

## last

Displays login history.

```bash
last
```

## id

Displays user identity and group membership.

```bash
id
```

Investigate another user:

```bash
id username
```

## getent

Queries system databases.

Display user accounts:

```bash
getent passwd
```

Display groups:

```bash
getent group
```

## lastlog

Displays the most recent login information for users, where the utility is installed and available.

```bash
lastlog
```

---

# 8. System and Hardware Investigation

| Command | Purpose |
|---|---|
| `uname -a` | Kernel and system information |
| `hostnamectl` | Hostname and OS information |
| `lscpu` | CPU information |
| `lsblk` | Storage devices |
| `df -h` | Disk space |
| `free -h` | Memory usage |
| `dmesg` | Kernel messages |
| `lsmod` | Loaded kernel modules |
| `lspci -k` | PCI devices and associated drivers |
| `lsusb` | USB devices |

Examples:

```bash
uname -a
```

```bash
lsblk
```

```bash
free -h
```

```bash
sudo dmesg --ctime | tail -50
```

---

# 9. DNS and HTTP Investigation

## dig

Investigates DNS records.

Install:

```bash
sudo apt install dnsutils
```

Query a domain:

```bash
dig google.com
```

Find IPv4 records:

```bash
dig google.com A
```

Find mail records:

```bash
dig google.com MX
```

## nslookup

Performs DNS queries.

```bash
nslookup google.com
```

## curl

Tests HTTP and HTTPS communication.

Display response headers:

```bash
curl -I https://example.com
```

Display detailed connection information:

```bash
curl -v https://example.com
```

---

# 10. Security Investigation Tools

## Nmap

Discovers hosts and investigates ports and services.

Install:

```bash
sudo apt install nmap
```

Scan your own computer:

```bash
nmap localhost
```

Scan a particular port:

```bash
nmap -p 22 localhost
```

Identify service versions:

```bash
nmap -sV localhost
```

Only scan systems you own or have permission to investigate.

## grep

Searches text for specific patterns.

Search authentication logs:

```bash
sudo grep "Failed password" /var/log/auth.log
```

Search for errors:

```bash
sudo grep -i "error" /var/log/syslog
```

Note: Ubuntu systems may store authentication and system events in journald, traditional log files, or both.

## sha256sum

Calculates SHA-256 hashes.

```bash
sha256sum example.txt
```

Useful for file integrity verification.

## file

Identifies a file's actual type.

```bash
file example.txt
```

## find

Searches for files and directories.

```bash
find /home -name "example.txt"
```

Find recently modified files:

```bash
find /var/log -type f -mtime -1
```

Find SUID files:

```bash
sudo find / -type f -perm -4000 2>/dev/null
```

## stat

Displays detailed file metadata.

```bash
stat example.txt
```

## getfacl

Displays file Access Control Lists.

Install:

```bash
sudo apt install acl
```

Run:

```bash
getfacl example.txt
```

---

# 11. Practical Linux Investigation Workflow

Suppose you are investigating an Ubuntu server because you suspect that an unfamiliar service is running.

Follow this investigation sequence.

### Step 1: Identify the machine

```bash
hostnamectl
uname -a
```

### Step 2: Investigate network interfaces

```bash
ip addr
ip route
```

### Step 3: Identify listening ports

```bash
sudo ss -tulnp
```

### Step 4: Investigate running processes

```bash
ps aux
```

### Step 5: Investigate services

```bash
systemctl --type=service --state=running
```

### Step 6: Check whether a service is masked

```bash
systemctl status service_name
```

### Step 7: Investigate service logs

```bash
sudo journalctl -u service_name -n 50
```

### Step 8: Investigate system errors

```bash
sudo journalctl -p err -b
```

### Step 9: Investigate user activity

```bash
who
w
last
```

### Step 10: Check disk and memory

```bash
df -h
free -h
```

### Step 11: Investigate file permissions

```bash
ls -la
stat filename
getfacl filename
```

---

# 12. Quick Command Reference

| Command | Main purpose |
|---|---|
| `ss` | Network sockets and ports |
| `ip` | Network interfaces and routing |
| `ping` | Network reachability |
| `traceroute` | Network path |
| `tcpdump` | Packet capture |
| `ps` | Running processes |
| `top` | Process monitoring |
| `htop` | Interactive process monitoring |
| `lsof` | Open files and sockets |
| `fuser` | Processes using resources |
| `systemctl` | Service management |
| `mask` | Block normal service activation |
| `unmask` | Remove service masking |
| `journalctl` | System and service logs |
| `umask` | Default file creation permissions |
| `ls -l` | File permissions |
| `stat` | File metadata |
| `find` | File searching |
| `getfacl` | ACL permissions |
| `who` | Logged-in users |
| `last` | Login history |
| `id` | User identity |
| `dmesg` | Kernel messages |
| `dig` | DNS investigation |
| `curl` | HTTP investigation |
| `nmap` | Network scanning |
| `grep` | Text and log searching |
| `sha256sum` | File integrity checking |

---

# 13. Recommended Linux Manual Pages

Linux includes built-in documentation for commands.

Use:

```bash
man ss
man umask
man systemctl
man journalctl
man ps
man lsof
man tcpdump
man find
man chmod
man ls
```

You can also use:

```bash
command --help
```

For example:

```bash
journalctl --help
```

This displays the available command-line options.

---

# 14. Final Learning Advice

Do not memorize commands without understanding the questions they answer.

- `ss`: What network connections exist?
- `ps`: Which programs are running?
- `systemctl`: Which services are active or configured?
- `mask`: Can this service be started?
- `unmask`: Has service masking been removed?
- `umask`: What default permissions will newly created files receive?
- `journalctl`: What events happened on the system?
- `lsof`: Which processes have files or sockets open?
- `find`: Where is a particular file located?

Understanding these relationships builds a strong foundation in Linux system administration, network security and cybersecurity investigation.
