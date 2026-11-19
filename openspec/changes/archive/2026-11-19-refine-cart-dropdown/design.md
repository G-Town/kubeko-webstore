# Design

## Context

See `proposal.md` - Why. The current dropdown markup lives inside
`theme/sections/header.liquid` (`447-509`) and is rebuilt by
`updateCartDropdownContent()` (`1276-1381`). `theme/layout/theme.liquid:79`
renders the header with `{% section 'header' %}`; no section is rendered inside
another section. `theme/sections/header.liquid` has no `{% schema %}` block.

Live cart mutation paths observed:

- Add to cart: `theme/assets/product.js:744-760` posts to `/cart/add.js`, then
  dispatches `cart:updated` on `document`.
- Quantity and remove: the header dropdown posts to `/cart/change.js`
  (`header.liquid:1411-1438`).
- `base.js`'s `cart-drawer` element and `/?section_id=cart-drawer` refresh are
  unreachable: no template renders `<cart-drawer>`.
- `header.liquid` listens for `product:added` and `variant:change`, which
  nothing dispatches, and additionally refreshes through a global `window.fetch`
  wrapper and a document `submit` listener.

## Goals / Non-Goals

**Goals**

- One Liquid source for cart line items, shared between the dropdown and the
  future cart page.
- One refresh path: the Section Rendering API, with the item count carried in
  the rendered markup.
- Keep the dropdown's rendered appearance and open/close behavior unchanged.

**Non-Goals**

- Changing the dropdown design, panel width, or anchoring.
- Building the cart page or drawer, or removing the dead `base.js` cart-drawer
  code.
- Moving cart JavaScript out of the header section.

## Decisions

### Render the dropdown from a dedicated layout-level section

Add `theme/sections/cart-dropdown.liquid`, rendered from
`theme/layout/theme.liquid` immediately after `{% section 'header' %}`, and
delete the cart markup from `header.liquid`.

- Shopify does not allow `{% section %}` inside another section, so the cart
  cannot be a child section of the header.
- The Section Rendering API returns only this section's HTML on refresh, rather
  than the whole header and its menus.
- The section can later be reused by the cart page work, and it matches the
  section-rendering refresh pattern already described in the project constraints.
- The section root keeps the `.cart-dropdown` class, so the existing header
  trigger/open/close JavaScript and the panel's `site-header` anchoring
  requirements keep working. The root also exposes `data-cart-item-count`.

Alternatives considered:

- *Re-render `/?section_id=header` and extract `.cart-dropdown`* - fewer files,
  but every cart change re-renders the entire navigation and mobile menu, and the
  cart stays coupled to the header section.
- *Keep the JS renderer and share only a line-item snippet* - leaves two
  renderers and the price drift, and the cart page would inherit the same
  problem.

### Refresh with one section request and read the count from the markup

Replace `fetchAndUpdateCart()` / `updateCartDropdownContent()` with a single
`refreshCartDropdown()` that requests `/?section_id=cart-dropdown`, parses the
response, replaces the contents of the existing `.cart-dropdown` root, and reads
`data-cart-item-count` to update every `.cart-count` indicator.

- One request per change instead of `/cart.js` plus DOM generation.
- The rendered HTML and the count cannot disagree.
- Removing the page-load fetch is a performance win; the server-rendered page is
  already correct.

The root element is not replaced, only its contents, so the panel stays open,
keeps its `hidden` state, and keeps its position. Because the section is rendered
in the layout, a minimal `{% schema %}` with a name and no settings is included
so the section is well-formed for the theme editor; `header.liquid` has no
schema, so a schema-less section also renders, but the name makes the section
identifiable.

### Quantity and remove: one round trip with an optimistic digit

Line-item actions send `sections: 'cart-dropdown'` with the `/cart/change.js`
POST and paint the returned `sections['cart-dropdown']` markup, so a quantity
change or remove is one request instead of a POST followed by a section GET.

- The quantity digit updates immediately on click; the server render reconciles
  the line price and total when the response lands.
- Writes are queued in click order and only the latest response repaints the
  panel, so rapid clicks cannot paint an older cart over a newer one.
- If the latest request fails, the optimistic digit reverts to the previous
  value. Skipped older requests do not revert, because a newer action owns the
  display.

### Refresh from explicit cart events, not a global fetch wrapper

- Refresh after a successful quantity change or remove in the dropdown.
- Refresh when the dropdown opens.
- Listen for `cart:updated`, which `product.js` dispatches after a successful
  add-to-cart.

Remove the `window.fetch` wrapper, the document `submit` listener, the
`product:added` listener, the `variant:change` listener, and the page-load
`fetchAndUpdateCart()` call. This removes the double/triple refresh that occurs
today when `product.js` adds an item.

Risk accepted: an add-to-cart path that does not dispatch `cart:updated` would
not refresh immediately. Evidence says the only live path is `product.js`; the
refresh-on-open behavior covers any gap, and the global fetch wrapper is too
broad a fix to keep.

### Delegate line-item actions and use the line key

Attach `click` listeners once to the `.cart-dropdown` root and resolve
`.quantity-adjust` / `.remove-item` targets with `closest()`. Read the line key
from `data-line-item-key` and send it as `id` to `/cart/change.js`.

- Delegation survives the section-content replacement, removing the per-render
  `querySelectorAll` rebinding.
- `item.key` addresses the exact line; the current `variant_id` path updates the
  first line with that variant when the same variant appears on multiple lines.

### Retain existing money formatting

Keep `money_without_trailing_zeros` for line prices and totals, matching the
current Liquid render. Retaining it avoids a visual change and keeps Shopify's
shop currency, symbol, and grouping; the JS copy's hardcoded `$` and
`toFixed(0)` rounding are removed.

### Remove accelerated checkout buttons and refine the checkout button

Remove the `additional_checkout_buttons` /
`content_for_additional_checkout_buttons` block from the dropdown. On this store
it renders the `shopify-accelerated-checkout-cart` widget with Shop Pay, PayPal,
and Google Pay, which measured 106px tall inside the panel. Its typography and
internal layout are controlled by Shopify's component, so it cannot be matched
reliably with the theme's type scale, and the checkout page already shows the
same payment options.

Keep the primary button at 13px with the site's inherited letter spacing (the
earlier positive-tracking experiment was removed), an outlined treatment
(transparent fill, 1px `#888888` border, `#444444` text, 2px radius), and a 38px
height on both breakpoints. Hover inverts it to a `#555555` fill with white text,
and the border follows the fill so the outline does not leave a lighter rim
around the dark state.
Keep the "CHECK OUT" label: Shopify's own cart uses the verb form, and
"checkout" is the noun.

The section also carries a commented solid-fill alternative in the same `{%
style %}` block (dark `#444444` background, white text, `#555555` hover). Both
variants are labelled so they can be swapped by commenting one block and
uncommenting the other, which makes the comparison a one-step edit instead of a
rewrite.

Lay out the total as a right-aligned 154px block that mirrors the desktop
QUANTITY + stepper group: TOTAL sits on the left of that block and the amount on
the right, so TOTAL lines up with QUANTITY while the amount sits 10px inside the
panel edge, level with the stepper's right edge. Below `md` the QUANTITY label is
hidden, so the total block falls back to its natural width.

Give the line-item rows a single 20px inset. The old layout nested a 10px row
card inside a 5px panel inset inside a 15px footer inset, which produced
5/10/15/20px horizontal values that read as accidental. The rows now sit 20px
from the panel edges, and the footer and checkout button share the same 20px
inset, so the total block aligns with the QUANTITY group. The list keeps a 20px
top inset, a 10px bottom inset, and the rows are separated by 16px. Sixteen is
the middle ground between the original 8px gap, which felt cramped, and the 28px
spacing the old row padding produced. The gap is applied on the list wrapper
rather than as row margins. The top inset
matches the side and footer insets at 20px, so the panel has equal breathing room
on all four sides; only the gap between the last row and the footer stays at
10px, because the footer adds its own 20px inset above the total.

Remove the line-item hover background. The row is not a link or button, so
highlighting the whole row suggested a click target that does not exist. Only
the Remove and quantity controls keep hover fills.

The rows carry no background fill at all. A per-row tint was tried in white and
then in dark: the white tint disappeared over light pages, and the dark wash,
while it stayed visible, read as a card surface that competed with the outlined
controls and made the list feel boxed. The rows are grouped by 16px of spacing
alone, so the image, title, price, and controls do the visual work. The image
link gets the highlight instead: a hover/focus effect on the image rather than
the whole row, so only the interactive target lights up. The `+` and `−` glyphs
still get a 1px upward nudge so their inks share the quantity value's center
line.

Add a soft elevation to the panel. The 60% white surface is nearly the same value
as a white page — roughly 254.4 — so on light pages the panel has no edge at all;
the rows define themselves, but the panel does not read as a surface. A two-part
`box-shadow` (`0 8px 24px rgba(0, 0, 0, 0.10)` plus a tight
`0 1px 2px rgba(0, 0, 0, 0.06)`) gives the edge a soft gradient without raising
the panel opacity or adding a border, both of which would change the shared menu
material. Only the cart panel gets the shadow in this change so its effect can be
judged in isolation. The header menu panels are the same surface and will pick up
the same elevation in a follow-up change rather than broadening this cart delta.

Lift the bottom controls 8px off the row's bottom edge, mirroring the 8px top
padding on the text block. Before, Remove and the stepper sat on the row edge,
which made the row look bottom-heavy next to the inset at the top.

Outline the row controls to match the checkout button. Remove and the `+`/`−`
buttons get the same 1px `#888888` border, 2px radius, and transparent fill, so
they read as controls rather than plain text. Remove keeps the row's text color
(`#444444`) instead of the pure black it had before, which made it look darker
than every other label in the panel. The 28px button size is unchanged because
the theme uses border-box sizing.

Invert the Remove and quantity hovers to a `#555555` fill with white text,
matching the checkout button, and switch the border to `#555555` on hover so the
fill and outline form one solid block instead of leaving a light rim. The buttons
were already opaque, but a fixed light gray can land close to the panel
composite when the page behind the panel is mid-toned, so the highlight sometimes
disappeared. A dark fill with light text is independent of the backdrop, so the
state reads the same over any page content without touching the panel opacity.
`#555555` sits between the lighter `#888888` rest border and the `#444444` text:
clearly a state change, while still comfortable behind a white label.

Match the dropdown's top offset to the other header menus: `43px` with a `4px`
margin on mobile and `52px` with a `4px` margin on desktop. The cart panel was
previously `52px` on mobile and `55px` plus `6px` on desktop, so it sat 5px lower
than every other dropdown.

Add 8px of top padding to the row's top text block. The image's top edge is the
row's top edge, but the title's ink would otherwise sit only a few pixels below
it. Padding only the top block moves the title and price down without moving the
image. The Remove/stepper row is then lifted 8px off the row's bottom edge by a
matching bottom padding, so the row has the same breathing room at both ends.
The compiled stylesheet's `.pt-2` utility is broken (it sets `padding-top:
0.5rem` then overrides it with `padding-top: 0`), so the row uses a scoped
`.cart-item-top` class instead.

Give the empty state its own vertical padding. Removing the panel's 5px inset
left "YOUR CART IS EMPTY" touching the rounded top and bottom edges, which read
as a clipped bar rather than a panel. A 10px inset gives the message a compact
bar with even space above and below without adding another wrapper.

When the image link is added, link only the image to the product page, never the
whole row. The row contains buttons, so wrapping it in an anchor would either be
invalid HTML or require a stretched-link overlay with the controls layered above
it. The anchor wraps just the 65×100 image, so the layout does not move and the
controls stay outside the click target.

Signal the link on the image only. On hover and `:focus-visible` the image scales
to `1.03` inside an `overflow: hidden` 65×100 box and gains a small elevation
shadow, and keyboard focus adds a 1px `#444444` outline with 2px offset. The row
itself still has no hover state, so there is no false affordance and no second
highlight competing with the controls.

Use a shadow and scale rather than a fade. Dimming a product photo makes the
product itself look muted or unavailable, because the image is the content here,
not a text label. A two-part shadow (`0 2px 8px rgba(0, 0, 0, 0.14)` plus
`0 1px 2px rgba(0, 0, 0, 0.08)`) reads as a small lift, the same physical
metaphor as the scale, and leaves the image's color untouched. The shadow falls
on the frosted panel rather than the page, so it stays visible over both light
and dark backdrops. This deliberately departs from the site's
`hover:opacity-60` text-link convention, which is tuned for text.

The transform is disabled under `prefers-reduced-motion: reduce`; the shadow
change remains.

The Remove and quantity buttons expose accessible names that include the
product title (and variant unless it is the default), while their visible label
stays short: "Remove", `−`, `+`. The image link follows the same pattern with
"View <product>". This keeps the controls distinguishable to screen-reader users
when several lines share the same visible text.

Use the same outline on the Remove, quantity, and checkout controls. Their
previous keyboard focus was the browser's default ring, which follows the
platform accent color and read as a different, orange-looking state. One thin
dark outline across the panel makes keyboard focus predictable and matches the
image link. Mouse clicks are unaffected because the rule is `:focus-visible`.

Both row buttons previously used `transition: all`, which also animated the
outline and let the browser's ring bleed into the focus state. Transition only
`color`, `background-color`, and `border-color`, the properties their hovers
actually change; the outline then switches instantly and matches the image
link.

The theme loads only a 300-weight Helvetica Now file, so heavier `font-weight`
values do not produce a real medium face. The button therefore uses the same
text weight and tracking as the rest of the panel.

### Keep control hover states legible over the page

The panel keeps its original `rgba(254, 254, 254, 0.60)` background and backdrop
blur so it matches the header and collection menus. The control hovers invert the
Remove and quantity buttons to a `#555555` fill with white text and a matching
`#555555` border, the same treatment as the checkout button's hover, instead of
tinting them with a light gray. A fixed
light gray can land close to the translucent panel composite when the
page behind is mid-toned, so the highlight sometimes disappeared; a dark fill
with light text does not depend on the backdrop. The panel opacity stays
untouched, so the dropdown keeps the shared menu material. Raising
or fully opaquing the panel would change every header menu.

Alternatives considered:

- *Drop the wallet buttons and keep a darker gray hover* - still backdrop
  dependent, because the gray is compared against whatever the 60% panel
  composites over.
- *Raise the panel opacity* - would change the shared header menu material.
- *Keep the wallets and align the primary button to their 30px/38px rows* -
  still visually mismatched because the widget's internals are not stylable.
- *Collapse the wallets behind a disclosure* - hides the fastest path behind an
  extra click and still requires the third-party widget in the panel.

Trade-off accepted: visitors lose one-click wallet checkout directly from the
dropdown, but the same options remain one step away on the checkout page. This is
a deliberate presentation choice, not a change to checkout behavior.

## Risks / Trade-offs

- **Section Rendering API may not render a layout-level section** → the first
  task verifies `/?section_id=cart-dropdown` on the dev theme before the markup
  is removed from `header.liquid`. If it fails, fall back to rendering the
  section from each template that needs it (the header is on every page).
- **`cart:updated` is dispatched before the header listener can act?** → the
  listener is registered at DOMContentLoaded and the event fires on user action,
  so ordering is safe; refresh-on-open remains a backstop.
- **Theme editor re-rendering** → the cart section has no settings, and the
  header script is unchanged in how it registers; existing editor behavior is
  preserved.
- **Two count indicators (mobile and desktop)** → update all `.cart-count`
  elements from the section value, as the current helper does.
- **Merchant-facing behavior change** → the dropdown now shows shop-formatted
  prices after updates and no longer shows accelerated wallet buttons; both are
  deliberate and described in the changelog.

## Migration Plan

Single theme change; no data migration. Deploy by pushing the changed files to
the development theme and verifying desktop and mobile in the Section Rendering
API. Rollback is a revert of the commit (the old markup and JS are restored) with
no persisted state to clean up.

## Open Questions

None.
