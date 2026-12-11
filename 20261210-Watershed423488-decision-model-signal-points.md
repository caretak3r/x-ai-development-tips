# Decision Models as Train Track Signals: One Question per Point

**Source:** [https://x.com/Watershed423488/status/2131118052259361254](https://x.com/Watershed423488/status/2131118052259361254)  
**Author:** @Watershed423488  
**Date:** 2026-12-10 (America/New_York)  
**Found in:** likes

## Original Text

> i think about them like little train track signals
>
> 1. you can run multiple decision points that have their own context (HUGE!!!)
> 2. each point should only be in charge of one decision
> 3. keep required context small, don't make it decide/classify things that require high-level consideration
> 4. use acute, deliberate instructions about purpose and why
> 5. don't expect any llm to recommend how/where to use them before making sure it understands 1-4. for some reason llms are still clueless about decision models, no matter how much you tell them to research it themselves...

## Thread Context

The post replies to @ForwardEditor ([link](https://x.com/ForwardEditor/status/2131083981076774965)): "Can someone explain god tier uses of decision models to me? Talking anything like Jev. I want to use them, but I don't know the obvious best ways." The conversation search returned 175 posts, mostly short answers, jokes and promotion.

When asked for a real use, the author posted a follow-up ([link](https://x.com/Watershed423488/status/2131187688623480959)) describing how their agents put four Jev checks into nearly every search:

1. Do we already have a current, approved answer to this exact question? Compact directories of approved answers are key, and finding a format that works takes trial and error. The LLM searches only when confidence is low. Over time, more and more questions get answered at this step.
2. Is this search result relevant enough to open the full document? If the source is big, the LLM writes a short summary for next time, and the summary should hint when a full review is best.
3. Are these two sources actually contradicting each other? Big sources go to the LLM, or the stored summary is used if confidence is high enough.
4. Does the evidence answer the question, or does it just mention the topic? If not, the question goes back for another pass. If yes, the LLM writes the response.

The author says this makes the experience faster, cheaper and better, and that the knowledge base improves itself as approved answers accumulate. They also use a separate decision-model system for evals and reranking. They later shared a flowchart of the workflow (below).

## Useful Replies

- @Manitcor ([link](https://x.com/Manitcor/status/2131103174752915669)): think of a decision model as a classifier. An LLM classifies things hundreds of times per session at token rates. Running a classifier 5 to 10 times often gives the same answer as the LLM about 96% of the time, with the LLM as fallback for the rest, and 10 classifier calls can still cost less than the tokens. It fits anywhere you can ask a simple question with a defined rubric.
- @MitchyRo99 ([link](https://x.com/MitchyRo99/status/2131116922196328607)): they gave their agent 53 questions that the decision model works through before acting, and say it cut token turns by more than 80%.
- @Gangadhar_P ([link](https://x.com/Gangadhar_P/status/2131134912917086675)): coding agents in auto mode already call a decision model on every tool call turn to decide whether it is allowed.
- @BobbyGRG ([link](https://x.com/BobbyGRG/status/2131092760266518765)): decision models give smart answers in predictable time, while reasoning models handle deeper planning. A reasoning model can set up the context and options, and the decision model then makes the frequent small choices. A good sign you need one: a process expert keeps saying "it depends".
- @webdevmike ([link](https://x.com/webdevmike/status/2131119716815286390)): use one for initial intent detection on a user prompt so you can instantly tell the user what the AI will do before the main model starts.
- @hugoatsum ([link](https://x.com/hugoatsum/status/2131102167993839959)): plain English lint rules, as a fuzzy but useful second check.
- @vultuk ([link](https://x.com/vultuk/status/2131099961479635025)): every trade on their brokerage goes through a decision model that checks whether it needs human review, and why.

## Media

The flowchart could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so it is embedded from its original URL.

![Flowchart "Jevapalooza 2: Electric Boogaloo": one question, four local decisions (already answered, worth opening, real contradiction, actually answers it), with recovery paths, source notes and approved answers](https://pbs.twimg.com/media/HZOKB2WWUAAiRy5.jpg)  
Original URL: https://pbs.twimg.com/media/HZOKB2WWUAAiRy5.jpg (from [this reply](https://x.com/Watershed423488/status/2131198839956894149))

The flowchart's footer says code handles access, scope, current versions, approvals and retry limits, failed checks never count as success, and "a correct drawing does not guarantee correct model judgments."

## Extracted Tip / Why Useful

Use small decision models (fast yes/no or pick-one classifiers such as Jev) as checkpoints inside an agent pipeline, and let the bigger LLM do the open-ended work.

- **One decision per point.** Each checkpoint answers exactly one narrow question with its own small context.
- **Keep context small.** Do not ask a decision model to judge things that need high-level reasoning.
- **Write sharp instructions** that state the purpose of the check and why it matters.
- **Fall back to the LLM on low confidence.** The decision model handles the easy majority, and the LLM handles what remains.
- **A retrieval pattern to copy:** check for an existing approved answer, decide whether a search result is worth opening, check whether two sources really contradict, and confirm the evidence answers the question instead of only mentioning the topic. Save short notes on big sources so later runs can skip reopening them.
- **Keep hard rules in code.** Access, versions, approvals and retry limits belong in deterministic code, not in model judgments.
- **Do not ask an LLM where to use decision models** until it understands these rules. The author says LLMs are still poor at recommending this on their own.

**Caveats:**
- The cost and accuracy figures in the replies (96% agreement, 80% fewer turns) are each person's own claims with no shared data.
- The thread assumes Jev but does not explain what it is beyond returning yes/no answers and confidence.
- Several replies said they could not find a real use for decision models, and one said they are not that useful.

## Topics

- Decision Models and Classifiers
- Agent Harness Design
- Retrieval and RAG
- Context Engineering
- Cost Optimization
