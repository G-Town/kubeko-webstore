# Design

## Context

See `proposal.md` for motivation. `theme/assets/main.css` is an authored
Tailwind v3-style input: it imports Adobe Fonts, declares the three v3 Tailwind
layers, and contains custom CSS with `@apply`. `theme/assets/index.css` is the
only stylesheet loaded by `theme/layout/theme.liquid:46`; its banner identifies
Tailwind CSS v3.4.17, but its source configuration and build tooling are absent.

## Goals / Non-Goals

**Goals:**

- Make the existing Tailwind build reproducible from committed inputs.
- Establish a reviewable comparison before any generated file replaces the
  current runtime stylesheet.
- Keep authored CSS, generated CSS, dependencies, and build instructions clear
  to future theme contributors.

**Non-Goals:**

- Updating to Tailwind v4.3.
- Rewriting sections, snippets, or inline style blocks to use utilities.
- Removing custom CSS simply because it is not generated.

## Decisions

### Recover Tailwind v3.4.17 before considering a framework upgrade

Pin the CLI to v3.4.17, the version identified by the current generated asset.
This gives the recovery work a known visual target and keeps framework migration
differences out of the comparison.

Tailwind v4.3 remains a later, independent migration. It changes directives,
configuration, and several generated utility behaviors, so it cannot show
whether a comparison difference came from missing historical source or an
intentional framework change.

### Use the Tailwind CLI with a root-level package manifest

Add a minimal root `package.json`, lockfile, and `tailwind.config.js`. The
configuration scans `theme/**/*.liquid`, `theme/**/*.json`, and
`theme/**/*.js`, including the source file itself where required for `@apply`.
The CLI is sufficient for the surviving v3 input; do not add PostCSS plugins
unless the recovered build proves they are needed.

Alternative considered: edit the live `index.css` until a new build matches.
That would make the generated artifact the source again and cannot establish
which rules are intentional.

### Build comparisons outside the Shopify asset tree

The normal recovery build writes to an ignored temporary location outside
`theme/assets/`, such as `tmp/tailwind/index.recovered.css`. The storefront
continues to load the committed `theme/assets/index.css` until the comparison
has been reviewed. A separate explicit production build writes the verified
output to that runtime asset.

This avoids accidentally uploading a comparison artifact with the theme and
makes the first replacement an intentional, reviewable step.

### Reconcile source ownership before replacing the runtime asset

Compare the recovered output with the current `index.css` by separating:

- expected generated differences such as formatting and source-order changes;
- missing utility rules caused by dynamic or unscanned class names;
- authored custom rules that only exist in the current generated file.

Add a documented safelist only for utilities whose names are constructed at
runtime. Move intentionally authored missing rules into `main.css` or another
clearly named authored CSS file imported from it. Do not discard a rule solely
because it cannot be generated until its storefront effect has been reviewed.

## Risks / Trade-offs

- [A dynamic class is absent from the recovered output] → identify it from the
  comparison and add a narrow safelist with an explanatory comment.
- [The current generated asset contains undocumented hand edits] → preserve
  them in authored source before generating the replacement asset.
- [A build command overwrites the live stylesheet prematurely] → make the
  comparison output the default command and reserve the runtime-output command
  for the final, verified task.
- [The local Node version cannot run the pinned CLI] → document the required
  Node version and stop before changing runtime CSS until the toolchain runs.

## Migration Plan

1. Commit the build inputs and generate a temporary comparison stylesheet.
2. Reconcile every meaningful difference with the current runtime stylesheet.
3. Generate and review the replacement `theme/assets/index.css`.
4. Test the loaded CSS in the Shopify development preview at desktop and mobile
   widths.

Rollback restores the previously committed `theme/assets/index.css`; no theme
configuration or Shopify deployment changes are part of this work.
