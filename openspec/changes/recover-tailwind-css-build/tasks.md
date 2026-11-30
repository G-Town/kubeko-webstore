# Tasks

## 1. Recover the build inputs

- [ ] 1.1 Add root-level package metadata and a lockfile that pin Tailwind CSS v3.4.17, then verify the installed CLI reports that exact version.
- [ ] 1.2 Add `tailwind.config.js` with content paths for Liquid, JSON, and JavaScript theme sources; verify representative utilities from templates, sections, snippets, and scripts appear in a temporary build.
- [ ] 1.3 Add `.gitignore` entries for dependency and temporary comparison output directories; verify `git status` does not list generated dependencies or comparison CSS.

## 2. Establish a safe generation workflow

- [ ] 2.1 Add build scripts that compile `theme/assets/main.css` to an ignored comparison path by default and write `theme/assets/index.css` only through an explicit production command; verify each command writes only its intended target.
- [ ] 2.2 Document dependency installation, comparison generation, runtime generation, and rollback steps; verify every documented command runs from the repository root.

## 3. Reconcile the existing runtime stylesheet

- [ ] 3.1 Generate the first comparison stylesheet and inventory meaningful differences from `theme/assets/index.css`; verify each difference is classified as generated formatting, a missing scanned utility, or authored CSS without a source file.
- [ ] 3.2 Add narrowly scoped content configuration, safelist entries, or authored source rules required to preserve the current stylesheet; verify a regenerated comparison has no unexplained functional differences.
- [ ] 3.3 Run the explicit runtime build to regenerate `theme/assets/index.css`; inspect the diff and verify its Tailwind banner remains v3.4.17.

## 4. Verify the recovered pipeline

- [ ] 4.1 Run the CSS build commands, `shopify theme check --path theme`, and `git diff --check`; verify no generated dependency or temporary comparison file is tracked.
- [ ] 4.2 In the Shopify development preview, compare the recovered stylesheet with the prior runtime asset on desktop and mobile, checking header, menus, cart, product pages, collections, and responsive utility layouts for visual regressions.
