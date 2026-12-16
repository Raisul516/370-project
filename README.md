# History Events Platform

**A community website where people share historical events.** Users submit events, an admin reviews them, and other users vote. Approved events earn points, and active contributors become verified.

## What it does

- **Submit an event** with a date, category and source.
- **Admin review**: an admin approves or rejects each submission, with a reason.
- **Points and votes**: an approved event earns its author 100 points. Upvotes and downvotes raise or lower an event's points.
- **Verified users**: anyone with 10 approved events is verified automatically.
- **Browse and search** by keyword or category.
- **Notifications** when an event is approved, a user is verified, or points are awarded.
- **Profiles** showing each user's points and contributions.

## Tech stack

Python, Django, MySQL, HTML/CSS templates

## Run it locally

Needs Python and MySQL.

```
pip install django mysqlclient
```

Create a MySQL database named `history` (the connection details are in `myproject1/settings.py`), then:

```
python manage.py migrate
python manage.py createsuperuser      # your admin account
python manage.py runserver            # http://127.0.0.1:8000
```

University course project. Raisul Islam, [GitHub](https://github.com/Raisul516)
