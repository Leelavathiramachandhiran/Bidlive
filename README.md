# BIDLIVE — Whatnot-inspired clickable prototype

A frontend-only live shopping and auction prototype built with React, Vite, Tailwind CSS v4, and Lucide React.

## Requirements
- Node.js 18.18+ (Node 20+ recommended)
- npm

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Build for production

```bash
npm run build
npm run preview
```

## Prototype features
- Home page with live shows, categories, and product cards
- Explore page with search and category filtering
- Simulated live auction with bid increments, countdown display, and chat
- Wishlist
- Add-to-bag and demo checkout
- Seller Studio with add-product modal
- Profile navigation
- Responsive desktop and mobile navigation

## Demo limitations
This is a clickable UI prototype. Product data is held in React state and resets on refresh. Bids are simulated in the browser; there is no real-time server, video stream, authentication, payment processing, or persistent database. Images are loaded from Unsplash and require an internet connection.

This project is an independent concept prototype and is not affiliated with Whatnot.
