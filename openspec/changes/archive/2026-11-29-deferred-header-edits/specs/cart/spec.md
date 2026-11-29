# Spec Delta

## ADDED Requirements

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
