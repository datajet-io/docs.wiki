Getting [product](#prddata) and [behavioural](#udata) data into the discovery platform is the prerequisite for making the search and feed APIs work.

All data imported is processed and updated in real-time.

##Importing, updating and deleting data

###<a name="prddata">Product data</a>

Refers to entities returned in the search and recommendation APIs. Typical product data contains the title, brand, image or category of a product.

There are two ways of uploading your product to the discovery platform, fields are mandatory unless noted otherwise: 

1. [Batch product import](#batch): Must be used if your are uploading all of your product data for the first time or need to reset the existing data. Unlike atomic product imports, batch imports will lead to all existing product data being deleted.

2. [Atomic product import](#atomic): Allows you to perform [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations on your product data. A product will be updated instead of imported if the product id is already existing. 

####<a name="batch">Batch product import</a>

Three steps are necessary to successfully complete the batch product import:

**1. Open import queue**
```bash
curl -XPOST http://hawk.<region>.datajet.io/1.1/all/product/start?key=<authKey>
```

Example success response:
```json
{
    "status": "ok"
}
```

Example failed response:
```json
{
    "status": "error",
    "message": "There is already a unfinished fullimport"
}
```

**2. Insert products**

Post one or more products as JSON array:

```bash
curl -XPOST  -H "Content-Type: application/json" http://hawk.euw.datajet.io/1.1/all/product/?key=<authKey> -d '
[
   {
      "id": "243242",
      "title": "What a nice product",
      ...
   },
   ...
]
```
It is possible to provide gzipped request body, i.e gzipped products json array. In this case the `compressed=true` query parameter is required. E.g. 
```bash
echo '[
   {
      "id": "243242",
      "title": "What a nice product",
      ...
   },
   ...
]' | gzip | curl -XPOST  http://hawk.<region>.datajet.io/1.1/all/product/?key=<authKey>&compressed=true -d "@-"
```

**3. Close import queue**

Once you inserted all products closing the queue will activate all imported products in step 2). Closing the import queue will only work in this conditions:
* At least 500 products have been successfully imported
* At least %30 percent of old product index count successfully imported.

**Important: All existing product data will be deleted when you call this endpoint!**
 
```bash
curl -XPOST http://hawk.<region>.datajet.io/1.1/all/product/finish?key=<authKey>
```

Example success response:
```json
{
    "status": "ok"
}
```

Example failed response:
```json
{
    "status": "error",
    "message": "New index has 0 products. It should be minimum 1000"
}
```

**Cancel batch import**

If you wish to abort a batch process the following endpoint must be called:

```bash
curl -XPOST http://hawk.<region>.datajet.io/1.1/all/product/cancel?key=<authKey>
```

It makes sure that any unwanted data is purged and caches are cleared.

Example success response:
```json
{
    "status": "ok"
}
```

Example failed response:
```json
{
    "status": "error",
    "message": "There is no fullimport found."
}
```

####<a name="atomic">Atomic product import</a>

```bash
curl -XPOST  -H "Content-Type: application/json" http://hawk.<region>.datajet.io/1.1/product/?key=<authKey> -d ' 
[
{
  "attributes": {
    "color": ["black", "white"] // Product attributes, e.g. color. Arbitrary number of attributes can be included, an attribute value must be always of type string.
  }, // (optional)
  "id": "<id>", // Unique product ID
  "title": "<title>", // Product title
  "brand": {
    "id": "<brand_id>", // Unique brand ID
    "name": "<brand_name>", // Brand name
    "slug": "<brand_slug>", // Brand name as it appears in the URL, e.g., nike (optional)
  },
  "price": {
    "current": 1, // Current price
    "previous": 2, // Previous price if the current price is discounted (optional)
    "currency": "usd"
  },
  "sold_count": 1, // Absolute number of units sold (optional)
  "stock_count": 2, // Absolute number of units in stock (optional)
  "custom_score": 0.5, // Relative boosting of the product in a result. 1 means there is no boosting. Less than 1 deboosts item. (optional)
  "seller": { 
    "id": "abc", // Unique seller ID
    "rating": 4.5, // Seller rating (optional)
    "reviews_count": 4 // Absolute number of seller reviews (optional)
  },
  "sku": "<sku>", // (Master) Product SKU
  "skus": [ // Child product SKUs (optional)
    "sku1",
    "sku2"
  ],
  "categories": [
    [
      {
        "id": "<category-id>", // Category ID
        "name": "<category-name>", // Name of the category
        "slug": "<category-slug>" // Name as it appears in the URL, e.g. sneaker-shoes (optional)
      }
    ],
    [
      {
        "id": "<category-id>",
        "name": "<category-name>",
        "slug": "<category-slug>"
      }
    ]
  ], (optional)
  "published_at": <Unixstamp>, // Timestamp when the product is published, seconds since epoch
  "payload": { "foo" : "field"} // Payload let's you include any arbitrary JSON data with the item that needs to be retrieved when searching. Payload must not exceed 10KB in size. (optional)
},
{
 "id": "<other id>",
  "title": "<other title>",
  ...
}
]
```

##### Deleting or updating

```bash
curl -XDELETE  https://hawk.<region>.datajet.io/1.0/product/<productId> 
```

###<a name="udata">Behavioural data</a>

Augments product data by adding information about a user's interaction with a product. Behavioural data can include but is not limited to events such as purchases, views, likes or adding a product to a cart. You can add behavioural data by calling the following endpoint:

```bash
curl -XGET "https://pond.datajet.io/1.0/log?key=<authKey>&p=<URL-encoded JSON payload>"
```

Parameters:
* p: Arbitrary payload in JSON format. Must be URL-encoded.

CORS is supported, allowing data import using Javascript tags on websites. The endpoint is schemaless and will accept any valid JSON data as payload. An example payload before URL-encoding:

```json
{
  "client": {
    "platform": "Apple iOS",
    "application": "myApp"
  },
  "payload" : {
    "product" : {
      "brand" : "foo",
      "title" : "bar",
      "price" : 123.12,
      "url" : "www.foobar.com",
      "sku" : "FOO12",
      "imageUrl" : "www.foobar.com/foo.png",
      "specialPrice": 12.12
    }
  },
  "localTimestamp": 2134234234,
  "event": "view",
  "uuid": [{
    "id": "1234",
    "type": "idfa"
  },
  {"id" : 1232323,
    "type": "login"
  }]
}
```

**<a name="adjust">Import via Adjust</a>**

Product and usage data can be also imported by adding the following endpoint as [callback URL in Adjust](https://docs.adjust.com/en/callbacks/): 

`https://pond.datajet.io/1.0/log/adjust?key1=value&key2=value`

##<a name="dataexport">Exporting data</a>

You can retrieve the imported usage data using the following endpoint:

```bash
curl -XGET "https://pump.datajet.io/1.1/dump?key=<authKey>&from=<unix-timestamp-in-ms>&until=<unix-timestamp-in-ms>"
```

Parameters:
* Note: `<authKey>` is different from the authentication key used for other API requests.
* from: Return all data that has been imported since `<unix-timestamp-in-ms>`
* until (optional): Return all data that has been imported prior to `<unix-timestamp-in-ms>`
* source (optional): Return data only from the specified source

Product data is only exposed through the search and recommendation APIs.