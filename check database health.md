# Capability: Check Database Health

-----

## id: check-database-health
version: 1.0.0
owner: platform-ops
last_modified: 2026-05-27

> Checks connectivity, replication, pool usage, disk, and backup state
> for a single database instance.
> Reusable by any process that needs database health status.

-----

## INPUTS

|Name            |Required|Example           |Default|Description                                  |
|----------------|--------|------------------|-------|---------------------------------------------|
|`db_instance_id`|yes     |`postgres-primary`|—      |Database instance identifier                 |
|`db_type`       |yes     |`postgres`        |—      |One of: `postgres`, `mysql`, `redis`, `mongo`|
|`environment`   |yes     |`prod`            |—      |Target environment                           |

-----

## WHAT TO CHECK

**Tool:** `db-mcp_get_db_health`

- Check: connectivity, replication lag, connection pool utilisation, disk usage, last backup time
- Flag if: `[replication_lag > 30s]` — but first check whether a deployment occurred
  in the last hour via `deploy-mcp_get_recent_deployments`; if yes, downgrade to DEGRADED
- Flag if: `[connection_pool_utilization > 85%]`
- Flag if: `[disk_usage > 90%]` — mark CRITICAL regardless of all other indicators
- Flag if: `[last_backup_age > 24h]`

-----

## OUTPUT METADATA

|Key                      |Type  |Values                           |Description                        |
|-------------------------|------|---------------------------------|-----------------------------------|
|`db_instance_id`         |string|—                                |Instance checked                   |
|`status`                 |enum  |`HEALTHY`, `DEGRADED`, `CRITICAL`|Evaluated status                   |
|`replication_lag_seconds`|float |—                                |Current replication lag            |
|`disk_usage_pct`         |float |—                                |Current disk usage percentage      |
|`connection_pool_pct`    |float |—                                |Current pool utilisation percentage|
|`last_backup_age_hours`  |float |—                                |Hours since last successful backup |