# ShieldNet Insurance Management System

Modern Django 5.1 rebuild of the Insurance Management System.

## Setup

```bash
pip install django django-widget-tweaks pillow
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Access

| URL | Description |
|-----|-------------|
| `/` | Public homepage |
| `/adminlogin` | Admin login |
| `/customer/customerclick` | Customer portal landing |
| `/customer/customersignup` | New customer registration |

## Design System
- **Palette:** Deep Navy (`#0F1C3F`) + Teal accent (`#0EA5C8`)
- **Fonts:** Fraunces (display) + Nunito (body)
- **File:** `static/css/ins.css`

## Notes
- Logout uses POST (Django 5 requirement) — sidebar has CSRF-protected form
- SQLite database included
- `widget_tweaks` required for form rendering
