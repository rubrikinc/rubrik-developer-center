# ActiveDirectorySnapshotDiffObject

One AD object that changed between the compared snapshots.

## Fields

| Field                 | Type                                                                                                                                                        | Description                                                               |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| changeType            | [ActiveDirectoryDriftChangeType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/ActiveDirectoryDriftChangeType/index.md)! | Type of change detected between the compared snapshots.                   |
| changedAttributeCount | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)!                                                   | Number of attributes that differ between the compared snapshots.          |
| dnt                   | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)!                                                   | Distinguished Name Tag identifying the object within the AD database.     |
| lastModified          | [DateTime](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/DateTime/index.md)                                            | Time the object was last modified, as recorded in the target snapshot.    |
| name                  | String!                                                                                                                                                     | Display name of the AD object.                                            |
| objectType            | String!                                                                                                                                                     | Type of the AD object (user, computer, group, organizational unit, etc.). |
| ouPath                | String!                                                                                                                                                     | Organizational-unit path the object sits under.                           |

## Used By

**Queries**

- [query: activeDirectorySnapshotDiffJobObjects](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/activeDirectorySnapshotDiffJobObjects/index.md) *(via connection)*
