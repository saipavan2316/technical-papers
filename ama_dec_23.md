# JavaScript, Django, SQL, Python, and Web Fundamentals

## 1. What is `querySelector()` in JavaScript?

`querySelector()` is a JavaScript DOM method used to select the **first
HTML element** that matches a CSS selector.

**Example:**

``` javascript
const heading = document.querySelector("h1");
const button = document.querySelector("#submit-button");
const firstItem = document.querySelector(".item");
```

-   `"h1"` selects the first `<h1>` element.
-   `"#submit-button"` selects the element with that ID.
-   `".item"` selects the first element with that class.

If no matching element is found, it returns `null`.

## 2. How do you create a superuser in Django?

A superuser is an administrator account with permission to access and
manage everything in the Django admin site.

Run this command from the directory containing `manage.py`:

``` bash
python manage.py createsuperuser
```

Django prompts you for a username, email address (depending on the user
model), and password. After creating the account, start the server:

``` bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/admin/` and sign in with the superuser
credentials.

## 3. What is `SELECT *` in SQL?

`SELECT` retrieves data from a database table. The `*` symbol means
**all columns**.

**Example:**

``` sql
SELECT * FROM employees;
```

This returns every column for every row in the `employees` table.

To retrieve only particular columns, specify their names:

``` sql
SELECT name, salary FROM employees;
```

## 4. What are some applications of Django?

Django is a Python web framework used to build web applications quickly
and securely.

Common applications include:

-   E-commerce websites
-   Content management systems (CMS)
-   Social networking platforms
-   News and blogging websites
-   Online learning platforms
-   Booking and reservation systems
-   REST APIs and backend services
-   Data-driven dashboards

## 5. What is an app in Django?

A Django **project** is the overall website or application
configuration. A Django **app** is a module inside the project that
handles a specific feature or responsibility.

For example, an e-commerce project might contain:

-   `users` --- registration and authentication
-   `products` --- product information
-   `cart` --- shopping cart functionality
-   `orders` --- order management

Create an app using:

``` bash
python manage.py startapp app_name
```

After creating it, add the app to `INSTALLED_APPS` in the project's
`settings.py` when you want Django to include it.

## 6. What are the different parts of HTTP?

HTTP (Hypertext Transfer Protocol) is the protocol used for
communication between clients and web servers.

An HTTP message has a start line, headers, a blank line, and optionally
a body.

**HTTP request:** - **Request line:** Contains the method, path, and
HTTP version. Example: `GET /products/ HTTP/1.1` - **Headers:** Provide
additional information, such as the host, content type, and
authorization. - **Body (optional):** Contains data sent to the server,
commonly with methods such as `POST` and `PUT`.

**HTTP response:** - **Status line:** Contains the HTTP version, status
code, and status text. Example: `HTTP/1.1 200 OK` - **Headers:** Provide
information about the response. - **Body (optional):** Contains the
returned content, such as HTML or JSON.

## 7. What is file handling in programming?

File handling is the process of creating, opening, reading, writing,
appending to, and closing files using a program.

In Python, the `open()` function is commonly used.

**Example:**

``` python
# Write to a file
with open("notes.txt", "w") as file:
    file.write("Learning Python file handling")

# Read from a file
with open("notes.txt", "r") as file:
    content = file.read()
    print(content)
```

Common file modes: - `r` --- read - `w` --- write (creates or overwrites
a file) - `a` --- append - `x` --- create a new file, failing if it
already exists

Using `with` automatically closes the file when the block finishes.

## 8. What command is used to run a Django project?

From the directory containing `manage.py`, run:

``` bash
python manage.py runserver
```

By default, Django starts its development server at
`http://127.0.0.1:8000/`.

To use a different port:

``` bash
python manage.py runserver 8080
```

The `runserver` command is intended for development, not production
deployment.

## 9. What is the difference between `makemigrations` and `migrate` in Django?

Both commands are related to Django's database migration system, but
they do different jobs.

-   **`makemigrations`** detects changes made to Django models and
    creates migration files describing those changes.
-   **`migrate`** applies those migration files to the database,
    creating or updating database tables and other schema structures.

**Typical workflow:**

``` bash
python manage.py makemigrations
python manage.py migrate
```

In short: `makemigrations` creates the migration instructions; `migrate`
applies them to the database.

## 10. Which database is used in Django?

Django uses **SQLite by default** when a new project is created.
However, it supports several databases, including:

-   SQLite
-   PostgreSQL
-   MySQL
-   Oracle

The database connection is configured in the `DATABASES` setting in
`settings.py`. Django's ORM provides a consistent way to work with
supported databases.

## 11. What is `render()` in Django?

`render()` is a Django shortcut used in a view to combine a template
with a context dictionary and return the resulting HTML as an
`HttpResponse`.

**Example:**

``` python
from django.shortcuts import render

def home(request):
    context = {"name": "Pavan"}
    return render(request, "home.html", context)
```

Here: - `request` is the incoming HTTP request. - `"home.html"` is the
template file. - `context` contains data made available to the template.

In the template, the value can be displayed using:

``` html
<h1>Welcome, {{ name }}</h1>
```

## 12. What is variable interpretation in Python?

The phrase **variable interpretation** is not a standard Python term. It
may refer to how Python interprets a variable's name and value.

In Python, a variable is a name that refers to an object. Python
determines the object's type at runtime, so you do not need to declare
the type explicitly.

**Example:**

``` python
value = 10
print(type(value))  # <class 'int'>

value = "Hello"
print(type(value))  # <class 'str'>
```

The same variable name can refer to objects of different types at
different times. This is an example of Python's dynamic typing.

## 13. What is the difference between an API and a REST API?

An **API (Application Programming Interface)** is a general way for
software systems or components to communicate with each other. An API
can follow many different designs and protocols.

A **REST API** is a type of API that follows REST (Representational
State Transfer) architectural principles. REST APIs commonly use HTTP
methods to work with resources.

For example: - `GET /products/` --- retrieve products -
`POST /products/` --- create a product - `PUT /products/1/` --- replace
or update a product - `DELETE /products/1/` --- delete a product

**Key distinction:** Every REST API is an API, but not every API is a
REST API.

## 14. What is ORM?

ORM stands for **Object-Relational Mapping**. It is a technique that
lets developers interact with relational database tables using
programming-language objects instead of writing SQL for every operation.

Django provides a built-in ORM.

**Example using Django ORM:**

``` python
# Retrieve all products
products = Product.objects.all()

# Retrieve one product by ID
product = Product.objects.get(id=1)

# Create a product
Product.objects.create(name="Laptop", price=50000)
```

The ORM translates these operations into database queries.

**Benefits:** - Reduces the need to write SQL manually. - Makes database
operations easier to express in Python. - Helps work with supported
databases through a consistent interface. - Supports relationships
between models, filtering, and aggregation.

------------------------------------------------------------------------

## Quick Revision

  -----------------------------------------------------------------------
  Concept                             Remember
  ----------------------------------- -----------------------------------
  `querySelector()`                   Selects the first element matching
                                      a CSS selector

  Django superuser                    Created with `createsuperuser`

  `SELECT *`                          Retrieves all columns

  Django app                          A module responsible for a specific
                                      feature

  HTTP                                Defines request and response
                                      message formats

  File handling                       Reading and writing files in a
                                      program

  `runserver`                         Starts Django's development server

  `makemigrations`                    Creates migration files

  `migrate`                           Applies migrations to the database

  Django default database             SQLite

  `render()`                          Renders a template with context and
                                      returns an HTTP response

  Dynamic typing                      Python determines object types at
                                      runtime

  REST API                            An API designed around REST
                                      principles

  ORM                                 Maps database tables and rows to
                                      programming objects
  -----------------------------------------------------------------------
