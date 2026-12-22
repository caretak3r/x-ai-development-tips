# Using the Free Open-Source fxtwitter API so AI Agents Can Read X Posts and X Articles

**Source:** [https://x.com/dotey/status/2134778081307173318](https://x.com/dotey/status/2134778081307173318)  
**Author:** @dotey  
**Date:** 2026-12-20 (America/New_York)  
**Found in:** likes  
**Docs:** [fxembed API Overview](https://docs.fxembed.com/api/introduction/) | [v2 OpenAPI Spec](https://api.fxtwitter.com/2/openapi.json)

## Original Text

> 如果你的 Agent 需要访问 Twitter 内容，包括 X Article 都可以，可以试试 fxtwitter API，开源免费，API 限制是每个 IP 地址每分钟 1000 次请求，普通用途足够了。
>
> 只要告诉你的 Agent 用 fxtwitter 请求即可。
>
> 相关文档：https://docs.fxembed.com/api/introduction/
>
> 顺便说一下，其实我本来都不知道还可以这么做，之前把 X 链接扔给 Antigravity，居然直接给我抓下来了，回头看了下会话历史，原来是主动用了 fxtwitter 的 API。
>
> 不过有的模型并不知道，可能需要主动说一下。

(Summary translation: If your agent needs to read X/Twitter content, including long-form X Articles, try the free open-source fxtwitter API. Rate limit is 1,000 requests per minute per IP, which is plenty for normal use. Just instruct your agent to fetch via fxtwitter, since some models do not think of it on their own. The author discovered this after seeing Antigravity automatically call `https://api.fxtwitter.com/<user>/status/<id>` in its session history.)

## Thread Context

- The attached screenshot shows Antigravity running `curl -sL "https://api.fxtwitter.com/eladgil/status/2133665154470683001" | head -c 100000`, parsing the returned X Article JSON (including cover image and inline images) into Markdown, and translating it cleanly without opening a browser.

## Useful Replies

- **@yunbao370** ([link](https://x.com/yunbao370/status/2134797524120559654)): Shared a key implementation detail: in your agent prompt or skill, explicitly instruct it to use the `/2/` v2 endpoint or hand it [https://api.fxtwitter.com/2/openapi.json](https://api.fxtwitter.com/2/openapi.json) so the model does not guess legacy v1 paths and miss newer fields like X Articles.
- **@AgiRay1015** ([link](https://x.com/AgiRay1015/status/2134799723919987015)): Noted a major limitation: fxtwitter does not support searching posts or users (those endpoints are unavailable), so it is for fetching known post/article URLs rather than discovery.
- **@Kim4dzn** ([link](https://x.com/Kim4dzn/status/2134797376154144964)): Pointed out that using fxtwitter avoids fragile headless-browser scraping that truncates long X posts and requires multi-step workarounds.
- **@zhang_baoqing** ([link](https://x.com/zhang_baoqing/status/2134794590964326656)): Warned that third-party X API proxies can be shut down unexpectedly, citing another paid proxy that had just been taken offline.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Screenshot of Antigravity fetching an X Article via api.fxtwitter.com and rendering Markdown](https://pbs.twimg.com/media/HaBBAyPW0AAK3FU.jpg)  
Original URL: https://pbs.twimg.com/media/HaBBAyPW0AAK3FU.jpg

## Extracted Tip / Why Useful

- When building a lightweight agent workflow or skill that only needs to read known X post or X Article URLs (without full X OAuth or browser scraping), you can point the agent at the open-source `api.fxtwitter.com` endpoint (1,000 req/min/IP).
- Include the v2 path (`/2/`) or the OpenAPI spec URL (`https://api.fxtwitter.com/2/openapi.json`) directly in your agent instructions so models do not fall back to older v1 endpoints that omit X Article fields.

**Caveats:**
- `fxtwitter` only resolves known post/article URLs; search for posts and users is unavailable.
- As an unofficial third-party proxy, availability and rate limits are not guaranteed long-term; use official X APIs or MCP connectors when you need search, authenticated data (bookmarks, likes, DMs), or production SLAs.

## Topics

- Coding Agents and Developer Tooling
- Web Fetching and APIs
- Context Engineering and Agent Skills
