# Incident: Support Could Not Use CloudWatch Logs Insights

## Impact
Support user could not run Logs Insights queries.

## Root Cause
Support-View role was missing:
- logs:StartQuery
- logs:StopQuery
- logs:GetQueryResults

## Fix
Updated Support-View policy to include the above actions.

## Lesson Learned
Least-privilege should be **incremental and evidence-based**, not overly permissive.
