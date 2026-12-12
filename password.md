# Ubuntu Password Policies and PAM Authentication
## Custom Password Configuration, PAM, and the `su` Command

# PART 1: UNDERSTANDING PAM

## 1. What is PAM?

PAM means **Pluggable Authentication Modules**.

It is a Linux authentication framework that allows applications to use different authentication methods.

For example, when you:
- Log in to Ubuntu.
- Change your password.
- Use `su` to switch users.
- Use `sudo` to execute commands as another user.

PAM can control how authentication is performed.

Instead of every application implementing its own authentication system, applications use PAM modules.

### Important PAM directories

| Path | Purpose |
|---|---|
| `/etc/pam.d/` | Application-specific PAM configuration files. |
| `/etc/security/` | Configuration for several PAM security modules. |
| `/usr/lib/security/` | PAM module libraries on many 64-bit Ubuntu installations. |
| `/usr/share/pam-configs/` | PAM configuration profiles used by `pam-auth-update`. |

To list PAM configuration files:

```bash
ls /etc/pam.d/
```

Examples include:

```text
common-auth
common-account
common-password
common-session
su
sudo
login
sshd
```

Each file controls PAM authentication for a particular service or shared authentication function.

---

# PART 2: PASSWORD QUALITY CONFIGURATION

## 2. What is pwquality?

`pwquality` is a library used to check the quality of passwords.

It helps enforce rules such as:

- Minimum password length.
- Required numbers.
- Required uppercase letters.
- Required lowercase letters.
- Required special characters.
- Rejection of passwords containing the username.
- Rejection of dictionary-based passwords.

Ubuntu uses the `pam_pwquality` PAM module to apply these checks when users create or change passwords.

## 3. Install the password quality module

Check whether it is installed:

```bash
dpkg -l libpam-pwquality
```

Install it if necessary:

```bash
sudo apt update
sudo apt install libpam-pwquality
```

## 4. Understand the configuration locations

The main configuration file is:

```text
/etc/security/pwquality.conf
```

But you do not have to put your personal configuration directly in this file.

You can create your own configuration file inside:

```text
/etc/security/pwquality.conf.d/
```

For example:

```text
/etc/security/pwquality.conf.d/99-custom-password.conf
```

This is called a configuration drop-in file.

It allows you to keep your own settings separate from the main configuration.

## 5. Create your own configuration file

First, create the directory if it does not exist:

```bash
sudo mkdir -p /etc/security/pwquality.conf.d/
```

Create your own file:

```bash
sudo nano /etc/security/pwquality.conf.d/99-custom-password.conf
```

Add:

```ini
# My custom Ubuntu password policy

# Minimum password length
minlen = 12

# Require at least one digit
dcredit = -1

# Require at least one uppercase letter
ucredit = -1

# Require at least one lowercase letter
lcredit = -1

# Require at least one special character
ocredit = -1

# Maximum consecutive identical characters
maxrepeat = 3

# Reject passwords containing the username
usercheck = 1

# Enable dictionary checking
dictcheck = 1

# Enforce the password policy when root changes a password
enforce_for_root
```

Save the file.

### Meaning of the settings

| Setting | Meaning |
|---|---|
| `minlen = 12` | Minimum password length of 12 characters. |
| `dcredit = -1` | Require at least one digit. |
| `ucredit = -1` | Require at least one uppercase letter. |
| `lcredit = -1` | Require at least one lowercase letter. |
| `ocredit = -1` | Require at least one special character. |
| `maxrepeat = 3` | Limit consecutive identical characters. |
| `usercheck = 1` | Check whether the password contains the username. |
| `dictcheck = 1` | Enable dictionary checking. |
| `enforce_for_root` | Apply password-quality enforcement when root changes a password. |

**Important:** Negative credit values represent minimum character requirements. Also, `minlen` has a special interaction with the credit settings, so do not assume it always means exactly the final number of characters without considering those settings.

## 6. How configuration files are read

The `pwquality` library supports:

```text
/etc/security/pwquality.conf
/etc/security/pwquality.conf.d/*.conf
```

The drop-in files are read in alphabetical order.

If the same setting is defined more than once, the later applicable setting can take precedence. Settings supplied directly as `pam_pwquality.so` module arguments can override configuration-file settings.

For predictable administration:

1. Put your custom password settings in one drop-in file.
2. Avoid defining the same settings in several places.
3. Check the PAM module arguments for conflicting settings.
4. Inspect the main file if you are unsure which value will apply.

Inspect the files:

```bash
cat /etc/security/pwquality.conf
```

```bash
ls -l /etc/security/pwquality.conf.d/
```

```bash
cat /etc/security/pwquality.conf.d/99-custom-password.conf
```

## 7. Check whether PAM uses pwquality

Open:

```bash
sudo nano /etc/pam.d/common-password
```

Look for a line containing:

```text
pam_pwquality.so
```

For example:

```text
password requisite pam_pwquality.so retry=3
```

Explanation:

| Part | Meaning |
|---|---|
| `password` | PAM password-management operation. |
| `requisite` | If this module fails, authentication processing fails immediately. |
| `pam_pwquality.so` | Password quality checking module. |
| `retry=3` | Allows three password attempts during the operation. |

The module must be included in the PAM password stack for the policy to be applied through normal password changes.

**Do not add duplicate PAM lines without understanding the existing configuration.**

## 8. Test your password policy

Create a test user:

```bash
sudo adduser testuser
```

Change the test user's password:

```bash
sudo passwd testuser
```

Try a password that does not satisfy your policy.

You should receive a warning or rejection depending on the module settings and PAM configuration.

Check the test user's account:

```bash
sudo passwd -S testuser
```

This shows password status information.

---

# PART 3: PASSWORD AGING WITH LOGIN.DEFS

## 9. What is `/etc/login.defs`?

This file contains default login and account-management settings used by certain system utilities.

Open it:

```bash
sudo nano /etc/login.defs
```

Example settings:

```ini
PASS_MAX_DAYS 90
PASS_MIN_DAYS 1
PASS_WARN_AGE 7
```

### Explanation

| Setting | Meaning |
|---|---|
| `PASS_MAX_DAYS` | Maximum number of days a password remains valid. |
| `PASS_MIN_DAYS` | Minimum number of days before a user can change the password again. |
| `PASS_WARN_AGE` | Number of days before expiration that the user receives a warning. |

These are defaults used when creating accounts with applicable tools. Changing them does not automatically update every existing account.

For an existing user, use:

```bash
sudo chage -l testuser
```

This displays the user's password aging information.

To configure an existing account:

```bash
sudo chage -M 90 -m 1 -W 7 testuser
```

Meaning:

- `-M 90`: Maximum password age of 90 days.
- `-m 1`: Minimum one day before another password change.
- `-W 7`: Warn seven days before expiration.

---

# PART 4: UNDERSTANDING /ETC/PAM.D/SU

## 10. What is `su`?

`su` means **Substitute User**.

It allows one user to switch to another user account.

For example:

```bash
su john
```

This attempts to switch to the `john` account.

To switch to root:

```bash
su -
```

The dash (`-`) requests a login shell. It also loads the target user's login environment.

Without the dash:

```bash
su
```

You switch to root by default, but do not get the full root login environment.

### Difference between su and sudo

| Command | Purpose |
|---|---|
| `su` | Switch to another user account. |
| `su -` | Switch users with a login environment. |
| `sudo command` | Execute a command with another user's privileges, normally root. |
| `sudo -i` | Start an interactive root login shell. |

On Ubuntu, the root account is commonly locked for direct password login, while authorized users use `sudo`.

## 11. What is `/etc/pam.d/su`?

This file controls PAM authentication when someone runs the `su` command.

Open it:

```bash
sudo nano /etc/pam.d/su
```

You may see lines similar to:

```text
auth       sufficient pam_rootok.so
@include common-auth
@include common-account
@include common-session
```

The exact contents can vary with Ubuntu versions and local configuration.

Let's understand these entries.

## 12. Understand the PAM configuration structure

A PAM configuration line generally follows this structure:

```text
type    control    module    module-options
```

Example:

```text
auth    sufficient    pam_rootok.so
```

| Part | Meaning |
|---|---|
| `auth` | PAM authentication category. |
| `sufficient` | Control rule determining how module success or failure affects the overall result. |
| `pam_rootok.so` | PAM module performing the check. |

## 13. PAM management categories

There are four important PAM management groups.

| Category | Purpose |
|---|---|
| `auth` | Checks the user's identity and authentication credentials. |
| `account` | Checks whether the account is allowed to access the service. |
| `password` | Handles password changes and password-management operations. |
| `session` | Handles actions performed when a session starts or ends. |

### Examples

`auth`:

```text
auth required pam_unix.so
```

Checks the user's password using the local Unix authentication system.

`account`:

```text
account required pam_unix.so
```

Performs account checks.

`password`:

```text
password requisite pam_pwquality.so
```

Checks password quality.

`session`:

```text
session required pam_unix.so
```

Performs session-related operations.

## 14. Understand PAM control flags

The control flag determines what PAM should do after a module returns success or failure.

| Control flag | Meaning |
|---|---|
| `required` | The module must succeed, but PAM may continue processing other modules. |
| `requisite` | The module must succeed; failure stops processing immediately. |
| `sufficient` | Success can satisfy the current stack if no earlier required module has failed. |
| `optional` | The module's result is generally not decisive unless it is the only relevant module. |
| `include` | Includes rules from another PAM configuration file. |
| `substack` | Includes another PAM stack with its own control-flow boundary. |

Example:

```text
auth sufficient pam_rootok.so
```

This means that if the check succeeds, PAM can accept the authentication without requiring the remaining authentication modules in that stack, provided no earlier required failure exists.

## 15. Understand important PAM modules in su

### A. pam_rootok.so

Example:

```text
auth sufficient pam_rootok.so
```

Purpose:

Checks whether the real user ID is zero.

UID 0 belongs to root.

If root runs `su` to become another user, this module can allow the authentication without asking for the target user's password.

### B. pam_unix.so

Example:

```text
auth required pam_unix.so
```

Purpose:

Performs traditional Unix password authentication.

It uses the system's local password authentication information, including the protected password database.

### C. pam_wheel.so

Purpose:

Restricts the use of `su` according to group membership.

For example:

```text
auth required pam_wheel.so use_uid group=sudo
```

This checks whether the invoking user belongs to the `sudo` group when using `su`.

The exact behavior depends on the module options and PAM stack.

On Ubuntu, the commonly used administrative group is `sudo`. On many Red Hat-based systems, the group commonly used for this purpose is `wheel`.

Do not confuse membership in the `sudo` group with automatically having unrestricted `su` access: the PAM rule must actually enforce the group check.

### D. common-auth

Example:

```text
@include common-auth
```

Purpose:

Includes the shared authentication configuration.

Rather than writing all authentication rules directly inside `/etc/pam.d/su`, Ubuntu reuses the common authentication rules.

### E. common-account

```text
@include common-account
```

Purpose:

Includes shared account verification rules.

### F. common-session

```text
@include common-session
```

Purpose:

Includes shared session-management rules.

These can perform session setup and cleanup tasks.

---

# PART 5: RESTRICTING SU ACCESS

## 16. Why restrict su?

On a multi-user Linux system, an administrator may want only selected users to switch to root.

For example:

- User John should be allowed to use `su` to become root.
- User Mary should not be allowed to use `su` to become root.
- Root should retain the ability to switch to other users.

A PAM module called `pam_wheel.so` can help enforce this policy.

## 17. Understand the wheel group

The `wheel` group is traditionally used on Unix-like systems to control privileged access through `su`.

On Ubuntu, administrators commonly use the `sudo` group instead.

Check your groups:

```bash
getent group sudo
```

Check a user's group membership:

```bash
groups john
```

## 18. Example of restricting su to the sudo group

First, inspect the existing configuration:

```bash
sudo nano /etc/pam.d/su
```

A rule you may use for restricting access to root through `su` is:

```text
auth required pam_wheel.so use_uid group=sudo
```

The rule checks membership in the `sudo` group.

**Warning:** PAM configuration errors can prevent users from authenticating. Back up the file before changing it, keep an existing privileged session open, and test from a separate terminal. Do not make this change on a production machine without a recovery method.

Back up the file:

```bash
sudo cp /etc/pam.d/su /etc/pam.d/su.backup
```

Restore it if necessary:

```bash
sudo cp /etc/pam.d/su.backup /etc/pam.d/su
```

Do not blindly copy a complete PAM configuration from another distribution.

---

# PART 6: USEFUL INVESTIGATION COMMANDS

## 19. Inspect PAM configuration

Display the `su` configuration:

```bash
cat /etc/pam.d/su
```

Display the shared authentication configuration:

```bash
cat /etc/pam.d/common-auth
```

Display the shared password configuration:

```bash
cat /etc/pam.d/common-password
```

Search for password-quality settings:

```bash
grep -R pam_pwquality /etc/pam.d/
```

Search for `pam_wheel`:

```bash
grep -R pam_wheel /etc/pam.d/
```

Search for root authentication checks:

```bash
grep -R pam_rootok /etc/pam.d/
```

## 20. Investigate user accounts

Display all users:

```bash
cat /etc/passwd
```

Display only users with interactive-looking shells, excluding root:

```bash
awk -F: '$1 != "root" && $7 !~ /(nologin|false)$/ {print $1, $7}' /etc/passwd
```

Check a user's identity and groups:

```bash
id john
```

Check password status:

```bash
sudo passwd -S john
```

Check password expiration information:

```bash
sudo chage -l john
```

---

# PART 7: SUMMARY

## 21. Important files and their functions

| File or directory | Function |
|---|---|
| `/etc/security/pwquality.conf` | Main password-quality configuration. |
| `/etc/security/pwquality.conf.d/` | Directory for custom password-quality configuration files. |
| `/etc/pam.d/common-password` | Shared password-management rules on Ubuntu. |
| `/etc/pam.d/common-auth` | Shared authentication rules. |
| `/etc/pam.d/common-account` | Shared account rules. |
| `/etc/pam.d/common-session` | Shared session rules. |
| `/etc/pam.d/su` | PAM rules for the `su` command. |
| `/etc/pam.d/sudo` | PAM rules for the `sudo` command. |
| `/etc/login.defs` | Default account and password-aging settings. |
| `/etc/shadow` | Protected password hashes and password-aging information. |
| `/etc/passwd` | User account information. |

## 22. Commands to remember

```bash
# Password quality configuration
sudo nano /etc/security/pwquality.conf.d/99-custom-password.conf

# Inspect password quality configuration
cat /etc/security/pwquality.conf

# Inspect PAM password rules
cat /etc/pam.d/common-password

# Inspect su rules
cat /etc/pam.d/su

# Inspect sudo rules
cat /etc/pam.d/sudo

# Check user identity
id john

# Check user groups
groups john

# Check password status
sudo passwd -S john

# Check password aging
sudo chage -l john

# Switch user
su john

# Switch to root with a login environment
su -

# Run a command with administrative privileges
sudo command

# Start a root login shell
sudo -i
```

## 23. Final concepts to remember

- **PAM:** Framework used by Linux applications for authentication and account management.
- **pwquality:** Checks whether a new password meets password-quality rules.
- **pwquality.conf.d:** Allows you to maintain your own password-quality configuration separately.
- **common-password:** Shared Ubuntu PAM configuration for password changes.
- **su:** Switches from one user account to another.
- **sudo:** Allows authorized users to execute commands with elevated privileges.
- **pam_rootok:** Recognizes an invoking user whose real UID is zero.
- **pam_wheel:** Can restrict `su` access based on group membership.
- **pam_unix:** Provides traditional Unix authentication and account/password functionality.

The important distinction is that password quality, password expiration, and permission to switch users are three different security controls.
