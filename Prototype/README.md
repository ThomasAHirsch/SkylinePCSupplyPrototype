# Skyline PC Supply: Interactive Prototype

Clickable prototype of the Skyline PC Supply storefront (Capstone I design stage).

- **Prototype canvas:** https://claude.ai/artifact/5VTN2yWM55bUM5ekyVBxhE
- **Play the flow from the home page:** https://claude.ai/artifact/5VTN2yWM55bUM5ekyVBxhE#play-Main

The canvas has to be shared ("anyone with the link can view") before people other than the owner can open it.

## Screens

| # | Screen | File | Required screen it covers |
|---|---|---|---|
| 1 | Home | `screens/Main.dc.html` | Home / Product Catalog |
| 2 | Product Catalog | `screens/Catalog.dc.html` | Home / Product Catalog |
| 3 | Product Details | `screens/Product.dc.html` | Product Details |
| 4 | Shopping Cart | `screens/Cart.dc.html` | Shopping Cart |
| 5 | Checkout | `screens/Checkout.dc.html` | Checkout / Order Confirmation |
| 6 | Order Confirmation | `screens/Confirmation.dc.html` | Checkout / Order Confirmation |
| 7 | Login / Register | `screens/Login.dc.html` | Login / Register |
| 8 | PC Builder | `screens/Builder.dc.html` | Unique Feature Screen |
| 9 | Admin Dashboard | `screens/Admin.dc.html` | Admin Dashboard |
| 10 | Add / Edit Product | `screens/ProductEdit.dc.html` | Add or Edit Product |

## Main flows

- **Shopping:** Home → Shop Now → Catalog → Product → Add to Cart → Cart → Proceed to Checkout → Place Order → Confirmation
- **PC Builder:** Home → Build Your PC → Builder → Swap to 750 W → Choose a case → Add Build to Cart → Cart
- **Accounts:** Sign in → Login / Register (tabs switch between the two forms) → Sign In → Home
- **Admin:** Login → "Sign in to the admin dashboard" → Admin Dashboard → + Add Product / Edit → Add / Edit Product → Save → Dashboard

## Working controls inside screens

- Catalog: brand and "In stock only" filters
- Product Details: quantity buttons and a Compare table
- Cart: quantity buttons and Remove recalculate totals, including the 10% bundle discount for 3+ parts
- Checkout: guest or sign-in toggle; Express shipping changes the total
- PC Builder: fixing the flagged power supply and choosing a case turns the build green, applies the 12% complete-build discount and enables Add Build to Cart
- Admin Dashboard: product search filters the table; bundle discount switches toggle on and off
- Add / Edit Product: the storefront preview updates as you type; spec rows can be added and removed

## About these files

`screens/` is a working copy of the prototype that runs without the canvas:

1. Download or clone the repo (on GitHub: **Code → Download ZIP**, then extract it).
2. Open `Prototype/screens/Main.dc.html` in a web browser and click through from there.

Keep the folder together: the screens need `support.js` (the script that draws them) and `images/`. Clicking a file on github.com only shows its code. `canvas.json` is the layout of the online canvas. The live site code is in the repo root (`index.html`, `cart.html`).

Product names, prices, order details and the sample customer are placeholder data.
