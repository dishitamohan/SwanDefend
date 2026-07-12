---
name: build_component
description: >
  End-to-end workflow for building a new SwanDefend component.
  Sequences through Architect → Builder → DevOps Master personas
  to produce a spec, implementation code, and infrastructure updates.
---

# /build_component [component_name]

This workflow is triggered when the user types `/build_component <name>`.
It orchestrates three phases using the agent personas defined in `AGENTS.md`.

---

## Phase 1 — Architect: Write the Specification

1. **Identify** the component scope from the user's request and the `[component_name]` argument.
2. **Research** existing code and specs in the repository to understand integration points.
3. **Create** the directory `/specs/<component_name>/`.
4. **Write** `Technical_Specification.md` inside that directory. The spec MUST include:
   - **Purpose**: What this component does and why it exists.
   - **Architecture**: How it fits into the broader SwanDefend system (with a Mermaid diagram).
   - **Interfaces**: API endpoints, Kafka topics consumed/produced, Neo4j queries, or UI routes.
   - **Data Models**: Pydantic models, TypeScript interfaces, or Neo4j node/relationship schemas.
   - **Error Handling**: Expected failure modes and recovery strategies.
   - **Dependencies**: External libraries, internal modules, and infrastructure services required.
   - **Testing Strategy**: What should be unit-tested vs. integration-tested.

### ⛔ STOP — Request User Approval

Present the specification to the user as an artifact with `RequestFeedback: true`.
**Do NOT proceed to Phase 2 until the user explicitly approves the spec.**

---

## Phase 2 — Builder: Generate the Code

1. **Read** the approved `Technical_Specification.md`.
2. **Implement** the component strictly according to the spec:
   - Python code goes in `/backend/` or `/mcp_server/` as appropriate.
   - TypeScript/React code goes in `/frontend/`.
   - Kafka consumer/producer scripts go in `/kafka_streams/`.
3. **Add** any new dependencies to the corresponding `requirements.txt` or `package.json`.
4. **Write** unit tests in a `tests/` subdirectory within the component folder.
5. **Validate** the code compiles/runs without errors.

---

## Phase 3 — DevOps Master: Update Infrastructure

1. **Check** if a `Dockerfile` exists for the affected service; create or update it if needed.
2. **Update** the root `docker-compose.yml` to include the new component's service definition.
3. **Ensure** networking (ports, service discovery), volumes, and environment variables are correct.
4. **Add** health checks where applicable.
5. **Document** any infrastructure changes in `/specs/<component_name>/INFRA_NOTES.md`.

---

## Completion

After all three phases, present a summary walkthrough artifact showing:
- Files created or modified.
- How to run the new component locally.
- Integration points with other SwanDefend services.
