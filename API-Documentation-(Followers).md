## 1. Get Followers of an Author - `GET /api/authors/{author_id}/followers`

### When to use:
Use this endpoint to get a list of all followers of a specific author.

### How to use:
Send a `GET` request to `/api/authors/{author_id}/followers` where `{author_id}` is the UUID of the author whose followers are being queried.

### Why to use:
This endpoint is essential for retrieving an author’s follower list, which can be displayed on the author’s profile or used for social network analytics.

### Request Example:
```bash
GET /api/authors/09d702a8-6101-4293-aac6-9f7e39a26238/followers
```

### Response Example:
```json
{
    "type": "followers",
    "followers": [
        {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/1234abcd",
        "host": "http://127.0.0.1:8000/",
        "displayName": "John Doe",
        "url": "http://127.0.0.1:8000/authors/john_doe",
        "github": "https://github.com/johndoe",
        "profileImage": "http://127.0.0.1:8000/media/profile_images/john.jpg"
        },
        // Additional follower author objects
    ]
}


```

***


## 2. Handle Follow Request Response - `GET/PUT/DELETE` `/api/authors/{author_id}/followers/{foreign_author_fqid}`

### When to use:
Use this endpoint to accept, reject, or check the status of a follow request from one author to another.

### How to use:
GET: Send a `GET` request to check if a follow request has been accepted.
PUT: Send a `PUT` request to accept a follow request.
DELETE: Send a `DELETE` request to reject or remove a follow request.

### Why to use:
This endpoint facilitates the management of follow requests, enabling authors to accept, reject, or review their follow requests.

### Request Example:
```bash
GET /api/authors/09d702a8-6101-4293-aac6-9f7e39a26238/followers/http%3A%2F%2Fexample-node-2%2Fauthors%2F5f57808f-0bc9-4b3d-bdd1-bb07c976d12d
```
```bash
PUT /api/authors/09d702a8-6101-4293-aac6-9f7e39a26238/followers/http%3A%2F%2Fexample-node-2%2Fauthors%2F5f57808f-0bc9-4b3d-bdd1-bb07c976d12d
```
```bash
DELETE /api/authors/09d702a8-6101-4293-aac6-9f7e39a26238/followers/http%3A%2F%2Fexample-node-2%2Fauthors%2F5f57808f-0bc9-4b3d-bdd1-bb07c976d12d
```

### Request Body Example:
```bash
{
    "type": "follow",
    "summary": "John Doe wants to follow Jane Smith",
    "status": "pending",
    "actor": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/1234abcd",
        "displayName": "John Doe"
    },
    "object": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/5678efgh",
        "displayName": "Jane Smith"
    }
}
```

### Response Example:
```bash
GET
{
    "type": "follow",
    "summary": "John Doe wants to follow Jane Smith",
    "status": "pending",
    "actor": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/1234abcd",
        "displayName": "John Doe"
    },
    "object": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/5678efgh",
        "displayName": "Jane Smith"
    }
}
```
```bash
PUT
{
    "type": "follow",
    "summary": "John Doe wants to follow Jane Smith",
    "status": "accepted",
    "actor": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/1234abcd",
        "displayName": "John Doe"
    },
    "object": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/5678efgh",
        "displayName": "Jane Smith"
    }
}
```
```bash
PUT
{
    "message": "Follow request accepted"
}
```
```bash
DELETE
{
    "message": "Follow request rejected"
}
```