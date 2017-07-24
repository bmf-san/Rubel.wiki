# Public API

Root Endpoint: `API_DOMAIN/v1`

## Post

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| GET  | /posts | none | ?page=[integer] | A Listing of the posts. |
| GET  | /posts/:id | id=[integer] | none | The specified post. |

## Category

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| GET  | /categories | none | none | A Listing of the categories. |
| GET  | /categories/:id | id=[integer] | none | The specified category. |

## Tag

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| GET | /tags | none | none | A Listing of the tags. |
| GET | /tags/:id | id=[integer] | none | The specified tag. |

## Config

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| GET | /configs | none | none | A Listing of the configs. |

# Private API

Root Endpoint: `DOMAIN/api/v1/admin`

You need to set a JSON Web Token to Authorization header to call Private API. 

## Authentication

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| POST | /authenticate | none | none | Get a JSON Web Token by credentials. |

## Post

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| POST | /posts | none | none | Store a newly post in storage. |
| PATCH | /posts/:id | id=[integer] | none | Update the specified post in storage. |
| DELETE | /posts/:id | id=[integer] | none | Remove the specified post in storage. |

## Category

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| POST | /categories | none | none | Store a newly category in storage. |
| PATCH | /categories/:id | id=[integer] | none | Update the specified category in storage. |
| DELETE | /categories/:id | id=[integer] | none | Remove the specified cateogory in storage. |

## Tag

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| POST | /tags | none | none | Store a newly tag in storage. |
| PATCH | /tags/:id | id=[integer] | none | Update the specified tag in storage. |
| DELETE | /tags/:id | id=[integer] | none | Remove the specified tag in storage. |

## Config

|Method|Endpoint|Required URL Params|Optional URL Params|Description|
|:--|:--|:--|:--|:--|
| PATCH | /configs | none | none | Update the specified configs in storage. |