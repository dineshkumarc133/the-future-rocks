# Feature Workflows and Functional Notes

This document explains the source-level behavior visible in the supplied theme. It is not a substitute for a live functional QA pass.

## 1. Header and navigation

- Main header markup and Theme Editor settings are in `sections/header.liquid`.
- Foxify has a separate `sections/foxify-header.liquid` and supporting assets.
- `assets/foxify-header.js` and `assets/foxify-mobile-nav.js` are present for Foxify/header navigation behavior.
- Sticky header behavior is controlled by section settings in the main header implementation.

**Runtime check:** desktop/mobile menus, sticky state, search entry, localization, keyboard navigation and overlay close behavior.

## 2. Product details and purchase controls

- `sections/main-product.liquid` is the main product-page section. Its Liquid setup chooses the current variant and featured media, checks preorder template suffixes and inspects configured blocks such as variant picker and buy buttons.
- `snippets/variant-picker.liquid`, `snippets/product-block.liquid`, `snippets/product-info-dropdowns.liquid`, price/media snippets and Foxify variant-picker assets support reusable product UI.
- Product templates select different page compositions for product types/campaign requirements.
- `sections/product-mini-recommendations.liquid` renders Shopify product recommendations when the recommendation request has completed and products are available.
- `sections/second-meta-section-custom.liquid` reads product metafields for an additional editorial/text-and-link block.
- `sections/text-custom-section-product.liquid` provides a configurable rich-text custom description section.

**Runtime check:** changing variants updates price/media/availability; add-to-cart sends the selected variant and quantity; preorder labels and product-specific templates behave as intended; metafields render only when populated.

## 3. Collections, filters and product discovery

- `sections/main-collection.liquid` renders collection products and reads Shopify's collection filter data, sort state and pagination settings.
- `snippets/faceted-filters.liquid`, `snippets/foxify-facets.liquid`, `snippets/price-range.liquid` and related assets provide filtering controls.
- Rapid-search snippets and Foxify predictive-search assets are included in the export.
- Numerous `collection.*.json` templates provide specialized collection layouts.

**Runtime check:** filters apply and clear correctly, sorting persists, pagination/load-more works, empty states render, and mobile filter drawers remain usable.

## 4. Cart and shipping information

- `sections/main-cart.liquid` renders the full cart page.
- `sections/cart-drawer.liquid` provides a drawer UI outside the cart-page context when configured.
- `snippets/cart-item.liquid`, `snippets/free-shipping-bar.liquid` and `snippets/shipping-calculator.liquid` support cart-line and shipping-related UI.
- `assets/shipping-calculator.v1.0.min.js` is included as a supporting script.

**Runtime check:** add/remove items, quantity changes, cart note updates, free-shipping progress, shipping estimates and checkout navigation.

## 5. Footer and newsletter

- `sections/footer.liquid` includes a Klaviyo embed placeholder based on the `klaviyo_form_id` section setting.
- Footer navigation is configured through menu blocks; social icons use theme snippets/settings; legal links use a separate lower-footer menu.
- The footer source comments describe the redesigned footer and its data sources.

**Runtime check:** correct menu links, newsletter form load/submission, social destinations, legal links and mobile country/language controls.

## 6. Size guide

- `sections/size-guide-tabs.liquid` is a large custom section with tab navigation and configurable styles/content.
- `templates/page.custom-size-guide.json` and related page templates can compose this section into the relevant content page.

**Runtime check:** each tab selects the matching panel, active states and accessibility attributes update, and table interactions work on mobile.

## 7. Search, content and campaign sections

- Search templates include `templates/search.json`, `templates/search.data.liquid` and `templates/page.rapid-search-results-page.liquid`.
- Content templates cover pages, blogs, articles, customer accounts, gift cards and 404.
- The section directory includes banners, slideshows, gallery, video, text/media, multi-column, testimonials, newsletter, FAQ and other content sections.
- Many `foxify-*.liquid` sections are generated campaign modules. Their opaque filenames should be mapped to their actual JSON template references before cleanup.

## 8. Analytics and SEO integration points

- `layout/theme.liquid` includes a Google Tag Manager bootstrap snippet.
- The layout conditionally includes `tapita-seo-schema` when the Tapita marker is detected in Shopify's header content.
- Structured data snippets exist for product and article content.
- The layout contains page-specific `noindex` conditions for two Flourishan paths.

**Runtime check:** verify the GTM container, consent mode, duplicate tracking prevention, canonical/robots metadata and rendered JSON-LD using the live storefront and approved analytics tools.

## 9. Important dependencies outside the theme

The ZIP does not include Shopify Admin data or third-party app configuration. The following may be required to reproduce all behavior:

- Products, variants, collections, navigation menus, pages and blog content.
- Product metafield definitions and populated values.
- Klaviyo form configuration and any app embed settings.
- Foxify app configuration/metafields and generated page content.
- GTM container configuration and any analytics/consent apps.
- Shipping, markets, localization, checkout and payment settings.

Document and validate these dependencies before migrating the theme to another store.
