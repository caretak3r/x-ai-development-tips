# Kubernetes Workloads Should Not Have Secrets: Use Workload Identity Instead

**Source:** [https://x.com/ProgrammerDude/status/2131440454613028946](https://x.com/ProgrammerDude/status/2131440454613028946)  
**Thread root:** [https://x.com/ProgrammerDude/status/2131363450739687513](https://x.com/ProgrammerDude/status/2131363450739687513)  
**Author:** @ProgrammerDude  
**Date:** 2026-12-11 (America/New_York)  
**Found in:** likes

## Original Text

The liked post is the author's reply in the thread, pointing to a FOSDEM 2026 talk:

> Yes
>
> https://archive.fosdem.org/2026/schedule/event/9QDZF8-look_ma_no_secrets_-_bootstrapping_cryptographic_trust_in_my_homelab_using_nixos/

The thread root it belongs to:

> I believe your kubernetes workloads shouldn't have secrets.
>
> each pod comes with a projected service account token or since 1.37 a projected mtls certificate that auto rotates.
>
> Just use that

## Thread Context

- The root quotes @chielo_chiamaka ([link](https://x.com/chielo_chiamaka/status/2131041258269446340)), who argued that workloads should not be tightly coupled to one secrets provider and recommended External Secrets Operator to reduce vendor lock-in.
- The author's continuation ([link](https://x.com/ProgrammerDude/status/2131363795721470410)): if third parties do not support mTLS or OIDC, replace them with competitors that do. For legacy systems that cannot, hide the credential behind a credential-injecting proxy; Envoy can do this.
- A reply ([link](https://x.com/caretak8r/status/2131407769450193299)) suggested SPIFFE and SPIRE to solve the "bottom turtle" problem (how the first identity gets established). The liked post answers "Yes" and links the talk.
- The linked talk, "Look ma, no secrets! - bootstrapping cryptographic trust in my homelab using NixOS, UKIs, TPMs and SPIFFE" by Arian van Putten ([FOSDEM 2026 page](https://archive.fosdem.org/2026/schedule/event/9QDZF8-look_ma_no_secrets_-_bootstrapping_cryptographic_trust_in_my_homelab_using_nixos/)). Per the abstract: NixOS plus systemd tools (ukify, systemd-measure, systemd-repart, systemd-veritysetup-generator) build reproducible images whose TPM measurements can be predicted. A custom SPIRE attestation plugin uses TPM remote attestation to give each server a unique identity in a TLS certificate only if it booted the intended software. Workloads then use mutual TLS without anyone managing keys or certificates by hand. Only the abstract was read, not the talk video.
- The conversation search returned 28 posts.

## Useful Replies

- @ProgrammerDude ([link](https://x.com/ProgrammerDude/status/2131447030333526078)): this is not only for internal services. Third-party providers should let you federate with your workload identity, trusting your CA or your OIDC provider keys, so you need no long-lived secrets to talk to them.
- @ProgrammerDude ([link](https://x.com/ProgrammerDude/status/2131447371674374294)), concrete example: namespace.so is configured to trust their EKS OIDC provider. A pod gets a projected service account token with that audience and uses it to call the service, with no shared long-lived secret.
- @ProgrammerDude ([link](https://x.com/ProgrammerDude/status/2131488215882190850)): their homelab runs a SPIRE server that federates with AWS and GCP.
- @ahmetb ([link](https://x.com/ahmetb/status/2131486508146369002)): agrees, but notes last-mile problems such as setting up federated identity on bare-metal clusters and getting cloud service endpoints to trust it.
- @rawkode ([link](https://x.com/rawkode/status/2131496976038424612)): most services people use are far from supporting this, and mTLS is still not common practice. The author answered ([link](https://x.com/ProgrammerDude/status/2131499293303538090)) that AWS and GCP services already do, and that relying on fewer third parties is a good thing.
- @ProgrammerDude ([link](https://x.com/ProgrammerDude/status/2131496119217631649)): keep the exceptions as few as possible and make identity support a procurement check: vendors should offer machine-to-machine auth and OAuth for delegated human identity. A credential-injecting proxy is the fallback when there is really no other way ([link](https://x.com/ProgrammerDude/status/2131496271458529283)).
- @rawkode ([link](https://x.com/rawkode/status/2131495625267233249)) mentioned Nango (https://nango.dev) as a tool in this space when asking whether a bespoke proxy is meant.
- @coryopostrophe ([link](https://x.com/coryopostrophe/status/2131639313742041261)): the same applies to CI. A build job should not hold deploy secrets, since it runs whatever lands on a branch. CI builds and tests; a separate CD system with its own identity deploys. They link a podcast episode with Kelsey Hightower (https://youtu.be/lcNpKy3VQuI), not watched for this note.
- @grok ([link](https://x.com/grok/status/2131583897892732982)) summarized projected mTLS (Pod Certificates): the kubelet generates the private key on the node, sends a PodCertificateRequest to a signer you deploy, projects the short-lived key and chain into the pod through a projected volume, and rotates it; the app reloads the files. This is a model's summary and was not checked against the Kubernetes docs here.

## Media

None in the thread posts read for this note.

## Extracted Tip / Why Useful

Treat long-lived secrets in pods as a smell and give workloads an identity instead:

- **Use what Kubernetes already gives each pod:** a projected service account token with a chosen audience, or (per the author, since Kubernetes 1.37) a projected mTLS certificate that rotates on its own.
- **Federate outward.** Configure cloud services and third parties to trust your cluster's OIDC provider or CA, so pods call them with short-lived tokens or certificates instead of stored API keys.
- **For your own hardware, solve the bottom turtle with SPIFFE and SPIRE,** ideally with hardware attestation (TPM) as in the FOSDEM talk, and federate SPIRE with your cloud providers.
- **Make identity support a buying requirement** for vendors. For legacy systems that cannot do it, put a credential-injecting proxy such as Envoy in front so the workload itself never holds the secret.
- **Apply the same rule to CI/CD:** builds hold no deploy secrets; a separate deploy system with its own identity ships.

This matters for AI agents too: an agent running as a workload can use the same identity to reach model providers and tools that support federation, instead of carrying API keys.

**Caveats:**
- Several replies point out that many third-party services still do not support OIDC federation or mTLS, so some secrets (or a proxy holding them) remain for now.
- Bare-metal federation takes real setup work.
- The External Secrets Operator view in the quoted post is about decoupling from a secrets vendor; this thread argues for removing the secrets instead. Both can apply during a migration.

## Topics

- Kubernetes Security
- Workload Identity and SPIFFE/SPIRE
- Secrets Management
- OIDC Federation and mTLS
- CI/CD Security
- AI Infrastructure
