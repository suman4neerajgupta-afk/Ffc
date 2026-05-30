# Capability: Send Notification

-----

## id: send-notification
version: 1.0.0
owner: platform-ops
last_modified: 2026-05-27

> Sends an alert notification via Slack or PagerDuty.
> Reusable by any process that needs to notify humans of findings.

-----

## INPUTS

|Name           |Required|Example                    |Default|Description                       |
|---------------|--------|---------------------------|-------|----------------------------------|
|`channel`      |yes     |`slack`                    |—      |One of: `slack`, `pagerduty`      |
|`severity`     |yes     |`critical`                 |—      |One of: `warning`, `critical`     |
|`summary`      |yes     |`"3 services degraded..."` |—      |Plain-text summary paragraph      |
|`report_url`   |yes     |`https://soar.internal/...`|—      |Link to the full report           |
|`on_call_group`|no      |`platform-oncall`          |—      |Required if channel is `pagerduty`|

-----

## WHAT TO DO

**Tool:** `notify-mcp_send_alert`

- Send to the specified channel with severity, summary, and report link
- If channel is `pagerduty` and `on_call_group` is absent: abort with error
  “on_call_group is required for PagerDuty notifications”

-----

## OUTPUT METADATA

|Key                |Type  |Values         |Description               |
|-------------------|------|---------------|--------------------------|
|`notification_sent`|bool  |`true`, `false`|Whether delivery succeeded|
|`channel`          |string|—              |Channel that was notified |