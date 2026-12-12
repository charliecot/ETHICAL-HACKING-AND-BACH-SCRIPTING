# Linux Package Management: RPM, DNF and Package Source Verification

## 1. Introduction

Linux distributions use package managers to install, update, remove and verify software.

Package management is important because it helps you:
- Install applications and system tools.
- Update installed software.
- Remove unnecessary packages.
- Resolve software dependencies.
- Verify package integrity and authenticity.
- Identify where software comes from.

This document focuses on RPM and DNF, with additional instructions for checking software sources on common RPM-based distributions.

---

## 2. Understanding RPM and DNF

### RPM

RPM stands for **Red Hat Package Manager**.

It is a package format and package-management tool used by distributions such as:
- Fedora
- Red Hat Enterprise Linux (RHEL)
- Rocky Linux
- AlmaLinux
- CentOS Stream
- openSUSE

RPM package files normally have the `.rpm` extension.

Example:

```bash
sudo rpm -ivh package.rpm
```

### DNF

DNF stands for **Dandified YUM**.

It is a higher-level package manager that manages RPM packages, dependencies and software repositories.

It is used by distributions such as Fedora, RHEL, Rocky Linux, AlmaLinux and CentOS Stream.

Example:

```bash
sudo dnf install nginx
```

### Difference between RPM and DNF

| RPM | DNF |
|---|---|
| Works directly with RPM packages. | Manages packages and dependencies. |
| Can install a local RPM file. | Can download packages from repositories. |
| Can query installed packages. | Can search and manage repositories. |
| Can verify RPM signatures. | Can automatically check package signatures using configured repository keys. |

Think of RPM as the package-level tool and DNF as the tool that manages the complete installation process.

---

## 3. RPM Commands and Options

### Install a package

```bash
sudo rpm -ivh package.rpm
```

Options:

| Option | Meaning |
|---|---|
| `-i` | Install a package. |
| `-v` | Display detailed information. |
| `-h` | Display progress using hash marks. |

### Upgrade a package

```bash
sudo rpm -Uvh package.rpm
```

`-U` installs or upgrades a package.

### Remove a package

```bash
sudo rpm -e package-name
```

`-e` means erase.

### Query installed packages

```bash
rpm -qa
```

- `-q`: Query.
- `-a`: All installed packages.

Search for a particular package:

```bash
rpm -qa | grep nginx
```

### Display package information

```bash
rpm -qi nginx
```

### List files installed by a package

```bash
rpm -ql nginx
```

### Identify which package owns a file

```bash
rpm -qf /usr/bin/curl
```

This helps you identify which installed package provided a particular file.

---

## 4. DNF Commands and Options

### Install software

```bash
sudo dnf install nginx
```

### Remove software

```bash
sudo dnf remove nginx
```

### Update installed packages

```bash
sudo dnf upgrade
```

### Search for software

```bash
dnf search nginx
```

### Display package information

```bash
dnf info nginx
```

### List installed packages

```bash
dnf list installed
```

### List available packages

```bash
dnf list available
```

### Display enabled repositories

```bash
dnf repolist
```

### Display all repositories

```bash
dnf repolist --all
```

### Clear cached data

```bash
sudo dnf clean all
```

### Rebuild repository cache

```bash
sudo dnf makecache
```

### Display transaction history

```bash
dnf history
```

### Display details about a transaction

```bash
dnf history info 5
```

Replace `5` with the transaction ID.

---

## 5. Understanding Software Repositories

A repository is a location where software packages and their metadata are stored.

A repository can be hosted by:
- An official Linux distribution.
- A software vendor.
- A trusted third-party project.
- An organization operating its own software server.

For example, Fedora has official repositories from which DNF downloads software.

### Repository configuration locations

For DNF/YUM-based distributions:

```text
/etc/yum.repos.d/
```

This directory contains repository configuration files ending in `.repo`.

Example:

```text
/etc/yum.repos.d/fedora.repo
/etc/yum.repos.d/fedora-updates.repo
```

The exact files depend on the distribution.

### View repository configuration

```bash
ls -l /etc/yum.repos.d/
```

Display the contents of a repository file:

```bash
cat /etc/yum.repos.d/fedora.repo
```

A repository configuration can contain:

```ini
[example-repo]
name=Example Repository
baseurl=https://example.com/linux/packages/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-example
```

Meaning:

| Setting | Meaning |
|---|---|
| `[example-repo]` | Repository identifier. |
| `name` | Human-readable repository name. |
| `baseurl` | Location of the repository. |
| `enabled=1` | Enables the repository. |
| `gpgcheck=1` | Checks package signatures. |
| `repo_gpgcheck=1` | Checks repository metadata signatures, when supported by the repository. |
| `gpgkey` | Location of the public signing key. |

**Important:** Keep signature verification enabled. Do not disable it just because a package or repository produces a signature warning.

---

## 6. How to Verify That a Package Comes From a Trusted Source

This is an important security practice.

A package may install successfully but still come from an untrusted website or third-party repository.

You should check two things:

1. **Authenticity:** Was the package signed by a key belonging to the expected publisher?
2. **Integrity:** Has the package been modified or corrupted?

### 6.1 Verify a downloaded RPM package

Run:

```bash
rpm -K package.rpm
```

Or:

```bash
rpm --checksig -v package.rpm
```

A successful result should show valid signature and digest checks, commonly including:

```text
digests signatures OK
```

The exact output depends on the RPM version and signature format.

If the output reports a missing key, an invalid signature or a failed digest, do not install the package until you have investigated the problem.

### 6.2 List imported RPM signing keys

```bash
rpm -qa 'gpg-pubkey*'
```

Display details about an imported key:

```bash
rpm -qi gpg-pubkey-xxxxxxxx-xxxxxxxx
```

The key ID shown by RPM is not enough by itself to prove that a key is trustworthy.

Compare the complete key fingerprint with the fingerprint published by the software vendor through its official website or another independently trusted channel.

### 6.3 Check the source of an installed package

For DNF-based systems, you can inspect package information:

```bash
dnf info nginx
```

You can also inspect package transaction history:

```bash
dnf history
```

Then:

```bash
dnf history info TRANSACTION_ID
```

Replace `TRANSACTION_ID` with the actual transaction number.

These commands can help identify the repository used during installation. The exact information available depends on the DNF version and transaction history.

**Remember:** The package vendor or packager field does not, by itself, prove which repository supplied the package.

---

## 7. Verifying Repository Sources on Each Distribution

The commands differ depending on the Linux distribution. Do not assume every distribution uses DNF.

### 7.1 Fedora

Fedora uses DNF and RPM.

**Display enabled repositories:**

```bash
dnf repolist
```

**Display detailed repository information:**

```bash
dnf repolist -v
```

**List repository configuration files:**

```bash
ls -l /etc/yum.repos.d/
```

**Inspect Fedora repository configuration:**

```bash
grep -E '^\[|^name=|^baseurl=|^metalink=|^enabled=|^gpgcheck=|^repo_gpgcheck=|^gpgkey=' /etc/yum.repos.d/*.repo
```

**Check Fedora signing keys:**

```bash
ls -l /etc/pki/rpm-gpg/
```

Compare the key fingerprint against the official Fedora signing-key information before trusting a key.

Official security information:

https://fedoraproject.org/en/security/

### 7.2 Red Hat Enterprise Linux (RHEL)

RHEL uses DNF and RPM.

**Display enabled repositories:**

```bash
sudo dnf repolist
```

**Display detailed repository information:**

```bash
sudo dnf repolist -v
```

**Check repository configuration:**

```bash
ls -l /etc/yum.repos.d/
```

**Inspect configured GPG keys:**

```bash
ls -l /etc/pki/rpm-gpg/
```

**Verify a downloaded package:**

```bash
rpm --checksig -v package.rpm
```

For Red Hat systems, compare the signing key against the official Red Hat product signing keys.

Official Red Hat signing-key information:

https://access.redhat.com/security/team/key

### 7.3 Rocky Linux

Rocky Linux uses DNF and RPM.

**List enabled repositories:**

```bash
sudo dnf repolist
```

**Display detailed repository information:**

```bash
sudo dnf repolist -v
```

**Inspect repository files:**

```bash
ls -l /etc/yum.repos.d/
```

**Check Rocky Linux signing-key files:**

```bash
ls -l /etc/pki/rpm-gpg/
```

**Verify a downloaded RPM:**

```bash
rpm -K package.rpm
```

Rocky Linux publishes information about its GPG keys. Its official signing keys are normally included through the `rocky-gpg-keys` package.

Official Rocky Linux key information:

https://rockylinux.org/resources/gpg-key-info

### 7.4 AlmaLinux

AlmaLinux uses DNF and RPM.

**List enabled repositories:**

```bash
sudo dnf repolist
```

**Display detailed repository information:**

```bash
sudo dnf repolist -v
```

**Inspect repository configuration:**

```bash
ls -l /etc/yum.repos.d/
```

**Inspect installed GPG key files:**

```bash
ls -l /etc/pki/rpm-gpg/
```

**Verify a downloaded package:**

```bash
rpm --checksig -v package.rpm
```

Compare the signing-key fingerprint with the official AlmaLinux signing-key information before importing a new key.

Official website:

https://almalinux.org/

### 7.5 CentOS Stream

CentOS Stream uses DNF and RPM.

**List enabled repositories:**

```bash
sudo dnf repolist
```

**Display detailed repository information:**

```bash
sudo dnf repolist -v
```

**Inspect repository configuration:**

```bash
ls -l /etc/yum.repos.d/
```

**Inspect signing-key files:**

```bash
ls -l /etc/pki/rpm-gpg/
```

**Verify a downloaded RPM:**

```bash
rpm -K package.rpm
```

Use CentOS Project documentation and official CentOS signing-key information to establish which keys should be trusted.

Official website:

https://www.centos.org/

### 7.6 openSUSE

openSUSE uses RPM packages, but its normal package manager is **Zypper**, not DNF.

**List configured repositories:**

```bash
zypper repos
```

**Display detailed repository information:**

```bash
zypper repos --details
```

**Inspect repository configuration files:**

```bash
ls -l /etc/zypp/repos.d/
```

**Display package information:**

```bash
zypper info package-name
```

**Verify a downloaded RPM:**

```bash
rpm -K package.rpm
```

Zypper uses GPG checks to verify repository metadata and package authenticity. Do not accept an unknown signing key without checking its fingerprint against the official publisher's information.

Official Zypper documentation:

https://doc.opensuse.org/documentation/tumbleweed/zypper/

---

## 8. What About Ubuntu and Debian?

Ubuntu and Debian do not normally use RPM or DNF.

They use:
- `.deb` package files.
- APT as the package-management interface.
- `dpkg` as the lower-level package tool.

Their repository authentication process is different, but the security principle is the same.

### Display configured APT repositories

```bash
apt policy
```

Inspect repository configuration:

```bash
cat /etc/apt/sources.list
```

Also inspect:

```bash
ls -l /etc/apt/sources.list.d/
```

Newer systems commonly use `.sources` files in this directory.

### Update repository metadata

```bash
sudo apt update
```

APT checks repository metadata signatures using its trusted signing-key configuration.

### Inspect a package's source and candidate version

```bash
apt policy nginx
```

This helps identify the configured repository associated with the available package versions.

### Inspect repository signing-key configuration

Check the `Signed-By` setting in repository definitions:

```bash
grep -R "Signed-By" /etc/apt/sources.list.d/
```

The referenced keyring should be checked against the publisher's official fingerprint.

**Important:** Avoid using `apt-key` as a general method for adding new repository keys. Modern APT repository configurations should use dedicated keyring files and the `Signed-By` option.

Official Debian documentation:

https://manpages.debian.org/apt-secure

---

## 9. How to Add a Trusted Repository Safely

Before adding a repository:

1. Visit the software vendor's official website.
2. Confirm that the repository supports your exact distribution and version.
3. Obtain the repository configuration from the official vendor instructions.
4. Obtain the signing key from the official source.
5. Compare its fingerprint with the vendor's independently published fingerprint.
6. Ensure package signature verification is enabled.
7. Refresh the repository metadata.
8. Inspect the repository list before installing software.

For a DNF-based system, repository configuration files are normally stored in:

```text
/etc/yum.repos.d/
```

After adding a repository:

```bash
sudo dnf clean all
sudo dnf makecache
dnf repolist
```

Do not add a repository simply because a website provides an installation command. First establish who operates it and whether it is intended for your distribution.

---

## 10. Important Security Warnings

Avoid these practices:

### Do not disable GPG checks unnecessarily

Avoid:

```bash
sudo dnf install package-name --nogpgcheck
```

This bypasses package-signature verification.

### Do not blindly trust a signing key

A public key downloaded from an unknown website does not become trustworthy just because you imported it.

### Do not install packages from unknown websites

Prefer the official distribution repositories or the software publisher's verified repository.

### Do not confuse HTTPS with package authenticity

HTTPS protects the connection to a website. Package signatures provide an additional way to verify who signed the package and whether it has been altered.

### Do not assume a repository name proves its origin

A repository can be given almost any name in its configuration. Inspect its URL, signing key and publisher.

---

## 11. Quick Reference

| Task | Command |
|---|---|
| Install RPM package | `sudo rpm -ivh package.rpm` |
| Upgrade RPM package | `sudo rpm -Uvh package.rpm` |
| Remove RPM package | `sudo rpm -e package-name` |
| Query installed RPMs | `rpm -qa` |
| Display package information | `rpm -qi package-name` |
| Verify RPM signature | `rpm -K package.rpm` |
| List imported RPM keys | `rpm -qa 'gpg-pubkey*'` |
| Install using DNF | `sudo dnf install package-name` |
| Remove using DNF | `sudo dnf remove package-name` |
| Update packages | `sudo dnf upgrade` |
| Search for packages | `dnf search package-name` |
| List repositories | `dnf repolist` |
| Detailed repository list | `dnf repolist -v` |
| Clear DNF cache | `sudo dnf clean all` |
| Rebuild DNF cache | `sudo dnf makecache` |
| List Zypper repositories | `zypper repos --details` |
| List APT repository information | `apt policy` |

---

## 12. Important Directories to Remember

| Directory | Purpose |
|---|---|
| `/etc/yum.repos.d/` | DNF/YUM repository configuration files. |
| `/etc/pki/rpm-gpg/` | Common location for RPM signing-key files on RPM-based distributions. |
| `/var/cache/dnf/` | DNF cached data. |
| `/var/lib/rpm/` | RPM database location on systems using this database layout. |
| `/etc/zypp/repos.d/` | Zypper repository configuration files. |
| `/etc/apt/sources.list` | Traditional APT repository configuration. |
| `/etc/apt/sources.list.d/` | Additional APT repository configuration files. |
| `/etc/apt/keyrings/` | Common location for locally managed APT repository keyrings. |

---

## 13. Practical Exercise

Assume you are administering a Rocky Linux server.

You want to install Nginx, but first you need to establish that the software is coming from a trusted source.

Perform the following steps:

**Step 1: Identify your distribution**

```bash
cat /etc/os-release
```

**Step 2: List enabled repositories**

```bash
sudo dnf repolist
```

**Step 3: Inspect repository details**

```bash
sudo dnf repolist -v
```

**Step 4: Inspect repository configuration**

```bash
ls -l /etc/yum.repos.d/
```

**Step 5: Check signature-verification settings**

```bash
grep -E 'gpgcheck|repo_gpgcheck|gpgkey' /etc/yum.repos.d/*.repo
```

**Step 6: Check package information**

```bash
dnf info nginx
```

**Step 7: Install the package**

```bash
sudo dnf install nginx
```

**Step 8: Verify the installed package**

```bash
rpm -qi nginx
```

For a separately downloaded RPM file, also run:

```bash
rpm -K nginx-version.rpm
```

Do not install a downloaded RPM if its signature cannot be verified against a trusted publisher key.

---

## 14. Final Understanding

Remember these three concepts:

- **RPM:** Works with RPM packages and provides package-level operations and signature verification.
- **DNF:** Manages software installation, updates, dependencies and repositories on DNF-based distributions.
- **GPG signatures:** Help establish package authenticity and detect tampering.

The most important security habit is to verify both the repository and the package signing key before trusting software on a Linux server.
