**Under Development**

# API Documentation

## Public API

Root Endpoint: `DOMAIN/api/v1`

### Post

#### Table Example
Column 1 | Column 2 | Column 3
--- | --- | ---
```public class HelloWorld {public static void main(String[] args) { System.out.println("Hello, World");}}``` | random text | 1234563

|Method|Endpoint|Description|
|:--|:--|:--|
| GET  | /posts  | A Listing of the posts. |
| GET  | /post/{id}  | The specified post. |

### Category

|Method|Endpoint|Description|
|:--|:--|:--|
| GET  | /categories  | A Listing of the categories. |
| GET  | /category/{id}  | The specified category. |

### Tag

|Method|Endpoint|Description|
|:--|:--|:--|
| GET | /tags | A Listing of the tags. |
| GET | /tag/{id} | The specified tag. |

## Private API

Root Endpoint: `DOMAIN/api/v1/admin`

### Post

|Method|Endpoint|Description|
|:--|:--|:--|
| POST | /post | Store a newly post in storage. |
| PATCH | /post/{id} | Update the specified post in storage. |
| DELETE | /post/{id} | Remove the specified post in storage. |

### Category

|Method|Endpoint|Description|
|:--|:--|:--|
| POST | /category | Store a newly category in storage. |
| PATCH | /category/{id} | Update the specified category in storage. |
| DELETE | /category/{id} | Remove the specified cateogory in storage. |

### Tag

|Method|Endpoint|Description|
|:--|:--|:--|
| POST | /tag | Store a newly tag in storage. |
| PATCH | /tag/{id} | Update the specified tag in storage. |
| DELETE | /tag/{id} | Remove the specified tag in storage. |


{
  "total": 10,
  "per_page": 10,
  "current_page": 1,
  "last_page": 1,
  "next_page_url": null,
  "prev_page_url": null,
  "from": 1,
  "to": 10,
  "data":[
    {
      "id": 1,
      "admin_id": 1,
      "category_id": 1,
      "title": "Title-1",
      "content": "This is 1 content.",
      "thumb_img_path": "http://sns-gazo.co/twitterheader/images/new/twitter-new-header_01994.jpg",
      "views": 0,
      "publication_status": "draft",
      "created_at": "2017-04-14 19:28:49",
      "updated_at": null,
      "deleted_at": null,
      "admin":{
        "id": 1,
        "name": "admin",
        "email": "admin@gmail.com",
        "created_at": "2017-04-14 19:28:49",
        "updated_at": "2017-04-14 19:28:49"
      },
      "category":{
        "id": 1,
        "name": "Uncategorized",
        "created_at": "2017-04-14 19:28:49",
        "updated_at": null,
        "deleted_at": null
      },
      "comments":[
        {
          "id": 1,
          "post_id": 1,
          "comment": "This is 1 comment.",
          "created_at": "2017-04-14 19:28:49",
          "updated_at": null,
          "deleted_at": null
        }
      ],
      "tags":[
        {
          "id": 1,
          "name": "tag-1",
          "created_at": "2017-04-14 19:28:49",
          "updated_at": null,
          "deleted_at": null
        }
      ]
    }
  ]
}
