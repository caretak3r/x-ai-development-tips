# Eight Anti-Patterns of AI Code Slop

**Source:** [https://x.com/rahulj51/status/2092435246675575044](https://x.com/rahulj51/status/2092435246675575044)  
**Author:** @rahulj51  
**Date:** 2026-08-25 (America/New_York)  
**Found in:** likes

## Original Text

> It's probably time to be more specific about slop anti-patterns in code and define how slop manifests exactly (assuming functionally working code). 
>
> From what I have seen, 
>
> 1. Over engineering. This is probably the biggest. Unnecessary logical layers and abstractions everywhere. Overly verbose. 
>
> 2. Inconsistencies. Using multiple different patterns for common concerns like auth/logging/metrics etc in different parts of the codebase. Or inconsistent UI components. Inconsistent naming. 
>
> 3. Over-granularity. Too many files, too many modules. 
>
> 4. Test slop. Excessive tests trying to cover weird edge cases. Or complex test  fixtures. 
>
> 5. Correctness bugs. Partially or incorrectly implemented features because of hallucinations or operator oversight. 
>
> 6. Release overengineering. Fixation with backwards compatible, 'safe' releases leading to complex migration paths, schemas etc. 
>
> 7. ...

*(Excerpt. Open the source link for the full post.)*

## Thread Context

@rahulj51 lists how slop shows up in functionally working code and asks what else belongs.

Thread fetch: conversation search returned 0 replies (the post shows 36 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Extracted Tip / Why Useful

Review AI output for: 1) over-engineering and needless abstraction layers; 2) inconsistent patterns for auth, logging, metrics, UI and naming; 3) too many files and modules; 4) test slop (weird edge-case tests, complex fixtures); 5) correctness bugs from hallucination or oversight; 6) release over-engineering (backward-compat migrations); 7) security obsession that makes systems undebuggable; 8) fixing every trivial AI code-review comment.

Use the list as a review checklist or as instructions in your agent config.

**Caveats:**
- Opinion from one engineer; no replies could be read.

## Topics

- Code Quality
- Code Review
- Best Practices
- Coding Agents
