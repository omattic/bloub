# Agent Runbook

## Local Setup

```bash
corepack enable
corepack prepare pnpm@11.17.0 --activate
pnpm install --frozen-lockfile
```

## Checks

```bash
pnpm test
pnpm build
```

## Local Development

```bash
pnpm dev
```

Then open:

```text
http://localhost:5190
```

## W7S Deployment

Deployment runs from GitHub Actions on pushes to `main`:

```text
.github/workflows/deploy.yml
```

The workflow installs dependencies, runs tests, builds `dist`, assembles `.w7s-deploy`, and deploys with `w7s-io/w7s-cloud@v1`.

Live URL:

```text
https://omattic.w7s.cloud/bloub/
```
