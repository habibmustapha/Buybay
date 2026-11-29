# Buybay — Online Marketplace (Django)

[![CI](https://github.com/habibmustapha/Buybay/actions/workflows/ci.yml/badge.svg)](https://github.com/habibmustapha/Buybay/actions/workflows/ci.yml)
![Django](https://img.shields.io/badge/Django-5.0-092E20?logo=django&logoColor=white)

A classifieds-style marketplace where users post listings for cars, real estate, electronics, clothing, home appliances, accessories and spare parts. Car and real-estate listings go through a moderation step before they appear publicly.

## Features

- **Seven listing categories**, each with its own model, listing page and detail page
- **User accounts:** sign up and log in with hashed passwords (Django's password hashers)
- **Post a listing** with title, description, price and images
- **Moderation:** new car and real-estate listings are saved as unapproved; moderators review them before they go live
- **Search** across listings
- Session-based authentication

## Tech Stack

- **Backend:** Python, Django 5
- **Database:** MySQL
- **Frontend:** Django templates, HTML, CSS, JavaScript
- **Images:** Pillow (`ImageField` uploads)

## Getting Started

### Prerequisites
- Python 3.12+
- MySQL 8+

### Setup

```bash
git clone https://github.com/habibmustapha/Buybay.git
cd Buybay

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env              # fill in your own values
```

Create the database, then export the variables from `.env` (or set them in your shell) and run:

```bash
mysql -u root -p -e "CREATE DATABASE buybay CHARACTER SET utf8mb4;"
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000.

### Configuration

All secrets are read from environment variables — nothing sensitive is stored in the code.

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django secret key |
| `DJANGO_DEBUG` | `True` for local development |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated host names |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | MySQL connection |
| `DB_ENGINE=sqlite` | Optional: use a local SQLite file instead of MySQL (used by CI) |

## Project Structure

```text
Buybay/
├── buybay/              # Project settings, root URLs, WSGI/ASGI
├── buybay_logic/        # Main app
│   ├── models.py        # Client + one model per listing category
│   ├── views.py         # Pages, auth, posting, moderation
│   ├── forms.py
│   ├── urls.py
│   ├── templates/
│   ├── static/
│   └── migrations/
├── manage.py
└── requirements.txt
```

## What I'd Improve Next

- Replace the custom `Client` model with Django's built-in `User` model and auth views
- Use a proper moderator role/permission instead of the email-domain check
- Merge the per-category models into one `Listing` model with a category field
- Add tests and deploy a live demo

## Author

**Habib Mustapha** — [GitHub](https://github.com/habibmustapha)
