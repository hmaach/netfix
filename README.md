# Netfix

Netfix is a Django-based service marketplace that connects customers with companies providing home services like plumbing, painting, electricity, and more.

## Features

* Two types of users: Customers and Companies
* User registration and login
* Companies can create and list services
* Customers can request services
* Filter services by category and view company profiles

---

## Getting Started

> ⚠️ **Important:** You need **Python 3.11** installed on your machine.

### 1. Clone the Repository

```bash
git clone https://learn.zone01oujda.ma/git/hmaach/netfix.git
cd netfix
```

### 2. Set Up a Virtual Environment

```bash
python3.11 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install django==3.1.14
```

### 4. Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Create a Superuser

```bash
python manage.py createsuperuser
```

Follow the prompts to set up an admin account.

### 6. Run the Development Server

```bash
python manage.py runserver
```

Visit [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

---

## Project Structure 📁

```
netfix/
├── manage.py
├── static/          # Static files (CSS, JS, etc.)
│   └── css/
├── templates/       # HTML templates
├── netfix/          # Project settings and URLs
├── users/           # User logic (registration, login, profiles)
├── services/        # Service creation and request logic
├── main/            # Home page, navbar, and general views
```

---

## Django Admin

You can access the admin panel at:

[http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)

Use the superuser credentials you created in step 5.
