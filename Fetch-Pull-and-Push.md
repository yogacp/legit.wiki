# Fetch, pull, and push

The buttons above each repository run in the background, with progress and **Cancel**. Only one network job runs at a time.

- **Fetch** runs `git fetch --all --prune`.
- **Pull** only fast-forwards. If the branches have diverged, choose **Pull with merge** or **Pull with rebase**.
- **Push** sends the current branch to its upstream. The first time, Legit uses `origin` with `--set-upstream`.

The menu next to Push has more options:

- **Push with all tags**
- **Force push (with lease)**: uses `--force-with-lease`, asks you to type the branch name, and is never available for `main` or `master`.
- **Push to `<remote>`**, when the repository has more than one remote.

If fetch, pull, or push fails to log in, and the host is a connected GitLab or GitHub account, a **Retry with your `<host>` account** button appears. It only runs when you click it.

Docker has no credential manager, so use SSH there. See [Docker](Docker).
