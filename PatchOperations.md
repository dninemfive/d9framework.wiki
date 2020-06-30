# Overview
Additional PatchOperations to use when working with xpath.

## PatchOperationFindPackage

Applies `match` if any mod or expansion with one of the `packageIds` is located, or applies `nomatch` otherwise. Either can be safely left blank.

### XML fields
`<packageIds/>`: a list of packageIds, as specified by About.xml.

`<match/>`: The patch applied if any `packageId` is located. Can be safely left blank.

`<nomatch/>`: The patch applied if none of the `packageIds` are located. Can be safely left blank. 

## PatchOperationRoyaltyInstalled

Applies `match` if `ModLister.RoyaltyInstalled` is true, or applies `nomatch` otherwise. Either can be safely left blank.

`ModLister.RoyaltyInstalled`, contrary to the name, checks whether the player *owns* Royalty, not whether it is enabled in the mod screen.

### XML fields

`<match/>`: The patch applied if any `packageId` is located. Can be safely left blank.

`<nomatch/>`: The patch applied if none of the `packageIds` are located. Can be safely left blank. 