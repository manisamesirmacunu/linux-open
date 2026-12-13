1. User and Group Management

Linux uses groups to organize permissions across multiple users efficiently rather than assigning permissions one account at a time.

- **Primary vs. Secondary Groups.** Every user has one **primary group** (assigned to newly created files by default) and can belong to multiple **secondary (supplementary) groups** for shared access. Run `groups` or `id` to view your active group memberships.
- **Creating (`useradd`, `groupadd`).** `groupadd developers` creates a new group entry in `/etc/group`. `useradd -m -G developers alice` creates user `alice`, builds her home directory (`-m`), and adds her to the secondary `developers` group (`-G`).
- **Modifying (`usermod`, `groupmod`).** `usermod -aG sudo alice` appends (`-a`) the `sudo` group to `alice` without wiping her existing secondary groups (omitting `-a` overwrites them). `groupmod -n newname oldname` renames an existing group.
- **Deleting (`userdel`, `groupdel`).** `userdel -r alice` removes the user's account entries, home directory, and mail spool. `groupdel developers` removes a group, though it will fail if that group is still set as any existing user's primary group.

2. Password Aging and `chage`

- **Password Aging.** Password aging is a security policy that forces users to rotate passwords periodically and restricts how quickly they can change them again. These policies are stored in `/etc/shadow` and prevent compromised credentials from remaining valid indefinitely.
- **The `chage` Command.** Administrators use `chage` (change age) to view and enforce expiration rules on local accounts.
    - `chage -l alice` lists current aging details (last change, expiration date, minimum/maximum days).
    - `chage -M 90 -W 7 alice` requires a password change every 90 days (`-M`) and warns the user 7 days in advance (`-W`).
    - `chage -d 0 alice` forces `alice` to reset her password immediately upon her next login.

2. Why Local Passwords Are a Weak Authentication Method

Relying on local `/etc/shadow` passwords across Linux servers creates major operational and security flaws:

- **No Centralization (Configuration Drift).** Managing separate passwords across dozens or hundreds of servers makes offboarding slow and error-prone—forgetting to remove a departed employee from one server leaves a backdoor open.
- **Susceptibility to Credential Attacks.** Local passwords are vulnerable to phishing, password spraying, credential stuffing, and offline hash cracking if `/etc/shadow` is ever leaked.
- **Static Long-Lived Secrets.** Even with password aging, a password remains a static secret stored on disk that grants full access to anyone who intercepts or guesses it.

4. Modern Enterprise Authentication Alternatives

|Method|How It Works|Key Security Advantage|
|---|---|---|
|**LDAP + Kerberos**|**LDAP** acts as the central directory storing user identities and groups, while **Kerberos** handles authentication using encrypted, time-limited tickets instead of sending passwords over the network.|Centralizes account management and prevents passwords from traversing the network during service logins.|
|**SSH Keys**|Uses asymmetric cryptography—the user keeps a secret **private key** locally, and servers store the matching **public key** in `~/.ssh/authorized_keys`.|Eliminates password brute-forcing over SSH and supports strong cryptographic verification without transmitting secrets.|
|**MFA on SSO**|Single Sign-On (SSO) centralizes login through an identity provider (like Okta or Entra ID) backed by Multi-Factor Authentication (hardware keys, authenticator apps).|Enforces phishing-resistant second factors and centralizes session revocation across all infrastructure and apps.|
|**HashiCorp Vault**|Acts as a secrets engine that dynamically generates short-lived SSH certificates or temporary credentials on demand, automatically revoking them after a brief TTL (Time-To-Live).|Eliminates static, long-lived keys and passwords entirely through automated, just-in-time access.|

5. PAM (Pluggable Authentication Modules)

- **What PAM Is.** PAM is a modular authentication framework built into Linux that decouples applications (like `sshd`, `sudo`, and `login`) from the underlying method used to verify a user's identity.
- **How It Works at a High Level.** Instead of hardcoding password checks into every program, applications hand off authentication requests to PAM. PAM reads policy rules for that specific service and passes the request through a stack of shared library modules—such as checking `/etc/shadow`, querying an LDAP server, verifying an MFA token, or enforcing password complexity—before returning a final "allow" or "deny" decision to the application.

6. Special Permissions: `setuid`

- **How `setuid` Works.** When the `setuid` (Set User ID) bit is enabled on an executable binary, any user who runs that file temporarily executes it with the **permissions of the file's owner** rather than their own permissions.
- **Real-World Example.** The `/usr/bin/passwd` command is owned by `root` and has the `setuid` bit set (`-rwsr-xr-x`, shown by the `s` in the owner execute slot). This allows regular users to run `passwd` and update their own encrypted password inside `/etc/shadow`, a critical file that only `root` has permission to write to.
- **Enable:** Use or prefix octal permissions with `4` (such as `chmod u+s <file>`).
- **Security Risk.** Because a `setuid` binary owned by `root` runs with full system privileges, any bug or command-injection flaw inside that program allows an attacker to escalate privileges directly to `root`.

7. `/etc/sudoers.d/` and Privilege Evaluation Rules

- **Drop-in Files & Lexical Order.** Rather than editing `/etc/sudoers` directly, administrators place modular configuration files inside `/etc/sudoers.d/` (always using `visudo -f /etc/sudoers.d/filename` to validate syntax). `sudo` reads `/etc/sudoers` first, then processes files in `/etc/sudoers.d/` in **strict lexical (alphabetical/ASCII) order** (for example, `10-devs` is read before `20-admins`), ignoring files ending in `~` or containing a `.` (dot).
- **Rule Accumulation & Last-Match Precedence.** As `sudo` reads through all matching rules for a user, **allowed commands accumulate** across rules. However, when two matching rules apply conflicting tags—such as `PASSWD` (require password) versus `NOPASSWD` (skip password)—**the tag in the last matching rule wins**. Placing broad rules early (`10-base`) and specific overrides later (`90-override`) ensures your intended tags take effect.
- **Inspecting Effective Permissions (`sudo -l`).** Run `sudo -l` (or `sudo -l -U alice` as root) to display the exact, evaluated list of commands, host rules, and active tags (`PASSWD` vs. `NOPASSWD`) that apply to a user after all `/etc/sudoers` and `/etc/sudoers.d/` files have been processed.

Password aging is the overall lifecycle policy governing how long a password stays valid and when it can be changed, whereas **password expiration** is the specific moment or rule within that lifecycle when the password becomes invalid and must be reset.

In short, password aging is the full set of timing rules, and password expiration is the deadline those rules enforce.