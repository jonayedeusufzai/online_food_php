# online_food_php

## Project Overview

`online_food_php` is a simple PHP/MySQL food ordering web application with both a public customer storefront and an admin management panel.

Customers can:
- Browse restaurants and menus
- Register and log in
- Add dishes to a cart
- Place orders
- View order history

Admins can:
- Add, update, and delete restaurants
- Manage menu items
- Manage restaurant categories
- View and update customer orders
- Manage users

## Features

- Public storefront with `index.php`, `restaurants.php`, and `dishes.php`
- Customer authentication with `login.php` and `registration.php`
- Cart management using `product-action.php`
- Checkout and order placement via `checkout.php`
- Order history at `your_orders.php`
- Admin panel under `admin/` for restaurant, menu, category, user, and order management
- MySQL database schema included in `DATABASE FILE/onlinefoodphp.sql`

## Installation

1. Copy the project files into your web server document root.
2. Create a MySQL database named `onlinefoodphp`.
3. Import the database dump from `DATABASE FILE/onlinefoodphp.sql`.
4. Configure database settings in `connection/connect.php`.

### Default database connection

```php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "onlinefoodphp";
```

5. Open `index.php` in your browser (for example `http://localhost/online_food_php/index.php`).

## Default Admin Credentials

- Username: `admin`
- Password: `codeastro`

Admin login page: `admin/index.php`

## Project Structure

- `index.php` — customer home page
- `restaurants.php` — restaurant listing
- `dishes.php` — restaurant menu details
- `login.php` — customer login
- `registration.php` — customer registration
- `checkout.php` — order checkout
- `your_orders.php` — order history
- `product-action.php` — cart add/remove/empty/check actions
- `connection/connect.php` — MySQL connection
- `admin/` — admin dashboard and management pages
- `css/`, `js/`, `images/` — frontend assets
- `DATABASE FILE/onlinefoodphp.sql` — database schema and seed data

## Requirements

- PHP 7.x or newer
- MySQL / MariaDB
- Web server with PHP support (Apache, Nginx, etc.)
- Browser with JavaScript enabled

## Security Notes

- Passwords are hashed using `md5()` in this project; this is not secure for production.
- User input is not fully sanitized throughout the codebase.
- Recommended production upgrades:
  - Use `password_hash()` and `password_verify()`
  - Add prepared statements or input sanitization
  - Secure session handling
  - Use HTTPS

## Usage

1. Register a customer account on `registration.php`.
2. Log in via `login.php`.
3. Browse restaurants and open a menu.
4. Add dishes to the cart and proceed to checkout.
5. Complete the order and review it on `your_orders.php`.

## Notes

- Checkout currently supports cash-on-delivery only.
- The database file contains sample restaurants, menus, users, and orders.

## License

This repository does not include a license file by default. Add one if you want to share or distribute the project.