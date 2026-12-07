# Ontology for AI Agents: Shared Definitions Before Actions

**Source:** [https://x.com/vineerpasam/status/2129566894541902049](https://x.com/vineerpasam/status/2129566894541902049)  
**Author:** @vineerpasam  
**Date:** 2026-12-06 (America/New_York)  
**Found in:** likes

## Original Text

> I just read about ontology and it changed how I think about AI agents

The post is 6 illustrated cards. Each card shows a "without" vs "with" diagram, names a concept, and states the idea in one line:

| Concept | Example on the card | The idea |
| --- | --- | --- |
| Ontology | Sales, billing and support each define "customer" differently, so an agent asked for revenue by customer picks one and returns a confident number with no definition behind it. Cites Tom Gruber's 1993 definition: "an explicit specification of a conceptualization." | Define each word once, where software can read it. |
| Things, Not Strings | "jaguar" matches an animal, a car brand and an NFL team. Give each real thing its own identifier and link facts to it (Google's Knowledge Graph, 2012). | Store the thing, not the word people use for it. |
| Triple | "Sarah leads the data team at Acme" as one sentence cannot be joined, traced or retracted. Split into subject, predicate, object (W3C RDF). | One fact, one statement. Then you can query it, source it and delete it. |
| Entity Resolution | "Acme Corp", "ACME Corporation" and "Acme Corp." in three systems lead an agent to send three renewal emails. Fellegi and Sunter (1969): link, non-link, or possible link. | Decide what is the same thing before you count or join. Send unsure pairs to a human. |
| Open World Assumption | An agent checks one billing export (EU accounts only), finds no open invoice for Acme, and wrongly says "no" while a US invoice is still open. OWL treats a missing fact as unknown. | Only a complete source can say no. |
| Action Type | Raw `UPDATE employee SET role='PM'` has no authorization check, no link to the new manager, and no notification. Palantir Foundry's Ontology defines named actions with validation and notification side effects. | Give agents verbs, not raw writes. |

## Thread Context

This is a standalone post with no author continuation. The conversation search returned 37 posts, all replies; the author's own replies were short thanks. A Grok reply in the thread summarized the cards in Chinese with the same six points.

## Useful Replies

- @fraskey007 ([link](https://x.com/fraskey007/status/2129750327175885228)): most agent failures they debugged were not reasoning problems; the planner and the tool quietly disagreed about what "order" meant. An explicit ontology is a contract you can check.
- @_henrique_adams ([link](https://x.com/_henrique_adams/status/2129627383703703817)): same lesson; most agent failures come from the agent and the system meaning different things by the same word, like two meanings of "order".
- @james_frkn_carr ([link](https://x.com/james_frkn_carr/status/2129570573269565934)): ontology explains why agent demos work and rollouts do not; the model is fine, but the company has four definitions of "active customer" in four spreadsheets.
- @AgenticArmorLLC ([link](https://x.com/AgenticArmorLLC/status/2129654806407172516)): agents need the agreed definitions people argue over in meetings, in a form they can check, before acting on a result.
- @leofle ([link](https://x.com/leofle/status/2129646898902675569)): points to NVIDIA Auto-ontology, described as free and open source: [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology). The repo was not opened or evaluated for this note.
- @samjulien ([link](https://x.com/samjulien/status/2129789828992757896)): for a deep dive, chapter 3 of his own O'Reilly book Agentic GraphRAG ([book page](https://www.samjulien.com/agentic-graphrag/)).
- @KKathikes44598 ([link](https://x.com/KKathikes44598/status/2129918069015507389)): caveat: in the 1990s and 2000s large sums went into building "ontologies" that went nowhere.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Card: Ontology](https://pbs.twimg.com/media/HY29y9_bAAIVabT.jpg)  
Original URL: https://pbs.twimg.com/media/HY29y9_bAAIVabT.jpg

![Card: Things, Not Strings](https://pbs.twimg.com/media/HY29y94akAEn6MQ.jpg)  
Original URL: https://pbs.twimg.com/media/HY29y94akAEn6MQ.jpg

![Card: Triple](https://pbs.twimg.com/media/HY29y94bgAEjAdD.jpg)  
Original URL: https://pbs.twimg.com/media/HY29y94bgAEjAdD.jpg

![Card: Entity Resolution](https://pbs.twimg.com/media/HY29y99bEAA4EgN.jpg)  
Original URL: https://pbs.twimg.com/media/HY29y99bEAA4EgN.jpg

![Card: Open World Assumption](https://pbs.twimg.com/media/HY29y96bIAAQNKk.jpg)  
Original URL: https://pbs.twimg.com/media/HY29y96bIAAQNKk.jpg

![Card: Action Type](https://pbs.twimg.com/media/HY29y94aIAAUeim.jpg)  
Original URL: https://pbs.twimg.com/media/HY29y94aIAAUeim.jpg

[![NVIDIA/auto-ontology social preview](https://opengraph.githubassets.com/1/NVIDIA/auto-ontology)](https://github.com/NVIDIA/auto-ontology)  
Original URL: https://opengraph.githubassets.com/1/NVIDIA/auto-ontology (repository social preview, linked from a reply)

## Extracted Tip / Why Useful

Many agent failures are meaning problems, not reasoning problems. Before giving an agent data and write access, give it a shared, machine-readable vocabulary:
- Write down one definition for each business term (customer, order, active user) and make every tool and team use it, so the agent returns one defensible number instead of guessing.
- Give real-world things stable IDs and link facts to the ID, so retrieval does not confuse things that share a name.
- Store facts as subject-predicate-object statements with sources, so each fact can be queried, traced and retracted.
- Resolve duplicate records before counting or joining, and route uncertain matches to a human.
- Treat a missing fact as unknown unless the source is known to be complete; have the agent say "not in this source" and check the other source.
- Expose named, governed actions (with authorization, linked updates and notifications) instead of raw database writes.

**Caveats:**
- Big upfront ontology projects have a history of costing a lot and delivering little; start with the few terms your agents actually get wrong.
- The tools and book mentioned in replies were not evaluated here.

## Topics

- AI Agents
- Ontology and Knowledge Graphs
- Context Engineering
- Data Modeling
- Agent Tool Design
