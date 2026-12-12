# Branches, worktrees, and merging

## Switching branches

Press `b`, or click the branch name above History, to open the list of local branches and remote branches that have no local copy yet. Type to filter, then click or press `Enter`. A remote branch becomes a local branch that tracks it.

The last row, **Create branch**, creates a new branch from the current one and switches to it.

If you have uncommitted changes, Legit asks first:

- **Stash and switch** saves everything to the stash. It stays in the Stash list until you apply or drop it.
- **Commit…** commits all changes on the current branch, then switches.
- **Cancel** leaves everything as it is.

You cannot switch while a merge, rebase, cherry-pick, or revert is in progress.

## Branch menu in History

Right-click a branch in the sidebar for:

- Checkout, or **Merge `<branch>` into the current branch**
- Rebase the current branch onto it
- Push (to its upstream, or to a chosen remote)
- Track remote branch, Diff against current, Rename, Delete
- Copy branch name
- **Create Pull Request…** (when the remote is a web host such as GitHub or GitLab)

Delete always asks first. The current branch cannot be deleted. For `main`, `master`, and branches with unmerged commits, you must type the branch name.

## Worktrees

A worktree is a second folder with another branch of the same repository checked out. Use one to work on two branches at once without stashing.

1. In the branch menu (`b`), choose **New worktree…**, or choose **Worktree…** on a commit in History.
2. Choose a new branch (from the current branch or from that commit), or an existing branch that no other worktree uses.
3. Choose a folder inside the workspace. Legit suggests `<repository>-<branch>`.

The new worktree opens in a new tab. Once a repository has a second worktree, a **Worktrees** view appears next to History. From there you can open, lock, open in a new window, or remove a worktree.

Removing a worktree deletes its folder but keeps the branch and its commits. A worktree with uncommitted changes asks you to type its folder name first.

## Merging

- Right-click a commit or branch and choose **Merge**.
- On desktop, `⇧⌘M` asks which branch to merge.

If the merge hits conflicts, a banner lists the conflicted files with **Keep current** and **Keep incoming**, plus **Continue**, **Skip**, and **Abort**. Abort and Skip always ask first.
