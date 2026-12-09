# HierarchySnappable

A generic hierarchy protected objects.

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
| numWorkloadDescendants | Int! | Number of descendant workloads of this object. |
| objectBackupWindow | [ObjectBackupWindowStatus](../objects/ObjectBackupWindowStatus.md) | Object-level backup window status of the hierarchy object. |
| objectPauseStatus | [ObjectPauseStatus](../objects/ObjectPauseStatus.md) | Pause status of the hierarchy object. |
| objectType | [HierarchyObjectTypeEnum](../enums/HierarchyObjectTypeEnum.md)! | Type of this object. |
| physicalPath | [[PathNode](../objects/PathNode.md)!]! | Sequential list of the physical ancestors of this object. |
| securityMetadata | [SecurityMetadata](../objects/SecurityMetadata.md) | Security posture metadata. |
| slaAssignment | [SlaAssignmentTypeEnum](../enums/SlaAssignmentTypeEnum.md)! | SLA Domain assignment type for this object. |
| slaPauseStatus | Boolean! | Pause status of the effective SLA Domain of the hierarchy object. |
| snapshotDistribution | [SnapshotDistribution](../objects/SnapshotDistribution.md)! | Distribution of the snapshots of the hierarchy object. |

## Field Arguments

| Field | Argument | Type | Description |
|-------|----------|------|-------------|
| numWorkloadDescendants | first | Int | Returns the first n elements from the list. |
| numWorkloadDescendants | after | String | Returns the elements in the list that occur after the specified cursor. |
| numWorkloadDescendants | last | Int | Returns the last n elements from the list. |
| numWorkloadDescendants | before | String | Returns the elements in the list that occur before the specified cursor. |
| numWorkloadDescendants | objectTypes | [[ManagedObjectType](../enums/ManagedObjectType.md)!] | Types of objects to limit the results. If absent, all object types are returned. |

## Implemented By

- [ActiveDirectoryDomainController](../objects/ActiveDirectoryDomainController.md)
- [ActiveDirectoryForest](../objects/ActiveDirectoryForest.md)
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
- [CloudDirectNasBucket](../objects/CloudDirectNasBucket.md)
- [CloudDirectNasShare](../objects/CloudDirectNasShare.md)
- [ConfluenceSpace](../objects/ConfluenceSpace.md)
- [D365DataverseTable](../objects/D365DataverseTable.md)
- [Db2Database](../objects/Db2Database.md)
- [ExchangeDatabase](../objects/ExchangeDatabase.md)
- [FusionComputeVirtualMachine](../objects/FusionComputeVirtualMachine.md)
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
- [HyperVVirtualMachine](../objects/HyperVVirtualMachine.md)
- [HypervisorVirtualMachineV1](../objects/HypervisorVirtualMachineV1.md)
- [InformixInstance](../objects/InformixInstance.md)
- [IrisdbInstance](../objects/IrisdbInstance.md)
- [JiraProject](../objects/JiraProject.md)
- [K8sNamespace](../objects/K8sNamespace.md)
- [K8sPostgresDbCluster](../objects/K8sPostgresDbCluster.md)
- [KubernetesProtectionSet](../objects/KubernetesProtectionSet.md)
- [KubernetesVirtualMachine](../objects/KubernetesVirtualMachine.md)
- [LinuxFileset](../objects/LinuxFileset.md)
- [M365BackupStorageGroup](../objects/M365BackupStorageGroup.md)
- [M365BackupStorageMailbox](../objects/M365BackupStorageMailbox.md)
- [M365BackupStorageOnedrive](../objects/M365BackupStorageOnedrive.md)
- [M365BackupStorageOrg](../objects/M365BackupStorageOrg.md)
- [M365BackupStorageSite](../objects/M365BackupStorageSite.md)
- [M365ConfigsWorkload](../objects/M365ConfigsWorkload.md)
- [ManagedVolume](../objects/ManagedVolume.md)
- [MariadbInstance](../objects/MariadbInstance.md)
- [MongoCollectionSet](../objects/MongoCollectionSet.md)
- [MongoSource](../objects/MongoSource.md)
- [MssqlDatabase](../objects/MssqlDatabase.md)
- [MysqldbInstance](../objects/MysqldbInstance.md)
- [NasFileset](../objects/NasFileset.md)
- [NutanixVm](../objects/NutanixVm.md)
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
- [OlvmVirtualMachineV1](../objects/OlvmVirtualMachineV1.md)
- [OpenstackImage](../objects/OpenstackImage.md)
- [OpenstackVirtualMachine](../objects/OpenstackVirtualMachine.md)
- [OracleDataGuardGroup](../objects/OracleDataGuardGroup.md)
- [OracleDatabase](../objects/OracleDatabase.md)
- [PingFederateClusterV1](../objects/PingFederateClusterV1.md)
- [PostgreSQLDbCluster](../objects/PostgreSQLDbCluster.md)
- [PowerPlatformApp](../objects/PowerPlatformApp.md)
- [PowerPlatformFlow](../objects/PowerPlatformFlow.md)
- [ProxmoxVirtualMachineV1](../objects/ProxmoxVirtualMachineV1.md)
- [PureStorageProtectionGroupV1](../objects/PureStorageProtectionGroupV1.md)
- [PureStorageVolumeV1](../objects/PureStorageVolumeV1.md)
- [S3TablesIcebergTable](../objects/S3TablesIcebergTable.md)
- [SalesforceObject](../objects/SalesforceObject.md)
- [SapHanaDatabase](../objects/SapHanaDatabase.md)
- [SapHanaSystem](../objects/SapHanaSystem.md)
- [ShareFileset](../objects/ShareFileset.md)
- [SnapMirrorCloud](../objects/SnapMirrorCloud.md)
- [VSphereBlueprint](../objects/VSphereBlueprint.md)
- [VcdVapp](../objects/VcdVapp.md)
- [VolumeGroup](../objects/VolumeGroup.md)
- [VsphereVm](../objects/VsphereVm.md)
- [WindowsFileset](../objects/WindowsFileset.md)
