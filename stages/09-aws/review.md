# AWS Stage — Review

Reviewed 26 Dec 2026 against `solutions/AWS_Labs_Solution.docx`.

**Verdict: stage passed.** 13 of 15 tasks fully proven. Two small fixes are open (below).

## Open fixes
- [ ] **Security (urgent):** the Task 1 terminal screenshot showed dev-user's access key and secret. It's covered in the uploaded copy, but the key itself must be **deactivated and deleted** in IAM (dev-user → Security credentials).
- [ ] **Task 7:** the alarm has no notification action and was in *Insufficient data*. Add an SNS topic with your email as the alarm action, point the alarm at a running instance, and add a CPUUtilization graph to the dashboard.

## Task by task
| Task | Result | Notes |
|---|---|---|
| 1 IAM | ✅ | Budget alert ✓. MFA was shown on the AWS Builder ID sign-in (no root sign-in on this account type). CLI region was set to eu-central-1 while labs ran in eu-north-1. |
| 2 EC2 | ✅ | SSH tightened from anywhere to My IP ✓ |
| 3 VPC | ✅ | 4 subnets across eu-north-1a/1c, IGW, public route table ✓ |
| 4 S3 | ✅ | Proved the 403 before the policy, then public read ✓. Page shows "Iâ€™m": add `<meta charset="utf-8">` (same bug as the Docker lab). |
| 5 ALB + ASG | ✅ | 2 healthy targets. Debugged wrong ALB security group via CloudTrail. |
| 6 RDS | ✅ | Recreated in the custom VPC; rds-sg allows 3306 only from ec2-sg; connected over TLS ✓ |
| 7 CloudWatch | ⚠️ | Dashboard + alarm exist; see open fix. Logs and custom metrics skipped by choice. |
| A HA web server | ✅ | Terminated an instance and showed the ASG replacing it ✓ |
| B Lambda + API GW | ✅ | Works. The response shows the whole Lambda object (`{"statusCode":200,"body":...}`) because the API uses non-proxy integration; enable **Lambda proxy integration** to return just the body. |
| C CloudFormation | ✅ | Encrypted bucket, tag added through the template ✓. No screenshot of the stack deletion. |
| D ECR + ECS | ✅ | Image pushed, 2 tasks healthy behind the ALB, "Hello from AWS ECS!" ✓ |

## Lessons from this stage
- Security groups and subnet groups belong to one VPC; always check the VPC dropdown (default VPC trap).
- A security group problem shows up as a **timeout**, not an error.
- Public subnet = route to the IGW **and** a public IP on the instance.
- Never put secrets in screenshots or repos.
