# AWS Agent and Workload Identity Built on SPIFFE

**Source:** [https://x.com/cra/status/2128120397686063231](https://x.com/cra/status/2128120397686063231)  
**Author:** @cra  
**Date:** 2026-12-02 (America/New_York)  
**Found in:** likes

## Original Text

> nice to see AWS adopt @SPIFFEio as part of their agentic identity stack, great example of the cloud native stack evolving and supporting agentic needs

Linked doc: [Agent and workload identity (Preview), AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html)

## Thread Context

Thread fetch: the conversation search returned 4 posts. The linked AWS page (read for this note) says:
- IAM acts as an identity provider for agents and workloads (containers, microservices, pipelines, AI agents). Each gets a verifiable identity with a name you choose in a name space you own, with no password or API key behind it.
- AWS issues it only after the compute service attests where the workload runs, which version runs, and which instance or session it is.
- The identity adds to an IAM role session rather than replacing it: the role says what can be done, the identity says which workload is doing it.
- Outside AWS the workload presents a short-lived JWT or X.509 certificate that any SPIFFE or OIDC service can verify without AWS credentials.
- CloudTrail records the identity, so calls can be traced to a specific agent even when many agents share one role. Policies can allow or deny by agent identity, and access can be granted before an agent exists using known parts of its name (cluster, namespace, service account) with a trailing wildcard for runtime parts.
- The feature is in preview and subject to change.

## Useful Replies

- @caboulicam ([link](https://x.com/caboulicam/status/2128124170911236493)): asks whether the SVID (the SPIFFE identity document) names the agent or the workload hosting it; when one runtime serves several agents for several users, audit logs need both plus whose request it was.
- @septandstone ([link](https://x.com/septandstone/status/2128223667301621891)): SPIFFE answers which agent is calling; it does not answer who approved its role or whether the record survives an audit.
- @PRaSeN_S ([link](https://x.com/PRaSeN_S/status/2128171724151918905)): suggests piloting it alongside the credsd preview on laptops so local agents stop reading plaintext keys from ~/.aws. (credsd was not checked for this note.)

## Media

The post has no images. The linked AWS page has a diagram at https://docs.aws.amazon.com/IAM/latest/UserGuide/images/wi_how_it_works_light.png (not embedded or downloaded).

## Extracted Tip / Why Useful

For agents on AWS, give each agent its own attested identity on top of its IAM role instead of sharing one role or a static key. Use the identity in resource and role policies to scope access to a named agent, rely on CloudTrail to attribute calls per agent, and present the SPIFFE JWT or X.509 credential to non-AWS services instead of long-lived secrets.

**Caveats:**
- Preview feature; behavior may change.
- Decide the granularity on purpose (service account, agent runtime, or single session). If one runtime serves many agents or users, the identity may not tell you which user's request it was.

## Topics

- AI Security
- Agent Identity
- SPIFFE
- AWS IAM
- Workload Identity
