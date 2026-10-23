# Selldone Core

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/core/main/_docs/images/banner-core.jpg" alt="Selldone Core — shared models, types, enums and helpers for every Selldone app, SDK and component" width="100%">
</p>

Welcome to the wiki of **Selldone® Core** (`@selldone/core-js`), the foundation TypeScript library of **Selldone Business OS**. It contains the typed models (shops, products, orders, customers, vendors…), enums and catalogs (currencies, languages, product types, route names…), helpers (prices, dates, URLs, local storage…) and the API base classes that every Selldone SDK, component and app shares. If you build a storefront, a dashboard or your own Selldone API client, this is the package that gives you correct types and ready-made utilities.

## Start here

- New to Selldone Core? Read [Getting Started](Getting-Started).
- Looking for a type such as `Product` or `Basket`? See [Models and Types](Models-and-Types).
- Need a currency, a language or a route name? See [Enums](Enums).
- Want to format a price or a date? See [Helpers and Utilities](Helpers-and-Utilities).
- Building an API client or wondering what `SetupService`, `CDN` or `GAPI` do? See [Server and APIs](Server-and-APIs).

## Quick look

```javascript
import { SelldoneCore, CurrencyHelper } from "@selldone/core-js";
import { Currency } from "@selldone/core-js/enums/payment/Currency";

SelldoneCore.Setup(); // reads meta tags, prepares window.CDN, window.GAPI, window.$selldone…

Currency.EUR.unicode;                                   // "€"
CurrencyHelper.ConvertToString(100.5, "EUR", "de-DE");  // "100,50 €"

window.$selldone.gapi.fetchCountries().then((countries) => console.log(countries.length));
```

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Install, required meta tags, `SelldoneCore.Setup()`, import paths. |
| [Models and Types](Models-and-Types) | How models are organized, class/namespace pattern, the most-used models, shared types. |
| [Enums](Enums) | Currencies, languages, product and order types, statuses, route names and other catalogs. |
| [Helpers and Utilities](Helpers-and-Utilities) | `helper/`, `utils/`, `prototypes/` and `TimeSeries`, with examples. |
| [Server and APIs](Server-and-APIs) | `SetupService`, `CDN`, `URLS`, `GAPI`, `APIAbstract` (cache, cancellation) and `Gapi`. |
| [FAQ](FAQ) | Common questions and troubleshooting. |

## What's inside

| Folder | Contents |
|---|---|
| `models/` | About 100 typed models: shop, product, variant, category, basket, bill, customer, user, vendor, coupon, offer, cashback, lottery, gift card, article, community… |
| `enums/` | 153 currencies, 99 languages, product and order types, transaction statuses, permissions, business models, route names… |
| `helper/` | `PriceHelper`, `CurrencyHelper`, `DateConverter`, `NumberHelper`, `ShopURLs`, `StorefrontLocalStorages`, `LRUCache`, CSV formats, SEO, maps, colors… |
| `server/` | `SetupService`, `APIAbstract`, `CDN`, `URLS`, `GAPI`. |
| `gapi/` | `Gapi` client available as `window.$selldone.gapi`. |
| `utils/` | Cookie, `console.style`, `Slugify`, `debounceSearch`, file, scroll, theme and image helpers, service worker. |
| `prototypes/` | Array, String, Number and Element extensions. |
| `timeserie/` | `TimeSeries` for analytics dashboards. |
| `types/` | Shared type definitions. |

## Where it fits

Selldone Core is the base layer of the Selldone front-end stack. The [Storefront SDK](https://github.com/selldone/storefront-sdk/wiki), [Backoffice SDK](https://github.com/selldone/backoffice-sdk/wiki), [Vendor SDK](https://github.com/selldone/vendor-sdk) and [Community SDK](https://github.com/selldone/community-sdk) extend its `APIAbstract` class and return its models. [Components](https://github.com/selldone/components/wiki), the [Page Builder](https://github.com/selldone/pagebuilder) and the [Storefront](https://github.com/selldone/storefront/wiki) render those models with its helpers.

<p align="center">
  <a href="https://github.com/selldone#ecosystem"><img src="https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg" alt="Selldone open-source ecosystem" width="100%"></a>
</p>

## Related projects

- [storefront-sdk](https://github.com/selldone/storefront-sdk) — Customer-facing API client (`window.$storefront`) ([wiki](https://github.com/selldone/storefront-sdk/wiki)).
- [backoffice-sdk](https://github.com/selldone/backoffice-sdk) — Admin API client (`window.$backoffice`) ([wiki](https://github.com/selldone/backoffice-sdk/wiki)).
- [vendor-sdk](https://github.com/selldone/vendor-sdk) — Marketplace vendor panel API client.
- [community-sdk](https://github.com/selldone/community-sdk) — Community API client.
- [components](https://github.com/selldone/components) — Vue 3 commerce components ([wiki](https://github.com/selldone/components/wiki)).
- [storefront](https://github.com/selldone/storefront) — Production Vue 3 storefront ([wiki](https://github.com/selldone/storefront/wiki)).
- [translate](https://github.com/selldone/translate) — Translations for the i18n keys used by Core enums.

## Next steps

- [Getting Started](Getting-Started)
- [Models and Types](Models-and-Types)
- [Repository on GitHub](https://github.com/selldone/core)
