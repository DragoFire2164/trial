# Trail & Terrain — product display repair

This targeted patch contains the current product data you uploaded and the matching catalog/homepage renderers.

## What I verified
- The uploaded `products.json` parses and contains 2 products.
- Both records are active.
- The departments (`range` and `camp`) are recognized by this renderer.
- Both records have valid HTTPS retailer links in both the main product URL and the offers list.
- Both records pass the catalog normalizer.
- A local browser test rendered 2 product cards from this exact file.

## What I adjusted
- Kept the supplied product names, descriptions, categories, departments, links, availability and images.
- Added image alt text based on each product title when it was blank.
- Filled the second product's blank seller label from its Amazon retailer offer.
- Set `affiliate: true` for the supplied Amazon offers because the URLs contain the Amazon Associates `tag=dragofire2164-20`.
- Did not invent prices; both prices remain blank and should display as `Price not listed`.
- Added version query strings to the storefront renderer references so browsers fetch the updated scripts rather than a stale cached copy.

## Install only these five files
Upload `products.json`, `catalog.js`, `home-products.js`, `shop.html`, and `index.html` to the repository root, replacing those five files. Do not replace `support-config.js`; keep the live file containing your customer-support email. Do not delete the existing `assets/`, CSS, or other support files.

After the commit, open the shop page and press Ctrl+Shift+R. The product count should read `2 products`.
