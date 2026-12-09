# PolarisInventorySubHierarchyRoot

*No description available.*

## Fields

| Field | Type | Description |
|-------|------|-------------|
| childConnection | [PolarisHierarchyObjectConnection](PolarisHierarchyObjectConnection.md)! | List of children. |
| descendantConnection | [PolarisHierarchyObjectConnection](PolarisHierarchyObjectConnection.md)! | List of descendants. |
| rootEnum | [InventorySubHierarchyRootEnum](../enums/InventorySubHierarchyRootEnum.md)! | The workload whose inventory hierarchy this root represents. |
| topLevelDescendantConnection | [PolarisHierarchyObjectConnection](PolarisHierarchyObjectConnection.md)! | List of top-level descendants (with respect to RBAC). |

## Field Arguments

| Field | Argument | Type | Description |
|-------|----------|------|-------------|
| childConnection | first | Int | Returns the first n elements from the list. |
| childConnection | after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| childConnection | last | Int | Returns the last n elements from the list. |
| childConnection | before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| childConnection | sortBy | [HierarchySortByField](../enums/HierarchySortByField.md) | Sort hierarchy objects according to the hierarchy field. |
| childConnection | sortOrder | [SortOrder](../enums/SortOrder.md) | Sorts the order of results. |
| childConnection | typeFilter | [[HierarchyObjectTypeEnum](../enums/HierarchyObjectTypeEnum.md)!] | Types of objects to include. |
| childConnection | filter | [[Filter](../inputs/Filter.md)!] | Hierarchy object filter. |
| childConnection | workloadHierarchy | [WorkloadLevelHierarchy](../enums/WorkloadLevelHierarchy.md) | Each enumeration value represents the hierarchy of a specific workload type for RBAC and SLA Domain assignments. A value of 'None' represents the hierarchy of all workload types. |
| descendantConnection | first | Int | Returns the first n elements from the list. |
| descendantConnection | after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| descendantConnection | last | Int | Returns the last n elements from the list. |
| descendantConnection | before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| descendantConnection | sortBy | [HierarchySortByField](../enums/HierarchySortByField.md) | Sort hierarchy objects according to the hierarchy field. |
| descendantConnection | sortOrder | [SortOrder](../enums/SortOrder.md) | Sorts the order of results. |
| descendantConnection | typeFilter | [[HierarchyObjectTypeEnum](../enums/HierarchyObjectTypeEnum.md)!] | Types of objects to include. |
| descendantConnection | filter | [[Filter](../inputs/Filter.md)!] | Hierarchy object filter. |
| descendantConnection | workloadHierarchy | [WorkloadLevelHierarchy](../enums/WorkloadLevelHierarchy.md) | Each enumeration value represents the hierarchy of a specific workload type for RBAC and SLA Domain assignments. A value of 'None' represents the hierarchy of all workload types. |
| topLevelDescendantConnection | first | Int | Returns the first n elements from the list. |
| topLevelDescendantConnection | after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| topLevelDescendantConnection | last | Int | Returns the last n elements from the list. |
| topLevelDescendantConnection | before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| topLevelDescendantConnection | sortBy | [HierarchySortByField](../enums/HierarchySortByField.md) | Sort hierarchy objects according to the hierarchy field. |
| topLevelDescendantConnection | sortOrder | [SortOrder](../enums/SortOrder.md) | Sorts the order of results. |
| topLevelDescendantConnection | typeFilter | [[HierarchyObjectTypeEnum](../enums/HierarchyObjectTypeEnum.md)!] | Types of objects to include. |
| topLevelDescendantConnection | filter | [[Filter](../inputs/Filter.md)!] | Hierarchy object filter. |

## Used By

**Queries**

- [query: polarisInventorySubHierarchyRoot](../../queries/polarisInventorySubHierarchyRoot.md)
