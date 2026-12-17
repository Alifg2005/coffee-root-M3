# Coffee Roots (Milestone 3: PHP + MySQL)

A multi-page website for a specialty coffee brand concept, built as a university web project. This milestone adds a PHP and MySQL back end to the [static front end](https://github.com/Alifg2005/Coffee-Roots).

## Features

- Product catalogue and product details pages loaded from MySQL
- Shopping cart
- Customer sign-up and login with sessions
- Admin dashboard: search, add, edit and delete products, with image upload
- Admin pages restricted by user role
- Database queries use PDO prepared statements

## Tech stack

PHP · MySQL (PDO) · HTML · CSS · JavaScript

## Run locally

1. Install a local PHP + MySQL stack (for example XAMPP).
2. Create a database named `coffee_roots` with the `coffee`, `images` and `users` tables.
3. Copy the project into the server's web folder (for XAMPP: `htdocs/`).
4. Open `http://localhost/coffee-root-M3/html/Main.php`.

The database connection settings are at the top of each PHP file in `html/`.

## Team

Built by Ali Alghanim with SaeidAASH.
