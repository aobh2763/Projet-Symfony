<p align="center">
  <img src="public/assets/img/icon.png" alt="Aim&Deploy logo" width="120" />
</p>

<h1 align="center">Aim&Deploy</h1>

<p align="center">
  A Symfony e-commerce platform for firearms and tactical gear, with Flouci/e-dinar checkout and an admin dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/Symfony-000000?style=for-the-badge&logo=symfony&logoColor=white" alt="Symfony" />
  <img src="https://img.shields.io/badge/Twig-6B8E23?style=for-the-badge" alt="Twig" />
  <img src="https://img.shields.io/badge/Doctrine-FC6A31?style=for-the-badge" alt="Doctrine" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
</p>

<p align="center">
  <a href="#demo"><strong>Demo</strong></a> ·
  <a href="#features"><strong>Features</strong></a> ·
  <a href="#getting-started"><strong>Getting started</strong></a>
</p>

Aim&Deploy is a full e-commerce platform for firearms, ammunition, melee weapons and tactical accessories, imagined for the Tunisian market. Built with Symfony 6.4, it covers the whole shopping flow: browsing a filterable catalog, keeping a wishlist and cart, checking out through local payment providers (Flouci and e-dinar), and following past orders. Behind it sits an admin dashboard for managing products, orders and users. Four students built it in under three weeks, working on feature branches merged through pull requests.

## Table of contents

- [Demo](#demo)
- [Features](#features)
- [Stack](#stack)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Usage](#usage)
- [Context](#context)
- [License & credits](#license--credits)

## Demo

| Home | Catalog |
|---|---|
| ![Home page](docs/assets/home.png) | ![Product catalog with filters](docs/assets/products.png) |
| **Product details** | **Admin: create a product** |
| ![Product details page](docs/assets/product-details.png) | ![Admin dashboard product form](docs/assets/admin-create-product.png) |

## Features

- **Dynamic home page**: hero slider, category shortcuts, promo cards and best sellers, all loaded from the database.
- **Filterable catalog**: search by name, filter by product type and price range, sort, and paginate results.
- **Typed products**: guns, ammo, melee weapons and accessories share a common `Product` base (Doctrine JOINED inheritance), each with its own fields.
- **Accounts with email verification**: registration sends a confirmation email, login supports "remember me", and users can edit their personal info.
- **Cart and wishlist**: add, update and remove items; move wishlist items to the cart.
- **Multi-step checkout**: shipping choice and order summary, then payment through the Flouci or e-dinar payment APIs (sandbox mode).
- **Order history**: users see their orders with date, status and total.
- **Admin dashboard**: create, edit and delete products (with image upload), filter orders by status and date, and manage users.
- **Role-based access**: `/admin` is restricted to `ROLE_ADMIN`, and account, cart and checkout pages require a signed-in user.

## Stack

**Backend**
- **PHP 8.1+ / Symfony 6.4**: controllers, forms, security (custom authenticator, remember-me), mailer.
- **Doctrine ORM**: entities, repositories and fixtures over MySQL/MariaDB.
- **KnpPaginatorBundle**: pagination for the catalog and admin tables.
- **SymfonyCasts VerifyEmailBundle**: signed email-confirmation links.
- **Symfony HttpClient**: calls to the Flouci and e-dinar payment APIs.

**Frontend**
- **Twig**: server-rendered templates split into reusable fragments (header, navbar, cart, checkout steps, account tabs).
- **Bootstrap 5**, Bootstrap Icons, Swiper, AOS and GLightbox, from a restyled BootstrapMade template.
- **AssetMapper + Stimulus/Turbo**: Symfony's asset pipeline, with no Node build step.

## Architecture

A classic Symfony MVC app with a thin service layer: controllers handle routing and access control, services hold the business logic (cart, payment, admin operations, file uploads), and Doctrine repositories talk to the database.

```mermaid
flowchart LR
    B[Browser] -->|HTTP| C[Controllers<br/>Main · User · Admin · Security · Registration]
    C --> T[Twig templates]
    C --> S[Services<br/>MainService · UserService · AdminService · FileUploaderService]
    S --> R[Doctrine repositories]
    R --> DB[(MySQL / MariaDB)]
    S -->|HttpClient| P[Flouci / e-dinar APIs]
    C -->|Mailer| M[SMTP<br/>verification emails]
```

## Project structure

```text
E-Commerce/
├── src/
│   ├── Controller/      # Main (catalog), User (account, cart, checkout), Admin, Security, Registration
│   ├── Entity/          # Product + Gun, Ammo, Melee, Accessory; User, Cart, Order, Wishlist, Wish
│   ├── Form/            # Product creation forms per type, catalog and order filters, registration
│   ├── Repository/      # Doctrine repositories
│   ├── Service/         # Business logic: MainService, UserService, AdminService, FileUploaderService
│   ├── Security/        # Custom authenticator and email verifier
│   └── DataFixtures/    # Demo products and users
├── templates/
│   ├── main/            # Home, catalog, product details, about, terms
│   ├── user/            # Account, cart, checkout
│   ├── admin/           # Dashboard, products, orders, users
│   └── fragments/       # Reusable pieces: header, navbar, footer, checkout steps, account tabs
├── public/assets/       # Theme CSS/JS, vendor libraries, product images and uploads
├── config/              # Symfony configuration (security, doctrine, mailer…)
└── migrations/          # Doctrine migrations
```

## Getting started

### Prerequisites

- PHP 8.1+ with the `pdo_mysql` and `intl` extensions
- [Composer](https://getcomposer.org/)
- MySQL or MariaDB
- Optional: the [Symfony CLI](https://symfony.com/download) for the local web server

### Steps

1. Clone the repository and install the dependencies:
   ```bash
   git clone https://github.com/aobh2763/Projet-Symfony.git
   cd Projet-Symfony
   composer install
   ```
2. Create your environment file from the example, then set your database credentials in `DATABASE_URL` and generate an `APP_SECRET` (see [Configuration](#configuration)):
   ```bash
   cp .env.example .env
   ```
3. Create the database and its schema, then load the demo data:
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:schema:create
   php bin/console doctrine:fixtures:load
   ```
   > The migration history doesn't apply cleanly to an empty database, so `doctrine:schema:create` builds the schema directly from the entities.
4. Start the server:
   ```bash
   symfony serve
   # or, without the Symfony CLI:
   php -S localhost:8000 -t public
   ```
5. Open http://localhost:8000.

## Configuration

Settings live in `.env`, which git doesn't track. Start from `.env.example`.

| Variable | Purpose | Example |
|---|---|---|
| `APP_ENV` | Symfony environment. Use `dev` locally, since fixtures only exist in dev. | `dev` |
| `APP_SECRET` | Random secret used for CSRF tokens, remember-me cookies and signed URLs | `php -r "echo bin2hex(random_bytes(16));"` |
| `DATABASE_URL` | MySQL/MariaDB connection | `mysql://db_user:db_password@127.0.0.1:3306/commerce?serverVersion=10.4.32-MariaDB` |
| `MAILER_DSN` | SMTP server for verification emails. `null://null` discards them. | `smtp://USERNAME:PASSWORD@sandbox.smtp.mailtrap.io:2525` |
| `FLOUCI_API_KEY`, `FLOUCI_API_SECRET`, `FLOUCI_TRACKING_ID` | Flouci payment credentials | |
| `FLOUCI_TEST_MODE` | Use the Flouci sandbox | `true` |
| `EDINAR_API_KEY`, `EDINAR_API_SECRET`, `EDINAR_MERCHANT_ID` | e-dinar payment credentials | |

Payments only go through with your own provider credentials. Without them, checkout stops at the payment step with an error.

## Usage

The fixtures create a catalog of demo products and these accounts:

| Role | Username | Password |
|---|---|---|
| Customer | `user1` … `user5` | `password123` |
| Admin | `admin` | `adminadmin` |

- **As a visitor**: browse the home page and catalog, search, filter and open product pages.
- **As a customer**: sign in to manage your cart and wishlist, check out, and follow your orders from **Account**.
- **As an admin**: sign in as `admin` to reach the dashboard at `/admin`, where you can create products (pick the type first: gun, ammo, melee or accessory), edit or delete them, filter orders, and delete users.

## Context

Built for the **Web Technologies** course (*Technologie de Web*) in the second year of Software Engineering (GL2) at **INSAT**, 2024–2025, between May 13 and May 31, 2025. The goal was to design and build a complete Symfony application with authentication, roles, an admin back office and a relational data model. The team organized tasks in a shared sheet and worked on feature branches merged through pull requests.

## License & credits

Built by:

- **Ahmed Omar Ben Hazem**: [@aobh2763](https://github.com/aobh2763)
- **Houssem Chourou**: [@HoussemChourou](https://github.com/HoussemChourou)
- **Karim Khili**: [@khlkarim](https://github.com/khlkarim)
- **Ahmed Skhiri**: [@ahmeed2211](https://github.com/ahmeed2211)

The frontend is adapted from the [FashionStore](https://bootstrapmade.com/fashion-store-bootstrap-template/) template by BootstrapMade, restyled with a military theme. No license file is included, so all rights are reserved by the authors.
