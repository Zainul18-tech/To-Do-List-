# Daylist

A simple Django-served to-do list. Tasks are saved in the current browser's local storage; the app does not configure or use a database.

## Run locally

From this directory:

```powershell
python manage.py runserver
```

Open <http://127.0.0.1:8000/> in your browser. Tasks are stored separately in each browser and remain there after the server restarts.
