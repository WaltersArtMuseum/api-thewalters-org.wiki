



Media (`media.csv`): Media Associated with Art Objects
================================================================================

Media are among the [data described by the Walters API](https://github.com/WaltersArtMuseum/api-thewalters-org/wiki).

In API v1 the media associated with museum objects were images. Most of the images are photographs depicting the objects, but some images are x-rays and other visual data created by museum conservators and curators.

The proposal for API v2 is to include PDF files, and potentially animations and video files as well.


Get Media
-------------------------------------------------------------------------------

  - Within [art.csv](https://github.com/WaltersArtMuseum/api-thewalters-org/blob/main/art.csv) each museum object includes a field for `Images`, including a list of related image filenames. (to download these images, prepend the url string: `https://art.thewalters.org/images/raw/` to the filename)
  - Separately, [media.csv](https://raw.githubusercontent.com/WaltersArtMuseum/api-thewalters-org/main/media.csv) lists all the available media, including the "ObjectId" for the objects they describe, and a full URL for each image.


Image Filenames
-------------------------------------------------------------------------------

Image files provided by the Walters Art Museum are named using a series of short codes, separated by underscores. If you know the meaning of those codes, you can learn about an image by reading its filename. Here is a key to the codes.

| Code   | Description                                                                 |
| ------ | --------------------------------------------------------------------------- |
| `Rt`   | image is a view from the right                                              |
| `Lft`  | image is a view from the left                                               |
| `3Qtr` | image is a Three Quarter view                                               |
| `Prof` | image is a profile view                                                     |
| `Side` | image is a view from the side (A-Z)                                         |
| `Top`  | image is a view from the top                                                |
| `Bot`  | image is a view from the bottom                                             |
| `Fnt`  | image is a view of the front                                                |
| `Back` | image is a view of the back                                                 |
| `Obv`  | image is a view of the obverse side (specific to coins and specialty items) |
| `Rev`  | image is a view of the reverse side (specific to coins and specialty items) |
| `Gp`   | image is a view of a group                                                  |
| `Fp`   | image is a view of the full page (manuscript specific)                      |
| `Mrk`  | image is a view of a mark (A-Z) - for inscriptions, seals, stamps, etc.     |
| `Impr` | image depicts an impression of intaglio, etc.                               |
| `Det`  | image is a detail, or cropped view (A-Z)                                    |
| `Ext`  | image of the exterior                                                       |
| `Int`  | image of the interior                                                       |
| `Opn`  | image of the object when it is open                                         |
| `Clsd` | image of the object when it is closed                                       |
