
## Overview

This API allows for managing authors, including listing, creating, retrieving, updating, and deleting authors. All API endpoints accept and return JSON data.

--

## 1. List Authors - `GET /api/authors/`

Note: Authentication required to use this method.
### When to use:
This endpoint retrieves a list of all authors in the system.

### How to use:
Send a `GET` request to `/api/authors/`.


### Why to use:
Use this endpoint to get a complete list of authors,  displaying a list of authors on a admin panel

### Request Example:
```bash
GET /api/authors/
```

### Response Example:
```json
{
    "type": "authors",
    "authors": [
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/api/authors/f6268191-5d91-4342-b123-369dec53be0a",
            "author_serial": "f6268191-5d91-4342-b123-369dec53be0a",
            "host": "http://127.0.0.1:8000/api/",
            "displayName": "mia",
            "github": null,
            "profileImage": null,
            "page": "http://localhost/authors/mia"
        },
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/api/authors/09d702a8-6101-4293-aac6-9f7e39a26238",
            "author_serial": "09d702a8-6101-4293-aac6-9f7e39a26238",
            "host": "http://127.0.0.1:8000/api/",
            "displayName": "jack",
            "github": null,
            "profileImage": null,
            "page": "http://localhost/authors/mia"
        }
    ]
}
```

***

## 2. Add an Author - `POST /api/authors/add/`

### When to use:
Use this endpoint to add a new author to the system.

### How to use:
Send a `POST` request to `/api/authors/add/` with the required fields in the request body.

### Why to use:
Use this to create new authors in the system.

### Request Example:
```bash
POST /api/authors/add/
```

### Request Body Example:
```json
{
    "displayName": "New Author",
    "host": "localhost",
    "github": "https://github.com/newauthor",
    "profileImage": "https://image/newauthor", 
    "page": "/authors/newauthor",
    "password": "pass"
}
```

### Response Example:
```json
{
    "message": "Author created successfully",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/09d702a8-6101-4293-aac6-9f7e39a26238",
        "author_serial": "09d702a8-6101-4293-aac6-9f7e39a26238",
        "host": "localhost",
        "displayName": "New Author",
        "github": "https://github.com/newauthor",
        "profileImage": "/static/avatar.png",
        "page": "http://localhost/authors/newauthor"
    }
}
```

***

## 3. Get Author Detail - `GET /api/authors/{author_id}/`

Note: Authentication required to use this method.
### When to use:
This endpoint retrieves the details of a specific author by their UUID.

### How to use:
Send a `GET` request to `/api/authors/{author_id}/`, replacing `{author_id}` with the UUID of the desired author.

### Why to use:
Use this endpoint to retrieve details about a specific author, such as when viewing their profile or preparing to edit their details.

### Request Example:
```bash
GET /api/authors/1c847720-5c93-49d5-bb68-c47d7071fb92/
```

### Response Example:
```json
{
    "type": "author",
    "id": "http://127.0.0.1:8000/api/authors/f6268191-5d91-4342-b123-369dec53be0a",
    "author_serial": "f6268191-5d91-4342-b123-369dec53be0a",
    "host": "http://127.0.0.1:8000/api/",
    "displayName": "mia",
    "github": null,
    "profileImage": "http://127.0.0.1:8000/static/avatar.png",
    "page": "http://localhost/authors/mia"
}
```

***

## 4. Update Author - `PUT /api/authors/{author_id}/`

Note: Only the author can update their respective profile.
### When to use:
This endpoint is used to update the details of an existing author.

### How to use:
Send a `PUT` request to `/api/authors/{author_id}/`, replacing `{author_id}` with the UUID of the author you want to update, and providing updated fields in the request body.

### Why to use:
Use this endpoint to edit or correct the details of an author, such as their `display_name` or `github` URL.

### Request Example:
```bash
PUT /api/authors/1c847720-5c93-49d5-bb68-c47d7071fb92/
```

### Request Body Example:
```json
{
    "displayName": "Updated Author Name",
    "github": "https://github.com/updatedauthor",
    "profileImage": "http://example.com/new_image.jpg",
    "page": "/authors/updatedauthor"
}
```

### Response Example:
```json
{
    "message": "Author modified successfully"
}
```

***
