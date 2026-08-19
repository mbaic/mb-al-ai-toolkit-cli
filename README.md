# MB AL AI Toolkit — GitHub Copilot CLI Plugin

A custom agent and skills for AL development in Microsoft Dynamics 365 Business Central, packaged as a GitHub Copilot CLI plugin.

> **Demo / showcase project.** This repository exists to demonstrate how to package AL development tooling (prompts, coding standards, and a specialist agent) into a **GitHub Copilot CLI plugin**. It is **not published to any plugin marketplace** — installation is **manual** (see below). Use it as a reference template for building your own plugins.

This is the **Copilot CLI** edition. A sibling **Claude Code** edition — packaging the same AL toolkit for `claude` — lives in the [`mb-al-ai-toolkit-cc`](https://github.com/mbaic/mb-al-ai-toolkit-cc) repository.

## What you get

| Component | Name | How it surfaces in Copilot CLI |
|---|---|---|
| Agent | `al-fast` | Speed-optimized autonomous AL development; selected via `/agent` |
| Skill | `al-docs-code` | Auto-loads when the prompt asks to document AL code |
| Skill | `al-review-code` | Auto-loads when the prompt asks to review AL code |
| Skill | `al-refactor-code` | Auto-loads when the prompt asks to refactor AL code |
| Skill | `al-unit-tests` | Auto-loads when the prompt asks for AL unit tests |
| Skill | `al-best-practices` | Auto-loads for AL coding-standard questions |
| Skill | `al-general-dev` | Auto-loads for PTE/BC general development principles |
| Skill | `al-sortrecordref` | Reference skill for sorting `RecordRef` dynamically |

Skills are auto-discovered by **description match** — phrase your request naturally and Copilot CLI will pick the right one. You can also list and pin them manually with `/skills list`.

## Why no slash commands?

GitHub Copilot CLI plugins do not expose `.prompt.md` files the way VS Code Copilot Chat does. The four documentation/review/refactor/test "prompts" from the original VS Code extension have been re-shaped as **skills** with descriptive frontmatter so that Copilot CLI auto-selects them when your prompt matches.

## Requirements

- GitHub Copilot CLI (GA February 2026 or later)
- Node.js 22+
- PowerShell 7.0+ on Windows native (or run inside WSL)
- Active GitHub Copilot subscription
- AL workspace for a Business Central Per-Tenant Extension (PTE)
- For the `al-fast` agent's build cycle: `alc` (AL Compiler) reachable from the shell, or `dotnet` with the AL compiler installed as a tool

## Installation

### Option A — Install from a local clone

This plugin is not distributed through a marketplace. Install it from a local clone.

```bash
git clone https://github.com/mbaic/mb-al-ai-toolkit-cli.git
copilot plugin install ./mb-al-ai-toolkit-cli
```

> After editing files in a local plugin, **re-run** `copilot plugin install ./mb-al-ai-toolkit-cli` to refresh the cache.

### Option B — Install directly from GitHub

```bash
copilot plugin install mbaic/mb-al-ai-toolkit-cli
```

### Verify

```bash
copilot plugin list
```

You should see `mb-al-ai-toolkit` listed and enabled. 

![Plug-ins list](.assets/images/Plug-ins-list.png)

Inside a Copilot CLI session:

```text
/agent
/skills list
```

…to confirm `al-fast` and the seven skills are visible.

![Plug-ins list details](.assets/images/Plug-ins-list-details.png)

## Usage

**Agent** — select `al-fast` from the agent picker (`/agent`) for fast, terminal-driven AL edits:

```text
/agent al-fast
> add a posting validation that blocks negative quantities in app/src/Sales
```

**Skills** — phrase the request and Copilot CLI auto-picks the matching skill:

```text
review the AL code in app/src/Sales/SalesPostingMgt.Codeunit.al
write unit tests for app/src/Posting
document the procedure CalculateBalance in app/src/Customer/CustomerCalc.Codeunit.al
refactor app/src/Pricing
```

Or pin a skill explicitly:

```text
/skills load al-sortrecordref
> how do I sort a generic RecordRef by Document Date descending?
```

![Plug-ins list example](.assets/images/Plug-ins-list-example.png)

## Plugin layout

```
mb-al-ai-toolkit-cli/
├── plugin.json
├── agents/
│   └── al-fast.agent.md
├── skills/
│   ├── al-best-practices/SKILL.md
│   ├── al-general-dev/SKILL.md
│   ├── al-docs-code/SKILL.md
│   ├── al-review-code/SKILL.md
│   ├── al-refactor-code/SKILL.md
│   ├── al-unit-tests/SKILL.md
│   └── al-sortrecordref/
│       ├── SKILL.md
│       └── REFERENCE.md
├── README.md
├── CHANGELOG.md
└── LICENSE
```

## Notes

- The `al-fast` agent's tool list uses Copilot CLI built-ins (`bash`, `view`, `edit`, `search`). The original VS Code extension referenced AL-Language extension tools (`ms-dynamics-smb.al/*`) that do not exist in the CLI; the build cycle has been re-wired to call `alc` directly from `bash`.

## License

MIT — see [LICENSE](./LICENSE).
