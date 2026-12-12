# Accounts, SSH, and credentials

## Connected GitLab or GitHub accounts (desktop app)

In the repository picker, choose **Remote**, then connect a GitLab account (any address, HTTPS only) or a GitHub account with a personal access token. Legit lists the repositories you can see.

Use a **read-only** token:

- GitLab: `read_api` (to list) and `read_repository` (to clone).
- GitHub: a fine-grained token with read access to metadata and contents, or a classic `repo` token.

The token is stored in your system keychain (macOS Keychain, Windows Credential Manager, or the Secret Service on Linux). Without a keychain, connecting fails and nothing is stored. The token is never written to a file, a log, or a command line.

## SSH

**Settings › SSH keys** helps you add a public key to GitLab or GitHub. Legit only reads `*.pub` files in `~/.ssh`, and uploads nothing.

Before an SSH clone or push works, two things must be done:

1. **Trust a host**: enter the host, press **Scan host**, and **compare the fingerprints** with the ones the host publishes. Do not approve without comparing.
2. **Add to ssh-agent**: if the key has a passphrase, load it into ssh-agent. Legit does not start an agent, so one must already be running (for example the macOS login agent).

Without these steps, an SSH clone fails with "Host key verification failed" or "Permission denied (publickey)".

SSH support on Windows is not verified yet.

## Credentials in URLs

Legit refuses URLs that contain a username or token, so credentials never end up in `.git/config` or logs. For HTTPS logins, use your credential manager.
