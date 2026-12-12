# Linux Package Verification and Repository Authentication

## 1. Introduction

Package verification is the process of checking whether a software package:

1. Comes from the expected repository or source.
2. Has been downloaded from a trusted source.
3. Has a valid digital signature.
4. Has not been modified or corrupted.
5. Matches the package manager's recorded information after installation.

Different Linux distributions use different package managers. Therefore, the verification commands are not the same everywhere.

| Distribution | Package manager | Package format |
|---|---|---|
| Ubuntu | APT / DPKG | `.deb` |
| Debian | APT / DPKG | `.deb` |
| Fedora | DNF / RPM | `.rpm` |
| RHEL | DNF / RPM | `.rpm` |
| Rocky Linux | DNF / RPM | `.rpm` |
| AlmaLinux | DNF / RPM | `.rpm` |
| openSUSE | Zypper / RPM | `.rpm` |
| Arch Linux | Pacman | `.pkg.tar.zst` |

---

# PART 1: UBUNTU AND DEBIAN PACKAGE VERIFICATION

Ubuntu and Debian use APT to manage packages and DPKG to manage installed packages.

## 2. Check the Origin of a Package

### Command

```bash
apt policy nginx
```

This displays the installed version, available version, and repository information.

### Example output

```text
nginx:
  Installed: 1.24.0-2ubuntu7
  Candidate: 1.24.0-2ubuntu7
  Version table:
 *** 1.24.0-2ubuntu7 500
        500 http://archive.ubuntu.com/ubuntu noble/main amd64 Packages
        100 /var/lib/dpkg/status
```

### Explanation of the result

| Output | Meaning |
|---|---|
| `nginx` | Name of the package being checked. |
| `Installed` | Version currently installed on the computer. |
| `Candidate` | Version APT intends to install if you run an installation or upgrade. |
| `Version table` | Lists available package versions and their sources. |
| `***` | Marks the currently installed version. |
| `500` | APT priority assigned to that package source. |
| `archive.ubuntu.com` | Repository server supplying the package. |
| `noble` | Ubuntu release codename. |
| `main` | Ubuntu repository component. |
| `amd64` | Package architecture for 64-bit x86 systems. |
| `/var/lib/dpkg/status` | Information about the package installed on the system. |

### How to interpret it

If you are using Ubuntu and expect the package to come from an official Ubuntu repository, you should normally see a recognized Ubuntu repository, such as:

```text
archive.ubuntu.com
security.ubuntu.com
```

However, do not judge trust using the server name alone. Check the repository configuration and signing information too.

## 3. Check Configured APT Repositories

### Commands

```bash
cat /etc/apt/sources.list
```

To inspect additional repository configuration:

```bash
ls /etc/apt/sources.list.d/
```

On newer Ubuntu versions, repositories commonly use `.sources` files:

```bash
cat /etc/apt/sources.list.d/*.sources
```

### Example output

```text
Types: deb
URIs: http://archive.ubuntu.com/ubuntu/
Suites: noble noble-updates noble-backports
Components: main restricted universe multiverse
```

### Explanation

| Field | Meaning |
|---|---|
| `Types: deb` | Repository provides binary software packages. |
| `URIs` | Address of the repository server. |
| `Suites` | Ubuntu release and update sections. |
| `Components` | Categories of Ubuntu packages. |

### Ubuntu repository components

- `main`: Officially supported free and open-source software.
- `restricted`: Software with licensing restrictions, often hardware drivers.
- `universe`: Community-maintained free and open-source software.
- `multiverse`: Software with licensing or other restrictions.

**Important:** A repository being configured does not automatically mean it is trustworthy. You must also check its authentication.

## 4. Verify Repository Authentication

### Command

```bash
sudo apt update
```

APT downloads repository metadata and verifies its signatures using trusted signing keys.

### Successful result

You may see:

```text
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Hit:2 http://security.ubuntu.com/ubuntu noble-security InRelease
Reading package lists... Done
```

Meaning:

- `Hit`: Existing repository metadata was already current.
- `Get`: New metadata was downloaded.
- `Reading package lists... Done`: APT finished processing the repository metadata.

A successful update without signature errors is a good sign that repository metadata passed APT's authentication checks.

### Failed authentication examples

**Example 1:**

```text
The following signatures couldn't be verified
```

Meaning: APT could not verify the repository's signature.

**Example 2:**

```text
NO_PUBKEY ABCD1234567890
```

Meaning: APT does not have the public signing key needed to verify the repository.

**Example 3:**

```text
EXPKEYSIG
```

Meaning: The repository signing key has expired.

**What should you do?**

1. Confirm that the repository is legitimate.
2. Visit the repository owner's official documentation.
3. Check whether its signing key has been updated.
4. Follow the official instructions to update the key.
5. Run `sudo apt update` again.

Never disable signature verification just to make an installation work.

## 5. Check an Installed Package

### Command

```bash
dpkg -s nginx
```

### Example output

```text
Package: nginx
Status: install ok installed
Priority: optional
Section: httpd
Version: 1.24.0-2ubuntu7
Architecture: amd64
Depends: nginx-common
Description: small, powerful, scalable web/proxy server
```

### Explanation

| Output | Meaning |
|---|---|
| `Package` | Package name. |
| `Status` | Current installation state. |
| `install ok installed` | Package is recorded as successfully installed. |
| `Priority` | Package importance classification. |
| `Section` | Software category. |
| `Version` | Installed package version. |
| `Architecture` | CPU architecture for which the package was built. |
| `Depends` | Other packages required by this package. |
| `Description` | Short explanation of the software. |

**Note:** This command confirms the package's recorded installation state. It does not prove that the package came from an official repository.

## 6. Verify Installed Package Files

### Command

```bash
sudo dpkg --verify nginx
```

This checks files against the verification information recorded in the DPKG database.

### Possible results

**Result 1: No output**

```text
```

Meaning: No discrepancies were reported by this check.

**Result 2: Output containing a changed-file indicator**

```text
??5?????? /usr/sbin/nginx
```

Meaning: The file's recorded checksum does not match the current file.

The verification characters indicate which properties differ. In this example, `5` represents an MD5 checksum difference.

This can happen because:

- A file was modified manually.
- A configuration or program file was changed.
- The file was replaced or corrupted.

Investigate the file before deciding what to do.

**Important:** Not all package files have verification information. A clean result is not proof that the entire system is uncompromised.

## 7. View Available Package Information

### Command

```bash
apt show nginx
```

This displays package metadata.

You may see:

```text
Package: nginx
Version: 1.24.0-2ubuntu7
Architecture: amd64
Depends: nginx-common
Description: small, powerful, scalable web/proxy server
```

It helps you inspect package information before installation.

## 8. Check Which Repository Supplies a Package

### Command

```bash
apt-cache policy openssh-server
```

This is useful when multiple repositories provide the same package.

Check:

- Which version is installed.
- Which version is the candidate.
- Which repositories provide available versions.
- Whether an unexpected third-party repository has a higher priority.

---

# PART 2: FEDORA, RHEL, ROCKY LINUX AND ALMALINUX

These distributions use RPM packages and commonly use DNF for package management.

## 9. Check the Source of a Package

### Command

```bash
dnf info nginx
```

### Example output

```text
Name         : nginx
Version      : 1.24.0
Release      : 1.fc40
Architecture : x86_64
Repository   : fedora
```

### Explanation

| Output | Meaning |
|---|---|
| `Name` | Package name. |
| `Version` | Software version. |
| `Release` | Distribution-specific package release number. |
| `Architecture` | Hardware architecture. |
| `Repository` | Repository providing the package. |

If you expect the package to come from Fedora's official repository, check that the repository is the expected Fedora source.

## 10. List Configured Repositories

### Command

```bash
dnf repolist --all
```

Example:

```text
repo id          repo name
fedora           Fedora 40 - x86_64
updates          Fedora 40 - Updates
```

### Explanation

- `repo id`: Internal repository identifier.
- `repo name`: Human-readable repository name.
- `enabled`: Repository is available for package operations.
- `disabled`: Repository is configured but not currently enabled.

To inspect a specific repository:

```bash
dnf repoinfo fedora
```

This provides repository details such as its identifier, location, and configuration.

## 11. Verify RPM Package Signatures

### Command

```bash
rpm -K nginx-package.rpm
```

Example successful output:

```text
nginx-package.rpm: digests signatures OK
```

Meaning:

- The package's available digest checks passed.
- Its available digital signatures were verified.

A failed result may indicate a missing key, invalid signature, or damaged package.

### Check imported signing keys

```bash
rpm -qa gpg-pubkey
```

This lists imported RPM public signing keys.

**Important:** A signature is only useful if the signing key belongs to the publisher you intended to trust. Confirm the key fingerprint using the distribution's official documentation.

## 12. Verify an Installed RPM Package

### Command

```bash
rpm -V nginx
```

This checks installed package files against RPM's recorded metadata.

Possible output:

```text
S.5....T.  /usr/sbin/nginx
```

### Meaning of verification characters

| Character | Meaning |
|---|---|
| `S` | File size differs. |
| `M` | File permissions or file type differs. |
| `5` | MD5 checksum differs. |
| `D` | Device major/minor numbers differ. |
| `L` | Symbolic link target differs. |
| `U` | User ownership differs. |
| `G` | Group ownership differs. |
| `T` | Modification time differs. |
| `P` | File capabilities differ. |

A dot (`.`) means that particular property passed verification.

No output usually means no discrepancies were found among the checked attributes.

## 13. Check Which Repository Provides a Package

```bash
dnf repoquery --info nginx
```

This displays package information, including repository information where available.

To list enabled repositories:

```bash
dnf repolist
```

---

# PART 3: OPENSUSE

openSUSE uses Zypper for package management and RPM for package verification.

## 14. Check Package Information

```bash
zypper info nginx
```

This displays the package version, architecture, vendor, and other details.

Pay attention to:

- `Name`: Package name.
- `Version`: Package version.
- `Repository`: Repository associated with the package.
- `Vendor`: Publisher or vendor information.

## 15. List Repositories

```bash
zypper repos
```

Example:

```text
# | Alias      | Name
--+------------+----------------
1 | repo-oss   | Main Repository
2 | repo-update| Update Repository
```

The output helps identify which repositories are configured.

## 16. Verify an RPM Package

```bash
rpm -K package.rpm
```

This verifies the package's available signatures and digests.

To verify an installed package:

```bash
rpm -V package-name
```

The verification characters have the same meaning as in the RPM section above.

---

# PART 4: ARCH LINUX

Arch Linux uses Pacman to manage packages.

## 17. Check Package Information

```bash
pacman -Si nginx
```

This displays information about a package available in the configured repositories.

Important fields:

| Field | Meaning |
|---|---|
| `Repository` | Repository supplying the package. |
| `Name` | Package name. |
| `Version` | Package version. |
| `Architecture` | Supported architecture. |
| `Packager` | Package builder or maintainer. |
| `Validated By` | Validation methods available for the package. |

## 18. Check an Installed Package

```bash
pacman -Qi nginx
```

This displays information about the installed package.

Pay attention to:

- Version.
- Installation date.
- Packager.
- Install reason.
- Dependencies.

## 19. Verify Installed Package Files

```bash
pacman -Qkk nginx
```

This checks the installed package files against Pacman's local database.

Possible result:

```text
nginx: 150 total files, 0 altered files
```

Meaning:

- `150 total files`: Files recorded for the package.
- `0 altered files`: No differences were detected by this check.

If differences are found, investigate them.

## 20. Check Package Signature Configuration

Inspect:

```bash
grep -E 'SigLevel|LocalFileSigLevel|RemoteFileSigLevel' /etc/pacman.conf
```

Pacman uses signature verification settings to determine which package and database signatures must be trusted.

Do not disable signature verification as a shortcut.

---

# PART 5: IMPORTANT DIFFERENCES

## 21. Package Verification Commands Compared

| Task | Ubuntu/Debian | Fedora/RHEL | openSUSE | Arch |
|---|---|---|---|---|
| Package source | `apt policy` | `dnf info` | `zypper info` | `pacman -Si` |
| List repositories | Inspect APT sources | `dnf repolist` | `zypper repos` | Inspect `pacman.conf` |
| Check repository authentication | `apt update` | DNF repository metadata verification | Zypper repository signature checks | Pacman signature checks |
| Verify package signature | `debsig-verify` where configured | `rpm -K` | `rpm -K` | `pacman-key` / package signature verification |
| Verify installed files | `dpkg --verify` | `rpm -V` | `rpm -V` | `pacman -Qkk` |

**Important:** Package signature verification differs between distributions. For Ubuntu and Debian, APT normally authenticates signed repository metadata, which protects the package indexes and their package hashes. It does not ordinarily require a separate signature on every `.deb` package.

---

# PART 6: PRACTICAL SECURITY CHECKLIST

## 22. Before Installing a Package

Use this checklist when installing unfamiliar software.

- [ ] Identify the package name.
- [ ] Check which repository provides it.
- [ ] Confirm that the repository belongs to the expected publisher.
- [ ] Inspect the repository configuration.
- [ ] Check that repository authentication succeeds.
- [ ] Inspect the package version and architecture.
- [ ] Verify a downloaded package's signature when the distribution supports it.
- [ ] Avoid installing packages from unknown repositories.

## 23. After Installing a Package

- [ ] Confirm that the package is installed.
- [ ] Check its version.
- [ ] Check its recorded source where available.
- [ ] Verify installed package files.
- [ ] Investigate unexpected changes.
- [ ] Check its services and running processes if necessary.

---

# PART 7: PRACTICAL UBUNTU EXERCISE

Use Ubuntu to practise package verification.

### Step 1: Check your Ubuntu version

```bash
lsb_release -a
```

This identifies your distribution and release.

### Step 2: Check the package origin

```bash
apt policy curl
```

### Step 3: Inspect configured repositories

```bash
ls /etc/apt/sources.list.d/
```

### Step 4: Update repository metadata

```bash
sudo apt update
```

Pay attention to signature and authentication errors.

### Step 5: Inspect the installed package

```bash
dpkg -s curl
```

### Step 6: Verify the installed package files

```bash
sudo dpkg --verify curl
```

### Step 7: Compare your results

Ask yourself:

1. Where did the package come from?
2. Is the repository expected for my Ubuntu release?
3. Did APT successfully authenticate the repository metadata?
4. Is the package installed?
5. Did the file verification report any differences?

---

# FINAL CONCEPT

Remember that these are separate checks:

1. **Origin verification:** Where did the package come from?
2. **Repository authentication:** Is the repository metadata signed by a trusted key?
3. **Package signature verification:** Does the package's signature match a trusted publisher, where supported?
4. **File integrity verification:** Have installed package files changed from their recorded state?

A package can pass one check and fail another. For example, a package can come from a trusted repository but have a locally modified configuration file.

The goal is to understand all four checks rather than relying on only one command.
