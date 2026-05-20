# Django REST API Example

## Set Up

1. Clone the repository
2. Set up the environment:
```
uv sync
```
3. Run migration to create database:
```
uv run manage.py migrate
```
4. Start the server
```
uv run manage.py runserver
```
5. Set up admin user (optional)
```
uv run manage.py createsuperuser
```

## URLs

- Home (will say not found): http://127.0.0.1:8000/
- Users List Endpoint (GET, POST): http://127.0.0.1:8000/api/users/
- Single User Endpoint (GET, PUT, DELETE): http://127.0.0.1:8000/api/users/1/
- Admin Panel: http://127.0.0.1:8000/admin/ 

