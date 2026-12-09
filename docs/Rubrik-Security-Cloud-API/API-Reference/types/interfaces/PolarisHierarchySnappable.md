# PolarisHierarchySnappable

Polaris protectable object.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| allOrgs | [[Org](../objects/Org.md)!]! | Organizations to which this hierarchy object belongs. |
| allTags | [[AssignedRscTag](../objects/AssignedRscTag.md)!]! | RSC tags to which this hierarchy object is assigned. |
| configuredSlaDomain | [SlaDomain](SlaDomain.md)! | SLA Domain configured for the hierarchy object. |
| effectiveRetentionSlaDomain | [SlaDomain](SlaDomain.md) | Effective retention of the SLA Domain of the hierarchy object. |
| effectiveSlaDomain | [SlaDomain](SlaDomain.md)! | Effective SLA Domain of the hierarchy object. |
| effectiveSlaSourceObject | [PathNode](../objects/PathNode.md) | Path node of the effective SLA Domain source. |
| futureLegalHoldInfo | [FutureLegalHoldInfo](../objects/FutureLegalHoldInfo.md) | Future legal hold rule configured for this object, if any. |
| id | [UUID](../scalars/UUID.md)! | ID of the hierarchy object. |
| legallyHeldSnapshotCount | Int | Number of snapshots on legal hold for this object. |
| logicalPath | [[PathNode](../objects/PathNode.md)!]! | Sequential list of the logical ancestors of this object. |
| name | String! | Name of the hierarchy object. |
| newestIndexedSnapshot | [PolarisSnapshot](../objects/PolarisSnapshot.md) | The latest snapshot that is indexed and unexpired, and therefore restorable. |
| newestSnapshot | [PolarisSnapshot](../objects/PolarisSnapshot.md) | The most recent snapshot of this workload. |
| numWorkloadDescendants | Int! | Number of descendant workloads of this object. |
| objectBackupWindow | [ObjectBackupWindowStatus](../objects/ObjectBackupWindowStatus.md) | Object-level backup window status of the hierarchy object. |
| objectPauseStatus | [ObjectPauseStatus](../objects/ObjectPauseStatus.md) | Pause status of the hierarchy object. |
| objectType | [HierarchyObjectTypeEnum](../enums/HierarchyObjectTypeEnum.md)! | Type of this object. |
| oldestSnapshot | [PolarisSnapshot](../objects/PolarisSnapshot.md) | The oldest snapshot of this workload. |
| onDemandSnapshotCount | Int! | The number of on-demand snapshots. |
| physicalPath | [[PathNode](../objects/PathNode.md)!]! | Sequential list of the physical ancestors of this object. |
| securityMetadata | [SecurityMetadata](../objects/SecurityMetadata.md) | Security posture metadata. |
| slaAssignment | [SlaAssignmentTypeEnum](../enums/SlaAssignmentTypeEnum.md)! | SLA Domain assignment type for this object. |
| slaPauseStatus | Boolean! | Pause status of the effective SLA Domain of the hierarchy object. |
| snapshotConnection | [PolarisSnapshotConnection](../objects/PolarisSnapshotConnection.md) | The list of snapshots taken for this workload. |
| snapshotDistribution | [SnapshotDistribution](../objects/SnapshotDistribution.md)! | Distribution of the snapshots of the hierarchy object. |
| snapshotGroupByConnection | [PolarisSnapshotGroupByConnection](../objects/PolarisSnapshotGroupByConnection.md) | Group-by connection for the snapshots of this workload. |
| snapshotGroupByNewConnection | [PolarisSnapshotGroupByNewConnection](../objects/PolarisSnapshotGroupByNewConnection.md) | Group-by connection for the snapshots of this workload. |
| workloadSnapshotConnection | [GenericSnapshotConnection](../objects/GenericSnapshotConnection.md) | The list of snapshots taken for this workload. |

## Field Arguments

| Field | Argument | Type | Description |
|-------|----------|------|-------------|
| newestSnapshot | backupLocationId | String | Filter snapshots by backup location id. |
| numWorkloadDescendants | first | Int | Returns the first n elements from the list. |
| numWorkloadDescendants | after | String | Returns the elements in the list that occur after the specified cursor. |
| numWorkloadDescendants | last | Int | Returns the last n elements from the list. |
| numWorkloadDescendants | before | String | Returns the elements in the list that occur before the specified cursor. |
| numWorkloadDescendants | objectTypes | [[ManagedObjectType](../enums/ManagedObjectType.md)!] | Types of objects to limit the results. If absent, all object types are returned. |
| oldestSnapshot | backupLocationId | String | Filter snapshots by backup location id. |
| onDemandSnapshotCount | backupLocationId | String | Filter snapshots by backup location id. |
| snapshotConnection | first | Int | Returns the first n elements from the list. |
| snapshotConnection | after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| snapshotConnection | last | Int | Returns the last n elements from the list. |
| snapshotConnection | before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotConnection | filter | [PolarisSnapshotFilterInput](../inputs/PolarisSnapshotFilterInput.md) | Filter the Rubrik Security Cloud snapshot connection. |
| snapshotConnection | sortBy | [PolarisSnapshotSortByEnum](../enums/PolarisSnapshotSortByEnum.md) | Sort Rubrik Security Cloud snapshots by field. |
| snapshotConnection | sortOrder | [SortOrder](../enums/SortOrder.md) | Sorts the order of results. |
| snapshotGroupByConnection | first | Int | Returns the first n elements from the list. |
| snapshotGroupByConnection | after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| snapshotGroupByConnection | last | Int | Returns the last n elements from the list. |
| snapshotGroupByConnection | before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotGroupByConnection | timezoneOffset | Float | Offset based on the customer timezone. |
| snapshotGroupByConnection | filter | [PolarisSnapshotFilterInput](../inputs/PolarisSnapshotFilterInput.md) | Filter the Rubrik Security Cloud snapshot connection. |
| snapshotGroupByConnection | groupBy *(required)* | [PolarisSnapshotGroupByEnum](../enums/PolarisSnapshotGroupByEnum.md)! | Group Rubrik Security Cloud snapshots by field. |
| snapshotGroupByConnection | timezone | [Timezone](../scalars/Timezone.md) | Time zone identifier string. For example, 'America/Los_Angeles' is used for the U.S. Pacific Time zone. |
| snapshotGroupByNewConnection | first | Int | Returns the first n elements from the list. |
| snapshotGroupByNewConnection | after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| snapshotGroupByNewConnection | last | Int | Returns the last n elements from the list. |
| snapshotGroupByNewConnection | before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotGroupByNewConnection | timezoneOffset | Float | Offset based on the customer timezone. |
| snapshotGroupByNewConnection | snapshotFilter *(required)* | [[PolarisSnapshotFilterNewInput](../inputs/PolarisSnapshotFilterNewInput.md)!]! | Filter the Rubrik Security Cloud snapshot connection. |
| snapshotGroupByNewConnection | snapshotGroupBy *(required)* | [SnapshotGroupByTime](../enums/SnapshotGroupByTime.md)! | Group Rubrik Security Cloud snapshots by field. |
| workloadSnapshotConnection | first | Int | Returns the first n elements from the list. |
| workloadSnapshotConnection | after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| workloadSnapshotConnection | last | Int | Returns the last n elements from the list. |
| workloadSnapshotConnection | before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| workloadSnapshotConnection | workloadId *(required)* | String! | The FID of the workload. |
| workloadSnapshotConnection | snapshotFilter | [[SnapshotQueryFilterInput](../inputs/SnapshotQueryFilterInput.md)!] | Filters for snapshot connection. |
| workloadSnapshotConnection | sortOrder | [SortOrder](../enums/SortOrder.md) | Sorts the order of results. |
| workloadSnapshotConnection | sortBy | [SnapshotQuerySortByField](../enums/SnapshotQuerySortByField.md) | Sorts snapshots by field. |
| workloadSnapshotConnection | timeRange | [TimeRangeInput](../inputs/TimeRangeInput.md) | Time range input. |
| workloadSnapshotConnection | ignoreActiveWorkloadCheck | Boolean | Specifies whether to ignore the active workload check. |

## Implemented By

- [AnthropicClaudeChatWorkload](../objects/AnthropicClaudeChatWorkload.md)
- [AnthropicOrgLocalSessions](../objects/AnthropicOrgLocalSessions.md)
- [AwsNativeConfig](../objects/AwsNativeConfig.md)
- [AwsNativeDynamoDbTable](../objects/AwsNativeDynamoDbTable.md)
- [AwsNativeEbsVolume](../objects/AwsNativeEbsVolume.md)
- [AwsNativeEc2Instance](../objects/AwsNativeEc2Instance.md)
- [AwsNativeRdsInstance](../objects/AwsNativeRdsInstance.md)
- [AwsNativeS3Bucket](../objects/AwsNativeS3Bucket.md)
- [AzureAdDirectory](../objects/AzureAdDirectory.md)
- [AzureCosmosNosqlContainer](../objects/AzureCosmosNosqlContainer.md)
- [AzureDevOpsRepository](../objects/AzureDevOpsRepository.md)
- [AzureNativeManagedDisk](../objects/AzureNativeManagedDisk.md)
- [AzureNativeVirtualMachine](../objects/AzureNativeVirtualMachine.md)
- [AzurePostgresFlexibleServer](../objects/AzurePostgresFlexibleServer.md)
- [AzureSqlDatabaseDb](../objects/AzureSqlDatabaseDb.md)
- [AzureSqlManagedInstanceDatabase](../objects/AzureSqlManagedInstanceDatabase.md)
- [AzureStorageAccount](../objects/AzureStorageAccount.md)
- [ConfluenceSpace](../objects/ConfluenceSpace.md)
- [D365DataverseTable](../objects/D365DataverseTable.md)
- [GcpAlloyDbCluster](../objects/GcpAlloyDbCluster.md)
- [GcpBigQueryDataset](../objects/GcpBigQueryDataset.md)
- [GcpCloudSqlInstance](../objects/GcpCloudSqlInstance.md)
- [GcpGcsBucket](../objects/GcpGcsBucket.md)
- [GcpNativeDisk](../objects/GcpNativeDisk.md)
- [GcpNativeGceInstance](../objects/GcpNativeGceInstance.md)
- [GcpSpannerDatabase](../objects/GcpSpannerDatabase.md)
- [GithubRepository](../objects/GithubRepository.md)
- [GlueIcebergTable](../objects/GlueIcebergTable.md)
- [GoogleWorkspaceSharedDrive](../objects/GoogleWorkspaceSharedDrive.md)
- [GoogleWorkspaceUserDrive](../objects/GoogleWorkspaceUserDrive.md)
- [GoogleWorkspaceUserMailbox](../objects/GoogleWorkspaceUserMailbox.md)
- [JiraProject](../objects/JiraProject.md)
- [K8sNamespace](../objects/K8sNamespace.md)
- [M365BackupStorageGroup](../objects/M365BackupStorageGroup.md)
- [M365BackupStorageMailbox](../objects/M365BackupStorageMailbox.md)
- [M365BackupStorageOnedrive](../objects/M365BackupStorageOnedrive.md)
- [M365BackupStorageOrg](../objects/M365BackupStorageOrg.md)
- [M365BackupStorageSite](../objects/M365BackupStorageSite.md)
- [M365ConfigsWorkload](../objects/M365ConfigsWorkload.md)
- [O365Calendar](../objects/O365Calendar.md)
- [O365Group](../objects/O365Group.md)
- [O365Mailbox](../objects/O365Mailbox.md)
- [O365Onedrive](../objects/O365Onedrive.md)
- [O365Org](../objects/O365Org.md)
- [O365SharepointDrive](../objects/O365SharePointDrive.md)
- [O365SharepointList](../objects/O365SharepointList.md)
- [O365Site](../objects/O365Site.md)
- [O365Teams](../objects/O365Teams.md)
- [OktaTenant](../objects/OktaTenant.md)
- [PowerPlatformApp](../objects/PowerPlatformApp.md)
- [PowerPlatformFlow](../objects/PowerPlatformFlow.md)
- [S3TablesIcebergTable](../objects/S3TablesIcebergTable.md)
- [SalesforceObject](../objects/SalesforceObject.md)
