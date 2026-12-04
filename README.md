# Pi project defaults

**Specify the guarantees. Delegate the mechanics.**

Architecture guidance and [Pi](https://pi.dev) instructions for AI-assisted projects, not an application scaffold or a fixed stack.

## Approach

Build the smallest working change, try it, and iterate. When the next step is unclear, ask Pi to inspect the code and briefly explain what needs to change. If the main question is how a UI should feel, start with a preview and wire it up next.

Humans make consequential product, security, privacy, data-lifecycle, and compatibility decisions. Agents choose internal design and routine UX defaults, then verify the change.

This template evolved from a dedicated planning skill and workflow prompts toward direct requests and short feedback loops. See the Git history for earlier versions.

## Defaults

| File | Purpose |
|---|---|
| [`architecture.md`](architecture.md) | Feature-first structure, inward dependencies, and no unnecessary layers. |
| [`AGENTS.md`](AGENTS.md) | Project instructions for focused work, verification, and concise communication. |
| [`.pi/agents/builder.md`](.pi/agents/builder.md) | Implement and verify one bounded change. |
| [`.pi/agents/test-writer.md`](.pi/agents/test-writer.md) | Write minimal behavioral tests. |
| [`.pi/settings.json`](.pi/settings.json) | Load the [`@gotgenes/pi-subagents`](https://www.npmjs.com/package/@gotgenes/pi-subagents) extension. |

## Setup

Use GitHub’s **Use this template**, or install the defaults into an existing directory from a local checkout with Python 3.8+:

```sh
./install.sh /path/to/project
```

Install copies missing defaults and registers the project without overwriting local changes. If you later run `./update.sh`, it syncs agent definitions to registered projects by default, skips local changes, and never deletes project files. Remove old prompt or skill files manually if you no longer want them.

Install Pi, configure a model provider, and run `pi` from the project root. Review the project instructions and package declarations before trusting the project.
