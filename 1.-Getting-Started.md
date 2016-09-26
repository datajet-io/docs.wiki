Datajet's real-time discovery platform helps your users find content they love through our personalized search and merchandize APIs. To deliver highly relevant content, our platform needs data about your products and inventory as well as behavioural data.

#####How to integrate

* Import your product data using our [data API](https://github.com/datajet-io/docs/wiki/1.-Data)
* Import behavioural data using our [data API](https://github.com/datajet-io/docs/wiki/1.-Data)
* Add any of our [search](https://github.com/datajet-io/docs/wiki/2.-Search) or [merchandising APIs](https://github.com/datajet-io/docs/wiki/3.-Merchandising) to your app or website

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



##### How it works

We find content your customers love by analyzing the products you offer as well as how your customers interact with tem. For example, what are popular products? Does the user prefer a certain brand?

Here's a technical overview:

 ![](https://raw.githubusercontent.com/datajet-io/docs/master/datajet.png)
