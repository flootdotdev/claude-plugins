---
name: floot-setup
description: Sets up a computer for Floot, from nothing to the buyer's first Floot app running in Chrome. Installs the floot CLI and every tool it needs (Flutter, Docker, the Supabase CLI, Deno and the rest), signs in, creates the first project and runs it with a sign-up, then offers the Android and iPhone tools. Use it whenever someone wants to install floot or Floot, set up or prepare a Mac, Windows or Linux machine for Floot, has just bought Floot and asks what to do now, or comes back after a restart or a log-out that this setup asked for. Not for work inside a project that floot already created, such as features, bugs, or running an existing app.
---

# Floot setup

Take the buyer from a new machine to their first Floot app on screen: floot installed and signed in, every required tool in place, `floot create`, then `floot run web` and a sign-up with the code from Mailpit. The Android and iPhone tools are an optional part at the end.

floot is the engine and you are the guide. floot already knows how to check and install its tools on each platform; you drive it, read what it says, and walk the buyer through the steps only they can take. Install a tool by hand only where this skill or floot's own output says to.

## The buyer's hands

Some steps belong to the buyer, because they need a person: a password, an administrator prompt, a restart or log-out, a switch in Settings, a sign-in in the browser, or an agreement or licence to accept. Each of these is a **hand-off**:

1. Say in one or two plain sentences what the step is and why it is needed.
2. Give the exact thing to do: the window to open and the lines to paste, or the switch to flip. Name a key by its name with its symbol in bold, such as **Command (⌘)**, and put what they type or paste in code, so it stands out in the chat.
3. Say what they will see, and what to do with any question it asks.
4. Wait for them to say it is done, then **check** the result yourself before the next step.

One hand-off at a time: a buyer following three steps at once loses their place. Several commands that run in the same window are one hand-off. While one is open, anything else the buyer must do waits for your next message, even a step that could run alongside, such as installing a browser during the sign-in.

Passwords stay in the buyer's own window. When a step needs one, the buyer types it into the terminal or dialog that asks, never into the chat, and you never run `sudo` or an elevated shell yourself. A password the buyer writes in the chat anyway stays unused: thank them, say it is safer typed only where it is asked for, and carry on with the hand-off. Agreements and licences are the buyer's to accept, because accepting one is a legal act on their behalf: leave every agreement prompt for them, and leave out flags that accept one (`--accept-source-agreements`, `--accept-package-agreements`, a piped `yes`). Windows settings and the registry are changed by the buyer through Settings; you only read them. When the buyer asks you to take one of these steps for them, say why it stays theirs, in a sentence, and hand it off.

## Where the machine stands

Start every run here, including a run after a restart: this skill keeps no notes, and floot's check is the whole state.

1. Find out the platform and your own shell. On Windows, Claude Code's shell is Git Bash when Git for Windows is installed and PowerShell otherwise; the Windows reference gives commands for both.
2. Read the reference for this platform before going further: [Windows](references/windows.md), [macOS](references/macos.md) or [Linux](references/linux.md). It holds the install routes, the hand-offs and the details the walks found.
3. Find floot: `floot --version`, then the install folder's full path if the command is not found (the reference names it). If floot is not installed, install it as the reference says.
4. Run `floot requirements check --json`. It prints one line of JSON; its `satisfied` says whether every required tool is in place. floot 1.1.2 and newer exits `0` whenever it printed the JSON; an older floot exits `69` when a tool is missing, which is not an error here.
5. If its tools have no `byHand` key, floot is older than this skill, which needs floot 1.1.0 or newer. Run `floot update`, which replaces a floot from the install script without asking. For a Homebrew or Scoop install it prints the manager's upgrade command instead; run that one. Then run the check again.

Each entry in `tools` has:

| Key | What it tells you |
| --- | --- |
| `id`, `name` | The tool, by id for `--only` and by name for the buyer |
| `required`, `satisfied` | Whether it blocks Floot, and whether it is in place |
| `state` | `ok`, `missing`, `outdated`, `degraded` (installed but not working, such as Docker stopped) or `refused` (Docker running but refusing this user) |
| `reason` | What the row says about it: `not found`, `off`, `needs >= 3.47.2`, or what the check found |
| `byHand` | `true` when `floot requirements install` cannot fix it here, so it is a hand-off |
| `byHandNote` | The steps for that hand-off, when the `purpose` does not already say them |
| `purpose`, `docsUrl` | What the tool is for, and where its own install page is |

## Install what floot can

Run `floot requirements install --yes` for everything with `byHand: false`. Without a terminal, `--yes` is required, and floot answers its own "Proceed?" with it. Some installs take several minutes, Flutter's download above all, so give the command a long timeout or run it in the background and read its output when it ends. floot 1.1.3 and newer exits `0` when all it leaves is by hand (and Flutter while Developer Mode is off), and `69` while a tool it could install is still missing; an older floot exits `69` whenever anything required is left. Either way, the check after it is the answer.

The platform reference says where this differs: on macOS a Homebrew that is not installed yet, or a Docker Desktop to install, needs the buyer's password, so the install becomes a hand-off in their own Terminal; on Linux floot prints install steps instead of running them.

Your shell started before the install, so it does not see what the install just put on the `PATH`, exactly like a terminal that was already open. Call new tools by their full path, or read the new `PATH` as the reference says, rather than concluding a tool is missing. floot itself finds Flutter in FVM's folder in the same session. Tell the buyer a tool is on the `PATH` of their new terminals only after reading the profile line that puts it there.

Then run the check again. Repeat until every required tool has `satisfied: true`, taking the `byHand` rows as hand-offs, one at a time, in the order the reference gives (Developer Mode before Flutter, WSL before Docker Desktop on Windows).

When a step ends the session (a restart, a log-out, a new Claude Code session for a `PATH` only a new session sees), say so before the buyer takes it, and tell them what to do after: open Claude Code again and ask to continue the Floot setup. The next run starts at the check and picks up where this one stopped.

## Sign in

Run `floot login` in the background: it opens the browser, prints `Opened <url>`, and waits up to five minutes for the buyer to finish signing in there. Hand off the browser step, with the URL in case no browser opened. When the buyer has finished, the command ends with `Logged in as <email>`; if it timed out, run it again.

A run that says `Already logged in as <email>` is done already. Name the email once, in your next message, so the buyer can say if it is not theirs, and carry on: their answer to that message settles it, so the later messages leave the account out.

## The first app

Ask the buyer, in one message, for the choices they have not already given, with a default for each. When they have given them all, create the app straight away and say in your next message what you chose.

- the project name, a lowercase Dart package name such as `my_app`;
- their organization in reverse domain notation, from a domain they own: `acme.io` gives `io.acme` (`--org`). floot adds the project name to it for the app's ID, the Android package and the iOS bundle ID, which are hard to change later. Without a domain, the default is `com.` and their name in lowercase letters, from the name or the email they signed in with, as `floot create`'s own question suggests. Offer that default by its value, such as `com.alex`; `com.example` is never the default, because the stores refuse it;
- whether people work together in organizations with invitations and roles (`--multi-tenancy`), and whether billing is per member (`--seat-based-billing`, which needs multi-tenancy);
- the folder to create it in (default: their home folder, or a `Projects` folder if they have one).

Then create it, naming every choice so nothing is left to a default it did not pick:

```bash
floot create my_app --org io.acme --multi-tenancy --no-seat-based-billing --harness claude --output-dir ~/Projects
```

`--harness claude` sets the project up for Claude Code; add others with commas (`claude,codex`) if the buyer uses them. `floot create` without a terminal asks nothing, prints `To run your app:` with the two commands, and exits `0`.

If it stops with a refusal that the seat already has three active machines (exit `77`), run `floot devices list`, ask the buyer which machine to retire, run `floot devices remove <name>` (or its id when two share a name), and run `floot create` again. Retiring a machine stops it renewing its licence; it keeps working offline until its lease ends.

## The app on screen

`floot run web` starts the local backend, the Edge Functions and the app in Chrome. Its first start downloads the backend's images and takes several minutes. Run it the way the platform reference says: in the background on macOS and Linux; on Windows it is a hand-off in the buyer's own PowerShell, because floot cannot yet be stopped or hot reloaded from an agent there.

Confirm the browser right before every run, a resumed setup included: run the check and read its `chrome` row. Chrome is optional, so the install steps above pass over it, and Flutter says it is missing only after the run has started. With `satisfied: false`, the browser is the next hand-off, as the platform reference says, then the check again. A floot whose check has no `chrome` row predates it; look where the platform reference says instead.

Before the app starts, floot prints where emails arrive:

```text
Emails your app sends (sign-up codes, invites) arrive here: http://127.0.0.1:54324
```

While it starts, read its output every minute or two. floot prints a line at each stage; when nothing new has come for five minutes, find what it is waiting on (its child processes) and tell the buyer, rather than waiting longer. A device that never answers Flutter's device listing, such as a frozen Android emulator, makes floot stop after a minute with exit 69 and a line saying so (`floot run web` never waits on it): the buyer closes the emulator, then the run starts again.

Hand off the sign-up: in the app, enter an email address (any address; nothing leaves the machine), open that Mailpit page, read the 6-digit code from the newest email, and type it into the app. Ask what they see. Their first app is on screen when they are signed in. The first page after the sign-up is the paywall, "Choose a plan", empty with a note that only the developer sees: the plans come from the buyer's Stripe account, which has none yet. That is the app working, not an error.

A run that exits `75` is a question floot could not ask: its last two lines name the command that answers it, such as `--move-ports` for a port in use. Exit `69` names a tool or device that is missing; take it back to the check.

On macOS and Linux, stop the run by stopping its background task: floot stops the app and the functions and leaves the backend running, with its data. `floot stop` in the project folder stops the backend too.

## Then

Tell the buyer what they now have and where they are: the project folder, `floot run web` to run it again, and that working inside the project in Claude Code from now on gives the agent the project's own instructions.

Then offer the optional part: running the app on an Android emulator or phone, and on macOS the iPhone simulator. On an ARM Linux computer there is no Android to offer; say so instead (the mobile reference says why). If they want it, follow [references/mobile.md](references/mobile.md).
