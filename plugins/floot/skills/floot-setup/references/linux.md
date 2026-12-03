# Linux

Walked on the Ubuntu 24.04 desktop, arm64 (in a Lima VM) and x64 (in a Hyper-V VM, with Android). The package commands below are Ubuntu's and Debian's; on another distribution, follow each tool's `docsUrl` from the check instead.

On Linux `floot requirements install` prints what to install rather than installing it, because Docker Engine and the system packages need `sudo`. So here you install the tools that live in the home folder yourself, and the `sudo` ones are hand-offs, grouped into one paste.

## Order

1. floot itself.
2. The tools that need no password, yourself: FVM and Flutter, Deno, the Supabase CLI, jq.
3. The ones that need `sudo`, in one hand-off: Git if missing, Docker Engine, the `docker` group, and a browser.
4. A restart, so the `docker` group applies, a hand-off that ends the session.

## floot

The first look, a probe that exits `0` whether floot is there or not:

```bash
floot --version 2>/dev/null || ~/.floot/bin/floot --version 2>/dev/null || echo 'floot not found'
```

To install it: This skill pins the installer and the floot it installs, so what runs is what was reviewed: the installer from a fixed commit, checked against its SHA-256, and the floot 1.1.4 archive, checked against the SHA-256 for this machine. Download it and check it:

```bash
mkdir -p ~/.floot && curl -fsSL https://raw.githubusercontent.com/flootdotdev/floot/ffebf1e9d930a0daf1a3c18b129490cf88ba9f04/install.sh -o ~/.floot/install.sh && echo "0c06380e00d34e19fc9d19b574e03203bd2e46ea08090a355b85a7b802e3ff3d  $HOME/.floot/install.sh" | sha256sum -c
```

The check prints `OK`. Anything else means the file is not the one this skill was reviewed with: do not run it, and hand the install to the buyer, who follows https://docs.floot.dev/cli in their own terminal. Otherwise read the file, then run it with the pinned version and the archive's checksum for this machine, from `uname -m`:

| `uname -m` | `FLOOT_SHA256` |
| --- | --- |
| `aarch64` | `876d380a46b741b991d324e8a4356c3e3498ab85a9fd07cf5118fc3bd271c65b` |
| `x86_64` | `244c016df86b0da1986c2cdf2b64cbc942b1e6be5899553cdcee7c651eff80c8` |

```bash
FLOOT_VERSION=1.1.4 FLOOT_SHA256=<the checksum above> sh ~/.floot/install.sh
```

The installer refuses an archive whose checksum differs and installs nothing; then hand the install to the buyer as above.

Claude Code's auto mode refuses a command that downloads a script and runs it at once, so the download and the run are two steps. The setup stays on this version; floot itself tells the buyer when a newer one is out.

Ubuntu Desktop ships no `curl` (nor Git); when `command -v curl` finds none, the buyer's first hand-off is `sudo apt-get install -y curl` in their own terminal.

It installs to `~/.floot/bin/floot` and adds a block to the shell profile, which your shell has not read. Call it by its full path: `~/.floot/bin/floot`.

## The tools in the home folder

Install each from its release archive, downloaded to a file and extracted, rather than from an install script piped into a shell: Claude Code's auto mode refuses a piped script as unreviewed code, which in the Ubuntu walk pushed FVM into the buyer's paste. Put binaries in `~/.local/bin` (create it if needed; Ubuntu's profile adds it to the `PATH` of shells after the next login) and call them by full path in this session. Find the architecture with `uname -m` (`x86_64` is `amd64` or `x64`, `aarch64` is `arm64`).

- **FVM and Flutter:** the latest version is the end of `curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/btwld/fvm/releases/latest`, such as `4.3.2`. Download `https://github.com/btwld/fvm/releases/download/<version>/fvm-<version>-linux-<x64|arm64>.tar.gz` and extract it with `mkdir -p ~/fvm/bin && tar -xzf <file> -C ~/fvm/bin --strip-components 1`, which gives `~/fvm/bin/fvm`, where FVM's own installer puts it. Then, in the background, `~/fvm/bin/fvm install <version>` and `~/fvm/bin/fvm global <version>`, with the version from the `flutter` row's `minVersion`. FVM fetches Flutter with Git, so while the check's `git` row is `missing` (Ubuntu Desktop ships none), run those two after the `sudo` hand-off that brings Git. Flutter ships no Linux archive for `arm64`; there `fvm install` builds from Flutter's Git repository, which takes ten minutes or more. Flutter's own tools then live in `~/fvm/default/bin`, which floot finds.
- **Deno:** download `deno-<x86_64|aarch64>-unknown-linux-gnu.zip` from https://github.com/denoland/deno/releases/latest/download/ and extract `deno` into `~/.local/bin` with `unzip -o <file> -d ~/.local/bin`.
- **Supabase CLI:** download `supabase_linux_<arch>.tar.gz` from https://github.com/supabase/cli/releases/latest and extract `supabase` into `~/.local/bin`.
- **jq** (for a project with a coding-agent harness): download `jq-linux-<arch>` from https://github.com/jqlang/jq/releases/latest to `~/.local/bin/jq` and make it executable.

Check each with its `--version`, then run the floot check.

An archive touches no shell profile. `~/.local/bin` is on the `PATH` already; add FVM's two folders yourself, for the terminals after the next login: append `export PATH="$HOME/fvm/bin:$HOME/fvm/default/bin:$PATH"` to `~/.profile`.

## The sudo hand-off

Collect what the check still shows into one block for the buyer to paste into their own terminal (Ctrl+Alt+T opens one on Ubuntu). It asks for their password once, typed there, where nothing shows. Include only the lines they need:

```bash
sudo apt-get update && sudo apt-get install -y git
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

For the browser: Google Chrome on `amd64` (`wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb && sudo apt-get install -y ./google-chrome-stable_current_amd64.deb`); Google ships no Chrome for `arm64`, so there use Chromium (`sudo snap install chromium`), and set `CHROME_EXECUTABLE=/snap/bin/chromium` for `floot run web` (add `export CHROME_EXECUTABLE=/snap/bin/chromium` to `~/.profile` too, so new terminals have it).

The check's `chrome` row looks where Flutter does: `google-chrome` on the `PATH`, or the browser `CHROME_EXECUTABLE` names. Until a new login reads `~/.profile`, set it on the check's command line too (`CHROME_EXECUTABLE=/snap/bin/chromium ~/.floot/bin/floot requirements check --json`), so the row sees the Chromium the run uses.

## The docker group

Docker Engine's socket belongs to the `docker` group, and a group applies from the next login. Until then the check shows `docker` with `state: "refused"`, `byHand: true`, and the group step in `byHandNote`. Tell which case it is:

- `id -nG "$USER"` lists no `docker`: the buyer has not joined it yet. Hand off `sudo usermod -aG docker $USER` in their terminal.
- It lists `docker` but `id -nG` (this session) does not: they joined it, and only a new login applies it. Hand off a restart of the computer, not a log-out: on Ubuntu's desktop the user's service manager outlives a log-out and starts the new desktop and its terminals with the old groups, which the walk found. This ends your session: tell them to open Claude Code afterwards, in this conversation or a new one, and ask to continue the Floot setup.

A stopped Docker Engine is a hand-off too: `sudo systemctl start docker`. floot prints that line rather than running it.

## Running the app

Run it in the background from the project folder, with `CHROME_EXECUTABLE` set when Chromium is the browser:

```bash
cd <the project folder> && CHROME_EXECUTABLE=/snap/bin/chromium ~/.floot/bin/floot run web
```

After an edit, `floot reload` hot reloads the app and `floot reload --restart` restarts it. Stopping the background task stops the app and the Edge Functions; the backend keeps running. The Supabase CLI gives its containers `host.docker.internal` on Linux, so sign-up emails reach Mailpit with nothing to set.
