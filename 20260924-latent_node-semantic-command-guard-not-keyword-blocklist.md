# Guard Agent Commands by Intent, Not Keywords

**Source:** [https://x.com/latent_node/status/2103047414865363040](https://x.com/latent_node/status/2103047414865363040)  
**Author:** @latent_node  
**Date:** 2026-09-24 (America/New_York)  
**Found in:** likes

## Original Text

> Agent tried 7 ways to delete a build folder: rm -rf, rm+rmdir, rm -r, find -delete, python shutil.rmtree, two mv commands. All 7 blocked by Decider 1's guard. A keyword blocklist on "rm" would have missed the Python and mv versions.

## Thread Context

Short observation about a guard called "Decider 1". The product itself was not looked up.

Thread fetch: conversation search returned 0 replies (the post shows 1 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Extracted Tip / Why Useful

The agent tried rm -rf, rm plus rmdir, rm -r, find -delete, Python shutil.rmtree and two mv commands. A keyword blocklist on "rm" would have missed the Python and mv versions. Guard by what the action does (destructive effect on a path), not by the command string.

**Caveats:**
- Single anecdote with 2 likes; no detail on how the guard decides.

## Topics

- AI Security
- Agent Guardrails
- Shell Safety
- Coding Agents
