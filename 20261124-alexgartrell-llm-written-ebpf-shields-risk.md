# Caution on LLM-Written eBPF Shields

**Source:** [https://x.com/alexgartrell/status/2125097977257881975](https://x.com/alexgartrell/status/2125097977257881975)  
**Author:** @alexgartrell  
**Date:** 2026-11-24 (America/New_York)  
**Found in:** likes

## Original Text

> I’m not the world’s authority in eBPF or the world’s authority in LLMs but I know enough about both to say that this is a pretty terrible idea. eBPF is not magical - the verifier ensures that your loop won’t run forever but not that you won’t dump tls keys to debug logs. This pattern is a nightmare

## Thread Context

Responds to OpenAI's post introducing Shirudo, an open-source Linux runtime built with Cisco that lets agents write dynamic eBPF controls to shield systems from exploits while patches are tested.

Thread fetch: conversation search returned 24 replies (the post shows 15 direct replies); 4 kept as useful.

## Useful Replies

- @alexgartrell ([link](https://x.com/alexgartrell/status/2125099936501109243)): the better use of this technology is observability for agents and RL.
- @d0rkph0enix ([link](https://x.com/d0rkph0enix/status/2125209430044135587)): this has run in prod on Cisco devices for nearly a year; the only new thing is AI writing the shields.
- @alexgartrell ([link](https://x.com/alexgartrell/status/2125262410223325225)): AI writing the shields is the part he objects to; the rest is reasonable.
- @vishctx ([link](https://x.com/vishctx/status/2125104834022170652)): letting agents write kernel code moves all the problems into the verifier doing its job.

## Extracted Tip / Why Useful

The eBPF verifier guarantees a program terminates and is memory safe. It does not guarantee the program will not, for example, dump TLS keys to debug logs. Letting an agent write kernel-level code moves the risk into what the verifier does not check.

Refined from replies: the same pattern written by human teams has run in production on Cisco devices for nearly a year, so the new risk is specifically having AI author the shields. The author suggests a better use of eBPF with agents is observability for agents and RL.

**Caveats:**
- Opinion thread, not a test. Shirudo itself was not reviewed.

## Links

- OpenAI Shirudo post: https://x.com/openai/status/2124980590717911527

## Topics

- eBPF
- AI Security
- Agents
- Kernel Security
- Observability
