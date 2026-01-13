# Todo-APP

TaskMaster is a simple and clean **To-Do List web application** built with **Flask** and **SQLAlchemy**.  
It allows users to create, view, update, and delete tasks through a minimal and user-friendly interface.

---

## Features

- Add new tasks
- View all tasks
- Update existing tasks
- Delete tasks
- Tasks ordered by creation date

---

## How to run

1. Install virtual env
```bash
$ pip install virtualenv
```
2. Open a terminal in the project root directory and run
```bash
$ virtualenv env
```
3. Run the command
```bash
$ .\env\Scripts\activate
```
4. Install the dependencies
```bash
$ (env) pip install flask flask-sqlalchemy
```
5. Create the data base
```bash
$ (env) python
>>> from app import app, db
>>> with app.app_context():
>>>     db.create_all()
>>> exit()
```
5. Run the app
```bash
$ (env) python app.py
```

 

