# Capability: Get Active Alerts

-----

## id: get-active-alerts
version: 1.0.0
owner: platform-ops
last_modified: 2026-05-27

> Pulls all firing monitoring alerts for a single resource.
> Call for any resource whose status is not HEALTHY.
> Reusable by any process that needs alert context for its report.

-----

## INPUTS

|Name              |Required|Example       |Default|Description                                |
|------------------|--------|--------------|-------|-------------------------------------------|
|`resource_id`     |yes     |`payments-api`|—      |Service name, DB instance ID, or cluster ID|
|`lookback_minutes`|no      |`60`          |`60`   |How far back to look                       |

-----

## WHAT TO CHECK

**Tool:** `monitoring-mcp_get_active_alerts`

- Retrieve all alerts with `[alert_status == FIRING]` for the given resource
- Include alert ID, severity, message, and time fired

-----

## OUTPUT METADATA

|Key            |Type  |Values                             |Description                  |
|---------------|------|-----------------------------------|-----------------------------|
|`resource_id`  |string|—                                  |Resource queried             |
|`firing_alerts`|list  |`{id, severity, message, fired_at}`|All currently firing alerts  |
|`alert_count`  |int   |—                                  |Total number of firing alerts|