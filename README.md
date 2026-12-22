# Inventory Management System (Django + SQL)

Features: products, categories, suppliers, stock in/out log with automatic quantity updates,
oversell protection, low-stock alerts, dashboard with inventory value, search/filter, login, admin.

## Setup
```
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Open http://127.0.0.1:8000/ and log in. Admin panel: /admin/
Run tests: `python manage.py test`

## Database
Uses SQLite (a SQL database) by default. To use MySQL or PostgreSQL, change `DATABASES`
in `config/settings.py`, e.g. MySQL:
```
DATABASES = {"default": {"ENGINE": "django.db.backends.mysql", "NAME": "inventory_db",
  "USER": "root", "PASSWORD": "yourpassword", "HOST": "localhost", "PORT": "3306"}}
```
then `pip install mysqlclient` and run `python manage.py migrate`.
