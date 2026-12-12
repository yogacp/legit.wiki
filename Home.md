# Welcome to the Legit wiki

Legit is a lightweight, keyboard-first Git client. It runs as a desktop app, or in your browser from a source checkout. Legit runs `git` directly, so no extra CLI is needed.

This wiki is the user guide. For the full feature list and configuration variables, see [docs/REFERENCE.md](https://github.com/yogacp/legit/blob/main/docs/REFERENCE.md).

## Contents

1. [Getting started](Getting-Started)
2. [Workspace and cloning](Workspace-and-Cloning)
3. [Working copy and history](Working-Copy-and-History)
4. [Branches, worktrees, and merging](Branches-Worktrees-and-Merging)
5. [Rebase and advanced operations](Rebase-and-Advanced-Operations)
6. [Fetch, pull, and push](Fetch-Pull-and-Push)
7. [Accounts, SSH, and credentials](Accounts-SSH-and-Credentials)
8. [Keyboard shortcuts](Keyboard-Shortcuts)
9. [Docker](Docker)
10. [Doctor and troubleshooting](Doctor-and-Troubleshooting)
11. [Security](Security)

## Choose how to run it

| Option | Who it is for | Needs |
|---|---|---|
| Desktop app (from [Releases](https://github.com/yogacp/legit/releases)) | Most people | Git |
| From source, in the browser (`./setup.sh`) | Developers | Git, Node.js 22+ |
| Docker | Running as a container | Docker, Git, `~/.gitconfig` |

Platform status: Legit is tested on macOS (Apple silicon). Windows and Linux are not verified yet. If you find a bug, please open an [issue](https://github.com/yogacp/legit/issues).

## Fully local

Legit runs entirely on your computer. There is no Legit server anywhere: no host, no backend, no cloud service run by the authors. Legit does not collect, copy, or report your repositories, your code, or your usage, and it does not send anything to the authors. A repository you clone with Legit stays on your disk.

Git itself still talks to the remote you choose when you clone, fetch, pull, or push. That is standard git behavior, and it only reaches the address you configured. Read [Security](Security) for the full list of network connections.

> **Note:** If you clone this repository and run a modified version or host it on a server of your own, you are solely responsible for that version. The authors of Legit are not responsible for it. See [Security](Security#forks-clones-and-modified-builds).
