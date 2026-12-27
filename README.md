[![CI](https://github.com/omarasim6/Morrowe/actions/workflows/ci.yml/badge.svg)](https://github.com/omarasim6/Morrowe/actions/workflows/ci.yml)

<p align="center">
  <img src="public/brand/logo-compact-on-light.png" alt="Morrowe logo" width="270" />
</p>
 
<h3 align="center">Thoughtful essentials for everyday living.</h3>
 
<p align="center">A demonstration storefront for reusable everyday products.</p>
 
<p align="center">
  <a href="https://morrowe-webapp.vercel.app/">Live demo</a> ·
  <a href="docs/assets/demo.mp4">Video walkthrough</a> ·
  <a href="https://github.com/omarasim6/Morrowe/issues">Report an issue</a>
</p>
 
## Overview
 
Morrowe is a university project built with Next.js. Visitors can explore five reusable products, manage a cart, try a simulated checkout and follow a demo order.
 
It is not a live shop. No payment is collected and no order is sent for delivery.
 
![Morrowe homepage](docs/assets/home.png)
 
## The problem
 
Many storefront demos are little more than static product cards. A reusable-products brand also needs a clear way to present what it sells and why.
 
## The solution
 
Morrowe lets visitors go through the main stages of online shopping without creating a real purchase. Demo notices make that clear.
 
## Features
 
### Storefront and product discovery
 
- Product catalogue with category filters, sorting and search.
- Product pages with prices, materials and sizes.
- Care guide and recently viewed products.
- Prices shown in six currencies, using fixed approximate rates.
 
### Shopping experience
 
- Cart drawer and cart page with quantity controls.
- Wishlist with a shareable link.
- Bundle savings applied automatically, and 10% off the first order.
- Demo checkout with cash on delivery or a test card.
- Simulated order tracking and review preview.
 
### Interface and accessibility
 
- Layouts for desktop and mobile.
- Skip-to-content link, labelled controls and reusable interface components.
- Scripted help chat and contact form.
 
## Products
 
| Product | Category | Price |
|---|---|---|
| Reusable bottle | Drinkware | Rs 2,400 |
| Reusable coffee tumbler | Drinkware | Rs 1,800 |
| Glass lunch box | Food storage | Rs 3,200 |
| Canvas tote bag | Bags | Rs 1,200 |
| Everyday pouch | Bags | Rs 1,100 |
 
## Application screenshots
 
### Homepage and welcome offer
 
![Welcome offer pop-up](docs/assets/welcome-offer.png)
 
### Product catalogue
 
![Product catalogue](docs/assets/shop.png)
 
### Product details
 
![Coffee tumbler product page](docs/assets/product.png)
 
### Shopping cart
 
![Shopping cart with order summary](docs/assets/cart.png)
 
### Simulated checkout
 
![Demo checkout](docs/assets/checkout.png)
 
### Order tracking
 
![Tracking the sample order](docs/assets/order-tracking.png)
 
### Mobile experience
 
<img src="docs/assets/mobile.png" alt="Homepage on a phone" width="300" />
 
## Live demonstration
 
**Live application:** https://morrowe-webapp.vercel.app/
 
- Checkout and payment are simulated.
- No fulfilment order is created.
- Order tracking is for demonstration only.
- Details typed into forms are not saved by the app.
 
## Technology stack
 
| Technology | Purpose |
|---|---|
| Next.js 14 | Application framework and routing |
| React 18 | Interface |
| JavaScript | Application logic |
| Tailwind CSS 3 | Styling and responsive layouts |
| Zod | Form validation |
| Lucide | Icons |
| Google Analytics | Visit measurement |
| Docker | Container build |
| Vercel | Hosting |
 
## System architecture
 
There is no database or server API. Product data lives in the code, and the cart is kept in the browser.
 
```mermaid
flowchart TD
    Visitor --> Storefront[Next.js storefront]
    Data[Product data in lib/products.js] --> Storefront
    Storefront --> Cart[Cart in browser storage]
    Cart --> Checkout[Simulated checkout]
    Checkout --> Orders[Demo order in memory]
    Orders --> Tracking[Order tracking]
    Storefront --> Analytics[Google Analytics]
```
 
## Component architecture
 
```mermaid
flowchart TD
    Layout[Root layout] --> Header
    Layout --> Pages[Page content]
    Layout --> Footer
    Layout --> CartDrawer
    Layout --> ChatBot
    Pages --> ProductCard
    Pages --> ProductBuy
    Pages --> CheckoutForm
    Pages --> Timeline
```
 
| Component | Responsibility |
|---|---|
| `Header` and `Footer` | Navigation and brand information |
| `ProductCard` | Product preview |
| `ProductBuy` | Quantity and purchase actions |
| `CartDrawer` | Quick view of the cart |
| `CheckoutForm` | Demo checkout |
| `Timeline` | Order status |
| `ChatBot` | Scripted answers |
 
## Installation
 
You need Git, npm and Node.js 18.17 or newer.
 
```bash
git clone https://github.com/omarasim6/Morrowe.git
cd Morrowe
npm ci
npm run dev
```
 
Open http://localhost:3000.
 
For a production build:
 
```bash
npm run build
npm start
```
 
## Docker setup
 
```bash
docker build -t morrowe .
docker run --rm -p 3000:3000 morrowe
```
 
## Environment configuration
 
No environment variables are required. `SITE_URL` is optional and sets the public address used in link metadata. See `.env.example`.
 
Never commit `.env` files or private keys.
 
## Usage
 
1. Open the shop and choose a product.
2. Add it to your cart and adjust the quantity.
3. Go to checkout and enter made-up details.
4. Choose cash on delivery or pay with a test card.
5. Follow the order on the tracking page.
 
| Test card | Result |
|---|---|
| `4242 4242 4242 4242` | Approved |
| `4000 0000 0000 0002` | Declined |
 
Use any future expiry date and any CVC. Never enter a real card. You can also track the sample order `MRW-DEMO23`. New demo orders disappear when you refresh.
 
## API documentation
 
Morrowe has no API routes and no public API.
 
## Privacy and data handling
 
- Checkout and contact details are checked in your browser. The app does not save or send them.
- The site uses Google Analytics, which sets cookies and sends Google usage information such as pages visited, device, browser and approximate location. Google signals and ad personalisation signals are turned off.
- Browser storage holds `mrw-cart`, `mrw-wishlist`, `mrw-welcome`, `mrw-recent` and `mrw-currency`, plus two session flags.
- "Reset demo" in the footer clears the app's stored items and demo orders. It does not clear Analytics cookies, which you can remove in your browser settings.
 
## Project structure
 
```text
Morrowe/
├── app/          pages and layout
├── components/   interface components
├── lib/          products, prices and settings
├── public/       logos and product images
├── tests/        automated tests
├── scripts/      image metadata script
├── docs/         design tokens and README images
├── Dockerfile
├── next.config.js
├── package.json
└── README.md
```
 
## Testing
 
```bash
npm test
npm run build
```
 
The tests cover prices, offers, currency display, validation and data handling rules.
 
## Continuous integration
 
GitHub Actions is not set up yet. Tests are run by hand.
 
## Deployment
 
The live demo is hosted on Vercel. To deploy your own copy, import the repository, keep the Next.js defaults and deploy. It can also run on any platform that supports Docker.
 
## Changelog
 
**1.0.0:** first version of the demo store.
 
## Roadmap
 
- [x] Publish a live demonstration.
- [x] Add application screenshots.
- [x] Add a video walkthrough.
- [ ] Add GitHub Actions checks.
- [ ] Add component and interaction tests.
- [ ] Improve keyboard support.
 
## Limitations
 
There is no real payment processing, delivery, stock management or customer account system. Ratings and reviews are sample data. The site asks search engines not to index it.
 
## Contributing
 
1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request that explains them.
 
Please keep the project a demo and do not add personal data collection.
 
## Brand story
 
![Morrowe brand story poster](docs/assets/brand-story.jpg)
 
## Author
 
Omar Asim
 
## Licence
 
MIT Licence
 
Copyright (c) 2026 Omar Asim
 
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
 
The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
 
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR PERFORMANCE OF THE SOFTWARE.
 
The licence covers the code. The Morrowe name, logo, product images, posters, screenshots and video are not included. Third-party fonts and packages keep their own licences.
 
---
 
<p align="center">Morrowe: thoughtful essentials for everyday living.</p>
 
