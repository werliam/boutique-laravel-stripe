[Français](README.md)

# Stripe Payments, Coupons and Purchase History (team project)

Suite of TP1 : cart, credit card payment with Stripe and order recording, discount coupons, refunds, confirmation email and purchase history.

## Context

- **Course** : Transactional Web Applications
- **Semester** : Fall 2026
- **Institution** : Collège Ahuntsic (AEC Web Programming)

## Team Work

Team project with another student (mixed code). Auth code comes from Laravel Breeze. William handled the Stripe payment part, coupons and refunds, the cart HTML and error message display ; the teammate handled email confirmation, history and some CSS.


## Features

- Shopping cart
- Credit card payment with Stripe (keys to be provided separately)
- Discount coupons
- Refunds
- Confirmation email
- Purchase history
- Error message display

## Technologies

- Laravel (PHP)
- Blade
- Tailwind CSS
- Vite
- Stripe
- SQLite

## How to run

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run dev
php artisan serve
```

Stripe payment requires its own keys (no keys in this repository).

The code is at the root of the repository.

## Structure

- `app/Models/` — Models (Product, Order, Coupon, Cart, Refund, Status, User)
- `app/Providers/` — Providers (AppServiceProvider)
- `app/View/Components/` — Components (AppLayout, GuestLayout)
- `app/Http/Controllers/` — Controllers (AuthController, OrderController, CartController, ProductController, ProfileController, RefundController)
- `app/Http/Requests/` — Form requests (LoginRequest, ProfileUpdateRequest)
- `database/factories/` — Factory (UserFactory)
- `database/seeders/` — Seeders (DatabaseSeeder, OrderSeeder, CouponSeeder, CartSeeder, ProductSeeder, RefundSeeder, StatusSeeder)

## License

MIT (see LICENSE)

## Author

William Duplessis