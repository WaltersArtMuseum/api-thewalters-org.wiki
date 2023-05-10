Locations: Walters Art Museum Collections API
===============================================================================

Media are among the [data described by the Walters API](https://github.com/WaltersArtMuseum/api-thewalters-org/wiki).

Locations are areas within the Walters Art Museum where the various museum [objects](objects.md) are on view. A location has two parts: the "site" or building within the museum, and a floor within that site. Generally, the name of a site will not change, while the name of a floor can change from time to time as new installations are created at the museum.

The API is not updated frequently enough to be the best source of information for the location of an artwork. The Walters' [online collection](https://art.thewalters.org/browse/location/) website is more accurate about this.

There are 2 ways to get data related to museum locations:

  - [art.csv](https://raw.githubusercontent.com/WaltersArtMuseum/api-thewalters-org/main/art.csv) includes a field named "MuseumLocation" for each art object.
  - [locations.csv](https://github.com/WaltersArtMuseum/api-thewalters-org/blob/main/locations.csv) lists each of the museum locations.
