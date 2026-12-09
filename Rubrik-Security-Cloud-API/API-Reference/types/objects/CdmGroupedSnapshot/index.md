# CdmGroupedSnapshot

CDM Snapshot data with group by information applied to it.

## Fields

| Field        | Type                                                                                                                                                        | Description                           |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| cdmSnapshots | [CdmWorkloadSnapshotConnection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/CdmWorkloadSnapshotConnection/index.md)! | List of snapshots for a CDM object.   |
| groupByInfo  | [CdmGroupByInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/CdmGroupByInfo/index.md)                                | Information on the grouped snapshots. |

## Field Arguments

| Field        | Argument | Type   | Description                                                                                                                             |
| ------------ | -------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| cdmSnapshots | first    | Int    | Returns the first n elements from the list.                                                                                             |
| cdmSnapshots | after    | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results.       |
| cdmSnapshots | last     | Int    | Returns the last n elements from the list.                                                                                              |
| cdmSnapshots | before   | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
