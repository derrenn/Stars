# home-lab-agents

A Claude Code plugin with a skill and an agent for planning, running, troubleshooting and documenting a home lab: servers, VMs, containers, networking and self-hosted services.

## What's included

| Component | Type | What it does |
|---|---|---|
| [`home-lab`](skills/home-lab/SKILL.md) | Skill | Guides Claude when you ask about your home lab or self-hosting. Claude checks your hosts, services and network layout before changing anything, prefers changes you can roll back, and records each change (host, service, config file, reason) for your lab notes. |
| [`home-lab-helper`](agents/home-lab-helper.md) | Agent | Troubleshoots problems that take several steps, such as a service that is down, a network fault or a failed container or VM. It gathers logs, service status and config first, then reports what is wrong, the evidence, the smallest fix and how to undo it. It makes no changes unless you ask. |

## Installation

Load the plugin from a local checkout:

```sh
claude --plugin-dir /path/to/this/repo
```

Or add it to a plugin marketplace you use and install it with `/plugin`.

## Usage

- **Skill:** ask about your home lab as you normally would, for example *"Help me set up Pi-hole on my Proxmox host"* or *"Document the VLAN layout for my lab."* Claude loads the `home-lab` skill when the request fits.
- **Agent:** for troubleshooting, ask Claude to use the agent, for example *"Use the home-lab-helper agent to find out why Jellyfin keeps restarting."*

## Repository layout

```
.claude-plugin/plugin.json      Plugin manifest (name, version, description)
skills/home-lab/SKILL.md        home-lab skill
agents/home-lab-helper.md       home-lab-helper agent
```

## Extending

- **Add a skill:** create `skills/<name>/SKILL.md` with `name` and `description` frontmatter. The description tells Claude when to use the skill.
- **Add an agent:** create `agents/<name>.md` with `name` and `description` frontmatter, followed by the agent's instructions.
- Bump `version` in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) when you release changes.

## Author

ebzo
