# Cavan Barbershop — Digital Loyalty System

A mobile-first Laravel 11 loyalty web app for Cavan Barbershop, built with Livewire, Tailwind CSS, and MySQL.

---

## Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Backend    | Laravel 11                          |
| Reactive UI| Livewire 3                          |
| Styling    | Tailwind CSS (CDN / compile locally)|
| Database   | MySQL                               |
| Fonts      | Cormorant Garamond + DM Sans        |

---

## Setup Instructions

### 1. Install dependencies

```bash
composer require livewire/livewire
```

### 2. Configure `.env`

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=cavan_loyalty
DB_USERNAME=root
DB_PASSWORD=
```

### 3. Run migrations

```bash
php artisan migrate
```

### 4. Register Livewire components

Laravel 11 + Livewire 3 auto-discovers components inside `app/Livewire/`.  
No manual registration needed.

### 5. Serve

```bash
php artisan serve
```

Visit `http://localhost:8000`

---

## File Structure

```
app/
  Http/Controllers/
    MemberController.php         ← Route controller (MVC)
  Livewire/
    OnboardingForm.php           ← Multi-step registration component
    StampCard.php                ← Stamp card + merchant PIN component
  Models/
    Member.php                   ← Eloquent model with reward logic

database/migrations/
  ..._create_members_table.php   ← Schema migration

resources/views/
  layouts/
    app.blade.php                ← Main layout (header, footer, Tailwind)
  livewire/
    onboarding-form.blade.php    ← Step-by-step registration UI
    stamp-card.blade.php         ← Stamp card UI + PIN modal
  welcome.blade.php              ← Landing / phone lookup page
  onboarding.blade.php           ← Wraps Livewire onboarding component
  stamp-card.blade.php           ← Wraps Livewire stamp-card component

routes/
  web.php                        ← All named routes
```

---

## Stamp Reward Cycle (per 12-stamp cycle)

| Stamp | Reward                |
|-------|-----------------------|
| 3rd   | 20% off               |
| 6th   | 50% off               |
| 9th   | Free Haircut          |
| 12th  | Free Scalp Treatment  |

After 12 stamps the cycle resets. Total stamps keep counting for lifetime history.

---

## Merchant PIN

The default PIN is **`1234`**.

> ⚠️ **Change this before production!**  
> Open `app/Livewire/StampCard.php` and update `MERCHANT_PIN`.  
> For production, store it hashed in `.env`:
>
> ```env
> MERCHANT_PIN=1234
> ```
>
> Then read with `config('app.merchant_pin')` or `env('MERCHANT_PIN')`.

---

## Production Checklist

- [ ] Move Tailwind from CDN to compiled asset (`npm run build`)
- [ ] Move `MERCHANT_PIN` to `.env` and hash it (`bcrypt`)
- [ ] Enable HTTPS (required for QR code scanning on mobile)
- [ ] Add rate limiting on the `/lookup` route
- [ ] Add CSRF protection audit (already built-in via Laravel)
- [ ] Consider adding member authentication (Laravel Breeze/Jetstream) for self-service history
