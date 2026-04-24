# Estructura del proyecto

```text
automatas/
├── manage.py
├── requirements.txt
├── db.sqlite3
├── automatasproject/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── lexer/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── lexer.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── templates/
│   └── lexer/
│       └── index.html
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── script.js
```

# Cómo iniciar el proyecto

```powershell
cd c:\Users\moise\OneDrive\Desktop\automatas
pip install -r requirements.txt
python manage.py migrate --run-syncdb
python manage.py runserver
```

Abre luego:

```text
http://localhost:8000/
```