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

## Other agents

The skill is one folder, `plugins/floot/skills/floot-setup`. Copy it into the skills folder your agent reads (for Codex and Copilot, `.agents/skills/floot-setup` in your home folder or project). Only Claude Code is walked and supported.

## Where this comes from

This folder is the source, kept in the Floot repository beside the CLI (`cli/claude-marketplace`), and mirrored as the whole of the public marketplace repository by `.github/workflows/claude_plugin_release.yaml` when a change to it reaches `main`. The plugin releases on its own, apart from the CLI: its version is the one in `plugins/floot/.claude-plugin/plugin.json`, a change to `plugins/floot` without a newer version is refused (installed plugins update only when it changes), and there is no tag. This README and the marketplace manifest publish without a new version. The skill needs floot 1.1.0 or newer and checks for it on the buyer's machine; when it comes to need a newer CLI field, that CLI releases first. The evals that check the skill live beside it, in `cli/claude-marketplace-evals`, and are not published.
