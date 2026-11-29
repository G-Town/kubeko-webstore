# cart Specification

## Purpose

Defines how the storefront cart dropdown renders and refreshes its line items,
totals, and item count from server-rendered Shopify markup, so the cart has one
rendering source and one refresh path.

## Requirements

### Requirement: Single server-rendered cart dropdown

The cart dropdown contents SHALL be produced by Shopify Liquid from one source,
and SHALL NOT be rebuilt from JavaScript strings in the browser.

#### Scenario: Populated cart renders from Liquid

- **WHEN** a page loads with items in the cart
- **THEN** the dropdown contains the line items rendered by Liquid
- **AND** each line item shows the product title, variant title, quantity, line
  price, and a remove control
- **AND** the dropdown shows the cart total and the checkout control

#### Scenario: Empty cart renders from Liquid

- **WHEN** a page loads with no items in the cart
- **THEN** the dropdown shows the server-rendered empty-cart message
- **AND** no line items or totals are shown

#### Scenario: One line-item renderer

- **WHEN** the dropdown is compared with a future cart page
- **THEN** both use the same shared Liquid line-item partial
- **AND** no browser JavaScript contains line-item markup for the cart

### Requirement: Cart refresh through the Section Rendering API

The dropdown SHALL refresh by requesting the rendered cart dropdown section and
replacing the panel contents, without a full page reload.

#### Scenario: Refresh after a cart change

- **WHEN** an item is added, a quantity is changed, or an item is removed
- **THEN** the dropdown panel contents are replaced with freshly rendered
  server markup
- **AND** the panel stays open in its current position while the contents update

#### Scenario: Refresh when the dropdown opens

- **WHEN** a visitor opens the cart dropdown
- **THEN** its contents reflect the current cart

#### Scenario: No cart request on page load

- **WHEN** any storefront page loads
- **THEN** the cart contents come from the server-rendered page
- **AND** no cart data request is made solely to populate the dropdown

#### Scenario: No duplicate refresh work

- **WHEN** one cart change occurs
- **THEN** the dropdown performs at most one content refresh
- **AND** the theme does not wrap or intercept the global fetch function to
  trigger cart refreshes

#### Scenario: One round trip per line-item change

- **WHEN** a visitor changes a quantity or removes a line in the dropdown
- **THEN** the change and the refreshed panel arrive in one `/cart/change.js`
  response

### Requirement: Immediate quantity feedback

Quantity controls SHALL show the requested value immediately while the server
confirms the change, and SHALL NOT settle on a stale or out-of-order cart.

#### Scenario: Quantity updates on click

- **WHEN** a visitor presses `+` or `−`
- **THEN** the quantity digit shows the requested value immediately

#### Scenario: Rapid clicks stay in order

- **WHEN** a visitor presses a quantity control several times before the first
  response arrives
- **THEN** the server receives the quantities in click order
- **AND** the panel settles on the final requested value

#### Scenario: Failed change reverts

- **WHEN** the latest quantity request fails
- **THEN** the quantity digit returns to its previous value

### Requirement: Item count synchronization

The refreshed cart markup SHALL carry the current item count, and every cart
count indicator in the header SHALL update from that value.

#### Scenario: Count updates after a cart change

- **WHEN** the dropdown refreshes after a cart change
- **THEN** every cart count indicator shows the new item count
- **AND** no separate cart API request is needed for the count

#### Scenario: Count hides on an empty cart

- **WHEN** the refreshed cart has no items
- **THEN** the cart count indicators are hidden

### Requirement: Money formatting follows the shop format

Cart line prices and the cart total SHALL use the theme's Shopify money
formatting in both the initial render and every refresh.

#### Scenario: Prices use the shop money format

- **WHEN** the dropdown renders or refreshes
- **THEN** every price is rendered with the theme's Shopify money filter
- **AND** prices do not hardcode a currency symbol or round away fractional
  amounts

### Requirement: Line-item actions target the exact line

Quantity and remove actions SHALL apply to the specific cart line they belong
to, and SHALL keep working after the panel contents are replaced.

#### Scenario: Removing one of two lines with the same variant

- **WHEN** the cart contains two separate lines for the same variant and the
  visitor removes one of them
- **THEN** only that line is removed
- **AND** the other line and its quantity remain

#### Scenario: Controls survive a refresh

- **WHEN** the dropdown contents are replaced after a refresh
- **THEN** the quantity and remove controls still respond without a page reload

### Requirement: Cart dropdown primary action

The dropdown SHALL present exactly one primary checkout action and SHALL NOT
render accelerated checkout wallet buttons.

#### Scenario: Only the primary checkout action appears

- **WHEN** the dropdown opens with items in the cart
- **THEN** exactly one checkout button is shown, labelled "CHECK OUT"
- **AND** no Shop Pay, PayPal, Google Pay, or other accelerated checkout
  controls appear in the dropdown

#### Scenario: Checkout submits to Shopify checkout

- **WHEN** the visitor activates the checkout button
- **THEN** the cart is submitted to Shopify checkout

### Requirement: Cart panel appearance

The dropdown SHALL keep its existing placement and frosted panel opacity so it
matches the other header menus. Its panel SHALL carry a soft shadow so the
surface separates from light page content without changing the panel color or
adding a border. Its checkout button SHALL use an outlined
dark-text treatment with the same text spacing as the rest of the panel, its
total label and amount SHALL form one right-aligned block aligned with the
desktop quantity group, and its line-item rows SHALL sit on one shared 20px
inset rather than nested card padding. The stepper glyphs SHALL align vertically
with the quantity digits. Line-item rows SHALL NOT have a background fill or
separator; the rows SHALL be grouped by 16px of spacing only, with the line
price/stepper 10px inside the content's right edge. The Remove and quantity
controls SHALL sit 8px above the row's bottom edge. The Remove and quantity
controls SHALL share the
panel's text color and the checkout button's 1px `#888888` border so they read as
buttons. The empty state SHALL have vertical padding so its
message does not touch the panel edges. Rows SHALL NOT show a hover highlight
because they are not interactive, while the Remove and quantity controls SHALL
invert to the same `#555555` fill with light text as the checkout button on
hover so the state stays legible over the translucent panel. The product image
SHALL link to its product page, and the link's hover and keyboard-focus states
SHALL apply to the image only, leaving the row without a highlight and reducing
motion when the visitor prefers reduced motion. The Remove and quantity controls
SHALL expose accessible names that identify their product, and the Remove,
quantity, and checkout controls SHALL use the same thin dark keyboard focus
outline as the image link instead of the browser's default focus ring.

#### Scenario: Panel separates from light page content

- **WHEN** the dropdown is open over a white or light page
- **THEN** the panel edge is visible as a soft shadow
- **AND** the panel background color, opacity, and backdrop blur are unchanged
- **AND** no border is added to the panel

#### Scenario: Panel placement and line items are unchanged

- **WHEN** the dropdown is compared before and after this change
- **THEN** its maximum width, position below the header, and line-item
  typography are visually unchanged
- **AND** its top offset matches the other header dropdowns
- **AND** each row sits 20px from the panel edges with one shared content inset

#### Scenario: Line-item text is vertically balanced

- **WHEN** a line-item row renders
- **THEN** the Remove/quantity controls sit 8px above the row's bottom edge
- **AND** the title and price sit 8px below the row's top edge

#### Scenario: Line-item rows do not look clickable

- **WHEN** the visitor hovers a line-item row
- **THEN** the row background does not change
- **AND** only the Remove and quantity controls show a hover fill

#### Scenario: Line-item rows are visually grouped

- **WHEN** the dropdown renders with multiple line items
- **THEN** the rows are separated by 16px of spacing with no background fill
- **AND** every row keeps the same 20px panel gutter on each side
- **AND** the line price and stepper sit 10px inside the row's content edge

#### Scenario: Product image links to its product page

- **WHEN** the visitor hovers or keyboard-focuses a line item's product image
- **THEN** the image is the link target to that line's product page
- **AND** the link state applies to the image only, not the row
- **AND** the Remove and quantity buttons remain outside the link target
- **AND** keyboard focus on the image, Remove, quantity, and checkout controls
  shows the same thin dark outline instead of the browser default ring
- **AND** each Remove/quantity control exposes an accessible name that identifies
  its product

#### Scenario: Checkout button is visually consistent

- **WHEN** the checkout button renders
- **THEN** its label is "CHECK OUT"
- **AND** it uses a transparent fill, a 1px `#888888` border, dark text, and the
  panel's inherited letter spacing
- **AND** hover inverts it to a `#555555` fill with white text and a matching
  border
- **AND** it spans the row width at a consistent height on desktop and mobile

#### Scenario: Line-item controls read as buttons

- **WHEN** the Remove and quantity controls render
- **THEN** they use the same 1px `#888888` border and 2px radius as the checkout
  button
- **AND** the Remove label uses the same text color as the other line-item text
  rather than pure black

#### Scenario: Empty cart has vertical breathing room

- **WHEN** the dropdown renders with an empty cart
- **THEN** the empty message has even space above and below it
- **AND** the panel is taller than the message text rather than clipping it

#### Scenario: Stepper glyphs align with the quantity value

- **WHEN** the quantity stepper renders
- **THEN** the `+` and `−` glyphs sit on the same vertical center as the
  quantity digits

#### Scenario: Total aligns with the quantity group

- **WHEN** the dropdown renders with items in the cart on desktop
- **THEN** the total label lines up with the QUANTITY label
- **AND** the total amount sits at the right edge of the same block, level with
  the stepper's right edge and 10px inside the panel edge

#### Scenario: Control hover states stay visible

- **WHEN** the visitor hovers Remove or the quantity stepper
- **THEN** the control inverts to a `#555555` fill with white text, matching the
  checkout button's hover
- **AND** the border switches to `#555555` so the fill and outline are one solid
  block
- **AND** the state is clearly distinguishable regardless of what shows through
  the translucent panel behind it
- **AND** the panel background opacity and the panel's backdrop blur remain
  unchanged

### Requirement: Cart dropdown on narrow viewports

The cart dropdown SHALL keep its current 8px side gutters and SHALL NOT overflow
horizontally at any width from 320px up. A line-item row SHALL keep a 100px
minimum height but SHALL grow to fit a wrapped product or variant title instead
of clipping the text or letting the controls escape the row. The line-item list
SHALL scroll inside the panel, and the panel, including its subtotal and
checkout controls, SHALL stay within the viewport on short screens.

#### Scenario: Wrapped title grows the row

- **WHEN** a product title wraps to two or three lines on a narrow viewport
- **THEN** the row grows beyond 100px to fit it
- **AND** the Remove and quantity controls stay inside the row
- **AND** the title is not truncated

#### Scenario: Many lines scroll

- **WHEN** the cart contains more lines than fit in the visible list
- **THEN** the list scrolls independently
- **AND** the subtotal and checkout controls stay visible

#### Scenario: Short viewport keeps the panel on screen

- **WHEN** the dropdown opens on a short viewport
- **THEN** the panel stays within the viewport
- **AND** the checkout control remains reachable

#### Scenario: Narrow phone has no horizontal overflow

- **WHEN** the dropdown renders at 320px wide
- **THEN** the panel, rows, and controls fit without horizontal scrolling
- **AND** the image and text columns keep their existing order

### Requirement: Touch-sized cart controls

Below the 768px breakpoint, the Remove control, each quantity control, and the
checkout button SHALL be at least 44px tall. Their desktop sizes, accessible
names, 1px `#888888` borders, 2px radius, hover fill, and keyboard focus outline
SHALL remain unchanged.

#### Scenario: Mobile controls reach touch size

- **WHEN** the dropdown renders below 768px
- **THEN** Remove, the quantity decrease and increase controls, and CHECK OUT
  are each at least 44px tall

#### Scenario: Desktop controls stay compact

- **WHEN** the dropdown renders at 768px or wider
- **THEN** Remove and the quantity controls keep their current compact height
- **AND** the row keeps its current desktop layout

#### Scenario: Larger controls do not break the row

- **WHEN** the mobile controls are enlarged
- **THEN** they stay on one line with the price and title
- **AND** the controls do not overlap another row or the panel edge

### Requirement: Cart subtotal label

The cart dropdown's total label SHALL read `SUBTOTAL`. The amount SHALL remain
the cart's pre-checkout total rendered with the theme's Shopify money format,
and the `CHECK OUT` label SHALL remain unchanged.

#### Scenario: Populated cart shows the subtotal label

- **WHEN** the dropdown renders with items in the cart
- **THEN** the label reads `SUBTOTAL`
- **AND** the amount uses the theme's Shopify money formatting
- **AND** the checkout label still reads `CHECK OUT`

#### Scenario: Label is not a shipping or tax estimate

- **WHEN** the dropdown shows the subtotal
- **THEN** the value is the cart's pre-checkout total
- **AND** no shipping or tax amount is added or implied by the label

### Requirement: Cart keyboard focus continuity

The Remove and quantity controls SHALL be operable by keyboard. When a quantity
change or removal replaces the panel contents, focus SHALL return to the
equivalent control for the same line. If that line no longer exists, focus SHALL
move to the next line's Remove control, or remain inside the empty panel when
the last line is removed. Focus SHALL NOT fall back to the document body.

#### Scenario: Quantity change keeps focus on the same control

- **WHEN** a quantity control is activated with the keyboard
- **THEN** the panel refreshes with the new quantity
- **AND** focus returns to the equivalent quantity control for that line

#### Scenario: Remove moves focus to the next line

- **WHEN** a line is removed with the keyboard and other lines remain
- **THEN** focus moves to the next line's Remove control

#### Scenario: Removing the last line keeps focus in the panel

- **WHEN** the last line is removed with the keyboard
- **THEN** the dropdown shows the empty state
- **AND** focus remains inside the dropdown

### Requirement: Standalone cart page

The storefront SHALL provide a `/cart` page that renders the current cart from
server-rendered Shopify markup using the shared cart line-item renderer.

#### Scenario: Populated cart page

- **WHEN** a visitor opens `/cart` with one or more cart lines
- **THEN** the page shows every cart line with its product image, product and
  variant information, quantity, line price, and remove control
- **AND** the page shows the cart subtotal and a checkout action

#### Scenario: Empty cart page

- **WHEN** a visitor opens `/cart` with no cart lines
- **THEN** the page shows a clear empty-cart state
- **AND** it does not show line-item controls, a subtotal, or checkout controls

#### Scenario: Shared line-item markup

- **WHEN** the cart dropdown and standalone cart page render the same cart line
- **THEN** both use the same Liquid line-item partial
- **AND** neither renders cart line-item markup from browser-generated strings

### Requirement: Cart-page line actions

The standalone cart page SHALL let visitors change quantities and remove exact
cart lines without confusing one line with another, and SHALL keep the page
usable after each update.

#### Scenario: Change a line quantity

- **WHEN** a visitor submits a new quantity for a cart line
- **THEN** Shopify receives the line's exact cart line key
- **AND** the page reflects the resulting quantity, line price, and subtotal

#### Scenario: Remove one duplicate-variant line

- **WHEN** two separate cart lines contain the same variant and the visitor
  removes one line
- **THEN** only the selected line is removed
- **AND** the other line remains with its quantity

#### Scenario: Failed cart update

- **WHEN** a cart-page quantity or remove update fails
- **THEN** the visitor receives an observable error or recovery state
- **AND** the page does not present stale totals as confirmed server state

### Requirement: Cart-page checkout and wallet actions

The standalone cart page SHALL submit checkout to Shopify and SHALL expose
accelerated wallet buttons on the page when Shopify provides them.

#### Scenario: Standard checkout

- **WHEN** a visitor activates the cart page checkout action
- **THEN** the cart is submitted to Shopify-hosted checkout

#### Scenario: Accelerated wallets on cart page

- **WHEN** the cart page is populated and Shopify provides accelerated payment
  options
- **THEN** the page renders the available accelerated wallet controls
- **AND** those controls are not rendered in the header cart dropdown

### Requirement: View-cart path from dropdown

The populated cart dropdown SHALL provide a `VIEW CART` link immediately above
the `CHECK OUT` action, and the link SHALL navigate to the storefront cart URL.

#### Scenario: Open the full cart from dropdown

- **WHEN** a visitor activates `VIEW CART` in the populated dropdown
- **THEN** the browser navigates to `/cart`
- **AND** the existing header cart trigger remains a click/hover control

#### Scenario: Empty dropdown has no checkout path

- **WHEN** the dropdown is empty
- **THEN** it does not show `VIEW CART` or `CHECK OUT` controls
