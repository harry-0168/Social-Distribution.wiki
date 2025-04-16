## Overview

This API allows for managing posts, including listing, creating comments, creating likes, updating, and deleting posts. All API endpoints accept and return JSON data.
```
# POSTS API ENDPOINTS
## Comment API
URL: ```api/<uuid:post_id>/comment/```
* POST [local] : comment on post with uuid:post_id
* Body is a comment object

URL: ```://post/api/comments/```
* GET [local] : all the comments across all posts
* Body is all comment objects

### Request Example: 
```bash 
GET api/authors/ffbd72aa-87d8-4675-b561-5dbe5e062279/posts/91b250c1-3e49-43e5-9a98-cab2ff4fba45/comments
```

### Response Example:
```json
{
    "type": "comments",
    "page_number": 1,
    "size": 5,
    "count": 1,
    "src": [
        {
            "type": "comment",
            "author": {
                "type": "author",
                "id": "http://localhost/api/authors/ffbd72aa-87d8-4675-b561-5dbe5e062279",
                "host": "http://localhost",
                "displayName": "sharon",
                "github": null,
                "profileImage": "iV...",
                "page": "http://localhost/authors/sharon",
                "author_serial": "ffbd72aa-87d8-4675-b561-5dbe5e062279"
            },
            "username": "sharon",
            "comment": "hi'",
            "contentType": "text/markdown",
            "published": "2024-11-18T05:56:39.839335Z",
            "id": "http://localhost/api/comments/5fcd6586-17a1-4393-97c8-7ca0dbaf2b7b",
            "uuid": "5fcd6586-17a1-4393-97c8-7ca0dbaf2b7b",
            "post": "http://localhost/api/authors/ffbd72aa-87d8-4675-b561-5dbe5e062279/posts/91b250c1-3e49-43e5-9a98-cab2ff4fba45"
        }
    ]
}

```
### When to use:
This endpoint retrieves a list of all comments in the system.

### How to use:
Send a `GET` request to `/post/api/comments/`.

### Why to use:
Use this endpoint to get a complete list of comments

### Request Example: 
```bash 
curl -X POST http://127.0.0.1:8000/api/<uuid:post_id>/comment/ \
     -H "Content-Type: application/json" \
     -d '{"username": "john", "published": "123", "comment": "john", "post": "bd919e5f-3684-4507-949b-e17f8ea6509e", "author": "3955224e-dc64-4d6e-b32b-ea3c32ed22c8" }'
```
### Response Example:
```bash
Status Code: 200 (OK)
```
### When to use:
When the add comment button is pressed on a post

### How to use:
Send a `POST` request to `/api/<uuid:post_id>/comment/`.

### Why to use:
Creates a new comment on the post 

## ```GET comment/<path:FQID>```

### When to use:
This endpoint is used when FQID is needed to retrieve a comment
### How to use:
Send a `GET` request to `/api/comment/<path:FQID>`, replacing `<path:FQID>` with the FQID of the comment you want to see.

### Why to use:
Use this to view the comment based on the given FQID

### Request Example:
```bash
GET /api/comment/http%3A%2F%2Flocalhost%2Fapi%2Fcomments%2F201ce687-ec6b-4c87-8117-6b8e5d43ba4d
```

### Request Body Example:
```JSON
{
    "id": "http://localhost/api/comment/http%3A%2F%2Flocalhost%2Fapi%2Fcomments%2F201ce687-ec6b-4c87-8117-6b8e5d43ba4d",
    "uuid": "201ce687-ec6b-4c87-8117-6b8e5d43ba4d",
    "type": "comment",
    "contentType": "text/markdown",
    "username": "khym",
    "published": "2024-11-04T16:02:56.959132Z",
    "comment": "hello",
    "post": "http://localhost/api/posts/581a386d-af43-4e0b-b232-94df17638151",
    "author": {
        "type": "author",
        "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
        "id": "http://localhost/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
        "host": "http://localhost/",
        "displayName": "khym",
        "github": null
        "page": "http://localhost/authors/khym"
    }
}
```

### Response Example:
```bash
Satus Code: 200 (ok)
```

## ```GET authors/<uuid:author_id>/posts/<uuid:post_id>/comments``` or ```GET posts/<path:FQID>/comments```

### When to use:
This endpoint is used when the user wants data for all comments on a post

### How to use:
Send a `GET` request to `/api/authors/<uuid:author_id>/posts/<uuid:post_id>/comments`, replacing `<uuid:author_id>` and `<uuid:post_id>` with the respective SERIAL values. Alternatively, `GET` request to `/api/posts/<path:FQID>/comments`, replacing `<path:FQID>` with the appropriate FQID.
### Why to use:
Use this to get all the comments on a post

### Request Example:
```bash
GET /api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08/posts/581a386d-af43-4e0b-b232-94df17638151/comments
GET /api/posts/http%3A%2F%2Flocalhost%2Fapi%2Fauthors%2Ff6223418-7f5c-4145-9d75-ad15a7d5bf08/comments
```

### Request Body Example:
```JSON
{
    "type": "comments",
    "page_number": 1,
    "size": 5,
    "count": 3,
    "src": [
        {
            "username": "khym",
            "published": "2024-11-04T17:26:31.765799Z",
            "comment": "hi",
            "post": "fd2ef616-81fc-46ee-83ea-d6d5f91a4b9d",
            "author": {
                "type": "author",
                "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "id": "http://localhost/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "host": "http://localhost/",
                "displayName": "khym",
                "github": null,
                "profileImage": "/static/avatar.png",
                "page": "http://localhost/authors/khym"
            },
            "id": "http://localhost/api/comments/7dd39b02-99de-45c8-8f6b-f46fde143577",
            "uuid": "7dd39b02-99de-45c8-8f6b-f46fde143577",
            "type": "comment",
            "contentType": "text/markdown"
        },
        {
            "username": "khym",
            "published": "2024-11-04T17:26:30.175733Z",
            "comment": "hi",
            "post": "fd2ef616-81fc-46ee-83ea-d6d5f91a4b9d",
            "author": {
                "type": "author",
                "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "id": "http://localhost/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "host": "http://localhost/",
                "displayName": "khym",
                "github": null,
                "profileImage": "/static/avatar.png",
                "page": "http://localhost/authors/khym"
            },
            "id": "http://localhost/api/comments/903b3ebc-eec8-4447-afc6-5a855ff24cce",
            "uuid": "903b3ebc-eec8-4447-afc6-5a855ff24cce",
            "type": "comment",
            "contentType": "text/markdown"
        },
        {
            "username": "khym",
            "published": "2024-11-04T17:26:26.950434Z",
            "comment": "hi",
            "post": "fd2ef616-81fc-46ee-83ea-d6d5f91a4b9d",
            "author": {
                "type": "author",
                "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "id": "http://localhost/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "host": "http://localhost/",
                "displayName": "khym",
                "github": null,
                "profileImage": "/static/avatar.png",
                "page": "http://localhost/authors/khym"
            },
            "id": "http://localhost/api/comments/5e35ef0d-0094-443d-beb5-92328a4d7e94",
            "uuid": "5e35ef0d-0094-443d-beb5-92328a4d7e94",
            "type": "comment",
            "contentType": "text/markdown"
        }
    ]
}
```

### Response Example:
```bash
Satus Code: 200 (ok)
```
## ```GET api/authors/<uuid:author_id>/commented``` or ```GET api/authors/<path:FQID>/commented```
### When to use:
This endpoint is used when to get all the comments made by an author

### How to use:
Send a `GET` request to `api/authors/<uuid:author_id>/commented`, replacing `<uuid:author_id>` and with the  SERIAL value. Alternatively, `GET` request to `api/authors/<path:FQID>/commented`, replacing `<path:FQID>` with the appropriate FQID.
### Why to use:
Use this to get all the comments of an author

### Request Example:
```bash
GET api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08/commented
GET api/authors/http%3A%2F%2Flocalhost%2Fapi%2Fcomments%2F201ce687-ec6b-4c87-8117-6b8e5d43ba4d/commented
```

### Request Body Example:
```JSON
{
    "type": "comments",
    "page_number": 1,
    "size": 100,
    "count": 10,
    "src": [
        {
            "username": "khym",
            "published": "2024-11-04T16:02:56.959132Z",
            "comment": "hello",
            "post": "581a386d-af43-4e0b-b232-94df17638151",
            "author": {
                "type": "author",
                "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "id": "http://localhost/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "host": "http://localhost/",
                "displayName": "khym",
                "github": null,
                "profileImage": "/static/avatar.png",
                "page": "http://localhost/authors/khym"
            },
            "id": "http://localhost/api/comments/201ce687-ec6b-4c87-8117-6b8e5d43ba4d",
            "uuid": "201ce687-ec6b-4c87-8117-6b8e5d43ba4d",
            "type": "comment",
            "contentType": "text/markdown"
        },
        {
            "username": "khym",
            "published": "2024-11-04T16:18:49.589030Z",
            "comment": "test1",
            "post": "581a386d-af43-4e0b-b232-94df17638151",
            "author": {
                "type": "author",
                "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "id": "http://localhost/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "host": "http://localhost/",
                "displayName": "khym",
                "github": null,
                "profileImage": "/static/avatar.png",
                "page": "http://localhost/authors/khym"
            },
            "id": "http://localhost/api/comments/6efbc1ab-e88a-4c22-ab3a-054e2954222a",
            "uuid": "6efbc1ab-e88a-4c22-ab3a-054e2954222a",
            "type": "comment",
            "contentType": "text/markdown"
        },
        {
            "username": "khym",
            "published": "2024-11-04T16:18:51.808415Z",
            "comment": "test2",
            "post": "581a386d-af43-4e0b-b232-94df17638151",
            "author": {
                "type": "author",
                "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "id": "http://localhost/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "host": "http://localhost/",
                "displayName": "khym",
                "github": null,
                "profileImage": "/static/avatar.png",
                "page": "http://localhost/authors/khym"
            },
            "id": "http://localhost/api/comments/19bd9814-fc4c-4942-8659-9f507069f1cb",
            "uuid": "19bd9814-fc4c-4942-8659-9f507069f1cb",
            "type": "comment",
            "contentType": "text/markdown"
        },
        { Other Comments },
    ]
}
```

### Response Example:
```bash
Satus Code: 200 (ok)
```

## ```GET api/authors/<uuid:author_id>/commented/<uuid:comment_id>``` or ```GET api/commented/<path:FQID>```
### When to use:
This endpoint is used to retrieve a specific comment
### How to use:
Send a `GET` request to `api/authors/<uuid:author_id>/commented/<uuid:comment_id>`, replacing `<uuid:author_id>` and `<uuid:comment_id>` with the appropriate SERIAL values. Alternatively, `GET` request to `api/commented/<path:FQID>`, replacing `<path:FQID>` with the appropriate FQID.
### Why to use:
Use this to get the specific comment with the author data

### Request Example:
```bash
GET api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08/commented/201ce687-ec6b-4c87-8117-6b8e5d43ba4d
GET api/commented/http%3A%2F%2Flocalhost%2Fapi%2Fcomments%2F201ce687-ec6b-4c87-8117-6b8e5d43ba4d
```

### Request Body Example:
```JSON
{
    "username": "khym",
    "published": "2024-11-04T16:02:56.959132Z",
    "comment": "hello",
    "post": "581a386d-af43-4e0b-b232-94df17638151",
    "author": {
        "type": "author",
        "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
        "id": "http://localhost/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
        "host": "http://localhost/",
        "displayName": "khym",
        "github": null,
        "profileImage": "/static/avatar.png",
        "page": "http://localhost/authors/khym"
    },
    "id": "http://localhost/api/comments/201ce687-ec6b-4c87-8117-6b8e5d43ba4d",
    "uuid": "201ce687-ec6b-4c87-8117-6b8e5d43ba4d",
    "type": "comment",
    "contentType": "text/markdown"
}
```

### Response Example:
```bash
Satus Code: 200 (ok)
```

### Error Response Example:
```bash
400 (Bad request): when uuid's or FQID are not provided
```
***


## Likes API
### View Likes on a Post - `GET /api/posts/<uuid:post_id>/likes`


### When to use:
Use this endpoint to get a list of likes on a post without specifying the author.

### How to use:
Send a `GET` request to `/api/posts/<post_id>/likes` with the post_id as a URL parameter.

### Why to use:
This endpoint is ideal for quickly viewing the number of likes and user interactions on a post.

### Request Example: 
```bash 
GET /api/posts/09d702a8-6101-4293-aac6-9f7e39a26238/likes
```
### Response Example:
```bash
{
    "type": "likes",
    "page": "http://127.0.0.1:8000/api/posts/09d702a8-6101-4293-aac6-9f7e39a26238/likes",
    "id": "http://127.0.0.1:8000/api/posts/09d702a8-6101-4293-aac6-9f7e39a26238/likes",
    "page_number": 1,
    "size": 50,
    "count": 5,
    "src": [
        {
            "type": "like",
            "id": "http://127.0.0.1:8000/api/posts/09d702a8-6101-4293-aac6-9f7e39a26238/like",
            "username": "bob_marley",
            "object": "http://127.0.0.1:8000/api/posts/09d702a8-6101-4293-aac6-9f7e39a26238",
            "published": "2024-11-03T17:45:00Z",
            "author": {
                "author_serial": "f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "id": "http://127.0.0.1:8000/api/authors/f6223418-7f5c-4145-9d75-ad15a7d5bf08",
                "displayName": "Bob Marley",
                "host": "http://127.0.0.1:8000/",
                "github": "https://github.com/bobmarley",
                "profileImage": "http://127.0.0.1:8000/media/profile_images/bob.jpg"
            }
        }
    ]
}
```



***

## Post API
URL: ```​​api/authors/{AUTHOR_SERIAL}/posts/{POST_SERIAL}```
* GET [local] : get the public post whose serial is POST_SERIAL
* Body is a post object

Example GET ```api/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165```
```json
   {
    "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165",
    "uuid": "acee1bea-e387-4384-9f30-06b7a8c7c165",
    "type": "post",
    "page": "http://localhost/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165"",
    "title": "test",
    "description": "test",
    "contentType": "text/plain",
    "content": "hello",
    "visibility": "PUBLIC",
    "author": {
        "type": "author",
        "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1",
        "author_serial": "e6f30085-bed8-4135-880f-a2694837dcb1",
        "host": "http://localhost/",
        "displayName": "sharon",
        "github": null,
        "profileImage": "/static/avatar.png",
        "page": "http://localhost/authors/sharon"
    },
    "published": "2024-11-09T21:29:02.026422Z",
    "comments": {
            "username": "sharon",
            "published": "2024-11-09T21:33:31.996057Z",
            "comment": "hi",
            "post": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165",
            "author": {
                "type": "author",
                "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1",
                "author_serial": "e6f30085-bed8-4135-880f-a2694837dcb1",
                "host": "http://localhost/",
                "displayName": "sharon",
                "github": null,
                "profileImage": "/static/avatar.png",
                "page": "http://localhost/authors/sharon"
            },
            "id": "http://localhost/api/comments/f309590f-f9ab-4d5d-8192-b8bb5e21aab9",
            "uuid": "f309590f-f9ab-4d5d-8192-b8bb5e21aab9",
            "type": "comment",
            "contentType": "text/markdown"
    },
    "likes": {
      "type": "likes",
      "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165/likes",
      "page": "http://localhost/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165/likes"
      "page_number": 1,
      "size": 50,
      "count": 0,
      "src": [],
   }
}        
```

URL: ```​​api/authors/{AUTHOR_SERIAL}/posts/{POST_SERIAL}```
* POST [local] : change the visibility of a post to “DELETED”
* Body is a post object

##  Edit Post - `POST api/authors/{AUTHOR_SERIAL}/posts/{POST_SERIAL}`

### When to use:
This endpoint is used to edit the details of an existing post by its UUID.

### How to use:
Send a `POST` request to `/api/authors/{AUTHOR_SERIAL}/posts/{POST_SERIAL}`, replacing `{POST_SERIAL}` with the UUID of the post you want to edit. Include the updated fields in the request body.

### Why to use:
Use this endpoint to update an existing post's title, description, visibility, content type, and content. If the post contains an image, the image can be updated as well.

### Request Example:
```bash
POST api/authors/197eae13-b8b6-42de-93b7-ea8ef71b996f/posts/1c847720-5c93-49d5-bb68-c47d7071fb92
```

### Request Body Example (Text Content):
```json
{
    "title": "Updated Post Title",
    "description": "Updated description for the post",
    "visibility": "PUBLIC",
    "contentType": "text/plain",
    "content": "This is the updated text content of the post"
}
```

### Request Body Example (Image Content):
```json
{
    "title": "Updated Image Post",
    "description": "Updated description with image",
    "visibility": "FRIENDS",
    "contentType": "image/png",
    "content": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAgAAAQABAAD/7QCcUGhvdG9zaG9wIDMuMAA4QklNBAQAAAAAAIAcAmcAFDBGenNGbWNJSFlzcHd3anRIT"
}
```

### Response Example:
```bash
Status Code: 302 Found (Redirect)
```

URL: ```api/authors/{AUTHOR_SERIAL}/posts/```
* GET [local] : get the recent posts from author AUTHOR_SERIAL (paginated)
* Body is all post objects

Example GET ```api/authors/197eae13-b8b6-42de-93b7-ea8ef71b996f/posts/```
```json
{
    "type":"posts",
    "page_number":1,
    "size":10,
    "count": 2,
    "src":[
        { 
            "type": "post",
            "id": "http://localhost/api/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/402140c9-160d-40e8-8ac6-874834d10274",
            "uuid": "402140c9-160d-40e8-8ac6-874834d10274",
            "page": "http://localhost/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/402140c9-160d-40e8-8ac6-874834d10274",
            "title": "Hello",
            "description": "H",
            "contentType": "text/plain",
            "content": "Wow",
            "visibility": "PUBLIC",
            "author": {
                "type": "author",
                "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1",
                "author_serial": "e6f30085-bed8-4135-880f-a2694837dcb1",
                "host": "http://localhost",
                "displayName": "sharon",
                "github": "None",
                "profileImage": "/9j/...",
                "page": "http://localhost/authors/sharon"
            },
            "published": "2024-11-15T20:15:24.878458Z",
            "comments": {
                "type": "comments",
                "page": "http://localhost/api/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/402140c9-160d-40e8-8ac6-874834d10274",
                "id": "http://localhost/api/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/402140c9-160d-40e8-8ac6-874834d10274/comments",
                "page_number": 1,
                "size": 5,
                "count": 0,
                "src": []
            },
            "likes": {
                "type": "likes",
                "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165/likes",
                "page": "http://localhost/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165/likes"
                "page_number": 1,
                "size": 50,
                "count": 0,
                "src": [],
           }
        },
        { 
            "type": "post",
            "id": "http://localhost/api/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/ef3142ef-3713-4cd1-b2a7-1c1cc7965e18",
            "uuid": "ef3142ef-3713-4cd1-b2a7-1c1cc7965e18",
            "page": "http://localhost/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/ef3142ef-3713-4cd1-b2a7-1c1cc7965e18",
            "title": "a",
            "description": "a",
            "contentType": "text/plain",
            "content": "a",
            "visibility": "PUBLIC",
            "author": {
                "type": "author",
                "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1",
                "author_serial": "e6f30085-bed8-4135-880f-a2694837dcb1",
                "host": "http://localhost",
                "displayName": "sharon",
                "github": "None",
                "profileImage": "/9j/...",
                "page": "http://localhost/authors/sharon"
            },
            "published": "2024-11-15T20:15:24.878458Z",
            comments": {
                "type": "comments",
                "page": "http://localhost/api/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/ef3142ef-3713-4cd1-b2a7-1c1cc7965e18",
                "id": "http://localhost/api/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/ef3142ef-3713-4cd1-b2a7-1c1cc7965e18/comments",
                "page_number": 1,
                "size": 5,
                "count": 1,
                "src": []
            },
            "likes": {
                "type": "likes",
                "id": "http://localhost/api/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/ef3142ef-3713-4cd1-b2a7-1c1cc7965e18/likes",
                "page": "http://localhost/authors/e9569929-6c49-4017-8d6d-173fde1c33af/posts/ef3142ef-3713-4cd1-b2a7-1c1cc7965e18/likes"
                "page_number": 1,
                "size": 50,
                "count": 0,
                "src": [],
           }
       }
    ]
}
```
### When to use:
This endpoint retrieves a list of all posts in the system.

### How to use:
Send a `GET` request to `api/authors/{AUTHOR_SERIAL}/posts/`.

### Why to use:
Use this endpoint to get a complete list of posts

***
## Create Post - `POST api/authors/{AUTHOR_SERIAL}/posts/`

### When to use:
This endpoint is used to create a new post associated with the authenticated author.

### How to use:
Send a `POST` request to `api/authors/{AUTHOR_SERIAL}/posts/` with the required fields in the request body. The request must include a valid JWT token in the cookies to authenticate the author.

### Why to use:
Use this endpoint to publish a new post with a title, description, visibility, content type, and optional image. The author is determined from the JWT token provided in the request cookies.

### Request Example:
```bash
POST api/authors/197eae13-b8b6-42de-93b7-ea8ef71b996f/posts/
```
### Request Body Example (Text Content):
```json
{
    "type": "post",
    "title": "My First Post",
    "description": "This is a description of my first post.",
    "visibility": "PUBLIC",
    "contentType": "text/plain",
    "content": "Hello, this is the content of my post.",
    "author": {
        "type": "author",
        "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1",
        "author_serial": "e6f30085-bed8-4135-880f-a2694837dcb1",
        "host": "http://localhost",
        "displayName": "sharon",
        "github": null,
        "profileImage": "...",
        "page": "http://localhost/authors/sharon"
    }
}
```

### Request Body Example (Image Content):
```json
{
    "type": "post",
    "title": "Beautiful Sunset",
    "description": "A stunning sunset I captured.",
    "visibility": "FRIENDS",
    "contentType": "image/jpeg",
    "content": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAgAAAQABAAD/...",
    "author": {
        "type": "author",
        "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1",
        "author_serial": "e6f30085-bed8-4135-880f-a2694837dcb1",
        "host": "http://localhost",
        "displayName": "sharon",
        "github": null,
        "profileImage": "/static/avatar.png",
        "page": "http://localhost/authors/sharon"
    }
}
```

### Response Example:
```bash
Status Code: 302 Found (Redirect)
```
### Error Response Example:
```bash
401 Unauthorized: If the JWT token is missing or expired.
404 Not Found: If the author associated with the JWT token does not exist.
400 Bad Request: If the request method is invalid or required fields are missing.
```
***
## Get Post with FQID - `GET api/posts/{POST_FQID}`

### When to use:
This endpoint is used to get the post whose URL is POST_FQID

### How to use:
Send a `GET` request to `api/posts/{POST_FQID}`

### Why to use:
Use this endpoint to get the post whose URL is POST_FQID

### Request Example:
```bash
POST api/posts/0d27c9cb-ae3b-4958-aa38-571204afcea9
```
### Request Body Example (Text Content):
```json
   {
    "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165",
    "uuid": "acee1bea-e387-4384-9f30-06b7a8c7c165",
    "type": "post",
    "page": "http://localhost/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165"",
    "title": "test",
    "description": "test",
    "contentType": "text/plain",
    "content": "hello",
    "visibility": "PUBLIC",
    "author": {
        "type": "author",
        "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1",
        "author_serial": "e6f30085-bed8-4135-880f-a2694837dcb1",
        "host": "http://localhost/",
        "displayName": "sharon",
        "github": null,
        "profileImage": "/static/avatar.png",
        "page": "http://localhost/authors/sharon"
    },
    "published": "2024-11-09T21:29:02.026422Z",
    "comments": {
            "username": "sharon",
            "published": "2024-11-09T21:33:31.996057Z",
            "comment": "hi",
            "post": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165",
            "author": {
                "type": "author",
                "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1",
                "author_serial": "e6f30085-bed8-4135-880f-a2694837dcb1",
                "host": "http://localhost/",
                "displayName": "sharon",
                "github": null,
                "profileImage": "/static/avatar.png",
                "page": "http://localhost/authors/sharon"
            },
            "id": "http://localhost/api/comments/f309590f-f9ab-4d5d-8192-b8bb5e21aab9",
            "uuid": "f309590f-f9ab-4d5d-8192-b8bb5e21aab9",
            "type": "comment",
            "contentType": "text/markdown"
    },
    "likes": {
      "type": "likes",
      "id": "http://localhost/api/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165/likes",
      "page": "http://localhost/authors/e6f30085-bed8-4135-880f-a2694837dcb1/posts/acee1bea-e387-4384-9f30-06b7a8c7c165/likes"
      "page_number": 1,
      "size": 50,
      "count": 0,
      "src": [],
   }
}    
```

### Response Example:
```bash
Status Code: 200 OK
```
### Error Response Example:
```bash
403 Forbidden: If user tries to get a friend post but he/she isn't friend with the author
400 Bad Request: If the required fields are missing.
```
***
## Repost Post - `POST /{id}/repost_post/`

### When to use:
This endpoint is used to create a new post by reposting an existing post identified by its UUID.

### How to use:
Send a `POST` request to `/api/posts/{id}/repost_post/`, replacing `{id}` with the UUID of the post you want to repost. Ensure the request includes a valid JWT token in the cookies for authentication.

### Why to use:
Use this endpoint to easily share or promote an existing post while preserving its original content. The new post will include the title and content of the original post, along with the display name of the author.

### Request Example:
```bash
POST /api/posts/1c847720-5c93-49d5-bb68-c47d7071fb92/repost_post/
```
### Request Body Example:
```bash
No request body is required as the reposting process uses the original post's attributes.
```
### Response Example:
```bash
Status Code: 302 Found (Redirect)
```
### Error Response Example:
```bash
401 Unauthorized: If the JWT token is missing or expired.
404 Not Found: If the author associated with the JWT token does not exist.
400 Bad Request: If the request method is invalid or required fields are missing.
```
***
## Image Post API - ```posts/<path:FQID>/image/``` or ```authors/<uuid:author_id>/posts/<uuid:post_id>/image```

### When to use:
This endpoint is used to view the image of an image post
### How to use:
Send a `POST` request to `posts/<path:FQID>/image/`, replacing `<path:FQID>` with the FQID of the post you want to see the image of. Alternatively you could send a POST request to `authors/<uuid:author_id>/posts/<uuid:post_id>/image`, replacing <uuid:author_id> and <uuid:post_id> with their respective serial values

### Why to use:
Use this to view the image of an image post or to take the URL and use in a Markdown post

### Request Example:
```bash
POST /api/posts/http%3A%2F%2Flocalhost%2Fapi%2Fposts%2Fdbd27d92-07fa-4b20-b261-3e4a295217d4/image/
POST /api/authors/56ff0730-050e-4fbd-96a1-3dda5fd76d28/posts/c9b4568d-5d2e-450f-bdef-8b9a70e77802/image
```

### Request Body Example:
```bash
Body: decoded base64 binary image data
```

### Response Example:
```bash
Satus Code: 200 (ok)
```

### Error Response Example:
```bash
400 Bad Request: If the respective FQID or Serials for author and post are not provided, or invalid image data
404 Not Found: If post content is not an image
```

***



