# expo.dev homepage prototype

Single self-contained `index.html` (inline CSS and JS, Google Fonts Inter is the only
external request). Open it directly in a browser.

Same structural pattern as the current Expo marketing pages: sticky nav, badge and
hero, animated demo card, pipeline, alternating feature rows, CLI card, final CTA,
footer. The content is new.

## Content

Headline: "Mobile AI infrastructure to build beautiful apps"

Five pillars, in the order an agent moves through them:

1. Create  - skills, MCP, and evals
2. Test    - building blocks to test agentically
3. Run     - simulators and Mac machines, any time, at any scale
4. Deploy  - deployment infrastructure for Expo apps
5. Observe - monitoring your agents read and act on

## Illustrative details to verify before this goes anywhere public

Everything below is invented for the mockup:

- `npx expo agent run --task "..."` (the CLI surface does not exist)
- session id 8f3d21, build 4f2a91c, update 1f9c2a, PR #2213, issue #4821
- eval counts (24/24), step timings, 412 affected sessions, 99.98% crash free
- fleet tile mix (iPhone 16 Pro, iPad Pro 13, Mac M4) and their states

## Open wiring

- Both email forms validate and show an inline success state only. No endpoint.
- Nav links all point at on-page anchors.
- `hello@expo.dev` in the sub-CTA is a placeholder address.
