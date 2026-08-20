# Agent State

## Current State

`bloub` is an Omattic fork of `jeremy-prt/bloub`, cloned at `/home/gnu/bloub`.

Current repository facts:

- Remote: `git@github.com:omattic/bloub.git`
- Upstream source: `https://github.com/jeremy-prt/bloub`
- Branch: `main`
- Telegram topic: `bloub` topic `17288`
- App framework: Vue 3, Vite, TypeScript, Tailwind CSS
- W7S URL: `https://omattic.w7s.cloud/bloub/`

## Current Priority

Deploy the static Vite app through W7S from the Omattic fork.

## Upstream PRs

- `https://github.com/jeremy-prt/bloub/pull/13` proposes the portable W7S workflow, `w7s.json`, relative Vite base, and README instructions to the upstream repo.

## Known Issues

- No custom domain has been configured.
- The app uses relative Vite asset paths so it can run from the W7S default `/bloub/` path.
