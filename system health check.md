# Process: System Health Check

-----

## id: platform-system-health-check
version: 1.0.0
owner: platform-ops
last_modified: 2026-05-27
changed_by: platform-ops
approval_channel: “#platform-approvals”

> Orchestrates a full system health check across microservices, databases,
> and the Polypaths gateway. Delegates all check logic to capabilities.

-----

## INPUTS

|Name               |Required|Example                              |Default               |Description                        |
|-------------------|--------|-------------------------------------|----------------------|-----------------------------------|
|`environment`      |yes     |`prod`                               |—                     |Which environment to check         |
|`polypaths_cluster`|yes     |`gateway-prod-us-east`               |—                     |Polypaths cluster to check         |
|`service_list`     |no      |`["payments-api", "user-service"]`   |discover automatically|Services to check                  |
|`db_instance_list` |no      |`["postgres-primary", "redis-cache"]`|discover automatically|DBs to check                       |
|`on_call_group`    |no      |`platform-oncall`                    |—                     |PagerDuty group to page if critical|

-----

## STEPS

### 1. Discover

- If `service_list` is absent: discover all services for `environment`
- If `db_instance_list` is absent: discover all DB instances for `environment`
- If either returns empty: abort — set overall_status=CRITICAL,
  reason=“Resource discovery failed for environment `{environment}`”

### 2. Check all components (parallel)

- Run `check-microservice-health` for each service in `service_list`
- Run `check-database-health` for each DB in `db_instance_list`
- Run `check-polypaths-health` for `polypaths_cluster`,
  passing microservice findings as `microservice_findings`

### 3. Enrich flagged resources

- For every resource whose status is not HEALTHY:
  run `get-active-alerts` and attach results to that resource’s findings

### 4. Roll up overall status

- If any result is CRITICAL → overall_status = CRITICAL
- Else if any result is DEGRADED or UNREACHABLE → overall_status = DEGRADED
- Else → overall_status = HEALTHY

### 5. Report

- Run `post-report` with all findings and overall_status

-----

## ON FINDING

### Always

- Run `post-report`

### If degraded

- Run `send-notification` with channel=`slack`, severity=`warning`,
  summary=one paragraph summary of findings, report_url from post-report output

### If critical

- Run `send-notification` with channel=`slack`, severity=`critical`,
  summary=one paragraph summary of findings, report_url from post-report output
- Run `send-notification` with channel=`pagerduty`, severity=`critical`,
  on_call_group=`on_call_group`, report_url from post-report output

### CONFIRM BEFORE

> LangGraph supervisor interrupts and routes approval request to `approval_channel`.
> Run does not continue until explicit approval is received.

- `restart_k8s_pod`
- `rollback_deployment`

-----

## OUTPUT METADATA

|Key                    |Type          |Values                           |Description                                |
|-----------------------|--------------|---------------------------------|-------------------------------------------|
|`overall_status`       |enum          |`HEALTHY`, `DEGRADED`, `CRITICAL`|Roll-up status across all checks           |
|`unhealthy_services`   |list          |service names                    |Services whose status is not HEALTHY       |
|`critical_databases`   |list          |db instance IDs                  |DBs that hit a CRITICAL threshold          |
|`open_circuit_breakers`|list          |route IDs                        |Polypaths routes with open circuit breakers|
|`probable_cause`       |string or null|service name                     |Likely root cause of gateway issues        |
|`report_url`           |string        |URL                              |Link to the posted report                  |

-----

## CALLS

|If                                    |Call Process             |Pass These Inputs                                                                   |
|--------------------------------------|-------------------------|------------------------------------------------------------------------------------|
|`[unhealthy_services is not empty]`   |`service-deep-dive`      |`service_name=unhealthy_services`, `environment`, `report_url`                      |
|`[critical_databases is not empty]`   |`db-incident`            |`db_instance_id=critical_databases`, `environment`, `report_url`                    |
|`[open_circuit_breakers is not empty]`|`polypaths-investigation`|`failed_routes=open_circuit_breakers`, `probable_cause`, `environment`, `report_url`|