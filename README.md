
# Ivy Dreams — Mockup Prototype

This is a **clickable HTML mock** plus **React Native screen scaffolds** for the Ivy Dreams luxury live‑auction marketplace (similar to Whatnot).

## What's inside

- `/index.html` — Landing with live auction preview and featured drops
- `/browse.html` — Filters by category, brand (Louis Vuitton, Chanel, Gucci, Fendi, Dolce & Gabbana, Hermès), condition, price
- `/listing.html` — Product detail with price, timer, bid actions, authenticity section
- `/live.html` — Live room mock: stream placeholder, chat, bid history, anti‑sniping note
- `/sell.html` — Seller listing form (brand, model, condition, photos, schedule)
- `/dashboard.html` — Seller KPIs and listings table
- `/auth.html` — Sign in / Create account
- `/mobile.html` — Phone‑sized preview via iframes (or just open any page on mobile)
- `/mobile-app/MockScreens.js` — React Native (Expo) mock screens for Home, Live, Sell

> Note: This is a front‑end wireframe only (no backend). JavaScript includes a simple timer & mock bidding UI.

## How to view

Open `index.html` in a browser.
- For mobile, open `mobile.html` **or** resize your browser narrow (≤520px).

## Next steps (suggested)

- Integrate a real player (HLS/WebRTC) and low‑latency chat (e.g., WebSocket, Pub/Sub)
- Implement payments (Stripe, Apple Pay/Google Pay) and escrow
- Add seller verification & KYC
- Attach 3rd‑party authentication reports (Entrupy/RA) and serial verification workflows
- Anti‑sniping: extend timer when bids land in the final N seconds
- Moderation tools for live (mute, block, flag)
- Notification system (push + email) for watchlist and follow
