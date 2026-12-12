# Workspace and cloning

## Choosing a workspace

- **Desktop:** drag a folder from Finder or Explorer onto the dashed area on the start page. The app tells Legit where the folder is.
- **Browser:** press **Scan a directory**, pick one of the common folders it finds (for example `~/Projects`, `~/Developer`, `~/Documents`), or browse to any folder. Press **Use this folder**.

Legit shows every git repository inside the workspace. Hidden folders and `node_modules` are skipped. Repositories appear as a tree: click a folder to open or close it, and Legit remembers which folders you closed.

## Opening a repository

- Click a repository, or press `Enter`, to open it in a new tab.
- Press `o`, or the **+** at the end of the tab bar, to search repositories. The **Recent** section lists repositories you opened recently.
- `Enter` opens in a new tab, and `Shift Enter` opens in a new window.
- Right-click a repository (or press `Shift F10`) for more options.

Each window works on its own, like a new terminal window. To see two views of the same repository, open it twice.

## Cloning

1. Choose **Clone a repository** from the list, or press `c`.
2. Paste the repository URL.
3. Choose HTTPS or SSH. The switch converts the URL between both forms.
4. Set the destination folder. It can be nested, for example `team/app`, but it must stay inside the workspace. **Choose…** helps you pick it.

Clone runs in the background with progress and a **Cancel** button. Only one network job (clone, fetch, pull, or push) runs at a time, across all windows.

**HTTPS** uses the credential manager already set up on your computer. If a private clone fails with an authentication error, run any git command against that server once in a terminal, so the credential manager saves your login.

**SSH** uses your SSH key or ssh-agent. The host must be trusted, and a key with a passphrase must be loaded in ssh-agent. See [Accounts, SSH, and credentials](Accounts-SSH-and-Credentials).

URLs that contain a username or token (`https://user:token@…`) are refused. Use your credential manager or a connected account instead.
