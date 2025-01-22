



Creators (`creators.csv`): A List Of Museum Object Creators
===============================================================================

In museums, a "creator" is one or more persons involved with the creation of the museum object.

`creators.csv` is a list of creators, each with several properties, and related to the museum objects in `art.csv`.


Creator Parameters
-------------------------------------------------------------------------------

| Name         | Type      | Description |
|--------------|-----------|-------------|
| `id`         | `integer` |             |
| `sort_name`  | `string`  |             |
| `name"`      | `string`  |             |
| `reatorURL`  | `string`  |             |
| `gender`     | `string`  |             |
| `biography`  | `string`  |             |
| `date`       | `string`  |             |
| `CreatorArt` | `string`  | A comma-delimited list of ID number(s) for museum objects associated with this creator, in the `art` data. |
