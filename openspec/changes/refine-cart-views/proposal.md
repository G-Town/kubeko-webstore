# Proposal

## Why

Both cart views now share one line-item renderer, but their presentation has
drifted: the thumbnails are narrower than the 4:5 product photography and crop
its edges, the cart page's images have no hover or focus response while the
dropdown's do, a populated cart page offers no way back to the catalog, and the
cart page's checkout label reads small inside a 44px button. The drift has a
structural cause: cart line-item and cart-control styles live in three places,
and some of them sit in `header.liquid` behind unscoped selectors that leak onto
the cart page, producing a double divider in the stacked layout.

## What Changes

- Introduce one authored cart stylesheet, loaded once by the layout, that owns
  cart presentation: line-item rows, thumbnails, image interaction, and the
  quota/remove controls. Thumbnail size is exposed as CSS variables with
  defaults, and each view overrides only the two dimensions.
- Move the cart line-item and cart-control rules currently in `header.liquid`
  into that stylesheet and scope the dropdown-only row inset to the dropdown, so
  the header keeps only the cart trigger and its badge.
- Reframe cart line-item thumbnails to the storefront's 4:5 product ratio so the
  full image shows: 80×100 in the dropdown and 80×100 on the cart page below its
  layout breakpoint, 96×120 above it. Raise the requested image width so the
  wider thumbnails stay sharp.
- Collapse the stacked cart page's double divider into one full-width rule and
  make the line-item and summary rules share left and right edges.
- Give cart-page product images the same hover and keyboard-focus treatment the
  dropdown images already use: a soft shadow, a slight scale, and no motion when
  the visitor prefers reduced motion.
- Add a `Continue shopping` action to the populated cart page, reusing the
  existing empty-state link style.
- Increase the cart-page `CHECK OUT` label from 12px to 14px, matching the
  subtotal's size, while keeping the button's 44px height and outlined
  treatment.
- Make the header cart trigger a link to the cart page. Hover or keyboard focus
  opens the preview on desktop, and pointer or keyboard activation navigates;
  the mobile trigger navigates, so the dropdown becomes a desktop preview rather
  than an alternate cart. This replaces the current toggle, where a hover-open
  followed by a click closes the panel.
- Remove the now-unreachable mobile preview paths: the mobile trigger leaves the
  dropdown's focus, restore, and toggle logic, the automatic preview after an
  add no longer opens below the desktop layout, and mobile-only dropdown styles
  that can no longer render are dropped.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `cart`: adds requirements for line-item thumbnail framing, cart-page image
  interaction parity, a continue-shopping path, the cart-page checkout label's
  size, and the stacked cart page's single divider, and updates the view-cart
  path to note that the header trigger now navigates to the same page.
- `site-header`: replaces the cart trigger's toggle contract with a navigation
  contract — link semantics, hover and focus preview, and a mobile trigger that
  navigates instead of opening the panel.

## Non-goals

- No change to the cart dropdown's `VIEW CART` hover treatment, which was
  settled separately.
- No extraction of the cart dropdown's JavaScript into another file; this change
  edits the existing trigger handlers and preview visibility in place.
- No cart drawer, and no replacement feedback for add-to-cart on mobile; a
  mobile toast or badge cue is a follow-up change.
- No change to the cart refresh contract, the `/cart/change.js` section payload,
  or the shared `cart-line-item` snippet's structure and accessible names.
- No change to checkout or accelerated wallet rendering.
- No extraction of other sections' or snippets' styles into their own
  stylesheets, even though this change sets that precedent; those are separate
  follow-ups.
- No new typography tokens or letter-spacing standardization.

## Impact

- `theme/assets/cart.css` — new stylesheet owning cart presentation.
- `theme/layout/theme.liquid` — load the new stylesheet after `index.css`.
- `theme/sections/header.liquid` — remove cart presentation rules; keep the cart
  badge and preview JavaScript, and change both cart triggers from toggle
  buttons to navigation links with hover/focus preview.
- `theme/sections/cart-dropdown.liquid` — keep only dropdown-specific
  composition and its two thumbnail variables.
- `theme/sections/main-cart.liquid` — keep only page composition, page thumbnail
  variables, the continue-shopping action, and the checkout label size.
- `theme/snippets/cart-line-item.liquid` — drop fixed sizing utilities to remain
  structural.
- `openspec/specs/cart/spec.md` — six added requirements and one updated
  requirement via this change's delta.
- `openspec/specs/site-header/spec.md` — three updated requirements via this
  change's delta: cart trigger keyboard access, mobile cart trigger, and cart
  close behavior.
