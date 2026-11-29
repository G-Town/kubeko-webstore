# Tasks

## 1. Cart template and server-rendered structure

- [x] 1.1 Add `theme/templates/cart.json` with a single dedicated cart section and verify Shopify resolves `/cart` to that template in the theme preview.
- [x] 1.2 Add the main cart Liquid section with populated and empty states, shared `cart-line-item` rendering, money filters, subtotal, standard checkout form, and accessible headings; verify empty and populated carts render without Liquid/theme-check errors.
- [x] 1.3 Add the simple cart-page layout and responsive styles using existing typography, palette, and breakpoints; verify the page has no horizontal overflow at 320px and remains readable on desktop.

## 2. Cart-page actions and payment controls

- [x] 2.1 Add exact-line quantity and remove controls for the cart page, preserving the existing line key contract; verify changing and removing lines works when two lines share the same variant.
- [x] 2.2 Add the cart-page update/error and keyboard-focus behavior required by the spec; verify failed updates do not leave an unconfirmed subtotal and focus remains usable after a successful update.
- [x] 2.3 Render Shopify accelerated checkout controls on the populated cart page and keep them absent from the dropdown; verify the standard checkout action and each available wallet reach Shopify's expected destination in preview.

## 3. Dropdown path and shared behavior

- [x] 3.1 Add `VIEW CART` immediately above `CHECK OUT` in `theme/sections/cart-dropdown.liquid`, linking with `routes.cart_url`; verify it appears only for a populated cart and does not change the click/hover trigger behavior.
- [x] 3.2 Verify the dropdown continues to use the shared line-item partial and existing Section Rendering API contract after the cart-page additions; inspect the rendered markup and confirm no browser-generated line-item renderer was introduced.

## 4. Integration verification

- [x] 4.1 Run `shopify theme check --path theme` and `openspec validate create-full-cart-page --strict`; resolve any new findings.
- [x] 4.2 In the Shopify theme preview, verify empty and populated `/cart` states, decimal money values, quantity changes, removal, duplicate-variant lines, checkout, accelerated wallets, `VIEW CART`, desktop/mobile layout, keyboard navigation, and the unchanged dropdown refresh behavior.
