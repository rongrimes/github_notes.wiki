# Django Project

This file describes the steps to build a django project and is a set of "cheat" notes to save my poor ailing memory cells.

Main sources:
* [Django & Python | The Ultimate Web Development Bootcamp](https://www.udemy.com/course/the-ultimate-beginners-guide-to-django-django-2-python-web-dev-website/) from [Udemy](https://www.udemy.com/) (December 2020)

***

## Python/Django Virtual Environments
See [Python Virtual Environment](Python-Virtual-Environment)

***

## Django Installation
`pip3 install django`  

Can install as:
`pip3 install django==2.0.*`

***

## New Project
`django-admin startproject myname`

***
## Fix Migrations
`python manage.py migrate`
***

## Start server
`python3 manage.py runserver 0:8000`  for all sites.
Will need to edit `settings.py` to allow any foreign hosts.
***
## Edit urls.py files to add pages

## Create _template_ files for web pages
Use _**form**_ pages for input.
```
<h1>Word Count</h1>
<!--form action="count"-->
<a href={% url 'about' %}>About</a>
<br/><br/>
<form action="{% url 'mycount' %}">
        <textarea cols="40" rows="10" name="fulltext"></textarea>
        <br/>
        <input type="submit" value="Count!">
</form>
```
Reply with `count.html`.
***
## Create django apps
`python manage.py startapp app1`
 &nbsp; &nbsp; &nbsp; ... where app1, app2 are apps to be created.

***
## Create _model_ files for web pages
A model is the "layout" for an app.  
See `models.py` in the apps folder.  
Use for data values...  
```
from django.db import models
class Job(models.Model):
   image = models.ImmageField(upload_to=")
```
See [Model f‌ield reference](https://docs.djangoproject.com) for field types in Django project.

***  
