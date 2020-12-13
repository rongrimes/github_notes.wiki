# Python Virtual Environments: venv, virtualenv
  * [venv](#python-virtual-environment-venv)
  * [virtualenv](#python-virtual-environment-virtualenv)
***
## Python Virtual Environment: virtualenv
### What
These notes are taken from the [udemy](https://www.udemy.com/) course [Django 2.2 & Python | The Ultimate Web Development Bootcamp](https://www.udemy.com/course/the-ultimate-beginners-guide-to-django-django-2-python-web-dev-website/learn/lecture/9517094#notes).

### Install
`pip3 install virtualenv`

### Create virtual environment
`virtualenv myvenv`  
 &nbsp; &nbsp; &nbsp; ... where `myvenv` is the virtual environment I'm creating.

### Activation
`source myvenv/bin/activate`

### Exit virtual environment (deactivate)
`deactivate`

***
***
## Python Virtual Environment: venv
### What
These notes are taken from the [Django Overview pdf](https://vicpimakers.ca/wp-content/uploads/2020/05/django-overview.pdf) by the [Victoria PiMakers](https://vicpimakers.ca/).

### Install
`sudo apt-get install python3-venv`

### Create virtual environment
`python3.7 -m venv .venv`  
 &nbsp; &nbsp; &nbsp; ... where `.venv` is the virtual environment I'm creating.

### Activation
`source .venv/bin/activate`

### Exit virtual environment (deactivate)
`deactivate`