# Spec Delta

## ADDED Requirements

### Requirement: Shared header dropdown elevation

The SHOP, COLLECTIONS, and every other top-level navigation dropdown SHALL use
the same elevation treatment as the cart dropdown: a soft shadow of
`0 4px 12px rgba(0, 0, 0, 0.05)` plus
`0 0.5px 1px rgba(0, 0, 0, 0.03)`. The panels SHALL keep their existing
background color, opacity, backdrop blur, and absence of a border. Changing the
elevation SHALL change all of these panels together.

#### Scenario: Navigation dropdown matches the cart panel

- **WHEN** a navigation dropdown and the cart dropdown are open over a white or
  light page
- **THEN** both panels show the same soft shadow
- **AND** both keep the same translucent background, backdrop blur, and no border

#### Scenario: Elevation does not alter the surface

- **WHEN** the shared elevation is applied to a navigation dropdown
- **THEN** its background color and opacity are unchanged
- **AND** its corner radius and panel width are unchanged

### Requirement: Header bar elevation

While the page is scrolled past the top and the header bar is visible, the
translucent bar SHALL use the same soft shadow as the dropdown panels:
`0 4px 12px rgba(0, 0, 0, 0.05)` plus
`0 0.5px 1px rgba(0, 0, 0, 0.03)`. At the top of the page the bar SHALL have no
shadow, including while a panel is open. The bar SHALL fade its opacity and
shadow over the same 300ms used by the logo instead of switching with `display`,
and the bar SHALL keep its background color, opacity, blur, and height.

#### Scenario: Scrolled bar picks up the shared shadow

- **WHEN** the page is scrolled past the top and the header bar is visible
- **THEN** the bar has the same soft shadow as the dropdown panels
- **AND** its background color, opacity, blur, and height are unchanged

#### Scenario: Flat bar at the top

- **WHEN** the page is at the top of the document
- **THEN** the header bar has no shadow
- **AND** it has no shadow even while a dropdown or the cart is open

#### Scenario: Shadow fades with the bar

- **WHEN** the bar is shown or hidden by scrolling
- **THEN** its opacity and shadow fade over roughly 300ms
- **AND** no flash of the bar appears at initial page load

### Requirement: Cart close keeps the header bar visible

When the cart closes after a hover or click open, the header SHALL remain
visible instead of reapplying a hidden state from the current scroll position.
The exception is a cart shown automatically while the bar was already hidden by
scrolling down: closing that cart SHALL restore the hidden state.

#### Scenario: Closing a hovered cart keeps the bar

- **WHEN** the page is scrolled and the visitor opens the cart by hovering or
  clicking its trigger
- **AND** the cart closes because the pointer moves to SEARCH or away from the
  header
- **THEN** the header bar stays at full opacity

#### Scenario: Auto-shown cart restores the hidden bar

- **WHEN** the header bar is hidden by a downward scroll
- **AND** the cart is shown automatically after an add
- **THEN** closing the cart returns the header bar to its hidden state

### Requirement: Keyboard access to the cart dropdown

The desktop cart trigger SHALL be operable without a pointer. Enter or Space
SHALL open the dropdown, and activating the trigger again SHALL close it. The
trigger SHALL expose its expanded state and reference the cart panel by id.
Escape SHALL close the open cart and return focus to the trigger. Moving focus
outside the panel and the cart triggers SHALL close it. Pointer hover SHALL keep
opening the cart as it does today. An automatically shown cart SHALL NOT close
while focus is inside the panel or on a cart trigger.

#### Scenario: Keyboard opens the cart

- **WHEN** the desktop cart trigger has keyboard focus
- **THEN** pressing Enter or Space opens the cart dropdown
- **AND** the trigger reports an expanded state

#### Scenario: Keyboard closes the cart

- **WHEN** the cart dropdown is open and the visitor activates the trigger again
- **THEN** the dropdown closes
- **AND** the trigger reports a collapsed state

#### Scenario: Escape closes and restores focus

- **WHEN** focus is inside the open cart dropdown and the visitor presses Escape
- **THEN** the dropdown closes
- **AND** focus returns to the cart trigger

#### Scenario: Focus leaving closes the cart

- **WHEN** the cart was opened by keyboard or click and focus moves outside the
  panel and both cart triggers
- **THEN** the dropdown closes

#### Scenario: Hover still opens the cart

- **WHEN** a pointer hovers the desktop cart trigger
- **THEN** the cart dropdown opens as before

#### Scenario: Auto-shown cart waits for focus to leave

- **WHEN** the cart is shown automatically after an add and focus enters the
  panel or a cart trigger
- **THEN** the automatic close is postponed until focus leaves
- **AND** the cart closes when focus leaves

### Requirement: Keyboard-operable mobile cart trigger

The mobile cart trigger SHALL be a native button that can receive focus and be
activated with Enter or Space. It SHALL expose its expanded state and reference
the cart panel by id, and it SHALL keep its current label, count badge, size,
and position.

#### Scenario: Mobile cart trigger is focusable

- **WHEN** the visitor tabs through the mobile header
- **THEN** the cart trigger receives focus
- **AND** Enter or Space opens the cart dropdown
- **AND** its expanded state is reported

### Requirement: Keyboard access to navigation dropdowns

A top-level navigation link with children SHALL open its dropdown when the link
receives keyboard focus. Focus SHALL be able to enter the panel from the parent
link: Tab from the parent moves to the first link in the panel, Tab from the
panel's last link closes the panel and moves to the next top-level link, and
Shift+Tab from the panel's first link returns to the parent. The parent link
SHALL expose that it controls a popup and whether the popup is expanded. Escape
SHALL close the dropdown and return focus to the parent link. Moving focus
outside the parent item and its dropdown SHALL close it. Hover behavior SHALL
remain unchanged.

#### Scenario: Focus opens a navigation dropdown

- **WHEN** a top-level link with children receives keyboard focus
- **THEN** its dropdown opens
- **AND** the parent link reports an expanded state

#### Scenario: Submenu links are keyboard reachable

- **WHEN** a navigation dropdown is open, focus is on its parent link, and the
  visitor presses Tab
- **THEN** focus moves to the first link in the panel

#### Scenario: Tabbing past the last dropdown link moves on

- **WHEN** focus is on the last link in an open navigation dropdown and the
  visitor presses Tab
- **THEN** the dropdown closes
- **AND** focus moves to the next top-level navigation link

#### Scenario: Shift+Tab returns to the parent link

- **WHEN** focus is on the first link in an open navigation dropdown and the
  visitor presses Shift+Tab
- **THEN** focus returns to the parent link

#### Scenario: Escape closes a navigation dropdown

- **WHEN** focus is inside an open navigation dropdown and the visitor presses
  Escape
- **THEN** the dropdown closes
- **AND** focus returns to the parent link

#### Scenario: Focus leaving closes a navigation dropdown

- **WHEN** focus moves outside an open navigation dropdown and its parent item
- **THEN** the dropdown closes

#### Scenario: Hover behavior is unchanged

- **WHEN** a pointer hovers a top-level navigation item
- **THEN** its dropdown opens and the other top-level items fade exactly as
  before

### Requirement: Visible keyboard focus in the header

Header navigation links, dropdown links, both cart triggers, the mobile menu
links, the mobile menu close control, and the search trigger SHALL show a
`1px solid #444444` outline with a `2px` offset when focused through the
keyboard. The outline SHALL be visible against the translucent panel surface.
Activating a control with a pointer SHALL NOT show the keyboard outline.

#### Scenario: Keyboard focus is visible

- **WHEN** the visitor moves focus to a header link or control with the keyboard
- **THEN** a thin dark outline with a 2px offset is visible
- **AND** the same treatment is used for navigation, cart, and mobile menu
  controls

#### Scenario: Pointer use does not show the outline

- **WHEN** the visitor activates a header control with a pointer
- **THEN** the keyboard focus outline is not shown

### Requirement: Mobile menu stays reachable

The mobile menu SHALL keep its CLOSE control visible, SHALL scroll its link list
when the links exceed the available height, and SHALL keep the panel within the
viewport on short screens. Every mobile menu link SHALL have a target at least
44px tall.

#### Scenario: Long menu scrolls

- **WHEN** the mobile menu contains more links than fit in the panel
- **THEN** the link list scrolls
- **AND** the CLOSE control stays visible

#### Scenario: Short viewport keeps the menu usable

- **WHEN** the mobile menu is opened on a short viewport
- **THEN** the panel stays within the viewport
- **AND** the CLOSE control remains reachable

#### Scenario: Mobile menu links are touch sized

- **WHEN** the mobile menu renders at a phone width
- **THEN** each link is at least 44px tall

### Requirement: Compact desktop navigation fits

At widths at or above 768px, the rendered top-level links, the centered logo,
and the right-side header actions SHALL NOT overlap. When the configured menu is
too wide for the viewport, the header SHALL preserve separation by reducing
spacing or by making the navigation scroll rather than overlap another element.

#### Scenario: Current menu fits at the compact desktop breakpoint

- **WHEN** the header renders at 768px wide
- **THEN** the last top-level link stays clear of the centered logo
- **AND** the logo stays clear of the search and cart actions

#### Scenario: Wider menu does not overlap

- **WHEN** the configured top-level menu is wider than the compact desktop
  header allows
- **THEN** the navigation preserves separation from the logo and actions
- **AND** no link is drawn underneath the logo or the right-side actions

### Requirement: Current-page indication

The header SHALL indicate the current page in its top-level navigation without
underlining. A top-level item whose link matches the page SHALL carry
`aria-current="page"` and keep its parent chevron at full opacity. Inside the
SHOP and COLLECTIONS dropdowns, only links whose URL exactly matches the current
page SHALL be marked at full opacity, using the existing `data-submenu-active`
treatment and without adding an underline or bold weight. Product pages SHALL
NOT mark any menu link. Opening a dropdown SHALL leave the right pane empty and
SHALL NOT preselect a group, except that when the current page is inside a
group's sublist, that group SHALL open with the current link highlighted.

#### Scenario: Current top-level page is marked

- **WHEN** a page is rendered whose top-level navigation item is active
- **THEN** the item's link has `aria-current="page"`
- **AND** its parent chevron is at full opacity
- **AND** the link is not underlined

#### Scenario: Current dropdown link is marked

- **WHEN** the visitor opens a dropdown on a page whose exact menu link is
  inside that dropdown
- **THEN** that link is at full opacity
- **AND** no new underline or bold weight is introduced
- **AND** other menu links keep their normal opacity

#### Scenario: Product page marks no menu link

- **WHEN** the visitor opens a dropdown on a product page
- **THEN** no menu link is marked as the current page

#### Scenario: Opening a dropdown leaves the pane empty

- **WHEN** the visitor opens SHOP or COLLECTIONS from the home page, a product
  page, or a page with no matching menu link
- **THEN** the right pane is empty
- **AND** no group is preselected

#### Scenario: Current sublist page opens its group

- **WHEN** the current page is one of a group's sublist links
- **AND** the visitor opens that dropdown
- **THEN** the group opens and the current link is highlighted in the pane
- **AND** hovering another group still replaces the pane

#### Scenario: Active state survives reopening

- **WHEN** a dropdown is closed and opened again
- **THEN** the current page indication remains

## REMOVED Requirements

### Requirement: Active page indication

**Reason**: The old requirement preselected the matching or first child group
whenever a dropdown opened, filling the right pane without a hover or focus
choice. That default pane content also highlighted groups on product pages and
pages with no matching menu link.

**Migration**: Use the new "Current-page indication" requirement. The current
top-level link keeps `aria-current="page"`, exact menu links inside the dropdowns
are marked at full opacity, and the right pane stays empty until a group is
hovered or focused.
