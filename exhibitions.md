



Exhibitions (`exhibitions.csv`): A List Of Walters Exhibitions
===============================================================================

Exhibitions are among the [data described by the Walters API](https://github.com/WaltersArtMuseum/api-thewalters-org/wiki).

An "exhibition" is an organized presentation and display of selected museum objects. The Walters Art Museum has data to describe each of the exhibitions it has held within the Walters Art Museum, or contributed to, at other locations, since it opened to the public in 1934 (as "The Walters Art Gallery"). Many objects in the Walters' collection were exhibited before 1934.

The exhibitions data lists museum objects exhibitions, but only includes objects from the Walters collection. Although exhibitions frequently include objects from other institutions, those objects are not listed in this data.

Additional information is available from [exhibition catalog publications and other museum publications](https://www.worldcat.org/search?q=au%3AWalters+Art+Museum+%28Baltimore%2C+Md.%29&qt=hot_author),  useful resources for studying Walters' exhibitions. The museum's website lists some information about [exhibitions since 1999](https://thewalters.org/experience/exhibitions/past/), along with some accompanying [press releases](https://thewalters.org/press/), but the API describes a more comprehensive list of exhibitions.


Exhibition Parameters
--------------------------------------------------------------------------------

| Name        | Type      | Description                                                                                                                                                                                              |
|-------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ID`        | `integer` | An id number for an exhibtiion.                                                                                                                                                                          |
| `Title`     | `string`  | The name of an exhibition, e.g. `Egypt's Mysterious Book of the Faiyum.`                                                                                                                                 |
| `Host`      | `string`  | "Walters" indicates that the exhibtion was held at the Walters. "non-Walters" indicates that the exhibtiion was elsewhere. |
| `EndDate`   | `date`    | A date, in ISO format (YYYY-MM-DD) for the end of the exhibtiion. Useful for determining which exhibtions are ongoing vs. past.                                                                          |
| `BeginYear` | `integer` | The year during which the exhibtiion began. For example beginYear values could be 1950, 1975, 2003.                                                                                                      |
| `EndYear`   | `integer` | The year during which the exhibtiion ended.                                                                                                                                                              |
| `Citation`  | `string`  | Exhibition details in "citation" format, including the exhibition's title, dates, venues and cities. For example: `Egypt's Mysterious Book of the Faiyum. The Walters Art Museum, Baltimore. 2013-2015.` |
| `Objects`   | `string`  | A pipe-delimited list of ID number(s) for objects in the `art` data, which are (a) associated with this exhibtiion and (b) currently part the collection of the Walters Art Museum.                     |
