



Relationships (`relationships.csv`): Connections Between/Among Museum Objects
===============================================================================

The [relationships](https://github.com/WaltersArtMuseum/api-thewalters-org/blob/main/relationships.csv) data describes  artworks comprised of multiple museum objects, e.g. "Part of a Set," "One of a Pair," "Part of a Book," etc..


Relationships Parameters
-------------------------------------------------------------------------------

| Name            | Type    | Description                                                                       |
|-----------------|---------|-----------------------------------------------------------------------------------|
| `id`            | integer | Primary Key. Identifies a specific relationship between two art objects.          |
| `art1`          | integer | Foreign Key. Matches the `art.id` of the _first_ art object in a relationship.    |
| `art2`          | integer | Foreign Key. Matches the `art.id` of the _second_ art object in a relationship.   |
| `relationship1` | string  | Text description relationship between `art1` and `art2`  e.g. "parent" or "whole" |
| `relationship2` | string  | Text description: relationship between `art2` and `art1`  e.g. "child" or "part"  |
