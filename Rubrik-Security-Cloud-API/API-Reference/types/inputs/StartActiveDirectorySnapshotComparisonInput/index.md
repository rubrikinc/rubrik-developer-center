# StartActiveDirectorySnapshotComparisonInput

Request for initiating an AD snapshot comparison.

## Fields

| Field              | Type                                                                                                                                                                         | Description                                                                 |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| blackListAttribute | [String!]                                                                                                                                                                    | Attributes to exclude from the comparison.                                  |
| source             | [ActiveDirectoryComparisonSnapshotInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/ActiveDirectoryComparisonSnapshotInput/index.md)! | Source snapshot specification. Required. ods_config is not valid on source. |
| target             | [ActiveDirectoryComparisonSnapshotInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/ActiveDirectoryComparisonSnapshotInput/index.md)! | Target snapshot specification. Required.                                    |
| whiteListAttribute | [String!]                                                                                                                                                                    | Attributes to restrict the comparison to. Empty means all attributes.       |
