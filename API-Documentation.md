**Under Development**

# API Documentation

## Response template

This contents is still under construction...

### Success

### Error

## Public API

### Root Endpoint: `DOMAIN/api/v1`

#### Post

|Method|Endpoint|Description|
|:--|:--|:--|
| GET  | /posts  | A Listing of the posts. |
| GET  | /post/{id}  | The specified post. |

#### Category

|Method|Endpoint|Description|
|:--|:--|:--|
| GET  | /categories  | A Listing of the categories. |
| GET  | /category/{id}  | The specified category. |

#### Tag

|Method|Endpoint|Description|
|:--|:--|:--|
| GET | /tags | A Listing of the tags. |
| GET | /tag/{id} | The specified tag. |

## Private API

### Root Endpoint: `DOMAIN/api/v1/admin`

#### Post

|Method|Endpoint|Description|
|:--|:--|:--|
| POST | /post | Store a newly post in storage. |
| PATCH | /post/{id} | Update the specified post in storage. |
| DELETE | /post/{id} | Remove the specified post in storage. |

#### Category

|Method|Endpoint|Description|
|:--|:--|:--|
| POST | /category | Store a newly category in storage. |
| PATCH | /category/{id} | Update the specified category in storage. |
| DELETE | /category/{id} | Remove the specified cateogory in storage. |

#### Tag

|Method|Endpoint|Description|
|:--|:--|:--|
| POST | /tag | Store a newly tag in storage. |
| PATCH | /tag/{id} | Update the specified tag in storage. |
| DELETE | /tag/{id} | Remove the specified tag in storage. |
