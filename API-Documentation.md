**Under Development**

# Table Of Contents
+ [Post](#post)
    + [Create a post](#create-a-post)
    + [Edit a post](#edit-a-post)
    + [Update publication status of post](#update-publication-status-of-post)
    + [Delete a post](#delete-a-post)
    + [Show posts](#show-posts)
    + [Show a post](#show-a-post)
+ [Category](#category)
    + [Create a category](#create-a-category)
    + [Edit a category](#edit-a-category)
    + [Delete a category](#delete-a-category)
    + [Show categories](#show-categories)
+ [Tag](#tag)
    + [Edit a tag](#edit-a-tag)
    + [Delete a tag](#delete-a-tag)
    + [Show tag](#show-tag)

# Post

## Create a post

### URL
+ `/admin/post/create`
+ Required: `id=[integer]`

### Method
+ `GET`

### Request
+ **Content:**
```
{
  "admin_id": 1,
  "category_id": 1,
  "title": "here is a title",
  "content": "here is contents",
  "thumb_img_path": "/path/to/thumb_img_path",
  "publication_status": "public",
  "tags": [
    {
      "name": "new-or-old-tag-name"
    },
    {
      "name": "new-or-old-tag-name-2"
    }
  ]
}
```

### Success Response
+ **Code:** `200`
+ **Content:**
```
{
  "id": 1
}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Edit a post

### URL
+ `/admin/post/:id/edit`
+ Required: `id=[integer]`

### Method
+ `GET`

### Request
+ **Content:**
```
{
  "admin_id": 1,
  "category_id": 1,
  "title": "here is a title",
  "content": "here is contents",
  "thumb_img_path": "/path/to/thumb_img_path",
  "publication_status": "public",
  "tags": [
    {
      "name": "new-or-old-tag-name"
    },
    {
      "name": "new-or-old-tag-name-2"
    }
  ]
}
```

### Success Response
+ **Code:** `200`
+ **Content:**
```
{
  "id": 1
}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Update publication status of post

### URL
+ `/admin/post/:id/update`
+ Required: `id=[integer]`

### Method
+ `GET`

### Requst
+ **Content:**
```
{
  "publication_status": "public"
}
```

### Success Response
+ **Code:** `200`
+ **Content:**
```
{
  "id": 1
}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Delete a post

### URL
+ `/admin/post/:id/delete`
+ Required: `id=[integer]`

### Method
+ `DELETE`

### Success Response
+ **Code:** `200`
+ **Content:**
```
{}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Show posts

### URL
+ `/posts`
+ Required: `id=[integer]`
+ Parameter: `?page=[integer]`

### Method
+ `GET`

### Success Response
+ **Code:** `200`
+ **Content:**
```
{
  "total": 1,
  "per_page": 10,
  "current_page": 1,
  "last_page": 1,
  "next_page_url": null,
  "prev_page_url": null,
  "from": 1,
  "to": 1,
  "data": [{
    "id": 1,
    "admin_id": 1,
    "category_id": 1,
    "title": "Title-1",
    "content": "This is 1 content.",
    "thumb_img_path": "path/to/img",
    "views": 0,
    "publication_status": "draft",
    "publication_date": null,
    "created_at": "2017-04-06 03:05:09",
    "updated_at": null,
    "deleted_at": null,
    "admin": {
      "id": 1,
      "name": "admin",
      "email": "email-address",
      "created_at": "2017-04-06 03:05:09",
      "updated_at": "2017-04-06 03:05:09"
    },
    "category": {
      "id": 1,
      "name": "Uncategorized",
      "created_at": "2017-04-06 03:05:09",
      "updated_at": null,
      "deleted_at": null
    },
    "comments": [{
      "id": 1,
      "post_id": 1,
      "comment": "This is 1 comment.",
      "created_at": "2017-04-06 03:05:09",
      "updated_at": null,
      "deleted_at": null
    }],
    "tags": [{
      "id": 1,
      "name": "tag-1",
      "created_at": "2017-04-06 03:05:09",
      "updated_at": null,
      "deleted_at": null
    }]
  }]
}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
  {
    "message": "NOT FOUND",
    "errors": []
  }
```

## Show a post

### URL
+ `/post/:id`

### Method
+ `GET`

### Success Response
+ **Code:** `200`
+ **Content:**
```
{
  "id": 1,
  "admin_id": 1,
  "category_id": 1,
  "title": "Title-1",
  "content": "This is 1 content.",
  "thumb_img_path": "path/to/img",
  "views": 0,
  "publication_status": "draft",
  "publication_date": null,
  "created_at": "2017-04-06 03:05:09",
  "updated_at": null,
  "deleted_at": null,
  "admin": {
    "id": 1,
    "name": "admin",
    "email": "email-address",
    "created_at": "2017-04-06 03:05:09",
    "updated_at": "2017-04-06 03:05:09"
  },
  "category": {
    "id": 1,
    "name": "Uncategorized",
    "created_at": "2017-04-06 03:05:09",
    "updated_at": null,
    "deleted_at": null
  },
  "comments": [{
    "id": 1,
    "post_id": 1,
    "comment": "This is 1 comment.",
    "created_at": "2017-04-06 03:05:09",
    "updated_at": null,
    "deleted_at": null
  }],
  "tags": [{
    "id": 1,
    "name": "tag-1",
    "created_at": "2017-04-06 03:05:09",
    "updated_at": null,
    "deleted_at": null
  }]
}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

****

# Category
## Create a category

### URL
+ `/admin/category/create`
+ Required: `id=[integer]`

### Method
+ `GET`

### Request
+ **Content:**
```
{
  "name": "new-categorys"
}
```

### Success Response
+ **Code:** `200`
+ **Content:**
```
{
  "id": 1
}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Edit a category

### URL
`/admin/category/:id/edit`
Required: `id=[integer]`

### Method
+ `GET`

### Request
+ **Content:**
```
{
  "name": "new-categories"
}
```

### Success Response
+ **Code:** `200`
+ **Content:**
```
{
  "id": 1
}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Delete a category

### URL
+ `/admin/category/:id/delete`
+ Required: `id=[integer]`

### Method
+ `DELETE`

### Success Response
+ **Code:** `200`
+ **Content:**
```
{}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Show categories

### URL
+ `/categories`

### Method
+ `GET`

### Success Response
+ **Code:** `200`
+ **Content:**
```
[
  {
    "id": 1,
    "name": "Uncategorized",
    "created_at": "2017-02-19 04:00:28",
    "updated_at": null,
    "deleted_at": null
  },
  {
    "id": 2,
    "name": "category-2",
    "created_at": "2017-02-19 04:00:28",
    "updated_at": null,
    "deleted_at": null
  }
]
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
  {
    "message": "NOT FOUND",
    "errors": []
  }
```

****

# Tag
## Edit a tag

### URL
+ `/admin/tag/:id/edit`
+ Required: `id=[integer]`

### Method
+ `GET`

### Request
+ **Content:**
```
{
  "name": "new-tag"
}
```

### Success Response
+ **Code:** `200`
+ **Content:**
```
{
  "id": 1
}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Delete a tag

### URL
+ `/admint/tag/:id/delete`
+ Required: `id=[integer]`

### Method
+ `DELETE`

### Success Response
+ **Code:** `200`
+ **Content:**
```
{}
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
{
  "message": "NOT FOUND",
  "errors": []
}
```

## Show tag

### URL
+ `/tags`

### Method
+ `GET`

### Success Response
+ **Code:** `200`
+ **Content:**
```
[
  {
    "id": 1,
    "name": "tag-1",
    "created_at": "2017-02-19 04:00:28",
    "updated_at": null,
    "deleted_at": null
  },
  {
    "id": 2,
    "name": "tag-2",
    "created_at": "2017-02-19 04:00:28",
    "updated_at": null,
    "deleted_at": null
  }
]
```

### Error Response
+ **Code:** `404 NOT FOUND`
+ **Content:**
```
  {
    "message": "NOT FOUND",
    "errors": []
  }
```
