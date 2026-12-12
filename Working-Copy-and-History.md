# Working copy and history

Each repository has two views. Switch with `w` (working copy) and `h` (history).

## Working copy

- Stage, unstage, and discard whole files, or single hunks with the buttons on each hunk of the diff.
- **Discard always asks first.**
- To commit only some files, select them in the Files panel. `⌘`/`Ctrl`+click toggles one file, `Shift`+click selects a range, and `Esc` clears the selection. The button changes to **Commit N selected files**.
  - It commits the whole current content of those files, including changes you have not staged.
  - Other staged changes stay staged.
- **Blame** above the diff shows who last changed each line.

## History

- Every branch is shown as a commit graph. You can show only the current branch.
- The sidebar lists local branches, remote branches, and tags. The **Jump to** list moves you to any ref.
- Select a commit to see its details, the files it changed, and each file's diff.
- **Reverse hunk** and **Reverse file** undo part of an old commit in your working copy, without committing.

## Commit actions

Right-click a commit, press `.`, or use **Actions**:

- **Checkout** (detached HEAD)
- **Merge** into the current branch, or **Rebase** the current branch onto it
- **Tag** (annotated when you add a message)
- **Branch** from that commit
- **Archive** (zip)
- **Reset** the current branch: soft, mixed, or hard. A hard reset asks you to type the branch name.
- **Reverse commit** (`git revert`)
- **Create patch**, **Cherry pick**, **Copy SHA-1**

Select several commits with `⌘`/`Ctrl`+click or `Shift`+click, then cherry-pick, revert, rebase interactively, or create a patch for all of them.

## Stash and commit messages

- Press `n` to create a stash. Stashes can be applied or dropped from the Stash list.
- Commit messages can use a template. Set it globally in **Settings**, or per repository in the repository settings.
