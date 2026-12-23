# TrendAura

A PHP and MySQL e-commerce platform for fashion, footwear and accessories. It has a customer-facing storefront and a separate role-based admin panel for managing the catalog, orders and content.

**Live demo:** [trendaura.payasguest.com](https://trendaura.payasguest.com/web/home.php)
**Type:** Personal project

## Highlights

- Cart, checkout (Cash on Delivery) and order placement
- Order tracking with a status timeline, and customer-initiated cancellation with automatic restocking
- Admin panel with three roles (Admin, Product Manager, Order Dispatcher) and an analytics dashboard
- Prepared statements, password hashing, CSRF tokens on key forms, and credentials kept in a `.env` file

## Features

### Customer storefront (`web/`)
- Product catalog with categories and sub-categories
- Cart, checkout and order placement. Payment is Cash on Delivery only (see `PAYMENT_GATEWAY_README.md` for notes on adding a real gateway)
- Email and password registration and login
- **Order tracking:** a visual status timeline (Pending, Processing, Shipped, Delivered) on `track-order.php`, with the history of status changes
- **Order cancellation:** customers can cancel their own order while it is Pending or Processing. Cancelled and delivered orders are locked, and cancelling automatically restocks the items
- Stock is deducted at checkout, not when an item is added to the cart
- Branded HTML order-confirmation emails (PHPMailer with Gmail SMTP)
- Responsive layout and toast notifications instead of browser `alert()` popups
- Per-page SEO titles and meta descriptions, a `robots.txt`, and a dynamic `sitemap.php` generated from the product catalog

### Admin panel (`admin/`)
- Role-based access: Admin, Product Manager, Order Dispatcher
- CRUD for categories, sub-categories, products, roles, the homepage slider and the About Us page
- Order management with a status workflow (Pending, Processing, Shipped, Delivered). Admins cannot set an order to Cancelled, because cancellation is customer-initiated only. Delivery marks the payment as Paid, and delivered or cancelled orders are locked
- **Analytics dashboard (ApexCharts):** 14-day sales trend, order-status breakdown, top products, top customers and a low-stock list. Cancelled orders are excluded, and revenue counts Delivered orders only

## Security

- Prepared statements for database queries that take user input, and numeric URL parameters cast to integers
- Passwords stored with `password_hash` and checked with `password_verify`
- CSRF tokens on customer login, registration, checkout and order tracking and cancellation, and on the admin login
- Database and SMTP credentials loaded from a `.env` file, excluded from version control through `.gitignore`

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | PHP (mysqli with prepared statements) |
| Database | MySQL / MariaDB |
| Frontend | Bootstrap-based theme, vanilla JavaScript |
| Admin | Bootstrap 5 admin template, ApexCharts |
| Email | PHPMailer with Gmail SMTP |

## Setup (local, XAMPP or similar)

1. **Copy the project** into your server's web root (for example `htdocs/TrendAura`).
2. **Create the database:** create a MySQL database (for example `ecommerce`) and import `ecommerce.sql`. The schema already includes the payment columns and the `order_status_history` table used by order tracking.
3. **Configure environment variables:**
   - Copy `.env.example` to `.env` in the project root
   - Fill in your database credentials and a Gmail SMTP app password (create one at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords); never use your real Gmail password)
   - Set `APP_ENV=local` for development (detailed PHP errors) or `APP_ENV=production` on a live server (errors hidden)
4. **Open the site:** the storefront is at `/web/home.php` and the admin login is at `/admin/login.php`.

## Key files and folders

| Path | Purpose |
|---|---|
| `web/` | Customer-facing storefront |
| `admin/` | Admin panel |
| `config/db.php`, `config/env.php`, `config/csrf.php` | Database connection, `.env` loader and CSRF helpers |
| `ecommerce.sql` | Database schema with sample data |
| `.env.example` | Template for the required environment variables |
| `PAYMENT_GATEWAY_README.md` | How the Cash on Delivery flow works and how a real gateway could be added |

## Known limitations

- Cash on Delivery is the only payment method. There is no online payment gateway yet
- CSRF protection currently covers authentication, checkout and customer order actions. Extending it to every admin form is planned
- Single-store setup with no multi-vendor support

## Before deploying live

- Rotate any credentials that were ever shared in plain text
- Make sure `.env` is not tracked by git (`git status` should never list it)
- Replace the placeholder `YOUR-DOMAIN.com` in `web/robots.txt` and `web/sitemap.php` with your real domain
- Set `APP_ENV=production` on the live server

## Author

**Eshal Asad** · [GitHub](https://github.com/eshalasad19) · [LinkedIn](https://linkedin.com/in/eshal-asad) · [Portfolio](https://eshalasad.netlify.app)

## License

MIT License. See the `LICENSE` file.
