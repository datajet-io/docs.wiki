# Text filters

## Fixed product attributes filters

Search for phones that belong to specific brands, under specified category.

```bash
curl -XPOST "hawk.<region>.datajet.io/2.0/search/?key=<your-key>" -d'
{
   "q": "phone",
   "filters": {
       "brand.id": ["23442", "607"],
       "category.id": ["100"]
   }
}'
```

### Other supported  filters

 * `brand.name` - by brand name
 * `brand.slug` - by brand slug, i.e. if `Cool Brand` is a name, slug is `cool-brand`
 * `category.slug` - by category slug, i.e. if `some parts` is a name, slug is `some-parts`
 * `skus` - by product skus
 * `group_id` - by product group_id
 * `seller.id` - by seller id

## Filtering by any custom product attributes.

Search for phones that have an attribute `foo` equals to `bar` or `buzz`. `foo` should exist in custom attributes of a product (`attributes` collection).

```bash
curl -XPOST "hawk.<region>.datajet.io/2.0/search/?key=<your-key>" -d'
{
   "q": "phone",
   "filters": {
      "foo": ["bar", "buzz"]
   }
}'
```




# Numeric filters

## Price filter
Search for phones that cost more than 100 but less or equal to 5000. 

```bash 
curl -XPOST "hawk.<region>.datajet.io/2.0/search/?key=<your-key>" -d'
{
   "q": "phone",
   "filters": {
      "price": {
         "range": { "gt":100, "lte": 5000}  
      }
   }
}'
```

## Filtering by any custom numeric attributes

Search for tables within specified sizes. `height`/`width` should exist in custom numeric attributes of a product (`numerics` collection).
```bash 
curl -XPOST "hawk.<region>.datajet.io/2.0/search/?key=<your-key>" -d'
{
   "q": "table",
   "filters": {
      "numerics.height": {
         "range": { "lt": 1500}  
      },
      "numerics.width": {
         "range": { "gt": 1000, "lt": 1500}  
      }
   }
}'
```

