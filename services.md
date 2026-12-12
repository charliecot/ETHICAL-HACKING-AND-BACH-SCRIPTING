# Linux systemd Units: Services, Timers, Sockets and Other Components

## 1. Introduction

Linux distributions that use systemd rely on a system and service manager to initialize the system and manage background activities.

Systemd is responsible for:
- Starting services during boot.
- Managing background processes.
- Scheduling tasks.
- Managing sockets.
- Mounting filesystems.
- Monitoring selected filesystem paths.
- Managing system startup targets.
- Managing groups of processes and system resources.

Systemd uses configuration files called **unit files**.

A unit file describes a resource or activity that systemd manages.

## 2. Understanding systemd

When a Linux computer starts:

1. The kernel initializes hardware and core system functionality.
2. The kernel starts the initial userspace process, normally systemd (PID 1).
3. Systemd starts and coordinates the required units.
4. System services and other system components become available.

Check whether systemd is running:

```bash
ps -p 1 -o pid,comm,args
```

Check its version:

```bash
systemctl --version
```

Check the default startup target:

```bash
systemctl get-default
```

## 3. What is a systemd unit?

A unit is a resource or activity managed by systemd.

Unit files have different extensions depending on what they manage.

| Unit type | Extension | Purpose |
|---|---|---|
| Service | `.service` | Manages services and processes |
| Socket | `.socket` | Manages communication sockets |
| Timer | `.timer` | Schedules activation of units |
| Path | `.path` | Monitors filesystem paths |
| Target | `.target` | Groups units and coordinates startup |
| Mount | `.mount` | Manages filesystem mount points |
| Automount | `.automount` | Automatically triggers filesystem mounting |
| Swap | `.swap` | Manages swap devices or files |
| Device | `.device` | Represents devices known to systemd |
| Slice | `.slice` | Groups processes for resource management |
| Scope | `.scope` | Manages groups of externally created processes |

The main unit types are explained below.

---

# 4. Service Units (.service)

## What is a service?

A service is a program that performs a particular function, often in the background.

Examples:
- SSH server.
- Nginx web server.
- PostgreSQL database server.
- Cron scheduling service.
- Network management service.

Service units tell systemd how to start, stop and manage these programs.

### Example services

```text
ssh.service
nginx.service
cron.service
postgresql.service
```

### Investigate services

List running services:

```bash
systemctl list-units --type=service --state=running
```

List all installed service unit files:

```bash
systemctl list-unit-files --type=service
```

Check a service:

```bash
systemctl status ssh
```

Start a service:

```bash
sudo systemctl start ssh
```

Stop a service:

```bash
sudo systemctl stop ssh
```

Restart a service:

```bash
sudo systemctl restart ssh
```

Enable automatic startup:

```bash
sudo systemctl enable ssh
```

Disable automatic startup:

```bash
sudo systemctl disable ssh
```

### Where are service files stored?

Common system unit directories include:

```text
/etc/systemd/system/
```

Contains administrator-created units and configuration overrides.

```text
/usr/lib/systemd/system/
```

Common location for systemd unit files installed by software packages on Fedora and RHEL.

```text
/lib/systemd/system/
```

Common location on Debian and Ubuntu installations, sometimes linked to `/usr/lib/systemd/system/`.

To locate a service file:

```bash
systemctl show -p FragmentPath nginx.service
```

---

# 5. Socket Units (.socket)

## What is a socket?

A socket is a communication endpoint through which programs exchange information.

A socket unit tells systemd to monitor a communication endpoint.

Systemd can activate an associated service when a connection arrives.

This is called **socket activation**.

### Example

Imagine an SSH server.

Instead of starting its service immediately, systemd can listen on its configured socket and activate the associated service when a connection arrives.

Example socket unit:

```text
sshd.socket
```

### Investigate sockets

List socket units:

```bash
systemctl list-units --type=socket
```

List socket unit files:

```bash
systemctl list-unit-files --type=socket
```

Check a socket:

```bash
systemctl status ssh.socket
```

Start a socket:

```bash
sudo systemctl start ssh.socket
```

Stop a socket:

```bash
sudo systemctl stop ssh.socket
```

### Where are socket files stored?

```text
/etc/systemd/system/
```

```text
/usr/lib/systemd/system/
```

```text
/lib/systemd/system/
```

### Socket investigation with ss

Systemd socket units and kernel sockets are related, but they are not the same thing.

Use:

```bash
sudo ss -tulnp
```

To investigate listening network sockets and their associated processes.

**Important:** Not every service uses socket activation. Many services run continuously without a corresponding `.socket` unit.

---

# 6. Timer Units (.timer)

## What is a timer?

A timer is a systemd unit that schedules another unit to be activated.

It is similar to a scheduled task in Windows Task Scheduler or a cron job.

Timers commonly activate service units.

### Uses

- Running automatic backups.
- Performing scheduled maintenance.
- Cleaning temporary files.
- Running scripts periodically.
- Scheduling system administration tasks.

### Example

Suppose you want a script to run every day.

You create two files:

```text
backup.service
backup.timer
```

The service defines what should happen.

The timer defines when it should happen.

### Example service file

Location:

```text
/etc/systemd/system/backup.service
```

Contents:

```ini
[Unit]
Description=Run backup script

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

### Example timer file

Location:

```text
/etc/systemd/system/backup.timer
```

Contents:

```ini
[Unit]
Description=Daily backup timer

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

### Meaning of the options

| Option | Purpose |
|---|---|
| `OnCalendar=` | Defines a calendar-based schedule |
| `OnBootSec=` | Runs after a specified time following boot |
| `OnUnitActiveSec=` | Schedules activation relative to the last activation of the associated unit |
| `OnUnitInactiveSec=` | Schedules activation relative to when the associated unit became inactive |
| `Persistent=` | Makes a missed calendar activation run after the system becomes active again |
| `AccuracySec=` | Controls the timer's activation accuracy window |

### Enable the timer

Reload systemd configuration:

```bash
sudo systemctl daemon-reload
```

Enable and start the timer:

```bash
sudo systemctl enable --now backup.timer
```

List timers:

```bash
systemctl list-timers
```

Check the timer:

```bash
systemctl status backup.timer
```

View its logs:

```bash
sudo journalctl -u backup.service
```

**Important:** `backup.timer` schedules `backup.service`. Enabling the timer does not mean the service runs continuously.

---

# 7. Path Units (.path)

## What is a path unit?

A path unit monitors a filesystem path.

When a specified condition is detected, systemd can activate another unit, commonly a service.

### Uses

- Monitoring a directory for new files.
- Starting a script when a file appears.
- Monitoring changes to a particular file.
- Triggering automated processing.

### Important path options

| Option | Purpose |
|---|---|
| `PathExists=` | Checks whether a path exists |
| `PathExistsGlob=` | Checks for paths matching a glob pattern |
| `PathChanged=` | Monitors changes to a path |
| `PathModified=` | Monitors modifications, including file writes |
| `DirectoryNotEmpty=` | Activates when a directory is not empty |
| `Unit=` | Specifies the unit to activate |

### Example

Suppose you want a service to run when a new file appears in:

```text
/var/incoming/
```

Create:

```text
/etc/systemd/system/incoming.service
```

Example:

```ini
[Unit]
Description=Process incoming files

[Service]
Type=oneshot
ExecStart=/usr/local/bin/process-files.sh
```

Create:

```text
/etc/systemd/system/incoming.path
```

Example:

```ini
[Unit]
Description=Watch incoming directory

[Path]
DirectoryNotEmpty=/var/incoming
Unit=incoming.service

[Install]
WantedBy=multi-user.target
```

Activate it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now incoming.path
```

Check it:

```bash
systemctl status incoming.path
```

**Important:** Path units monitor conditions. They do not themselves process files; the associated service performs the actual work.

---

# 8. Target Units (.target)

## What is a target?

A target groups other units together and provides synchronization points during system startup.

Targets help systemd organize the boot process.

### Common targets

| Target | Purpose |
|---|---|
| `default.target` | Default system startup target |
| `multi-user.target` | Multi-user, non-graphical environment |
| `graphical.target` | Graphical desktop environment |
| `network.target` | Network initialization synchronization point |
| `network-online.target` | Network-online synchronization point |
| `rescue.target` | Rescue environment |
| `emergency.target` | Minimal emergency environment |
| `reboot.target` | Reboot operation |
| `poweroff.target` | System shutdown |
| `timers.target` | Groups timer units |

### Investigate targets

Check default target:

```bash
systemctl get-default
```

List targets:

```bash
systemctl list-units --type=target
```

List installed target files:

```bash
systemctl list-unit-files --type=target
```

Change default target:

```bash
sudo systemctl set-default multi-user.target
```

Change to graphical target:

```bash
sudo systemctl set-default graphical.target
```

**Important:** Targets are not ordinary services. They are used to organize other units and coordinate system states.

---

# 9. Mount Units (.mount)

## What is a mount?

Mounting makes a filesystem accessible at a particular directory in the Linux filesystem hierarchy.

For example, a storage device may be mounted at:

```text
/mnt/data
```

A mount unit manages a filesystem mount point.

### Investigate mounted filesystems

```bash
findmnt
```

Display block devices:

```bash
lsblk
```

Display mount units:

```bash
systemctl list-units --type=mount
```

Check a particular mount:

```bash
systemctl status mnt-data.mount
```

### Where are mount units stored?

They may be generated from:

```text
/etc/fstab
```

They can also be defined using systemd mount unit files.

Example mount file:

```text
/etc/systemd/system/mnt-data.mount
```

Example:

```ini
[Unit]
Description=Data filesystem

[Mount]
What=/dev/sdb1
Where=/mnt/data
Type=ext4

[Install]
WantedBy=multi-user.target
```

**Important:** The mount unit filename is derived from its mount path. For example, `/mnt/data` becomes `mnt-data.mount`.

Do not copy the example device name without checking your actual storage configuration.

---

# 10. Automount Units (.automount)

## What is automount?

An automount unit automatically triggers mounting when a filesystem path is accessed.

Instead of mounting a filesystem immediately during startup, Linux can wait until someone accesses the directory.

### Uses

- Network filesystems.
- External storage.
- On-demand filesystem access.
- Reducing unnecessary mounts during startup.

Example:

```text
mnt-data.automount
```

Investigate automount units:

```bash
systemctl list-units --type=automount
```

Check one:

```bash
systemctl status mnt-data.automount
```

An automount normally works with a matching mount unit.

---

# 11. Swap Units (.swap)

## What is swap?

Swap is storage space used by Linux as an extension of memory management.

Linux can move less-active memory pages from RAM to swap storage.

Swap can be a partition or a file.

### Investigate swap

```bash
swapon --show
```

Display memory and swap usage:

```bash
free -h
```

List swap units:

```bash
systemctl list-units --type=swap
```

Example unit:

```text
swapfile.swap
```

Swap configuration may be generated from `/etc/fstab`.

---

# 12. Device Units (.device)

## What is a device unit?

Device units represent hardware devices known to systemd through the Linux device-management infrastructure.

Examples include:
- Disk devices.
- USB devices.
- Network devices.
- Other hardware exposed through the device tree.

Investigate hardware:

```bash
lsblk
```

```bash
lsusb
```

```bash
lspci
```

List device units:

```bash
systemctl list-units --type=device
```

Device units are generally generated dynamically. They are not normally written manually like service units.

---

# 13. Slice Units (.slice)

## What is a slice?

A slice organizes groups of processes into a hierarchy for resource management.

It is useful for controlling and organizing CPU and memory resources.

Common examples:

```text
system.slice
user.slice
machine.slice
```

Investigate slices:

```bash
systemctl list-units --type=slice
```

Check a particular slice:

```bash
systemctl status system.slice
```

Inspect resource properties:

```bash
systemctl show system.slice
```

---

# 14. Scope Units (.scope)

## What is a scope?

A scope manages a group of processes that were started outside systemd but are registered with it.

Unlike a service, a scope does not normally define how to start its own process.

Examples include certain user sessions and externally created process groups.

List scopes:

```bash
systemctl list-units --type=scope
```

---

# 15. Understanding systemd Unit File Locations

This is particularly important when investigating a Linux machine.

Systemd searches different directories for unit files.

### System-wide unit locations

| Directory | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-created units and overrides |
| `/run/systemd/system/` | Runtime units and temporary configuration |
| `/usr/local/lib/systemd/system/` | Locally installed system units |
| `/usr/lib/systemd/system/` | Distribution and package-provided units on Fedora/RHEL and other systems |
| `/lib/systemd/system/` | Common package unit location on Debian/Ubuntu systems; may link to `/usr/lib/systemd/system/` |

### User-level unit locations

```text
~/.config/systemd/user/
```

User-created unit files.

```text
/usr/lib/systemd/user/
```

System-provided user unit files on many distributions.

### Find a unit file

```bash
systemctl show -p FragmentPath nginx.service
```

Display all unit search paths:

```bash
systemd-analyze unit-paths
```

Inspect a unit's configuration:

```bash
systemctl cat nginx.service
```

### Understanding overrides

Administrators can customize an existing unit without modifying its original package-provided file.

Create an override:

```bash
sudo systemctl edit nginx.service
```

Systemd stores administrator overrides under:

```text
/etc/systemd/system/nginx.service.d/
```

Reload configuration after manually creating or changing unit files:

```bash
sudo systemctl daemon-reload
```

This makes systemd reread unit definitions.

---

# 16. Important systemctl Investigation Commands

| Command | Purpose |
|---|---|
| `systemctl status` | General systemd status |
| `systemctl list-units` | List loaded units |
| `systemctl list-unit-files` | List installed unit files |
| `systemctl list-dependencies` | Show unit dependencies |
| `systemctl cat` | Display unit configuration |
| `systemctl show` | Display unit properties |
| `systemctl is-active` | Check whether a unit is active |
| `systemctl is-enabled` | Check whether a unit is enabled |
| `systemctl is-failed` | Check whether a unit failed |
| `systemctl daemon-reload` | Reload unit definitions |
| `systemctl reset-failed` | Clear recorded failed state |
| `systemctl get-default` | Show default startup target |
| `systemctl list-jobs` | Show current systemd jobs |
| `systemd-analyze blame` | Show startup time by unit |
| `systemd-analyze critical-chain` | Investigate startup dependencies and timing |

---

# 17. Practical Investigation Exercise

Run these commands on your Linux machine.

### Investigate services

```bash
systemctl list-units --type=service
```

### Investigate sockets

```bash
systemctl list-units --type=socket
```

### Investigate timers

```bash
systemctl list-timers
```

### Investigate paths

```bash
systemctl list-units --type=path
```

### Investigate targets

```bash
systemctl list-units --type=target
```

### Investigate mounts

```bash
systemctl list-units --type=mount
```

### Investigate devices

```bash
systemctl list-units --type=device
```

### Investigate all failed units

```bash
systemctl --failed
```

---

# 18. Final Summary

Remember the purpose of each unit:

- `.service`: Runs and manages a program.
- `.socket`: Listens for communication and can activate a service.
- `.timer`: Schedules a unit.
- `.path`: Monitors filesystem paths.
- `.target`: Groups units and coordinates system states.
- `.mount`: Mounts a filesystem.
- `.automount`: Triggers mounting when a path is accessed.
- `.swap`: Manages swap storage.
- `.device`: Represents hardware devices.
- `.slice`: Organizes processes for resource management.
- `.scope`: Manages externally created process groups.

## Official documentation

- systemd unit documentation: https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html
- systemd service documentation: https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html
- systemd timer documentation: https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html
- systemd socket documentation: https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html

Always check your distribution's documentation because paths and available unit features can differ between Linux distributions and systemd versions.
