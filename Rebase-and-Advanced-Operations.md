# Rebase and advanced operations

## Interactive rebase

In the commit action menu, choose **Rebase children of `<sha>` interactively…**. The editor lists every commit after that one on the current branch, oldest first.

- Choose **Pick, Reword, Edit, Squash, Fixup**, or **Drop** for each commit.
- Change the order by dragging a row, with its arrow buttons, or with `Alt ↑` / `Alt ↓`.
- **Reword** opens a message box. A squash chain shows one combined message.
- **Edit** stops the rebase at that commit. Change and stage files, then **Amend and continue**. Or commit pieces from Working copy to split it, then **Continue**.
- The rebase needs a clean working copy, and ranges with merge commits are refused.
- Commits already on a remote are marked. After rebasing them, you usually need **Force push (with lease)**.
- Message lines starting with `#` are removed, as git does by default.

## Cherry-pick, revert, and patches

- **Cherry pick**: apply one or more commits to the current branch, oldest first.
- **Reverse commit**: `git revert`, which creates a commit that undoes the change.
- **Create patch**: write a patch file from the selected commits.
- **Apply Patch…** (the patch button next to the gear, or **Actions**): take a patch file, or pasted text up to 900 KB. Legit first checks whether the patch applies cleanly. Then choose **Apply to the working copy**, **Apply and stage**, or **Apply as commits** (`git am`, for patches from Create Patch or `git format-patch`).

## Conflicts

When a merge, rebase, cherry-pick, or revert hits conflicts, a banner lists the conflicted files. Choose **Keep current** or **Keep incoming** (the names change with the operation), then **Continue**, **Skip**, or **Abort**.

## Submodules and subtrees

Open the repository settings (gear), then the **Submodules** or **Subtrees** tab.

- **Submodules**: see each submodule's status. You can **Update** one or all, **Add**, and **Remove**.
- **Subtrees** (needs `git subtree`): **Pull**, **Push**, and **Add or link**.

## Git LFS

Open the **Git LFS** tab in repository settings, or **Repository › Git LFS…** on desktop. It needs git-lfs installed (`brew install git-lfs`). Here you can set up LFS for the repository and track or untrack file patterns. Legit does not commit the `.gitattributes` change for you.

## Git flow

Open the **Git flow** tab in repository settings. You can set up the branching model (production branch, develop branch, the `feature/`, `release/`, and `hotfix/` prefixes) and run its steps. It writes the same settings as the git-flow (AVH) tool.

## Blame and AI attribution

- **Blame**: a button above the diff. It shows the commit, author, and date for each line.
- **AI model per commit**: Legit marks commits made with an AI assistant, using commit trailers or git notes. Reading Claude Code session logs is off by default. You can turn it on in **Settings › AI models**.
