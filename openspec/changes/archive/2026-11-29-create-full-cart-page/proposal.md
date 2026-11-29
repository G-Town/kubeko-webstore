# Proposal

## Why

The storefront currently has a server-rendered cart dropdown but no standalone
`/cart` template, even though the shared `cart-line-item` partial and cart
section-rendering contract were established for that next step. A full cart
page gives shoppers a persistent place to review and edit their cart, while
keeping the compact header dropdown focused on discovery and a clear path into
the cart.

## What Changes

- Add the missing standalone Shopify cart page at `/cart`, using the existing
  shared `cart-line-item` Liquid partial rather than introducing another
  line-item renderer.
- Render populated and empty cart states with server-rendered Liquid markup,
  including line details, exact-line quantity/remove actions, subtotal, and a
  Shopify-hosted checkout action.
- Add a `VIEW CART` link directly above `CHECK OUT` in the existing cart
  dropdown.
- Keep the header cart trigger as its existing click/hover button and preserve
  the cart dropdown refresh contract.
- Move accelerated wallet buttons out of the dropdown and include the
  accelerated wallet controls on the standalone cart page.
- Establish responsive, accessible cart-page behavior for desktop and mobile,
  including usable controls, keyboard focus, empty-cart handling, and no
  horizontal overflow on narrow screens.
- Record any required cart-page JavaScript or Liquid changes without changing
  the Shopify-hosted checkout experience.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `cart`: extend the cart contract from the dropdown to the standalone cart
  page, including shared line-item rendering, page actions, the `VIEW CART`
  dropdown path, Shopify checkout submission, and accelerated wallet controls
  on the page only.

## Impact

- `theme/templates/cart.json` or the theme's cart template structure, if needed
  for the Online Store 2.0 page entry point.
- New or updated cart section/snippet files for the standalone page.
- `theme/sections/cart-dropdown.liquid` for the `VIEW CART` link.
- `theme/sections/header.liquid` only where the existing trigger coordination
  must recognize the added link; the trigger interaction itself remains
  unchanged.
- Cart-page CSS and JavaScript, with the existing custom Liquid/hand-written
  JavaScript architecture and cart refresh contract preserved.
- Shopify's accelerated checkout/payment widgets on the cart page; no new
  dependencies.

## Non-goals

- Changing the header cart trigger from click/hover behavior.
- Replacing the cart dropdown with a drawer or redesigning header overlays.
- Moving checkout off Shopify-hosted checkout or changing checkout settings.
- Adding customer accounts, multi-language or multi-market support, or a theme
  build system.
- Removing or rewriting the dead `cart-drawer` code in `assets/base.js`.
- Broad CSS extraction or unrelated header/menu modernization.
