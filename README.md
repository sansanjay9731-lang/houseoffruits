# House of Fruits

India's house of **imported & premium fruit** — air-flown weekly, cold-chain protected, delivered fresh across India.

A fast, buildless static site: open `index.html` in any browser or deploy the folder to Vercel / Netlify / GitHub Pages.

## Catalog

27 fruits across three categories:

- **Imported Exotics** — Mangosteen, Durian, Rambutan, Dragon Fruit, Longan, Lychee, Gold Kiwi, Hass Avocado, Passion Fruit, Persimmon, Rockmelon, Thai Guava
- **Berries & Stone Fruit** — Blueberry, Blackberry, Raspberry, Strawberry, Cherry, Plum, Peach, Fig
- **Premium Indian** — Alphonso, Kesar, Shahi Litchi, Himachal Apple, Nagpur Orange, Coorg Avocado, Sikkim Mandarin

## Structure

```
index.html            Homepage (hero, collection w/ category tabs, origins, box, story, footer)
catalog.js            Single source of truth for all 27 products (works in browser + Node)
store.js              Shared localStorage cart — persists across pages, drives the cart drawer
product.css           Styles for the product pages
generate-products.js  Generator: stamps product/<id>.html for every fruit from catalog.js
product/              27 generated product pages (clean URLs, SEO meta + Product JSON-LD)
images/               Product & origin imagery
```

## Ordering

Cart checkout opens a pre-filled **WhatsApp order** (number set in `catalog.js`).

## Regenerate product pages

After editing the catalog, rebuild every product page:

```bash
node generate-products.js
```

## Local preview

```bash
python -m http.server 8080
# then open http://localhost:8080
```
