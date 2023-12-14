`art.csv` a list of museum objects
===============================================================================

In museums, an "object" is a piece of art, an artifact or similar item. In APIs an "object" is a piece of data, or a file, etc. These terms can collide, so it helps to distinguish them. A "museum object" is a thing in the museum's collection as opposed to an "API Object" which is a unit of data.

art.csv is a list of museum objects. Museum objects have several properties, a unique ID and at least one, but often several images of various sizes (`media.csv`).

For example, an object could be the painting on canvas titled "The Ideal City" by artist Fra Carnevale, dating from the Renaissance, ca. 1480-1484. The resource URL for this object is http://art.thewalters.org/detail/37626. Another example of an object is an earthenware "Camel" created in China, dating from the 7th-8th century. The resource URL for this object is http://art.thewalters.org/detail/7363. Note that the resource URL always contains the art object's ID.


### Object Parameters

| Name             | Type      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|------------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ObjectID`       | `integer` | Primary Key. A unique, immutable ID number for data about a museum object. Useful for finding the web page about a musuem object associated with this `ObjectID`.                                                                                                                                                                                                                                                                                      |
| `Object Number`  | `string`  | Object Number is also known as Accession Number. In libraries, galleries, museums, and archives, an accession number is a unique identifier assigned to each object in the collection. Our Accession numbers are alpha-numeric with periods between their meaningful numeric components. For example, accession numbers could be `37.11`, `22.1`, `2009.20.118`, `1985.20.23-24`, `35.174.17A`, `VO.99 (35.152, 35.153, 35.154, 35.155)`,  and `W.854` |
| `Sort Number`    | `string`  | `Sort number` is the same as accession number. Sort number is the same as `Object Number`.                                                                                                                                                                                                                                                                                                                                                             |
| `ObjectName`     | `string`  | ObjectName is not the title. ObjectName defines the kind of object or artwork being described. For example, name values could be `sword`, `painting`, `figurine`, `armor`, or `mummy`.  It can be useful to search for `ObjectName` "starting with" the value you enter, for example a search for `statue` will return `statue`, `statues`, and `statuettes` and all of these may be relevant.                                                         |
| `DateBeginYear`  | `integer` | Represents a year. Museums often assign a range of dates to describe when a museum object was created. To the best of our knowledge, the art object was created between `DateBeginYear` and `DateEndYear`. Negative numbers represent years BCE or Before the Common Era. Positive numbers represent CE years during the Common Era. For example `DateBeginYear` values could be `-300,` `200`, or `1650`.                                             |
| `DateEndYear`    | `integer` | Represents a year. To the best of our knowledge, the object was created during or before `DateEndYear`, between `DateBeginYear` and `DateEndYear`. Negative numbers represent BC, positive numbers AD. For example `YearEnd` values could be `-300`, `200`, `1650`, or `1825`.                                                                                                                                                                         |
| `DateText`       | `string`  | The `DateText` describes the period of time from which the museum object originates.                                                                                                                                                                                                                                                                                                                                                                   |
| `Title`          | `string`  | The proper title or identifying phrase given to an object. For example, title values could be "Bowl with Floral Pattern", "Springtime", "Head of a King", and "Puppies Under a Maple Branch"                                                                                                                                                                                                                                                           |
| `Dimensions`     | `string`  | Describes the physical measurements of the museum object: its height, weight, and depth. This is typically described in inches followed by centimeters in parentheses.                                                                                                                                                                                                                                                                                 |
| `Medium`         | `string`  | `Medium` describes the material or process from which the museum object is made. For example, medium values could be `earthenware`, `ink and pigments on paper`, `stell and leather`, `gilded copper`, or `oil on canvas`.                                                                                                                                                                                                                             |
| `Style`          | `string`  | An infrequently used descriptor, `Style` describes the names of art and architecture styles, historical periods, and art movements.                                                                                                                                                                                                                                                                                                                    |
| `Culture`        | `string`  | The culture or civilization from which the museum object originates.                                                                                                                                                                                                                                                                                                                                                                                   |
| `Inscription`    | `string`  | Any signatures or inscriptions upon the museum object are recorded here.                                                                                                                                                                                                                                                                                                                                                                               |
| `Classification` | `string`  | A broad categorization of museum objects, using more general terms than `Medium`.                                                                                                                                                                                                                                                                                                                                                                      |
| `Period`         | `string`  | Currently unused. Refer to `DateText` instead.                                                                                                                                                                                                                                                                                                                                                                                                         |
| `ResourceURL`    | `string`  | The `ResourceURL` is a URL string for the web page about this museum object. Note that the URL always ends with the museum object's `ObjectID` number. We also provide a PURL or permanant URL for each museum object, with a web address like https://purl.thewalters.org/art/{`Object Number`}. The PURL web address is preferable for print and long-term use.                                                                                      |
| `Description`    | `string`  | A plaintext description of the museum object.                                                                                                                                                                                                                                                                                                                                                                                                          |
| `CreditLine` | `string` | The `CreditLine` describes how the museum object came into the collection of the museum. It is a sub-string, and the final part, of `Provenance` |
| `Keywords` | `string` | Currently unused. |
| `Provenance` | `string` | Provenance (from the French provenir, 'to come from/forth') describes the chronology of the ownership, custody, or location of a historical object. |
| `Dynasty` | `string` | The term `dynasty` describes a sequence of rulers who belong to the same lineage and maintain power within a specific region or country. This text describes a dynasty during which the museum object originated.
| `Reign` | `string` | The `reign` designates a monarch active during the time during which the museum object originated. |
| `OnView` | `string` | Currently unused. A boolean to designated whether or not a museum object is currently on display in the galleries of the Walters Art Museum. For current information about whether a museum object is on view, refer to its `ResourceURL`. |
| `GeographyID` | `integer` | Currently unusued. An ID number to reference the geographical location where the museum object originated. |
| `GeoType` | `string` | Currently unused. Describes the type of geographical location defined by `GeographyID` |
| `GeographyTerm` | `string` | Currently unused. Describes the type of geographical location defined by `GeographyID` |
| `GeoHierarchy` | `string` | Currently unused. Describes the type of geographical location defined by `GeographyID` |
| `Latitude` | `string` | Currently unused. |
| `LongitudeDirection` | `string` | Currently unused. |
| `LatitudeNumber` | `string` | Currently unused. |
| `LongitudeNumber` | `string` | Currently unused. |
| `RelatedObjects` | `string` | A comma-delimited list, these are `ObjectID` values for museum objects that are closely related to this one.
| `Images` | `string` | A comma-delimited list, these are filenames of photographs of the museum object (typically JPG files). `Images` values can be used to find images on the web. For example, the image `PS1_54.975_Fnt_DD_T08.jpg` is online at `https://art.thewalters.org/images/art/PS1_54.975_Fnt_DD_T08.jpg`. All image URLS have a pattern like https://art.thewalters.org/images/art/{image} |
| `CollectionID` | `string` | a comma-delimited list, these are 3-letter codes that refer to diffeernt parts of the Walters Art Museum's Collection. More information about these collections is available in the `collections` data. |
| `CollectionName` | `string` | The name of one or more museum collections within which this object resides |
| `MuseumLocation` | `string` | Currently unused. To find our where you can see the museum object in person (if it is currently on view), visit the `ResourceURL` |
| `LocationString` | `string` | Currently unused. |
| `Creators` | `string`  | A comma-delimited string, these are ID number(s) that that refers to one or more persons involved with the creation of the museum object. These IDs are foriegn keys that refer to primary keys in the `creators` data. |
| `Exhibitions` | `string` | A comma-delimited string, these are foriegn keys that refer to exhibitions in the `exhibitions` data. This is a list of every exhibition that has featured the museum object, since the Walters Art Museum was founded in 1934, and in some cases before that time. |




### Object Classifications

The classification parameter values can accept any of these values :

  - Miniatures
  - Stained and Painted Glass
  - Lacquer and Inlay
  - Ceramics
  - Precious Stones and Gems
  - Pearl, Horn, Coral and Shell
  - Sculpture
  - Textiles
  - Painting and Drawing
  - Prints
  - Coins and Medals
  - Arms and Armor
  - Mosaics and Cosmati
  - Niello
  - Paper and Paper-Mache
  - Wood
  - Enamels
  - Manuscripts and Rare Books
  - Ivory and Bone
  - Mummies and Cartonnage
  - Timepieces, Clocks and Watches
  - Glasswares
  - Metal
  - Gold, Silver and Jewelry
  - Stone
  - Resin, Wax and Composite
  - Leather


