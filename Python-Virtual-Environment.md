# Python Virtual Environment: virtualenv
## Contents
1. [git/github: Guidlelines for registering and maintaining a project](#gitgithub-guidlelines-for-registering-and-maintaining-a-project)
1. [wiki: github Wiki Markup Cheatsheet](../../github_notes/wiki#github-wiki-markup-cheatsheet)
1. [Using a Python Virtual Environment](Python-Virtual-Environment)
1. [Building a Django project](DjangoProject)

***
## What
These notes are taken from the [udemy](https://www.udemy.com/) course [Django 2.2 & Python | The Ultimate Web Development Bootcamp](https://www.udemy.com/course/the-ultimate-beginners-guide-to-django-django-2-python-web-dev-website/learn/lecture/9517094#notes).

_**venv**_: see [Python docs](https://docs.python.org/3/library/venv.html#module-venv) for notes on using _venv_ as a Python virtual environment.



## Install
`pip3 install virtualenv`

## Create virtual environment
`virtualenv myvenv`  
 &nbsp; &nbsp; &nbsp; ... where `myvenv` is the virtual environment I'm creating.

## Activation
`source myvenv/bin/activate`

## Exit virtual environment (deactivate)
`deactivate`