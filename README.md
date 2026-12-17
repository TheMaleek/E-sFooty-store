# e’sFooty v2 — Full-stack store foundation

This upgrade changes the Render deployment from a Static Site to a Node.js Web Service and adds PostgreSQL-backed orders, private single-admin login, product inventory controls, stock availability toggles, order management, Hubtel hosted checkout endpoints, and draft policy pages.

## Important status
- Hubtel is **not live** until e’sFooty completes merchant onboarding and the three Hubtel environment variables are configured.
- The existing storefront remains the visual storefront. Its current checkout still opens WhatsApp; the new order/payment API is a backend foundation and the customer checkout UI must be connected to it before taking online orders.
- The database starts empty. Add products through `/admin` after deployment; seed/catalog migration and front-end API wiring are the next implementation stage.
- The Hubtel callback endpoint uses the documented callback fields and should be hardened with Hubtel's current callback source-IP allowlisting and transaction-status reconciliation before production. Do not treat a browser return as proof of payment.
- Terms/privacy pages are starter drafts, not legal advice; verify the final policy with actual operations and Ghanaian requirements.

## Local setup
1. Create a PostgreSQL database.
2. `npm install`
3. Copy `.env.example` to `.env`; set DATABASE_URL, a long random SESSION_SECRET, ADMIN_EMAIL and a strong ADMIN_PASSWORD.
4. `npm start`
5. Store: `/`; Admin: `/admin`; Health: `/api/health`.

## Render deployment
1. Create a Render PostgreSQL database and copy its Internal Database URL.
2. Create a **Web Service** connected to the GitHub repository (not a Static Site).
3. Root Directory: blank; Build Command: `npm install`; Start Command: `npm start`.
4. Add env vars: `DATABASE_URL`, `SESSION_SECRET`, `ADMIN_EMAIL=the.maleekz@gmail.com`, `ADMIN_PASSWORD` (strong unique password), `STORE_URL=https://YOUR-SERVICE.onrender.com`.
5. Deploy. Set Hubtel variables only after merchant onboarding: `HUBTEL_API_ID`, `HUBTEL_API_KEY`, `HUBTEL_MERCHANT_ACCOUNT`.
6. Do not commit `.env` or payment credentials to GitHub.

## Hubtel
Official docs: https://developers.hubtel.com/docs/api-documentation/payment-apis/online-checkout
The server creates a hosted checkout using `POST https://payproxyapi.hubtel.com/items/initiate`. Payment is only confirmed by a verified callback/status check, never by the return URL alone. Hubtel requires a merchant account and credentials before live payments.
