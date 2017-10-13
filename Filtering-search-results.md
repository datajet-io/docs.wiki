
### Price filter
Search for phones that cost more than 100 but less or equal to 5000. 

```bash 
curl -XPOST "hawk.<region>.datajet.io/2.0/search/?key=<your-key>"
{
   "q": "phone",
   "filters": {
      "price": {
         "range": { "gt":100, "lte": 5000}  
      }
   }
}
```

"brand.id": ["23442", "607"],
"brand.id": ["23442", "607"],

### Filtering by any custom numeric attribute(s)
Search for tables within specified sizes. `height`/`width` should exist in custom numeric attributes of a product (`numerics` collection)
```bash 
curl -XPOST "hawk.<region>.datajet.io/2.0/search/?key=<your-key>"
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
}
```

