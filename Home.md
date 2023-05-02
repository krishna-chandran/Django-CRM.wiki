Welcome to the Django-CRM wiki!

Installation and App setup
`python -m venv virt`
`source virt/bin/activate`
`pip install Django`
`django-admin startproject dcrm`
`cd dcrm`
`python manage.py startapp website`

`Vi ./dcrm/settings.py`
Add website to INSTALLED_APPS variable
`INSTALLED_APPS = [`
   `'django.contrib.admin',`
   `'django.contrib.auth',`
   `'django.contrib.contenttypes',`
   `'django.contrib.sessions',`
   `'django.contrib.messages',`
   `'django.contrib.staticfiles',`
   `'website'`
`]`


`python manage.py migrate`
`python manage.py createsuperuser`
Provide username(admin), email (optional)  and password
`python manage.py runserver`
Hit url http://127.0.0.1:8000/ to do sanity check


Setup git

`git config --global user.name "Krishnakumar Chandran"`
`git config --global user.email "mail2krishnachandran@gmail.com"`
`git config --global push.default matching`
`git config --global alias.co checkout`
`git init`
`git add .`
`git commit -m "Initial commit"`
`git remote add origin https://github.com/krishna-chandran/Django-CRM.git`
`git branch -M main`
`git push -u origin main`

Build base app
`vi ./dcrm/urls.py`

`from django.contrib import admin`
`from django.urls import path, include`


`urlpatterns = [`
   `path('admin/', admin.site.urls),`
   `path('', include('website.urls'))`
`]`

`vi ./website/urls.py`

`from django.urls import path`
`from . import views`


`urlpatterns = [`
   `path('', views.home, name='home' )`
`]`


Create views at views.py
vi ./website/views.py 
`from django.shortcuts import render`


`# Create your views here.`
`def home(request):`
   `return render(request, 'home.html', {})`



For home.html, create it at home.html
`mkdir ./website/templates`
`vi ./website/templates/home.html`

`python manage.py runserver`

Add Bootstrap and Navigation bar
vi ./website/templates/base.html
`<!doctype html>`
`<html lang="en">`
 `<head>`
   `<meta charset="utf-8">`
   `<meta name="viewport" content="width=device-width, initial-scale=1">`
   `<title>Django CRM</title>`
   `<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-KK94CHFLLe+nY2dmCWGMq91rCGa5gtU4mk92HdvYe+M/SXH301p5ILy+dN9+nJOZ" crossorigin="anonymous">`
 `</head>`
 `<body>`
   `{% include 'navbar.html' %}`
   `<div class="container">`
   `{% block content %}`
   `{% endblock %}`
   `</div>`
   `<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha3/dist/js/bootstrap.bundle.min.js" integrity="sha384-ENjdO4Dr2bkBIFxQpeoTz1HIcje39Wm4jDKdf19U8gI4ddQ3GYNS7NTKfAdVQSZe" crossorigin="anonymous"></script>`
 `</body>`
`</html>`

vi ./website/templates/home.html
`{% extends 'base.html' %}`


`{% block content %}`
`<h1>Hello World!</h1>`
`{% endblock %}`

Vi ./website/templates/navbar.html
`<nav class="navbar navbar-expand-lg navbar-dark bg-dark">`
   `<div class="container-fluid">`
     `<a class="navbar-brand" href="{% url 'home' %}">Django CRM</a>`
     `<button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">`
       `<span class="navbar-toggler-icon"></span>`
     `</button>`
     `<div class="collapse navbar-collapse" id="navbarSupportedContent">`
       `<ul class="navbar-nav me-auto mb-2 mb-lg-0">`
         `<li class="nav-item">`
           `<a class="nav-link" href="#">Link</a>`
         `</li>`
       `</ul>`
     `</div>`
   `</div>`
 `</nav>`