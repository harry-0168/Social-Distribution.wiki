## Overview

This API allows for handling updates to the inbox of the receiving author. 

--

## 1. Send Follow Request to Author - `POST /api/authors/{AUTHOR_SERIAL}/inbox`

Note: Authentication will be required to send follow request to inbox from one node to another.
### When to use:
Use this endpoint when an author wants to send a follow request to another author.

### How to use:
Send a `POST` request to `/api/authors/{AUTHOR_SERIAL}/inbox` with the `AUTHOR_SERIAL` as a URL parameter, representing the author who will receive the follow request.

### Why to use:
This endpoint is used for initiating a follow request from one author to another. The request will be sent to the inbox of the target author, who can then accept or reject the follow request. If the target author accepts, the requesting author will follow them. If both authors follow each other, they will be considered friends.

### Request Body Example:
```bash
{
    "type": "follow",
    "summary": "John Doe wants to follow Jane Smith",
    "actor": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/1234abcd",
        "host": "http://127.0.0.1:8000/api",
        "displayName": "John Doe",
        "url": "http://127.0.0.1:8000/authors/john_doe",
        "github": "https://github.com/johndoe",
        "profileImage": "http://127.0.0.1:8000/media/profile_images/john.jpg",
        "page": "http://127.0.0.1:8000/authors/johndoe"

    },
    "object": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/5678efgh",
        "host": "http://127.0.0.1:8000/api",
        "displayName": "Jane Smith",
        "url": "http://127.0.0.1:8000/authors/jane_smith",
        "github": "https://github.com/janesmith",
        "profileImage": "http://127.0.0.1:8000/media/profile_images/jane.jpg"
        "page": "http://127.0.0.1:8000/authors/janesmith"
    }
}

```

### Response Body Example:
```bash
"message": "Follow request sent"
```

***
## 2. Send Like to Author's Inbox - `POST /api/authors/{AUTHOR_SERIAL}/inbox`

Note: Authentication will be required to send like object to inbox from one node to another.
### When to use:
Use this endpoint to send a like object to an author's inbox. This can be used when an author likes a post or a comment made by another author.

### How to use:
Send a `POST` request to `/api/authors/{AUTHOR_SERIAL}/inbox` with the `AUTHOR_SERIAL` as a URL parameter, representing the author who will receive the like.

### Why to use:
This endpoint is used to notify an author when their content (post, comment, etc.) has been liked by another author. The like object will be sent to the target author's inbox for notification purposes.

### Request Body Example:
```bash
{
    "type": "like",
    "id": "http://nodeaaaa/api/authors/efgh5678/liked/b8e3f9d5-8f57-431f-84f7-9ad7b2a6e4eb",
    "username": "jane_smith",
    "object": "http://127.0.0.1:8000/api/posts/67890",
    "published": "2024-11-03T14:00:00Z",
    "author": {
        "id": "http://127.0.0.1:8000/api/authors/efgh5678",
        "displayName": "Jane Smith",
        "host": "http://127.0.0.1:8000/api",
        "github": "https://github.com/janesmith",
        "profileImage": "http://127.0.0.1:8000/media/profile_images/janesmith.jpg"
    }
}

```

### Response Body Example:
```bash
"message": "Like object sent"
```

***

## 3. Send Post to Author's Inbox - `POST /api/authors/{AUTHOR_SERIAL}/inbox`

Note: Authentication will be required to send post object to inbox from one node to another.
### When to use:
Use this endpoint to send a post object to an author's inbox. This can be used to share a post with another author, notify them of new content, or allow them to interact with the post.

### How to use:
Send a `POST` request to `/api/authors/{AUTHOR_SERIAL}/inbox` with the AUTHOR_SERIAL as a URL parameter, representing the author who will receive the post.

### Why to use:
This endpoint is used to notify an author when a new post is shared with them. The post object will be sent to the target author's inbox for visibility and interaction purposes.


### Request Body Example:
```bash
{
    "type": "post",
    "title": "DID YOU READ MY POST YET?",
    "id": "http://127.0.0.1:8000/api/authors/222/posts/293",
    "page": "http://127.0.0.1:8000/authors/222/posts/293",
    "description": "Whatever",
    "contentType": "text/plain",
    "content": "Are you even reading my posts Arjun?",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/222",
        "host": "http://127.0.0.1:8000/api/",
        "displayName": "Lara Croft",
        "page": "http://127.0.0.1:8000/authors/222",
        "github": "http://github.com/laracroft",
        "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    },
    "comments": {
        "type": "comments",
        "id": "http://127.0.0.1:8000/api/authors/222/posts/293/comments",
        "page": "http://127.0.0.1:8000/authors/222/posts/293/comments",
        "page_number": 1,
        "size": 5,
        "count": 0,
        "src": []
    },
    "likes": {
        "type": "likes",
        "id": "http://127.0.0.1:8000/api/authors/222/posts/293/likes",
        "page": "http://127.0.0.1:8000/authors/222/posts/293/likes",
        "page_number": 1,
        "size": 50,
        "count": 0,
        "src": []
    },
    "published": "2015-03-09T13:07:04+00:00",
    "visibility": "FRIENDS"
}

```

### Response Body Example:
```bash
"message": "Post object sent"
```
***

## 4. Send Comment to Author's Inbox - `POST /api/authors/{AUTHOR_SERIAL}/inbox`

Note: Authentication will be required to send comment object to inbox from one node to another.
### When to use:
Use this endpoint to send a comment object to an author's inbox. This can be used when an author comments on a post made by another author to notify the post owner of the interaction.

### How to use:
Send a `POST` request to `/api/authors/{AUTHOR_SERIAL}/inbox` with the `AUTHOR_SERIAL` as a URL parameter, representing the author who will receive the comment.

### Why to use:
This endpoint is used to notify an author when a comment is made on one of their posts. The comment object will be sent to the target author's inbox for visibility and interaction purposes.

### Request Body Example:
```bash
{
    "type": "comment",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/api/authors/111",
        "page": "http://127.0.0.1:8000/authors/greg",
        "host": "http://127.0.0.1:8000/api/",
        "displayName": "Greg Johnson",
        "github": "http://github.com/gjohnson",
        "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    },
    "comment": "Sick Olde English",
    "contentType": "text/markdown",
    "published": "2015-03-09T13:07:04+00:00",
    "id": "http://127.0.0.1:8000/api/authors/111/commented/130",
    "post": "http://127.0.0.1:8000/api/authors/222/posts/249",
    "likes": {
        "type": "likes",
        "page": "http://127.0.0.1:8000/authors/222/posts/249",
        "id": "http://127.0.0.1:8000/api/authors/111/commented/130/likes",
        "page_number": 1,
        "size": 50,
        "count": 9001,
        "src": [
            {
                "type": "like",
                "author": {
                    "type": "author",
                    "id": "http://127.0.0.1:8000/api/authors/222",
                    "host": "http://127.0.0.1:8000/api/",
                    "displayName": "Lara Croft",
                    "page": "http://127.0.0.1:8000/authors/222",
                    "github": "http://github.com/laracroft",
                    "profileImage": "http://127.0.0.1:8000/api/authors/222/posts/217/image"
                },
                "published": "2015-03-09T13:07:04+00:00",
                "id": "http://127.0.0.1:8000/api/authors/222/liked/255",
                "object": "http://127.0.0.1:8000/api/authors/111/commented/130"
            }
        ]
    }
}

```

### Response Body Example:
```bash
"message": "Comment object sent"
```