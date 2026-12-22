# Design

## Context

See `proposal.md` for motivation. The relevant current state:

- Cart line-item presentation is split three ways:
  - `theme/snippets/cart-line-item.liquid:15,19-21` hard-codes the thumbnail at
    65×100 in utilities and requests `image_url: width: 130`.
  - `theme/sections/main-cart.liquid:95-106` overrides to 78×120, and `:248-252`
    overrides back to 65×100 below 768px.
  - `theme/sections/header.liquid` owns the row and control rules with unscoped
    selectors: `.cart-item` margin (`:280`), `.cart-items-list` (`:284`),
    `.cart-item-content` (`:290`), `.cart-item-top` (`:295-320`), and the Remove
    and stepper styles including their 44px mobile variants (`:166-262`).
- Because `.cart-item` is a shared class, `header.liquid:280`'s
  `margin: 0 20px` also applies on the cart page. Measured at a 786px viewport,
  the page's line-item box starts 20px inside a container that starts at 16px.
- Storefront product imagery is 4:5 (`theme/snippets/product-card.liquid:24`). A
  65×100 box is 13:20, so `object-cover` fills the height and crops the sides.
- `main-cart.liquid` uses two different breakpoints: the two-column layout starts
  at 900px (`:17`), while thumbnails and mobile styles switch at 768px (`:201`).
  Widths from 768–899 therefore get the stacked layout with desktop sizing.
- Both cart triggers are buttons that toggle the panel today
  (`header.liquid:1496-1539`). The desktop click handler explicitly notes that a
  hover-open followed by a click closes the panel (`:1501-1502`), because the
  pointer has already opened it. The mobile trigger's click is the only way the
  panel opens on touch (`:1527-1538`).
- Stacked at those widths, the last line item draws
  `border-bottom: 1px rgba(68,68,68,0.2)` (`:84`) and the summary draws
  `border-top: 1px` of the same color (`:153`), 32px apart. The item's rule is
  narrower: 20px of leaked header margin on each side plus
  `padding-right: 0.5rem` (`:78`) reserved for the scrollbar.
- The dropdown's image interaction already exists at
  `cart-dropdown.liquid:55-90`: shadow
  `0 2px 8px rgba(0,0,0,0.14), 0 1px 2px rgba(0,0,0,0.08)`, `scale(1.03)`, and a
  reduced-motion branch. The cart page has none of it.

## Goals / Non-Goals

**Goals:**

- One owner for cart presentation, used by both cart views.
- Thumbnail dimensions stated once per view and tied to the layout breakpoint.
- One divider at the stacked items-to-summary boundary.
- A cart trigger whose activation matches shopper expectation: it goes to the
  cart.

**Non-Goals:**

- Extracting the cart preview's JavaScript out of `header.liquid`.
- Restyling the cart page's two-column desktop composition.
- Extracting styles for other sections into their own assets.

## Decisions

### Add `theme/assets/cart.css` as the single owner of cart presentation

The new stylesheet holds `.cart-item`, `.cart-item-image-link` and its
interaction, `.cart-item-content`, `.cart-item-top`, `.cart-items-list`, and the
Remove/stepper rules with their mobile variants. It exposes thumbnail dimensions
as custom properties:

```css
.cart-item { --cart-thumb-w: 80px; --cart-thumb-h: 100px; }
.cart-item-image-link,
.cart-item-image-link img { width: var(--cart-thumb-w); height: var(--cart-thumb-h); }
```

The dropdown keeps the defaults; the cart page overrides the two properties
inside its own section styles, changing only the values at its 900px breakpoint.
The variable indirection is what lets one stylesheet serve both views without
either section re-declaring behavior.

Alternatives rejected:

- **Snippet owns everything, one size.** Simplest, but the page's 120px rows
  would either shrink to 100px or carry dead space, and the dropdown should not
  be forced to match a page row it never shares.
- **Snippet sets defaults, sections override.** Better than today, but hover and
  control styles would still be duplicated across two section style blocks, and
  the header leak would remain.
- **Move everything into `assets/index.css`.** That file is generated Tailwind
  output under active recovery; authoring new rules into it makes recovery
  harder and would put cart styles behind a build that does not exist yet.

`theme/layout/theme.liquid:46` already loads `index.css` explicitly, so the new
stylesheet is added immediately after it. Selector specificity is unchanged by
the move; only source order changes, and cart.css loads last.

### Move cart rules out of `header.liquid`, scope the row inset

`header.liquid` keeps the cart trigger, its count badge, the trigger focus
outline, and all cart JavaScript. The line-item and control rules listed in
Context move to `cart.css`. The row inset becomes dropdown-scoped:

```css
.cart-dropdown .cart-item { margin: 0 20px; }
```

so the cart page's rows sit flush with their container instead of inheriting a
20px inset intended for the translucent panel.

A full behavior move (open/close, hover preview, keyboard, overlay coordination,
refresh) is explicitly out of scope: that code is entangled with `currentDropdown`
handling shared with the nav menus, and it belongs to the header trigger even
though it manipulates cart markup.

### Size thumbnails from the 4:5 source ratio, following the 900px layout

Every context keeps its height and takes the 4:5 width that height implies:
80×100 in the dropdown, 96×120 on the cart page at and above 900px, 80×100
below. Thumbnail size therefore changes at the same width as the page layout
rather than at the unrelated 768px touch breakpoint. The partial's
`image_url: width:` rises to 192 so one source serves both sizes at 2×.

### One full-width divider in the stacked layout

Below 900px the summary's `border-top` stays as the boundary rule, and the last
line item's `border-bottom` is suppressed:

```css
@media (max-width: 899px) {
  .main-cart .cart-item:last-child { border-bottom: 0; }
}
```

Inter-item rules remain, so multiple lines are still separated, and the summary's
rule takes over at the boundary. At 900px and above both remain, because the items
and summary sit in separate grid columns and each column needs its own edge rule.

The width mismatch is fixed at its source: `header.liquid`'s unscoped margin
leaves the page, and `.main-cart__items` swaps `padding-right: 0.5rem` for
`scrollbar-gutter: stable`. `scrollbar-gutter` reserves the scrollbar's space
whether or not it is present, so the content box — and therefore every rule —
keeps a stable width without a hand-tuned offset.

### Copy the dropdown's interaction values verbatim

The cart page uses the same shadow, `scale(1.03)`, and reduced-motion guard as
the dropdown. Both now read from `cart.css`, so there is one copy, not two.

### Place `Continue shopping` inside the summary, after checkout

The link reuses `.main-cart__continue` and sits after the checkout and wallet
block in `.main-cart__summary`, which is a right-aligned column on desktop and a
sticky bottom block on mobile. That keeps the populated and empty states
presenting the action in the same place.

### Make the cart trigger a link, with hover and focus previews

The desktop trigger becomes `<a href="{{ routes.cart_url }}">` instead of a
`<button>`: hover and keyboard focus open the preview, and activation follows
the link. The click/toggle handler at `header.liquid:1503-1509` is removed, along
with `aria-expanded`/`aria-controls`, because a link does not disclose a panel.
Escape, focus-leave closing, and the automatic preview after add-to-cart are
kept.

Why:

- The current desktop toggle contradicts itself: `header.liquid:1501-1502` notes
  that a hover-open followed by a click closes the panel, so the most natural
  mouse gesture dismisses the thing the shopper is looking at.
- A cart icon that navigates is the dominant storefront convention; the preview
  then reads as an inline glance, not an alternate cart.
- Opening the preview on keyboard focus matches the navigation dropdowns, which
  already open on focus (`site-header/spec.md:349-352`). That keeps the panel's
  Remove and quantity controls reachable without a pointer.

Alternative rejected: keep the toggle on desktop and only make mobile navigate.
That leaves the hover-then-click contradiction in place for the users most
likely to hit it.

The mobile trigger becomes a link as well and no longer opens the panel
(`header.liquid:1527-1538`). On a phone the panel duplicates a page that fits the
viewport better, and touch has no hover, so the panel would otherwise become the
primary mobile cart. The trade-off is explicit: the dropdown is now a desktop
preview only.

That makes several existing mobile paths unreachable, and the change removes
them rather than leaving them guarded:

- `cartTriggers` (`header.liquid:1330`) and `setCartExpanded` (`:1338-1342`)
  exist to coordinate both triggers; once only the desktop trigger controls the
  panel, the mobile trigger drops out of that list and the expanded-state
  handling goes away with the link semantics.
- `restoreCartFocus` (`:1354-1358`) loses its
  `window.innerWidth < 768 ? mobileCartTrigger : desktopCartTrigger` fallback.
- The mobile click listener (`:1526-1539`) is removed.
- `showCartOverlay` (`:1361-1367`) and `syncHeaderOverlayAfterCartClose`
  (`:1369-1372`) lose their `window.innerWidth < 768` overlay-color branches,
  since the cart overlay can no longer be opened below that breakpoint.
- `showCartTemporarily` (`:1551`) gains a guard on the desktop trigger being
  available, so an add below 768px still updates the badge through
  `cart:updated` and `updateCartCountIndicators` (`:1541-1548`) but does not open
  a panel that has no visible trigger.
- `cart-dropdown.liquid`'s 767px rules (touch-sized checkout and tighter row cap)
  can no longer render and are removed.
- The 767px control-sizing rules in `header.liquid:176-262` are still needed by
  the cart page's controls, so they move to `cart.css` scoped to `.main-cart`;
  the dropdown's own controls are desktop-only now.

Both trigger elements stay in the markup because the mobile and desktop headers
render separately, but the mobile one is a plain link with no panel relationship.

### Set the checkout label to 0.875rem

The subtotal is `0.875rem`; matching it makes the pair read as a summary block.
The button keeps its 44px minimum height, border, hover inversion, and focus
outline. 15–16px was rejected: it is not a step in the page's existing scale.

## Risks / Trade-offs

- [Moving global cart rules changes both views at once] → Verify the dropdown and
  page together after the move, before any size change, so rule relocation and
  sizing stay separable in review.
- [Cascade order matters once cart.css loads last] → Keep selectors identical
  during the move and confirm the dropdown renders unchanged first.
- [`scrollbar-gutter` is unsupported in older Safari] → The fallback simply
  reserves nothing, leaving aligned rules with a possible 8px scrollbar overlap
  on those browsers; acceptable, and no content is clipped.
- [Removing the page's 20px row inset widens every row by 40px] → Intended, and
  it aligns rows with the summary; re-check title wrapping at 320px.
- [Wider 80px thumbnails squeeze long titles on small phones] → The mobile row
  already wraps and has no fixed height; verify at 320px with the longest product
  name.
- [Doubling the requested image width increases cart image payload] → Images stay
  `loading="lazy"`; the increase is limited to line-item thumbnails.
- [Keyboard activation navigates, so a keyboard user cannot use the preview's
  controls in place] → The preview opens on focus and Tab reaches its controls,
  so the controls remain reachable without activating the link; every control
  also exists on the cart page.
- [Focus-open previews may surprise a keyboard user tabbing through the header]
  → The navigation dropdowns already behave this way in this theme, and the panel
  is fixed-position, so nothing shifts layout.
- [Mobile loses the cart preview entirely] → Intended: the cart page is the
  mobile cart, and it is linked from every header state.

## Migration Plan

No data, URL, or API changes. Deploy as a theme update; reverting the commit
removes the stylesheet and restores the previous presentation in both views.
