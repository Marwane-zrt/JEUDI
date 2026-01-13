# Symfony Multi-User Blogging Platform

This is a production-ready, multi-user blogging platform built with Symfony 7, Doctrine, and EasyAdmin.

## Features

- **Authentication & Authorization**: Secure login with Role-Based Access Control (RBAC).
- **Entities**: User, Article, Category, Tag, and Comment.
- **Admin Dashboard**: Full CRUD management powered by EasyAdmin 4.
- **Article Management**: Authors can manage their own articles; Admins have full control.
- **Comment System**: moderation system where admins approve/reject comments.
- **SEO Ready**: Automatic slug generation for articles, categories, and tags.
- **Pagination & Filtering**: Articles can be filtered by category or tag with built-in pagination.
- **Modern UI**: Clean frontend templates using Twig and Vanilla CSS (or Bootstrap).

## Tech Stack

- **Framework**: Symfony 7.x
- **PHP**: 8.2+
- **Database**: MySQL (configured in .env) or SQLite.
- **ORM**: Doctrine
- **Admin**: EasyAdmin Bundle
- **Fixtures**: Alice or Doctrine Fixtures for demo data.

## Installation

1. **Clone the repository** (if applicable).
2. **Install dependencies**:
   ```bash
   composer install
   ```
3. **Configure Database**:
   Update the `DATABASE_URL` in `.env` or `.env.local`.
4. **Create Database & Run Migrations**:
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```
5. **Load Demo Data**:
   ```bash
   php bin/console doctrine:fixtures:load
   ```
6. **Start the server**:
   ```bash
   symfony serve
   ```

## Roles & Permissions

- **ROLE_ADMIN**: Full access to the admin dashboard and all entities.
- **ROLE_AUTHOR**: Can create and edit their own articles.
- **ROLE_USER**: Can read articles and post comments (subject to moderation).

## Admin Dashboard

Access the admin dashboard at `/admin` (requires ROLE_ADMIN).
