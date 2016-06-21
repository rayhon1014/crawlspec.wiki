# Goal
The entity recognition engine will try to extract the entity info from the page based on 2 info you provided:
  * entity type (eg. product)
  * entity page url (eg. merchant product page url)

# How it works
## For product recognition
  * We defined the meta tags we will check for each product detailed page. Those meta tags are standardized in the Net and we support the following standards:
     * Facebook open graph (eg. og:)
     * Schema.org
     * Twitter Card
     * Google+
     * HTML seo general meta tag like title/ desc.
  * If your product detailed page doesn't support those standard meta tags, you can write your own discovery spec and it is very similar to crawl spec (ie. same in syntax and can use regex as well).
  * At runtime, our entity discovery logic will first check what entity type you are looking for. Then it will pull the the base spec. In this case, base spec is base-product.json under name "product:base". The name is important to identify the base but not the filename. Then it will extract the domain name out from your detailed page url and check if you have specify any spec for that. The check will perform under [entity type]:[domain name] across all name in the entity discovery spec. For example, if the url is from amazon, it will check "product:amazon.com" spec. The rule under the domain level spec will override the base. If not define, base level spec rules will be used.
  * You need to register your spec under: https://raw.githubusercontent.com/rayhon1014/crawlspec/master/discover/index.json


# Use Amazon as an example

## REST request
  * Simple put Amazon url after the url= like below
  * http://localhost:8008/api/entity/detect?type=product&url=https://www.amazon.com/Samsung-UN48J5000-48-Inch-1080p-Model/dp/B00WR28SA8/ref=sr_1_3?s=electronics&ie=UTF8&qid=1465850648&sr=1-3&keywords=television

## REST response
```
{
   "success":true,
   "message":"SUCCESS",
   "response":{
      "id":null,
      "detailUrl":null,
      "brand":null,
      "merchant":null,
      "siteName":null,
      "regularPrice":699.99,
      "discountPrice":377.99,
      "category":null,
      "title":"Amazon.com: Samsung UN48J5000 48-Inch 1080p LED TV (2015 Model): Electronics",
      "description":"Amazon.com: Samsung UN48J5000 48-Inch 1080p LED TV (2015 Model): Electronics",
      "currency":null,
      "imageUrl":"https://images-na.ssl-images-amazon.com/images/I/A1CGqmwwdxL._SL1500_.jpg",
      "datePublished":null,
      "rating":4.3,
      "reviewCount":776,
      "saleNum":null,
      "likeNum":null,
      "amazonSalesRank":null,
      "availability":"In Stock.",
      "amazonSalesRankText":"#211 in Electronics (See Top 100 in Electronics)|#8 in Electronics > Televisions & Video > Televisions > LED & LCD TVs",
      "isFreeShipping":true,
      "isAmazonPrime":true,
      "sharedCount":1000,
      "freeShipping":true,
      "amazonPrime":true
   }
}
```

### Note:
  * REST URL is **http://localhost:8008/api/entity/detect**
  * use **type** parameter to provide the data type. This one is a **product**. We will support **post** next.



