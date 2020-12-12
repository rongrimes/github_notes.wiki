# Django Project
## Contents
1. [git/github: Guidlelines for registering and maintaining a project](#gitgithub-guidlelines-for-registering-and-maintaining-a-project)
1. [wiki: github Wiki Markup Cheatsheet](../../github_notes/wiki#github-wiki-markup-cheatsheet)
1. [Using a Python Virtual Environment](Python-Virtual-Environment)
1. [Building a Django project](DjangoProject)

***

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

## Start server
`python3 manage.py runserver 0:8000`  for all sites.
Will need to edit `settings.py` to allow any foreign hosts.

***