# Edval Art Auction — Frontend Implementation & Engineering Case Study

![Project preview](./public/images/website-preview.png)

**React 19 · Next.js 16 · JavaScript · CSS Modules · React Context**

> **What this repository contains:** An inspectable, frontend-only implementation of the Edval Art Auction interface. It includes reusable UI components and some client-side functionality, but it is **not** the full commercial application. Production authentication, backend APIs, administrative dashboards, live auction services and payment processing are **not** included here.

## At a glance

| | |
| --- | --- |
| **Project** | Edval Art Auction — art marketplace and auction platform |
| **My contribution** | Frontend development and project coordination |
| **Public code** | Interface prototype with reusable components and client-side interactions |
| **Production implementation** | Private client project; documented separately at a high level |
| **Code availability** | This repository can be inspected and run locally; production source is private |

## Project overview

Edval Art Auction brings artwork discovery, auction events, gallery listings, artist submissions, exhibitions and commission requests into one experience. The frontend was developed as part of a larger commercial application.

This repository captures an earlier **UI implementation**, before the integration of the production backend and other private application features. Some screens and workflows are interactive in the browser; others are visual demonstrations using sample data.

For the work beyond this public code, read the **[production implementation case study](./case-study/production-implementation.md)**. That document separates what can be verified here from the engineering work completed in the private commercial application.

## What you can inspect in this repository

### Reusable React components
Components for artwork and auction cards, navigation, image carousels, tab interfaces, modals and lot details. The project uses Next.js App Router and CSS Modules.

### Cart state and browser persistence
The `CartProvider` uses React Context to share cart state, add and remove items, constrain quantities, calculate totals and persist data to `localStorage`.

**Source:** [`app/context/cartContext.jsx`](./app/context/cartContext.jsx)

### Gallery search interface
Controlled search inputs and multi-select artwork filters collect search criteria. The public version does **not** execute a live search or fetch gallery records from an API.

**Sources:** [`app/components/gallerySearch/page.jsx`](./app/components/gallerySearch/page.jsx) · [`app/pages/gallery/page.jsx`](./app/pages/gallery/page.jsx)

### Auction participation UI
Artwork lot views, bidding form, registration modal and auction status presentations. Bid histories and lot values shown in this repository are sample data, **not live auction activity**. Registration and bidding are not operational here.

**Source:** [`app/pages/auctions/productDetails/page.jsx`](./app/pages/auctions/productDetails/page.jsx)

### Shipping and checkout screens
Conditional delivery/pickup fields, summary panels and cart checkout interfaces. Displayed values include placeholders; no real order submission or payment processing occurs in this repository.

**Source:** [`app/pages/shipping/cartCheckout/page.jsx`](./app/pages/shipping/cartCheckout/page.jsx)

### Other interfaces
Artwork gallery and detail pages, exhibition pages, artist submission forms, portrait commission requests, contact screens and reusable site navigation.

## Technology stack

| Technology | Role in this public repository |
| --- | --- |
| Next.js 16 / React 19 | Application structure, routing and React UI |
| JavaScript | Frontend behaviour |
| CSS Modules / CSS | Component and global styling |
| React Context | Shared cart and modal state |
| `localStorage` | Client-side cart persistence |
| Embla Carousel | Carousel interactions |
| React Select | Multi-select search controls |
| Lucide React | Interface icons |
| Git / GitHub | Version control and portfolio source |

## From frontend implementation to production application

The commercial project expanded beyond the UI in this repository. In the private production work, my contributions included integrating REST API endpoints for artwork-related workflows, authentication, bidding information and checkout-related interfaces; testing endpoint responses using Postman; using browser developer tools to troubleshoot integration problems; and collaborating with designers and backend developers.

These are **not claims about functionality present in this public repository**. The [production implementation case study](./case-study/production-implementation.md) describes that work while keeping private code and internal service details confidential.

## Getting started

Requires a recent Node.js LTS release and npm.

```bash
git clone https://github.com/olamadeN/portfolio-auction.git
cd portfolio-auction
npm install
npm run dev
```

Open **http://localhost:3000**.

Useful commands:

```bash
npm run build
npm run start
npm run lint
```

> **Note:** This is a frontend demonstration with sample data. It does not require production API credentials and cannot be used to place bids, submit real orders or process payments.

## Project structure

```text
app/
├── components/         # Cards, filters, modals, sliders and related UI
├── context/            # Shared client-side cart state
├── cart/               # Cart interface
├── pages/              # Gallery, auctions, exhibitions, forms and checkout
├── navbar/             # Navigation
├── footer/             # Site footer
├── layout.js           # Root layout and shared providers
└── page.jsx            # Homepage
case-study/
└── production-implementation.md
public/images/          # Portfolio preview and frontend assets
```

## Project documentation

- [Production implementation — engineering case study](./case-study/production-implementation.md)
- [Cart state-management implementation](./app/context/cartContext.jsx)
- [Gallery filtering UI](./app/components/gallerySearch/page.jsx)
- [Auction UI and modal integration](./app/pages/auctions/productDetails/page.jsx)

## Source code and confidentiality

This repository is an **earlier frontend-only snapshot** shared for portfolio review. The complete commercial application's source code is maintained privately and is **not** included. No internal API routes, credentials, administrative data or private production screenshots are published here.

This repository does not currently specify an open-source licence. Please contact the repository owner before reusing or distributing its contents.
