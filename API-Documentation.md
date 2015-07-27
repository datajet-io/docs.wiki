Datajet's discovery platform helps your users find content they love through personalized search and recommendation APIs. To make use of the search and recommendation APIs the discovery platform needs product as well as usage data.

# APIs
## Data

Product data is the basic building block of the discovery platform, it refers to entities returned in the search and recommendation APIs. Typical product data is title, brand, image or category of a product.

Usage data augments product data by adding information about a user's interaction with a product. Usage data can include but is not limited to events such as purchases, views, likes or adding a product to a cart.

##### a. Import

Product and usage data is imported into the discovery platform using the following endpoint:

`GET http(s)://pond.datajet.io/1.0/log?key=<your-authorization-key>&p=<URL-encoded JSON payload>`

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

**Import via Adjust**

Product and usage data can be also imported by adding the following endpoint as [callback URL in Adjust](https://docs.adjust.com/en/callbacks/): 

`GET http(s)://pond.datajet.io/1.0/log/adjust?key1=value&key2=value`

##### b. Export
You can retrieve the imported usage data using the following endpoint:

`GET http(s)://pump.datajet.io/dump?key=<your-authorization-key>&from=<unix-timestamp-in-ms>&to=<unix-timestamp-in-ms>`

* your-authorization-key: Your authentication key. Note: Different from authorization key for importing data.
* from: Return all data that has been imported since `<unix-timestamp-in-ms>`
* until (optional): Return all data that has been imported prior to `<unix-timestamp-in-ms>`

Product data is only exposed through the search and recommendation APIs.

## Search
##### 1. Catalog
##### 2. Instant Search
##### 3. Guided Search

## Recommendation
##### 1. Products
##### 2. Most Viewed
##### 3. Bestsellers
##### 4. Best Deals
##### 5. Special Deals for You