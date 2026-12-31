# SleekCase_KH Telegram Mini App — starter MVP

This is a static storefront launcher for your existing Take App store.

## What this version does
- Shows all 8 product categories currently visible in your Take App storefront.
- Links each category to its live Take App category page.
- Sends customers to your Take App store for product details, availability, cart and checkout.
- Includes Telegram Mini App SDK support for expanding the app and opening Take App links.

## What it does NOT do yet
- It does not synchronize products or orders through an API.
- It does not create orders directly inside Telegram.
- It does not process or verify ABA payments.
- It does not contain a Telegram bot token or customer database.

This is intentional: your Essential plan does not include Take App API/webhooks. This MVP avoids copying product prices or stock into a second system, reducing stale information and duplicate orders.

## Deploy for free
1. Create a GitHub repository and upload `index.html` to its root.
2. In Cloudflare Pages, create a project connected to that repository.
3. Use the free `*.pages.dev` URL Cloudflare gives you.
4. In Telegram, open `@BotFather`, create a bot with `/newbot`.
5. Use `/mybots` → choose your bot → Bot Settings → Configure Mini App / Main App (the menu wording may vary) and set the Cloudflare HTTPS URL.
6. Test the bot's app on iOS and Android.

Do not paste your bot token into `index.html`, GitHub, or any public file. This static MVP does not need the token.

## Store links
Main store: https://take.app/sleekcase_kh

Category links are embedded in `index.html` and point to the live Take App categories.
