# 0002: Use UI SDK as the shadcn base

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

shadcn/ui components in the web app were generated on Base UI (`@base-ui/react`, style `base-luma`). shadcn 4.24 adds UI SDK (`@ui-sdk/react` and `@ui-sdk/core`) as a base. The Next.js core is moving to the same base, and the public component APIs should stay aligned.

## Decision

`apps/web/components.json` uses style `ui-sdk-luma`. Button, card, toggle and toggle group are the shadcn UI SDK registry components. `@base-ui/react` is not a dependency. The olive tokens in `@repo/ui` stay the theme; the default neutral variables from the style index are not copied into `globals.css`. `@layer ui-sdk` stays first in that file.

## Alternatives considered

Hand-porting each Base UI wrapper to UI SDK primitives would drift from the registry the CLI installs later. Keeping Base UI would leave this core on a base the Next.js core is leaving.

## Consequences

New components should be added with shadcn 4.24 or newer so they resolve the `ui-sdk` base. `render` is still how a component renders a different element. UI SDK's `onClick` can receive action details and, when it returns a promise, marks the button pending.
