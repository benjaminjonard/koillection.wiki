A scraper builder is being implemented. For now it only provides some basic feature but it should still cover most usage.
The scraper supports HTML pages (XML should work too, but require more tests) and JSON APIs.

:warning: Keep in mind that this feature is experimental, some bugs are expected.

## How to use the scraper builder 
The syntax used is based on xPath, you can find a tutorial here for exemple: https://www.w3schools.com/xml/xpath_intro.asp.

I would recommend using a browser extension like [Try xPath](https://addons.mozilla.org/fr/firefox/addon/try-xpath/) to test your xPath expressions.

Here is an example for Discogs

![Firefox_Screenshot_2023-08-05T12-51-42 033Z](https://github.com/benjaminjonard/koillection/assets/20560781/a6cbb27f-e946-4071-86a3-455fda4a2101)


1. xPath for the item name.
2. URL pattern this scraper will be used for. Optional, it only speeds up the process by automatically selecting the correct scraper based on the provided URL.
3. xPath for the image src, must be an URL (the image will be downloaded from that URL on item submit).
4. xPaths for additionnal data

## Syntax

Here the full xPath from previous example: 

![Firefox_Screenshot_2023-07-27T09-36-57 916Z](https://github.com/benjaminjonard/koillection/assets/20560781/4392de65-d57b-40c6-9823-0a8410819dcc)

As mentionned above, the scraper uses xPath syntax. 

But on top of that **each xPath MUST be wrapped around #**. This allows to use multiple xPaths for the same field. 

In the example `#//h1/span/a/text()# - #//h1/text()[2]#` will result in something like `The band name - The album name`


## Additional data

Three types of data fields are supported for now :
 - Text -> if your xPath matches multiple strings, they will be concatenated using commas
 - List -> each xPath match will create a new list element
 - Country -> will try to match either the full country name or the alpha2 and alpha3 code based on [ISO 3166](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes)

## JSON scrapers
Use a JSON scraper when a website provides an API that returns JSON.

1. Create a scraper and set **Content type** to `JSON`.
2. Write the paths with [JMESPath](https://jmespath.org/tutorial.html) instead of xPath. Each expression must still be wrapped around `#`.
3. When scraping, use the URL of the API, not the URL of the web page.

Example with this API response:
```json
{"title": "Infestissumam", "year": 2013, "artists": [{"name": "Ghost B.C."}], "styles": ["Hard Rock", "Heavy Metal"], "images": [{"type": "primary", "uri": "https://example.com/cover.jpg"}]}
```

| Field | Path | Result |
| --- | --- | --- |
| Name | `#artists[0].name# - #title#` | `Ghost B.C. - Infestissumam` |
| Image | `#images[?type=='primary'].uri \| [0]#` | `https://example.com/cover.jpg` |
| Text | `#year#` | `2013` |
| List | `#styles#` | `Hard Rock` and `Heavy Metal` as 2 list elements |

Good to know:
 - When an expression returns several values, a Text field joins them with commas and a List field creates one element per value.
 - Several expressions in the same path are combined value by value: `#tracklist[*].position# - #tracklist[*].title#` gives `A1 - Infestissumam`, `A2 - Per Aspera Ad Inferi`...
 - If the API requires a key or a specific User-Agent, add it in **Custom headers**. Custom headers are not included when exporting a scraper.
 - You can also upload a JSON file instead of using a URL.

## Usage example

On the Item or Collection create form, click on the scrap button. Choose the scraper you want to use and the URL to be scrapped.

Alternatively, you can upload an HTML file if the URL isn't publicly accessible.

![Firefox_Screenshot_2023-08-05T12-55-29 489Z](https://github.com/benjaminjonard/koillection/assets/20560781/0449c7bd-d4ba-42ff-b558-72442ee8c637)

Using the Discogs exemple from above, here the result :

![Screenshot 2023-07-27 at 11-33-19 Koillection](https://github.com/benjaminjonard/koillection/assets/20560781/c433d2bf-9f69-4458-93f6-1b4d198d3fb9)


## Import/export
To make it easier for people to share their scrapers, an import/export function is available.
Here is two scraper I've been using as exemple (save them in a json file each) :

#### Wikipedia (english book page)
```
{"name":"Wikipedia - book","namePath":"#\/\/h1[@id='firstHeading']\/\/text()#","imagePath":"#(\/\/table[contains(@class,'infobox')]\/\/img)[1]\/@src#","urlPattern":"https:\/\/en.wikipedia.org\/wiki\/","dataPaths":[{"name":"Author","path":"#\/\/table[contains(@class,'infobox')]\/\/th[starts-with(.,'Author')]\/following-sibling::td\/\/a\/text()#","type":"text","position":1},{"name":"Genre","path":"#\/\/table[contains(@class,'infobox')]\/\/th[starts-with(.,'Genre')]\/following-sibling::td\/\/a\/text()#","type":"list","position":2},{"name":"Publisher","path":"#\/\/table[contains(@class,'infobox')]\/\/th[starts-with(.,'Publisher')]\/following-sibling::td\/\/a\/text()#","type":"text","position":3},{"name":"Publication date","path":"#\/\/table[contains(@class,'infobox')]\/\/th[starts-with(.,'Publication') and contains(.,'date')]\/following-sibling::td\/text()#","type":"text","position":4},{"name":"Country","path":"#\/\/table[contains(@class,'infobox')]\/\/th[starts-with(.,'Publication') and contains(.,'place')]\/following-sibling::td\/\/text()#","type":"country","position":5},{"name":"Language","path":"#\/\/table[contains(@class,'infobox')]\/\/th[starts-with(.,'Language')]\/following-sibling::td\/\/text()#","type":"text","position":6},{"name":"Pages","path":"#\/\/table[contains(@class,'infobox')]\/\/th[starts-with(.,'Pages')]\/following-sibling::td\/text()#","type":"text","position":7}]}
```

#### Discogs (release, using the official API)
Use the API URL of the release, for example `https://api.discogs.com/releases/4481012` for `https://www.discogs.com/release/4481012-Ghost-BC-Infestissumam`.
```
{"name":"Discogs - release (API)","namePath":"#join(', ', artists[*].name)# - #title#","imagePath":"#images[?type=='primary'].uri | [0]#","urlPattern":"https:\/\/api.discogs.com\/releases\/","contentType":"json","dataPaths":[{"name":"Year","path":"#year#","type":"text","position":1},{"name":"Country","path":"#country#","type":"text","position":2},{"name":"Genres","path":"#genres#","type":"list","position":3},{"name":"Styles","path":"#styles#","type":"list","position":4},{"name":"Label","path":"#labels[0].name#","type":"text","position":5},{"name":"Tracks","path":"#tracklist[*].position# - #tracklist[*].title# - #tracklist[*].duration#","type":"list","position":6}]}
```

## Limitations
Some websites have protections against scraping, especially e-commerce websites.

:warning: Koillection will not actively try to bypass anti-bot protections (Cloudflare challenges, browser fingerprint checks, CAPTCHAs...). If a website blocks the scraper, the scraping fails with an error like `Scraping error: 403`. In that case, you can still save the page from your browser and use the "Scrape HTML file" option, or use the website API with a JSON scraper if it provides one. 