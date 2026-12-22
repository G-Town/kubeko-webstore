# Spec Delta

## ADDED Requirements

### Requirement: Cart line-item thumbnail framing

Cart line-item thumbnails SHALL frame the storefront's 4:5 product photography
without cropping the image's sides. The dropdown thumbnail SHALL be 80×100
pixels. The cart-page thumbnail SHALL be 96×120 pixels at and above the page's
900px two-column breakpoint and 80×100 pixels below it, so thumbnail size
follows the page layout. Thumbnails SHALL keep the image's 4:5 ratio at every
size and SHALL request a source image at least twice the displayed width so the
wider framing stays sharp. The shared line-item partial SHALL remain structural;
thumbnail dimensions SHALL be defined in cart presentation styles, not in the
partial's utility classes.

#### Scenario: Full product frame is visible

- **WHEN** a cart line item renders in the dropdown or on the cart page
- **THEN** the thumbnail shows the product image at a 4:5 ratio
- **AND** the image's left and right edges are not cropped

#### Scenario: Thumbnail size follows the page layout

- **WHEN** the cart page renders above its 900px two-column breakpoint
- **THEN** its thumbnails are 96×120 pixels
- **WHEN** it renders below that breakpoint
- **THEN** its thumbnails are 80×100 pixels
- **AND** the thumbnail keeps the same 4:5 ratio at both sizes

#### Scenario: Thumbnails stay sharp

- **WHEN** a thumbnail renders on a high-density display
- **THEN** the requested image source is at least twice the displayed width
- **AND** the thumbnail is not visibly blurry

### Requirement: Cart presentation has one owner

Cart line-item rows, thumbnails, image interaction, and the Remove and quantity
controls SHALL take their presentation from cart styles that apply to both cart
views. Header styles SHALL NOT style cart page content, and the dropdown-only
row inset SHALL apply only inside the dropdown. Each view SHALL declare only its
own composition and thumbnail dimensions.

#### Scenario: Header styles do not reach cart page content

- **WHEN** the cart page renders
- **THEN** its line items are not inset, bordered, or spaced by header styles
- **AND** the same cart styles produce the dropdown's row presentation

#### Scenario: One place to change a thumbnail dimension

- **WHEN** a maintainer changes a cart thumbnail size
- **THEN** the size is changed in cart presentation styles for that view only
- **AND** no utility class in the shared line-item partial must be overridden

### Requirement: Cart-page image interaction

Cart-page product images SHALL respond to hover and keyboard focus the same way
the dropdown's images do, so both cart views share one interaction language. The
response SHALL apply to the image only, SHALL NOT highlight the surrounding row,
and SHALL be suppressed when the visitor prefers reduced motion.

#### Scenario: Cart-page image hover and focus

- **WHEN** the visitor hovers or keyboard-focuses a cart-page product image
- **THEN** the image gains a soft shadow and a slight scale
- **AND** the surrounding row shows no background or border change

#### Scenario: Reduced motion

- **WHEN** the visitor prefers reduced motion
- **THEN** the cart-page image shows no scale change on hover or focus
- **AND** the image link remains operable

### Requirement: Continue-shopping path

The standalone cart page SHALL give the visitor a way back to the product
catalog in both populated and empty states. The action SHALL reuse one link
style and SHALL expose the same thin keyboard focus outline as the page's other
controls.

#### Scenario: Populated cart page offers a way back

- **WHEN** the cart page renders with one or more cart lines
- **THEN** it shows a `Continue shopping` action next to the checkout controls
- **AND** activating it navigates to the product catalog

#### Scenario: Empty cart page keeps the way back

- **WHEN** the cart page renders with no cart lines
- **THEN** the empty state shows the same `Continue shopping` action

### Requirement: Cart-page checkout label

The cart-page checkout button SHALL use a 14px label so the text is proportionate
to its 44px height and matches the subtotal's type size. The label SHALL remain
uppercase and the button SHALL keep its transparent fill, 1px `#888888` border,
2px radius, hover inversion, and focus outline.

#### Scenario: Checkout label matches the summary type size

- **WHEN** the populated cart page renders its summary
- **THEN** the `CHECK OUT` label is 14px
- **AND** the subtotal text remains 14px

#### Scenario: Checkout treatment is unchanged

- **WHEN** the visitor hovers or keyboard-focuses the cart-page checkout button
- **THEN** it inverts to a `#555555` fill with white text and a matching border
- **AND** keyboard focus shows the page's thin dark outline

### Requirement: Stacked cart page divider

Below the page's 900px two-column breakpoint, cart items stack above the summary.
The boundary between them SHALL be a single horizontal rule, and the rule SHALL
share the same left and right edges as the line-item rules above it. No line item
SHALL draw its own bottom rule at that boundary.

#### Scenario: One rule at the items-to-summary boundary

- **WHEN** the cart page stacks its items above the summary
- **THEN** exactly one horizontal rule separates the last line item from the
  summary
- **AND** the rule spans the same width as the rules between line items

#### Scenario: Separators between line items remain

- **WHEN** the stacked cart page renders two or more line items
- **THEN** each line item except the last is separated by a rule
- **AND** the last line item has no bottom rule of its own below the breakpoint

#### Scenario: Two-column layout keeps its rules

- **WHEN** the cart page renders at or above its 900px breakpoint
- **THEN** the items column and the summary keep their own rules
- **AND** no boundary rule is duplicated within a column

## MODIFIED Requirements

### Requirement: View-cart path from dropdown

The populated cart dropdown SHALL provide a `VIEW CART` link immediately above
the `CHECK OUT` action, and the link SHALL navigate to the storefront cart URL.
The header cart trigger SHALL navigate to that same page when activated, while
hover or keyboard focus may reveal the dropdown as a preview.

#### Scenario: Open the full cart from dropdown

- **WHEN** a visitor activates `VIEW CART` in the populated dropdown
- **THEN** the browser navigates to `/cart`
- **AND** the header cart trigger navigates to the same page rather than
  toggling the dropdown

#### Scenario: Empty dropdown has no checkout path

- **WHEN** the dropdown is empty
- **THEN** it does not show `VIEW CART` or `CHECK OUT` controls
