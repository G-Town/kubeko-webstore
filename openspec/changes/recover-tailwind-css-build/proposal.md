# Proposal

## Why

The storefront loads `theme/assets/index.css`, a 51 KB Tailwind CSS v3.4.17
build, but the repository has no committed package manifest, Tailwind config,
PostCSS config, or build command. `theme/assets/main.css` is a 5.5 KB surviving
Tailwind input file with `@tailwind` and `@apply` directives, so the theme's
current stylesheet cannot be reproduced safely and has instead been edited by
hand.

## What Changes

- Recover a local, pinned Tailwind CSS v3 build configuration from the surviving
  `main.css`, generated `index.css`, and the utility classes used throughout the
  theme.
- Add a documented build command that scans the Liquid, JSON, and JavaScript
  theme sources and writes a generated stylesheet to a comparison location.
- Establish a source-of-truth split: authored CSS remains in source files while
  the generated stylesheet remains the runtime asset loaded by
  `theme/layout/theme.liquid`.
- Compare the recovered build output with the current `index.css` and identify
  generated or hand-edited rules that need intentional source ownership before
  replacing the live stylesheet.
- Preserve the current storefront appearance throughout the recovery work.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

This is build tooling and source-ownership work; it does not change a
customer-facing behavior contract, so the change declares `skip_specs: true`.

## Impact

- New root-level JavaScript package metadata, Tailwind configuration, and build
  scripts.
- `theme/assets/main.css` as the recovered authored input and
  `theme/assets/index.css` as the generated runtime output.
- Project documentation describing how to install dependencies, build CSS, and
  verify that generated output preserves the live theme.

## Non-goals

- A visual redesign or broad CSS refactor.
- Replacing existing section-scoped styles or changing Liquid utility classes.
- Upgrading Tailwind beyond v3.4.17 while recovering the existing build.
- Publishing, deploying, or changing Shopify theme configuration.

## Recorded findings

`main.css` is not loaded by the theme; `theme/layout/theme.liquid:46` loads
only `index.css`. The source file contains Tailwind directives and `@apply`
rules, while `index.css` carries the Tailwind v3.4.17 banner. No build
configuration files are present in the repository. The later style-organization
work belongs in a separate change after this build is reproducible.
