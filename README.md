# Secure File Sharing System on AWS with Monitoring and Access Control

A fully monitored, role-based, encrypted file-sharing platform built on AWS — designed and deployed manually via the AWS Management Console to demonstrate hands-on cloud security and observability skills.

## Problem Statement

A media company needs a secure and monitored file-sharing system for internal teams. The system must store files securely, control access based on roles, and monitor usage across the infrastructure.

## Architecture Overview

                           ┌───────────────────────────┐
                           │        End Users          │
                           └─────────────┬─────────────┘
                                         │ HTTPS
                                         ▼
                           ┌───────────────────────────┐
                           │     Internet Gateway      │
                           └─────────────┬─────────────┘
                                         │
        ┌─────────────────────────────────────────────────────────────────────┐
        │                         AWS VPC (10.0.0.0/16)                       │
        │                                                                     │
        │ ┌──────────────────────┐           ┌──────────────────────┐         │
        │ │ Public Subnet (AZ1)  │           │ Public Subnet (AZ2)  │         │
        │ │                      │           │                      │         │
        │ │ Bastion Host (EC2)   │           │ NAT Gateway          │         │
        │ │ + SSM Agent          │           │                      │         │
        │ └──────────┬───────────┘           └──────────┬───────────┘         │
        │            │                                  │                     │
        │            │ Session Manager                  │ Internet Access     │
        │            ▼                                  │                     │
        │ ┌──────────────────────┐           ┌──────────────────────┐         │
        │ │ Private Subnet (AZ1) │           │ Private Subnet (AZ2) │         │
        │ │                      │           │                      │         │
        │ │ EC2 Processing-1     │           │ EC2 Processing-2     │         │
        │ │ CloudWatch Agent     │           │ CloudWatch Agent     │         │
        │ └──────────┬───────────┘           └──────────┬───────────┘         │
        └────────────┼──────────────────────────────────┼─────────────────────┘
                     │                                  │
                     └───────────────┬──────────────────┘
                                     │
                                     ▼
                     ┌────────────────────────────────┐
                     │ S3 Bucket (SSE-KMS Encrypted)  │
                     │ Versioning                     │
                     │ Lifecycle Policy               │
                     │ Block Public Access            │
                     └────────────────────────────────┘


            ───────────────────── Security & Monitoring ─────────────────────

                 IAM Roles
                     │
                     ▼
          Upload │ Read │ Admin

                     │

      CloudTrail ─────────► CloudWatch Logs ─────────► Metric Filters
             │                     │                          │
             │                     ▼                          ▼
             │             CloudWatch Dashboard         CloudWatch Alarms
             │                                                │
             ▼                                                ▼
     Encrypted Trail Bucket -----------------------------> SNS Email Alerts

                     ▲
                     │
                Customer Managed
                     KMS Key

## What Was Built

### 1. Custom VPC
- Multi-AZ design: 2 public + 2 private subnets across `ap-south-1a` / `ap-south-1b`
- NAT Gateway in the public subnet for outbound internet access from private subnets
- Route tables wired so private subnets never have a direct path to/from the internet

### 2. Secure S3 Storage
- Bucket `secure-fs-files-<account-id>` — SSE-KMS encryption using a customer-managed key
- Versioning enabled
- Lifecycle policy: Standard-IA after 30 days → Glacier after 90 days → expire after 730 days
- All public access blocked at the bucket level
- Bucket policy enforcing `aws:SecureTransport` (deny non-HTTPS access)
- Separate encrypted bucket for CloudTrail logs

### 3. IAM Role-Based Access Control (Least Privilege)
Three purpose-built roles, each scoped to only what it needs:

| Role | Purpose | Key permissions |
|---|---|---|
| `secure-fs-UploadOnly` | Upload-only team access | `s3:PutObject` (scoped to `/uploads/*`), KMS encrypt |
| `secure-fs-ReadOnly` | Read-only team access | `s3:GetObject`, `s3:ListBucket`, KMS decrypt |
| `secure-fs-Admin` | Administrative access | Full S3/KMS on scoped resources, EC2 management |

All three roles also carry `AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy` so instances can be managed and monitored without opening SSH to the world.

### 4. EC2 Instances (Private Subnets)
- `secure-fs-processing-1` / `secure-fs-processing-2` — file-processing instances, no public IP
- `secure-fs-bastion` — jump host in the public subnet, used only for controlled entry
- **No SSH keys exposed to the internet** — all shell access goes through **AWS Systems Manager Session Manager**, which requires no open inbound ports and logs every session centrally
- IMDSv2 required on all instances
- EBS root volumes encrypted
- Detailed CloudWatch monitoring enabled

### 5. Monitoring with CloudWatch
- **CloudWatch Agent** deployed on all three instances (bastion + both processing nodes), shipping `/var/log/secure` into a single encrypted log group (`/secure-fs/var-log-secure`), each instance identifiable by its own log stream
- **Metric filter** (`FailedLoginFilter`) scans incoming logs for failed SSH/auth attempts and turns them into a custom metric (`secure-fs/FailedLoginCount`)
- **6 CloudWatch Alarms**:
  - CPU utilization > 80% (both processing instances)
  - Disk usage > 85% (both processing instances)
  - Failed login count > 5 in 5 minutes
  - Bastion `StatusCheckFailed`
- **CloudWatch Dashboard** (`secure-fs-dashboard`) visualizing CPU, disk usage, and failed login trends in one place

### 6. CloudTrail Auditing
- Multi-region trail (`secure-fs-trail`) capturing all Management events (Read + Write) across IAM, EC2, and S3
- **S3 Data events** scoped specifically to the files bucket (tracks every `PutObject`/`GetObject` call, not just bucket-level API activity)
- Trail logs delivered to an encrypted, dedicated S3 bucket with log file validation enabled (tamper-evidence)
- Trail logs also streamed into CloudWatch Logs (`/secure-fs/cloudtrail`) for fast searching
- Verified end-to-end: a test file upload was traced through CloudTrail → CloudWatch Logs, confirming the encryption key, event type, and identity were all captured correctly

### 7. SNS Notifications
- `secure-fs-alarms` SNS topic, encrypted, with an email subscription
- Wired into all 6 CloudWatch alarms — any threshold breach triggers an immediate email notification

## Security Design Highlights

- **No direct SSH from the internet** to any instance — bastion and processing nodes are reached exclusively via SSM Session Manager
- **Least-privilege IAM** — no wildcard resource permissions on the Upload/Read roles; access is scoped down to specific S3 paths and specific KMS actions
- **Defense in depth on encryption** — every data-at-rest component (S3, CloudWatch Logs, CloudTrail logs, EBS volumes) is encrypted, most via a single customer-managed KMS key with an explicit, auditable key policy
- **Full audit trail** — every API call across S3, IAM, and EC2 is recorded and retained, with S3 object-level operations tracked separately as data events
- **Private-by-default networking** — file processing instances have no public IP; only the bastion is internet-reachable, and only for controlled administrative access

## Lessons Learned / Notable Troubleshooting

- **KMS key policies must explicitly trust each AWS service that touches the key.** CloudWatch Logs and CloudTrail each required their own service-principal statement (`logs.<region>.amazonaws.com`, `cloudtrail.amazonaws.com`) added to the KMS key policy before encryption would work — this isn't automatic just because a role has `kms:*` permissions.
- **KMS key ARNs cannot be added to a CloudWatch Log Group after creation** — if encryption fails on first attempt due to a missing key policy statement, the log group must be deleted and recreated once the policy is fixed.
- **Amazon Linux 2023 does not create `/var/log/secure` by default** — it relies on `journald` only. Installing and enabling `rsyslog` was required to restore the traditional flat-file logging path that the CloudWatch Agent expects.
- **CloudTrail's "Event History" console view only ever shows Management events** — Data events (like S3 `PutObject`) never appear there regardless of filtering, and must instead be verified via the CloudWatch Logs group or the raw S3 log bucket.
- **A freshly attached IAM role doesn't always take effect immediately for SSM** — the SSM Agent can get stuck in a credential-retry backoff from before the role was attached; a reboot forces it to pick up the new permissions right away.

## Cleanup

Resources were torn down in reverse dependency order to avoid orphaned charges:
SNS topic → CloudTrail trail → CloudWatch alarms/dashboard/log groups → EC2 instances → IAM roles/policies → S3 buckets (all versions purged first) → NAT Gateway + Elastic IP → VPC.

## Tools Used

AWS Management Console only — VPC, EC2, S3, IAM, KMS, CloudWatch, CloudTrail, SNS, Systems Manager (Session Manager).

---

*This project was built as a hands-on case study to practice secure architecture design, least-privilege IAM, encryption key management, and observability on AWS.*
