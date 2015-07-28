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
