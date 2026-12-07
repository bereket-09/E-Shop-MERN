# E-Shop: multi-vendor e-commerce marketplace (MERN)

**A multi-vendor online marketplace built with MongoDB, Express, React and Node.js: shoppers browse and buy products, sellers run their own shop dashboard, and admins manage the whole platform. It includes a cart, wishlist, checkout with Stripe, PayPal or cash on delivery, flash-sale events, coupons, order tracking, refunds and real-time buyer–seller chat.**

| Home page | Product catalogue |
|---|---|
| ![E-Shop home page with search, category menu and hero banner](docs/screenshots/home.png) | ![Products page showing product cards with price, discount, rating and units sold](docs/screenshots/products.png) |
| **Product details** | **Seller dashboard** |
| ![Product details page with quantity picker, add to cart and the seller's shop](docs/screenshots/product.png) | ![Seller dashboard with account balance, order and product counts and latest orders](docs/screenshots/dashboard.png) |

> The screenshots were taken locally against a mock API with made-up sample products, a sample shop and sample orders.

## Features

**Shoppers**
- Browse the home page (hero, categories, best deals, featured products, events), the full catalogue, best sellers and an FAQ.
- Search products, filter by category, view product details with ratings and reviews, and visit a seller's shop page.
- Cart and wishlist, multi-step checkout with shipping address and coupon codes.
- Pay by card (Stripe), PayPal or cash on delivery.
- Profile with addresses, password change, order history, order tracking and refund requests.
- Sign up with email activation; avatar upload.
- Inbox to chat with sellers in real time (Socket.IO).

**Sellers**
- Separate seller sign-up, activation and login.
- Dashboard with account balance (10% service charge), order and product counts and latest orders.
- Create and manage products and time-limited events (flash sales with a countdown).
- Manage orders and update their status, handle refunds, create discount codes.
- Add a withdrawal method and request payouts; shop settings and inbox.

**Admins**
- Admin dashboard to view and manage all users, sellers, orders, products, events and withdrawal requests.

## Tech stack

- **Frontend:** React 18 (Create React App), Redux Toolkit, React Router 6, Tailwind CSS, Material UI data grid, Stripe Elements, PayPal React SDK, Socket.IO client.
- **Backend:** Node.js, Express, MongoDB with Mongoose, JWT auth in cookies, bcrypt, Nodemailer (activation emails), Cloudinary (image storage), Stripe.
- **Socket server:** Express + Socket.IO for live messaging.

## Run it locally

You need Node.js 18 and a MongoDB database (local or Atlas). Stripe, Cloudinary and SMTP accounts are needed for payments, image upload and activation emails.

```bash
# 1. API (http://localhost:8000)
cd backend
cp config/.env.example config/.env   # fill in your own values
npm install
npm run dev

# 2. Socket server (http://localhost:4000)
cd ../socket
cp .env.example .env
npm install
npm start

# 3. Frontend (http://localhost:3000)
cd ../frontend
npm install
npm start
```

The frontend reads the API address from `frontend/src/server.js` and the socket address from the `ENDPOINT` constant in `src/pages/UserInbox.jsx` and `src/components/Shop/DashboardMessages.jsx`. Point them at your local servers (`http://localhost:8000/api/v2` and `http://localhost:4000`), and add `http://localhost:3000` to the CORS `origin` list in `backend/app.js`.

The backend settings live in [`backend/config/.env.example`](backend/config/.env.example): `DB_URL`, `JWT_SECRET_KEY`, `ACTIVATION_SECRET`, SMTP settings, Stripe keys and Cloudinary credentials. Use test keys only; never commit a real `.env`.

## Project layout

```
backend/
  server.js, app.js      Express app, routes mounted under /api/v2
  controller/            user, shop, product, event, coupon, order, payment, withdraw, conversation, message
  model/                 Mongoose schemas
  middleware/            auth (user, seller, admin), error handling
  config/.env.example    environment template
socket/index.js          Socket.IO server for live chat
frontend/src/
  pages/                 shopper, seller (pages/Shop) and admin pages
  components/            layout, products, checkout, payment, profile, shop and admin components
  redux/                 actions and reducers (user, seller, products, events, cart, wishlist, orders)
  routes/                route lists and protected routes for users, sellers and admins
  server.js              API base URL
```

## Credits

Based on the multi-vendor e-shop tutorial by Shahriar Sajeeb. Maintained by [bereket-09](https://github.com/bereket-09).
