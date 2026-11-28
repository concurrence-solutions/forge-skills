# Concurrence Forge skills for Claude Code and Codex

Use the Forge CLI from Claude Code or Codex to design agents, validate and deploy configuration, and run simulations on the Concurrence Platform.

## Prerequisites

1. **Claude Code or Codex** installed.
2. **The `forge` binary** (**0.1.23 or newer**) on your `PATH` — see the agent-forge-go install
   docs, or `curl -fsSL https://concurrence-hq.github.io/agent-forge-go/install.sh | sh`. These skills drive the
   binary you already have; they don't install it. (Model configuration needs 0.1.23+.)

## Install

The marketplace appears as **Concurrence Forge** in Codex. Its installation ID is `amigo-forge` in both clients.

### Codex

```bash
# 1. Add this marketplace (one time)
codex plugin marketplace add concurrence-solutions/forge-skills
```

Then open Codex, run `/plugins`, choose the **Concurrence Forge** marketplace, and install the `forge`
plugin.

### Claude Code

```bash
# 1. Add this marketplace (one time)
claude plugin marketplace add concurrence-solutions/forge-skills

# 2. Install the forge plugin
claude plugin install forge@amigo-forge
```

## Use

In any forge project, just describe what you want - your coding agent picks the matching skill
automatically (e.g. "test the forge placeholder skill"). You can also invoke a skill explicitly:

Codex:

```text
$hello-forge
$forge-agent-design
```

Claude Code:

```text
/forge:hello-forge
```

List installed skills/plugins with `/plugins` in Codex or `/plugin` in Claude Code.

## Skills

Building a Concurrence agent with the `forge` CLI, front to back:

| Skill | Use it to… |
|---|---|
| `forge-agent-design` | Scope an agent *before* building — decide where each piece of complexity belongs (a deterministic `function` vs a `context_graph` state vs an isolated `skill` vs a router vs multi-agent). Read this first. |
| `forge-build-agent` | Stand up the entities end-to-end: `function`s → `context_graph` → `agent` → `skill`s → `service` → a pinned `version-set`. |
| `forge-validate` | Run the local, no-auth pre-push gate over your entity JSON (`forge validate`). |
| `forge-sync` | Read, edit, validate, and deploy entity data via `forge platform` (`forge platform <entity> get`, then `forge platform push` — dry-run, then `--apply`). |
| `forge-simulate` | Regression-test and prove parity before promoting a `version-set`, keeping a rollback path. |
| `forge-tune-voice` | Tune a phone or voice agent one layer at a time: read and change voice settings with a saved copy to roll back to, work through talk-over, cut-offs, code entry, pronunciation and transfers, check a Grok Duplex service's own safety section against warm transfer, and check each change on real calls. Needs forge 0.1.82 or newer (0.1.89 or newer for Grok Duplex). |

Each skill fires automatically when your request matches, or invoke one explicitly, e.g.
`$forge-agent-design` in Codex or `/forge:forge-agent-design` in Claude Code.

## Updating

### Installed from `amigo-ai-solutions/forge-skills`?

This repo moved to `concurrence-solutions/forge-skills`. Older installs still update through a
GitHub redirect, but **re-point them now**: the redirect only holds while nobody else claims the
old name, and if someone does, auto-update would pull their content instead. In Claude Code,
check with `claude plugin marketplace list` and switch if `amigo-forge` shows the old repo.
`codex plugin marketplace list` shows only a local cache path, so in Codex, switch if you added
the marketplace before the move:

```bash
# Claude Code
claude plugin marketplace remove amigo-forge
claude plugin marketplace add concurrence-solutions/forge-skills
claude plugin install forge@amigo-forge   # then /reload-plugins in open sessions

# Codex
codex plugin marketplace remove amigo-forge
codex plugin marketplace add concurrence-solutions/forge-skills
# then open /plugins, install forge from Concurrence Forge, and start a new thread
```

If a project's `.claude/settings.json` (or your managed settings) has an `extraKnownMarketplaces`
entry for `amigo-forge`, change its `repo` to `concurrence-solutions/forge-skills` too (see
[auto-enable](#optional-auto-enable-inside-a-claude-code-project)); otherwise the old source is
registered again the next time the project starts.

### Codex

Installed plugins pick up new versions after Codex refreshes the marketplace catalog and the
installed plugin is updated. Refresh the marketplace from a shell:

```bash
codex plugin marketplace upgrade amigo-forge
```

Then open `/plugins`, update the installed `forge` plugin if prompted, and start a new thread so
Codex reloads the plugin instructions.

### Claude Code

Installed plugins only pick up new skill versions once the marketplace catalog is refreshed, the
installed plugin is updated to that version, **and** the running Claude Code session reloads its
plugins. Auto-update handles all three at startup; the manual path runs them yourself.

**Auto-update (recommended).** Auto-update is off by default for third-party marketplaces. Turn
it on so Claude Code refreshes `amigo-forge` and updates the installed `forge` plugin at startup:

- Per user, via the UI: run `/plugin` → **Marketplaces** → select `amigo-forge` → **Enable
  auto-update**.
- Org-wide, via managed settings: set `"autoUpdate": true` on the marketplace entry (see the
  snippet in [Optional: auto-enable inside a Claude Code project](#optional-auto-enable-inside-a-claude-code-project)).

When auto-update pulls a new version, Claude Code shows a notification prompting you to run
`/reload-plugins` — run it to activate the update in the current session.

**Manual update.** Updating is two distinct steps — refreshing the marketplace catalog does **not**
bump the installed plugin on its own:

```bash
# 1. Refresh the marketplace catalog from its source (either form works)
claude plugin marketplace update amigo-forge   # from a shell
#   /plugin marketplace update amigo-forge      # from inside Claude Code

# 2. Update the installed forge plugin to the catalog's latest version
claude plugin update forge@amigo-forge         # from a shell
#   /plugin update forge@amigo-forge            # from inside Claude Code
```

```text
# 3. Apply the update in the current Claude Code session (no restart needed)
/reload-plugins
```

`claude plugin update` on its own reports "restart required to apply"; inside a running session,
`/reload-plugins` reloads all active plugins (reporting the new skill/agent/hook counts) so the
update takes effect without restarting. Skip step 3 and the new version won't load until you
restart Claude Code.

## Optional: auto-enable inside a Claude Code project

Add to your project's `.claude/settings.json` so teammates are prompted to install on trust.
Setting `"autoUpdate": true` on the marketplace entry keeps the `forge` plugin updated at startup
without each teammate toggling it manually:

```json
{
  "extraKnownMarketplaces": {
    "amigo-forge": {
      "source": { "source": "github", "repo": "concurrence-solutions/forge-skills" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "forge@amigo-forge": true }
}
```

When auto-update installs a new version at startup, Claude Code prompts you to run
`/reload-plugins` to activate it in the session — see [Updating](#updating).

## Troubleshooting

- Skill not firing? Confirm the plugin is enabled (`/plugins` in Codex or `/plugin` in Claude Code)
  and you're in a forge project.
- Codex reinstall: `codex plugin marketplace upgrade amigo-forge`, then reinstall from `/plugins`.
- Claude Code reinstall: `claude plugin marketplace update amigo-forge` then re-run install.
