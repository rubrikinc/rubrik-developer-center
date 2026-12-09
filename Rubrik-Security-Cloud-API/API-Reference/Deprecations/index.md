# GraphQL API Deprecations

This document lists all deprecated fields, queries, mutations, and enum values in the Rubrik Security Cloud GraphQL API.

## Deprecated Fields

*Extracted from schema: 20261130.graphql*

**Total deprecated items: 370**

### Deprecated Query Fields

- **`accountId`**: This endpoint is deprecated.
- **`accountSettings`**: Use getAccountSettingValue or getAccountSettingValueWithDefault instead.
- **`allAzureResourceGroups`**: Use allResourceGroupsFromAzure instead.
- **`allAzureSubnets`**: Use allAzureCloudAccountSubnetsByRegion instead.
- **`allCdpVmsInfos`**: Deprecated: API is not supported anymore.
- **`allClusterWebCertsAndIpmis`**: Use clusterConnection instead.
- **`allGcpCloudAccountProjectsForOauth`**: Please use gcpListAllProjectsForOauth instead.
- **`allMissingClusters`**: Missing cluster management has been retired.
- **`allPendingActions`**: Pending actions are an internal implementation detail of RSC-to-CDM synchronization and are not intended for external use.
- **`allUsersOnAccountConnection`**: Use usersInCurrentAndDescendantOrganization instead.
- **`allVmRecoveryJobsInfo`**: Deprecated: API is not supported anymore. Use allWorkloadsRecoveryInfo instead.
- **`allWebhooks`**: Use allWebhooksV2 instead.
- **`awsValidatePermissions`**: Use validatePermissions instead.
- **`azureExocomputeNetworkSetupTemplate`**: Azure networking resources creation for Exocompute using ARM template will not be supported.
- **`failoverClusterTopLevelDescendants`**: No more users of failoverClusterTopLevelDescendants.
- **`getCloudAccountsMissingPermissions`**: Use validatePermissions instead.
- **`getKorgTaskchainStatus`**: Use `taskchain` field instead.
- **`getPermissions`**: Use allEffectiveRbacPermissions instead.

### Deprecated Mutation Fields

- **`backupO365Mailbox`**: Use backupM365Mailbox instead.
- **`backupO365Onedrive`**: Use backupM365Onedrive instead.
- **`backupO365SharepointDrive`**: Use backupM365SharepointDrive instead.
- **`backupO365Team`**: Use backupM365Team instead.
- **`cancelTaskchain`**: Endpoint is no longer maintained
- **`createAutomaticAwsTargetMapping`**: This mutation is deprecated. Use createAwsTarget to create an AWS archival location on each Rubrik cluster.
- **`createAutomaticAzureTargetMapping`**: This mutation is deprecated. Use createAzureTarget to create an Azure archival location on each Rubrik cluster.
- **`createAutomaticRcsTargetMapping`**: This mutation is deprecated. Use createRcvLocationsFromTemplate to create Rubrik Cloud Vault Azure archival locations.
- **`createRole`**: This endpoint is deprecated.
- **`deleteCertificate`**: Deprecated. Use deleteGlobalCertificate instead.
- **`deleteCloudWorkloadSnapshot`**: Use deleteUnmanagedSnapshots instead.
- **`deleteSapHanaDbSnapshot`**: Please use deleteUnmanagedSnapshots mutation instead or use the RSC UI delete button from snapshots page
- **`downloadReportCsvAsync`**: Use downloadFile instead.
- **`downloadReportPdfAsync`**: Use downloadFile instead.
- **`exportO365Mailbox`**: Use exportO365MailboxV2 instead.
- **`gcpCloudAccountAddManualAuthProject`**: Use addGcpCloudAccountManualAuthProject instead.
- **`gcpCloudAccountAddProjects`**: Use addGcpCloudAccountProjectsAsync instead.
- **`gcpCloudAccountUpgradeProjects`**: Use updateGcpCloudAccountProjectsAsync instead.
- **`recoverCloudDirectPath`**: Not in use. Use recoverCloudDirectMultiPaths instead.
- **`restoreO365Mailbox`**: Use restoreO365MailboxV2 instead.
- **`seedInitialPolicies`**: Use seedEnabledPolicies instead.
- **`setIpWhitelistEnabled`**: use `setIpWhitelistSetting` instead.
- **`setMissingClusterStatus`**: Missing cluster management has been retired.
- **`testExistingWebhook`**: Use sendTestMessageToExistingWebhook instead.
- **`updateAgentDeploymentSettingInBatch`**: Deprecated. Use updateAgentDeploymentSettingInBatchNew instead.
- **`updateAutomaticAwsTargetMapping`**: This mutation is deprecated. Use updateAwsTarget to update each AWS archival location.
- **`updateAutomaticAzureTargetMapping`**: This mutation is deprecated. Use updateAzureTarget to update each Azure archival location.
- **`updateCertificate`**: Deprecated. Use updateGlobalCertificate instead.
- **`updateIpWhitelist`**: use `setIpWhitelistSetting` to update the mode, or `update/add/deleteIpWhitelistEntries` to update entries instead.
- **`updateMssqlLogShippingConfigurationV1`**: Use updateMssqlLogShippingConfiguration instead.
- **`updateRcsAutomaticTargetMapping`**: This mutation is deprecated. Use updateRcvTarget to update each Rubrik Cloud Vault Azure archival location.
- **`updateRole`**: This endpoint is deprecated.
- **`updateWebhook`**: Use updateWebhookV2 instead.

### Deprecated Type Fields

#### ActivityEntry

- **`category`**: Use action_type instead.
- **`changeDetails`**: Use primary_target_entity.changes instead.
- **`targetEntity`**: Use primary_target_entity instead.

#### ActivitySeries

- **`orgId`**: Deprecated. Refer to organizations.
- **`orgName`**: Deprecated. Refer to organizations.

#### AdContactMetadata

- **`organisation`**: Use 'company' instead.

#### AdOuMetadata

- **`gposLinked`**: Use linked_gpo_metadata instead.

#### AppAccessGraph

- **`counts`**: Clients can derive these values from per-node counts in `nodes`; kept for one release for backward compatibility.
- **`userAppAccessData`**: Use `nodes` and `edges` instead; kept for one release for backward compatibility.

#### AppAccessPrincipal

- **`applicationLogoId`**: Use logo_id instead. Will be removed in a future release.

#### AppNode

- **`applicationLogoId`**: Use logo_id instead. Will be removed in a future release.

#### ArchivalSpec

- **`isComplianceImmutabilityEnabled`**: Compliance Retention Lock is no longer supported.
- **`storageSetting`**: Use archivalGroup instead.

#### AuthorizedOps

- **`operations`**: Use authorizedOperations instead.

#### AwsCloudAccountFeaturesWithExoConfigs

- **`exocomputeConfigs`**: deprecated in favor of BYOK8s. Please use configs instead.

#### AwsCustomerManagedExocomputeConfig

- **`clusterName`**: Use clusterName from AwsExocomputeClusterConnect API instead.

#### AwsExocomputeConfig

- **`configs`**: Deprecated in favor of BYOK8s, use exocomputeConfigs instead.
- **`mappedCloudAccountIds`**: Use mappedCloudAccounts instead, cloud account IDs of mapped accounts are contained in mappedCloudAccounts.

#### AwsFeatureConfig

- **`exocomputeConfigs`**: Deprecated in favor of BYOK8s, use exocomputeConfigurations instead.

#### AwsNativeEbsVolume

- **`awsNativeAccount`**: Deprecated, use awsAccount instead.
- **`isIndexingEnabled`**: Deprecated, use fileIndexingStatus instead.

#### AwsNativeEc2Instance

- **`awsNativeAccount`**: Deprecated, use awsAccount instead.
- **`isIndexingEnabled`**: Deprecated, use fileIndexingStatus instead.

#### AwsNativeRdsInstance

- **`awsNativeAccount`**: Deprecated, use awsAccount instead.

#### AwsNativeS3Bucket

- **`awsNativeAccount`**: Deprecated, use awsAccount instead.

#### AwsPermissionDiff

- **`unresolvedFeatures`**: Use the NOT_AVAILABLE entries instead.

#### AzureAdDirectory

- **`isProvisioned`**: Use provisioningState instead.

#### AzureAdPimPolicy

- **`activationMaxDurationMinutes`**: Use activation_max_duration_seconds instead.
- **`activeAssignmentExpirationDays`**: Use active_assignment_expiration_seconds instead.
- **`eligibleAssignmentExpirationDays`**: Use eligible_assignment_expiration_seconds instead.

#### AzureAdRelatedItemCount

- **`relationshipType`**: Deprecated, use relatedItemType instead.

#### AzureAdReverseRelationship

- **`relatedObjectIds`**: use `relatedObjects` instead.

#### AzureBlobConfig

- **`continuousBackupRetentionInDays`**: This field is deprecated.

#### AzureCloudAccountRolePermission

- **`excludedActions`**: Use excludedActionsWithUseCase instead.
- **`excludedDataActions`**: Use excludedDataActionsWithUseCase instead.
- **`includedActions`**: Use includedActionsWithUseCase instead.
- **`includedDataActions`**: Use includedDataActionsWithUseCase instead.

#### AzureDevOpsOrganization

- **`backupLocationId`**: Use backupLocation.id instead.
- **`backupLocationName`**: Use backupLocation.name instead.
- **`backupRegion`**: Use backupLocation.cloudSpecificRegion instead.
- **`exocomputeHostName`**: Use cloudNativeExocompute.hostName instead.
- **`exocomputeId`**: Use cloudNativeExocompute.id instead.

#### AzureExocomputeOptionalConfigInRegion

- **`enableUserDefinedRouting`**: Use aksOutboundType instead, it also supports the NAT gateway.

#### AzureNativeManagedDisk

- **`allAttachedAzureNativeVirtualMachines`**: Deprecated, use attachedAzureNativeVirtualMachines instead.
- **`azureNativeResourceGroupAndSubscriptionDetails`**: Deprecated, use azureResourceGroupDetails instead.
- **`isFileIndexingEnabled`**: Deprecated, use fileIndexingStatus instead.
- **`resourceGroup`**: Deprecated, use azureResourceGroup instead.

#### AzureNativeResourceGroup

- **`azureNativeSubscriptionDetails`**: Deprecated, use azureSubscriptionDetails instead.
- **`subscription`**: Deprecated, use azureSubscription instead.

#### AzureNativeVirtualMachine

- **`azureNativeResourceGroupAndSubscriptionDetails`**: Deprecated, use azureResourceGroupDetails instead.
- **`isFileIndexingEnabled`**: Deprecated, use fileIndexingStatus instead.
- **`resourceGroup`**: Deprecated, use azureResourceGroup instead.

#### AzurePostgresFlexibleServer

- **`skuTier`**: Use `computeTier` instead.

#### AzureSqlDatabaseServer

- **`azureNativeResourceGroup`**: Deprecated, use azureResourceGroup instead.
- **`azureNativeResourceGroupAndSubscriptionDetails`**: Deprecated, use azureResourceGroupDetails instead.

#### AzureSqlManagedInstanceServer

- **`azureNativeResourceGroup`**: Deprecated, use azureResourceGroup instead.
- **`azureNativeResourceGroupAndSubscriptionDetails`**: Deprecated, use azureResourceGroupDetails instead.

#### AzureStorageAccount

- **`azureNativeResourceGroupAndSubscriptionDetails`**: Deprecated, use azureResourceGroupDetails instead.
- **`resourceGroup`**: Deprecated, use azureResourceGroup instead.

#### AzureSubscriptionWithExoConfigs

- **`mappedCloudAccountIds`**: Use mappedCloudAccounts instead. The cloud account IDs of the mapped accounts are contained in the field 'mappedCloudAccounts'.

#### BackupLocationSpec

- **`isComplianceImmutabilityEnabled`**: Compliance Retention Lock is no longer supported.

#### BlueprintCdmLocation

- **`bootPriority`**: deprecated, use boot priority from recovery spec instead.

#### CascadingArchivalSpec

- **`archivalLocation`**: Use archivalLocationToClusterMapping instead.

#### CcWithCloudInfo

- **`cloudAccountId`**: This field is deprecated because it is no longer used.

#### CdmManagedAwsTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmManagedAzureTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmManagedDcaTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmManagedGcpTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmManagedGlacierTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmManagedLckTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmManagedNfsTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmManagedS3CompatibleTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmManagedTapeTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CdmSnapshot

- **`k8sAppMetadata`**: Deprecated in favor of k8sResourceSummary for resource summaries and the k8sSnapshotResourceObjects connection for per-object listings.
- **`slaDomain`**: Associating an SLA ID with a snapshot could lead to a wrong idea since if the SLA is edited, then its config would be different from what is being seen

#### CdmTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### CloudAccountFilterValues

- **`values`**: Use named_values instead.

#### Cluster

- **`isHealthy`**: Use systemStatus instead.
- **`statusFromDb`**: Use status instead.

#### ClusterConnection

- **`aggregateClusterHealth`**: This field is deprecated because it is no longer used.

#### ClusterSlaDomain

- **`ownerOrgName`**: This field has been deprecated in favor of ownerOrg field.
- **`replicationSpec`**: Use replicationSpecsV2 instead.

#### Column

- **`aggregate`**: This field is not useful.
- **`dimensional`**: This field is not useful.
- **`nullable`**: This field is not useful.
- **`type`**: This field is not useful.

#### CreateAwsExocomputeConfigsReply

- **`configs`**: Deprecated in favor of BYOK8s, use exocomputeConfigs instead.

#### EntraIDGroupMetadataProperties

- **`unprivilegedOwnersNames`**: Replaced by owners field, which includes all owners and their necessary information.

#### EntraIDPrincipalMetadata

- **`appId`**: Use service_principal_properties.app_id instead.
- **`appName`**: Use the name provided in the principal summary instead.
- **`owner`**: Use service_principal_properties.app_owners instead.

#### EulaState

- **`isAccepted`**: Use pactsafeEulaState instead.
- **`isPactsafeEnabled`**: Use isPactsafeV2Enabled instead.

#### FailoverGroupWorkload

- **`workloadType`**: Use managedObjectType instead.

#### FederatedLoginStatus

- **`inventoryCardEnabled`**: No longer used. The inventory card toggle has been removed.

#### FileResult

- **`attributesSummary`**: No longer populated or consumed by any caller.

#### GcpCloudAccountProject

- **`roleId`**: Use GcpCloudAccountFeatureDetail.RoleId instead.

#### GcpCloudSqlInstance

- **`gcpNativeProjectDetails`**: Deprecated, use gcpProjectDetails instead.

#### GcpNativeCloudSqlSpecificSnapshot

- **`kmsKey`**: Use encryptionKey instead.

#### GcpNativeDisk

- **`gcpNativeProject`**: Deprecated, use `gcpProject` instead.
- **`gcpNativeProjectDetails`**: Deprecated, use gcpProjectDetails instead.

#### GcpNativeGceInstance

- **`gcpNativeProject`**: Deprecated, use `gcpProject` instead.
- **`gcpNativeProjectDetails`**: Deprecated, use gcpProjectDetails instead.

#### GcpProject

- **`roleId`**: Use GcpCloudAccountFeatureDetail.RoleId instead.

#### GetExotaskImageBundleReply

- **`bundleImages`**: Use AwsImages.bundleImages instead
- **`bundleVersion`**: Use AwsImages.bundleVersion instead
- **`eksVersion`**: Use AwsImages.eksVersion instead
- **`repoUrl`**: Use AwsImages.repoUrl instead

#### GetMfaSettingReply

- **`mandatoryTotpEnforcementDate`**: Deprecated. Query MandatoryTotpGracePeriod instead.

#### GetSkippedTeamsSiteReportResp

- **`totalSkippedSiteCount`**: api now triggers async download and does not return the count.

#### GlobalSlaReply

- **`allOrgsWithAccess`**: This field is deprecated and has been replaced by the allOrgsHavingAccess field, which must be used instead.
- **`logConfig`**: Use objectSpecificConfigs instead.
- **`ownerOrgName`**: This field has been deprecated in favor of ownerOrg field.
- **`replicationSpec`**: Use replicationSpecsV2 instead.

#### GpoLabelPaths

- **`label`**: Use policy_insights instead.

#### GpoSettingsChangeDataRes

- **`labelPaths`**: Use policy_insight_details instead.

#### IdentityMetadata

- **`identityTags`**: This field is no longer populated. Use the principal summary\\nquery instead.

#### IdentityViolationDetails

- **`identityTags`**: This field is no longer populated. Use the principal summary\\nquery instead.

#### IdentityViolationsSummary

- **`identityTags`**: This field is no longer populated. Use the principal summary\\nquery instead.

#### IdpClaimAttributeType

- **`type`**: type is deprecated, use attributeType instead.

#### LinkedGpoMetadata

- **`managedBy`**: AD GPO don't have managed by attribute.

#### M365BackupStorageGroup

- **`configuredGroupSpec`**: Use configuredGroupSpecification instead.

#### ManagedVolume

- **`physicalUsedSize`**: Use reportWorkload with the metric physicalBytes instead.

#### MongoSource

- **`dataHosts`**: Use hostDetails instead.

#### NutanixVm

- **`blueprintId`**: Use recoveryPlansInfo instead.
- **`blueprintName`**: Use recoveryPlansInfo instead.
- **`isBlueprintChild`**: Use recoveryPlansInfo instead.

#### O365Group

- **`configuredGroupSpec`**: Use configuredGroupSpecification instead.

#### OrgSegregatedConsumption

- **`exchangeConsumption`**: Use segregatedObjectTypeConsumption instead.
- **`objectTypeUsage`**: Use segregatedObjectTypeConsumption instead.
- **`onedriveConsumption`**: Use segregatedObjectTypeConsumption instead.
- **`sharepointConsumption`**: Use segregatedObjectTypeConsumption instead.

#### Permissions

- **`directPermissions`**: Get the ace ranks from representation ranks sstable
- **`permissionsByGroup`**: Get the ace ranks from representation ranks sstable
- **`permissionsByRole`**: Get the ace ranks from representation ranks sstable

#### PolicyDetail

- **`objectsPercentCoverage`**: Deprecated. Use percentCoverage instead.
- **`pendingAnalysisObjects`**: Deprecated. No longer used.

#### PolicyObj

- **`attributesSummary`**: No longer populated or consumed by any caller.

#### QueryRCVReadersOwnerEncryptionKeyReply

- **`ownerEncryptionKeyDetails`**: Use ownerEncryptionKeyDetailsOptional; this field is only present when ownerExists is true.

#### RbacObject

- **`objectId`**: Deprecated: use managedId instead.

#### RcvBliMigrationDetails

- **`migrationStatus`**: Use bli_migration_status instead.
- **`migrationUnavailabilityReason`**: Use bli_migration_unavailability_reason instead.

#### RcvEntitlement

- **`bundle`**: Use tier and redundancy fields instead.

#### RcvEntitlementWithExpirationDate

- **`bundle`**: Use tier and redundancy fields instead.

#### RdsInstanceExportDefaults

- **`supportedDbEngineVersions`**: Use availableDbEngineVersions instead.

#### RecoveryPlan

- **`pauseBetweenPriorityGroups`**: Use pauseBetweenPriorityGroups in the BlueprintRecoverySpecinstead.
- **`recoveryRange`**: Use recoveryInfo on the RecoveryPlanChild instead.

#### RecoveryPlansInfo

- **`recoveryType`**: Use recoveryPlanType instead.

#### RemediationMetadata

- **`policyViolationId`**: Use targets instead.

#### Role

- **`effectivePermissions`**: Use effectiveRbacPermissions instead.
- **`permissions`**: Use effectiveRbacPermissions and explicitlyAssignedPermissions instead.
- **`syncedClusters`**: Deprecated: use paginatedSyncedClusters instead

#### RoleTemplate

- **`permissions`**: Use explicitlyAssignedPermissions instead.

#### RscTag

- **`name`**: This field is deprecated. Use value instead.

#### RubrikManagedAwsTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedAzureTarget

- **`accessKey`**: Access key response no longer supported.
- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedDcaTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedGcpTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedGlacierTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedLckTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedNfsTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedRcsTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.
- **`privateEndpointConnection`**: Use privateEndpointConnections instead.
- **`storageConsumptionValue`**: Use consumedBytes instead.

#### RubrikManagedRcvAwsTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedRcvGcpTarget

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedS3CompatibleTarget

- **`ibmDetails`**: Use ibmDetail instead.
- **`immutabilitySettings`**: Use immutabilitySetting instead.
- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### RubrikManagedTapeTargetType

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### SapHanaHostObject

- **`host`**: Use systemHost instead.

#### SelfServicePermission

- **`inventoryRoot`**: Use hierarchyRoot field instead.

#### SensitiveDataSummaryBreakdown

- **`dataCategories`**: Use dataCategoryStats instead.
- **`dataTypes`**: Use dataTypeStats instead.

#### Snappable

- **`orgName`**: `snappableOrg` field captures the basic org details.

#### SuspiciousFileInfo

- **`fileId`**: Use O365Info.file_id instead.

#### TakeOnDemandSnapshotTaskchainUuid

- **`isComplianceImmutabilitySupported`**: Compliance Retention Lock is no longer supported.

#### TaskDetail

- **`orgName`**: `taskOrg` field captures the basic org details.

#### TprRulesMap

- **`dataManagementByObjectWorkloads`**: Use tprRulesByObjectType instead.

#### UpdateAwsExocomputeConfigsReply

- **`configs`**: Deprecated in favor of BYOK8s, use exocomputeConfigs instead.

#### VSphereBlueprint

- **`recoveryInfo`**: Use recoveryInfo on the RecoveryPlanChild instead.

#### Vcd

- **`allVcenterConnectionStatuses`**: Use allVcenterConnectionsInfo instead.

#### VsphereBlueprintNew

- **`recoveryInfo`**: Use recoveryInfo on the RecoveryPlanChild instead.
- **`timeoutBetweenPriorityGroups`**: This field is deprecated. Use pauseBetweenPriorityGroups in the BlueprintRecoverySpec instead.

#### VsphereComputeCluster

- **`hasDatastoresForRecovery`**: Use recoveryTargetDescendantConnection field directly instead

#### VsphereHost

- **`hasDatastoresForRecovery`**: Use recoveryTargetDescendantConnection field directly instead

#### VsphereResourcePool

- **`hasDatastoresForRecovery`**: Use recoveryTargetDescendantConnection field directly instead

#### VsphereVm

- **`blueprintId`**: Use recoveryPlansInfo instead.
- **`blueprintName`**: Use recoveryPlansInfo instead.
- **`isBlueprintChild`**: Use recoveryPlansInfo instead.

#### WorkloadRecoveryInfo

- **`oldWorkloadId`**: Use the set of [oldWorkloadId + oldWorkloadIds] instead for multiple old IDs mapping to the same new ID.

#### for

- **`hypervServers`**: Use hypervServersPaginated instead.
- **`investigationCsvDownloadLink`**: This endpoint is deprecated.
- **`ipWhitelist`**: use `ipWhitelistEntries` and `ipWhitelistSettings` instead.
- **`k8sAppManifest`**: Not supported anymore.
- **`mssqlDefaultProperties`**: Use mssqlDefaultPropertiesOnCluster instead.
- **`o365SharepointObjects`**: This is deprecated as it was tied to the specific object type. Use o365SharepointObjectList instead.
- **`pendingAction`**: Pending actions are an internal implementation detail of RSC-to-CDM synchronization and are not intended for external use.
- **`protectedVolumesCount`**: This functionality is incorrect and deprecated.
- **`recoverDb2DatabaseToEndOfBackup`**: Use mutation field instead. This query field will be removed in a future release.
- **`recoverDb2DatabaseToPointInTime`**: Use mutation field instead. This query field will be removed in a future release.
- **`snapshotFilesDelta`**: This endpoint only works for Data Center workloads. Use snapshotFilesDeltaV2 instead.
- **`tableFilters`**: No longer supported.
- **`taskDetailGroupByConnection`**: This endpoint doesn't provide new data. Use the count field in taskDetailConnection instead
- **`userGroups`**: Use groupsInCurrentAndDescendantOrganization instead.

#### is

- **`AWS_TAG`**: Use EC2_INSTANCE_VPC_ID or RDS_INSTANCE_VPC_ID instead.
- **`AZURE_DISK_SIZE`**: Use AZURE_DISK_CRG_SUBSCRIPTION_ID instead.
- **`AZURE_VM_SIZE`**: Use AZURE_VM_CRG_SUBSCRIPTION_ID instead.
- **`CLOUDDIRECT_NAS_NAMESPACE_VENDOR_TYPE`**: Not implemented - no longer used.
- **`DOMAIN_HAS_FOREST`**: Use EBS_VOLUME_NAME_OR_VOLUME_ID instead.
- **`EBS_VOLUME_INDEXING_STATUS`**: Use EBS_VOLUME_NAME_OR_VOLUME_ID instead.
- **`EBS_VOLUME_TYPE`**: Use EC2_INSTANCE_NAME_OR_INSTANCE_ID instead.
- **`EC2_INSTANCE_INDEXING_STATUS`**: Use EC2_INSTANCE_NAME_OR_INSTANCE_ID instead.
- **`IS_GHOST`**: Not implemented - no longer used.
- **`SAASAPPS_IS_HIDDEN`**: use `SAASAPPS_ORGANIZATION_SCOPE` instead.
- **`TOP_LEVEL_SITES_OF_O365_ORG`**: Not implemented - no longer used.

### Deprecated Enum Values

- **`ACTIVE_DIRECTORY_FOREST_RECOVERY`**: Use EVENT_SERIES instead.
- **`ACTIVE_DIRECTORY_FOREST_RECOVERY_TABLE`**: Use EVENT_SERIES_ALL_TABLE.
- **`ACTIVE_DIRECTORY_FOREST_RECOVERY_TABLE`**: Use EVENT_SERIES_BY_CLUSTER_TABLE.
- **`ACTIVE_DIRECTORY_FOREST_RECOVERY_TABLE`**: Use EVENT_SERIES_BY_CLUSTER_TYPE_TABLE.
- **`ACTIVE_DIRECTORY_FOREST_RECOVERY_TABLE`**: Use EVENT_SERIES_BY_OBJECT_TYPE_TABLE.
- **`ACTIVE_DIRECTORY_FOREST_RECOVERY_TABLE`**: Use EVENT_SERIES_BY_TIME_TABLE.
- **`ARCHIVAL`**: Use `CLOUD_NATIVE_CONFIG_PROTECTION` instead.
- **`ARCHIVAL_LOCATION_DELETE`**: Nothing creates this type; it will be removed in a future release.
- **`ARCHIVAL_LOCATION_DELETE`**: Nothing creates this type; it will be removed in a future release.
- **`ARCHIVAL_LOCATION_DELETE`**: Nothing creates this type; it will be removed in a future release.
- **`ARCHIVAL_LOCATION_DELETE`**: Nothing creates this type; it will be removed in a future release.
- **`ASSIGN_KMS_KEY_VAULT`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`ASSIGN_KMS_KEY_VAULT`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`AUDIT_LIST`**: Use BACKUP_STRIKES_V2 instead.
- **`AUDIT_LIST`**: Use LATEST_GLOBAL_OBJECTS instead.
- **`AWS_IAM_CUSTOMER_ACCOUNT_UPSERT`**: Nothing creates this type; it will be removed in a future release.
- **`AWS_LAMBDA`**: Use AWS_LAUNCH_TEMPLATE_VERSION instead. Backup and\\nrecovery operate on launch-template versions; the bare\\nlaunch-template entity has no producers and is never persisted\\nin the snapshot.
- **`AWS_REGION`**: Use EC2_INSTANCE_VPC_ID or RDS_INSTANCE_VPC_ID instead.
- **`AZURE_DEVOPS_REPOSITORY_PROTECTION`**: Use `LAMINAR_OUTPOST_APPLICATION` instead.
- **`AZURE_DEVOPS_REPOSITORY_PROTECTION`**: Use `LAMINAR_OUTPOST_MANAGED_IDENTITY` instead.
- **`AZURE_DEVOPS_REPOSITORY_PROTECTION`**: Use `LAMINAR_TARGET_APPLICATION` instead.
- **`AZURE_DEVOPS_REPOSITORY_PROTECTION`**: Use `LAMINAR_TARGET_MANAGED_IDENTITY` instead.
- **`AZURE_DEVOPS_REPO_SIZE`**: This field is deprecated and no longer used.
- **`CATEGORY_UNSPECIFIED`**: Use AUTHENTICATION_AND_SECRET_MANAGEMENT instead.
- **`CLOUD_ACCOUNT_UPDATE`**: Use CLUSTER_PEER_TOKEN_GET_AND_SET instead. Removed 2027/09/28.
- **`CLOUD_COST_BY_PROVIDER_TABLE`**: Use CLOUD_COST_TABLE.
- **`CLOUD_DIRECT`**: Nothing returns this sync type; it will be removed in a future release.
- **`CLUSTER_DISCONNECTED`**: This reason is no longer used.
- **`COLDLINE_GCP`**: Use STANDARD_GCP instead.
- **`DELETE_GCP_CLOUD_ACCOUNT`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`DELETE_GCP_CLOUD_ACCOUNT`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`DELETE_REPORT`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`DELETE_REPORT`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`DIRECT_REPORT`**: The SsoPolicyExtension relationship has been removed.
- **`DNS_SERVERS_CHECK`**: Use CLUSTER_NAME_LENGTH_CHECK instead.
- **`EC2_INSTANCE`**: Use UNIFIED_ENCRYPTION_MANAGEMENT instead.
- **`EC2_INSTANCE`**: Use UNIFIED_ENCRYPTION_MANAGEMENT instead.
- **`EDIT_REPLICATION_SETTINGS`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`EDIT_REPLICATION_SETTINGS`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`EDIT_SYSTEM_PREFERENCE`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`EDIT_SYSTEM_PREFERENCE`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`EDIT_SYSTEM_PREFERENCE`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`EDIT_SYS_PREFERENCE`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`EDIT_SYS_PREFERENCE`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`EDIT_SYS_PREFERENCE`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`EXCESSIVE_IDENTITY_RIGHTS`**: Use CATEGORY_UNSPECIFIED instead.
- **`EXOCOMPUTE_EKS_LAMBDA_ROLE_ARN`**: Instance profile corresponds to worker node in an EKS\\ncluster, please use EXOCOMPUTE_EKS_WORKERNODE_INSTANCE_PROFILE\\ninstead.
- **`EXTERNAL_CDM_LOCATION_ID`**: Archived locations should not be queried for.
- **`EXTERNAL_CDM_LOCATION_ID`**: We do not use archival groups currently.
- **`EXTERNAL_CDM_LOCATION_ID`**: We do not use archival groups currently.
- **`FSXN`**: Use specific vendor types instead of GENERIC
- **`GRANULAR_RECOVERY`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`GRANULAR_RECOVERY`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`HYPERV_VM_SNAPSHOT`**: Hyper-V VM poller is no longer used.
- **`IDENTITY_PROVIDER_SECURITY`**: Use CATEGORY_UNSPECIFIED instead.
- **`IDENTITY_PROVIDER_SECURITY`**: Use IDENTITY_HYGIENE instead.
- **`IDENTITY_PROVIDER_SECURITY`**: Use IDENTITY_PROVIDER_SECURITY instead.
- **`IDENTITY_SEGMENTATION_AUDIT`**: Use LATEST_GLOBAL_OBJECTS instead.
- **`INITIALIZING_METADATA`**: INITIALIZING_REPORTS is deprecated.
- **`INSTANCE`**: We don't support promotion based recovery.
- **`IN_PROGRESS`**: No longer applicable.
- **`ISILON`**: Use FSXN (AWS FSx for NetApp ONTAP) or other specific vendor types instead of NETAPP.
- **`IS_ARCHIVAL_COPY`**: A snapshot can potentially be uploaded to multiple archival locations. This field does not give the archival status of the snapshot - whether it is uploaded to all the archival locations or partially uploaded to a few locations. Hence, this filter field is deprecated and would be removed subsequently. Please use a combination of ARCHIVAL_LOCATION_IDS and SOURCE_SNAPSHOT_IDS fields instead.
- **`MANAGE_AUTO_QUARANTINE`**: Superseded by ManageCdmUser. Runtime checks still accept this permission during the transition period.
- **`MANAGE_AUTO_QUARANTINE`**: Superseded by ManageCdmUser. Runtime checks still accept this permission during the transition period.
- **`MODIFY_REPORT`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`MODIFY_REPORT`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`MONGO_DATABASE`**: MONGO_DB is deprecated and no longer used.
- **`NF_ANOMALIES`**: Use OBJECT_PROTECTION_AUDIT_DETAIL instead.
- **`NF_ANOMALIES`**: Use OBJECT_PROTECTION_AUDIT_LIST instead.
- **`OBJECT`**: Use OBJECT or FIELD instead.
- **`OBJECT_PROTECTION_AUDIT_LIST_EXPORT`**: Use TASK_DETAILS instead.
- **`ORACLE_ROOT`**: This root is no longer in use.
- **`OVEREXPOSED`**: Use IDENTITY_HYGIENE instead.
- **`PUBLIC`**: enum value is deprecated.
- **`PURE_STORAGE_VOLUME`**: RECOVERY_PLAN is deprecated and no longer used.
- **`RDS_AWS_NATIVE_ACCOUNT_ID`**: There is no concept of SLA ID on a snapshot. SLA is assigned to an object and snapshots are taken based on the configuration of the SLA Domain at that point of time. However, SLA configurations may change at a later point in time, without reflecting the change on the snapshot, if not retroactively assigned. Hence, this filter field is deprecated and would be removed subsequently.
- **`REMEDIATION_TYPE_IDP_EVENT_REVERT`**: Use REMEDIATION_TYPE_REMEDIATE_ENTRA_ID_RISK instead.
- **`RESIZE_MANAGED_VOLUME`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`RESIZE_MANAGED_VOLUME`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`SECURITY_IDENTITY_DEPARTMENT`**: Use SECURITY_IDENTITY_DIRECT_DESCENDANT_COUNT instead.
- **`SECURITY_IDENTITY_EVENT_DC_NAME`**: Use SECURITY_IDENTITY_EVENT_POLICY_INSIGHTS instead.
- **`SECURITY_IDENTITY_EVENT_TITLE`**: Use SECURITY_IDENTITY_EVENT_TITLE instead.
- **`SIGNIN_LOGS`**: Use SLA_AUDIT_DETAIL_NG instead.
- **`SLA_AUDIT_DETAIL_NG`**: Use SLA_AUDIT_LIST_NG instead.
- **`SLA_AUDIT_LIST_NG`**: Use LATEST_GLOBAL_OBJECTS instead.
- **`SOUTHAMERICA_WEST1`**: Do not use. Specify a valid GCP region instead.
- **`SSO_POLICY_APPLIES_TO`**: The SSO Policy Extension relationship has been removed.
- **`UEKM_RSA_BASED`**: Use UEKM_RSA_BASED or UEKM_AWS_KMS_BASED.
- **`VIEW_AZURE_CLOUD_ACCOUNT`**: Superseded by ViewCdmUser. Runtime checks still accept this permission during the transition period.
- **`VIEW_AZURE_CLOUD_ACCOUNT`**: Superseded by ViewCdmUser. Runtime checks still accept this permission during the transition period.
- **`VIEW_CROSS_ACCOUNT_PAIR`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`VIEW_CROSS_ACCOUNT_PAIR`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`VIEW_DATA_SECURITY_DETAILS`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`VIEW_DATA_SECURITY_DETAILS`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`VIEW_SECURITY_POLICY`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`VIEW_SECURITY_POLICY`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`VIEW_USER`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`VIEW_USER`**: Legacy deprecated operation. No longer used in any RSC APIs.
- **`VSPHERE_RESTORE_FILE_TO_VM`**: VSphere snapshot poller is no longer used.
- **`resourceGroup`**: Deprecated, use azureResourceGroup instead.
- **`timeoutBetweenPriorityGroups`**: Use pauseBetweenPriorityGroups in the BlueprintRecoverySpec instead.
