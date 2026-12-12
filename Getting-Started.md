# Getting started

## Desktop app (recommended)

1. Open [Releases](https://github.com/yogacp/legit/releases) and download the file for your system.
2. **macOS:** open `Legit_<version>_universal.dmg` and drag Legit to Applications. The app is not notarized yet, so the first time right-click Legit, choose **Open**, then **Open** again. You can also allow it in **System Settings › Privacy & Security**.
3. **Windows** (not verified yet): run the `.exe` or `.msi`. If SmartScreen appears, choose **More info › Run anyway**.
4. **Linux** (not verified yet): make the `.AppImage` executable, or install the `.deb`.

Git must be installed. Your workspace choice is saved per user in the app data folder.

## From source, in the browser

You need Node.js 22 or newer, and git.

```bash
git clone https://github.com/yogacp/legit.git
cd legit
./setup.sh          # macOS, Linux
setup.cmd           # Windows
```

Setup checks git and Node.js, installs dependencies, builds, runs the doctor, and opens Legit in your browser. It always asks before installing anything.

To open it again later:

```bash
npm start
```

It prints a link like `http://localhost:4317/?t=<token>`. The token is your session.

### Setup options

| Option | What it does |
|---|---|
| `--root <folder>` | Sets the workspace folder before the browser opens |
| `--no-start` | Stops after the doctor, without starting Legit |
| `--yes` | Accepts the defaults without asking |

## First time you open it

Legit asks for one workspace folder: the folder that holds your repositories. Legit lists every repository inside it, up to two levels deep. You can change it later in **Settings**.

If something is wrong, run `npm run doctor`. It explains each problem and the command that fixes it.
