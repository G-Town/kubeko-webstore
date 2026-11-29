# Design

## Context and evidence

The deferred items come from
`openspec/changes/archive/2026-11-19-refine-cart-dropdown/proposal.md`
(lines 103–137). The current header was measured in the running storefront
before choosing fixes.

| Observation | Evidence |
|---|---|
| Menu panels have no elevation; the cart panel does | `theme/sections/cart-dropdown.liquid:46-52`; the three translucent menu surfaces at `theme/sections/header.liquid:401,421` and the cart surface at `:139` |
| Cart rows are locked to 100px | `theme/snippets/cart-line-item.liquid:13` (`h-[100px]`) |
| A long title escapes a row | Injected three-line title at 390px: row stayed 100px, `scrollHeight` 135, controls top 174 vs row bottom 167 |
| Cart controls are below touch size | At 390px: Remove 69×28, quantity 28×28, checkout 327×38 |
| Mobile cart trigger cannot take focus | `theme/sections/header.liquid:236-240` renders a `<p>`; measured 35×12, `tabIndex -1` |
| Mobile menu links are 32px | `theme/sections/header.liquid:316-351`; measured 32px |
| Mobile menu list cannot scroll | `#mobile-menu-left` computed `overflow-y: visible`; panel 52–796 at 390×800 |
| Desktop cart opens on hover only | `theme/sections/header.liquid:981-1033` has only `mouseenter`/`mouseleave` |
| Navigation dropdowns open on hover only | `theme/sections/header.liquid:818-907` |
| Compact desktop nav already touches the logo | At 768px: last link right 315.0, centered logo left 311.5 → 3.5px overlap |
| No explicit header focus styling | No `:focus-visible` rule for nav, triggers, or mobile menu; only the cart controls have one (`theme/sections/cart-dropdown.liquid:93-100`) |
| `TOTAL` is a pre-checkout value | `theme/sections/cart-dropdown.liquid:151-154` uses `cart.total_price` |

## Decisions

### 1. One shared surface rule in `index.css`

Add a `.header-dropdown-surface` rule in `theme/assets/index.css` carrying the
lighter shared surface shadow, with half the original offsets and blur:

```css
.header-dropdown-surface {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05), 0 0.5px 1px rgba(0, 0, 0, 0.03);
}
```

Apply it to the inner rounded surface of the SHOP/COLLECTIONS panels and to
`.cart-panel`, then delete the cart-only rule at
`theme/sections/cart-dropdown.liquid:46-52`.

Apply the same class to the header bar's translucent `#header-overlay`, so the
bar follows the same elevation as the panels — same offsets, blur, and ink — so
the bar sits above the page rather than above an open panel. The class is toggled from the scroll position: it is absent at the
very top, where the bar sits flush with the page, and present as soon as
`scrollTop > 0`, including when the bar returns while scrolling up. The overlay is visible at
the top and when the bar returns while scrolling up, and is hidden while
scrolling down; the shadow follows that visibility with no extra logic. The
overlay fills the bar's height (52px on desktop, 50px on mobile), so the shadow
starts at the bar's bottom edge; a panel begins 4px below that, so check the
small gap above an open panel for a double-shadow seam.

Visibility is class-driven rather than `display`-driven, so it can animate: the
overlay fades opacity over 300ms, matching the logo's fade, and `box-shadow`
transitions with it. On hide, `visibility` is delayed to the end of
the fade; on show it switches immediately. Replacing every `style.opacity` /
`style.display` pair with `showHeaderOverlay()` / `hideHeaderOverlay()` keeps the
state consistent across the scroll, hover, dropdown, mobile menu, and cart
paths.

- **Why `index.css`:** the panel widths already live there
  (`theme/assets/index.css:2573-2586`), it is loaded on every page, and the rule
  cannot be lost when a section is re-rendered.
- **Why not duplicate in both sections:** the two rules would drift, which is
  the defect this change is fixing.
- **Retained:** the rest of the cart CSS stays inline in `header.liquid` and
  `cart-dropdown.liquid`. Extracting it is a separate stylesheet-organization
  change (recorded in the archived proposal); doing it here would bury the
  responsive and keyboard changes in a large diff.
- **Trade-off:** `index.css` is a hand-edited Tailwind output. The rule is added
  as a clearly commented custom block and the file is not regenerated.

### 2. Rows grow instead of clipping

Change `h-[100px]` to `min-h-[100px]` on the row
(`theme/snippets/cart-line-item.liquid:13`). The 65×100 image stays top-aligned,
and the content column keeps `justify-between`, so the controls sit at the
bottom of the content, which is now the bottom of a grown row.

- **Why:** the measured three-line title overflows the fixed row by 7px and the
  controls land outside it. Truncating a product name is worse than a taller
  cart.
- **Typical case unchanged:** at 390px, one-line title (≈40px) + 44px controls +
  16px padding = 100px, so ordinary rows stay exactly 100px.
- **Trade-off:** two- and three-line rows are 118–136px tall. The list scrolls,
  so the panel height stays bounded.

### 3. Mobile list height follows the viewport

Keep the desktop cap at four rows
(`theme/sections/cart-dropdown.liquid:128-130`). On mobile, keep the three-row
cap but clamp it to the viewport:

```css
.cart-dropdown .cart-items-container {
  max-height: min(calc(100px * 3 + 16px * 2 + 30px), calc(100dvh - 200px));
}
```

with a `100vh` fallback line before the `dvh` line.

- **Why 200px:** 47px panel top + 4px margin + ~116px footer (20px padding,
  subtotal line, 20px gap, 38px checkout) + 8px bottom gap ≈ 175px; 200px keeps
  a margin for the taller mobile checkout and text scaling.
- **Retained:** the existing row-count caps on desktop so the panel does not
  grow with the viewport there.
- **Trade-off:** the constant is tied to the footer height. It is commented and
  verified at 320×568 and 390×800; the list scrolls if the footer grows later.

### 4. Touch targets at the mobile breakpoint

Below 768px:

```css
.quantity-adjust {
  min-width: 44px; height: 44px; padding: 0 0 2px;
  border-color: transparent; background: transparent;
  position: relative; isolation: isolate;
}
.quantity-adjust::before {
  content: ""; position: absolute; top: 50%; left: 50%;
  width: 34px; height: 34px; transform: translate(-50%, -50%);
  border: 1px solid #888888; border-radius: 2px; z-index: -1;
}
.remove-item {
  min-height: 44px; padding: 0 12px; display: inline-flex; align-items: center;
  position: relative; isolation: isolate;
  border-color: transparent; background: transparent;
}
.remove-item::before {
  content: ""; position: absolute; top: 50%; left: 50%;
  width: calc(100% - 8px); height: 34px; transform: translate(-50%, -50%);
  border: 1px solid #888888; border-radius: 2px; z-index: -1;
}
.cart-checkout-button { height: 44px; }
```

- **Why the breakpoint, not `pointer: coarse`:** the mobile cart path is already
  breakpoint-driven (`.mobile-cart-trigger` is `md:hidden`), so the sizing
  matches the UI the visitor is using and is reproducible in the mobile
  harness. WCAG 2.2 AA target size (24px) is met on desktop at the current 28px.
- **Why a smaller visible box:** 44px is the Apple HIG and WCAG 2.1 AAA target,
  so every hit area stays 44px, but bordered 44px squares read heavy next to
  13px type. The `::before` boxes are 34px tall (34×34 for the stepper,
  `calc(100% - 8px)` for Remove); hover and keyboard focus fill the inner box
  and turn the label white.
- **Mobile row insets:** the 8px padding above the title and below the controls
  was added to keep text off the tinted panel's edge. Without the tint it reads
  as dead space on mobile, so it is removed below 768px; the title aligns with
  the image top and the controls with its bottom. Desktop keeps the insets.
- **Trade-off:** a touch laptop at 768px or wider keeps the compact controls.
  If that becomes a real use case, a `pointer: coarse` variant is a follow-up,
  not part of this change.
- **At 320px:** the 44px stepper (112px) plus Remove (≈81px) exceed the row's
  content column. Below 360px the control row wraps instead of pushing the panel
  wider; Remove stays on its line and the stepper right-aligns under it.
- **Text pair:** below 768px the gap between the product title and its variant
  drops from 4px to 2px so the text pair reads tighter than the gap above the
  controls.

### 5. Mobile menu scrolls, with 44px links

Make the list wrapper `#mobile-menu .mobile-menu-list-wrap` flexible
(`display: flex; flex: 1 1 auto; min-height: 0`) and make
`#mobile-menu-left` the scroll container (`min-height: 0; overflow-y: auto;
overscroll-behavior: contain`). Set every mobile menu link to `height: 44px` with
`display: flex; align-items: center`, replacing the 32px utility height. CLOSE
stays outside the scroll area in the existing footer row.

- **Why:** the list currently has `overflow: visible`; expanded groups plus
  44px links would push the last links under the CLOSE control on short screens.
- **Trade-off:** fewer links are visible at once. That is preferable to links
  that cannot be reached.

### 6. Cart opens by click and Escape, not by focus

Extract `openCartDropdown()` / `closeCartDropdown({ restoreFocus })` in
`theme/sections/header.liquid` and route every open/close path through them:
pointer hover, trigger click, mobile tap, auto-show after an add, pointer leave,
Escape, and focus leaving. Sync `aria-expanded` on both triggers. Give the panel
`id="cart-dropdown"` and both triggers `aria-controls`.

- **Why not open on focus:** a large panel that opens on every tab stop is
  disruptive, and a button is expected to open on Enter/Space. Hover remains the
  pointer default, so nothing is lost for mouse users.
- **Toggling:** the trigger click toggles the current state. A hover-open
  followed by a click therefore closes the cart; a keyboard activation from a
  closed state opens it.
- **Focus leaving:** a `focusin` listener closes the cart when focus moves
  outside the panel and both triggers, but only when the cart was opened by
  keyboard or click. A pointer auto-show must not close while focus is still on
  the add button.
- **Auto-hide:** cancel the 3-second hide while focus is inside the panel or on
  a trigger. Record that the cart received focus; when focus later leaves, close
  the cart instead of leaving it open indefinitely.
- **Closing leaves the bar visible:** the bar only hides on a downward scroll.
  Closing the cart restores the bar instead of re-applying a stale hidden state,
  so hovering from the cart onto SEARCH or off the header no longer blanks it.
  The exception is a cart auto-shown while the bar was scrolled out: closing it
  restores the hidden state so the page returns to where it was. The bar records
  whether it was hidden before the cart opened; hover and click paths require a
  visible bar, so they never hide it under the pointer.
- **Mobile trigger:** replace the wrapper `<div>` and inner `<p>` with one
  `<button type="button">` containing a `<span>` label and the existing badge
  span. Visual styles (uppercase, text size, opacity transition, badge position)
  move to the button.

### 7. Navigation dropdowns open on focus

For each top-level link with a dropdown, add a `focus` listener that runs the
same open routine as `mouseenter`, plus `aria-haspopup="true"` and
`aria-expanded`. Add a `focus` listener to each `.submenu-item > a` that runs
`showSubmenuContent`, so focus can populate the right pane and reach
grandchildren. Escape closes and returns focus to the parent link; a `focusin`
listener closes when focus leaves the parent item and its panel.

The dropdown markup sits after the header, so DOM order alone would send Tab
from a parent link to the next top-level link instead of into the open panel.
Intercept the keys at the two edges: Tab on a focused parent link moves to the
first link in its open panel, Tab on the last link in the panel closes it and
focuses the next top-level link, and Shift+Tab on the first link closes it and
returns to the parent.

The right pane is created after the left column in the DOM, so plain Tab order
would run through every left group before any sublist link. Tab from a left
group with a populated sublist enters that sublist instead; Tab past its last
link moves to the next left group (or out of the panel on the last group), and
Shift+Tab from the first sublist link returns to the group that owns it.

- **Why:** the panels are `.hidden` until hover, so their links are unreachable
  without a pointer.
- **Retained:** the hover open/close timers and fade behavior; keyboard paths
  reuse the same open/close functions instead of duplicating state.
- **Trade-off:** tabbing across three top-level items opens and closes panels as
  focus moves. That mirrors the hover experience and is the standard disclosure
  pattern.

### 7a. Current page inside a dropdown, no default group

Keep two dropdown states separate:

- **current page:** the item whose URL matches the page being viewed, marked by
  Liquid on the existing `data-submenu-active` attribute. It stays at full
  opacity while the panel is open, including leaf items.
- **showing a sublist:** the `.active` class on a left group whose children are
  cloned into the right pane. Only hover or keyboard focus sets this.

Remove the preselect step from `openMenuDropdown`, so opening SHOP never picks
Clothing by default. Clear every `.submenu-content` and `.active` group both on
open and on close; otherwise the last pane would reappear when the panel is
reopened.

The one exception is a page inside a sublist: if one of a group's grandchild
links matches the current URL, open that group on panel open so the current
link is visible and highlighted. This keeps the pane empty on leaf pages
(New Arrivals) while making `/collections/tops` reopen to a highlighted Tops.

Mark an active grandchild with `data-submenu-active` so that, once its group is
shown, the current link inside the right pane is also at full opacity. The left
group stays highlighted through `child_active`.

- **Why:** selection and pane population were the same call, so the fallback
  “first group with children” both highlighted Clothing and filled the pane.
  Splitting them gives a current-page marker without changing the default empty
  pane.
- **Why not mark the current item `.active`:** `.active` means “this group owns
  the visible right pane” and drives the Tab-into-sublist behavior from 7.4.
  A leaf current item must not claim it.
- **Collections:** the panel has no `.submenu-content`; the same attribute rule
  highlights the current collection, and removing the preselect call also
  removes the `null.innerHTML` exception.
- **Scope:** exact menu URLs only. Product pages do not match a menu link and
  are not highlighted; mapping a product to its collections is a separate
  decision.
- **Retained:** the last hovered pane stays visible while the pointer is still
  inside the panel, and the top-level nav styling is unchanged.

### 8. One focus outline language

Add a header-scoped `:focus-visible` rule:

```css
#header-nav a:focus-visible,
.menu-dropdown a:focus-visible,
.desktop-cart-trigger:focus-visible,
.mobile-cart-trigger:focus-visible,
#mobile-menu a:focus-visible,
#mobile-menu button:focus-visible,
#mobile-search-trigger:focus-visible {
  outline: 1px solid #444444;
  outline-offset: 2px;
}
```

- **Why 1px/2px:** it matches the cart controls and image link established in
  `refine-cart-dropdown`, so the whole header has one focus language.
- **Retained:** no transition on the outline and no `transition: all`.
- **Trade-off:** a 2px offset can clip at a scrolling edge; panels keep 15px
  padding and the menu list has room, verified at 320px.

### 9. Compact desktop spacing and a bounded nav

Keep the base 48px gap at `lg` and above, and set a 24px gap between 768px and
1023px with a CSS media rule. At every width from 768px up, cap `#header-nav` at
`calc(50% - 73px)` with `overflow-x: auto`, a hidden scrollbar, 4px of vertical
padding for the focus outline, non-shrinking items, and `white-space: nowrap`.

- **Why the gap is CSS, not `gap-6 lg:gap-12`:** `theme/assets/index.css` is a
  hand-edited Tailwind output and contains only `.gap-12` (line 1072); a
  `gap-6`/`lg:gap-12` class pair would be silently ignored and collapse the gap
  to zero. The base class stays `gap-12`, and the media rule overrides it with
  `#header-nav` specificity.
- **Why `calc(50% - 73px)`:** the list is capped before the centered logo. The
  73px is the header's 24px side padding, the logo's 65px half width, and an 8px
  clearance, expressed against the nav's content box. This also holds when the
  nav is centered inside its `max-w` container on very wide screens, where
  `50vw` would overestimate the available room.
- **Why the cap applies at all widths above 768px:** a merchant can add links at
  any desktop width. The list scrolls instead of crossing under the logo.
- **Why:** at 768px the original 48px gaps put the last link 3.5px under the
  centered logo. 24px gaps recover 32px; the measured clearance is now 44.5px
  with the default menu and 8px when the list is at its cap.
- **Trade-off:** an overloaded menu scrolls horizontally at desktop widths.
  Hover anchoring still works because `positionSubmenu` reads live rectangles.
  The 4px vertical padding keeps a 2px focus outline inside the scroll box.

### 10. `TOTAL` becomes `SUBTOTAL`

Change the label at `theme/sections/cart-dropdown.liquid:152`. The value still
comes from `cart.total_price` with the existing money filter; the checkout label
is untouched.

- **Why:** the value excludes shipping and tax, and the change is one word in a
  panel that is being touched anyway.
- **Trade-off:** none; the uppercase transform already renders it as `SUBTOTAL`.

### 11. Focus continuity after a panel refresh

Before `applyCartDropdownSection` replaces `panel.innerHTML`
(`theme/sections/header.liquid:1146-1160`), capture whether focus was inside the
panel and which control it was on (`data-line-item-key`, `data-action`, class).
After the replacement, restore focus in this order:

1. the equivalent control for the same line,
2. the next line's `.remove-item`,
3. the panel root, which gets `tabindex="-1"` and `outline: none`.

Use `focus({ preventScroll: true })`.

- **Why:** replacing `innerHTML` destroys the focused button, and focus falls to
  the body; the next Tab starts from the top of the page.
- **Why always restore, not only for keyboard:** a programmatic focus after a
  pointer click does not match `:focus-visible`, so pointer users see no ring,
  while keyboard users keep their place.
- **Trade-off:** after a pointer removal, the next row's Remove holds focus.
  That is invisible on screen and gives the next keyboard action a sensible
  target.

## Risks and mitigations

- **Focus restore targets a re-rendered line.** Use the line-item key first and
  fall back to the next Remove, then the panel, so a removal cannot leave focus
  on a detached node.
- **Hover and click both fire.** Click toggles from the current state; a
  hover-open followed by a click closes the panel. This is intentional and
  documented in the behavior, not a bug.
- **Auto-hide fights keyboard focus.** The timer is cancelled while focus is
  inside the panel or on a trigger.
- **`dvh` support.** A `vh` declaration precedes the `dvh` declaration.
- **Scrollbar width on Windows.** The 768px measurement is taken both with and
  without a page scrollbar, since `100vw` includes the scrollbar and `50%` does
  not.
- **Theme-check baseline.** The change adds CSS and JavaScript but no new
  Liquid routes or deprecated filters; `shopify theme check` is compared with
  `HEAD` and must not add offenses.

## Verification plan

- Desktop at 1000px and 768px: menu and cart shadows match; logo and links do
  not overlap; hover still opens panels; Tab opens a menu, Tab reaches submenu
  links, Escape returns focus; Cart opens with Enter, Escape closes, focus
  returns; focus outlines are visible.
- Mobile at 390×800 and 320×568: cart rows grow for a three-line title; list
  scrolls; checkout stays on screen; controls measure at least 44px; mobile
  trigger is a focusable button; mobile menu scrolls with CLOSE visible; links
  are 44px.
- Keyboard-only cart: `+` keeps focus on `+` after refresh; Remove moves focus
  to the next Remove; removing the last line leaves focus in the empty panel.
- `openspec validate deferred-header-edits --strict`,
  `openspec validate --specs`, and a `shopify theme check` baseline comparison.
