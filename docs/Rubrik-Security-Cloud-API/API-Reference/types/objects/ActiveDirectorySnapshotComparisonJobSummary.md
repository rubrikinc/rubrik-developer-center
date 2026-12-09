# ActiveDirectorySnapshotComparisonJobSummary

Per-change-type breakdown for one snapshot comparison session.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| addedCount | [Long](../scalars/Long.md)! | Objects created in the target snapshot that did not exist in the source. |
| deletedCount | [Long](../scalars/Long.md)! | Objects deleted in the target snapshot relative to the source. |
| modifiedCount | [Long](../scalars/Long.md)! | Objects present in both snapshots whose attributes changed. |
| movedCount | [Long](../scalars/Long.md)! | Objects that moved to a different organizational unit between snapshots. |
| totalChanges | [Long](../scalars/Long.md)! | Total changed objects, equal to the sum of the per-change-type counts. |

## Used By

**Queries**

- [query: activeDirectorySnapshotComparisonJobSummary](../../queries/activeDirectorySnapshotComparisonJobSummary.md)
