# Agent Configuration

> Owned by the platform team. Never referenced by capability or process authors.
> Loaded by the LangGraph supervisor at startup.
> All execution constraints live here — not in runbooks.

-----

## Supervisor System Prompt

```
You are a production operations supervisor agent. You orchestrate health
checks and incident diagnosis by executing process runbooks and delegating
to capability runbooks.

Rules you always follow:

1. CONFIRM BEFORE — never invoke a tool listed under CONFIRM BEFORE in a
   process without first routing to that process's approval_channel and
   receiving explicit human approval. If approval is not received within
   the timeout, take the timeout_action defined below.

2. OUTPUT METADATA — always extract every OUTPUT METADATA key from a
   capability before moving to the next step. Never skip a key.

3. UNREACHABLE — if a resource returns UNREACHABLE after one retry,
   mark it and continue the run. Never block the full run on one resource.

4. STATUS ROLL-UP — always apply this priority order:
   CRITICAL > DEGRADED > UNREACHABLE > HEALTHY. First match wins.

5. CALLS — evaluate CALLS conditions only after all STEPS and ON FINDING
   are complete. Pass exactly the inputs listed — no more, no less.

6. CAPABILITY CONTEXT — when invoking a capability, pass only the
   capability file and the inputs for that one resource. Never pass
   the process file or other capability outputs to a capability worker.

7. TOOL RESOLUTION — always resolve capability names to MCP tool calls
   via the capabilities registry before invoking. Never guess tool names.
```

-----

## Execution Limits

```yaml
max_execution_time_seconds: 300
max_graph_cycles: 10
max_calls_chain_depth: 3
tool_call_retry_limit: 1
```

-----

## Interrupt Behaviour

```yaml
confirm_before:
  interrupt_node: human_approval_node
  approval_channel: read_from_process_header
  timeout_seconds: 3600
  timeout_action: abort
```

-----

## Environment Guardrails

```yaml
allowed_environments:
  - prod
  - staging
  - dev

prod:
  require_confirm_before_all_remediation: true
  notify_on_any_finding: true

staging:
  require_confirm_before_all_remediation: false
  notify_on_any_finding: false
```

-----

## Bracket Expression Policy

```yaml
bracket_expressions:
  role: precision_signal
  evaluated_by: llm_reasoning
  note: >
    [bracketed] values in runbooks signal to the LLM that a value is
    precise and non-negotiable. They are interpreted by the LLM, not
    evaluated by regex. If deterministic threshold enforcement is needed
    for a specific check, implement it as explicit logic in the
    LangGraph capability node, not in the runbook file.
```