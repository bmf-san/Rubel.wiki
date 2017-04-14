# Public API

Root Endpoint: `DOMAIN/api/v1`

## Post

Optional
photo_id=[alphanumeric]
example: photo_id=2345kj3

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| GET  | /posts | none | ?page=[integer] | A Listing of the posts. |
| GET  | /post/:id | id=[integer] | none | The specified post. |

## Category

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|
| GET  | /categories | none | none | A Listing of the categories. |
| GET  | /category/:id | id=[integer] | none | The specified category. |

## Tag

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|
| GET | /tags | none | none | A Listing of the tags. |
| GET | /tag/:id | id=[integer] | none | The specified tag. |

# Private API

Root Endpoint: `DOMAIN/api/v1/admin`

## Post

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|
| POST | /post | none | none | Store a newly post in storage. |
| PATCH | /post/:id | id=[integer] | none | Update the specified post in storage. |
| DELETE | /post/:id | id=[integer] | none | Remove the specified post in storage. |

## Category

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|
| POST | /category | none | none | Store a newly category in storage. |
| PATCH | /category/:id | id=[integer] | none | Update the specified category in storage. |
| DELETE | /category/:id | id=[integer] | none | Remove the specified cateogory in storage. |

## Tag

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|
| POST | /tag | none | none | Store a newly tag in storage. |
| PATCH | /tag/:id | id=[integer] | none | Update the specified tag in storage. |
| DELETE | /tag/:id | id=[integer] | none | Remove the specified tag in storage. |
