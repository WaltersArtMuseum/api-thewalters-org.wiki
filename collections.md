



Collections (`collections.csv`): A List Of Museum Object Categories
===============================================================================

Collections are among the [data described by the Walters API](https://github.com/WaltersArtMuseum/api-thewalters-org/wiki). A collection is a group of artworks, artifacts, or similar items within the Walters Art Museum.

Objects in the museum's collection are organized into distinct "Collection Areas," also referred to as "Categories." These categories provide a high-level grouping based on cultural, geographical, and sometimes chronological factors, helping to contextualize and manage the museum's diverse holdings. Each category is identified by a unique code and title, reflecting the specific focus or origin of the objects within that group.

For example, the Asian Art collection contains items such as paintings, sculptures and ceramics that were made in or around the Asian continent.


Get Collections
-------------------------------------------------------------------------------

```bash
GET v1/collections
```

This request returns a distinct list of all the [collections](https://github.com/WaltersArtMuseum/walters-api/tree/master/collections) that match your criteria according to the parameters below.  


### Collections Object Parameters

Name | Type | Description
-----|------|--------------
`CollectionID` | 
