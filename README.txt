AIMEI STORE — STATIC WEBSITE PACKAGE

Files:
- index.html: storefront prototype (pink theme), product catalog, cart/order form,
  owner dashboard demo, manual-payment settings, and Telegram Mini App SDK bootstrap.

Deploy:
1. Sign in to your hosting provider (for example Vercel).
2. Create a new project and upload/import this folder as a static site.
3. Set the output directory to the project root; no build command is required.
4. After deployment, copy the HTTPS deployment URL.
5. In BotFather, use /myapps or /editapp for @aimeistoree_bot and set the Web App URL.

IMPORTANT LIMITATIONS:
- This package is a front-end prototype. It stores products, cart, settings, and orders
  in the visitor's browser localStorage. Data is not shared between customers/devices.
- The demo owner password in the prototype is "aimei-owner". Do not use this as a
  real public admin login.
- Before accepting real orders/payments, connect a secure backend/database and
  implement server-side owner authentication and order storage.
- No payment is processed automatically; payment is manual and must be confirmed by admin.
