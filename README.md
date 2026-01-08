# Todo App (Django + React)

A simple full-stack Todo application built with Django REST Framework and React.


## Tech Stack

* Backend: Django, Django REST Framework
* Frontend: React
* Database: MySQL


## Backend Setup

cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver


Backend runs at:


http://127.0.0.1:8000




## API Endpoints

* GET /api/todos/
* POST /api/todos/
* PUT /api/todos/<id>/
* DELETE /api/todos/<id>/



