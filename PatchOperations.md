# Overview
Additional PatchOperations to use when working with xpath.

## PatchOperationFindPackage
Applies `match` if any mod or expansion with one of the `packageIds` is located, or applies `nomatch` otherwise. Either can be safely left blank.

### XML fields
`<packageIds/>`: a list of packageIds, in the format `Author.[Series.]ModName` as specified by About.xml.

`<match/>`: The patch applied if any `packageId` is located. Can be safely left blank.

`<nomatch/>`: The patch applied if none of the `packageIds` are located. Can be safely left blank. 