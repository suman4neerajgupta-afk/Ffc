# Capability: Check Microservice Health

-----

## id: check-microservice-health
version: 1.0.0
owner: platform-ops
last_modified: 2026-05-27

> Checks runtime health of a single microservice instance.
> Reusable by any process that needs service health status.

-----

## INPUTS

|Name          |Required|Example       |Default|Description             |
|--------------|--------|--------------|-------|------------------------|
|`service_name`|yes     |`payments-api`|—      |Name of the microservice|
|`environment` |yes     |`prod`        |—      |Target environment      |

-----

## WHAT TO CHECK

**Tool:** `infra-mcp_get_service_health`

- Check: runtime status, error rate, uptime, and per-pod health
- Flag if: `[error_rate > 1%]`
- Flag if: `[status == UNREACHABLE]` after exactly one retry
- Flag if: any pod shows `[pod_status != HEALTHY]`

-----

## OUTPUT METADATA

|Key             |Type  |Values                                          |Description                                    |
|----------------|------|------------------------------------------------|-----------------------------------------------|
|`service_name`  |string|—                                               |Name of the service checked                    |
|`status`        |enum  |`HEALTHY`, `DEGRADED`, `CRITICAL`, `UNREACHABLE`|Evaluated status                               |
|`error_rate`    |float |—                                               |Current error rate percentage                  |
|`uptime_pct`    |float |—                                               |Uptime percentage                              |
|`unhealthy_pods`|list  |pod IDs                                         |Pods not in HEALTHY state; empty if all healthy|