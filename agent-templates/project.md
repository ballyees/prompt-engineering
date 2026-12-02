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
```

### 3.2 Architectural Boundaries, DAG Rules & Contract-Gated Traversal Protocol
* **Allowed / Forbidden Dependencies (DAG Constraints):** Document non-negotiable layer rules (e.g., `core/domain` must never import `ui/infra`; circular dependencies are prohibited).
* **Contract-Gated Bidirectional Checklist (Single Source of Truth — Mandatory Before & During Fixes):**
  1. **Static + Live Lookup:** Combine Section 3.1 with live reference search (`rg`, symbol references, or import/call-graph) on modified exports, inputs, outputs, schemas, routes, or events.
  2. **Directional Stopping Rules (Firewalls):**
     * *Upstream (`C → B → A`):* Recurse only if inputs, preconditions, validation, auth, or error semantics change (or tracing root cause); stop at the first caller/adapter whose own input contract is unchanged.
     * *Downstream (`C → D → … → Leaf`):* Recurse only if outputs, return semantics, DB/state mutations, events, or performance change; stop at the first boundary whose external contract is unaffected.
     * *Pure Internal Fix:* Stop after 1-hop verification when no contract or side effect changes.
  3. **Cycle & Hub-Node Guardrails:** Track a `visited` set (flag cycles in Section 15). For high fan-in/fan-out hubs (>10 callers/consumers), verify via typecheck/`rg` signature check/tests rather than reading every file into context. Update Section 3.1 and `Last Verified` whenever architectural module relationships change.

## 4. Key Data Models & Schema Mappings
* Database tables, relations, indexes, entity lifecycles, and ORM schema mappings (e.g., Prisma, Drizzle).

## 5. System Features, Core Mechanics & Performance Budgets
* Critical business workflows, background jobs, bounded caching strategies, state machines, Memory Ceilings, and hot-path latency budgets.

## 6. Authentication, Authorization, Security & Vulnerability Posture
* Auth providers, JWT/session lifecycles, RBAC/ABAC matrices, input validation boundaries, OWASP/CWE mitigations, CVE audit policies, and secrets management.

## 7. REST API Endpoints Reference
* Route paths, HTTP methods, request payload schemas, rate limits, auth requirements, and status responses.

## 8. WebSocket & Asynchronous Event Protocol Spec
* Real-time events, subscription channels, event schemas, backpressure/payload limits, message brokers, and reconnection rules.

## 9. Third-Party Integrations & External Services
* External APIs, payment gateways, webhooks, signature verification, notification services, and external dependencies.

## 10. Restricted & Auto-Generated Files (Do Not Edit)
* Code artifacts that must not be modified directly (e.g., generated types, migrations, build outputs).

## 11. Architectural Invariants & ADRs (Key Decisions)
* Critical decisions made, non-negotiable boundaries, formal invariants, and links to deep-dive files in `memory/research/{topic}.md` and `memory/rca/{topic}.md` (across root and sub-projects).

## 12. Observability, Benchmark, Validation & Security Testing Strategy
* **Observability:** Logging, metrics, tracing, security audit trails, and runtime state inspection mechanisms.
* **Benchmark (Normal & Adversarial):** Baseline vs. target SLAs covering `p50`/`p95`/`p99`/`p99.9` tail latency, Memory Ceilings, anomaly injection, boundary edge cases, and worst-case/DoS pathological inputs.
* **Validation, Security & Formal Verification:** Unit, property-based, integration, E2E, and security/CVE audit commands, Abstraction/Hypothesis/Lean Proof artifacts, test database isolation, and mock fixture setup.

## 13. Running Local Infrastructure
* Port mappings, database containers, environment variable setup, and seeding commands.

## 14. Containerized & Production Cloud Deployments
* Dockerfile specifications (non-root, minimal base images), Cloud Run / Kubernetes manifests, resource limits, environment flags, and CI/CD pipelines.

## 15. Known Technical Debt, Maintenance Risks & Fragile Areas
* Known bottlenecks, tail-latency risks, deprecated dependencies, security/CVE watch items, legacy code sections, concurrency hazards, and links to historical root-cause analyses in `memory/rca/{topic}.md` and `{subproject}/memory/rca/{topic}.md`.
