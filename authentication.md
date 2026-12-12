# Linux Authentication Management Tools
## Authselect (Red Hat) and pam-auth-update (Ubuntu/Debian)

## 1. Introduction

Linux uses PAM (Pluggable Authentication Modules) to manage user authentication.

PAM determines how users authenticate when accessing services such as:

- Logging into Linux.
- Connecting through SSH.
- Using sudo.
- Changing passwords.
- Accessing protected system resources.

Different Linux distributions provide different tools for managing PAM configurations.

| Distribution | PAM management tool |
|---|---|
| Red Hat Enterprise Linux | Authselect |
| Rocky Linux | Authselect |
| AlmaLinux | Authselect |
| Fedora | Authselect |
| Ubuntu | pam-auth-update |
| Debian | pam-auth-update |

**Important distinction:**

PAM is the authentication framework. Authselect and pam-auth-update are tools used to manage its configuration.

---

# PART ONE: AUTHSELECT ON RED HAT

## 2. What is Authselect?

Authselect is a Linux authentication configuration management tool used by Red Hat-based distributions.

It allows administrators to select authentication profiles instead of manually configuring every PAM file.

An authentication profile defines how the system handles user identities and authentication.

For example, an organization might authenticate users through:

- Local Linux accounts.
- LDAP.
- Microsoft Active Directory.
- SSSD.
- Winbind.

Authselect helps configure the system to use the appropriate authentication source.

## 3. Why is Authselect used?

Common uses include:

1. Managing authentication profiles.
2. Configuring local and remote authentication.
3. Integrating Linux with LDAP.
4. Integrating Linux with Microsoft Active Directory through supported identity providers.
5. Enabling authentication features such as account lockout and smart-card authentication.
6. Managing PAM and NSS configuration consistently.

## 4. Important Authselect profiles

Authselect provides different profiles depending on the distribution and version.

| Profile | Purpose |
|---|---|
| minimal | Basic local user authentication |
| local | Local authentication using system account files |
| sssd | Authentication through SSSD |
| winbind | Authentication using Winbind, commonly for Active Directory integration |

The available profiles depend on the installed Authselect version.

### Understanding SSSD

SSSD means System Security Services Daemon.

It allows Linux systems to communicate with remote identity providers such as LDAP and Active Directory.

### Understanding Winbind

Winbind allows Linux systems to communicate with Windows domain services and retrieve domain identity information.

---

## 5. Important Authselect commands and their uses

### 5.1 Check Authselect version

```bash
authselect --version
```

Purpose:

Displays the installed Authselect version.

### 5.2 Display current authentication profile

```bash
sudo authselect current
```

Purpose:

Shows the profile currently selected on the system and its enabled features.

Example output:

```text
Profile ID: sssd
Enabled features:
- with-mkhomedir
- with-faillock
```

Explanation:

- `Profile ID: sssd` means the system uses the SSSD profile.
- `with-mkhomedir` enables automatic home-directory creation when supported and configured.
- `with-faillock` enables the supported failed-login lockout configuration.

### 5.3 List available profiles

```bash
sudo authselect list
```

Purpose:

Displays the authentication profiles available for selection.

### 5.4 Display profile information

```bash
sudo authselect show sssd
```

Purpose:

Displays information about the selected profile's configuration and available features.

### 5.5 Display profile requirements

```bash
sudo authselect requirements sssd
```

Purpose:

Displays requirements that must be satisfied before using the profile.

For example, an SSSD-based configuration requires the relevant SSSD setup.

### 5.6 Select an authentication profile

```bash
sudo authselect select sssd
```

Purpose:

Selects the SSSD authentication profile.

Another example:

```bash
sudo authselect select minimal
```

Purpose:

Selects a minimal profile for local authentication, where available.

**Warning:** Do not change a production authentication profile without first checking the current configuration and understanding the consequences.

### 5.7 Enable a profile feature

```bash
sudo authselect enable-feature with-faillock
```

Purpose:

Enables the `with-faillock` feature in the current profile.

This supports failed-login lockout policies.

### 5.8 Disable a profile feature

```bash
sudo authselect disable-feature with-faillock
```

Purpose:

Disables the specified feature in the current profile.

### 5.9 Apply configuration changes

```bash
sudo authselect apply-changes
```

Purpose:

Regenerates the managed authentication configuration after profile changes.

### 5.10 Check configuration integrity

```bash
sudo authselect check
```

Purpose:

Checks whether the current Authselect configuration is valid and consistent.

### 5.11 Create a custom profile

```bash
sudo authselect create-profile my-profile -b sssd
```

Purpose:

Creates a custom profile named `my-profile` based on the SSSD profile.

Custom profiles are stored under:

```text
/etc/authselect/custom/
```

### 5.12 View help

```bash
authselect --help
```

For help on a particular command:

```bash
authselect select --help
```

---

## 6. Important Authselect directories and files

| Location | Purpose |
|---|---|
| `/etc/authselect/` | Authselect configuration and state |
| `/etc/authselect/custom/` | Administrator-created profiles |
| `/usr/share/authselect/` | Distribution-provided profiles |
| `/etc/pam.d/` | PAM service configuration files |
| `/etc/nsswitch.conf` | Controls where the system looks up user and group information |

Authselect manages selected PAM and NSS configuration files. Avoid editing generated files directly because later Authselect operations can overwrite manual changes.

---

# PART TWO: PAM-AUTH-UPDATE ON UBUNTU

## 7. What is pam-auth-update?

Ubuntu and Debian do not normally use Authselect.

They use a tool called `pam-auth-update`.

`pam-auth-update` manages the system's central PAM authentication policy using predefined profiles supplied by installed packages.

It allows administrators to enable or disable available PAM profiles.

It is not an exact replacement for Authselect, but it performs a related PAM profile-management role.

## 8. Why is pam-auth-update used?

Common uses include:

1. Managing available PAM authentication profiles.
2. Enabling authentication modules.
3. Disabling authentication modules.
4. Updating common PAM configuration.
5. Managing PAM profiles installed by packages.
6. Maintaining consistent authentication rules across services.

## 9. Install pam-auth-update

On Ubuntu, update the package list:

```bash
sudo apt update
```

Install the required PAM packages:

```bash
sudo apt install libpam-runtime libpam-modules
```

Check whether the command is available:

```bash
which pam-auth-update
```

Display its help:

```bash
pam-auth-update --help
```

## 10. Important pam-auth-update commands and their uses

### 10.1 Open the interactive configuration interface

```bash
sudo pam-auth-update
```

Purpose:

Opens an interactive interface where you can select available PAM profiles.

You may see options that can be enabled or disabled using the keyboard.

The available profiles depend on the installed packages.

### 10.2 Enable a profile

```bash
sudo pam-auth-update --enable profile
```

Purpose:

Enables a particular available PAM profile.

Replace `profile` with the actual profile name.

### 10.3 Disable a profile

```bash
sudo pam-auth-update --disable profile
```

Purpose:

Disables a particular available PAM profile.

Replace `profile` with its actual name.

### 10.4 Force configuration update

```bash
sudo pam-auth-update --force
```

Purpose:

Rewrites the managed common PAM configuration without prompting.

**Warning:** This can overwrite local changes in the managed configuration. Do not use it casually.

### 10.5 Remove a profile

```bash
sudo pam-auth-update --remove profile
```

Purpose:

Removes a profile from the system's PAM configuration.

This is useful when removing a PAM module package that previously supplied the profile.

### 10.6 View the available PAM profiles

```bash
ls -l /usr/share/pam-configs/
```

Purpose:

Displays the PAM profiles supplied by installed packages.

### 10.7 View the common authentication configuration

```bash
cat /etc/pam.d/common-auth
```

Purpose:

Displays common authentication rules.

### 10.8 View account configuration

```bash
cat /etc/pam.d/common-account
```

Purpose:

Displays common account validation rules.

### 10.9 View password configuration

```bash
cat /etc/pam.d/common-password
```

Purpose:

Displays common password management rules.

### 10.10 View session configuration

```bash
cat /etc/pam.d/common-session
```

Purpose:

Displays common session management rules.

---

## 11. Important Ubuntu PAM directories and files

| Location | Purpose |
|---|---|
| `/etc/pam.d/` | PAM configuration directory |
| `/etc/pam.d/common-auth` | Common authentication rules |
| `/etc/pam.d/common-account` | Account validation rules |
| `/etc/pam.d/common-password` | Password management rules |
| `/etc/pam.d/common-session` | Session management rules |
| `/usr/share/pam-configs/` | PAM profiles supplied by packages |

The `common-*` files are included by service-specific PAM files.

For example:

```text
/etc/pam.d/sshd
/etc/pam.d/sudo
/etc/pam.d/login
```

These files may include the common PAM configuration.

---

# PART THREE: UNDERSTANDING PAM

## 12. The four main PAM management groups

PAM configuration is divided into four major types.

| Type | Meaning | Function |
|---|---|---|
| auth | Authentication | Verifies the user's identity |
| account | Account management | Checks whether the account is allowed to access a service |
| password | Password management | Controls password changes |
| session | Session management | Handles actions when a session starts or ends |

### Example: A user logging into Ubuntu

1. `auth`: Checks the user's identity, commonly through a password.
2. `account`: Checks whether the account is permitted to log in.
3. `session`: Performs tasks associated with starting the session.
4. `password`: Used when the user changes their password.

The password group is not necessarily executed during every login.

## 13. Understanding a PAM configuration line

Example:

```text
auth required pam_unix.so
```

Explanation:

| Part | Meaning |
|---|---|
| `auth` | Authentication category |
| `required` | The module must succeed, although PAM continues processing other modules |
| `pam_unix.so` | PAM module that provides traditional Unix authentication |

### Common PAM control values

| Control | Meaning |
|---|---|
| required | Must succeed, but processing continues |
| requisite | Must succeed; failure normally stops processing immediately |
| sufficient | Success may be enough, depending on earlier required failures |
| optional | Failure normally does not determine the overall result |
| include | Includes rules from another PAM configuration file |
| substack | Includes another group of PAM rules as a substack |

---

# PART FOUR: COMPARISON

## 14. Authselect versus pam-auth-update

| Feature | Authselect | pam-auth-update |
|---|---|---|
| Main distributions | Red Hat-based | Ubuntu and Debian |
| Main purpose | Manage authentication profiles and identity sources | Manage packaged PAM profiles |
| PAM management | Yes | Yes |
| NSS management | Yes | Not its primary purpose |
| Main command | `authselect` | `pam-auth-update` |
| Profile directory | `/usr/share/authselect/` | `/usr/share/pam-configs/` |
| Custom profiles | `/etc/authselect/custom/` | Package-provided profiles are the normal mechanism |
| Main managed configuration | PAM and NSS files | Common PAM configuration |

## 15. Quick command reference

### Red Hat, Rocky Linux and AlmaLinux

```bash
authselect --version
sudo authselect current
sudo authselect list
sudo authselect show sssd
sudo authselect requirements sssd
sudo authselect check
sudo authselect enable-feature with-faillock
sudo authselect disable-feature with-faillock
sudo authselect apply-changes
```

### Ubuntu and Debian

```bash
sudo apt update
sudo apt install libpam-runtime libpam-modules

which pam-auth-update
pam-auth-update --help
sudo pam-auth-update

ls -l /usr/share/pam-configs/
ls -l /etc/pam.d/

cat /etc/pam.d/common-auth
cat /etc/pam.d/common-account
cat /etc/pam.d/common-password
cat /etc/pam.d/common-session
```

---

## 16. Security precautions

PAM is a critical part of Linux security.

Incorrect configuration can prevent users and administrators from logging in.

Before modifying PAM:

1. Back up the configuration.
2. Understand the purpose of the module you are changing.
3. Keep an active administrator session open.
4. Test changes in a virtual machine first.
5. Have console or recovery access available.
6. Avoid manually editing files managed by Authselect or pam-auth-update unless you understand the management process.

### Ubuntu backup

```bash
sudo cp -a /etc/pam.d /etc/pam.d.backup
```

### Red Hat backup

```bash
sudo authselect current
sudo authselect backup-list
```

Authselect also supports creating named backups when applying changes. Consult `authselect apply-changes --help` for the available backup options.

---

## 17. Final points to remember

**Red Hat-based Linux:**

```text
PAM → Authselect → Authentication profiles
```

**Ubuntu/Debian:**

```text
PAM → pam-auth-update → Packaged PAM profiles
```

Remember:

- PAM is the authentication framework.
- Authselect manages authentication profiles and related identity configuration on Red Hat-based systems.
- pam-auth-update manages packaged PAM profiles on Ubuntu and Debian.
- Both help administrators manage how Linux services authenticate users.
- Both must be used carefully because authentication errors can lock users out.
