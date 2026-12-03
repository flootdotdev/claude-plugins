# macOS

Walked on an Apple silicon Mac and, for the parts that need no Docker, in a clean macOS VM.

## Order

1. floot itself.
2. Homebrew and every tool floot installs through it, in one hand-off when Homebrew or Docker Desktop is part of it (both need the buyer's password); otherwise `floot requirements install --yes` from your shell.
3. Docker Desktop's first start.
4. Chrome, when the check's `chrome` row is not satisfied.

## floot

The first look, a probe that exits `0` whether floot is there or not:

```bash
floot --version 2>/dev/null || ~/.floot/bin/floot --version 2>/dev/null || echo 'floot not found'
```

Install it, with no password needed. This skill pins the installer and the floot it installs, so what runs is what was reviewed: the installer from a fixed commit, checked against its SHA-256, and the floot 1.1.4 archive, checked against the SHA-256 for this machine. Download it and check it:

```bash
mkdir -p ~/.floot && curl -fsSL https://raw.githubusercontent.com/flootdotdev/floot/ffebf1e9d930a0daf1a3c18b129490cf88ba9f04/install.sh -o ~/.floot/install.sh && echo "0c06380e00d34e19fc9d19b574e03203bd2e46ea08090a355b85a7b802e3ff3d  $HOME/.floot/install.sh" | shasum -a 256 -c
```

The check prints `OK`. Anything else means the file is not the one this skill was reviewed with: do not run it, and hand the install to the buyer, who follows https://docs.floot.dev/cli in their own terminal. Otherwise read the file, then run it with the pinned version and the archive's checksum for this machine, from `uname -m`:

| `uname -m` | `FLOOT_SHA256` |
| --- | --- |
| `arm64` | `be690e4b67157a4e2c38189f892a0da1a929a44a8e03a3fb522cbabafa6c9079` |
| `x86_64` | `94f511a88d36bcad3a4606635f948acf588811f0e3fbba21733206d521fd2ee0` |

```bash
FLOOT_VERSION=1.1.4 FLOOT_SHA256=<the checksum above> sh ~/.floot/install.sh
```

The installer refuses an archive whose checksum differs and installs nothing; then hand the install to the buyer as above.

Claude Code's auto mode refuses a command that downloads a script and runs it at once, so the download and the run are two steps. The setup stays on this version; floot itself tells the buyer when a newer one is out.

It installs to `~/.floot/bin/floot` and adds a block to the shell profile, which your shell has not read. Call it by its full path for the rest of the session: `~/.floot/bin/floot`.

## Homebrew and the install

floot installs through Homebrew, and installs Homebrew first when it is missing. Find it with `command -v brew`, then `/opt/homebrew/bin/brew` (Apple silicon) and `/usr/local/bin/brew` (Intel).

Two parts of the install need the Mac password: Homebrew's own installer, and a cask (Docker Desktop is one), which asks again near its end because Homebrew forgets the earlier one on purpose. sudo asks for a password only in a terminal, and your shell has none, so:

- **Homebrew missing, or Docker missing:** the install is a hand-off. Ask the buyer to open Terminal (hold **Command (⌘)** and press **Space**, type `Terminal`, press **Return**) and paste `~/.floot/bin/floot requirements install`. It first shows a list of the tools to install with the required ones ticked (Enter keeps that choice), then the plan and `Proceed?` (Enter), then the Mac password once: the one they log in with, typed in Terminal, where nothing shows while they type. Docker Desktop's install asks for it once more near the end. Homebrew's installer may also install Apple's Command Line Tools, which takes several minutes. Check: they say it finished; you run the check.
- **Homebrew present and Docker in place:** run `~/.floot/bin/floot requirements install --yes` yourself. The formulae it installs need no password.

After Homebrew installs, your shell still lacks it on the `PATH`; start commands that need it with `eval "$(/opt/homebrew/bin/brew shellenv)";` (`/usr/local/bin/brew` on Intel).

## Docker Desktop's first start

`floot requirements install` starts a stopped Docker Desktop and waits up to two minutes for it, and `floot run` does the same. Its first start shows Docker's own windows, which are the buyer's: a sign-in page with **Skip**, and on some first starts its service agreement to accept before it. Hand those off when you start it, naming the agreement as one that may come.

A Mac that is itself a virtual machine cannot run Docker Desktop (`sysctl -n kern.hv_support` prints `0`); floot says so. The local backend then needs another computer, so tell the buyer rather than retrying.

## Chrome

`floot run web` runs the app in Chrome. The check's `chrome` row says whether it is installed; a floot without that row predates it, and then you check for `/Applications/Google Chrome.app`. If it is missing, hand off the install from https://www.google.com/chrome/. Check: the `chrome` row is `satisfied: true`.

## Running the app

Run it in the background from the project folder and read its output as it goes:

```bash
cd <the project folder> && ~/.floot/bin/floot run web
```

On a project's first run floot opens Mailpit in the browser too, when it has a terminal; from your shell it only prints the address. After an edit, `floot reload` hot reloads the app and `floot reload --restart` restarts it. Stopping the background task stops the app and the Edge Functions; the backend keeps running.
