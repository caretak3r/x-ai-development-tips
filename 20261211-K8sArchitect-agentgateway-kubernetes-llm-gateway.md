# Kubernetes-Native LLM Gateway With agentgateway: Routes, Token Limits, Prompt Guards and Tracing

**Source:** [https://x.com/K8sArchitect/status/2131431585413025842](https://x.com/K8sArchitect/status/2131431585413025842)  
**Author:** @K8sArchitect  
**Date:** 2026-12-11 (America/New_York)  
**Found in:** likes

## Original Text

> This tutorial shows you how to build a Kubernetes-native LLM gateway with agentgateway, including model routes, rate limits, prompt guards, and OpenTelemetry monitoring
>
> ➤ https://ku.bz/xz_rLrD2L

The link goes to a Medium post by Federico Cerruto, "From LiteLLM to a cloud-native LLM gateway: building with agentgateway" (dated Sep 13, 2026): [https://ku.bz/xz_rLrD2L](https://ku.bz/xz_rLrD2L).

## Thread Context

A single post with one screenshot. The conversation search returned 3 posts: the post and two replies, both useful. The details below come from the linked article, which was readable.

What the article says:

- agentgateway is an LLM gateway built on Kubernetes Gateway API. The author built a playground ("agentgateway-playground") that recreates LiteLLM's core features with it, using a mock backend (httpbun) so it runs locally with no API keys. The article did not include a readable link to the playground repo.
- **Model access:** each provider is one `AgentgatewayBackend` (OpenAI, Anthropic, Azure, Gemini, Bedrock, Ollama, or anything OpenAI-compatible) plus one `HTTPRoute` on its own path (for example `/openai`, `/anthropic`), with the API key in a Kubernetes Secret referenced by the backend. Adding a provider is a `kubectl apply`, with no proxy restart.
- **Budgets:** an `AgentgatewayPolicy` attached to a route with `traffic.rateLimit.local` sets a token budget (the example uses 50 tokens per hour). Once it runs out, clients get HTTP 429. Local limits are in memory per replica; for multiple replicas there is a global rate limit server, the same pattern as Envoy.
- **Order of checks:** authentication runs before rate limiting, so unauthenticated calls do not burn budget. Rate limiting runs before guardrails, so a request a guardrail blocks still uses quota.
- **Guardrails (`promptGuard`):** built-in PII detectors (CreditCard, Ssn, Email, PhoneNumber) use pattern plus checksum checks and can reject with a custom status (422 in the example). Prompt injection detection is regex for textbook attacks ("ignore all previous instructions", DAN-style), not a semantic filter. Secret masking replaces matches such as `sk-...` keys or `password=...` with a placeholder and lets the request through, so the model never sees the secret.
- **Observability:** Prometheus metrics on `:15020/metrics` with `gen_ai_*` series. Tracing is configured in an `AgentgatewayPolicy` (`frontend.tracing`) that points at an OpenTelemetry Collector on port 4317 over gRPC; spans carry attributes such as `gen_ai.request.model`. `randomSampling: "true"` keeps every trace; the author suggests a ratio like 0.1 for production.
- **Compared with LiteLLM:** LiteLLM is more mature with a broader feature set (semantic caching is named). agentgateway fits better if you already run Kubernetes and want the gateway managed as Kubernetes resources. There is no built-in dashboard; you bring your own stack.
- **Next steps the author lists:** a cost catalog so the `agw.ai.usage.cost.total` metric shows real spend, and using agentgateway as the gateway for kagent agents so policies apply without the agents knowing.

## Useful Replies

- @devnetninja ([link](https://x.com/devnetninja/status/2131456376106840155)): token-based limits are the real win, because one 100K-token prompt is not one request.
- @ethan_lee56808 ([link](https://x.com/ethan_lee56808/status/2131559120046326217)): the part most setups skip is failover. Model routes are easy; automatic fallback when a provider starts returning 5xx errors mid-burst is the hard part, along with per-key spend caps. (The reply also links the replier's own gateway product, which is not covered here.)

## Media

The screenshot could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so it is embedded from its original URL.

![Jaeger UI search page listing 20 traces named "agentgateway-proxy: POST /openai/*", each a single span of roughly 68 to 776 ms](https://pbs.twimg.com/media/HZRduzxWEAEt9Og.jpg)  
Original URL: https://pbs.twimg.com/media/HZRduzxWEAEt9Og.jpg

## Extracted Tip / Why Useful

If you already run Kubernetes, you can put an LLM gateway in front of your models and agents and manage it like any other Gateway API traffic:

- **One backend and one route per provider,** with keys in Secrets, gives clients a single OpenAI-compatible entry point and makes adding a provider a manifest change.
- **Limit by tokens, not requests.** Attach a token rate limit policy to each route. Use the global rate limit server once you run more than one replica, since local limits are per replica.
- **Know the order of checks:** auth, then rate limit, then guardrails. A blocked prompt still costs quota.
- **Mask secrets instead of rejecting** when users paste code, so the request still works and the model never sees the key. Treat the regex injection filter as a cheap first layer, not real protection.
- **Turn on tracing with a policy,** sample at a ratio in production, and scrape the built-in `gen_ai_*` metrics.
- **Plan for failover and spend caps.** A reply points out that routing is the easy part; automatic fallback when a provider fails and per-key spend limits are what most setups miss.

**Caveats:**
- The article is a playground with a mock backend, not a production deployment.
- The resource names and fields (`agentgateway.dev/v1alpha1`) are alpha APIs and may change; check the current agentgateway docs before copying them.
- The playground repo link could not be read from the article, so it is not linked here.

## Topics

- LLM Gateways
- Kubernetes and Gateway API
- Inference and Serving
- Rate Limiting and Token Budgets
- AI Security and Guardrails
- Observability and OpenTelemetry
