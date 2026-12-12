# Doctor and troubleshooting

## Doctor

```bash
npm run doctor                          # this computer and every repository in the workspace
npm run doctor -- --repo team/app       # one repository
npm run doctor -- --deep                # also runs git fsck (slow)
npm run doctor -- --remote <url>        # tests access to a remote (contacts that server)
```

The doctor checks the Node and git versions, your commit identity, the workspace folder, HTTPS credentials, SSH keys, the build, the port, and each repository. Each problem comes with the command that fixes it. The same checks are behind the stethoscope button in the UI.

## Common problems

- **"port 4317 is already in use"**: stop the other program. `lsof -i :4317` shows which one. Or set `PORT` in `.env`.
- **Node.js is too old**: run `node -v`. Legit needs version 22 or newer.
- **Docker says `LEGIT_ROOT` is missing**: create `.env` as described in [Docker](Docker).
- **A stale `index.lock`**: the doctor shows the command to remove it. Make sure no git process is running first.
- **SSH clone fails**: see [Accounts, SSH, and credentials](Accounts-SSH-and-Credentials).
- **A repository is missing from the list**: check that it is inside the workspace and is a git repository, up to two levels deep.

## Reporting a problem

Open a [new issue](https://github.com/yogacp/legit/issues). Include your Legit version, your operating system, and the steps to reproduce. For security problems, use the **Security** tab of the repository instead of a public issue.
