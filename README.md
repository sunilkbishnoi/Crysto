# Crysto

A React, TypeScript and Vite dashboard for exploring market data, news and favorites. The contact form creates a local draft. It has no delivery backend.

## Run locally

Install Node.js 22.13+ and npm. From the project root:

```sh
npm ci
npm run dev
```

Open the URL printed by Vite. Check the home page, markets, favorites and news. Network-backed data depends on upstream providers and may be unavailable or rate limited.

## Check a build

Run `npm run lint`, then `npm run build` and `npm run preview`. Test the contact dialog with clipboard permissions both enabled and denied. The draft should remain available in either case.
