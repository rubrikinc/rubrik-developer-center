# CdmSnapshotGroupBySummary

CDM Snapshot data with group by information applied to it.

## Fields

| Field        | Type                                                                                                                                        | Description                           |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| cdmSnapshots | [CdmSnapshotConnection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/CdmSnapshotConnection/index.md)! | List of snapshots for a CDM object.   |
| count        | Int!                                                                                                                                        | Information on the grouped snapshots. |
| groupByInfo  | [TimeRangeWithUnit](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/TimeRangeWithUnit/index.md)!         | Information on the grouped snapshots. |

## Field Arguments

| Field        | Argument | Type   | Description                                                                                                                             |
| ------------ | -------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| cdmSnapshots | first    | Int    | Returns the first n elements from the list.                                                                                             |
| cdmSnapshots | after    | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results.       |
| cdmSnapshots | last     | Int    | Returns the last n elements from the list.                                                                                              |
| cdmSnapshots | before   | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
