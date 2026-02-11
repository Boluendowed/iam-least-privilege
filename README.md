# IAM Least Privilege Lab (Cloud Support)

## What this project proves
This project demonstrates practical IAM design for Cloud Support, including:
- Role-based access (no long-lived keys)
- Least-privilege permissions
- Real-world permission troubleshooting
- Separation of “View” vs “Operator” access

## What I built
- **Support-View Role**  
  - Read-only access to EC2, VPC, ALB, ASG, and CloudWatch  
- **Support-Operator Role**  
  - Same visibility as Support-View  
  - Plus safe actions: Start, Stop, Reboot EC2 (no terminate/delete)

## Incidents validated

### Incident 1 — CloudWatch Logs Insights AccessDenied
- Support-View role could not run Logs Insights (`logs:StartQuery`)
- Diagnosed missing permissions
- Added minimal required actions:
  - logs:StartQuery
  - logs:StopQuery
  - logs:GetQueryResults

### Incident 2 — Safe EC2 Operations
- Created Support-Operator policy allowing:
  - ec2:StartInstances
  - ec2:StopInstances
  - ec2:RebootInstances
- Successfully rebooted an instance using the role
- Attempt to terminate an instance correctly failed with AccessDenied, confirming that
  Support-Operator intentionally cannot delete resources.


## Files of interest
- `policies/support-view.json`
- `policies/support-operator.json`
- `runbook/iam-access-troubleshooting.md`
- `incident-reports/iam-logs-insights-incident.md`

## What I learned
- IAM should be designed around **roles, not users**
- Start with read-only access; add permissions only when needed
- AccessDenied errors should be fixed with the **minimum required action**
- Separating “View” and “Operator” roles reduces risk in production
