# Tasks

## 1. Shared dropdown surface

- [x] 1.1 Add a commented `.header-dropdown-surface` rule to
  `theme/assets/index.css` with `box-shadow: 0 8px 24px rgba(0, 0, 0, 0.10),
  0 1px 2px rgba(0, 0, 0, 0.06)`, apply the class to the inner rounded surfaces
  of the SHOP/COLLECTIONS dropdowns in `theme/sections/header.liquid` and to
  `.cart-panel` in `theme/sections/cart-dropdown.liquid`, and delete the
  cart-only shadow rule there.
  - Verify: open SHOP, COLLECTIONS, and the cart over a white page; each panel
    reports the same `box-shadow`, and each keeps
    `rgba(254, 254, 254, 0.60)`, its backdrop blur, corner radius, and no border.

## 2. Compact desktop header

- [x] 2.1 Keep the base 48px nav gap, set a 24px gap between 768px and 1023px,
  and cap `#header-nav` at `calc(50% - 73px)` with `overflow-x: auto`, a hidden
  scrollbar, 4px vertical padding, non-shrinking items, and `white-space:
  nowrap` in `theme/assets/index.css`; the compiled stylesheet has no `gap-6`
  utility, so the compact gap is a CSS media rule rather than a class.
  - Verify: at 768px, 800px, and 1000px the last top-level link stays at least
    8px clear of the centered logo, the logo stays clear of Search and Cart, and
    the hover dropdown still opens under its parent item. Add a temporary long
    menu item: the list scrolls and stays clipped 8px before the logo at 768,
    1024, 1366, and 1920px.

## 3. Mobile menu

- [x] 3.1 Make the list wrapper flexible (`display: flex; flex: 1 1 auto;
  min-height: 0`), make `#mobile-menu-left` the scroll container
  (`min-height: 0; overflow-y: auto; overscroll-behavior: contain`), replace
  the 32px link height with 44px centered flex links, and keep CLOSE outside
  the scroll area in `theme/sections/header.liquid`.
  - Verify at 390×800 and 320×568: expand Shop and Collections, scroll the list
    to the last link, CLOSE stays visible, every link measures 44px tall, and no
    focus outline is clipped.

## 4. Cart on narrow viewports

- [x] 4.1 Change the row from `h-[100px]` to `min-h-[100px]` in
  `theme/snippets/cart-line-item.liquid`, keeping the 65×100 image top-aligned
  and the controls at the bottom of the content.
  - Verify at 390px: temporarily give a line a three-line title; the row grows
    past 100px, the title is not truncated, and Remove/quantity stay inside the
    row. Restore the title afterwards.
- [x] 4.2 Clamp the mobile line-item list to the viewport in
  `theme/sections/cart-dropdown.liquid` with
  `max-height: min(calc(100px * 3 + 16px * 2 + 30px), calc(100dvh - 200px))` and
  a preceding `vh` fallback, keeping the desktop row caps unchanged.
  - Verify: with four or more lines at 390×800 the list scrolls and checkout
    stays visible; at 320×568 the panel stays inside the viewport and checkout
    remains reachable.

## 5. Touch targets

- [x] 5.1 Below 768px, raise the quantity controls to 44×44, Remove to a 44px
  minimum height with horizontal padding, and CHECK OUT to 44px in the style
  block in `theme/sections/header.liquid` and
  `theme/sections/cart-dropdown.liquid`. The stepper keeps its 44×44 hit area
  but draws a 34×34 visible box. Below 360px the control row wraps so the wider
  stepper stays inside the panel, and the mobile-only row insets are removed.
  - Verify at 390px: Remove, `−`, `+`, and CHECK OUT each measure at least 44px
    tall, the row still fits one line of title and price, and desktop keeps the
    28px controls and 38px checkout.

## 6. Keyboard cart

- [x] 6.1 Replace the mobile trigger's wrapper `<div>` and inner `<p>` with one
  `<button type="button">` in `theme/sections/header.liquid`, keeping the label,
  badge, size, and position; give the cart panel `id="cart-dropdown"` and both
  triggers `aria-controls` and `aria-expanded`.
  - Verify: Tab reaches the mobile cart trigger, Enter and Space open the cart,
    and the expanded state flips on the trigger in both headers.
- [x] 6.2 Extract cart open/close helpers and route hover, click, mobile tap,
  auto-show, pointer leave, Escape, and focus-leaving through them; make the
  desktop trigger click toggle the panel and cancel the auto-hide while focus is
  inside the panel or on a trigger, closing it when that focus later leaves.
  - Verify: hovering still opens; Enter opens and Escape closes with focus back
    on the trigger; clicking again closes; tabbing out of the panel closes it;
    an auto-shown cart stays open while focus is inside and closes after focus
    leaves.

## 7. Keyboard navigation and focus styles

- [x] 7.1 Add `aria-haspopup` and `aria-expanded` to top-level links with
  children, open the dropdown on link focus, and populate the right pane when a
  submenu link receives focus in `theme/sections/header.liquid`; move focus to
  the panel's first link on Tab from the parent.
  - Verify: Tab opens each dropdown and moves into its first link, focus
    populates the right pane as it moves through the left groups, and the parent
    reports expanded while open.
- [x] 7.2 Close a focused dropdown on Escape with focus back on its parent link,
  close it when focus moves outside the parent item and panel, move to the next
  top-level link on Tab from the last panel link, and return to the parent on
  Shift+Tab from the first.
  - Verify: Escape returns focus to the parent; Tab from the last child closes
    the panel and lands on the next top-level link; Shift+Tab from the first
    child returns to the parent; the page does not scroll.
- [x] 7.3 Add the header `:focus-visible` rule (`outline: 1px solid #444444;
  outline-offset: 2px`) for nav links, dropdown links, both cart triggers, the
  mobile menu links and CLOSE, and the mobile search trigger.
  - Verify: every keyboard stop shows one thin dark outline with a 2px offset;
    pointer clicks show no outline, and no control gains `transition: all`.
- [x] 7.4 Make the right-hand sublist reachable with Tab: Tab from a left group
  enters its populated sublist, Tab past the last sublist link continues to the
  next left group, and Shift+Tab from the first sublist link returns to the
  group that owns it.
  - Verify: Shop → Clothing → Tab reaches Outerwear, Tops, and Bottoms, then
    Accessories; Shift+Tab from Outerwear returns to Clothing; the page does
    not scroll.

## 8. Cart focus continuity

- [x] 8.1 In `applyCartDropdownSection` in `theme/sections/header.liquid`,
  capture the focused control before replacing the panel and restore focus to
  the same line's equivalent control, then the next Remove, then the panel root
  (`tabindex="-1"`, no outline).
  - Verify: pressing `+` with the keyboard leaves focus on `+` after the
    refresh; removing a line focuses the next Remove; removing the last line
    leaves focus inside the empty panel; Tab does not restart at the page top.

## 9. Subtotal label

- [x] 9.1 Change the cart label from `Total` to `Subtotal` in
  `theme/sections/cart-dropdown.liquid`.
  - Verify: the populated dropdown reads `SUBTOTAL`, the amount still uses the
    shop money format, and the checkout label still reads `CHECK OUT`.

## 10. Documentation and verification

- [x] 10.1 Add short merchant-facing notes to `CHANGELOG.md` for the shared
  panel elevation, keyboard access, mobile sizing, and the subtotal label, using
  no code terms.
  - Verify: the notes describe only what a merchant or visitor can see.
- [x] 10.2 Run `shopify theme check --path theme` and compare the offense count
  and file list with `HEAD`; no new offenses.
- [x] 10.3 Desktop: 768px and 1000px — shadow parity, nav clearance, hover and
  keyboard menu access, cart Enter/Escape, focus outlines, and the populated and
  empty cart.
- [x] 10.4 Mobile at 390×800 and 320×568 — long title, four or more lines,
  touch sizes, menu scrolling, subtotal, checkout, and no horizontal overflow.
- [x] 10.5 Confirm the cart refresh contract still holds: add is one
  `/cart/add.js` plus one section request; quantity and remove are one
  `/cart/change.js` each with no extra section GET.
- [x] 10.6 Run `openspec validate deferred-header-edits --strict` and
  `openspec validate --specs`.

## 11. Dropdown current-page state

- [x] 11.1 Remove the automatic group preselection from `openMenuDropdown`, clear
  the right pane and group state on open and close, mark the current menu link
  (including grandchildren and Collections children) at full opacity via
  `data-submenu-active`, and never call `showSubmenuContent` on a panel without
  a `.submenu-content`.
  - Verify: opening SHOP from home, a product page, or an unmatched page leaves
    the right pane empty; on `/collections/new-arrivals` New Arrivals is at full
    opacity while the pane stays empty; on `/collections/outerwear` Clothing is
    highlighted, and opening Clothing highlights Outerwear in the pane; the
    current collection is highlighted in the COLLECTIONS panel with no console
    error; keyboard focus still fills the pane and Tab still enters it.
- [x] 11.2 When the current page is one of a group's sublist links, open that
  group when the panel opens so the current link is visible and highlighted;
  keep the pane empty on pages whose current link is a left item.
  - Verify: on `/collections/tops`, opening SHOP shows Clothing with Tops at
    full opacity; on `/collections/new-arrivals`, opening SHOP leaves the pane
    empty; hovering another group still replaces the pane.

## 12. Header bar elevation

- [x] 12.1 Give the translucent header bar the same elevation shape as the
  dropdown surfaces, using the shared `.header-dropdown-surface` class on
  `#header-overlay` only while the page is scrolled (`scrollTop > 0`), with the
  bar's shadow using the shared lighter shadow, so the bar and panels match with
  the top of the page staying flat.
  - Verify: at `scrollTop = 0` the bar has no shadow, including while a panel is
    open; the shadow appears as soon as the page scrolls, is visibly lighter
    than the dropdown shadow, and disappears with the bar when scrolling down;
    it returns on scroll-up and is gone again at the top; no double-shadow seam
    is visible in the gap above a panel.
- [x] 12.2 Fade the header bar's opacity and shadow over 300ms (matching the
  logo), using a class-driven visibility state instead of `display`, so the bar
  fades in when it returns on scroll-up or hover and the shadow fades out at the
  top.
  - Verify: the bar reaches full opacity in roughly 300ms after scroll-up or
    hover; the shadow fades rather than snapping at the top; the bar is hidden
    after the fade when scrolling down; no flash of the bar at initial load.
- [x] 12.3 Keep the header bar visible when the cart closes after hovering or
  when focus leaves, instead of re-hiding it at a scrolled position. Only a cart
  auto-shown while the bar was already hidden restores that hidden state on
  close.
  - Verify: while scrolled, hover CART to open it, then hover SEARCH or move off
    the header; the bar stays opaque. Auto-show the cart with the bar hidden,
    then close it: the bar returns to hidden.
