# Django Notes

A simple reference for the Django concepts and commands I have learned.

## 1. Django Project Structure

-   **Project:** The main configuration for the website.
-   **App:** A feature or section of the website, such as `polls` or
    `ipl`.
-   `manage.py`: Runs Django management commands.
-   `settings.py`: Project settings and installed apps.
-   `urls.py`: Maps URL paths to views.
-   `models.py`: Defines database tables using Python classes.
-   `views.py`: Handles requests and returns responses.
-   `templates/`: Stores HTML files.
-   `static/`: Stores CSS, JavaScript, and images.

Django follows the **MVT pattern**:

-   **Model:** Handles data and database structure.
-   **View:** Handles application logic and prepares the response.
-   **Template:** Displays the response as HTML.

## 2. Models and Fields

A model is a Python class that represents a database table. Each model
field usually represents a column.

``` python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
    joined_on = models.DateField()
```

Common fields:

-   `CharField`: Short text.
-   `TextField`: Longer text.
-   `IntegerField`: Whole numbers.
-   `DateField`: Date.
-   `DateTimeField`: Date and time.
-   `BooleanField`: True or false.
-   `ForeignKey`: Many-to-one relationship.
-   `OneToOneField`: One-to-one relationship.
-   `ManyToManyField`: Many-to-many relationship.

## 3. Model Relationships

A `ForeignKey` connects one model to another.

Example: one match has many deliveries. Each delivery belongs to one
match.

``` python
class Match(models.Model):
    season = models.IntegerField()

class Delivery(models.Model):
    match = models.ForeignKey(
        Match,
        on_delete=models.CASCADE,
        related_name="deliveries"
    )
    batsman_runs = models.IntegerField()
```

-   The foreign key is stored in the `Delivery` table.
-   `on_delete=models.CASCADE` means deliveries are deleted when their
    related match is deleted.
-   `related_name="deliveries"` allows access from a match using
    `match.deliveries.all()`.

## 4. Migrations

Migrations apply model changes to the database.

``` bash
python manage.py makemigrations
python manage.py migrate
python manage.py showmigrations
```

-   `makemigrations`: Creates migration files based on model changes.
-   `migrate`: Applies migrations to the database.
-   `showmigrations`: Shows which migrations have been applied.

Think of `makemigrations` as preparing the database change and `migrate`
as applying it.

## 5. Django ORM Queries

The ORM lets us work with database records using Python instead of
writing SQL for every query.

``` python
# Get all students
Student.objects.all()

# Get one student
Student.objects.get(id=1)

# Filter records
Student.objects.filter(age=21)

# Sort records
Student.objects.order_by("-age")

# Count records
Student.objects.count()

# Get selected fields
Student.objects.values("name", "age")
```

Useful ORM methods:

-   `all()`: Returns all records.
-   `filter()`: Returns records matching conditions.
-   `get()`: Returns one matching record; raises an error if none or
    multiple are found.
-   `exclude()`: Returns records that do not match a condition.
-   `order_by()`: Sorts records.
-   `values()`: Returns selected fields as dictionaries.
-   `annotate()`: Adds calculated values to each result.
-   `aggregate()`: Calculates a result across a queryset.

Example: count matches in each season.

``` python
from django.db.models import Count

data = (
    Match.objects
    .values("season")
    .annotate(total_matches=Count("id"))
    .order_by("season")
)
```

This groups matches by season and counts the matches in each group.

## 6. Views

A view receives an HTTP request and returns an HTTP response.

``` python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Welcome to Django!")
```

A view can also return JSON:

``` python
from django.http import JsonResponse

def student_data(request):
    data = {"name": "Sai", "age": 23}
    return JsonResponse(data)
```

For a list or other non-dictionary JSON data, use `safe=False`:

``` python
return JsonResponse(data, safe=False)
```

## 7. URLs and Routing

URLs connect browser paths to views.

In an app's `urls.py`:

``` python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.home, name="home"),
]
```

In the project's `urls.py`, include the app's URL patterns:

``` python
from django.urls import path, include

urlpatterns = [
    path("", include("polls.urls")),
]
```

`include()` passes URL matching to the app's `urls.py`.

## 8. Templates

Templates contain HTML and can display data sent by a view.

View:

``` python
from django.shortcuts import render

def home(request):
    context = {"username": "Sai"}
    return render(request, "home.html", context)
```

Template (`home.html`):

``` html
<h1>Welcome, {{ username }}</h1>
```

Useful template syntax:

-   `{{ variable }}`: Displays a value.
-   `{% for item in items %}`: Loops through items.
-   `{% if condition %}`: Checks a condition.
-   `{% url 'app_name:view_name' value %}`: Builds a URL using a named
    route.

## 9. Static Files

Static files include CSS, JavaScript, and images.

In a template:

``` html
{% load static %}
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

Keep static files in an app's `static/` directory and configure
`STATIC_URL` in project settings.

## 10. Transactions

`transaction.atomic()` makes a group of database operations behave as
one transaction.

``` python
from django.db import transaction

with transaction.atomic():
    # Perform related database operations here
    pass
```

If an error occurs inside the block, Django rolls back the database
changes made in that transaction. This is useful when importing related
data from CSV files.

## 11. Management Commands

Django supports custom commands, which are useful for tasks such as
importing data.

A custom command is usually placed here:

``` text
your_app/
    management/
        commands/
            import_data.py
```

Run it with:

``` bash
python manage.py import_data
```

## 12. Useful Django Commands

``` bash
# Create a project
django-admin startproject project_name

# Create an app
python manage.py startapp app_name

# Start the development server
python manage.py runserver

# Create migration files
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Open the Django shell
python manage.py shell

# Create an admin user
python manage.py createsuperuser

# Run tests
python manage.py test
```

------------------------------------------------------------------------

**Practice tip:** Build small features and test the ORM queries in
`python manage.py shell`. Reading a query and predicting its result is a
good way to understand Django ORM.
