# Capability: [Name]

-----

## id: [unique-kebab-case-id]
version: 1.0.0
owner: [team-name]
last_modified: [YYYY-MM-DD]

> One sentence. What this capability checks or does.
> State what makes it reusable — what other processes would call it.

-----

## INPUTS

> Declare every input this capability needs.
> Inputs come from the invoking process — never hardcode environment-specific values here.
> Optional inputs must have a sensible default.

|Name         |Required|Example|Default|Description       |
|-------------|--------|-------|-------|------------------|
|`environment`|yes     |`prod` |—      |Target environment|

-----

## WHAT TO CHECK

> The tool to call and the rules to apply to its output.
> Wrap all thresholds and conditions in [brackets] — signals to the agent
> these are precise values, not approximations.
> For context-dependent severity, write the rule inline as a single sentence.

**Tool:** `[mcp-tool-name]`

- Check: [what to look at in plain English]
- Flag if: `[metric > threshold]`
- Flag if: `[condition]` — but first check `[context_condition]`; if true, downgrade to DEGRADED

-----

## OUTPUT METADATA

> Every key this capability returns. The invoking process reads these keys by name.
> Always include a status key. Never return raw tool output — apply rules first.

|Key     |Type|Values                                          |Description                         |
|--------|----|------------------------------------------------|------------------------------------|
|`status`|enum|`HEALTHY`, `DEGRADED`, `CRITICAL`, `UNREACHABLE`|Evaluated status after rules applied|