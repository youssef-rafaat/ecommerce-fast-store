# Fast Store — Angular E-Commerce

A complete storefront built with Angular 17: authentication, a product catalogue with search and filters, cart, multi-step checkout and order history. Dark mode and English/Arabic switching throughout.

**Live demo:** https://ecommerce-fast-store.vercel.app
**API:** Route Academy public API (`https://ecommerce.routemisr.com/api/v1`)

## Features

- **Authentication** — register, login, forgot password. JWT stored client-side, attached to every request by an HTTP interceptor, with route guards for signed-in and signed-out areas.
- **Catalogue** — home page, products with search and pagination, categories, brands, and detail pages with related products.
- **Cart** — add, update quantity, remove; cart count in the navbar; guest cart is kept until login.
- **Checkout** — multi-step: shipping address, then online or cash payment. Order confirmation page with the order details.
- **Order history** — all orders with status and line items.
- **i18n** — English and Arabic with `@ngx-translate`, direction switches with the language.
- **Dark mode** — theme toggle persisted in local storage.
- **UX** — toast notifications, spinners, SweetAlert confirmations, carousels, and a responsive layout from 390px up.

## Stack

| | |
|---|---|
| Framework | Angular 17 (standalone components, SSR build with prerendering) |
| State / data | RxJS services, HTTP interceptors, JWT |
| UI | Bootstrap 5, ng-bootstrap, ngx-owl-carousel, ngx-toastr, SweetAlert2, Font Awesome |
| i18n | @ngx-translate/core |
| Build | Angular CLI 17 |
| Deploy | Vercel (static, `dist/ecommerce-fresh-cart/browser`) |

## Run locally

```bash
npm install
npm start        # http://localhost:4200
npm run build    # production build
```

## Demo login

Register a new account from the sign-up page; the demo API accepts new users and keeps their carts and orders.

## Notes

The backend is the public Route Academy teaching API, so data (products, users) is shared with other students using it. Nothing secret is stored in this repository.
