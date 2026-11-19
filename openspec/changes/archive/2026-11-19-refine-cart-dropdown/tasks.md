# Tasks

## 1. Server-rendered cart section

- [x] 1.1 Extract the line-item markup to `theme/snippets/cart-line-item.liquid`
  (accepts `item`; image, product title, variant title, line price, remove,
  quantity) and create `theme/sections/cart-dropdown.liquid` that renders the
  populated and empty states, total, and checkout with the existing
  `.cart-dropdown` root classes plus `data-cart-item-count`. Include a minimal
  schema with a name and no settings.
  - Verify: push the two files and request
    `/?section_id=cart-dropdown`; the response contains the panel, the current
    line items or the empty message, and shop-formatted prices.
- [x] 1.2 Render the new section from `theme/layout/theme.liquid` after
  `{% section 'header' %}`, delete the cart markup from `header.liquid`, and
  keep the inner structure the existing JavaScript targets.
  - Verify: `shopify theme push --path theme --store kubeko-dev.myshopify.com
    --theme 195275784486 --only layout/theme.liquid --only
    sections/cart-dropdown.liquid --only snippets/cart-line-item.liquid --only
    sections/header.liquid --nodelete`; desktop hover and mobile tap open the
    same panel as before, and the DOM contains exactly one `.cart-dropdown`.

## 2. Refresh path

- [x] 2.1 Replace `fetchAndUpdateCart()` / `updateCartDropdownContent()` with a
  single refresh that requests `/?section_id=cart-dropdown`, replaces the
  panel contents, and updates every `.cart-count` from
  `data-cart-item-count`.
  - Verify: in DevTools → Network, opening or changing the cart issues one
    `section_id=cart-dropdown` request and no `/cart.js` request; the panel
    updates without closing.
- [x] 2.2 Remove the page-load cart fetch, the global `window.fetch` wrapper,
  the document `submit` listener, and the `product:added` / `variant:change`
  listeners. Refresh instead on `cart:updated`, on quantity/remove success, and
  when the dropdown opens.
  - Verify: add a product from the PDP and confirm exactly one section request
    and one correct count update; no cart request fires on page load.

## 3. Cart presentation

- [x] 3.1 After the JS renderer is gone, remove the
  `additional_checkout_buttons` block from `sections/cart-dropdown.liquid` and
  refine the checkout button: keep the "CHECK OUT" label, use a 13px outlined
  treatment (transparent fill, 1px `#888888` border, `#444444` text) with the
  panel's inherited tracking, a 2px radius, and a 38px height. Hover inverts it
  to a `#555555` fill with white text and a matching border. Keep a labelled,
  commented solid-fill alternative in the same style block for quick comparison. Put the total label
  and amount in a right-aligned block that matches the desktop QUANTITY +
  stepper width, label on the left and amount on the right.
  - Verify: desktop and mobile dropdowns show exactly one checkout control, no
    Shop Pay / PayPal / Google Pay buttons, the label matches the panel's text
    spacing, TOTAL lines up with QUANTITY on desktop, and the button still
    submits to Shopify checkout.
- [x] 3.2 Keep the panel and line-item background opacities unchanged so the
  dropdown matches the other header menus, and give the control hovers a
  treatment that does not depend on what shows through the panel.
  - Verify: the panel background remains `rgba(254, 254, 254, 0.60)` with its
    backdrop blur, remove and quantity hovers invert to a `#555555` fill with
    white text and a matching border, the checkout button uses the same
    `#555555` hover, and line-item rows have no hover background.
- [x] 3.3 Align the line-item content and the stepper glyphs.
  - Verify: the `+` and `−` inks share the quantity value's vertical center.
- [x] 3.4 Replace the nested row cards with rows that share one 20px inset:
  remove the 5px panel inset, give rows a 20px inset, keep a 20px top and 10px
  bottom list inset, and give the footer and checkout button the same 20px
  inset so the total block realigns with the QUANTITY group.
  - Verify: row content, total, and button all sit 20px from the panel edges,
    the button stays 520px wide and 38px tall, the first row sits 20px below
    the panel top, the last row sits 10px above the footer, and the total and
    QUANTITY blocks share both edges.
- [x] 3.5 Match the dropdown's top offset to the other header menus, add 8px of
  top padding to the line-item text block, and lift the bottom controls 8px off
  the row's bottom edge.
  - Verify: the panel opens at 47px on mobile and 56px on desktop, matching the
    other dropdowns, the title/price move down without shifting the image, and
    Remove/stepper sit 8px above the row's bottom edge.
- [x] 3.6 Link the line-item image (not the whole row) to its product page.
  The image scales to 1.03 and gains a small shadow on hover and keyboard focus,
  and gains a thin outline on focus; the row itself stays non-interactive.
  - Verify: the image is a link to the product, the row and title remain
    non-interactive, the effect applies to the image only, the image is clipped
    by its 65×100 box, and Remove/quantity clicks still work without navigating.
- [x] 3.7 Remove the row background entirely and group the rows with 16px of
  spacing only.
  - Verify: `.cart-item` has no `background-color`, rows are 16px apart, every
    row sits 20px from the panel edges, the line price and stepper sit 10px
    inside the row's right content edge, the total amount takes the same 10px
    right inset, and hovering a row changes nothing. Revisit a highlight when
    the product image link is added.
- [x] 3.8 Give the empty-cart message 10px of vertical padding so it does not
  touch the panel edges now that the panel inset is gone.
  - Verify: the empty panel is 32px tall with 10px above and below the message.
- [x] 3.9 Outline the Remove and quantity controls with the checkout button's
  1px `#888888` border and 2px radius, and use the panel's `#444444` text color
  for the Remove label instead of pure black.
  - Verify: both controls keep their 28px height, Remove matches the other row
    text, and the borders read as buttons rather than text.
- [x] 3.10 Give the cart panel a soft shadow so its edge is visible on white
  pages without raising its opacity or adding a border.
  - Verify: the panel keeps `rgba(254, 254, 254, 0.60)` and its blur, the shadow
    is `0 8px 24px rgba(0, 0, 0, 0.10)` plus `0 1px 2px rgba(0, 0, 0, 0.06)`,
    and the empty and populated panels both show the edge.
  - The header menu panels are the same surface and are deferred to a follow-up
    change rather than broadening this cart delta.
- [x] 3.11 Give the Remove, quantity, and checkout controls the same visible
  keyboard focus outline as the image link, replacing the browser's default
  focus ring.
  - Verify: tabbing through the panel shows one thin `#444444` outline with 2px
    offset on every cart control, no orange browser-default ring appears, and
    the hover colors still transition because the buttons no longer use
    `transition: all`.
- [x] 3.12 Give the Remove and quantity buttons accessible names that include
  the product (and variant where it is not the default), keeping the visible
  labels short.
  - Verify: each Remove/`+`/`−` exposes a unique accessible name naming its
    product, the image link follows the same pattern, and the visible text is
    unchanged.

## 4. Line-item actions

- [x] 4.1 Delegate quantity and remove clicks on the `.cart-dropdown` root, and
  send the line's `data-line-item-key` as `id` to `/cart/change.js`.
  - Verify: with two separate lines for the same variant, removing one leaves
    the other intact; quantity and remove still work after a refresh replaces
    the panel contents.
- [x] 4.2 Carry the rendered section on the `/cart/change.js` response
  (`sections: 'cart-dropdown'`), paint the new quantity digit immediately, and
  serialize writes so rapid clicks keep their order.
  - Verify: one quantity change issues one request, the digit changes on the
    next frame, three rapid clicks end on the correct server quantity, and a
    failed latest request restores the previous digit.

## 5. Documentation

- [x] 5.1 Update the cart refresh contract in `openspec/config.yaml` from
  `/?section_id=cart-drawer` to `/?section_id=cart-dropdown`, update the stale
  `cart-drawer` refresh note in `theme/AGENTS.md`, and add the merchant-facing
  `CHANGELOG.md` entry, including the wallet buttons moving to checkout and the
  clearer checkout button.
  - Verify: `openspec validate refine-cart-dropdown --strict` passes, the
    changelog entry describes the visible improvements without code terms, and
    no repository doc still describes the cart as a `cart-drawer`.

## 6. Verification

- [x] 6.1 Desktop: empty and populated dropdown, decimal prices, total, add,
  quantity increase/decrease, remove, open/close, count badge visibility, header
  panel anchoring, and the single checkout button.
  - Start `shopify theme dev --path theme --store kubeko-dev.myshopify.com
    --theme 195275784486` and verify on the preview URL. If a saved section is
    served stale, touch the file or restart the dev server.
- [x] 6.2 Mobile: tap open/close, quantity and remove, count badge, checkout
  button, and layout at the mobile header height.
- [x] 6.3 Run `shopify theme check --path theme` (no new offenses) and
  `openspec validate refine-cart-dropdown --strict`; confirm the network panel
  shows no duplicate cart requests during add, quantity, and remove flows.
