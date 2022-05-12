WIP

## First connection

Right after your started your Koillection instance, the first time you try to access it you will be prompt with the following screen:

<details>
    <summary>See screenshot</summary>
    <img src="https://user-images.githubusercontent.com/20560781/167948785-1453e0d3-c31b-4ce9-b1e7-f9235b6439a8.png">
</details>

This page is used to create the first user of your instance. This user will have access to admin features.

## Collections


<details>
    <summary>Screenshot</summary>
    <img src="https://user-images.githubusercontent.com/20560781/168021432-3f723044-13c9-48fd-9564-259fb81f32f6.png">
</details>    

1. Click here to create a new collection. A collection contains items and can have nested collections.
2. Click here to generate a link to this page if you wish to share it (only applicable if the page has public or internal visibility)
3. Show the visibility of the page (see [Visibility section](https://github.com/koillection/koillection/wiki/Usage#Visibility))
4. The total number of items in this collection, including nested collections items.
5. The total number of nested collections in this collection.

***

The form to add a new collection looks like this:
<details>
    <summary>Screenshot</summary>
    <img width="500px" src="https://user-images.githubusercontent.com/20560781/168024137-cddb128b-b9bb-4b1c-88c5-4a8fc7224132.png">
</details>

1. The thumbnail for you collection. Can be left empty.
2. Its name
3. Choose if other users can see your collection (see [Visibility section](https://github.com/koillection/koillection/wiki/Usage#Visibility))
4. Give a custom name to the nested collections section (defaults to `Sub-collections`)
5. Give a custom name to the items section (defaults to `Items`)
6. If your collection is nested into another one
7. Section to add custom fields (metadata) to your collection
8. Apply a template (see [Visibility section](https://github.com/koillection/koillection/wiki/Usage#Templates))
9. Add a custom field (see [Fields section](https://github.com/koillection/koillection/wiki/Usage#Fields))



Here is an example of a filled form:
<details>
    <summary>Screenshot</summary>
    <img width="500px" src="https://user-images.githubusercontent.com/20560781/168024308-50961af4-ad1e-4a13-97f4-a196b405181f.png">
</details>   

And the final result (after adding some items):
<details>
    <summary>Screenshot</summary>
    <img width="1000px" src="https://user-images.githubusercontent.com/20560781/168026345-40d541d0-1598-4399-815c-903a55140c10.png">
</details> 


</details>

## Fields
Fields are separated into two categories: `text` and `image`

Available `text` fields are:
* Text
* Number
* Country -> will display on select list of Countries to choose from
* Date -> will open up a date picker
* File -> allow you to upload a file (will be displayed has a clickable link in your collection)

Available `image` fields are:
* Image
* Sign -> Special kind of image that will appear under the `Signs` menu

## Templates
WIP

## Visibility

Visibility defines if other people can see your collection or not.
There is 3 level of visibility, from the least restrictive to the most:

1. `public` -> everyone can see your collection
2. `internal` -> only logged in users can see your collection
3. `private` -> no one but you can see your collection

Visibility can be set on each item individually.

You can also set visibility globally in the settings page. 

1. If set to `private` -> nothing from your collection is visible, regardless of an item own visibility
2. If set to `internal` -> only items with `public` or `internal` visibility will be share with logged in users
3. If set to `public` -> `public` items will be visible to anyone, `public` or `internal` for logged in users