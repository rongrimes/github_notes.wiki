# Deploying Django
These notes indicate how to deploy on an external server - in this case the course uses [Digital Ocean](https://www.digitalocean.com)

## Notes on creating a Django server at Digital Ocean
* See [How To Set Up Django with Postgres, Nginx, and Gunicorn on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04)

***
## Carrying Virtual environment across from the Development server
On the development server (in the top directory of the project, and in the virtual environment):
1. `pip freeze > requirements.txt`
1. Add to git tracking (`git add requirements.txt`, _commit_, _push_)
1. Pull to deployment server (`git pull origin master`) - loads `requirements.txt`
1. Build environment: `pip install —r requirements.txt`

***
## Setting up the production server
Follow notes as on the development server:
1. Create [superuser](https://github.com/rongrimes/github_notes/wiki/Django-Project#create-superuser-if-required) for _postgresdb_.
1. Collect [static files](https://github.com/rongrimes/github_notes/wiki/Django-Project#install-changes)
1. Open the firewall: `sudo ufw allow 8000`
1. Start the webserver: `python manage.py runserver 0:8000`
1. Send http request to server at  port 8000 (example: `http://12.34.56.78:8000`)
1. Visit admin part:  `https://12.34.56.78:8000/admin`

***
## Running Gunicorn
1. `pip install gunicorn`
1. `pip freeze > requirements.txt`
1. `gunicorn --bind 0.0.0.0:8000 proj.wsgi`  
. _proj_ is the internal name of the project  
. example: folder structure might be: `test-proj/test/...`. Here `proj` name is: `test`.  
1. Test the server (`http://...`). (Likely that static content might not appear... OK for now!))

### systemctl files for running Gunicorn
1. Build ['/etc/systemd/system/gunicorn.service'](Build-gunicorn.service-file)
1. Start gunicorn:  
`sudo systemctl start gunicorn`  
`sudo systemctl enable gunicorn`
1. Get gunicorn status: `sudo systemctl status gunicorn` (should look good!)
1. Check existence of file: `~/proj-proj/project.sock` (created by gunicorn, I guess).

### Alternatively:
* Follow _Gunicorn_ content in [How To Set Up Django with Postgres, Nginx, and Gunicorn on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04)


## Conf‌igure Nginx to Proxy Pass to Gunicorn
[from [How To Set Up Django with Postgres, Nginx, and Gunicorn on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04)]

Create: /etc/nginx/sites-available/project

```
server {

  listen 80;
  server xx.xx.xx.xx;
  location = /favicon.ico { access_log off; log_not_found off; }
  location /static/ {
    root /home/myuser/proj-proj/:
  }
  location / { 
    include proxy_params;
  proxy_pass http://unix:/home/myuser/myproject-proj/myproject.sock;
  }
}
```

1. `sudo ln -s /etc/nginx/sites—available/myproject /etc/nginx/sites—enabled`
1. `sudo nginx —t`
1. `sudo systemctl restart nginx`
1. `sudo sfw delete allow 8000`
1. `sudo ufw allow 'Nginx Full'`

### Reset debug flag
1. Edit local_settings.py.
1. Add line at end of file:   
`DEBUG = False`
1. Restart gunicorn:  
`sudo systemctl restart gunicorn`
1. Restart: `sudo nginx —t && sudo systemctl restart nginx`


