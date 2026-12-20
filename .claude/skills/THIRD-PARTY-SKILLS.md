# Third-party skills copied here

These folders are plain copies so Claude Code loads them automatically from `.claude/skills/`. Re-copy them when upstream changes.

| Source | Commit | License | Skills copied |
|---|---|---|---|
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | aed9cfd | MIT (`LICENSE-gsap-skills`) | gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-plugins, gsap-react, gsap-frameworks, gsap-performance, gsap-utils |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 18e8440 | MIT (per its README) | react-best-practices, react-view-transitions |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | a14ac44 | BSD-3-Clause (`LICENSE-chrome-devtools-mcp`) | chrome-devtools, debug-optimize-lcp |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 82d613b | MIT (`LICENSE-emilkowalski-skills`) | animate, choreograph, interrupt-ui, gestures, improve-animations, review-animations, find-animation-opportunities, animation-vocabulary, fix-layout-shift, animation-performance, pick-ui-library |

## Left out on purpose (overlap)

From emilkowalski/skills:

- emil-design-eng, apple-design, ui-research, learn-taste, prototype, break-ui: general design and review skills already covered by impeccable, design-craft and ui-skills.
- write-swift, animate-expo, mobile-native: native and React Native work, not websites.
- ask-sonner: one toast library. ask-emil: a router over skills that are not all copied here.

From vercel-labs/agent-skills:

- web-design-guidelines: duplicates impeccable audit and ui-skills' accessibility skill.
- writing-guidelines: taste-copywriting covers copy.
- composition-patterns, react-native-skills: component-library and native work, not site builds.
- deploy-to-vercel, vercel-cli-with-tokens: they can run production deploys on their own. The Vercel connector covers deploy status instead.
- vercel-optimize: for cost tuning of a live project; add it later if a site needs it.

From chrome-devtools-mcp:

- a11y-debugging (ui-skills covers it), memory-leak, cookie and CLI skills (not needed for site builds).

## Chrome DevTools MCP

The repo's `.mcp.json` starts the server headless with a throwaway profile. Claude Code asks once before it trusts a project MCP server. It gives Lighthouse audits (accessibility, best practices, SEO) and performance traces with Core Web Vitals. On your own computer you can use the official plugin instead: `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp`, then `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`.

## Changed from upstream

- `animation-performance` has `disable-model-invocation: true`, so it runs only when you type `/animation-performance`. ui-skills' `fixing-motion-performance` covers the same ground automatically. It stays here because `gestures` links to it.
