# FileUpload keeps the previous file after "Create & create another" (Filament 5.12.7)

Minimal reproduction: a fresh Laravel 13 app with Filament 5.12.7, one model (`Document`) and one resource whose form has a `TextInput` and a `FileUpload`.

The only code added to the fresh app is in the second commit.

## Set-up

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan serve
```

Log in at `http://127.0.0.1:8000/admin` with `test@example.com` / `password`.

## Steps

1. Open **Documents**, then **New document**.
2. Type a title and add any file to **Attachment**. Wait for "Upload complete".
3. Press **Create & create another**.

## Result on 5.12.7

- The title is empty, but the upload field still shows the file of the document that was just saved.
- The form state of the field is empty (`$wire.data.attachment` is `[]`).
- Type a title and press **Create**: the second document is saved with `attachment = NULL`, although the form showed a file.

## Result on 5.12.6

The upload field is empty after step 3.

```bash
composer require filament/filament:5.12.6 -W
```
