# Python Virtual Environments: venv, virtualenv
  * [venv](#python-virtual-environment-venv) (preferred)
  * [virtualenv](#python-virtual-environment-virtualenv) (deprecated)
***
## Python Virtual Environment: venv
### What
These notes are taken from the [Django Overview pdf](https://vicpimakers.ca/wp-content/uploads/2020/05/django-overview.pdf) by the [Victoria PiMakers](https://vicpimakers.ca/).

### Install
`sudo apt-get install python3-venv`  
(native, should not require installation).

### Create virtual environment
`python -m venv myproject`  
 &nbsp; &nbsp; &nbsp; ... where `myproject` is the virtual environment I'm creating.

### Activation
`source myproject/bin/activate`  
I create an alias in ~/.bash_aliases:
`alias myproject="source myproject/bin/activate"`

### Exit virtual environment (deactivate)
`deactivate`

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
## Carrying a Virtual environment from one platform to another using github
On the development (first) server (in the top directory of the project, and in the virtual environment):
1. `pip freeze > requirements.txt`
1. Add to git tracking (`git add requirements.txt`, _commit_, _push_)

On the deployment (second) server
1. `git pull origin master` - loads `requirements.txt`
1. `pip install —r requirements.txt` - build the environment.

