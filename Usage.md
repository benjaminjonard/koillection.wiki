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
    <summary>See screenshot</summary>
    <img src="https://user-images.githubusercontent.com/20560781/167952378-b951007e-d440-42fa-bf51-cd83e9f5edf1.png">
</details>

1. Click here to create a new collection. A collection contains items and can have nested collections.
2. Click here to generate a link to this page if you wish to share it (only applicable if the page has public or internal visibility)
3. Show the visibility of the page (see [Visibility section](https://github.com/koillection/koillection/wiki/Usage#Visibility))
4. The total number of items in this collection, including nested collections items.
5. The total number of nested collections in this collection.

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