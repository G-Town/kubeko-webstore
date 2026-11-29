# Design

## Context

See `proposal.md` for motivation and scope. The theme already has
`theme/sections/cart-dropdown.liquid`, `theme/snippets/cart-line-item.liquid`,
and a server-rendered cart-dropdown refresh contract, but it has no
`theme/templates/cart.json`. The shared line-item partial currently exposes the
line key and controls used by the dropdown, making it the natural starting point
for the page.

## Goals / Non-Goals

**Goals:**

- Add a conventional Online Store 2.0 cart template with a simple, readable
  cart section.
- Keep Liquid as the source of truth for initial cart-page markup.
- Reuse the existing line-item partial and preserve exact-line cart updates.
- Keep the dropdown interaction and Shopify-hosted checkout intact while adding
  a direct page path and page-only accelerated wallets.
- Make the first implementation easy to inspect and refine visually.

**Non-Goals:**

- A drawer architecture, cart recommendations, upsells, shipping estimator, or
  custom checkout UI.
- Reworking the existing dropdown refresh implementation.
- A full shared cart-component abstraction across every future cart surface.

## Decisions

### Use a JSON template with one main cart section

Add `templates/cart.json` that renders one dedicated cart section, such as
`sections/main-cart.liquid`. This follows the theme's existing JSON-template
pattern while keeping the initial page straightforward and merchant-editable.

Alternative considered: a Liquid `templates/cart.liquid` file. It would be
shorter, but it would not match the theme's Online Store 2.0 template structure
or provide a clean section-editor entry point.

### Reuse the existing line-item partial

The page will call `cart-line-item.liquid` for each line and add page-specific
wrappers, totals, and actions around it. This retains the established single
renderer requirement and avoids price, variant, and accessibility drift.

Alternative considered: a second page-specific line-item partial. It would make
the first page easier to style independently, but would immediately recreate the
duplicate-renderer problem the dropdown change removed.

### Prefer native HTML forms for page updates initially

Use standard cart forms and Shopify cart routes for the first page implementation
where possible. Add only the small amount of JavaScript needed for exact-line
controls, progressive enhancement, focus continuity, and an error state if the
chosen form structure cannot provide them. The page does not need the dropdown's
Section Rendering API contract to function.

Alternative considered: a fully asynchronous page that replaces the cart section
after every update. It could feel faster, but adds more state and duplicate
refresh concerns before the basic page design has been reviewed.

### Keep payment actions separate and conventional

Use one standard checkout form/action and render Shopify's accelerated checkout
block below it on the cart page. The dropdown keeps only `VIEW CART` and its
primary `CHECK OUT` action. This preserves the already-decided distinction
between compact header commerce and full cart payment options.

### Start with restrained styling

Use the existing typography, palette, spacing language, and responsive
breakpoints, with a centered content column and a clear two-part structure:
line items followed by subtotal and actions. The first pass should favor readable
hierarchy and standard controls over a highly bespoke composition so visual
decisions can be made from a working storefront.

## Risks / Trade-offs

- [Risk] The shared dropdown line-item partial may assume compact dropdown
  dimensions. → Keep page wrappers and page-specific layout styles outside the
  partial; only change the partial when behavior or shared semantics require it.
- [Risk] Shopify accelerated checkout markup can vary by enabled payment method.
  → Render Shopify's provided block without styling its internal third-party
  controls as if they were theme-owned markup.
- [Risk] Native form submission may reload the page after each update. → Accept
  this simple first-pass behavior unless inspection shows it harms usability;
  enhance only the page section in a focused follow-up task.
- [Risk] A cart page can expose assumptions in the dropdown partial, such as
  fixed row height. → Verify long titles, duplicate variants, decimal prices,
  empty state, and narrow mobile widths before considering the page complete.

## Migration Plan

1. Add the cart template and section, then preview `/cart` with empty and
   populated carts.
2. Add the dropdown link and page actions, then verify checkout and wallets in a
   Shopify preview.
3. If the first visual direction is not right, adjust the page section styles
   without changing the shared dropdown contract.

Rollback is deleting the cart template/section and removing the dropdown link;
the existing cart dropdown remains independently renderable.
