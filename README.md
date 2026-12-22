# Knooz Misr (Factory Production Management)

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A Laravel web application for managing production in a stone-cutting factory. It tracks raw blocks from receipt through cutting into strips and pieces, storage and shipping, along with orders, machines and employees.

## Tech stack
- PHP 7.3+/8, Laravel 8
- MySQL
- Laravel Sanctum, laravel-cors, Guzzle
- Blade views on the AdminLTE template (Arabic, RTL)

## Features
- Materials, machines and blocks, with dimensions before and after cutting, status and position
- Strips and pieces cut from blocks, with views for current, cut, sizes and shipped items
- Pieces store (warehouse) and shipped stock
- Orders with items, attached files, shipping policies and printable shipping policy records
- Employees, production lines and attendance
- Dashboard with yearly and monthly production and shipping statistics
- Login, user roles with policies for delete actions, and a middleware for banned users
- Form request validation for every resource

## Getting started
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```
