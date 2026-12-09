# ActiveDirectorySnapshotDiffObject

One AD object that changed between the compared snapshots.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| changeType | [ActiveDirectoryDriftChangeType](../enums/ActiveDirectoryDriftChangeType.md)! | Type of change detected between the compared snapshots. |
| changedAttributeCount | [Long](../scalars/Long.md)! | Number of attributes that differ between the compared snapshots. |
| dnt | [Long](../scalars/Long.md)! | Distinguished Name Tag identifying the object within the AD database. |
| lastModified | [DateTime](../scalars/DateTime.md) | Time the object was last modified, as recorded in the target snapshot. |
| name | String! | Display name of the AD object. |
| objectType | String! | Type of the AD object (user, computer, group, organizational unit, etc.). |
| ouPath | String! | Organizational-unit path the object sits under. |

## Used By

**Queries**

- [query: activeDirectorySnapshotDiffJobObjects](../../queries/activeDirectorySnapshotDiffJobObjects.md) *(via connection)*
