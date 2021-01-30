# Deploying Django
These notes indicate how to deploy on an external server - in this case the course uses [Digital Ocean](https://www.digitalocean.com)

## Notes on creating a Django server at Digital Ocean
* See [How To Set Up Django with Postgres, Nginx, and Gunicorn on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04)

## Carrying Virtual environment across
On the development server (in the top directory of the project, and in the virtual environment):
1. `pip freeze > requirements.txt`
1. Add to git tracking (`git add requirements.txt`, _commit_, _push_)
1. Pull to deployment server (`git pull origin master`) - loads `requirements.txt`
1. Build environment: `pip install —r requirements.txt`

## Setting up server
Follow notes as on the development server:
1. Create [superuser](https://github.com/rongrimes/github_notes/wiki/Django-Project#create-superuser-if-required) for _postgresdb_.
1. Collect [static files](https://github.com/rongrimes/github_notes/wiki/Django-Project#install-changes)
1. Open the firewall: `sudo ufw allow 8000`
1. Start the webserver: `python manage.py runserver 0:8000`
1. Send http request to server at  port 8000 (example: `http://12.34.56.78:8000`)
1. Visit admin part:  `https://12.34.56.78:8000/admin`

Then:
* Follow _Gunicorn_ content in [How To Set Up Django with Postgres, Nginx, and Gunicorn on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04)

