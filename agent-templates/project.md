# Project Architectural Blueprint: {Project / Sub-Project Name}

## 1. Project Overview & Business Domain
* Core mission, problem solved, user domain, key stakeholders, and high-level boundaries (root vs. `backend` / `frontend` scope).

## 2. Tech Architecture, Runtime Stack & Dependency Hygiene
* Language versions, primary frameworks, package managers (`bun`/`uv`), engines, and pinned dependencies (cross-referenced with `memory/research/libs.md` and `{subproject}/memory/research/libs.md` for CVE and maintenance status).

## 3. Directory Layout, Module Ownership & Relationships
* Structural directory tree highlighting functional module boundaries, orchestration entry points, root `memory/templates/`, and root + sub-project (`backend/`, `frontend/`) `memory/tools.md`, `memory/script/`, `memory/scratchpad/`, `memory/research/`, and `memory/rca/`.

### 3.1 Module Relationships & Recursive Impact Map (`Root ← … ← B ← C → D → … → Deepest Leaf`)
* **Granularity & Anti-Rot Rule:** Track **domain/service-boundary modules only** (target max 10–15 architectural modules; never list individual utility/helper files).
* **Last Verified:** `{YYYY-MM-DD}` *(If stale or uncertain, treat live `rg`/symbol discovery as authoritative and update this table when boundaries change.)*

| Module (`C`) | Direct Upstream Callers / Providers (`B → … → Root`) | Direct Downstream Dependents (`D → … → Deepest Leaf`) | Coupling Type (`Import` / `API` / `Event` / `DB` / `Shared State`) | Input/Output Contracts, Invariants & Side Effects | Validation Command (`C` + Impacted Scope) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `{Module C}` | `{Module B ← Root A}` | `{Module D → Leaf E}` | `{Import / API / DB}` | `{Input preconditions, output DTO, state mutation}` | `{Targeted test/typecheck command}` |

```mermaid
flowchart LR
    A["Root A (Entry Point)"] -->|"calls / feeds"| B["Module B (Upstream)"]
    B -->|"input contract"| C["Module C (Modified)"]
    C -->|"output / side effects"| D["Module D (Downstream)"]
    D -->|"propagates"| E["Leaf E (Deepest Boundary: UI / API / DB / Event)"]
