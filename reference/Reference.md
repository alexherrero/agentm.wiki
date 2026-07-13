<!-- mode: index -->
# Reference

Look up the exact details of the AgentM harness — the install flags, config schemas, detection rules, vault checks, and the log of shipped work. These pages tell you *what things are*; the [How-to](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/How-To) pages cover *how to do* a task, and [Architecture](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Architecture) covers *how it's built*.

## Install & layout

| Page | What it covers |
|---|---|
| [Installer CLI](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Installer-CLI) | The flags and prerequisites for `install.sh` / `install.ps1`, and which files each owns. |
| [Supported configurations](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Supported-Configurations) | The install-scope, vault-storage, and state-mode choices, with a pointer to each. |
| [Migration tool](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Migration-Tool) | The tool that moves an older per-project install to user scope, and what it records. |
| [Repo layout](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Repo-Layout) | The top-level directory map, and how the host adapters line up. |
| [Compatibility](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Compatibility) | The supported hosts and operating systems. |

## Detection & config

| Page | What it covers |
|---|---|
| [Detection rules](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Detection-Rules) | The built-in rules that spot what a project needs, and why each one fires. |
| [Project config](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Project-Config) | The `project.json` schema that turns features on and off. |
| [Auto-orchestration config](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Auto-Orchestration-Config) | Every setting behind auto-orchestration — the toggles, thresholds, and cooldowns — and its default. |

## Memory & vault

| Page | What it covers |
|---|---|
| [AgentMemory context payload](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/AgentMemory-Context-Payload) | The paste-anywhere memory payload, and what's in it. |
| [Vault lint checks](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Vault-Lint-Checks) | The read-only checks the vault audit runs, and what each one looks for. |
| [Note relatedness signals](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Note-Relatedness-Signals) | The signals used to suggest links between notes. |
| [Vault write protocol](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Vault-Write-Protocol) | How the vault stays safe when more than one session writes at once, and the habits that help. |
| [Process seam](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Process-Seam) | The small read-only interface another process uses to reach memory, instead of calling the engine directly. |
| [Storage seam](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Storage-Seam) | The interface the engine uses to read and write storage, and its two backends: the device-local store and the synced vault. |
| [Orchestration bridge](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Orchestration-Bridge) | The read-only bridge that surfaces orchestration state to another process. |
| [Queue status lite](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Queue-Status-Lite) | The read-only coordinator dashboard that lists every active plan and its status. |
| [Memory MCP tools](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Memory-MCP-Tools) | The memory-engine tool surface exposed over MCP. |

## Plugin capabilities

| Page | What it covers |
|---|---|
| [Capability resolver](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Capability-Resolver) | How the harness works out which capabilities are available, on each host. |
| [Design governance](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Design-Governance) | The frontmatter convention that ties a design to what it governs, and the resolver behind it. |
| [Persona tier schema](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/persona-tier-schema) | The `kind: persona` manifest fields and the `check-personas` gate that enforces them. |

## CI & shipped work

| Page | What it covers |
|---|---|
| [CI gates](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/CI-Gates) | What each CI workflow proves, and the script behind it. |
| [GitHub Projects sync](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/GitHub-Projects-Sync) | The board-sync surface agentm exposes — the config it reads, when phases emit updates, and the graceful-skip. |
| [PII Guardrail](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/PII) | What to keep out of the public repo, and how the scan enforces it. |
| [Completed features](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Completed-Features) | The log of shipped work, newest first. |

## See also

[How-to](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/How-To) · [Architecture](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Architecture) · [Home](https://raw.githubusercontent.com/wiki/alexherrero/agentm/reference/Home)
