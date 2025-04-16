## 1. Get Likes by Author - GET `/api/authors/<uuid:author_serial>/liked`

### When to use:
This endpoint retrieves a list of all items liked by a specific author.

### How to use:
Send a `GET` request to `/api/authors/<uuid:author_serial>/liked`, replacing `<uuid:author_serial>` with the UUID of the author whose likes you want to retrieve.

### Why to use:
Use this endpoint to display or analyze the content that a specific author has liked.

### Request Example:
```bash
GET /api/authors/09d702a8-6101-4293-aac6-9f7e39a26238/liked
```

### Response Example:
```json
{
    "type": "likes",
    "page": "http://127.0.0.1:8000/api/authors/<author_serial>/liked",
    "id": "f7d0d04b-c3e6-4f6b-9aeb-6f02b8e17d99",
    "page_number": 1,
    "size": 50,
    "count": 2,
    "src": [
        {
            "type": "like",
            "id": "d3a1b7f5-6197-4459-a44d-7fc672af9182",
            "username": "john_doe",
            "object": "http://127.0.0.1:8000/api/posts/12345",
            "published": "2024-11-04T10:30:00Z",
            "author": {
                "id": "http://127.0.0.1:8000/api/authors/abcd1234",
                "displayName": "John Doe",
                "host": "http://127.0.0.1:8000/",
                "github": "https://github.com/johndoe",
                "profileImage": "http://127.0.0.1:8000/media/profile_images/johndoe.jpg"
            }
        },
        {
            "type": "like",
            "id": "b8e3f9d5-8f57-431f-84f7-9ad7b2a6e4eb",
            "username": "jane_smith",
            "object": "http://127.0.0.1:8000/api/posts/67890",
            "published": "2024-11-03T14:00:00Z",
            "author": {
                "id": "http://127.0.0.1:8000/api/authors/efgh5678",
                "displayName": "Jane Smith",
                "host": "http://127.0.0.1:8000/",
                "github": "https://github.com/janesmith",
                "profileImage": "http://127.0.0.1:8000/media/profile_images/janesmith.jpg"
            }
        }
    ]
}

```

***


## 2. Get Single Like - GET `/api/authors/<uuid:author_serial>/liked/<uuid:like_serial>`

### When to use:
This endpoint retrieves details of a specific like by an author.

### How to use:
Send a `GET` request to `/api/authors/<uuid:author_serial>/liked/<uuid:like_serial>`, replacing `<uuid:author_serial>` with the author's UUID and `<uuid:like_serial>` with the UUID of the like.

### Why to use:
Use this endpoint to get detailed information about a specific like made by an author.

### Request Example:
```bash
GET /api/authors/09d702a8-6101-4293-aac6-9f7e39a26238/liked/12345678-1234-1234-1234-123456789abc
```

### Response Example:
```json
{
    "type": "like",
    "id": "d3a1b7f5-6197-4459-a44d-7fc672af9182",
    "username": "john_doe",
    "object": "http://127.0.0.1:8000/api/posts/12345",
    "published": "2024-11-04T10:30:00Z",
    "author": {
        "id": "http://127.0.0.1:8000/api/authors/abcd1234",
        "displayName": "John Doe",
        "host": "http://127.0.0.1:8000/",
        "github": "https://github.com/johndoe",
        "profileImage": "http://127.0.0.1:8000/media/profile_images/johndoe.jpg"
    }
}

```


***

## 3. Get Like by Fully Qualified ID - GET `/api/liked/<uuid:like_fqid>`

### When to use:
This endpoint retrieves details of a like using a fully qualified ID (FQID).

### How to use:
Send a `GET` request to `/api/liked/<uuid:like_fqid>`, replacing `<uuid:like_fqid>` with the UUID of the like.

### Why to use:
Use this endpoint to fetch details of a specific like when you have the fully qualified ID.

### Request Example:
```bash
GET /api/liked/abcdef12-3456-7890-abcd-ef1234567890
```

### Response Example:
```json
{
    "type": "like",
    "id": "d3a1b7f5-6197-4459-a44d-7fc672af9182",
    "username": "john_doe",
    "object": "http://127.0.0.1:8000/api/posts/12345",
    "published": "2024-11-04T10:30:00Z",
    "author": {
        "id": "http://127.0.0.1:8000/api/authors/abcd1234",
        "displayName": "John Doe",
        "host": "http://127.0.0.1:8000/",
        "github": "https://github.com/johndoe",
        "profileImage": "http://127.0.0.1:8000/media/profile_images/johndoe.jpg"
    }
}

```
***

## 4. View Likes on a Post by Author - GET `/api/authors/<uuid:author_id>/posts/<uuid:post_id>/likes`

### When to use:
Use this endpoint to retrieve all likes on a specific post made by an author.

### How to use:
Send a `GET` request to `/api/authors/<author_id>/posts/<post_id>/likes` with the `author_id` and `post_id` as URL parameters.

### Why to use:
This endpoint is helpful for viewing who liked a specific post created by an author, allowing users to analyze interactions and popularity.

### Request Example:
```bash
GET /api/authors/f6268191-5d91-4342-b123-369dec53be0a/posts/09d702a8-6101-4293-aac6-9f7e39a26238/likes
```

### Response Example:
```json
{
    "type": "likes",
    "page": "http://127.0.0.1:8000/api/authors/f6268191-5d91-4342-b123-369dec53be0a/posts/09d702a8-6101-4293-aac6-9f7e39a26238/likes",
    "id": "c8d1e9c7-b7bb-4763-a2a4-087fde58ecb5",
    "page_number": 1,
    "size": 50,
    "count": 3,
    "src": [
        {
            "type": "like",
            "id": "fc981dc3-86f4-45a8-aacd-49a9876e3d65",
            "username": "alice_walker",
            "object": "http://127.0.0.1:8000/api/posts/09d702a8-6101-4293-aac6-9f7e39a26238",
            "published": "2024-11-02T09:15:00Z",
            "author": {
                "id": "http://127.0.0.1:8000/api/authors/1234abcd",
                "displayName": "Alice Walker",
                "host": "http://127.0.0.1:8000/",
                "github": "https://github.com/alicewalker",
                "profileImage": "http://127.0.0.1:8000/media/profile_images/alice.jpg"
            }
        }
    ]
}

```
