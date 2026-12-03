# Floot for Claude Code

A Claude Code plugin marketplace with one plugin, `floot-starter-kit`, whose skill sets up a computer for Floot: the floot CLI, every tool a Floot project needs, sign-in, and the first app running with a sign-up.

## Install

In Claude Code in a terminal:

```text
/plugin marketplace add flootdotdev/claude-plugins
/plugin install floot-starter-kit@floot
```

In Claude desktop, the marketplace is added from the Plugins page instead: follow the Claude desktop tab of [Get started](https://docs.floot.dev/get-started).

Then, in a new session, ask: "Set up my computer for Floot."

## Data and services

The skill itself stores nothing and sends nothing. It runs commands on your computer, and some of them reach these services:

- **Floot's backend**, through the floot CLI: `floot login` signs you in through your browser, `floot create` registers your computer and renews its license, sending your session, the computer's name (its hostname), its operating system and its public keys, and `floot devices` lists or retires the computers on your seat. The skill reads the email `floot login` reports, to name your account and suggest your organization, and keeps it nowhere. What the backend keeps, and for how long, is in the [privacy policy](https://floot.dev/privacy).
- **floot.dev and GitHub**, which serve the floot install script and the CLI's releases.
- **Each tool's own source**, for the tools Floot needs: Homebrew on macOS, Scoop and winget on Windows, Ubuntu's packages and Docker's install script on Linux, FVM and Flutter, the Supabase CLI and Deno. These see your IP address under their own policies.

## Other agents

The skill is one folder, `plugins/floot/skills/floot-setup`. Copy it into the skills folder your agent reads (for Codex and Copilot, `.agents/skills/floot-setup` in your home folder or project). Only Claude Code is walked and supported.

## Where this comes from

This folder is the source, kept in the Floot repository beside the CLI (`cli/claude-marketplace`), and mirrored as the whole of the public marketplace repository by `.github/workflows/claude_plugin_release.yaml` when a change to it reaches `main`. The plugin releases on its own, apart from the CLI: its version is the one in `plugins/floot/.claude-plugin/plugin.json`, a change to `plugins/floot` without a newer version is refused (installed plugins update only when it changes), and there is no tag. This README and the marketplace manifest publish without a new version. The skill needs floot 1.1.0 or newer and checks for it on the buyer's machine; when it comes to need a newer CLI field, that CLI releases first. The platform references install a pinned floot, because the Claude Directory refuses a set-up step that runs the publisher's code unpinned: the install scripts at a fixed commit of `flootdotdev/floot` and their SHA-256, `FLOOT_VERSION`, and each archive's SHA-256 as `FLOOT_SHA256`. Moving buyers to a newer floot means changing all of them in `macos.md`, `linux.md` and `windows.md`, with a new plugin version. The evals that check the skill live beside it, in `cli/claude-marketplace-evals`, and are not published.
