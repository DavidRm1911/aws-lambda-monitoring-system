# AWS Multi-Phase Monitoring & Governance System

![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat&logo=awslambda&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F00?style=flat&logo=amazonaws&logoColor=white)
![SNS](https://img.shields.io/badge/SNS-FF9900?style=flat&logo=amazonaws&logoColor=white)
![SES](https://img.shields.io/badge/SES-DD344C?style=flat&logo=amazonaws&logoColor=white)

## Overview

A 6-phase serverless monitoring and governance platform built with AWS Lambda. Each phase validates a different aspect of AWS infrastructure: service quotas, resource health, CloudWatch coverage, security configuration, communication channels, and backup compliance.

Designed for operations teams managing production AWS environments that need automated daily governance checks with email reporting.

---

## Architecture

```
EventBridge (Daily Schedule)
        |
   +----+----+----+----+----+----+
   |    |    |    |    |    |    |
  P1   P2   P3   P4   P5   P6  Consolidation
   |    |    |    |    |    |    |
   +----+----+----+----+----+----+
                  |
            Email Report
           (SES / SNS)
```

---

## Phases

| Phase | Name | What It Checks |
|---|---|---|
| 1 | **Quotas** | Service quota utilization, warns before limits are reached |
| 2 | **Health** | EC2, RDS, ElastiCache instance health status |
| 3 | **CloudWatch** | Alarm coverage, missing metrics, misconfigured alarms |
| 4 | **Security** | Security configurations, compliance posture |
| 5 | **Communications** | SNS topics, notification channels, alert routing |
| 6 | **Backup** | Backup policies, retention compliance, recovery readiness |

The **consolidation** Lambda aggregates findings from all phases into a unified report and delivers it via email.

---

## Project Structure

```
phase1_quotas/          # Service quota monitoring
phase2_health/          # Resource health checks
phase3_cloudwatch/      # CloudWatch alarm validation
phase4_security/        # Security configuration checks
phase5_communications/  # Notification channel verification
phase6_backup/          # Backup compliance checks
consolidation/          # Result aggregation and reporting
  handler.py
shared/                 # Common utilities
  aws_clients.py        # Boto3 client factory
  models.py             # Data models
  utils.py              # Helper functions
email_sender/           # Email delivery service
terraform/              # Infrastructure as Code
  main.tf
  variables.tf
  outputs.tf
dist/                   # Packaged Lambda ZIPs (deployment artifacts)
package_lambdas.sh      # Build script for Lambda packages
```

---

## Deployment

### 1. Package Lambda functions

```bash
./package_lambdas.sh
```

### 2. Deploy with Terraform

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

---

## Tech Stack

- **Runtime:** Python 3.11+
- **Compute:** AWS Lambda (one function per phase)
- **Infrastructure:** Terraform
- **Scheduling:** Amazon EventBridge
- **Monitoring:** Amazon CloudWatch
- **Notifications:** Amazon SES + SNS
- **Packaging:** Bash script (`package_lambdas.sh`)

---

## How It Works

1. **EventBridge** triggers all phase Lambdas on a daily schedule
2. Each **phase Lambda** runs its validation checks against AWS resources
3. Findings are collected and passed to the **consolidation** Lambda
4. The **email sender** formats and delivers a governance report via SES
5. Critical findings trigger immediate SNS alerts

---

## Cost Estimate

< $3/month with daily execution (Lambda free tier + SES $0.10/1000 emails + EventBridge free tier).
