# ZIVELLE FOODS — GitHub Pages + Supabase E-commerce

## What is included
- `index.html`: customer storefront, product cards, cart, checkout and order tracking UI
- `admin.html`: admin sign-in, order list, status updates and click-to-call
- `app.js`, `style.css`, `config.js`
- `supabase-schema.sql`: database tables and starter policies

## Important architecture note
GitHub Pages only hosts static files. It cannot run a private server, PHP, MySQL or a protected backend by itself. This project uses:
- GitHub Pages for the public website
- Supabase for hosted database and authentication
- `tel:` links for click-to-call (opens the phone dialer)

True browser-based IP/VoIP calls require a separate SIP/VoIP provider and secure server-side token service. Do not put VoIP secrets in GitHub Pages.

## Setup
1. Create a Supabase project at https://supabase.com/.
2. In Supabase, open Project Settings → API. Copy the Project URL and `anon` / publishable public key.
3. Edit `config.js`. Replace `YOUR_PROJECT_ID` and `YOUR_SUPABASE_ANON_PUBLIC_KEY`.
   - Never use the `service_role` key in this website.
4. Open Supabase SQL Editor. Review `supabase-schema.sql`, replace `admin@example.com` with your admin email, and run the SQL.
5. Create the admin login in Supabase Authentication → Users → Add user. Use the same email as in the SQL policy.
6. Deploy the order-tracking Edge Function. Install the Supabase CLI, run `supabase login`, link your project, then deploy `supabase functions deploy track-order --no-verify-jwt`. The function uses the project's server-side `SUPABASE_SERVICE_ROLE_KEY` environment secret; never place that key in `config.js` or GitHub.
7. Publish the website files to the root of a GitHub repository and enable Settings → Pages → Deploy from branch → `main` → `/ (root)`.
8. Open your GitHub Pages site. Admin panel: `/admin.html`.

## Security and production checklist
- The SQL intentionally has no public SELECT policy for customer orders or order items.
- Public order tracking calls the `track-order` Edge Function, which returns only the order number and status after matching the order number and phone.
- Add rate limiting / CAPTCHA to public checkout and order tracking before significant traffic.
- Add server-side price validation so customers cannot tamper with product prices in browser requests. The current starter inserts browser-submitted totals and is a prototype, not payment-grade order validation.
- Review Bangladesh privacy, consumer, tax and payment requirements.

## Product details and images
The sample product list and prices in `app.js` are demo content. Replace names, prices and descriptions with your real catalogue. Put product image files in `assets/` and set each product's `image` field to e.g. `assets/ajwa.jpg`. Do not publish sample prices as real prices without checking them.

## Click-to-call
The admin list has a `Call customer` link. On a phone it opens the dialer; on a computer it opens the configured calling app if available. It is not a VoIP/IP calling system.

## Current limitations
This starter does not include online card/mobile-wallet payment gateway, courier API integration, inventory decrement, product editor, customer accounts, coupon engine, automated SMS, or VoIP. Those require additional backend integration.
