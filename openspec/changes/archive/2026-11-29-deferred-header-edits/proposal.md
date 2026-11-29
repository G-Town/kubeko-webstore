# Proposal

## Why

`refine-cart-dropdown` finished the cart panel but deliberately left the header
around it inconsistent: the cart panel has a soft elevation while the identical
translucent menu panels still have none, the cart row is locked to 100px, the
desktop cart opens on hover only, and the header's touch targets and
`focus-visible` states were never reviewed. Finishing those items now keeps the
header coherent before the standalone cart page builds on the same surfaces.

## What Changes

- **One dropdown surface.** The SHOP, COLLECTIONS, and cart panels share one
  soft elevation rule, so their translucent surfaces cannot drift apart. Panel
  color, opacity, blur, and border stay unchanged.
- **Keyboard access.**
  - The desktop cart trigger opens with click, Enter, or Space; Escape closes it
    and returns focus; focus leaving closes it. Hover-open stays.
  - Top-level navigation links open their dropdown on keyboard focus, their
    submenu links become tabbable, and Escape closes and returns focus.
  - The mobile cart trigger becomes a real button instead of a paragraph.
  - Every header menu link, cart trigger, and mobile-menu control gets an
    explicit thin dark `:focus-visible` outline.
- **Cart focus continuity.** Refreshing the panel after a quantity change or
  removal keeps keyboard focus on the equivalent control instead of dropping it
  to the page body.
- **Mobile and narrow widths.**
  - Cart rows keep a 100px minimum but grow for wrapped titles instead of
    letting the title and controls overflow.
  - The cart list and mobile menu scroll inside their panels; neither panel
    leaves the viewport on short screens.
  - Cart Remove, quantity, and checkout controls and mobile-menu links reach a
    44px touch height below the desktop breakpoint.
  - The 768–1023px header keeps the top-level links clear of the centered logo.
- **Copy.** The cart's `TOTAL` label becomes `SUBTOTAL`, since the value comes
  from `cart.total_price` and excludes shipping and tax.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `site-header`: shared dropdown elevation, keyboard access to the cart and
  navigation dropdowns, explicit focus-visible styling, mobile-menu scrolling,
  touch-sized header controls, and compact-desktop nav spacing.
- `cart`: narrow-viewport row behavior, touch-sized cart controls, focus
  continuity after a panel refresh, and the `SUBTOTAL` label.

## Impact

- `theme/sections/header.liquid` — shared surface class, nav and cart keyboard
  handling, focus state, mobile menu scroll/touch sizing, narrow-width spacing.
- `theme/sections/cart-dropdown.liquid` — subtotal label, row growth, mobile
  list height, touch-sized controls, removal of the cart-only shadow rule.
- `theme/snippets/cart-line-item.liquid` — row minimum height instead of a fixed
  height.
- `theme/assets/index.css` — the single shared dropdown-surface rule and the
  compact-desktop nav gap.
- `CHANGELOG.md` — short merchant-facing notes.
- No Shopify schema, cart API, or refresh-contract changes.

## Non-goals

- Extracting the cart CSS from `header.liquid` into a shared stylesheet, or a
  broader stylesheet-organization pass.
- The standalone cart page, the cart drawer prototype, search, and the dead
  `cart-drawer` / `header-cart` code in `base.js`.
- Redesigning the header layout, panel widths, typography, or the panel surface
  color, opacity, and blur.
- Accounts, markets, languages, or a build system.
