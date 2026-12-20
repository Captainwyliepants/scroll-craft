# Third-party skills copied here

These folders are plain copies so Claude Code loads them automatically from `.claude/skills/`. Re-copy them when upstream changes.

| Source | Commit | License | Skills copied |
|---|---|---|---|
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | aed9cfd | MIT (`LICENSE-gsap-skills`) | gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-plugins, gsap-react, gsap-frameworks, gsap-performance, gsap-utils |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 82d613b | MIT (`LICENSE-emilkowalski-skills`) | animate, choreograph, interrupt-ui, gestures, improve-animations, review-animations, find-animation-opportunities, animation-vocabulary, fix-layout-shift, animation-performance, pick-ui-library |

## Left out on purpose (overlap)

From emilkowalski/skills:

- emil-design-eng, apple-design, ui-research, learn-taste, prototype, break-ui: general design and review skills already covered by impeccable, design-craft and ui-skills.
- write-swift, animate-expo, mobile-native: native and React Native work, not websites.
- ask-sonner: one toast library. ask-emil: a router over skills that are not all copied here.

## Changed from upstream

- `animation-performance` has `disable-model-invocation: true`, so it runs only when you type `/animation-performance`. ui-skills' `fixing-motion-performance` covers the same ground automatically. It stays here because `gestures` links to it.
