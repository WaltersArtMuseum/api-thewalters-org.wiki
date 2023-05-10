Collections: Walters Art Museum API
===============================================================================

Collections are among the [data described by the Walters API](https://github.com/WaltersArtMuseum/api-thewalters-org/wiki). A collection is a group of artworks, artifacts, or similar items within the Walters Art Museum.

Collections at the Walters are grouped by primarily by culture and sometimes by date. Collections are given a descriptive title and a description to help users learn more about the importance of this group of artworks, artifacts and items at the Walters.  

For example, the Asian Art collection contains items such as paintings, sculptures and ceramics that were made in or around the Asian continent.

There are 2 requests you can use to get collection-related data:

  - `Get Collections` returns a list of the museum's collections
  - `Get Collection Objects` returns museum objects that are within a collection

Also, records returned by `Get Objects` will describe the objects' `CollectionID` and `CollectionName`.

Get Collections
-------------------------------------------------------------------------------

```bash
GET v1/collections
```

This request returns a distinct list of all the [collections](https://github.com/WaltersArtMuseum/walters-api/tree/master/collections) that match your criteria according to the parameters below.  


### Parameters for `Get Collections`

Name | Type | Description
-----|------|--------------
`apikey` | `string` | This parameter is required to be defined in every API request. Please [obtain an API key](http://api.thewalters.org/) and include it in your API requests as follows: `http://api.thewalters.org/v1/objects?apikey={your_api_key}`. Be sure to replace `{your_api_key}` with your actual key.
`name` | `string` | Define this parameter in the request URI. For example, use `http://api.thewalters.org/v1/collections?name=Asian Art` to return the collection named Asian Art.
`desc` | `string` | Define this parameter in the request URI. Description. For example, use `http://api.thewalters.org/v1/collections?desc=jade` to return collections with the word jade in the collection's description.
`keyword` | `string` | Define this parameter in the request URI. Enter a string to search for within any of the data fields.
`orderBy` | `string` | Define this parameter in the request URI. Enter the name of another parameter that you wish to sort results by. For example, `http://api.thewalters.org/v1/collections?orderBy=CollectionName` will sort results by CollectionName.
`page` | `integer` | Define this parameter in the request URI. Results are returned in paged sets. By default, the page parameter is set to 1 so that the results will show the first page of results. Change this number to return other pages. For example, `http://api.thewalters.org/v1/collections?page=3` for page 3.
`pageSize` | `integer` | Define this parameter in the request URI. By default page size is 25 results. Change this number to alter the number of results per page. For example `http://api.thewalters.org/v1/collections?pageSize=1` would produce a page with only one result.


### Response to `Get Collections`

Here is a sample response, showing one museum collection

```json
{
    "Items": [
        {
            "CollectionID": 1,
            "CollectionName": "Asian Art",
            "CollDescription": "The Walters Art Museum's collection of Chinese art includes works that span almost five millennia, from the late Neolithic period all the way up to the turn of the twentieth century. Chinese porcelains from the Ming and Qing dynasties were some of William T. Walters's first purchases in the mid-nineteenth century and they form the foundation of the museum's Asian collections. With the addition to important Buddhist sculptures, carved jades, ancient bronzes, paintings, and calligraphies, Henry Walters rounded out the Chinese collection so that it precisely reflects the early twentieth-century American vision of China.  \r\n\r\nMost of the Japanese military objects William and Henry Walters collected were made during the Edo (1615-1867) and Meiji (1868-1912) periods. During these years, Japan was largely at peace. There was still a military class (the samurai), but they rarely engaged in active battle. Arms and armor became an outward symbol of status among the military class. Once Westerners were able to freely enter Japan after 1854, swords and sword fittings became popular items to collect. Some of the fittings in the Walters collection were made specifically for sale to Westerners and were never mounted on swords.\r\n\r\nOne of the most popular sword fittings among collectors was the \"tsuba\" or sword guard. Tsubas are placed at the end of the sword handle, or \"tsuka,\" to protect the bearer's hand from being cut. Adjacent to the tsuba is a small decorated ring called the \"fuchi.\" This surrounds the opening on the handle and is usually paired with a \"kashira\" that covers the pommel end of the handle. On either side of the handle were \"menuki.\" These were originally developed because they helped the bearer maintain his grip on the handle, but later became strictly decorative adornments. The scabbard covering the blade is called the \"saya.\" In addition to shielding the sword, it often has openings along the outside to hold a utility knife and a hairpin, chopsticks or a tool designed to spur a horse. The decorated handle of the utility knife is called the \"kozuka.\" The other items are called \"kogai,\" warikogai\" and \"umabari.\" In some cases all of these fittings were made as a set by one artist, but more frequently three or four different artists would make the pieces used in one mounting.\r\n\r\n",
            "NumObjects": 12163
        }
    ],
    "PageSize": 1,
    "Page": 1,
    "NextPage": true,
    "PrevPage": false,
    "ReturnStatus": true,
    "ReturnCode": 200,
    "ReturnMessage": []
}
```



Get Collection Objects
-------------------------------------------------------------------------------

```bash
GET v1/collections/{id}/objects
```

The `GET v1/collections/{id}/objects` request will get museum objects associated with a museum [collection](https://github.com/WaltersArtMuseum/walters-api/tree/master/collections).  Use the ``id`` parameter to specify which collection's artworks to get. The request accepts a number of other parameters, listed below.


### Parameters for `Get Collection Objects`

Name | Type | Description
-----|------|--------------
`apikey` | `string` | This parameter is required to be defined in every API request. Please [obtain an API key](http://api.thewalters.org/) and include it in your API requests as follows: `http://api.thewalters.org/v1/objects?apikey={your_api_key}`. Be sure to replace `{your_api_key}` with your actual key.
`id` | `integer` | Define this parameter in the request URI. Enter the ID of a collection to return all the artworks, artifacts or items in that collection. For example, `http://api.thewalters.org/v1/collections/3/objects` will return the museum objects associated with collection number 3, the manuscripts collection.
`orderBy` | `string` | Define this parameter in the request URI. Enter the name of another parameter that you wish to sort results by. For example, `http://api.thewalters.org/v1/collections/3/objects?orderBy=ObjectID` will sort results by CollectionName.
`Page` | `integer` | Define this parameter in the request URI. Results are returned in paged sets. By default, the page parameter is set to 1 so that the results will show the first page of results. Change this number to return other pages. For example, `http://api.thewalters.org/v1/collections/2/objects?page=3` for page 3.
`pageSize` | `integer` | Define this parameter in the request URI. By default page size is 25 results. Change this number to alter the number of results per page. For example `http://api.thewalters.org/v1/collections/2/objects?pageSize=100` would produce a page with 100 results.


### Response to `Get Collection Objects`

Here is an example of a typical response.

```json
{
  "Items": [
    {
      "ObjectID": 76569,
      "ObjectNumber": "61.347",
      "SortNumber": "    61   347",
      "ObjectName": "religious objects",
      "CollectionID": 3,
      "Collection": "Manuscripts",
      "DateBeginYear": 1801,
      "DateEndYear": 1900,
      "DateText": "19th century",
      "Title": "Qur'an Board",
      "Dimensions": "H: 21 x W: 11 in. (53.34 x 27.94 cm)",
      "Medium": "wood, ink",
      "Style": null,
      "Culture": "Islamic",
      "Inscriptions": null,
      "Classification": "Wood",
      "Period": null,
      "Description": "From an early age, Muslims are encouraged to memorize the Qur'an. By adulthood, many can recite long passages, if not the entire text. In Qur'anic schools across northern Africa, students commit verses of the Qur'an to memory by writing them on Qur'an boards, or \"lawh.\" Faint traces of words are still visible on this example. Once a verse was memorized, the board was washed off with water, and the student could start afresh. The water was treated with great reverence, for it was believed to contain the words of God and at times was used to ward off illnesses.",
      "CreditLine": "Museum purchase, 2007",
      "ResourceURL": "http://art.thewalters.org/detail/76569",
      "Keywords": null,
      "Provenance": "Sam Fogg, London [date and mode of acquisition unknown]; Walters Art Museum, 2007, by purchase.",
      "Dynasty": null,
      "Reign": null,
      "OnView": 1,
      "PublicAccessDate": "2008-09-25T17:13:02.203",
      "Creator": "African",
      "PrimaryImage": {
        "Tiny": "http://static.thewalters.org/images/PS1_61.347_Fnt_DD_T08.jpg?width=50",
        "Small": "http://static.thewalters.org/images/PS1_61.347_Fnt_DD_T08.jpg?width=100",
        "Medium": "http://static.thewalters.org/images/PS1_61.347_Fnt_DD_T08.jpg?width=150",
        "Large": "http://static.thewalters.org/images/PS1_61.347_Fnt_DD_T08.jpg?width=250",
        "Raw": "http://static.thewalters.org/images/PS1_61.347_Fnt_DD_T08.jpg"
      },
      "GeoIDs": "1544687",
      "ExhibIDs": "2827",
      "Images": "PS1_61.347_Fnt_DD_T08.jpg"
    }
  ],
  "PageSize": 1,
  "Page": 1,
  "NextPage": true,
  "PrevPage": false,
  "ReturnStatus": true,
  "ReturnCode": 200,
  "ReturnMessage": []
}
```
