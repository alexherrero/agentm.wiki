<!-- mode: index -->
# Architecture

AgentM is the substrate an agent runs on: a durable memory engine with four pillars — Memory, Experience, Opinions, and Personas. It installs onto your host (Claude Code or Antigravity), the [crickets](https://github.com/alexherrero/crickets) toolkit composes its capabilities on top, and the memory persists to a storage backend you choose.

![High-level AgentM architecture: an agent runs on a host (Claude Code or Antigravity); the crickets toolkit installs on top and composes onto AgentM one-way through the capability seam; AgentM is the substrate — four pillars (Memory · Experience · Opinions · Personas) on a durable memory engine — which persists through the storage seam to a device-local or Google Drive vault backend](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/diagrams/agentm-architecture.svg)

## The pieces, and their designs

Everything inherits the shared [Foundations](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-foundations-hld), and the [AgentM HLD](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-hld) is the parent that frames AgentM as four pillars on a memory engine. The designs under each pillar:

**Memory** — what AgentM remembers, and how it stores and recalls it.

- [Memory System](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-memory-system) — how AgentM saves what it learns and pulls the right pieces back when they're useful.
- [Memory↔Storage Seam](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/memory-storage-seam) — the clean line between the engine and wherever your files actually live, plus the safeguards that keep writes from clobbering each other when devices sync.
  - [Vault Storage & Presentation](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-vault-storage-presentation) — where your notes are kept and how they reach your other devices *(proposed)*.
- [Memory index](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-memory-index) — the local search index that keeps recall fast and lets it match on meaning, not just keywords.

**Experience** — how AgentM learns and improves between sessions.

- [Experience & Dreaming](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-experience-and-dreaming) — how it looks back on its work to learn from it, and reaches out on a schedule to learn new things (its "dreaming").
- [Runner](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-runner) — the part that runs AgentM's scheduled background work, using your host's own scheduler.
- [Goal contract](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-goal-contract) — the rules for letting AgentM chase a goal on its own: what counts as done, and when to stop.

**Opinions** — the standards AgentM holds about how good work gets done.

- [Opinions & Gates](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-opinions-and-gates) — the standards it holds (what *done*, *good*, and *efficient* mean) that any tool can ask for by name.
- [Opinion registry](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-opinion-registry) — how a tool asks for one of those standards by name and gets back AgentM's current take.
- [Model + effort routing](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-model-effort-routing) — how it picks the right model and effort for a job, to run as cheaply as the work allows without dropping quality.

**Personas** — the roles AgentM steps into for a task.

- [Personas](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-personas) — the roles it can take on (Engineer, Reviewer, Planner, and more) and how each one is defined.
  - [Persona tier](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/persona-tier) — what makes something a role rather than a tool: it borrows capabilities to do a job instead of owning them.
  - [Persona activation](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/agentm-persona-activation) — how it picks a role and puts it on for the task at hand.

*(The older [MemoryVault](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/memoryvault) design and its parts are being folded into the designs above; [Designs](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/Designs) has the full index.)*

## This folder's own pages

- [AgentMemory](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/AgentMemory) — the four-pillar substrate, read top-down.
- [Device-Wide Substrate](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/Device-Wide-Substrate) — the per-device install that every project on the machine shares.
- [Phases](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/Phases) — the phase-gated workflow surface crickets' developer-workflows plugin composes onto this substrate.
- [Orchestration and Auto-Detection](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/Orchestration-And-Auto-Detection) — how a session proposes and runs automatic work.
- [Host adapters](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/Host-Adapters) — how a single canonical spec reaches each supported host.
- [Toolkit interface ↔ crickets](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/Toolkit-Interface) — the seam with the sibling crickets toolkit.

## Recent changes

> [!NOTE]
> **Latest: the design set is complete and published ([v5.11.0](https://github.com/alexherrero/agentm/releases/tag/v5.11.0), 2026-07-01).** Every high-level design and its sub-designs are now living designs in the wiki, each decision recorded in its own design's history — the standalone ADR model is retired. See [Designs](https://raw.githubusercontent.com/wiki/alexherrero/agentm/architecture/Designs) for the full set.
