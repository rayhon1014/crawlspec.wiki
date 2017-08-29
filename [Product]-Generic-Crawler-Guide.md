# What is it?
It provides an generic way for crawling entities like deals, user profiles and articles. 

# How to add new website into crawling batch?
Check out the specs under this repo: https://github.com/rayhon1014/crawlspec
	
# How does the `crawl spec` file looks like?
### Example: Crawl Spec (in XPath)
```
{
  "name":"crawl www.overstock.com deals",
  "model": "com.ctx.crawler.model.Product",
  "urls":[
    "http://www.overstock.com/Electronics/Computers-Tablets/473/dept.html?TID=TN:ELEC:Comp !! category=Computers and Teblets",
    "http://www.overstock.com/Electronics/Televisions/2171/cat.html?TID=TN:ELEC:TvVideo !! category=TV",
    "http://www.overstock.com/Electronics/Home-Theater-Audio/5/dept.html?TID=TN:ELEC:HomeTheaterAudio !! category=Home Theater and Audio",
    "http://www.overstock.com/Electronics/Cameras-Camcorders/6/dept.html?TID=TN:ELEC:CameraCamcord !! category=Cameras",
  ],
  "list_xpath":"//ul[contains(@id,'result-products')]//li[contains(@class,'product')]//div[contains(@class,'product-content')]",
  "fields":{
    "siteName": "##www.overstock.com",
    "title": "//span[contains(@class,'pro-name')]",
    "category": "$$category",
    "imageUrl": "//div[contains(@class,'img-middle')]//img/@src",
    "reviewNum": "//span[contains(@class,'reviewcount')] !! ([0-9]+)",
    "discountPrice": "//span[contains(@class,'you-save')]//strong !! ([0-9]*\\.?[0-9]+)",
    "detailUrl": "//a[contains(@class,'pro-thumb')]/@href",
    "regularPrice":"//span[contains(@class,'reference-price')]"
  }
}
```
  * **name**: name of your crawl job
  * **model**: what entity you want the crawl fields populate to? If not specify, it will return as list of map in json format.
  * **urls**: the list of URLs where the crawler should crawl?
    * it can be URL template when you want to handle pagination. See detail in **[Urls Template Definitions](https://gitlab.com/rayhon/contextforce/wikis/crawler-design#urls-template-definitions)** table.
    * it can be a page that contains a list of URLs. If so, we prefix it with **index:** and specify how to get the urls using xpath. For detail, check [URL Discovery](#url-discovery)
    * it can be a sitemap that provides a list of URLs. If so, we prefix it with **sitemap:**. We handle nested sitemap. For detail, check [URL Discovery](#url-discovery)
  * **list_xpath**: if the url provide is a list page, we need to know how to identify the items in the page (NOTE: use **list_path** if you want to use css selector)
  * **path_type**: it tells the crawler what parser path you are using. Values could be: json, xpath and css. Default is "css". It is an optional field. If you don't specify, crawler will try to detect your path and determine. But it is highly recommended you specify it.
  * **fields**: it defines field mapping and if you later want to map to the entity under **model**, you should put the field name as same the one in the entity.
    * __field__ - is the field name of the model class.
    * __value__ 
      * contains field xpath/cssPath and regex delimited by `"!!"`
      * ##value - constant
      * $$key - reference url context value of the field named "key"


### Example: Crawl Spec (in CSS Path)
This example use CSS selector instead of xpath and you can see it is cleaner.

```
{
  "name":"crawl slickdeals",
  "model": "com.fp.ecommerce.model.Deal",
  "urls":[
    "http://slickdeals.net/?page=1"
  ],
  "list_path":"div[class~=fpGridBox.*grid.*frontpage]",
  "fields":{
    "siteName": "##slickdeals.net",
    "title": "a[class~=itemTitle]",
    "category": "##Electronic",
    "imageUrl": "div[class~=imageContainer] img/@src|data-original",
    "dealPrice": "div[class~=itemPrice]",
    "merchant": "a[class~=itemStore]",
    "salePitch": "div[class~=priceInfo]",
    "detailUrl": "a[class~=itemTitle]/@href"
  }
} 
```
  * We use jsoup selector syntax here. You can look at this [link](https://jsoup.org/cookbook/extracting-data/selector-syntax) for the path syntax.

### Example: Crawl Spec (in JSON)
If result is json, we can use json path
```
{
  "name":"jinx.com deals",
  "model": "com.fp.ecommerce.model.Deal",
  "urls":[
    "https://www.jinx.com/list/gen/onsale/"
  ],
  "list_path":"$.Products[?(@.IsOnSale == true)]",
  "path_type":"json",
  "fields":{
    "siteName": "##www.jinx.com",
    "title": "ProductPageTitle",
    "category": "##games",
    "imageUrl": "DetailsImagePath",
    "desc": "Description",
    "regularPrice": "PriceRange",
    "dealPrice": "SalePriceRange",
    "detailUrl": "UrlDetailsPage"
  }
}
```
  * We use json path for this. You can look at this [link](https://github.com/jayway/JsonPath) for the path syntax.

## Urls Template Definitions

__Each url has 3 style__

1. **Page range** Eg. ##1-10## is from page 1 to page 10.
2. **Page enum** Eg. ##1,3,5## is page 1, page 3 and page 5.
3. **Page offset** Eg. ##1|5|11## is page 1, page 6 and page 11.

__URL Context__ 

1. You can specify key=value pairs after !! of the url template. The key=value pairs will be available over the time you parse the content of the url and you can reference it thru $$key in the field info.
2. There are some special keys that have other meanings:
   * __listPath__ - this is to override the global list path, if you do list_xpath, you need to use xpath here.
   * __cssSelector__ - this will be used to select the urls over url discovery process. See `Url Discovery` below for more detailed. 

## Url Discovery
```
{
  "name":"crawl site1 deals",
  "model": "com.webui.model.Deal",
  "urls":[
    "sitemap://fortune.com/sitemap.xml",
    "index://electronics.woot.com/?ref=el_gh_el_3 !! cssSelector=a[href*=http://electronics.woot.com/plus/]/@href"
  ],
  "list_xpath":"list_xpath_global",
  "fields":{
    "siteName": "##site1.com",
    "title": "title_xpath",
    "price": "price_xpath !! price_regex",
    "category" : "$$category"
  }
}
```
  * If your url list is dynamic, you may need a 2 level crawl. Currently, the code supports nested sitemap and index page. For the index page, you can use cssSelector to select the urls you want to obtain from the index page.
  * Both sitemap and index url supports the same url pagination syntax and url context as well.
  * cssSelector is optional. If you don't specify, default will use a[href]. It means extract href field from <a> element.
  * cssSelector is jsoup selector. It supports predicate so you can use it to filter out the urls you want to extract. However, cssSelector can only select element but not attribute value. I have extended it so you can use /@attr at the end of the selector to extract the field value. See the example above that i just want to extract url so i need to put /@href at the end and the "a[predict]" is the condition to select the right <a> element.


## Real `crawl spec` example to crawl groupon.com

### Test it
* Bring up the server that listens to 8008 for http

```
DO POST with URL: http://localhost:8008/api/deals/crawl?save=true
{
  "name":"crawl groupon.com deals",
  "model": "com.fp.ecommerce.model.Deal",
  "urls":[
    "https://www.groupon.com/goods/electronics?page=1"
  ],
  "list_xpath":"//figure[contains(@class, 'deal-card')]",
  "fields":{
    "siteName": "##www.groupon.com",
    "title": "//p[contains(@class, 'deal-title')]",
    "category": "##electronics",
    "imageUrl": "//a[contains(@class,'deal-tile-inner')]//img/@data-original",
    "desc": "//figcaption//div[contains(@class, 'description')]/p",
    "regularPrice": "//figcaption//p[contains(@class, 'deal-price')]//s[contains(@class, 'original-price')]",
    "dealPrice": "//figcaption//p[contains(@class, 'deal-price')]//s[contains(@class, 'discount-price')]",
    "detailUrl": "//a[contains(@class, 'deal-tile-inner')]/@href",
    "saleNum": "//p[contains(@class, 'quantity-bought')]",
    "likeNum": "//div[contains(@class, 'rating-count')]"
  }
}
```
### Result
```

{
"success": true
"message": "SUCCESS"
"response": [48]
0:  {
"id": "d8ef597126969e4c2480349ada57a7ae"
"detailUrl": "http://www.groupon.com/deals/gg-12-month-xbox-live-gold-membership-6"
"imageUrl": "https://img.grouponcdn.com/deal/6x5roJDkjnHfabYmTfcF/3F-700x420/v1/t300x182.jpg"
"crawlTime": "2016-04-29T09:59:41.149Z"
"category": "electronics"
"title": "12-Month Xbox Live Gold Membership"
"dealPrice": 49.99
"regularPrice": 59.99
"desc": "12-month subscription to Xbox Live Gold enables advanced multiplayer options and provides access to free and discounted games"
"siteName": "www.groupon.com"
}-
1:  {
"id": "a47096bcef66add49287ea89c5950f12"
"detailUrl": "http://www.groupon.com/deals/gg-party-block-bluetooth-2-speaker-set-1"
"imageUrl": "https://img.grouponcdn.com/deal/2Majti8cWsrLoDQ1hZnQHyeaDYfi/2M-960x576/v1/t300x182.jpg"
"crawlTime": "2016-04-29T09:59:41.149Z"
"category": "electronics"
"title": "Party Block Bluetooth 2-Speaker Set"
"dealPrice": 99.99
"regularPrice": 299.99
"desc": "Portable, cordless speaker set comes with two 5W speakers and a base transmitter with a wireless range of up to 80’"
"siteName": "www.groupon.com"
}
...

```

## Improvement for crawler
  * Extract data behind log-in (protected data)
  * Extract data from js load (We can use headless browser to crawl first):
  * Clean data
    * "Datoin" platform allows one to plug in any desired component in the crawling pipeline.
  * Schedule for data fetching:
    * Majority of the use cases of crawling is not a one-time activity. It may be scheduled or continuously crawled to get fresh data	
  * Data export
    * Format: csv, json, xml	
    * How to get: download file, REST api, data store like mongodb, mysql, cloud storage(s3, google storage) with webhook?



