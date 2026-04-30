---
aliases: 5c7b4edb-f17f-452e-9a66-369fd856cf67
modified: 2025-12-15 12:43:52
---
virtual environment - sand boxes your projects so it doesn't interfere or run in the global system
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Get-ExecutionPolicy -List

#### Virtual Environment Libraries
- python dotenv : reads environment variables
- virtual environment package is included by default in python
- there is also pipenv ( different class)

#### Setting up Virtual Enviroment

- py -m venv venv
- venv\scripts\activate
- to set up a requirements folder: pip freeze > requirements.txt
    - to install dependencies → pip install -r requirements.txt
- to reinstall requirements →pip install -r requirements.txt
- If in developer mode, rather than production, allows instant update of pages upon changing

### Setting up Flask route, config, requirements.txt, [**init.py](http://init.py) and .flaskenv**

route, config, requirements.txt, [**init.py](http://init.py) and .flaskenv, tempalte sdirectory, static directory,**