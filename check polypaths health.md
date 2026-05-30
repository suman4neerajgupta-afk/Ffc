# Capability: Check Polypaths Gateway Health

-----

## id: check-polypaths-health
version: 1.0.0
owner: platform-ops
last_modified: 2026-05-27

> Checks route health, circuit breaker states, dropped requests, and
> p99 latency for a Polypaths gateway cluster.
> Reusable by any process that needs gateway health status.

-----

## INPUTS

|Name                   |Required|Example                                            |Default|Description                                                          |
|-----------------------|--------|---------------------------------------------------|-------|---------------------------------------------------------------------|
|`polypaths_cluster`    |yes     |`gateway-prod-us-east`                             |—      |Cluster to inspect                                                   |
|`environment`          |yes     |`prod`                                             |—      |Target environment                                                   |
|`microservice_findings`|no      |`[{service: "fraud-service", status: "UNHEALTHY"}]`|—      |If provided, used to identify probable cause of open circuit breakers|

-----

## WHAT TO CHECK

**Tools:** `polypaths-mcp_get_health`, `polypaths-mcp_get_route_detail`

- Check: active route table, circuit breaker states, dropped request percentage, p99 latency
- Flag if: any route shows `[route_status == FAILED]` — fetch detail for each failed
  route to identify the upstream service
- Flag if: any circuit breaker shows `[circuit_breaker_state == OPEN]` — cross-reference
  upstream service against `microservice_findings`; if that service is also flagged,
  bind it as `probable_cause`
- Flag if: `[dropped_requests > 0.1%]`

-----

## OUTPUT METADATA

|Key                    |Type          |Values                           |Description                                      |
|-----------------------|--------------|---------------------------------|-------------------------------------------------|
|`status`               |enum          |`HEALTHY`, `DEGRADED`, `CRITICAL`|Evaluated gateway status                         |
|`failed_routes`        |list          |route IDs                        |Routes with FAILED status; empty if none         |
|`open_circuit_breakers`|list          |route IDs                        |Circuit breakers currently open; empty if none   |
|`probable_cause`       |string or null|service name                     |Likely root cause if identifiable; null otherwise|
|`dropped_requests_pct` |float         |—                                |Current dropped request percentage               |
|`p99_latency_ms`       |float         |—                                |Current p99 latency in milliseconds              |