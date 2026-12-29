# The Minimal Agent Stack: Frontier Model, CLIs as Tools, Sandbox Control Plane

**Source:** [https://x.com/rakyll/status/2137662545402212680](https://x.com/rakyll/status/2137662545402212680)  
**Author:** @rakyll  
**Date:** 2026-12-28 (America/New_York)  
**Found in:** likes

## Original Text

> The current stack, everything else disappeared into thin air:
> - Frontier model or coding agent
> - CLIs as tools, very few skills, rarely MCP
> - Sandboxing control plane exposed as tools

## Thread Context

- Single post with no continuation from the author. About 48 posts in the conversation were read (more exist).

## Useful Replies

- **@manca1** ([link](https://x.com/manca1/status/2137688411125547282)): Deleted 95% of their skill files and cut AGENTS.md from about 2,000 lines to about 300, with better outcomes.
- **@piyushhcodes** ([link](https://x.com/piyushhcodes/status/2137877060710473776)) and **@emptyeyesooo** ([link](https://x.com/emptyeyesooo/status/2137782435853000725)): CLIs work well as tools because models have already seen their help and man pages in training and you skip schema bloat; a new MCP tool schema starts from zero.
- **@joonas** ([link](https://x.com/joonas/status/2137753851340231132)): Counterpoint: MCP has added capabilities most CLIs do not provide.
- **@tah_zem** ([link](https://x.com/tah_zem/status/2137868359622644017)): With a thin harness it becomes easy to send routine tool calls to a cheap model and keep the frontier model for planning.
- **@PIRLO_JIANG** ([link](https://x.com/PIRLO_JIANG/status/2137674762730311778)) (in Chinese, paraphrased): Once the sandbox control plane is a tool, the remaining design choices are treating the workspace as persistent state that can be snapshotted or forked, compute as swappable microVMs attached per tool call, and the two latencies of attaching compute and handing off between calls.
- **@yossiamar_cto** ([link](https://x.com/yossiamar_cto/status/2137839305057796218)): Giving an agent a terminal is easier to approve when it must stay inside a fenced sandbox.
- **@MaybushSha16067** ([link](https://x.com/MaybushSha16067/status/2137665903701499978)): Some popular coding agents run directly in the user's environment with host access and no sandbox, which is a different mindset from sandbox-first setups.

## Media

No images or videos in the post or the useful replies.

## Extracted Tip / Why Useful

- Keep the agent stack thin: a strong model or coding agent, existing CLIs as the main tools, a handful of skills, MCP only where it adds something, and sandbox lifecycle operations exposed as tools.
- Prune instructions aggressively; a short AGENTS.md often beats a long one.
- Prefer CLIs the model already knows; weigh MCP case by case where it offers capabilities a CLI does not.
- Design the sandbox as persistent workspace state plus swappable compute, so agents can snapshot, fork, and resume.

**Caveats:**
- This is a personal stack statement, not a benchmark. The CLI versus MCP preference is debated in the replies.

## Topics

- Coding Agents and Workflows
- Agent Harness Engineering
- Sandboxing and AI Security
- MCP and Tooling
