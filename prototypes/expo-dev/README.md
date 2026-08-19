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

## Deploying to EAS Hosting

This folder is a deploy-ready static site: `dist/index.html` is the whole page, and
`app.json` is the minimal Expo config EAS Hosting needs. Run these from this folder
on a machine that can reach the Expo API:

```
npx eas-cli@latest login
npx eas-cli@latest init      # links the Expo project, writes extra.eas.projectId
npx eas-cli@latest deploy --prod
```

`eas deploy` reads `dist` by default, so no `--export-dir` is needed. Drop `--prod`
to get a preview URL instead of the production alias, or use `--alias <name>` for a
named preview.

There is no build step. `dist/index.html` is hand-written and self-contained, so
`npx expo export` is not part of this flow. Edit the file and re-run `eas deploy`.

Note: this could not be deployed from the Claude Code session that wrote it. That
sandbox's egress policy denies `api.expo.dev` (403 on CONNECT), so `eas` cannot
reach Expo from there regardless of credentials.
