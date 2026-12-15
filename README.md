# DiffPulse backend (Laravel API)

Built on **Laravel 12**, so it runs on **PHP 8.2** (the version in XAMPP) and newer.

This folder is the server side of DiffPulse. **Step 1** is done: the Laravel
project, the database tables, the models and their relationships, demo data
and automated tests. Login (Sanctum) and the API endpoints come in the next steps.

## What you need installed

| Tool | Version | Check with |
|------|---------|------------|
| PHP | 8.2 or newer, with the `pdo_sqlite` (or `pdo_mysql`) extension | `php -v` |
| Composer | 2.x | `composer -V` |

XAMPP's PHP 8.2 works. Composer comes from the Composer-Setup installer on getcomposer.org;
point it at `C:\xampp\php\php.exe` when it asks.

## Run it (SQLite, no database server needed)

Open this `backend` folder in VS Code, then in the terminal (Ctrl + `):

```bash
composer install                 # downloads Laravel and the other libraries into vendor/
cp .env.example .env             # Windows CMD: copy .env.example .env
php artisan key:generate         # creates the secret APP_KEY in .env
php artisan migrate --seed       # creates database/database.sqlite, the tables and demo data
php artisan test                 # runs the 12 database tests, all should pass
```

When `php artisan migrate` asks to create the SQLite file, answer **yes**.

**If you see "could not find driver":** XAMPP ships with SQLite switched off.
Open `C:\xampp\php\php.ini`, find the lines `;extension=pdo_sqlite` and
`;extension=sqlite3`, delete the `;` at the start of both, save, close and reopen
the VS Code terminal, and run the migrate command again. (Or use MySQL, below.)

To wipe everything and start again: `php artisan migrate:fresh --seed`

## Look at the data

```bash
php artisan db:show              # lists the tables and their sizes
php artisan db:table findings    # shows the columns of one table
php artisan tinker               # an interactive PHP prompt, then try:
>>> App\Models\Repository::first()->members->pluck('name')
>>> App\Models\Analysis::where('pr_number', 42)->first()->findings->count()
```

In VS Code you can also install the "SQLite Viewer" extension and open
`database/database.sqlite` to browse the tables.

Demo accounts (password `password` for both):
- `maintainer@diffpulse.test`: Maintainer of the demo repository
- `developer@diffpulse.test`: Developer in the demo repository

## Use MySQL instead (XAMPP / phpMyAdmin)

1. Create an empty database called `diffpulse` in phpMyAdmin.
2. In `.env` replace the `DB_` lines with:
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=diffpulse
   DB_USERNAME=root
   DB_PASSWORD=
   ```
3. Run `php artisan migrate:fresh --seed`.

`database/sql/diffpulse.sql` is a ready-made MySQL dump of the same tables and
demo data (the "database script" the assignment asks for). You can import it in
phpMyAdmin instead of running the migrations.

## Where things are

| Path | What it holds |
|------|---------------|
| `database/migrations/2026_12_15_*` | The 5 DiffPulse tables (the users table is Laravel's own) |
| `app/Models/` | One model class per table, with the relationships |
| `app/Enums/` | The fixed lists of values (roles, statuses, severities, check names) |
| `database/factories/` | Fake-data makers used by tests and the seeder |
| `database/seeders/DatabaseSeeder.php` | The demo data |
| `tests/Feature/DatabaseRelationshipsTest.php` | Tests for the tables and relationships |
