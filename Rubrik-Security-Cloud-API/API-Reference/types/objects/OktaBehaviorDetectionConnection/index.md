# OktaBehaviorDetectionConnection

Paginated list of OktaBehaviorDetection objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field    | Type                                                                                                                                                     | Description                                                                                                                     |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| count    | Int!                                                                                                                                                     | Total number of OktaBehaviorDetection objects matching the request arguments.                                                   |
| edges    | \[[OktaBehaviorDetectionEdge](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaBehaviorDetectionEdge/index.md)!\]! | List of OktaBehaviorDetection objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes    | \[[OktaBehaviorDetection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaBehaviorDetection/index.md)!\]!         | List of OktaBehaviorDetection objects.                                                                                          |
| pageInfo | [PageInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PageInfo/index.md)!                                        | General information about this result page.                                                                                     |

## Used By

**Queries**

- [query: oktaBehaviorDetections](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaBehaviorDetections/index.md)
