# Security

Legit can run `git` in your repositories, so treat it like a terminal.

## Legit is local by design

Legit is built to run on **one computer, for the people who use that computer**. There is **no Legit server**: no host, no backend, and no cloud service run by the authors. Legit does not collect, copy, or report your repositories or your usage, and it has no telemetry or analytics. A repository cloned with Legit stays on your disk.

Network traffic is limited to these cases:

| What | Where it goes | When |
|---|---|---|
| Clone, fetch, pull, push | The remote URL **you** configured (your GitLab, GitHub, or other git server) | Only when you run that action |
| List repositories of a connected account | `api.github.com`, or the GitLab address **you** entered | Only when you connect an account and open its list. The token is sent only to that host |
| SSH host check (**Scan host**) | The host **you** typed, through `ssh-keyscan` | Only when you press the button |
| Fingerprint check for github.com | `api.github.com/meta` | Only during an SSH host trust check |
| Doctor with `--remote` | The URL **you** gave | Only when you run that command |

Everything else stays on your computer. Commit history, diffs, stashes, workspace paths, and the AI session index are stored locally. Legit does not send them anywhere.

Clone, fetch, pull, and push are ordinary git traffic between your computer and the remote you chose. Legit itself does not copy that code anywhere else. Once you push code to a remote, it is on that remote. That is the purpose of push, and you control it.

## Limits of this model

- Legit runs as you, with your permissions. It can read and change any repository your account can write to.
- The server listens on loopback (`127.0.0.1`) by default. Any program or user on the same computer with the session token can call it. Do not share the token or the link that `npm start` prints.
- Legit has no rate limiter. It is meant only for localhost.

## What Legit does to protect you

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
- Do not expose Legit beyond your own computer, and do not run it on a shared or public server.
- Do not share the session token or the `http://localhost:4317/?t=…` link.
- Report security problems through the **Security** tab of the repository, not a public issue.

## Forks, clones, and modified builds

This repository is open source under the MIT license (see `LICENSE`). Anyone may copy, change, build, and run it.

**If you clone this repository, modify it, or run a version that someone else built, you are the only one responsible for that version.** That includes any server you set up yourself, any change that sends your code or data to a host, and anything that happens as a result, such as data loss, leaked code or credentials, security incidents, or wrong behavior.

The authors and contributors of Legit are **not responsible** for any such modified or third-party version, its hosting, or its consequences. Legit is provided "as is", without warranty of any kind, as stated in the MIT license.

Legit is designed for local, single-user use. Its security model assumes that the server is only reachable from your own computer. Running it on a network, exposing it to the internet, or putting it behind a public URL is outside the design, and the risk is yours.

Before you use any build, check where it sends data. Official builds come from the [Releases](https://github.com/yogacp/legit/releases) page of this repository.
