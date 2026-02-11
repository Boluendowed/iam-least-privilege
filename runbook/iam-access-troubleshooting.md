# Runbook: IAM Access Troubleshooting (Cloud Support)

## Symptom
A support engineer receives **AccessDenied** in the AWS Console.

## Triage steps (in order)
1. Confirm which **role** the user is assuming
2. Identify the exact API call in the error (e.g., logs:StartQuery, ec2:RebootInstances)
3. Check attached IAM policies for that action
4. Add the **minimum required permission** — not broad admin access
5. Re-test in the console

## Common fixes validated in this lab

### Case 1 — CloudWatch Logs Insights failed
**Error:** `logs:StartQuery not authorized`  
**Fix:** Add:
- logs:StartQuery  
- logs:StopQuery  
- logs:GetQueryResults  

### Case 2 — Cannot restart EC2 instance
**Error:** AccessDenied on reboot/start/stop  
**Fix:** Attach a separate Support-Operator policy allowing:
- ec2:StartInstances  
- ec2:StopInstances  
- ec2:RebootInstances
Note: TerminateInstances is intentionally NOT granted to Support-Operator to prevent
accidental deletion of production resources.

