# Words That Turn AI Slop Into Production Code

**Source:** [https://x.com/vineerpasam/status/2128536866387636702](https://x.com/vineerpasam/status/2128536866387636702)  
**Author:** @vineerpasam  
**Date:** 2026-12-03 (America/New_York)  
**Found in:** bookmarks, likes

## Original Text

> I have been collecting the words that turn AI slop into production code

The post is 12 illustrated cards. Each card names an engineering term, shows a "dumb prompt" next to a "smart prompt", and states the idea in one line:

| Term | Dumb prompt | Smart prompt | The idea |
| --- | --- | --- | --- |
| Idempotent | "handle errors in the payment endpoint" | "make the payment endpoint idempotent with an idempotency key" | Anything that can be retried must be safe to repeat. |
| Invariant | "update the order total" | "invariant: total always equals the sum of item prices. assert it after every change" | Say what must never break, not just what to build. |
| Tracer Bullet | "build the checkout feature" | "build a tracer bullet: one request from the button to the database and back, nothing else" | Connect the ends first, then fill in the middle. |
| Deep Module | "refactor this code" | "make this a deep module: one small public function, all the complexity inside" | Simple on the outside, powerful on the inside. |
| Seam | "add tests for checkout" | "add a seam so the payment client can be swapped for a fake in tests" | Leave a socket where you will want to plug in something else. |
| Guard Clause | "validate the input" | "use guard clauses: return early on invalid input" | Deal with the bad cases first, so the main path stays simple. |
| Blast Radius | "fix the billing bug" | "keep the blast radius small: only touch the billing module" | Make the change as small as the problem. |
| Feature Flag | "replace the old checkout with the new one" | "put the new checkout behind a feature flag, off by default" | Separate shipping code from turning it on. |
| Backoff with Jitter | "retry if the request fails" | "retry with exponential backoff and jitter, max 5 attempts" | When something is struggling, give it room to recover. |
| Golden Test | "refactor the report generator" | "add golden tests for the report output before refactoring" | Freeze what "correct" looks like before you change anything. |
| Single Source of Truth | "add the new prices" | "make the price list the single source of truth; everything else reads from it" | One fact, one home. |
| Property-Based Test | "write tests for the sort function" | "add property-based tests: sorting twice equals sorting once, for any list" | Test the rule, not just the examples. |

## Thread Context

This is a standalone post (no author continuation). The conversation search returned 68 posts, almost all replies. It follows the same author's earlier post of @poteto's 12 UX and systems words (see [20261203-vineerpasam-twelve-words-ux-vocabulary.md](20261203-vineerpasam-twelve-words-ux-vocabulary.md)).

## Useful Replies

- @tobii_ko ([link](https://x.com/tobii_ko/status/2128586142069264835)): words like idempotent, retry, timeout or race condition work because each names a specific requirement the model can implement and test; "robust code" gives it nothing to check.
- @fraskey007 ([link](https://x.com/fraskey007/status/2128595672664612951)): the words that work are boring ones like "idempotent", "handle partial failure" and "no new dependencies"; they name constraints the model already respects.
- @YunaElira ([link](https://x.com/YunaElira/status/2128573914838413649)): the loop matters more than the words; naming constraints, failure modes and a test command in the prompt does more for production readiness than any phrase.
- @hazterisk ([link](https://x.com/hazterisk/status/2128670123922002110)): caveat that guard clauses can hide real issues and feature flags can become baked into logic and grow complexity.
- @ali_rafique_m ([link](https://x.com/ali_rafique_m/status/2128681690050839024)): "seam" is not AI jargon; it comes from Michael Feathers' legacy code work and means a place where behavior can change without editing that place ([Martin Fowler: Legacy Seam](https://martinfowler.com/bliki/LegacySeam.html)).
- @calebsylvest ([link](https://x.com/calebsylvest/status/2128573882571673882)): pairs golden tests with "golden fixtures", known inputs that return deterministic output.
- @talesreisa ([link](https://x.com/talesreisa/status/2128717288287199719)): adds "MECE" (mutually exclusive, collectively exhaustive) as a prompt word for breaking problems into non-overlapping, complete categories.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Card: Idempotent](https://pbs.twimg.com/media/HYoU_iXbwAEjFn0.png)  
Original URL: https://pbs.twimg.com/media/HYoU_iXbwAEjFn0.png

![Card: Invariant](https://pbs.twimg.com/media/HYoUPskbwAAWl-y.png)  
Original URL: https://pbs.twimg.com/media/HYoUPskbwAAWl-y.png

![Card: Tracer Bullet](https://pbs.twimg.com/media/HYoUQ53aoAAfcEY.png)  
Original URL: https://pbs.twimg.com/media/HYoUQ53aoAAfcEY.png

![Card: Deep Module](https://pbs.twimg.com/media/HYoUR9xbQAEzY0k.png)  
Original URL: https://pbs.twimg.com/media/HYoUR9xbQAEzY0k.png

![Card: Seam](https://pbs.twimg.com/media/HYoUS2zacAA-dWX.png)  
Original URL: https://pbs.twimg.com/media/HYoUS2zacAA-dWX.png

![Card: Guard Clause](https://pbs.twimg.com/media/HYoUXJYbMAA-uYR.png)  
Original URL: https://pbs.twimg.com/media/HYoUXJYbMAA-uYR.png

![Card: Blast Radius](https://pbs.twimg.com/media/HYoUYYuaQAAwWlZ.png)  
Original URL: https://pbs.twimg.com/media/HYoUYYuaQAAwWlZ.png

![Card: Feature Flag](https://pbs.twimg.com/media/HYoUhN6agAAiONz.png)  
Original URL: https://pbs.twimg.com/media/HYoUhN6agAAiONz.png

![Card: Backoff with Jitter](https://pbs.twimg.com/media/HYoUkS8aIAAzvDI.png)  
Original URL: https://pbs.twimg.com/media/HYoUkS8aIAAzvDI.png

![Card: Golden Test](https://pbs.twimg.com/media/HYoUlB0a0AAo5Lk.png)  
Original URL: https://pbs.twimg.com/media/HYoUlB0a0AAo5Lk.png

![Card: Single Source of Truth](https://pbs.twimg.com/media/HYoUlvbakAAFAhx.png)  
Original URL: https://pbs.twimg.com/media/HYoUlvbakAAFAhx.png

![Card: Property-Based Test](https://pbs.twimg.com/media/HYoUrWya0AAeZTf.png)  
Original URL: https://pbs.twimg.com/media/HYoUrWya0AAeZTf.png

## Extracted Tip / Why Useful

Name the engineering property you want instead of asking for "good" or "robust" code. A precise term gives the agent a requirement it can implement and you a thing you can check:
- Retries and payments: ask for idempotency (with an idempotency key) and backoff with jitter and a retry cap.
- Correctness: state invariants and ask the agent to assert them after every change; add golden tests before refactors and property-based tests for rules.
- Scope control: ask for a tracer bullet first, keep the blast radius to one module, and ship risky changes behind a feature flag that is off by default.
- Structure: ask for deep modules, seams for test fakes, guard clauses, and a single source of truth for shared data.
- Pair the words with a test command and stated failure modes so the agent can verify its own work.

**Caveats:**
- Guard clauses can hide real errors if they swallow bad input silently, and long-lived feature flags add complexity; plan to remove flags.
- The words only help if you know what they mean; check the output against the property you asked for.

## Topics

- Prompt Engineering
- Coding Agents
- Software Design
- Testing
- Reliability Patterns
