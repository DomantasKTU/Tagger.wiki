# API

The complete api specification can be found here - [`openapi.json`](https://github.com/DomantasKTU/Tagger/wiki/openapi.json). It can be used to generate clients, validate requests, or import the API into tools such as Swagger UI or Bruno.

## Authentication

Authentication requires the access_token cookie to be set inside of the browser. The access_token can be recieved via register, login or using the refresh endpoint. The refresh endpoint requires a refresh_token (also recieved from login or register) to successfully generate a new access_token.

The API uses these common response codes:

| Code | Meaning |
|---|---|
| `200 OK` | The request succeeded. |
| `201 Created` | A resource was created. |
| `204 No Content` | The operation succeeded and has no response body. |
| `400 Bad Request` | The request conflicts with a resource URL or rule. |
| `401 Unauthorized` | Authentication is required or the token is invalid. |
| `403 Forbidden` | The authenticated user cannot perform the operation. |
| `404 Not Found` | The requested resource does not exist. |
| `409 Conflict` | The resource already exists or conflicts with existing data. |
| `413 Payload Too Large` | An uploaded image exceeds the size limit. |
| `415 Unsupported Media Type` | The uploaded file is not a supported image type. |
| `422 Unprocessable Content` | Request data failed validation. |
| `500 Internal Server Error` | A database or storage operation failed unexpectedly. |

## Status

### Get server status

`GET /api/status`

| Response | Description |
|---|---|
| `200` | Server is reachable. |
| `422` | Request validation failed. |
| `500` | Unexpected server error. |

```http
GET /api/status
```

```json
{"message":"We are alive and doing well!"}
```

## Authentication

### Register a user

`POST /api/auth/register`

| Response | Description |
|---|---|
| `201` | User created. |
| `409` | Username is already registered. |
| `422` | Invalid username or password. |
| `500` | User could not be created. |

```http
POST /api/auth/register
Content-Type: application/json

{"username":"alice","password":"secret123"}
```

```json
{
  "id": 1,
  "username": "alice",
  "role": "user",
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Log in

`POST /api/auth/login`

| Response | Description |
|---|---|
| `200` | Login succeeded; access and refresh cookies are set. |
| `401` | Invalid username or password. |
| `422` | Invalid request body. |
| `500` | Login could not be completed. |

```http
POST /api/auth/login
Content-Type: application/json

{"username":"alice","password":"secret123"}
```

```json
{"expires_in": 900}
```

### Refresh the access token

`POST /api/auth/refresh`

The refresh token must be sent as the `refresh_token` cookie.

| Response | Description |
|---|---|
| `200` | New access and refresh cookies were set. |
| `401` | Refresh token is missing, invalid, or expired. |
| `422` | Request validation failed. |
| `500` | Session could not be refreshed. |

```http
POST /api/auth/refresh
Cookie: refresh_token=<refresh-token>
```

```json
{"expires_in": 900}
```

### Log out

`POST /api/auth/logout`

| Response | Description |
|---|---|
| `204` | Session cookies were removed. |
| `401` | Access token is missing or invalid. |
| `422` | Request validation failed. |
| `500` | Logout could not be completed. |

```http
POST /api/auth/logout
Authorization: Bearer <access-token>
```

No response body is returned.

### Get the current session

`GET /api/auth/session`

| Response | Description |
|---|---|
| `200` | Current user and session information. |
| `401` | Access token is missing or invalid. |
| `500` | Unexpected server error. |

```http
GET /api/auth/session
Authorization: Bearer <access-token>
```

```json
{
  "id": 1,
  "username": "alice",
  "role": "user",
  "created_at": "2026-12-01T10:00:00Z",
  "expires_in": 880
}
```

## Admin summary

### Get summary data

`GET /api/summary`

Requires an administrator account.

| Response | Description |
|---|---|
| `200` | Collection, post, tag, and server statistics. |
| `401` | Authentication is required or invalid. |
| `403` | Caller is not an administrator. |
| `500` | Summary data could not be retrieved. |

```http
GET /api/summary
Authorization: Bearer <admin-access-token>
```

```json
{
  "counts": {"collections": 3, "posts": 12, "tags": 5},
  "top_collections": [
    {
      "id": 2,
      "name": "Nature",
      "description": "Nature photos",
      "is_public": true,
      "created_at": "2026-12-01T10:00:00Z",
      "post_count": 8
    }
  ],
  "server_info": {}
}
```

## Collections

Collection visibility is private by default. Anonymous users can read public collections; collection owners and administrators can read and modify private collections.

### List collections

`GET /api/collections`

Query parameters: `user_id`, `name`, `is_public`, `skip` (default `0`), and `limit` (default `20`, maximum `100`).

| Response | Description |
|---|---|
| `200` | Matching collections. |
| `422` | Invalid query parameters. |
| `500` | Collections could not be retrieved. |

```http
GET /api/collections?is_public=true&limit=10
```

```json
[
  {
    "id": 2,
    "user_id": 1,
    "owner_username": "alice",
    "name": "Nature",
    "description": "Nature photos",
    "is_public": true,
    "created_at": "2026-12-01T10:00:00Z"
  }
]
```

### Create a collection

`POST /api/collections`

Requires authentication.

| Response | Description |
|---|---|
| `201` | Collection created. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot perform the operation. |
| `422` | Invalid request body or parameters. |
| `500` | Collection could not be created. |

```http
POST /api/collections
Authorization: Bearer <access-token>
Content-Type: application/json

{"name":"Nature","description":"Nature photos","is_public":true}
```

```json
{
  "id": 2,
  "user_id": 1,
  "owner_username": "alice",
  "name": "Nature",
  "description": "Nature photos",
  "is_public": true,
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Get a collection

`GET /api/collections/{collection_id}`

| Response | Description |
|---|---|
| `200` | Collection found. |
| `401` | Authentication is missing or invalid where required. |
| `403` | Collection is private and caller cannot read it. |
| `404` | Collection does not exist. |
| `422` | Invalid collection ID. |
| `500` | Collection could not be retrieved. |

```http
GET /api/collections/2
```

```json
{
  "id": 2,
  "user_id": 1,
  "owner_username": "alice",
  "name": "Nature",
  "description": "Nature photos",
  "is_public": true,
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Replace a collection

`PUT /api/collections/{collection_id}`

Requires ownership or an administrator role. All mutable fields are supplied in the request.

| Response | Description |
|---|---|
| `200` | Collection replaced. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot modify the collection. |
| `404` | Collection does not exist. |
| `422` | Invalid request body or parameters. |
| `500` | Collection could not be updated. |

```http
PUT /api/collections/2
Authorization: Bearer <access-token>
Content-Type: application/json

{"name":"Wild Nature","description":"Wildlife photos","is_public":false}
```

```json
{
  "id": 2,
  "user_id": 1,
  "owner_username": "alice",
  "name": "Wild Nature",
  "description": "Wildlife photos",
  "is_public": false,
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Delete a collection

`DELETE /api/collections/{collection_id}`

Requires ownership or an administrator role.

| Response | Description |
|---|---|
| `204` | Collection deleted. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot delete the collection. |
| `404` | Collection does not exist. |
| `422` | Invalid collection ID. |
| `500` | Collection could not be deleted. |

```http
DELETE /api/collections/2
Authorization: Bearer <access-token>
```

No response body is returned.

### List tags used by a collection

`GET /api/collections/{collection_id}/tags`

| Response | Description |
|---|---|
| `200` | Distinct tags used by posts in the collection. |
| `403` | Caller cannot read the collection. |
| `404` | Collection does not exist. |
| `422` | Invalid collection ID. |
| `500` | Tags could not be retrieved. |

```http
GET /api/collections/2/tags
```

```json
[
  {"id": 1, "name": "forest", "created_at": "2026-12-01T10:00:00Z"}
]
```

## Posts

Posts belong to a collection and contain title, description, and image metadata.

### List posts

`GET /api/collections/{col_id}/posts`

Query parameters: `title`, `tag_id`, `skip` (default `0`), and `limit` (default `20`, maximum `30`).

| Response | Description |
|---|---|
| `200` | Matching posts. |
| `401` | Authentication is missing or invalid where required. |
| `403` | Caller cannot read the collection. |
| `404` | Collection does not exist. |
| `422` | Invalid query or path parameters. |
| `500` | Posts could not be retrieved. |

```http
GET /api/collections/2/posts?title=forest&limit=10
```

```json
[
  {
    "id": 7,
    "user_id": 1,
    "collection_id": 2,
    "title": "Forest trail",
    "description": "A trail through the trees",
    "image_path": "/uploads/forest.jpg",
    "created_at": "2026-12-01T10:00:00Z"
  }
]
```

### Create a post

`POST /api/collections/{col_id}/posts`

Requires ownership or an administrator role. The request is `multipart/form-data` and includes a required `image` file plus optional `title` and `description` fields.

| Response | Description |
|---|---|
| `201` | Post created. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot modify the collection. |
| `404` | Collection does not exist. |
| `413` | Uploaded image is too large. |
| `415` | Uploaded file is not a supported image. |
| `422` | Invalid form data or parameters. |
| `500` | Post could not be created. |

```http
POST /api/collections/2/posts
Authorization: Bearer <access-token>
Content-Type: multipart/form-data; boundary=tagger

--tagger
Content-Disposition: form-data; name="title"

Forest trail
--tagger
Content-Disposition: form-data; name="description"

A trail through the trees
--tagger
Content-Disposition: form-data; name="image"; filename="forest.jpg"
Content-Type: image/jpeg

<image bytes>
--tagger--
```

```json
{
  "id": 7,
  "user_id": 1,
  "collection_id": 2,
  "title": "Forest trail",
  "description": "A trail through the trees",
  "image_path": "/uploads/forest.jpg",
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Get a post

`GET /api/collections/{col_id}/posts/{post_id}`

| Response | Description |
|---|---|
| `200` | Post found. |
| `401` | Authentication is missing or invalid where required. |
| `403` | Caller cannot read the collection. |
| `404` | Collection or post does not exist. |
| `422` | Invalid path parameters. |
| `500` | Post could not be retrieved. |

```http
GET /api/collections/2/posts/7
```

```json
{
  "id": 7,
  "user_id": 1,
  "collection_id": 2,
  "title": "Forest trail",
  "description": "A trail through the trees",
  "image_path": "/uploads/forest.jpg",
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Update a post

`PATCH /api/collections/{col_id}/posts/{post_id}`

This operation updates the title and/or description. Sending an image is not supported.

| Response | Description |
|---|---|
| `200` | Post updated. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot modify the collection. |
| `404` | Collection or post does not exist. |
| `422` | Invalid form data or parameters. |
| `500` | Post could not be updated. |

```http
PATCH /api/collections/2/posts/7
Authorization: Bearer <access-token>
Content-Type: application/x-www-form-urlencoded

 title=Forest+trail+at+dawn
```

```json
{
  "id": 7,
  "user_id": 1,
  "collection_id": 2,
  "title": "Forest trail at dawn",
  "description": "A trail through the trees",
  "image_path": "/uploads/forest.jpg",
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Delete a post

`DELETE /api/collections/{col_id}/posts/{post_id}`

| Response | Description |
|---|---|
| `204` | Post deleted. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot modify the collection. |
| `404` | Collection or post does not exist. |
| `422` | Invalid path parameters. |
| `500` | Post could not be deleted. |

```http
DELETE /api/collections/2/posts/7
Authorization: Bearer <access-token>
```

No response body is returned.

## Tags

### List tags

`GET /api/tags`

Query parameters: `name`, `skip` (default `0`), and `limit` (default `20`, maximum `100`).

| Response | Description |
|---|---|
| `200` | Matching tags. |
| `422` | Invalid query parameters. |
| `500` | Tags could not be retrieved. |

```http
GET /api/tags?name=forest
```

```json
[
  {"id": 1, "name": "forest", "created_at": "2026-12-01T10:00:00Z"}
]
```

### Create a tag

`POST /api/tags`

Requires an administrator account.

| Response | Description |
|---|---|
| `201` | Tag created. |
| `401` | Authentication is required or invalid. |
| `403` | Caller is not an administrator. |
| `409` | A tag with the same name exists. |
| `422` | Invalid request body or parameters. |
| `500` | Tag could not be created. |

```http
POST /api/tags
Authorization: Bearer <admin-access-token>
Content-Type: application/json

{"name":"forest"}
```

```json
{"id":1,"name":"forest","created_at":"2026-12-01T10:00:00Z"}
```

## Post-tag associations

### List tags associated with a post

`GET /api/collections/{col_id}/posts/{post_id}/tags`

Query parameters: `name`, `skip` (default `0`), and `limit` (default `20`, maximum `100`).

| Response | Description |
|---|---|
| `200` | Tags associated with the post. |
| `401` | Authentication is missing or invalid where required. |
| `403` | Caller cannot read the collection. |
| `404` | Collection or post does not exist. |
| `422` | Invalid query or path parameters. |
| `500` | Associations could not be retrieved. |

```http
GET /api/collections/2/posts/7/tags
```

```json
[
  {"id":1,"name":"forest","created_at":"2026-12-01T10:00:00Z"}
]
```

### Associate a tag with a post

`POST /api/collections/{col_id}/posts/{post_id}/tags`

Requires ownership or an administrator role.

| Response | Description |
|---|---|
| `201` | Tag associated with the post. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot modify the collection. |
| `404` | Collection, post, or tag does not exist. |
| `409` | The tag is already associated with the post. |
| `422` | Invalid request body or parameters. |
| `500` | Association could not be created. |

```http
POST /api/collections/2/posts/7/tags
Authorization: Bearer <access-token>
Content-Type: application/json

{"tag_id":1}
```

```json
{
  "post_id": 7,
  "tag_id": 1,
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Get a post-tag association

`GET /api/collections/{col_id}/posts/{post_id}/tags/{tag_id}`

| Response | Description |
|---|---|
| `200` | Association found. |
| `401` | Authentication is missing or invalid where required. |
| `403` | Caller cannot read the collection. |
| `404` | Collection, post, or association does not exist. |
| `422` | Invalid path parameters. |
| `500` | Association could not be retrieved. |

```http
GET /api/collections/2/posts/7/tags/1
```

```json
{
  "post_id": 7,
  "tag_id": 1,
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Replace a post-tag association

`PUT /api/collections/{col_id}/posts/{post_id}/tags/{tag_id}`

Requires ownership or an administrator role. The URL and body `post_id` must match.

| Response | Description |
|---|---|
| `200` | Tag association replaced. |
| `400` | Body `post_id` does not match the URL. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot modify the collection. |
| `404` | Collection, post, tag, or current association does not exist. |
| `409` | Replacement tag is already associated with the post. |
| `422` | Invalid request body or parameters. |
| `500` | Association could not be updated. |

```http
PUT /api/collections/2/posts/7/tags/1
Authorization: Bearer <access-token>
Content-Type: application/json

{"post_id":7,"tag_id":3}
```

```json
{
  "post_id": 7,
  "tag_id": 3,
  "created_at": "2026-12-01T10:00:00Z"
}
```

### Delete a post-tag association

`DELETE /api/collections/{col_id}/posts/{post_id}/tags/{tag_id}`

Requires ownership or an administrator role.

| Response | Description |
|---|---|
| `204` | Association deleted. |
| `401` | Authentication is required or invalid. |
| `403` | Caller cannot modify the collection. |
| `404` | Collection, post, tag, or association does not exist. |
| `422` | Invalid path parameters. |
| `500` | Association could not be deleted. |

```http
DELETE /api/collections/2/posts/7/tags/1
Authorization: Bearer <access-token>
```

No response body is returned.