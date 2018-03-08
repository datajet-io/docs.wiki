### Overview

Datajet's real-time discovery platform helps your users find content they love through our personalized search and merchandize APIs. To deliver highly relevant content, our platform needs data about your products and inventory as well as behavioural data.

You can find a [quick start guide](#quick-start) at the bottom of this page.

##### How to integrate

* Import your product data using our [data API](https://github.com/datajet-io/docs/wiki/1.-Data)
* Import behavioural data using our [data API](https://github.com/datajet-io/docs/wiki/1.-Data)
* Add any of our [search](https://github.com/datajet-io/docs/wiki/3.-Search) or [merchandising APIs](https://github.com/datajet-io/docs/wiki/4.-Merchandising) to your app or website

##### Authentication

All API requests must be authenticated using your authentication key. It must be passed as URL parameter `key` in every request.

##### Common Parameters 

Region

Some of our services require you to specify a region, denoted by the `<region>` placeholder. The following regions are available:

- US East: Use `use` as region parameter
- South America East: Use `sae` as region parameter
- South East Asia: Use `apse` as region parameter
- Europe West: Use `euw` as region parameter

It is highly recommended to pick the region closest to your customer base to minimize network latency.


Size

Using the `size` URL parameter the number of returned items in an result can be limited. Limiting results if the number of displayed items is fixed is highly encouraged for performance reasons.

#### Error handling
The API follows HTTP standard [status codes](http://www.restapitutorial.com/httpstatuscodes.html) in reporting success/error status for a request. A caller should check the status code after any request to determine the status of it.

Here are some common codes and possible reasons of an error along with the resolution path:

 * `400 Client Error` the request payload is not valid(either malformed or mandatory fields are not set, etc.). Make sure the request body meets all requirements.
 * `401 Unauthorised` a handler requires authentication key that was not provided or failed to pass. Check the API key.
 * `429 Too Many Requests` a quota for the particular key has been exceeded. Decrease request rate.
 * `503 Service Unavailable` a service is overloaded atm. Do a retry later on and/or decrease the load if this is possible.
 
In case of an error the API might include a json payload with the additional explanation:
`{"status": "error", "message": "error message"}`

### Quick Start

In this example we're adding products to the datajet platform and search for them after importing.

1. Import data

In this example we'll import some crackers for our online food store to make them searchable using datajet.

Make sure to replace the ```<authKey>``` placeholder in the example request with your admin authentication key, the admin keys are required for importing, updating and deleting data.

```bash
curl --request POST \
  --url 'https://fisherman.datajet.io/2.0/product/?key=<authKey>' \
  --header 'content-type: application/json' \
  --data '[
  {
    "attributes": {
      "ingredients": [
        "wheat",
        "sugar"
      ]
    },
    "id": "1a",
    "group_id": "1",
    "title": "Moonshine Crackers",
    "brand": {
      "id": "1",
      "name": "FineCrackers",
      "slug": "fine-crackers"
    },
    "price": {
      "current": 1.23,
      "previous": 2.99,
      "currency": "usd"
    },
    "sales_count": 1,
    "stock_count": 2,
    "skus": [
      "1"
    ],
    "main_category": [
      {
        "id": "a",
        "name": "All Products",
        "slug": "all-products"
      }
    ],
    "categories": [
      [
        {
          "id": "b",
          "name": "Crackers",
          "slug": "crackers"
        }
      ]
    ],
    "images": [
      "http://mydomain.com/images/1-large.jpg"
    ],
    "published_at": 1474890946,
    "numerics": {
      "height": 20.1
    },
    "payload": {
      "foo": "field"
    }
  },
  {
    "attributes": {
      "ingredients": [
        "wheat",
        "sugar",
        "strawberry"
      ]
    },
    "id": "1b",
    "group_id": "1",
    "title": "Strawberry Crackers",
    "brand": {
      "id": "1",
      "name": "FineCrackers",
      "slug": "fine-crackers"
    },
    "price": {
      "current": 3.99,
      "currency": "usd"
    },
    "sales_count": 3,
    "stock_count": 4,
    "skus": [
      "1"
    ],
    "main_category": [
      {
        "id": "a",
        "name": "All Products",
        "slug": "all-products"
      }
    ],
    "categories": [
      [
        {
          "id": "b",
          "name": "Crackers",
          "slug": "crackers"
        }
      ]
    ],
    "images": [
      "http://mydomain.com/images/1-large.jpg"
    ],
    "published_at": 1474890946,
    "numerics": {
      "height": 10.1
    },
    "payload": {
      "payment": "visa"
    }
  }
]'
```

2. Searching

Now you are ready to use any of datajet's search API. As an example, let's find some crackers by searching using the keyword ```cracker```:

```bash
curl -XGET "https://hawk.usw.datajet.io/2.0/product/?q=cracker&key=<authKey>"

```

which returns


```bash
{
	"status": "ok",
	"id": "95e3551735835784c3e947c95e0c95b1a0b2bd9d",
	"count": 2,
	"items": [
		{
			"attributes": {
				"ingredients": [
					"wheat",
					"sugar",
					"strawberry"
				]
			},
			"brand": {
				"id": "1",
				"name": "FineCrackers",
				"slug": "fine-crackers"
			},
			"categories": [
				[
					{
						"id": "b",
						"name": "Crackers",
						"slug": "crackers"
					}
				]
			],
			"group_id": "1",
			"id": "1b",
			"images": [
				"http://mydomain.com/images/1-large.jpg"
			],
			"numerics": {
				"height": 10.1
			},
			"payload": {
				"payment": "visa"
			},
			"price": {
				"currency": "usd",
				"current": 3.99,
				"previous": 5.99
			},
			"published_at": 1474890946,
			"sales_count": 3,
			"scheme_version": "1.0",
			"skus": [
				"1"
			],
			"stock_count": 4,
			"title": "Strawberry Crackers"
		},
		{
			"attributes": {
				"ingredients": [
					"wheat",
					"sugar"
				]
			},
			"brand": {
				"id": "1",
				"name": "FineCrackers",
				"slug": "fine-crackers"
			},
			"categories": [
				[
					{
						"id": "b",
						"name": "Crackers",
						"slug": "crackers"
					}
				]
			],
			"group_id": "1",
			"id": "1a",
			"images": [
				"http://mydomain.com/images/1-large.jpg"
			],
			"numerics": {
				"height": 1000.1
			},
			"payload": {
				"foo": "field"
			},
			"price": {
				"currency": "usd",
				"current": 1.23,
				"previous": 2.99
			},
			"published_at": 1474890946,
			"sales_count": 1,
			"scheme_version": "1.0",
			"skus": [
				"1"
			],
			"stock_count": 2,
			"title": "Moonshine Crackers"
		}
	]
}

```

Often it is necessary to customize the search, e.g. limiting search results to specific attributes. For example, we want to give users the ability to search for cracker that contain a specific ingredient. To do this we setup a facet in our search on the ```ingredient``` attribute:

```bash
curl -XGET "https://hawk.usw.datajet.io/2.0/product/?q=cracker&facet=ingredients&key=<authKey>"

```

which returns

```bash
{
	"status": "ok",
	"id": "bdef453d51762b0f8d054f0a56e9028262dcb66d",
	"count": 2,
	"items": [
		{
			"attributes": {
				"ingredients": [
					"wheat",
					"sugar",
					"strawberry"
				]
			},
			"brand": {
				"id": "1",
				"name": "FineCrackers",
				"slug": "fine-crackers"
			},
			"categories": [
				[
					{
						"id": "b",
						"name": "Crackers",
						"slug": "crackers"
					}
				]
			],
			"group_id": "1",
			"id": "1b",
			"images": [
				"http://mydomain.com/images/1-large.jpg"
			],
			"numerics": {
				"height": 10.1
			},
			"payload": {
				"payment": "visa"
			},
			"price": {
				"currency": "usd",
				"current": 3.99,
				"previous": 5.99
			},
			"published_at": 1474890946,
			"sales_count": 3,
			"scheme_version": "1.0",
			"skus": [
				"1"
			],
			"stock_count": 4,
			"title": "Strawberry Crackers"
		},
		{
			"attributes": {
				"ingredients": [
					"wheat",
					"sugar"
				]
			},
			"brand": {
				"id": "1",
				"name": "FineCrackers",
				"slug": "fine-crackers"
			},
			"categories": [
				[
					{
						"id": "b",
						"name": "Crackers",
						"slug": "crackers"
					}
				]
			],
			"group_id": "1",
			"id": "1a",
			"images": [
				"http://mydomain.com/images/1-large.jpg"
			],
			"numerics": {
				"height": 1000.1
			},
			"payload": {
				"foo": "field"
			},
			"price": {
				"currency": "usd",
				"current": 1.23,
				"previous": 2.99
			},
			"published_at": 1474890946,
			"sales_count": 1,
			"scheme_version": "1.0",
			"skus": [
				"1"
			],
			"stock_count": 2,
			"title": "Moonshine Crackers"
		}
	],
	"facets": {
		"ingredients": [
			{
				"text": "sugar",
				"count": 2
			},
			{
				"text": "wheat",
				"count": 2
			},
			{
				"text": "strawberry",
				"count": 1
			}
		]
	}
}

```

Faceting on the attribute returns you all the different values of ```ingredients``` in the response in the ```facet``` field, including frequency of occurrences in your data. You can then use ```filter``` to limit the results to a particular type, e.g. when the user ticks / unticks specific facet values in the search user interface. Check our [search](https://github.com/datajet-io/docs/wiki/3.-Search) docs for other possibilties to customize searches.