This file describes the steps to build a django project and is a set of "cheat" notes to save my poor ailing memory cells.

Main sources:
* [Django & Python | The Ultimate Web Development Bootcamp](https://www.udemy.com/course/the-ultimate-beginners-guide-to-django-django-2-python-web-dev-website/) from [Udemy](https://www.udemy.com/) (December 2020)
* [Github files for the course](https://github.com/zappycode/portfolio-project)
***

## Case Study (TL;DR version)
See [Django Case Study - ProductHunt](Django-Case-Study-ProductHunt)
***

## Install Python (+Django) Virtual Environment
See [Python Virtual Environment](Python-Virtual-Environment)
***

## Django Installation
This section presumes we're in a virtual environment.
 
`pip install django`  
Can install as:  
`pip install django==2.2.*`

Add the Python Imaging Library for image processing capabilities:  
`pip install Pillow`

Linker between postgres and django:  
`pip install psycopg2-binary`
***

## Create a new project
`django-admin startproject myname`
***

## Fix Migrations
`python manage.py migrate`
***

## Prepare server: settings.py notes
### settings.py
`settings.py`: Edit  to allow any foreign hosts in ALLOWED_HOSTS:  
`ALLOWED_HOSTS = ["localhost", "192.168.1.88"]`    - adjust IP address(es)

#### Media, Static files

Locate "site wide" static files in:  
`proj/static/...`

Locate application static files in:  
`proj/app/static/...`

For app static files, add at end of `settings.py`:
```
STATICFILES_DIRS = [
os.path.join(BASE_DIR, 'app/static/')
]

STATIC_ROOT = os.path.join(BASE_DIR, 'static')
STATIC_URL = '/static/'     # widely used dir name.

MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
MEDIA_URL = '/media/'     # widely used dir name.
```

#### Security Considerations
 * ```settings.py``` contains passwords and stuff.
 * The file settings.py contains stuff that can appear on _github_ - that is development stuff only and is OK to be public.
 * Have a deployment site file called: ```local_settings.py```, and add the following to ```settings.py```
```
try:
    from .local_settings import *
except ImportError:
    pass
```
In effect, ```local_settings.py``` has the secret variables and overwrites what is found in ```settings.py```

### Create Superuser
`python manage.py createsuperuser`  

### collectstatic
After the change in static files, run:  
```python manage.py collectstatic```

This command copies static files into the BASE_DIR (`proj/static`). [Not clear as to the value of this...]

### Start server
`python3 manage.py runserver 0:8000`  for all sites.

See output at: `https://192.168.x.x:8000`

***

# Building Pages and Apps
## Edit urls.py files to add pages
```
from . import hello
urlpatterns = [
#   path('admin/', admin.site.urls),
    path('', hello.hello, name="home"),
    path('home/', hello.hello, name="home"),
    path('count/', hello.count, name="mycount"),
    path('about/', hello.about, name="about"),
]
```
where:  
[**hello**](hello.py): python program with entry points.
***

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
 &nbsp; &nbsp; &nbsp; ... where app1 is the app to be created.

***
## Create _model_ files for web pages
A model is the database "layout" for an app.  
See `models.py` in the apps folder (`jobs`).  
Use for data values...  
```
from django.db import models
class Job(models.Model):
   image = models.ImageField(upload_to='images/')
   summary = models.CharField(max_1ength=200)
```
See [Model f‌ield reference](https://docs.djangoproject.com) for field types in Django project.

***
## Update settings.py
In INSTALLED_APPS, add new app name (job)
```
INSTALLED_APPS = [
'jobs.apps.JobsConfig', # new line: <app>.apps.<new-config-pgm>
'django.contrib.admin',
'django.contrib.auth',
```

When makemigrations gets run, <app>/apps.py is updated to include the class <app><Config> [first letter capitalized, e.g. BlogConfig]. This config class & the name in settings.py must match. If not matching, either location can be updated to have the two values match.
***
## Update new app/model
`python manage.py makemigrations`  
`python manage.py migrate`  

***
## admin update
In <app>/admin.py (e.g. jobs/admin.py), add:
```
from django.contrib import admin

# Register your models here.
from .models import Job
admin.site.register(Job)
```

To see, use URL: `https://192.168.x.x:8000/admin`
***
# Make Media files visible
Edit `urls.py`:
```
urlpatterns = [
path('admin/', admin.site.urls),
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```
... and add ...
```
from django.conf import settings  # imports MEDIA_URL, MEDIA_ROOT from my settings.py file
from django.conf.urls.static import static
```
***
# Install and Prep Postgres
For Raspberry Pi installation, see: [How to Install PostgreSQL on Raspberry Pi](https://manjaro.site/how-to-install-postgresql-on-raspberry-pi/)

In general (for Ubuntu/Debian/Raspberry Pi):
```
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
sudo -u postgres psql
```

## Note:
Install a linker between postgres and django (if not already done):  
`pip install psycopg2-binary`
***

## Check installation
List users:
`postgres=# \du` to list users.

## Set password
`postgres=# \password postgres`

## Create Database (1 per project)
`postgres=# CREATE DATABASE portfoliodb;`

## List databases
`postgres=# \l`

All done; exit the database:  
`postgres=# \q`
***

# Update Database section in settings.py
```
DATABASES = {
    'default': {
#       'ENGINE': 'django.db.backends.sqlite3',
#       'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'portfoliodb',
        'USER': 'postgres',
        'PASSWORD': 'frog1234',
        'HOST': 'localhost',
        'POST': '5432',
    }
}
```
Run migrate:  
`python manage.py migrate` (`makemigrations` unnecessary since no new code)

***
***
# Building output
## Build a Home page
1. Use `views.py`. Generally, use \<proj\>/app/views.py.
```
from django.shortcuts import render
from .models import Job    # (Job, jobs) is an (example) class in models.py

def home(request):
    jobs = Job.objects
    return render(request, 'jobs/home.html', {"jobs":jobs})
```
home.html:
1. Create directory: \<app\>/templates/<app>/.
1. Create `home.html` (file name is illustrative only & can be any name).
```
<head></head>
<body>
{% for job in jobs %}
<p>
{% job.summary %}<br/>
<img src="{{ job.image.url }}" /> 
%} 
{% endfor %}
</body>
```

Note:
1. The "templates engine" knows to look through the apps for templates directories, and looks for html files in these directories. Hence the redundant <app> name is useful in the tree structure.
1. This html file is a template file and uses template metalanguage (`{{ }}`, `{% %}` etc.)
1. The Django class builds files here using [Bootstrap](https://getbootstrap.com/) sample files. (It was a very heuristic approach and not worth documenting.)

### Template Values
`{% url 'home' %}` : creates link to home site  
`{% static 'file.jpg' %}` : retrieves a static file

## Edit \<proj\>/\<proj\>/urls.py
Add:
```
import <app>.views
urlpatterns = [ I
    path('admin/', admin.site.urls),
    path(", <app>.views.home, name='home"),  # << add this line, where .home is a function in `views.py`.
     ]
```

***
## Chaining urls.py

Chain `/proj/proj/urls.py` to app `/proj/app/urls.py` with:
```
from django.urls import path, include             # append "include"
...
from
urlpatterns = [
    path('admin/', admin.site.urls),
    path(", jobs.views.home, name='home'),
    path('blog/', include('blog.urls')),   # <<< chain with this line
     ]
```
... then:
1. Copy `/proj/proj/urls.py` to app `/proj/app/urls.py`
1. Edit `/proj/app/urls.py` to look like:
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.allblogs, name='allblogs'),
     ]
```

#### Note: `/proj/app/views.py` appears as:
```
from django.shortcuts import render
def allblogs(request):
    return render(request, 'blog/allblogs.html')   # this file lives at: /proj/app/templates/app/*.html
```
***
### Note: Remove `favicon.ico not found` message in `manage.py runserver`
Add to /proj/proj/urls.py
```
from django.http import HttpResponse

def okay(request):
    return HttpResponse('pretend-binary-data-here', content_type='image/jpeg')

urlpatterns = [
    path('favicon.ico', okay),
    ...
] 
``` 
ref: [WARNING Not Found: /favicon.ico](https://stackoverflow.com/questions/9371378/warning-not-found-favicon-ico) - see answer by Ryan Dines
***
### Further processing in `models.py`
In models.py, in `class Blog` add:
```
def __str__(self)
    return self.title # returns .title as object name

def summary(self)
    return self.body[:100] # returns 1st 100 chars (or fewer)
```
Use in home.html
```
{{ blog.summary }}
```
***
### Adding subsequent pages after the first page
This code enables the django app to respond to a url of the form:  
 &nbsp; &nbsp; &nbsp; `https://host/blog/1`   (where 1, 2, 3... is a key to retrieve the blog record.)
  
In `proj/app/urls.py`, add (along the lines of):
```
   path('<int:blog_id>/'/, views.detail, name:'detail') ,
```
Then in proj/app/views.py, add:
```
from django.shortcuts import render, get_object_or_404    # add get_object...

def detail(request, blog_id):                            # it appears "blog_id" must match name in the path statement 
    detailblog = get_object_or_404(Blog, pk=blog_id)     # pk is the public key to retrieve the desired object
    return render(request, 'blog/detail.htm1', {'blog':detailblog})
```
... and render detailblog in `proj/app/templates/app/detail.html`  (app = "blog" in this example).
***
### Editing template files to access static files
At the top of a template file, add:
```
<!doctype html>
<htm1 lang=”en”>
{% load staticfiles %}  <!-- <<<<< add this line -->
<head>
...
```
To access static files, use the expression:
```
<a c1ass="nav—item" href='{% static "myfile.txt" %}'>Resume</a>
```

HTML: Use url link with object to get lower level items:
```
<a href="{% url 'detail' blog.id %}"><h3>{{ blog.title }}</h3></a>   # where detail and blog are example objects.
``` 

*** 

## Deploying Django code
See [Deploying Django](Deploying-Django)

***