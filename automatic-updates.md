# Linux Automatic Security Updates

## 1. Introduction

Linux distributions regularly release updates to fix bugs, improve performance and correct security vulnerabilities.

Normally, an administrator manually checks for and installs updates.

However, Linux provides tools that can automatically download and install security updates without requiring the administrator to run update commands every time.

This is called **Automatic Security Updates**.

### Why are automatic security updates important?

1. They help protect systems against known vulnerabilities.
2. They reduce the need for manual updates.
3. They help keep servers secure.
4. They reduce the time a system remains vulnerable.
5. They help administrators maintain multiple machines.

**Important:** Automatic updates do not replace backups, monitoring or security audits.

---

# 2. Identify Your Linux Distribution

Before installing an automatic update package, identify your Linux distribution.

Run:

```bash
cat /etc/os-release
```

Example:

```text
NAME="Ubuntu"
VERSION="24.04 LTS"
ID=ubuntu
```

The `ID` field identifies the distribution.

| Distribution | Package manager |
|---|---|
| Ubuntu | APT |
| Debian | APT |
| Fedora | DNF |
| RHEL | DNF |
| Rocky Linux | DNF |
| AlmaLinux | DNF |

Different distributions use different automatic update tools.

---

# PART A: UBUNTU AND DEBIAN

# 3. Understanding unattended-upgrades

Ubuntu and Debian use a package called:

```text
unattended-upgrades
```

It automatically installs updates selected by the APT configuration.

It is commonly configured to install security updates automatically.

## 3.1 Install unattended-upgrades

First, update the package index:

```bash
sudo apt update
```

Install the package:

```bash
sudo apt install unattended-upgrades
```

You can also install:

```bash
sudo apt install apt-listchanges
```

`apt-listchanges` is optional. It helps display package changelog information.

It is not responsible for automatically installing updates.

## 3.2 Enable automatic updates

Run:

```bash
sudo dpkg-reconfigure unattended-upgrades
```

A configuration window will appear.

Choose:

```text
Yes
```

This enables automatic installation of eligible updates.

## 3.3 Understand the configuration files

There are two important configuration files.

### File 1: 20auto-upgrades

Location:

```text
/etc/apt/apt.conf.d/20auto-upgrades
```

Open it:

```bash
sudo nano /etc/apt/apt.conf.d/20auto-upgrades
```

A common configuration looks like this:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Explanation:

| Configuration | Meaning |
|---|---|
| Update-Package-Lists | Automatically refresh package lists |
| Unattended-Upgrade | Automatically install eligible updates |
| "1" | Run daily |
| "0" | Disable the operation |

For example:

```text
APT::Periodic::Update-Package-Lists "1";
```

Means APT should refresh its package lists daily.

```text
APT::Periodic::Unattended-Upgrade "1";
```

Means eligible unattended upgrades should run daily.

### File 2: 50unattended-upgrades

Location:

```text
/etc/apt/apt.conf.d/50unattended-upgrades
```

Open it:

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

This file determines which repository origins are allowed to provide automatic updates.

Look for:

```text
Unattended-Upgrade::Allowed-Origins
```

This setting is important because you can restrict automatic updates to trusted distribution repositories, such as security repositories.

**Important:** Do not blindly replace the default configuration. Ubuntu and Debian have different repository names and configurations.

To inspect the allowed origins:

```bash
grep -n -A20 'Allowed-Origins' /etc/apt/apt.conf.d/50unattended-upgrades
```

To inspect your configured repositories:

```bash
apt-cache policy
```

## 3.4 Check whether automatic updates are enabled

Check the configuration:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Check systemd timers:

```bash
systemctl list-timers 'apt-*'
```

Check the service:

```bash
systemctl status unattended-upgrades
```

**Note:** The unattended-upgrades service may be inactive after completing its work. This is normal for a service that runs as a one-time operation. Check the timer and logs as well.

## 3.5 Test automatic updates

Before allowing updates to install, you can simulate the operation.

Run:

```bash
sudo unattended-upgrade --dry-run --debug
```

### What does dry-run mean?

Dry-run means simulation.

The command checks what would happen without actually installing the updates.

The `--debug` option displays additional information.

When you are ready to install eligible updates immediately, run:

```bash
sudo unattended-upgrade --debug
```

Be aware that this command can install updates.

## 3.6 Check available updates

Run:

```bash
sudo apt update
```

Then:

```bash
apt list --upgradable
```

This displays packages that have available upgrades.

Remember that not every available upgrade is necessarily eligible for automatic installation. The allowed origins and other APT settings determine eligibility.

## 3.7 Check automatic update logs

Log directory:

```text
/var/log/unattended-upgrades/
```

Main log:

```text
/var/log/unattended-upgrades/unattended-upgrades.log
```

Package installation log:

```text
/var/log/unattended-upgrades/unattended-upgrades-dpkg.log
```

Read the main log:

```bash
sudo less /var/log/unattended-upgrades/unattended-upgrades.log
```

Read the package installation log:

```bash
sudo less /var/log/unattended-upgrades/unattended-upgrades-dpkg.log
```

You can also check systemd logs:

```bash
sudo journalctl -u unattended-upgrades
```

---

# PART B: FEDORA, RHEL, ROCKY LINUX AND ALMALINUX

# 4. Understanding DNF automatic updates

Distributions using DNF can use automatic update components.

The common package for DNF4 systems is:

```text
dnf-automatic
```

For Fedora releases using DNF5, the automatic-update plugin and its package name may differ.

Check your DNF version:

```bash
dnf --version
```

On systems with DNF5:

```bash
dnf5 --version
```

## 4.1 Install dnf-automatic

For a DNF4-based system:

```bash
sudo dnf install dnf-automatic
```

For Fedora using DNF5, search for the available automatic-update plugin:

```bash
dnf search automatic
```

Install the appropriate plugin for your Fedora release.

Do not assume that DNF4 package names and service names apply to DNF5.

## 4.2 Configure automatic security updates

For DNF4, the configuration file is:

```text
/etc/dnf/automatic.conf
```

Open it:

```bash
sudo nano /etc/dnf/automatic.conf
```

Find the `[commands]` section.

Set:

```ini
[commands]
upgrade_type = security
apply_updates = yes
```

Explanation:

| Option | Meaning |
|---|---|
| upgrade_type = default | Select normal available updates |
| upgrade_type = security | Select security-related updates |
| apply_updates = yes | Install selected updates |
| apply_updates = no | Download updates without installing them |

For automatic security installation, use:

```ini
upgrade_type = security
apply_updates = yes
```

**Important:** Security classification depends on repository metadata. Your repositories must provide the relevant security information.

## 4.3 Enable the automatic installation timer

On many DNF4 systems, use:

```bash
sudo systemctl enable --now dnf-automatic-install.timer
```

Explanation:

- `systemctl`: Manages systemd services and timers.
- `enable`: Configures automatic activation at boot.
- `--now`: Starts the timer immediately.
- `dnf-automatic-install.timer`: Schedules automatic update installation.

## 4.4 Verify the timer

Run:

```bash
systemctl status dnf-automatic-install.timer
```

Check the next scheduled execution:

```bash
systemctl list-timers dnf-automatic-install.timer
```

Check all DNF timers:

```bash
systemctl list-timers --all | grep dnf
```

## 4.5 Check logs

Run:

```bash
sudo journalctl -u dnf-automatic
```

You can inspect the timer and its service:

```bash
systemctl cat dnf-automatic-install.timer
```

```bash
systemctl cat dnf-automatic-install.service
```

Check DNF transaction history:

```bash
sudo dnf history
```

**Important:** DNF5 systems can have different plugin and systemd unit names. Follow the documentation for your specific Fedora release instead of enabling a DNF4 timer on a DNF5 system.

---

# PART C: SYSTEMD TIMERS AND SERVICES

# 5. Why do these tools use systemd timers?

Systemd is responsible for managing services and scheduled tasks on many Linux distributions.

A timer tells systemd when to start a service.

For example:

```text
dnf-automatic-install.timer
```

Schedules the automatic update installation service on systems that provide this unit.

A timer is different from a service:

| Component | Function |
|---|---|
| Timer | Determines when an operation should run |
| Service | Performs the actual operation |

## 5.1 Useful systemd commands

Check a timer:

```bash
systemctl status dnf-automatic-install.timer
```

Start a timer:

```bash
sudo systemctl start dnf-automatic-install.timer
```

Enable a timer:

```bash
sudo systemctl enable dnf-automatic-install.timer
```

Enable and start a timer:

```bash
sudo systemctl enable --now dnf-automatic-install.timer
```

Stop a timer:

```bash
sudo systemctl stop dnf-automatic-install.timer
```

Disable a timer:

```bash
sudo systemctl disable dnf-automatic-install.timer
```

List timers:

```bash
systemctl list-timers
```

List timers including inactive ones:

```bash
systemctl list-timers --all
```

## 5.2 Understand systemd status results

| Status | Meaning |
|---|---|
| active (waiting) | Timer is enabled and waiting for its next execution |
| active (running) | Service or timer operation is currently running |
| inactive (dead) | Unit is not currently running; may be normal for a completed one-shot service |
| disabled | Unit is not configured to start automatically |
| failed | The last execution failed |

Do not assume that an inactive one-shot service is broken. Check the timer and logs.

---

# PART D: AUTOMATIC UPDATES AND REBOOTS

# 6. Do automatic updates restart Linux?

Not necessarily.

Some updates require a reboot, particularly kernel updates.

Automatic package installation does not automatically mean the machine will reboot.

Before enabling automatic reboots on a server:

1. Make sure you have backups.
2. Check that important services start correctly after reboot.
3. Choose a maintenance window.
4. Make sure you can access the server after restarting.
5. Monitor the system after updates.

## 6.1 Check whether Ubuntu requires a reboot

Run:

```bash
test -f /var/run/reboot-required && echo "Reboot required" || echo "No reboot marker"
```

Possible results:

```text
Reboot required
```

Or:

```text
No reboot marker
```

This marker is commonly used by Ubuntu packages. Its absence is not a universal guarantee that no restart is needed.

---

# PART E: TROUBLESHOOTING

# 7. Automatic updates are not working

## Ubuntu and Debian

Refresh package lists:

```bash
sudo apt update
```

Check available upgrades:

```bash
apt list --upgradable
```

Check the periodic configuration:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Check timers:

```bash
systemctl list-timers 'apt-*'
```

Simulate an automatic upgrade:

```bash
sudo unattended-upgrade --dry-run --debug
```

Check logs:

```bash
sudo less /var/log/unattended-upgrades/unattended-upgrades.log
```

## Fedora, RHEL, Rocky Linux and AlmaLinux

Check the timer:

```bash
systemctl status dnf-automatic-install.timer
```

Check the next scheduled execution:

```bash
systemctl list-timers dnf-automatic-install.timer
```

Check logs:

```bash
sudo journalctl -u dnf-automatic
```

Check the configuration:

```bash
grep -n -E 'upgrade_type|apply_updates' /etc/dnf/automatic.conf
```

Remember that these DNF4 commands apply only where the corresponding package and units exist.

## 7.1 Why might security updates not appear?

Possible reasons:

1. The system is already up to date.
2. The package index is outdated.
3. The configured repository does not provide security metadata.
4. The allowed origins exclude the repository.
5. The available update is not classified as a security update.

Do not disable repository signature verification to solve an update problem.

---

# PART F: SECURITY BEST PRACTICES

# 8. Important practices

When using automatic updates:

- Use official distribution repositories.
- Verify repository signing keys.
- Avoid unknown or untrusted repositories.
- Review update logs regularly.
- Back up important information.
- Test updates on virtual machines before production deployment.
- Monitor services after updates.
- Plan server reboots carefully.
- Remember that third-party software installed outside the package manager may not receive these updates.

Automatic security updates are only one part of Linux system security.

---

# PART G: PRACTICAL LABORATORY

# 9. Ubuntu/Debian practical exercise

The following exercise helps you understand the complete process.

### Step 1: Identify your distribution

```bash
cat /etc/os-release
```

### Step 2: Refresh package information

```bash
sudo apt update
```

### Step 3: Install the automatic updater

```bash
sudo apt install unattended-upgrades
```

### Step 4: Enable automatic updates

```bash
sudo dpkg-reconfigure unattended-upgrades
```

Choose Yes.

### Step 5: Verify the configuration

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

### Step 6: Inspect allowed update origins

```bash
grep -n -A20 'Allowed-Origins' /etc/apt/apt.conf.d/50unattended-upgrades
```

### Step 7: Simulate automatic updates

```bash
sudo unattended-upgrade --dry-run --debug
```

### Step 8: Inspect logs

```bash
sudo less /var/log/unattended-upgrades/unattended-upgrades.log
```

### Step 9: Check available updates

```bash
apt list --upgradable
```

You have now installed, enabled, tested and inspected the automatic update mechanism.

---

# 10. Quick Command Reference

| Task | Ubuntu/Debian | DNF4 systems |
|---|---|---|
| Install updater | `sudo apt install unattended-upgrades` | `sudo dnf install dnf-automatic` |
| Configure | `sudo dpkg-reconfigure unattended-upgrades` | Edit `/etc/dnf/automatic.conf` |
| Enable automatic updates | Configure APT periodic settings | Enable installation timer |
| Check status | `systemctl status unattended-upgrades` | `systemctl status dnf-automatic-install.timer` |
| Check schedule | `systemctl list-timers 'apt-*'` | `systemctl list-timers dnf-automatic-install.timer` |
| Check logs | `sudo less /var/log/unattended-upgrades/unattended-upgrades.log` | `sudo journalctl -u dnf-automatic` |

---

# 11. Official Documentation

### Ubuntu

https://documentation.ubuntu.com/server/how-to/software/automatic-updates/

### Debian

https://wiki.debian.org/UnattendedUpgrades

### Fedora

https://docs.fedoraproject.org/

### DNF

https://dnf.readthedocs.io/

### Red Hat Enterprise Linux

https://docs.redhat.com/

---

# 12. Final Summary

Remember these two important tools:

**Ubuntu/Debian:**

```bash
unattended-upgrades
```

**Fedora/RHEL/Rocky Linux/AlmaLinux (DNF4):**

```bash
dnf-automatic
```

The main purpose of both is to automate the installation of updates.

The important things to understand are:

1. How to install the package.
2. How to configure automatic updates.
3. How to enable the scheduled operation.
4. How to verify that it is working.
5. How to read its logs.
6. How to troubleshoot failures.
7. How to manage reboots safely.

**My recommendation:** Practise on an Ubuntu virtual machine first, then repeat the exercise on a Rocky Linux or Fedora virtual machine. This will help you understand both APT and DNF automatic update management.
