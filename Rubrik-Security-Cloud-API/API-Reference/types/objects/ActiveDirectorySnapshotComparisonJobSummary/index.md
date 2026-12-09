# ActiveDirectorySnapshotComparisonJobSummary

Per-change-type breakdown for one snapshot comparison session.

## Fields

| Field         | Type                                                                                                      | Description                                                              |
| ------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| addedCount    | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | Objects created in the target snapshot that did not exist in the source. |
| deletedCount  | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | Objects deleted in the target snapshot relative to the source.           |
| modifiedCount | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | Objects present in both snapshots whose attributes changed.              |
| movedCount    | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | Objects that moved to a different organizational unit between snapshots. |
| totalChanges  | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | Total changed objects, equal to the sum of the per-change-type counts.   |

## Used By

**Queries**

- [query: activeDirectorySnapshotComparisonJobSummary](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/activeDirectorySnapshotComparisonJobSummary/index.md)
