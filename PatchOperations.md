# Overview
Additional PatchOperations to use when working with xpath.

## PatchOperationFindPackage
[<sup>_source_</sup>](https://github.com/dninemfive/d9framework/blob/master/Source/D9Framework/PatchOperations/PatchOperationFindPackage.cs)

Applies `match` if any mod or expansion with one of the `packageIds` is located, or applies `nomatch` otherwise. Either can be safely left blank.

### XML fields
`<packageIds/>`: a list of packageIds, as specified by About.xml.

`<match/>`: The patch applied if any `packageId` is located. Can be safely left blank.

`<nomatch/>`: The patch applied if none of the `packageIds` are located. Can be safely left blank. 