# Spec Delta

## ADDED Requirements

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
