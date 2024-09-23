Exhibitions: Walters Art Museum Collections API
===============================================================================

Exhibitions are among the [data described by the Walters API](https://github.com/WaltersArtMuseum/api-thewalters-org/wiki). An exhibition is an organized presentation and display of a selection of museum objects. The Walters Art Museum has data to describe each of the exhibitions it has held, or contributed to, since it opened to the public in 1934. Many artworks in the collection were exhibited before that date, and those records are included as well.

Exhibitions occur within the Walters Art Museum, but can also be held at other museums, galleries, etc.

The API lists museum objects associated with each exhibition, but only includes objects from the Walters collection. Although exhibitions frequently include objects from other institutions, those objects are not listed by the API.

In addition to this API, [exhibition catalog publications and other museum publications](http://www.worldcat.org/search?q=au%3AWalters+Art+Museum+%28Baltimore%2C+Md.%29&qt=hot_author) are also useful resources for studying Walters' exhibitions. The museum's website lists some information about [exhibitions since 1999](https://thewalters.org/experience/exhibitions/past/), along with some accompanying [press releases](https://thewalters.org/press/), but the API describes a more comprehensive list.

There are 2 requests you can use to get exhibition-related data:

  - `Get Exhibitions` returns a list of exhibitions
  - `Get Exhibition Objects` lists museum objects within in an exhibition


Get Exhibitions
-------------------------------------------------------------------------------

```bash
GET v1/exhibitions
```

The `GET v1/exhibitions` request returns a list of distinct [exhibitions](/exhibitions/) that match your criteria according to the parameters below.


### Parameters for `Get Exhibitions`

| Name          | Type      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apikey`      | `string`  | This parameter is required to be defined in every API request. Please [obtain an API key](http://api.thewalters.org/) and include it in your API requests as follows: `http://api.thewalters.org/v1/objects?apikey={your_api_key}`. Be sure to replace `{your_api_key}` with your actual key.                                                                                                                                                                                                     |
| `title`       | `string`  | Define this parameter in the request URI. This will return exhibitions by title. For example `GET v1/exhibitions?title=Archimedes` will return the set of exhibitions whose titles contain the word "Archimedes".                                                                                                                                                                                                                                                                                 |
| `displayDate` | `string`  | Define this parameter in the request URI. Enter a string to search within an exhibition's 'display date'. The display date is date text in a long format that specifies an exhibition's start and end dates, for example "September 17, 2000-December 19, 2000". For example:  `GET v1/exhibitions?displayDate=September` will return the set of exhibitions whose displayDate contains the word "September".                                                                                     |
| `textblock`   | `string`  | Define this parameter in the request URI. Enter a string to search within an exhibition's 'text block'. The textblock presents exhibition details in "citation" format, including the exhibition's title, dates, venues and cities. For example: `Egypt's Mysterious Book of the Faiyum. The Walters Art Museum, Baltimore. 2013-2015.` or `19th Century Masterpieces from the Walters Art Museum. Santa Barbara Museum of Art, Santa Barbara; Jack S. Blanton Museum of Art, Austin. 2010-2011.` |
| `beginYear`   | `integer` | Define this parameter in the request URI. Filter results by a range of years. Use beginYear in combination with endYear to return exhibitions that occurred between those years. For example beginYear values could be 1950, 1980, 1975.                                                                                                                                                                                                                                                          |
| `endYear`     | `integer` | Define this parameter in the request URI. Filter results by a range of years. Use endYear in combination with beginYear to return exhibitions that occurred between those years. For example beginYear values could be 1950, 1980, 1975.                                                                                                                                                                                                                                                          |
| `orderBy`     | `string`  | Define this parameter in the request URI. Enter the name of another parameter that you wish to sort results by. For example, `http://api.thewalters.org/v1/exhibitions?orderBy=beginYear` will sort the resulting exhibitions in chronological order by the year they began.                                                                                                                                                                                                                      |
| `page`        | `integer` | Define this parameter in the request URI. Results are returned in paged sets. By default, the page parameter is set to 1 so that the results will show the first page of results. Change this number to return other pages. For example, `http://api.thewalters.org/v1/exhibitions?page=3` for page 3.                                                                                                                                                                                            |
| `pageSize`    | `integer` | Define this parameter in the request URI. By default page size is 25 results. Change this number to alter the number of results per page. For example `http://api.thewalters.org/v1/exhibitions?pageSize=1` would produce a page with only one result.                                                                                                                                                                                                                                            |

### A Note About Exhibition Dates

The Walters Art Museum has data to describe each of the exhibitions it has held, since it opened to the public in 1934. Many of the artworks in the collection were exhibited before that date and those records are included as well. Here is a list of some of our earliest exhibition records.

  - [Exhibition title unknown, held at the Royal Academy]. Royal Academy of Arts, London. 1818.
  - Salon, Paris, 1831. Musée du Louvre, Paris. 1831.
  - [Exhibition title unknown, held at Galerie des Beaux-Arts]. Galerie des Beaux-Arts, Paris, Paris. 1844.
  - Salon, Paris, 1846. Musée du Louvre, Paris. 1846.
  - General Exhibition of the Various Schools of Painters at Lichfield House. Lichfield House, London. 1851. Exposition Universelle. Paris. 1855.
  - The Art Treasures Exhibition. Manchester. 1857.
  - Special Exhibition of the Works of Art of the Mediaeval, Renaissance, and More Recent Periods. South Kensington Museum, London. 1862.

### Response to `Get Exhibitions`

Here is an example of a typical response.

```json
{
  "Items": [
    {
      "ExhibitionID": 2089,
      "ExhTitle": "Heroes: Mortals and Myths in Ancient Greece",
      "NonWAMExhibition": false,
      "ExhibDisplayDate": "October 11, 2009-January 2, 2011",
      "ExhibBeginDate": "2009-10-11",
      "ExhibEndDate": "2011-01-02",
      "ExhibBeginYear": 2009,
      "ExhibEndYear": 2011,
      "Textblock": "Heroes: Mortals and Myths in Ancient Greece. The Walters Art Museum, Baltimore; Frist Center for the Visual Arts, Nashville; San Diego Museum Of Art, San Diego; Alexander S. Onassis Public Benefit Foundation (USA), New York. 2009-2011.",
      "LocationID": null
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



Get Exhibition Objects
--------------------------------------------------------------------------------

The `GET v1/exhibitions/{id}/objects` request returns a distinct list of [objects](objects.md) that are associated with an exhibition specified by the ID parameter.


### Parameters for `Get Exhibition Objects`

| Name       | Type      | Description                                                                                                                                                                                                                                                                                                      |
| ---------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apikey`   | `string`  | This parameter is required to be defined in every API request. Please [obtain an API key](http://api.thewalters.org/) and include it in your API requests as follows: `http://api.thewalters.org/v1/objects?apikey={your_api_key}`. Be sure to replace `{your_api_key}` with your actual key.                    |
| `id`       | `integer` | Define this parameter in the request URI. Enter the ID of an exhibition to return all the artworks, artifacts or items associated with that exhibition. For example, `http://api.thewalters.org/v1/exhibitions/3/objects` will return the museum objects associated with exhibition number 3.                    |
| `orderBy`  | `string`  | Define this parameter in the request URI. Enter the name of another parameter that you wish to sort results by. For example, `http://api.thewalters.org/v1/exhibitions/3/objects?orderBy=ObjectID` will sort results by CollectionName.                                                                          |
| `page`     | `integer` | Define this parameter in the request URI. Results are returned in paged sets. By default, the page parameter is set to 1 so that the results will show the first page of results. Change this number to return other pages. For example, `http://api.thewalters.org/v1/exhibitions/2/objects?page=3` for page 3. |
| `pageSize` | `integer` | Define this parameter in the request URI. By default page size is 25 results. Change this number to alter the number of results per page. For example `http://api.thewalters.org/v1/exhibitions/2/objects?pageSize=100` would produce a page with 100 results.                                                   |

### Response to `Get Exhibition Objects`

Here is an example of a typical response.


```json
{
  "Items": [
    {
      "ObjectID": 38985,
      "ObjectNumber": "48.33",
      "SortNumber": "    48    33                                            ",
      "ObjectName": "hydriae; vases",
      "CollectionID": 4,
      "Collection": "Ancient Art",
      "DateBeginYear": -532,
      "DateEndYear": -508,
      "DateText": "ca. 520 BC",
      "Title": "Black-figure Hydria Depicting a Wedding Procession",
      "Dimensions": "H: 16 15/16 x W: 14 11/16 x D: 14 7/16 in. (43 x 37.3 x 36.6 cm)",
      "Medium": "terracotta",
      "Style": "Attic",
      "Culture": null,
      "Inscriptions": null,
      "Classification": "Ceramics",
      "Period": null,
      "Description": "The scene in the main panel of this hydria represents a wedding procession, with the bride and groom in a chariot drawn by four horses. While the groom manages the horses' reins, the woman holds her veil out in a gesture of modesty befitting the Greek bride. Behind the horses are two gods and two goddesses. Just in front of the newlyweds is Demeter, goddess of grain, who holds sheaths of wheat in each of her upraised hands. Looking back at her is Dionysos, the god of wine, who wears a wreath of ivy on his head and holds a large kantharos, his distinctive wine cup. Another figure wearing a polos on her head raises her hand toward the couple, perhaps in a gesture of greeting. At the far right is Hermes, mostly hidden by the horses. Grapevines and large bunches of grapes in the field, alluding to the wine used in celebration of the event, create a sense of crowded festivity.  \r\n\r\nAt the center of the scene on the shoulder is Theseus battling the Minotaur. The hero lunges, his sword drawn and prepared to strike, as he grasps the right arm of his opponent. The scene captures this tale at the height of the action, just before Theseus slays the beast and frees his people from having to offer the Minotaur a yearly sacrifice of young Athenian children. A man and a woman stand on each side of the dueling pair. Each woman has skin rendered in added white and holds a wreath. One of these women is likely Ariadne, whom Theseus married and later abandoned; the object she holds possibly refers to a glowing wreath she gave to Theseus to guide him out of the Minotaur's labyrinth. The identity of the other figures is unclear, but they may represent companions of the Athenian hero.",
      "CreditLine": "Acquired by Henry Walters with the Massarenti Collection, 1902",
      "ResourceURL": "http://art.thewalters.org/detail/38985",
      "Keywords": null,
      "Provenance": "Don Marcello Massarenti Collection, Rome, before 1897 [cat. no. 177]; Henry Walters, Baltimore, 1902, by purchase; Walters Art Museum, 1931, by bequest.",
      "Dynasty": null,
      "Reign": null,
      "OnView": 0,
      "PublicAccessDate": "2009-03-16T17:02:50.457",
      "Creator": "Lysippides-Andokides Group (Greek, active ca. 520 BC) (?)",
      "PrimaryImage": {
        "Tiny": "http://static.thewalters.org/images/PS1_48.33_Fnt_DD_T07.jpg?width=50",
        "Small": "http://static.thewalters.org/images/PS1_48.33_Fnt_DD_T07.jpg?width=100",
        "Medium": "http://static.thewalters.org/images/PS1_48.33_Fnt_DD_T07.jpg?width=150",
        "Large": "http://static.thewalters.org/images/PS1_48.33_Fnt_DD_T07.jpg?width=250",
        "Raw": "http://static.thewalters.org/images/PS1_48.33_Fnt_DD_T07.jpg"
      },
      "GeoIDs": "1431462",
      "ExhibIDs": "2089",
      "Images": "PS1_48.33_Fnt_DD_T07.jpg"
    },
    {
      "ObjectID": 3696,
      "ObjectNumber": "48.2107",
      "SortNumber": "    48  2107",
      "ObjectName": "amphorae; vases",
      "CollectionID": 4,
      "Collection": "Ancient Art",
      "DateBeginYear": -512,
      "DateEndYear": -485,
      "DateText": "ca. 500-485 BC",
      "Title": "Black-figure Pseudo-Panathenaic Amphora",
      "Dimensions": "H: 17 5/16 x Diam: 10 9/16 in. (44 x 26.9 cm)",
      "Medium": "terracotta",
      "Style": "Attic",
      "Culture": null,
      "Inscriptions": null,
      "Classification": "Ceramics",
      "Period": null,
      "Description": "The image on the obverse of this amphora may represent the \"mousikoi agones,\" or musical competitions, of the Panathenaic festival (Bundrick 2005, 160-74). In the center of the scene, a bearded man clad in an ankle-length white chiton stands on a \"bema,\" or podium. Facing right, he holds a large seven-stringed kithara in this left hand. With his right hand, he plays the instrument, using a plectrum attached by a string. The kithara's cover hangs below. Added white paint has been applied to the arms of the elaborate kithara to simulate ivory. One man stands on either side of the bema, perhaps representing spectators, trainers, or judges of the competition. \r\n\r\nThe kithara was a highly esteemed instrument in Archaic Greece, and both Apollo and Orpheus were mythological models for human performers (Shapiro 1992, 69). Herodotus (1.23-24) reports the story of Arion, a highly regarded and successful kitharode who was thrown overboard from a ship by men who conspired to rob him. According to the tale, Arion was saved by a dolphin and returned to shore unharmed, which suggests that kitharodes were believed to have enjoyed the patronage of Apollo. The image on this vase finds a heroic counterpart in the representation of Herakles Mousikos, in which the hero appears as the performer, often with Olympic deities as spectators. \r\n\r\nOn the amphora's obverse, Athena strides to the left, wearing her characteristic helmet and scaly aegis. The goddess wields a spear and holds a large shield decorated with a soaring eagle. Two Doric columns, each with a rooster perched on top, flank the goddess. This is the standard configuration for one side of the Panathenaic amphora, which was given as a prize at the quadrennial games in honor of the patron goddess of Athens. However, the size of this vase and the lack of an inscription indicate that it was not actually used as a prize.",
      "CreditLine": "Museum purchase, 1958",
      "ResourceURL": "http://art.thewalters.org/detail/3696",
      "Keywords": null,
      "Provenance": "William Randoph Hearst, San Simeon [date and mode of acquisition unknown]; Garrett Chatfield Pier Sale, Anderson Galleries, 1958; Walters Art Museum, 1958, by purchase.",
      "Dynasty": null,
      "Reign": null,
      "OnView": 0,
      "PublicAccessDate": "2009-03-16T16:22:20.91",
      "Creator": "Greek",
      "PrimaryImage": {
        "Tiny": "http://static.thewalters.org/images/PS1_48.2107_SideA_DD_T08.jpg?width=50",
        "Small": "http://static.thewalters.org/images/PS1_48.2107_SideA_DD_T08.jpg?width=100",
        "Medium": "http://static.thewalters.org/images/PS1_48.2107_SideA_DD_T08.jpg?width=150",
        "Large": "http://static.thewalters.org/images/PS1_48.2107_SideA_DD_T08.jpg?width=250",
        "Raw": "http://static.thewalters.org/images/PS1_48.2107_SideA_DD_T08.jpg"
      },
      "GeoIDs": "1431462",
      "ExhibIDs": "2089",
      "Images": "PS1_48.2107_DetA_DD_T08.jpg, PS1_48.2107_DetB_DD_T08.jpg, PS1_48.2107_SideA_DD_T08.jpg, PS1_48.2107_SideB_DD_T08.jpg"
    }
  ],
  "PageSize": 2,
  "Page": 1,
  "NextPage": true,
  "PrevPage": false,
  "ReturnStatus": true,
  "ReturnCode": 200,
  "ReturnMessage": []
}
```
