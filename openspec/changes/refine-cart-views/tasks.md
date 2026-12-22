# Tasks

## 1. Extract cart presentation into one stylesheet

- [ ] 1.1 Create `theme/assets/cart.css` and load it in `theme/layout/theme.liquid` immediately after `index.css`. Verify the file is served and the dropdown renders visually unchanged with no other edits yet.
- [ ] 1.2 Move the cart row and control rules from `theme/sections/header.liquid` into `cart.css` with identical selectors: `.cart-item`, `.cart-items-list`, `.cart-item-content`, `.cart-item-top`, `.remove-item`, `.quantity-adjust`, `.quantity-value`, and their hover and focus states. Scope the 767px control-sizing rules to `.main-cart` because only the cart page renders those controls on mobile; keep the 360px query for the dropdown. Verify both cart views and the mobile cart-page controls look unchanged.
- [ ] 1.3 Scope the row inset to `.cart-dropdown .cart-item` so it no longer reaches the cart page, and confirm the cart page's line items now sit flush with their container.
- [ ] 1.4 Keep the cart triggers, count badge, trigger focus outlines, and all cart JavaScript in `header.liquid`; confirm no unused cart rule remains there.

## 2. Reframe cart line-item thumbnails

- [ ] 2.1 In `cart.css`, expose `--cart-thumb-w` / `--cart-thumb-h` on `.cart-item` with 80×100 defaults, and size `.cart-item-image-link` and its image from those properties. In `theme/snippets/cart-line-item.liquid`, remove the fixed `w-[65px] h-[100px]` utilities and explicit `width`/`height` attributes, and raise `image_url` to `width: 192`, keeping the link, alt text, accessible label, `object-cover`, and lazy loading.
- [ ] 2.2 In `theme/sections/main-cart.liquid`, set 96×120 for the page at and above 900px and 80×100 below it by overriding the two properties; remove the old 78×120 and 65×100 width/height rules. Verify the dropdown stays 80×100 at every width.
- [ ] 2.3 Verify both views show an uncropped 4:5 image, neither row overflows, and a long product title still wraps cleanly at 320px and 375px.

## 3. Match the cart-page image interaction

- [ ] 3.1 Confirm the shared `.cart-item-image-link` hover and `:focus-visible` states in `cart.css` apply on the cart page: shadow, `scale(1.03)`, and the reduced-motion branch. Verify the surrounding row shows no background or border change, and that the image still links to its product with reduced motion enabled.

## 4. Fix the stacked cart-page divider

- [ ] 4.1 Replace `.main-cart__items { padding-right: 0.5rem }` with `scrollbar-gutter: stable` and verify every line-item rule keeps the same width with and without a scrollbar.
- [ ] 4.2 Below 900px, suppress the last line item's bottom rule so the summary's `border-top` is the single divider; keep inter-item rules. Verify exactly one rule sits at the boundary and that inter-item rules remain.
- [ ] 4.3 At 900px and above, verify the items column keeps its last line-item rule and the summary keeps its own edge rule.
- [ ] 4.4 Verify the transition at 899/900px: thumbnails, layout, and divider rules switch together, with no width range using stacked layout and desktop thumbnail sizes.

## 5. Add a continue-shopping path

- [ ] 5.1 Render a `Continue shopping` link using `.main-cart__continue` inside `.main-cart__summary` after the checkout and wallet block, so it appears only in the populated state. Verify it resolves to the product catalog URL and matches the empty-state link's style.
- [ ] 5.2 Verify on desktop and mobile that the link is reachable, shows the page's thin focus outline, and that the sticky mobile summary still leaves the items list scrollable.

## 6. Enlarge the cart-page checkout label

- [ ] 6.1 Add `font-size: 0.875rem` to `.main-cart__checkout` without changing its width, 44px minimum height, border, radius, hover inversion, or focus outline. Verify the label measures 14px and matches the subtotal's size.

## 7. Make the cart trigger navigate

- [ ] 7.1 In `theme/sections/header.liquid`, change `.desktop-cart-trigger` from a button to a link to `routes.cart_url`, remove `aria-expanded`/`aria-controls` from it, and keep its label, count badge, size, position, and focus outline.
- [ ] 7.2 Remove the desktop click/toggle handler and open the preview on keyboard focus instead, keeping pointer hover, Escape, focus-leave closing, and the automatic preview after add. Verify that click and Enter navigate, hover and focus open the preview, and the preview does not toggle closed on activation.
- [ ] 7.3 Change `.mobile-cart-trigger` to a link to `routes.cart_url` and remove its click handler. Verify a tap navigates and no dropdown appears on a phone-width viewport.
- [ ] 7.4 Remove the now-unreachable mobile preview paths from `header.liquid`: drop the mobile trigger from the trigger list, remove the expanded-state handling with the link semantics, remove the mobile fallback in the focus-restore path, drop the mobile overlay-color branches, and guard the automatic preview after add-to-cart so it opens only when the desktop trigger is available. Keep `cart:updated` count updates working on both header states.
- [ ] 7.5 Remove mobile-only dropdown rules from `cart-dropdown.liquid` that can no longer render (the 767px touch-sized checkout and row cap).
- [ ] 7.6 Verify the cart count badge and `cart:updated` refresh still work from both header states, and that on desktop the preview still opens automatically after an add-to-cart while on a phone-width viewport it does not.

## 8. Close out

- [ ] 8.1 Run `shopify theme check --path theme` and `git diff --check`; resolve any new offenses or whitespace errors.
- [ ] 8.2 Run `openspec validate refine-cart-views --strict` and confirm the change validates.
- [ ] 8.3 Compare both cart views in the development preview on desktop, tablet (768–899px), and mobile for regressions in row height, subtotal alignment, and dropdown panel sizing.
