# Dhruv Store

A responsive grocery and daily-essentials storefront built with plain HTML, CSS, and JavaScript. No build step or package installation is required.

## Run locally

Open `index.html` in a browser, or serve this directory with any static web server (for example, `python3 -m http.server 8000`).

## Included demo features

- Responsive storefront with search, category filters, 10 starter products, and add-to-basket actions.
- Basket quantity controls, item removal, delivery fee calculation, and free delivery at ₹499.
- Checkout form, order confirmation/history, and optional demo profile sign-in.
- Store dashboard to add, edit, or delete catalogue items.
- Browser `localStorage` persistence for products, basket, profile, location, and orders.
- Orange-and-green visual theme based on the provided grocery-store references.

## Important before going live

This is a front-end demo only. It has no database or server-side authentication. Product/catalogue changes, profile details, and orders stay in the current browser and are not shared with an admin or other customers. Checkout creates a local demo order; the online-payment choice is explicitly non-functional. For a live store, connect a secure backend, real authentication and authorization, persistent database, delivery/order APIs, and a payment provider (such as Razorpay or Stripe). Do not use this client-only admin dashboard with real customer data.
