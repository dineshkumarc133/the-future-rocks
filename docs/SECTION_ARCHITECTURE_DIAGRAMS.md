# Complete Section Architecture & Diagrams

> This document enumerates every Liquid section file found in the supplied theme export. Grouping is based on filenames for navigation; exact behavior must be read from each section source and its schema.

## 1. Storefront composition flow

```mermaid
flowchart TD
  A[Shopify storefront request] --> B[Resolved JSON / Liquid template]
  B --> C[Layout shell]
  C --> D[Header group / shared sections]
  C --> E[Template section sequence]
  E --> F[Reusable snippets]
  E --> G[Shopify objects + section settings]
  F --> G
  D --> H[Rendered storefront HTML]
  E --> H
  H --> I[CSS and JavaScript assets]
  I --> J[Browser interactions]
```

## 2. All theme sections — complete section map

The following diagram includes **all 121 section files** from `sections/`. Node labels are the exact filenames (without the `.liquid` extension).

```mermaid
flowchart TB
  subgraph G1["Global / Header / Footer — 8 sections"]
    SEC001["announcement-bar"]
    SEC011["faq-header"]
    SEC015["footer"]
    SEC059["foxify-footer"]
    SEC060["foxify-header"]
    SEC068["header"]
    SEC099["newsletter"]
    SEC101["popup"]
  end
  subgraph G2["Other / Utility — 17 sections"]
    SEC002["apps"]
    SEC005["collapsible-tabs"]
    SEC009["custom-row"]
    SEC073["infographic"]
    SEC075["main-404"]
    SEC076["main-account"]
    SEC077["main-activate_account"]
    SEC078["main-addresses"]
    SEC088["main-login"]
    SEC089["main-order"]
    SEC091["main-password"]
    SEC093["main-register"]
    SEC094["main-reset_password"]
    SEC106["quick-links"]
    SEC112["second-meta-section-custom"]
    SEC115["spacer"]
    SEC116["store-availability"]
  end
  subgraph G3["Editorial / Content / Campaign — 76 sections"]
    SEC003["background-video"]
    SEC007["contact-form"]
    SEC008["custom-liquid"]
    SEC010["editorial-column"]
    SEC012["featured-blog"]
    SEC016["foxify-1707113659YnWk3"]
    SEC017["foxify-17096112925iF0r"]
    SEC018["foxify-170986201903bu8"]
    SEC019["foxify-1711089221vK6Ws"]
    SEC020["foxify-1711428472L2wdg"]
    SEC021["foxify-1712289545znCoa"]
    SEC022["foxify-1713238407fEc8v"]
    SEC023["foxify-17134070483LauH"]
    SEC024["foxify-1713495244hzpDT"]
    SEC025["foxify-17141141850VjOk"]
    SEC026["foxify-1714706467FBrPj"]
    SEC027["foxify-1714720967naHvT"]
    SEC028["foxify-1714967006cqFgL"]
    SEC029["foxify-1715582115lxsYw"]
    SEC030["foxify-1717045922UYntJ"]
    SEC031["foxify-1717650158jlnDm"]
    SEC032["foxify-1721189783cxZVD"]
    SEC033["foxify-1721368821jfI5L"]
    SEC034["foxify-1721369026WT8NR"]
    SEC035["foxify-1721369118LSsQn"]
    SEC036["foxify-1721380064kTU5m"]
    SEC037["foxify-1721380459eLXgz"]
    SEC038["foxify-1721625979d56EC"]
    SEC039["foxify-1722482510WV1dG"]
    SEC040["foxify-1723525968EHW5b"]
    SEC041["foxify-1723528481rKp62"]
    SEC042["foxify-1723606216m9KMp"]
    SEC043["foxify-1723699073N67SX"]
    SEC044["foxify-17254167701I7v4"]
    SEC045["foxify-17255232831V4Ua"]
    SEC046["foxify-1727040525tfavj"]
    SEC047["foxify-1727065078bx5j8"]
    SEC048["foxify-1727542401cYyKE"]
    SEC049["foxify-1731656061sekjB"]
    SEC050["foxify-1732000518i4f8P"]
    SEC051["foxify-1732096642MOgwZ"]
    SEC052["foxify-1733278784r3kkJ"]
    SEC053["foxify-1733306160fqiC4"]
    SEC054["foxify-1733990125z9qWN"]
    SEC055["foxify-17343338267Yfx7"]
    SEC056["foxify-1734584087dnaJG"]
    SEC057["foxify-1737000875xpFGC"]
    SEC058["foxify-1749437913qB7oq"]
    SEC061["foxify-preview"]
    SEC065["foxify-quickview-gen2"]
    SEC066["foxify-storefront-data"]
    SEC067["gallery"]
    SEC069["hero-banner"]
    SEC070["image-banner"]
    SEC071["image-with-text-custom-meta"]
    SEC072["image-with-text-overlay"]
    SEC074["logo-carousel"]
    SEC079["main-article"]
    SEC080["main-blog"]
    SEC081["main-bloggle-article"]
    SEC082["main-bloggle-blog"]
    SEC085["main-contact"]
    SEC090["main-page"]
    SEC096["map"]
    SEC097["media-with-text"]
    SEC098["multi-column"]
    SEC100["numbered-columns"]
    SEC105["promotion"]
    SEC108["rich-text"]
    SEC109["scrolling-banner"]
    SEC110["scrolling-columns"]
    SEC114["slideshow"]
    SEC117["testimonials"]
    SEC118["text-banner"]
    SEC120["text-with-media"]
    SEC121["video"]
  end
  subgraph G4["Cart / Purchase — 3 sections"]
    SEC004["cart-drawer"]
    SEC083["main-cart"]
    SEC086["main-gift-card"]
  end
  subgraph G5["Collection / Search / Discovery — 6 sections"]
    SEC006["collection-list"]
    SEC013["featured-collection"]
    SEC084["main-collection"]
    SEC087["main-list-collections"]
    SEC095["main-search"]
    SEC111["search-suggestions"]
  end
  subgraph G6["Product experience — 11 sections"]
    SEC014["featured-product"]
    SEC062["foxify-product-card-section"]
    SEC063["foxify-product-quickview-gen2"]
    SEC064["foxify-product-quickview"]
    SEC092["main-product"]
    SEC102["product-list"]
    SEC103["product-mini-recommendations"]
    SEC104["product-template-product-list"]
    SEC107["related-products"]
    SEC113["size-guide-tabs"]
    SEC119["text-custom-section-product"]
  end
```

## 3. Section file catalogue

| # | Section file | Group |
|---:|---|---|
| 1 | `sections/announcement-bar.liquid` | Global / Header / Footer |
| 2 | `sections/apps.liquid` | Other / Utility |
| 3 | `sections/background-video.liquid` | Editorial / Content / Campaign |
| 4 | `sections/cart-drawer.liquid` | Cart / Purchase |
| 5 | `sections/collapsible-tabs.liquid` | Other / Utility |
| 6 | `sections/collection-list.liquid` | Collection / Search / Discovery |
| 7 | `sections/contact-form.liquid` | Editorial / Content / Campaign |
| 8 | `sections/custom-liquid.liquid` | Editorial / Content / Campaign |
| 9 | `sections/custom-row.liquid` | Other / Utility |
| 10 | `sections/editorial-column.liquid` | Editorial / Content / Campaign |
| 11 | `sections/faq-header.liquid` | Global / Header / Footer |
| 12 | `sections/featured-blog.liquid` | Editorial / Content / Campaign |
| 13 | `sections/featured-collection.liquid` | Collection / Search / Discovery |
| 14 | `sections/featured-product.liquid` | Product experience |
| 15 | `sections/footer.liquid` | Global / Header / Footer |
| 16 | `sections/foxify-1707113659YnWk3.liquid` | Editorial / Content / Campaign |
| 17 | `sections/foxify-17096112925iF0r.liquid` | Editorial / Content / Campaign |
| 18 | `sections/foxify-170986201903bu8.liquid` | Editorial / Content / Campaign |
| 19 | `sections/foxify-1711089221vK6Ws.liquid` | Editorial / Content / Campaign |
| 20 | `sections/foxify-1711428472L2wdg.liquid` | Editorial / Content / Campaign |
| 21 | `sections/foxify-1712289545znCoa.liquid` | Editorial / Content / Campaign |
| 22 | `sections/foxify-1713238407fEc8v.liquid` | Editorial / Content / Campaign |
| 23 | `sections/foxify-17134070483LauH.liquid` | Editorial / Content / Campaign |
| 24 | `sections/foxify-1713495244hzpDT.liquid` | Editorial / Content / Campaign |
| 25 | `sections/foxify-17141141850VjOk.liquid` | Editorial / Content / Campaign |
| 26 | `sections/foxify-1714706467FBrPj.liquid` | Editorial / Content / Campaign |
| 27 | `sections/foxify-1714720967naHvT.liquid` | Editorial / Content / Campaign |
| 28 | `sections/foxify-1714967006cqFgL.liquid` | Editorial / Content / Campaign |
| 29 | `sections/foxify-1715582115lxsYw.liquid` | Editorial / Content / Campaign |
| 30 | `sections/foxify-1717045922UYntJ.liquid` | Editorial / Content / Campaign |
| 31 | `sections/foxify-1717650158jlnDm.liquid` | Editorial / Content / Campaign |
| 32 | `sections/foxify-1721189783cxZVD.liquid` | Editorial / Content / Campaign |
| 33 | `sections/foxify-1721368821jfI5L.liquid` | Editorial / Content / Campaign |
| 34 | `sections/foxify-1721369026WT8NR.liquid` | Editorial / Content / Campaign |
| 35 | `sections/foxify-1721369118LSsQn.liquid` | Editorial / Content / Campaign |
| 36 | `sections/foxify-1721380064kTU5m.liquid` | Editorial / Content / Campaign |
| 37 | `sections/foxify-1721380459eLXgz.liquid` | Editorial / Content / Campaign |
| 38 | `sections/foxify-1721625979d56EC.liquid` | Editorial / Content / Campaign |
| 39 | `sections/foxify-1722482510WV1dG.liquid` | Editorial / Content / Campaign |
| 40 | `sections/foxify-1723525968EHW5b.liquid` | Editorial / Content / Campaign |
| 41 | `sections/foxify-1723528481rKp62.liquid` | Editorial / Content / Campaign |
| 42 | `sections/foxify-1723606216m9KMp.liquid` | Editorial / Content / Campaign |
| 43 | `sections/foxify-1723699073N67SX.liquid` | Editorial / Content / Campaign |
| 44 | `sections/foxify-17254167701I7v4.liquid` | Editorial / Content / Campaign |
| 45 | `sections/foxify-17255232831V4Ua.liquid` | Editorial / Content / Campaign |
| 46 | `sections/foxify-1727040525tfavj.liquid` | Editorial / Content / Campaign |
| 47 | `sections/foxify-1727065078bx5j8.liquid` | Editorial / Content / Campaign |
| 48 | `sections/foxify-1727542401cYyKE.liquid` | Editorial / Content / Campaign |
| 49 | `sections/foxify-1731656061sekjB.liquid` | Editorial / Content / Campaign |
| 50 | `sections/foxify-1732000518i4f8P.liquid` | Editorial / Content / Campaign |
| 51 | `sections/foxify-1732096642MOgwZ.liquid` | Editorial / Content / Campaign |
| 52 | `sections/foxify-1733278784r3kkJ.liquid` | Editorial / Content / Campaign |
| 53 | `sections/foxify-1733306160fqiC4.liquid` | Editorial / Content / Campaign |
| 54 | `sections/foxify-1733990125z9qWN.liquid` | Editorial / Content / Campaign |
| 55 | `sections/foxify-17343338267Yfx7.liquid` | Editorial / Content / Campaign |
| 56 | `sections/foxify-1734584087dnaJG.liquid` | Editorial / Content / Campaign |
| 57 | `sections/foxify-1737000875xpFGC.liquid` | Editorial / Content / Campaign |
| 58 | `sections/foxify-1749437913qB7oq.liquid` | Editorial / Content / Campaign |
| 59 | `sections/foxify-footer.liquid` | Global / Header / Footer |
| 60 | `sections/foxify-header.liquid` | Global / Header / Footer |
| 61 | `sections/foxify-preview.liquid` | Editorial / Content / Campaign |
| 62 | `sections/foxify-product-card-section.liquid` | Product experience |
| 63 | `sections/foxify-product-quickview-gen2.liquid` | Product experience |
| 64 | `sections/foxify-product-quickview.liquid` | Product experience |
| 65 | `sections/foxify-quickview-gen2.liquid` | Editorial / Content / Campaign |
| 66 | `sections/foxify-storefront-data.liquid` | Editorial / Content / Campaign |
| 67 | `sections/gallery.liquid` | Editorial / Content / Campaign |
| 68 | `sections/header.liquid` | Global / Header / Footer |
| 69 | `sections/hero-banner.liquid` | Editorial / Content / Campaign |
| 70 | `sections/image-banner.liquid` | Editorial / Content / Campaign |
| 71 | `sections/image-with-text-custom-meta.liquid` | Editorial / Content / Campaign |
| 72 | `sections/image-with-text-overlay.liquid` | Editorial / Content / Campaign |
| 73 | `sections/infographic.liquid` | Other / Utility |
| 74 | `sections/logo-carousel.liquid` | Editorial / Content / Campaign |
| 75 | `sections/main-404.liquid` | Other / Utility |
| 76 | `sections/main-account.liquid` | Other / Utility |
| 77 | `sections/main-activate_account.liquid` | Other / Utility |
| 78 | `sections/main-addresses.liquid` | Other / Utility |
| 79 | `sections/main-article.liquid` | Editorial / Content / Campaign |
| 80 | `sections/main-blog.liquid` | Editorial / Content / Campaign |
| 81 | `sections/main-bloggle-article.liquid` | Editorial / Content / Campaign |
| 82 | `sections/main-bloggle-blog.liquid` | Editorial / Content / Campaign |
| 83 | `sections/main-cart.liquid` | Cart / Purchase |
| 84 | `sections/main-collection.liquid` | Collection / Search / Discovery |
| 85 | `sections/main-contact.liquid` | Editorial / Content / Campaign |
| 86 | `sections/main-gift-card.liquid` | Cart / Purchase |
| 87 | `sections/main-list-collections.liquid` | Collection / Search / Discovery |
| 88 | `sections/main-login.liquid` | Other / Utility |
| 89 | `sections/main-order.liquid` | Other / Utility |
| 90 | `sections/main-page.liquid` | Editorial / Content / Campaign |
| 91 | `sections/main-password.liquid` | Other / Utility |
| 92 | `sections/main-product.liquid` | Product experience |
| 93 | `sections/main-register.liquid` | Other / Utility |
| 94 | `sections/main-reset_password.liquid` | Other / Utility |
| 95 | `sections/main-search.liquid` | Collection / Search / Discovery |
| 96 | `sections/map.liquid` | Editorial / Content / Campaign |
| 97 | `sections/media-with-text.liquid` | Editorial / Content / Campaign |
| 98 | `sections/multi-column.liquid` | Editorial / Content / Campaign |
| 99 | `sections/newsletter.liquid` | Global / Header / Footer |
| 100 | `sections/numbered-columns.liquid` | Editorial / Content / Campaign |
| 101 | `sections/popup.liquid` | Global / Header / Footer |
| 102 | `sections/product-list.liquid` | Product experience |
| 103 | `sections/product-mini-recommendations.liquid` | Product experience |
| 104 | `sections/product-template-product-list.liquid` | Product experience |
| 105 | `sections/promotion.liquid` | Editorial / Content / Campaign |
| 106 | `sections/quick-links.liquid` | Other / Utility |
| 107 | `sections/related-products.liquid` | Product experience |
| 108 | `sections/rich-text.liquid` | Editorial / Content / Campaign |
| 109 | `sections/scrolling-banner.liquid` | Editorial / Content / Campaign |
| 110 | `sections/scrolling-columns.liquid` | Editorial / Content / Campaign |
| 111 | `sections/search-suggestions.liquid` | Collection / Search / Discovery |
| 112 | `sections/second-meta-section-custom.liquid` | Other / Utility |
| 113 | `sections/size-guide-tabs.liquid` | Product experience |
| 114 | `sections/slideshow.liquid` | Editorial / Content / Campaign |
| 115 | `sections/spacer.liquid` | Other / Utility |
| 116 | `sections/store-availability.liquid` | Other / Utility |
| 117 | `sections/testimonials.liquid` | Editorial / Content / Campaign |
| 118 | `sections/text-banner.liquid` | Editorial / Content / Campaign |
| 119 | `sections/text-custom-section-product.liquid` | Product experience |
| 120 | `sections/text-with-media.liquid` | Editorial / Content / Campaign |
| 121 | `sections/video.liquid` | Editorial / Content / Campaign |

## 4. Template-to-section composition diagrams

Each template below is mapped to the section types explicitly referenced by its JSON `sections` object or Liquid template source. Shopify may also render shared header/footer groups through the layout.

### `404.json`

```mermaid
flowchart TD
  T["404"]
  T --> N1["main-404"]
```


### `article.bloggle-custom.json`

```mermaid
flowchart TD
  T["article.bloggle-custom"]
  T --> N1["main-bloggle-article"]
```


### `article.json`

```mermaid
flowchart TD
  T["article"]
  T --> N1["main-article"]
```


### `blog.bloggle.json`

```mermaid
flowchart TD
  T["blog.bloggle"]
  T --> N1["main-bloggle-blog"]
```


### `blog.json`

```mermaid
flowchart TD
  T["blog"]
  T --> N1["main-blog"]
```


### `cart.json`

```mermaid
flowchart TD
  T["cart"]
  T --> N1["main-cart"]
```


### `collection.birthday.json`

```mermaid
flowchart TD
  T["collection.birthday"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
```


### `collection.black-friday-collection.json`

```mermaid
flowchart TD
  T["collection.black-friday-collection"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["foxify-1731656061sekjB"]
  N2 --> N3["main-collection"]
```


### `collection.cord-bracelets.json`

```mermaid
flowchart TD
  T["collection.cord-bracelets"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
```


### `collection.foxify-preview.json`

```mermaid
flowchart TD
  T["collection.foxify-preview"]
  T --> N1["main-collection"]
```


### `collection.goddess-collection.json`

```mermaid
flowchart TD
  T["collection.goddess-collection"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
```


### `collection.heart-jewelry.json`

```mermaid
flowchart TD
  T["collection.heart-jewelry"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
```


### `collection.lab-grown-diamond-jewelry.json`

```mermaid
flowchart TD
  T["collection.lab-grown-diamond-jewelry"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
  N3 --> N4["custom-liquid"]
```


### `collection.mothers-day.json`

```mermaid
flowchart TD
  T["collection.mothers-day"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
```


### `collection.no-products.json`

```mermaid
flowchart TD
  T["collection.no-products"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collection-list"]
  N3 --> N4["collapsible-tabs"]
```


### `collection.outlab.json`

```mermaid
flowchart TD
  T["collection.outlab"]
  T --> N1["main-collection"]
```


### `collection.pink-jewelry.json`

```mermaid
flowchart TD
  T["collection.pink-jewelry"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
```


### `collection.solitaire-rings.json`

```mermaid
flowchart TD
  T["collection.solitaire-rings"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
  N3 --> N4["custom-liquid"]
```


### `collection.statement-jewelry.json`

```mermaid
flowchart TD
  T["collection.statement-jewelry"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
```


### `collection.zodiac-collection.json`

```mermaid
flowchart TD
  T["collection.zodiac-collection"]
  T --> N1["foxify-17254167701I7v4"]
  N1 --> N2["main-collection"]
  N2 --> N3["collapsible-tabs"]
```


### `gift_card.liquid`

```mermaid
flowchart TD
  T["gift_card"]
  T --> N1["main-gift-card"]
```


### `index.foxify-backup.json`

```mermaid
flowchart TD
  T["index.foxify-backup"]
  T --> N1["hero-banner"]
  N1 --> N2["spacer"]
  N2 --> N3["slideshow"]
  N3 --> N4["scrolling-banner"]
  N4 --> N5["rich-text"]
  N5 --> N6["featured-collection"]
  N6 --> N7["collection-list"]
  N7 --> N8["text-with-media"]
  N8 --> N9["featured-collection"]
  N9 --> N10["quick-links"]
  N10 --> N11["spacer"]
  N11 --> N12["logo-carousel"]
  N12 --> N13["custom-row"]
  N13 --> N14["media-with-text"]
  N14 --> N15["media-with-text"]
```


### `index.foxify-preview.json`

```mermaid
flowchart TD
  T["index.foxify-preview"]
  T --> N1["foxify-preview"]
```


### `index.json`

```mermaid
flowchart TD
  T["index"]
  T --> N1["hero-banner"]
  N1 --> N2["spacer"]
  N2 --> N3["quick-links"]
  N3 --> N4["spacer"]
  N4 --> N5["slideshow"]
  N5 --> N6["scrolling-banner"]
  N6 --> N7["rich-text"]
  N7 --> N8["featured-collection"]
  N8 --> N9["collection-list"]
  N9 --> N10["text-with-media"]
  N10 --> N11["featured-collection"]
  N11 --> N12["spacer"]
  N12 --> N13["logo-carousel"]
  N13 --> N14["custom-row"]
  N14 --> N15["media-with-text"]
  N15 --> N16["media-with-text"]
```


### `list-collections.json`

```mermaid
flowchart TD
  T["list-collections"]
  T --> N1["main-list-collections"]
```


### `page.2024-holiday-gift-guide.json`

```mermaid
flowchart TD
  T["page.2024-holiday-gift-guide"]
  T --> N1["main-page"]
  N1 --> N2["foxify-1733306160fqiC4"]
  N2 --> N3["image-with-text-overlay"]
  N3 --> N4["rich-text"]
  N4 --> N5["custom-row"]
  N5 --> N6["product-list"]
  N6 --> N7["rich-text"]
  N7 --> N8["custom-row"]
  N8 --> N9["product-list"]
  N9 --> N10["rich-text"]
  N10 --> N11["custom-row"]
  N11 --> N12["product-list"]
  N12 --> N13["rich-text"]
  N13 --> N14["custom-row"]
  N14 --> N15["product-list"]
  N15 --> N16["rich-text"]
  N16 --> N17["collection-list"]
  N17 --> N18["rich-text"]
  N18 --> N19["collection-list"]
  N19 --> N20["rich-text"]
```


### `page.2025-goddess.json`

```mermaid
flowchart TD
  T["page.2025-goddess"]
  T --> N1["main-page"]
  N1 --> N2["foxify-1733306160fqiC4"]
  N2 --> N3["foxify-1732096642MOgwZ"]
```


### `page.about.json`

```mermaid
flowchart TD
  T["page.about"]
  T --> N1["main-page"]
  N1 --> N2["editorial-column"]
  N2 --> N3["image-banner"]
  N3 --> N4["numbered-columns"]
  N4 --> N5["text-banner"]
  N5 --> N6["quick-links"]
  N6 --> N7["scrolling-columns"]
  N7 --> N8["spacer"]
  N8 --> N9["custom-row"]
  N9 --> N10["spacer"]
```


### `page.contact-corporate.json`

```mermaid
flowchart TD
  T["page.contact-corporate"]
  T --> N1["background-video"]
  N1 --> N2["custom-liquid"]
  N2 --> N3["custom-liquid"]
  N3 --> N4["main-contact"]
  N4 --> N5["rich-text"]
```


### `page.contact.json`

```mermaid
flowchart TD
  T["page.contact"]
  T --> N1["background-video"]
  N1 --> N2["custom-liquid"]
  N2 --> N3["custom-liquid"]
  N3 --> N4["main-contact"]
```


### `page.custom-size-guide.json`

```mermaid
flowchart TD
  T["page.custom-size-guide"]
  T --> N1["size-guide-tabs"]
  N1 --> N2["main-page"]
  N2 --> N3["rich-text"]
  N3 --> N4["rich-text"]
  N4 --> N5["multi-column"]
  N5 --> N6["rich-text"]
  N6 --> N7["multi-column"]
  N7 --> N8["rich-text"]
  N8 --> N9["rich-text"]
  N9 --> N10["multi-column"]
  N10 --> N11["multi-column"]
  N11 --> N12["rich-text"]
  N12 --> N13["multi-column"]
  N13 --> N14["rich-text"]
  N14 --> N15["multi-column"]
```


### `page.design-lab-clp.json`

```mermaid
flowchart TD
  T["page.design-lab-clp"]
  T --> N1["main-page"]
  N1 --> N2["media-with-text"]
  N2 --> N3["rich-text"]
  N3 --> N4["featured-collection"]
  N4 --> N5["rich-text"]
  N5 --> N6["featured-collection"]
  N6 --> N7["rich-text"]
  N7 --> N8["featured-collection"]
  N8 --> N9["rich-text"]
  N9 --> N10["featured-collection"]
  N10 --> N11["rich-text"]
  N11 --> N12["featured-collection"]
  N12 --> N13["rich-text"]
  N13 --> N14["featured-collection"]
  N14 --> N15["rich-text"]
  N15 --> N16["featured-collection"]
  N16 --> N17["rich-text"]
  N17 --> N18["featured-collection"]
  N18 --> N19["rich-text"]
  N19 --> N20["featured-collection"]
  N20 --> N21["rich-text"]
  N21 --> N22["featured-collection"]
  N22 --> N23["rich-text"]
  N23 --> N24["featured-collection"]
  N24 --> N25["rich-text"]
```


### `page.earring-won-t-close.json`

```mermaid
flowchart TD
  T["page.earring-won-t-close"]
  T --> N1["main-page"]
```


### `page.faq.json`

```mermaid
flowchart TD
  T["page.faq"]
  T --> N1["image-with-text-overlay"]
  N1 --> N2["faq-header"]
  N2 --> N3["collapsible-tabs"]
  N3 --> N4["collapsible-tabs"]
  N4 --> N5["collapsible-tabs"]
  N5 --> N6["collapsible-tabs"]
  N6 --> N7["collapsible-tabs"]
  N7 --> N8["collapsible-tabs"]
  N8 --> N9["collapsible-tabs"]
  N9 --> N10["collapsible-tabs"]
  N10 --> N11["collapsible-tabs"]
  N11 --> N12["collapsible-tabs"]
  N12 --> N13["collapsible-tabs"]
  N13 --> N14["collapsible-tabs"]
  N14 --> N15["collapsible-tabs"]
```


### `page.flatback-earrings.json`

```mermaid
flowchart TD
  T["page.flatback-earrings"]
  T --> N1["main-page"]
  N1 --> N2["media-with-text"]
  N2 --> N3["rich-text"]
  N3 --> N4["rich-text"]
  N4 --> N5["multi-column"]
  N5 --> N6["rich-text"]
  N6 --> N7["multi-column"]
  N7 --> N8["foxify-1723606216m9KMp"]
  N8 --> N9["featured-collection"]
```


### `page.foxify-17343338267Yfx7.json`

```mermaid
flowchart TD
  T["page.foxify-17343338267Yfx7"]
  T --> N1["foxify-17343338267Yfx7"]
```


### `page.foxify-be-our-rock.json`

```mermaid
flowchart TD
  T["page.foxify-be-our-rock"]
  T --> N1["foxify-1714720967naHvT"]
```


### `page.foxify-instagram-influencer-unique-promotion-code.json`

```mermaid
flowchart TD
  T["page.foxify-instagram-influencer-unique-promotion-code"]
  T --> N1["main-page"]
```


### `page.foxify-jewelry-care.json`

```mermaid
flowchart TD
  T["page.foxify-jewelry-care"]
  T --> N1["foxify-1714967006cqFgL"]
```


### `page.foxify-lightbox-markets.json`

```mermaid
flowchart TD
  T["page.foxify-lightbox-markets"]
  T --> N1["foxify-17096112925iF0r"]
```


### `page.foxify-member-perks.json`

```mermaid
flowchart TD
  T["page.foxify-member-perks"]
  T --> N1["foxify-1707113659YnWk3"]
```


### `page.foxify-mothers-day-jewelry-gift-guide-global.json`

```mermaid
flowchart TD
  T["page.foxify-mothers-day-jewelry-gift-guide-global"]
  T --> N1["foxify-17134070483LauH"]
```


### `page.foxify-mothers-day-jewelry-gift-guide.json`

```mermaid
flowchart TD
  T["page.foxify-mothers-day-jewelry-gift-guide"]
  T --> N1["foxify-header"]
  N1 --> N2["foxify-1713238407fEc8v"]
  N2 --> N3["foxify-footer"]
```


### `page.foxify-promotion-tandc.json`

```mermaid
flowchart TD
  T["page.foxify-promotion-tandc"]
  T --> N1["foxify-1721189783cxZVD"]
```


### `page.foxify-region-selector-1.json`

```mermaid
flowchart TD
  T["page.foxify-region-selector-1"]
  T --> N1["foxify-1727542401cYyKE"]
```


### `page.foxify-size-guide.json`

```mermaid
flowchart TD
  T["page.foxify-size-guide"]
  T --> N1["foxify-17141141850VjOk"]
```


### `page.foxify-tfr-brand-guideline-design.json`

```mermaid
flowchart TD
  T["page.foxify-tfr-brand-guideline-design"]
  T --> N1["foxify-1721369026WT8NR"]
```


### `page.foxify-tfr-brand-guideline-do-not-1.json`

```mermaid
flowchart TD
  T["page.foxify-tfr-brand-guideline-do-not-1"]
  T --> N1["foxify-1721380064kTU5m"]
```


### `page.foxify-tfr-brand-guideline-get-started.json`

```mermaid
flowchart TD
  T["page.foxify-tfr-brand-guideline-get-started"]
  T --> N1["foxify-1721368821jfI5L"]
```


### `page.foxify-tfr-brand-guideline-resources.json`

```mermaid
flowchart TD
  T["page.foxify-tfr-brand-guideline-resources"]
  T --> N1["foxify-1721380459eLXgz"]
```


### `page.foxify-the-future-rocks-affiliates-program-1.json`

```mermaid
flowchart TD
  T["page.foxify-the-future-rocks-affiliates-program-1"]
  T --> N1["foxify-1714706467FBrPj"]
```


### `page.foxify-the-future-rocks-k11-musea.json`

```mermaid
flowchart TD
  T["page.foxify-the-future-rocks-k11-musea"]
  T --> N1["foxify-1711089221vK6Ws"]
```


### `page.foxify-the-lab-grown-store-permanent-jewelry.json`

```mermaid
flowchart TD
  T["page.foxify-the-lab-grown-store-permanent-jewelry"]
  T --> N1["foxify-1712289545znCoa"]
```


### `page.foxify-the-ring-ii.json`

```mermaid
flowchart TD
  T["page.foxify-the-ring-ii"]
  T --> N1["foxify-170986201903bu8"]
```


### `page.jewelry-care-custom.json`

```mermaid
flowchart TD
  T["page.jewelry-care-custom"]
  T --> N1["main-page"]
```


### `page.jewelry-care.json`

```mermaid
flowchart TD
  T["page.jewelry-care"]
  T --> N1["main-page"]
  N1 --> N2["scrolling-columns"]
  N2 --> N3["infographic"]
  N3 --> N4["text-banner"]
```


### `page.json`

```mermaid
flowchart TD
  T["page"]
  T --> N1["main-page"]
  N1 --> N2["rich-text"]
  N2 --> N3["rich-text"]
  N3 --> N4["multi-column"]
  N4 --> N5["rich-text"]
  N5 --> N6["multi-column"]
  N6 --> N7["rich-text"]
  N7 --> N8["rich-text"]
  N8 --> N9["multi-column"]
  N9 --> N10["multi-column"]
  N10 --> N11["rich-text"]
  N11 --> N12["multi-column"]
  N12 --> N13["rich-text"]
  N13 --> N14["multi-column"]
```


### `page.news.json`

```mermaid
flowchart TD
  T["page.news"]
  T --> N1["main-page"]
```


### `page.promotions-t-c.json`

```mermaid
flowchart TD
  T["page.promotions-t-c"]
  T --> N1["image-with-text-overlay"]
  N1 --> N2["collapsible-tabs"]
  N2 --> N3["rich-text"]
```


### `page.sitemap.json`

```mermaid
flowchart TD
  T["page.sitemap"]
  T --> N1["main-page"]
  N1 --> N2["apps"]
```


### `password.json`

```mermaid
flowchart TD
  T["password"]
  T --> N1["main-password"]
```


### `product.final-sale.json`

```mermaid
flowchart TD
  T["product.final-sale"]
  T --> N1["main-product"]
  N1 --> N2["related-products"]
```


### `product.flatback.json`

```mermaid
flowchart TD
  T["product.flatback"]
  T --> N1["main-product"]
  N1 --> N2["related-products"]
  N2 --> N3["rich-text"]
  N3 --> N4["rich-text"]
  N4 --> N5["multi-column"]
  N5 --> N6["rich-text"]
  N6 --> N7["multi-column"]
  N7 --> N8["featured-collection"]
  N8 --> N9["featured-collection"]
```


### `product.gwp.json`

```mermaid
flowchart TD
  T["product.gwp"]
  T --> N1["main-product"]
  N1 --> N2["related-products"]
```


### `product.json`

```mermaid
flowchart TD
  T["product"]
  T --> N1["main-product"]
  N1 --> N2["related-products"]
```


### `product.nova-preorder.json`

```mermaid
flowchart TD
  T["product.nova-preorder"]
  T --> N1["main-product"]
  N1 --> N2["related-products"]
```


### `product.pet-bowl.json`

```mermaid
flowchart TD
  T["product.pet-bowl"]
  T --> N1["main-product"]
  N1 --> N2["related-products"]
```


### `search.json`

```mermaid
flowchart TD
  T["search"]
  T --> N1["main-search"]
```

## 5. How to read these diagrams

- **Section map:** inventory of every section file in the uploaded export, grouped by filename-based functional area.
- **Template diagrams:** explicit section type references and their configured order where the JSON template provides an `order` array.
- **Not inferred:** snippets called conditionally inside Liquid, app blocks rendered by Shopify apps, and sections injected by runtime settings are not represented as template-level edges unless directly declared in the template.
- **Validation:** this is a static export analysis. Confirm actual page composition in Shopify Theme Editor and on an unpublished development theme before release.
