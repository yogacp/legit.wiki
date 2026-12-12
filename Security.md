# Security

Legit can run `git` in your repositories, so treat it like a terminal.

## What Legit does

- The server listens only on loopback (`127.0.0.1`) by default.
- Every API call needs the per-start token, an allowed `Host` header, and `Content-Type: application/json` for writes.
- Repositories must be inside the workspace. Paths that leave the workspace, including through symlinks, are refused.
- Clone, fetch, pull, and push accept only HTTPS and SSH. Other transports such as `file://` are blocked.
- Git runs without a shell.
- Credentials in remote URLs are masked in every error message and log line.
- Destructive actions (discard, reset, stash drop, abort, skip) need confirmation on both the server and the UI. A hard reset and a force push also need the branch name typed. Force push uses `--force-with-lease` and is refused for `main` and `master`.
- Connected account tokens are kept in the system keychain and are never shown to the page.

## What you should do

- Use **read-only** account tokens where you can.
- When you trust an SSH host, **compare its fingerprint** first.
- Do not expose Legit beyond your own computer. It has no rate limiter and is meant for localhost only.
- Report security problems through the **Security** tab of the repository, not a public issue.
