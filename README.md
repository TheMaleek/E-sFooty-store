# e’sFooty — Football Jersey Store

A responsive, static e-commerce storefront built with HTML, CSS and vanilla JavaScript. It is suitable for GitHub and Render Static Site deployment.

## Included
- Responsive storefront and product catalog
- 20 club jersey listings and 10 national-team listings
- GH₵250–GH₵300 price range
- Search, club/country filters and sorting
- Shopping bag with quantity controls and localStorage persistence
- WhatsApp checkout message generation

## Before going live
1. WhatsApp checkout is configured for 020 769 7333 (international format: `233207697333`).
2. Replace the CSS jersey illustrations with your own supplier/product photos when available. The current visuals are stylised shirt illustrations, not verified photographs of official club kits. Make sure you have permission to use any product images, club crests and brand marks.
3. Check product names, prices, sizes, availability, delivery fees and return policy before accepting orders.

## Run locally
Open `index.html` in a browser, or use a local static server.

## Deploy on Render
1. Push this folder to a GitHub repository.
2. In Render, choose **New + → Static Site** and connect the repository.
3. Build command: leave blank.
4. Publish directory: `.`
5. Click **Create Static Site**.

No backend or environment variables are required for this first version. Cart data is stored in each visitor's browser. Orders are sent to WhatsApp; this version does not collect online payments or store customer orders centrally.
