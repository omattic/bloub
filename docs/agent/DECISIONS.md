# Agent Decisions

## Use Omattic Fork For W7S

W7S deploys from `omattic/bloub`, which is an Omattic fork of `jeremy-prt/bloub`.

Rationale: W7S deploy authorization follows the GitHub repository that runs the action, so the deployable copy should live under the Omattic organization.

## Use Relative Vite Base

Vite is configured with `base: './'`.

Rationale: W7S default routing serves this repo at `/bloub/`, so relative asset URLs avoid broken `/assets/...` references without requiring a custom domain.
