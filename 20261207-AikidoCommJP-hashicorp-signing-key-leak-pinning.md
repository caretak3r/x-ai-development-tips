# HashiCorp CI Credential Leak: Pin Terraform Versions and Hold Auto-Upgrades

**Source:** [https://x.com/AikidoCommJP/status/2129887391007813939](https://x.com/AikidoCommJP/status/2129887391007813939)  
**Author:** @AikidoCommJP  
**Date:** 2026-12-07 (America/New_York)  
**Found in:** likes

## Original Text

The post is in Japanese. Translated excerpt:

> [Urgent] For users of Terraform, Vault, Packer and others.
>
> On December 5, two HashiCorp bot accounts were abused and unauthorized branches were created in 12 GitHub repositories. Credentials leaked from the CI/CD environments of at least 6 repositories, apparently including credentials for release signing keys, the signing service and artifact distribution.
>
> Aikido's investigation has found no malicious code in already published releases so far. The problem is the next release. If the signing keys were stolen, a correct digital signature does not mean a release is safe.
>
> Until HashiCorp announces remediation is complete:
> - Pin the versions you use
> - Keep your existing .terraform.lock.hcl
> - Stop `terraform init -upgrade` and automatic updates
> - Use versions published before December 5
> - Verify download sources and checksums against a separate trusted source
>
> Terraform providers run with access permissions to your cloud environment. Organizations that auto-update in CI/CD should check their settings today.

## Thread Context

The post quotes the English announcement from @AikidoSecurity ([post](https://x.com/AikidoSecurity/status/2129867471049949671)): two HashiCorp bot accounts pushed branches to 12 hashicorp repos on December 5; credentials left HashiCorp's CI and appear to include release keys and Signore signing credentials; no malicious code was found in a release so far; the real risk is the next release. Its advice: pin versions, hold auto-upgrades, and verify downloads against a second source until HashiCorp confirms remediation.

The conversation search returned 10 posts. There is no author continuation. HashiCorp's own statement was not read for this note, so the details above are Aikido's findings as posted.

## Useful Replies

- @ffakq ([link](https://x.com/ffakq/status/2129995856736628841)), responding to a reply arguing teams should now build tools in-house instead of trusting SaaS or OSS: building in-house needs ongoing resources and can cost more than the SaaS; it is a tradeoff to weigh, not an automatic win for security.
- @RuntimeAI_io ([link](https://x.com/RuntimeAI_io/status/2130062593041830038)): after any bot account compromise, rotate CI secrets first, before even assessing scope. (Generic advice; the reply also carries promotional hashtags.)

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Aikido threat update card: Stolen HashiCorp release keys put Terraform and Vault users at risk](https://pbs.twimg.com/media/HY7OK3PXIAA70dh.png)  
Original URL: https://pbs.twimg.com/media/HY7OK3PXIAA70dh.png (attached to the quoted @AikidoSecurity post)

## Extracted Tip / Why Useful

A valid signature only proves who signed an artifact, not that the signer's keys are still private. When a vendor's CI or signing credentials leak, treat new releases as untrusted until the vendor confirms remediation.

- Pin exact versions of Terraform, providers, Vault and Packer, and commit and keep `.terraform.lock.hcl` so provider checksums cannot change silently.
- Turn off `terraform init -upgrade` and any automated dependency or provider upgrades in CI/CD for the affected tools.
- Prefer versions published before the compromise date (December 5, 2026 in this case).
- Verify download URLs and checksums against a second, independent trusted source rather than only the vendor's signature.
- Remember that Terraform providers run with your cloud credentials, so a malicious provider release is a direct path into your cloud accounts.
- For your own pipelines: bot and automation accounts that can push branches are a supply chain entry point. Scope their permissions narrowly and rotate CI secrets immediately after any suspected compromise.

**Caveats:**
- These are a security vendor's findings at the time of posting; check HashiCorp's official advisory for current status before lifting pins.
- Aikido reported no malicious code in published releases at the time of posting.

## Topics

- Supply Chain Security
- CI/CD Security
- Terraform and Infrastructure as Code
- Code Signing
- Secrets Management
