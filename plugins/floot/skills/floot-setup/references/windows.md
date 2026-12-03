# Windows

Walked on Windows 11, in a Hyper-V VM from clean and on a desktop with tools already installed.

## Your shell

Claude Code runs commands in Git Bash when Git for Windows is installed, and in PowerShell otherwise. A clean Windows has no Git, so expect PowerShell first; floot's install brings Git through Scoop later. The commands below are PowerShell. From Git Bash, run each one as `powershell.exe -NoProfile -Command '<command>'`.

End a probe (`SKILL.md` says which commands are probes) with `; exit 0`, printing `$LASTEXITCODE` before it, such as `wsl --status; "EXIT=$LASTEXITCODE"; exit 0`, and read both. Only a probe: a floot command, `winget` or an installer runs as it is.

## The buyer's PowerShell

A hand-off that runs a line runs in a PowerShell window of the buyer's own. Say how to open it in every such hand-off: right-click the **Start** button and choose **Terminal**. A window opens in their user folder, with a line such as `PS C:\Users\walker>`; the **Windows PowerShell** that the Start search offers opens in `C:\WINDOWS\system32` on Windows 11 instead, which the walk found. On Windows 10, where that menu has no Terminal, it says **Windows PowerShell**. They paste with **Ctrl+V** and press **Enter**; pasting two lines or more, Windows may ask to confirm, and they choose **Paste anyway**. A window opened after an install sees the `PATH` it set; one opened before does not, so each hand-off opens a new one. The administrator steps (WSL, Docker Desktop) use **Terminal (Admin)** from the same menu instead, as their sections say.

## Order

1. floot itself.
2. `floot requirements install --yes`: Scoop, Git, FVM, the Supabase CLI, Deno, jq, and Flutter once Developer Mode is on.
3. Developer Mode, a hand-off. The install holds Flutter back while it is off, so run the install again after it.
4. WSL, a hand-off with a restart.
5. Docker Desktop, a hand-off after the restart.
6. Chrome, when the check's `chrome` row is not satisfied.

Steps 3 to 6 can come in any order the check shows them; the only fixed orders are Developer Mode before Flutter, and WSL with its restart before Docker Desktop.

## floot

The first look, a probe that exits `0` whether floot is there or not:

```powershell
try { floot --version } catch { 'floot not found on the PATH' }; Test-Path "$env:USERPROFILE\.floot\bin\floot.exe"; exit 0
```

A version means floot is on the `PATH`. `True` on the last line means it is installed but not on this shell's `PATH` yet; call it by that full path. Neither: install it.

Install it, with no administrator needed, from a file: Claude Code's auto mode refuses a command that downloads a script and runs it at once, and a buyer who has never written code should not be asked to loosen it. This skill also pins the installer and the floot it installs, so what runs is what was reviewed: the installer from a fixed commit, checked against its SHA-256, and the floot 1.1.4 archive, checked against its own. Download it and check it:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.floot" | Out-Null; Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/flootdotdev/floot/ffebf1e9d930a0daf1a3c18b129490cf88ba9f04/install.ps1 -OutFile "$env:USERPROFILE\.floot\install.ps1"; (Get-FileHash "$env:USERPROFILE\.floot\install.ps1" -Algorithm SHA256).Hash -eq '5ff3982188a8917795a8709d1bb928b989bc511419080b4f08ef8ba8daf46acb'
```

The last line prints `True`. `False` means the file is not the one this skill was reviewed with: do not run it, and hand the install to the buyer, who follows https://docs.floot.dev/cli in their own Terminal. Otherwise read the file, then run it with the pinned version and the archive's checksum. A new Windows refuses script files by default; `-ExecutionPolicy Bypass` lifts that for this one run only:

```powershell
$env:FLOOT_VERSION = '1.1.4'; $env:FLOOT_SHA256 = '62cc888e9d66962403e3b556acb5956f6d5947f2f90ccd8acf7ea8bdfa69dd21'; powershell -NoProfile -ExecutionPolicy Bypass -File "$env:USERPROFILE\.floot\install.ps1"
```

The installer refuses an archive whose checksum differs and installs nothing; then hand the install to the buyer as above.

The setup stays on this version; floot itself tells the buyer when a newer one is out.

It installs `floot.exe` to `%USERPROFILE%\.floot\bin` and puts that folder at the front of the user `PATH`, which your shell does not see yet. Call it by its full path for the rest of the session:

```powershell
& "$env:USERPROFILE\.floot\bin\floot.exe" requirements check --json
```

An installer older than 1.1 put it in `%LOCALAPPDATA%\floot\bin`; the `installed floot ... to <path>` line it prints names the one to call.

If the installer says another `floot` comes first on the `PATH` and names the command that removes it (such as `dart pub global deactivate floot_cli`), run that command and tell the buyer why: two installs means the older one answers.

## Claude desktop and AppData

Claude desktop, the app from claude.com, is an MSIX package: Windows keeps what any command you run writes under `AppData` (`%APPDATA%`, `%LOCALAPPDATA%`) in a store only Claude sees, and the buyer's own windows, where every hand-off runs, see none of it. Writes elsewhere, such as the user folder, the project and the user `PATH`, reach both. Claude Code in a terminal is not affected, but the rule costs nothing there, so follow it on every Windows:

- floot keeps its files in `%USERPROFILE%\.floot`, so a session, a project or a floot you installed is the buyer's too.
- Flutter's package cache is under `AppData`, so a `flutter pub get` you run fills only Claude's copy. `floot run` in the buyer's window fills theirs first, with a line saying Flutter's package cache is missing packages; that line is expected, and the run goes on.
- A tool whose installer writes to `AppData` is the buyer's to install, in their window. Scoop, and everything it installs, lives in `%USERPROFILE%\scoop` and is yours.

## The PATH after an install

Scoop and FVM add folders to the user `PATH` and set `FVM_CACHE_PATH`, in the registry, and winget adds Docker's. Your shell kept the old values. floot 1.1.2 and newer reads them from the registry itself, so calling floot needs none of this. Before running a tool the install just added yourself (such as `docker --version` or `fvm`), or an older floot, load the new values into the command:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User'); $env:FVM_CACHE_PATH = [Environment]::GetEnvironmentVariable('FVM_CACHE_PATH','User'); <command>
```

floot does not need this for Flutter: it finds FVM's Flutter itself.

## Developer Mode

Flutter needs it to link plugins and FVM to link the SDK, and every new Windows has it off. The check shows the `developer-mode` row with `reason: "off"` and `byHand: true`. It is a switch in Settings that Windows asks an administrator to confirm, so it is the buyer's.

Hand-off: open the page for them with `start ms-settings:developers` (opening Settings changes nothing), then ask them to switch **Developer Mode** on and answer **Yes** to the question Windows asks. Check: run the check again; the row is `satisfied: true`. Then run `floot requirements install --yes` again for Flutter.

## WSL

Docker Desktop needs WSL 2. Without it, Docker Desktop installs but its first start asks for Virtual Machine Platform and then WSL, each with a restart. `wsl --install` turns on both at once.

Hand-off, in an administrator terminal: ask the buyer to right-click the Start button, choose **Terminal (Admin)**, answer **Yes**, then paste:

```powershell
wsl --install --no-distribution
```

`--no-distribution` leaves out the Ubuntu that Docker does not need. When it says to restart, the buyer restarts Windows. This ends your session: before they restart, tell them to open Claude Code afterwards, in this conversation or a new one, and ask to continue the Floot setup.

After the restart, WSL may open its own "Welcome to Windows Subsystem for Linux" window; the buyer can close it.

Check, on the next run: `wsl --status` exits `0`. Docker is still missing in the check; that is the next hand-off.

## Docker Desktop

Docker Desktop has no Scoop package, so the check shows `docker` with `byHand: true` and the steps in `byHandNote`. After the WSL restart, hand off its install, in **Terminal (Admin)** again:

```powershell
winget install Docker.DockerDesktop
```

The first time winget runs, it asks to accept the `msstore` source agreement: that answer is the buyer's (they type `Y` to agree). The install takes a few minutes. Check: `docker --version` answers (with the new `PATH` loaded as above), and the check shows `docker` as `degraded` (installed, not running).

Docker Desktop's first start is floot's: `floot requirements install --yes` starts a stopped Docker Desktop and waits for it, and so does `floot run`. Docker then shows its own windows, which are the buyer's: a sign-in page with **Skip**, and on some first starts its service agreement to accept before it. Hand those off when you start it, naming the agreement as one that may come. If Docker Desktop shows any other message, the buyer does what it says, then you run the check again.

## Chrome

`floot run web` runs the app in Chrome. Flutter lists Edge as a device too, but floot runs `-d chrome`. The check's `chrome` row says whether Chrome is installed; a floot without that row predates it, and then you look for `chrome.exe` in `$env:ProgramFiles\Google\Chrome\Application`, `${env:ProgramFiles(x86)}\Google\Chrome\Application` and `$env:LOCALAPPDATA\Google\Chrome\Application`.

Hand-off, when it is missing. A per-user Chrome installs under `AppData`, so the install is theirs (see "Claude desktop and AppData"). The buyer opens **Microsoft Edge** (on the taskbar, or the **Start** button and type `Edge`), goes to https://www.google.com/chrome/, and clicks **Download Chrome**; Edge may show a note suggesting it instead, and they carry on. Edge shows the download at the top right: they click **Open file**. Windows may ask whether to let the installer make changes: **Yes**. The installer fetches Chrome and opens it when done; whether to make it the default browser is their choice, and they can close it. Check: the `chrome` row is `satisfied: true`.

## Running the app

On Windows floot cannot be stopped or hot reloaded from an agent yet (`floot reload` exits `69` there), so the run is a hand-off in the buyer's own window: a new Terminal window, opened as "The buyer's PowerShell" says. They paste the two lines, with the project's full path in quotes:

```powershell
cd "<the project's full path>"
floot run web
```

Tell them what to expect:

- a line at each stage; the first run downloads the backend's images for several minutes;
- **Windows Firewall** may ask whether to allow access, once or more; each time it asks, they answer **Allow**;
- the warning "Analytics on Windows requires Docker daemon exposed on tcp://localhost:2375", which is harmless;
- a framed block of addresses, whose first row is where emails arrive (Mailpit), which the sign-up uses;
- then Chrome opens by itself with the app, and on the project's first run with Mailpit in a second tab, so the sign-up hand-off points to that tab rather than a new one.

The window stays open while the app runs: closing it stops the app. In that window, `r` hot reloads, `R` restarts, and `q` quits; the backend keeps running.
