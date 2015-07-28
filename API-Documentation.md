Datajet's discovery platform helps your users find content they love through personalized search and recommendation APIs. To make use of the search and recommendation APIs the discovery platform needs product as well as usage data.

# API Overview

1. [Data import](#data)
    * [Product](#prddata)
    * [Usage](#udata)
    * [Adjust support](#adjust)
2. [Data export](#dataexport)

##<a name="data">1. Data</a>

#### a. Import

**<a name="prddata">Product data</a>**

Refers to entities returned in the search and recommendation APIs. Typical product data contains the title, brand, image or category of a product.

```bash
curl -XPOST  -H "Content-Type: application/json" http://hawk.euw.datajet.io/v1/product/?key=<your-key> -d ' 
[
{
  "id": "<id>",
  "title": "<title>",
  "brand": "<brand>",
  "attributes": {
    "attr1": []
  },
  "price": {
    "current": 1,
    "previous": 2,
    "currency": "usd"
  },
  "sold_count": 1,
  "stock_count": 2,
  "custom_score": 0.5,
  "seller": {
    "id": "abc",
    "rating": 4.5,
    "reviews_count": 4
  },
  "sku": "<sku>",
  "skus": [
    "sku1",
    "sku2"
  ],
  "categories": [
    [
      {
        "id": "<category-id>",
        "name": "<category-name>",
        "slug": "<category-slug>"
      }
    ],
    [
      {
        "id": "<category-id>",
        "name": "<category-name>",
        "slug": "<category-slug>"
      }
    ]
  ],
  "published_at": <timestamp-milliseconds>
},
{
 "id": "<other id>",
  "title": "<other title>",
  ...
}
]
```

**<a name="udata">Usage data</a>**

Augments product data by adding information about a user's interaction with a product. Usage data can include but is not limited to events such as purchases, views, likes or adding a product to a cart.

```bash
curl -XGET "https://pond.datajet.io/1.0/log?key=<your-authorization-key>&p=<URL-encoded JSON payload>"
```
* your-authorization-key: Your authentication key 
* p: Arbitrary payload in JSON format. Must be URL-encoded.

CORS is supported, allowing data import using Javascript tags on websites.

Example payload before URL-encoding:

```json
{
  "client": {
    "platform": "Apple iOS",
    "application": "linioApp"
  },
  "payload" : {
    "product" : {
      "brand" : "sdfsf",
      "title" : "sdfsf",
      "price" : 123.12,
      "url" : "sdfsf",
      "sku" : "sdfsf",
      "imageUrl" : "sdfsf",
      "specialPrice": 12312.12
    }
  },
  "localTimestamp": 2134234234,
  "event": "view",
  "uuid": [{
    "id": "sdkljfskjldf",
    "type": "idfa"
  },
  {"id" : 234234234,
    "type": "login"
  }]
}
```

**<a name="adjust">Import via Adjust</a>**

Product and usage data can be also imported by adding the following endpoint as [callback URL in Adjust](https://docs.adjust.com/en/callbacks/): 

`https://pond.datajet.io/1.0/log/adjust?key1=value&key2=value`

####<a name="dataexport">b. Export</a>

You can retrieve the imported usage data using the following endpoint:

```bash
curl -XGET "https://pump.datajet.io/1.0/dump?key=<your-authorization-key>&from=<unix-timestamp-in-ms>&to=<unix-timestamp-in-ms>"
```

* your-authorization-key: Your authentication key. Note: Different from authorization key for importing data.
* from: Return all data that has been imported since `<unix-timestamp-in-ms>`
* until (optional): Return all data that has been imported prior to `<unix-timestamp-in-ms>`

Product data is only exposed through the search and recommendation APIs.

## Search
#### 1. Catalog

Example for searching all products with the keyword `iphone`:

```bash
curl -XGET "http://hawk.euw.datajet.io/v1/product/q=iphone&rq=5&size=24&sort=relevance&key=<your-authorization-key>&facet=price"
```

#### 2. Instant Search

Example for finding suggestions, e.g. products, categories or searches, for the keyword `iphone`:

```bash
curl -XGET "http://seer.euw.datajet.io/v1/product/q=iphone&rq=5&size=24&sort=relevance&key=<your-authorization-key>&facet=price"
```

#### 3. Guided Search

Example for finding upto five suggestions, e.g. products, categories or searches, for the keyword `iphone`:

```bash
curl -XGET "http://hawk.euw.datajet.io/v1/guide/?q=iphone&size=5&key=<your-authorization-key>&facet=price"
```

```json
[
"6",
"case",
"5",
"5c",
"protector"
]
```

## Recommendation
#### 1. Products
#### 2. Most Viewed
#### 3. Bestsellers
#### 4. Best Deals
#### 5. Special Deals for You