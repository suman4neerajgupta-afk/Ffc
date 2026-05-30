# Process: [Name]

-----

## id: [unique-kebab-case-id]
version: 1.0.0
owner: [team-name]
last_modified: [YYYY-MM-DD]
changed_by: [author]
approval_channel: [slack-channel or queue-url]

> One sentence. What this process orchestrates and when it runs.

-----

## INPUTS

> What the caller must provide. Sources: scheduled trigger, manual invocation,
> or a parent process OUTPUT METADATA via CALLS.
> Not repeated inside STEPS — the agent carries them as working state.

|Name         |Required|Example|Default|Description                     |
|-------------|--------|-------|-------|--------------------------------|
|`environment`|yes     |`prod` |—      |Which environment to run against|

-----

## STEPS

> Orchestration only. Reference capabilities by their id.
> Never embed thresholds, tool names, or check logic here.
> Steps run top to bottom. Mark parallel steps explicitly.

### 1. [Phase name — e.g. Discover]

- If [input] is absent: [how to resolve it or abort condition]

### 2. [Phase name — e.g. Check] (parallel)

- Run `[capability-id]` for each item in `[input_list]`
- Run `[capability-id]` passing `[relevant inputs]`

### 3. [Phase name — e.g. Enrich]

- For every resource whose status is not HEALTHY: run `[capability-id]`

### 4. Roll up overall status

- If any result is CRITICAL → overall status is CRITICAL
- Else if any result is DEGRADED or UNREACHABLE → overall status is DEGRADED
- Else → overall status is HEALTHY

### 5. [Phase name — e.g. Report]

- Run `[capability-id]` with all findings and overall status

-----

## ON FINDING

> What to do with the results. Evaluated after step roll-up.
> Reference capabilities by id — never call tools directly from a process.

### Always

- Run `[capability-id]`

### If degraded

- Run `[capability-id]` with [params]

### If critical

- Run `[capability-id]` with [params]
- Run `[capability-id]` with [params]

### CONFIRM BEFORE

> Tool names must exactly match entries in the platform capabilities registry.
> LangGraph supervisor interrupts here and routes to approval_channel.
> Run does not continue until explicit approval is received.

- `[exact-mcp-tool-name]`

-----

## OUTPUT METADATA

> Keys this process exposes to parent processes or CALLS targets.
> Required if this process appears in another process’s CALLS table.
> Always include overall_status and report_url at minimum.

|Key             |Type  |Values                           |Description                     |
|----------------|------|---------------------------------|--------------------------------|
|`overall_status`|enum  |`HEALTHY`, `DEGRADED`, `CRITICAL`|Roll-up status across all checks|
|`report_url`    |string|URL                              |Link to the posted report       |

-----

## CALLS

> Child processes to spawn based on findings.
> Conditions reference OUTPUT METADATA keys from this process.
> Evaluated after ON FINDING. Max chain depth: 3.
> Remove this section if the process is self-contained.

|If                         |Call Process  |Pass These Inputs                              |
|---------------------------|--------------|-----------------------------------------------|
|`[output_key is not empty]`|`[process-id]`|`param=output_key`, `environment`, `report_url`|