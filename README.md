# StartTech — Full-Stack Application with CI/CD on AWS

> **AltSchool Africa Cloud Engineering — Assessment 3** · application + pipelines repo
> Infrastructure (Terraform): [StartTech-infra-Christian-1017](https://github.com/chrispok18/StartTech-infra-Christian-1017)

![Architecture](architecture.png)

## The problem
Ship a React frontend and a Go API to AWS with fully automated, repeatable deployments: static content served globally, the API behind a load balancer that can replace instances without downtime, and a pipeline that tests and scans every change.

## Stack (eu-west-1)
| Part | How it runs |
|---|---|
| Frontend | React (Create React App) → private S3 bucket → **CloudFront** with Origin Access Control |
| Backend | Go API on **EC2 Auto Scaling Group** (private subnets, port 8080) behind an **ALB** (health check `/health`) |
| Cache | **ElastiCache Redis**, reachable only from the API security group |
| Database | MongoDB Atlas (managed) |
| Logs | CloudWatch Logs group `/starttech/prod/backend` |

## CI/CD (GitHub Actions)
**Frontend** (`.github/workflows/frontend-ci-cd.yml`, on changes under `frontend/`):
`npm ci` → tests → build → sync to S3 → CloudFront invalidation.

**Backend** (`.github/workflows/backend-ci-cd.yml`, on changes under `backend/`):
`go test` → **govulncheck** security scan (report-only) → build Linux binary → upload artifact to S3 → **ASG instance refresh** (rolling deployment). New instances download the binary in `user_data` and run it as a systemd service.

## Operations
- [`RUNBOOK.md`](RUNBOOK.md) — health checks, deploys, common failures
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — traffic flow and runtime details
- `scripts/health-check.sh` · `scripts/rollback.sh` (redeploy a previous artifact / instance refresh)

## What I would improve
- OIDC instead of stored AWS keys in GitHub secrets.
- Make govulncheck blocking for fixable HIGH/CRITICAL findings.
- HTTPS on the ALB (ACM) and a custom domain in Route 53.
- CloudWatch alarms on ALB 5xx, target health and ASG capacity (logs exist; alerting does not yet).

---
**Christian Aryee** · Cloud & DevOps Engineer · [Portfolio](https://chrispok18.github.io) · [LinkedIn](https://linkedin.com/in/caryee) · [Medium](https://medium.com/@chrispok18)
