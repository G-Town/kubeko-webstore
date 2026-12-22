# Spec Delta

## MODIFIED Requirements

### Requirement: Keyboard access to the cart dropdown

The desktop cart trigger SHALL be a link to the cart page, operable with and
without a pointer. Pointer hover and keyboard focus SHALL open the cart dropdown
as a preview. Activating the trigger SHALL navigate to the cart page and SHALL
NOT toggle the preview. Because the trigger navigates rather than disclosing a
panel, it SHALL NOT report an expanded state or reference the panel as a
controlled popup. Escape SHALL close an open preview and return focus to the
trigger. Moving focus outside the panel and the trigger SHALL close the preview.
An automatically shown cart SHALL NOT close while focus is inside the panel or on
the trigger.

#### Scenario: Keyboard opens the cart

- **WHEN** the desktop cart trigger receives keyboard focus
- **THEN** the cart preview opens
- **AND** Tab continues into the panel's controls

#### Scenario: Keyboard closes the cart

- **WHEN** the cart preview is open and the visitor activates the trigger
- **THEN** the browser navigates to the cart page
- **AND** the preview does not toggle on the way

#### Scenario: Escape closes and restores focus

- **WHEN** focus is inside the open cart preview and the visitor presses Escape
- **THEN** the preview closes
- **AND** focus returns to the cart trigger

#### Scenario: Focus leaving closes the cart

- **WHEN** the preview is open and focus moves outside the panel and the trigger
- **THEN** the preview closes

#### Scenario: Hover still opens the cart

- **WHEN** a pointer hovers the desktop cart trigger
- **THEN** the cart preview opens
- **AND** moving the pointer into the panel keeps it open

#### Scenario: Auto-shown cart waits for focus to leave

- **WHEN** the cart is shown automatically after an add and focus enters the
  panel or a cart trigger
- **THEN** the automatic close is postponed until focus leaves
- **AND** the cart closes when focus leaves

### Requirement: Keyboard-operable mobile cart trigger

The mobile cart trigger SHALL be a native link to the cart page that can receive
focus and be activated with Enter or Space. It SHALL keep its current label,
count badge, size, and position. It SHALL NOT open the cart dropdown, so the
dropdown is a desktop preview only.

#### Scenario: Mobile cart trigger is focusable

- **WHEN** the visitor tabs through the mobile header
- **THEN** the cart trigger receives focus
- **AND** activating it navigates to the cart page
- **AND** no cart dropdown appears

### Requirement: Cart close keeps the header bar visible

When the cart preview closes after a hover open, the header SHALL remain visible
instead of reapplying a hidden state from the current scroll position. The
exception is a cart shown automatically while the bar was already hidden by
scrolling down: closing that cart SHALL restore the hidden state.

#### Scenario: Closing a hovered cart keeps the bar

- **WHEN** the page is scrolled and the visitor opens the cart by hovering its
  trigger
- **AND** the cart closes because the pointer moves to SEARCH or away from the
  header
- **THEN** the header bar stays at full opacity

#### Scenario: Auto-shown cart restores the hidden bar

- **WHEN** the header bar is hidden by a downward scroll
- **AND** the cart is shown automatically after an add
- **THEN** closing the cart returns the header bar to its hidden state

## ADDED Requirements

### Requirement: Cart preview is limited to the desktop layout

The cart preview dropdown SHALL open only where the desktop header trigger is
present. Below the header's 768px breakpoint the preview SHALL NOT open from the
cart trigger, pointer hover, keyboard focus, or the automatic preview after an
add-to-cart. Cart count updates SHALL still apply on those viewports.

#### Scenario: Add to cart on a narrow viewport

- **WHEN** a visitor adds an item at a viewport below the desktop header
  breakpoint
- **THEN** the cart preview does not open
- **AND** the cart count badge still reflects the new item count
