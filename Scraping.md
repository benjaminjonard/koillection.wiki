WIP, will be available in release 1.4.9

Page under construction

A scraper builder is being implemented. For now it only provides some basic feature but it should still cover most usage.
The scraper support HTML only (XML should work too, but require more tests), JSON scraping will come later for APIs.

Keep in mind that this feature is experimental.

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

## Usage example

On the Item or Collection create form, click on the scrap button. Choose the scraper you want to use and the URL to be scrapped.

Alternatively, you can upload an HTML file if the URL isn't publicly accessible.

![Firefox_Screenshot_2023-08-05T12-55-29 489Z](https://github.com/benjaminjonard/koillection/assets/20560781/0449c7bd-d4ba-42ff-b558-72442ee8c637)

Using the Discogs exemple from above, here the result :

![Screenshot 2023-07-27 at 11-33-19 Koillection](https://github.com/benjaminjonard/koillection/assets/20560781/c433d2bf-9f69-4458-93f6-1b4d198d3fb9)


