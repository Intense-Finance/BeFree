# Changelog

All notable changes to BeFree (OpenCart 4 theme). This file collects the "Changes in" notes from the README; the README keeps them too.

Versions are published as GitHub releases when they carry a date and a tag below. Versions 1.1.0, 1.2.1 and 1.2.2 were never tagged, and the 1.2.6 work shipped inside 1.2.7, so there is no 1.2.6 release.

## [1.2.7] - 2026-11-26, tag v1.2.7 (includes the work first labelled 1.2.6)

- Product Use finder results now sit inside `#content`, so OpenCart's stock footer padding keeps the footer from overlapping the bottom cards, and an empty price tag is omitted when prices are blank or hidden.
- Mobile mini-cart and footer clearance: the floating Call button hides while the mini-cart dropdown is open so Checkout stays reachable, and footers reserve bottom space on small screens when `.pn-call` is shown.
- Contrast polish: readable dark-input placeholders, `.text-secondary` / `.help-block` colors, dark text inside white modals/popovers/list items, visible `.btn-light` buttons inside white cards and modals, inline `.alert a` contrast, dark styling for remaining `#alert` variants, and higher-contrast validation errors on dark and light surfaces.
- Optional **US date format** switch in theme admin (off by default). When enabled on English storefronts, switches short, long, and datetime formats to `m/d/Y` while preserving OpenCart's `d/m/Y` default when off.
- Bumped `befree.css?v=1.2.7` cache-buster. `payment-badges.css?v=1.2.1` is unchanged.

## [1.2.5] - 2026-11-14, tag v1.2.5

- Checkout card labels stay readable on the dark theme when a store uses the Clear Thinking Stripe panel. That panel is a white box, so the card number, expiry, and security-code labels were inheriting the light page color. The rules are optional, scoped to the checkout page, and do nothing when those elements are absent.
- On a small screen the mini-cart fits the viewport, so the remove button, prices, and Checkout stay reachable.
- The stylesheet link for befree.css now includes `?v=1.2.5`, so a browser that cached the old file picks up these rules. `payment-badges.css?v=1.2.1` is unchanged.

## [1.2.4] - 2026-11-13, tag v1.2.4

- Fixes a 500 error on OpenCart 4.1 caused by a `product_special` table lookup. OpenCart 4.1 stores specials in `product_discount` with `special` = 1. The theme now checks which table exists, so it still works on OpenCart 4.0.x and does not fail if the old table is missing.

## [1.2.3] - 2026-11-13, tag v1.2.3

- Product pages no longer pull in a separate badge template. OpenCart 4 cannot find that include, and every product page failed to load. The same badge markup now sits inside the product template. It is still off until a store turns it on. The wording is unchanged.

## [1.2.2] - not tagged separately

- Guest Checkout is easier to see. On the checkout register step it is a bold choice with the hint "No account needed". Register Account stays the default. This is on for every store using the theme.
- A row of payment badges can sit under Add to Cart. It is off until a store turns it on in the product template. The row says all payments are processed by PayPal. Apple Pay and Google Pay stay hidden until those are turned on inside the badge template.
- The badge and guest-checkout styles live in a new file, `payment-badges.css`, so the `befree.css?v=1.2.1` link from 1.2.1 is unchanged.

## [1.2.1] - not tagged separately

- Storefront text is easier to read on the dark background. Body text is 16px instead of Bootstrap's 13px. Small notes are at least 14px. Form labels are 15px instead of 12px.
- Headings are a light gray instead of OpenCart's #444, which was too dim on black. Product page titles and product card titles are white and bold, and they stay the same size.
- Information pages (terms, delivery, and the other information topics) use 17px body text and light headings. The stylesheet link for befree.css now includes `?v=1.2.1`, so a browser that cached the old file for up to 7 days picks up the new one.

## [1.2.0] - 2026-11-12, tag v1.2.0

- Product pages publish their own share card (Open Graph and X): the product name, a short plain-text description, a square photo, and the price. Other pages use the page title, the meta description, and the store logo when the store has one. A share image URL, a fallback description, and an X handle are theme settings. All three start blank, and a value that is not a public URL or a handle is ignored.
- Shelf cards show a special price when the product has one. The regular price is struck through.
- Each hub can take an optional map link. Paste an http or https URL. Leave it blank and the hub name stays plain text.
- On a small screen the category menu opens in an off-canvas panel. On a wide screen it stays one wrapping row. A category with more than eight children is shown in columns, and a long menu scrolls.
- Popup alerts use the dark theme. Links on light surfaces use the same dark lime as the side menu so they stay readable.
- A link with class `bf-em` and a reversed `data-e` value (`user|domain`, characters reversed) becomes a `mailto:` link. This package does not include an address.
- The 1600px header and footer stay off until you add the class `befree-wide`. See below.

## [1.1.2] - 2026-11-12, tag v1.1.2

- Optional 1600px wide header and footer. It is off by default, so existing stores look the same. Add the `befree-wide` class to the body tag to turn it on (see "Optional: wide header and footer" below).
- Side-menu links on light backgrounds use a readable dark lime (#3F6212, hover #365314).

## [1.1.1] - 2026-11-01, tag v1.1.1

- A saved blank text field stays blank on the storefront. Hub names, the highlight, the hero kicker, and the hero title no longer snap back to "Hub 2", "Your line", or the other sample sentences after you clear them.
- A field that has never been saved still shows its sample sentence. Saving that field blank is what clears it. A new install still opens with the samples filled in.
- The home hero lead is a theme setting. Until you save it, the storefront keeps the sentence it already used.
- Empty hub cards, empty stat blocks, and the dot or plus next to a missing hub name are not printed.

## [1.1.0] - not tagged separately

- Renamed from the single-store build to BeFree for redistribution.
- Removed the previous store's phone numbers, addresses, product claims, and named quotes from the defaults.
- Made one package cover OpenCart 4.0 and 4.1.
