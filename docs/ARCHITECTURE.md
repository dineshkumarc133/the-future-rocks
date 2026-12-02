# Architecture and Runtime Flow

## High-level architecture

```mermaid
flowchart TD
  A[Customer browser] --> B[Shopify storefront request]
  B --> C[Shopify route and template resolution]
  C --> D[JSON or Liquid template in templates/]
  D --> E[Active layout in layout/]
  E --> F[Sections in sections/]
  F --> G[Reusable snippets in snippets/]
  F --> H[Shopify objects and theme settings]
  G --> H
  E --> I[CSS and JavaScript assets]
  I --> J[Interactive browser behavior]
  F --> K[Rendered storefront HTML]
  J --> K
```

## Responsibilities by directory

| Directory | Responsibility | Examples |
|---|---|---|
| `layout/` | HTML document shell and global page wrappers | `theme.liquid`, `theme.foxify.liquid` |
| `templates/` | URL/page-type composition; JSON templates select sections | `product.json`, `collection.json`, `page.faq.json` |
| `sections/` | Configurable page modules and major page components | `main-product.liquid`, `header.liquid`, `size-guide-tabs.liquid` |
| `snippets/` | Reusable Liquid fragments | `product-block.liquid`, `variant-picker.liquid`, `social-icons.liquid` |
| `assets/` | CSS, JavaScript, fonts, images and supporting data | `theme.js`, `custom.js`, `redesign.css` |
| `config/` | Theme settings schema and saved values | `settings_schema.json`, `settings_data.json` |
| `locales/` | Translatable storefront strings | `en.default.json`, `fr.json`, `ja.json` |

## Rendering lifecycle

1. Shopify maps the request URL to a page resource and template.
2. A JSON template identifies the sections and their saved settings/blocks. Alternate templates allow different layouts for products, collections and pages.
3. The selected layout prints the document head, global styles/scripts and shared structural groups.
4. Sections render Shopify Liquid using page objects and section settings. Sections may render snippets to avoid repeating markup.
5. Browser assets initialize interactive behavior after markup is delivered. Theme JavaScript handles theme-level interactions; Foxify scripts support corresponding Foxify modules.
6. Shopify handles platform-owned operations such as cart endpoints, product/variant data, customer account routes, localization and checkout.

## Page-level flows

### Product page

`templates/product*.json` → `sections/main-product.liquid` (or other sections declared by the selected template) → product snippets such as variant picker, price, media and product blocks → browser scripts/CSS. The main product section initializes the selected/available variant and featured media, and its block structure controls the product information layout. The exported source also includes alternate product templates such as `product.final-sale.json`, `product.flatback.json`, `product.gwp.json`, `product.nova-preorder.json`, `product.pet-bowl.json` and `product.context.japan.json`.

### Collection page

`templates/collection*.json` → `sections/main-collection.liquid` → product-card/filter/pagination snippets and assets. The section reads collection filter data, sort state and pagination settings. Collection-specific templates customize the composition for selected collections.

### Cart

`templates/cart.json` → `sections/main-cart.liquid`; the cart drawer is provided by `sections/cart-drawer.liquid` when the configured cart mode/layout includes it. The source uses Shopify cart data and cart routes for item rendering and updates. Validate drawer opening, quantity changes, discounts and checkout handoff on a development store.

### Content and campaign pages

`templates/page*.json` → selected content sections. The export includes standard content modules plus campaign/editorial sections and many Foxify-generated sections. Page templates preserve campaign-specific compositions without requiring a separate application backend.

## External platform and app touchpoints observed in source

- **Klaviyo:** footer contains a form class hook based on a section setting (`klaviyo_form_id`). Confirm the corresponding form exists and loads in the live storefront.
- **Google Tag Manager:** a GTM loader is embedded in `layout/theme.liquid`; verify the container ID and consent configuration with the store owner.
- **Tapita SEO:** layout checks for a Tapita script marker and conditionally includes the SEO schema snippet.
- **Foxify:** dedicated layout, sections, snippets and assets exist. Treat generated-ID files as dependencies of saved page compositions; do not remove based only on filenames.
- **Product metafields:** custom product content is read by `second-meta-section-custom.liquid`. Definitions and data live in Shopify Admin, not in the theme ZIP.

These are code-level integration points only; this source inspection does not validate live credentials, app status or successful data exchange.

## Complete section diagrams

For the full inventory diagram of every section file and the template-by-template section composition diagrams, see [`SECTION_ARCHITECTURE_DIAGRAMS.md`](SECTION_ARCHITECTURE_DIAGRAMS.md).
