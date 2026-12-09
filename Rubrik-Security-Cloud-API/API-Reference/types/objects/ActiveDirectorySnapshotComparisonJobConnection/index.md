# ActiveDirectorySnapshotComparisonJobConnection

Paginated list of ActiveDirectorySnapshotComparisonJob objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field           | Type                                                                                                                                                                                   | Description                                                                                                                                    |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| completedCount  | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)!                                                                              | Number of COMPLETED comparison jobs across the post-filter result set, not just this page.                                                     |
| count           | Int!                                                                                                                                                                                   | Total number of ActiveDirectorySnapshotComparisonJob objects matching the request arguments.                                                   |
| edges           | \[[ActiveDirectorySnapshotComparisonJobEdge](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectorySnapshotComparisonJobEdge/index.md)!\]! | List of ActiveDirectorySnapshotComparisonJob objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| failedCount     | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)!                                                                              | Number of FAILED comparison jobs across the post-filter result set.                                                                            |
| inProgressCount | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)!                                                                              | Number of IN_PROGRESS comparison jobs across the post-filter result set.                                                                       |
| nodes           | \[[ActiveDirectorySnapshotComparisonJob](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectorySnapshotComparisonJob/index.md)!\]!         | List of ActiveDirectorySnapshotComparisonJob objects.                                                                                          |
| pageInfo        | [PageInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PageInfo/index.md)!                                                                      | General information about this result page.                                                                                                    |

## Used By

**Queries**

- [query: activeDirectorySnapshotComparisonJobs](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/activeDirectorySnapshotComparisonJobs/index.md)
