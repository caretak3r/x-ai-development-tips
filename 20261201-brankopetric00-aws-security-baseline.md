# AWS Security Common Sense Baseline

**Source:** [https://x.com/brankopetric00/status/2127947610363195425](https://x.com/brankopetric00/status/2127947610363195425)  
**Author:** @brankopetric00  
**Date:** 2026-12-01 (America/New_York)  
**Found in:** likes

## Original Text

> AWS security common sense:
>
> - No IAM users. Use SSO + roles only
> - Root account: MFA on, keys deleted, never use it
> - No long-lived access keys anywhere. OIDC for CI/CD
> - Least privilege
> - S3 Block Public Access on at the account level
> - CloudTrail on in every region, logs in a separate account
> - GuardDuty on. Actually read the findings
> - Secrets in Secrets Manager, rotated
> - IMDSv2 enforced on every EC2
> - Security groups: 0.0.0.0/0 only on 80/443
> - Billing alerts. A cost spike is often your first breach signal
>
> Boring stuff, but it stops 90% of incidents.

## Thread Context

A single post with a checklist; no continuation from the author beyond short replies.

Thread fetch: the conversation search returned 24 posts; 6 kept as useful.

## Useful Replies

- @PRaSeN_S ([link](https://x.com/PRaSeN_S/status/2127961618177052938)) and @spar_raj ([link](https://x.com/spar_raj/status/2127989193708278045)): add an SCP (service control policy) that blocks stopping CloudTrail or disabling GuardDuty org-wide, so a stolen role cannot quietly kill your logs.
- @Michaelk_btm ([link](https://x.com/Michaelk_btm/status/2128028798939431021)): enable CloudTrail at the Organization level, covering all accounts and regions, encrypted; use SCPs/RCPs (resource control policies) to block future misconfigurations; put a gateway or WAF in front of anything open to the internet.
- @Morankar_Hrishi ([link](https://x.com/Morankar_Hrishi/status/2128003668024918028)): add AWS Config and Security Hub.
- @tamerica_94 ([link](https://x.com/tamerica_94/status/2127993743722807741)): an AWS Budgets action can apply a deny policy automatically past a spend limit. The author replied ([link](https://x.com/brankopetric00/status/2128049357786415509)) that this is fine for side projects but could hurt a business.
- @jnohup ([link](https://x.com/jnohup/status/2128014560934420747)): GuardDuty is expensive; the author's answer ([link](https://x.com/brankopetric00/status/2128049225598439821)): so is a breach.

## Media

The post has no images.

## Extracted Tip / Why Useful

A baseline for any AWS account, including ones that host AI workloads:
- No IAM users: SSO plus roles only. Root account has MFA, no keys, and is never used.
- No long-lived access keys anywhere; CI/CD uses OIDC. Least privilege everywhere.
- S3 Block Public Access on at the account level. IMDSv2 enforced on every EC2 instance. Security groups open to 0.0.0.0/0 only on 80 and 443.
- CloudTrail in every region (better: at the Organization level, encrypted) with logs in a separate account, and an SCP so nobody can turn it or GuardDuty off.
- GuardDuty on, and someone actually reads the findings. Consider AWS Config and Security Hub too.
- Secrets in Secrets Manager with rotation.
- Billing alerts, since a cost spike is often the first sign of a breach.

**Caveats:**
- GuardDuty has a real cost. Automatic budget cutoffs can break production, so use them on side projects rather than business accounts.

## Topics

- Cloud Security
- AWS
- IAM
- DevSecOps
- Best Practices
