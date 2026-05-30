# Capability: Post Report

-----

## id: post-report
version: 1.0.0
owner: platform-ops
last_modified: 2026-05-27

> Generates a structured diagnostic report from all findings
> and posts it to the case management system.
> Reusable by any process that produces a diagnostic report.

-----

## INPUTS

|Name            |Required|Example                                           |Default    |Description                          |
|----------------|--------|--------------------------------------------------|-----------|-------------------------------------|
|`overall_status`|yes     |`DEGRADED`                                        |—          |Roll-up status to stamp on the report|
|`environment`   |yes     |`prod`                                            |—          |Environment the report covers        |
|`findings`      |yes     |`{services:[...], databases:[...], gateway:{...}}`|—          |All collected health data            |
|`triggered_by`  |no      |`scheduled`                                       |`scheduled`|What initiated this run              |

-----

## WHAT TO DO

**Tool:** `soar-mcp_post_report`

- Render a report containing:
  - Overall status and one summary paragraph
  - A table per component with all collected metrics
  - All flagged issues with detail and probable causes where identified
  - All firing alerts per flagged resource
  - A prioritised list of recommended next actions
- Post the rendered report to the case management system

-----

## OUTPUT METADATA

|Key         |Type  |Values|Description                          |
|------------|------|------|-------------------------------------|
|`report_id` |string|—     |ID of the posted report              |
|`report_url`|string|URL   |Link to the report in case management|