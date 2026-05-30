# Runbook System — Master Specification

> This document is the authoritative specification for the runbook system.
> It defines the rules, constraints, and design principles that govern
> all capability and process runbooks. Read this before authoring anything.

-----

## 1. Architecture

The system has two runbook types and one platform config file.

```
spec/
  capabilities/       ← atomic checks and actions; one tool call each
  processes/          ← orchestration; references capabilities by name
  agent_config.md     ← platform rules; owned by platform team only
```

### Capability

- Does exactly one thing
- Makes exactly one MCP tool call (or two if a follow-up call is conditional on the first)
- Owns its own thresholds and domain rules
- Returns a defined set of OUTPUT METADATA keys
- Has no knowledge of the process that called it
- Reusable by any process

### Process

- Orchestrates capabilities in sequence or parallel
- Contains no thresholds, no tool names, no check logic
- References capabilities by their `id` field
- Owns: inputs, step ordering, status roll-up, findings handling, chaining
- Is the unit of work the supervisor agent executes

### Agent Config

- Governs execution limits, interrupt behaviour, environment guardrails
- Owned by the platform team
- Never referenced by capability or process authors

-----

## 2. How the LLM Uses These Files

### Supervisor LLM (one call per run)

Receives:

- Supervisor system prompt (permanent, from agent_config)
- The full process file for this run
- Current trigger inputs
- Accumulated capability outputs as the run progresses

Does:

- Reads STEPS and decides which capability to invoke next and on which resource
- After each capability completes, absorbs OUTPUT METADATA into run state
- After all steps, evaluates ON FINDING and CALLS conditions

### Capability Worker LLM (one call per resource per capability)

Receives:

- The capability file only
- Inputs for this one resource

Does:

- Calls the MCP tool
- Applies threshold rules to the raw output
- Returns OUTPUT METADATA keys only

The process file is never loaded into a capability worker context.
A capability file is never loaded into the supervisor context.
This keeps both contexts small and focused.

-----

## 3. Universal Rules

These apply to every runbook regardless of type:

**Authoring rules:**

- Every runbook has a metadata header with id, version, owner, last_modified
- IDs are lowercase kebab-case and globally unique across both capabilities and processes
- Versions follow semver: patch for threshold changes, minor for new fields, major for structural changes
- OUTPUT METADATA keys are always snake_case
- Status values are always uppercase: HEALTHY, DEGRADED, CRITICAL, UNREACHABLE

**Agent rules (enforced by supervisor system prompt):**

- CONFIRM BEFORE tools are never invoked without human approval via approval_channel
- OUTPUT METADATA is always fully extracted before moving to the next step
- UNREACHABLE status after one retry never blocks the full run — mark and continue
- Status roll-up priority: CRITICAL > DEGRADED > UNREACHABLE > HEALTHY
- CALLS conditions are evaluated only after all steps and ON FINDING are complete

**Platform rules (enforced by agent_config):**

- Execution time limit per run: 300 seconds
- Max LangGraph cycles: 10
- Max CALLS chain depth: 3
- Tool call retry limit: 1