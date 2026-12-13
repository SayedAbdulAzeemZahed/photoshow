# PhotoShow

Simple Laravel photo album gallery with image upload and album management.

## Description

PhotoShow is a small Laravel web application that lets authenticated users create photo
albums, upload photos into them, and browse their albums in a gallery view. It was built
as a self-contained CRUD-style project demonstrating Laravel MVC conventions, Eloquent
relationships, and file/image handling.

## Tech Stack

- PHP / Laravel (5.x era framework, Blade templates)
- MySQL (schema and seed data in `photoshow.sql`)
- Laravel Mix / webpack for front-end assets
- Composer for PHP dependency management

## Features

- **Albums** – create, list, and manage photo albums per user
- **Upload** – upload one or more photos into an album
- **Gallery view** – browse uploaded photos per album in a gallery layout
- Basic authentication (Laravel's built-in auth scaffolding)

## Architecture

The application follows the standard Laravel MVC structure:

- **Models**: `Album`, `Photo` (and the built-in `User` model) define the data layer and
  relationships (a user has many albums, an album has many photos).
- **Controllers**: `AlbumsController` and `PhotosController` handle album and photo CRUD
  operations; `ImageController` serves/streams image files.
- **Views**: Blade templates under `resources/views` render the gallery, album, and
  upload forms.
- **Database**: MySQL schema with `users`, `albums`, and `photos` tables. A ready-to-import
  dump with the schema and sample data is provided in `photoshow.sql` (seeded credentials in
  that file are placeholders only, not real secrets).

## Getting Started

### Prerequisites

- PHP (compatible with the Laravel version pinned in `composer.json`)
- Composer
- MySQL (or compatible database)
- Node.js / npm (for front-end assets, optional)

### Installation

```bash
# install PHP dependencies
composer install

# copy environment file and set your own values
cp .env.example .env
php artisan key:generate

# install front-end dependencies (optional)
npm install && npm run dev
```

### Database Setup

Either run the Laravel migrations:

```bash
php artisan migrate
```

or import the provided dump (schema + sample data) directly into MySQL:

```bash
mysql -u <your-user> -p <your-database> < photoshow.sql
```

> Note: the sample user row in `photoshow.sql` uses placeholder password hash/token
> values. If you import it, change the password via Laravel's normal auth flow before
> relying on it.

### Running the app

```bash
php artisan serve
```

## Configuration

Configuration is driven by the standard Laravel `.env` file (see `.env.example` for the
full list of variables), most notably:

- `APP_KEY` – generated via `php artisan key:generate`
- `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` –
  your local MySQL connection details
- `MAIL_*` – mail driver settings if notifications are enabled

No real credentials are committed to this repository.

## Project Context

This is a personal portfolio project built to practice Laravel fundamentals: MVC
structure, Eloquent relationships, file uploads, and basic CRUD workflows around a
photo-album domain.

## Author

Sayed Abdul Azeem Zahed
