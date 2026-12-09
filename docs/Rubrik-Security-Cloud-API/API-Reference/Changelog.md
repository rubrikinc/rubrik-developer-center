# GraphQL Schema Changelog

*Generated on December 09, 2026 at 09:36 PM*

This changelog documents the evolution of the GraphQL schema across 69 versions.

!!! note "Not every breaking change affects a generally available feature"
    The schema also carries early access and in-development surfaces, which
    change more freely than shipped ones. Nothing in the schema marks which is
    which, so both appear here the same way. If an entry names a type or
    operation you do not recognize and are not calling, it is most likely one
    of those rather than a change to something you depend on.

    The reliable check is whether your own integrations reference the names
    listed. Search this page for the operations you call.

## November 30, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `ListCidrsForComputeSettingInput` type removed
- `ListCidrsForComputeSettingReply` type removed

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `listCidrsForComputeSetting` (deprecated) was removed from object type `Mutation`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument after: String added to field `CdmGroupedSnapshot.cdmSnapshots`
- Argument before: String added to field `CdmGroupedSnapshot.cdmSnapshots`
- Argument first: Int added to field `CdmGroupedSnapshot.cdmSnapshots`
- Argument last: Int added to field `CdmGroupedSnapshot.cdmSnapshots`
- Argument before: String added to field `CdmInventorySubHierarchyRoot.childConnection`
- Argument last: Int added to field `CdmInventorySubHierarchyRoot.childConnection`
- Argument before: String added to field `CdmInventorySubHierarchyRoot.descendantConnection`
- Argument last: Int added to field `CdmInventorySubHierarchyRoot.descendantConnection`
- Argument before: String added to field `CdmInventorySubHierarchyRoot.topLevelDescendantConnection`
- Argument last: Int added to field `CdmInventorySubHierarchyRoot.topLevelDescendantConnection`
- Argument after: String added to field `CdmSnapshotGroupBySummary.cdmSnapshots`
- Argument before: String added to field `CdmSnapshotGroupBySummary.cdmSnapshots`
- Argument first: Int added to field `CdmSnapshotGroupBySummary.cdmSnapshots`
- Argument last: Int added to field `CdmSnapshotGroupBySummary.cdmSnapshots`
- Argument after: String added to field `Crawl.crawlObjConnection`
- Argument before: String added to field `Crawl.crawlObjConnection`
- Argument first: Int added to field `Crawl.crawlObjConnection`
- Argument last: Int added to field `Crawl.crawlObjConnection`
- Member OktaPrincipalMetadata was added to `Union` type IdpSpecificMetadata
- Argument before: String added to field `InventoryRoot.descendantConnection`
- Argument last: Int added to field `InventoryRoot.descendantConnection`
- Argument before: String added to field `InventorySubHierarchyRoot.childConnection`
- Argument last: Int added to field `InventorySubHierarchyRoot.childConnection`
- Argument before: String added to field `InventorySubHierarchyRoot.descendantConnection`
- Argument last: Int added to field `InventorySubHierarchyRoot.descendantConnection`
- Argument before: String added to field `InventorySubHierarchyRoot.topLevelDescendantConnection`
- Argument last: Int added to field `InventorySubHierarchyRoot.topLevelDescendantConnection`
- Argument before: String added to field `MssqlDatabase.cdmGroupedSnapshots`
- Argument last: Int added to field `MssqlDatabase.cdmGroupedSnapshots`
- Argument before: String added to field `MssqlDatabase.cdmSnapshots`
- Argument last: Int added to field `MssqlDatabase.cdmSnapshots`
- Argument before: String added to field `PolarisInventorySubHierarchyRoot.childConnection`
- Argument last: Int added to field `PolarisInventorySubHierarchyRoot.childConnection`
- Argument before: String added to field `PolarisInventorySubHierarchyRoot.descendantConnection`
- Argument last: Int added to field `PolarisInventorySubHierarchyRoot.descendantConnection`
- Argument before: String added to field `PolarisInventorySubHierarchyRoot.topLevelDescendantConnection`
- Argument last: Int added to field `PolarisInventorySubHierarchyRoot.topLevelDescendantConnection`
- Argument after: String added to field `PolarisSnapshotGroupByNew.polarisSnapshotConnection`
- Argument before: String added to field `PolarisSnapshotGroupByNew.polarisSnapshotConnection`
- Argument first: Int added to field `PolarisSnapshotGroupByNew.polarisSnapshotConnection`
- Argument last: Int added to field `PolarisSnapshotGroupByNew.polarisSnapshotConnection`
- Argument snapshotId: String added to field `Query.allDbParameterGroupsByRegionFromAws`
- Argument before: String added to field `VolumeGroup.cdmSnapshots`
- Argument last: Int added to field `VolumeGroup.cdmSnapshots`
- VsphereNamespace object implements VcfaProjectChildType interface

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `INTUNE` enum value added to enum `ActivityEntityType`
??? note "4 enum values added to enum `ActivityObjectTypeEnum`"

    - `VMWARE_NAMESPACE`
    - `VMWARE_SUPERVISOR`
    - `VMWARE_TAG`
    - `VMWARE_TAG_CATEGORY`

- `ACTOR_STATE_CANDIDATE` enum value added to enum `ActorIdentificationState`
??? note "7 enum values added to enum `AuditObjectType`"

    - `AD_OBJECT_LOCK_POLICY`
    - `AGENT_CLOUD_MCP_SERVER`
    - `VMWARE_HOST`
    - `VMWARE_NAMESPACE`
    - `VMWARE_SUPERVISOR`
    - `VMWARE_TAG`
    - `VMWARE_TAG_CATEGORY`

- `MANAGE_M365_JOURNAL_MIGRATION` enum value added to enum `AuthorizedOperation`
- `VIEW_M365_JOURNAL_MIGRATION` enum value added to enum `AuthorizedOperation`
- `DEGRADED_PRE_REPAIR` enum value added to enum `ClusterDiskStatus`
- `DEGRADED_REPAIR` enum value added to enum `ClusterDiskStatus`
??? note "7 enum values added to enum `DataGovObjectType`"

    - `HPE_VME_CLOUD`
    - `HPE_VME_CLUSTER`
    - `HPE_VME_GROUP`
    - `HPE_VME_HOST`
    - `HPE_VME_MANAGER`
    - `HPE_VME_ROOT`
    - `HPE_VME_VIRTUAL_MACHINE`

- `LOG_TASKS_INSTANCE` enum value added to enum `DataViewTypeEnum`
??? note "4 enum values added to enum `EventObjectType`"

    - `VMWARE_NAMESPACE`
    - `VMWARE_SUPERVISOR`
    - `VMWARE_TAG`
    - `VMWARE_TAG_CATEGORY`

- `FOREST_RECOVERY_STEP_REGISTER_DNS_RECORDS` enum value added to enum `ForestRecoveryStep`
??? note "5 enum values added to enum `GcpRegion`"

    - `AU`
    - `CA`
    - `DE`
    - `IN`
    - `IT`

??? note "3 enum values added to enum `HierarchyFilterField`"

    - `K8S_POSTGRES_DB_CLUSTER_DEPLOYMENT_MODEL`
    - `K8S_POSTGRES_DB_CLUSTER_STATUS`
    - `MARIADB_INSTANCE_CLUSTER_MODE`

- `AGENT_CLOUD_POLICY` enum value added to enum `HierarchyObjectTypeEnum`
- `K8S_POSTGRES_DB_CLUSTER_LAST_REFRESH` enum value added to enum `HierarchySortByField`
- `K8S_POSTGRES_DB_CLUSTER_STATUS` enum value added to enum `HierarchySortByField`
??? note "8 enum values added to enum `IdentityAlertEventType`"

    - `EVENT_TYPE_INTUNE_ASSIGNMENT_ADD`
    - `EVENT_TYPE_INTUNE_ASSIGNMENT_CHANGE`
    - `EVENT_TYPE_INTUNE_ASSIGNMENT_REMOVE`
    - `EVENT_TYPE_INTUNE_DEVICE_ACTION`
    - `EVENT_TYPE_INTUNE_OBJECT_ADD`
    - `EVENT_TYPE_INTUNE_OBJECT_CHANGE`
    - `EVENT_TYPE_INTUNE_OBJECT_DELETE`
    - `EVENT_TYPE_INTUNE_OTHER`

- `ACTOR_STATE_CANDIDATE` enum value added to enum `IdentityEventActorIdentificationState`
- `SANGFOR` enum value added to enum `InventoryCard`
- `EVENT_ACTION_TYPE_DEVICE_ACTION` enum value added to enum `LambdaEventActionType`
??? note "8 enum values added to enum `LambdaEventType`"

    - `EVENT_TYPE_INTUNE_ASSIGNMENT_ADD`
    - `EVENT_TYPE_INTUNE_ASSIGNMENT_CHANGE`
    - `EVENT_TYPE_INTUNE_ASSIGNMENT_REMOVE`
    - `EVENT_TYPE_INTUNE_DEVICE_ACTION`
    - `EVENT_TYPE_INTUNE_OBJECT_ADD`
    - `EVENT_TYPE_INTUNE_OBJECT_CHANGE`
    - `EVENT_TYPE_INTUNE_OBJECT_DELETE`
    - `EVENT_TYPE_INTUNE_OTHER`

- `AGENT_CLOUD_POLICY` enum value added to enum `ManagedObjectType`
- `RUBRIK_AI` enum value added to enum `NewCaseSource`
- `MANAGE_M365_JOURNAL_MIGRATION` enum value added to enum `Operation`
- `VIEW_M365_JOURNAL_MIGRATION` enum value added to enum `Operation`
- `POLICY_TYPE_OKTA_ITP` enum value added to enum `PolicyType`
- `GCP_SPANNER_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `AGENT_CLOUD_MCP_SERVER` enum value added to enum `UserAuditObjectTypeEnum`
??? note "3 enum values added to enum `WorkloadLevelHierarchy`"

    - `ATLASSIAN_CONFLUENCE_SPACE`
    - `ATLASSIAN_JIRA_FIXED_OBJECT`
    - `ATLASSIAN_JIRA_PROJECT`

??? note "111 types added"

    - `ActiveDirectoryComparisonSnapshotInfo`
    - `ActiveDirectoryComparisonSnapshotInput`
    - `ActiveDirectoryDiffObjectSearchField`
    - `ActiveDirectoryDriftChangeType`
    - `ActiveDirectoryForestRestoreInfo`
    - `ActiveDirectorySnapshotComparisonJob`
    - `ActiveDirectorySnapshotComparisonJobConnection`
    - `ActiveDirectorySnapshotComparisonJobEdge`
    - `ActiveDirectorySnapshotComparisonJobSummary`
    - `ActiveDirectorySnapshotComparisonPhase`
    - `ActiveDirectorySnapshotDiffObject`
    - `ActiveDirectorySnapshotDiffObjectConnection`
    - `ActiveDirectorySnapshotDiffObjectEdge`
    - `ActiveDirectorySnapshotInfo`
    - `CloudDirectContainerImage`
    - `GcpCustomPlacement`
    - `GcpCustomPlacementInput`
    - `GcpSpannerDatabaseSpecificSnapshot`
    - `IntuneObjectDetails`
    - `IntuneObjectType`
    - `K8sPostgresDatabase`
    - `K8sPostgresDatabaseStatus`
    - `K8sPostgresDbCluster`
    - `K8sPostgresDbClusterAppMetadata`
    - `K8sPostgresDbClusterStatus`
    - `K8sPostgresDeploymentModel`
    - `K8sPostgresSnapshotType`
    - `K8sVmStorageMigrationAccessMode`
    - `K8sVmStorageMigrationConfigInput`
    - `K8sVmStorageMigrationVolumeMode`
    - `K8sVmVolumeToStorageClassAccessMode`
    - `K8sVmVolumeToStorageClassInput`
    - `K8sVmVolumeToStorageClassVolumeMode`
    - `MariadbBackupNodePreference`
    - `MariadbHaClusterInfo`
    - `MariadbTopologyReplicaInfo`
    - `OktaApplicationSchema`
    - `OktaApplicationSchemaConnection`
    - `OktaApplicationSchemaEdge`
    - `OktaApplicationSchemaFilter`
    - `OktaApplicationSchemaFilterType`
    - `OktaApplicationSchemaParentTypeFilter`
    - `OktaApplicationSchemaSortByField`
    - `OktaBehaviorDetection`
    - `OktaBehaviorDetectionAnomalousEventSettings`
    - `OktaBehaviorDetectionConnection`
    - `OktaBehaviorDetectionEdge`
    - `OktaBehaviorDetectionFilter`
    - `OktaBehaviorDetectionFilterType`
    - `OktaBehaviorDetectionIdFilter`
    - `OktaBehaviorDetectionIdFilterType`
    - `OktaBehaviorDetectionLocationGranularity`
    - `OktaBehaviorDetectionLocationSettings`
    - `OktaBehaviorDetectionSettingsUnion`
    - `OktaBehaviorDetectionSortByField`
    - `OktaBehaviorDetectionStatus`
    - `OktaBehaviorDetectionType`
    - `OktaBehaviorDetectionVelocitySettings`
    - `OktaConfigurationRef`
    - `OktaConfigurationRule`
    - `OktaConfigurationRules`
    - `OktaConfigurationRulesInput`
    - `OktaConfigurationSettings`
    - `OktaConfigurationSettingsInput`
    - `OktaDeviceAssurancePolicy`
    - `OktaDeviceAssurancePolicyCondition`
    - `OktaDeviceAssurancePolicyConditionConnection`
    - `OktaDeviceAssurancePolicyConditionEdge`
    - `OktaDeviceAssurancePolicyConditionListSortByField`
    - `OktaDeviceAssurancePolicyConnection`
    - `OktaDeviceAssurancePolicyEdge`
    - `OktaDeviceAssurancePolicyFilter`
    - `OktaDeviceAssurancePolicyFilterType`
    - `OktaDeviceAssurancePolicyIdFilter`
    - `OktaDeviceAssurancePolicyPolicyRuleIdFilterType`
    - `OktaDeviceAssurancePolicySortByField`
    - `OktaGeneralSecuritySetting`
    - `OktaGeneralSecuritySettingDetailUnion`
    - `OktaGeneralSecuritySettingType`
    - `OktaGeneralSecuritySettingsResp`
    - `OktaGroupSchema`
    - `OktaGroupSchemaConnection`
    - `OktaGroupSchemaEdge`
    - `OktaObjectType`
    - `OktaPrincipalMetadata`
    - `OktaSchemaAttribute`
    - `OktaSchemaAttributeConnection`
    - `OktaSchemaAttributeEdge`
    - `OktaSchemaAttributeProfileSource`
    - `OktaSchemaAttributeProfileSourceConfiguration`
    - `OktaSchemaAttributeSortByField`
    - `OktaSchemaAttributeType`
    - `OktaThreatInsightAction`
    - `OktaThreatInsightDetail`
    - `OktaUserSchema`
    - `OktaUserSchemaConnection`
    - `OktaUserSchemaEdge`
    - `OktaUserSchemaFilter`
    - `OktaUserSchemaFilterType`
    - `OktaUserSchemaSortByField`
    - `ProtectedObjectTypeToPauseStatus`
    - `ProvisionCloudDirectContainerInput`
    - `ProvisionCloudDirectContainerReply`
    - `RefOneof`
    - `SnapshotComparisonJobStatusFilter`
    - `StartActiveDirectorySnapshotComparisonInput`
    - `StartActiveDirectorySnapshotComparisonReply`
    - `StorageArrayCertificateSource`
    - `ValidateAzureDevOpsRepositoryNameReply`
    - `ValidateGitHubRepositoryNameReply`
    - `VcfaProjectChildType`

- `restoreInfo` field added to `ActiveDirectoryForestRestoreStatus`
- `hasMore` field added to `ActiveDirectoryGpoSettingsData`
- `offset` field added to `ActiveDirectoryGpoSettingsData`
- `templateName` field added to `Activity`
- `intuneObjectDetails` field added to `ActivityAuditorEntityDetails`
- `protectedObjectTypeToPauseStatus` field added to `AzureNativeResourceGroup`
- `k8sPostgresDbClusterAppMetadata` field added to `CdmSnapshot`
- `prefix` field added to `CloudDirectCopyScheduleAssignmentItem`
- `rscPendingObjectPauseAssignment` field added to `CloudNativeTagRule`
- `isAppUpgradeRequired` field added to `ConnectionStatus`
- `customPlacement` input field added to `CreateCloudNativeGcpStorageSettingInput`
- `actorDomainFid` field added to `CrowdStrikeAlertViolationDetails`
- `actorIdpType` field added to `CrowdStrikeAlertViolationDetails`
- `restrictToDaysOfWeek` field added to `DailySnapshotSchedule`
- `actorDomainFid` field added to `DefenderAlertViolationDetails`
- `actorIdpType` field added to `DefenderAlertViolationDetails`
- `slaProtection` field added to `FilesetDetail`
- `customPlacement` field added to `GcpCloudNativeTarget`
- `customPlacement` field added to `GcpTargetTemplate`
- `isArchived` field added to `K8sProtectionSetSummary`
- `liveMountId` input field added to `K8sVirtualMachineDiskFilter`
- `shouldMigrateImmediately` input field added to `K8sVmMountParametersInput`
- `storageMigrationConfig` input field added to `K8sVmMountParametersInput`
??? note "4 fields added to `K8sVmSnapshotSummary`"

    - `isVmArchived`
    - `k8SClusterUuid`
    - `vmId`
    - `vmNamespaceName`

- `rscPendingObjectPauseAssignment` field added to `LabelRule`
- `clusterMode` field added to `MariadbInstance`
- `mariadbHaClusterInfo` field added to `MariadbInstance`
- `provisionCloudDirectContainer` field added to `Mutation`
- `startActiveDirectorySnapshotComparison` field added to `Mutation`
??? note "6 input fields added to `NutanixRestoreFilesConfigInput`"

    - `guestCredentialId`
    - `guestDescription`
    - `guestPassword`
    - `guestUsername`
    - `shouldSaveCredentials`
    - `shouldUseNgtPath`

- `guestCredentialId` field added to `NutanixVmDetail`
- `identityProviderSchema` field added to `OktaIdentityProvider`
??? note "6 fields added to `OktaTenant`"

    - `latestApplicationSchemaCount`
    - `latestBehaviorDetectionRuleCount`
    - `latestDeviceAssurancePolicyCount`
    - `latestGeneralSecuritySettingTypes`
    - `latestGroupSchemaCount`
    - `latestUserSchemaCount`

- `serialNumber` field added to `PhysicalHost`
- `shouldAllowInPlaceOverwrite` input field added to `PostgresAutomatedRestoreDatabaseDetailsInput`
- `shouldRestoreDiskSettings` input field added to `ProxmoxVmExportSnapshotJobConfigInput`
??? note "17 fields added to `Query`"

    - `activeDirectorySnapshotComparisonJobSummary`
    - `activeDirectorySnapshotComparisonJobs`
    - `activeDirectorySnapshotDiffJobObjects`
    - `allActiveDirectoryDcObjectTypes`
    - `allActiveDirectorySnapshotDiffObjectAttributes`
    - `oktaApplicationSchemas`
    - `oktaBehaviorDetections`
    - `oktaConfigurationRules`
    - `oktaConfigurationSettings`
    - `oktaDeviceAssurancePolicies`
    - `oktaDeviceAssurancePolicyConditions`
    - `oktaGeneralSecuritySettings`
    - `oktaGroupSchemas`
    - `oktaSchemaAttributes`
    - `oktaUserSchemas`
    - `validateAzureDevOpsRepositoryName`
    - `validateGitHubRepositoryName`

- `certificateSource` input field added to `StorageArrayDefinitionInput`
- `certificateRequiredDeadline` field added to `StorageArrayDetail`
- `certificateSource` input field added to `StorageArrayV1DefinitionInput`
- `certificateSource` input field added to `StorageArrayV1UpdateDefinitionInput`
- `slaProtection` field added to `UpdateVolumeGroupReply`
- `templateName` field added to `UserAudit`
- `snapshotConsistencySource` field added to `VsphereSupervisor`
- Input field `sourceWorkloadId` of type `String` with default value "" was added to input object type `RecoveryTargetFilter`
- Description Supported in Rubrik CDM version 9.0 and later. Input for batch export snapshots for vSphere. on type BatchExportSnapshotJobConfigV3Input has changed to `Supported` in Rubrik CDM version 9.0 and later. Input for batch export snapshots for vSphere.
- Description Supported in v9.6+ A Kubernetes-style label selector for entry-point workload filtering. on type CdmLabelSelector has changed to `Supported` in v9.6+ v9.6: A Kubernetes-style label selector for entry-point workload filtering. v9.7: A Kubernetes-style label selector, evaluated against namespace labels.
- Description Supported in v9.6+ A Kubernetes-style label selector for entry-point workload filtering. on type CdmLabelSelectorInput has changed to `Supported` in v9.6+ v9.6: A Kubernetes-style label selector for entry-point workload filtering. v9.7: A Kubernetes-style label selector, evaluated against namespace labels.
- Description Supported in v9.6+ A label selector requirement for matching workloads by key, operator, and values. on type CdmLabelSelectorRequirement has changed to `Supported` in v9.6+ v9.6: A label selector requirement for matching workloads by key, operator, and values. v9.7: A label selector requirement on a namespace label.
- Input field `restrictToDaysOfWeek` of type [DayOfWeek!] was added to input object type `DailySnapshotScheduleInput`
- Description Supported in Rubrik CDM version 9.0 and later. Input for batch export snapshots for vSphere. on type ExportSnapshotJobConfigForBatchV3Input has changed to `Supported` in Rubrik CDM version 9.0 and later. Input for batch export snapshots for vSphere.
- Field `GcpCloudAccountProject`.roleId is deprecated
- Field `GcpProject`.roleId is deprecated
- Description Supported in v9.6+ A label selector requirement for matching workloads by key, operator, and values. on type LabelSelectorRequirementInput has changed to `Supported` in v9.6+ v9.6: A label selector requirement for matching workloads by key, operator, and values. v9.7: A label selector requirement on a namespace label.
- Description Rubrik-specific information about snapshots of specific object types. Currently, this is only valid for Azure virtual machine, Azure storage account, AWS EC2, AWS S3, GCP GCE instance, GCP Cloud SQL instance, SaaS, and Okta tenant snapshots. on type PolarisSpecificSnapshot has changed to `Rubrik`-specific information about snapshots of specific object types. Currently, this is only valid for Azure virtual machine, Azure storage account, AWS EC2, AWS S3, GCP GCE instance, GCP Cloud SQL instance, GCP Cloud Spanner database, SaaS, and Okta tenant snapshots.
- Field `Query`.awsValidatePermissions is deprecated
- Field `Query`.getCloudAccountsMissingPermissions is deprecated
- Input field `tprRules` of type [TprRule!] was added to input object type `TprPolicyFilterInput`
- Description Supported in Rubrik CDM version 9.0 and later. The VMware disk device key and the storage location ID it belongs to. on type VmwareStorageIdWithDeviceKeyV2Input has changed to `Supported` in Rubrik CDM version 9.0 and later. The VMware disk device key and the storage location ID it belongs to.

## November 16, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "11 types removed"

    - `CreateWebhookInput`
    - `CreateWebhookReply`
    - `DeleteWebhookInput`
    - `DownloadAuditLogCsvAsyncInput`
    - `FeatureFlagAttributeInput`
    - `FlagAttribute`
    - `SecurityFeaturesStatusEntry`
    - `TestWebhookInput`
    - `TestWebhookReply`
    - `UpdateManagedIdentitiesInput`
    - `UpdateManagedIdentitiesReply`

- `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_BIOS_CONFIGURATIONS_REACT` enum value removed from enum `IntuneDeviceManagementPolicyType`
- `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_FIRMWARE_CONFIGURATION_INTERFACE_REACT` enum value removed from enum `IntuneDeviceManagementPolicyType`
- `allSecurityFeaturesStatuses` field removed from `Query`
- `isCdmEnforcementDisabled` field removed from `UpdateTprPolicyDataMangementClusterReqChangesTemplate`
- `isCdmEnforcementDisabled` field removed from `UpdateTprPolicyDataMangementObjectReqChangesTemplate`
- `isCdmEnforcementDisabled` field removed from `UpdateTprPolicyDataMangementSlaReqChangesTemplate`
- `isCdmEnforcementDisabled` field removed from `UpdateTprPolicySystemConfigReqChangesTemplate`
- Input field `GcpCloudAccountOauthInitiateInput.customerUrl` changed type from `String`! to `String`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `createOnDemandMongoDatabaseBackup` (deprecated) was removed from object type `Mutation`
- Field `createWebhook` (deprecated) was removed from object type `Mutation`
- Field `deleteWebhook` (deprecated) was removed from object type `Mutation`
- Field `downloadAuditLogCsvAsync` (deprecated) was removed from object type `Mutation`
- Field `stopJobInstance` (deprecated) was removed from object type `Mutation`
- Field `testWebhook` (deprecated) was removed from object type `Mutation`
- Field `updateManagedIdentities` (deprecated) was removed from object type `Mutation`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument after: String added to field `ActiveDirectoryDomainController.hypervVirtualMachines`
- Argument before: String added to field `ActiveDirectoryDomainController.hypervVirtualMachines`
- Argument first: Int added to field `ActiveDirectoryDomainController.hypervVirtualMachines`
- Argument last: Int added to field `ActiveDirectoryDomainController.hypervVirtualMachines`
- Argument before: String added to field `AwsNativeRoot.objectTypeDescendantConnection`
- Argument last: Int added to field `AwsNativeRoot.objectTypeDescendantConnection`
- Argument before: String added to field `AzureNativeRoot.objectTypeDescendantConnection`
- Argument last: Int added to field `AzureNativeRoot.objectTypeDescendantConnection`
- Argument before: String added to field `CloudDirectNasNamespace.descendantConnection`
- Argument last: Int added to field `CloudDirectNasNamespace.descendantConnection`
- Argument before: String added to field `CloudDirectNasNamespace.logicalChildConnection`
- Argument last: Int added to field `CloudDirectNasNamespace.logicalChildConnection`
- Argument before: String added to field `CloudDirectNasSystem.descendantConnection`
- Argument last: Int added to field `CloudDirectNasSystem.descendantConnection`
- Argument before: String added to field `CloudDirectNasSystem.logicalChildConnection`
- Argument last: Int added to field `CloudDirectNasSystem.logicalChildConnection`
- Argument after: String added to field `CloudDirectSnapshotsGroupBySummary.cloudDirectSnapshots`
- Argument before: String added to field `CloudDirectSnapshotsGroupBySummary.cloudDirectSnapshots`
- Argument first: Int added to field `CloudDirectSnapshotsGroupBySummary.cloudDirectSnapshots`
- Argument last: Int added to field `CloudDirectSnapshotsGroupBySummary.cloudDirectSnapshots`
- Argument before: String added to field `Db2Instance.descendantConnection`
- Argument last: Int added to field `Db2Instance.descendantConnection`
- Argument before: String added to field `Db2Instance.physicalChildConnection`
- Argument last: Int added to field `Db2Instance.physicalChildConnection`
- Argument before: String added to field `FilesetTemplate.descendantConnection`
- Argument last: Int added to field `FilesetTemplate.descendantConnection`
- Argument before: String added to field `FilesetTemplate.physicalChildConnection`
- Argument last: Int added to field `FilesetTemplate.physicalChildConnection`
- Argument before: String added to field `FusionComputeCluster.descendantConnection`
- Argument last: Int added to field `FusionComputeCluster.descendantConnection`
- Argument before: String added to field `FusionComputeCluster.physicalChildConnection`
- Argument last: Int added to field `FusionComputeCluster.physicalChildConnection`
- Argument before: String added to field `FusionComputeHost.descendantConnection`
- Argument last: Int added to field `FusionComputeHost.descendantConnection`
- Argument before: String added to field `FusionComputeHost.physicalChildConnection`
- Argument last: Int added to field `FusionComputeHost.physicalChildConnection`
- Argument before: String added to field `FusionComputeSite.descendantConnection`
- Argument last: Int added to field `FusionComputeSite.descendantConnection`
- Argument before: String added to field `FusionComputeSite.physicalChildConnection`
- Argument last: Int added to field `FusionComputeSite.physicalChildConnection`
- Argument before: String added to field `FusionComputeVrm.descendantConnection`
- Argument last: Int added to field `FusionComputeVrm.descendantConnection`
- Argument before: String added to field `FusionComputeVrm.physicalChildConnection`
- Argument last: Int added to field `FusionComputeVrm.physicalChildConnection`
- Argument before: String added to field `GcpNativeProject.logicalChildConnection`
- Argument last: Int added to field `GcpNativeProject.logicalChildConnection`
- Argument before: String added to field `GcpNativeRoot.objectTypeDescendantConnection`
- Argument last: Int added to field `GcpNativeRoot.objectTypeDescendantConnection`
- Argument before: String added to field `HostShare.descendantConnection`
- Argument last: Int added to field `HostShare.descendantConnection`
- Argument before: String added to field `HostShare.physicalChildConnection`
- Argument last: Int added to field `HostShare.physicalChildConnection`
- Argument before: String added to field `InformixInstance.descendantConnection`
- Argument last: Int added to field `InformixInstance.descendantConnection`
- Argument before: String added to field `InformixInstance.liveMounts`
- Argument last: Int added to field `InformixInstance.liveMounts`
- Argument before: String added to field `InformixInstance.physicalChildConnection`
- Argument last: Int added to field `InformixInstance.physicalChildConnection`
- Argument before: String added to field `IrisdbInstance.descendantConnection`
- Argument last: Int added to field `IrisdbInstance.descendantConnection`
- Argument before: String added to field `IrisdbInstance.liveMounts`
- Argument last: Int added to field `IrisdbInstance.liveMounts`
- Argument before: String added to field `IrisdbInstance.physicalChildConnection`
- Argument last: Int added to field `IrisdbInstance.physicalChildConnection`
- Argument before: String added to field `KosmosParentHierarchyObjectType.descendantConnection`
- Argument last: Int added to field `KosmosParentHierarchyObjectType.descendantConnection`
- Argument before: String added to field `KosmosParentHierarchyObjectType.physicalChildConnection`
- Argument last: Int added to field `KosmosParentHierarchyObjectType.physicalChildConnection`
- Argument before: String added to field `KosmosSnappableHierarchyObjectType.liveMounts`
- Argument last: Int added to field `KosmosSnappableHierarchyObjectType.liveMounts`
- Argument before: String added to field `MariadbInstance.descendantConnection`
- Argument last: Int added to field `MariadbInstance.descendantConnection`
- Argument before: String added to field `MariadbInstance.liveMounts`
- Argument last: Int added to field `MariadbInstance.liveMounts`
- Argument before: String added to field `MariadbInstance.physicalChildConnection`
- Argument last: Int added to field `MariadbInstance.physicalChildConnection`
- Argument before: String added to field `MssqlAvailabilityGroup.descendantConnection`
- Argument last: Int added to field `MssqlAvailabilityGroup.descendantConnection`
- Argument before: String added to field `MssqlAvailabilityGroup.logicalChildConnection`
- Argument last: Int added to field `MssqlAvailabilityGroup.logicalChildConnection`
- Argument before: String added to field `MssqlHost.descendantConnection`
- Argument last: Int added to field `MssqlHost.descendantConnection`
- Argument before: String added to field `MssqlHost.physicalChildConnection`
- Argument last: Int added to field `MssqlHost.physicalChildConnection`
- Argument before: String added to field `MssqlInstance.descendantConnection`
- Argument last: Int added to field `MssqlInstance.descendantConnection`
- Argument before: String added to field `MssqlInstance.logicalChildConnection`
- Argument last: Int added to field `MssqlInstance.logicalChildConnection`
- Argument before: String added to field `MysqldbInstance.descendantConnection`
- Argument last: Int added to field `MysqldbInstance.descendantConnection`
- Argument before: String added to field `MysqldbInstance.liveMounts`
- Argument last: Int added to field `MysqldbInstance.liveMounts`
- Argument before: String added to field `MysqldbInstance.physicalChildConnection`
- Argument last: Int added to field `MysqldbInstance.physicalChildConnection`
- Argument before: String added to field `O365Org.childConnection`
- Argument last: Int added to field `O365Org.childConnection`
- Argument before: String added to field `O365Org.searchDescendantConnection`
- Argument last: Int added to field `O365Org.searchDescendantConnection`
- Argument before: String added to field `O365User.childConnection`
- Argument last: Int added to field `O365User.childConnection`
- Argument before: String added to field `PhysicalHost.descendantConnection`
- Argument last: Int added to field `PhysicalHost.descendantConnection`
- Argument before: String added to field `PhysicalHost.physicalChildConnection`
- Argument last: Int added to field `PhysicalHost.physicalChildConnection`
- Argument before: String added to field `PostgreSQLDbCluster.descendantConnection`
- Argument last: Int added to field `PostgreSQLDbCluster.descendantConnection`
- Argument before: String added to field `PostgreSQLDbCluster.liveMounts`
- Argument last: Int added to field `PostgreSQLDbCluster.liveMounts`
- Argument before: String added to field `PostgreSQLDbCluster.physicalChildConnection`
- Argument last: Int added to field `PostgreSQLDbCluster.physicalChildConnection`
- Argument before: String added to field `PureStorageProtectionGroupV1.cdmSnapshots`
- Argument last: Int added to field `PureStorageProtectionGroupV1.cdmSnapshots`
- Argument includeTags: Boolean added to field `Query.allS3BucketsDetailsFromAws`
- Argument vcfInstanceFid: UUID added to field `Query.vSphereVCenterConnection`
- Argument skipBlueprintGrouping: Boolean added to field `Query.workloadAnomalies`
- Argument before: String added to field `SapHanaSystem.descendantConnection`
- Argument last: Int added to field `SapHanaSystem.descendantConnection`
- Argument before: String added to field `SapHanaSystem.physicalChildConnection`
- Argument last: Int added to field `SapHanaSystem.physicalChildConnection`
- Argument before: String added to field `Vcd.descendantConnection`
- Argument last: Int added to field `Vcd.descendantConnection`
- Argument before: String added to field `Vcd.logicalChildConnection`
- Argument last: Int added to field `Vcd.logicalChildConnection`
- Argument before: String added to field `Vcd.recoveryLogicalChildConnection`
- Argument last: Int added to field `Vcd.recoveryLogicalChildConnection`
- Argument before: String added to field `VcdCatalog.descendantConnection`
- Argument last: Int added to field `VcdCatalog.descendantConnection`
- Argument before: String added to field `VcdCatalog.logicalChildConnection`
- Argument last: Int added to field `VcdCatalog.logicalChildConnection`
- Argument before: String added to field `VcdCatalog.recoveryLogicalChildConnection`
- Argument last: Int added to field `VcdCatalog.recoveryLogicalChildConnection`
- Argument before: String added to field `VcdOrg.descendantConnection`
- Argument last: Int added to field `VcdOrg.descendantConnection`
- Argument before: String added to field `VcdOrg.logicalChildConnection`
- Argument last: Int added to field `VcdOrg.logicalChildConnection`
- Argument before: String added to field `VcdOrg.recoveryLogicalChildConnection`
- Argument last: Int added to field `VcdOrg.recoveryLogicalChildConnection`
- Argument before: String added to field `VcdOrgVdc.descendantConnection`
- Argument last: Int added to field `VcdOrgVdc.descendantConnection`
- Argument before: String added to field `VcdOrgVdc.logicalChildConnection`
- Argument last: Int added to field `VcdOrgVdc.logicalChildConnection`
- Argument before: String added to field `VcdOrgVdc.recoveryLogicalChildConnection`
- Argument last: Int added to field `VcdOrgVdc.recoveryLogicalChildConnection`
- Argument before: String added to field `VcdVapp.logicalChildConnection`
- Argument last: Int added to field `VcdVapp.logicalChildConnection`
- Argument before: String added to field `VcdVapp.recoveryLogicalChildConnection`
- Argument last: Int added to field `VcdVapp.recoveryLogicalChildConnection`
- VsphereNamespace object implements VsphereVcenterSupervisorChildType interface
- VsphereSupervisor object implements VsphereVcenterSupervisorChildType interface
- VsphereVm object implements VsphereSupervisorDescendantType interface
- Argument before: String added to field `WindowsCluster.descendantConnection`
- Argument last: Int added to field `WindowsCluster.descendantConnection`
- Argument before: String added to field `WindowsCluster.logicalChildConnection`
- Argument last: Int added to field `WindowsCluster.logicalChildConnection`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "8 enum values added to enum `ActivityObjectTypeEnum`"

    - `GCP_GCS_BUCKET`
    - `SANGFOR_AVAILABILITY_ZONE`
    - `SANGFOR_CLUSTER`
    - `SANGFOR_DATASTORE`
    - `SANGFOR_HOST`
    - `SANGFOR_NETWORK`
    - `SANGFOR_SCP`
    - `SANGFOR_VIRTUAL_MACHINE`

- `REAL_TIME_PROTECTION` enum value added to enum `ActivityTypeEnum`
??? note "10 enum values added to enum `AuditObjectType`"

    - `CLOUD_NATIVE_APPLICATION`
    - `GCP_GCS_BUCKET`
    - `SANGFOR_AVAILABILITY_ZONE`
    - `SANGFOR_CLUSTER`
    - `SANGFOR_DATASTORE`
    - `SANGFOR_HOST`
    - `SANGFOR_NETWORK`
    - `SANGFOR_SCP`
    - `SANGFOR_VIRTUAL_MACHINE`
    - `WEBHOOK`

??? note "5 enum values added to enum `AuthorizedOperation`"

    - `DELETE_CDM_KERBEROS_REALM`
    - `EDIT_ALERT_POLICY`
    - `MANAGE_CDM_KERBEROS_REALM`
    - `VIEW_ALERT_POLICY`
    - `VIEW_CDM_KERBEROS_REALM`

??? note "3 enum values added to enum `AzureCloudAccountRegion`"

    - `NEWZEALANDNORTH`
    - `TAIWANNORTH`
    - `UNRECOGNIZED`

- `NEW_ZEALAND_NORTH` enum value added to enum `AzureNativeRegion`
- `TAIWAN_NORTH` enum value added to enum `AzureNativeRegion`
- `CLOUD_REHYDRATION_SPEED_FOR_CDM_ARCHIVAL_SNAPSHOT_DOWNLOAD` enum value added to enum `CdmFeatureFlagType`
- `GCP_GCS_PROTECTION` enum value added to enum `CloudAccountFeature`
- `GCP_SPANNER_PROTECTION` enum value added to enum `CloudAccountFeature`
- `GCP_GCS_BUCKET` enum value added to enum `CloudNativeLabelObjectType`
??? note "8 enum values added to enum `EventObjectType`"

    - `GCP_GCS_BUCKET`
    - `SANGFOR_AVAILABILITY_ZONE`
    - `SANGFOR_CLUSTER`
    - `SANGFOR_DATASTORE`
    - `SANGFOR_HOST`
    - `SANGFOR_NETWORK`
    - `SANGFOR_SCP`
    - `SANGFOR_VIRTUAL_MACHINE`

- `INTUNE_AUDIT_LOG` enum value added to enum `EventProvider`
- `REAL_TIME_PROTECTION` enum value added to enum `EventType`
- `SECURITY_GPO_WSUS_INSECURE_URL` enum value added to enum `FilterType`
- `GCS` enum value added to enum `GcpNativeProtectionFeature`
- `GPO_SETTING_NAME_WSUS_INTRANET_UPDATE_URL` enum value added to enum `GpoSettingName`
??? note "3 enum values added to enum `HierarchyFilterField`"

    - `INFRASTRUCTURE_MONITORING_STATUS`
    - `ORACLE_HOST_PHYSICAL_HOST_ID`
    - `VMWARE_VM_IS_VM_SERVICE_VM`

??? note "8 enum values added to enum `HierarchyObjectTypeEnum`"

    - `GCP_GCS_BUCKET`
    - `SANGFOR_AVAILABILITY_ZONE`
    - `SANGFOR_CLUSTER`
    - `SANGFOR_DATASTORE`
    - `SANGFOR_HOST`
    - `SANGFOR_NETWORK`
    - `SANGFOR_SCP`
    - `SANGFOR_VIRTUAL_MACHINE`

- `VMWARE_VM_HOST_NAME` enum value added to enum `HierarchySortByField`
- `GCP_GCS` enum value added to enum `InventoryCard`
- `SANGFOR_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `TARGET_SCOPE_INTUNE` enum value added to enum `LambdaTargetScope`
??? note "10 enum values added to enum `ManagedObjectType`"

    - `GCP_GCS_BUCKET`
    - `SANGFOR_AVAILABILITY_ZONE`
    - `SANGFOR_CLUSTER`
    - `SANGFOR_DATASTORE`
    - `SANGFOR_HOST`
    - `SANGFOR_NETWORK`
    - `SANGFOR_SCP`
    - `SANGFOR_VIRTUAL_MACHINE`
    - `VSPHERE_NAMESPACE`
    - `VSPHERE_SUPERVISOR`

- `GCP_GCS_BUCKET` enum value added to enum `ObjectTypeEnum`
- `SANGFOR_VIRTUAL_MACHINE` enum value added to enum `ObjectTypeEnum`
??? note "5 enum values added to enum `Operation`"

    - `DELETE_CDM_KERBEROS_REALM`
    - `EDIT_ALERT_POLICY`
    - `MANAGE_CDM_KERBEROS_REALM`
    - `VIEW_ALERT_POLICY`
    - `VIEW_CDM_KERBEROS_REALM`

- `PAST_90_DAYS` enum value added to enum `PastDurationEnum`
??? note "5 enum values added to enum `ProductName`"

    - `RADAR_CLU_INVESTIGATION`
    - `RADAR_INVESTIGATION`
    - `RADAR_NAS_INVESTIGATION`
    - `RADAR_O365_INVESTIGATION`
    - `RADAR_UCL_INVESTIGATION`

- `CROWDSTRIKE_NG_SIEM` enum value added to enum `ProviderTypeV2`
- `GCP_GCS_BUCKET_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `SANGFOR_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `TPR` enum value added to enum `UserAuditTypeEnum`
??? note "657 types added"

    - `AcknowledgeActiveDirectoryForestRestoreFailedHealthChecksInput`
    - `AcknowledgeActiveDirectoryForestRestoreFailedHealthChecksReply`
    - `AcknowledgeAdForestRestoreHealthCheckStepInput`
    - `AcknowledgeAdPromoteHostHealthCheckStepInput`
    - `ActiveDirectoryAsyncRequestStatusInput`
    - `ActiveDirectoryCleanRecoveryConfig`
    - `ActiveDirectoryCleanRecoverySnapshots`
    - `ActiveDirectoryDomainCleanRecoverySnapshots`
    - `ActiveDirectoryForestCleanRecoverySnapshots`
    - `ActiveDirectoryForestConnection`
    - `ActiveDirectoryForestEdge`
    - `ActiveDirectoryForestRecoveryJobConfigInput`
    - `ActiveDirectoryForestRestoreConfigInput`
    - `ActiveDirectoryForestRestoreStatus`
    - `ActiveDirectoryForestRestoreStepProgress`
    - `ActiveDirectoryObjectAttributeDiffValue`
    - `ActiveDirectoryObjectAttributesDiffResponse`
    - `ActiveDirectoryObjectAttributesDiffResponseListResponse`
    - `ActiveDirectorySnapshotBrowse`
    - `ActiveDirectorySnapshotBrowseConnection`
    - `ActiveDirectorySnapshotBrowseEdge`
    - `ActivityObjectType`
    - `ActivitySeriesFilterInput`
    - `ActivitySeriesGroupBy`
    - `ActivitySeriesGroupByConnection`
    - `ActivitySeriesGroupByEdge`
    - `ActivitySeriesGroupByEnum`
    - `ActivitySeriesGroupByInfo`
    - `ActivitySeriesSortByEnum`
    - `ActivityStatus`
    - `ActivityType`
    - `AdClusterInfo`
    - `AdDomainInfo`
    - `AdForestRecoveryTargetType`
    - `AdForestRestorePromoteHostChildJobStatus`
    - `AdForestRestorePromoteHostJobStatus`
    - `AdHostInfo`
    - `AddAgentCloudPolicyPacksInput`
    - `AddAgentCloudPolicyPacksReply`
    - `AddAwsKmsInput`
    - `AddAwsKmsReply`
    - `AddAwsKmsWithCloudAccountInput`
    - `AddAwsKmsWithCloudAccountReply`
    - `AddAzureDevOpsCloudAccountWithoutOauthInput`
    - `AddAzureKeyVaultKmsInput`
    - `AddAzureKeyVaultKmsReply`
    - `AddEmailDomainAllowlistEntriesInput`
    - `AddSecureAuthAzureKeyVaultInput`
    - `AddSecureAuthAzureKeyVaultReply`
    - `AgentCloudAgent`
    - `AgentCloudAgentConnection`
    - `AgentCloudAgentEdge`
    - `AgentCloudAgentFilter`
    - `AgentCloudAgentScopeEditInput`
    - `AgentCloudAgentScopeTarget`
    - `AgentCloudAgentScopeTargetInput`
    - `AgentCloudApplicationRef`
    - `AgentCloudAuthorizationStatus`
    - `AgentCloudCategoryListInput`
    - `AgentCloudDocumentContentType`
    - `AgentCloudDocumentInput`
    - `AgentCloudEnforcementTypeAvailability`
    - `AgentCloudEnforcementTypeAvailabilityStatus`
    - `AgentCloudExampleClassification`
    - `AgentCloudFrameworkControl`
    - `AgentCloudMcpServerRef`
    - `AgentCloudNaturalLanguageExample`
    - `AgentCloudNaturalLanguageExampleInput`
    - `AgentCloudNaturalLanguageRule`
    - `AgentCloudNaturalLanguageRuleInput`
    - `AgentCloudPolicy`
    - `AgentCloudPolicyCategory`
    - `AgentCloudPolicyConnection`
    - `AgentCloudPolicyCreateInput`
    - `AgentCloudPolicyDraft`
    - `AgentCloudPolicyEdge`
    - `AgentCloudPolicyEnforcementType`
    - `AgentCloudPolicyErrorType`
    - `AgentCloudPolicyFilter`
    - `AgentCloudPolicyFramework`
    - `AgentCloudPolicyPack`
    - `AgentCloudPolicyPackCategory`
    - `AgentCloudPolicyPackConnection`
    - `AgentCloudPolicyPackEdge`
    - `AgentCloudPolicyPackFilter`
    - `AgentCloudPolicyPackRef`
    - `AgentCloudPolicyPackSubscription`
    - `AgentCloudPolicyResult`
    - `AgentCloudPolicyScope`
    - `AgentCloudPolicyScopeEditInput`
    - `AgentCloudPolicyScopeInput`
    - `AgentCloudPolicySeverity`
    - `AgentCloudPolicySource`
    - `AgentCloudPolicyStatus`
    - `AgentCloudPolicySurface`
    - `AgentCloudPolicyUpdateInput`
    - `AgentCloudScopeMode`
    - `AgentCloudSurfaceListInput`
    - `AgentCloudTool`
    - `AgentCloudToolConnection`
    - `AgentCloudToolEdge`
    - `AgentCloudToolFilter`
    - `AgentCloudToolScopeEditInput`
    - `AgentCloudToolScopeTarget`
    - `AgentCloudToolScopeTargetInput`
    - `ArchivalBandwidthStatsInput`
    - `ArchivalBandwidthStatsReply`
    - `ArchivalBandwidthStatsRequestType`
    - `ArchivalGroupRekeyStatus`
    - `ArchivalLag`
    - `ArchivalLocationAwsKmsAssignmentInfo`
    - `ArchivalLocationAzureKeyVaultAssignmentInfo`
    - `ArchivalLocationEncryptionCipher`
    - `ArchivalLocationEncryptionDetails`
    - `ArchivalLocationEncryptionDetailsConnection`
    - `ArchivalLocationEncryptionDetailsEdge`
    - `ArchivalLocationEncryptionHealth`
    - `ArchivalLocationEncryptionHealthStatus`
    - `ArchivalLocationEncryptionJobInfo`
    - `ArchivalLocationEncryptionJobStatus`
    - `ArchivalLocationEncryptionJobsSummary`
    - `ArchivalLocationEncryptionKeyType`
    - `ArchivalLocationEncryptionStatusFilter`
    - `ArchivalLocationKeyAssignmentInfo`
    - `ArchivalLocationKeyVaultAssignmentInfo`
    - `AreClusterAlertsPausedInput`
    - `AssignObjectsToTagInput`
    - `AssignObjectsToTagsInput`
    - `AwsCloudAccountFeaturesWithExoConfigs`
    - `AwsCloudAccountListKMSKeysResponse`
    - `AwsCustomerOrgReply`
    - `AwsCustomerOrgsReply`
    - `AwsExocomputeKmsMappingStatus`
    - `AwsExocomputeKmsMappingStatusReply`
    - `AwsKmsDetails`
    - `AwsKmsInfo`
    - `AwsKmsKeyDetails`
    - `AwsKmsWithCloudAccountDetails`
    - `AwsNativeCidrMappingWithSubnets`
    - `AwsNativeEc2DedicatedHost`
    - `AwsNativeEc2DedicatedHostState`
    - `AwsNativeLambdaFunctionInfo`
    - `AwsNativeOutpost`
    - `AwsNativeSubnetCidrMapping`
    - `AwsNativeSubnetInfo`
    - `AwsNativeSubnetMapping`
    - `AwsNativeVpcInfo`
    - `AwsNativeVpcValidationStatus`
    - `AwsOrgChildrenSortFields`
    - `AwsOrgEnabledFeaturesReply`
    - `AwsOrgType`
    - `AwsSecretRegionEnabledState`
    - `AwsTriggerCftStatusPollingInput`
    - `AzureDevOpsCheckIfAuthenticationMechanismValidForOrgReply`
    - `AzureDevOpsProjectNameValidationErrorReason`
    - `AzureKeyVaultInfo`
    - `AzureKeyVaultInfoInput`
    - `AzureKeyVaultKeyDetails`
    - `AzureKeyVaultKeyState`
    - `AzureMissingPermissions`
    - `AzureSetRubrikCustomerAppForAzureDevopsInput`
    - `BigQueryRecoveryMode`
    - `BucketOwnershipControls`
    - `BulkAddKmipServerInput`
    - `BulkAddKmipServerReply`
    - `BulkRotateClusterEncryptionKeyInput`
    - `BulkRotateClusterEncryptionKeyReply`
    - `CannotMigrateReasonEnum`
    - `CdmKeyRotationState`
    - `CdmLocationBasicInfo`
    - `CdmLocationBasicInfoConnection`
    - `CdmLocationBasicInfoEdge`
    - `CdmMigrationStatus`
    - `CdmRbacConfigSummaryStats`
    - `CdmRole`
    - `CdmRoleConnection`
    - `CdmRoleEdge`
    - `CdmSSOGroup`
    - `CdmSSOGroupConnection`
    - `CdmSSOGroupEdge`
    - `CdmUser`
    - `CdmUserConnection`
    - `CdmUserEdge`
    - `CertificateAuthoritySettingsReply`
    - `ChartConfig`
    - `ChartDataResult`
    - `ChartPrimaryGroupBy`
    - `ChartSecondaryGroupBy`
    - `ChartViewType`
    - `ChartViewWithName`
    - `CloudAccountAzureKeyVaultDetails`
    - `CloudAccountGcpKmsDetails`
    - `CloudNativeAccount`
    - `CloudSpecificMissingPermissionUnion`
    - `CnpArchivalGroupEncryptionDetails`
    - `CnpArchivalGroupEncryptionDetailsConnection`
    - `CnpArchivalGroupEncryptionDetailsEdge`
    - `CnpArchivalLocationEncryptionDetails`
    - `CnpArchivalLocationEncryptionJobInfo`
    - `CnpArchivalLocationEncryptionJobStatus`
    - `CnpArchivalLocationEncryptionJobsSummary`
    - `ComplianceFrequency`
    - `ConfigGroupByInput`
    - `ConfigureLogExportInput`
    - `CreateAgentCloudPoliciesInput`
    - `CreateAgentCloudPoliciesReply`
    - `CreateCloudNativeGcpStorageSettingInput`
    - `CreateCloudNativeGcpStorageSettingReply`
    - `CreateCloudNativeRcvAwsStorageSettingInput`
    - `CreateCloudNativeRcvAwsStorageSettingReply`
    - `CreateCloudNativeRcvGcpStorageSettingInput`
    - `CreateCloudNativeRcvGcpStorageSettingReply`
    - `CreateOrGetKmsAzureAppIdReply`
    - `CreatePasskeyInput`
    - `CreatePasskeyReply`
    - `CreatePolarisReportInput`
    - `CreatePolarisReportReply`
    - `CreateRcvAwsLocationsFromTemplateInput`
    - `CreateRcvAwsReaderTargetInput`
    - `CreateRcvGcpReaderTargetInput`
    - `CreateRscTagInput`
    - `CreateRscTagReply`
    - `CreateS3BucketInput`
    - `CreateS3BucketReply`
    - `CsrKeyConfig`
    - `CustomReportConfigInput`
    - `CustomerRcvZonesDetails`
    - `DailyComplianceStats`
    - `DataLocationInfo`
    - `DataLocationType`
    - `DataLocationsPerKmipServer`
    - `DataLocationsPerKmipServerConnection`
    - `DataLocationsPerKmipServerEdge`
    - `DataLocationsPerKmsKeyVault`
    - `DataLocationsPerKmsKeyVaultConnection`
    - `DataLocationsPerKmsKeyVaultEdge`
    - `DataSizeFormatType`
    - `DeactivateOthersPatInput`
    - `DeactivateOwnPatInput`
    - `DeleteAgentCloudPoliciesInput`
    - `DeleteAgentCloudPoliciesReply`
    - `DeleteAwsDataCenterKeyBasedCloudAccountInput`
    - `DeleteAzureDataCenterAccountInput`
    - `DeleteAzureDevOpsCloudAccountWithoutOauthInput`
    - `DeleteKmipServerInput`
    - `DeleteKmipServerReply`
    - `DeleteKmsInstanceInput`
    - `DeletePasskeyInput`
    - `DeletePasskeyReply`
    - `DeleteRscTagInput`
    - `DeleteSsoGroupsFromAccountInput`
    - `DeleteUserDeviceInput`
    - `DevOpsObject`
    - `DevOpsObjectQuerySelectionMode`
    - `DevOpsObjectSelection`
    - `DevOpsObjectWithClosestSnapshot`
    - `DevOpsObjectWithClosestSnapshotConnection`
    - `DevOpsObjectWithClosestSnapshotEdge`
    - `DevOpsQueryFilter`
    - `DevOpsSnapshot`
    - `DevOpsSnapshotConnection`
    - `DevOpsSnapshotEdge`
    - `DevOpsTimeRangeFilter`
    - `DeviceType`
    - `DiffPath`
    - `DirectAzureKeyVaultDetails`
    - `DnsDelegationConfigInput`
    - `DoesEmailDomainAllowlistEntryExistReply`
    - `DoesEmailDomainAllowlistEntryExistReq`
    - `DomainControllerForestRestoreJobStatus`
    - `DomainControllerOperationMasterRoles`
    - `DomainPromotionInput`
    - `DownloadReportFileInput`
    - `EditPasskeyInput`
    - `EditPasskeyReply`
    - `EditUserDeviceInput`
    - `EffectiveGpoReport`
    - `EmailDomainAllowlistEntriesFilter`
    - `EmailDomainAllowlistEntriesSortByField`
    - `EmailDomainAllowlistEntriesSortByParam`
    - `EmailDomainAllowlistEntry`
    - `EmailDomainAllowlistEntryConnection`
    - `EmailDomainAllowlistEntryEdge`
    - `EmailDomainAllowlistEntryType`
    - `ExistingOrgRule`
    - `FailureAcknowledgedStep`
    - `FeatureMissingPermissions`
    - `FeaturePermissionGroupDescriptions`
    - `FeaturePermissionGroupVersionRangeInput`
    - `FederatedLoginStatusInput`
    - `FileTypeEnum`
    - `FilterTypeEnum`
    - `ForceDeleteCloudAccountEligibilityInput`
    - `ForceDeleteCloudAccountEligibilityReply`
    - `ForceDeleteCloudAccountInput`
    - `ForceDeleteEligibilityReason`
    - `ForceDeleteEligibilityReasonList`
    - `ForestRecoveryDcStatus`
    - `ForestRecoveryJobPhase`
    - `ForestRecoveryStep`
    - `ForestRecoveryStepStatus`
    - `ForestRestoreJobPhase`
    - `ForestRestoreJobStatus`
    - `FormatInput`
    - `GcpBigQueryDatasetConnection`
    - `GcpBigQueryDatasetEdge`
    - `GcpBigQueryDatasetFilters`
    - `GcpBigQueryDatasetNameOrIdSubstringFilter`
    - `GcpBigQueryDatasetPointInTimeRecoveryWindow`
    - `GcpBigQueryDatasetSortFields`
    - `GcpCmkInput`
    - `GcpGcsBucket`
    - `GcpKmsCryptoKeyInput`
    - `GcpKmsInfo`
    - `GcpKmsKeyDetails`
    - `GcpKmsKeyIdentifierInput`
    - `GcpListAllProjectsForOauthReply`
    - `GcpListAllProjectsForOauthReq`
    - `GcpLocationType`
    - `GcpMissingPermissions`
    - `GcpNativeBucket`
    - `GcpNativeExportBigQueryDatasetInput`
    - `GcpNativeExportCloudSqlInstanceInput`
    - `GcpNativeRestoreBigQueryDatasetInput`
    - `GcpNativeRestoreCloudSqlInstanceInput`
    - `GcpNetwork`
    - `GcpPcrServiceAccountValidationFailure`
    - `GcpPermissionDetails`
    - `GcpPrivateContainerRegistryDetail`
    - `GcpProjectMissingPermissions`
    - `GcpRecoveryEncryptionKeyConfig`
    - `GcpRecoveryEncryptionKeyType`
    - `GcpSpannerDatabase`
    - `GcpSpannerDatabaseDialect`
    - `GcpSpannerEdition`
    - `GcpSpannerInstance`
    - `GcpSpannerLocation`
    - `GcpSubnetwork`
    - `GenerateAzureDevOpsOnboardingScriptReply`
    - `GenerateAzureDevOpsOnboardingScriptReq`
    - `GenerateCidrMappingsReply`
    - `GetAdForestRestoreChildJobStatusesReply`
    - `GetAwsOrgFeaturesInput`
    - `GetAwsSecretRegionEnabledStateInput`
    - `GetAwsSecretRegionEnabledStateReply`
    - `GetBrandLogoReply`
    - `GetEc2InstanceTypesByAzReply`
    - `GetEc2InstanceTypesByAzReq`
    - `GetEffectiveSessionTimeoutsReply`
    - `GetEventSeriesPermissionInfoReply`
    - `GetGcpExocomputePrivateContainerRegistryReply`
    - `GetKeyVersionsOfAzureKeyInput`
    - `GetLocationArchivalLagReq`
    - `GetMissingPermissionsInput`
    - `GetMissingPermissionsParams`
    - `GetMissingPermissionsReply`
    - `GetPersonalAccessTokenReply`
    - `GetRCVRegionsFilter`
    - `GetRCVRegionsFilterField`
    - `GetRCVRegionsReply`
    - `GetReplicatedObjectsRequest`
    - `GetRscTagByIdReply`
    - `GetRscTagByIdReq`
    - `GetSPExplicitReply`
    - `GlobalObjectLocation`
    - `GlobalObjectLocationConnection`
    - `GlobalObjectLocationEdge`
    - `GlobalObjectLocationsFilterField`
    - `GlobalObjectLocationsFilterInput`
    - `GpoAlertDetailsReply`
    - `GpoAlertDetailsReq`
    - `GpoChangeLabel`
    - `GpoDataAvailability`
    - `GpoLabelPaths`
    - `GpoLinkType`
    - `GpoLinkedOus`
    - `GpoSettingsChangeDataReq`
    - `GpoSettingsChangeDataRes`
    - `HierarchySortOrder`
    - `InstanceTypesPerAz`
    - `IrPrerequisiteCheckStatus`
    - `IsAuthorizedOnDescendantsRequest`
    - `IsEmailAllowedByDomainAllowlistReply`
    - `JobRetryStatus`
    - `KMSKey`
    - `KeyStrengthConfig`
    - `KeyTypeConfig`
    - `KeyVaultInfo`
    - `KeyVaultKeyDetails`
    - `KeyVaultKeyIdentifierWithKmsName`
    - `KeyVersionInAzureKeyVault`
    - `KmipProtectedEntityType`
    - `KmipServerInfo`
    - `KmipServerKeyAssignmentInfoSortBy`
    - `KmsConnectionValidationInput`
    - `KmsInstance`
    - `KmsInstanceConnection`
    - `KmsInstanceEdge`
    - `KmsInstancesSortBy`
    - `KmsMappingProvisioningStatus`
    - `KmsNameVerification`
    - `KmsSharingMode`
    - `KmsType`
    - `ListAwsKmsRegionsReply`
    - `ListAwsOrgChildrenInput`
    - `LogicalOperatorType`
    - `LookbackPeriod`
    - `M365ConfigsWorkload`
    - `ManualValidation`
    - `MissingPermissions`
    - `MongoConfigDbSummary`
    - `MongoDatabaseAppMetadata`
    - `MongoShardZones`
    - `MongoSourceShardToTargetShardEntry`
    - `MongoSourceShardToTargetShardMapInput`
    - `MongoTargetShardToSourceShardEntry`
    - `MongoTargetShardToSourceShardMapInput`
    - `NasAutomigrationTaskList`
    - `NasMigrationFilesetDetail`
    - `NasMigrationHostDetail`
    - `NasMigrationHostDetailConnection`
    - `NasMigrationHostDetailEdge`
    - `NasMigrationShareDetail`
    - `NgAlphaReportConfigInput`
    - `NgReportConfigInput`
    - `NodeKeyRotation`
    - `NodeKeyRotationConnection`
    - `NodeKeyRotationEdge`
    - `NodeKeyRotationSortBy`
    - `ObjectWithSnapType`
    - `OktaAuthenticator`
    - `OktaAuthenticatorConnection`
    - `OktaAuthenticatorEdge`
    - `OktaAuthenticatorFilter`
    - `OktaAuthenticatorFilterType`
    - `OktaAuthenticatorIdFilter`
    - `OktaAuthenticatorIdFilterType`
    - `OktaAuthenticatorMethodType`
    - `OktaAuthenticatorSortByField`
    - `OktaAuthenticatorStatus`
    - `OktaAuthenticatorType`
    - `OktaIdentityProvider`
    - `OktaIdentityProviderAuthenticatorIdFilter`
    - `OktaIdentityProviderConnection`
    - `OktaIdentityProviderEdge`
    - `OktaIdentityProviderFilter`
    - `OktaIdentityProviderFilterType`
    - `OktaIdentityProviderPolicyRuleIdFilter`
    - `OktaIdentityProviderSortByField`
    - `OktaIdpProvisioningAction`
    - `OktaIdpRoutingRule`
    - `OktaIdpRoutingRuleConnection`
    - `OktaIdpRoutingRuleEdge`
    - `OktaIdpRoutingRuleFilter`
    - `OktaIdpRoutingRuleFilterType`
    - `OktaIdpRoutingRuleIdentityProviderIdFilter`
    - `OktaIdpRoutingRuleSortByField`
    - `OktaIdpRoutingRuleStatus`
    - `OktaIdpStatus`
    - `OktaIdpType`
    - `OktaProfileMappingStatus`
    - `OktaSearchFilter`
    - `OrgEntity`
    - `OrgEntityConnection`
    - `OrgEntityEdge`
    - `OrgRuleOverlap`
    - `PatConfigurationsReply`
    - `Path`
    - `PauseClusterAlertsInput`
    - `PcrConfig`
    - `PerOrgSessionTimeoutConfig`
    - `PermissionInfoMetadata`
    - `PermissionInfoRequirement`
    - `PermissionVersionDescription`
    - `PermissionVersionDescriptions`
    - `PermissionVersionDescriptionsInput`
    - `PermissionsGroupMissingPermissions`
    - `PersonalAccessToken`
    - `PersonalAccessTokenConnection`
    - `PersonalAccessTokenEdge`
    - `PersonalAccessTokenFilter`
    - `PersonalAccessTokenSortByField`
    - `PersonalAccessTokenSortByParam`
    - `PolarisReportColumn`
    - `PolarisReportConfig`
    - `PolarisReportFilter`
    - `PolarisReportFilterConfigs`
    - `PolarisReportSchema`
    - `PolarisReportSchemaConfig`
    - `PolarisReportTableIntrospection`
    - `PolarisReportsFilterInput`
    - `PolarisReportsFilterType`
    - `PolicyInsightDetails`
    - `PowerPlatformAppConnection`
    - `PowerPlatformAppEdge`
    - `PowerPlatformFlowConnection`
    - `PowerPlatformFlowEdge`
    - `PreSeedState`
    - `PreSeedStatus`
    - `Predicate`
    - `PredicateType`
    - `PreprocessArchivalEnablementInput`
    - `PromoteHostConfigInput`
    - `PromoteHostForestRestoreJobStatus`
    - `PromoteHostJobConfigInput`
    - `PromoteHostPostForestRestoreInput`
    - `PromoteHostPostForestRestoreReply`
    - `ProvisioningMethod`
    - `ProxmoxSnapshotNetworkAdapter`
    - `ProxmoxSnapshotNetworkAdapters`
    - `QueryArchivalLocationsEncryptionDetailsSortByField`
    - `QueryRCVReadersOwnerEncryptionKeyInput`
    - `QueryRCVReadersOwnerEncryptionKeyReply`
    - `RCVRegionList`
    - `RbacSpecialCase`
    - `RcvAwsPrivateConnectivityEndpointsInput`
    - `RcvLocationBasicInfo`
    - `RcvLocationBasicInfoConnection`
    - `RcvLocationBasicInfoEdge`
    - `RcvLocationDetail`
    - `RcvOwnerArchivalLocationEncryptionKey`
    - `RcvZoneDetails`
    - `RecoveredDcInfoInput`
    - `RefreshHarmfulLifecyclePoliciesReply`
    - `RefreshHarmfulLifecyclePoliciesStatus`
    - `RegionPair`
    - `RekeyArchivalLocationMasterKeyWithAwsKmsKeyInput`
    - `RekeyArchivalLocationMasterKeyWithAzureKeyVaultKeyInput`
    - `RekeyArchivalLocationReply`
    - `RemoveAgentCloudPolicyPacksInput`
    - `RemoveAgentCloudPolicyPacksReply`
    - `RemoveEmailDomainAllowlistEntriesInput`
    - `ReportChartConfigInput`
    - `ReportChartConfigV2`
    - `ReportFilter`
    - `ReportFilterDetail`
    - `ReportFormat`
    - `ReportGridPosition`
    - `ReportGridPositionInput`
    - `ReportSchema`
    - `ReportVersionType`
    - `ResetPasskeysInput`
    - `ResetPasskeysReply`
    - `RestoreActiveDirectoryForestInput`
    - `RscTag`
    - `RscTagConnection`
    - `RscTagEdge`
    - `RscTagFilterField`
    - `RscTagSortByFieldEnum`
    - `RscTagSortByParam`
    - `RscTagUniquenessInput`
    - `RscTagUniquenessReply`
    - `RunActiveDirectoryForestRestoreFailedHealthChecksInput`
    - `RunActiveDirectoryForestRestoreFailedHealthChecksReply`
    - `RunCertificateRotationPrechecksInput`
    - `RunCertificateRotationPrechecksReply`
    - `S3Tag`
    - `SangforHierarchyAvailabilityZone`
    - `SangforHierarchyCluster`
    - `SangforHierarchyDatastore`
    - `SangforHierarchyHost`
    - `SangforHierarchyNetwork`
    - `ScheduleBulkCertRotationInput`
    - `Scope`
    - `SecondaryTableConfig`
    - `SecureAuthAzureKeyVaultDetails`
    - `SessionBasedAuth`
    - `SetBrandLogoInput`
    - `SetBrandLogoReply`
    - `SetObjectsTagsAssignmentInput`
    - `SetPasskeyConfigInput`
    - `SetPasskeyConfigReply`
    - `SetTempServiceProviderInput`
    - `SimpleOrg`
    - `SlaProtection`
    - `SlaProtectionStatus`
    - `SnapshotDownloadInput`
    - `SnapshotDownloadStatus`
    - `StartFetchCdmRbacConfigJobInput`
    - `StartMigrateCdmRbacConfigJobInput`
    - `SubscriptionMissingPermissions`
    - `SyncRotateClusterEncryptionKeyInput`
    - `SystemTagObjectType`
    - `TableViewRelation`
    - `TableViewWithName`
    - `TagFilter`
    - `TagRule`
    - `TaggedObject`
    - `TaggedObjectConnection`
    - `TaggedObjectEdge`
    - `TaggedObjectFilter`
    - `TaggedObjectFilterField`
    - `TaggedObjectSortByField`
    - `TaggedObjectSortByParam`
    - `TaskchainInfoReply`
    - `TriggerRcvGrsCustomFailoverInput`
    - `UnRecoveredDcInfoInput`
    - `UnassignObjectsFromTagInput`
    - `UnifiedActiveDirectoryDomain`
    - `UnifiedActiveDirectoryDomainConnection`
    - `UnifiedActiveDirectoryDomainEdge`
    - `UnifiedActiveDirectoryForest`
    - `UnifiedActiveDirectoryForestConnection`
    - `UnifiedActiveDirectoryForestEdge`
    - `UnpauseClusterAlertsInput`
    - `UpdateAgentCloudPoliciesInput`
    - `UpdateAgentCloudPoliciesReply`
    - `UpdateAwsKmsInput`
    - `UpdateAzureKeyVaultKmsInput`
    - `UpdateCertificateAuthoritySettingsInput`
    - `UpdateCloudNativeGcpStorageSettingInput`
    - `UpdateCloudNativeGcpStorageSettingReply`
    - `UpdateCloudNativeRcvAwsStorageSettingInput`
    - `UpdateCloudNativeRcvAwsStorageSettingReply`
    - `UpdateCloudNativeRcvGcpStorageSettingInput`
    - `UpdateCloudNativeRcvGcpStorageSettingReply`
    - `UpdateEmailDomainAllowlistEntryInput`
    - `UpdateKmipServerInput`
    - `UpdateKmipServerReply`
    - `UpdateManualKmsMappingAccountInput`
    - `UpdateManualKmsMappingInput`
    - `UpdateManualKmsMappingReply`
    - `UpdateManualKmsMappingResult`
    - `UpdatePatConfigurationsInput`
    - `UpdatePolarisReportInput`
    - `UpdateRcvAzureChildCnpLocationInput`
    - `UpdateReaderLocationMasterKeyWithAzureKeyVaultKeyInput`
    - `UpdateReaderLocationMasterKeyWithOwnerLocationKeyInput`
    - `UpdateRscTagInput`
    - `UpgradeAzureDevOpsCloudAccountWithoutOauthInput`
    - `UpgradeAzureDevOpsCloudAccountWithoutOauthReply`
    - `UserDevice`
    - `UserSettingInputType`
    - `ValidateAndCreateAwsOrganizationInput`
    - `ValidateAndCreateAwsOrganizationReply`
    - `ValidateAzureDevOpsProjectNameReply`
    - `ValidateCertificateInput`
    - `ValidateCertificateReply`
    - `ValidateGcpPcrServiceAccountInput`
    - `ValidateGcpPcrServiceAccountReply`
    - `ValidateKmsConnectionReply`
    - `ValidateKmsConnectionReq`
    - `ValidateVpcForRecoveryReply`
    - `VcfConnectionStatus`
    - `VcfFleet`
    - `VcfInstance`
    - `VsphereNamespaceChildType`
    - `VsphereNamespaceDescendantType`
    - `VsphereSupervisorChildType`
    - `VsphereVcenterSupervisorChildType`
    - `WorkloadFilter`
    - `WorkloadGroupByAggregationData`
    - `WorkloadGroupByEnum`
    - `WorkloadGroupByInfo`
    - `WorkloadGroupByPrimaryGroupByItem`
    - `WorkloadGroupByReply`
    - `WorkloadGroupBySecondaryGroupByItem`

- `evidenceId` field added to `ActivityClassificationSource`
- `fileName` field added to `ActivityClassificationSource`
- `forecastedBytes` field added to `ArchivalLocationForecast`
- `growthPct` field added to `ArchivalLocationForecast`
- `objectStats` field added to `AzureDevOpsProject`
- `mongoDatabaseAppMetadata` field added to `CdmSnapshot`
- `proxmoxSnapshotNetworkAdapters` field added to `CdmSnapshot`
- `cachedWorkloadName` field added to `ChildRecoverySpecMapV2`
- `slaProtection` field added to `Db2InstanceSummary`
- `slaProtection` field added to `ExchangeDagSummary`
- `slaProtection` field added to `FailoverClusterSummary`
- `gcsBucketCount` field added to `GcpNativeProject`
- `permissionsWithConditionsDetails` field added to `GcpPermissionGroup`
- `permissionsWithoutConditionsDetails` field added to `GcpPermissionGroup`
- `lastCheckedTime` field added to `HarmfulLifecyclePolicyConnection`
- `slaProtection` field added to `HypervVirtualMachineSummary`
- `slaProtection` field added to `K8sClusterSummary`
- `slaProtection` field added to `K8sProtectionSetSummary`
- `url` field added to `M365ConfigsOrg`
- `sourceShardToTargetShardMap` input field added to `MongoClusterRecoveryRequestConfigInput`
- `targetShardToSourceShardMap` input field added to `MongoClusterRecoveryRequestConfigInput`
- `slaProtection` field added to `MssqlDbSummary`
- `enableVmwareAcceleratedMssqlSnapshot` field added to `MssqlHostConfiguration`
??? note "96 fields added to `Mutation`"

    - `acknowledgeActiveDirectoryForestRestoreFailedHealthChecks`
    - `addAgentCloudPolicyPacks`
    - `addAwsKms`
    - `addAwsKmsWithCloudAccount`
    - `addAzureDevOpsCloudAccountWithoutOauth`
    - `addAzureKeyVaultKms`
    - `addCertificate`
    - `addEmailDomainAllowlistEntries`
    - `addSecureAuthAzureKeyVault`
    - `assignObjectsToTag`
    - `assignObjectsToTags`
    - `awsTriggerCftStatusPolling`
    - `azureSetRubrikCustomerAppForAzureDevops`
    - `batchRefreshDomains`
    - `bulkAddKmipServer`
    - `bulkRotateClusterEncryptionKey`
    - `cancelActiveDirectoryForestRestore`
    - `configureLogExport`
    - `createAgentCloudPolicies`
    - `createCloudNativeGcpStorageSetting`
    - `createCloudNativeRcvAwsStorageSetting`
    - `createCloudNativeRcvGcpStorageSetting`
    - `createOrGetKmsAzureAppId`
    - `createPasskey`
    - `createPolarisReport`
    - `createRcvAwsLocationsFromTemplate`
    - `createRcvAwsReaderTarget`
    - `createRcvGcpReaderTarget`
    - `createRscTag`
    - `createS3Bucket`
    - `deactivateOthersPat`
    - `deactivateOwnPat`
    - `deleteAgentCloudPolicies`
    - `deleteAwsDataCenterKeyBasedCloudAccount`
    - `deleteAzureDataCenterCloudAccount`
    - `deleteAzureDevOpsCloudAccountWithoutOauth`
    - `deleteBrandLogo`
    - `deleteKmipServer`
    - `deleteKmsInstance`
    - `deletePasskey`
    - `deleteRscTag`
    - `deleteSsoGroupsFromAccount`
    - `deleteUserDevice`
    - `disableEmailDomainAllowlist`
    - `downloadFile`
    - `editPasskey`
    - `editUserDevice`
    - `enableEmailDomainAllowlist`
    - `forceDeleteCloudAccount`
    - `gcpNativeExportBigQueryDataset`
    - `gcpNativeExportCloudSqlInstance`
    - `gcpNativeRestoreBigQueryDataset`
    - `gcpNativeRestoreCloudSqlInstance`
    - `pauseClusterAlerts`
    - `preprocessArchivalEnablement`
    - `promoteHostPostForestRestore`
    - `refreshHarmfulLifecyclePolicies`
    - `rekeyArchivalLocationMasterKeyWithAwsKmsKey`
    - `rekeyArchivalLocationMasterKeyWithAzureKeyVaultKey`
    - `removeAgentCloudPolicyPacks`
    - `removeEmailDomainAllowlistEntries`
    - `resetPasskeys`
    - `restoreActiveDirectoryForest`
    - `runActiveDirectoryForestRestoreFailedHealthChecks`
    - `scheduleBulkCertRotation`
    - `setAdForestTransitionAccountSetting`
    - `setBrandLogo`
    - `setFederatedLoginStatus`
    - `setObjectsTagsAssignment`
    - `setPasskeyConfig`
    - `setTempServiceProvider`
    - `setUserSetting`
    - `startFetchCdmRbacConfigJob`
    - `startMigrateCdmRbacConfigJob`
    - `syncRotateClusterEncryptionKey`
    - `triggerRcvGrsCustomFailover`
    - `unassignObjectsFromTag`
    - `unpauseClusterAlerts`
    - `updateAgentCloudPolicies`
    - `updateAwsKms`
    - `updateAzureKeyVaultKms`
    - `updateCertificateAuthoritySettings`
    - `updateCloudNativeGcpStorageSetting`
    - `updateCloudNativeRcvAwsStorageSetting`
    - `updateCloudNativeRcvGcpStorageSetting`
    - `updateEmailDomainAllowlistEntry`
    - `updateKmipServer`
    - `updateManualKmsMapping`
    - `updatePatConfigurations`
    - `updatePolarisReport`
    - `updateRcvAzureChildCnpLocation`
    - `updateReaderLocationMasterKeyWithAzureKeyVaultKey`
    - `updateReaderLocationMasterKeyWithOwnerLocationKey`
    - `updateRscTag`
    - `upgradeAzureDevOpsCloudAccountWithoutOauth`
    - `validateAndCreateAwsOrganization`

- `slaProtection` field added to `NutanixVmSummary`
- `slaProtection` field added to `OracleDbSummary`
- `zeroRpoEndTime` field added to `OracleRecoverableRange`
- `zeroRpoEndTime` field added to `OracleRecoverableRangeMinimal`
??? note "126 fields added to `Query`"

    - `AwsCloudAccountListKMSKeys`
    - `activeDirectoryAsyncRequestStatus`
    - `activeDirectoryForestCleanRecoverySnapshots`
    - `activeDirectoryForestRestoreStatus`
    - `activeDirectoryForests`
    - `activeDirectoryObjectDiff`
    - `activeDirectorySnapshotSearch`
    - `activitySeriesGroupByConnection`
    - `adForestRestoreChildJobStatuses`
    - `agentCloudAgents`
    - `agentCloudPolicies`
    - `agentCloudPolicy`
    - `agentCloudPolicyPacks`
    - `agentCloudTools`
    - `allAWSOrgsForCloudType`
    - `allAgentCloudPolicyCategories`
    - `allAgentCloudPolicyDrafts`
    - `allAwsCloudAccountsFeaturesWithExoConfigs`
    - `allAwsNativeLambdaFunctionsByRegionFromAws`
    - `allAwsNativeOutposts`
    - `allAwsNativeVpcInfoFromSnapshot`
    - `allCloudNativeAccountsForCloudType`
    - `allComplianceTimeSeries`
    - `allEc2DedicatedHostsByRegionFromAws`
    - `allGcpNativeBuckets`
    - `allGcpNativeCloudSqlInstanceTiers`
    - `allGcpNativeNetworksByCloudAccountId`
    - `allLocationArchivalLag`
    - `allOverlapsForOrgAdminPermissions`
    - `allRehydratedLocationsOnCdm`
    - `allRscReportConfigs`
    - `allUserDevices`
    - `archivalBandwidthStats`
    - `archivalLocationEncryptionDetails`
    - `areClusterAlertsPaused`
    - `awsExocomputeKmsMappingStatus`
    - `awsKmsRegions`
    - `awsNativeCidrMappings`
    - `awsNativeRegions`
    - `awsNativeValidateVpcForRecovery`
    - `awsOrgEnabledFeatures`
    - `azureDevOpsCheckIfAuthenticationMechanismValidForOrg`
    - `azureDevOpsDevCollabSnapshotsByRepository`
    - `brandLogo`
    - `cdmRbacMigrationStatuses`
    - `cdmRolesForMigration`
    - `cdmSSOGroupsForMigration`
    - `cdmUsersForMigration`
    - `certificateAuthoritySettings`
    - `clusterRcvLocations`
    - `cnpArchivalGroupsEncryptionDetails`
    - `csrKeyConfig`
    - `customerRcvZonesDetailsList`
    - `dataLocationsPerKmipServer`
    - `dataLocationsPerKmsKeyVault`
    - `devOpsObjectsWithClosestSnapshot`
    - `doesEmailDomainAllowlistEntryExist`
    - `ec2InstanceTypesFromAwsByAz`
    - `effectiveGpo`
    - `effectiveSessionTimeouts`
    - `emailDomainAllowlistConfig`
    - `eventSeriesPermissionInfo`
    - `fetchedCdmRbacConfigSummaryStats`
    - `filesetTemplatesByFids`
    - `forceDeleteCloudAccountEligibility`
    - `gcpBigQueryDataset`
    - `gcpBigQueryDatasetPointInTimeRecoveryWindow`
    - `gcpBigQueryDatasets`
    - `gcpCloudAccountGrantedPermissionsGroups`
    - `gcpExocomputePrivateContainerRegistry`
    - `gcpListAllProjectsForOauth`
    - `generateAzureDevOpsOnboardingScript`
    - `generateNasMigrationReport`
    - `getAdForestTransitionAccountSetting`
    - `getAwsCustomerOrg`
    - `getAwsSecretRegionEnabledState`
    - `getCloudAccountsMissingPermissions`
    - `globalObjectLocations`
    - `gpoAlertDetails`
    - `gpoSettingsChangeData`
    - `hasAnyInventoryItems`
    - `isEmailAllowedByDomainAllowlist`
    - `keyIdsInAwsKms`
    - `keyNamesInAzureKeyVault`
    - `keyVersionsForKeyNameInAzureKeyVault`
    - `kmsInstances`
    - `listAwsOrgChildren`
    - `listNasAutomigrationTasks`
    - `mandatoryTotpGracePeriod`
    - `nodeKeyRotation`
    - `oktaAuthenticators`
    - `oktaIdentityProviders`
    - `oktaIdpRoutingRules`
    - `patConfigurations`
    - `permissionVersionDescriptions`
    - `personalAccessToken`
    - `personalAccessTokens`
    - `polarisReportConfig`
    - `polarisReportSchema`
    - `polarisReportTableIntrospection`
    - `powerPlatformApps`
    - `powerPlatformFlows`
    - `rcvCustomerSpecificString`
    - `rcvRegions`
    - `readerRcvOwnerEncryptionKey`
    - `replicatedObjects`
    - `reportChartData`
    - `reportSchema`
    - `reportTableData`
    - `rscTagById`
    - `rscTagUniqueness`
    - `rscTags`
    - `runCertificateRotationPrechecks`
    - `s3TablesIcebergTable`
    - `serviceProviderMetadataFields`
    - `taggedObjectsByTagId`
    - `unifiedActiveDirectoryDomain`
    - `unifiedActiveDirectoryDomainControllers`
    - `unifiedActiveDirectoryDomains`
    - `unifiedActiveDirectoryForests`
    - `validateAzureDevOpsProjectName`
    - `validateCertificate`
    - `validateGcpPcrServiceAccount`
    - `validateKmsConnection`
    - `verifyKmsName`
    - `workloadGroupByAtSpecifiedTime`

- `preSeedStatus` field added to `RecoveryPlanChild`
- `targetMappingId` input field added to `ReplicationSpecV2Input`
- `tags` field added to `S3BucketDetails`
- `slaProtection` field added to `SapHanaSystemSummary`
- `slaProtection` field added to `UpdateManagedVolumeReply`
- `slaProtection` field added to `VirtualMachineSummary`
- `isVmServiceVmSnapshot` field added to `VmwareAppMetadata`
- `slaProtection` field added to `VolumeGroupDetailInfo`
- `virtualDeviceNode` field added to `VsphereVirtualDisk`
- Description A source that contributed evidence to an activity\s classification. on type ActivityClassificationSource has changed to `One` piece of evidence behind an activity\s classification.
- Field `ArchivalSpec`.storageSetting is deprecated
- Description Input for deleting Exocompute configurations for an Azure Cloud Account. on type DeleteAzureCloudAccountExocomputeConfigurationsInput has changed to `AzureExocomputeConfigsDeleteReq` defines the request for deleting the exocompute configs specified by the exocompute_config_ids.
- Description GetArchivalReaderInfoReq is the request object for GetArchivalReaderInfo. on type GetArchivalReaderInfoReq has changed to `Input` for getting the reader location details of an archival location.
- Deprecation reason on field `Mutation.updateRcsAutomaticTargetMapping` has changed from `This` mutation is deprecated. Please use updateRcvLocationsFromTemplate. to `This` mutation is deprecated. Use updateRcvTarget to update each Rubrik Cloud Vault Azure archival location.
- Field `Query`.allCdpVmsInfos is deprecated
- Description Customer-provided VPC interface endpoint (PrivateLink) DNS names for routing a Rubrik Cloud Vault (RCV) AWS CDM location\s S3 and STS traffic privately. These are the regional interface-endpoint DNS hostnames. on type RcvAwsPrivateConnectivityEndpoints has changed to `Customer`-provided VPC interface endpoint (PrivateLink) DNS names for routing the S3 and STS traffic of a Rubrik Cloud Vault AWS location on a Rubrik cluster privately. These are the regional interface-endpoint DNS hostnames.'
- Description Paginated list of Recovery objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned. on type RecoveryConnection has changed to `Paginated` list of Recovery objects. Each page of the results includes at most 50 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.
- Description Details of S3 Bucket containing name, region and ARN. on type S3BucketDetails has changed to `Details` of S3 Bucket containing name, region, ARN and, when requested, tags.
- Description Input for starting jobs to disable a cloud account feature for a list of Azure Cloud Accounts. on type StartDisableAzureCloudAccountJobInput has changed to `Input` for starting jobs to disable a cloud account feature for a list of Azure Cloud Accounts.
- Enum value TableViewType.CLOUD_COST_EXPORT_TABLE was deprecated with reason Use CLOUD_COST_TABLE.
- Description Input for unmapping Azure cloud accounts from the mapped Exocompute subscription. on type UnmapAzureCloudAccountExocomputeSubscriptionInput has changed to `Input` for unmapping Azure cloud accounts from the mapped Exocompute subscription.
- Type mandatoryTotpGracePeriod was added

## November 02, 2026

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `LEGITIMATE_IP_FILE` enum value added to enum `ActivityClassificationSourceType`
??? note "11 enum values added to enum `ActivityObjectTypeEnum`"

    - `ANTHROPIC_ORG_LOCAL_SESSIONS`
    - `M365_CONFIGS_DEFENDER`
    - `M365_CONFIGS_EXCHANGE`
    - `M365_CONFIGS_ONEDRIVE`
    - `M365_CONFIGS_PURVIEW`
    - `M365_CONFIGS_SHAREPOINT`
    - `M365_CONFIGS_TEAMS`
    - `VCFA_APPLIANCE`
    - `VCFA_ORG`
    - `VCFA_PROJECT`
    - `VCFA_REGION`

- `ARCHIVAL_MIGRATION_TARGET_RCV_AZURE` enum value added to enum `ArchivalMigrationTargetType`
??? note "12 enum values added to enum `AuditObjectType`"

    - `ANTHROPIC_ORG_LOCAL_SESSIONS`
    - `M365_CONFIGS_DEFENDER`
    - `M365_CONFIGS_EXCHANGE`
    - `M365_CONFIGS_ONEDRIVE`
    - `M365_CONFIGS_PURVIEW`
    - `M365_CONFIGS_SHAREPOINT`
    - `M365_CONFIGS_TEAMS`
    - `M365_JOURNAL_VAULT`
    - `VCFA_APPLIANCE`
    - `VCFA_ORG`
    - `VCFA_PROJECT`
    - `VCFA_REGION`

- `AZURE_ONBOARDING_INELIGIBILITY_REASON_NOT_IN_MANAGEMENT_GROUP` enum value added to enum `AzureOnboardingIneligibilityReason`
- `MAINTENANCE_MODE` enum value added to enum `ClusterNodeSubStatus`
??? note "11 enum values added to enum `EventObjectType`"

    - `ANTHROPIC_ORG_LOCAL_SESSIONS`
    - `M365_CONFIGS_DEFENDER`
    - `M365_CONFIGS_EXCHANGE`
    - `M365_CONFIGS_ONEDRIVE`
    - `M365_CONFIGS_PURVIEW`
    - `M365_CONFIGS_SHAREPOINT`
    - `M365_CONFIGS_TEAMS`
    - `VCFA_APPLIANCE`
    - `VCFA_ORG`
    - `VCFA_PROJECT`
    - `VCFA_REGION`

- `SECURITY_GPO_NETLOGON_VULNERABLE_CHANNEL` enum value added to enum `FilterType`
- `SECURITY_IDENTITY_METADATA_NUMERIC_COMPARISON` enum value added to enum `FilterType`
- `GPO_SETTING_NAME_NETLOGON_VULNERABLE_CHANNEL_ALLOW_LIST` enum value added to enum `GpoSettingName`
??? note "3 enum values added to enum `HierarchyFilterField`"

    - `ORACLE_DATA_GUARD_TYPE`
    - `ORACLE_DB_NAME_OR_UNIQUE_NAME`
    - `PROXMOX_TAG_IS_REGISTERED`

??? note "7 enum values added to enum `HierarchyObjectTypeEnum`"

    - `ANTHROPIC_ORG_LOCAL_SESSIONS`
    - `M365_CONFIGS_DEFENDER`
    - `M365_CONFIGS_EXCHANGE`
    - `M365_CONFIGS_ONEDRIVE`
    - `M365_CONFIGS_PURVIEW`
    - `M365_CONFIGS_SHAREPOINT`
    - `M365_CONFIGS_TEAMS`

??? note "7 enum values added to enum `ManagedObjectType`"

    - `ANTHROPIC_ORG_LOCAL_SESSIONS`
    - `M365_CONFIGS_DEFENDER`
    - `M365_CONFIGS_EXCHANGE`
    - `M365_CONFIGS_ONEDRIVE`
    - `M365_CONFIGS_PURVIEW`
    - `M365_CONFIGS_SHAREPOINT`
    - `M365_CONFIGS_TEAMS`

??? note "7 enum values added to enum `ObjectTypeEnum`"

    - `ANTHROPIC_ORG_LOCAL_SESSIONS`
    - `M365_CONFIGS_DEFENDER`
    - `M365_CONFIGS_EXCHANGE`
    - `M365_CONFIGS_ONEDRIVE`
    - `M365_CONFIGS_PURVIEW`
    - `M365_CONFIGS_SHAREPOINT`
    - `M365_CONFIGS_TEAMS`

- `BLAST_RADIUS_REPORT` enum value added to enum `PolarisReportViewType`
??? note "6 enum values added to enum `ReportAttribute`"

    - `COVERAGE`
    - `DATA_CATEGORY`
    - `DATA_DISCOVERY_SCAN_STATUS`
    - `DATA_TYPE`
    - `LAST_SCANNED_TIME`
    - `SENSITIVITY_LEVEL`

- `DATA_TYPES_FOUND_LIST` enum value added to enum `ReportMeasure`
- `SENSITIVE_OBJECT_COUNT` enum value added to enum `ReportMeasure`
- `REPORT_ROOM_AI_RESILIENCE` enum value added to enum `ReportRoomType`
- `CANCELLED` enum value added to enum `SnappableCrawlStatus`
- `BLAST_RADIUS_DATA_TYPES_TABLE` enum value added to enum `TableViewType`
- `BLAST_RADIUS_OBJECT_DETAILS_TABLE` enum value added to enum `TableViewType`
- `K8S_POSTGRES_DB_CLUSTER` enum value added to enum `UserAuditObjectTypeEnum`
- `ANTHROPIC_ORG_LOCAL_SESSIONS` enum value added to enum `WorkloadLevelHierarchy`
- `GCP_GCS_BUCKET` enum value added to enum `WorkloadLevelHierarchy`
??? note "229 types added"

    - `AccountResourceGraphNode`
    - `AccountResourceGroup`
    - `AddcRecoverySpecType`
    - `AdfrRecoverySpecType`
    - `AksOutboundType`
    - `AnthropicOrgLocalSessions`
    - `AppBlueprintFailoverStatus`
    - `AppBlueprintLastFailoverStatus`
    - `AppBlueprintRmStatus`
    - `AppBlueprintStatus`
    - `AppflowsBlueprintFailoverReportStatusEnum`
    - `ApplicationCloudConfig`
    - `ApplicationCloudConfigInput`
    - `ApplicationConfigSnapshotDownloadLinkRequest`
    - `ApplicationConfigSnapshotDownloadLinkResponse`
    - `ApplicationRecoveryInfo`
    - `ApplicationRecoveryOutcome`
    - `ApplicationRecoveryStatus`
    - `ApplicationResource`
    - `ApplicationResourceConnection`
    - `ApplicationResourceEdge`
    - `ApplicationResourceMetadata`
    - `ApplicationResourceType`
    - `ApplicationResourceTypeCount`
    - `ApplicationResourceTypeFilter`
    - `ApplicationResourceTypeFilterInput`
    - `ApplicationResourceTypeInput`
    - `ApplicationServiceConfiguration`
    - `ApplicationServiceConfigurationInput`
    - `ApplicationWarningFlag`
    - `AwsApplicationServiceConfiguration`
    - `AwsApplicationServiceConfigurationInput`
    - `AwsCidrMappingInput`
    - `AwsCloneVpcAlternateCidrInput`
    - `AwsCloneVpcSameCidrInput`
    - `AwsEc2Instance`
    - `AwsEcsCapacityProviderType`
    - `AwsEksAccessType`
    - `AwsEksComputeType`
    - `AwsElasticacheConfigurationType`
    - `AwsElasticacheEngineType`
    - `AwsKmsSettingsInput`
    - `AwsLambdaHookInfoInput`
    - `AwsLambdaPackageType`
    - `AwsLoadBalancerStatus`
    - `AwsLoadBalancerType`
    - `AwsNativeEc2InstanceRecoverySpec`
    - `AwsNativeEc2InstanceResourceSpec`
    - `AwsNativeRdsInstanceRecoverySpec`
    - `AwsNativeRdsInstanceResourceSpec`
    - `AwsNetworkingSettingsInput`
    - `AwsParameterGroupType`
    - `AwsRecoverySettingsInput`
    - `AwsRoute53Input`
    - `AwsS3BucketDestinationInput`
    - `AwsS3BucketRecoveryTargetInput`
    - `AwsS3ExistingBucketTargetInput`
    - `AwsS3NewBucketTargetInput`
    - `AwsS3RecoverySettingsInput`
    - `AwsTargetGroupTargetType`
    - `AwsUseExistingVpcInput`
    - `AwsVpcCidrMappingInput`
    - `AwsVpcIdMappingInput`
    - `AwsVpcStatus`
    - `AzureNativeResourceSpec`
    - `AzureNativeVirtualMachineRecoverySpec`
    - `Blueprint`
    - `BlueprintAwsLocation`
    - `BlueprintAzureLocation`
    - `BlueprintCdmLocation`
    - `BlueprintChild`
    - `BlueprintChildConnection`
    - `BlueprintChildEdge`
    - `BlueprintFailover`
    - `BlueprintFailoverInstance`
    - `BlueprintFailoverStatus`
    - `BlueprintLocation`
    - `BlueprintLocationType`
    - `BlueprintNew`
    - `BlueprintPlatform`
    - `BlueprintRecoveryCount`
    - `BlueprintRecoveryRange`
    - `BlueprintRecoveryRanges`
    - `BlueprintStatus`
    - `ChildVmRecoveryInfo`
    - `CloudNativeApplication`
    - `CloudNativeApplicationConnection`
    - `CloudNativeApplicationEdge`
    - `CloudNativeApplicationNameValidationStatus`
    - `CloudNativeApplicationRefreshStatus`
    - `CloudNativeApplicationSortByField`
    - `CloudNativeApplicationWorkloads`
    - `CloudNativeProtectionStatus`
    - `CloudRegionInput`
    - `CloudRegionOneofInput`
    - `CloudSettingsInput`
    - `ConfigResource`
    - `ConfigResourceAwsAutoScalingGroup`
    - `ConfigResourceAwsEcr`
    - `ConfigResourceAwsEcs`
    - `ConfigResourceAwsEks`
    - `ConfigResourceAwsElasticache`
    - `ConfigResourceAwsElasticacheParameterGroup`
    - `ConfigResourceAwsElasticacheSubnetGroup`
    - `ConfigResourceAwsHostedZone`
    - `ConfigResourceAwsIamRole`
    - `ConfigResourceAwsLambda`
    - `ConfigResourceAwsLaunchTemplate`
    - `ConfigResourceAwsLoadBalancer`
    - `ConfigResourceAwsOptionGroup`
    - `ConfigResourceAwsParameterGroup`
    - `ConfigResourceAwsSecurityGroup`
    - `ConfigResourceAwsSubnet`
    - `ConfigResourceAwsTargetGroup`
    - `ConfigResourceAwsVpc`
    - `ConfigResourceConnection`
    - `ConfigResourceEdge`
    - `ConfigResourceInfo`
    - `ConfigResourcePropertyName`
    - `ConfigResourcePropertyValue`
    - `ConfigResourcePropertyValueConnection`
    - `ConfigResourcePropertyValueEdge`
    - `ConfigResourceType`
    - `ConfigSortByField`
    - `ConfigSortByParam`
    - `CreateApplicationMatchingTagInput`
    - `CreateApplicationMatchingTagInputEntry`
    - `CreateCloudNativeApplicationInput`
    - `CreateCloudNativeApplicationReply`
    - `DeleteCloudNativeApplicationInput`
    - `DevOpsObjectStatEntry`
    - `DevOpsObjectStatKey`
    - `DevOpsObjectStats`
    - `DiscoveryMethod`
    - `DiscoveryMethodFilterInput`
    - `DownloadAnchorResourcesRequest`
    - `DownloadAnchorResourcesResponse`
    - `DownloadApplicationResourcesRequest`
    - `DownloadApplicationResourcesResponse`
    - `DownloadConfigRecoveryReportReply`
    - `DownloadConfigRecoveryReportRequest`
    - `EventSeriesOfWorkloadGroupConnection`
    - `Failover`
    - `FailoverReport`
    - `FeatureRegionState`
    - `FeatureRegionStatus`
    - `GetAccountResourceDependencyGraphRequest`
    - `GetAccountResourceDependencyGraphResponse`
    - `GetApplicationResourceCountRequest`
    - `GetApplicationResourceCountResponse`
    - `GetCloudNativeApplicationWorkloadsByConfigSnapshotReply`
    - `GetConfigResourceCountRequest`
    - `GetConfigResourceCountResponse`
    - `GranularApplicationResourceType`
    - `GranularResourceProtection`
    - `HookFailureHandling`
    - `HookInput`
    - `HypervRecoverySpecType`
    - `IsValidCloudNativeApplicationNameRequest`
    - `IsValidCloudNativeApplicationNameResponse`
    - `K8sDiscoveryScope`
    - `K8sDiscoveryScopeInput`
    - `K8sLabelSelector`
    - `K8sLabelSelectorInput`
    - `LastTestStatusEnum`
    - `ListApplicationRecoveriesReply`
    - `ListApplicationsFilter`
    - `ListCloudNativeApplicationsSortParam`
    - `M365ConfigsOrg`
    - `MatchingTags`
    - `MatchingTagsEntry`
    - `NutanixRecoveryComputeTarget`
    - `NutanixRecoverySpec`
    - `NutanixResourceSpec`
    - `NutanixVMNicSpec`
    - `NutanixVMVolumeSpec`
    - `OlvmVirtualMachinePowerStatus`
    - `PropertyFilterField`
    - `PropertyFilterInput`
    - `RcvAzureArchivalMigrationTarget`
    - `RcvAzureArchivalMigrationTargetInput`
    - `RcvResourceCreationReadiness`
    - `RecoverCloudNativeApplicationInput`
    - `RecoverCloudNativeApplicationReply`
    - `RecoveryConfig`
    - `RecoveryErrorHandling`
    - `RecoveryHookInfoInput`
    - `RecoveryHookInput`
    - `RecoveryPlan`
    - `RecoveryPlanChild`
    - `RecoveryPlanChildResourceSpec`
    - `RecoveryPlanChildWorkload`
    - `RecoveryPoints`
    - `RecoverySpec`
    - `RefreshCloudNativeApplicationInput`
    - `RefreshCloudNativeApplicationReply`
    - `Resource`
    - `ResourceSpec`
    - `ResourceTag`
    - `ResourceTagEntry`
    - `ResourceTraversalRule`
    - `ResourceTypeCount`
    - `ResourceUriList`
    - `RpoLagInfo`
    - `Schedule`
    - `ScheduleInfo`
    - `SpecificResource`
    - `StartRefreshAzureLocalSubscriptionJobInput`
    - `StartRefreshAzureLocalSubscriptionJobReply`
    - `TagFilterInput`
    - `TagPermissionInput`
    - `TargetCloudAccountInfo`
    - `TightlyCoupledRelation`
    - `UpdateApplicationMatchingTagInput`
    - `UpdateApplicationMatchingTagInputEntry`
    - `UpdateCloudNativeApplicationInput`
    - `UpdateCloudNativeApplicationReply`
    - `VSphereBlueprint`
    - `VSphereVMNicSpec`
    - `VSphereVMVolumeSpec`
    - `VSphereVmChild`
    - `VmwareResourceSpec`
    - `VpcOptionInput`
    - `VsphereBlueprintChildFailoverInstance`
    - `VsphereBlueprintNew`
    - `VsphereRecoveryComputeTarget`
    - `VsphereRecoverySpec`
    - `WorkloadResource`
    - `WorkloadSnapshotInput`

- `rcvAzure` field added to `ArchivalMigrationTargetLocation`
- `archivalGroup` field added to `ArchivalSpec`
- `isInfrastructureAlertsRegionConnected` field added to `AwsNativeDynamoDbTable`
- `isInfrastructureAlertsRegionConnected` field added to `AwsNativeRdsInstance`
- `isInfrastructureAlertsRegionConnected` field added to `AwsNativeS3Bucket`
- `isExocomputeConfigured` field added to `AzureCosmosNosqlAccount`
- `aksOutboundType` field added to `AzureExocomputeOptionalConfigInRegion`
- `aksOutboundType` input field added to `AzureExocomputeOptionalConfigInRegionInput`
- `connectedCustomerAccounts` field added to `CcWithCloudInfo`
- `regionStatuses` field added to `FeatureDetail`
- `discoveryScope` input field added to `K8sClusterAddInput`
- `discoveryScope` field added to `K8sClusterSummary`
- `discoveryScope` input field added to `K8sClusterUpdateConfigInput`
??? note "6 fields added to `Mutation`"

    - `createCloudNativeApplication`
    - `deleteCloudNativeApplication`
    - `recoverCloudNativeApplication`
    - `refreshCloudNativeApplication`
    - `startRefreshAzureLocalSubscriptionJob`
    - `updateCloudNativeApplication`

- `powerStatus` field added to `OlvmVirtualMachineV1`
- `cephUser` field added to `OpenstackCephSetting`
- `cephUser` input field added to `OpenstackCephSettingInput`
??? note "17 fields added to `Query`"

    - `accountResourceDependencyGraph`
    - `applicationConfigSnapshotDownloadLink`
    - `applicationRecoveries`
    - `applicationResourceCount`
    - `applicationResources`
    - `cloudNativeApplication`
    - `cloudNativeApplicationWorkloadsByConfigSnapshot`
    - `cloudNativeApplications`
    - `configResourceCount`
    - `configResourcePropertyValues`
    - `configResources`
    - `devOpsObjectStatsSummary`
    - `downloadAnchorResources`
    - `downloadApplicationResources`
    - `downloadConfigRecoveryReport`
    - `eventSeriesOfWorkloadGroup`
    - `isValidCloudNativeApplicationName`

- `rcvResourceCreationReadiness` field added to `RubrikManagedRcsTarget`
- `rcvResourceCreationReadiness` field added to `RubrikManagedRcvAwsTarget`
- `rcvResourceCreationReadiness` field added to `RubrikManagedRcvGcpTarget`
- `customTags` input field added to `StartEc2InstanceSnapshotExportJobInput`
- `customTags` input field added to `StartRestoreAwsNativeEc2InstanceSnapshotJobInput`
- `rcvAzure` input field added to `TargetOneof`
- `refreshResumeTime` field added to `VsphereVcenter`
- Input field `exocomputeLambdaRoleArn` of type `String` with default value "" was added to input object type `FeatureSpecificDetailsInput`
- Input field `exocomputeMasterRoleArn` of type `String` with default value "" was added to input object type `FeatureSpecificDetailsInput`
- Input field `exocomputeWorkerRoleArn` of type `String` with default value "" was added to input object type `FeatureSpecificDetailsInput`
- Input field `tprRules` of type [TprRule!] was added to input object type `TprRequestFilterInput`

## October 26, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `HypervVmAgentStatus`.connectionStatus changed type from `HypervVmAgentConnectionStatus`! to `HypervVmAgentConnectionStatus`
- Field `IrisdbStorageSpec`.storageId changed type from `String`! to `String`
- Input field `RestoreItemInfo.sequenceNumber` changed type from `Int`! to `Int`
- Input field `RestoreItemInfo.snapshotId` changed type from `UUID`! to `UUID`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `ActiveDirectoryDomain.descendantConnection`
- Argument last: Int added to field `ActiveDirectoryDomain.descendantConnection`
- Argument before: String added to field `ActiveDirectoryDomain.physicalChildConnection`
- Argument last: Int added to field `ActiveDirectoryDomain.physicalChildConnection`
- Argument after: String added to field `ActiveDirectoryDomainController.vsphereVirtualMachines`
- Argument before: String added to field `ActiveDirectoryDomainController.vsphereVirtualMachines`
- Argument first: Int added to field `ActiveDirectoryDomainController.vsphereVirtualMachines`
- Argument last: Int added to field `ActiveDirectoryDomainController.vsphereVirtualMachines`
- Argument before: String added to field `HyperVCluster.descendantConnection`
- Argument last: Int added to field `HyperVCluster.descendantConnection`
- Argument before: String added to field `HyperVCluster.logicalChildConnection`
- Argument last: Int added to field `HyperVCluster.logicalChildConnection`
- Argument before: String added to field `HyperVSCVMM.descendantConnection`
- Argument last: Int added to field `HyperVSCVMM.descendantConnection`
- Argument before: String added to field `HyperVSCVMM.logicalChildConnection`
- Argument last: Int added to field `HyperVSCVMM.logicalChildConnection`
- Argument before: String added to field `HypervServer.descendantConnection`
- Argument last: Int added to field `HypervServer.descendantConnection`
- Argument before: String added to field `HypervServer.logicalChildConnection`
- Argument last: Int added to field `HypervServer.logicalChildConnection`
- MongoCollectionSet object implements HierarchySnappable interface
- Argument before: String added to field `MongoCollectionSet.descendantConnection`
- Argument last: Int added to field `MongoCollectionSet.descendantConnection`
- Argument before: String added to field `MongoCollectionSet.physicalChildConnection`
- Argument last: Int added to field `MongoCollectionSet.physicalChildConnection`
- Argument before: String added to field `MongoDatabase.descendantConnection`
- Argument last: Int added to field `MongoDatabase.descendantConnection`
- Argument before: String added to field `MongoDatabase.physicalChildConnection`
- Argument last: Int added to field `MongoDatabase.physicalChildConnection`
- MongoSource object implements HierarchySnappable interface
- Argument after: String added to field `MongoSource.dataHosts`
- Argument before: String added to field `MongoSource.dataHosts`
- Argument first: Int added to field `MongoSource.dataHosts`
- Argument last: Int added to field `MongoSource.dataHosts`
- Argument before: String added to field `MongoSource.descendantConnection`
- Argument last: Int added to field `MongoSource.descendantConnection`
- Argument before: String added to field `MongoSource.physicalChildConnection`
- Argument last: Int added to field `MongoSource.physicalChildConnection`
- OracleDatabase object implements OracleFailoverClusterDescendantType interface
- ProxmoxVirtualMachineV1 object implements ProxmoxTagDescendant interface
- Argument includeSecurityMetadata: Boolean added to field `Query.awsNativeAccount`
- Argument includeSecurityMetadata: Boolean added to field `Query.awsNativeAccounts`
- Argument includeSecurityMetadata: Boolean added to field `Query.awsNativeEc2InstancesByName`
- Argument before: String added to field `Query.cloudNativeSnapshots`
- Argument last: Int added to field `Query.cloudNativeSnapshots`
- Argument before: String added to field `Query.cloudNativeWorkloadVersionedFiles`
- Argument last: Int added to field `Query.cloudNativeWorkloadVersionedFiles`
- Argument before: String added to field `Query.failoverClusterApps`
- Argument last: Int added to field `Query.failoverClusterApps`
- Argument before: String added to field `Query.hostFailoverClusters`
- Argument last: Int added to field `Query.hostFailoverClusters`
- Argument before: String added to field `Query.hypervMounts`
- Argument last: Int added to field `Query.hypervMounts`
- Argument before: String added to field `Query.hypervScvmms`
- Argument last: Int added to field `Query.hypervScvmms`
- Argument before: String added to field `Query.hypervServersPaginated`
- Argument last: Int added to field `Query.hypervServersPaginated`
- Argument before: String added to field `Query.hypervTopLevelDescendants`
- Argument last: Int added to field `Query.hypervTopLevelDescendants`
- Argument before: String added to field `Query.hypervVirtualMachines`
- Argument last: Int added to field `Query.hypervVirtualMachines`
- Default value for argument hostname on field `Query.isSfdcReachable` changed from rubrikinc.my.site.com to undefined
- Argument before: String added to field `Query.managedVolumeLiveMounts`
- Argument last: Int added to field `Query.managedVolumeLiveMounts`
- Argument before: String added to field `Query.managedVolumes`
- Argument last: Int added to field `Query.managedVolumes`
- Argument before: String added to field `Query.mongoCollections`
- Argument last: Int added to field `Query.mongoCollections`
- Argument before: String added to field `Query.mongoDatabases`
- Argument last: Int added to field `Query.mongoDatabases`
- Argument before: String added to field `Query.mongoSources`
- Argument last: Int added to field `Query.mongoSources`
- Argument before: String added to field `Query.nutanixMounts`
- Argument last: Int added to field `Query.nutanixMounts`
- Argument before: String added to field `Query.oracleDatabases`
- Argument last: Int added to field `Query.oracleDatabases`
- Argument before: String added to field `Query.oracleLiveMounts`
- Argument last: Int added to field `Query.oracleLiveMounts`
- Argument before: String added to field `Query.oracleTopLevelDescendants`
- Argument last: Int added to field `Query.oracleTopLevelDescendants`
- Argument before: String added to field `Query.slaManagedVolumes`
- Argument last: Int added to field `Query.slaManagedVolumes`
- Argument before: String added to field `Query.vSphereRootRecoveryHierarchy`
- Argument last: Int added to field `Query.vSphereRootRecoveryHierarchy`
- Input field `SupportPortalLoginInput.hostname` default value changed from rubrikinc.my.site.com to undefined
- Input field `SupportPortalLoginInput.organizationId` default value changed from 00D40000000N3x2 to undefined

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "3 enum values added to enum `ActivityObjectTypeEnum`"

    - `PROXMOX_TAG`
    - `VCF_FLEET`
    - `VCF_INSTANCE`

??? note "3 enum values added to enum `AuditObjectType`"

    - `PROXMOX_TAG`
    - `VCF_FLEET`
    - `VCF_INSTANCE`

- `CRITICAL_RESOURCE_PROTECTION` enum value added to enum `AwsNativeProtectionFeature`
- `AZURE_COSMOS_NOSQL_IMPERSONATION` enum value added to enum `AzureAppPermission`
- `AZURE_COSMOS_NOSQL` enum value added to enum `AzureOauthResource`
??? note "3 enum values added to enum `EventObjectType`"

    - `PROXMOX_TAG`
    - `VCF_FLEET`
    - `VCF_INSTANCE`

- `FAILOVER_GROUP_OBJECT_STATUS_ARCHIVED` enum value added to enum `FailoverGroupObjectStatus`
??? note "6 enum values added to enum `GcpInstanceType`"

    - `N4D_HIGHMEM_16`
    - `N4D_STANDARD_16`
    - `N4D_STANDARD_8`
    - `N4_HIGHMEM_16`
    - `N4_STANDARD_16`
    - `N4_STANDARD_8`

??? note "9 enum values added to enum `HierarchyFilterField`"

    - `AZURE_COSMOS_NOSQL_ACCOUNT_RG_NAME`
    - `AZURE_COSMOS_NOSQL_ACCOUNT_SUBSCRIPTION_ID`
    - `AZURE_COSMOS_NOSQL_CONTAINER_RG_NAME`
    - `AZURE_COSMOS_NOSQL_CONTAINER_SUBSCRIPTION_ID`
    - `AZURE_COSMOS_NOSQL_DATABASE_ACCOUNT_NAME`
    - `AZURE_COSMOS_NOSQL_DATABASE_RG_NAME`
    - `AZURE_COSMOS_NOSQL_DATABASE_SUBSCRIPTION_ID`
    - `IRISDB_STORAGE_ARRAY_ID`
    - `SAASAPPS_RTP_ENABLED`

??? note "9 enum values added to enum `HierarchyObjectTypeEnum`"

    - `PROXMOX_TAG`
    - `VCFA_APPLIANCE`
    - `VCFA_ORG`
    - `VCFA_PROJECT`
    - `VCFA_REGION`
    - `VCF_FLEET`
    - `VCF_INSTANCE`
    - `VSPHERE_NAMESPACE`
    - `VSPHERE_SUPERVISOR`

??? note "8 enum values added to enum `HierarchySortByField`"

    - `AZURE_COSMOS_NOSQL_ACCOUNT_DATABASE_COUNT`
    - `AZURE_COSMOS_NOSQL_ACCOUNT_RESOURCE_GROUP_NAME`
    - `AZURE_COSMOS_NOSQL_ACCOUNT_SUBSCRIPTION_NAME`
    - `AZURE_COSMOS_NOSQL_CONTAINER_RESOURCE_GROUP_NAME`
    - `AZURE_COSMOS_NOSQL_DATABASE_ACCOUNT_NAME`
    - `AZURE_COSMOS_NOSQL_DATABASE_CONTAINER_COUNT`
    - `AZURE_COSMOS_NOSQL_DATABASE_RESOURCE_GROUP_NAME`
    - `AZURE_COSMOS_NOSQL_DATABASE_SUBSCRIPTION_NAME`

- `M365_JOURNALING` enum value added to enum `InventoryCard`
??? note "7 enum values added to enum `ManagedObjectType`"

    - `PROXMOX_TAG`
    - `VCFA_APPLIANCE`
    - `VCFA_ORG`
    - `VCFA_PROJECT`
    - `VCFA_REGION`
    - `VCF_FLEET`
    - `VCF_INSTANCE`

??? note "6 enum values added to enum `SaasAppType`"

    - `M365_CFGS_DEFENDER`
    - `M365_CFGS_EXCHANGE`
    - `M365_CFGS_ONEDRIVE`
    - `M365_CFGS_PURVIEW`
    - `M365_CFGS_SHAREPOINT`
    - `M365_CFGS_TEAMS`

- `NAMESPACE` enum value added to enum `VmwareFolderType`
??? note "160 types added"

    - `ActiveDirectoryForest`
    - `ActiveDirectoryForestDescendantType`
    - `ActiveDirectoryForestDescendantTypeConnection`
    - `ActiveDirectoryForestDescendantTypeEdge`
    - `ActiveDirectoryForestPhysicalChildType`
    - `ActiveDirectoryForestPhysicalChildTypeConnection`
    - `ActiveDirectoryForestPhysicalChildTypeEdge`
    - `AksPrivateDnsZoneMode`
    - `AnthropicChildOrg`
    - `AnthropicClaudeChatWorkload`
    - `AnthropicOrgSetting`
    - `AnthropicUser`
    - `AssignCloudDirectCopyScheduleInput`
    - `AssignCloudDirectCopyScheduleReply`
    - `AtlassianUser`
    - `AttributeDetails`
    - `AwsPermissionDiff`
    - `AwsPermissionDiffEntry`
    - `AwsPermissionDiffStatus`
    - `AwsPermissionDiffTarget`
    - `AwsPermissionModification`
    - `AwsPermissionsGroupVersion`
    - `AzureAdObjectAttributeDifferenceEnumType`
    - `AzureDiskDetails`
    - `AzureLiveMountDetails`
    - `CloudDirectCopyScheduleAssignmentItem`
    - `CloudDirectCopyScheduleAssignmentList`
    - `CloudDirectCopyScheduleDetail`
    - `CloudDirectCopyScheduleItem`
    - `CloudDirectCopyScheduleList`
    - `CloudNativeSearchFilter`
    - `CloudNativeSearchOperator`
    - `CompareAzureAdObjectAttributesInput`
    - `CompareObjectAttributesResponse`
    - `ConfluenceSpace`
    - `CopyScheduleAssignShareResult`
    - `CopyScheduleCloudProvider`
    - `CopyScheduleCloudTarget`
    - `CopyScheduleCloudTargetInput`
    - `CopyScheduleDestinationInput`
    - `CopyScheduleDestinationOutput`
    - `CopyScheduleFrequency`
    - `CopyScheduleStorageTier`
    - `CopyScheduleTargetType`
    - `CopyScheduleUnassignResult`
    - `CreateCloudDirectCopyScheduleInput`
    - `CreateCloudDirectCopyScheduleReply`
    - `D365DataverseTable`
    - `DeleteCloudDirectCopyScheduleInput`
    - `DeleteCloudDirectCopyScheduleReply`
    - `DynamoDbOverwriteMode`
    - `DynamoDbRestoreCustomAttributeInput`
    - `DynamoDbRestoreDestination`
    - `DynamoDbRestoreOverwriteInput`
    - `DynamoDbRestoreSearchInput`
    - `DynamoDbRestoreTtlInput`
    - `DynamoDbTtlHandling`
    - `EffectiveSlaAssignment`
    - `FusionComputeVrmUserType`
    - `GcpKmsCryptoKey`
    - `GcpKmsLocation`
    - `GetMountDetailsInput`
    - `GetMountDetailsReply`
    - `GoogleWorkspaceGroup`
    - `GoogleWorkspaceOrgUnit`
    - `GoogleWorkspaceSharedDrive`
    - `GoogleWorkspaceUser`
    - `GoogleWorkspaceUserDrive`
    - `GoogleWorkspaceUserMailbox`
    - `HierarchyObjectSlaAssignment`
    - `HpeVmeHierarchyCloud`
    - `HpeVmeHierarchyCluster`
    - `HpeVmeHierarchyGroup`
    - `HpeVmeHierarchyHost`
    - `HpeVmeHierarchyInstance`
    - `HpeVmeInstance`
    - `HpeVmeResourceSpec`
    - `HpeVmeVmSubObject`
    - `IdentityResilienceRevertReqChangesTemplate`
    - `JiraProject`
    - `JiraProjectStyleKey`
    - `JiraProjectTypeKey`
    - `LiveMountDetails`
    - `M365Domain`
    - `M365DomainConnection`
    - `M365DomainEdge`
    - `M365DomainFilter`
    - `MariadbDatabase`
    - `MariadbDatabaseMetadata`
    - `MariadbDatabaseProtectionState`
    - `MariadbInstance`
    - `MariadbInstanceAdvancedConfig`
    - `MariadbInstanceAuthenticationType`
    - `MariadbInstanceDetails`
    - `MariadbInstanceMetadata`
    - `MariadbInstanceSslConfig`
    - `MariadbInstanceStatus`
    - `MountStatusEnum`
    - `MssqlDatabaseRecoverySpecInput`
    - `MssqlDatabaseRestoreRecoverySpecInput`
    - `OktaTenant`
    - `OracleFailoverCluster`
    - `OracleFailoverClusterDescendantType`
    - `OracleFailoverService`
    - `OracleFailoverServiceDescendantType`
    - `PingFederateClusterV1`
    - `PowerPlatformApp`
    - `PowerPlatformAppStatus`
    - `PowerPlatformAppType`
    - `PowerPlatformFlow`
    - `PowerPlatformFlowStatus`
    - `PowerPlatformFlowType`
    - `ProxmoxTagDescendant`
    - `ProxmoxTagDescendantConnection`
    - `ProxmoxTagDescendantEdge`
    - `ProxmoxTagLogicalChild`
    - `ProxmoxTagLogicalChildConnection`
    - `ProxmoxTagLogicalChildEdge`
    - `ProxmoxTagV1`
    - `RecoveryCheck`
    - `RecoverySeverity`
    - `RecoveryValidationFinding`
    - `ResourceGroupDetails`
    - `SecurityFeaturesStatusEntry`
    - `ShareAssignStatus`
    - `ShareUnassignStatus`
    - `SlaAssignmentDetail`
    - `SpecificMountDetails`
    - `StartRecoverDynamoDBSnapshotJobInput`
    - `SubscriptionDetails`
    - `UnassignCloudDirectCopyScheduleInput`
    - `UnassignCloudDirectCopyScheduleReply`
    - `UpdateCloudDirectCopyScheduleInput`
    - `UpdateCloudDirectCopyScheduleReply`
    - `Vcd`
    - `VcdCatalog`
    - `VcdCatalogLogicalChildTypeConnection`
    - `VcdCatalogLogicalChildTypeEdge`
    - `VcdDescendantTypeConnection`
    - `VcdDescendantTypeEdge`
    - `VcdLogicalChildTypeConnection`
    - `VcdLogicalChildTypeEdge`
    - `VcdOrgVdc`
    - `VcdOrgVdcDescendantTypeConnection`
    - `VcdOrgVdcDescendantTypeEdge`
    - `VcdOrgVdcLogicalChildTypeConnection`
    - `VcdOrgVdcLogicalChildTypeEdge`
    - `VcdVcenterConnectionInfo`
    - `VcdVcenterConnectionState`
    - `VcdVimServer`
    - `VcfaAppliance`
    - `VcfaOrg`
    - `VcfaProject`
    - `VcfaRegion`
    - `VirtualMachineDetails`
    - `VsphereNamespace`
    - `VsphereNamespaceStatus`
    - `VsphereSupervisor`
    - `VsphereSupervisorDescendantType`
    - `VsphereSupervisorStatus`

- `azureCosmosNosqlDatabaseCount` field added to `AzureCosmosNosqlAccount`
- `azureResourceGroupDetails` field added to `AzureCosmosNosqlAccount`
- `isExocomputeConfigured` field added to `AzureCosmosNosqlContainer`
??? note "3 fields added to `AzureCosmosNosqlDatabase`"

    - `accountName`
    - `azureCosmosNosqlContainerCount`
    - `azureResourceGroupDetails`

- `isAksPrivateDnsZoneModeNoneRequiresPrivateCluster` field added to `AzureExocomputeConfigValidationInfo`
- `isAksPrivateDnsZoneModeNoneWithCustomZone` field added to `AzureExocomputeConfigValidationInfo`
- `aksPrivateDnsZoneMode` field added to `AzureExocomputeOptionalConfigInRegion`
- `aksPrivateDnsZoneMode` input field added to `AzureExocomputeOptionalConfigInRegionInput`
- `dnsServers` field added to `AzureLocalLogicalNetwork`
- `gateway` field added to `AzureLocalLogicalNetwork`
- `shardId` field added to `CdmMongoNode`
- `hpeVmeResourceSpec` field added to `CdmSnapshot`
- `objectPauseStatus` field added to `CloudNativeTagRule`
- `fileCount` field added to `DataTypeHits`
- `userType` input field added to `FusionComputeVrmInput`
- `userType` input field added to `FusionComputeVrmUpdateConfigInput`
- `encryptionKey` field added to `GcpNativeCloudSqlSpecificSnapshot`
- `protectionDate` field added to `HypervVirtualMachineSummary`
- `reportWorkload` field added to `HypervisorVirtualMachineV1`
- `objectPauseStatus` field added to `LabelRule`
??? note "6 fields added to `Mutation`"

    - `assignCloudDirectCopySchedule`
    - `createCloudDirectCopySchedule`
    - `deleteCloudDirectCopySchedule`
    - `startRecoverDynamoDbSnapshotJob`
    - `unassignCloudDirectCopySchedule`
    - `updateCloudDirectCopySchedule`

- `protectionDate` field added to `NutanixVmSummary`
- `protectionDate` field added to `OracleDbSummary`
??? note "9 fields added to `Query`"

    - `GetMountDetails`
    - `allAwsNativeRdsExportS3Buckets`
    - `allSecurityFeaturesStatuses`
    - `awsPermissionDiff`
    - `cloudDirectCopySchedule`
    - `cloudDirectCopyScheduleAssignments`
    - `cloudDirectCopySchedules`
    - `compareAzureAdObjectAttributes`
    - `m365SubscriptionDomains`

- `ignoreNetworkReconfigureError` input field added to `RecoveryConfigV2`
- `ignoreNetworkReconfigureError` field added to `RecoveryConfigV2Output`
- `recoveryPlanType` field added to `RecoveryPlansInfo`
- `enableKerberosForSmb` field added to `SmbDomain`
- `hpeVmeVmSubObj` field added to `SnapshotSubObj`
- `totalObjectsWithMatches` field added to `ThreatHuntObjectMetricsReply`
- `totalObjectsWithMatches` field added to `ThreatHuntStats`
- `protectionDate` field added to `UpdateManagedVolumeReply`
- `findings` field added to `ValidationRecoveryReply`
- `isVmServiceVm` field added to `VirtualMachineSummary`
- `vsphereNamespaceId` field added to `VirtualMachineSummary`
- `protectionDate` field added to `VolumeGroupSummary`
- `mssqlDatabase` input field added to `WorkloadSpecificRecoverySpecInput`
- Input field `skipResourceDeletion` of type `Boolean` with default value false was added to input object type `GcpCloudAccountDeleteProjectsV2FeatureInput`
- Input field `shouldEnsureDefaultApp` of type `Boolean` with default value false was added to input object type `StartAzureCloudAccountOauthInput`
- Field `GcpNativeCloudSqlSpecificSnapshot`.kmsKey is deprecated
- Enum value HierarchyFilterField.AZURE_DISK_SUBSCRIPTION_ID was deprecated with reason Use AZURE_DISK_CRG_SUBSCRIPTION_ID instead.
- Enum value HierarchyFilterField.AZURE_VM_SUBSCRIPTION_ID was deprecated with reason Use AZURE_VM_CRG_SUBSCRIPTION_ID instead.
- Field `Mutation`.updateMssqlLogShippingConfigurationV1 is deprecated
- Type for argument hostname on field `Query.isSfdcReachable` changed from `String`! to `String`
- Field `RecoveryPlansInfo`.recoveryType is deprecated

## October 19, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `HPE_VME_DATASTORE` enum value removed from enum `HierarchyObjectTypeEnum`
- `HPE_VME_NETWORK` enum value removed from enum `HierarchyObjectTypeEnum`
- `HPE_VME_DATASTORE` enum value removed from enum `ManagedObjectType`
- `HPE_VME_NETWORK` enum value removed from enum `ManagedObjectType`
- `PingFederateClusterV1` type removed
- Input field `AttributeRecoveryConfig.id` changed type from `UUID`! to `UUID`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Enum value `ANTHROPIC_CHAT` (deprecated) was removed from enum `SaasAppType`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Db2Database object implements HierarchySnappable interface
- ManagedVolume object implements HierarchySnappable interface
- Argument before: String added to field `ManagedVolume.descendantConnection`
- Argument last: Int added to field `ManagedVolume.descendantConnection`
- Argument before: String added to field `ManagedVolume.liveMounts`
- Argument last: Int added to field `ManagedVolume.liveMounts`
- Argument before: String added to field `ManagedVolume.physicalChildConnection`
- Argument last: Int added to field `ManagedVolume.physicalChildConnection`
- Argument before: String added to field `ManagedVolume.queuedSnapshots`
- Argument last: Int added to field `ManagedVolume.queuedSnapshots`
- Argument before: String added to field `ManagedVolumeQueuedSnapshotGroupBy.managedVolumeQueuedSnapshotConnection`
- Argument last: Int added to field `ManagedVolumeQueuedSnapshotGroupBy.managedVolumeQueuedSnapshotConnection`
- Argument before: String added to field `OracleDataGuardGroup.descendantConnection`
- Argument last: Int added to field `OracleDataGuardGroup.descendantConnection`
- Argument before: String added to field `OracleDataGuardGroup.logicalChildConnection`
- Argument last: Int added to field `OracleDataGuardGroup.logicalChildConnection`
- Argument before: String added to field `OracleDatabase.liveMounts`
- Argument last: Int added to field `OracleDatabase.liveMounts`
- Argument before: String added to field `OracleHost.descendantConnection`
- Argument last: Int added to field `OracleHost.descendantConnection`
- Argument before: String added to field `OracleHost.logicalChildConnection`
- Argument last: Int added to field `OracleHost.logicalChildConnection`
- Argument before: String added to field `OracleRac.descendantConnection`
- Argument last: Int added to field `OracleRac.descendantConnection`
- Argument before: String added to field `OracleRac.logicalChildConnection`
- Argument last: Int added to field `OracleRac.logicalChildConnection`
- Argument before: String added to field `Query.db2Databases`
- Argument last: Int added to field `Query.db2Databases`
- Argument before: String added to field `Query.db2Instances`
- Argument last: Int added to field `Query.db2Instances`
- Argument before: String added to field `Query.listDiffFilesForSnapshot`
- Argument last: Int added to field `Query.listDiffFilesForSnapshot`
- Argument before: String added to field `Query.searchSnappableVersionedFiles`
- Argument last: Int added to field `Query.searchSnappableVersionedFiles`
- Argument before: String added to field `Query.snapshotFilesDeltaV2`
- Argument last: Int added to field `Query.snapshotFilesDeltaV2`
- Input field `UpgradeAzureCloudAccountPermissionsWithoutOauthInput.feature` default value changed from undefined to `FEATURE_UNSPECIFIED`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `AZURE_LOCAL_SUBSCRIPTION` enum value added to enum `AuditObjectType`
- `GLUE_ICEBERG_PROTECTION_ROLE_ARN` enum value added to enum `AwsCloudExternalArtifact`
- `S3_TABLES_ICEBERG_PROTECTION_ROLE_ARN` enum value added to enum `AwsCloudExternalArtifact`
- `DENMARKEAST` enum value added to enum `AzureCloudAccountRegion`
- `INDIASOUTHCENTRAL` enum value added to enum `AzureCloudAccountRegion`
- `DENMARKEAST` enum value added to enum `AzureCommonRegion`
- `INDIASOUTHCENTRAL` enum value added to enum `AzureCommonRegion`
- `DENMARK_EAST` enum value added to enum `AzureNativeRegion`
- `INDIA_SOUTH_CENTRAL` enum value added to enum `AzureNativeRegion`
- `DENMARK_EAST` enum value added to enum `AzureRegion`
- `INDIA_SOUTH_CENTRAL` enum value added to enum `AzureRegion`
- `GITHUB_ACTIONS_PROTECTION` enum value added to enum `CloudAccountFeature`
- `CLOUD_NATIVE_APP_MANUALLY_SELECTED` enum value added to enum `CloudNativeAppDiscoveryMethod`
- `AZURE_COSMOS_NOSQL_ACCOUNT` enum value added to enum `CloudNativeObjectType`
- `AZURE_COSMOS_NOSQL_ACCOUNT` enum value added to enum `CloudNativeTagObjectType`
- `NAME_OR_EMAIL_ADDRESS_PREFIX` enum value added to enum `HierarchyFilterField`
- `O365_SITE_NAME_PREFIX` enum value added to enum `HierarchyFilterField`
- `ORACLE_FAILOVER_CLUSTER` enum value added to enum `HierarchyObjectTypeEnum`
- `ORACLE_FAILOVER_SERVICE` enum value added to enum `HierarchyObjectTypeEnum`
- `ORACLE_FAILOVER_CLUSTER` enum value added to enum `ManagedObjectType`
- `ORACLE_FAILOVER_SERVICE` enum value added to enum `ManagedObjectType`
- `AWS_BAAS_STORAGE` enum value added to enum `ProductName`
- `DENMARK_EAST` enum value added to enum `RcsRegionEnumType`
- `INDIA_SOUTH_CENTRAL` enum value added to enum `RcsRegionEnumType`
- `cloudRehydrationSpeed` input field added to `ActiveDirectorySnapshotDownloadConfigInput`
- `shouldProtectAllChildOrgs` field added to `AnthropicOrg`
- `workloadFid` field added to `ArchivalObjectInfo`
??? note "10 types added"

    - `AzureCosmosNosqlConfig`
    - `AzureCosmosNosqlConfigInput`
    - `CloudStorageRehydrationSpeed`
    - `ClusterAddLoadBalancerAnnotationEntry`
    - `ClusterAddLoadBalancerAnnotationInput`
    - `ClusterUpdateLoadBalancerAnnotationEntry`
    - `ClusterUpdateLoadBalancerAnnotationInput`
    - `HypervAzureLocalNicSpecInput`
    - `HypervAzureLocalTargetInput`
    - `NicIpConfigInput`

- `namePrefixFilter` input field added to `AzureNativeDiskFilters`
- `isReaderArchivalLocation` field added to `CdmSnapshotLocationRetentionInfo`
- `cloudRehydrationSpeed` input field added to `Db2DownloadRecoverableRangeRequestInput`
- `cloudRehydrationSpeed` input field added to `Db2SnapshotDownloadRequestInput`
- `cloudRehydrationSpeed` input field added to `DownloadManagedVolumeRequestInput`
- `cloudRehydrationSpeed` input field added to `ExchangeSnapshotDownloadRequestInput`
- `cloudRehydrationSpeed` input field added to `FilesetDownloadRequestInput`
- `cloudRehydrationSpeed` input field added to `FusionComputeSnapshotDownloadRequestInput`
- `azureLocal` input field added to `HypervTargetConfigInput`
- `cloudRehydrationSpeed` input field added to `HypervVirtualMachineSnapshotDownloadConfigInput`
- `loadBalancerAnnotations` input field added to `K8sClusterAddInput`
- `loadBalancerAnnotations` input field added to `K8sClusterUpdateConfigInput`
- `cloudRehydrationSpeed` input field added to `K8sSnapshotDownloadConfigInput`
- `cloudRehydrationSpeed` input field added to `MongoSnapshotDownloadRequestInput`
- `cloudRehydrationSpeed` input field added to `MssqlDownloadFromArchiveConfigV2Input`
- `cloudRehydrationSpeed` input field added to `NutanixVmDownloadRequestInput`
- `azureCosmosNosqlConfig` field added to `ObjectSpecificConfigs`
- `azureCosmosNosqlConfigInput` input field added to `ObjectSpecificConfigsInput`
- `cloudRehydrationSpeed` input field added to `OpenstackVmSnapshotDownloadConfigInput`
- `cloudRehydrationSpeed` input field added to `OracleSnapshotDownloadRequestInput`
- `cloudRehydrationSpeed` input field added to `PureStorageSnapshotDownloadRequestInput`
- `isReaderArchivalLocation` field added to `RscSnapshotLocationRetentionInfo`
- `cloudRehydrationSpeed` input field added to `SapHanaDownloadRecoverableRangeRequestInput`
- `cloudRehydrationSpeed` input field added to `SapHanaDownloadRequestInput`
- `cloudRehydrationSpeed` input field added to `VmwareSnapshotDownloadRequestInput`
- `cloudRehydrationSpeed` input field added to `VolumeGroupSnapshotDownloadConfigInput`
- Enum value AuthorizedOperation.ASSIGN_MIP_LABELS was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.DELETE_INVENTORY was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.DELETE_SLA was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.EDIT_SECURITY_SETTINGS was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.EDIT_USER_MANAGEMENT was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.ENABLE_ACCESS_LOGGING was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.EXPORT was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.INSTANT_RECOVER was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.MANAGE_CDM_ADMIN was deprecated with reason Superseded by ManageCdmUser. Runtime checks still accept this permission during the transition period.
- Enum value AuthorizedOperation.MODIFY_SLA was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.RESTORE was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.VIEW_CDM_ADMIN was deprecated with reason Superseded by ViewCdmUser. Runtime checks still accept this permission during the transition period.
- Enum value AuthorizedOperation.VIEW_DASHBOARD was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.VIEW_DATA_SECURITY_POSTURE_RESULTS was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.VIEW_SECURITY_SETTINGS was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value AuthorizedOperation.VIEW_USER_MANAGEMENT was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Input field `managementType` of type [ClusterManagementType!] was added to input object type `ClusterFilterInput`
- Enum value GcpRegion.UNKNOWN_GCP_REGION was deprecated with reason Do not use. Specify a valid GCP region instead.
- Enum value Operation.ASSIGN_MIP_LABELS was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.DELETE_INVENTORY was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.DELETE_SLA was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.EDIT_SECURITY_SETTINGS was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.EDIT_USER_MANAGEMENT was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.ENABLE_ACCESS_LOGGING was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.EXPORT was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.INSTANT_RECOVER was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.MANAGE_CDM_ADMIN was deprecated with reason Superseded by ManageCdmUser. Runtime checks still accept this permission during the transition period.
- Enum value Operation.MODIFY_SLA was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.RESTORE was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.VIEW_CDM_ADMIN was deprecated with reason Superseded by ViewCdmUser. Runtime checks still accept this permission during the transition period.
- Enum value Operation.VIEW_DASHBOARD was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.VIEW_DATA_SECURITY_POSTURE_RESULTS was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.VIEW_SECURITY_SETTINGS was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Enum value Operation.VIEW_USER_MANAGEMENT was deprecated with reason Legacy deprecated operation. No longer used in any RSC APIs.
- Input field `leaseIds` of type [String!] was added to input object type `RestoreO365FullTeamsInput`

## October 12, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Input field `NodeConfigInput.ipmiIpConfig` changed type from `IpConfigInput`! to `IpConfigInput`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `FailoverClusterApp.descendantConnection`
- Argument last: Int added to field `FailoverClusterApp.descendantConnection`
- Argument before: String added to field `FailoverClusterApp.physicalChildConnection`
- Argument last: Int added to field `FailoverClusterApp.physicalChildConnection`
- Argument before: String added to field `HostFailoverCluster.descendantConnection`
- Argument last: Int added to field `HostFailoverCluster.descendantConnection`
- Argument before: String added to field `HostFailoverCluster.physicalChildConnection`
- Argument last: Int added to field `HostFailoverCluster.physicalChildConnection`
- Argument shouldIncludeRecoveryInfo: Boolean added to field `Query.allQuarantinedDetailsForSnapshots`
- Argument separateSharedClusters: Boolean added to field `Query.countClusters`
- Argument before: String added to field `Query.guestCredentialsV2`
- Argument last: Int added to field `Query.guestCredentialsV2`
- Argument recoveryTags: [RecoveryTagClause!] added to field `Query.recoveries`
- Argument recoveryTags: [RecoveryTagClause!] added to field `Query.recoveryPlansBasicInfo`
- Argument before: String added to field `Query.sapHanaDatabases`
- Argument last: Int added to field `Query.sapHanaDatabases`
- Argument before: String added to field `Query.sapHanaSystems`
- Argument last: Int added to field `Query.sapHanaSystems`
- Argument before: String added to field `Query.vCenterHotAddProxyVmsV2`
- Argument last: Int added to field `Query.vCenterHotAddProxyVmsV2`
- Argument before: String added to field `Query.vSphereComputeClusters`
- Argument last: Int added to field `Query.vSphereComputeClusters`
- Argument before: String added to field `Query.vSphereDatastoreClusters`
- Argument last: Int added to field `Query.vSphereDatastoreClusters`
- Argument before: String added to field `Query.vSphereDatastoreConnection`
- Argument last: Int added to field `Query.vSphereDatastoreConnection`
- Argument before: String added to field `Query.vSphereFolders`
- Argument last: Int added to field `Query.vSphereFolders`
- Argument before: String added to field `Query.vSphereHostConnection`
- Argument last: Int added to field `Query.vSphereHostConnection`
- Argument before: String added to field `Query.vSphereLiveMounts`
- Argument last: Int added to field `Query.vSphereLiveMounts`
- Argument before: String added to field `Query.vSphereMountConnection`
- Argument last: Int added to field `Query.vSphereMountConnection`
- Argument before: String added to field `Query.vSphereTopLevelDescendantsConnection`
- Argument last: Int added to field `Query.vSphereTopLevelDescendantsConnection`
- Argument before: String added to field `Query.vSphereTopLevelRecoveryTargets`
- Argument last: Int added to field `Query.vSphereTopLevelRecoveryTargets`
- Argument before: String added to field `Query.vSphereVCenterConnection`
- Argument last: Int added to field `Query.vSphereVCenterConnection`
- Argument before: String added to field `Query.vSphereVmNewConnection`
- Argument last: Int added to field `Query.vSphereVmNewConnection`
- Argument before: String added to field `Query.vcdTopLevelDescendants`
- Argument last: Int added to field `Query.vcdTopLevelDescendants`
- Argument before: String added to field `Query.vcdVappVms`
- Argument last: Int added to field `Query.vcdVappVms`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `M365_CONFIGS_ORG` enum value added to enum `ActivityObjectTypeEnum`
- `M365_CONFIGS_ORG` enum value added to enum `AuditObjectType`
??? note "3 enum values added to enum `AuthorizedOperation`"

    - `MANAGE_AGENT_CLOUD_POLICIES`
    - `MANAGE_MAINTENANCE_MODE`
    - `SET_AGENT_CLOUD_POLICY_ENFORCEMENT`

- `DOWNLOAD_CFT_TEMPLATE` enum value added to enum `CloudAccountAction`
- `M365_CONFIGS_ORG` enum value added to enum `EventObjectType`
- `ENCRYPTED_FILES_CSV` enum value added to enum `FileTypeEnumType`
- `QUARANTINED_FILES_CSV` enum value added to enum `FileTypeEnumType`
- `SECURITY_IDENTITY_EVENT_TARGET_OU` enum value added to enum `FilterType`
- `M365_CONFIGS_ORG` enum value added to enum `HierarchyObjectTypeEnum`
- `M365_CONFIGS` enum value added to enum `InventoryCard`
- `M365_CONFIGS_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `M365_CONFIGS_ORG` enum value added to enum `ManagedObjectType`
??? note "3 enum values added to enum `Operation`"

    - `MANAGE_AGENT_CLOUD_POLICIES`
    - `MANAGE_MAINTENANCE_MODE`
    - `SET_AGENT_CLOUD_POLICY_ENFORCEMENT`

- `ATLASSIAN_CONFLUENCE` enum value added to enum `ProductName`
- `ANTHROPIC_APPS` enum value added to enum `SaasAppType`
- `SAAS_GITHUB_ORG` enum value added to enum `SaasAppType`
- `RTP_RESTORE` enum value added to enum `SaasAppsCascadingImpactOperationType`
- `M365_CONFIGS_ORG` enum value added to enum `SaasOrgType`
- `M365_CONFIGS_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `UEKM_GCP_KMS_BASED` enum value added to enum `TargetEncryptionTypeEnum`
- `IRISDB_INSTANCE` enum value added to enum `UserAuditObjectTypeEnum`
??? note "12 types added"

    - `ArchivalTieringStatus`
    - `GetMongoSnapshotRbacSummaryInput`
    - `MongoClusterRecoveryRequestConfigInput`
    - `MongoSnapshotRbacRoleAssignment`
    - `MongoSnapshotRbacSummary`
    - `MongoSnapshotRbacUser`
    - `RecoverMongoClusterInput`
    - `RecoveryTag`
    - `RecoveryTagClause`
    - `SetClusterKmsKeyIdInput`
    - `SetClusterKmsKeyIdReply`
    - `StorageLocationPurpose`

- `namePrefixFilter` input field added to `AzureNativeCommonResourceGroupFilters`
- `archivalLocationPurpose` field added to `CdmManagedAwsTarget`
- `archivalLocationPurpose` field added to `CdmManagedAzureTarget`
- `archivalLocationPurpose` field added to `CdmManagedDcaTarget`
- `archivalLocationPurpose` field added to `CdmManagedGcpTarget`
- `archivalLocationPurpose` field added to `CdmManagedGlacierTarget`
- `archivalLocationPurpose` field added to `CdmManagedLckTarget`
- `archivalLocationPurpose` field added to `CdmManagedNfsTarget`
- `archivalLocationPurpose` field added to `CdmManagedS3CompatibleTarget`
- `archivalLocationPurpose` field added to `CdmManagedTapeTarget`
- `archivalTieringStatus` field added to `CdmSnapshot`
- `archivalLocationPurpose` field added to `CdmTarget`
- `archivalLocationPurpose` field added to `CloudNativeSnapshotTypeDetails`
- `assignedByParentAccountClusters` field added to `CountClustersReply`
- `kmsKeyId` input field added to `CreateAwsClusterInput`
- `kmsKeyId` input field added to `CreateAzureClusterInput`
- `certificateTrustMode` input field added to `CreateS3CompatibleReaderTargetInput`
- `tlsCertificateId` input field added to `CreateS3CompatibleReaderTargetInput`
??? note "3 fields added to `DataTypeStats`"

    - `totalFilesWithHits`
    - `totalPermittedFilesWithHits`
    - `totalViolatedFilesWithHits`

- `cleanSnapshotId` field added to `FileDetails`
- `isDuplicateRegistration` field added to `HostDetail`
- `kubeSystemUid` input field added to `K8sClusterAddInput`
- `shardId` field added to `MongoHostDetail`
- `recoverMongoCluster` field added to `Mutation`
- `setClusterKmsKeyId` field added to `Mutation`
- `archivalLocationPurpose` field added to `PolarisSnapshot`
- `lastRecoverableRangeCheckedAt` field added to `PostgreSQLDbCluster`
- `mongoSnapshotRbacSummary` field added to `Query`
- `locationPurpose` field added to `RscSnapshotLocationRetentionInfo`
- `archivalLocationPurpose` field added to `RubrikManagedAwsTarget`
- `archivalLocationPurpose` field added to `RubrikManagedAzureTarget`
- `archivalLocationPurpose` field added to `RubrikManagedDcaTarget`
- `archivalLocationPurpose` field added to `RubrikManagedGcpTarget`
- `archivalLocationPurpose` field added to `RubrikManagedGlacierTarget`
- `archivalLocationPurpose` field added to `RubrikManagedLckTarget`
- `archivalLocationPurpose` field added to `RubrikManagedNfsTarget`
- `archivalLocationPurpose` field added to `RubrikManagedRcsTarget`
- `archivalLocationPurpose` field added to `RubrikManagedRcvAwsTarget`
- `archivalLocationPurpose` field added to `RubrikManagedRcvGcpTarget`
- `archivalLocationPurpose` field added to `RubrikManagedS3CompatibleTarget`
- `archivalLocationPurpose` field added to `RubrikManagedTapeTargetType`
- Field `Query`.allVmRecoveryJobsInfo is deprecated
- Enum value SaasAppType.ANTHROPIC_CHAT was deprecated with reason Use ANTHROPIC_APPS instead.
- Field `archivalLocationPurpose` was added to interface Target

## October 05, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `UNKNOWN_GCP_REGION` enum value removed from enum `GcpCloudAccountRegion`
??? note "21 types removed"

    - `GcpNativeKmsCryptoKey`
    - `RestoreConfig`
    - `RestoreFileConfig`
    - `Vcd`
    - `VcdDescendantTypeConnection`
    - `VcdDescendantTypeEdge`
    - `VcdLogicalChildTypeConnection`
    - `VcdLogicalChildTypeEdge`
    - `VcdOrgVdc`
    - `VcdOrgVdcDescendantTypeConnection`
    - `VcdOrgVdcDescendantTypeEdge`
    - `VcdOrgVdcLogicalChildTypeConnection`
    - `VcdOrgVdcLogicalChildTypeEdge`
    - `VcdVcenterConnectionInfo`
    - `VcdVcenterConnectionState`
    - `VcdVimServer`
    - `VsphereAsyncRequestStatus`
    - `VsphereExcludeVmDisksInput`
    - `VsphereLink`
    - `VsphereRequestErrorInfo`
    - `VsphereVmRecoverFilesInput`

- `UNKNOWN_STORAGE_CLASS_GCP` enum value removed from enum `GcpStorageClass`
- `allGcpNativeAvailableKmsCryptoKeys` field removed from `Query`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `vsphereExcludeVmDisks` (deprecated) was removed from object type `Mutation`
- Field `vsphereVmRecoverFiles` (deprecated) was removed from object type `Mutation`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `NasNamespace.descendantConnection`
- Argument last: Int added to field `NasNamespace.descendantConnection`
- Argument before: String added to field `NasNamespace.logicalChildConnection`
- Argument last: Int added to field `NasNamespace.logicalChildConnection`
- Argument before: String added to field `NasShare.descendantConnection`
- Argument last: Int added to field `NasShare.descendantConnection`
- Argument before: String added to field `NasShare.logicalChildConnection`
- Argument last: Int added to field `NasShare.logicalChildConnection`
- Argument before: String added to field `NasSystem.descendantConnection`
- Argument last: Int added to field `NasSystem.descendantConnection`
- Argument before: String added to field `NasSystem.logicalChildConnection`
- Argument last: Int added to field `NasSystem.logicalChildConnection`
- Argument before: String added to field `NasVolume.descendantConnection`
- Argument last: Int added to field `NasVolume.descendantConnection`
- Argument before: String added to field `NasVolume.logicalChildConnection`
- Argument last: Int added to field `NasVolume.logicalChildConnection`
- Argument before: String added to field `Query.nasNamespaces`
- Argument last: Int added to field `Query.nasNamespaces`
- Argument before: String added to field `Query.nasShares`
- Argument last: Int added to field `Query.nasShares`
- Argument before: String added to field `Query.nasSystems`
- Argument last: Int added to field `Query.nasSystems`
- Argument before: String added to field `Query.nasTopLevelDescendants`
- Argument last: Int added to field `Query.nasTopLevelDescendants`
- Argument muteStatusFilter: ThreatMonitoringMuteStatusFilter added to field `Query.threatMonitoringMatchedObjects`
- Argument before: String added to field `Query.vcdOrgs`
- Argument last: Int added to field `Query.vcdOrgs`
- Argument before: String added to field `Query.vcdVapps`
- Argument last: Int added to field `Query.vcdVapps`
- Argument before: String added to field `VsphereComputeCluster.descendantConnection`
- Argument last: Int added to field `VsphereComputeCluster.descendantConnection`
- Argument before: String added to field `VsphereComputeCluster.physicalChildConnection`
- Argument last: Int added to field `VsphereComputeCluster.physicalChildConnection`
- Argument before: String added to field `VsphereComputeCluster.recoveryTargetChildConnection`
- Argument last: Int added to field `VsphereComputeCluster.recoveryTargetChildConnection`
- Argument before: String added to field `VsphereComputeCluster.recoveryTargetDescendantConnection`
- Argument last: Int added to field `VsphereComputeCluster.recoveryTargetDescendantConnection`
- Argument before: String added to field `VsphereDatacenter.descendantConnection`
- Argument last: Int added to field `VsphereDatacenter.descendantConnection`
- Argument before: String added to field `VsphereDatacenter.logicalChildConnection`
- Argument last: Int added to field `VsphereDatacenter.logicalChildConnection`
- Argument before: String added to field `VsphereDatacenter.physicalChildConnection`
- Argument last: Int added to field `VsphereDatacenter.physicalChildConnection`
- Argument before: String added to field `VsphereDatacenter.recoveryLogicalChildConnection`
- Argument last: Int added to field `VsphereDatacenter.recoveryLogicalChildConnection`
- Argument before: String added to field `VsphereDatacenter.recoveryTargetChildConnection`
- Argument last: Int added to field `VsphereDatacenter.recoveryTargetChildConnection`
- Argument before: String added to field `VsphereDatastoreCluster.descendantConnection`
- Argument last: Int added to field `VsphereDatastoreCluster.descendantConnection`
- Argument before: String added to field `VsphereDatastoreCluster.physicalChildConnection`
- Argument last: Int added to field `VsphereDatastoreCluster.physicalChildConnection`
- Argument before: String added to field `VsphereFolder.descendantConnection`
- Argument last: Int added to field `VsphereFolder.descendantConnection`
- Argument before: String added to field `VsphereFolder.logicalChildConnection`
- Argument last: Int added to field `VsphereFolder.logicalChildConnection`
- Argument before: String added to field `VsphereFolder.recoveryLogicalChildConnection`
- Argument last: Int added to field `VsphereFolder.recoveryLogicalChildConnection`
- Argument before: String added to field `VsphereHost.descendantConnection`
- Argument last: Int added to field `VsphereHost.descendantConnection`
- Argument before: String added to field `VsphereHost.physicalChildConnection`
- Argument last: Int added to field `VsphereHost.physicalChildConnection`
- Argument before: String added to field `VsphereHost.recoveryTargetChildConnection`
- Argument last: Int added to field `VsphereHost.recoveryTargetChildConnection`
- Argument before: String added to field `VsphereHost.recoveryTargetDescendantConnection`
- Argument last: Int added to field `VsphereHost.recoveryTargetDescendantConnection`
- Argument before: String added to field `VsphereResourcePool.descendantConnection`
- Argument last: Int added to field `VsphereResourcePool.descendantConnection`
- Argument before: String added to field `VsphereResourcePool.physicalChildConnection`
- Argument last: Int added to field `VsphereResourcePool.physicalChildConnection`
- Argument before: String added to field `VsphereResourcePool.recoveryTargetChildConnection`
- Argument last: Int added to field `VsphereResourcePool.recoveryTargetChildConnection`
- Argument before: String added to field `VsphereResourcePool.recoveryTargetDescendantConnection`
- Argument last: Int added to field `VsphereResourcePool.recoveryTargetDescendantConnection`
- Argument before: String added to field `VsphereTag.tagChildConnection`
- Argument last: Int added to field `VsphereTag.tagChildConnection`
- Argument before: String added to field `VsphereTagCategory.tagChildConnection`
- Argument last: Int added to field `VsphereTagCategory.tagChildConnection`
- Argument before: String added to field `VsphereVcenter.descendantConnection`
- Argument last: Int added to field `VsphereVcenter.descendantConnection`
- Argument before: String added to field `VsphereVcenter.libraryChildConnection`
- Argument last: Int added to field `VsphereVcenter.libraryChildConnection`
- Argument before: String added to field `VsphereVcenter.logicalChildConnection`
- Argument last: Int added to field `VsphereVcenter.logicalChildConnection`
- Argument before: String added to field `VsphereVcenter.physicalChildConnection`
- Argument last: Int added to field `VsphereVcenter.physicalChildConnection`
- Argument before: String added to field `VsphereVcenter.recoveryLogicalChildConnection`
- Argument last: Int added to field `VsphereVcenter.recoveryLogicalChildConnection`
- Argument before: String added to field `VsphereVcenter.tagChildConnection`
- Argument last: Int added to field `VsphereVcenter.tagChildConnection`
- Argument before: String added to field `VsphereVm.vSphereLiveMounts`
- Argument last: Int added to field `VsphereVm.vSphereLiveMounts`
- Argument before: String added to field `VsphereVm.vSphereMounts`
- Argument last: Int added to field `VsphereVm.vSphereMounts`
- Argument before: String added to field `VsphereVm.vsphereVirtualDisks`
- Argument last: Int added to field `VsphereVm.vsphereVirtualDisks`
- Enum value PendingActionSubGroupTypeEnum.CLUSTER_PEER_TOKEN_GET was deprecated with reason Use CLUSTER_PEER_TOKEN_GET_AND_SET instead. Removed 2027/09/28.

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `AGENT_CLOUD_REWIND_OBJECT` enum value added to enum `ActivityObjectTypeEnum`
- `GITHUB_ORG_PACKAGES_FIXED_OBJECT` enum value added to enum `ActivityObjectTypeEnum`
- `AGENT_CLOUD_REWIND` enum value added to enum `ActivityTypeEnum`
- `AGENT_CLOUD_REWIND_OBJECT` enum value added to enum `AuditObjectType`
- `GITHUB_ORG_PACKAGES_FIXED_OBJECT` enum value added to enum `AuditObjectType`
- `GITHUB_PACKAGES_PROTECTION` enum value added to enum `CloudAccountFeature`
??? note "6 enum values added to enum `DataGovObjectType`"

    - `FUSION_COMPUTE_CLUSTER`
    - `FUSION_COMPUTE_HOST`
    - `FUSION_COMPUTE_ROOT`
    - `FUSION_COMPUTE_SITE`
    - `FUSION_COMPUTE_VIRTUAL_MACHINE`
    - `FUSION_COMPUTE_VRM`

- `MONITORING_PAUSED` enum value added to enum `DataViewTypeEnum`
- `AGENT_CLOUD_REWIND_OBJECT` enum value added to enum `EventObjectType`
- `GITHUB_ORG_PACKAGES_FIXED_OBJECT` enum value added to enum `EventObjectType`
- `AGENT_CLOUD_REWIND` enum value added to enum `EventType`
- `ALERT_ACTIONS_LOG_CSV` enum value added to enum `FileTypeEnumType`
- `SECURITY_NOTIFICATION_MUTE_STATUS` enum value added to enum `HierarchyFilterField`
- `GITHUB_ORG_PACKAGES_FIXED_OBJECT` enum value added to enum `HierarchyObjectTypeEnum`
- `GITHUB_ORG_PACKAGES_FIXED_OBJECT` enum value added to enum `ManagedObjectType`
??? note "22 enum values added to enum `NativeType`"

    - `OKTA_AUTHENTICATOR`
    - `OKTA_AUTHORIZATION_SERVER`
    - `OKTA_AUTHORIZATION_SERVER_CLAIM`
    - `OKTA_AUTHORIZATION_SERVER_POLICY`
    - `OKTA_AUTHORIZATION_SERVER_POLICY_RULE`
    - `OKTA_AUTHORIZATION_SERVER_SCOPE`
    - `OKTA_EVENT_HOOK`
    - `OKTA_GROUP_PUSH_MAPPING`
    - `OKTA_GROUP_RULE`
    - `OKTA_IDENTITY_PROVIDER`
    - `OKTA_IDP_KEY_CREDENTIAL`
    - `OKTA_INLINE_HOOK`
    - `OKTA_NETWORK_ZONE`
    - `OKTA_POLICY_RULE`
    - `OKTA_PROFILE_MAPPING`
    - `OKTA_PROVISIONING_SETTING`
    - `OKTA_USER_SCHEMA`
    - `OKTA_WORKFLOW`
    - `OKTA_WORKFLOW_CONNECTION`
    - `OKTA_WORKFLOW_DATA_TABLE`
    - `OKTA_WORKFLOW_DATA_TABLE_ROW`
    - `OKTA_WORKFLOW_FOLDER`

- `M365_RECOVERY_PERMISSIONS` enum value added to enum `NotificationResourceSubtype`
- `GCP_PRIVATE_CONTAINER_REGISTRY` enum value added to enum `NotificationResourceType`
- `TPR_BREAK_GLASS_ACCESS` enum value added to enum `NotificationResourceType`
- `GITHUB_ORG_PACKAGES_FIXED_OBJECT` enum value added to enum `ObjectTypeEnum`
??? note "22 enum values added to enum `PrincipalRiskySummaryPrincipalType`"

    - `AUTHENTICATOR`
    - `AUTHORIZATION_SERVER`
    - `AUTHORIZATION_SERVER_CLAIM`
    - `AUTHORIZATION_SERVER_POLICY`
    - `AUTHORIZATION_SERVER_POLICY_RULE`
    - `AUTHORIZATION_SERVER_SCOPE`
    - `EVENT_HOOK`
    - `GROUP_PUSH_MAPPING`
    - `GROUP_RULE`
    - `IDENTITY_PROVIDER`
    - `IDP_KEY_CREDENTIAL`
    - `INLINE_HOOK`
    - `POLICY_RULE`
    - `PROFILE_MAPPING`
    - `PROVISIONING_SETTING`
    - `USER_SCHEMA`
    - `USER_TYPE`
    - `WORKFLOW`
    - `WORKFLOW_CONNECTION`
    - `WORKFLOW_DATA_TABLE`
    - `WORKFLOW_DATA_TABLE_ROW`
    - `WORKFLOW_FOLDER`

- `K8S_POSTGRES_DB_CLUSTER_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `CLOUD_NATIVE_LOC_TEMPLATE_TYPE` enum value added to enum `TargetMappingQueryFilterField`
??? note "4 enum values added to enum `TprSnapshotLocationType`"

    - `TPR_SNAPSHOT_LOCATION_TYPE_BACKUP`
    - `TPR_SNAPSHOT_LOCATION_TYPE_REPLICATION`
    - `TPR_SNAPSHOT_LOCATION_TYPE_SOURCE`
    - `UNRECOGNIZED`

- `AGENT_CLOUD_REWIND_OBJECT` enum value added to enum `UserAuditObjectTypeEnum`
??? note "22 enum values added to enum `ViolationPrincipalType`"

    - `AUTHENTICATOR`
    - `AUTHORIZATION_SERVER`
    - `AUTHORIZATION_SERVER_CLAIM`
    - `AUTHORIZATION_SERVER_POLICY`
    - `AUTHORIZATION_SERVER_POLICY_RULE`
    - `AUTHORIZATION_SERVER_SCOPE`
    - `EVENT_HOOK`
    - `GROUP_PUSH_MAPPING`
    - `GROUP_RULE`
    - `IDENTITY_PROVIDER`
    - `IDP_KEY_CREDENTIAL`
    - `INLINE_HOOK`
    - `POLICY_RULE`
    - `PROFILE_MAPPING`
    - `PROVISIONING_SETTING`
    - `USER_SCHEMA`
    - `USER_TYPE`
    - `WORKFLOW`
    - `WORKFLOW_CONNECTION`
    - `WORKFLOW_DATA_TABLE`
    - `WORKFLOW_DATA_TABLE_ROW`
    - `WORKFLOW_FOLDER`

- `rehydratedInfo` field added to `AggregateSnapshotLocationDetail`
??? note "36 types added"

    - `ArchivalUploadJobPauseAction`
    - `AzureCosmosNosqlContainerSpecificSnapshot`
    - `GcpPcrConfig`
    - `GoogleWorkspaceOrgFixedObjectWorkloads`
    - `IdentityEventTarget`
    - `InformixInstance`
    - `InformixInstanceDetails`
    - `InformixInstanceMetadata`
    - `InformixInstanceStatus`
    - `IrisdbAuthenticationType`
    - `IrisdbDatabase`
    - `IrisdbDatabaseStatus`
    - `IrisdbInstance`
    - `IrisdbInstanceSpec`
    - `IrisdbInstanceStatus`
    - `IrisdbSnapshotVolumeInfo`
    - `IrisdbStorageSpec`
    - `IrisdbVolume`
    - `M365RecoveryConflictRule`
    - `PauseResumeArchivalUploadJobInput`
    - `PauseResumeArchivalUploadJobReply`
    - `PingFederateClusterV1`
    - `PostgresAutomatedRestoreDatabaseDetailsInput`
    - `SecurityFeaturesStatus`
    - `SnapMirrorCloud`
    - `ThreatMonitoringMuteStatusFilter`
    - `VsphereContentLibrary`
    - `VsphereContentLibraryLibraryChildTypeConnection`
    - `VsphereContentLibraryLibraryChildTypeEdge`
    - `VsphereDatacenterFolder`
    - `VsphereDatacenterFolderDescendantTypeConnection`
    - `VsphereDatacenterFolderDescendantTypeEdge`
    - `VsphereDatacenterFolderLogicalChildTypeConnection`
    - `VsphereDatacenterFolderLogicalChildTypeEdge`
    - `VsphereDatacenterFolderPhysicalChildTypeConnection`
    - `VsphereDatacenterFolderPhysicalChildTypeEdge`

- `userNote` input field added to `CreateOnDemandVolumeGroupBackupInput`
- `rscCaseLink` field added to `CreateSupportCaseReply`
- `objectCount` field added to `DataTypeHits`
- `isProvisioned` field added to `DevOpsRubrikHostedExocompute`
- `leaseId` input field added to `ExportO365MailboxInput`
- `pcrConfig` input field added to `GcpGetResourceSetupTemplateReq`
- `conditions` field added to `GcpPermissionGroup`
- `onlyLocationsWithSnapshots` input field added to `GetPossibleSnapshotLocationsForObjectsInput`
- `rscCaseLink` field added to `GetSupportCaseReply`
- `fixedObjectWorkloads` field added to `GoogleWorkspaceOrg`
- `additionalTargets` field added to `IdentityEventMetadata`
??? note "3 fields added to `IrisdbInstanceAppMetadata`"

    - `instanceVersion`
    - `mountPaths`
    - `volumes`

- `conflictRule` input field added to `M365RecoveryOptionsInput`
- `isTlsAtSnapshot` field added to `ManagedVolumeAppMetadata`
- `pauseResumeArchivalUploadJob` field added to `Mutation`
- `adDomain` field added to `NasNamespace`
- `realmStatus` field added to `NasNamespace`
- `uemKmsSpec` input field added to `O365SaasSetupCompleteInput`
- `postgresAutomatedRestoreDatabaseDetails` input field added to `PostgresRestoreSettingsInput`
- `allSecurityFeatureSupportedObjectTypes` field added to `Query`
- `securityFeaturesStatus` field added to `SecurityMetadata`
- `totalRegistryKeyMatches` field added to `ThreatHuntDetailsV2`
- `totalRegistryAffectedObjects` field added to `ThreatHuntObjectMetricsReply`
- `totalRegistryKeyMatches` field added to `ThreatHuntResultObjectsSummary`
- `totalRegistryKeyMatches` field added to `ThreatHuntResultSnapshotStats`
??? note "3 fields added to `ThreatHuntStats`"

    - `totalRegistryAffectedObjects`
    - `totalRegistryKeyMatches`
    - `totalRegistryPatterns`

- `region` field added to `ValidatePermissionsForAccountReply`
- Input field `regions` of type [String!] was added to input object type `ValidatePermissionsForAccountReq`

## September 28, 2026

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `NutanixCategory.descendantConnection`
- Argument last: Int added to field `NutanixCategory.descendantConnection`
- Argument before: String added to field `NutanixCategory.logicalChildConnection`
- Argument last: Int added to field `NutanixCategory.logicalChildConnection`
- Argument before: String added to field `NutanixCategoryValue.descendantConnection`
- Argument last: Int added to field `NutanixCategoryValue.descendantConnection`
- Argument before: String added to field `NutanixCategoryValue.logicalChildConnection`
- Argument last: Int added to field `NutanixCategoryValue.logicalChildConnection`
- Argument before: String added to field `NutanixCategoryValue.nutanixVms`
- Argument last: Int added to field `NutanixCategoryValue.nutanixVms`
- Argument before: String added to field `NutanixCluster.descendantConnection`
- Argument last: Int added to field `NutanixCluster.descendantConnection`
- Argument before: String added to field `NutanixCluster.logicalChildConnection`
- Argument last: Int added to field `NutanixCluster.logicalChildConnection`
- Argument before: String added to field `NutanixPrismCentral.descendantConnection`
- Argument last: Int added to field `NutanixPrismCentral.descendantConnection`
- Argument before: String added to field `NutanixPrismCentral.logicalChildConnection`
- Argument last: Int added to field `NutanixPrismCentral.logicalChildConnection`
- Argument before: String added to field `NutanixPrismCentral.nutanixClusters`
- Argument last: Int added to field `NutanixPrismCentral.nutanixClusters`
- Argument before: String added to field `Query.nutanixClusters`
- Argument last: Int added to field `Query.nutanixClusters`
- Argument before: String added to field `Query.nutanixPrismCentrals`
- Argument last: Int added to field `Query.nutanixPrismCentrals`
- Argument before: String added to field `Query.nutanixTopLevelDescendants`
- Argument last: Int added to field `Query.nutanixTopLevelDescendants`
- Argument before: String added to field `Query.nutanixVms`
- Argument last: Int added to field `Query.nutanixVms`
- Argument isPreSeedEnabled: Boolean added to field `Query.recoveryPlansBasicInfo`
- Argument before: String added to field `Query.smbDomains`
- Argument last: Int added to field `Query.smbDomains`
- Argument before: String added to field `Query.vDiskMountableNutanixVms`
- Argument last: Int added to field `Query.vDiskMountableNutanixVms`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `GOOGLE_WORKSPACE_ADMIN_SETTINGS` enum value added to enum `ActivityObjectTypeEnum`
- `GOOGLE_WORKSPACE_GROUPS_METADATA` enum value added to enum `ActivityObjectTypeEnum`
- `AUTOMATION` enum value added to enum `ActorType`
- `GOOGLE_WORKSPACE_ADMIN_SETTINGS` enum value added to enum `AuditObjectType`
- `GOOGLE_WORKSPACE_GROUPS_METADATA` enum value added to enum `AuditObjectType`
- `CONVERT_TO_DYNAMIC_SCALING_CCES` enum value added to enum `CcpJobType`
- `CONVERT_TO_REGULAR_CCES` enum value added to enum `CcpJobType`
- `SEAGATE_ST24000NM007H_FIRMWARE_RISK` enum value added to enum `ClusterNotificationType`
- `GOOGLE_WORKSPACE_ADMIN_SETTINGS` enum value added to enum `EventObjectType`
- `GOOGLE_WORKSPACE_GROUPS_METADATA` enum value added to enum `EventObjectType`
- `DEVOPS_RECOVERY_REPORT` enum value added to enum `FileTypeEnumType`
??? note "3 enum values added to enum `HierarchyFilterField`"

    - `M365_OBJECT_STATUS`
    - `SNAPSHOT_TIME_RANGE`
    - `SNAPSHOT_TYPE`

- `GOOGLE_WORKSPACE_ADMIN_SETTINGS` enum value added to enum `HierarchyObjectTypeEnum`
- `GOOGLE_WORKSPACE_GROUPS_METADATA` enum value added to enum `HierarchyObjectTypeEnum`
- `HPE_VME` enum value added to enum `InventoryCard`
- `GOOGLE_WORKSPACE_ADMIN_SETTINGS` enum value added to enum `ManagedObjectType`
- `GOOGLE_WORKSPACE_GROUPS_METADATA` enum value added to enum `ManagedObjectType`
- `GOOGLE_WORKSPACE_GROUPS_METADATA` enum value added to enum `ObjectTypeEnum`
- `AZURE_COSMOS_NOSQL_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `REGISTRY` enum value added to enum `ThreatFeedType`
- `GOOGLE_WORKSPACE_GROUPS_METADATA` enum value added to enum `UserAuditObjectTypeEnum`
- `GOOGLE_WORKSPACE_GROUPS_METADATA` enum value added to enum `WorkloadLevelHierarchy`
??? note "70 types added"

    - `AddSupportCaseCommentInput`
    - `AddSupportCaseCommentReply`
    - `AwsActionWithUseCase`
    - `AwsFeaturePermissions`
    - `AwsNativeConfigSpecificSnapshot`
    - `AwsPermissionStatement`
    - `AwsPermissionsGroupPermissions`
    - `AzureLocalExportTargetCluster`
    - `AzureLocalExportTargetClustersResponse`
    - `AzureLocalIpAllocationMethod`
    - `AzureLocalIpPool`
    - `AzureLocalIpv4Type`
    - `AzureLocalLogicalNetwork`
    - `AzureLocalLogicalNetworksResponse`
    - `AzureLocalNicConfigInput`
    - `AzureLocalResourceGroup`
    - `AzureLocalResourceGroupsResponse`
    - `CaseAttachmentItem`
    - `CdmClusterNode`
    - `CdmClusterNodeConnection`
    - `CdmClusterNodeEdge`
    - `CdmConfigNamespace`
    - `CdmConfigParamState`
    - `CdmConfigType`
    - `CdmGlobalConfigFilter`
    - `CdmGlobalConfigParam`
    - `CdmGlobalConfigParamConnection`
    - `CdmGlobalConfigParamEdge`
    - `CdmLocalConfigFilter`
    - `CdmLocalConfigNodeValue`
    - `CdmLocalConfigParam`
    - `CdmLocalConfigParamConnection`
    - `CdmLocalConfigParamEdge`
    - `CloseSupportCaseInput`
    - `CloseSupportCaseReply`
    - `CreateSupportCaseInput`
    - `CreateSupportCaseReply`
    - `DownloadCaseAttachmentReply`
    - `DtaProduct`
    - `EscalateSupportCaseWithCommentInput`
    - `EscalateSupportCaseWithCommentReply`
    - `GcpExoTaskImageBundle`
    - `GetSupportCaseReply`
    - `K8sApiProxyResponse`
    - `ListCaseAttachmentsReply`
    - `ListCaseAttachmentsReq`
    - `LoadBalancerAnnotationEntry`
    - `LoadBalancerAnnotationInput`
    - `NasAuthMode`
    - `NewCaseContactMethod`
    - `NewCasePriority`
    - `NewCaseSource`
    - `NewCaseType`
    - `RegenerateLoadBalancerAnnotationEntry`
    - `RegenerateLoadBalancerAnnotationInput`
    - `ReopenSupportCaseInput`
    - `ReopenSupportCaseReply`
    - `StartExportAzureLocalVirtualMachineJobInput`
    - `SupportCaseAttachmentInput`
    - `SupportCaseAttachmentResponse`
    - `SupportCaseStatus`
    - `SupportCaseStatusFilter`
    - `SupportCaseSummary`
    - `SupportCaseSummaryConnection`
    - `SupportCaseSummaryEdge`
    - `SupportCasesFilterInput`
    - `SupportCasesSortField`
    - `SupportPortalRole`
    - `UpdateSupportCaseInput`
    - `UpdateSupportCaseReply`

- `relicFilter` input field added to `AzurePostgresFlexibleServerFilters`
- `hasOwnPasswordCredential` field added to `EntraIDServicePrincipalMetadataProperties`
- `isExternallyOwned` field added to `EntraIDServicePrincipalMetadataProperties`
- `shouldRestoreAsStandby` input field added to `ExportOracleDbConfigInput`
- `projectNativeId` field added to `GcpCmk`
- `gcpImages` field added to `GetExotaskImageBundleReply`
- `isThreatMonitoringEnabled` field added to `GetWorkloadAlertSettingReply`
- `loadBalancerAnnotations` input field added to `K8sManifestConfigInput`
- `loadBalancerAnnotations` input field added to `K8sRegenerateManifestConfigInput`
- `k8sApi` field added to `KubernetesCluster`
??? note "7 fields added to `Mutation`"

    - `addSupportCaseComment`
    - `closeSupportCase`
    - `createSupportCase`
    - `escalateSupportCaseWithComment`
    - `reopenSupportCase`
    - `startExportAzureLocalVirtualMachineJob`
    - `updateSupportCase`

- `nfsAuthMode` field added to `NasNamespace`
- `smbAuthMode` field added to `NasNamespace`
- `nfsAuthMode` field added to `NasSystem`
- `smbAuthMode` field added to `NasSystem`
??? note "14 fields added to `Query`"

    - `allAWSLatestPermissionsByPermissionsGroup`
    - `allCdmClusterConfigNamespaces`
    - `allSupportCaseAttachments`
    - `azureLocalExportTargetClusters`
    - `azureLocalLogicalNetworks`
    - `azureLocalResourceGroups`
    - `cdmClusterGlobalConfigParams`
    - `cdmClusterLocalConfigParams`
    - `cdmClusterNodes`
    - `snapshotSharepointListSearch`
    - `supportCase`
    - `supportCaseAttachmentContent`
    - `supportCases`
    - `supportPortalRole`

- `leaseId` input field added to `RestoreO365FullTeamsInput`
- `leaseId` input field added to `RestoreO365MailboxInput`
- `leaseId` input field added to `RestoreO365TeamsConversationsInput`
- `leaseId` input field added to `RestoreO365TeamsFilesInput`
- `isThreatMonitoringEnabled` field added to `SetWorkloadAlertSettingReply`
- `enableKerberosForSmb` field added to `SmbDomainDetail`
- `enableKerberosForSmb` input field added to `SmbDomainJoinRequestInput`
- `enableKerberosForSmb` input field added to `SmbDomainUpdateRequestInput`
- `leaseId` input field added to `SnappableRestoreConfig`
- `isIrisdbProtectionEnabled` field added to `StorageArrayDetail`
- `isIrisdbProtectionEnabled` input field added to `StorageArrayV1DefinitionInput`
- `isIrisdbProtectionEnabled` input field added to `StorageArrayV1UpdateDefinitionInput`
- Input field `products` of type [DtaProduct!] with default value [] was added to input object type `SetWorkloadAlertSettingInput`
- Input field `shouldChooseDefaultsOnMetadataMismatch` of type `Boolean` with default value false was added to input object type `StartInPlaceDataMaskingInput`
- Field `rscNativeObjectPendingSla` was added to interface SaasAppsOrganization
- Field `rscPendingObjectPauseAssignment` was added to interface SaasAppsOrganization

## September 21, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "9 enum values removed from enum `ActivityObjectTypeEnum`"

    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

??? note "9 enum values removed from enum `AuditObjectType`"

    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

??? note "9 enum values removed from enum `EventObjectType`"

    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

??? note "9 enum values removed from enum `HierarchyObjectTypeEnum`"

    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

- `HVM_ROOT` enum value removed from enum `InventorySubHierarchyRootEnum`
- `dbServiceAccountInfo` field removed from `K8sClusterSummary`
- `isDbProtectionEnabled` field removed from `K8sClusterSummary`
??? note "9 enum values removed from enum `ManagedObjectType`"

    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

- `HVM_VIRTUAL_MACHINE` enum value removed from enum `ObjectTypeEnum`
- `SCRIPT_REPORT` enum value removed from enum `PolarisReportViewType`
- `HVM_OBJECT_TYPE` enum value removed from enum `SlaObjectType`
- `SCRIPT_REPORT_TABLE` enum value removed from enum `TableViewType`
- `UserNotifications` type removed
- Field `AzureCosmosNosqlContainer`.cosmosDbDatabaseId changed type from `String`! to `UUID`!
- Field `AzureCosmosNosqlDatabase`.cosmosDbAccountId changed type from `String`! to `UUID`!
- Field `GcpCloudAccountProjectForOauth`.missingPermissions changed type from [String!] to [String!]!

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `userNotifications` (deprecated) was removed from object type `Query`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument input: O365SetupKickoffInput added to field `Mutation.o365SetupKickoff`
- Member PcrGcpImagePullDetails was added to `Union` type PcrImagePullDetails
- Argument sortBy: BackupWindowsForObjectsSortByField added to field `Query.backupWindowsForObjects`
- Argument sortOrder: SortOrder added to field `Query.backupWindowsForObjects`
- Argument before: String added to field `Query.cdmMssqlLogShippingTargets`
- Argument last: Int added to field `Query.cdmMssqlLogShippingTargets`
- Argument saasOrgIds: [String!] added to field `Query.dailyViolationsSummary`
- Argument before: String added to field `Query.exchangeDags`
- Argument last: Int added to field `Query.exchangeDags`
- Argument before: String added to field `Query.exchangeDatabases`
- Argument last: Int added to field `Query.exchangeDatabases`
- Argument before: String added to field `Query.exchangeLiveMounts`
- Argument last: Int added to field `Query.exchangeLiveMounts`
- Argument before: String added to field `Query.exchangeServers`
- Argument last: Int added to field `Query.exchangeServers`
- Argument before: String added to field `Query.kubernetesClusters`
- Argument last: Int added to field `Query.kubernetesClusters`
- Argument before: String added to field `Query.kubernetesProtectionSets`
- Argument last: Int added to field `Query.kubernetesProtectionSets`
- Argument before: String added to field `Query.kubernetesRecoverableClusters`
- Argument last: Int added to field `Query.kubernetesRecoverableClusters`
- Argument before: String added to field `Query.mssqlAvailabilityGroupDatabaseVirtualGroups`
- Argument last: Int added to field `Query.mssqlAvailabilityGroupDatabaseVirtualGroups`
- Argument before: String added to field `Query.mssqlAvailabilityGroupVirtualGroups`
- Argument last: Int added to field `Query.mssqlAvailabilityGroupVirtualGroups`
- Argument before: String added to field `Query.mssqlDatabaseLiveMounts`
- Argument last: Int added to field `Query.mssqlDatabaseLiveMounts`
- Argument before: String added to field `Query.mssqlDatabases`
- Argument last: Int added to field `Query.mssqlDatabases`
- Argument before: String added to field `Query.mssqlTopLevelDescendants`
- Argument last: Int added to field `Query.mssqlTopLevelDescendants`
- Argument before: String added to field `Query.mysqlDatabases`
- Argument last: Int added to field `Query.mysqlDatabases`
- Argument before: String added to field `Query.mysqlInstanceLiveMounts`
- Argument last: Int added to field `Query.mysqlInstanceLiveMounts`
- Argument before: String added to field `Query.mysqlInstances`
- Argument last: Int added to field `Query.mysqlInstances`
- Argument before: String added to field `Query.postgreSQLDatabases`
- Argument last: Int added to field `Query.postgreSQLDatabases`
- Argument before: String added to field `Query.postgreSQLDbClusters`
- Argument last: Int added to field `Query.postgreSQLDbClusters`
- Argument before: String added to field `Query.postgresDbClusterLiveMounts`
- Argument last: Int added to field `Query.postgresDbClusterLiveMounts`
- Argument siteChildId: String added to field `Query.snapshotSharepointDriveSearch`
- Argument siteChildType: SharePointDescendantType added to field `Query.snapshotSharepointDriveSearch`
- Argument saasOrgIds: [String!] added to field `Query.violationsCategorySummary`
- Argument before: String added to field `Query.volumeGroupMounts`
- Argument last: Int added to field `Query.volumeGroupMounts`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "10 enum values added to enum `ActivityObjectTypeEnum`"

    - `AZURE_DEVOPS_PROJECT_ARTIFACTS_FIXED_OBJECT`
    - `HPE_VME_CLOUD`
    - `HPE_VME_CLUSTER`
    - `HPE_VME_DATASTORE`
    - `HPE_VME_GROUP`
    - `HPE_VME_HOST`
    - `HPE_VME_INSTANCE`
    - `HPE_VME_MANAGER`
    - `HPE_VME_NETWORK`
    - `HPE_VME_VIRTUAL_MACHINE`

??? note "10 enum values added to enum `AuditObjectType`"

    - `AZURE_DEVOPS_PROJECT_ARTIFACTS_FIXED_OBJECT`
    - `HPE_VME_CLOUD`
    - `HPE_VME_CLUSTER`
    - `HPE_VME_DATASTORE`
    - `HPE_VME_GROUP`
    - `HPE_VME_HOST`
    - `HPE_VME_INSTANCE`
    - `HPE_VME_MANAGER`
    - `HPE_VME_NETWORK`
    - `HPE_VME_VIRTUAL_MACHINE`

- `VIEW_K8S_DB_CREDENTIALS` enum value added to enum `AuthorizedOperation`
??? note "10 enum values added to enum `EventObjectType`"

    - `AZURE_DEVOPS_PROJECT_ARTIFACTS_FIXED_OBJECT`
    - `HPE_VME_CLOUD`
    - `HPE_VME_CLUSTER`
    - `HPE_VME_DATASTORE`
    - `HPE_VME_GROUP`
    - `HPE_VME_HOST`
    - `HPE_VME_INSTANCE`
    - `HPE_VME_MANAGER`
    - `HPE_VME_NETWORK`
    - `HPE_VME_VIRTUAL_MACHINE`

- `DYNAMODB_RECOVERY_EXPORT` enum value added to enum `FileTypeEnumType`
- `SECURITY_GPO_CLEAR_TEXT_PASSWORD` enum value added to enum `FilterType`
??? note "10 enum values added to enum `HierarchyObjectTypeEnum`"

    - `AZURE_DEVOPS_PROJECT_ARTIFACTS_FIXED_OBJECT`
    - `HPE_VME_CLOUD`
    - `HPE_VME_CLUSTER`
    - `HPE_VME_DATASTORE`
    - `HPE_VME_GROUP`
    - `HPE_VME_HOST`
    - `HPE_VME_INSTANCE`
    - `HPE_VME_MANAGER`
    - `HPE_VME_NETWORK`
    - `HPE_VME_VIRTUAL_MACHINE`

- `AZURE_COSMOS_NOSQL` enum value added to enum `InventoryCard`
- `HPE_VME_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
??? note "10 enum values added to enum `ManagedObjectType`"

    - `AZURE_DEVOPS_PROJECT_ARTIFACTS_FIXED_OBJECT`
    - `HPE_VME_CLOUD`
    - `HPE_VME_CLUSTER`
    - `HPE_VME_DATASTORE`
    - `HPE_VME_GROUP`
    - `HPE_VME_HOST`
    - `HPE_VME_INSTANCE`
    - `HPE_VME_MANAGER`
    - `HPE_VME_NETWORK`
    - `HPE_VME_VIRTUAL_MACHINE`

- `AZURE_DEVOPS_PROJECT_ARTIFACTS_FIXED_OBJECT` enum value added to enum `ObjectTypeEnum`
- `HPE_VME_VIRTUAL_MACHINE` enum value added to enum `ObjectTypeEnum`
- `VIEW_K8S_DB_CREDENTIALS` enum value added to enum `Operation`
- `RUBRIK_AI_REPORT` enum value added to enum `PolarisReportViewType`
- `AAD_B2B_RECOVERY` enum value added to enum `ProductName`
- `POWER_PLATFORM` enum value added to enum `ProductName`
- `INFINIDAT_INFINIBOX` enum value added to enum `S3CompatibleSubType`
- `GOOGLE_GROUPS` enum value added to enum `SaasAppType`
- `HPE_VME_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `RUBRIK_AI_REPORT_TABLE` enum value added to enum `TableViewType`
- `APPLICATION_CONFIGURATION` enum value added to enum `TprPolicyScope`
- `IDENTITY_RESILIENCE_REVERT` enum value added to enum `TprRule`
- `futureLegalHoldInfo` field added to `ActiveDirectoryDomain`
- `legallyHeldSnapshotCount` field added to `ActiveDirectoryDomain`
- `futureLegalHoldInfo` field added to `ActiveDirectoryDomainController`
- `legallyHeldSnapshotCount` field added to `ActiveDirectoryDomainController`
- `futureLegalHoldInfo` field added to `AnthropicOrg`
- `legallyHeldSnapshotCount` field added to `AnthropicOrg`
- `databaseLogRetentionInfo` field added to `ArchivalSpec`
- `databaseLogRetentionInfo` input field added to `ArchivalSpecInput`
- `futureLegalHoldInfo` field added to `AtlassianSite`
- `legallyHeldSnapshotCount` field added to `AtlassianSite`
- `futureLegalHoldInfo` field added to `AwsNativeAccount`
- `legallyHeldSnapshotCount` field added to `AwsNativeAccount`
- `futureLegalHoldInfo` field added to `AwsNativeConfig`
- `legallyHeldSnapshotCount` field added to `AwsNativeConfig`
- `futureLegalHoldInfo` field added to `AwsNativeDynamoDbTable`
- `legallyHeldSnapshotCount` field added to `AwsNativeDynamoDbTable`
- `futureLegalHoldInfo` field added to `AwsNativeEbsVolume`
- `legallyHeldSnapshotCount` field added to `AwsNativeEbsVolume`
- `futureLegalHoldInfo` field added to `AwsNativeEc2Instance`
- `legallyHeldSnapshotCount` field added to `AwsNativeEc2Instance`
- `futureLegalHoldInfo` field added to `AwsNativeRdsInstance`
- `legallyHeldSnapshotCount` field added to `AwsNativeRdsInstance`
- `futureLegalHoldInfo` field added to `AwsNativeRegionHierarchyObject`
- `legallyHeldSnapshotCount` field added to `AwsNativeRegionHierarchyObject`
- `futureLegalHoldInfo` field added to `AwsNativeS3Bucket`
- `legallyHeldSnapshotCount` field added to `AwsNativeS3Bucket`
- `futureLegalHoldInfo` field added to `AzureAdDirectory`
- `legallyHeldSnapshotCount` field added to `AzureAdDirectory`
- `futureLegalHoldInfo` field added to `AzureCosmosNosqlAccount`
- `legallyHeldSnapshotCount` field added to `AzureCosmosNosqlAccount`
- `futureLegalHoldInfo` field added to `AzureCosmosNosqlContainer`
- `legallyHeldSnapshotCount` field added to `AzureCosmosNosqlContainer`
- `futureLegalHoldInfo` field added to `AzureCosmosNosqlDatabase`
- `legallyHeldSnapshotCount` field added to `AzureCosmosNosqlDatabase`
- `futureLegalHoldInfo` field added to `AzureDevOpsOrganization`
- `legallyHeldSnapshotCount` field added to `AzureDevOpsOrganization`
??? note "3 fields added to `AzureDevOpsProject`"

    - `artifactsFixedObjectId`
    - `futureLegalHoldInfo`
    - `legallyHeldSnapshotCount`

- `futureLegalHoldInfo` field added to `AzureDevOpsRepository`
- `legallyHeldSnapshotCount` field added to `AzureDevOpsRepository`
- `futureLegalHoldInfo` field added to `AzureNativeManagedDisk`
- `legallyHeldSnapshotCount` field added to `AzureNativeManagedDisk`
??? note "3 fields added to `AzureNativeRegionManagedObject`"

    - `azureCosmosNosqlContainerCount`
    - `futureLegalHoldInfo`
    - `legallyHeldSnapshotCount`

- `futureLegalHoldInfo` field added to `AzureNativeResourceGroup`
- `legallyHeldSnapshotCount` field added to `AzureNativeResourceGroup`
- `futureLegalHoldInfo` field added to `AzureNativeResourceGroupBase`
- `legallyHeldSnapshotCount` field added to `AzureNativeResourceGroupBase`
??? note "3 fields added to `AzureNativeSubscription`"

    - `azureCosmosNosqlContainerCount`
    - `futureLegalHoldInfo`
    - `legallyHeldSnapshotCount`

- `futureLegalHoldInfo` field added to `AzureNativeVirtualMachine`
- `legallyHeldSnapshotCount` field added to `AzureNativeVirtualMachine`
- `futureLegalHoldInfo` field added to `AzurePostgresFlexibleServer`
- `legallyHeldSnapshotCount` field added to `AzurePostgresFlexibleServer`
- `futureLegalHoldInfo` field added to `AzureSqlDatabaseDb`
- `legallyHeldSnapshotCount` field added to `AzureSqlDatabaseDb`
- `futureLegalHoldInfo` field added to `AzureSqlDatabaseServer`
- `legallyHeldSnapshotCount` field added to `AzureSqlDatabaseServer`
- `futureLegalHoldInfo` field added to `AzureSqlManagedInstanceDatabase`
- `legallyHeldSnapshotCount` field added to `AzureSqlManagedInstanceDatabase`
- `futureLegalHoldInfo` field added to `AzureSqlManagedInstanceServer`
- `legallyHeldSnapshotCount` field added to `AzureSqlManagedInstanceServer`
- `futureLegalHoldInfo` field added to `AzureStorageAccount`
- `legallyHeldSnapshotCount` field added to `AzureStorageAccount`
??? note "15 types added"

    - `BackupWindowsForObjectsSortByField`
    - `CertificateTrustMode`
    - `FutureLegalHoldInfo`
    - `GetWorkloadsProtectionDetailsReq`
    - `GetWorkloadsProtectionDetailsResp`
    - `IrisdbInstanceAppMetadata`
    - `IrisdbSnapshotType`
    - `LastWorkloadRecoveryInfo`
    - `LegalHoldStateFilterValue`
    - `O365SetupKickoffInput`
    - `PcrGcpImagePullDetails`
    - `PcrGcpImagePullDetailsInput`
    - `RecoveryPlanStat`
    - `WorkloadProtectionDetail`
    - `WorkloadRecoveryCount`

- `irisdbInstanceAppMetadata` field added to `CdmSnapshot`
- `futureLegalHoldInfo` field added to `CloudDirectNasBucket`
- `legallyHeldSnapshotCount` field added to `CloudDirectNasBucket`
- `futureLegalHoldInfo` field added to `CloudDirectNasExport`
- `legallyHeldSnapshotCount` field added to `CloudDirectNasExport`
- `futureLegalHoldInfo` field added to `CloudDirectNasNamespace`
- `legallyHeldSnapshotCount` field added to `CloudDirectNasNamespace`
- `futureLegalHoldInfo` field added to `CloudDirectNasShare`
- `legallyHeldSnapshotCount` field added to `CloudDirectNasShare`
- `futureLegalHoldInfo` field added to `CloudDirectNasSystem`
- `legallyHeldSnapshotCount` field added to `CloudDirectNasSystem`
- `futureLegalHoldInfo` field added to `CloudNativeTagRuleHierarchy`
- `legallyHeldSnapshotCount` field added to `CloudNativeTagRuleHierarchy`
- `certificateTrustMode` input field added to `CreateS3CompatibleTargetInput`
- `tlsCertificateId` input field added to `CreateS3CompatibleTargetInput`
- `futureLegalHoldInfo` field added to `Db2Database`
- `legallyHeldSnapshotCount` field added to `Db2Database`
- `futureLegalHoldInfo` field added to `Db2Instance`
- `legallyHeldSnapshotCount` field added to `Db2Instance`
- `futureLegalHoldInfo` field added to `Dynamics365Organization`
- `legallyHeldSnapshotCount` field added to `Dynamics365Organization`
- `accelerateToFederatedDomain` field added to `EntraIdHomeRealmDiscoveryPolicy`
- `preferredDomain` field added to `EntraIdHomeRealmDiscoveryPolicy`
- `futureLegalHoldInfo` field added to `ExchangeDag`
- `legallyHeldSnapshotCount` field added to `ExchangeDag`
- `futureLegalHoldInfo` field added to `ExchangeDatabase`
- `legallyHeldSnapshotCount` field added to `ExchangeDatabase`
- `futureLegalHoldInfo` field added to `ExchangeHost`
- `legallyHeldSnapshotCount` field added to `ExchangeHost`
- `futureLegalHoldInfo` field added to `ExchangeServer`
- `legallyHeldSnapshotCount` field added to `ExchangeServer`
- `futureLegalHoldInfo` field added to `FailoverClusterApp`
- `legallyHeldSnapshotCount` field added to `FailoverClusterApp`
- `futureLegalHoldInfo` field added to `FilesetTemplate`
- `legallyHeldSnapshotCount` field added to `FilesetTemplate`
- `futureLegalHoldInfo` field added to `FusionComputeCluster`
- `legallyHeldSnapshotCount` field added to `FusionComputeCluster`
- `futureLegalHoldInfo` field added to `FusionComputeDatastore`
- `legallyHeldSnapshotCount` field added to `FusionComputeDatastore`
- `futureLegalHoldInfo` field added to `FusionComputeHost`
- `legallyHeldSnapshotCount` field added to `FusionComputeHost`
- `futureLegalHoldInfo` field added to `FusionComputeNetwork`
- `legallyHeldSnapshotCount` field added to `FusionComputeNetwork`
- `futureLegalHoldInfo` field added to `FusionComputeSite`
- `legallyHeldSnapshotCount` field added to `FusionComputeSite`
- `futureLegalHoldInfo` field added to `FusionComputeVirtualMachine`
- `legallyHeldSnapshotCount` field added to `FusionComputeVirtualMachine`
- `futureLegalHoldInfo` field added to `FusionComputeVrm`
- `legallyHeldSnapshotCount` field added to `FusionComputeVrm`
- `futureLegalHoldInfo` field added to `GcpAlloyDbCluster`
- `legallyHeldSnapshotCount` field added to `GcpAlloyDbCluster`
- `futureLegalHoldInfo` field added to `GcpBigQueryDataset`
- `legallyHeldSnapshotCount` field added to `GcpBigQueryDataset`
- `futureLegalHoldInfo` field added to `GcpCloudSqlInstance`
- `legallyHeldSnapshotCount` field added to `GcpCloudSqlInstance`
- `futureLegalHoldInfo` field added to `GcpNativeDisk`
- `legallyHeldSnapshotCount` field added to `GcpNativeDisk`
- `futureLegalHoldInfo` field added to `GcpNativeGceInstance`
- `legallyHeldSnapshotCount` field added to `GcpNativeGceInstance`
- `futureLegalHoldInfo` field added to `GcpNativeProject`
- `legallyHeldSnapshotCount` field added to `GcpNativeProject`
- `futureLegalHoldInfo` field added to `GithubOrganization`
- `legallyHeldSnapshotCount` field added to `GithubOrganization`
- `futureLegalHoldInfo` field added to `GithubRepository`
- `legallyHeldSnapshotCount` field added to `GithubRepository`
- `futureLegalHoldInfo` field added to `GlueIcebergCatalog`
- `legallyHeldSnapshotCount` field added to `GlueIcebergCatalog`
- `futureLegalHoldInfo` field added to `GlueIcebergDatabase`
- `legallyHeldSnapshotCount` field added to `GlueIcebergDatabase`
- `futureLegalHoldInfo` field added to `GlueIcebergTable`
- `legallyHeldSnapshotCount` field added to `GlueIcebergTable`
- `futureLegalHoldInfo` field added to `GoogleWorkspaceOrg`
- `legallyHeldSnapshotCount` field added to `GoogleWorkspaceOrg`
- `futureLegalHoldInfo` field added to `HostFailoverCluster`
- `legallyHeldSnapshotCount` field added to `HostFailoverCluster`
- `futureLegalHoldInfo` field added to `HostShare`
- `legallyHeldSnapshotCount` field added to `HostShare`
- `futureLegalHoldInfo` field added to `HyperVCluster`
- `legallyHeldSnapshotCount` field added to `HyperVCluster`
- `futureLegalHoldInfo` field added to `HyperVSCVMM`
- `legallyHeldSnapshotCount` field added to `HyperVSCVMM`
- `futureLegalHoldInfo` field added to `HyperVVirtualMachine`
- `legallyHeldSnapshotCount` field added to `HyperVVirtualMachine`
- `vmGeneration` field added to `HypervAppMetadata`
- `futureLegalHoldInfo` field added to `HypervServer`
- `legallyHeldSnapshotCount` field added to `HypervServer`
- `futureLegalHoldInfo` field added to `HypervisorEnvironmentV1`
- `legallyHeldSnapshotCount` field added to `HypervisorEnvironmentV1`
- `futureLegalHoldInfo` field added to `HypervisorVirtualMachineV1`
- `legallyHeldSnapshotCount` field added to `HypervisorVirtualMachineV1`
- `futureLegalHoldInfo` field added to `K8sCluster`
- `legallyHeldSnapshotCount` field added to `K8sCluster`
- `futureLegalHoldInfo` field added to `K8sNamespace`
- `legallyHeldSnapshotCount` field added to `K8sNamespace`
- `futureLegalHoldInfo` field added to `KubernetesCluster`
- `legallyHeldSnapshotCount` field added to `KubernetesCluster`
- `futureLegalHoldInfo` field added to `KubernetesLabel`
- `legallyHeldSnapshotCount` field added to `KubernetesLabel`
- `futureLegalHoldInfo` field added to `KubernetesNamespaceType`
- `legallyHeldSnapshotCount` field added to `KubernetesNamespaceType`
- `futureLegalHoldInfo` field added to `KubernetesProtectionSet`
- `legallyHeldSnapshotCount` field added to `KubernetesProtectionSet`
- `futureLegalHoldInfo` field added to `KubernetesVirtualMachine`
- `legallyHeldSnapshotCount` field added to `KubernetesVirtualMachine`
- `futureLegalHoldInfo` field added to `LegalHoldSnappableDetail`
- `futureLegalHoldInfo` field added to `LinuxFileset`
- `legallyHeldSnapshotCount` field added to `LinuxFileset`
- `futureLegalHoldInfo` field added to `M365BackupStorageGroup`
- `legallyHeldSnapshotCount` field added to `M365BackupStorageGroup`
- `futureLegalHoldInfo` field added to `M365BackupStorageMailbox`
- `legallyHeldSnapshotCount` field added to `M365BackupStorageMailbox`
- `futureLegalHoldInfo` field added to `M365BackupStorageOnedrive`
- `legallyHeldSnapshotCount` field added to `M365BackupStorageOnedrive`
- `futureLegalHoldInfo` field added to `M365BackupStorageOrg`
- `legallyHeldSnapshotCount` field added to `M365BackupStorageOrg`
- `futureLegalHoldInfo` field added to `M365BackupStorageSite`
- `legallyHeldSnapshotCount` field added to `M365BackupStorageSite`
- `futureLegalHoldInfo` field added to `ManagedVolume`
- `legallyHeldSnapshotCount` field added to `ManagedVolume`
- `futureLegalHoldInfo` field added to `ManagedVolumeMount`
- `legallyHeldSnapshotCount` field added to `ManagedVolumeMount`
- `futureLegalHoldInfo` field added to `MongoCollection`
- `legallyHeldSnapshotCount` field added to `MongoCollection`
- `futureLegalHoldInfo` field added to `MongoCollectionSet`
- `legallyHeldSnapshotCount` field added to `MongoCollectionSet`
- `futureLegalHoldInfo` field added to `MongoDatabase`
- `legallyHeldSnapshotCount` field added to `MongoDatabase`
- `futureLegalHoldInfo` field added to `MongoSource`
- `legallyHeldSnapshotCount` field added to `MongoSource`
- `futureLegalHoldInfo` field added to `MssqlAvailabilityGroup`
- `legallyHeldSnapshotCount` field added to `MssqlAvailabilityGroup`
- `futureLegalHoldInfo` field added to `MssqlDatabase`
- `legallyHeldSnapshotCount` field added to `MssqlDatabase`
- `futureLegalHoldInfo` field added to `MssqlHost`
- `legallyHeldSnapshotCount` field added to `MssqlHost`
- `futureLegalHoldInfo` field added to `MssqlInstance`
- `legallyHeldSnapshotCount` field added to `MssqlInstance`
- `futureLegalHoldInfo` field added to `MysqldbDatabase`
- `legallyHeldSnapshotCount` field added to `MysqldbDatabase`
- `futureLegalHoldInfo` field added to `MysqldbInstance`
- `legallyHeldSnapshotCount` field added to `MysqldbInstance`
- `futureLegalHoldInfo` field added to `NasFileset`
- `legallyHeldSnapshotCount` field added to `NasFileset`
- `futureLegalHoldInfo` field added to `NasNamespace`
- `legallyHeldSnapshotCount` field added to `NasNamespace`
- `futureLegalHoldInfo` field added to `NasShare`
- `legallyHeldSnapshotCount` field added to `NasShare`
- `futureLegalHoldInfo` field added to `NasSystem`
- `legallyHeldSnapshotCount` field added to `NasSystem`
- `futureLegalHoldInfo` field added to `NasVolume`
- `legallyHeldSnapshotCount` field added to `NasVolume`
- `futureLegalHoldInfo` field added to `NutanixCategory`
- `legallyHeldSnapshotCount` field added to `NutanixCategory`
- `futureLegalHoldInfo` field added to `NutanixCategoryValue`
- `legallyHeldSnapshotCount` field added to `NutanixCategoryValue`
- `futureLegalHoldInfo` field added to `NutanixCluster`
- `legallyHeldSnapshotCount` field added to `NutanixCluster`
- `futureLegalHoldInfo` field added to `NutanixPrismCentral`
- `legallyHeldSnapshotCount` field added to `NutanixPrismCentral`
- `futureLegalHoldInfo` field added to `NutanixVm`
- `legallyHeldSnapshotCount` field added to `NutanixVm`
- `accessMode` field added to `O365App`
- `futureLegalHoldInfo` field added to `O365Calendar`
- `legallyHeldSnapshotCount` field added to `O365Calendar`
- `futureLegalHoldInfo` field added to `O365Group`
- `legallyHeldSnapshotCount` field added to `O365Group`
- `futureLegalHoldInfo` field added to `O365Mailbox`
- `legallyHeldSnapshotCount` field added to `O365Mailbox`
- `futureLegalHoldInfo` field added to `O365Onedrive`
- `legallyHeldSnapshotCount` field added to `O365Onedrive`
- `futureLegalHoldInfo` field added to `O365Org`
- `legallyHeldSnapshotCount` field added to `O365Org`
- `futureLegalHoldInfo` field added to `O365SharepointDrive`
- `legallyHeldSnapshotCount` field added to `O365SharepointDrive`
- `futureLegalHoldInfo` field added to `O365SharepointList`
- `legallyHeldSnapshotCount` field added to `O365SharepointList`
- `futureLegalHoldInfo` field added to `O365Site`
- `legallyHeldSnapshotCount` field added to `O365Site`
- `futureLegalHoldInfo` field added to `O365Teams`
- `legallyHeldSnapshotCount` field added to `O365Teams`
- `futureLegalHoldInfo` field added to `O365User`
- `legallyHeldSnapshotCount` field added to `O365User`
- `futureLegalHoldInfo` field added to `OlvmComputeClusterV1`
- `legallyHeldSnapshotCount` field added to `OlvmComputeClusterV1`
- `futureLegalHoldInfo` field added to `OlvmDatacenterV1`
- `legallyHeldSnapshotCount` field added to `OlvmDatacenterV1`
- `futureLegalHoldInfo` field added to `OlvmManagerV1`
- `legallyHeldSnapshotCount` field added to `OlvmManagerV1`
- `futureLegalHoldInfo` field added to `OlvmTagV1`
- `legallyHeldSnapshotCount` field added to `OlvmTagV1`
- `futureLegalHoldInfo` field added to `OlvmVirtualMachineV1`
- `legallyHeldSnapshotCount` field added to `OlvmVirtualMachineV1`
- `futureLegalHoldInfo` field added to `OpenstackAvailabilityZone`
- `legallyHeldSnapshotCount` field added to `OpenstackAvailabilityZone`
- `futureLegalHoldInfo` field added to `OpenstackDomain`
- `legallyHeldSnapshotCount` field added to `OpenstackDomain`
- `futureLegalHoldInfo` field added to `OpenstackEnvironment`
- `legallyHeldSnapshotCount` field added to `OpenstackEnvironment`
- `futureLegalHoldInfo` field added to `OpenstackHost`
- `legallyHeldSnapshotCount` field added to `OpenstackHost`
- `futureLegalHoldInfo` field added to `OpenstackImage`
- `legallyHeldSnapshotCount` field added to `OpenstackImage`
- `futureLegalHoldInfo` field added to `OpenstackProject`
- `legallyHeldSnapshotCount` field added to `OpenstackProject`
- `futureLegalHoldInfo` field added to `OpenstackRegion`
- `legallyHeldSnapshotCount` field added to `OpenstackRegion`
- `futureLegalHoldInfo` field added to `OpenstackTag`
- `legallyHeldSnapshotCount` field added to `OpenstackTag`
- `futureLegalHoldInfo` field added to `OpenstackVirtualMachine`
- `legallyHeldSnapshotCount` field added to `OpenstackVirtualMachine`
- `futureLegalHoldInfo` field added to `OracleDataGuardGroup`
- `legallyHeldSnapshotCount` field added to `OracleDataGuardGroup`
- `futureLegalHoldInfo` field added to `OracleDatabase`
- `legallyHeldSnapshotCount` field added to `OracleDatabase`
- `futureLegalHoldInfo` field added to `OracleHost`
- `legallyHeldSnapshotCount` field added to `OracleHost`
- `futureLegalHoldInfo` field added to `OracleRac`
- `legallyHeldSnapshotCount` field added to `OracleRac`
- `futureLegalHoldInfo` field added to `PhysicalHost`
- `legallyHeldSnapshotCount` field added to `PhysicalHost`
- `futureLegalHoldInfo` field added to `PostgreSQLDatabase`
- `legallyHeldSnapshotCount` field added to `PostgreSQLDatabase`
- `futureLegalHoldInfo` field added to `PostgreSQLDbCluster`
- `legallyHeldSnapshotCount` field added to `PostgreSQLDbCluster`
- `futureLegalHoldInfo` field added to `PowerPlatformEnvironment`
- `legallyHeldSnapshotCount` field added to `PowerPlatformEnvironment`
- `futureLegalHoldInfo` field added to `ProxmoxClusterV1`
- `legallyHeldSnapshotCount` field added to `ProxmoxClusterV1`
- `futureLegalHoldInfo` field added to `ProxmoxEnvironmentV1`
- `legallyHeldSnapshotCount` field added to `ProxmoxEnvironmentV1`
- `futureLegalHoldInfo` field added to `ProxmoxNodeV1`
- `legallyHeldSnapshotCount` field added to `ProxmoxNodeV1`
- `futureLegalHoldInfo` field added to `ProxmoxVirtualMachineV1`
- `legallyHeldSnapshotCount` field added to `ProxmoxVirtualMachineV1`
- `futureLegalHoldInfo` field added to `PureStorageArrayV1`
- `legallyHeldSnapshotCount` field added to `PureStorageArrayV1`
- `futureLegalHoldInfo` field added to `PureStorageProtectionGroupV1`
- `legallyHeldSnapshotCount` field added to `PureStorageProtectionGroupV1`
- `futureLegalHoldInfo` field added to `PureStorageVolumeV1`
- `legallyHeldSnapshotCount` field added to `PureStorageVolumeV1`
- `k8sClusterWithDetails` field added to `Query`
- `workloadsProtectionDetails` field added to `Query`
- `isPreSeedEnabled` field added to `RecoveryPlanBasicInfo`
- `certificateTrustMode` field added to `RubrikManagedS3CompatibleTarget`
- `tlsCertificateId` field added to `RubrikManagedS3CompatibleTarget`
- `futureLegalHoldInfo` field added to `S3TablesIcebergCatalog`
- `legallyHeldSnapshotCount` field added to `S3TablesIcebergCatalog`
- `futureLegalHoldInfo` field added to `S3TablesIcebergNamespace`
- `legallyHeldSnapshotCount` field added to `S3TablesIcebergNamespace`
- `futureLegalHoldInfo` field added to `S3TablesIcebergTable`
- `legallyHeldSnapshotCount` field added to `S3TablesIcebergTable`
- `futureLegalHoldInfo` field added to `SalesforceObject`
- `legallyHeldSnapshotCount` field added to `SalesforceObject`
- `futureLegalHoldInfo` field added to `SalesforceOrganization`
- `legallyHeldSnapshotCount` field added to `SalesforceOrganization`
- `futureLegalHoldInfo` field added to `SapHanaDatabase`
- `legallyHeldSnapshotCount` field added to `SapHanaDatabase`
- `futureLegalHoldInfo` field added to `SapHanaSystem`
- `legallyHeldSnapshotCount` field added to `SapHanaSystem`
- `pcrGcpImagePullDetails` input field added to `SetPrivateContainerRegistryInput`
- `futureLegalHoldInfo` field added to `ShareFileset`
- `legallyHeldSnapshotCount` field added to `ShareFileset`
- `backupCopyType` input field added to `SnappablesWithLegalHoldSnapshotsInput`
- `certificateTrustMode` input field added to `UpdateS3CompatibleTargetInput`
- `tlsCertificateId` input field added to `UpdateS3CompatibleTargetInput`
- `futureLegalHoldInfo` field added to `Vcd`
- `legallyHeldSnapshotCount` field added to `Vcd`
- `futureLegalHoldInfo` field added to `VcdOrg`
- `legallyHeldSnapshotCount` field added to `VcdOrg`
- `futureLegalHoldInfo` field added to `VcdOrgVdc`
- `legallyHeldSnapshotCount` field added to `VcdOrgVdc`
- `futureLegalHoldInfo` field added to `VcdVapp`
- `legallyHeldSnapshotCount` field added to `VcdVapp`
- `futureLegalHoldInfo` field added to `VcdVimServer`
- `legallyHeldSnapshotCount` field added to `VcdVimServer`
- `futureLegalHoldInfo` field added to `VolumeGroup`
- `legallyHeldSnapshotCount` field added to `VolumeGroup`
- `futureLegalHoldInfo` field added to `VsphereComputeCluster`
- `legallyHeldSnapshotCount` field added to `VsphereComputeCluster`
- `futureLegalHoldInfo` field added to `VsphereDatacenter`
- `legallyHeldSnapshotCount` field added to `VsphereDatacenter`
- `futureLegalHoldInfo` field added to `VsphereDatastore`
- `legallyHeldSnapshotCount` field added to `VsphereDatastore`
- `futureLegalHoldInfo` field added to `VsphereDatastoreCluster`
- `legallyHeldSnapshotCount` field added to `VsphereDatastoreCluster`
- `futureLegalHoldInfo` field added to `VsphereFolder`
- `legallyHeldSnapshotCount` field added to `VsphereFolder`
- `futureLegalHoldInfo` field added to `VsphereHost`
- `legallyHeldSnapshotCount` field added to `VsphereHost`
- `futureLegalHoldInfo` field added to `VsphereNetwork`
- `legallyHeldSnapshotCount` field added to `VsphereNetwork`
- `futureLegalHoldInfo` field added to `VsphereResourcePool`
- `legallyHeldSnapshotCount` field added to `VsphereResourcePool`
- `futureLegalHoldInfo` field added to `VsphereTag`
- `legallyHeldSnapshotCount` field added to `VsphereTag`
- `futureLegalHoldInfo` field added to `VsphereTagCategory`
- `legallyHeldSnapshotCount` field added to `VsphereTagCategory`
- `futureLegalHoldInfo` field added to `VsphereVcenter`
- `legallyHeldSnapshotCount` field added to `VsphereVcenter`
- `futureLegalHoldInfo` field added to `VsphereVm`
- `legallyHeldSnapshotCount` field added to `VsphereVm`
- `futureLegalHoldInfo` field added to `WindowsCluster`
- `legallyHeldSnapshotCount` field added to `WindowsCluster`
- `futureLegalHoldInfo` field added to `WindowsFileset`
- `legallyHeldSnapshotCount` field added to `WindowsFileset`
- `jobProgressPercentage` field added to `WorkloadRecoveryInfoV2`
- Field `futureLegalHoldInfo` was added to interface ActiveDirectoryDomainDescendantType
- Field `legallyHeldSnapshotCount` was added to interface ActiveDirectoryDomainDescendantType
- Field `futureLegalHoldInfo` was added to interface ActiveDirectoryDomainPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface ActiveDirectoryDomainPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface AwsNativeAccountDescendantType
- Field `legallyHeldSnapshotCount` was added to interface AwsNativeAccountDescendantType
- Field `futureLegalHoldInfo` was added to interface AwsNativeAccountLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface AwsNativeAccountLogicalChildType
- Field `futureLegalHoldInfo` was added to interface AwsNativeHierarchyObject
- Field `legallyHeldSnapshotCount` was added to interface AwsNativeHierarchyObject
- Field `futureLegalHoldInfo` was added to interface AzureNativeHierarchyObjectType
- Field `legallyHeldSnapshotCount` was added to interface AzureNativeHierarchyObjectType
- Field `futureLegalHoldInfo` was added to interface CdmHierarchyObject
- Field `legallyHeldSnapshotCount` was added to interface CdmHierarchyObject
- Field `futureLegalHoldInfo` was added to interface CdmHierarchySnappableNew
- Field `legallyHeldSnapshotCount` was added to interface CdmHierarchySnappableNew
- Field `futureLegalHoldInfo` was added to interface CloudDirectHierarchyObject
- Field `legallyHeldSnapshotCount` was added to interface CloudDirectHierarchyObject
- Field `futureLegalHoldInfo` was added to interface CloudDirectHierarchyWorkload
- Field `legallyHeldSnapshotCount` was added to interface CloudDirectHierarchyWorkload
- Field `futureLegalHoldInfo` was added to interface CloudDirectNasNamespaceDescendantType
- Field `legallyHeldSnapshotCount` was added to interface CloudDirectNasNamespaceDescendantType
- Field `futureLegalHoldInfo` was added to interface CloudDirectNasNamespaceLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface CloudDirectNasNamespaceLogicalChildType
- Field `futureLegalHoldInfo` was added to interface CloudDirectNasSystemDescendantType
- Field `legallyHeldSnapshotCount` was added to interface CloudDirectNasSystemDescendantType
- Field `futureLegalHoldInfo` was added to interface CloudDirectNasSystemLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface CloudDirectNasSystemLogicalChildType
- Field `futureLegalHoldInfo` was added to interface Db2InstanceDescendantType
- Field `legallyHeldSnapshotCount` was added to interface Db2InstanceDescendantType
- Field `futureLegalHoldInfo` was added to interface Db2InstancePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface Db2InstancePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface ExchangeDagDescendantType
- Field `legallyHeldSnapshotCount` was added to interface ExchangeDagDescendantType
- Field `futureLegalHoldInfo` was added to interface ExchangeHostDescendantType
- Field `legallyHeldSnapshotCount` was added to interface ExchangeHostDescendantType
- Field `futureLegalHoldInfo` was added to interface ExchangeHostPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface ExchangeHostPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface ExchangeServerDescendantType
- Field `legallyHeldSnapshotCount` was added to interface ExchangeServerDescendantType
- Field `futureLegalHoldInfo` was added to interface FailoverClusterAppDescendantType
- Field `legallyHeldSnapshotCount` was added to interface FailoverClusterAppDescendantType
- Field `futureLegalHoldInfo` was added to interface FailoverClusterAppPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface FailoverClusterAppPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface FailoverClusterTopLevelDescendantType
- Field `legallyHeldSnapshotCount` was added to interface FailoverClusterTopLevelDescendantType
- Field `futureLegalHoldInfo` was added to interface FilesetTemplateDescendantType
- Field `legallyHeldSnapshotCount` was added to interface FilesetTemplateDescendantType
- Field `futureLegalHoldInfo` was added to interface FilesetTemplatePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface FilesetTemplatePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface FusionComputeClusterDescendant
- Field `legallyHeldSnapshotCount` was added to interface FusionComputeClusterDescendant
- Field `futureLegalHoldInfo` was added to interface FusionComputeClusterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface FusionComputeClusterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface FusionComputeHostDescendant
- Field `legallyHeldSnapshotCount` was added to interface FusionComputeHostDescendant
- Field `futureLegalHoldInfo` was added to interface FusionComputeHostPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface FusionComputeHostPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface FusionComputeSiteDescendant
- Field `legallyHeldSnapshotCount` was added to interface FusionComputeSiteDescendant
- Field `futureLegalHoldInfo` was added to interface FusionComputeSitePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface FusionComputeSitePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface FusionComputeVrmDescendant
- Field `legallyHeldSnapshotCount` was added to interface FusionComputeVrmDescendant
- Field `futureLegalHoldInfo` was added to interface FusionComputeVrmPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface FusionComputeVrmPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface GcpNativeHierarchyObject
- Field `legallyHeldSnapshotCount` was added to interface GcpNativeHierarchyObject
- Field `futureLegalHoldInfo` was added to interface GcpNativeProjectDescendantType
- Field `legallyHeldSnapshotCount` was added to interface GcpNativeProjectDescendantType
- Field `futureLegalHoldInfo` was added to interface GcpNativeProjectLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface GcpNativeProjectLogicalChildType
- Field `futureLegalHoldInfo` was added to interface HierarchyObject
- Field `legallyHeldSnapshotCount` was added to interface HierarchyObject
- Field `futureLegalHoldInfo` was added to interface HierarchySnappable
- Field `legallyHeldSnapshotCount` was added to interface HierarchySnappable
- Field `futureLegalHoldInfo` was added to interface HostFailoverClusterDescendantType
- Field `legallyHeldSnapshotCount` was added to interface HostFailoverClusterDescendantType
- Field `futureLegalHoldInfo` was added to interface HostFailoverClusterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface HostFailoverClusterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface HostShareDescendantType
- Field `legallyHeldSnapshotCount` was added to interface HostShareDescendantType
- Field `futureLegalHoldInfo` was added to interface HostSharePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface HostSharePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface HyperVClusterDescendantType
- Field `legallyHeldSnapshotCount` was added to interface HyperVClusterDescendantType
- Field `futureLegalHoldInfo` was added to interface HyperVClusterLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface HyperVClusterLogicalChildType
- Field `futureLegalHoldInfo` was added to interface HyperVSCVMMDescendantType
- Field `legallyHeldSnapshotCount` was added to interface HyperVSCVMMDescendantType
- Field `futureLegalHoldInfo` was added to interface HyperVSCVMMLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface HyperVSCVMMLogicalChildType
- Field `futureLegalHoldInfo` was added to interface HypervServerDescendantType
- Field `legallyHeldSnapshotCount` was added to interface HypervServerDescendantType
- Field `futureLegalHoldInfo` was added to interface HypervServerLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface HypervServerLogicalChildType
- Field `futureLegalHoldInfo` was added to interface HypervTopLevelDescendantType
- Field `legallyHeldSnapshotCount` was added to interface HypervTopLevelDescendantType
- Field `futureLegalHoldInfo` was added to interface K8sClusterDescendant
- Field `legallyHeldSnapshotCount` was added to interface K8sClusterDescendant
- Field `futureLegalHoldInfo` was added to interface KosmosHierarchyObjectType
- Field `legallyHeldSnapshotCount` was added to interface KosmosHierarchyObjectType
- Field `futureLegalHoldInfo` was added to interface KosmosLeafHierarchyObjectType
- Field `legallyHeldSnapshotCount` was added to interface KosmosLeafHierarchyObjectType
- Field `futureLegalHoldInfo` was added to interface KosmosParentHierarchyObjectDescendantType
- Field `legallyHeldSnapshotCount` was added to interface KosmosParentHierarchyObjectDescendantType
- Field `futureLegalHoldInfo` was added to interface KosmosParentHierarchyObjectPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface KosmosParentHierarchyObjectPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface KosmosParentHierarchyObjectType
- Field `legallyHeldSnapshotCount` was added to interface KosmosParentHierarchyObjectType
- Field `futureLegalHoldInfo` was added to interface KosmosSnappableHierarchyObjectType
- Field `legallyHeldSnapshotCount` was added to interface KosmosSnappableHierarchyObjectType
- Field `futureLegalHoldInfo` was added to interface KubernetesClusterDescendant
- Field `legallyHeldSnapshotCount` was added to interface KubernetesClusterDescendant
- Field `futureLegalHoldInfo` was added to interface KubernetesLabelDescendant
- Field `legallyHeldSnapshotCount` was added to interface KubernetesLabelDescendant
- Field `futureLegalHoldInfo` was added to interface KubernetesNamespaceDescendant
- Field `legallyHeldSnapshotCount` was added to interface KubernetesNamespaceDescendant
- Field `futureLegalHoldInfo` was added to interface ManagedVolumeDescendantType
- Field `legallyHeldSnapshotCount` was added to interface ManagedVolumeDescendantType
- Field `futureLegalHoldInfo` was added to interface ManagedVolumePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface ManagedVolumePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface MicrosoftGroup
- Field `legallyHeldSnapshotCount` was added to interface MicrosoftGroup
- Field `futureLegalHoldInfo` was added to interface MicrosoftMailbox
- Field `legallyHeldSnapshotCount` was added to interface MicrosoftMailbox
- Field `futureLegalHoldInfo` was added to interface MicrosoftOnedrive
- Field `legallyHeldSnapshotCount` was added to interface MicrosoftOnedrive
- Field `futureLegalHoldInfo` was added to interface MicrosoftOrg
- Field `legallyHeldSnapshotCount` was added to interface MicrosoftOrg
- Field `futureLegalHoldInfo` was added to interface MicrosoftSite
- Field `legallyHeldSnapshotCount` was added to interface MicrosoftSite
- Field `futureLegalHoldInfo` was added to interface MongoCollectionSetDescendantType
- Field `legallyHeldSnapshotCount` was added to interface MongoCollectionSetDescendantType
- Field `futureLegalHoldInfo` was added to interface MongoCollectionSetPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface MongoCollectionSetPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface MongoDatabaseDescendantType
- Field `legallyHeldSnapshotCount` was added to interface MongoDatabaseDescendantType
- Field `futureLegalHoldInfo` was added to interface MongoDatabasePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface MongoDatabasePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface MongoSourceDescendantType
- Field `legallyHeldSnapshotCount` was added to interface MongoSourceDescendantType
- Field `futureLegalHoldInfo` was added to interface MongoSourcePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface MongoSourcePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface MssqlAvailabilityGroupDescendantType
- Field `legallyHeldSnapshotCount` was added to interface MssqlAvailabilityGroupDescendantType
- Field `futureLegalHoldInfo` was added to interface MssqlAvailabilityGroupLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface MssqlAvailabilityGroupLogicalChildType
- Field `futureLegalHoldInfo` was added to interface MssqlHostDescendantType
- Field `legallyHeldSnapshotCount` was added to interface MssqlHostDescendantType
- Field `futureLegalHoldInfo` was added to interface MssqlHostPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface MssqlHostPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface MssqlInstanceDescendantType
- Field `legallyHeldSnapshotCount` was added to interface MssqlInstanceDescendantType
- Field `futureLegalHoldInfo` was added to interface MssqlInstanceLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface MssqlInstanceLogicalChildType
- Field `futureLegalHoldInfo` was added to interface MssqlTopLevelDescendantType
- Field `legallyHeldSnapshotCount` was added to interface MssqlTopLevelDescendantType
- Field `Mutation`.createRole is deprecated
- Field `Mutation`.gcpCloudAccountAddProjects is deprecated
- Field `Mutation`.gcpCloudAccountUpgradeProjects is deprecated
- Field `Mutation`.seedInitialPolicies is deprecated
- Field `Mutation`.updateRole is deprecated
- Field `futureLegalHoldInfo` was added to interface NasNamespaceDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NasNamespaceDescendantType
- Field `futureLegalHoldInfo` was added to interface NasNamespaceLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface NasNamespaceLogicalChildType
- Field `futureLegalHoldInfo` was added to interface NasShareDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NasShareDescendantType
- Field `futureLegalHoldInfo` was added to interface NasShareLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface NasShareLogicalChildType
- Field `futureLegalHoldInfo` was added to interface NasSystemDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NasSystemDescendantType
- Field `futureLegalHoldInfo` was added to interface NasSystemLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface NasSystemLogicalChildType
- Field `futureLegalHoldInfo` was added to interface NasVolumeDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NasVolumeDescendantType
- Field `futureLegalHoldInfo` was added to interface NasVolumeLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface NasVolumeLogicalChildType
- Field `futureLegalHoldInfo` was added to interface NutanixCategoryDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NutanixCategoryDescendantType
- Field `futureLegalHoldInfo` was added to interface NutanixCategoryLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface NutanixCategoryLogicalChildType
- Field `futureLegalHoldInfo` was added to interface NutanixCategoryValueDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NutanixCategoryValueDescendantType
- Field `futureLegalHoldInfo` was added to interface NutanixCategoryValueLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface NutanixCategoryValueLogicalChildType
- Field `futureLegalHoldInfo` was added to interface NutanixClusterDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NutanixClusterDescendantType
- Field `futureLegalHoldInfo` was added to interface NutanixClusterLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface NutanixClusterLogicalChildType
- Field `futureLegalHoldInfo` was added to interface NutanixPrismCentralDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NutanixPrismCentralDescendantType
- Field `futureLegalHoldInfo` was added to interface NutanixPrismCentralLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface NutanixPrismCentralLogicalChildType
- Field `futureLegalHoldInfo` was added to interface NutanixTopLevelDescendantType
- Field `legallyHeldSnapshotCount` was added to interface NutanixTopLevelDescendantType
- Field `accessMode` was added to interface O365AppObject
- Field `futureLegalHoldInfo` was added to interface O365OrgDescendant
- Field `legallyHeldSnapshotCount` was added to interface O365OrgDescendant
- Field `futureLegalHoldInfo` was added to interface O365UserDescendant
- Field `legallyHeldSnapshotCount` was added to interface O365UserDescendant
- Field `futureLegalHoldInfo` was added to interface OlvmComputeClusterDescendant
- Field `legallyHeldSnapshotCount` was added to interface OlvmComputeClusterDescendant
- Field `futureLegalHoldInfo` was added to interface OlvmComputeClusterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OlvmComputeClusterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface OlvmDatacenterDescendant
- Field `legallyHeldSnapshotCount` was added to interface OlvmDatacenterDescendant
- Field `futureLegalHoldInfo` was added to interface OlvmDatacenterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OlvmDatacenterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface OlvmManagerDescendant
- Field `legallyHeldSnapshotCount` was added to interface OlvmManagerDescendant
- Field `futureLegalHoldInfo` was added to interface OlvmManagerPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OlvmManagerPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface OlvmTagDescendant
- Field `legallyHeldSnapshotCount` was added to interface OlvmTagDescendant
- Field `futureLegalHoldInfo` was added to interface OlvmTagLogicalChild
- Field `legallyHeldSnapshotCount` was added to interface OlvmTagLogicalChild
- Field `futureLegalHoldInfo` was added to interface OpenstackAvailabilityZoneDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackAvailabilityZoneDescendantType
- Field `futureLegalHoldInfo` was added to interface OpenstackAvailabilityZonePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackAvailabilityZonePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface OpenstackDomainDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackDomainDescendantType
- Field `futureLegalHoldInfo` was added to interface OpenstackDomainLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackDomainLogicalChildType
- Field `futureLegalHoldInfo` was added to interface OpenstackEnvironmentDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackEnvironmentDescendantType
- Field `futureLegalHoldInfo` was added to interface OpenstackEnvironmentLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackEnvironmentLogicalChildType
- Field `futureLegalHoldInfo` was added to interface OpenstackEnvironmentPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackEnvironmentPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface OpenstackHostDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackHostDescendantType
- Field `futureLegalHoldInfo` was added to interface OpenstackHostPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackHostPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface OpenstackProjectDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackProjectDescendantType
- Field `futureLegalHoldInfo` was added to interface OpenstackProjectLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackProjectLogicalChildType
- Field `futureLegalHoldInfo` was added to interface OpenstackRegionDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackRegionDescendantType
- Field `futureLegalHoldInfo` was added to interface OpenstackRegionPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackRegionPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface OpenstackTagDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackTagDescendantType
- Field `futureLegalHoldInfo` was added to interface OpenstackTagLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OpenstackTagLogicalChildType
- Field `futureLegalHoldInfo` was added to interface OracleDataGuardGroupDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OracleDataGuardGroupDescendantType
- Field `futureLegalHoldInfo` was added to interface OracleDataGuardGroupLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OracleDataGuardGroupLogicalChildType
- Field `futureLegalHoldInfo` was added to interface OracleHostDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OracleHostDescendantType
- Field `futureLegalHoldInfo` was added to interface OracleHostLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OracleHostLogicalChildType
- Field `futureLegalHoldInfo` was added to interface OracleRacDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OracleRacDescendantType
- Field `futureLegalHoldInfo` was added to interface OracleRacLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface OracleRacLogicalChildType
- Field `futureLegalHoldInfo` was added to interface OracleTopLevelDescendantType
- Field `legallyHeldSnapshotCount` was added to interface OracleTopLevelDescendantType
- Field `futureLegalHoldInfo` was added to interface PhysicalHostDescendantType
- Field `legallyHeldSnapshotCount` was added to interface PhysicalHostDescendantType
- Field `futureLegalHoldInfo` was added to interface PhysicalHostPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface PhysicalHostPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface PolarisHierarchyObject
- Field `legallyHeldSnapshotCount` was added to interface PolarisHierarchyObject
- Field `futureLegalHoldInfo` was added to interface PolarisHierarchySnappable
- Field `legallyHeldSnapshotCount` was added to interface PolarisHierarchySnappable
- Input field `saasOrgIds` of type [String!] was added to input object type `PrincipalMetadataFiltersInput`
- Field `futureLegalHoldInfo` was added to interface ProxmoxClusterDescendant
- Field `legallyHeldSnapshotCount` was added to interface ProxmoxClusterDescendant
- Field `futureLegalHoldInfo` was added to interface ProxmoxClusterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface ProxmoxClusterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface ProxmoxEnvironmentDescendant
- Field `legallyHeldSnapshotCount` was added to interface ProxmoxEnvironmentDescendant
- Field `futureLegalHoldInfo` was added to interface ProxmoxEnvironmentPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface ProxmoxEnvironmentPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface ProxmoxNodeDescendant
- Field `legallyHeldSnapshotCount` was added to interface ProxmoxNodeDescendant
- Field `futureLegalHoldInfo` was added to interface ProxmoxNodePhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface ProxmoxNodePhysicalChildType
- Field `futureLegalHoldInfo` was added to interface PureStorageArrayDescendantV1
- Field `legallyHeldSnapshotCount` was added to interface PureStorageArrayDescendantV1
- Field `futureLegalHoldInfo` was added to interface PureStorageArrayLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface PureStorageArrayLogicalChildType
- Field `Query`.accountId is deprecated
- Field `Query`.allPendingActions is deprecated
- Field `Query`.investigationCsvDownloadLink is deprecated
- Field `Query`.pendingAction is deprecated
- Type for argument timelineDate on field `Query.principalDetails` changed from `String`! to `String`
- Type for argument timelineDate on field `Query.principalSummaries` changed from `String`! to `String`
- Field `futureLegalHoldInfo` was added to interface SaasAppsOrganization
- Field `legallyHeldSnapshotCount` was added to interface SaasAppsOrganization
- Field `futureLegalHoldInfo` was added to interface SapHanaSystemDescendantType
- Field `legallyHeldSnapshotCount` was added to interface SapHanaSystemDescendantType
- Field `futureLegalHoldInfo` was added to interface SapHanaSystemPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface SapHanaSystemPhysicalChildType
- Input field `legalHoldStateFilter` of type [LegalHoldStateFilterValue!] was added to input object type `SnappablesWithLegalHoldSnapshotsInput`
- Field `futureLegalHoldInfo` was added to interface VcdCatalogDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VcdCatalogDescendantType
- Field `futureLegalHoldInfo` was added to interface VcdCatalogLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VcdCatalogLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VcdDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VcdDescendantType
- Field `futureLegalHoldInfo` was added to interface VcdLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VcdLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VcdOrgDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VcdOrgDescendantType
- Field `futureLegalHoldInfo` was added to interface VcdOrgLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VcdOrgLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VcdOrgVdcDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VcdOrgVdcDescendantType
- Field `futureLegalHoldInfo` was added to interface VcdOrgVdcLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VcdOrgVdcLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VcdTopLevelDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VcdTopLevelDescendantType
- Field `futureLegalHoldInfo` was added to interface VcdVappDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VcdVappDescendantType
- Field `futureLegalHoldInfo` was added to interface VcdVappLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VcdVappLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereComputeClusterDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereComputeClusterDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereComputeClusterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereComputeClusterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereContentLibraryDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereContentLibraryDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereContentLibraryLibraryChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereContentLibraryLibraryChildType
- Field `futureLegalHoldInfo` was added to interface VsphereDatacenterDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereDatacenterDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereDatacenterFolderDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereDatacenterFolderDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereDatacenterFolderLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereDatacenterFolderLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereDatacenterFolderPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereDatacenterFolderPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereDatacenterLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereDatacenterLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereDatacenterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereDatacenterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereDatastoreClusterDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereDatastoreClusterDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereDatastoreClusterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereDatastoreClusterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereFolderDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereFolderDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereFolderLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereFolderLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereHostDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereHostDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereHostPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereHostPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereResourcePoolDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereResourcePoolDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereResourcePoolPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereResourcePoolPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereTagCategoryDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereTagCategoryDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereTagCategoryTagChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereTagCategoryTagChildType
- Field `futureLegalHoldInfo` was added to interface VsphereTagDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereTagDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereTagTagChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereTagTagChildType
- Field `futureLegalHoldInfo` was added to interface VsphereVcenterDescendantType
- Field `legallyHeldSnapshotCount` was added to interface VsphereVcenterDescendantType
- Field `futureLegalHoldInfo` was added to interface VsphereVcenterLibraryChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereVcenterLibraryChildType
- Field `futureLegalHoldInfo` was added to interface VsphereVcenterLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereVcenterLogicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereVcenterPhysicalChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereVcenterPhysicalChildType
- Field `futureLegalHoldInfo` was added to interface VsphereVcenterTagChildType
- Field `legallyHeldSnapshotCount` was added to interface VsphereVcenterTagChildType
- Field `futureLegalHoldInfo` was added to interface WindowsClusterDescendantType
- Field `legallyHeldSnapshotCount` was added to interface WindowsClusterDescendantType
- Field `futureLegalHoldInfo` was added to interface WindowsClusterLogicalChildType
- Field `legallyHeldSnapshotCount` was added to interface WindowsClusterLogicalChildType

## September 14, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "7 types removed"

    - `AddMosaicStoreInput`
    - `DeleteMosaicStoreInput`
    - `ModifyMosaicStoreInput`
    - `MosaicAddStoreRequestInput`
    - `MosaicAddStoreRequestStoreType`
    - `MosaicAsyncResponse`
    - `MosaicModifyStoreRequestInput`

??? note "3 fields removed from `Mutation`"

    - `addMosaicStore`
    - `deleteMosaicStore`
    - `updateMosaicStore`

- `SCRIPT_REPORTS` enum value removed from enum `ReportCategory`
- Input field `RegistryPatternSpecInputType.keyPattern` changed type from `String`! to `String`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `Query.browseSnapshotFileConnection`
- Argument last: Int added to field `Query.browseSnapshotFileConnection`
- Argument before: String added to field `Query.microsoftSites`
- Argument last: Int added to field `Query.microsoftSites`
- Argument policyRules: [TprPolicyRuleInput!] added to field `Query.tprRulesMap`
- Argument policyScope: TprPolicyScope added to field `Query.tprRulesMap`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `CLUSTER_MANAGEMENT_TYPE` enum value added to enum `HierarchyFilterField`
- `PERSONAL_ACCESS_TOKEN_CONFIG_SYNC` enum value added to enum `PendingActionSubGroupTypeEnum`
- `ARC_VM_EXPORT` enum value added to enum `PermissionsGroup`
- `CUSTOM_REPORTS` enum value added to enum `ReportCategory`
- `SCALITY_RING` enum value added to enum `S3CompatibleSubType`
??? note "3 enum values added to enum `TprRule`"

    - `RESTORE_AD_DOMAIN_CONTROLLER`
    - `RESTORE_AD_FOREST`
    - `RESTORE_AD_OBJECTS`

- `MARIADB_INSTANCE` enum value added to enum `UserAuditObjectTypeEnum`
- `kosmosTopologyStateId` field added to `AddMysqldbInstanceResponse`
??? note "23 types added"

    - `AzureCosmosNosqlAccount`
    - `AzureCosmosNosqlContainer`
    - `AzureCosmosNosqlDatabase`
    - `AzureCosmosNosqlNetworkAccessMode`
    - `AzureCosmosNosqlThroughputMode`
    - `AzureCosmosNosqlThroughputScope`
    - `CdmApiOperation`
    - `ClusterManagementType`
    - `DeleteSnapshotsOfObjectsInput`
    - `K8sWorkloadComponentSummary`
    - `M365RecoveryOptionsInput`
    - `OpenstackAvailabilityZone`
    - `OpenstackDomain`
    - `OpenstackEnvironment`
    - `OpenstackHost`
    - `OpenstackImage`
    - `OpenstackImageVisibilityType`
    - `OpenstackProject`
    - `OpenstackRegion`
    - `ProtectedAction`
    - `ProxmoxVmSubObject`
    - `RegistryHiveRoot`
    - `RegistryValueType`

- `azureCosmosNosqlContainerCount` field added to `AzureNativeResourceGroup`
- `managementType` field added to `Cluster`
- `description` field added to `CustomReportInfo`
- `hasExocomputeLambdaRole` field added to `FeaturePermission`
- `cloudAccountName` field added to `HarmfulLifecyclePolicy`
??? note "21 fields added to `K8sClusterSummary`"

    - `backupSubnetCidr`
    - `dataPathTransport`
    - `dbServiceAccountInfo`
    - `effectiveSlaId`
    - `effectiveSlaSource`
    - `effectiveSlaType`
    - `helmStatus`
    - `helmVersion`
    - `isDbProtectionEnabled`
    - `k8SVersion`
    - `kubevirtVersion`
    - `kuprServerProxyPodMultusIp`
    - `loadbalancerIpDns`
    - `nadName`
    - `nadNamespace`
    - `namespaceCount`
    - `numLabels`
    - `numProtectionSets`
    - `numVms`
    - `port`
    - `workloads`

- `restoreOrderTimeoutPolicy` input field added to `K8sExportParametersInput`
- `restoreOrderTimeoutPolicy` input field added to `K8sRestoreParametersInput`
- `deleteSnapshotsOfObjects` field added to `Mutation`
- `nfsAuthMode` input field added to `NasSystemRegisterInput`
- `smbAuthMode` input field added to `NasSystemRegisterInput`
- `nfsAuthMode` input field added to `NasSystemUpdateInput`
- `smbAuthMode` input field added to `NasSystemUpdateInput`
- `kosmosTopologyStateId` field added to `PatchMysqldbInstanceResponse`
??? note "4 input fields added to `PostgresRestoreSettingsInput`"

    - `customRestartScriptFile`
    - `customStartScriptFile`
    - `customStopScriptFile`
    - `shouldUseCustomRestartScript`

??? note "5 fields added to `ProxmoxStorageDomain`"

    - `content`
    - `isActive`
    - `isEnabled`
    - `isShared`
    - `storageType`

??? note "3 fields added to `RegistryPatternSpec`"

    - `hiveRoot`
    - `keyPath`
    - `valueTypeList`

- `hiveRoot` input field added to `RegistryPatternSpecInputType`
- `keyPath` input field added to `RegistryPatternSpecInputType`
- `m365RecoveryOptions` input field added to `RestoreAzureAdObjectsWithPasswordsInput`
- `proxmoxVmSubObj` field added to `SnapshotSubObj`
- `protectedActions` field added to `TprPolicyDetail`
- `protectedActions` field added to `TprRulesMap`
- `nfsAuthMode` input field added to `UpdateNasNamespaceInputInput`
- `smbAuthMode` input field added to `UpdateNasNamespaceInputInput`
- Field `rscNativeObjectPendingSla` was added to interface AwsNativeHierarchyObject
- Field `rscPendingObjectPauseAssignment` was added to interface AwsNativeHierarchyObject
- Input field `valueTypeList` of type [RegistryValueType!] was added to input object type `RegistryPatternSpecInputType`

## September 07, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `PARTIALLY_SUCCEEDED` enum value removed from enum `WorkloadRecoveryStatusV2`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `CloudDirectNasBucket.childBuckets`
- Argument last: Int added to field `CloudDirectNasBucket.childBuckets`
- Argument before: String added to field `CloudDirectNasShare.childShares`
- Argument last: Int added to field `CloudDirectNasShare.childShares`
- Argument before: String added to field `ExchangeDag.descendantConnection`
- Argument last: Int added to field `ExchangeDag.descendantConnection`
- Argument before: String added to field `ExchangeHost.descendantConnection`
- Argument last: Int added to field `ExchangeHost.descendantConnection`
- Argument before: String added to field `ExchangeHost.physicalChildConnection`
- Argument last: Int added to field `ExchangeHost.physicalChildConnection`
- Argument before: String added to field `ExchangeServer.descendantConnection`
- Argument last: Int added to field `ExchangeServer.descendantConnection`
- Argument before: String added to field `KubernetesCluster.descendantConnection`
- Argument last: Int added to field `KubernetesCluster.descendantConnection`
- Argument before: String added to field `KubernetesCluster.k8sDescendantProtectionSets`
- Argument last: Int added to field `KubernetesCluster.k8sDescendantProtectionSets`
- Argument before: String added to field `KubernetesCluster.k8sDescendantVirtualMachines`
- Argument last: Int added to field `KubernetesCluster.k8sDescendantVirtualMachines`
- Argument before: String added to field `KubernetesNamespaceType.descendantConnection`
- Argument last: Int added to field `KubernetesNamespaceType.descendantConnection`
- Argument before: String added to field `KubernetesNamespaceType.kubernetesDescendantVirtualMachines`
- Argument last: Int added to field `KubernetesNamespaceType.kubernetesDescendantVirtualMachines`
- Argument before: String added to field `KubernetesVirtualMachine.k8sVirtualMachineDisks`
- Argument last: Int added to field `KubernetesVirtualMachine.k8sVirtualMachineDisks`
- Argument input: O365SaaSSetupKickoffInput added to field `Mutation.o365SaaSSetupKickoff`
- MysqldbInstance object implements CdmHierarchySnappableNew interface
- PostgreSQLDbCluster object implements CdmHierarchySnappableNew interface
- Argument before: String added to field `Query.cloudDirectNasBuckets`
- Argument last: Int added to field `Query.cloudDirectNasBuckets`
- Argument before: String added to field `Query.cloudDirectNasNamespaces`
- Argument last: Int added to field `Query.cloudDirectNasNamespaces`
- Argument before: String added to field `Query.cloudDirectNasShares`
- Argument last: Int added to field `Query.cloudDirectNasShares`
- Argument before: String added to field `Query.cloudDirectNasSystems`
- Argument last: Int added to field `Query.cloudDirectNasSystems`
- Argument before: String added to field `Query.fusionComputeClusters`
- Argument last: Int added to field `Query.fusionComputeClusters`
- Argument before: String added to field `Query.fusionComputeClustersAndHosts`
- Argument last: Int added to field `Query.fusionComputeClustersAndHosts`
- Argument before: String added to field `Query.fusionComputeDatastores`
- Argument last: Int added to field `Query.fusionComputeDatastores`
- Argument before: String added to field `Query.fusionComputeHosts`
- Argument last: Int added to field `Query.fusionComputeHosts`
- Argument before: String added to field `Query.fusionComputeNetworks`
- Argument last: Int added to field `Query.fusionComputeNetworks`
- Argument before: String added to field `Query.fusionComputeRecoverableClustersAndHosts`
- Argument last: Int added to field `Query.fusionComputeRecoverableClustersAndHosts`
- Argument before: String added to field `Query.fusionComputeRecoverableDatastores`
- Argument last: Int added to field `Query.fusionComputeRecoverableDatastores`
- Argument before: String added to field `Query.fusionComputeRecoverableNetworks`
- Argument last: Int added to field `Query.fusionComputeRecoverableNetworks`
- Argument before: String added to field `Query.fusionComputeSites`
- Argument last: Int added to field `Query.fusionComputeSites`
- Argument before: String added to field `Query.fusionComputeVirtualMachines`
- Argument last: Int added to field `Query.fusionComputeVirtualMachines`
- Argument before: String added to field `Query.fusionComputeVrms`
- Argument last: Int added to field `Query.fusionComputeVrms`
- Default value for argument hostname on field `Query.isSfdcReachable` changed from rubrik.force.com to rubrikinc.my.site.com
- Input field `SupportPortalLoginInput.hostname` default value changed from rubrik.force.com to rubrikinc.my.site.com
- Enum value AzureAdRelationshipEnumType.SSO_POLICY_EXTENSION was deprecated with reason The SSO Policy Extension relationship has been removed.
- Enum value AzureAdReverseRelationshipType.EXTENDED_SSO_POLICY was deprecated with reason The SsoPolicyExtension relationship has been removed.

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `ORACLE_FAILOVER_CLUSTER` enum value added to enum `ActivityObjectTypeEnum`
- `ORACLE_FAILOVER_SERVICE` enum value added to enum `ActivityObjectTypeEnum`
- `PRE_SEEDING` enum value added to enum `ActivityTypeEnum`
- `ORACLE_FAILOVER_CLUSTER` enum value added to enum `AuditObjectType`
- `ORACLE_FAILOVER_SERVICE` enum value added to enum `AuditObjectType`
??? note "17 enum values added to enum `AwsCloudExternalArtifact`"

    - `AWS_KMS_KEY_SHARING_ROLE_ARN`
    - `CCES_BAAS_ROLE_ARN`
    - `CLOUDACCOUNTS_ROLE_ARN`
    - `CLOUD_COST_REPORT_ROLE_ARN`
    - `CLOUD_DISCOVERY_ROLE_ARN`
    - `CLOUD_NATIVE_ARCHIVAL_ROLE_ARN`
    - `CLOUD_NATIVE_CONFIG_PROTECTION_ROLE_ARN`
    - `CLOUD_NATIVE_DYNAMODB_PROTECTION_ROLE_ARN`
    - `CLOUD_NATIVE_PROTECTION_ROLE_ARN`
    - `CLOUD_NATIVE_S3_PROTECTION_ROLE_ARN`
    - `CLOUD_NATIVE_UEM_KEY_MANAGEMENT_ROLE_ARN`
    - `CRITICAL_RESOURCE_PROTECTION_ROLE_ARN`
    - `DATA_CENTER_ROLE_BASED_ARCHIVAL_ROLE_ARN`
    - `EXOCOMPUTE_ROLE_ARN`
    - `KUBERNETES_PROTECTION_ROLE_ARN`
    - `RDS_PROTECTION_ROLE_ARN`
    - `SERVERS_AND_APPS_ROLE_ARN`

- `AZURE_DEVOPS_ARTIFACTS_PROTECTION` enum value added to enum `CloudAccountFeature`
- `ORACLE_FAILOVER_CLUSTER` enum value added to enum `EventObjectType`
- `ORACLE_FAILOVER_SERVICE` enum value added to enum `EventObjectType`
- `PRE_SEEDING` enum value added to enum `EventType`
- `CONFLUENCE_SPACE_TYPE` enum value added to enum `HierarchyFilterField`
- `EXCHANGE_SERVER_HOST_NAME` enum value added to enum `HierarchySortByField`
- `CDM_USER_REPORT` enum value added to enum `PolarisReportViewType`
- `END_TIME` enum value added to enum `RecoverySortType`
- `RECOVERY_PLAN` enum value added to enum `RecoverySortType`
- `CDM_USER_ALL_TABLE` enum value added to enum `TableViewType`
- `ASSIGN_COPY_SCHEDULE` enum value added to enum `TprRule`
- `MANAGE_COPY_SCHEDULE` enum value added to enum `TprRule`
- `forestRootDomainSid` field added to `ActiveDirectoryDomainController`
??? note "84 types added"

    - `ArchivedRecordCriteria`
    - `AzureNativeResourceGroupBase`
    - `CloudAccountEnabledFeature`
    - `DownloadSalesforceArchivedRecordsInput`
    - `DownloadSalesforceArchivedRecordsReply`
    - `EntraIdEventHubPermissionsStatus`
    - `ExportExchangeDatabaseInput`
    - `ExportExchangeDbJobConfigInput`
    - `GithubSlaConfig`
    - `GithubSlaConfigInput`
    - `KubernetesLabel`
    - `KubernetesLabelDescendantConnection`
    - `KubernetesLabelDescendantEdge`
    - `M365AccessMode`
    - `MssqlLogShippingApplyLogsInput`
    - `O365SaaSSetupKickoffInput`
    - `OlvmBackupScript`
    - `OlvmBackupScriptFailureHandling`
    - `OlvmComputeClusterDescendant`
    - `OlvmComputeClusterDescendantConnection`
    - `OlvmComputeClusterDescendantEdge`
    - `OlvmComputeClusterPhysicalChildType`
    - `OlvmComputeClusterPhysicalChildTypeConnection`
    - `OlvmComputeClusterPhysicalChildTypeEdge`
    - `OlvmComputeClusterV1`
    - `OlvmDatacenterDescendant`
    - `OlvmDatacenterDescendantConnection`
    - `OlvmDatacenterDescendantEdge`
    - `OlvmDatacenterPhysicalChildType`
    - `OlvmDatacenterPhysicalChildTypeConnection`
    - `OlvmDatacenterPhysicalChildTypeEdge`
    - `OlvmDatacenterV1`
    - `OlvmManagerDescendant`
    - `OlvmManagerDescendantConnection`
    - `OlvmManagerDescendantEdge`
    - `OlvmManagerPhysicalChildType`
    - `OlvmManagerPhysicalChildTypeConnection`
    - `OlvmManagerPhysicalChildTypeEdge`
    - `OlvmManagerV1`
    - `OlvmSnapshotConsistencyMandate`
    - `OlvmTagDescendant`
    - `OlvmTagDescendantConnection`
    - `OlvmTagDescendantEdge`
    - `OlvmTagLogicalChild`
    - `OlvmTagLogicalChildConnection`
    - `OlvmTagLogicalChildEdge`
    - `OlvmTagV1`
    - `OlvmVirtualMachineV1`
    - `ProxmoxClusterDescendant`
    - `ProxmoxClusterDescendantConnection`
    - `ProxmoxClusterDescendantEdge`
    - `ProxmoxClusterPhysicalChildType`
    - `ProxmoxClusterPhysicalChildTypeConnection`
    - `ProxmoxClusterPhysicalChildTypeEdge`
    - `ProxmoxClusterV1`
    - `ProxmoxEnvironmentDescendant`
    - `ProxmoxEnvironmentDescendantConnection`
    - `ProxmoxEnvironmentDescendantEdge`
    - `ProxmoxEnvironmentPhysicalChildType`
    - `ProxmoxEnvironmentPhysicalChildTypeConnection`
    - `ProxmoxEnvironmentPhysicalChildTypeEdge`
    - `ProxmoxEnvironmentV1`
    - `ProxmoxNodeDescendant`
    - `ProxmoxNodeDescendantConnection`
    - `ProxmoxNodeDescendantEdge`
    - `ProxmoxNodePhysicalChildType`
    - `ProxmoxNodePhysicalChildTypeConnection`
    - `ProxmoxNodePhysicalChildTypeEdge`
    - `ProxmoxNodeV1`
    - `ProxmoxStorageDomain`
    - `ProxmoxVirtualMachineV1`
    - `RecoveryPlanBasicInfoConnection`
    - `RecoveryPlanBasicInfoEdge`
    - `RecoveryPlanSortParamInput`
    - `RecoveryPlanSortType`
    - `SalesforceArchivalCascadeNodeInput`
    - `SalesforceRelationshipType`
    - `StartMssqlLogShippingApplyLogsJobInput`
    - `StartSalesforceArchivalJobInput`
    - `StartSalesforceArchivalJobReply`
    - `StartSalesforceObjectsUnarchiveInput`
    - `StartSalesforceObjectsUnarchiveReply`
    - `UnarchiveObjectInfo`
    - `UnarchiveRecordsInfo`

- `isInfrastructureAlertsEnabled` field added to `AwsNativeDynamoDbTable`
- `isInfrastructureAlertsEnabled` field added to `AwsNativeRdsInstance`
- `eventHubPermissionsStatus` field added to `AzureAdDirectory`
- `isRubrikManagedApp` field added to `AzureAdDirectory`
- `accessMode` input field added to `CreateO365AppKickoffInput`
- `isJitElevated` input field added to `CreateViolationRemediationInput`
- `hasExocomputeLambdaRole` field added to `FeatureDetail`
- `isProtectionOnboarded` field added to `GcpCloudSqlInstance`
- `enabledFeatures` field added to `GcpNativeProject`
- `legalHoldInfo` field added to `LegalHoldSnapshotDetail`
- `databaseIds` field added to `MariadbInstanceAppMetadata`
??? note "5 fields added to `Mutation`"

    - `downloadSalesforceArchivedRecords`
    - `exportExchangeDatabase`
    - `startMssqlLogShippingApplyLogsJob`
    - `startSalesforceArchivalJob`
    - `startSalesforceObjectsUnarchive`

- `githubSlaConfig` field added to `ObjectSpecificConfigs`
- `githubSlaConfigInput` input field added to `ObjectSpecificConfigsInput`
- `recoveryPlansBasicInfo` field added to `Query`
- `isJitElevated` input field added to `RemediationDetailsInput`
- `isIpv4ManualDiscoveryMode` input field added to `ReplaceClusterNodeInput`
- `isLssSupported` field added to `SapHanaSystemInformation`
- `recoveryPurpose` field added to `VolumeGroupLiveMount`
- `workloadRecoveryOutcome` field added to `WorkloadRecoveryInfoV2`
- Field `newestIndexedSnapshot` was added to interface AzureNativeHierarchyObjectType
- Field `newestSnapshot` was added to interface AzureNativeHierarchyObjectType
- Field `oldestSnapshot` was added to interface AzureNativeHierarchyObjectType
- Field `onDemandSnapshotCount` was added to interface AzureNativeHierarchyObjectType
- Field `rscNativeObjectPendingSla` was added to interface AzureNativeHierarchyObjectType
- Field `rscPendingObjectPauseAssignment` was added to interface AzureNativeHierarchyObjectType
- Field `snapshotConnection` was added to interface AzureNativeHierarchyObjectType
- Field `snapshotGroupByConnection` was added to interface AzureNativeHierarchyObjectType
- Field `snapshotGroupByNewConnection` was added to interface AzureNativeHierarchyObjectType
- Field `workloadSnapshotConnection` was added to interface AzureNativeHierarchyObjectType
- Field `Mutation`.setMissingClusterStatus is deprecated
- Field `Query`.allMissingClusters is deprecated

## August 31, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "10 types removed"

    - `MariadbDatabase`
    - `MariadbDatabaseMetadata`
    - `MariadbDatabaseProtectionState`
    - `MariadbInstance`
    - `MariadbInstanceAdvancedConfig`
    - `MariadbInstanceAuthenticationType`
    - `MariadbInstanceDetails`
    - `MariadbInstanceMetadata`
    - `MariadbInstanceSslConfig`
    - `MariadbInstanceStatus`

- Field `MongoSource`.dataHosts changed type from `PhysicalHostConnection`! to `MongoDataHostsConnection`!
- Input field `StartExportRdsInstanceJobInput.dbInstanceClass` changed type from `AwsNativeRdsDbInstanceClass`! to `AwsNativeRdsDbInstanceClass`
- Input field `StartExportRdsInstanceJobInput.dbInstanceName` changed type from `String`! to `String`
- Input field `StartExportRdsInstanceJobInput.isMultiAz` changed type from `Boolean`! to `Boolean`
- Input field `StartExportRdsInstanceJobInput.isPubliclyAccessible` changed type from `Boolean`! to `Boolean`
- Input field `StartExportRdsInstanceJobInput.port` changed type from `Long`! to `Long`
- Input field `StartExportRdsInstanceJobInput.shouldExportTags` changed type from `Boolean`! to `Boolean`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `MssqlDatabase.liveMounts`
- Argument last: Int added to field `MssqlDatabase.liveMounts`
- Argument authorizedOperationFilter: Operation added to field `Query.azureSqlDatabaseServers`
- Argument authorizedOperationFilter: Operation added to field `Query.azureSqlManagedInstanceServers`
- Argument before: String added to field `Query.browseO365TeamConvChannels`
- Argument last: Int added to field `Query.browseO365TeamConvChannels`
- Argument before: String added to field `Query.browseSharepointDrive`
- Argument last: Int added to field `Query.browseSharepointDrive`
- Argument before: String added to field `Query.browseSharepointList`
- Argument last: Int added to field `Query.browseSharepointList`
- Argument before: String added to field `Query.browseTeamsChannels`
- Argument last: Int added to field `Query.browseTeamsChannels`
- Argument before: String added to field `Query.browseTeamsDrive`
- Argument last: Int added to field `Query.browseTeamsDrive`
- Argument before: String added to field `Query.configuredGroupMembers`
- Argument last: Int added to field `Query.configuredGroupMembers`
- Argument before: String added to field `Query.filesetTemplates`
- Argument last: Int added to field `Query.filesetTemplates`
- Argument before: String added to field `Query.hostShares`
- Argument last: Int added to field `Query.hostShares`
- Argument feature: CloudAccountFeature (with default value) added to field `Query.isAwsS3BucketNameAvailable`
- Argument operationMode: M365DashboardOperationMode added to field `Query.m365OnboardingModeBackupStats`
- Argument tunnelFilter: NodeTunnelFilter added to field `Query.nodeTunnelStatuses`
- Argument before: String added to field `Query.physicalHosts`
- Argument last: Int added to field `Query.physicalHosts`
- Argument before: String added to field `Query.pureStorageArraysV1`
- Argument last: Int added to field `Query.pureStorageArraysV1`
- Argument before: String added to field `Query.pureStorageProtectionGroupsV1`
- Argument last: Int added to field `Query.pureStorageProtectionGroupsV1`
- Argument before: String added to field `Query.pureStorageVolumesV1`
- Argument last: Int added to field `Query.pureStorageVolumesV1`
- Input field `RemoveClusterNodesInput.nodeIds` default value changed from [] to undefined
- Input field `RemoveNodeForReplacementInput.nodeIds` default value changed from [] to undefined
- Input field `StartExportRdsInstanceJobInput.dbInstanceClass` default value changed from undefined to `UNKNOWN`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "13 enum values added to enum `ActivityObjectTypeEnum`"

    - `AGENT_CLOUD_MCP_SERVER`
    - `AZURE_COSMOS_NOSQL_ACCOUNT`
    - `AZURE_COSMOS_NOSQL_CONTAINER`
    - `AZURE_COSMOS_NOSQL_DATABASE`
    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

??? note "12 enum values added to enum `AuditObjectType`"

    - `AZURE_COSMOS_NOSQL_ACCOUNT`
    - `AZURE_COSMOS_NOSQL_CONTAINER`
    - `AZURE_COSMOS_NOSQL_DATABASE`
    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

??? note "13 enum values added to enum `EventObjectType`"

    - `AGENT_CLOUD_MCP_SERVER`
    - `AZURE_COSMOS_NOSQL_ACCOUNT`
    - `AZURE_COSMOS_NOSQL_CONTAINER`
    - `AZURE_COSMOS_NOSQL_DATABASE`
    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

- `AD_REPORT` enum value added to enum `FileTypeEnumType`
??? note "4 enum values added to enum `HierarchyFilterField`"

    - `AZURE_COSMOS_NOSQL_CONTAINER_ACCOUNT_NAME`
    - `AZURE_COSMOS_NOSQL_CONTAINER_CONTINUOUS_BACKUP_ENABLED`
    - `AZURE_COSMOS_NOSQL_CONTAINER_DATABASE_NAME`
    - `AZURE_COSMOS_NOSQL_CONTAINER_NAME_OR_NATIVE_ID`

??? note "12 enum values added to enum `HierarchyObjectTypeEnum`"

    - `AZURE_COSMOS_NOSQL_ACCOUNT`
    - `AZURE_COSMOS_NOSQL_CONTAINER`
    - `AZURE_COSMOS_NOSQL_DATABASE`
    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

- `AZURE_COSMOS_NOSQL_CONTAINER_ACCOUNT_NAME` enum value added to enum `HierarchySortByField`
- `AZURE_COSMOS_NOSQL_CONTAINER_DATABASE_NAME` enum value added to enum `HierarchySortByField`
- `HVM_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
??? note "12 enum values added to enum `ManagedObjectType`"

    - `AZURE_COSMOS_NOSQL_ACCOUNT`
    - `AZURE_COSMOS_NOSQL_CONTAINER`
    - `AZURE_COSMOS_NOSQL_DATABASE`
    - `HVM_CLOUD`
    - `HVM_CLUSTER`
    - `HVM_DATASTORE`
    - `HVM_GROUP`
    - `HVM_HOST`
    - `HVM_INSTANCE`
    - `HVM_MANAGER`
    - `HVM_NETWORK`
    - `HVM_VIRTUAL_MACHINE`

- `AZURE_COSMOS_NOSQL_CONTAINER` enum value added to enum `ObjectTypeEnum`
- `HVM_VIRTUAL_MACHINE` enum value added to enum `ObjectTypeEnum`
- `HVM_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `PING_FEDERATE_CLUSTER` enum value added to enum `UserAuditObjectTypeEnum`
??? note "5 enum values added to enum `WorkloadLevelHierarchy`"

    - `ANTHROPIC_CHILD_ORG_SETTINGS`
    - `ANTHROPIC_DEVICE`
    - `ANTHROPIC_ORG_SETTINGS`
    - `ANTHROPIC_USER_CLAUDE_CHAT`
    - `AZURE_COSMOS_NOSQL_CONTAINER`

- `PARTIALLY_SUCCEEDED` enum value added to enum `WorkloadRecoveryStatusV2`
- `prioritizedOnboardingSpec` input field added to `AddO365OrgInput`
??? note "57 types added"

    - `AnthropicOrg`
    - `AzureDevOpsProjectMissingPermission`
    - `EncryptedFileRecoverySpecInput`
    - `EntraIdLinkedServicePrincipal`
    - `GetImageClassificationClusterConfigsReply`
    - `HypervisorSlaDomainInfo`
    - `HypervisorVirtualMachine`
    - `HypervisorVirtualMachineDetails`
    - `HypervisorVirtualMachineV1`
    - `ImageClassificationClusterConfig`
    - `M365AccessRecoveryConfig`
    - `M365AccessRecoveryState`
    - `MongoDataHostsConnection`
    - `MysqldbPerReplicaRestoreSettingsInput`
    - `NodeTunnelFilter`
    - `O365SetupOperationMode`
    - `OpenstackAvailabilityZoneDescendantType`
    - `OpenstackAvailabilityZonePhysicalChildType`
    - `OpenstackDomainDescendantType`
    - `OpenstackDomainLogicalChildType`
    - `OpenstackEnvironmentDescendantType`
    - `OpenstackEnvironmentLogicalChildType`
    - `OpenstackEnvironmentPhysicalChildType`
    - `OpenstackHostDescendantType`
    - `OpenstackHostPhysicalChildType`
    - `OpenstackNetworkTags`
    - `OpenstackProjectDescendantType`
    - `OpenstackProjectLogicalChildType`
    - `OpenstackRegionDescendantType`
    - `OpenstackRegionPhysicalChildType`
    - `OpenstackTag`
    - `OpenstackTagDescendantType`
    - `OpenstackTagLogicalChildType`
    - `OpenstackVirtualMachine`
    - `OpenstackVmAgentStatus`
    - `PrioritizedOnboardingSpec`
    - `ProxmoxVirtualMachineDetails`
    - `QuarantinedFileRecoverySpecInput`
    - `RscpUpgradeMode`
    - `RscpUpgradeStatus`
    - `SailPointIntegrationConfig`
    - `SailPointIntegrationConfigInput`
    - `SailPointStatus`
    - `SailPointStatusCode`
    - `SailPointStatusInput`
    - `SlaAssignmentType`
    - `SsoRecoveryOptionInput`
    - `SsoSigningCertConfigInput`
    - `StartRscpPackageDownloadInput`
    - `StartRscpPackageDownloadReply`
    - `StartRscpUpgradeInput`
    - `StartRscpUpgradeReply`
    - `SurgicalRecoveryConfigInput`
    - `UpdateImageClassificationConfigInput`
    - `UpdateImageClassificationConfigReply`
    - `UpgradeTargetType`
    - `VirtualMachinesOneof`

- `linkedServicePrincipal` field added to `AzureAdApplication`
- `m365AccessRecoveryState` field added to `AzureAdDirectory`
- `hasSigningCert` field added to `AzureAdServicePrincipal`
- `isMissingDeveloperCollaborationAccess` field added to `AzureDevOpsProject`
- `isSupportTunnelEnabled` input field added to `ClusterFilterInput`
- `workloadId` input field added to `CompleteAzureCloudAccountOauthInput`
- `targetType` input field added to `CompleteUploadSessionInput`
- `shouldAllowSwitchToBackfillOnboardingMode` field added to `ComplianceState`
- `targetType` input field added to `ConfirmPartUploadInput`
- `tunnelEnabledClusters` field added to `CountClustersReply`
- `maxTimeTravelHours` field added to `GcpBigQueryDataset`
- `targetType` input field added to `GeneratePresignedUrlForDownloadInput`
- `targetType` input field added to `GeneratePresignedUrlForPartUploadInput`
- `memoryMb` field added to `HypervAppMetadata`
- `numVirtualCpus` field added to `HypervAppMetadata`
- `targetType` input field added to `InitializeUploadSessionInput`
- `sailPoint` field added to `IntegrationConfig`
- `sailPoint` input field added to `IntegrationConfigInput`
- `targetType` input field added to `ListAllUploadRecordsInput`
- `prioritizedOnboardingDays` field added to `M365ProductOperationMode`
??? note "3 fields added to `Mutation`"

    - `startRscpPackageDownload`
    - `startRscpUpgrade`
    - `updateImageClassificationConfig`

- `backupSource` field added to `MysqldbInstanceAppMetadata`
- `assetId` field added to `NodeStatus`
- `nodeIp` field added to `NodeTunnelStatus`
- `prioritizedOnboardingSpec` input field added to `O365SaasSetupCompleteInput`
- `ssoRecoveryOption` input field added to `ObjectRecoveryOptionsType`
- `imageClassificationClusterConfigs` field added to `Query`
- `rscpUpgradeStatus` field added to `Query`
- `overusageGraceStartedAt` field added to `RcvEntitlementsUsageDetails`
- `targetType` input field added to `RemoveUploadRecordInput`
- `m365AccessRecoveryConfig` input field added to `StartAzureAdAppSetupInput`
- `isExchangeAdminRoleAssigned` field added to `StartAzureAdAppSetupReply`
- `missingM365Permissions` field added to `StartAzureAdAppSetupReply`
- `m365AccessRecoveryConfig` input field added to `StartAzureAdAppUpdateInput`
- `workloadId` input field added to `StartAzureCloudAccountOauthInput`
- `surgicalRecoveryConfig` input field added to `StartEc2InstanceSnapshotExportJobInput`
- `surgicalRecoveryConfig` input field added to `StartRestoreAwsNativeEc2InstanceSnapshotJobInput`
- Input field `multiMysqldbRestoreSettings` of type [MysqldbPerReplicaRestoreSettingsInput!] with default value [] was added to input object type `MysqldbAutomatedRestoreConfigInput`
- Input field `resource` of type `AzureOauthResource` with default value AZURE_RESOURCE_MANAGER was added to input object type `StartAzureCloudAccountOauthInput`
- Input field `exportS3BucketName` of type `String` with default value "" was added to input object type `StartExportRdsInstanceJobInput`
- Input field `shouldCreateS3Bucket` of type `Boolean` with default value false was added to input object type `StartExportRdsInstanceJobInput`
- Input field `shouldExportToS3` of type `Boolean` with default value false was added to input object type `StartExportRdsInstanceJobInput`

## August 24, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `D365DataverseTable` type removed
- Field `AirMcpGatewayConnectionData`.idpTenantId changed type from `UUID`! to `String`!
- Input field `memberServerIds` was removed from input object type `AirUpdateMcpGatewayInput`
- Input field `cloudInstanceId` was removed from input object type `HostRegisterInput`
- Input field `id` was removed from input object type `HostRegisterInput`
- Input field `connectionInfo` was removed from input object type `MysqldbHaReplicaConfigInput`
- Input field `UpgradeGcpCloudAccountPermissionsWithoutOauthInput.feature` changed type from `CloudAccountFeature`! to `CloudAccountFeature`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- M365BackupStorageGroup object implements PolarisHierarchySnappable interface
- M365BackupStorageOrg object implements PolarisHierarchySnappable interface
- O365Group object implements PolarisHierarchySnappable interface
- O365Org object implements PolarisHierarchySnappable interface
- Argument after: String added to field `Query.allMissingClusters`
- Argument before: String added to field `Query.allMissingClusters`
- Default value CONNECTION_STATUS_NOT_SPECIFIED was added to argument connectionStatus on field `Query.allMissingClusters`
- Argument first: Int added to field `Query.allMissingClusters`
- Argument last: Int added to field `Query.allMissingClusters`
- Argument after: String added to field `Query.azureSubnets`
- Argument before: String added to field `Query.azureSubnets`
- Argument first: Int added to field `Query.azureSubnets`
- Argument last: Int added to field `Query.azureSubnets`
- Argument before: String added to field `Query.browseOnedrive`
- Argument last: Int added to field `Query.browseOnedrive`
- Argument before: String added to field `Query.microsoftGroups`
- Argument last: Int added to field `Query.microsoftGroups`
- Argument before: String added to field `Query.o365Groups`
- Argument last: Int added to field `Query.o365Groups`
- Argument resourceIds: [UUID!] added to field `Query.o365License`
- Argument before: String added to field `Query.o365Mailboxes`
- Argument last: Int added to field `Query.o365Mailboxes`
- Argument before: String added to field `Query.o365Onedrives`
- Argument last: Int added to field `Query.o365Onedrives`
- Argument before: String added to field `Query.o365Orgs`
- Argument last: Int added to field `Query.o365Orgs`
- Argument before: String added to field `Query.o365SharepointDrives`
- Argument last: Int added to field `Query.o365SharepointDrives`
- Argument before: String added to field `Query.o365SharepointLists`
- Argument last: Int added to field `Query.o365SharepointLists`
- Argument before: String added to field `Query.o365SharepointObjectList`
- Argument last: Int added to field `Query.o365SharepointObjectList`
- Argument before: String added to field `Query.o365SharepointObjectsNew`
- Argument last: Int added to field `Query.o365SharepointObjectsNew`
- Argument before: String added to field `Query.o365SharepointSites`
- Argument last: Int added to field `Query.o365SharepointSites`
- Argument before: String added to field `Query.o365Sites`
- Argument last: Int added to field `Query.o365Sites`
- Argument before: String added to field `Query.o365TeamChannels`
- Argument last: Int added to field `Query.o365TeamChannels`
- Argument before: String added to field `Query.o365TeamPostedBy`
- Argument last: Int added to field `Query.o365TeamPostedBy`
- Argument before: String added to field `Query.o365Teams`
- Argument last: Int added to field `Query.o365Teams`
- Argument before: String added to field `Query.o365UserObjects`
- Argument last: Int added to field `Query.o365UserObjects`
- Argument before: String added to field `Query.snappableTeamsDriveSearch`
- Argument last: Int added to field `Query.snappableTeamsDriveSearch`
- Enum value PendingActionSubGroupTypeEnum.ARCHIVAL_LOCATION_DISABLE was deprecated with reason Nothing creates this type; it will be removed in a future release.
- Enum value PendingActionSubGroupTypeEnum.ARCHIVAL_LOCATION_ENABLE was deprecated with reason Nothing creates this type; it will be removed in a future release.
- Enum value PendingActionSubGroupTypeEnum.ARCHIVAL_LOCATION_PAUSE was deprecated with reason Nothing creates this type; it will be removed in a future release.
- Enum value PendingActionSubGroupTypeEnum.ARCHIVAL_LOCATION_RESUME was deprecated with reason Nothing creates this type; it will be removed in a future release.
- Enum value PendingActionSubGroupTypeEnum.AWS_ROLE_BASED_ARCHIVAL_LOCATION was deprecated with reason Nothing creates this type; it will be removed in a future release.
- Enum value PendingActionSyncType.DERIVED was deprecated with reason Nothing returns this sync type; it will be removed in a future release.

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "4 enum values added to enum `ActivityObjectTypeEnum`"

    - `AZURE_LOCAL_SUBSCRIPTION`
    - `K8S_POSTGRES_DATABASE`
    - `K8S_POSTGRES_DB_CLUSTER`
    - `OPENSTACK_TAG`

- `REENCRYPTION` enum value added to enum `ActivityTypeEnum`
- `K8S_POSTGRES_DB_CLUSTER` enum value added to enum `AuditObjectType`
- `OPENSTACK_TAG` enum value added to enum `AuditObjectType`
- `MANAGE_RSCP_UPGRADE` enum value added to enum `AuthorizedOperation`
- `VIEW_RSCP_UPGRADE` enum value added to enum `AuthorizedOperation`
??? note "4 enum values added to enum `AzureAdObjectType`"

    - `CLAIMS_MAPPING_POLICY`
    - `HOME_REALM_DISCOVERY_POLICY`
    - `TOKEN_ISSUANCE_POLICY`
    - `TOKEN_LIFETIME_POLICY`

- `SSO_POLICY_APPLIES_TO` enum value added to enum `AzureAdRelationshipEnumType`
- `SSO_POLICY_EXTENSION` enum value added to enum `AzureAdRelationshipEnumType`
- `APPLIED_SSO_POLICY` enum value added to enum `AzureAdReverseRelationshipType`
- `EXTENDED_SSO_POLICY` enum value added to enum `AzureAdReverseRelationshipType`
- `AWS_KMS_KEY_SHARING` enum value added to enum `CloudAccountFeature`
- `RSCP_VM` enum value added to enum `ClusterProductType`
??? note "5 enum values added to enum `DataGovObjectType`"

    - `PROXMOX_CLUSTER`
    - `PROXMOX_ENVIRONMENT`
    - `PROXMOX_NODE`
    - `PROXMOX_ROOT`
    - `PROXMOX_VIRTUAL_MACHINE`

- `DATABASE_TYPE_SAP_HANA` enum value added to enum `DatabaseType`
??? note "4 enum values added to enum `EventObjectType`"

    - `AZURE_LOCAL_SUBSCRIPTION`
    - `K8S_POSTGRES_DATABASE`
    - `K8S_POSTGRES_DB_CLUSTER`
    - `OPENSTACK_TAG`

- `REENCRYPTION` enum value added to enum `EventType`
- `IRISDB_CONNECTION_STATUS` enum value added to enum `HierarchyFilterField`
- `IRISDB_HOST_ID` enum value added to enum `HierarchyFilterField`
??? note "3 enum values added to enum `HierarchyObjectTypeEnum`"

    - `K8S_POSTGRES_DATABASE`
    - `K8S_POSTGRES_DB_CLUSTER`
    - `OPENSTACK_TAG`

- `BACKFILL_ONBOARDING` enum value added to enum `M365DashboardOperationMode`
- `PRIORITIZED_ONBOARDING` enum value added to enum `M365DashboardOperationMode`
??? note "3 enum values added to enum `ManagedObjectType`"

    - `K8S_POSTGRES_DATABASE`
    - `K8S_POSTGRES_DB_CLUSTER`
    - `OPENSTACK_TAG`

- `ARCHIVAL_LOCATION` enum value added to enum `NotificationResourceType`
- `SUPPORT_CASE` enum value added to enum `NotificationResourceType`
- `K8S_POSTGRES_DB_CLUSTER` enum value added to enum `ObjectTypeEnum`
- `MANAGE_RSCP_UPGRADE` enum value added to enum `Operation`
- `VIEW_RSCP_UPGRADE` enum value added to enum `Operation`
- `EXPORT` enum value added to enum `PermissionsGroup`
- `EXPORT_FILES` enum value added to enum `PolarisSnappableAuthorizedOperationsEnum`
- `REMOVAL_IN_PROGRESS` enum value added to enum `PrivateEndpointConnectionStatus`
- `SPARSE_AWARE_SIZE` enum value added to enum `ReportMeasure`
??? note "3 enum values added to enum `SnapshotLocType`"

    - `SNAPSHOT_LOCATION_TYPE_BACKUP`
    - `SNAPSHOT_LOCATION_TYPE_REPLICATION`
    - `SNAPSHOT_LOCATION_TYPE_SOURCE`

??? note "80 types added"

    - `AppItemRestoreConfig`
    - `AppItemRestoreInfo`
    - `AppItemWithCascadingImpact`
    - `CascadingImpactActionType`
    - `CascadingImpactResolutionMode`
    - `CascadingImpactResult`
    - `ChildRestoreItemCriteria`
    - `ClassificationDataTypeIdToMaskingTechnique`
    - `Condition`
    - `ConditionValue`
    - `DataMaskingConfigInput`
    - `DownloadSalesforcePermissionsInput`
    - `DownloadSalesforcePermissionsReply`
    - `Dynamics365RestoreConfig`
    - `EntraIdClaimsMappingPolicy`
    - `EntraIdHomeRealmDiscoveryPolicy`
    - `EntraIdTokenIssuancePolicy`
    - `EntraIdTokenIssuanceSigningAlgorithm`
    - `EntraIdTokenLifetimePolicy`
    - `EntraIdTokenResponseSigningPolicy`
    - `ExcludedChildDetails`
    - `FieldOverrideInput`
    - `GcpBigQueryDataset`
    - `GcpBigQueryLocation`
    - `GcpBigQueryModel`
    - `GcpBigQueryRoutine`
    - `GcpBigQueryTable`
    - `GcpBigQueryView`
    - `HarmfulLifecyclePolicy`
    - `HarmfulLifecyclePolicyConnection`
    - `HarmfulLifecyclePolicyEdge`
    - `HarmfulLifecyclePolicyFilter`
    - `HypervStandaloneNicSpec`
    - `HypervStandaloneNicSpecInput`
    - `HypervStandaloneTarget`
    - `HypervStandaloneTargetInput`
    - `HypervTargetConfig`
    - `HypervTargetConfigInput`
    - `HypervVmRecoverySpec`
    - `HypervVmRecoverySpecInput`
    - `HypervisorEnvironment`
    - `HypervisorEnvironmentDetails`
    - `HypervisorEnvironmentTypeOneof`
    - `HypervisorEnvironmentV1`
    - `HypervisorSpecificDetails`
    - `IpAllocationMethod`
    - `IrisdbSlaConfig`
    - `MariadbInstanceAppMetadata`
    - `MariadbSnapshotType`
    - `MaskingExclusionInput`
    - `MaskingOverrideInput`
    - `MaskingTechnique`
    - `MysqlBackupNodePreference`
    - `NetworkPreservationMode`
    - `NicIpConfig`
    - `Operator`
    - `PermissionReportType`
    - `PermissionType`
    - `ProxmoxDetails`
    - `ProxmoxEnvironmentDetails`
    - `RecordFilter`
    - `RecoveryMethod`
    - `RelationshipType`
    - `RestoreDataType`
    - `RestoreItemCriteria`
    - `RestoreItemInfo`
    - `RestoreOperationType`
    - `SaasAppSpecificRestoreConfig`
    - `SaasAppsCascadingImpactOperationType`
    - `SaasSortByParam`
    - `SalesforceRestoreConfig`
    - `StartInPlaceDataMaskingInput`
    - `StartInPlaceDataMaskingReply`
    - `StartSalesforcePermissionAssessmentInput`
    - `StartSalesforcePermissionAssessmentReply`
    - `TaskInfo`
    - `TaskListRestoreInfo`
    - `TasksRestoreConfig`
    - `VolumeGroup`
    - `VolumeGroupMountSnapshotJobConfigRecoveryPurpose`

- `id` field added to `AwsAccountValidationResponse`
- `serviceType` field added to `AwsAccountValidationResponse`
- `orgId` field added to `AwsNativeAccount`
??? note "4 fields added to `AzureAdObjects`"

    - `entraIdClaimsMappingPolicy`
    - `entraIdHomeRealmDiscoveryPolicy`
    - `entraIdTokenIssuancePolicy`
    - `entraIdTokenLifetimePolicy`

- `apps` field added to `AzureCloudAccountTenantWithExoConfigs`
- `pullRequestCount` field added to `AzureDevOpsProjectFixedObjectCounts`
- `authType` input field added to `AzureListManagementGroupHierarchyReq`
- `app` field added to `AzureSubscriptionWithExoConfigs`
- `mariadbInstanceAppMetadata` field added to `CdmSnapshot`
- `isTunnelEnabled` field added to `Cluster`
- `assetId` field added to `ClusterNode`
- `awsKmsKey` input field added to `CreateCloudNativeAzureStorageSettingInput`
- `dsrmAdminPassword` input field added to `DomainControllerRestoreConfigInput`
- `recoveryMethod` input field added to `DomainControllerRestoreConfigInput`
- `taskCount` field added to `ExchangeAnalysisResult`
- `isProtectionOnboarded` field added to `GcpAlloyDbCluster`
- `isProtectionOnboarded` field added to `GcpNativeDisk`
- `isProtectionOnboarded` field added to `GcpNativeGceInstance`
- `prioritizedOnboardingEndTime` field added to `M365ProductOperationMode`
- `prioritizedOnboardingStartTime` field added to `M365ProductOperationMode`
- `disableStrictSyncForMssqlLiveMount` field added to `MssqlHostConfiguration`
??? note "4 fields added to `Mutation`"

    - `downloadSalesforcePermissions`
    - `startInPlaceDataMasking`
    - `startSaasAppItemsRestore`
    - `startSalesforcePermissionAssessment`

- `backupNodePreference` field added to `MysqlHaClusterInfo`
??? note "11 fields added to `MysqlTopologyReplicaInfo`"

    - `authenticationType`
    - `bindIpAddress`
    - `mysqlBinaryPath`
    - `mysqlVersion`
    - `portNumber`
    - `socketFilePath`
    - `sslCaCertFilePath`
    - `sslCertFilePath`
    - `sslKeyFilePath`
    - `systemUsername`
    - `username`

- `shouldReplayCapturedSchema` input field added to `MysqldbAutomatedRestoreConfigInput`
- `perReplicaConnectionInfo` input field added to `MysqldbHaReplicaConfigInput`
- `irisdbSlaConfig` field added to `ObjectSpecificConfigs`
??? note "3 fields added to `Query`"

    - `harmfulLifecyclePolicies`
    - `kubernetesRecoverableClusters`
    - `saasAppCascadingImpact`

- `s3EndpointStatus` field added to `RcvAwsPrivateConnectivityEndpoints`
- `stsEndpointStatus` field added to `RcvAwsPrivateConnectivityEndpoints`
- `expirationDate` field added to `RcvEntitlement`
- `totalTasks` field added to `RecoveryAnalysisSummary`
- `region` field added to `RecoveryPlanAwsAccount`
- `region` field added to `RecoveryPlanAzureSubscription`
- `tasksRestoreConfig` input field added to `SnappableRestoreConfig`
- `type` field added to `SnapshotLocationDetail`
- `isCdmEnforcementDisabled` field added to `UpdateTprPolicyDataMangementClusterReqChangesTemplate`
- `isCdmEnforcementDisabled` field added to `UpdateTprPolicyDataMangementObjectReqChangesTemplate`
- `isCdmEnforcementDisabled` field added to `UpdateTprPolicyDataMangementSlaReqChangesTemplate`
- `isCdmEnforcementDisabled` field added to `UpdateTprPolicySystemConfigReqChangesTemplate`
- `recoveryPurpose` input field added to `VolumeGroupMountSnapshotJobConfigInput`
- `hypervVm` field added to `WorkloadSpecificRecoverySpec`
- `hypervVm` input field added to `WorkloadSpecificRecoverySpecInput`
- Input field `excludePaths` of type [String!] with default value [] was added to input object type `VolumeGroupMountSnapshotJobConfigInput`
- Field `Query`.accountSettings is deprecated
- Field `RcvEntitlementWithExpirationDate`.bundle is deprecated
- Deprecation reason on field `RdsInstanceExportDefaults.supportedDbEngineVersions` has changed from `Use` available_db_engine_versions instead. to `Use` availableDbEngineVersions instead.
- Input field `featuresToUpgrade` of type [FeatureWithPermissionsGroups!] was added to input object type `UpgradeGcpCloudAccountPermissionsWithoutOauthInput`
- Type cascadingImpactKeys was added

## August 17, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "6 types removed"

    - `PowerPlatformApp`
    - `PowerPlatformAppStatus`
    - `PowerPlatformAppType`
    - `PowerPlatformFlow`
    - `PowerPlatformFlowStatus`
    - `PowerPlatformFlowType`

- `objectDeletedAt` field added to `GetAnomalyDetailsReply`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument anomalyCategoryFilter: [WorkloadAnomalyCategory!] added to field `Query.workloadAnomalies`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `INFRASTRUCTURE_DELETION` enum value added to enum `AnomalyType`
- `UNRECOGNIZED` enum value added to enum `AnomalyType`
- `CLOUD_COST_REPORT` enum value added to enum `AwsNativeProtectionFeature`
- `ENCRYPTION_TYPE_NON_UEM_BYOK` enum value added to enum `EncryptionType`
- `SECURITY_IDP_HAS_ENABLED_USER_WITH_LABEL` enum value added to enum `FilterType`
- `SECURITY_SAAS_ACTIVITY_ACTOR_TYPE` enum value added to enum `FilterType`
- `IOC_REGISTRY` enum value added to enum `IndicatorOfCompromiseKind`
- `DELETION` enum value added to enum `PendingActionGroupTypeEnum`
- `DELETE_SNAPSHOTS` enum value added to enum `PendingActionSubGroupTypeEnum`
- `DELETE_SNAPSHOTS_OF_OBJECTS` enum value added to enum `PendingActionSubGroupTypeEnum`
- `TASKS` enum value added to enum `SnappableType`
- `CNP_OBJECT_CAPACITY_BY_CLOUD_ACCOUNT_NAME_TABLE` enum value added to enum `TableViewType`
- `nativeId` field added to `AwsNativeAccount`
- `latestCleanSnapshotTime` field added to `AwsNativeS3Bucket`
??? note "15 types added"

    - `AzureAuthType`
    - `AzureCloudAccountTenantApp`
    - `AzureOnboardingIneligibilityReason`
    - `CloudAuditEvent`
    - `CloudNativeTagRuleHierarchy`
    - `D365DataverseTable`
    - `O365TodoTask`
    - `O365TodoTaskFolder`
    - `RegistryPatternSpec`
    - `RegistryPatternSpecInputType`
    - `TasksSearchFilter`
    - `TasksSearchKeywordFilter`
    - `TasksSearchObjectFilter`
    - `TasksSearchObjectType`
    - `WorkloadAnomalyCategory`

- `app` field added to `AzureCloudAccountSubscription`
- `ineligibilityReason` field added to `AzureCloudAccountSubscription`
- `app` field added to `AzureCloudAccountSubscriptionDetail`
- `apps` field added to `AzureCloudAccountTenant`
- `ineligibilityReason` field added to `AzureManagementGroupEntity`
- `app` field added to `AzureSubscriptionWithFeaturesType`
- `app` field added to `CloudAccountsAzureSubscription`
- `ineligibilityReason` field added to `CloudAccountsAzureSubscription`
- `proxySettings` input field added to `CreateAutomaticRcsTargetMappingInput`
- `shouldBypassProxyForDatapaths` input field added to `CreateAutomaticRcsTargetMappingInput`
- `proxySettings` input field added to `CreateRcsReaderTargetInput`
- `shouldBypassProxyForDatapaths` input field added to `CreateRcsReaderTargetInput`
- `proxySettings` input field added to `CreateRcsTargetInput`
- `shouldBypassProxyForDatapaths` input field added to `CreateRcsTargetInput`
- `proxySettings` input field added to `CreateRcvLocationsFromTemplateInput`
- `shouldBypassProxyForDatapaths` input field added to `CreateRcvLocationsFromTemplateInput`
- `shouldIncludeDiagnosticDetails` input field added to `ExocomputeHealthChecksReq`
- `location` field added to `FailoverGroupWorkload`
- `locationId` field added to `FailoverGroupWorkload`
??? note "3 fields added to `GetAnomalyDetailsReply`"

    - `anomalyCategory`
    - `cloudAuditEvent`
    - `isCriticalResourceMonitored`

- `browseTasks` field added to `Query`
- `snappableTaskSearch` field added to `Query`
- `version` field added to `ReclaimableClusterStatsData`
- `registryPatterns` field added to `ThreatHuntBaseConfig`
- `registryPatterns` field added to `ThreatHuntConfig`
- `proxySettings` input field added to `UpdateRcsAutomaticTargetMappingInput`
- `shouldBypassProxyForDatapaths` input field added to `UpdateRcsAutomaticTargetMappingInput`
- `proxySettings` input field added to `UpdateRcvTargetInput`
- `shouldBypassProxyForDatapaths` input field added to `UpdateRcvTargetInput`
- `anomalyCategory` field added to `WorkloadAnomaly`
- `isInfrastructureAlertsEnabled` field added to `WorkloadAnomaly`
- Input field `registryPatterns` of type [RegistryPatternSpecInputType!] was added to input object type `ThreatHuntBaseConfigInputType`
- Field `WorkloadRecoveryInfo`.oldWorkloadId is deprecated

## August 10, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "114 types removed"

    - `AddMosaicSourceInput`
    - `AssignProtectionInput`
    - `BulkDeleteMosaicSourcesInput`
    - `BulkDeleteSourceRequestInput`
    - `CassandraBackupParams`
    - `CassandraColumnFamily`
    - `CassandraColumnFamilyConnection`
    - `CassandraColumnFamilyEdge`
    - `CassandraColumnObject`
    - `CassandraKeyspace`
    - `CassandraKeyspaceConnection`
    - `CassandraKeyspaceDescendantType`
    - `CassandraKeyspaceDescendantTypeConnection`
    - `CassandraKeyspaceDescendantTypeEdge`
    - `CassandraKeyspaceEdge`
    - `CassandraKeyspacePhysicalChildType`
    - `CassandraKeyspacePhysicalChildTypeConnection`
    - `CassandraKeyspacePhysicalChildTypeEdge`
    - `CassandraSchemaObject`
    - `CassandraSource`
    - `CassandraSourceConnection`
    - `CassandraSourceDescendantType`
    - `CassandraSourceDescendantTypeConnection`
    - `CassandraSourceDescendantTypeEdge`
    - `CassandraSourceEdge`
    - `CassandraSourcePhysicalChildType`
    - `CassandraSourcePhysicalChildTypeConnection`
    - `CassandraSourcePhysicalChildTypeEdge`
    - `CassandraSourceStatus`
    - `CassandraSslOptions`
    - `DeleteMosaicSourceInput`
    - `GetMosaicRecoverableRangeInput`
    - `GetMosaicRecoverableRangeResponse`
    - `GetMosaicStoreInput`
    - `GetMosaicTableSchemaInput`
    - `GetMosaicVersionInput`
    - `GetSchemaResponse`
    - `KosmosTopologyReplicaInfo`
    - `ListStoreResponse`
    - `ListVersionResponse`
    - `ModifyMosaicSourceInput`
    - `MongodbBackupParams`
    - `MongodbCollection`
    - `MongodbCollectionConnection`
    - `MongodbCollectionEdge`
    - `MongodbDatabase`
    - `MongodbDatabaseConnection`
    - `MongodbDatabaseDescendantType`
    - `MongodbDatabaseDescendantTypeConnection`
    - `MongodbDatabaseDescendantTypeEdge`
    - `MongodbDatabaseEdge`
    - `MongodbDatabasePhysicalChildType`
    - `MongodbDatabasePhysicalChildTypeConnection`
    - `MongodbDatabasePhysicalChildTypeEdge`
    - `MongodbHost`
    - `MongodbSource`
    - `MongodbSourceConfigParams`
    - `MongodbSourceConnection`
    - `MongodbSourceDescendantType`
    - `MongodbSourceDescendantTypeConnection`
    - `MongodbSourceDescendantTypeEdge`
    - `MongodbSourceEdge`
    - `MongodbSourcePhysicalChildType`
    - `MongodbSourcePhysicalChildTypeConnection`
    - `MongodbSourcePhysicalChildTypeEdge`
    - `MongodbSourceStatus`
    - `MongodbSslOptions`
    - `MosaicBackupStoreInfoInput`
    - `MosaicBulkRecoverableRangeRequestInput`
    - `MosaicBulkRecoverableRangeRequestSourceType`
    - `MosaicBulkRecoveryRangeInput`
    - `MosaicDatabaseManagementObjectInput`
    - `MosaicDatabaseObjectInput`
    - `MosaicGetSchemaRequestInput`
    - `MosaicMonitorInfoInput`
    - `MosaicRecoverableRangeObject`
    - `MosaicRecoverableRangeRequestInput`
    - `MosaicRecoverableRangeRequestSourceType`
    - `MosaicRecoveryRangeObject`
    - `MosaicRecoveryRangeResponse`
    - `MosaicRestoreDataInput`
    - `MosaicRetrieveRequestInput`
    - `MosaicRetrieveRequestSourceType`
    - `MosaicSlaInfoInput`
    - `MosaicSnapshot`
    - `MosaicSnapshotConnection`
    - `MosaicSnapshotEdge`
    - `MosaicSnapshotFilterInput`
    - `MosaicSnapshotGroupBy`
    - `MosaicSnapshotGroupByInfo`
    - `MosaicSnapshotGroupByType`
    - `MosaicSnapshotGroupByTypeConnection`
    - `MosaicSnapshotGroupByTypeEdge`
    - `MosaicSnapshotSortBy`
    - `MosaicSnapshotType`
    - `MosaicStorageLocation`
    - `MosaicStorageLocationFilterField`
    - `MosaicStorageLocationFilterInput`
    - `MosaicStorageLocationQuerySortByField`
    - `MosaicStoreConnectionParameters`
    - `MosaicStoreConnectionStatus`
    - `MosaicStoreObject`
    - `MosaicStoreObjectStoreType`
    - `MosaicStoreType`
    - `MosaicVersionObject`
    - `MosaicVersionObjectVersionState`
    - `SourceConfigParams`
    - `SourceInput`
    - `SourceSourceType`
    - `StoreMetadata`
    - `V2BulkDeleteMosaicSourcesRequestSourceType`
    - `V2DeleteMosaicSourceRequestSourceType`
    - `VersionInput`
    - `VersionSourceType`

- `noSqlWorkloadCount` field removed from `Cluster`
??? note "6 fields removed from `Mutation`"

    - `assignProtection`
    - `bulkDeleteCassandraSources`
    - `createCassandraSource`
    - `deleteCassandraSource`
    - `recoverCassandraSource`
    - `updateCassandraSource`

- `haGroupName` field removed from `MysqlHaClusterInfo`
??? note "13 fields removed from `Query`"

    - `allNosqlStorageLocations`
    - `cassandraColumnFamilies`
    - `cassandraColumnFamily`
    - `cassandraColumnFamilyRecoverableRange`
    - `cassandraColumnFamilySchema`
    - `cassandraKeyspace`
    - `cassandraKeyspaces`
    - `cassandraSource`
    - `cassandraSources`
    - `mosaicBulkRecoveryRange`
    - `mosaicSnapshots`
    - `mosaicStores`
    - `mosaicVersions`

- Field `CdmSnapshot`.postgresDbClusterAppMetadata changed type from `KosmosWorkloadAppMetadata` to `PostgresDbClusterAppMetadata`
- Field `MysqlHaClusterInfo`.replicas changed type from [KosmosTopologyReplicaInfo!]! to [MysqlTopologyReplicaInfo!]!

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `bulkDeleteMongodbSources` (deprecated) was removed from object type `Mutation`
- Field `createMongodbSource` (deprecated) was removed from object type `Mutation`
- Field `deleteMongodbSource` (deprecated) was removed from object type `Mutation`
- Field `recoverMongodbSource` (deprecated) was removed from object type `Mutation`
- Field `updateMongodbSource` (deprecated) was removed from object type `Mutation`
- Field `mongodbBulkRecoverableRange` (deprecated) was removed from object type `Query`
- Field `mongodbCollection` (deprecated) was removed from object type `Query`
- Field `mongodbCollectionRecoverableRange` (deprecated) was removed from object type `Query`
- Field `mongodbCollections` (deprecated) was removed from object type `Query`
- Field `mongodbDatabase` (deprecated) was removed from object type `Query`
- Field `mongodbDatabases` (deprecated) was removed from object type `Query`
- Field `mongodbSource` (deprecated) was removed from object type `Query`
- Field `mongodbSources` (deprecated) was removed from object type `Query`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument shouldDeleteRcvLocations: Boolean added to field `Mutation.removeCdmCluster`
- Argument maxCacheStalenessSeconds: Int! (with default value) added to field `Query.allCloudNativeTagKeys`
- Argument maxCacheStalenessSeconds: Int! (with default value) added to field `Query.allCloudNativeTagValues`
- Argument after: String added to field `Query.crawls`
- Argument before: String added to field `Query.crawls`
- Argument first: Int added to field `Query.crawls`
- Argument last: Int added to field `Query.crawls`
- Default value DESC was added to argument sortOrder on field `Query.getCdmReleaseDetailsForVersionFromSupportPortal`
- Default value DESC was added to argument sortOrder on field `Query.getCdmReleaseDetailsFromSupportPortal`
- Argument before: String added to field `Query.listO365Apps`
- Argument last: Int added to field `Query.listO365Apps`
- Argument after: String added to field `Query.policies`
- Argument before: String added to field `Query.policies`
- Argument first: Int added to field `Query.policies`
- Argument last: Int added to field `Query.policies`
- Default value ALL was added to argument policyObjectFilter on field `Query.policies`
- Default value true was added to argument includeWhitelistedResults on field `Query.policyObj`
- Default value true was added to argument includeWhitelistedResults on field `Query.policyObjOpt`
- Argument after: String added to field `Query.policyObjectUsages`
- Argument before: String added to field `Query.policyObjectUsages`
- Argument first: Int added to field `Query.policyObjectUsages`
- Argument last: Int added to field `Query.policyObjectUsages`
- Argument before: String added to field `Query.snappableTeamsConversationsSearch`
- Argument last: Int added to field `Query.snappableTeamsConversationsSearch`
- Member SaasActivityMetadata was added to `Union` type ResourceMetadataUnion
- Member SaasActivityViolationDetails was added to `Union` type ViolationDetailsUnion

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "3 enum values added to enum `AirGatewayProvisioningState`"

    - `GATEWAY_PROVISIONING_STATE_DELETED`
    - `GATEWAY_PROVISIONING_STATE_DELETION_FAILED`
    - `UNRECOGNIZED`

- `AZURE_COSMOS_NOSQL` enum value added to enum `AzureNativeProtectionFeature`
- `AZURE_COSMOS_NOSQL_PROTECTION` enum value added to enum `CloudAccountFeature`
- `AWAITING_DECISION` enum value added to enum `FailoverStatusEnum`
- `COMMITTING` enum value added to enum `FailoverStatusEnum`
??? note "3 enum values added to enum `FilterType`"

    - `SECURITY_SAAS_ACTIVITY_ACTOR`
    - `SECURITY_SAAS_ACTIVITY_ORG`
    - `SECURITY_SAAS_ACTIVITY_TYPE`

??? note "3 enum values added to enum `HierarchyFilterField`"

    - `D365_TABLE_LOGICAL_NAME`
    - `RECOVERY_PLAN_LAST_RECOVERY_OUTCOME`
    - `SAP_HANA_ENABLE_COMPRESSION`

- `RECOVERY_PLAN_LAST_RECOVERY_OUTCOME` enum value added to enum `HierarchySortByField`
- `RECOVERY_PLAN_STATUS` enum value added to enum `HierarchySortByField`
- `IRISDB` enum value added to enum `InventoryCard`
- `RECOVERY_RDS_CONNECTIVITY` enum value added to enum `PermissionsGroup`
- `RESOURCE_TYPE_SAAS_ACTIVITY` enum value added to enum `PolicyResourceType`
- `POLICY_TYPE_SAAS_ACTIVITY` enum value added to enum `PolicyType`
- `AWAITING_DECISION` enum value added to enum `RecoveryStatus`
- `COMMITTING` enum value added to enum `RecoveryStatus`
- `usedFsSize` field added to `CdmSnapshot`
- `dataCategoryIds` field added to `Crawl`
??? note "25 types added"

    - `DbEngineVersionInfo`
    - `FilesetExportSnapshotFilesFromArchivalLocationInput`
    - `LicenseRecoveryOptionInput`
    - `MariadbDatabase`
    - `MariadbDatabaseMetadata`
    - `MariadbDatabaseProtectionState`
    - `MariadbInstance`
    - `MariadbInstanceAdvancedConfig`
    - `MariadbInstanceAuthenticationType`
    - `MariadbInstanceDetails`
    - `MariadbInstanceMetadata`
    - `MariadbInstanceSslConfig`
    - `MariadbInstanceStatus`
    - `MysqlTopologyReplicaInfo`
    - `PostgresBackupNodePreference`
    - `PostgresDbClusterAppMetadata`
    - `PowerPlatformApp`
    - `PowerPlatformAppStatus`
    - `PowerPlatformAppType`
    - `PowerPlatformFlow`
    - `PowerPlatformFlowStatus`
    - `PowerPlatformFlowType`
    - `RecoveryPlanFilterTimeRange`
    - `SaasActivityMetadata`
    - `SaasActivityViolationDetails`

- `cloudInstanceId` input field added to `HostRegisterInput`
- `id` input field added to `HostRegisterInput`
- `analysisJob` field added to `M365AbrRecoveryPlan`
- `bccRecipients` field added to `M365ExchangeRecoveryPlanFilterLeaf`
- `createdTime` field added to `M365ExchangeRecoveryPlanFilterLeaf`
??? note "5 fields added to `M365OneDriveRecoveryPlanFilterLeaf`"

    - `createTime`
    - `createdByEmail`
    - `hasUniquePermissions`
    - `lastModifiedByEmail`
    - `modifiedTime`

??? note "5 fields added to `M365SharePointRecoveryPlanFilterLeaf`"

    - `createTime`
    - `createdByEmail`
    - `hasUniquePermissions`
    - `lastModifiedByEmail`
    - `modifiedTime`

- `filesetExportSnapshotFilesFromArchivalLocation` field added to `Mutation`
- `licenseRecoveryOption` input field added to `ObjectRecoveryOptionsType`
- `backupNodePreference` field added to `PostgresHaClusterInfo`
- `portNumber` field added to `PostgresTopologyReplicaInfo`
- `statusMessageDetails` field added to `PostgresTopologyReplicaInfo`
- `availableDbEngineVersions` field added to `RdsInstanceExportDefaults`
- `domainFid` field added to `SigninAnomalyMetadata`
??? note "3 fields added to `ThreatHuntingObjectFileMatch`"

    - `archiveRelativePath`
    - `containerArchiveDetails`
    - `isInsideArchive`

- Deprecation reason on field `FileResult.attributesSummary` has changed from `No` longer used. to `No` longer populated or consumed by any caller.
- Deprecation reason on field `PolicyObj.attributesSummary` has changed from `No` longer used. to `No` longer populated or consumed by any caller.
- Field `RdsInstanceExportDefaults`.supportedDbEngineVersions is deprecated

## August 03, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `PostgresHaClusterInfo`.replicas changed type from [KosmosTopologyReplicaInfo!]! to [PostgresTopologyReplicaInfo!]!
- Input field `CompleteAzureAdAppSetupInput.stateToken` changed type from `String`! to `String`
- Field `Query`.ncdBackEndCapacity changed type from `NcdBackEndCapacity` to `NcdBackEndCapacity`!
- Field `Query`.ncdFrontEndCapacity changed type from `NcdFrontEndCapacity` to `NcdFrontEndCapacity`!
- Field `Query`.ncdObjectProtectionStatus changed type from `NcdObjectProtectionStatus` to `NcdObjectProtectionStatus`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument idpTypes: [IdpType!] added to field `Query.allSecurityPolicies`
- Argument before: String added to field `Query.azureAdDirectories`
- Argument last: Int added to field `Query.azureAdDirectories`
- Argument eventObjectTypes: [EventObjectType!] added to field `Query.devOpsBackupJobInformation`
- Argument lastSeenDate: TimeRangeInput added to field `Query.policyViolations`
- Member SigninAnomalyMetadata was added to `Union` type ResourceMetadataUnion

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "7 enum values added to enum `ActivityObjectTypeEnum`"

    - `ANTHROPIC_CHILD_ORG`
    - `ANTHROPIC_CHILD_ORG_SETTINGS`
    - `ANTHROPIC_CHILD_ORG_USER`
    - `ANTHROPIC_DEVICE`
    - `ANTHROPIC_ORG`
    - `ANTHROPIC_ORG_SETTINGS`
    - `ANTHROPIC_USER_CLAUDE_CHAT`

??? note "4 enum values added to enum `ArchivalMigrationStatus`"

    - `SLA_UPDATE_FAILED`
    - `SLA_UPDATE_IN_PROGRESS`
    - `SLA_UPDATE_PENDING`
    - `SLA_UPDATE_SUCCESS`

??? note "7 enum values added to enum `AuditObjectType`"

    - `ANTHROPIC_CHILD_ORG`
    - `ANTHROPIC_CHILD_ORG_SETTINGS`
    - `ANTHROPIC_CHILD_ORG_USER`
    - `ANTHROPIC_DEVICE`
    - `ANTHROPIC_ORG`
    - `ANTHROPIC_ORG_SETTINGS`
    - `ANTHROPIC_USER_CLAUDE_CHAT`

??? note "3 enum values added to enum `AuthorizedOperation`"

    - `MANAGE_CDM_USER`
    - `VIEW_AGENT_CLOUD_SESSIONS`
    - `VIEW_CDM_USER`

- `VSPHERE_COMPUTE_VISIBILITY_DISABLED` enum value added to enum `CdmFeatureFlagType`
- `CRITICAL_RESOURCE_PROTECTION` enum value added to enum `CloudAccountFeature`
- `GITHUB_DEVELOPER_COLLABORATION_PROTECTION` enum value added to enum `CloudAccountFeature`
- `SENSITIVE_DATA_DISCOVERY` enum value added to enum `CoordinatorLabel`
- `IDENTITY_INVENTORY` enum value added to enum `DataViewTypeEnum`
??? note "7 enum values added to enum `EventObjectType`"

    - `ANTHROPIC_CHILD_ORG`
    - `ANTHROPIC_CHILD_ORG_SETTINGS`
    - `ANTHROPIC_CHILD_ORG_USER`
    - `ANTHROPIC_DEVICE`
    - `ANTHROPIC_ORG`
    - `ANTHROPIC_ORG_SETTINGS`
    - `ANTHROPIC_USER_CLAUDE_CHAT`

- `RECOVERY_IMPACT_CSV` enum value added to enum `FileTypeEnumType`
??? note "15 enum values added to enum `FilterType`"

    - `SECURITY_GPO_LDAP_SIGNING`
    - `SECURITY_GPO_LLMNR_ENABLED`
    - `SECURITY_GPO_RISKY_MACHINE_SCRIPT`
    - `SECURITY_GPO_SE_ASSIGN_PRIMARY_TOKEN_PRIVILEGE`
    - `SECURITY_GPO_SE_BACKUP_PRIVILEGE`
    - `SECURITY_GPO_SE_DEBUG_PRIVILEGE`
    - `SECURITY_GPO_SE_ENABLE_DELEGATION_PRIVILEGE`
    - `SECURITY_GPO_SE_IMPERSONATE_PRIVILEGE`
    - `SECURITY_GPO_SE_LOAD_DRIVER_PRIVILEGE`
    - `SECURITY_GPO_SE_REMOTE_INTERACTIVE_LOGON_RIGHT`
    - `SECURITY_GPO_SE_RESTORE_PRIVILEGE`
    - `SECURITY_GPO_SE_TAKE_OWNERSHIP_PRIVILEGE`
    - `SECURITY_GPO_SE_TCB_PRIVILEGE`
    - `SECURITY_GPO_SE_TRUSTED_CRED_MAN_ACCESS_PRIVILEGE`
    - `SECURITY_IDENTITY_EVENT_POLICY_INSIGHTS`

??? note "14 enum values added to enum `GpoSettingName`"

    - `GPO_SETTING_NAME_ENABLE_MULTICAST`
    - `GPO_SETTING_NAME_LDAP_SERVER_INTEGRITY`
    - `GPO_SETTING_NAME_MACHINE_SCRIPT_COMMAND`
    - `GPO_SETTING_NAME_SE_ASSIGN_PRIMARY_TOKEN_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_BACKUP_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_DEBUG_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_ENABLE_DELEGATION_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_IMPERSONATE_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_LOAD_DRIVER_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_REMOTE_INTERACTIVE_LOGON_RIGHT`
    - `GPO_SETTING_NAME_SE_RESTORE_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_TAKE_OWNERSHIP_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_TCB_PRIVILEGE`
    - `GPO_SETTING_NAME_SE_TRUSTED_CRED_MAN_ACCESS_PRIVILEGE`

- `EC2_INSTANCE_VPC_ID` enum value added to enum `HierarchyFilterField`
- `RDS_INSTANCE_VPC_ID` enum value added to enum `HierarchyFilterField`
??? note "9 enum values added to enum `HierarchyObjectTypeEnum`"

    - `ANTHROPIC_CHILD_ORG`
    - `ANTHROPIC_CHILD_ORG_SETTINGS`
    - `ANTHROPIC_CHILD_ORG_USER`
    - `ANTHROPIC_DEVICE`
    - `ANTHROPIC_ORG`
    - `ANTHROPIC_ORG_SETTINGS`
    - `ANTHROPIC_USER_CLAUDE_CHAT`
    - `IRISDB_DATABASE`
    - `IRISDB_INSTANCE`

- `EC2_INSTANCE_VPC_ID` enum value added to enum `HierarchySortByField`
- `RDS_INSTANCE_VPC_ID` enum value added to enum `HierarchySortByField`
- `ANTHROPIC` enum value added to enum `InventoryCard`
- `ANTHROPIC_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `IRISDB_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
??? note "9 enum values added to enum `ManagedObjectType`"

    - `ANTHROPIC_CHILD_ORG`
    - `ANTHROPIC_CHILD_ORG_SETTINGS`
    - `ANTHROPIC_CHILD_ORG_USER`
    - `ANTHROPIC_DEVICE`
    - `ANTHROPIC_ORG`
    - `ANTHROPIC_ORG_SETTINGS`
    - `ANTHROPIC_USER_CLAUDE_CHAT`
    - `IRISDB_DATABASE`
    - `IRISDB_INSTANCE`

??? note "6 enum values added to enum `ObjectTypeEnum`"

    - `ANTHROPIC_CHILD_ORG_SETTINGS`
    - `ANTHROPIC_DEVICE`
    - `ANTHROPIC_ORG_SETTINGS`
    - `ANTHROPIC_USER_CLAUDE_CHAT`
    - `AZURE_DEVOPS_PROJECT_FIXED_OBJECT`
    - `IRISDB_INSTANCE`

??? note "3 enum values added to enum `Operation`"

    - `MANAGE_CDM_USER`
    - `VIEW_AGENT_CLOUD_SESSIONS`
    - `VIEW_CDM_USER`

- `QAUTH_BREAK_GLASS_CONFIG_PUT` enum value added to enum `PendingActionSubGroupTypeEnum`
- `RECOVER_TO_S3` enum value added to enum `PermissionsGroup`
??? note "8 enum values added to enum `PolarisReportViewType`"

    - `ACCOUNT_LIFECYCLE_REPORT`
    - `ACCOUNT_LOCKOUTS_REPORT`
    - `GPO_CAP_CHANGES_REPORT`
    - `GROUP_CHANGES_REPORT`
    - `GROUP_MEMBERSHIP_REPORT`
    - `IDENTITY_INVENTORY_REPORT`
    - `PASSWORD_CHANGE_HISTORY_REPORT`
    - `PRIVILEGED_IDENTITY_REPORT`

- `ANTHROPIC_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `IRISDB_INSTANCE_OBJECT_TYPE` enum value added to enum `SlaObjectType`
??? note "10 enum values added to enum `TableViewType`"

    - `ACCOUNT_LIFECYCLE_TABLE`
    - `ACCOUNT_LOCKOUTS_TABLE`
    - `CNP_PROTECTION_TASKS_DETAIL_BY_CLOUD_ACCOUNT_TABLE`
    - `CNP_RECOVERY_TASKS_DETAIL_BY_CLOUD_ACCOUNT_TABLE`
    - `GPO_CAP_CHANGES_TABLE`
    - `GROUP_CHANGES_TABLE`
    - `GROUP_MEMBERSHIP_ALL_TABLE`
    - `IDENTITY_INVENTORY_ALL_TABLE`
    - `PASSWORD_CHANGE_HISTORY_TABLE`
    - `PRIVILEGED_IDENTITY_TABLE`

- `DELETE_PHYSICAL_HOST` enum value added to enum `TprRule`
- `MANAGE_ENCRYPTION_SETTINGS` enum value added to enum `TprRule`
??? note "51 types added"

    - `ActivityClassification`
    - `ActivityClassificationSource`
    - `ActivityClassificationSourceType`
    - `AirGatewayProvisioningState`
    - `AirMcpGatewayConnectionData`
    - `AirUpdateMcpGatewayInput`
    - `AirUpdateMcpGatewayReply`
    - `AttributeNameValues`
    - `AwsFeatureTagBinding`
    - `AzureAdEventHubConnectionStatus`
    - `BackupWindowsForObjectsReply`
    - `CreateOnDemandS3TablesIcebergTableBackupInput`
    - `CreateOnDemandS3TablesIcebergTableBackupReply`
    - `DatabaseLogRetentionConfigEntryType`
    - `DatabaseLogRetentionConfigType`
    - `DatabaseLogRetentionInfoType`
    - `DevopsZeusState`
    - `EntraIdEventHubOnboarding`
    - `EntraIdEventHubOnboardingWithoutOAuth`
    - `FusionComputeUpdatedUnmountTimeInput`
    - `IcebergSlaConfig`
    - `IcebergSlaConfigInput`
    - `IcebergSnapshotSelectionStrategy`
    - `IrisdbSlaConfigInput`
    - `M365RecoveryPlanWorkloadSummary`
    - `MysqldbHaClusterConfigInput`
    - `MysqldbHaReplicaConfigInput`
    - `MysqldbHaReplicaConfigRole`
    - `MysqldbReplicaConnectionInfoInput`
    - `ObjectBackupWindowsEntry`
    - `PolicyInsight`
    - `PostgresTopologyReplicaInfo`
    - `PrincipalAttributeFilter`
    - `PrincipalAttributes`
    - `PrincipalAttributesConnection`
    - `PrincipalAttributesEdge`
    - `RecoverS3TablesIcebergTableSnapshotInput`
    - `RecoverS3TablesIcebergTableSnapshotReply`
    - `S3TablesIcebergExportToExistingTableRecoveryTarget`
    - `S3TablesIcebergExportToNewTableRecoveryTarget`
    - `S3TablesIcebergInPlaceRecoveryTarget`
    - `S3TablesIcebergInventoryStatsReply`
    - `SetObjectBackupWindowsInput`
    - `SigninAnomalyActor`
    - `SigninAnomalyMetadata`
    - `TagCondition`
    - `TagConditionKeyPrefix`
    - `TagConditionOperator`
    - `UpdateFusionComputeUnmountTimeInput`
    - `YearlyDaySpecInput`
    - `YearlyDaySpecification`

??? note "3 fields added to `ActivityEntry`"

    - `classification`
    - `classificationSources`
    - `classifiedOn`

??? note "3 fields added to `AzureAdDirectory`"

    - `doesEventHubIngestionRequireAzureSignIn`
    - `eventHubConnectionStatus`
    - `isEventHubIngestionEnabled`

- `isOpenstackStorageSnapshot` field added to `CdmSnapshot`
- `isOpenstackStorageSnapshot` input field added to `CdmSnapshotFilterInput`
??? note "13 fields added to `ClusterNodeStats`"

    - `diskUtilBasisPoints`
    - `loadAvg5MinMilli`
    - `nfacctTcpBackupAgentBytes`
    - `nfacctTcpEsxBytes`
    - `nfacctTcpIscsiBytes`
    - `nfacctTcpNfsBytes`
    - `nfacctTcpSmbBytes`
    - `snapshotStorageDelta`
    - `snapshotStorageIndex`
    - `snapshotStorageLive`
    - `snapshotStorageMetadata`
    - `storageEfficiencyRatio10k`
    - `uptimeSeconds`

??? note "3 input fields added to `CompleteAzureAdAppSetupInput`"

    - `eventHubOnboarding`
    - `eventHubOnboardingWithoutOauth`
    - `eventHubOnly`

- `sessionId` input field added to `DeleteAzureAdDirectoryInput`
- `feature` field added to `DevOpsGroupPermissions`
- `objectIds` field added to `EventDigestConfigInfo`
- `inactiveOwnerLocationIds` field added to `GetArchivalReaderInfoResp`
- `zeusState` field added to `GithubOrganization`
- `assignedSystemTags` field added to `GlobalSlaReply`
- `useExtensionWhitelist` field added to `HuntScanFileCriteria`
- `useExtensionWhitelist` input field added to `HuntScanFileCriteriaInputType`
- `backupSubnetCidr` input field added to `K8sClusterAddInput`
- `dataPathTransport` input field added to `K8sClusterAddInput`
- `backupSubnetCidr` input field added to `K8sClusterUpdateConfigInput`
- `dataPathTransport` input field added to `K8sClusterUpdateConfigInput`
- `backupSubnetCidr` input field added to `K8sManifestConfigInput`
- `dataPathTransport` input field added to `K8sManifestConfigInput`
- `classifiedOnRange` input field added to `ListActivitiesFilter`
- `lastSeenAtDateRange` input field added to `ListPolicyViolationsFilter`
- `workloadSummaries` field added to `M365AbrRecoveryPlan`
- `isTlsEnabled` field added to `ManagedVolumeNfsSettings`
??? note "5 fields added to `Mutation`"

    - `airUpdateMcpGateway`
    - `createOnDemandS3TablesIcebergTableBackup`
    - `recoverS3TablesIcebergTableSnapshot`
    - `setObjectBackupWindows`
    - `updateFusionComputeUnmountTime`

- `hasCapturedSchemas` field added to `MysqldbInstanceAppMetadata`
- `haClusterConfig` input field added to `MysqldbInstanceConfigInput`
- `icebergSlaConfig` field added to `ObjectSpecificConfigs`
- `icebergSlaConfigInput` input field added to `ObjectSpecificConfigsInput`
- `irisdbConfigInput` input field added to `ObjectSpecificConfigsInput`
- `caCertificates` field added to `PingFederateObjectsCount`
- `virtualHostNames` field added to `PingFederateObjectsCount`
??? note "3 fields added to `Query`"

    - `backupWindowsForObjects`
    - `principalAttributes`
    - `s3TablesIcebergInventoryStats`

- `databaseLogRetentionInfo` field added to `ReplicationSpecV2`
- `shouldExpandArchiveFiles` field added to `ThreatHuntConfig`
- `daysOfYear` field added to `YearlySnapshotSchedule`
- Input field `awsNativeId` of type `String` with default value "" was added to input object type `AwsGetPermissionPoliciesInput`
- Input field `objectIds` of type [String!] was added to input object type `EventDigestConfig`
- Input field `managedObjectTypeFilter` of type [ManagedObjectType!] was added to input object type `FailoverGroupWorkloadFilter`
- Input field `tagBindings` of type [AwsFeatureTagBinding!] was added to input object type `FeatureWithPermissionsGroups`
- Enum value FilterType.SECURITY_IDENTITY_EVENT_GPO_CHANGE_LABEL was deprecated with reason Use SECURITY_IDENTITY_EVENT_POLICY_INSIGHTS instead.
- Enum value HierarchyFilterField.AWS_VPC_ID was deprecated with reason Use EC2_INSTANCE_VPC_ID or RDS_INSTANCE_VPC_ID instead.
- Enum value HierarchySortByField.AWS_VPC_ID was deprecated with reason Use EC2_INSTANCE_VPC_ID or RDS_INSTANCE_VPC_ID instead.
- Input field `targetPrivilegeTypes` of type [PrivilegeType!] was added to input object type `IdentityFilter`
- Input field `classificationSources` of type [ActivityClassificationSourceType!] was added to input object type `ListActivitiesFilter`
- Input field `classifications` of type [ActivityClassification!] was added to input object type `ListActivitiesFilter`
- Input field `policyInsights` of type [PolicyInsight!] was added to input object type `ListActivitiesFilter`
- Input field `featuresWithPermissionsGroups` of type [FeatureWithPermissionsGroups!] was added to input object type `StartGitHubAppSetupInput`
- Input field `daysOfYear` of type [YearlyDaySpecInput!] was added to input object type `YearlySnapshotScheduleInput`

## July 27, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `altHostId` field removed from `AddcRecoverySpec`
- Input field `altHostId` was removed from input object type `AddcRecoverySpecInput`
- Input field `NutanixVmNicSpecInput.networkUuid` changed type from `String` to `UUID`
- Input field `EnableThreatMonitoringInput.status` changed type from `ThreatMonitoringEnablementStatusInput`! to `ThreatMonitoringEnablementStatusInput`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `ActiveDirectoryDomainController.missedSnapshotConnection`
- Argument last: Int added to field `ActiveDirectoryDomainController.missedSnapshotConnection`
- Argument before: String added to field `CdmHierarchySnappableNew.missedSnapshotConnection`
- Argument last: Int added to field `CdmHierarchySnappableNew.missedSnapshotConnection`
- Argument before: String added to field `Db2Database.missedSnapshotConnection`
- Argument last: Int added to field `Db2Database.missedSnapshotConnection`
- Argument before: String added to field `ExchangeDatabase.missedSnapshotConnection`
- Argument last: Int added to field `ExchangeDatabase.missedSnapshotConnection`
- Argument before: String added to field `FusionComputeVirtualMachine.missedSnapshotConnection`
- Argument last: Int added to field `FusionComputeVirtualMachine.missedSnapshotConnection`
- Argument before: String added to field `HyperVVirtualMachine.missedSnapshotConnection`
- Argument last: Int added to field `HyperVVirtualMachine.missedSnapshotConnection`
- Argument before: String added to field `KosmosSnappableHierarchyObjectType.missedSnapshotConnection`
- Argument last: Int added to field `KosmosSnappableHierarchyObjectType.missedSnapshotConnection`
- Argument before: String added to field `KubernetesProtectionSet.missedSnapshotConnection`
- Argument last: Int added to field `KubernetesProtectionSet.missedSnapshotConnection`
- Argument before: String added to field `KubernetesVirtualMachine.missedSnapshotConnection`
- Argument last: Int added to field `KubernetesVirtualMachine.missedSnapshotConnection`
- Argument before: String added to field `LinuxFileset.missedSnapshotConnection`
- Argument last: Int added to field `LinuxFileset.missedSnapshotConnection`
- Input field `ListWorkloadResourceSpecsInput.workloadType` default value changed from undefined to `VSPHERE_VIRTUAL_MACHINE`
- Argument before: String added to field `ManagedVolume.missedSnapshotConnection`
- Argument last: Int added to field `ManagedVolume.missedSnapshotConnection`
- Argument before: String added to field `MongoCollectionSet.missedSnapshotConnection`
- Argument last: Int added to field `MongoCollectionSet.missedSnapshotConnection`
- Argument before: String added to field `MongoSource.missedSnapshotConnection`
- Argument last: Int added to field `MongoSource.missedSnapshotConnection`
- Argument before: String added to field `MssqlDatabase.missedSnapshotConnection`
- Argument last: Int added to field `MssqlDatabase.missedSnapshotConnection`
- Argument before: String added to field `MysqldbInstance.missedSnapshotConnection`
- Argument last: Int added to field `MysqldbInstance.missedSnapshotConnection`
- Argument before: String added to field `NasFileset.missedSnapshotConnection`
- Argument last: Int added to field `NasFileset.missedSnapshotConnection`
- Argument before: String added to field `NutanixVm.missedSnapshotConnection`
- Argument last: Int added to field `NutanixVm.missedSnapshotConnection`
- Argument before: String added to field `OracleDataGuardGroup.missedSnapshotConnection`
- Argument last: Int added to field `OracleDataGuardGroup.missedSnapshotConnection`
- Argument before: String added to field `OracleDatabase.missedSnapshotConnection`
- Argument last: Int added to field `OracleDatabase.missedSnapshotConnection`
- Argument before: String added to field `PostgreSQLDbCluster.missedSnapshotConnection`
- Argument last: Int added to field `PostgreSQLDbCluster.missedSnapshotConnection`
- Argument before: String added to field `PureStorageProtectionGroupV1.missedSnapshotConnection`
- Argument last: Int added to field `PureStorageProtectionGroupV1.missedSnapshotConnection`
- Argument before: String added to field `PureStorageVolumeV1.missedSnapshotConnection`
- Argument last: Int added to field `PureStorageVolumeV1.missedSnapshotConnection`
- Argument before: String added to field `Query.adGroupMembers`
- Argument last: Int added to field `Query.adGroupMembers`
- Argument before: String added to field `Query.m365BackupStorageObjectRestorePoints`
- Argument last: Int added to field `Query.m365BackupStorageObjectRestorePoints`
- Default value VSPHERE_VIRTUAL_MACHINE was added to argument workloadTypeFilter on field `Query.recoveries`
- Input field `RecoveryPlanV2Input.workloadType` default value changed from undefined to `VSPHERE_VIRTUAL_MACHINE`
- Argument before: String added to field `SapHanaDatabase.missedSnapshotConnection`
- Argument last: Int added to field `SapHanaDatabase.missedSnapshotConnection`
- Argument before: String added to field `SapHanaSystem.missedSnapshotConnection`
- Argument last: Int added to field `SapHanaSystem.missedSnapshotConnection`
- Argument before: String added to field `ShareFileset.missedSnapshotConnection`
- Argument last: Int added to field `ShareFileset.missedSnapshotConnection`
- Argument before: String added to field `VcdVapp.missedSnapshotConnection`
- Argument last: Int added to field `VcdVapp.missedSnapshotConnection`
- Argument before: String added to field `VsphereVm.missedSnapshotConnection`
- Argument last: Int added to field `VsphereVm.missedSnapshotConnection`
- Argument before: String added to field `WindowsFileset.missedSnapshotConnection`
- Argument last: Int added to field `WindowsFileset.missedSnapshotConnection`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "4 enum values added to enum `ActivityObjectTypeEnum`"

    - `IRISDB_INSTANCE`
    - `POWER_PLATFORM_AI_FLOW`
    - `POWER_PLATFORM_DIALOG`
    - `POWER_PLATFORM_ORGANIZATION`

??? note "4 enum values added to enum `AuditObjectType`"

    - `IRISDB_INSTANCE`
    - `POWER_PLATFORM_AI_FLOW`
    - `POWER_PLATFORM_DIALOG`
    - `POWER_PLATFORM_ORGANIZATION`

- `EASTUS` enum value added to enum `AzureAdRegion`
- `CLOUD_COST_REPORT` enum value added to enum `CloudAccountFeature`
- `CLOUD_COST_DAILY` enum value added to enum `DataViewTypeEnum`
- `CLOUD_COST_MONTHLY` enum value added to enum `DataViewTypeEnum`
??? note "4 enum values added to enum `EventObjectType`"

    - `IRISDB_INSTANCE`
    - `POWER_PLATFORM_AI_FLOW`
    - `POWER_PLATFORM_DIALOG`
    - `POWER_PLATFORM_ORGANIZATION`

- `SECURITY_GPO_NO_LM_HASH` enum value added to enum `FilterType`
- `GPO_SETTING_NAME_NO_LM_HASH` enum value added to enum `GpoSettingName`
??? note "3 enum values added to enum `HierarchyFilterField`"

    - `IS_INFRASTRUCTURE_ALERTS_ENABLED`
    - `MYSQLDB_INSTANCE_CLUSTER_MODE`
    - `SAASAPPS_IS_HIDDEN`

- `RSC_TAG` enum value added to enum `HierarchyObjectTypeEnum`
- `TPR_BREAK_GLASS_ENROLLMENT` enum value added to enum `NotificationResourceType`
- `SURGICAL_RECOVERY` enum value added to enum `PermissionsGroup`
- `CLOUD_COST_REPORT` enum value added to enum `PolarisReportViewType`
- `SCRIPT_REPORT` enum value added to enum `PolarisReportViewType`
??? note "4 enum values added to enum `ReportAttribute`"

    - `CLOUD_COST_ACCOUNT`
    - `CLOUD_COST_ACCOUNT_ID`
    - `CLOUD_COST_PROVIDER`
    - `CLOUD_COST_TYPE`

- `COST_ANALYSIS` enum value added to enum `ReportCategory`
- `SCRIPT_REPORTS` enum value added to enum `ReportCategory`
??? note "6 enum values added to enum `ReportMeasure`"

    - `ARCHIVAL_STORAGE_COST`
    - `COMPUTE_COST`
    - `REPLICATION_COST`
    - `SOURCE_SNAPSHOT_COST`
    - `TOTAL_CLOUD_COST`
    - `TRANSIENT_RESOURCE_COST`

??? note "6 enum values added to enum `TableViewType`"

    - `CLOUD_COST_BY_ACCOUNT_NAME_TABLE`
    - `CLOUD_COST_BY_CLOUD_ACCOUNT_ID_TABLE`
    - `CLOUD_COST_BY_PROVIDER_TABLE`
    - `CLOUD_COST_EXPORT_TABLE`
    - `CLOUD_COST_TABLE`
    - `SCRIPT_REPORT_TABLE`

- `EDIT_TPR_BREAK_GLASS_CONFIG` enum value added to enum `TprRule`
- `OBJECT_BACKUP_WINDOW_CHANGE` enum value added to enum `TprRule`
- `objectBackupWindow` field added to `ActiveDirectoryDomain`
- `objectBackupWindow` field added to `ActiveDirectoryDomainController`
- `excludeValueRegex` field added to `Analyzer`
??? note "28 types added"

    - `ArchiveLayer`
    - `BackupWindowScope`
    - `BulkUpdateSupportTunnelInput`
    - `BulkUpdateSupportTunnelReply`
    - `ContainerArchiveDetails`
    - `Db2InstanceSummaryInstanceType`
    - `HypervHostVirtualSwitchesResult`
    - `HypervHostsVirtualSwitchesReply`
    - `HypervVirtualMachineNic`
    - `HypervVirtualMachineResourceSpec`
    - `M365ExchangeRecoveryPlanFilterLeaf`
    - `M365ExchangeRecoveryPlanFilterTree`
    - `M365IntRangeFilter`
    - `M365OneDriveRecoveryPlanFilterLeaf`
    - `M365OneDriveRecoveryPlanFilterTree`
    - `M365RecoveryPlanConditionTree`
    - `M365RecoveryPlanFilterComposite`
    - `M365RecoveryPlanFilterLeaf`
    - `M365RecoveryPlanFilterNode`
    - `M365SharePointRecoveryPlanFilterLeaf`
    - `M365SharePointRecoveryPlanFilterTree`
    - `M365StringListFilter`
    - `MysqlHaClusterInfo`
    - `ObjectBackupWindowStatus`
    - `PendingBackupWindowAssignmentStatus`
    - `RecoveryPlanFilterOp`
    - `SetObjectBackupWindowsTprReqChangesTemplate`
    - `WorkloadLastRecovery`

- `objectBackupWindow` field added to `AtlassianSite`
- `isSmartScanningEnabled` field added to `AwsAccountThreatAnalyticsEnablement`
- `serviceType` field added to `AwsAccountThreatAnalyticsEnablement`
- `objectBackupWindow` field added to `AwsNativeAccount`
- `objectBackupWindow` field added to `AwsNativeConfig`
- `objectBackupWindow` field added to `AwsNativeDynamoDbTable`
- `objectBackupWindow` field added to `AwsNativeEbsVolume`
- `objectBackupWindow` field added to `AwsNativeEc2Instance`
- `objectBackupWindow` field added to `AwsNativeRdsInstance`
- `objectBackupWindow` field added to `AwsNativeRegionHierarchyObject`
??? note "3 fields added to `AwsNativeS3Bucket`"

    - `cloudNativeApplications`
    - `isInfrastructureAlertsEnabled`
    - `objectBackupWindow`

- `objectBackupWindow` field added to `AzureAdDirectory`
- `objectBackupWindow` field added to `AzureDevOpsOrganization`
- `objectBackupWindow` field added to `AzureDevOpsProject`
- `tenantId` field added to `AzureDevOpsProject`
- `objectBackupWindow` field added to `AzureDevOpsRepository`
- `objectBackupWindow` field added to `AzureNativeManagedDisk`
- `objectBackupWindow` field added to `AzureNativeRegionManagedObject`
- `objectBackupWindow` field added to `AzureNativeResourceGroup`
- `objectBackupWindow` field added to `AzureNativeSubscription`
- `objectBackupWindow` field added to `AzureNativeVirtualMachine`
- `objectBackupWindow` field added to `AzurePostgresFlexibleServer`
- `objectBackupWindow` field added to `AzureSqlDatabaseDb`
- `objectBackupWindow` field added to `AzureSqlDatabaseServer`
- `objectBackupWindow` field added to `AzureSqlManagedInstanceDatabase`
- `objectBackupWindow` field added to `AzureSqlManagedInstanceServer`
- `objectBackupWindow` field added to `AzureStorageAccount`
- `isSmartScanningEnabled` field added to `AzureSubscriptionThreatAnalyticsEnablement`
- `objectBackupWindow` field added to `CassandraColumnFamily`
- `objectBackupWindow` field added to `CassandraKeyspace`
- `objectBackupWindow` field added to `CassandraSource`
- `objectBackupWindow` field added to `CloudDirectNasBucket`
- `objectBackupWindow` field added to `CloudDirectNasExport`
- `objectBackupWindow` field added to `CloudDirectNasNamespace`
- `objectBackupWindow` field added to `CloudDirectNasShare`
- `objectBackupWindow` field added to `CloudDirectNasSystem`
- `azureKeyVaultKey` input field added to `CreateCloudNativeAzureStorageSettingInput`
- `azureKeyVaultKey` input field added to `CreateCloudNativeRcvAzureStorageSettingInput`
??? note "3 fields added to `Db2Database`"

    - `backupCompressionLibraryPath`
    - `isBackupCompressionEnabled`
    - `objectBackupWindow`

- `objectBackupWindow` field added to `Db2Instance`
- `instanceType` field added to `Db2InstanceSummary`
- `objectBackupWindow` field added to `Dynamics365Organization`
- `isSmartScanningEnabled` input field added to `EnableThreatMonitoringInput`
- `isYaraProcessingEnabled` input field added to `EnableThreatMonitoringInput`
- `objectBackupWindow` field added to `ExchangeDag`
- `objectBackupWindow` field added to `ExchangeDatabase`
- `objectBackupWindow` field added to `ExchangeHost`
- `objectBackupWindow` field added to `ExchangeServer`
- `objectBackupWindow` field added to `FailoverClusterApp`
- `archiveRelativePath` field added to `FileMatch`
- `isInsideArchive` field added to `FileMatch`
- `objectBackupWindow` field added to `FilesetTemplate`
- `recoveryPointInTime` input field added to `ForestRecoveryGlobalConfig`
- `objectBackupWindow` field added to `FusionComputeCluster`
- `objectBackupWindow` field added to `FusionComputeDatastore`
- `objectBackupWindow` field added to `FusionComputeHost`
- `unmountTimestamp` field added to `FusionComputeMountDetail`
- `objectBackupWindow` field added to `FusionComputeNetwork`
- `objectBackupWindow` field added to `FusionComputeSite`
- `objectBackupWindow` field added to `FusionComputeVirtualMachine`
- `objectBackupWindow` field added to `FusionComputeVrm`
- `objectBackupWindow` field added to `GcpAlloyDbCluster`
- `objectBackupWindow` field added to `GcpCloudSqlInstance`
- `objectBackupWindow` field added to `GcpNativeDisk`
- `objectBackupWindow` field added to `GcpNativeGceInstance`
- `objectBackupWindow` field added to `GcpNativeProject`
- `isSmartScanningEnabled` field added to `GcpProjectThreatAnalyticsEnablement`
- `isSmartScanningEnabled` field added to `GetLambdaConfigReply`
- `objectBackupWindow` field added to `GithubOrganization`
- `objectBackupWindow` field added to `GithubRepository`
- `objectBackupWindow` field added to `GlueIcebergCatalog`
- `objectBackupWindow` field added to `GlueIcebergDatabase`
- `objectBackupWindow` field added to `GlueIcebergTable`
- `objectBackupWindow` field added to `GoogleWorkspaceOrg`
- `objectBackupWindow` field added to `HostFailoverCluster`
- `objectBackupWindow` field added to `HostShare`
- `objectBackupWindow` field added to `HyperVCluster`
- `objectBackupWindow` field added to `HyperVSCVMM`
- `objectBackupWindow` field added to `HyperVVirtualMachine`
- `objectBackupWindow` field added to `HypervServer`
- `icebergNativeCommitTime` field added to `IcebergTableSpecificSnapshot`
- `objectBackupWindow` field added to `K8sCluster`
??? note "3 fields added to `K8sClusterSummary`"

    - `maxConcurrentAgents`
    - `maxPvcsPerAgent`
    - `pvcGroupingStrategy`

- `objectBackupWindow` field added to `K8sNamespace`
- `objectBackupWindow` field added to `KubernetesCluster`
- `objectBackupWindow` field added to `KubernetesNamespaceType`
- `objectBackupWindow` field added to `KubernetesProtectionSet`
- `objectBackupWindow` field added to `KubernetesVirtualMachine`
- `objectBackupWindow` field added to `LinuxFileset`
??? note "3 fields added to `M365AbrRecoveryPlan`"

    - `conditionTree`
    - `lastNumberOfDays`
    - `workloadTypes`

- `objectBackupWindow` field added to `M365BackupStorageGroup`
- `objectBackupWindow` field added to `M365BackupStorageMailbox`
- `objectBackupWindow` field added to `M365BackupStorageOnedrive`
- `objectBackupWindow` field added to `M365BackupStorageOrg`
- `objectBackupWindow` field added to `M365BackupStorageSite`
- `objectBackupWindow` field added to `ManagedVolume`
- `objectBackupWindow` field added to `ManagedVolumeMount`
- `isTlsEnabled` field added to `ManagedVolumeNFSSettings`
- `isTlsEnabled` input field added to `ManagedVolumeNFSSettingsInput`
- `isTlsEnabledAtSnapshot` field added to `ManagedVolumeSnapshotSummary`
- `objectBackupWindow` field added to `MongoCollection`
- `objectBackupWindow` field added to `MongoCollectionSet`
- `objectBackupWindow` field added to `MongoDatabase`
- `objectBackupWindow` field added to `MongoSource`
- `objectBackupWindow` field added to `MongodbCollection`
- `objectBackupWindow` field added to `MongodbDatabase`
- `objectBackupWindow` field added to `MongodbSource`
- `objectBackupWindow` field added to `MssqlAvailabilityGroup`
- `objectBackupWindow` field added to `MssqlDatabase`
- `objectBackupWindow` field added to `MssqlHost`
- `objectBackupWindow` field added to `MssqlInstance`
- `bulkUpdateSupportTunnel` field added to `Mutation`
- `objectBackupWindow` field added to `MysqldbDatabase`
??? note "3 fields added to `MysqldbInstance`"

    - `clusterMode`
    - `mysqlHaClusterInfo`
    - `objectBackupWindow`

- `objectBackupWindow` field added to `NasFileset`
- `objectBackupWindow` field added to `NasNamespace`
- `objectBackupWindow` field added to `NasShare`
- `objectBackupWindow` field added to `NasSystem`
- `objectBackupWindow` field added to `NasVolume`
- `objectBackupWindow` field added to `NutanixCategory`
- `objectBackupWindow` field added to `NutanixCategoryValue`
- `objectBackupWindow` field added to `NutanixCluster`
- `objectBackupWindow` field added to `NutanixPrismCentral`
- `objectBackupWindow` field added to `NutanixVm`
- `networkUuid` field added to `NutanixVmNicSpec`
- `objectBackupWindow` field added to `O365Calendar`
- `objectBackupWindow` field added to `O365Group`
- `objectBackupWindow` field added to `O365Mailbox`
- `objectBackupWindow` field added to `O365Onedrive`
- `objectBackupWindow` field added to `O365Org`
- `objectBackupWindow` field added to `O365SharepointDrive`
- `objectBackupWindow` field added to `O365SharepointList`
- `objectBackupWindow` field added to `O365Site`
- `objectBackupWindow` field added to `O365Teams`
- `objectBackupWindow` field added to `O365User`
- `objectBackupWindow` field added to `OracleDataGuardGroup`
- `objectBackupWindow` field added to `OracleDatabase`
- `objectBackupWindow` field added to `OracleHost`
- `objectBackupWindow` field added to `OracleRac`
- `objectBackupWindow` field added to `PhysicalHost`
- `objectBackupWindow` field added to `PostgreSQLDatabase`
- `objectBackupWindow` field added to `PostgreSQLDbCluster`
- `objectBackupWindow` field added to `PowerPlatformEnvironment`
- `powerOn` input field added to `ProxmoxVmExportSnapshotJobConfigInput`
- `objectBackupWindow` field added to `PureStorageArrayV1`
- `objectBackupWindow` field added to `PureStorageProtectionGroupV1`
- `objectBackupWindow` field added to `PureStorageVolumeV1`
- `hypervHostsVirtualSwitches` field added to `Query`
??? note "5 fields added to `RcvActionsTprReqChangesTemplate`"

    - `currentRedundancy`
    - `currentTier`
    - `requestedRedundancy`
    - `requestedTier`
    - `vaultId`

- `workloadsLastRecovery` field added to `RecoveryPlanV2`
- `objectBackupWindow` field added to `S3TablesIcebergCatalog`
- `objectBackupWindow` field added to `S3TablesIcebergNamespace`
- `objectBackupWindow` field added to `S3TablesIcebergTable`
- `objectBackupWindow` field added to `SalesforceObject`
- `archivalEnabled` field added to `SalesforceOrganization`
- `objectBackupWindow` field added to `SalesforceOrganization`
- `objectBackupWindow` field added to `SapHanaDatabase`
- `isCompressionEnabled` field added to `SapHanaDatabaseInfoObject`
- `objectBackupWindow` field added to `SapHanaSystem`
- `objectBackupWindow` field added to `ShareFileset`
- `isInfrastructureAlertsEnabled` input field added to `SnappableFilterInput`
- `isInfrastructureAlertsEnabled` input field added to `SnappableFilterInputWithSearch`
- `isInfrastructureAlertsEnabled` input field added to `SnappableGroupByFilterInput`
- `awsServiceType` field added to `ThreatAnalyticsEnablementItem`
- `isYaraProcessingEnabled` field added to `ThreatAnalyticsEnablementItem`
- `isSmartScanningEnabled` input field added to `ThreatMonitoringEnablementStatusInput`
- `containerArchiveDetails` field added to `ThreatMonitoringFileMatchDetailsV2`
- `objectBackupWindow` field added to `Vcd`
- `objectBackupWindow` field added to `VcdOrg`
- `objectBackupWindow` field added to `VcdOrgVdc`
- `objectBackupWindow` field added to `VcdVapp`
- `objectBackupWindow` field added to `VcdVimServer`
- `objectBackupWindow` field added to `VsphereComputeCluster`
- `objectBackupWindow` field added to `VsphereDatacenter`
- `objectBackupWindow` field added to `VsphereDatastore`
- `objectBackupWindow` field added to `VsphereDatastoreCluster`
- `objectBackupWindow` field added to `VsphereFolder`
- `objectBackupWindow` field added to `VsphereHost`
- `objectBackupWindow` field added to `VsphereNetwork`
- `objectBackupWindow` field added to `VsphereResourcePool`
- `objectBackupWindow` field added to `VsphereTag`
- `objectBackupWindow` field added to `VsphereTagCategory`
- `objectBackupWindow` field added to `VsphereVcenter`
- `objectBackupWindow` field added to `VsphereVm`
- `objectBackupWindow` field added to `WindowsCluster`
- `objectBackupWindow` field added to `WindowsFileset`
- `hypervVm` field added to `WorkloadSpecificResourceSpec`
- Input field `excludeValueRegex` of type `String` with default value "" was added to input object type `CreateCustomAnalyzerInput`
- Input field `excludeValueRegex` of type `String` with default value "" was added to input object type `DataTypeDefinition`
- Field `objectBackupWindow` was added to interface ActiveDirectoryDomainDescendantType
- Field `objectBackupWindow` was added to interface ActiveDirectoryDomainPhysicalChildType
- Field `objectBackupWindow` was added to interface AwsNativeAccountDescendantType
- Field `objectBackupWindow` was added to interface AwsNativeAccountLogicalChildType
- Field `objectBackupWindow` was added to interface AwsNativeHierarchyObject
- Field `objectBackupWindow` was added to interface AzureNativeHierarchyObjectType
- Field `objectBackupWindow` was added to interface CassandraKeyspaceDescendantType
- Field `objectBackupWindow` was added to interface CassandraKeyspacePhysicalChildType
- Field `objectBackupWindow` was added to interface CassandraSourceDescendantType
- Field `objectBackupWindow` was added to interface CassandraSourcePhysicalChildType
- Field `objectBackupWindow` was added to interface CdmHierarchyObject
- Field `objectBackupWindow` was added to interface CdmHierarchySnappableNew
- Field `objectBackupWindow` was added to interface CloudDirectHierarchyObject
- Field `objectBackupWindow` was added to interface CloudDirectHierarchyWorkload
- Field `objectBackupWindow` was added to interface CloudDirectNasNamespaceDescendantType
- Field `objectBackupWindow` was added to interface CloudDirectNasNamespaceLogicalChildType
- Field `objectBackupWindow` was added to interface CloudDirectNasSystemDescendantType
- Field `objectBackupWindow` was added to interface CloudDirectNasSystemLogicalChildType
- Field `objectBackupWindow` was added to interface Db2InstanceDescendantType
- Field `objectBackupWindow` was added to interface Db2InstancePhysicalChildType
- Field `objectBackupWindow` was added to interface ExchangeDagDescendantType
- Field `objectBackupWindow` was added to interface ExchangeHostDescendantType
- Field `objectBackupWindow` was added to interface ExchangeHostPhysicalChildType
- Field `objectBackupWindow` was added to interface ExchangeServerDescendantType
- Field `objectBackupWindow` was added to interface FailoverClusterAppDescendantType
- Field `objectBackupWindow` was added to interface FailoverClusterAppPhysicalChildType
- Field `objectBackupWindow` was added to interface FailoverClusterTopLevelDescendantType
- Field `objectBackupWindow` was added to interface FilesetTemplateDescendantType
- Field `objectBackupWindow` was added to interface FilesetTemplatePhysicalChildType
- Field `objectBackupWindow` was added to interface FusionComputeClusterDescendant
- Field `objectBackupWindow` was added to interface FusionComputeClusterPhysicalChildType
- Field `objectBackupWindow` was added to interface FusionComputeHostDescendant
- Field `objectBackupWindow` was added to interface FusionComputeHostPhysicalChildType
- Field `objectBackupWindow` was added to interface FusionComputeSiteDescendant
- Field `objectBackupWindow` was added to interface FusionComputeSitePhysicalChildType
- Field `objectBackupWindow` was added to interface FusionComputeVrmDescendant
- Field `objectBackupWindow` was added to interface FusionComputeVrmPhysicalChildType
- Field `objectBackupWindow` was added to interface GcpNativeHierarchyObject
- Field `objectBackupWindow` was added to interface GcpNativeProjectDescendantType
- Field `objectBackupWindow` was added to interface GcpNativeProjectLogicalChildType
- Field `objectBackupWindow` was added to interface HierarchyObject
- Field `objectBackupWindow` was added to interface HierarchySnappable
- Field `objectBackupWindow` was added to interface HostFailoverClusterDescendantType
- Field `objectBackupWindow` was added to interface HostFailoverClusterPhysicalChildType
- Field `objectBackupWindow` was added to interface HostShareDescendantType
- Field `objectBackupWindow` was added to interface HostSharePhysicalChildType
- Field `objectBackupWindow` was added to interface HyperVClusterDescendantType
- Field `objectBackupWindow` was added to interface HyperVClusterLogicalChildType
- Field `objectBackupWindow` was added to interface HyperVSCVMMDescendantType
- Field `objectBackupWindow` was added to interface HyperVSCVMMLogicalChildType
- Field `objectBackupWindow` was added to interface HypervServerDescendantType
- Field `objectBackupWindow` was added to interface HypervServerLogicalChildType
- Field `objectBackupWindow` was added to interface HypervTopLevelDescendantType
- Field `objectBackupWindow` was added to interface K8sClusterDescendant
- Field `objectBackupWindow` was added to interface KosmosHierarchyObjectType
- Field `objectBackupWindow` was added to interface KosmosLeafHierarchyObjectType
- Field `objectBackupWindow` was added to interface KosmosParentHierarchyObjectDescendantType
- Field `objectBackupWindow` was added to interface KosmosParentHierarchyObjectPhysicalChildType
- Field `objectBackupWindow` was added to interface KosmosParentHierarchyObjectType
- Field `objectBackupWindow` was added to interface KosmosSnappableHierarchyObjectType
- Field `objectBackupWindow` was added to interface KubernetesClusterDescendant
- Field `objectBackupWindow` was added to interface KubernetesLabelDescendant
- Field `objectBackupWindow` was added to interface KubernetesNamespaceDescendant
- Field `objectBackupWindow` was added to interface ManagedVolumeDescendantType
- Field `objectBackupWindow` was added to interface ManagedVolumePhysicalChildType
- Field `objectBackupWindow` was added to interface MicrosoftGroup
- Field `objectBackupWindow` was added to interface MicrosoftMailbox
- Field `objectBackupWindow` was added to interface MicrosoftOnedrive
- Field `objectBackupWindow` was added to interface MicrosoftOrg
- Field `objectBackupWindow` was added to interface MicrosoftSite
- Field `objectBackupWindow` was added to interface MongoCollectionSetDescendantType
- Field `objectBackupWindow` was added to interface MongoCollectionSetPhysicalChildType
- Field `objectBackupWindow` was added to interface MongoDatabaseDescendantType
- Field `objectBackupWindow` was added to interface MongoDatabasePhysicalChildType
- Field `objectBackupWindow` was added to interface MongoSourceDescendantType
- Field `objectBackupWindow` was added to interface MongoSourcePhysicalChildType
- Field `objectBackupWindow` was added to interface MongodbDatabaseDescendantType
- Field `objectBackupWindow` was added to interface MongodbDatabasePhysicalChildType
- Field `objectBackupWindow` was added to interface MongodbSourceDescendantType
- Field `objectBackupWindow` was added to interface MongodbSourcePhysicalChildType
- Field `objectBackupWindow` was added to interface MssqlAvailabilityGroupDescendantType
- Field `objectBackupWindow` was added to interface MssqlAvailabilityGroupLogicalChildType
- Field `objectBackupWindow` was added to interface MssqlHostDescendantType
- Field `objectBackupWindow` was added to interface MssqlHostPhysicalChildType
- Field `objectBackupWindow` was added to interface MssqlInstanceDescendantType
- Field `objectBackupWindow` was added to interface MssqlInstanceLogicalChildType
- Field `objectBackupWindow` was added to interface MssqlTopLevelDescendantType
- Field `objectBackupWindow` was added to interface NasNamespaceDescendantType
- Field `objectBackupWindow` was added to interface NasNamespaceLogicalChildType
- Field `objectBackupWindow` was added to interface NasShareDescendantType
- Field `objectBackupWindow` was added to interface NasShareLogicalChildType
- Field `objectBackupWindow` was added to interface NasSystemDescendantType
- Field `objectBackupWindow` was added to interface NasSystemLogicalChildType
- Field `objectBackupWindow` was added to interface NasVolumeDescendantType
- Field `objectBackupWindow` was added to interface NasVolumeLogicalChildType
- Field `objectBackupWindow` was added to interface NutanixCategoryDescendantType
- Field `objectBackupWindow` was added to interface NutanixCategoryLogicalChildType
- Field `objectBackupWindow` was added to interface NutanixCategoryValueDescendantType
- Field `objectBackupWindow` was added to interface NutanixCategoryValueLogicalChildType
- Field `objectBackupWindow` was added to interface NutanixClusterDescendantType
- Field `objectBackupWindow` was added to interface NutanixClusterLogicalChildType
- Field `objectBackupWindow` was added to interface NutanixPrismCentralDescendantType
- Field `objectBackupWindow` was added to interface NutanixPrismCentralLogicalChildType
- Field `objectBackupWindow` was added to interface NutanixTopLevelDescendantType
- Field `objectBackupWindow` was added to interface O365OrgDescendant
- Field `objectBackupWindow` was added to interface O365UserDescendant
- Field `objectBackupWindow` was added to interface OracleDataGuardGroupDescendantType
- Field `objectBackupWindow` was added to interface OracleDataGuardGroupLogicalChildType
- Field `objectBackupWindow` was added to interface OracleHostDescendantType
- Field `objectBackupWindow` was added to interface OracleHostLogicalChildType
- Field `objectBackupWindow` was added to interface OracleRacDescendantType
- Field `objectBackupWindow` was added to interface OracleRacLogicalChildType
- Field `objectBackupWindow` was added to interface OracleTopLevelDescendantType
- Field `objectBackupWindow` was added to interface PhysicalHostDescendantType
- Field `objectBackupWindow` was added to interface PhysicalHostPhysicalChildType
- Field `objectBackupWindow` was added to interface PolarisHierarchyObject
- Field `objectBackupWindow` was added to interface PolarisHierarchySnappable
- Field `objectBackupWindow` was added to interface PureStorageArrayDescendantV1
- Field `objectBackupWindow` was added to interface PureStorageArrayLogicalChildType
- Field `objectBackupWindow` was added to interface SaasAppsOrganization
- Field `objectBackupWindow` was added to interface SapHanaSystemDescendantType
- Field `objectBackupWindow` was added to interface SapHanaSystemPhysicalChildType
- Field `objectBackupWindow` was added to interface VcdCatalogDescendantType
- Field `objectBackupWindow` was added to interface VcdCatalogLogicalChildType
- Field `objectBackupWindow` was added to interface VcdDescendantType
- Field `objectBackupWindow` was added to interface VcdLogicalChildType
- Field `objectBackupWindow` was added to interface VcdOrgDescendantType
- Field `objectBackupWindow` was added to interface VcdOrgLogicalChildType
- Field `objectBackupWindow` was added to interface VcdOrgVdcDescendantType
- Field `objectBackupWindow` was added to interface VcdOrgVdcLogicalChildType
- Field `objectBackupWindow` was added to interface VcdTopLevelDescendantType
- Field `objectBackupWindow` was added to interface VcdVappDescendantType
- Field `objectBackupWindow` was added to interface VcdVappLogicalChildType
- Field `objectBackupWindow` was added to interface VsphereComputeClusterDescendantType
- Field `objectBackupWindow` was added to interface VsphereComputeClusterPhysicalChildType
- Field `objectBackupWindow` was added to interface VsphereContentLibraryDescendantType
- Field `objectBackupWindow` was added to interface VsphereContentLibraryLibraryChildType
- Field `objectBackupWindow` was added to interface VsphereDatacenterDescendantType
- Field `objectBackupWindow` was added to interface VsphereDatacenterFolderDescendantType
- Field `objectBackupWindow` was added to interface VsphereDatacenterFolderLogicalChildType
- Field `objectBackupWindow` was added to interface VsphereDatacenterFolderPhysicalChildType
- Field `objectBackupWindow` was added to interface VsphereDatacenterLogicalChildType
- Field `objectBackupWindow` was added to interface VsphereDatacenterPhysicalChildType
- Field `objectBackupWindow` was added to interface VsphereDatastoreClusterDescendantType
- Field `objectBackupWindow` was added to interface VsphereDatastoreClusterPhysicalChildType
- Field `objectBackupWindow` was added to interface VsphereFolderDescendantType
- Field `objectBackupWindow` was added to interface VsphereFolderLogicalChildType
- Field `objectBackupWindow` was added to interface VsphereHostDescendantType
- Field `objectBackupWindow` was added to interface VsphereHostPhysicalChildType
- Field `objectBackupWindow` was added to interface VsphereResourcePoolDescendantType
- Field `objectBackupWindow` was added to interface VsphereResourcePoolPhysicalChildType
- Field `objectBackupWindow` was added to interface VsphereTagCategoryDescendantType
- Field `objectBackupWindow` was added to interface VsphereTagCategoryTagChildType
- Field `objectBackupWindow` was added to interface VsphereTagDescendantType
- Field `objectBackupWindow` was added to interface VsphereTagTagChildType
- Field `objectBackupWindow` was added to interface VsphereVcenterDescendantType
- Field `objectBackupWindow` was added to interface VsphereVcenterLibraryChildType
- Field `objectBackupWindow` was added to interface VsphereVcenterLogicalChildType
- Field `objectBackupWindow` was added to interface VsphereVcenterPhysicalChildType
- Field `objectBackupWindow` was added to interface VsphereVcenterTagChildType
- Field `objectBackupWindow` was added to interface WindowsClusterDescendantType
- Field `objectBackupWindow` was added to interface WindowsClusterLogicalChildType

## July 20, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "4 types removed"

    - `Datastore`
    - `VsphereLoginInfoInput`
    - `VsphereVmListEsxiDatastoresInput`
    - `VsphereVmListEsxiDatastoresReply`

- `vsphereVmListEsxiDatastores` field removed from `Mutation`
- `resourceDeletedAt` field added to `AnomalyResult`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Enum value `AZURE_GRS` (deprecated) was removed from enum `RcvRedundancy`
- Enum value `AZURE_LRS` (deprecated) was removed from enum `RcvRedundancy`
- Enum value `AZURE_ZRS` (deprecated) was removed from enum `RcvRedundancy`
- Enum value `UNKNOWN_AZURE_REDUNDANCY` (deprecated) was removed from enum `RcvRedundancy`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument before: String added to field `Query.azureAdObjectsByType`
- Argument last: Int added to field `Query.azureAdObjectsByType`
- Argument before: String added to field `Query.snappableOnedriveSearch`
- Argument last: Int added to field `Query.snappableOnedriveSearch`
- Argument before: String added to field `Query.snappableSharepointDriveSearch`
- Argument last: Int added to field `Query.snappableSharepointDriveSearch`
- Argument before: String added to field `Query.snappableSharepointListSearch`
- Argument last: Int added to field `Query.snappableSharepointListSearch`
- Argument before: String added to field `Query.snapshotOnedriveSearch`
- Argument last: Int added to field `Query.snapshotOnedriveSearch`
- Argument before: String added to field `Query.snapshotSharepointDriveSearch`
- Argument last: Int added to field `Query.snapshotSharepointDriveSearch`
- Member SigninAnomalyViolationDetails was added to `Union` type ViolationDetailsUnion

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `ACTIVE_DIRECTORY_OBJECT_TYPE_SITES_CONTAINER` enum value added to enum `ActiveDirectoryObjectType`
- `ACTIVE_DIRECTORY_OBJECT_TYPE_SUBNET_CONTAINER` enum value added to enum `ActiveDirectoryObjectType`
- `RUBRIK_AI` enum value added to enum `ActorType`
- `AGENT_CLOUD_CONNECTION` enum value added to enum `AuditObjectType`
- `OAUTH2` enum value added to enum `AuthenticationTypeV2`
- `GATEWAY_KMS_KEY_ARN` enum value added to enum `AwsCloudExternalArtifact`
- `PAUSED` enum value added to enum `CoordinatorLabel`
- `SECURITY_SIGNIN_ANOMALY_PER_CAP_SPIKE` enum value added to enum `FilterType`
- `PING_FEDERATE` enum value added to enum `IdpType`
- `SAIL_POINT` enum value added to enum `IntegrationType`
- `PING_FEDERATE` enum value added to enum `InventoryCard`
??? note "6 enum values added to enum `PermissionsGroup`"

    - `BASIC_2`
    - `GATEWAY_KEY_CREATION`
    - `INVENTORY_GENERATION`
    - `RECOVERY_2`
    - `RECOVERY_3`
    - `RECOVERY_4`

- `SALESFORCE_ARCHIVAL` enum value added to enum `ProductName`
??? note "4 enum values added to enum `SaasAppType`"

    - `ANTHROPIC_CHAT`
    - `ANTHROPIC_CODE`
    - `ANTHROPIC_COWORK`
    - `ANTHROPIC_SETTINGS`

- `ANTHROPIC_CLOUD_ORG` enum value added to enum `SaasOrgType`
- `ANTHROPIC_ENDPOINT_ORG` enum value added to enum `SaasOrgType`
- `MARIADB_OBJECT_TYPE` enum value added to enum `SlaObjectType`
??? note "4 enum values added to enum `UserAuditObjectTypeEnum`"

    - `AGENT_CLOUD_ALERT`
    - `AGENT_CLOUD_CONNECTION`
    - `AGENT_CLOUD_POLICY`
    - `AGENT_CLOUD_VIOLATION`

??? note "18 fields added to `ActiveDirectoryAppMetadata`"

    - `attributeVersionNumberOpt`
    - `configDir`
    - `dcMetadataOpt`
    - `firmwareTypeOpt`
    - `isDataIntegrityPerformed`
    - `isHashRecalculatedOnCluster`
    - `isHashRecalculatedOnHost`
    - `isUmdUploaded`
    - `ntdsDbDir`
    - `ntdsLogDir`
    - `ntdsPageSize`
    - `osBuildVersionOpt`
    - `rubrikBackupServiceInstallPath`
    - `snapshotDebugInfo`
    - `sysvolDir`
    - `tlsAtSnapshotOpt`
    - `umdFilePath`
    - `versionIdOpt`

- `sites` field added to `ActiveDirectoryObjectsCount`
- `trustedDomains` field added to `ActiveDirectoryObjectsCount`
??? note "158 types added"

    - `ActiveDirectorySnapshotDebugInfo`
    - `AddStorageArrayV1Input`
    - `AddcRecoverySpec`
    - `AddcRecoverySpecInput`
    - `AdfrHostSpec`
    - `AdfrHostSpecInput`
    - `AdfrRecoverySpec`
    - `AdfrRecoverySpecInput`
    - `AllWorkloadsRecoveryInfoInput`
    - `AllWorkloadsRecoveryInfoReply`
    - `AwsEc2InstanceRecoverySpec`
    - `AwsEc2InstanceRecoverySpecInput`
    - `AwsGatewayKmsKeyArnEntryInput`
    - `AwsRdsInstanceRecoverySpec`
    - `AwsRdsInstanceRecoverySpecInput`
    - `AzureDevOpsProjectFixedObjectCounts`
    - `AzureNativeVmRecoverySpec`
    - `AzureNativeVmRecoverySpecInput`
    - `ChildRecoverySpecMapV2`
    - `ChildRecoverySpecMapV2Input`
    - `ClusterUnsupportedWorkloadState`
    - `CreatePureStorageProtectionGroupSnapshotInput`
    - `CreateRecoveryPlanV2Input`
    - `CreateRecoveryPlanV2Reply`
    - `CreateRecoverySpecsInput`
    - `CreateRecoverySpecsReply`
    - `DcMetadata`
    - `DefenderIngestionStatus`
    - `DetectionWindow`
    - `DownloadPureStorageProtectionGroupSnapshotFromLocationInput`
    - `ExportPureStorageProtectionGroupSnapshotInput`
    - `IntegrationIngestionStatus`
    - `ListSourceRecoverySpecsReq`
    - `MariadbSlaConfig`
    - `MariadbSlaConfigInput`
    - `NetworkAdapterType`
    - `NetworkType`
    - `NutanixComputeTarget`
    - `NutanixComputeTargetInput`
    - `NutanixVmNicSpec`
    - `NutanixVmNicSpecInput`
    - `NutanixVmRecoverySpec`
    - `NutanixVmRecoverySpecInput`
    - `NutanixVmVolumeSpec`
    - `NutanixVmVolumeSpecInput`
    - `PerCapSpikeDetails`
    - `PingFederateAppMetadata`
    - `PingFederateObjectsCount`
    - `PureStorageArrayDescendantV1`
    - `PureStorageArrayDescendantV1Connection`
    - `PureStorageArrayDescendantV1Edge`
    - `PureStorageArrayLogicalChildType`
    - `PureStorageArrayLogicalChildTypeConnection`
    - `PureStorageArrayLogicalChildTypeEdge`
    - `PureStorageArrayV1`
    - `PureStorageArrayV1Connection`
    - `PureStorageArrayV1Edge`
    - `PureStorageProtectionGroupExportSnapshotJobConfigInput`
    - `PureStorageProtectionGroupForceFullRequestInput`
    - `PureStorageProtectionGroupQuiesceCandidatesInput`
    - `PureStorageProtectionGroupRefV1`
    - `PureStorageProtectionGroupSnapshotSummary`
    - `PureStorageProtectionGroupSnapshotSummaryListResponse`
    - `PureStorageProtectionGroupSummary`
    - `PureStorageProtectionGroupSummarySnapshotConsistencyMandate`
    - `PureStorageProtectionGroupUpdateConfigInput`
    - `PureStorageProtectionGroupUpdateConfigSnapshotConsistencyMandate`
    - `PureStorageProtectionGroupV1`
    - `PureStorageProtectionGroupV1Connection`
    - `PureStorageProtectionGroupV1Edge`
    - `PureStorageProtectionGroupVolumeDetail`
    - `PureStorageProtectionGroupVolumeExclusionsResponse`
    - `PureStorageProtectionGroupVolumeExclusionsUpdateInput`
    - `PureStorageSnapshotDownloadRequestInput`
    - `PureStorageVolumeExclusionInfoInput`
    - `PureStorageVolumeForceFullInfo`
    - `PureStorageVolumeForceFullInfoInput`
    - `PureStorageVolumeV1`
    - `PureStorageVolumeV1Connection`
    - `PureStorageVolumeV1Edge`
    - `QueryPureStorageProtectionGroupSnapshotInput`
    - `QuiesceCandidate`
    - `QuiesceCandidateListResponse`
    - `QuiesceCandidateTargetType`
    - `QuiesceTarget`
    - `QuiesceTargetInput`
    - `QuiesceTargetTargetType`
    - `RecoverableRange`
    - `RecoveryCoverage`
    - `RecoveryPlanChildV2`
    - `RecoveryPlanInfo`
    - `RecoveryPlanLocationInput`
    - `RecoveryPlanRecoverySpecMap`
    - `RecoveryPlanRecoverySpecMapInput`
    - `RecoveryPlanV2`
    - `RecoveryPlanV2Input`
    - `RecoverySpecConfig`
    - `RecoverySpecConfigEntry`
    - `RecoverySpecConfigInput`
    - `RecoverySpecConfigInputEntry`
    - `RecoverySpecInfo`
    - `RecoverySpecTypeV2`
    - `RecoverySpecsInput`
    - `RecoverySpecsReply`
    - `RecoveryState`
    - `RequestPureStorageProtectionGroupForceFullSnapshotInput`
    - `RequestPureStorageProtectionGroupForceFullSnapshotReply`
    - `RpoLagInfoV2`
    - `RpoLagLevel`
    - `SigninAnomalyPolicyInfo`
    - `SigninAnomalyPolicyInfoInput`
    - `SigninAnomalyViolationDetails`
    - `SigninConditionDetails`
    - `SourceChildRecoverySpecMapV2`
    - `StartRecoveryInput`
    - `StartRecoveryReply`
    - `StorageArrayV1DefinitionInput`
    - `StorageArrayV1UpdateDefinitionInput`
    - `TagPermission`
    - `UnsupportedWorkloadTypeInfo`
    - `UpdatePureStorageProtectionGroupInput`
    - `UpdatePureStorageProtectionGroupQuiesceTargetsInput`
    - `UpdatePureStorageProtectionGroupQuiesceTargetsReply`
    - `UpdatePureStorageProtectionGroupReply`
    - `UpdatePureStorageProtectionGroupVolumeExclusionsInput`
    - `UpdatePureStorageProtectionGroupVolumeExclusionsReply`
    - `UpdateQuiesceTargetsRequestInput`
    - `UpdateRecoveryPlanV2Input`
    - `UpdateRecoveryPlanV2Reply`
    - `UpdateStorageArrayV1Input`
    - `UpdateStorageArrayV1Reply`
    - `VmBackupScript`
    - `VmBackupScriptFailureHandling`
    - `VmBackupScriptInput`
    - `VsphereComputeTarget`
    - `VsphereComputeTargetInput`
    - `VsphereVmNicSpec`
    - `VsphereVmNicSpecInput`
    - `VsphereVmRecoverySpec`
    - `VsphereVmRecoverySpecInput`
    - `VsphereVmVolumeSpec`
    - `VsphereVmVolumeSpecInput`
    - `WebhookOauth2ClientAuthMethodV2`
    - `WebhookOauth2GrantTypeV2`
    - `WebhookOauth2InfoV2Input`
    - `WebhookReadOnlyOauth2InfoV2`
    - `WindowsPartitionInfo`
    - `WorkdayIntegrationConfig`
    - `WorkdayIntegrationConfigInput`
    - `WorkdayStatus`
    - `WorkdayStatusCode`
    - `WorkdayStatusInput`
    - `WorkloadRecoveryInfoV2`
    - `WorkloadRecoverySpec`
    - `WorkloadRecoverySpecInput`
    - `WorkloadRecoveryStatusV2`
    - `WorkloadSpecificRecoverySpec`
    - `WorkloadSpecificRecoverySpecInput`

??? note "3 fields added to `AwsNativeAccount`"

    - `s3TablesIcebergCatalogCount`
    - `s3TablesIcebergNamespaceCount`
    - `s3TablesIcebergTableCount`

??? note "3 fields added to `AwsNativeRegionHierarchyObject`"

    - `s3TablesIcebergCatalogCount`
    - `s3TablesIcebergNamespaceCount`
    - `s3TablesIcebergTableCount`

- `azureLocalClusterCount` field added to `AzureCloudAccountSubscriptionDetail`
- `fixedObjectCounts` field added to `AzureDevOpsProject`
- `fixedObjectId` field added to `AzureDevOpsProject`
- `pingFederateAppMetadata` field added to `CdmSnapshot`
- `clusterUnsupportedWorkloadState` field added to `CdmUpgradeInfo`
- `unsupportedWorkloads` field added to `CdmUpgradeInfo`
- `isAssignedByParentAccount` input field added to `CdmUpgradeInfoFilterInput`
- `clusterUnsupportedWorkloadState` field added to `CheckClusterRuSupportReply`
- `unsupportedWorkloads` field added to `CheckClusterRuSupportReply`
- `patternId` field added to `CrowdStrikeAlertViolationDetails`
- `detectorId` field added to `DefenderAlertViolationDetails`
- `isValidationRequired` field added to `FileMatch`
- `dataLocationRegion` field added to `GlueIcebergTable`
- `isExocomputeConfigured` field added to `GlueIcebergTable`
- `shouldExpandArchiveFiles` field added to `HuntScanFileCriteria`
- `shouldExpandArchiveFiles` input field added to `HuntScanFileCriteriaInputType`
- `workday` field added to `IntegrationConfig`
- `workday` input field added to `IntegrationConfigInput`
??? note "13 fields added to `Mutation`"

    - `addStorageArrayV1`
    - `createPureStorageProtectionGroupSnapshot`
    - `createRecoveryPlanV2`
    - `createRecoverySpecs`
    - `downloadPureStorageProtectionGroupSnapshotFromLocation`
    - `exportPureStorageProtectionGroupSnapshot`
    - `requestPureStorageProtectionGroupForceFullSnapshot`
    - `startRecovery`
    - `updatePureStorageProtectionGroup`
    - `updatePureStorageProtectionGroupQuiesceTargets`
    - `updatePureStorageProtectionGroupVolumeExclusions`
    - `updateRecoveryPlanV2`
    - `updateStorageArrayV1`

- `networkZoneName` input field added to `NodeConfigInput`
- `mariadbSlaConfig` field added to `ObjectSpecificConfigs`
- `mariadbConfigInput` input field added to `ObjectSpecificConfigsInput`
- `excludedDbUniqueNames` field added to `OracleHost`
- `excludedDbUniqueNames` field added to `OracleHostDetail`
- `excludedDbUniqueNames` field added to `OracleRac`
- `excludedDbUniqueNames` field added to `OracleRacDetail`
- `shouldClearExcludedDbUniqueNames` input field added to `OracleUpdateInput`
- `ubrOpt` field added to `OsDetails`
- `signinAnomalyPolicyInfo` field added to `PolicyTypeInfo`
- `signinAnomalyPolicyInfo` input field added to `PolicyTypeInfoInput`
??? note "14 fields added to `Query`"

    - `allDefenderIngestionStatuses`
    - `allSourceRecoverySpecsV2`
    - `allWorkloadsRecoveryInfo`
    - `coordinatorLabelsValidation`
    - `pureStorageArrayV1`
    - `pureStorageArraysV1`
    - `pureStorageProtectionGroupQuiesceCandidates`
    - `pureStorageProtectionGroupV1`
    - `pureStorageProtectionGroupsV1`
    - `pureStorageVolumeV1`
    - `pureStorageVolumesV1`
    - `queryPureStorageProtectionGroupSnapshot`
    - `recoverySpecs`
    - `workdayIngestionStatus`

- `isArchived` field added to `RecoveryPlanBasicInfo`
- `tagPermissions` field added to `Role`
- `dataLocationRegion` field added to `S3TablesIcebergTable`
- `isExocomputeConfigured` field added to `S3TablesIcebergTable`
- `archivalExocomputeId` field added to `SalesforceOrganization`
- `oauth2Info` input field added to `WebhookAuthInfoV2Input`
- `oauth2Info` input field added to `WebhookEncodedAuthInfoV2Input`
- `oauth2Info` field added to `WebhookReadOnlyAuthInfoV2`
??? note "3 fields added to `WindowsDiskInfo`"

    - `controllerHardwareIdOpt`
    - `controllerNameOpt`
    - `diskTypeOpt`

- `partitions` field added to `WindowsDiskLayoutDetails`
- Input field `gatewayKmsKeyArnByAccount` of type [AwsGatewayKmsKeyArnEntryInput!] with default value [] was added to input object type `AwsExocomputeMapParamsInput`
- Input field `excludedDbUniqueNames` of type [String!] with default value [] was added to input object type `OracleUpdateInput`

## July 13, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Member TicketDetails was removed from `Union` type RemediationDetailsUnion
- Input field `ApproveRcvPrivateEndpointInput.requestMessage` changed type from `UUID`! to `UUID`
- Input field `BackupO365SharePointListInput.snappableUuid` changed type from `UUID`! to `UUID`
- Input field `BackupO365SharePointSiteInput.siteFid` changed type from `UUID`! to `UUID`
- Field `ChangeVfdOnHostReply`.output changed type from `InternalChangeVfdOnHostResponse` to `InternalChangeVfdOnHostResponse`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Default value true was added to argument includeWhitelistedResults on field `Query.allPrincipalRiskSummaries`
- Argument after: String added to field `Query.policyDetails`
- Argument before: String added to field `Query.policyDetails`
- Argument first: Int added to field `Query.policyDetails`
- Argument last: Int added to field `Query.policyDetails`
- Argument before: String added to field `Query.searchAzureAdSnapshot`
- Argument last: Int added to field `Query.searchAzureAdSnapshot`
- Argument before: String added to field `Query.sharepointSiteDescendants`
- Argument last: Int added to field `Query.sharepointSiteDescendants`
- Argument before: String added to field `Query.sharepointSiteSearch`
- Argument last: Int added to field `Query.sharepointSiteSearch`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `ISSUE_ARCHIVAL_MIGRATION_DATA_MOVER_CREDENTIALS` enum value added to enum `AuthorizedOperation`
??? note "3 enum values added to enum `FilterType`"

    - `SECURITY_IDENTITY_ACCOUNT_EXPIRY_TIME`
    - `SECURITY_IDENTITY_APP_REG_NO_ACTIVE_USER_OWNER`
    - `SECURITY_IDENTITY_EVENT_GPO_CHANGE_LABEL`

??? note "9 enum values added to enum `HierarchyFilterField`"

    - `HYPERV_VM_BY_LINKED_NATIVE_TAG`
    - `HYPERV_VM_BY_SUBTYPE`
    - `POWER_PLATFORM_APP_DISPLAY_NAME`
    - `POWER_PLATFORM_APP_ID`
    - `POWER_PLATFORM_APP_LAST_MODIFIED_AFTER`
    - `POWER_PLATFORM_APP_OWNER`
    - `POWER_PLATFORM_FLOW_DISPLAY_NAME`
    - `POWER_PLATFORM_FLOW_ID`
    - `POWER_PLATFORM_FLOW_LAST_MODIFIED_AFTER`

- `ISSUE_ARCHIVAL_MIGRATION_DATA_MOVER_CREDENTIALS` enum value added to enum `Operation`
- `QAUTH` enum value added to enum `PendingActionGroupTypeEnum`
- `QAUTH_POLICY_CDM_DELETE` enum value added to enum `PendingActionSubGroupTypeEnum`
- `QAUTH_POLICY_CDM_PUT` enum value added to enum `PendingActionSubGroupTypeEnum`
- `ADVANCED_DIAGNOSTICS` enum value added to enum `PermissionsGroup`
- `PE_LOCATION_NOT_PAUSED` enum value added to enum `PrivateEndpointErrors`
- `RVC_LOCAL_STORAGE` enum value added to enum `ProductName`
- `RVC_SHARED_STORAGE` enum value added to enum `ProductName`
??? note "4 enum values added to enum `ReportAttribute`"

    - `CLOUD_ACCOUNT_NAME`
    - `CLOUD_ACCOUNT_NATIVE_ID`
    - `CLOUD_PROVIDER`
    - `RESOURCE_GROUP`

- `CLOUD_COMPLIANCE_BY_CLOUD_ACCOUNT_TABLE` enum value added to enum `TableViewType`
- `GCP_BIG_QUERY_DATASET` enum value added to enum `UserAuditObjectTypeEnum`
- `objectNamePrefix` input field added to `ActivitySeriesFilter`
??? note "20 types added"

    - `AddCloudDirectGenericS3TenantCredentialsInput`
    - `CloudNativeCustomerSettings`
    - `CloudNativeCustomerSettingsInput`
    - `DeleteCloudDirectGenericS3TenantCredentialInput`
    - `GpoSetting`
    - `GpoSettingFilterInput`
    - `GpoSettingName`
    - `K8sNamespaceResourceSummary`
    - `K8sResourceTypeCount`
    - `K8sSnapshotResourceSummary`
    - `MongoNodePreference`
    - `NativeTagFilterParams`
    - `NativeTagSource`
    - `RcvAwsPrivateConnectivityEndpoints`
    - `RvcDeploymentToolLink`
    - `SmbDomainUpdateRequestInput`
    - `UpdateCloudNativeCustomerSettingsInput`
    - `UpdateCloudNativeCustomerSettingsReply`
    - `UpdateSmbDomainInput`
    - `UpdateSmbDomainReply`

- `description` input field added to `ApproveRcvPrivateEndpointInput`
- `name` input field added to `ApproveRcvPrivateEndpointInput`
- `isYaraProcessingEnabled` field added to `AwsAccountThreatAnalyticsEnablement`
- `isYaraProcessingEnabled` field added to `AzureSubscriptionThreatAnalyticsEnablement`
- `k8sResourceSummary` field added to `CdmSnapshot`
- `shouldUseV4` input field added to `CreateNutanixPrismCentralInput`
- `hasNoActiveUserOwner` field added to `EntraIDServicePrincipalMetadataProperties`
- `shouldRestoreWithExactTime` input field added to `ExportOracleDbConfigInput`
- `isYaraProcessingEnabled` field added to `GcpProjectThreatAnalyticsEnablement`
??? note "3 fields added to `IOCDetails`"

    - `hasScopedDisable`
    - `intelFeedId`
    - `yaraRuleName`

- `maxConcurrentAgents` field added to `KubernetesCluster`
- `maxPvcsPerAgent` field added to `KubernetesCluster`
- `nodePreference` input field added to `MongoSourceAddRequestConfigInput`
- `nodePreference` input field added to `MongoSourcePatchRequestConfigInput`
??? note "4 fields added to `Mutation`"

    - `addCloudDirectGenericS3TenantCredentials`
    - `deleteCloudDirectGenericS3TenantCredential`
    - `updateCloudNativeCustomerSettings`
    - `updateSmbDomain`

- `shouldUseV4` field added to `NutanixPrismCentral`
- `dataverseOrgUrl` field added to `PowerPlatformEnvironment`
- `dynamicsRscOrgId` field added to `PowerPlatformEnvironment`
??? note "4 fields added to `Query`"

    - `allRvcLsOvaDetails`
    - `allRvcSsOvaDetails`
    - `cloudNativeCustomerSettings`
    - `rvcDeploymentToolLink`

- `proxySettings` field added to `RubrikManagedRcsTarget`
- `shouldBypassProxyForDatapaths` field added to `RubrikManagedRcsTarget`
??? note "4 fields added to `RubrikManagedRcvAwsTarget`"

    - `allowList`
    - `privateConnectivity`
    - `proxySettings`
    - `shouldBypassProxyForDatapaths`

- `proxySettings` field added to `RubrikManagedRcvGcpTarget`
- `dnsServers` field added to `SmbDomain`
- `isYaraProcessingEnabled` input field added to `ThreatMonitoringEnablementStatusInput`
- `monthOfYear` field added to `YearlyDaySpec`
- Enum value RvcLS was added to enum `ClusterTypeEnum`
- Enum value RvcSS was added to enum `ClusterTypeEnum`
- Input field `isEntraIdInitiatedOnboarding` of type `Boolean` with default value false was added to input object type `CompleteAzureCloudAccountOauthInput`
- Input field `proximityDistance` of type `Int` with default value 0 was added to input object type `DataTypeDefinition`
- Input field `proximityKeywordsRegex` of type `String` with default value "" was added to input object type `DataTypeDefinition`
- Input field `nativeTagFilterParams` of type [NativeTagFilterParams!] with default value [] was added to input object type `Filter`
- Input field `gpoSettingFilters` of type [GpoSettingFilterInput!] with default value [] was added to input object type `PrincipalSummariesFilterInput`
- Input field `isEntraIdInitiatedOnboarding` of type `Boolean` with default value false was added to input object type `StartAzureCloudAccountOauthInput`
- Input field `shouldIncludeArchive` of type `Boolean` with default value false was added to input object type `ThreatHuntBaseConfigInputType`
- Field `CdmSnapshot`.k8sAppMetadata is deprecated

## July 06, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Input field `backupRegion` was removed from input object type `AddAzureDevOpsCloudAccountInput`
- Input field `PostgresHaClusterConfigInput.replicas` changed type from [PostgresHaReplicaConfigInput!]! to [PostgresHaReplicaConfigInput!]

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument dataCategoryIds: [String!] added to field `Mutation.startCrawl`
- Input field `PostgresHaClusterConfigInput.replicas` default value changed from undefined to []
- Member IdentityEventViolationDetails was added to `Union` type ViolationDetailsUnion

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "3 enum values added to enum `ActivityObjectTypeEnum`"

    - `S3_TABLES_ICEBERG_CATALOG`
    - `S3_TABLES_ICEBERG_NAMESPACE`
    - `S3_TABLES_ICEBERG_TABLE`

??? note "3 enum values added to enum `AuditObjectType`"

    - `S3_TABLES_ICEBERG_CATALOG`
    - `S3_TABLES_ICEBERG_NAMESPACE`
    - `S3_TABLES_ICEBERG_TABLE`

- `AZURE_LOCAL_CLOUD_ACCOUNT` enum value added to enum `CloudAccountFeature`
- `CLOUD_NATIVE_UEM_KEY_MANAGEMENT` enum value added to enum `CloudAccountFeature`
- `IDENTITY_SEGMENTATION_AUDIT` enum value added to enum `DataViewTypeEnum`
??? note "3 enum values added to enum `EventObjectType`"

    - `S3_TABLES_ICEBERG_CATALOG`
    - `S3_TABLES_ICEBERG_NAMESPACE`
    - `S3_TABLES_ICEBERG_TABLE`

- `SECURITY_IDENTITY_LAST_SIGN_IN_TIME` enum value added to enum `FilterType`
??? note "5 enum values added to enum `HierarchySortByField`"

    - `S3_TABLES_ICEBERG_NAMESPACE_AWS_ACCOUNT_NAME`
    - `S3_TABLES_ICEBERG_NAMESPACE_CATALOG_NAME`
    - `S3_TABLES_ICEBERG_TABLE_AWS_ACCOUNT_NAME`
    - `S3_TABLES_ICEBERG_TABLE_CATALOG_NAME`
    - `S3_TABLES_ICEBERG_TABLE_NAMESPACE_NAME`

- `MARIADB` enum value added to enum `InventoryCard`
- `S3_TABLES_ICEBERG` enum value added to enum `InventoryCard`
??? note "3 enum values added to enum `PolarisReportViewType`"

    - `CNP_PROTECTION_TASKS_DETAIL_REPORT`
    - `CNP_RECOVERY_TASKS_DETAIL_REPORT`
    - `IDENTITY_SEGMENTATION_AUDIT_REPORT`

- `UNIDENTIFIED` enum value added to enum `PrincipalRiskySummaryPrincipalType`
- `CLOUD_APPLICATION_RESILIENCE` enum value added to enum `ProductName`
- `OKTA_FEDERATION` enum value added to enum `SaasAppType`
- `S3_TABLES_ICEBERG_TABLE_OBJECT_TYPE` enum value added to enum `SlaObjectType`
??? note "9 enum values added to enum `TableViewType`"

    - `CNP_PROTECTION_TASKS_DETAIL_BY_LOCATION_TABLE`
    - `CNP_PROTECTION_TASKS_DETAIL_BY_OBJECT_TYPE_TABLE`
    - `CNP_PROTECTION_TASKS_DETAIL_BY_TIME_TABLE`
    - `CNP_PROTECTION_TASKS_DETAIL_TABLE`
    - `CNP_RECOVERY_TASKS_DETAIL_BY_LOCATION_TABLE`
    - `CNP_RECOVERY_TASKS_DETAIL_BY_OBJECT_TYPE_TABLE`
    - `CNP_RECOVERY_TASKS_DETAIL_BY_TIME_TABLE`
    - `CNP_RECOVERY_TASKS_DETAIL_TABLE`
    - `IDENTITY_SEGMENTATION_AUDIT_TABLE`

- `FSMO_ROLE` enum value added to enum `UnregisteredDcFilterField`
- `INFO` enum value added to enum `UserMessageSeverity`
- `UNIDENTIFIED` enum value added to enum `ViolationPrincipalType`
??? note "239 types added"

    - `AccessBreakdown`
    - `AccessFilter`
    - `AccessPathType`
    - `ActivateDataCategoryInput`
    - `ActivateDataCategoryReply`
    - `ActivateDataTypeInput`
    - `ActivateDataTypeReply`
    - `ActivateDocumentAttributeInput`
    - `ActivateDocumentAttributeReply`
    - `AdAttributeClassSchemaMetadata`
    - `AdAttributeSchemaMetadata`
    - `AdComputerMetadata`
    - `AdContactMetadata`
    - `AdDnsNodeMetadata`
    - `AdDnsZoneMetadata`
    - `AdGpoMetadata`
    - `AdOuMetadata`
    - `AdPrinterMetadata`
    - `AdSharedFolderMetadata`
    - `AlertInfo`
    - `AnalyzedColumn`
    - `AnalyzedColumnConnection`
    - `AnalyzedColumnEdge`
    - `AnalyzerResults`
    - `ApiPermissionsFilter`
    - `AppAccessCounts`
    - `AppAccessEdge`
    - `AppAccessEdgeAnnotation`
    - `AppAccessGraph`
    - `AppAccessGraphInput`
    - `AppAccessImpact`
    - `AppAccessImpactEntry`
    - `AppAccessImpactInput`
    - `AppAccessImpactType`
    - `AppAccessNode`
    - `AppAccessNodeId`
    - `AppAccessPath`
    - `AppAccessPrincipal`
    - `AppAccessPrincipalConnection`
    - `AppAccessPrincipalEdge`
    - `AppAccessPrincipalsFilterInput`
    - `AppLogoId`
    - `AppNode`
    - `ArchivalLocationForecastRefreshStatus`
    - `AssetCount`
    - `AzurePostgresFlexibleServerSpecificSnapshot`
    - `ClassifiableAssetCount`
    - `CloudObjectsCountByRegion`
    - `Count`
    - `CountChange`
    - `CreateCustomDataTypeInput`
    - `CreateCustomDataTypeReply`
    - `DataAccessStatsInput`
    - `DataAccessStatsResponse`
    - `DataDiscoveryObjectsCount`
    - `DataProtectionCoverageSummary`
    - `DataTypeDefinition`
    - `DatabaseLogRetentionConfig`
    - `DatabaseLogRetentionConfigEntry`
    - `DatabaseLogRetentionInfo`
    - `DateTimeRangeUserAccess`
    - `DeactivateDataTypeInput`
    - `DeactivateDataTypeReply`
    - `DeactivateDocumentAttributeInput`
    - `DeactivateDocumentAttributeReply`
    - `DocumentTypeDetails`
    - `DocumentTypeStatusFilter`
    - `EntraIDCountryLookupMethod`
    - `EntraIDGroupMetadataProperties`
    - `EntraIDGroupType`
    - `EntraIDIPRange`
    - `EntraIDIPRangeType`
    - `EntraIDNamedLocationCountryProperties`
    - `EntraIDNamedLocationIPProperties`
    - `EntraIDNamedLocationMetadataProperties`
    - `EntraIDNamedLocationType`
    - `EntraIDOwner`
    - `EntraIDPrincipalMetadata`
    - `EntraIDRoleProperties`
    - `EntraIDRoleType`
    - `EntraIDServicePrincipalMetadataProperties`
    - `EntraIDUserMetadataProperties`
    - `EntraIdUserShadowMetadataAdminProperties`
    - `ExportPermissionsInput`
    - `ExportPermissionsReply`
    - `ExportPolicyViolationsCsvInput`
    - `ExportPolicyViolationsCsvReply`
    - `ExportPrincipalSummaryResp`
    - `ExportPrincipalsSummaryFilterInput`
    - `Exposure`
    - `ExposureHits`
    - `ExposureHitsFilter`
    - `ExposureType`
    - `ExposureTypeHits`
    - `FailedScanSummary`
    - `FilePrincipalIdentity`
    - `FileStructureFiltersInput`
    - `FileStructureSortBy`
    - `FileStructureSortInput`
    - `FilesSummaryCountResultType`
    - `GetCloudObjectsCountByRegionReply`
    - `GetHitsExposureStatsInput`
    - `GetHitsExposureStatsReply`
    - `GetLaminarFeatureStatusReply`
    - `GetLaminarSSODetailsReply`
    - `GetObjectProtectionAndSensitivitySummaryReply`
    - `GetOwnersFilterValuesInput`
    - `GetOwnersFilterValuesReply`
    - `GetPrincipalCountsReply`
    - `GetPrincipalRiskChangesReply`
    - `GetPrincipalRiskSummaryReply`
    - `GetPrincipalRiskTrendReply`
    - `GetPrincipalSummaryReply`
    - `GetPrincipalSummaryReqInput`
    - `GetPrincipalTagStatsFilter`
    - `GetPrincipalTagStatsInput`
    - `GetPrincipalTagStatsReply`
    - `GetPrivilegedPrincipalsSummaryResp`
    - `GetUsersSummaryReply`
    - `GpoStatus`
    - `GroupNode`
    - `HybridState`
    - `IDPPrincipalCounts`
    - `IdentityEventViolationDetails`
    - `IdentityInfo`
    - `IdpSpecificMetadata`
    - `InsecureReason`
    - `LinkedEntity`
    - `LinkedEntityConnection`
    - `LinkedEntityEdge`
    - `LinkedEntityLinkType`
    - `LinkedGpoMetadata`
    - `ListApiPermissionsSort`
    - `ListDocumentTypesDetailsReply`
    - `ListEntityInsightsFilterInput`
    - `ListLinkedEntitiesForGpoFilterInput`
    - `ListPolicyViolationsFilter`
    - `ListPrincipalsSummarySortBy`
    - `ListPrincipalsSummarySortInput`
    - `MembershipCount`
    - `NcdCredential`
    - `Notification`
    - `NotificationApplication`
    - `NotificationConnection`
    - `NotificationEdge`
    - `NotificationLevel`
    - `NotificationPriority`
    - `NotificationResourceSubtype`
    - `NotificationResourceType`
    - `NotificationSubtype`
    - `ObjectProtectionSummaryPerSnappableType`
    - `ObjectProtectionSummarySensitivityData`
    - `OnPremAdPrincipalMetadata`
    - `OnPremAdPrincipalTypeSpecificMetadata`
    - `OnPremAdSupportedEncryptionTypes`
    - `OwnerInfo`
    - `OwnersFilter`
    - `PlatformProtectionCoverage`
    - `PolicyDateTimeRange`
    - `PolicyFilters`
    - `PolicyHitsSummary`
    - `PolicyRiskSummary`
    - `PolicyViolationCsvColumn`
    - `PolicyViolationGroupBy`
    - `PolicyViolationHistoryEntryConnection`
    - `PrincipalAPIPermissionGrant`
    - `PrincipalApiPermissionsInput`
    - `PrincipalApiPermissionsReply`
    - `PrincipalChange`
    - `PrincipalCountsFilterInput`
    - `PrincipalDetails`
    - `PrincipalEntitiesFilterInput`
    - `PrincipalEntity`
    - `PrincipalInsight`
    - `PrincipalInsightConnection`
    - `PrincipalInsightEdge`
    - `PrincipalMetadata`
    - `PrincipalObjectSummariesFilterInput`
    - `PrincipalObjectSummary`
    - `PrincipalObjectSummaryConnection`
    - `PrincipalObjectSummaryEdge`
    - `PrincipalRisk`
    - `PrincipalRiskCount`
    - `PrincipalRiskReasons`
    - `PrincipalSummary`
    - `PrincipalSummaryAdditionalMetadata`
    - `PrincipalSummaryConnection`
    - `PrincipalSummaryEdge`
    - `PrincipalSummaryFilter`
    - `PrincipalTagStats`
    - `PrincipalTitlesFilterInput`
    - `PrivilegeSummaryByPrincipalType`
    - `PrivilegedPrincipalFilterInput`
    - `PropertiesOneof`
    - `RegisterProductInterestInput`
    - `RelicObjectSummaryPerSnappableType`
    - `RemediationHistoryDetails`
    - `ResourceGroupInfo`
    - `RiskLevelChange`
    - `RiskSummary`
    - `RubrikProduct`
    - `S3TablesIcebergCatalog`
    - `S3TablesIcebergNamespace`
    - `S3TablesIcebergTable`
    - `SchemaFieldType`
    - `SecretMetaData`
    - `SensitiveDataSummary`
    - `SensitiveDataSummaryBreakdown`
    - `SensitiveDataSummaryInput`
    - `SensitiveFileDetailsReply`
    - `SensitiveFileMetadata`
    - `SensitiveFileMetadataInput`
    - `SensitiveObjects`
    - `SidPolicyHitsSummary`
    - `SidPolicySummarySortBy`
    - `SidsPolicyHitsSummaries`
    - `SnappableProtectionStatus`
    - `SortBy`
    - `TopRiskPrincipalSummary`
    - `TopRiskPrincipalsReply`
    - `UnaccessedSummaryPerSnappableType`
    - `UpdateCustomDataTypeInput`
    - `UpdateCustomDataTypeReply`
    - `UpdateDocumentTypeInput`
    - `UpdateDocumentTypeReply`
    - `UpdatePredefinedDataTypeInput`
    - `UpdatePredefinedDataTypeReply`
    - `UserAccessGroup`
    - `UserAccessInsightType`
    - `UserAccessMetrics`
    - `UserAppAccessData`
    - `UsersSummaryCategoryType`
    - `UsersSummaryFilterInput`
    - `ViolationHistoryDetailsUnion`
    - `ViolationHistoryEntry`
    - `ViolationHistoryEntryEdge`
    - `ViolationHistoryEventType`
    - `ViolationInfo`
    - `ViolationStatusHistoryDetails`

- `cdmId` field added to `CdmTarget`
??? note "14 fields added to `Mutation`"

    - `activateDataCategory`
    - `activateDataType`
    - `activateDocumentAttribute`
    - `createCustomDataType`
    - `deactivateDataType`
    - `deactivateDocumentAttribute`
    - `exportPermissions`
    - `exportPolicyViolationsCsv`
    - `exportPrincipalsSummary`
    - `registerProductInterest`
    - `setIsIdentitySecurityRoleAssignmentComplete`
    - `updateCustomDataType`
    - `updateDocumentType`
    - `updatePredefinedDataType`

- `lastSuccessfulUpgradeTime` field added to `PhysicalHost`
- `rbsVersion` field added to `PhysicalHost`
- `lastSuccessfulUpgradeTime` field added to `PhysicalHostMetadata`
- `rbsVersion` field added to `PhysicalHostMetadata`
??? note "57 fields added to `Query`"

    - `allDocumentTypes`
    - `allPolicyFrameworks`
    - `allPolicyRiskSummaries`
    - `allPolicyViolationTicketNumbers`
    - `allPrincipalRiskSummaries`
    - `appAccessGraph`
    - `appAccessImpact`
    - `appAccessPrincipals`
    - `archivalLocationForecastRefreshStatus`
    - `classifiableAssetCount`
    - `cloudAccounts`
    - `dataAccessStats`
    - `dataDiscoveryObjectsCount`
    - `dataProtectionCoverageSummary`
    - `documentTypesDetails`
    - `entityInsights`
    - `fileSchemaResults`
    - `fileSummariesCount`
    - `getCloudObjectsCountByRegion`
    - `getLaminarFeatureStatus`
    - `getObjectProtectionAndSensitivitySummary`
    - `hitsExposureStats`
    - `isAppAccessGraphReady`
    - `isIdPSetupComplete`
    - `isIdentitySecurityRoleAssignmentComplete`
    - `laminarSsoDetails`
    - `listAccessGrantingIdentities`
    - `listDataAccessIdentities`
    - `listLinkedEntitiesForGpo`
    - `objectTagKeys`
    - `objectTagValues`
    - `ownersFilterValues`
    - `policyObjFolderChildren`
    - `policyObjOpt`
    - `policyViolationHistoryEntries`
    - `principalApiPermissions`
    - `principalCountsSummaries`
    - `principalDepartments`
    - `principalDetails`
    - `principalEntities`
    - `principalObjectSummaries`
    - `principalRiskChanges`
    - `principalRiskTrend`
    - `principalSummaries`
    - `principalSummary`
    - `principalTagStats`
    - `principalTitles`
    - `privilegedPrincipalSummaries`
    - `regions`
    - `resourceGroups`
    - `sensitiveDataSummary`
    - `sensitiveFileDetails`
    - `sidsPolicyHitsSummary`
    - `topRiskPrincipals`
    - `userAccessInsights`
    - `userAccessMetrics`
    - `usersSummary`

- `databaseLogRetentionInfo` input field added to `ReplicationSpecV2Input`
- `isCdmEnforcementDisabled` field added to `TprPolicyDetail`
- Input field `creds` of type [NcdCredential!] was added to input object type `AddCloudDirectSystemInput`
- Type for argument analyzerGroups on field `Mutation.startCrawl` changed from [AnalyzerGroupInput!]! to [AnalyzerGroupInput!]
- Type for argument policyTypes on field `PolicyViolation.violationSummaryForResource` changed from [PolicyType!]! to [PolicyType!]
- Input field `capIds` of type [String!] was added to input object type `SigninLogsFilters`

## June 29, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `NODE_BOOT_DIAGNOSTICS` enum value removed from enum `ExoHealthCheckType`
- `NODE_SCALING_DIAGNOSTICS` enum value removed from enum `ExoHealthCheckType`
- `region` field removed from `GcpNativeProject`
??? note "5 types removed"

    - `MountExportSnapshotJobCommonOptionsV2RecoveryPurpose`
    - `RecoverableRange`
    - `RecoverableRangeResponse`
    - `YearlyDaySpecInput`
    - `YearlyDaySpecification`

- Field `region` was removed from interface GcpNativeHierarchyObject
- Input field `AddAzureDevOpsCloudAccountInput.organizationNativeId` changed type from `String`! to `String`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `vsphereVMMissedRecoverableRange` (deprecated) was removed from object type `Query`
- Field `vsphereVMRecoverableRange` (deprecated) was removed from object type `Query`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument operation: Operation! (with default value) added to field `Query.allAwsExocomputeConfigs`
- Argument features: [CloudAccountFeature!] added to field `Query.allGcpCloudAccountProjectsByFeature`
- Argument before: String added to field `Query.browseCalendar`
- Argument last: Int added to field `Query.browseCalendar`
- Argument before: String added to field `Query.browseContacts`
- Argument last: Int added to field `Query.browseContacts`
- Argument before: String added to field `Query.browseFolder`
- Argument last: Int added to field `Query.browseFolder`
- Default value true was added to argument includeWhitelistedResults on field `Query.objectTypeAccessSummary`
- Argument before: String added to field `Query.snappableContactSearch`
- Argument last: Int added to field `Query.snappableContactSearch`
- Argument before: String added to field `Query.snappableEmailSearch`
- Argument last: Int added to field `Query.snappableEmailSearch`
- Argument before: String added to field `Query.snappableEventSearch`
- Argument last: Int added to field `Query.snappableEventSearch`
- Argument before: String added to field `Query.snapshotEmailSearch`
- Argument last: Int added to field `Query.snapshotEmailSearch`
- Argument before: String added to field `Query.snapshotEventSearch`
- Argument last: Int added to field `Query.snapshotEventSearch`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "9 enum values added to enum `ArchivalMigrationStatus`"

    - `CDM_METADATA_PERSIST_FAILED`
    - `CDM_METADATA_PERSIST_IN_PROGRESS`
    - `CDM_METADATA_PERSIST_SUCCESSFUL`
    - `DATA_MOVER_ASSETS_CREATION_FAILED`
    - `DATA_MOVER_ASSETS_CREATION_IN_PROGRESS`
    - `DATA_MOVER_ASSETS_CREATION_SUCCESSFUL`
    - `RCV_LOCATION_CREATION_FAILED`
    - `RCV_LOCATION_CREATION_IN_PROGRESS`
    - `RCV_LOCATION_CREATION_SUCCESSFUL`

- `ARCHIVAL_MIGRATION_TARGET_RCV_AWS` enum value added to enum `ArchivalMigrationTargetType`
- `S3_TABLES_ICEBERG` enum value added to enum `AwsNativeProtectionFeature`
- `AZURE_OSS_RDBMS_IMPERSONATION` enum value added to enum `AzureAppPermission`
- `AZURE_OSS_RDBMS` enum value added to enum `AzureOauthResource`
- `S3_TABLES_ICEBERG_PROTECTION` enum value added to enum `CloudAccountFeature`
- `CONSOLIDATED_LICENSE_USAGE` enum value added to enum `DataViewTypeEnum`
- `AWS_NODE_BOOT_DIAGNOSTICS` enum value added to enum `ExoHealthCheckType`
- `AWS_NODE_SCALING_DIAGNOSTICS` enum value added to enum `ExoHealthCheckType`
??? note "7 enum values added to enum `HierarchyFilterField`"

    - `POWER_PLATFORM_APP_PUBLISHER`
    - `POWER_PLATFORM_APP_STATUS`
    - `POWER_PLATFORM_APP_TYPE`
    - `POWER_PLATFORM_FLOW_OWNER`
    - `POWER_PLATFORM_FLOW_PUBLISHER`
    - `POWER_PLATFORM_FLOW_STATUS`
    - `POWER_PLATFORM_FLOW_TYPE`

??? note "3 enum values added to enum `HierarchyObjectTypeEnum`"

    - `S3_TABLES_ICEBERG_CATALOG`
    - `S3_TABLES_ICEBERG_NAMESPACE`
    - `S3_TABLES_ICEBERG_TABLE`

??? note "5 enum values added to enum `HierarchySortByField`"

    - `POWER_PLATFORM_APP_LAST_MODIFIED`
    - `POWER_PLATFORM_APP_TYPE`
    - `POWER_PLATFORM_FLOW_LAST_MODIFIED`
    - `POWER_PLATFORM_FLOW_TYPE`
    - `UNMANAGED_OBJECTS_DOWNLOADED_SNAPSHOTS_BYTES`

- `WORKDAY` enum value added to enum `IntegrationType`
- `CLOUD_ACCOUNT_ID` enum value added to enum `LegalHoldQueryFilterField`
??? note "3 enum values added to enum `ManagedObjectType`"

    - `S3_TABLES_ICEBERG_CATALOG`
    - `S3_TABLES_ICEBERG_NAMESPACE`
    - `S3_TABLES_ICEBERG_TABLE`

- `MANAGED_OBJECT_TYPE` enum value added to enum `MetadataKey`
- `S3_TABLES_ICEBERG_TABLE` enum value added to enum `ObjectTypeEnum`
- `KMS_KEY_SHARING` enum value added to enum `PermissionsGroup`
??? note "5 enum values added to enum `PolarisReportViewType`"

    - `CLOUD_COMPLIANCE_REPORT`
    - `CNP_OBJECT_CAPACITY_OVER_TIME_REPORT`
    - `CONSOLIDATED_LICENSE_USAGE_REPORT`
    - `DNS_ACTIVITY_REPORT`
    - `LICENSE_USAGE_REPORT`

- `POLICY_TYPE_SIGNIN_ANOMALY` enum value added to enum `PolicyType`
- `POLICY_VIOLATION_STATUS_REASON_AUTO_CLOSED_TIME_LIMIT` enum value added to enum `PolicyViolationStatusReason`
??? note "15 enum values added to enum `TableViewType`"

    - `CLOUD_COMPLIANCE_ALL_TABLE`
    - `CLOUD_COMPLIANCE_BY_LOCATION_TABLE`
    - `CLOUD_COMPLIANCE_BY_OBJECT_TYPE_TABLE`
    - `CLOUD_COMPLIANCE_BY_SLA_TABLE`
    - `CNP_OBJECT_CAPACITY_OVERTIME_ALL_TABLE`
    - `CNP_OBJECT_CAPACITY_OVERTIME_BY_CLOUD_ACCOUNT_ID_TABLE`
    - `CNP_OBJECT_CAPACITY_OVERTIME_BY_CLOUD_ACCOUNT_NAME_TABLE`
    - `CNP_OBJECT_CAPACITY_OVERTIME_BY_OBJECT_TYPE_TABLE`
    - `CNP_OBJECT_CAPACITY_OVERTIME_BY_PROTECTION_STATUS_TABLE`
    - `CNP_OBJECT_CAPACITY_OVERTIME_BY_SLA_DOMAIN_TABLE`
    - `CNP_OBJECT_CAPACITY_OVERTIME_BY_SOURCE_LOCATION_TABLE`
    - `CNP_OBJECT_CAPACITY_OVERTIME_BY_TIME_TABLE`
    - `CONSOLIDATED_LICENSE_USAGE_TABLE`
    - `DNS_ACTIVITY_TABLE`
    - `LICENSE_USAGE_TABLE`

- `SOURCE_WORKLOAD_CLOUD` enum value added to enum `TargetMappingQueryFilterField`
- `RCV_BACKUP_TO_ARCHIVE_CONVERSION` enum value added to enum `TprRule`
- `DOWNLOADED_STORAGE` enum value added to enum `UnmanagedObjectsSortType`
- `S3_TABLES_ICEBERG_TABLE` enum value added to enum `WorkloadLevelHierarchy`
??? note "38 types added"

    - `AWSExoTaskImageBundle`
    - `AwsExocomputeMapParamsInput`
    - `AzureDevOpsOrgInfo`
    - `AzureExoTaskImageBundle`
    - `AzurePostgresFlexibleServerComputeTier`
    - `BundleImage`
    - `CdmTotpStatusInternal`
    - `CdmUserAccountStatus`
    - `CdmUserDetail`
    - `CdmUserMetadata`
    - `CdmUserType`
    - `CdmUserWrapper`
    - `CloudSpecificParamsInput`
    - `ConfigmapNameMappingEntry`
    - `ConfigmapNameMappingInput`
    - `ExchangeGraphMigrationStatus`
    - `GenerateCdmTotpSecretInput`
    - `GenerateCdmTotpSecretReply`
    - `GetCdmUserRequest`
    - `GetCdmUserResponse`
    - `GetExotaskImageBundleInput`
    - `GetExotaskImageBundleReply`
    - `IdentityFilterValueDetails`
    - `ImageMappingEntry`
    - `ImageMappingInput`
    - `RcvAwsArchivalMigrationTarget`
    - `RcvAwsArchivalMigrationTargetInput`
    - `ReauthRequestInput`
    - `SecretNameMappingEntry`
    - `SecretNameMappingInput`
    - `SetupCdmTotpInput`
    - `SourceWorkloadCloud`
    - `TotpConfigUpdateRequestInput`
    - `TotpSecret`
    - `UpdateCdmUserInfoInput`
    - `UpdateCdmUserInput`
    - `UpdateCdmUserReply`
    - `UserAccountLockStatus`

- `uniqueIdentifier` field added to `ActivityAuditorEntity`
- `syslogExportRuleV97` input field added to `AddSyslogExportRuleInput`
- `rcvAws` field added to `ArchivalMigrationTargetLocation`
- `sourceWorkloadCloud` field added to `AwsTargetTemplate`
- `clientId` field added to `AzureDevOpsOrganization`
- `healthCheckVmNamePrefix` field added to `AzureExocomputeOptionalConfigInRegion`
??? note "6 fields added to `AzurePostgresFlexibleServer`"

    - `availabilityZone`
    - `backupRetentionDays`
    - `computeSize`
    - `computeTier`
    - `isExocomputeConfigured`
    - `isPublicNetworkAccess`

- `sourceWorkloadCloud` field added to `AzureTargetTemplate`
- `targetId` field added to `CloudDirectSnapshot`
- `sourceWorkloadCloud` input field added to `CreateCloudNativeAzureStorageSettingInput`
- `sourceWorkloadCloud` input field added to `CreateCloudNativeRcvAzureStorageSettingInput`
- `isValidated` field added to `FileMatch`
- `severity` field added to `FileMatch`
- `identityDetails` field added to `FilterValue`
- `sourceWorkloadCloud` field added to `GcpTargetTemplate`
- `maxConcurrentAgents` input field added to `K8sManifestConfigInput`
- `maxPvcsPerAgent` input field added to `K8sManifestConfigInput`
- `maxConcurrentAgents` input field added to `K8sRegenerateManifestConfigInput`
- `maxPvcsPerAgent` input field added to `K8sRegenerateManifestConfigInput`
??? note "3 input fields added to `K8sTransformsInput`"

    - `configmapNames`
    - `images`
    - `secretNames`

- `cloudSpecificParams` input field added to `MapCloudAccountExocomputeAccountInput`
??? note "3 fields added to `MssqlDbDetail`"

    - `latestRecoveryPointV97`
    - `oldestRecoveryPointV97`
    - `protectionDateV97`

- `unprotectableReasonsV97` field added to `MssqlDbSummary`
- `protectionDateV97` field added to `MssqlInstanceSummary`
- `unprotectableReasonsV97` field added to `MssqlInstanceSummary`
??? note "3 fields added to `Mutation`"

    - `generateCdmTotpSecret`
    - `setupCdmTotp`
    - `updateCdmUser`

- `isNetAppSnapDiffEnabled` field added to `NasShare`
- `isNetAppSnapDiffEnabled` field added to `NasSystem`
- `exchangeGraphMigrationStatus` field added to `O365Org`
- `mailboxesPendingGraphMigration` field added to `O365Org`
- `itemId` input field added to `OnedriveSearchFilter`
- `latestRecoveryPointV97` field added to `OracleDbDetail`
- `oldestRecoveryPointV97` field added to `OracleDbDetail`
- `isSnapshotSearchable` field added to `PolarisSnapshot`
- `projectId` field added to `ProvisionCloudDirectCloudVmReply`
??? note "3 fields added to `Query`"

    - `allAzureDevOpsOrgsInTenant`
    - `cdmAdminUser`
    - `exotaskImageBundle`

- `sourceWorkloadCloud` field added to `RcsAzureTargetTemplate`
- `sourceWorkloadCloud` field added to `RcvAwsTargetTemplate`
- `sourceWorkloadCloud` field added to `RcvGcpTargetTemplate`
- `numChildren` field added to `RecoveryPlanBasicInfo`
- `itemId` input field added to `SharePointSearchFilter`
- `suspiciousFileCount` field added to `SnapshotSecurityInfo`
- `userNote` input field added to `TakeCloudDirectSnapshotInput`
- `rcvAws` input field added to `TargetOneof`
- `itemId` input field added to `TeamsConversationsSearchFilter`
- `syslogExportRuleV97` input field added to `TestSyslogExportRuleInput`
- `snmpConfigV97` input field added to `UpdateSnmpConfigInput`
- `syslogSettingsV97` input field added to `UpdateSyslogExportRuleInput`
- `updatePropertiesV97` input field added to `UpdateVcenterInput`
- Input field `healthCheckVmNamePrefix` of type `String` with default value "" was added to input object type `AzureExocomputeOptionalConfigInRegionInput`
- Input field `itemId` of type `String` with default value "" was added to input object type `CalendarSearchFilter`
- Input field `itemId` of type `String` with default value "" was added to input object type `ContactsSearchFilter`
- Input field `cloudAccountIds` of type [UUID!] with default value [] was added to input object type `LegalHoldQueryFilter`
- Input field `itemId` of type `String` with default value "" was added to input object type `SearchFilter`
- Input field `organizationNativeIds` of type [String!] was added to input object type `AddAzureDevOpsCloudAccountInput`
- Field `AzurePostgresFlexibleServer`.skuTier is deprecated
- Input field `excludedTargetEntityTypes` of type [PrincipalRiskySummaryPrincipalType!] was added to input object type `IdentityFilter`
- Input field `actorTypes` of type [String!] was added to input object type `ListActivitiesFilter`
- Input field `requestedChecks` of type [ExoHealthCheckType!] was added to input object type `OptionalHealthChecksInput`
- Type for argument feature on field `Query.allGcpCloudAccountProjectsByFeature` changed from `CloudAccountFeature`! to `CloudAccountFeature`
- Field `sourceWorkloadCloud` was added to interface TargetTemplate

## June 22, 2026

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- AzurePostgresFlexibleServer object implements PolarisHierarchySnappable interface
- Argument before: String added to field `MissedSnapshotGroupBy.missedSnapshotConnection`
- Argument last: Int added to field `MissedSnapshotGroupBy.missedSnapshotConnection`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "9 enum values added to enum `ActivityObjectTypeEnum`"

    - `AZURE_DEVOPS_PROJECT_FIXED_OBJECT`
    - `POWER_PLATFORM_BUSINESS_PROCESS_FLOW`
    - `POWER_PLATFORM_BUSINESS_RULE`
    - `POWER_PLATFORM_CANVAS_APP`
    - `POWER_PLATFORM_CLASSIC_WORKFLOW`
    - `POWER_PLATFORM_CLOUD_FLOW`
    - `POWER_PLATFORM_CUSTOM_ACTION`
    - `POWER_PLATFORM_DESKTOP_FLOW`
    - `POWER_PLATFORM_MODEL_DRIVEN_APP`

??? note "9 enum values added to enum `AuditObjectType`"

    - `AZURE_DEVOPS_PROJECT_FIXED_OBJECT`
    - `POWER_PLATFORM_BUSINESS_PROCESS_FLOW`
    - `POWER_PLATFORM_BUSINESS_RULE`
    - `POWER_PLATFORM_CANVAS_APP`
    - `POWER_PLATFORM_CLASSIC_WORKFLOW`
    - `POWER_PLATFORM_CLOUD_FLOW`
    - `POWER_PLATFORM_CUSTOM_ACTION`
    - `POWER_PLATFORM_DESKTOP_FLOW`
    - `POWER_PLATFORM_MODEL_DRIVEN_APP`

??? note "9 enum values added to enum `EventObjectType`"

    - `AZURE_DEVOPS_PROJECT_FIXED_OBJECT`
    - `POWER_PLATFORM_BUSINESS_PROCESS_FLOW`
    - `POWER_PLATFORM_BUSINESS_RULE`
    - `POWER_PLATFORM_CANVAS_APP`
    - `POWER_PLATFORM_CLASSIC_WORKFLOW`
    - `POWER_PLATFORM_CLOUD_FLOW`
    - `POWER_PLATFORM_CUSTOM_ACTION`
    - `POWER_PLATFORM_DESKTOP_FLOW`
    - `POWER_PLATFORM_MODEL_DRIVEN_APP`

??? note "5 enum values added to enum `ExoHealthCheckType`"

    - `AWS_NETWORK_CONFIG`
    - `DNS_RESOLUTION`
    - `NETWORK_PATH_TRACE`
    - `NODE_BOOT_DIAGNOSTICS`
    - `NODE_SCALING_DIAGNOSTICS`

??? note "3 enum values added to enum `HelpContentSource`"

    - `ANNOUNCEMENTS`
    - `COMPATIBILITY_MATRIX`
    - `RELEASES_AND_DOCS`

- `AZURE_DEVOPS_PROJECT_FIXED_OBJECT` enum value added to enum `HierarchyObjectTypeEnum`
- `AZURE_DEVOPS_PROJECT_FIXED_OBJECT` enum value added to enum `ManagedObjectType`
- `PERSONAL_ACCESS_TOKEN` enum value added to enum `PendingActionGroupTypeEnum`
- `PERSONAL_ACCESS_TOKEN_DELETE` enum value added to enum `PendingActionSubGroupTypeEnum`
- `PERSONAL_ACCESS_TOKEN_SYNC` enum value added to enum `PendingActionSubGroupTypeEnum`
- `OKTA_CIAM` enum value added to enum `ProductName`
??? note "5 enum values added to enum `RcsRegionEnumType`"

    - `ASIA_EAST_TAIWAN`
    - `EUROPE_NORTH_FINLAND`
    - `EUROPE_WEST_BELGIUM`
    - `US_EAST_2_VIRGINIA`
    - `US_WEST_LOS_ANGELES`

- `isReplica` field added to `ActiveDirectoryDomain`
- `isReplica` field added to `ActiveDirectoryDomainController`
??? note "3 fields added to `AwsNativeAccount`"

    - `glueIcebergCatalogCount`
    - `glueIcebergDatabaseCount`
    - `glueIcebergTableCount`

??? note "3 fields added to `AwsNativeRegionHierarchyObject`"

    - `glueIcebergCatalogCount`
    - `glueIcebergDatabaseCount`
    - `glueIcebergTableCount`

- `authenticationMechanism` field added to `AzureDevOpsOrganization`
- `isReplica` field added to `Db2Database`
- `isReplica` field added to `Db2Instance`
- `DevopsAuthMechanism` type added
- `isReplica` field added to `ExchangeDag`
- `isReplica` field added to `ExchangeDatabase`
- `isReplica` field added to `ExchangeHost`
- `isReplica` field added to `ExchangeServer`
- `isReplica` field added to `FailoverClusterApp`
- `isReplica` field added to `FilesetTemplate`
- `isReplica` field added to `FusionComputeCluster`
- `isReplica` field added to `FusionComputeDatastore`
- `isReplica` field added to `FusionComputeHost`
- `isReplica` field added to `FusionComputeNetwork`
- `isReplica` field added to `FusionComputeSite`
- `isReplica` field added to `FusionComputeVirtualMachine`
- `isReplica` field added to `FusionComputeVrm`
??? note "3 fields added to `HelpContentSnippet`"

    - `category`
    - `lastUpdated`
    - `sourceLabel`

- `isReplica` field added to `HostFailoverCluster`
- `isReplica` field added to `HostShare`
- `isReplica` field added to `HyperVCluster`
- `isReplica` field added to `HyperVSCVMM`
- `isReplica` field added to `HyperVVirtualMachine`
- `isReplica` field added to `HypervServer`
??? note "5 fields added to `KnowledgeBaseArticle`"

    - `author`
    - `createdDate`
    - `lastModified`
    - `recordType`
    - `viewCount`

- `isReplica` field added to `KubernetesCluster`
- `isReplica` field added to `KubernetesNamespaceType`
- `isReplica` field added to `KubernetesProtectionSet`
- `isReplica` field added to `KubernetesVirtualMachine`
- `isReplica` field added to `LinuxFileset`
- `isReplica` field added to `ManagedVolume`
- `isReplica` field added to `ManagedVolumeMount`
- `isReplica` field added to `MongoCollection`
- `isReplica` field added to `MongoCollectionSet`
- `isReplica` field added to `MongoDatabase`
- `isReplica` field added to `MongoSource`
- `isReplica` field added to `MssqlAvailabilityGroup`
- `isReplica` field added to `MssqlDatabase`
- `isReplica` field added to `MssqlHost`
- `isReplica` field added to `MssqlInstance`
- `isReplica` field added to `MysqldbDatabase`
- `isReplica` field added to `MysqldbInstance`
- `isReplica` field added to `NasFileset`
- `isReplica` field added to `NasNamespace`
- `isReplica` field added to `NasShare`
- `isReplica` field added to `NasSystem`
- `isReplica` field added to `NasVolume`
- `isReplica` field added to `NutanixCategory`
- `isReplica` field added to `NutanixCategoryValue`
- `isReplica` field added to `NutanixCluster`
- `isReplica` field added to `NutanixPrismCentral`
- `shouldUseV4` input field added to `NutanixPrismCentralPatchInput`
- `isReplica` field added to `NutanixVm`
- `shouldRecoverCategories` input field added to `NutanixVmExportSnapshotJobConfigInput`
- `shouldRecoverCategories` input field added to `NutanixVmMountSnapshotJobConfigInput`
- `isReplica` field added to `OracleDataGuardGroup`
- `isReplica` field added to `OracleDatabase`
- `isReplica` field added to `OracleHost`
- `isReplica` field added to `OracleRac`
- `isReplica` field added to `PhysicalHost`
- `isReplica` field added to `PostgreSQLDatabase`
- `isReplica` field added to `PostgreSQLDbCluster`
??? note "4 fields added to `ProductDocumentation`"

    - `nextDocId`
    - `nextDocTitle`
    - `prevDocId`
    - `prevDocTitle`

- `cleanRecoverySessionId` input field added to `RestoreAzureAdObjectsWithPasswordsInput`
- `isReplica` field added to `SapHanaDatabase`
- `isReplica` field added to `SapHanaSystem`
- `isReplica` field added to `ShareFileset`
- `permittedPeers` field added to `SyslogExportRuleFull`
- `permittedPeers` input field added to `SyslogExportRuleFullInput`
- `permittedPeers` input field added to `SyslogExportRulePartialInput`
- `shouldUseV4` field added to `UpdateNutanixPrismCentralReply`
- `isReplica` field added to `Vcd`
- `isReplica` field added to `VcdOrg`
- `isReplica` field added to `VcdOrgVdc`
- `isReplica` field added to `VcdVapp`
- `isReplica` field added to `VcdVimServer`
- `isComputeVisibilityFilterDisabled` input field added to `VcenterConfigInput`
- `isComputeVisibilityFilterDisabled` input field added to `VcenterConfigV2Input`
- `isComputeVisibilityFilterDisabled` field added to `VcenterSummary`
- `isComputeVisibilityFilterDisabled` field added to `VcenterSummaryV2`
- `isComputeVisibilityFilterDisabled` input field added to `VcenterUpdateConfigV2Input`
- `isReplica` field added to `VsphereComputeCluster`
- `isReplica` field added to `VsphereDatacenter`
- `isReplica` field added to `VsphereDatastore`
- `isReplica` field added to `VsphereDatastoreCluster`
- `isReplica` field added to `VsphereFolder`
- `isReplica` field added to `VsphereHost`
- `isReplica` field added to `VsphereNetwork`
- `isReplica` field added to `VsphereResourcePool`
- `isReplica` field added to `VsphereTag`
- `isReplica` field added to `VsphereTagCategory`
- `isComputeVisibilityFilterDisabled` field added to `VsphereVcenter`
- `isReplica` field added to `VsphereVcenter`
- `isReplica` field added to `VsphereVm`
- `isReplica` field added to `WindowsCluster`
- `isReplica` field added to `WindowsFileset`
- Field `isReplica` was added to interface ActiveDirectoryDomainDescendantType
- Field `isReplica` was added to interface ActiveDirectoryDomainPhysicalChildType
- Field `isReplica` was added to interface CdmHierarchyObject
- Field `isReplica` was added to interface CdmHierarchySnappableNew
- Field `isReplica` was added to interface Db2InstanceDescendantType
- Field `isReplica` was added to interface Db2InstancePhysicalChildType
- Field `isReplica` was added to interface ExchangeDagDescendantType
- Field `isReplica` was added to interface ExchangeHostDescendantType
- Field `isReplica` was added to interface ExchangeHostPhysicalChildType
- Field `isReplica` was added to interface ExchangeServerDescendantType
- Field `isReplica` was added to interface FailoverClusterAppDescendantType
- Field `isReplica` was added to interface FailoverClusterAppPhysicalChildType
- Field `isReplica` was added to interface FailoverClusterTopLevelDescendantType
- Field `isReplica` was added to interface FilesetTemplateDescendantType
- Field `isReplica` was added to interface FilesetTemplatePhysicalChildType
- Field `isReplica` was added to interface FusionComputeClusterDescendant
- Field `isReplica` was added to interface FusionComputeClusterPhysicalChildType
- Field `isReplica` was added to interface FusionComputeHostDescendant
- Field `isReplica` was added to interface FusionComputeHostPhysicalChildType
- Field `isReplica` was added to interface FusionComputeSiteDescendant
- Field `isReplica` was added to interface FusionComputeSitePhysicalChildType
- Field `isReplica` was added to interface FusionComputeVrmDescendant
- Field `isReplica` was added to interface FusionComputeVrmPhysicalChildType
- Field `isReplica` was added to interface HostFailoverClusterDescendantType
- Field `isReplica` was added to interface HostFailoverClusterPhysicalChildType
- Field `isReplica` was added to interface HostShareDescendantType
- Field `isReplica` was added to interface HostSharePhysicalChildType
- Field `isReplica` was added to interface HyperVClusterDescendantType
- Field `isReplica` was added to interface HyperVClusterLogicalChildType
- Field `isReplica` was added to interface HyperVSCVMMDescendantType
- Field `isReplica` was added to interface HyperVSCVMMLogicalChildType
- Field `isReplica` was added to interface HypervServerDescendantType
- Field `isReplica` was added to interface HypervServerLogicalChildType
- Field `isReplica` was added to interface HypervTopLevelDescendantType
- Field `isReplica` was added to interface KosmosHierarchyObjectType
- Field `isReplica` was added to interface KosmosLeafHierarchyObjectType
- Field `isReplica` was added to interface KosmosParentHierarchyObjectDescendantType
- Field `isReplica` was added to interface KosmosParentHierarchyObjectPhysicalChildType
- Field `isReplica` was added to interface KosmosParentHierarchyObjectType
- Field `isReplica` was added to interface KosmosSnappableHierarchyObjectType
- Field `isReplica` was added to interface KubernetesClusterDescendant
- Field `isReplica` was added to interface KubernetesLabelDescendant
- Field `isReplica` was added to interface KubernetesNamespaceDescendant
- Field `isReplica` was added to interface ManagedVolumeDescendantType
- Field `isReplica` was added to interface ManagedVolumePhysicalChildType
- Field `isReplica` was added to interface MongoCollectionSetDescendantType
- Field `isReplica` was added to interface MongoCollectionSetPhysicalChildType
- Field `isReplica` was added to interface MongoDatabaseDescendantType
- Field `isReplica` was added to interface MongoDatabasePhysicalChildType
- Field `isReplica` was added to interface MongoSourceDescendantType
- Field `isReplica` was added to interface MongoSourcePhysicalChildType
- Field `isReplica` was added to interface MssqlAvailabilityGroupDescendantType
- Field `isReplica` was added to interface MssqlAvailabilityGroupLogicalChildType
- Field `isReplica` was added to interface MssqlHostDescendantType
- Field `isReplica` was added to interface MssqlHostPhysicalChildType
- Field `isReplica` was added to interface MssqlInstanceDescendantType
- Field `isReplica` was added to interface MssqlInstanceLogicalChildType
- Field `isReplica` was added to interface MssqlTopLevelDescendantType
- Field `Mutation`.cancelTaskchain is deprecated
- Field `isReplica` was added to interface NasNamespaceDescendantType
- Field `isReplica` was added to interface NasNamespaceLogicalChildType
- Field `isReplica` was added to interface NasShareDescendantType
- Field `isReplica` was added to interface NasShareLogicalChildType
- Field `isReplica` was added to interface NasSystemDescendantType
- Field `isReplica` was added to interface NasSystemLogicalChildType
- Field `isReplica` was added to interface NasVolumeDescendantType
- Field `isReplica` was added to interface NasVolumeLogicalChildType
- Field `isReplica` was added to interface NutanixCategoryDescendantType
- Field `isReplica` was added to interface NutanixCategoryLogicalChildType
- Field `isReplica` was added to interface NutanixCategoryValueDescendantType
- Field `isReplica` was added to interface NutanixCategoryValueLogicalChildType
- Field `isReplica` was added to interface NutanixClusterDescendantType
- Field `isReplica` was added to interface NutanixClusterLogicalChildType
- Field `isReplica` was added to interface NutanixPrismCentralDescendantType
- Field `isReplica` was added to interface NutanixPrismCentralLogicalChildType
- Field `isReplica` was added to interface NutanixTopLevelDescendantType
- Field `isReplica` was added to interface OracleDataGuardGroupDescendantType
- Field `isReplica` was added to interface OracleDataGuardGroupLogicalChildType
- Field `isReplica` was added to interface OracleHostDescendantType
- Field `isReplica` was added to interface OracleHostLogicalChildType
- Field `isReplica` was added to interface OracleRacDescendantType
- Field `isReplica` was added to interface OracleRacLogicalChildType
- Field `isReplica` was added to interface OracleTopLevelDescendantType
- Field `isReplica` was added to interface PhysicalHostDescendantType
- Field `isReplica` was added to interface PhysicalHostPhysicalChildType
- Field `isReplica` was added to interface SapHanaSystemDescendantType
- Field `isReplica` was added to interface SapHanaSystemPhysicalChildType
- Field `isReplica` was added to interface VcdCatalogDescendantType
- Field `isReplica` was added to interface VcdCatalogLogicalChildType
- Field `isReplica` was added to interface VcdDescendantType
- Field `isReplica` was added to interface VcdLogicalChildType
- Field `isReplica` was added to interface VcdOrgDescendantType
- Field `isReplica` was added to interface VcdOrgLogicalChildType
- Field `isReplica` was added to interface VcdOrgVdcDescendantType
- Field `isReplica` was added to interface VcdOrgVdcLogicalChildType
- Field `isReplica` was added to interface VcdTopLevelDescendantType
- Field `isReplica` was added to interface VcdVappDescendantType
- Field `isReplica` was added to interface VcdVappLogicalChildType
- Field `isReplica` was added to interface VsphereComputeClusterDescendantType
- Field `isReplica` was added to interface VsphereComputeClusterPhysicalChildType
- Field `isReplica` was added to interface VsphereContentLibraryDescendantType
- Field `isReplica` was added to interface VsphereContentLibraryLibraryChildType
- Field `isReplica` was added to interface VsphereDatacenterDescendantType
- Field `isReplica` was added to interface VsphereDatacenterFolderDescendantType
- Field `isReplica` was added to interface VsphereDatacenterFolderLogicalChildType
- Field `isReplica` was added to interface VsphereDatacenterFolderPhysicalChildType
- Field `isReplica` was added to interface VsphereDatacenterLogicalChildType
- Field `isReplica` was added to interface VsphereDatacenterPhysicalChildType
- Field `isReplica` was added to interface VsphereDatastoreClusterDescendantType
- Field `isReplica` was added to interface VsphereDatastoreClusterPhysicalChildType
- Field `isReplica` was added to interface VsphereFolderDescendantType
- Field `isReplica` was added to interface VsphereFolderLogicalChildType
- Field `isReplica` was added to interface VsphereHostDescendantType
- Field `isReplica` was added to interface VsphereHostPhysicalChildType
- Field `isReplica` was added to interface VsphereResourcePoolDescendantType
- Field `isReplica` was added to interface VsphereResourcePoolPhysicalChildType
- Field `isReplica` was added to interface VsphereTagCategoryDescendantType
- Field `isReplica` was added to interface VsphereTagCategoryTagChildType
- Field `isReplica` was added to interface VsphereTagDescendantType
- Field `isReplica` was added to interface VsphereTagTagChildType
- Field `isReplica` was added to interface VsphereVcenterDescendantType
- Field `isReplica` was added to interface VsphereVcenterLibraryChildType
- Field `isReplica` was added to interface VsphereVcenterLogicalChildType
- Field `isReplica` was added to interface VsphereVcenterPhysicalChildType
- Field `isReplica` was added to interface VsphereVcenterTagChildType
- Field `isReplica` was added to interface WindowsClusterDescendantType
- Field `isReplica` was added to interface WindowsClusterLogicalChildType

## June 15, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `Query`.mssqlLogShippingTargets changed type from `MssqlLogShippingSummaryV2ListResponse` to `MssqlLogShippingSummaryV2ListResponse`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument after: String added to field `Query.azureRegions`
- Argument before: String added to field `Query.azureRegions`
- Argument first: Int added to field `Query.azureRegions`
- Argument last: Int added to field `Query.azureRegions`
- Argument after: String added to field `Query.azureResourceGroups`
- Argument before: String added to field `Query.azureResourceGroups`
- Argument first: Int added to field `Query.azureResourceGroups`
- Argument last: Int added to field `Query.azureResourceGroups`
- Argument after: String added to field `Query.azureStorageAccounts`
- Argument before: String added to field `Query.azureStorageAccounts`
- Argument first: Int added to field `Query.azureStorageAccounts`
- Argument last: Int added to field `Query.azureStorageAccounts`
- Argument after: String added to field `Query.azureSubscriptions`
- Argument before: String added to field `Query.azureSubscriptions`
- Argument first: Int added to field `Query.azureSubscriptions`
- Argument last: Int added to field `Query.azureSubscriptions`
- Argument after: String added to field `Query.azureVNets`
- Argument before: String added to field `Query.azureVNets`
- Argument first: Int added to field `Query.azureVNets`
- Argument last: Int added to field `Query.azureVNets`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `MARIADB_INSTANCE` enum value added to enum `ActivityObjectTypeEnum`
- `AGENT_CLOUD_SECURITY_ALERT` enum value added to enum `ActivityTypeEnum`
- `MARIADB_INSTANCE` enum value added to enum `AuditObjectType`
??? note "4 enum values added to enum `AuthorizedOperation`"

    - `MANAGE_FEATURE_ENABLEMENT`
    - `MANAGE_PAN_XSOAR_INTEGRATION`
    - `VIEW_FEATURE_ENABLEMENT`
    - `VIEW_PAN_XSOAR_INTEGRATION`

- `MARIADB_INSTANCE` enum value added to enum `EventObjectType`
- `AGENT_CLOUD_SECURITY_ALERT` enum value added to enum `EventType`
- `SQL_DB_CONNECTIVITY_OPTIONAL` enum value added to enum `ExoHealthCheckType`
- `SQL_MI_CONNECTIVITY_OPTIONAL` enum value added to enum `ExoHealthCheckType`
- `ARCHIVAL_LOCATION_IDS` enum value added to enum `FieldEnum`
- `UNSUPPORTED_RCV_TIER` enum value added to enum `FileRecoveryFeasibility`
- `UNSUPPORTED_STORAGE_CLASS` enum value added to enum `FileRecoveryFeasibility`
- `SECURITY_IDENTITY_EVENT_GROUP_IS_PRIVILEGED` enum value added to enum `FilterType`
??? note "5 enum values added to enum `HierarchyFilterField`"

    - `DIRECTLY_PAUSED_SINCE`
    - `MARIADB_DATABASE_CDM_ID`
    - `MARIADB_HOST_CONNECTION_STATUS`
    - `MARIADB_INSTANCE_ID`
    - `PROXMOX_NODE_RBS_CONFIGURED`

- `MARIADB_DATABASE` enum value added to enum `HierarchyObjectTypeEnum`
- `MARIADB_INSTANCE` enum value added to enum `HierarchyObjectTypeEnum`
- `PAN_XSOAR` enum value added to enum `IntegrationType`
- `POWER_PLATFORM` enum value added to enum `InventoryCard`
- `MARIADB_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `MARIADB_DATABASE` enum value added to enum `ManagedObjectType`
- `MARIADB_INSTANCE` enum value added to enum `ManagedObjectType`
??? note "11 enum values added to enum `ObjectTypeEnum`"

    - `MARIADB_INSTANCE`
    - `POWER_PLATFORM_AI_FLOW`
    - `POWER_PLATFORM_BUSINESS_PROCESS_FLOW`
    - `POWER_PLATFORM_BUSINESS_RULE`
    - `POWER_PLATFORM_CANVAS_APP`
    - `POWER_PLATFORM_CLASSIC_WORKFLOW`
    - `POWER_PLATFORM_CLOUD_FLOW`
    - `POWER_PLATFORM_CUSTOM_ACTION`
    - `POWER_PLATFORM_DESKTOP_FLOW`
    - `POWER_PLATFORM_DIALOG`
    - `POWER_PLATFORM_MODEL_DRIVEN_APP`

??? note "4 enum values added to enum `Operation`"

    - `MANAGE_FEATURE_ENABLEMENT`
    - `MANAGE_PAN_XSOAR_INTEGRATION`
    - `VIEW_FEATURE_ENABLEMENT`
    - `VIEW_PAN_XSOAR_INTEGRATION`

- `OBJECT_BACKUP_WINDOW` enum value added to enum `PendingActionGroupTypeEnum`
- `OBJECT_BACKUP_WINDOW_SYNC` enum value added to enum `PendingActionSubGroupTypeEnum`
??? note "3 enum values added to enum `PolarisReportViewType`"

    - `PAUSED_CLUSTERS_REPORT`
    - `PAUSED_OBJECTS_REPORT`
    - `PAUSED_SLA_REPORT`

- `APPFLOWS_ADFR` enum value added to enum `ProductName`
- `PROTECTION_PAUSE` enum value added to enum `ReportCategory`
- `POWER_PLATFORM_OBJECT_TYPE` enum value added to enum `SlaObjectType`
??? note "3 enum values added to enum `TableViewType`"

    - `PAUSED_CLUSTERS_TABLE`
    - `PAUSED_OBJECTS_TABLE`
    - `PAUSED_SLA_TABLE`

- `MANAGE_CUSTOM_CERTIFICATES` enum value added to enum `TprRule`
??? note "10 enum values added to enum `WorkloadLevelHierarchy`"

    - `POWER_PLATFORM_AI_FLOW`
    - `POWER_PLATFORM_BUSINESS_PROCESS_FLOW`
    - `POWER_PLATFORM_BUSINESS_RULE`
    - `POWER_PLATFORM_CANVAS_APP`
    - `POWER_PLATFORM_CLASSIC_WORKFLOW`
    - `POWER_PLATFORM_CLOUD_FLOW`
    - `POWER_PLATFORM_CUSTOM_ACTION`
    - `POWER_PLATFORM_DESKTOP_FLOW`
    - `POWER_PLATFORM_DIALOG`
    - `POWER_PLATFORM_MODEL_DRIVEN_APP`

??? note "85 types added"

    - `ActionInput`
    - `ActorType`
    - `AdIrInfoInput`
    - `AutomationRuleInput`
    - `AzureAdTenantType`
    - `BackupNodePreferenceInput`
    - `BackupNodePreferenceStrategy`
    - `CreateOnDemandGlueIcebergTableBackupInput`
    - `CreateOnDemandGlueIcebergTableBackupReply`
    - `CreateRemediationMetadata`
    - `CreateSecurityPolicyInput`
    - `CreateSecurityPolicyReply`
    - `CreateViolationRemediationInput`
    - `DailyViolationsSummary`
    - `DataGovViolatedHitsSummary`
    - `FilterConfigInput`
    - `FilterGroupConfigInput`
    - `FilterNode`
    - `FilterTreeValue`
    - `FilterTreeValues`
    - `FilterValueWithProvider`
    - `FilterValuesWithProvider`
    - `GcpBigQueryDatasetSpecificSnapshot`
    - `GcpBigQueryTableSpecificSnapshot`
    - `GcpBigQueryTableType`
    - `GetPoliciesMaxLastEvaluatedAtType`
    - `GetPolicyFilterValuesType`
    - `GetPossibleCategoriesType`
    - `GetRemediationTypesType`
    - `GlueIcebergExportToExistingTableRecoveryTarget`
    - `GlueIcebergExportToNewTableRecoveryTarget`
    - `GlueIcebergInPlaceRecoveryTarget`
    - `GlueIcebergInventoryStatsReply`
    - `IdentityEventFilter`
    - `IdentityEventPolicyInfoInput`
    - `IdentityPolicyInfoInput`
    - `IdentityViolationsSummary`
    - `IdpPolicyInfoInput`
    - `K8sTransformsInput`
    - `MipLabelInfoInput`
    - `MongoOpsManagerCustomNodeConfigInput`
    - `MongoOpsManagerManagedSourceRecoveryRequestConfigRecoveryMode`
    - `OktaTenantSpecificSnapshot`
    - `PanXsoarIntegrationConfig`
    - `PanXsoarIntegrationConfigInput`
    - `PerDayViolationSummary`
    - `PolicyResult`
    - `PolicyTypeFilter`
    - `PolicyTypeInfoInput`
    - `PolicyViolationsByResource`
    - `PolicyViolationsByResourceConnection`
    - `PolicyViolationsByResourceEdge`
    - `PossibleFilterValues`
    - `PowerPlatformEnvironment`
    - `PrincipalMetadataFiltersInput`
    - `RecoverGlueIcebergTableSnapshotInput`
    - `RecoverGlueIcebergTableSnapshotReply`
    - `RecoveryPlanAwsAccount`
    - `RecoveryPlanAzureSubscription`
    - `RecoveryPlanCdmCluster`
    - `RecoveryPlanLocationDetails`
    - `RemediationDetailsInput`
    - `RemediationTargetsInput`
    - `RemediationTicketInfoInput`
    - `ResourceFilterInput`
    - `StringArrayInput`
    - `TicketContentsInput`
    - `TicketDetailsInput`
    - `TicketFieldEntryInput`
    - `TicketFieldType`
    - `TicketFieldValueInput`
    - `UnregisteredDcFilter`
    - `UnregisteredDcFilterField`
    - `UnregisteredDcSortByField`
    - `UnregisteredDomainControllerWithDomain`
    - `UnregisteredDomainControllerWithDomainConnection`
    - `UnregisteredDomainControllerWithDomainEdge`
    - `UpdateDSPMPolicyInput`
    - `V1DeleteK8sClusterRequestSource`
    - `ViolationCategorySummary`
    - `ViolationsCategorySummary`
    - `ViolationsEnvironmentSummaries`
    - `ViolationsEnvironmentSummary`
    - `ViolationsInsights`
    - `ViolationsSummary`

- `tenantType` field added to `AzureAdDirectory`
- `internalKmsSpec` field added to `AzureO365ExocomputeCluster`
- `isAssignedByParentAccount` input field added to `ClusterFilterInput`
- `source` input field added to `DeleteK8sClusterInput`
- `shouldRestoreFileVersions` input field added to `DriveRestoreConfig`
- `timeParam` input field added to `Filter`
- `recoveryPurpose` input field added to `GcpNativeExportDiskInput`
- `recoveryPurpose` input field added to `GcpNativeExportGceInstanceInput`
- `recoveryPurpose` input field added to `GcpNativeRestoreGceInstanceInput`
- `wsfcEnvironmentTag` input field added to `HostRegisterInput`
- `wsfcEnvironmentTag` input field added to `HostUpdateInput`
- `panXsoar` field added to `IntegrationConfig`
- `panXsoar` input field added to `IntegrationConfigInput`
??? note "5 input fields added to `K8sClusterAddInput`"

    - `helmChartVersion`
    - `helmMinCdmVersion`
    - `maxConcurrentAgents`
    - `maxPvcsPerAgent`
    - `pvcGroupingStrategy`

??? note "3 input fields added to `K8sClusterUpdateConfigInput`"

    - `maxConcurrentAgents`
    - `maxPvcsPerAgent`
    - `pvcGroupingStrategy`

- `transforms` input field added to `K8sExportParametersInput`
- `labelSelector` input field added to `K8sProtectionSetUpdateConfigInput`
- `transforms` input field added to `K8sRestoreParametersInput`
- `transforms` input field added to `K8sVMExportParametersInput`
- `hostId` input field added to `MarkAgentSecondaryCertificateInput`
- `recoveryMode` input field added to `MongoOpsManagerManagedSourceRecoveryRequestConfigInput`
- `mssqlAllowDirtyReadForAgQuery` field added to `MssqlHostConfiguration`
??? note "6 fields added to `Mutation`"

    - `createOnDemandGlueIcebergTableBackup`
    - `createSecurityPolicy`
    - `createViolationRemediation`
    - `deleteSecurityPolicy`
    - `recoverGlueIcebergTableSnapshot`
    - `updateSecurityPolicy`

- `runSqlDbConnectivityCheck` input field added to `OptionalHealthChecksInput`
- `runSqlMiConnectivityCheck` input field added to `OptionalHealthChecksInput`
??? note "3 fields added to `OracleDataGuardGroup`"

    - `isZeroRpoEnabled`
    - `logRatePerRmanChannelInMb`
    - `ratePerRmanChannelInMb`

??? note "3 fields added to `OracleRacDetail`"

    - `backupNodes`
    - `primaryNode`
    - `secondaryNodes`

- `backupNodePreference` input field added to `PostgresHaClusterConfigInput`
- `dbUsername` input field added to `PostgresHaReplicaConfigInput`
??? note "15 fields added to `Query`"

    - `allPolicyCategories`
    - `allPolicyFilterTypes`
    - `allPolicyFilterValues`
    - `allRemediationTypes`
    - `allSecurityPolicies`
    - `dailyViolationsSummary`
    - `glueIcebergInventoryStats`
    - `glueIcebergTable`
    - `policiesMaxLastEvaluatedAt`
    - `policyViolation`
    - `policyViolationsByResource`
    - `securityPolicy`
    - `unifiedUnregisteredDomainControllers`
    - `violationsCategorySummary`
    - `violationsEnvironmentSummary`

- `lssPassword` input field added to `RecoverToFullBackupSapHanaDbConfigInput`
- `lssPassword` input field added to `RecoverToPointInTimeSapHanaDbConfigInput`
- `locationDetails` field added to `RecoveryPlanLocation`
- `suspendedTprPolicyIds` field added to `RotateServiceAccountSecretReply`
- `encryptionType` field added to `RubrikManagedRcvGcpTarget`
- `shouldBypassProxy` field added to `RubrikManagedRcvGcpTarget`
- `lssPassword` input field added to `SapHanaSystemCopyConfigInput`
- `dnsServers` field added to `SmbDomainDetail`
- `recoveryPurpose` input field added to `StartExportAzureNativeManagedDiskJobInput`
- `recoveryPurpose` input field added to `StartExportAzureNativeVirtualMachineJobInput`
- `recoveryPurpose` input field added to `StartRestoreAzureNativeVirtualMachineJobInput`
- `patId` field added to `User`
- `actorType` field added to `UserAudit`
- Input field `objectIds` of type [String!] with default value [] was added to input object type `GetObjectPauseListFilterParams`
- Input field `namespaceExcludePatterns` of type [String!] with default value [] was added to input object type `K8sProtectionSetUpdateConfigInput`
- Input field `namespaceIncludePatterns` of type [String!] with default value [] was added to input object type `K8sProtectionSetUpdateConfigInput`
- Input field `customNodes` of type [MongoOpsManagerCustomNodeConfigInput!] with default value [] was added to input object type `MongoOpsManagerManagedSourceRecoveryRequestConfigInput`
- Input field `dnsServers` of type [String!] with default value [] was added to input object type `SmbDomainJoinRequestInput`

## June 08, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `CloudNativeSnapshotTypeDetails`.rcvTier changed type from `String` to `RcsTierEnumType`
- Field `CloudNativeSnapshotTypeDetails`.storageClassTier changed type from `String` to `CloudNativeStorageClassTier`!
- Field `Cluster`.type changed type from `ClusterTypeEnum` to `ClusterTypeEnum`!
- Input field `ObjectInfoType.objectId` changed type from `UUID`! to `UUID`
- Input field `SecretConfig.secretValue` changed type from `String`! to `String`
- Input field `SendTestMessageToWebhookInput.authInfo` changed type from `WebhookAuthInfoV2Input`! to `WebhookAuthInfoV2Input`
- Input field `WebhookPayload.authInfo` changed type from `WebhookAuthInfoV2Input`! to `WebhookAuthInfoV2Input`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument after: String added to field `Query.userActivityTimeline`
- Argument before: String added to field `Query.userActivityTimeline`
- Argument first: Int added to field `Query.userActivityTimeline`
- Argument last: Int added to field `Query.userActivityTimeline`
- Argument after: String added to field `Query.userAnalyzerAccess`
- Argument before: String added to field `Query.userAnalyzerAccess`
- Argument first: Int added to field `Query.userAnalyzerAccess`
- Argument last: Int added to field `Query.userAnalyzerAccess`
- Argument after: String added to field `Query.userFileActivityTimeline`
- Argument before: String added to field `Query.userFileActivityTimeline`
- Argument first: Int added to field `Query.userFileActivityTimeline`
- Argument last: Int added to field `Query.userFileActivityTimeline`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `AUTH0_TENANT` enum value added to enum `ActivityObjectTypeEnum`
- `AUTH0_TENANT` enum value added to enum `AuditObjectType`
- `EDIT_SUPPRESS_EVENT_NOTIFICATION_RULE` enum value added to enum `AuthorizedOperation`
- `VIEW_SUPPRESS_EVENT_NOTIFICATION_RULE` enum value added to enum `AuthorizedOperation`
??? note "4 enum values added to enum `AzureAdRelationshipEnumType`"

    - `INTUNE_ROLE_ASSIGNMENT_MEMBER`
    - `MANAGER`
    - `NOTIFICATION_RECIPIENT`
    - `REVIEWER`

??? note "3 enum values added to enum `AzureAdReverseRelationshipType`"

    - `DIRECT_REPORT`
    - `NOTIFICATION_RECIPIENT_OF`
    - `REVIEWER_OF`

- `CCES_BAAS` enum value added to enum `CloudAccountFeature`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `CloudNativeObjectType`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `CloudNativeTagObjectType`
- `AUTH0_TENANT` enum value added to enum `EventObjectType`
- `RZL` enum value added to enum `FeedType`
??? note "3 enum values added to enum `HierarchyFilterField`"

    - `FUSION_COMPUTE_NETWORK_TYPE`
    - `IS_MYSQLDB_SYSTEM_DATABASE`
    - `POSTGRES_DB_CLUSTER_MODE`

??? note "13 enum values added to enum `HierarchyObjectTypeEnum`"

    - `AUTH0_TENANT`
    - `OLVM_TAG`
    - `POWER_PLATFORM_AI_FLOW`
    - `POWER_PLATFORM_BUSINESS_PROCESS_FLOW`
    - `POWER_PLATFORM_BUSINESS_RULE`
    - `POWER_PLATFORM_CANVAS_APP`
    - `POWER_PLATFORM_CLASSIC_WORKFLOW`
    - `POWER_PLATFORM_CLOUD_FLOW`
    - `POWER_PLATFORM_CUSTOM_ACTION`
    - `POWER_PLATFORM_DESKTOP_FLOW`
    - `POWER_PLATFORM_DIALOG`
    - `POWER_PLATFORM_ENVIRONMENT`
    - `POWER_PLATFORM_MODEL_DRIVEN_APP`

- `POWER_PLATFORM_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
??? note "12 enum values added to enum `ManagedObjectType`"

    - `OLVM_TAG`
    - `POWER_PLATFORM_AI_FLOW`
    - `POWER_PLATFORM_BUSINESS_PROCESS_FLOW`
    - `POWER_PLATFORM_BUSINESS_RULE`
    - `POWER_PLATFORM_CANVAS_APP`
    - `POWER_PLATFORM_CLASSIC_WORKFLOW`
    - `POWER_PLATFORM_CLOUD_FLOW`
    - `POWER_PLATFORM_CUSTOM_ACTION`
    - `POWER_PLATFORM_DESKTOP_FLOW`
    - `POWER_PLATFORM_DIALOG`
    - `POWER_PLATFORM_ENVIRONMENT`
    - `POWER_PLATFORM_MODEL_DRIVEN_APP`

- `EDIT_SUPPRESS_EVENT_NOTIFICATION_RULE` enum value added to enum `Operation`
- `VIEW_SUPPRESS_EVENT_NOTIFICATION_RULE` enum value added to enum `Operation`
??? note "8 enum values added to enum `ProductName`"

    - `BAAS_UNSTRUCTURED`
    - `RADAR_BAAS`
    - `RADAR_BAAS_UNSTRUCTURED`
    - `SONAR_BAAS`
    - `TH_BAAS`
    - `TH_BAAS_UNSTRUCTURED`
    - `TM_BAAS`
    - `TM_BAAS_UNSTRUCTURED`

- `POST_CONVERSION_IN_PROGRESS` enum value added to enum `RcvConversionStatus`
- `POST_CONVERSION_SUCCEEDED` enum value added to enum `RcvConversionStatus`
- `AUTH0_TENANT` enum value added to enum `WorkloadLevelHierarchy`
??? note "17 types added"

    - `AwsServiceType`
    - `AzureNativeResourceEncryptionType`
    - `CloudNativeStorageClassTier`
    - `DeltaInterval`
    - `GenerateRecoveryReportInput`
    - `GenerateRecoveryReportReply`
    - `IntuneSettingItemKeyType`
    - `ListResourceSpecsReq`
    - `M365AbrRecoveryPlan`
    - `MountExportSnapshotJobCommonOptionsV2RecoveryPurpose`
    - `RcvEntitlementGroupQueryInput`
    - `RcvEntitlementRunway`
    - `RecoveryReport`
    - `RecoveryReportInput`
    - `RecoveryReportStatus`
    - `ResumeRecoveryInput`
    - `WebhookEncodedAuthInfoV2Input`

??? note "8 fields added to `AzureExocomputeConfigValidationInfo`"

    - `isAzurePostgresFlexServerNetworkingIncomplete`
    - `isAzurePostgresFlexServerPrivateDnsZoneDoesNotExist`
    - `isAzurePostgresFlexServerPrivateDnsZoneInDifferentSubscription`
    - `isAzurePostgresFlexServerPrivateDnsZoneInvalid`
    - `isAzurePostgresFlexServerPrivateDnsZoneNotLinkedToVnet`
    - `isAzurePostgresFlexServerSubnetNotDelegatedToPostgres`
    - `isAzurePostgresFlexServerSubnetNotInExocomputeVnet`
    - `isAzurePostgresFlexServerSubnetTooSmall`

- `azurePostgresFlexServerPrivateDnsZoneId` field added to `AzureExocomputeOptionalConfigInRegion`
- `azurePostgresFlexServerSubnetNativeId` field added to `AzureExocomputeOptionalConfigInRegion`
??? note "7 fields added to `AzurePostgresFlexibleServer`"

    - `dataEncryptionType`
    - `engineVersion`
    - `haMode`
    - `hostname`
    - `skuTier`
    - `storageSizeGb`
    - `vCoresCount`

- `previousJobInstanceId` input field added to `FilesetRestoreFilesJobConfigInput`
- `templateAllowlistFilesystemPaths` field added to `FilesetTemplate`
- `templateBlocklistFilesystemTypes` field added to `FilesetTemplate`
- `allowIdpInitiatedSso` field added to `IdentityProvider`
??? note "5 fields added to `IntuneDeviceManagementSecretSetting`"

    - `collectionDefinitionId`
    - `itemKeyType`
    - `itemKeyValue`
    - `passwordCount`
    - `rowIndex`

??? note "4 fields added to `KubernetesProtectionSet`"

    - `customResourceDependencies`
    - `labelSelector`
    - `namespaceExcludePatterns`
    - `namespaceIncludePatterns`

- `allowIdpInitiatedSso` input field added to `ModifyIdentityProviderInput`
- `generateRecoveryReport` field added to `Mutation`
- `resumeRecovery` field added to `Mutation`
- `recoveryPlanId` field added to `MvcAnalysisJob`
- `recoveryPlans` field added to `MvcProfile`
- `isZeroRpoEnabled` field added to `OracleDatabase`
??? note "4 fields added to `OracleRac`"

    - `backupNodes`
    - `primaryNode`
    - `secondaryNodes`
    - `shouldEnableMultiNodeBackup`

- `deltaInterval` field added to `PermissionsGroupWithVersion`
- `deltaMigrated` field added to `PermissionsGroupWithVersion`
??? note "3 fields added to `Query`"

    - `allRcvEntitlementRunways`
    - `allResourceSpecs`
    - `recoveryReport`

- `subType` field added to `RubrikManagedNfsTarget`
- `collectionDefinitionId` input field added to `SecretConfig`
- `rowIndex` input field added to `SecretConfig`
- `encodedAuthInfo` input field added to `SendTestMessageToWebhookInput`
- `encodedUrl` input field added to `SendTestMessageToWebhookInput`
- `isSortable` field added to `TemplateTableColumn`
- `encodedAuthInfo` input field added to `WebhookPayload`
- `encodedUrl` input field added to `WebhookPayload`
- Input field `azurePostgresFlexServerPrivateDnsZoneId` of type `String` with default value "" was added to input object type `AzureExocomputeOptionalConfigInRegionInput`
- Input field `azurePostgresFlexServerSubnetNativeId` of type `String` with default value "" was added to input object type `AzureExocomputeOptionalConfigInRegionInput`
- Field `RcvEntitlement`.bundle is deprecated
- Deprecation reason on field `RubrikManagedS3CompatibleTarget.ibmDetails` has changed from `Deprecated`: please use ibmDetail instead. to `Use` ibmDetail instead.
- Deprecation reason on field `RubrikManagedS3CompatibleTarget.immutabilitySettings` has changed from `Deprecated`: please use immutabilitySetting instead. to `Use` immutabilitySetting instead.
- Input field `secretValues` of type [String!] was added to input object type `SecretConfig`
- Input field `awsServiceType` of type [AwsServiceType!] was added to input object type `SnappableFilterInput`
- Input field `awsServiceType` of type [AwsServiceType!] was added to input object type `SnappableFilterInputWithSearch`
- Input field `awsServiceType` of type [AwsServiceType!] was added to input object type `SnappableGroupByFilterInput`

## June 01, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `UnregisteredDomainControllerInfo`.fsmoRoles changed type from [String!]! to [FsmoRoles!]!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument outpostArn: String added to field `Query.allEc2InstanceTypesByRegionFromAws`
- Argument feature: CloudAccountFeature added to field `Query.allKmsEncryptionKeysByRegionFromAws`
- Argument after: String added to field `Query.analyzerGroups`
- Argument before: String added to field `Query.analyzerGroups`
- Argument first: Int added to field `Query.analyzerGroups`
- Argument last: Int added to field `Query.analyzerGroups`
- Argument after: String added to field `Query.sonarReport`
- Argument before: String added to field `Query.sonarReport`
- Argument first: Int added to field `Query.sonarReport`
- Argument last: Int added to field `Query.sonarReport`
- Argument after: String added to field `RscPermsToCdmInfoOut.incompatibleClusters`
- Argument before: String added to field `RscPermsToCdmInfoOut.incompatibleClusters`
- Argument first: Int added to field `RscPermsToCdmInfoOut.incompatibleClusters`
- Argument last: Int added to field `RscPermsToCdmInfoOut.incompatibleClusters`
- Argument after: String added to field `RscPermsToCdmInfoOut.removedClusters`
- Argument before: String added to field `RscPermsToCdmInfoOut.removedClusters`
- Argument first: Int added to field `RscPermsToCdmInfoOut.removedClusters`
- Argument last: Int added to field `RscPermsToCdmInfoOut.removedClusters`
- Argument after: String added to field `RscPermsToCdmInfoOut.syncedClusters`
- Argument before: String added to field `RscPermsToCdmInfoOut.syncedClusters`
- Argument first: Int added to field `RscPermsToCdmInfoOut.syncedClusters`
- Argument last: Int added to field `RscPermsToCdmInfoOut.syncedClusters`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `PING_FEDERATE_CLUSTER` enum value added to enum `ActivityObjectTypeEnum`
- `PRINCIPAL_PKI_ENROLLMENT_SERVICE` enum value added to enum `ActivityObjectTypeEnum`
??? note "3 enum values added to enum `AuditObjectType`"

    - `AGENT_CLOUD_ALERT`
    - `AGENT_CLOUD_VIOLATION`
    - `PING_FEDERATE_CLUSTER`

??? note "4 enum values added to enum `AuthorizedOperation`"

    - `ASSIGN_COPY_SCHEDULES`
    - `MANAGE_COPY_SCHEDULES`
    - `USE_AS_COPY_TARGET`
    - `VIEW_COPY_SCHEDULES`

- `NAME` enum value added to enum `AzureAdObjectSearchType`
- `AZURE_DEVOPS_DEVELOPER_COLLABORATION_PROTECTION` enum value added to enum `CloudAccountFeature`
??? note "8 enum values added to enum `DataGovObjectType`"

    - `OPENSTACK_AVAILABILITY_ZONE`
    - `OPENSTACK_DOMAIN`
    - `OPENSTACK_ENVIRONMENT`
    - `OPENSTACK_HOST`
    - `OPENSTACK_PROJECT`
    - `OPENSTACK_REGION`
    - `OPENSTACK_ROOT`
    - `OPENSTACK_VIRTUAL_MACHINE`

- `CONNECTION_STATUS_CONNECTING` enum value added to enum `DevopsConnectionStatus`
- `PING_FEDERATE_CLUSTER` enum value added to enum `EventObjectType`
- `PRINCIPAL_PKI_ENROLLMENT_SERVICE` enum value added to enum `EventObjectType`
- `BIGQUERY` enum value added to enum `GcpNativeProtectionFeature`
- `DOMAIN_CONTROLLER_HAS_AGENT` enum value added to enum `HierarchyFilterField`
- `GCP_BIGQUERY` enum value added to enum `InventoryCard`
- `AD_PKI_ENROLLMENT_SERVICE` enum value added to enum `NativeType`
- `GCP_BIGQUERY_DATASET` enum value added to enum `ObjectTypeEnum`
??? note "4 enum values added to enum `Operation`"

    - `ASSIGN_COPY_SCHEDULES`
    - `MANAGE_COPY_SCHEDULES`
    - `USE_AS_COPY_TARGET`
    - `VIEW_COPY_SCHEDULES`

- `PKI_ENROLLMENT_SERVICE` enum value added to enum `PrincipalRiskySummaryPrincipalType`
- `REMEDIATION_DISABLED_REASON_AD_DNS_EVENTS_DISABLED` enum value added to enum `RemediationDisabledReason`
- `POWER_PLATFORM_APP` enum value added to enum `SaasAppType`
- `POWER_PLATFORM_FLOW` enum value added to enum `SaasAppType`
- `POWER_PLATFORM_ORG` enum value added to enum `SaasOrgType`
- `IDENTITY_ACTIVITY` enum value added to enum `TemplateMessageType`
- `PKI_ENROLLMENT_SERVICE` enum value added to enum `ViolationPrincipalType`
- `GCP_BIGQUERY_DATASET` enum value added to enum `WorkloadLevelHierarchy`
- `catalogId` field added to `AzureAdEmAccessPackage`
- `tenantUuid` field added to `AzureDevOpsOrganization`
??? note "89 types added"

    - `AzurePostgresFlexibleServerConfig`
    - `AzurePostgresFlexibleServerConfigInput`
    - `BulkCreateFusionComputeVmBackupInput`
    - `CloudDirectEventSeriesTaskReportReply`
    - `CloudDirectJobRecentErrorsReportReply`
    - `CreateFusionComputeMountInput`
    - `DeleteFusionComputeMountInput`
    - `DownloadFilesFromFusionComputeSnapshotInput`
    - `FusionComputeCluster`
    - `FusionComputeClusterConnection`
    - `FusionComputeClusterDescendant`
    - `FusionComputeClusterDescendantConnection`
    - `FusionComputeClusterDescendantEdge`
    - `FusionComputeClusterEdge`
    - `FusionComputeClusterPhysicalChildType`
    - `FusionComputeClusterPhysicalChildTypeConnection`
    - `FusionComputeClusterPhysicalChildTypeEdge`
    - `FusionComputeDatastore`
    - `FusionComputeDatastoreConnection`
    - `FusionComputeDatastoreEdge`
    - `FusionComputeDatastoreMigrationConfigInput`
    - `FusionComputeEchoRequest`
    - `FusionComputeEchoResponse`
    - `FusionComputeHost`
    - `FusionComputeHostConnection`
    - `FusionComputeHostDescendant`
    - `FusionComputeHostDescendantConnection`
    - `FusionComputeHostDescendantEdge`
    - `FusionComputeHostEdge`
    - `FusionComputeHostPhysicalChildType`
    - `FusionComputeHostPhysicalChildTypeConnection`
    - `FusionComputeHostPhysicalChildTypeEdge`
    - `FusionComputeMissedSnapshotsInput`
    - `FusionComputeMountDetail`
    - `FusionComputeMountDetailConnection`
    - `FusionComputeMountDetailEdge`
    - `FusionComputeMountVmConfigInput`
    - `FusionComputeMountsSortByField`
    - `FusionComputeNetwork`
    - `FusionComputeNetworkConnection`
    - `FusionComputeNetworkEdge`
    - `FusionComputeNicSpec`
    - `FusionComputeResourceSpec`
    - `FusionComputeSite`
    - `FusionComputeSiteConnection`
    - `FusionComputeSiteDescendant`
    - `FusionComputeSiteDescendantConnection`
    - `FusionComputeSiteDescendantEdge`
    - `FusionComputeSiteEdge`
    - `FusionComputeSitePhysicalChildType`
    - `FusionComputeSitePhysicalChildTypeConnection`
    - `FusionComputeSitePhysicalChildTypeEdge`
    - `FusionComputeSnapshotConsistencyMandate`
    - `FusionComputeSnapshotResourceSpecInput`
    - `FusionComputeSnapshotResourceSpecReply`
    - `FusionComputeUnmountConfigInput`
    - `FusionComputeUpdateMountConfigInput`
    - `FusionComputeVirtualDisk`
    - `FusionComputeVirtualDiskConnection`
    - `FusionComputeVirtualDiskEdge`
    - `FusionComputeVirtualDisksSortByField`
    - `FusionComputeVirtualMachine`
    - `FusionComputeVirtualMachineConnection`
    - `FusionComputeVirtualMachineEdge`
    - `FusionComputeVmMountDetailV1`
    - `FusionComputeVmMountSummaryV1`
    - `FusionComputeVmPatchInput`
    - `FusionComputeVmProperties`
    - `FusionComputeVmStatus`
    - `FusionComputeVrm`
    - `FusionComputeVrmConnection`
    - `FusionComputeVrmDescendant`
    - `FusionComputeVrmDescendantConnection`
    - `FusionComputeVrmDescendantEdge`
    - `FusionComputeVrmEdge`
    - `FusionComputeVrmPhysicalChildType`
    - `FusionComputeVrmPhysicalChildTypeConnection`
    - `FusionComputeVrmPhysicalChildTypeEdge`
    - `HelmStatus`
    - `KosmosPerObjectAsyncRequestStatus`
    - `MigrateFusionComputeMountInput`
    - `PatchFusionComputeVmInput`
    - `PerObjectPostgresRestoreSettingsInput`
    - `QueryFusionComputeMountsFilter`
    - `QueryFusionComputeMountsFilterField`
    - `QueryFusionComputeVirtualDisksFilter`
    - `QueryFusionComputeVirtualDisksFilterField`
    - `UpdateFusionComputeMountInput`
    - `UpdateFusionComputeMountReply`

- `backupCompressionLibraryPath` input field added to `Db2DatabaseConfigInput`
- `isBackupCompressionEnabled` input field added to `Db2DatabaseConfigInput`
- `templateAllowlistFilesystemPaths` field added to `FilesetTemplateCreate`
- `templateBlocklistFilesystemTypes` field added to `FilesetTemplateCreate`
- `templateAllowlistFilesystemPaths` input field added to `FilesetTemplateCreateInput`
- `templateBlocklistFilesystemTypes` input field added to `FilesetTemplateCreateInput`
- `templateAllowlistFilesystemPaths` input field added to `FilesetTemplatePatchInput`
- `templateBlocklistFilesystemTypes` input field added to `FilesetTemplatePatchInput`
- `helmStatus` field added to `KubernetesCluster`
- `helmVersion` field added to `KubernetesCluster`
??? note "7 fields added to `Mutation`"

    - `bulkCreateFusionComputeVmBackup`
    - `createFusionComputeMount`
    - `deleteFusionComputeMount`
    - `downloadFilesFromFusionComputeSnapshot`
    - `migrateFusionComputeMount`
    - `patchFusionComputeVm`
    - `updateFusionComputeMount`

- `isSystem` field added to `MysqldbDatabaseMetadata`
- `dirtyPageFlushTimeoutInMinutes` field added to `MysqldbInstanceAdvancedConfig`
- `azurePostgresFlexibleServerConfig` field added to `ObjectSpecificConfigs`
- `azurePostgresFlexibleServerConfigInput` input field added to `ObjectSpecificConfigsInput`
- `backupCompressionLibraryPath` field added to `PatchDb2DatabaseReply`
- `isBackupCompressionEnabled` field added to `PatchDb2DatabaseReply`
??? note "25 fields added to `Query`"

    - `cloudDirectEventSeriesTaskReport`
    - `cloudDirectJobRecentErrorsReport`
    - `fusionComputeCluster`
    - `fusionComputeClusters`
    - `fusionComputeClustersAndHosts`
    - `fusionComputeDatastore`
    - `fusionComputeDatastores`
    - `fusionComputeEcho`
    - `fusionComputeHost`
    - `fusionComputeHosts`
    - `fusionComputeMissedSnapshots`
    - `fusionComputeMounts`
    - `fusionComputeNetwork`
    - `fusionComputeNetworks`
    - `fusionComputeRecoverableClustersAndHosts`
    - `fusionComputeRecoverableDatastores`
    - `fusionComputeRecoverableNetworks`
    - `fusionComputeSite`
    - `fusionComputeSites`
    - `fusionComputeSnapshotResourceSpec`
    - `fusionComputeVirtualDisks`
    - `fusionComputeVirtualMachine`
    - `fusionComputeVirtualMachines`
    - `fusionComputeVrm`
    - `fusionComputeVrms`

- `perObjectAsyncRequestStatuses` field added to `RestorePostgreSqlDbClusterReply`
- `encryptionType` field added to `RubrikManagedGcpTarget`
- `templateAllowlistFilesystemPaths` field added to `TprFilesetTemplatePatch`
- `templateBlocklistFilesystemTypes` field added to `TprFilesetTemplatePatch`
- Input field `clusterUuid` of type `UUID`! was added to input object type `FusionComputeVmRequestStatusInput`
- Input field `multiPostgresRestoreSettings` of type [PerObjectPostgresRestoreSettingsInput!] with default value [] was added to input object type `PostgresDbClusterAutomatedRestoreConfigInput`
- Input field `editorsForGpo` of type `String` with default value "" was added to input object type `PrincipalSummariesFilterInput`

## May 25, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `REVIEW_SCOPE_OBJ_TYPE` enum value removed from enum `AzureAdObjectSearchType`
- Field `CloudNativeFileVersion`.lastModified changed type from `DateTime`! to `DateTime`
- Field `Cluster`.type changed type from `ClusterTypeEnum`! to `ClusterTypeEnum`
- Field `CoordinatorLabelEntry`.labels changed type from [String!]! to [CoordinatorLabel!]!
- Input field `CoordinatorLabelEntryInput.labels` changed type from [String!] to [CoordinatorLabel!]!
- Field `SnapshotFile`.lastModified changed type from `DateTime`! to `DateTime`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument feature: CloudAccountFeature added to field `Query.allAvailabilityZonesByRegionFromAws`
- Argument snapshotLocationView: SnapshotLocationView added to field `Query.allSnapshotsByIds`
- Argument feature: CloudAccountFeature added to field `Query.allVpcsByRegionFromAws`
- Argument snapshotLocationView: SnapshotLocationView added to field `Query.snapshotOfASnappableConnection`
- Argument snapshotLocationView: SnapshotLocationView added to field `Query.snapshotOfSnappablesConnection`
- Argument after: String added to field `Query.snapshotResults`
- Argument before: String added to field `Query.snapshotResults`
- Argument first: Int added to field `Query.snapshotResults`
- Argument last: Int added to field `Query.snapshotResults`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `ACCESS_REVIEW_SCHEDULE_DEFINITION_RESOURCE_TYPE` enum value added to enum `AzureAdObjectSearchType`
- `ROLE_IS_PIM_ENABLED` enum value added to enum `AzureAdObjectSearchType`
- `GCP_BIGQUERY_DATASET` enum value added to enum `CloudNativeLabelObjectType`
- `GCP_BIGQUERY_DATASET` enum value added to enum `CloudNativeObjectType`
- `POLICY_VIOLATIONS_CSV` enum value added to enum `FileTypeEnumType`
- `HAS_OBJECT_BACKUP_WINDOW_OVERRIDE` enum value added to enum `HierarchyFilterField`
- `PING_FEDERATE_CLUSTER` enum value added to enum `HierarchyObjectTypeEnum`
- `SPLUNK` enum value added to enum `IntegrationType`
- `PING_FEDERATE_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `PING_FEDERATE_CLUSTER` enum value added to enum `ManagedObjectType`
- `RSC_TAG` enum value added to enum `ManagedObjectType`
- `PING_FEDERATE_CLUSTER` enum value added to enum `ObjectTypeEnum`
- `SAAS_AZURE_DEVOPS` enum value added to enum `SaasAppType`
- `SAAS_GITHUB` enum value added to enum `SaasAppType`
- `AZURE_DEVOPS_ORG` enum value added to enum `SaasOrgType`
- `GITHUB_ORG` enum value added to enum `SaasOrgType`
- `PING_FEDERATE_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `RSC_TAG_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `RESTORE_SERVICE_ACCOUNT_TPR_EXEMPTION` enum value added to enum `TprRule`
??? note "63 types added"

    - `AccountRecoveryPlanSummary`
    - `AnomalyConfidenceEnum`
    - `AwsEc2InstanceResourceSpec`
    - `AwsRdsInstanceResourceSpec`
    - `AzureNativeVirtualMachineResourceSpec`
    - `ComplexRecoveryStep`
    - `ComplexRecoverySteps`
    - `CoordinatorLabel`
    - `CrowdstrikeAlertActivitySummary`
    - `CrowdstrikeCaseActivitySummary`
    - `DeleteRecoveryPlanResp`
    - `DeleteRecoveryPlansV2Input`
    - `DeleteRecoveryPlansV2Reply`
    - `IcebergTableSpecificSnapshot`
    - `ListWorkloadResourceSpecsInput`
    - `NutanixVirtualMachineNic`
    - `NutanixVirtualMachineResourceSpec`
    - `NutanixVirtualMachineVolume`
    - `PostgresHaClusterConfigInput`
    - `PostgresHaReplicaConfigInput`
    - `PostgresHaReplicaConfigRole`
    - `ProtectionSummaryV2`
    - `Recovery`
    - `RecoveryConfigV2Output`
    - `RecoveryConnection`
    - `RecoveryEdge`
    - `RecoveryEvent`
    - `RecoveryFailureAction`
    - `RecoveryLocationType`
    - `RecoveryOutcome`
    - `RecoveryPlanBasicInfo`
    - `RecoveryPlanLocation`
    - `RecoveryPlanRecoveryStat`
    - `RecoveryPlanStats`
    - `RecoveryPlanStatus`
    - `RecoveryPlanTargetConsistencyInfo`
    - `RecoveryPlanType`
    - `RecoverySchedule`
    - `RecoverySortParamInput`
    - `RecoverySortType`
    - `RecoveryStatus`
    - `RecoveryStep`
    - `RecoveryStepStatus`
    - `RecoverySteps`
    - `RecoverySubStep`
    - `RecoveryTriggeredFrom`
    - `RecoveryType`
    - `ScheduleInfoV2Output`
    - `SnapshotLocationView`
    - `SnapshotSecurityInfo`
    - `SnapshotSecurityInfoConnection`
    - `SnapshotSecurityInfoEdge`
    - `SplunkIntegrationConfig`
    - `SplunkIntegrationConfigInput`
    - `SplunkIntegrationConfigType`
    - `StepsOneof`
    - `ThreatHuntSnapshotInfo`
    - `VmwareVirtualMachineNic`
    - `VmwareVirtualMachineResourceSpec`
    - `VmwareVirtualMachineVolume`
    - `WorkloadRecoveryPoint`
    - `WorkloadResourceSpec`
    - `WorkloadSpecificResourceSpec`

- `actorIpAddress` field added to `ActivityEntry`
- `lastRefreshedAt` field added to `ArchivalLocationForecast`
??? note "5 fields added to `ArchivalObjectInfo`"

    - `archivalLocationId`
    - `archivalLocationName`
    - `isRcv`
    - `locationType`
    - `storageTier`

- `shouldScanAllFiles` field added to `AwsAccountThreatAnalyticsEnablement`
- `shouldScanAllFiles` field added to `AzureSubscriptionThreatAnalyticsEnablement`
- `isVirtual` field added to `BootstrappableNodeInfo`
- `rcvTier` field added to `CloudNativeSnapshotTypeDetails`
- `storageClassTier` field added to `CloudNativeSnapshotTypeDetails`
- `shouldScanAllFiles` input field added to `EnableThreatMonitoringInput`
- `shouldScanAllFiles` field added to `GcpProjectThreatAnalyticsEnablement`
- `authorizedOperations` field added to `GlueIcebergDatabase`
- `feedType` field added to `IOCDetails`
- `isForceAuthnEnabled` field added to `IdentityProvider`
- `splunk` field added to `IntegrationConfig`
- `splunk` input field added to `IntegrationConfigInput`
- `limit` input field added to `KubernetesVirtualMachineSnapshotsInput`
- `offset` input field added to `KubernetesVirtualMachineSnapshotsInput`
- `isForceAuthnEnabled` input field added to `ModifyIdentityProviderInput`
- `deleteRecoveryPlansV2` field added to `Mutation`
- `dirtyPageFlushTimeoutInMinutes` input field added to `MysqldbAdvancedConfigInfoInput`
- `isNutanixCftEnabled` field added to `NasShare`
- `isNutanixCftEnabled` field added to `NasSystem`
- `haClusterConfig` input field added to `PostgresDBClusterConfigInput`
??? note "7 fields added to `Query`"

    - `allArchivalPerObjectInfo`
    - `allWorkloadResourceSpecs`
    - `crowdstrikeAlertActivitySummary`
    - `crowdstrikeCaseActivitySummary`
    - `protectionSummaryV2`
    - `recoveries`
    - `snapshotsSecurityInfo`

- `redundancy` field added to `RcsArchivalLocationStatsRecord`
- `isSuspended` field added to `ServiceAccountClient`
- `currentIpAddress` input field added to `SetIpWhitelistSettingInput`
- `recoveryPurpose` input field added to `StartEc2InstanceSnapshotExportJobInput`
- `recoveryPurpose` input field added to `StartExportAwsNativeEbsVolumeSnapshotJobInput`
- `recoveryPurpose` input field added to `StartRestoreAwsNativeEc2InstanceSnapshotJobInput`
- `shouldScanAllFiles` field added to `ThreatAnalyticsEnablementItem`
- `shouldScanAllFiles` input field added to `UpdateCloudNativeRootThreatMonitoringEnablementInput`
- Input field `isForceAuthnEnabled` of type `Boolean` with default value false was added to input object type `AddIdentityProviderInput`
- Input field `actorIpAddresses` of type [String!] was added to input object type `ListActivitiesFilter`

## May 18, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `legalHoldMode` field removed from `LegalHoldInfo`
- `LegalHoldMode` type removed
- Field `ApplicationWorkloadSnapshot`.snapshot changed type from `ApplicationSnapshotInfo`! to `ApplicationSnapshotInfo`
- Field `AwsNativeConfig`.authorizedOperations changed type from [PolarisSnappableAuthorizedOperationsEnum!]! to [Operation!]!
- Input field `legalHoldMode` was removed from input object type `HoldConfig`
- Input field `CreateGcpReaderTargetInput.encryptionPassword` changed type from `String`! to `String`
- Input field `CreateGcpTargetInput.encryptionPassword` changed type from `String`! to `String`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument keyGenerationParams: KeyGenerationParamsInput added to field `Mutation.generateCsr`
- Argument after: String added to field `Query.activeCustomAnalyzers`
- Argument before: String added to field `Query.activeCustomAnalyzers`
- Argument first: Int added to field `Query.activeCustomAnalyzers`
- Argument last: Int added to field `Query.activeCustomAnalyzers`
- Argument violationNames: [String!] added to field `Query.policyViolations`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "3 enum values added to enum `ActivityObjectTypeEnum`"

    - `GLUE_ICEBERG_CATALOG`
    - `GLUE_ICEBERG_DATABASE`
    - `GLUE_ICEBERG_TABLE`

??? note "4 enum values added to enum `AuditObjectType`"

    - `FAILOVER_GROUP`
    - `GLUE_ICEBERG_CATALOG`
    - `GLUE_ICEBERG_DATABASE`
    - `GLUE_ICEBERG_TABLE`

- `THREAT_MONITORING` enum value added to enum `AuditType`
- `MANAGE_SPLUNK_INTEGRATION` enum value added to enum `AuthorizedOperation`
- `VIEW_SPLUNK_INTEGRATION` enum value added to enum `AuthorizedOperation`
- `GLUE_ICEBERG` enum value added to enum `AwsNativeProtectionFeature`
??? note "3 enum values added to enum `AzureAdObjectSearchType`"

    - `GROUP_ACTIVE_ASSIGNMENT_GROUP_NAME`
    - `GROUP_ACTIVE_ASSIGNMENT_PRINCIPAL_NAME`
    - `REVIEW_SCOPE_OBJ_TYPE`

??? note "5 enum values added to enum `AzureAdRelationshipEnumType`"

    - `ACCESS_PACKAGE_POLICY_PRINCIPAL`
    - `CONFIG_BINDING`
    - `INTUNE_ROLE_ASSIGNMENT_SCOPE`
    - `INTUNE_ROLE_ASSIGNMENT_SCOPE_TAG`
    - `ROLE_SCOPE_TAG_REFERENCE`

??? note "15 enum values added to enum `AzureAdReverseRelationshipType`"

    - `ACCESS_PACKAGE_ASSIGNMENT_OF`
    - `ACCESS_PACKAGE_POLICY_PRINCIPAL_OF`
    - `ACCESS_PACKAGE_RESOURCE_OF`
    - `BOUND_TO_CONFIG`
    - `CATALOG_ROLE_ASSIGNMENT_OF`
    - `INCOMPATIBLE_ACCESS_PACKAGE_OF`
    - `INCOMPATIBLE_GROUP_OF`
    - `INTUNE_ROLE_ASSIGNMENT_MEMBER_OF`
    - `INTUNE_ROLE_ASSIGNMENT_SCOPE_OF`
    - `INTUNE_ROLE_ASSIGNMENT_SCOPE_TAG_OF`
    - `REGISTERED_CATALOG_RESOURCE_OF`
    - `RESOURCE_ROLE_SCOPE_OF`
    - `REUSABLE_SETTING_REFERENCE_OF`
    - `ROLE_SCOPE_TAG_REFERENCE_OF`
    - `SCOPE_TAG_ASSIGNMENT_OF`

- `GCP_BIGQUERY_RESERVATION` enum value added to enum `CloudAccountFeature`
??? note "3 enum values added to enum `EventObjectType`"

    - `GLUE_ICEBERG_CATALOG`
    - `GLUE_ICEBERG_DATABASE`
    - `GLUE_ICEBERG_TABLE`

??? note "5 enum values added to enum `HierarchyFilterField`"

    - `AWS_NATIVE_EBS_OUTPOST_ARN`
    - `AWS_NATIVE_EC2_OUTPOST_ARN`
    - `IS_RSC_CLUSTER`
    - `OPENSTACK_IMAGE_PROJECT_ID`
    - `OPENSTACK_IMAGE_REGION_ID`

??? note "3 enum values added to enum `HierarchyObjectTypeEnum`"

    - `GLUE_ICEBERG_CATALOG`
    - `GLUE_ICEBERG_DATABASE`
    - `GLUE_ICEBERG_TABLE`

??? note "5 enum values added to enum `HierarchySortByField`"

    - `GLUE_ICEBERG_DATABASE_AWS_ACCOUNT_NAME`
    - `GLUE_ICEBERG_DATABASE_CATALOG_NAME`
    - `GLUE_ICEBERG_TABLE_AWS_ACCOUNT_NAME`
    - `GLUE_ICEBERG_TABLE_CATALOG_NAME`
    - `GLUE_ICEBERG_TABLE_DATABASE_NAME`

- `GLUE_ICEBERG` enum value added to enum `InventoryCard`
??? note "3 enum values added to enum `ManagedObjectType`"

    - `GLUE_ICEBERG_CATALOG`
    - `GLUE_ICEBERG_DATABASE`
    - `GLUE_ICEBERG_TABLE`

- `NOT_SUPPORTED` enum value added to enum `MigrationUnavailabilityReason`
- `GLUE_ICEBERG_TABLE` enum value added to enum `ObjectTypeEnum`
- `MANAGE_SPLUNK_INTEGRATION` enum value added to enum `Operation`
- `VIEW_SPLUNK_INTEGRATION` enum value added to enum `Operation`
- `GOV_US_EAST_1` enum value added to enum `RcsRegionEnumType`
- `GOV_US_WEST_1` enum value added to enum `RcsRegionEnumType`
- `SHAREPOINT` enum value added to enum `SaasAppType`
- `TEAMS` enum value added to enum `SaasAppType`
- `GLUE_ICEBERG_TABLE_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `THREAT_MONITORING` enum value added to enum `UserAuditTypeEnum`
- `GLUE_ICEBERG_TABLE` enum value added to enum `WorkloadLevelHierarchy`
- `organizationUrl` input field added to `AddGitHubCloudAccountInput`
- `crossAccountRoleModel` field added to `AwsAccountValidationResponse`
- `crossAccountRoleModel` field added to `AwsCloudAccount`
- `region` field added to `AwsExocomputeConfigsDeletionStatusType`
??? note "20 types added"

    - `AwsRegionOneof`
    - `AzureAdPimActivePrincipalObject`
    - `AzureAdPimEligibilityPrincipalObject`
    - `DeletionRegionOneof`
    - `FilesetExportFilesJobConfigRecoveryPurpose`
    - `FilesetRestoreFilesJobConfigRecoveryPurpose`
    - `GlueIcebergCatalog`
    - `GlueIcebergDatabase`
    - `GlueIcebergTable`
    - `KeyGenerationParamsInput`
    - `KeyType`
    - `KosmosClusterMode`
    - `KosmosTopologyReplicaInfo`
    - `KosmosTopologyReplicaRole`
    - `KosmosTopologyReplicaStatus`
    - `MysqldbInstanceAdvancedConfig`
    - `PostgresHaClusterInfo`
    - `RegionOneof`
    - `TaxiiConfigType`
    - `ThreatIntelProviderConfigType`

- `latestGroupActiveAssignmentCount` field added to `AzureAdDirectory`
- `groupName` field added to `AzureAdGroupActiveAssignment`
- `principalObject` field added to `AzureAdGroupActiveAssignment`
- `groupName` field added to `AzureAdGroupEligibleAssignment`
- `principalObject` field added to `AzureAdGroupEligibleAssignment`
??? note "5 fields added to `AzureAdRoleEligibleAssignment`"

    - `principalObject`
    - `roleName`
    - `scopeObjId`
    - `scopeObjName`
    - `scopeObjType`

- `rsaKey` input field added to `CreateGcpReaderTargetInput`
- `rsaKey` input field added to `CreateGcpTargetInput`
- `keyStrength` field added to `Csr`
- `keyType` field added to `Csr`
- `providerConfig` field added to `FeedInfo`
- `recoveryPurpose` input field added to `FilesetExportFilesJobConfigInput`
- `recoveryPurpose` input field added to `FilesetRestoreFilesJobConfigInput`
- `orgUrl` field added to `GithubOrganization`
- `keyStrength` field added to `GlobalCertificate`
- `keyType` field added to `GlobalCertificate`
- `principalOrigin` field added to `IdentityMetadata`
- `holdReplica` field added to `LegalHoldInfo`
- `advancedConfig` field added to `MysqldbInstance`
- `isNutanixCftEnabled` input field added to `NasSharePropertiesInput`
- `isNutanixCftEnabled` input field added to `NasSystemRegisterInput`
- `isNutanixCftEnabled` input field added to `NasSystemUpdateInput`
- `clusterMode` field added to `PostgreSQLDbCluster`
- `postgresHaClusterInfo` field added to `PostgreSQLDbCluster`
- `dbUsername` input field added to `PostgresRestoreSettingsInput`
- `clusterSecondaryRangeName` field added to `RegionalExocomputeConfig`
- `clusterSecondaryRangeName` input field added to `RegionalExocomputeConfigInput`
- `rbaRole` field added to `SapHanaDatabase`
- `rbaRole` field added to `SapHanaSystem`
- `retrievalTier` input field added to `StartEc2InstanceSnapshotExportJobInput`
- `retrievalTier` input field added to `StartExportAwsNativeEbsVolumeSnapshotJobInput`
- `retrievalTier` input field added to `StartExportRdsInstanceJobInput`
- `organizationUrl` input field added to `StartGitHubAppSetupInput`
- `retrievalTier` input field added to `StartRestoreAwsNativeEc2InstanceSnapshotJobInput`
- `isSnapshotOffloadingEnabled` field added to `StorageArrayDetail`
- `isVolumeProtectionEnabled` field added to `StorageArrayDetail`
- `isNutanixCftEnabled` input field added to `UpdateNasShareInput`
- Input field `holdReplica` of type `Boolean` with default value false was added to input object type `HoldConfig`
- Enum value FailoverGroup was added to enum `UserAuditObjectTypeEnum`
- Input field `keyTypes` of type [KeyType!] was added to input object type `GlobalCertificatesQueryInput`

## May 11, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `GcpCloudSqlInstanceProjectFilter` type removed
- `locationIds` field removed from `TprSnapshotInfo`
- Field `AzureAdEmAssignmentPolicy`.expiration changed type from `String`! to `AzureAdEmExpiration`
- Input field `GcpCloudSqlInstanceFilters.projectFilter` changed type from `GcpCloudSqlInstanceProjectFilter` to `GcpNativeProjectFilter`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `gcpNativeProjectDetails` (deprecated) was removed from object type `GcpAlloyDbCluster`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Default value AZURE_SQL_DATABASE_DB was added to argument cloudNativeObjectType on field `Query.cloudNativeSqlServerSetupScript`
- Argument policyFrameworks: [String!] added to field `Query.policyViolations`
- Argument ticketNumbers: [String!] added to field `Query.policyViolations`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "4 enum values added to enum `ActivityObjectTypeEnum`"

    - `AZURE_POSTGRES_FLEXIBLE_SERVER`
    - `PRINCIPAL_DNS_NODE`
    - `PRINCIPAL_MSKDS_PROV_ROOT_KEY`
    - `PRINCIPAL_NTFRS_SUBSCRIBER`

- `AFFECTED_FILES_DELTA_TYPE_QUARANTINED` enum value added to enum `AffectedFilesDeltaType`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `AuditObjectType`
??? note "5 enum values added to enum `AuthorizedOperation`"

    - `CREATE_FAILOVER_GROUP`
    - `MANAGE_FAILOVER_GROUP`
    - `MANAGE_RSCP_CLUSTER_SETTINGS`
    - `VIEW_FAILOVER_GROUP`
    - `VIEW_RSCP_CLUSTER`

??? note "4 enum values added to enum `AzureAdObjectSearchType`"

    - `GROUP_ELIGIBLE_ASSIGNMENT_GROUP_NAME`
    - `GROUP_ELIGIBLE_ASSIGNMENT_PRINCIPAL_NAME`
    - `ROLE_ELIGIBLE_ASSIGNMENT_PRINCIPAL_NAME`
    - `ROLE_ELIGIBLE_ASSIGNMENT_ROLE_NAME`

- `GROUP_ACTIVE_ASSIGNMENT` enum value added to enum `AzureAdObjectType`
??? note "4 enum values added to enum `AzureAdRelationshipEnumType`"

    - `GROUP_ACTIVE_ASSIGNMENT`
    - `INTUNE_ROLE_ASSIGNMENT`
    - `PIM_POLICY_APPROVER`
    - `PRINCIPAL_GROUP_ACTIVE_ASSIGNMENT`

- `PIM_POLICY_APPROVER_OF` enum value added to enum `AzureAdReverseRelationshipType`
- `GLUE_ICEBERG_PROTECTION` enum value added to enum `CloudAccountFeature`
- `EM_RESOURCE_TYPE_DIRECTORY_ROLE` enum value added to enum `EmResourceType`
- `EM_RESOURCE_TYPE_OAUTH_APPLICATION` enum value added to enum `EmResourceType`
??? note "4 enum values added to enum `EventObjectType`"

    - `AZURE_POSTGRES_FLEXIBLE_SERVER`
    - `PRINCIPAL_DNS_NODE`
    - `PRINCIPAL_MSKDS_PROV_ROOT_KEY`
    - `PRINCIPAL_NTFRS_SUBSCRIBER`

??? note "3 enum values added to enum `HierarchyFilterField`"

    - `AZURE_POSTGRES_FLEXIBLE_SERVER_RG_NAME`
    - `AZURE_POSTGRES_FLEXIBLE_SERVER_SUBSCRIPTION_ID`
    - `VSPHERE_VCENTER_CONNECTION_STATUS`

- `AZURE_POSTGRES_FLEXIBLE_SERVER_REGION` enum value added to enum `HierarchySortByField`
- `AZURE_POSTGRES_FLEXIBLE_SERVER_RESOURCE_GROUP` enum value added to enum `HierarchySortByField`
- `CREDENTIAL_EXPIRING_SOON` enum value added to enum `MicrosoftDefenderStatusCode`
- `AD_MSKDS_PROV_ROOT_KEY` enum value added to enum `NativeType`
- `AD_NTFRS_SUBSCRIBER` enum value added to enum `NativeType`
??? note "5 enum values added to enum `Operation`"

    - `CREATE_FAILOVER_GROUP`
    - `MANAGE_FAILOVER_GROUP`
    - `MANAGE_RSCP_CLUSTER_SETTINGS`
    - `VIEW_FAILOVER_GROUP`
    - `VIEW_RSCP_CLUSTER`

??? note "5 enum values added to enum `PolicyViolationSortField`"

    - `SORT_CATEGORY`
    - `SORT_IDENTITY_NAME`
    - `SORT_SOURCE`
    - `SORT_STATUS`
    - `SORT_TITLE`

??? note "3 enum values added to enum `PrincipalRiskySummaryPrincipalType`"

    - `DNS_NODE`
    - `MSKDS_PROV_ROOT_KEY`
    - `NTFRS_SUBSCRIBER`

- `EXCHANGE` enum value added to enum `SaasAppType`
- `O365_COMMON` enum value added to enum `SaasAppType`
- `SIGNIN_LOG_FILTER_EVENT_ID` enum value added to enum `SigninLogFilterType`
- `AZURE_POSTGRES_FLEXIBLE_SERVER_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `UserAuditObjectTypeEnum`
??? note "3 enum values added to enum `ViolationPrincipalType`"

    - `DNS_NODE`
    - `MSKDS_PROV_ROOT_KEY`
    - `NTFRS_SUBSCRIBER`

- `unregisteredDomainControllers` field added to `ActiveDirectoryDomain`
??? note "33 types added"

    - `ArchivalLocationImmutabilityMode`
    - `AwsNativeConfig`
    - `AwsNativeOutpostArnFilter`
    - `AzureAdEmExpiration`
    - `AzureAdGroupActiveAssignment`
    - `AzureAdPimAssignmentType`
    - `AzureClusterStorageAccountRedundancyInput`
    - `AzureClusterStorageAccountRedundancyReply`
    - `AzureClusterStorageRedundancy`
    - `AzurePostgresFlexibleServer`
    - `AzurePostgresFlexibleServerConnection`
    - `AzurePostgresFlexibleServerEdge`
    - `AzurePostgresFlexibleServerFilters`
    - `AzurePostgresFlexibleServerResourceGroupFilter`
    - `AzurePostgresFlexibleServerSortFields`
    - `AzurePostgresFlexibleServerSubscriptionFilter`
    - `AzureStorageAccountConversionStatus`
    - `CrossAccountRoleModel`
    - `EmExpirationType`
    - `GovernanceRecoveryOptionType`
    - `LatestEntraObjectCount`
    - `MysqldbAdvancedConfigInfoInput`
    - `NamespaceMappingEntry`
    - `NamespaceMappingInput`
    - `NodeToRemoveByCount`
    - `NodeToRemoveByCountConnection`
    - `NodeToRemoveByCountEdge`
    - `SigninLogFailureCategory`
    - `SsmDocumentForEc2Reply`
    - `TprPerLocationSnapshotInfo`
    - `UnregisteredDomainControllerInfo`
    - `UpdateAzureClusterStorageAccountRedundancyInput`
    - `UpdateAzureClusterStorageAccountRedundancyReply`

- `immutabilityMode` field added to `AwsImmutabilitySettingsType`
- `outpostArnFilter` input field added to `AwsNativeEbsVolumeFilters`
- `outpostArnFilter` input field added to `AwsNativeEc2InstanceFilters`
??? note "3 fields added to `AzureAdDirectory`"

    - `latestEntraObjectCounts`
    - `latestGroupEligibleAssignmentCount`
    - `latestRoleEligibleAssignmentCount`

- `originId` field added to `AzureAdEmCatalogResource`
- `targetId` field added to `AzureAdEmIncompatibilities`
- `originId` field added to `AzureAdEmResourceRoleScope`
- `azureAdGroupActiveAssignment` field added to `AzureAdObjects`
??? note "3 fields added to `AzureAdPimPolicy`"

    - `activationMaxDurationSeconds`
    - `activeAssignmentExpirationSeconds`
    - `eligibleAssignmentExpirationSeconds`

??? note "4 fields added to `AzureAdRoleAssignment`"

    - `assignmentType`
    - `endDateTime`
    - `memberType`
    - `startDateTime`

- `immutabilityMode` field added to `AzureImmutabilitySettingsType`
- `fullSnapshotNamePattern` field added to `CloudDirectNasShare`
- `incrementalSnapshotNamePattern` field added to `CloudDirectNasShare`
- `accountName` field added to `DataLocationSupportedCluster`
- `managedObjectType` field added to `FailoverGroupWorkload`
- `crossAccountRoleModel` field added to `FinalizeAwsCloudAccountProtectionReply`
- `immutabilityMode` field added to `GcpImmutabilitySettings`
- `bigQueryDatasetCount` field added to `GcpNativeProject`
- `nfsPseudoFsPrefix` input field added to `GenericNasSystemParametersInput`
- `threatMonitoringSortByOffset` field added to `GetLambdaConfigReply`
- `namespaceMappings` input field added to `K8sExportParametersInput`
- `immutabilityMode` field added to `LocationImmutabilityType`
- `credentialExpiresAt` field added to `MicrosoftDefenderStatus`
- `credentialExpiresAt` input field added to `MicrosoftDefenderStatusInput`
- `updateAzureClusterStorageAccountRedundancy` field added to `Mutation`
- `advancedConfigInfo` input field added to `MysqldbInstanceConfigInput`
- `nfsPseudoFsPrefix` field added to `NasSystem`
- `governanceRecoveryOption` input field added to `ObjectRecoveryOptionsType`
- `shouldEnableMultiNodeBackup` field added to `OracleRacSummary`
- `primaryNode` input field added to `OracleUpdateInput`
- `shouldEnableMultiNodeBackup` input field added to `OracleUpdateInput`
- `shouldRestoreAsReadOnly` input field added to `PostgresRestoreSettingsInput`
??? note "6 fields added to `Query`"

    - `azureClusterStorageAccountRedundancy`
    - `azurePostgresFlexibleServer`
    - `azurePostgresFlexibleServers`
    - `nodesToRemoveByCount`
    - `postgresDbClusterAsyncRequestStatus`
    - `ssmDocumentForEc2`

- `recoveryPurpose` input field added to `RestoreFilesJobConfigInput`
- `preferredDataSnapshotId` input field added to `RestoreInputInput`
- `failureCategory` field added to `SigninLogSummary`
- `tenantId` field added to `SigninLogSummary`
- `perLocationSnapshotInfos` field added to `TprSnapshotInfo`
- `snapshotDate` field added to `TprSnapshotInfo`
- `recoveryPurpose` input field added to `VsphereVmRecoverFilesNewInput`
- Input field `backupNodes` of type [String!] with default value [] was added to input object type `OracleUpdateInput`
- Input field `secondaryNodes` of type [String!] with default value [] was added to input object type `OracleUpdateInput`
- Input field `excludePaths` of type [String!] with default value [] was added to input object type `RestoreFilesJobConfigInput`
- Field `AzureAdPimPolicy`.activationMaxDurationMinutes is deprecated
- Field `AzureAdPimPolicy`.activeAssignmentExpirationDays is deprecated
- Field `AzureAdPimPolicy`.eligibleAssignmentExpirationDays is deprecated
- Field `AzureDevOpsOrganization`.backupLocationId is deprecated
- Field `AzureDevOpsOrganization`.backupLocationName is deprecated
- Field `AzureDevOpsOrganization`.backupRegion is deprecated
- Field `AzureDevOpsOrganization`.exocomputeHostName is deprecated
- Field `AzureDevOpsOrganization`.exocomputeId is deprecated
- Input field `sourceClusterUuids` of type [UUID!] was added to input object type `HaPolicyFilter`
- Input field `targetClusterUuids` of type [UUID!] was added to input object type `HaPolicyFilter`
- Input field `identityOrigins` of type [PrincipalOrigin!] was added to input object type `ResourceMetadataFiltersInput`
- Input field `objectsToDelete` of type [ObjectInfoType!] was added to input object type `RestoreAzureAdObjectsWithPasswordsInput`
- Input field `eventIds` of type [String!] was added to input object type `SigninLogsFilters`
- Input field `failureCategories` of type [SigninLogFailureCategory!] was added to input object type `SigninLogsFilters`
- Field `subStatus` was added to object type clusterState

## May 04, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `jsValidationFunction` field removed from `Analyzer`
??? note "8 enum values removed from enum `IntuneAppProtectionManagementType`"

    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_CONFIG_MANAGER_CLIENT`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_CONFIG_MANAGER_CLIENT_MDM`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_CONFIG_MANAGER_CLIENT_MDM_EAS`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_EAS`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_EAS_INTUNE_CLIENT`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_EAS_MDM`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_GOOGLE_CLOUD_DEVICE_POLICY_CONTROLLER`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_INTUNE_CLIENT`

??? note "28 enum values removed from enum `IntuneDeviceManagementPolicyType`"

    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ACCOUNT_PROTECTION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ANTIVIRUS`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_APP_CONTROL`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ATTACK_SURFACE_REDUCTION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ATTACK_SURFACE_REDUCTION_RULES`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_CONFIGURATION_POLICIES_CONFIG_MANAGER`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_CONFIGURATION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_CONTROL`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_FIRMWARE_CONFIGURATION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_MANAGEMENT_INTENT`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DISK_ENCRYPTION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DRIVER_UPDATE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_EDITION_UPGRADE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_DETECTION_RESPONSE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_PRIVILEGE_MANAGEMENT`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_FEATURE_UPDATE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_FIREWALL`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_FIREWALL_RULES`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_GROUP_POLICY_CONFIGURATION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_HARDWARE_CONFIGURATION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_HEALTH_MONITORING`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_MOBILE_APP_CONFIGURATION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_QUALITY_UPDATE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_SECURITY_BASELINE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_SHARED_DEVICE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_TEMPLATES`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_UPDATE_RING`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_WINDOWS_HELLO_FOR_BUSINESS`

??? note "19 enum values removed from enum `IntuneDeviceManagementSecretSettingType`"

    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_API_KEY`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_BITLOCKER_RECOVERY_KEY`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_CERTIFICATE`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_CREDENTIAL`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_CUSTOM_ENCRYPTION_KEY`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_EAP_XML`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_LAPS_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_OMA_URI_VALUE`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_PFX_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_PKCS_CERTIFICATE`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_PRE_SHARED_KEY`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_PROXY_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_SCEP_CHALLENGE`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_SHARED_SECRET`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_SMIME_CERTIFICATE`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_TOKEN`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_VPN_SECRET`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_WIFI_KEY`

- Input field `jsValidationFunction` was removed from input object type `CreateCustomAnalyzerInput`
- Field `Hits`.permittedHits changed type from `Int`! to `Long`!
- Field `Hits`.permittedHitsDelta changed type from `Int`! to `Long`!
- Field `Hits`.totalHits changed type from `Int`! to `Long`!
- Field `Hits`.totalHitsDelta changed type from `Int`! to `Long`!
- Field `Hits`.violations changed type from `Int`! to `Long`!
- Field `Hits`.violationsDelta changed type from `Int`! to `Long`!
- Field `TimelineCountEntry`.count changed type from `Int`! to `Long`!

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `FAILED_DELETION` enum value added to enum `AccountState`
- `PENDING_DEPROVISIONING` enum value added to enum `AccountState`
??? note "4 enum values added to enum `ActiveDirectoryObjectType`"

    - `ACTIVE_DIRECTORY_OBJECT_TYPE_AUTHN_POLICIES`
    - `ACTIVE_DIRECTORY_OBJECT_TYPE_AUTHN_POLICY`
    - `ACTIVE_DIRECTORY_OBJECT_TYPE_AUTHN_POLICY_SILO`
    - `ACTIVE_DIRECTORY_OBJECT_TYPE_AUTHN_POLICY_SILOS`

- `GOOGLE_WORKSPACE_GROUP` enum value added to enum `ActivityObjectTypeEnum`
- `GOOGLE_WORKSPACE_GROUP` enum value added to enum `AuditObjectType`
- `FEATURE_FLAG_TOGGLE` enum value added to enum `AuditType`
- `MANAGE_HIGH_IMPACT_CHANGE_FEATURES` enum value added to enum `AuthorizedOperation`
??? note "13 enum values added to enum `AzureAdObjectSearchType`"

    - `APP_PROTECTION_POLICY_NAME`
    - `AUTOPILOT_DEPLOYMENT_PROFILE_NAME`
    - `DEVICE_MANAGEMENT_POLICY_NAME`
    - `DEVICE_MANAGEMENT_POLICY_TYPE`
    - `GROUP_IS_PIM_ENABLED`
    - `INTUNE_POLICY_ASSIGNMENT_SEARCH_CATEGORY`
    - `INTUNE_POLICY_ASSIGNMENT_SEARCH_GROUP_NAME`
    - `INTUNE_POLICY_ASSIGNMENT_SEARCH_TYPE`
    - `INTUNE_ROLE_ASSIGNMENT_SEARCH_NAME`
    - `INTUNE_ROLE_DEFINITION_SEARCH_NAME`
    - `INTUNE_SCOPE_TAG_ASSIGNMENT_SEARCH_GROUP_NAME`
    - `INTUNE_SCOPE_TAG_SEARCH_NAME`
    - `REUSABLE_POLICY_SETTING_NAME`

??? note "3 enum values added to enum `AzureInstanceType`"

    - `STANDARD_D16AS_V6`
    - `STANDARD_D8AS_V6`
    - `STANDARD_E16AS_V6`

- `SIGNIN_LOGS` enum value added to enum `DataViewTypeEnum`
- `GOOGLE_WORKSPACE_GROUP` enum value added to enum `EventObjectType`
- `TAXII_2_1` enum value added to enum `FeedType`
- `SECURITY_IDENTITY_INSIGHT` enum value added to enum `FilterType`
- `IS_PURE_STORAGE_VOLUME` enum value added to enum `HierarchyFilterField`
- `OPENSTACK_PROJECT_NATIVE_ID` enum value added to enum `HierarchyFilterField`
- `GOOGLE_WORKSPACE_GROUP` enum value added to enum `HierarchyObjectTypeEnum`
??? note "8 enum values added to enum `IntuneAppProtectionManagementType`"

    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_ALL_APP_TYPES`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_ANDROID_ENTERPRISE`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_ANDROID_ENTERPRISE_DEDICATED_DEVICES_WITH_AZURE_AD_SHARED_MODE`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_ANDROID_OPEN_SOURCE_PROJECT_USERLESS`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_ANDROID_OPEN_SOURCE_PROJECT_USER_ASSOCIATED`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_NOT_AVAILABLE`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_UNMANAGED`
    - `INTUNE_APP_PROTECTION_MANAGEMENT_TYPE_WITH_ENROLLMENT`

- `INTUNE_AUTOPILOT_DEPLOYMENT_PROFILE_JOIN_TYPE_ENTRA_ID_HYBRID_AUTOPILOT` enum value added to enum `IntuneAutopilotDeploymentProfileJoinType`
??? note "36 enum values added to enum `IntuneDeviceManagementPolicyType`"

    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ANDROID_FOR_WORK_MIGRATION_POLICY`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_BIOS_CONFIGURATIONS`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_BIOS_CONFIGURATIONS_REACT`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_CUSTOM_ADMINISTRATIVE_TEMPLATES`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DERIVED_CREDENTIAL`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_FEATURES`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_FIRMWARE_CONFIGURATION_INTERFACE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_FIRMWARE_CONFIGURATION_INTERFACE_REACT`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DEVICE_RESTRICTIONS_WINDOWS_10_TEAM`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_DOMAIN_JOIN`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_EDITION_UPGRADE_AND_MODE_SWITCH`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_EMAIL_SAMSUNG_KNOX_ONLY`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_SECURITY_ACB`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_SECURITY_ACCOUNT_PROTECTION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_SECURITY_ANTIVIRUS`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_SECURITY_ASR`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_SECURITY_DISK_ENCRYPTION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_SECURITY_EDR`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_SECURITY_EPM`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_ENDPOINT_SECURITY_FIREWALL`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_EXTENSION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_MICROSOFT_DEFENDER_FOR_ENDPOINT`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_MX_PROFILE_ZEBRA_ONLY`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_NETWORK_BOUNDARY`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_OEM_CONFIG`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_OVERRIDE_GROUP_POLICY`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_PKCS_IMPORTED_CERTIFICATE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_PREFERENCE_FILE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_PROPERTIES_CATALOG`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_SECURE_ASSESSMENT_EDUCATION`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_SHARED_MULTI_USER_DEVICE`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_SOFTWARE_UPDATES`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_WIFI_IMPORT`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_WINDOWS_HEALTH_MONITORING`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_WINDOWS_KIOSK`
    - `INTUNE_DEVICE_MANAGEMENT_POLICY_TYPE_WINDOWS_ZTDNS`

??? note "19 enum values added to enum `IntuneDeviceManagementSecretSettingType`"

    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_AIRPLAY_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_ATP_OFFBOARDING`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_ATP_ONBOARDING`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_ATP_ONBOARDING_FROM_CONNECTOR`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_AUTOLOGIN_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_CALDAV_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_CARDDAV_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_CELLULAR_APN_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_CELLULAR_ATTACH_APN_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_DIRECTORY_SERVICE_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_FILEVAULT_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_HTTP_PROXY_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_LDAP_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_NETWORK_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_PROFILE_IDENTIFICATION_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_PROFILE_REMOVAL_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_SUBSCRIBED_CALENDAR_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_WEB_CONTENT_FILTER_PASSWORD`
    - `INTUNE_DEVICE_MANAGEMENT_SECRET_SETTING_TYPE_XSAN_SHARED_SECRET`

- `PURE_STORAGE` enum value added to enum `InventoryCard`
- `GOOGLE_WORKSPACE_GROUP` enum value added to enum `ManagedObjectType`
- `MANAGE_HIGH_IMPACT_CHANGE_FEATURES` enum value added to enum `Operation`
- `SIGNIN_LOGS_REPORT` enum value added to enum `PolarisReportViewType`
- `OKTA_CYBER_POSTURE` enum value added to enum `ProductName`
- `SIGNIN_LOGS_TABLE` enum value added to enum `TableViewType`
??? note "85 types added"

    - `AddAzureDevOpsCloudAccountInput`
    - `AddGitHubCloudAccountInput`
    - `AzureCommonRegion`
    - `AzureDevOpsConnectionStatusSummaryReply`
    - `AzureDevOpsOrganization`
    - `AzureDevOpsOrganizationConnection`
    - `AzureDevOpsOrganizationEdge`
    - `AzureDevOpsProject`
    - `AzureDevOpsProjectConnection`
    - `AzureDevOpsProjectEdge`
    - `AzureDevOpsRepository`
    - `AzureDevOpsRepositoryConnection`
    - `AzureDevOpsRepositoryEdge`
    - `AzureDevOpsRepositoryRecoveryConfig`
    - `AzureDevopsAuthMethod`
    - `BackupDevOpsRepositoryInput`
    - `BackupDevOpsRepositoryReply`
    - `CloudRegion`
    - `CloudRegionOneof`
    - `CloudServiceProvider`
    - `ClusterProductType`
    - `CompleteAzureDevOpsOauthInput`
    - `CompleteGitHubAppInstallationInput`
    - `CompleteGitHubAppRegistrationInput`
    - `CompleteGitHubAppRegistrationReply`
    - `ConnectionStatusCount`
    - `CoordinatorLabelEntry`
    - `CoordinatorLabelEntryInput`
    - `CoordinatorLabelsReply`
    - `DeleteAzureDevOpsCloudAccountInput`
    - `DeleteGitHubCloudAccountInput`
    - `DevOpsBackupJobInformation`
    - `DevOpsBackupLocation`
    - `DevOpsCloudAccountListCurrentPermissionsReply`
    - `DevOpsCloudAccountListCurrentPermissionsReq`
    - `DevOpsCloudAccountListLatestPermissionsReply`
    - `DevOpsCloudAccountListLatestPermissionsReq`
    - `DevOpsCloudNativeExocompute`
    - `DevOpsGroupPermissions`
    - `DevOpsOrgRefreshStatus`
    - `DevOpsProtectedObjectCountSummary`
    - `DevOpsRubrikHostedExocompute`
    - `DevOpsStorageType`
    - `DevOpsTypeRepositoryRecoveryConfig`
    - `DevopsConnectionStatus`
    - `DevopsHostType`
    - `DevopsOrgType`
    - `DownloadMongoCollectionSetSnapshotsForPointInTimeRecoveryInput`
    - `DownloadMongoOpsManagerSourceSnapshotsForPointInTimeRecoveryInput`
    - `ExpireMongoCollectionSetDownloadedSnapshotsInput`
    - `ExpireMongoOpsManagerSourceDownloadedSnapshotsInput`
    - `GetCoordinatorLabelsReq`
    - `GitHubAppInstallationInfo`
    - `GitHubAppRegistrationInfo`
    - `GitHubAppSetupInfo`
    - `GitHubAppStatus`
    - `GitHubAppStatusInfo`
    - `GitHubConnectionStatusSummaryReply`
    - `GithubOrganization`
    - `GithubOrganizationConnection`
    - `GithubOrganizationEdge`
    - `GithubRepository`
    - `GithubRepositoryConnection`
    - `GithubRepositoryEdge`
    - `IdentityActivitySubscription`
    - `MongoSnapshotDownloadRequestInput`
    - `QueryType`
    - `RecoverDevOpsRepositoryInput`
    - `RecoverDevOpsRepositoryReply`
    - `RecoveryAuthConfig`
    - `RecoveryPurpose`
    - `RefreshDevOpsOrganizationsInput`
    - `RefreshDevOpsOrganizationsReply`
    - `SecurityTokenAuth`
    - `SetCoordinatorLabelsInput`
    - `SetCoordinatorLabelsReply`
    - `StartGitHubAppSetupInput`
    - `StartGitHubAppSetupReply`
    - `UninstallGitHubAppInput`
    - `UpdateAzureDevOpsCloudAccountInput`
    - `UpdateGitHubCloudAccountInput`
    - `UpgradeAzureDevOpsCloudAccountInput`
    - `UpgradeAzureDevOpsCloudAccountReply`
    - `ValidateBackupLocationUsableForAzureDevOpsReq`
    - `WebhookIdentityActivitySubscriptionInput`

??? note "3 fields added to `AzureAdDirectory`"

    - `latestAccessReviewScheduleDefinitionCount`
    - `latestEmAccessPackageCount`
    - `latestEmCatalogCount`

- `azurePostgresFlexibleServerCount` field added to `AzureNativeRegionManagedObject`
- `azurePostgresFlexibleServerCount` field added to `AzureNativeResourceGroup`
- `azurePostgresFlexibleServerCount` field added to `AzureNativeSubscription`
- `isAssignedByParentAccount` field added to `Cluster`
- `clusterProductType` field added to `ClusterEncryptionInfo`
- `recoveryPurpose` input field added to `FilesetExportSnapshotFilesInput`
- `recoveryPurpose` input field added to `FilesetRecoverFilesFromArchivalLocationInput`
- `recoveryPurpose` input field added to `FilesetRecoverFilesInput`
- `keepMacAddress` input field added to `HypervInstantRecoveryJobConfigInput`
- `removeNetworkDevices` input field added to `HypervInstantRecoveryJobConfigInput`
- `keepMacAddress` input field added to `HypervMountSnapshotJobConfigInput`
??? note "20 fields added to `Mutation`"

    - `addAzureDevOpsCloudAccount`
    - `addGitHubCloudAccount`
    - `backupDevOpsRepository`
    - `completeAzureDevOpsOauth`
    - `completeGitHubAppInstallation`
    - `completeGitHubAppRegistration`
    - `deleteAzureDevOpsCloudAccount`
    - `deleteGitHubCloudAccount`
    - `downloadMongoCollectionSetSnapshotsForPointInTimeRecovery`
    - `downloadMongoOpsManagerSourceSnapshotsForPointInTimeRecovery`
    - `expireMongoCollectionSetDownloadedSnapshots`
    - `expireMongoOpsManagerSourceDownloadedSnapshots`
    - `recoverDevOpsRepository`
    - `refreshDevOpsOrganizations`
    - `setCoordinatorLabels`
    - `startGitHubAppSetup`
    - `uninstallGitHubApp`
    - `updateAzureDevOpsCloudAccount`
    - `updateGitHubCloudAccount`
    - `upgradeAzureDevOpsCloudAccount`

- `volumeTypeId` field added to `OpenstackVmSubObject`
- `volumeTypeName` field added to `OpenstackVmSubObject`
??? note "18 fields added to `Query`"

    - `azureDevOpsConnectionStatusSummary`
    - `azureDevOpsOrganization`
    - `azureDevOpsOrganizations`
    - `azureDevOpsProject`
    - `azureDevOpsProjects`
    - `azureDevOpsRepositories`
    - `azureDevOpsRepository`
    - `coordinatorLabels`
    - `devOpsBackupJobInformation`
    - `devOpsCloudAccountListCurrentPermissions`
    - `devOpsCloudAccountListLatestPermissions`
    - `devOpsProtectedObjectCountSummary`
    - `gitHubConnectionStatusSummary`
    - `gitHubOrganization`
    - `gitHubOrganizations`
    - `gitHubRepositories`
    - `gitHubRepository`
    - `validateBackupLocationUsableForAzureDevOps`

- `identityActivitySubscription` field added to `SubscriptionTypeV2`
- `isLightDiskLed` input field added to `UpdateBadDiskLedStatusInput`
- `clusterUuid` field added to `UpgradeDurationReply`
- `identityActivitySubscription` input field added to `WebhookSubscriptionTypeV2Input`
- Input field `serviceTypeFilter` of type [AwsCloudAccountServiceType!] with default value [] was added to input object type `AwsCloudAccountsWithFeaturesInput`
- Input field `virtualSwitchMappings` of type [HypervVirtualSwitchMappingInput!] with default value [] was added to input object type `HypervInstantRecoveryJobConfigInput`
- Input field `virtualSwitchMappings` of type [HypervVirtualSwitchMappingInput!] with default value [] was added to input object type `HypervMountSnapshotJobConfigInput`
- Input field `namespacesToRestore` of type [String!] with default value [] was added to input object type `K8sRestoreParametersInput`
- Field `FailoverGroupWorkload`.workloadType is deprecated

## April 27, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Input field `purpose` was removed from input object type `UpdateGlobalSlaInput`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `hasPolicy` (deprecated) was removed from object type `AzureAdRole`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument statusReasons: [PolicyViolationStatusReason!] added to field `Query.policyViolations`
- Member TicketDetails was added to `Union` type RemediationDetailsUnion

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `MICROSOFT_DEFENDER_INTEGRATION` enum value added to enum `ActivityObjectTypeEnum`
- `BACKUP` enum value added to enum `ArchivalEntityUseCaseType`
- `BROWSE_WORKLOAD_CONTENTS` enum value added to enum `AuthorizedOperation`
??? note "10 enum values added to enum `AzureAdObjectType`"

    - `ACCESS_REVIEW_SCHEDULE_DEFINITION`
    - `INTUNE_POLICY_ASSIGNMENT`
    - `INTUNE_ROLE_ASSIGNMENT`
    - `INTUNE_SCOPE_TAG_ASSIGNMENT`
    - `SUBTYPE_CONFIGURATION_POLICY`
    - `SUBTYPE_DEVICE_CONFIGURATION`
    - `SUBTYPE_DEVICE_MANAGEMENT_INTENT`
    - `SUBTYPE_GROUP_POLICY_CONFIGURATION`
    - `SUBTYPE_HARDWARE_CONFIGURATION`
    - `SUBTYPE_MOBILE_APP_CONFIGURATION`

- `REUSABLE_SETTING_REFERENCE` enum value added to enum `AzureAdRelationshipEnumType`
- `SCOPE_TAG_ASSIGNMENT` enum value added to enum `AzureAdRelationshipEnumType`
- `DC_RECOVERY_METHOD_APPLICATION_ONLY` enum value added to enum `DcRecoveryMethod`
- `MICROSOFT_DEFENDER_INTEGRATION` enum value added to enum `EventObjectType`
- `AWS_NATIVE_ACCOUNT_SERVICE_TYPE` enum value added to enum `HierarchyFilterField`
- `CLOUD_NATIVE_APPLICATION_DISCOVERY_METHOD` enum value added to enum `HierarchyFilterField`
??? note "5 enum values added to enum `IntuneDevicePlatformType`"

    - `INTUNE_DEVICE_PLATFORM_TYPE_LINUX`
    - `INTUNE_DEVICE_PLATFORM_TYPE_TVOS`
    - `INTUNE_DEVICE_PLATFORM_TYPE_VISIONOS`
    - `INTUNE_DEVICE_PLATFORM_TYPE_WINDOWS_10X`
    - `INTUNE_DEVICE_PLATFORM_TYPE_WINDOWS_8`

- `HELM` enum value added to enum `KubernetesOnboardingType`
- `BROWSE_WORKLOAD_CONTENTS` enum value added to enum `Operation`
- `EDGE` enum value added to enum `ProductName`
- `BACKUP` enum value added to enum `RubrikCloudVaultType`
- `SUPPORT_ACCESS_STATUS_REVOKED` enum value added to enum `SupportUserAccessStatus`
??? note "4 enum values added to enum `TargetEncryptionTypeEnum`"

    - `SSE_CMK`
    - `SSE_CPK`
    - `SSE_DEFAULT_PMK`
    - `UEKM_AKV_BASED`

- `jsValidationFunction` field added to `Analyzer`
- `snapshotLocation` field added to `ApplicationSnapshotInfo`
- `objectName` field added to `ApplicationWorkloadSnapshot`
- `monthlyGrowthBytes` field added to `ArchivalObjectInfo`
- `idString` input field added to `AttributeRecoveryConfig`
- `serviceType` field added to `AwsCloudAccount`
- `isObjectLockEnabled` input field added to `AwsImmutabilitySettings`
- `serviceType` field added to `AwsNativeAccount`
- `serviceType` field added to `AwsNativeAccountDetails`
- `serviceTypeFilter` input field added to `AwsNativeAccountFilters`
- `serviceTypeFilter` input field added to `AwsNativeEbsVolumeFilters`
- `discoveryMethodFilter` input field added to `AwsNativeEc2InstanceFilters`
- `serviceTypeFilter` input field added to `AwsNativeEc2InstanceFilters`
- `discoveryMethodFilter` input field added to `AwsNativeRdsInstanceFilters`
- `serviceTypeFilter` input field added to `AwsNativeRdsInstanceFilters`
??? note "38 types added"

    - `AwsServiceTypeFilter`
    - `AzureAdAccessReviewFallbackAction`
    - `AzureAdAccessReviewRecurrence`
    - `AzureAdAccessReviewReviewer`
    - `AzureAdAccessReviewScheduleDefinition`
    - `AzureAdGroupEligibleAssignment`
    - `AzureAdPimEligibilityMemberType`
    - `AzureAdPimEligibilityStatus`
    - `AzureAdPimGroupAccessType`
    - `AzureAdRoleEligibleAssignment`
    - `CertificateUsageLocation`
    - `CloudNativeApplicationDiscoveryMethodFilter`
    - `DeviceConfigPolicyRecoveryOption`
    - `HostConfigurationPropertyEnabled`
    - `IdentityPolicyInfo`
    - `IdpPolicyInfo`
    - `IntuneAppProtectionManagementType`
    - `IntuneAppProtectionPolicy`
    - `IntuneAutopilotDeploymentMode`
    - `IntuneAutopilotDeploymentProfile`
    - `IntuneAutopilotDeploymentProfileJoinType`
    - `IntuneDeviceManagementPolicy`
    - `IntuneDeviceManagementPolicyType`
    - `IntuneDeviceManagementSecretSetting`
    - `IntuneDeviceManagementSecretSettingType`
    - `IntuneEndpointSecurityReusableSetting`
    - `IntunePolicyAssignment`
    - `IntunePolicyAssignmentType`
    - `IntuneRoleAssignment`
    - `IntuneRoleAssignmentObjectIdentifier`
    - `IntuneRoleDefinition`
    - `IntuneScopeTag`
    - `IntuneScopeTagAssignment`
    - `MssqlHostConfigInput`
    - `MssqlHostConfiguration`
    - `PolicySecretConfig`
    - `SecretConfig`
    - `TprSnapshotInfo`

??? note "12 fields added to `AzureAdObjects`"

    - `azureAdAccessReviewScheduleDefinition`
    - `azureAdGroupEligibleAssignment`
    - `azureAdRoleEligibleAssignment`
    - `intuneAppProtectionPolicy`
    - `intuneAutopilotDeploymentProfile`
    - `intuneDeviceManagementPolicy`
    - `intuneEndpointSecurityReusableSetting`
    - `intunePolicyAssignment`
    - `intuneRoleAssignment`
    - `intuneRoleDefinition`
    - `intuneScopeTag`
    - `intuneScopeTagAssignment`

- `idString` input field added to `ConditionalAccessPolicyConfig`
- `snapshotInfos` field added to `DeleteSnapshotsTprReqChangesTemplate`
- `dsrmPassword` input field added to `DomainControllerRecoveryInput`
- `isAzMigration` input field added to `IsCloudClusterDiskUpgradeAvailableInput`
- `isAzMigration` input field added to `MigrateCloudClusterDisksInput`
??? note "11 fields added to `MssqlInstance`"

    - `activeNode`
    - `configurationVersion`
    - `discoveredAddress`
    - `hasPermissions`
    - `hasSysadminRole`
    - `hostsInstalled`
    - `isClusterInstance`
    - `networkName`
    - `protectionDate`
    - `serviceAccountUser`
    - `version`

- `isNetAppSnapDiffEnabled` input field added to `NasSharePropertiesInput`
- `isNetAppSnapDiffEnabled` input field added to `NasSystemRegisterInput`
- `isNetAppSnapDiffEnabled` input field added to `NasSystemUpdateInput`
- `objectIdString` input field added to `ObjectInfoType`
- `deviceConfigPolicyRecoveryOption` input field added to `ObjectRecoveryOptionsType`
- `userIdString` input field added to `PasswordByUserId`
- `identityPolicyInfo` field added to `PolicyTypeInfo`
- `idpPolicyInfo` field added to `PolicyTypeInfo`
- `mssqlHostConfiguration` field added to `Query`
- `shouldResetAllOrgUsersPasswords` input field added to `SetPasswordComplexityPolicyInput`
- `shouldRestoreFileVersions` input field added to `SharePointFullRestoreConfig`
??? note "7 fields added to `SigninLogSummary`"

    - `authenticationMethod`
    - `errorCode`
    - `logonType`
    - `mfaStatus`
    - `processName`
    - `resourceName`
    - `userId`

- `actualEndTime` field added to `SupportUserAccess`
- `isNetAppSnapDiffEnabled` input field added to `UpdateNasShareInput`
- Input field `serviceTypeFilter` of type [AwsCloudAccountServiceType!] with default value [] was added to input object type `AwsCloudAccountConfigsInput`
- Input field `jsValidationFunction` of type `String` with default value "" was added to input object type `CreateCustomAnalyzerInput`
- Input field `rscUsages` of type [CertificateUsage!] was added to input object type `GlobalCertificatesQueryInput`
- Input field `usageLocations` of type [CertificateUsageLocation!] was added to input object type `GlobalCertificatesQueryInput`
- Input field `subnetAzConfigs` of type [SubnetAzConfigInput!] was added to input object type `IsCloudClusterDiskUpgradeAvailableInput`
- Input field `subnetAzConfigs` of type [SubnetAzConfigInput!] was added to input object type `MigrateCloudClusterDisksInput`
- Field `RemediationMetadata`.policyViolationId is deprecated

## April 20, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Input field `LegalHoldSnapshotsForSnappableInput.clusterUuid` changed type from `String`! to `String`
- Input field `SnappablesWithLegalHoldSnapshotsInput.clusterUuid` changed type from `String`! to `String`
- Input field `UpdateIntegrationInput.config` changed type from `IntegrationConfigInput`! to `IntegrationConfigInput`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument shouldExcludeNonIndexed: Boolean added to field `Query.allSnapshotsClosestToPointInTime`
- Argument isPrefixSearch: Boolean added to field `Query.browseSnapshotFileConnection`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "8 enum values added to enum `ActivityObjectTypeEnum`"

    - `PRINCIPAL_AU`
    - `PRINCIPAL_AUTHENTICATION_CONTEXT`
    - `PRINCIPAL_AUTHENTICATION_STRENGTH`
    - `PRINCIPAL_CONTRACT`
    - `PRINCIPAL_DEVICE`
    - `PRINCIPAL_INVITATION`
    - `PRINCIPAL_OAUTH2_PERMISSION_GRANT`
    - `PRINCIPAL_TERMS_OF_USE`

??? note "8 enum values added to enum `AzureAdObjectType`"

    - `EM_ACCESS_PACKAGE`
    - `EM_ASSIGNMENT`
    - `EM_ASSIGNMENT_POLICY`
    - `EM_CATALOG`
    - `EM_CATALOG_RESOURCE`
    - `EM_CATALOG_ROLE_ASSIGNMENT`
    - `EM_INCOMPATIBILITIES`
    - `EM_RESOURCE_ROLE_SCOPE`

??? note "7 enum values added to enum `AzureAdRelationshipEnumType`"

    - `EM_CATALOG_ACCESS_PACKAGES`
    - `EM_CATALOG_RESOURCES`
    - `EM_CATALOG_ROLE_ASSIGNMENTS`
    - `EM_PACKAGE_ASSIGNMENTS`
    - `EM_PACKAGE_ASSIGNMENT_POLICIES`
    - `EM_PACKAGE_INCOMPATIBILITIES`
    - `EM_PACKAGE_RESOURCE_ROLE_SCOPES`

??? note "8 enum values added to enum `EventObjectType`"

    - `PRINCIPAL_AU`
    - `PRINCIPAL_AUTHENTICATION_CONTEXT`
    - `PRINCIPAL_AUTHENTICATION_STRENGTH`
    - `PRINCIPAL_CONTRACT`
    - `PRINCIPAL_DEVICE`
    - `PRINCIPAL_INVITATION`
    - `PRINCIPAL_OAUTH2_PERMISSION_GRANT`
    - `PRINCIPAL_TERMS_OF_USE`

??? note "22 enum values added to enum `FilterType`"

    - `SECURITY_IDENTITY_AES_ENCRYPTION_SUPPORTED`
    - `SECURITY_IDENTITY_DES_ENCRYPTION_ENABLED`
    - `SECURITY_IDENTITY_DOMAIN`
    - `SECURITY_IDENTITY_HAS_API_PERMISSIONS`
    - `SECURITY_IDENTITY_HAS_ROLES`
    - `SECURITY_IDENTITY_IS_DOMAIN_CONTROLLER`
    - `SECURITY_IDENTITY_PASSWORD_NEVER_EXPIRES`
    - `SECURITY_IDENTITY_PASSWORD_NOT_REQUIRED`
    - `SECURITY_IDENTITY_PASSWORD_REVERSIBLE_ENCRYPTION`
    - `SECURITY_IDENTITY_PRE_AUTH_NOT_ENABLED`
    - `SECURITY_IDENTITY_RC4_ENCRYPTION_SUPPORTED`
    - `SECURITY_IDENTITY_RESOURCE_BASED_CONSTRAINED_DELEGATION`
    - `SECURITY_IDENTITY_SENSITIVE_CANNOT_DELEGATE`
    - `SECURITY_IDENTITY_UNCONSTRAINED_DELEGATION`
    - `SECURITY_IDP_ANONYMOUS_ACCESS_ENABLED`
    - `SECURITY_IDP_DOMAIN`
    - `SECURITY_IDP_INHERITANCE_ENABLED`
    - `SECURITY_IDP_PIM_APPROVAL_FOR_SENSITIVE_ROLES`
    - `SECURITY_IDP_PIM_MFA_FOR_PRIVILEGED_ROLES`
    - `SECURITY_IDP_SECURITY_DEFAULTS_ENABLED`
    - `SECURITY_IDP_WEAK_LOCKOUT_POLICY`
    - `SECURITY_IDP_WEAK_PASSWORD_POLICY`

- `AWS_NATIVE_S3_BUCKET_OBJECT_COUNT` enum value added to enum `HierarchySortByField`
- `AWS_NATIVE_S3_BUCKET_SIZE_BYTES` enum value added to enum `HierarchySortByField`
- `CLOUD_REGION` enum value added to enum `LegalHoldQueryFilterField`
- `CLOUD_VENDOR` enum value added to enum `LegalHoldQueryFilterField`
??? note "11 enum values added to enum `NativeType`"

    - `ENTRA_ID_ADMINISTRATIVE_UNIT`
    - `ENTRA_ID_APP_ROLE_ASSIGNMENT`
    - `ENTRA_ID_AUTHENTICATION_CONTEXT`
    - `ENTRA_ID_AUTHENTICATION_STRENGTH`
    - `ENTRA_ID_CONTRACT`
    - `ENTRA_ID_DEVICE`
    - `ENTRA_ID_DIRECTORY_ROLE`
    - `ENTRA_ID_INVITATION`
    - `ENTRA_ID_OAUTH2_PERMISSION_GRANT`
    - `ENTRA_ID_OTHER`
    - `ENTRA_ID_TERMS_OF_USE`

- `PAST_24_MONTHS` enum value added to enum `PastDurationEnum`
??? note "9 enum values added to enum `PrincipalRiskySummaryPrincipalType`"

    - `AU`
    - `AUTHENTICATION_CONTEXT`
    - `AUTHENTICATION_STRENGTH`
    - `CONTRACT`
    - `DEVICE`
    - `INVITATION`
    - `OAUTH2_PERMISSION_GRANT`
    - `OTHER`
    - `TERMS_OF_USE`

- `AWS_BAAS` enum value added to enum `ProductName`
??? note "6 enum values added to enum `SigninLogFilterType`"

    - `SIGNIN_LOG_FILTER_AUTHENTICATION_METHOD`
    - `SIGNIN_LOG_FILTER_ERROR_CODE`
    - `SIGNIN_LOG_FILTER_LOGON_TYPE`
    - `SIGNIN_LOG_FILTER_MFA_STATUS`
    - `SIGNIN_LOG_FILTER_PROCESS_NAME`
    - `SIGNIN_LOG_FILTER_RESOURCE_NAME`

- `GCP_BIGQUERY_OBJECT_TYPE` enum value added to enum `SlaObjectType`
??? note "3 enum values added to enum `SnapshotCloudStorageTier`"

    - `SNAPSHOT_CLOUD_STORAGE_TIER_GCP_ARCHIVE`
    - `SNAPSHOT_CLOUD_STORAGE_TIER_GCP_COLDLINE`
    - `SNAPSHOT_CLOUD_STORAGE_TIER_GCP_NEARLINE`

??? note "9 enum values added to enum `ViolationPrincipalType`"

    - `AU`
    - `AUTHENTICATION_CONTEXT`
    - `AUTHENTICATION_STRENGTH`
    - `CONTRACT`
    - `DEVICE`
    - `INVITATION`
    - `OAUTH2_PERMISSION_GRANT`
    - `OTHER`
    - `TERMS_OF_USE`

- `isReadOnly` field added to `ActiveDirectoryDomainController`
??? note "41 types added"

    - `ApplicationSnapshotInfo`
    - `ApplicationWorkloadSnapshot`
    - `ApplicationWorkloadTypeSnapshots`
    - `AssignVmNameInput`
    - `AzureAdEmAccessPackage`
    - `AzureAdEmAssignment`
    - `AzureAdEmAssignmentPolicy`
    - `AzureAdEmCatalog`
    - `AzureAdEmCatalogResource`
    - `AzureAdEmCatalogRoleAssignment`
    - `AzureAdEmIncompatibilities`
    - `AzureAdEmResourceRoleScope`
    - `AzureAdPimPolicy`
    - `CloudNativeSnapshotLocationType`
    - `CrowdStrikeIntegrationSettingsInput`
    - `DeleteSnapshotsTprReqChangesTemplate`
    - `EmAllowedTargetScope`
    - `EmCatalogRole`
    - `EmIncompatibleObjectType`
    - `EmResourceType`
    - `EmSubjectType`
    - `GcpBucketNetworkAccess`
    - `GetCloudNativeApplicationSnapshotsReply`
    - `IdentityEventPolicyInfo`
    - `IntegrationSettingsInput`
    - `LegalHoldMode`
    - `MicrosoftDefenderIntegrationSettingsInput`
    - `MicrosoftDefenderStatus`
    - `MicrosoftDefenderStatusCode`
    - `MicrosoftDefenderStatusInput`
    - `PathBlocker`
    - `PolicyTypeInfo`
    - `SnapshotLocationSummary`
    - `SnapshotQualityFilter`
    - `SnapshotTimeFilter`
    - `TprSnapshotLocationType`
    - `UpgradePathEligibilityReply`
    - `ValidateOutpostAccountNetworkInput`
    - `ValidateOutpostAccountNetworkReply`
    - `YearlyDaySpecInput`
    - `YearlyDaySpecification`

??? note "3 fields added to `AzureAdGroup`"

    - `isPimEnabled`
    - `memberPolicy`
    - `ownerPolicy`

??? note "8 fields added to `AzureAdObjects`"

    - `azureAdEmAccessPackage`
    - `azureAdEmAssignment`
    - `azureAdEmAssignmentPolicy`
    - `azureAdEmCatalog`
    - `azureAdEmCatalogResource`
    - `azureAdEmCatalogRoleAssignment`
    - `azureAdEmIncompatibilities`
    - `azureAdEmResourceRoleScope`

- `isPimEnabled` field added to `AzureAdRole`
- `policy` field added to `AzureAdRole`
- `managementGroup` field added to `AzureSubscriptionWithExoConfigs`
- `managementGroup` field added to `AzureSubscriptionWithFeaturesType`
- `name` field added to `CloudDirectDeviceDetails`
- `settings` input field added to `CreateIntegrationInput`
- `policyTypeInfo` field added to `DSPMPolicy`
- `shouldRecoverToLatestFromRedo` input field added to `ExportOracleDbConfigInput`
- `permissionsGroupVersions` field added to `GcpCloudAccountFeatureDetail`
- `permissionsGroupVersions` field added to `GcpFeatureDetail`
- `bucketNetworkAccess` field added to `GcpTargetTemplate`
- `legalHoldMode` field added to `LegalHoldInfo`
- `status` field added to `MicrosoftDefenderIntegrationConfig`
- `status` input field added to `MicrosoftDefenderIntegrationConfigInput`
- `shouldRecoverToLatestFromRedo` input field added to `MountOracleDbConfigInput`
- `assignVmName` field added to `Mutation`
- `shouldEnableZeroRpo` field added to `OracleDbDetail`
- `shouldEnableZeroRpo` input field added to `OracleUpdateCommonInput`
- `legalHoldInfo` field added to `PolarisSnapshot`
- `quarantinedFileCount` field added to `QuarantineInfo`
??? note "3 fields added to `Query`"

    - `cloudNativeApplicationSnapshots`
    - `upgradePathEligibility`
    - `validateOutpostAccountNetwork`

- `protectedObjectsStorage` field added to `ReclaimableClusterStatsData`
- `unprotectedObjectsStorage` field added to `ReclaimableClusterStatsData`
- `shouldRecoverToLatestFromRedo` input field added to `RecoverOracleDbConfigInput`
- `isSnapshotOnLegalHold` field added to `RscSnapshotLocationRetentionInfo`
- `timeRange` input field added to `SnappableFilterInput`
- `searchTerm` input field added to `SnappableGroupByFilterInput`
- `settings` input field added to `UpdateIntegrationInput`
- `recoveryLogicalChildConnection` field added to `Vcd`
- `recoveryLogicalChildConnection` field added to `VcdOrg`
- `recoveryLogicalChildConnection` field added to `VcdOrgVdc`
- `recoveryLogicalChildConnection` field added to `VcdVapp`
- Input field `invalidateAllSessions` of type `Boolean` with default value false was added to input object type `ChangePasswordInput`
- Input field `legalHoldMode` of type `LegalHoldMode` with default value LEGAL_HOLD_MODE_UNSPECIFIED was added to input object type `HoldConfig`
- Input field `cloudRegions` of type [String!] with default value [] was added to input object type `LegalHoldQueryFilter`
- Input field `cloudVendor` of type `CloudVendor` with default value AWS was added to input object type `LegalHoldQueryFilter`
- Input field `departments` of type [String!] with default value [] was added to input object type `PrincipalSummariesFilterInput`
- Field `AzureAdRole`.hasPolicy is deprecated
- Input field `dnsNameServers` of type [String!] was added to input object type `RecoverCloudClusterInput`
- Input field `dnsSearchDomains` of type [String!] was added to input object type `RecoverCloudClusterInput`
- Input field `authenticationMethods` of type [String!] was added to input object type `SigninLogsFilters`
- Input field `deviceNames` of type [String!] was added to input object type `SigninLogsFilters`
- Input field `errorCodes` of type [String!] was added to input object type `SigninLogsFilters`
- Input field `logonTypes` of type [String!] was added to input object type `SigninLogsFilters`
- Input field `mfaStatuses` of type [String!] was added to input object type `SigninLogsFilters`
- Input field `processNames` of type [String!] was added to input object type `SigninLogsFilters`
- Input field `resourceNames` of type [String!] was added to input object type `SigninLogsFilters`

## April 13, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Input field `GcpNativeExportGceInstanceInput.targetMachineType` changed type from `String`! to `String`
- Input field `GcpNativeExportGceInstanceInput.targetSubnetName` changed type from `String`! to `String`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument onlyWithProtectedObjects: Boolean (with default value) added to field `Query.allClusterGlobalSlas`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "4 enum values added to enum `ActivityObjectTypeEnum`"

    - `GCP_BIG_QUERY_DATASET`
    - `PURE_STORAGE_ARRAY`
    - `PURE_STORAGE_PROTECTION_GROUP`
    - `PURE_STORAGE_VOLUME`

??? note "4 enum values added to enum `AuditObjectType`"

    - `GCP_BIG_QUERY_DATASET`
    - `PURE_STORAGE_ARRAY`
    - `PURE_STORAGE_PROTECTION_GROUP`
    - `PURE_STORAGE_VOLUME`

??? note "17 enum values added to enum `AzureAdObjectType`"

    - `ACCOUNT_PROTECTION`
    - `ANTIVIRUS`
    - `APP_CONTROL`
    - `APP_PROTECTION_POLICY`
    - `ATTACK_SURFACE_REDUCTION`
    - `AUTOPILOT_DEPLOYMENT_PROFILE`
    - `DEVICE_MANAGEMENT_CONFIGURATION_POLICY`
    - `DISK_ENCRYPTION`
    - `ENDPOINT_DETECTION_RESPONSE`
    - `ENDPOINT_PRIVILEGE_MANAGEMENT`
    - `FIREWALL`
    - `INTUNE_ROLE_DEFINITION`
    - `INTUNE_SCOPE_TAG`
    - `REUSABLE_POLICY_SETTING_DEVICE_CONTROL`
    - `REUSABLE_POLICY_SETTING_MDM_STORE`
    - `REUSABLE_POLICY_SETTING_PRIVILEGE_MANAGEMENT`
    - `UPDATE_RING`

??? note "3 enum values added to enum `AzureAdRelationshipEnumType`"

    - `PRINCIPAL_GROUP_ELIGIBLE_ASSIGNMENT`
    - `PRINCIPAL_ROLE_ELIGIBLE_ASSIGNMENT`
    - `SCOPE_ROLE_ELIGIBLE_ASSIGNMENT`

- `GCP_BIGQUERY_PROTECTION` enum value added to enum `CloudAccountFeature`
- `CLUSTER_NAME_LENGTH_CHECK` enum value added to enum `ClusterCreateValidations`
- `ANOMALY_DETECTION_COMPLIANCE` enum value added to enum `DataViewTypeEnum`
??? note "4 enum values added to enum `EventObjectType`"

    - `GCP_BIG_QUERY_DATASET`
    - `PURE_STORAGE_ARRAY`
    - `PURE_STORAGE_PROTECTION_GROUP`
    - `PURE_STORAGE_VOLUME`

??? note "4 enum values added to enum `FileResultSortBy`"

    - `ADDED_COUNT`
    - `DELETED_COUNT`
    - `MODIFIED_COUNT`
    - `SUSPICIOUS_COUNT`

- `SLA_PURPOSE` enum value added to enum `GlobalSlaQueryFilterInputField`
- `GCP_BIG_QUERY_DATASET_NAME_OR_NATIVE_ID` enum value added to enum `HierarchyFilterField`
??? note "4 enum values added to enum `HierarchyObjectTypeEnum`"

    - `GCP_BIGQUERY_DATASET`
    - `PURE_STORAGE_ARRAY`
    - `PURE_STORAGE_PROTECTION_GROUP`
    - `PURE_STORAGE_VOLUME`

- `GCP_BIG_QUERY_DATASET_NATIVE_ID` enum value added to enum `HierarchySortByField`
- `GCP_BIG_QUERY_DATASET_PROJECT_NAME` enum value added to enum `HierarchySortByField`
- `EVENT_TYPE_IDENTITY_APP_ROLE_ASSIGNMENT_ADD` enum value added to enum `IdentityAlertEventType`
- `EVENT_TYPE_IDENTITY_APP_ROLE_ASSIGNMENT_REMOVE` enum value added to enum `IdentityAlertEventType`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `InventoryCard`
- `FUSION_COMPUTE` enum value added to enum `InventoryCard`
- `AUTH0_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `EVENT_TYPE_IDENTITY_APP_ROLE_ASSIGNMENT_ADD` enum value added to enum `LambdaEventType`
- `EVENT_TYPE_IDENTITY_APP_ROLE_ASSIGNMENT_REMOVE` enum value added to enum `LambdaEventType`
??? note "5 enum values added to enum `ManagedObjectType`"

    - `AUTH0_TENANT`
    - `GCP_BIGQUERY_DATASET`
    - `PURE_STORAGE_ARRAY`
    - `PURE_STORAGE_PROTECTION_GROUP`
    - `PURE_STORAGE_VOLUME`

- `PURE_STORAGE_PROTECTION_GROUP` enum value added to enum `ObjectTypeEnum`
- `ANOMALY_DETECTION_COMPLIANCE_REPORT` enum value added to enum `PolarisReportViewType`
- `POLICY_VIOLATION_STATUS_REASON_AUTO_REMEDIATED` enum value added to enum `PolicyViolationStatusReason`
- `POLICY_VIOLATION_STATUS_REASON_REMEDIATED` enum value added to enum `PolicyViolationStatusReason`
- `ANOMALY_DETECTION_SCAN_OUTCOME` enum value added to enum `ReportAttribute`
- `ANOMALY_DETECTION_UNSCANNED_REASON` enum value added to enum `ReportAttribute`
- `AUTH0_ORG` enum value added to enum `SaasOrgType`
- `SIGNIN_LOG_FILTER_USER_ID` enum value added to enum `SigninLogFilterType`
- `PURE_STORAGE_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `IS_DEFAULT` enum value added to enum `SlaQuerySortByField`
- `ANOMALY_DETECTION_COMPLIANCE_TABLE` enum value added to enum `TableViewType`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `WorkloadLevelHierarchy`
??? note "47 types added"

    - `ActiveDirectoryGpoSettingsData`
    - `CapSettingsData`
    - `CapSettingsDataInput`
    - `CleanupRecoveriesInput`
    - `CleanupRecoveriesReply`
    - `CleanupRecoveryResp`
    - `CreateFusionComputeVmBackupInput`
    - `CreateRecoveryScheduleV2Input`
    - `DataTransferType`
    - `DcRecoveryMethod`
    - `DeleteFusionComputeVrmInput`
    - `DeleteRecoveryScheduleV2Input`
    - `DnsRecoveryType`
    - `DomainControllerRecoveryInput`
    - `DomainRecoveryInput`
    - `DownloadFusionComputeSnapshotFromLocationInput`
    - `ExportFusionComputeSnapshotInput`
    - `ForestRecoveryGlobalConfig`
    - `FusionComputeDiskToDatastoreInput`
    - `FusionComputeNetworkToNicInput`
    - `FusionComputeRestoreFileConfigInput`
    - `FusionComputeRestoreFilesConfigInput`
    - `FusionComputeSnapshotDownloadRequestInput`
    - `FusionComputeVmExportSnapshotJobConfigInput`
    - `FusionComputeVmRequestStatusInput`
    - `FusionComputeVrmSummary`
    - `FusionComputeVrmUpdateConfigInput`
    - `GcpImmutabilitySettings`
    - `GetLatestGpoSettingsReq`
    - `GetLatestGpoSettingsRes`
    - `HostPromotionInput`
    - `NamePrefixFilter`
    - `RecoveryConfigV2`
    - `RefreshFusionComputeVrmInput`
    - `RestoreActiveDirectoryForestV2Input`
    - `RestoreActiveDirectoryForestV2Reply`
    - `RestoreFilesFromFusionComputeSnapshotInput`
    - `ScheduleFrequency`
    - `ScheduleInfoV2`
    - `SlaPurpose`
    - `SnapshotLocType`
    - `SnapshotLocationType`
    - `UnselectedDcBehavior`
    - `UpdateFusionComputeVrmInput`
    - `UpdateFusionComputeVrmReply`
    - `UpdateRecoveryScheduleV2Input`
    - `WebhookReadOnlyAuthInfoV2`

- `featureDetails` field added to `AwsNativeAccount`
- `outpostArn` field added to `AwsNativeEbsVolume`
- `outpostArn` field added to `AwsNativeEc2Instance`
- `outpostArn` field added to `AwsNativeSubnet`
- `outpostArn` field added to `AwsSubnet`
- `hasPolicy` field added to `AzureAdRole`
- `namePrefixFilter` input field added to `AzureNativeVirtualMachineFilters`
- `immutabilitySettings` field added to `CdmManagedGcpTarget`
??? note "6 fields added to `FailoverGroupArchivalLocation`"

    - `isSourceImmutabilityEnabled`
    - `isTargetImmutabilityEnabled`
    - `sourceLocationType`
    - `sourceStorageLocation`
    - `targetLocationType`
    - `targetStorageLocation`

- `hostNames` field added to `FailoverGroupWorkload`
??? note "5 fields added to `GcpNativeGceInstanceSpecificSnapshot`"

    - `machineType`
    - `networkHostProjectNativeId`
    - `networkTags`
    - `subnetName`
    - `vpcName`

- `orgId` input field added to `GetRecoveryAnalysisResultReq`
- `estimatedRecoveryTimeSeconds` field added to `GetRecoveryAnalysisResultResp`
- `purpose` field added to `GlobalSlaReply`
??? note "12 fields added to `Mutation`"

    - `cleanupRecoveries`
    - `createFusionComputeVmBackup`
    - `createRecoveryScheduleV2`
    - `deleteFusionComputeVrm`
    - `deleteRecoveryScheduleV2`
    - `downloadFusionComputeSnapshotFromLocation`
    - `exportFusionComputeSnapshot`
    - `refreshFusionComputeVrm`
    - `restoreActiveDirectoryForestV2`
    - `restoreFilesFromFusionComputeSnapshot`
    - `updateFusionComputeVrm`
    - `updateRecoveryScheduleV2`

??? note "3 fields added to `Query`"

    - `capSettingsData`
    - `fusionComputeVmRequestStatus`
    - `latestGpoSettings`

- `immutabilitySettings` field added to `RubrikManagedGcpTarget`
- `locationType` field added to `SnapshotLocation`
- `snapshotCount` field added to `SnapshotLocation`
- `readOnlyAuthInfo` field added to `WebhookV2`
- Input field `purpose` of type `SlaPurpose` with default value GENERAL was added to input object type `CreateGlobalSlaInput`
- Input field `purpose` of type `SlaPurpose` with default value GENERAL was added to input object type `UpdateGlobalSlaInput`
- Enum value ClusterCreateValidations.GCP_CLUSTER_NAME_LENGTH_CHECK was deprecated with reason Use CLUSTER_NAME_LENGTH_CHECK instead.
- Field `FederatedLoginStatus`.inventoryCardEnabled is deprecated
- Input field `actorIds` of type [String!] was added to input object type `ResourceMetadataFiltersInput`
- Deprecation reason on field `SelfServicePermission.inventoryRoot` has changed from `No` longer in use. to `Use` hierarchyRoot field instead.
- Input field `userIds` of type [String!] was added to input object type `SigninLogsFilters`

## April 06, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `LOCATION_PURPOSE` enum value removed from enum `ArchivalEntityQueryFilterField`
- `LOCATION_PURPOSE` enum value removed from enum `TargetQueryFilterField`
- Input field `adapterName` was removed from input object type `HypervVirtualSwitchMappingInput`
- Input field `macAddress` was removed from input object type `HypervVirtualSwitchMappingInput`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument shouldIncludeFullVersionName: Boolean added to field `Query.multiHopUpgradePath`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "4 enum values added to enum `ActiveDirectoryObjectType`"

    - `ACTIVE_DIRECTORY_OBJECT_TYPE_DNS_NODE`
    - `ACTIVE_DIRECTORY_OBJECT_TYPE_DNS_ZONE`
    - `ACTIVE_DIRECTORY_OBJECT_TYPE_FOREIGN_SECURITY_PRINCIPAL`
    - `ACTIVE_DIRECTORY_OBJECT_TYPE_SUBNET`

- `PRINCIPAL_APP_ROLE` enum value added to enum `ActivityObjectTypeEnum`
- `AWS_CONFIG` enum value added to enum `CloudNativeTagObjectType`
- `FAILOVER_GROUP_STATUS_DELETING` enum value added to enum `FailoverGroupStatus`
- `BIOS_CHECKER` enum value added to enum `HardwareHealthPolicyName`
- `CMOS_CHECKER` enum value added to enum `HardwareHealthPolicyName`
- `OBJECT_ID` enum value added to enum `HierarchyFilterField`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `HierarchyObjectTypeEnum`
- `HOST_INELIGIBILITY_REASON_NOT_IN_PRIMARY_CLUSTER` enum value added to enum `HostIneligibilityReason`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `ManagedObjectType`
- `IS_RBA_ROLE_SECONDARY` enum value added to enum `MssqlAvailabilityGroupDatabaseVirtualGroupFilterField`
- `IS_RBA_ROLE_SECONDARY` enum value added to enum `MssqlAvailabilityGroupVirtualGroupFilterField`
- `ID` enum value added to enum `MvcProfileFilterField`
- `AZURE_POSTGRES_FLEXIBLE_SERVER` enum value added to enum `ObjectTypeEnum`
- `REPORT_OBJECT_LOCATION` enum value added to enum `ReportObjectFilterField`
- `HITACHI_VSP_ONE_OBJECT` enum value added to enum `S3CompatibleSubType`
??? note "91 types added"

    - `Action`
    - `AdIrInfo`
    - `ArchivalForecastConfidenceType`
    - `ArchivalForecastDataPoint`
    - `ArchivalLocationForecast`
    - `AutomationRule`
    - `BulkUpdatePolicyViolationsInput`
    - `Category`
    - `CdmLabelSelector`
    - `CdmLabelSelectorInput`
    - `CdmLabelSelectorRequirement`
    - `CommonAssetMetadata`
    - `CrowdStrikeAlertMetadata`
    - `CrowdStrikeAlertSeverity`
    - `CrowdStrikeAlertViolationDetails`
    - `CrowdStrikeIntegrationSettings`
    - `CustomResourceDependency`
    - `CustomResourceDependencyInput`
    - `DSPMPolicy`
    - `DataCategoryStats`
    - `DataGovViolationDetails`
    - `DefenderAlertMetadata`
    - `DefenderAlertSeverity`
    - `DefenderAlertViolationDetails`
    - `DocumentTypeStats`
    - `DownloadK8sProtectionSetSnapshotFilesInput`
    - `FilterConfig`
    - `FilterGroupConfig`
    - `FilterType`
    - `FilterTypeLabelEntry`
    - `FilterValue`
    - `FilterValues`
    - `GPOLinkingStatusEnum`
    - `GpoStatusEnum`
    - `IdentityAlertEventType`
    - `IdentityEventActorIdentificationState`
    - `IdentityEventMetadata`
    - `IdentityMetadata`
    - `IdentityResolutionType`
    - `IdentityTag`
    - `IdentityViolationDetails`
    - `IdpMetadata`
    - `IdpViolationDetails`
    - `IntegrationSettings`
    - `LabelSelectorRequirementInput`
    - `LogicalOperator`
    - `MfaStrength`
    - `MicrosoftDefenderIntegrationSettings`
    - `MipLabelInfo`
    - `MipLabelStats`
    - `NativeType`
    - `NestedFilterConfig`
    - `PermissionDetails`
    - `Permissions`
    - `PermissionsPrincipal`
    - `PermissionsViaSummary`
    - `PolicyFilter`
    - `PolicyResourceType`
    - `PolicyType`
    - `PolicyViolation`
    - `PolicyViolationConnection`
    - `PolicyViolationEdge`
    - `PolicyViolationSortField`
    - `PolicyViolationStatus`
    - `PolicyViolationStatusReason`
    - `PrincipalFeature`
    - `PrincipalStatus`
    - `PrincipalSummariesFilterInput`
    - `PrincipalSummaryCategoryType`
    - `QmcInitiatorPage`
    - `QmcMetadata`
    - `Relationship`
    - `RemediationActionDetails`
    - `RemediationDetails`
    - `RemediationDetailsUnion`
    - `RemediationLocation`
    - `RemediationMetadata`
    - `RemediationTargetTypeEnum`
    - `RemediationTargets`
    - `RemediationTicketAttachmentType`
    - `RemediationTicketInfo`
    - `ResourceMetadata`
    - `ResourceMetadataFiltersInput`
    - `ResourceMetadataUnion`
    - `SegregatedObjectTypeConsumptionEntry`
    - `SensitivityLevel`
    - `Severity`
    - `TicketDetails`
    - `ViolationDetailsUnion`
    - `ViolationPrincipalType`
    - `ViolationSummaryForResource`

- `keyStrength` field added to `AddClusterCertificateReply`
- `keyType` field added to `AddClusterCertificateReply`
- `retentionLockMode` field added to `CdmSnapshotLocationRetentionInfo`
- `latestUserNote` field added to `CloudDirectSnapshot`
- `destinationFolder` input field added to `HypervInstantRecoveryJobConfigInput`
- `shouldMigrateDataStore` input field added to `HypervInstantRecoveryJobConfigInput`
- `virtualSwitchId` field added to `HypervNetworkAdapter`
- `settings` field added to `Integration`
- `labelSelector` input field added to `K8sProtectionSetAddInput`
??? note "4 fields added to `K8sProtectionSetSummary`"

    - `customResourceDependencies`
    - `labelSelector`
    - `namespaceExcludePatterns`
    - `namespaceIncludePatterns`

- `qmcMetadata` input field added to `MetadataOneof`
- `bulkUpdatePolicyViolations` field added to `Mutation`
- `downloadK8sProtectionSetSnapshotFiles` field added to `Mutation`
- `jobTitle` field added to `O365Mailbox`
- `logRatePerRmanChannelInMb` field added to `OracleDatabase`
- `ratePerRmanChannelInMb` field added to `OracleDatabase`
- `segregatedObjectTypeConsumption` field added to `OrgSegregatedConsumption`
- `allArchivalLocationForecasts` field added to `Query`
- `policyViolations` field added to `Query`
- `retentionLockMode` field added to `RscSnapshotLocationRetentionInfo`
- `localSnapshotsCount` field added to `UnmanagedObjectDetail`
- `hasLocalSnapshots` input field added to `UnmanagedObjectsInput`
- Input field `nicIndex` of type `Int`! was added to input object type `HypervVirtualSwitchMappingInput`
- Input field `customResourceDependencies` of type [CustomResourceDependencyInput!] with default value [] was added to input object type `K8sProtectionSetAddInput`
- Input field `namespaceExcludePatterns` of type [String!] with default value [] was added to input object type `K8sProtectionSetAddInput`
- Input field `namespaceIncludePatterns` of type [String!] with default value [] was added to input object type `K8sProtectionSetAddInput`
- Input field `customResourceDependencies` of type [CustomResourceDependencyInput!] with default value [] was added to input object type `K8sProtectionSetUpdateConfigInput`
- Field `OrgSegregatedConsumption`.exchangeConsumption is deprecated
- Field `OrgSegregatedConsumption`.objectTypeUsage is deprecated
- Field `OrgSegregatedConsumption`.onedriveConsumption is deprecated
- Field `OrgSegregatedConsumption`.sharepointConsumption is deprecated
- Field `SuspiciousFileInfo`.fileId is deprecated

## March 30, 2026

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `id` (deprecated) was removed from object type `ClusterDisk`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Default value 9223372036854776000 was added to argument limit on field `Query.allPendingActions`
- Default value DESC was added to argument sortedOrder on field `Query.allPendingActions`
- Argument filenamePrefix: String added to field `Query.allUserFiles`
- Input field `UpdateOrgInput.shouldKeepGlobalIpAllowlist` default value changed from undefined to true

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `GCP_ALLOY_DB_CLUSTER` enum value added to enum `ActivityObjectTypeEnum`
- `LOCATION_PURPOSE` enum value added to enum `ArchivalEntityQueryFilterField`
- `GCP_ALLOY_DB_CLUSTER` enum value added to enum `AuditObjectType`
??? note "4 enum values added to enum `AwsCloudAccountRegion`"

    - `AP_SOUTHEAST_5`
    - `AP_SOUTHEAST_7`
    - `EU_CENTRAL_2`
    - `MX_CENTRAL_1`

- `ROLE_CHAINING_ROLE_ARN` enum value added to enum `AwsCloudExternalArtifact`
??? note "4 enum values added to enum `AwsCommonRegion`"

    - `AP_SOUTHEAST_5`
    - `AP_SOUTHEAST_7`
    - `EU_CENTRAL_2`
    - `MX_CENTRAL_1`

??? note "4 enum values added to enum `AwsNativeRegion`"

    - `AP_SOUTHEAST_5`
    - `AP_SOUTHEAST_7`
    - `EU_CENTRAL_2`
    - `MX_CENTRAL_1`

??? note "3 enum values added to enum `AwsRegion`"

    - `AP_SOUTHEAST_5`
    - `AP_SOUTHEAST_7`
    - `MX_CENTRAL_1`

- `SNAPSHOT_STATE` enum value added to enum `AzureAdConditionalAccessPolicyStateEnumType`
- `POSTGRES_FLEXIBLE_SERVER` enum value added to enum `AzureNativeProtectionFeature`
- `AZURE_POSTGRES_FLEXIBLE_SERVER_PROTECTION` enum value added to enum `CloudAccountFeature`
??? note "6 enum values added to enum `DataGovObjectType`"

    - `OLVM_COMPUTE_CLUSTER`
    - `OLVM_DATACENTER`
    - `OLVM_HOST`
    - `OLVM_MANAGER`
    - `OLVM_ROOT`
    - `OLVM_VIRTUAL_MACHINE`

- `GCP_ALLOY_DB_CLUSTER` enum value added to enum `EventObjectType`
- `PRINCIPAL_APP_ROLE` enum value added to enum `EventObjectType`
- `INVESTIGATION_FILE_CHANGE_EVENTS_CSV` enum value added to enum `FileTypeEnumType`
- `NAME_EXACT_MATCH` enum value added to enum `GlobalSlaQueryFilterInputField`
??? note "6 enum values added to enum `HierarchyFilterField`"

    - `DEVOPS_ARCHIVAL_LOCATION_ID`
    - `DEVOPS_EXOCOMPUTE_CLOUD_ACCOUNT_ID`
    - `GCP_ALLOY_DB_CLUSTER_NAME_OR_NATIVE_ID`
    - `IS_RBA_ROLE_SECONDARY`
    - `MYSQLDB_DATABASE_CDM_ID`
    - `NAME_PREFIX`

- `GCP_ALLOY_DB_CLUSTER` enum value added to enum `HierarchyObjectTypeEnum`
- `GCP_ALLOY_DB_CLUSTER_NATIVE_ID` enum value added to enum `HierarchySortByField`
- `GCP_ALLOY_DB_CLUSTER_PROJECT_NAME` enum value added to enum `HierarchySortByField`
- `PURE_STORAGE_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `GCP_ALLOY_DB_CLUSTER` enum value added to enum `ManagedObjectType`
- `BAAS_BASIC` enum value added to enum `PermissionsGroup`
- `APP_ROLE` enum value added to enum `PrincipalRiskySummaryPrincipalType`
- `ASIA_PACIFIC_THAILAND` enum value added to enum `RcsRegionEnumType`
- `GCP_ALLOY_DB_CLUSTER_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `LOCATION_PURPOSE` enum value added to enum `TargetQueryFilterField`
- `createdByEmail` field added to `ActivityRemediationStatus`
- `createdById` field added to `ActivityRemediationStatus`
??? note "67 types added"

    - `AddPostgreSqlDbClusterInput`
    - `AddPostgreSqlDbClusterReply`
    - `ChartSchema`
    - `ChartType`
    - `CloudAccountFilterValueEntry`
    - `CloudNativeAppDiscoveryMethod`
    - `CloudNativeApplicationInfo`
    - `DefaultReportChartConfig`
    - `DeletePostgresDbClusterInput`
    - `DeletePostgresDbClusterLiveMountInput`
    - `GcpAlloyDbCluster`
    - `GetHypervHostVirtualSwitchesInput`
    - `GetObjectPauseListFilterParams`
    - `GetObjectPauseListSortByField`
    - `GetObjectPauseListSortByParams`
    - `GetPausedObjectRes`
    - `GetPausedObjectResConnection`
    - `GetPausedObjectResEdge`
    - `GetSupportCaseCommentsReply`
    - `HypervVirtualSwitchInfo`
    - `HypervVirtualSwitchesResponse`
    - `InvalidAttributeMeasureSetMatch`
    - `MysqldbInstanceAppMetadata`
    - `NfsSubType`
    - `PatchPostgresDbClusterInput`
    - `PatchPostgresDbClusterResponse`
    - `PitRestorePostgresDbClusterInput`
    - `PitRestorePostgresDbClusterResponse`
    - `PostgreSQLDatabase`
    - `PostgreSQLDatabaseConnection`
    - `PostgreSQLDatabaseEdge`
    - `PostgreSQLDatabaseMetadata`
    - `PostgreSQLDbCluster`
    - `PostgreSQLDbClusterConnection`
    - `PostgreSQLDbClusterEdge`
    - `PostgreSQLDbClusterMetadata`
    - `PostgreSQLDbClusterStatus`
    - `PostgreSQLDbClusterUserDetails`
    - `PostgresDBClusterConfigInput`
    - `PostgresDBClusterPitRestoreConfigInput`
    - `PostgresDBClusterRestoreConfigInput`
    - `PostgresDbClusterAutomatedRestoreConfigInput`
    - `PostgresLoginInfoInput`
    - `PostgresRestoreSettingsInput`
    - `RcvEntitlementGroup`
    - `RcvEntitlementGroupMember`
    - `RefreshPostgresDbClusterInput`
    - `ReportAttribute`
    - `ReportAttributeSet`
    - `ReportMeasure`
    - `ReportMeasureSet`
    - `RestoreEntityInputInput`
    - `RestoreLogSnapshotTimeRangeInput`
    - `RestorePostgreSqlDbClusterInput`
    - `RestorePostgreSqlDbClusterReply`
    - `RestorePostgresDbClusterSnapshotInput`
    - `RestorePostgresDbClusterSnapshotResponse`
    - `SupportCaseComment`
    - `TableViewType`
    - `TakeOnDemandPostgreSQLDbClusterSnapshotInput`
    - `TemplateFilterDetail`
    - `TemplateFilterValue`
    - `TemplateTableColumn`
    - `TemplateTableDetail`
    - `ToggleObjectPauseReq`
    - `ToggleObjectPauseRes`
    - `TogglePauseInfo`

- `rcvEntitlementGroups` field added to `AllRcvAccountEntitlements`
- `cloudNativeApplications` field added to `AwsNativeEc2Instance`
- `cloudNativeApplications` field added to `AwsNativeRdsInstance`
- `operationType` input field added to `AzureListManagementGroupHierarchyReq`
- `searchText` input field added to `AzureListManagementGroupHierarchyReq`
- `encryptionType` field added to `AzureTargetTemplate`
- `baseSnapshotId` input field added to `BrowseDirectoryFiltersInput`
- `mysqldbInstanceAppMetadataV2` field added to `CdmSnapshot`
- `namedValues` field added to `CloudAccountFilterValues`
- `cloudDirectPendingObjectPauseAssignment` field added to `CloudDirectNasBucket`
- `cloudDirectPendingObjectPauseAssignment` field added to `CloudDirectNasExport`
- `cloudDirectPendingObjectPauseAssignment` field added to `CloudDirectNasNamespace`
- `cloudDirectPendingObjectPauseAssignment` field added to `CloudDirectNasShare`
- `cloudDirectPendingObjectPauseAssignment` field added to `CloudDirectNasSystem`
- `subType` input field added to `CreateNfsTargetInput`
- `userNote` input field added to `CreateVappSnapshotsInput`
- `encryptionType` field added to `GcpTargetTemplate`
??? note "10 fields added to `Mutation`"

    - `addPostgreSQLDbCluster`
    - `bulkObjectPause`
    - `deletePostgreSQLDbCluster`
    - `deletePostgreSQLDbClusterLiveMount`
    - `patchPostgreSQLDbCluster`
    - `pitRestorePostgreSQLDbCluster`
    - `refreshPostgreSQLDbCluster`
    - `restorePostgreSQLDbClusterToSnapshot`
    - `restorePostgreSqlDbCluster`
    - `takeOnDemandPostgreSQLDbClusterSnapshot`

??? note "9 fields added to `Query`"

    - `allM365OrgOutboundIps`
    - `hypervHostVirtualSwitches`
    - `pausedObjects`
    - `postgreSQLDatabase`
    - `postgreSQLDatabases`
    - `postgreSQLDbCluster`
    - `postgreSQLDbClusters`
    - `postgresDbClusterLiveMounts`
    - `supportCaseComments`

- `encryptionType` field added to `RcsAzureTargetTemplate`
- `rcvEntitlementGroups` field added to `RcvAccountEntitlement`
- `encryptionType` field added to `RcvGcpTargetTemplate`
??? note "3 fields added to `RscReportTemplate`"

    - `chartSchema`
    - `filters`
    - `tables`

- `lastProcessedSddSnapshotDate` field added to `SnapshotFileDeltaV2Connection`
- `lastProcessedSddSnapshotId` field added to `SnapshotFileDeltaV2Connection`
- Field `ArchivalSpec`.isComplianceImmutabilityEnabled is deprecated
- Input field `scopedManagementGroupIds` of type [String!] was added to input object type `AzureListManagementGroupHierarchyReq`
- Field `BackupLocationSpec`.isComplianceImmutabilityEnabled is deprecated
- Field `CdmManagedAwsTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmManagedAzureTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmManagedDcaTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmManagedGcpTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmManagedGlacierTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmManagedLckTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmManagedNfsTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmManagedS3CompatibleTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmManagedTapeTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CdmTarget`.isComplianceImmutabilitySupported is deprecated
- Field `CloudAccountFilterValues`.values is deprecated
- Field `cloudDirectPendingObjectPauseAssignment` was added to interface CloudDirectHierarchyObject
- Field `cloudDirectPendingObjectPauseAssignment` was added to interface CloudDirectNasNamespaceDescendantType
- Field `cloudDirectPendingObjectPauseAssignment` was added to interface CloudDirectNasNamespaceLogicalChildType
- Field `cloudDirectPendingObjectPauseAssignment` was added to interface CloudDirectNasSystemDescendantType
- Field `cloudDirectPendingObjectPauseAssignment` was added to interface CloudDirectNasSystemLogicalChildType
- Field `RubrikManagedAwsTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedAzureTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedDcaTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedGcpTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedGlacierTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedLckTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedNfsTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedRcsTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedRcvAwsTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedRcvGcpTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedS3CompatibleTarget`.isComplianceImmutabilitySupported is deprecated
- Field `RubrikManagedTapeTargetType`.isComplianceImmutabilitySupported is deprecated
- Field `Target`.isComplianceImmutabilitySupported is deprecated

## March 23, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `ACTIVE_DIRECTORY_FOREST` enum value removed from enum `HierarchyObjectTypeEnum`
- `ACTIVE_DIRECTORY_FOREST` enum value removed from enum `ObjectTypeEnum`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument totalPrincipalCountsOnly: Boolean added to field `Query.policyObjs`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "10 enum values added to enum `ActivityObjectTypeEnum`"

    - `AWS_NATIVE_CONFIG`
    - `FUSION_COMPUTE_CLUSTER`
    - `FUSION_COMPUTE_DATASTORE`
    - `FUSION_COMPUTE_HOST`
    - `FUSION_COMPUTE_NETWORK`
    - `FUSION_COMPUTE_SITE`
    - `FUSION_COMPUTE_VIRTUAL_MACHINE`
    - `FUSION_COMPUTE_VRM`
    - `OPENSTACK_IMAGE`
    - `PRINCIPAL_SYSTEM_IDENTITY`

??? note "9 enum values added to enum `AuditObjectType`"

    - `AWS_NATIVE_CONFIG`
    - `FUSION_COMPUTE_CLUSTER`
    - `FUSION_COMPUTE_DATASTORE`
    - `FUSION_COMPUTE_HOST`
    - `FUSION_COMPUTE_NETWORK`
    - `FUSION_COMPUTE_SITE`
    - `FUSION_COMPUTE_VIRTUAL_MACHINE`
    - `FUSION_COMPUTE_VRM`
    - `OPENSTACK_IMAGE`

- `VIEW_CDM_CLUSTER_STORAGE_STAT` enum value added to enum `AuthorizedOperation`
- `VIEW_CDM_NETWORK_STAT` enum value added to enum `AuthorizedOperation`
- `USGOVARIZONA` enum value added to enum `AzureAdRegion`
- `USGOVTEXAS` enum value added to enum `AzureAdRegion`
- `ALLOY_DB_PROTECTION` enum value added to enum `CloudAccountFeature`
??? note "10 enum values added to enum `EventObjectType`"

    - `AWS_NATIVE_CONFIG`
    - `FUSION_COMPUTE_CLUSTER`
    - `FUSION_COMPUTE_DATASTORE`
    - `FUSION_COMPUTE_HOST`
    - `FUSION_COMPUTE_NETWORK`
    - `FUSION_COMPUTE_SITE`
    - `FUSION_COMPUTE_VIRTUAL_MACHINE`
    - `FUSION_COMPUTE_VRM`
    - `OPENSTACK_IMAGE`
    - `PRINCIPAL_SYSTEM_IDENTITY`

- `CANCELLED` enum value added to enum `ExocomputeHealthCheckStatusValue`
??? note "8 enum values added to enum `HierarchyObjectTypeEnum`"

    - `FUSION_COMPUTE_CLUSTER`
    - `FUSION_COMPUTE_DATASTORE`
    - `FUSION_COMPUTE_HOST`
    - `FUSION_COMPUTE_NETWORK`
    - `FUSION_COMPUTE_SITE`
    - `FUSION_COMPUTE_VIRTUAL_MACHINE`
    - `FUSION_COMPUTE_VRM`
    - `OPENSTACK_IMAGE`

- `FUSION_COMPUTE_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
??? note "8 enum values added to enum `ManagedObjectType`"

    - `FUSION_COMPUTE_CLUSTER`
    - `FUSION_COMPUTE_DATASTORE`
    - `FUSION_COMPUTE_HOST`
    - `FUSION_COMPUTE_NETWORK`
    - `FUSION_COMPUTE_SITE`
    - `FUSION_COMPUTE_VIRTUAL_MACHINE`
    - `FUSION_COMPUTE_VRM`
    - `OPENSTACK_IMAGE`

- `FUSION_COMPUTE_VIRTUAL_MACHINE` enum value added to enum `ObjectTypeEnum`
- `VIEW_CDM_CLUSTER_STORAGE_STAT` enum value added to enum `Operation`
- `VIEW_CDM_NETWORK_STAT` enum value added to enum `Operation`
- `ALLOYDB` enum value added to enum `PermissionsGroup`
- `RECOVERY_NETWORKING` enum value added to enum `PermissionsGroup`
- `SYSTEM_IDENTITY` enum value added to enum `PrincipalRiskySummaryPrincipalType`
- `REMEDIATION_DISABLED_REASON_ACTOR_TYPE_SYSTEM` enum value added to enum `RemediationDisabledReason`
- `CUBBIT` enum value added to enum `S3CompatibleSubType`
- `FUSION_COMPUTE_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `BACKUP_MANAGED_BY` enum value added to enum `SnapshotQueryFilterField`
- `COMPATIBLE_SNAPPABLE_TYPES` enum value added to enum `TargetMappingQueryFilterField`
??? note "7 enum values added to enum `UserAuditObjectTypeEnum`"

    - `FUSION_COMPUTE_CLUSTER`
    - `FUSION_COMPUTE_DATASTORE`
    - `FUSION_COMPUTE_HOST`
    - `FUSION_COMPUTE_NETWORK`
    - `FUSION_COMPUTE_SITE`
    - `FUSION_COMPUTE_VIRTUAL_MACHINE`
    - `FUSION_COMPUTE_VRM`

- `exocomputeId` field added to `AtlassianSite`
- `AwsCloudAccountServiceType` type added
- `MultiHopUpgradePathReply` type added
- `templateLocationId` field added to `AwsTargetTemplate`
- `templateLocationId` field added to `AzureTargetTemplate`
- `hardwareId` field added to `CloudDirectDeviceDetails`
- `pendingSla` field added to `CloudDirectSnapshot`
- `exocomputeId` field added to `Dynamics365Organization`
- `serviceType` input field added to `FinalizeAwsCloudAccountProtectionInput`
- `templateLocationId` field added to `GcpTargetTemplate`
- `isThreatMonitoringEnabledForActiveDirectory` field added to `GetLambdaConfigReply`
- `nicIndex` field added to `HypervNetworkAdapter`
- `ignoreErrors` input field added to `NutanixRestoreFilesConfigInput`
- `multiHopUpgradePath` field added to `Query`
- `templateLocationId` field added to `RcsAzureTargetTemplate`
- `encryptionType` field added to `RcvAwsTargetTemplate`
- `templateLocationId` field added to `RcvAwsTargetTemplate`
- `templateLocationId` field added to `RcvGcpTargetTemplate`
- `exocomputeId` field added to `SalesforceOrganization`
- `serviceType` input field added to `ValidateAndCreateAwsCloudAccountInput`
- `filterDescription` field added to `VsphereResourcePool`
- `filterDescription` field added to `VsphereTag`
- Enum value ActiveDirectoryForest was added to enum `HierarchyObjectTypeEnum`
- Enum value ActiveDirectoryForest was added to enum `ObjectTypeEnum`
- Field `templateLocationId` was added to interface TargetTemplate

## March 16, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Input field `AddCloudNativeSqlServerBackupCredentialsInput.backupCredentials` changed type from `LoginCredentials`! to `LoginCredentials`
- Input field `SetupCloudNativeSqlServerBackupInput.databaseIds` changed type from [UUID!]! to [UUID!]

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `dataViewType` (deprecated) was removed from object type `Column`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument managementGroupCustomerIds: [UUID!] added to field `Query.allAzureCloudAccountTenants`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `AGENT_CLOUD_POLICY` enum value added to enum `ActivityObjectTypeEnum`
- `PRINCIPAL_DNS_ZONE` enum value added to enum `ActivityObjectTypeEnum`
??? note "5 enum values added to enum `AuthorizedOperation`"

    - `ALLOW_OWN_SUPPORT_USER_SESSIONS`
    - `CREATE_CLOUD_NATIVE_APPLICATION`
    - `DELETE_CLOUD_NATIVE_APPLICATION`
    - `EDIT_CLOUD_NATIVE_APPLICATION`
    - `VIEW_SUPPORT_USER_SESSIONS`

- `COMPLIANCE_POLICY_TYPE` enum value added to enum `AzureAdObjectSearchType`
- `CLOUD_OVERLAP_OBJECTS` enum value added to enum `DataViewTypeEnum`
- `PRINCIPAL_DNS_ZONE` enum value added to enum `EventObjectType`
- `AZURE_DEVOPS_REPO_SIZE` enum value added to enum `HierarchySortByField`
- `GITHUB_REPO_SIZE` enum value added to enum `HierarchySortByField`
??? note "5 enum values added to enum `Operation`"

    - `ALLOW_OWN_SUPPORT_USER_SESSIONS`
    - `CREATE_CLOUD_NATIVE_APPLICATION`
    - `DELETE_CLOUD_NATIVE_APPLICATION`
    - `EDIT_CLOUD_NATIVE_APPLICATION`
    - `VIEW_SUPPORT_USER_SESSIONS`

- `CLOUD_OVERLAP_OBJECTS_REPORT` enum value added to enum `PolarisReportViewType`
- `stats` field added to `ActiveDirectoryAppMetadata`
- `shouldUseStrongEncryption` input field added to `ActiveDirectoryDownloadFilesJobConfigInput`
??? note "20 types added"

    - `ActiveDirectorySnapshotStats`
    - `ArchivalLocationForFailoverGroup`
    - `ArchivalLocationForFailoverGroupConnection`
    - `ArchivalLocationForFailoverGroupEdge`
    - `ArchivalLocationIneligibilityReason`
    - `ArchivalLocationsForFailoverGroupFilter`
    - `AzureSqlDatabaseDbSpecificSnapshot`
    - `AzureSqlManagedInstanceDbSpecificSnapshot`
    - `CloudAccountFilterType`
    - `CloudAccountFilterValues`
    - `CloudAccountsGetListFiltersReply`
    - `CloudAccountsGetListFiltersReq`
    - `DeleteMvcProfilesInput`
    - `HostConnectivityStatus`
    - `HostForFailoverGroup`
    - `HostForFailoverGroupConnection`
    - `HostForFailoverGroupEdge`
    - `HostIneligibilityReason`
    - `HostsForFailoverGroupFilter`
    - `HypervVirtualSwitchMappingInput`

- `shouldUseAad` input field added to `AddCloudNativeSqlServerBackupCredentialsInput`
- `customerManagementGroupId` field added to `AzureManagementGroup`
- `isAuthorized` field added to `AzureManagementGroup`
- `excludedTags` field added to `CloudNativeCustomerTagsReply`
- `shouldUseStrongEncryption` input field added to `DownloadFilesJobConfigInput`
- `shouldUseStrongEncryption` input field added to `FilesetDownloadFilesJobConfigInput`
- `shouldUseStrongEncryption` input field added to `HypervDownloadFilesJobConfigInput`
- `keepMacAddress` input field added to `HypervExportSnapshotJobConfigInput`
- `deleteMvcProfiles` field added to `Mutation`
- `shouldAllowDuplicateSystemsWithSameIp` input field added to `NasSystemUpdateInput`
- `shouldUseStrongEncryption` input field added to `NutanixDownloadFilesJobConfigInput`
- `rbaRole` field added to `OracleDatabase`
??? note "3 fields added to `Query`"

    - `archivalLocationsForFailoverGroup`
    - `cloudAccountsGetListFilters`
    - `hostsForFailoverGroup`

- `minSoftwareVersion` input field added to `ReclaimableClusterStatsFilterInput`
- `isAzResilient` input field added to `RecoverCloudClusterInput`
- `reqIdPartial` input field added to `TprRequestFilterInput`
- `shouldUseStrongEncryption` input field added to `VolumeGroupDownloadFilesJobConfigInput`
- Input field `virtualSwitchMappings` of type [HypervVirtualSwitchMappingInput!] with default value [] was added to input object type `HypervExportSnapshotJobConfigInput`
- Input field `updateAuthInfo` of type `Boolean` with default value false was added to input object type `UpdateWebhookInput`
- Input field `updateAuthInfo` of type `Boolean` with default value false was added to input object type `UpdateWebhookV2Input`
- Input field `hierarchyFilters` of type [Filter!] was added to input object type `AwsNativeRdsInstanceFilters`
- Field `PolicyDetail`.pendingAnalysisObjects is deprecated
- Input field `excludedTags` of type [String!] was added to input object type `SetCustomerTagsInput`
- Input field `serverIds` of type [UUID!] was added to input object type `SetupCloudNativeSqlServerBackupInput`

## March 09, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `RegionImageIds` type removed
- Field `CrossAccountOrganization`.id changed type from `String`! to `UUID`!
- Field `ProvisionCloudDirectCloudVmReply`.regionImageIds changed type from `RegionImageIds`! to [RegionImageIdEntry!]!
- Field `RegionImageIdEntry`.region changed type from `String`! to `AwsCommonRegion`!
- Field `CdmSnapshot`.isThreatAnalysisCompleted changed type from `Boolean` to `Boolean`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Input field `AzureVmConfig.subnetAzConfigs` default value changed from [] to undefined
- Argument gcpNativeProtectionFeatures: [GcpNativeProtectionFeature!] added to field `Query.gcpNativeProjects`
- Argument dataCategoryFilter: DataCategoryFilter added to field `Query.policyDetails`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `ACTIVE_DIRECTORY_OBJECT_TYPE_SITE` enum value added to enum `ActiveDirectoryObjectType`
- `ACTIVE_DIRECTORY_OBJECT_TYPE_TRUSTED_DOMAIN` enum value added to enum `ActiveDirectoryObjectType`
??? note "5 enum values added to enum `ActivityObjectTypeEnum`"

    - `PRINCIPAL_CERTIFICATE_TEMPLATE`
    - `PRINCIPAL_CONTROL_ACCESS_RIGHT`
    - `PRINCIPAL_DFS_LINK`
    - `PRINCIPAL_DFS_NAMESPACE_V1`
    - `PRINCIPAL_DFS_NAMESPACE_V2`

- `ATTRIBUTE_RECOVERY_MODE_SKIP` enum value added to enum `AttributeRecoveryMode`
- `AGENT_CLOUD_POLICY` enum value added to enum `AuditObjectType`
??? note "3 enum values added to enum `AuthorizedOperation`"

    - `DELETE_CHILD_ACCOUNTS`
    - `SUSPEND_CHILD_ACCOUNTS`
    - `VIEW_CLUSTER_REFERENCE`

- `GROUP_ELIGIBLE_ASSIGNMENT` enum value added to enum `AzureAdObjectType`
- `ROLE_ELIGIBLE_ASSIGNMENT` enum value added to enum `AzureAdObjectType`
- `GROUP_ELIGIBLE_ASSIGNMENT` enum value added to enum `AzureAdRelationshipEnumType`
- `ROLE_ELIGIBLE_ASSIGNMENT` enum value added to enum `AzureAdRelationshipEnumType`
- `SKIP_EXISTING` enum value added to enum `AzureAdRelationshipRestoreModeEnumType`
- `AWS_CONFIG` enum value added to enum `CloudNativeObjectType`
- `ALLOWED_HITS` enum value added to enum `DataViewTypeEnum`
??? note "6 enum values added to enum `EventObjectType`"

    - `AGENT_CLOUD_POLICY`
    - `PRINCIPAL_CERTIFICATE_TEMPLATE`
    - `PRINCIPAL_CONTROL_ACCESS_RIGHT`
    - `PRINCIPAL_DFS_LINK`
    - `PRINCIPAL_DFS_NAMESPACE_V1`
    - `PRINCIPAL_DFS_NAMESPACE_V2`

- `SCAN_IN_PROGRESS` enum value added to enum `FlowErrorCode`
??? note "4 enum values added to enum `HierarchyFilterField`"

    - `CLOUD_NATIVE_APPLICATION_MO_ID`
    - `GCP_NATIVE_PROJECT_ENABLED_FEATURE`
    - `LIST_APPLICATION_FILTER`
    - `SALESFORCE_OBJECT_BACKUP_TYPE`

- `CLOUD_NATIVE_APPLICATION` enum value added to enum `InventoryCard`
??? note "3 enum values added to enum `Operation`"

    - `DELETE_CHILD_ACCOUNTS`
    - `SUSPEND_CHILD_ACCOUNTS`
    - `VIEW_CLUSTER_REFERENCE`

- `ALLOWED_HITS_REPORT` enum value added to enum `PolarisReportViewType`
??? note "6 enum values added to enum `PrincipalRiskySummaryPrincipalType`"

    - `CERTIFICATE_TEMPLATE`
    - `CONTROL_ACCESS_RIGHT`
    - `DFS_LINK`
    - `DFS_NAMESPACE_V1`
    - `DFS_NAMESPACE_V2`
    - `DNS_ZONE`

- `AUTH0` enum value added to enum `SaasAppType`
- `ONEDRIVE` enum value added to enum `SaasAppType`
- `SCAN_IN_PROGRESS` enum value added to enum `ScanResultCategory`
- `OBJECT_PROTECTION_PAUSE` enum value added to enum `TprRule`
??? note "30 types added"

    - `ActivityScopedTargetEntity`
    - `AwsCommonRegion`
    - `AzurePermissionWithUseCase`
    - `CloudDirectExclusionObject`
    - `CloudDirectExclusionSummary`
    - `CloudDirectSnapshotExclusions`
    - `CreateVrmInput`
    - `CreateVrmReply`
    - `DataCategoryFilter`
    - `FusionComputeVrmInput`
    - `GcpNativeProtectionFeature`
    - `LambdaTargetScope`
    - `LinkedActiveVm`
    - `MvcAnalysisJob`
    - `MvcProfile`
    - `MvcProfileConnection`
    - `MvcProfileEdge`
    - `MvcProfileFilter`
    - `MvcProfileFilterField`
    - `MvcProfileSortField`
    - `ReclaimableClusterStatsData`
    - `ReclaimableClusterStatsDataConnection`
    - `ReclaimableClusterStatsDataEdge`
    - `ReclaimableClusterStatsFilterInput`
    - `ReclaimableClusterStatsSortBy`
    - `SalesforceObjectBackupType`
    - `SearchCloudDirectWorkloadEntry`
    - `SearchCloudDirectWorkloadEntryConnection`
    - `SearchCloudDirectWorkloadEntryEdge`
    - `SearchCloudDirectWorkloadFileVersion`

??? note "4 fields added to `AzureCloudAccountRolePermission`"

    - `excludedActionsWithUseCase`
    - `excludedDataActionsWithUseCase`
    - `includedActionsWithUseCase`
    - `includedDataActionsWithUseCase`

- `userExclusionDetails` field added to `CloudDirectSnapshot`
- `awsKmsKey` input field added to `CreateCloudNativeAwsStorageSettingInput`
- `fullName` field added to `CrossAccountOrganization`
- `sslKeyfilePassword` input field added to `MongoSourceAddRequestConfigInput`
- `sslKeyfilePassword` input field added to `MongoSourcePatchRequestConfigInput`
- `createVrm` field added to `Mutation`
- `hostRbaCertificate` field added to `PhysicalHost`
??? note "5 fields added to `Query`"

    - `allAzureDiskEncryptionSetsByRegionFromNativeId`
    - `allReclaimableClusterStats`
    - `cloudDirectSnapshotExclusions`
    - `m365Mvc`
    - `searchCloudDirectWorkload`

- `objectBackupType` field added to `SalesforceObject`
- `fullName` field added to `SlaAssociatedOrganization`
- `linkedActiveVm` field added to `VsphereVm`
- Input field `gcpNativeProtectionFeatureNames` of type [GcpNativeProtectionFeature!] with default value [] was added to input object type `Filter`
- Field `AzureCloudAccountRolePermission`.excludedActions is deprecated
- Field `AzureCloudAccountRolePermission`.excludedDataActions is deprecated
- Field `AzureCloudAccountRolePermission`.includedActions is deprecated
- Field `AzureCloudAccountRolePermission`.includedDataActions is deprecated
- Field `Column`.dataViewType is deprecated
- Input field `scopedTargetEntities` of type [ActivityScopedTargetEntity!] was added to input object type `ListActivitiesFilter`

## March 02, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `SlaBackupType` type removed
- `databaseId` field removed from `SqlServerSetupScriptDetails`
- Input field `accountId` was removed from input object type `GetSqlServerSetupScriptsReqBulk`
- Input field `databaseIds` was removed from input object type `GetSqlServerSetupScriptsReqBulk`
- Field `GlobalSlaReply`.backupType changed type from `SlaBackupType`! to `BackupType`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument after: String added to field `Query.certificatesWithKey`
- Argument before: String added to field `Query.certificatesWithKey`
- Argument first: Int added to field `Query.certificatesWithKey`
- Argument last: Int added to field `Query.certificatesWithKey`
- Argument riskLevelTypesFilter: [RiskLevelType!] added to field `Query.workloadAnomalies`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `CREATE_TICKETING` enum value added to enum `AuthorizedOperation`
- `VIEW_SENSITIVE_HITS_IN_IMPACTED_FILES` enum value added to enum `AuthorizedOperation`
- `RSCP_APPLIANCE` enum value added to enum `ClusterProductEnum`
- `OKTA_AUDIT_LOG` enum value added to enum `EventProvider`
- `AWS_NATIVE_CONFIG` enum value added to enum `HierarchyObjectTypeEnum`
- `OKTA` enum value added to enum `IdpType`
- `MICROSOFT_DEFENDER` enum value added to enum `IntegrationType`
- `AWS_NATIVE_CONFIG` enum value added to enum `ManagedObjectType`
- `AWS_NATIVE_CONFIG` enum value added to enum `ObjectTypeEnum`
- `CREATE_TICKETING` enum value added to enum `Operation`
- `VIEW_SENSITIVE_HITS_IN_IMPACTED_FILES` enum value added to enum `Operation`
- `INACTIVE` enum value added to enum `SaasConnectionStatus`
- `INACTIVE` enum value added to enum `SaasOrganizationStatus`
- `AWS_CONFIG_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `PARTIAL_SYNC_SUCCESS` enum value added to enum `SlaSyncStatus`
- `ACTIVE_DIRECTORY` enum value added to enum `ThreatMonitoringEnablementEntity`
- `HITS_BY_SENSITIVITY` enum value added to enum `WorkloadAnomaliesSortBy`
- `AWS_NATIVE_CONFIG` enum value added to enum `WorkloadLevelHierarchy`
??? note "63 types added"

    - `ActivityAuditorAclChange`
    - `ActivityAuditorAttributeChange`
    - `ActivityAuditorAttributeChangeFilter`
    - `ActivityAuditorChangeDetails`
    - `ActivityAuditorEntity`
    - `ActivityAuditorEntityDetails`
    - `ActivityAuditorGroupMembershipChange`
    - `ActivityAuditorPrimaryTargetEntity`
    - `ActivityAuditorServiceSortField`
    - `ActivityCategory`
    - `ActivityEntityType`
    - `ActivityEntry`
    - `ActivityEntryConnection`
    - `ActivityEntryEdge`
    - `ActivityOperation`
    - `ActivityRemediationStatus`
    - `ActorIdentificationState`
    - `AffectedFilesDeltaType`
    - `ArchivalMigrationInfo`
    - `ArchivalMigrationStatus`
    - `ArchivalMigrationTargetLocation`
    - `AwsInstancePlacementInput`
    - `AwsInstanceTenancyType`
    - `BrowseObjectStoreSnapshotFileMode`
    - `CloudNativeObjectStoreSnapshotRegexSearchReply`
    - `CloudNativeObjectStoreSnapshotRegexSearchReq`
    - `DateTimeRange`
    - `EntitySource`
    - `EventSourceMetadata`
    - `EventSourceMetadataOneof`
    - `FinishArchivalMigrationInput`
    - `FinishArchivalMigrationReply`
    - `GetMissedMongoCollectionSetSnapshotsInput`
    - `GetMissedOpsManagerManagedMongoSourceSnapshotsInput`
    - `GetRoutesInput`
    - `HypervAppMetadata`
    - `HypervNetworkAdapter`
    - `IbmCosDetailsOutput`
    - `IdentityDetails`
    - `IdentityFilter`
    - `IdentityStatus`
    - `InternalGetRoutesResponse`
    - `LambdaEventActionType`
    - `LambdaEventStatus`
    - `LambdaEventType`
    - `ListActivitiesFilter`
    - `MicrosoftDefenderIntegrationConfig`
    - `MicrosoftDefenderIntegrationConfigInput`
    - `ObjectStorePaginationParam`
    - `ObjectVersion`
    - `OnPremAdEventSourceMetadata`
    - `OrderBy`
    - `PrivilegeType`
    - `RegionImageIdEntry`
    - `RegionImageIds`
    - `RemediationAvailability`
    - `RemediationDisabledReason`
    - `RemediationState`
    - `RemediationType`
    - `S3CompatibleArchivalMigrationTarget`
    - `TenantDetails`
    - `TerminateArchivalMigrationInput`
    - `TerminateArchivalMigrationReply`

- `hypervVirtualMachineAppMetadata` field added to `CdmSnapshot`
- `microsoftDefender` field added to `IntegrationConfig`
- `microsoftDefender` input field added to `IntegrationConfigInput`
- `finishArchivalMigration` field added to `Mutation`
- `terminateArchivalMigration` field added to `Mutation`
- `listRegions` input field added to `ProvisionCloudDirectCloudVmInput`
- `regionImageIds` field added to `ProvisionCloudDirectCloudVmReply`
??? note "6 fields added to `Query`"

    - `activities`
    - `archivalMigration`
    - `cloudNativeObjectStoreSnapshotRegexSearch`
    - `getMissedMongoCollectionSetSnapshots`
    - `getMissedOpsManagerManagedMongoSourceSnapshots`
    - `staticRoutes`

- `displayNameSearchTerm` input field added to `SigninLogsFilters`
- `serverId` field added to `SqlServerSetupScriptDetails`
- `placement` input field added to `StartEc2InstanceSnapshotExportJobInput`
- Input field `affectedFilesDeltaTypes` of type [AffectedFilesDeltaType!] with default value [] was added to input object type `BrowseDirectoryFiltersInput`
- Field `AzureBlobConfig`.continuousBackupRetentionInDays is deprecated
- Input field `serverIds` of type [UUID!] was added to input object type `GetSqlServerSetupScriptsReqBulk`
- Field `Mutation`.createWebhook is deprecated
- Field `Mutation`.deleteWebhook is deprecated
- Field `Mutation`.testExistingWebhook is deprecated
- Field `Mutation`.testWebhook is deprecated
- Field `Mutation`.updateWebhook is deprecated
- Field `Query`.allWebhooks is deprecated

## February 23, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "5 types removed"

    - `FeatureDeleteStatus`
    - `GcpCloudAccountDeleteProjectsInput`
    - `GcpCloudAccountDeleteProjectsReply`
    - `GcpCloudAccountProjectDeleteStatus`
    - `GcpNativeDisableProjectInput`

- Input field `MongoOnDemandDatabaseSnapshotConfigInput.slaId` changed type from `String`! to `String`
- Input field `MongoOpsManagerSourceOnDemandSnapshotConfigInput.slaId` changed type from `String`! to `String`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `gcpCloudAccountDeleteProjects` (deprecated) was removed from object type `Mutation`
- Field `gcpNativeDisableProject` (deprecated) was removed from object type `Mutation`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument beforeTime: DateTime added to field `ActiveDirectoryDomainController.newestCleanSnapshot`
- Argument aggregateByTenant: Boolean added to field `Query.allAzureCloudAccountTenants`
- Argument awsIamPairId: String added to field `Query.allCurrentFeaturePermissionsForCloudAccounts`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `MANAGE_ROLLING_UPGRADES` enum value added to enum `AuthorizedOperation`
- `POLICY_SCRIPT_OF` enum value added to enum `AzureAdReverseRelationshipType`
- `SERVICE_PRINCIPAL_TYPE_SERVICE_IDENTITY` enum value added to enum `AzureAdServicePrincipalEnumType`
- `SERVICE_PRINCIPAL_TYPE_SOCIAL_IDP` enum value added to enum `AzureAdServicePrincipalEnumType`
??? note "3 enum values added to enum `AzureInstanceType`"

    - `STANDARD_D16S_V6`
    - `STANDARD_D8S_V6`
    - `STANDARD_E16S_V6`

- `MIGRATE` enum value added to enum `CloudAccountOperation`
- `DATABASE_TYPE_D_B2` enum value added to enum `DatabaseType`
??? note "3 enum values added to enum `HierarchyFilterField`"

    - `IS_DIRECTLY_PAUSED`
    - `NUTANIX_BY_SLA_ASSIGNMENT_TYPE`
    - `RECOVERY_PLAN_ROOT_DOMAIN_SID`

- `PAUSE_SINCE` enum value added to enum `HierarchySortByField`
- `MANAGE_ROLLING_UPGRADES` enum value added to enum `Operation`
- `CLOUDSQL` enum value added to enum `PermissionsGroup`
- `SIGNIN_LOG_FILTER_DISPLAY_NAME` enum value added to enum `SigninLogFilterType`
- `SIGNIN_LOG_FILTER_LOCATION` enum value added to enum `SigninLogFilterType`
- `SIGNIN_LOG_SORT_FIELD_ACTOR_DISPLAY_NAME` enum value added to enum `SigninLogSortField`
- `THREAT_ANALYSIS_COMPLETED_ONLY` enum value added to enum `SnapshotQueryFilterField`
- `THREAT_DETECTED` enum value added to enum `SnapshotQueryFilterField`
??? note "88 types added"

    - `AddMysqldbInstanceInput`
    - `AddMysqldbInstanceResponse`
    - `BackupType`
    - `BrowseAggregationScope`
    - `CdmMonthlyDaySpecification`
    - `CdmWeekOrdinal`
    - `CheckClusterRuSupportReply`
    - `ConfiguredSchedule`
    - `CreateAutomatedRestoreMysqldbInstanceInput`
    - `CreateAutomatedRestoreMysqldbInstanceReply`
    - `CreateOnDemandMysqldbInstanceSnapshotV2Input`
    - `DayOfWeekInMonth`
    - `DeleteMysqldbInstanceInput`
    - `DeleteMysqldbInstanceLiveMountInput`
    - `DiscoverableInputInput`
    - `EntityInfo`
    - `EntityInfoInput`
    - `EntityStatus`
    - `GetSelfServeRollingUpgradeReply`
    - `HostDiscoverableInfo`
    - `HostDiscoveryInfoInput`
    - `HostRecoveryTargetInput`
    - `KosmosDiscoverableEntityType`
    - `KosmosHierarchyObjectType`
    - `KosmosLeafHierarchyObjectType`
    - `KosmosParentHierarchyObjectDescendantType`
    - `KosmosParentHierarchyObjectDescendantTypeConnection`
    - `KosmosParentHierarchyObjectDescendantTypeEdge`
    - `KosmosParentHierarchyObjectPhysicalChildType`
    - `KosmosParentHierarchyObjectPhysicalChildTypeConnection`
    - `KosmosParentHierarchyObjectPhysicalChildTypeEdge`
    - `KosmosParentHierarchyObjectType`
    - `KosmosSnappableHierarchyObjectType`
    - `KosmosUserMessage`
    - `KosmosWorkloadLiveMount`
    - `KosmosWorkloadLiveMountConnection`
    - `KosmosWorkloadLiveMountEdge`
    - `KosmosWorkloadLiveMountFilterField`
    - `KosmosWorkloadLiveMountFilterInput`
    - `KosmosWorkloadLiveMountSortByField`
    - `KosmosWorkloadLiveMountSortByInput`
    - `KosmosWorkloadRecoverableRange`
    - `KosmosWorkloadRecoverableRangeType`
    - `MysqldbAuthenticationType`
    - `MysqldbAutomatedRestoreConfigInput`
    - `MysqldbAutomatedRestoreConnectionInfoInput`
    - `MysqldbAutomatedRestoreDatabaseDetailsInput`
    - `MysqldbAutomatedRestoreInstanceDetailsInput`
    - `MysqldbConnectionInfoInput`
    - `MysqldbDatabase`
    - `MysqldbDatabaseConnection`
    - `MysqldbDatabaseEdge`
    - `MysqldbDatabaseMetadata`
    - `MysqldbDatabaseProtectionStateEnum`
    - `MysqldbInstance`
    - `MysqldbInstanceAuthenticationType`
    - `MysqldbInstanceConfigInput`
    - `MysqldbInstanceConnection`
    - `MysqldbInstanceDetails`
    - `MysqldbInstanceEdge`
    - `MysqldbInstanceMetadata`
    - `MysqldbInstancePitRestoreConfigInput`
    - `MysqldbInstanceSslConfig`
    - `MysqldbInstanceStatus`
    - `MysqldbOnDemandSnapshotConfigInput`
    - `MysqldbOnDemandSnapshotConfigSnapshotType`
    - `MysqldbSslConfigInput`
    - `PatchMysqldbInstanceInput`
    - `PatchMysqldbInstanceResponse`
    - `PitRestoreEntityInputInput`
    - `PitRestoreMysqldbInstanceInput`
    - `PitRestoreMysqldbInstanceResponse`
    - `QuarterlyDaySpec`
    - `RefreshMysqldbInstanceInput`
    - `RestoreCDMNodeInputInput`
    - `RestoreInputInput`
    - `RestoreSettingsInput`
    - `RoleNameValidity`
    - `SetSelfServeRollingUpgradeInput`
    - `SetSelfServeRollingUpgradeReply`
    - `SlaDayOfWeek`
    - `SlaMonth`
    - `SnapshotPreferredLocationInput`
    - `UserMessageSeverity`
    - `ValidateRoleNameReply`
    - `ValidateRoleNameReq`
    - `WeeklyDaySpecification`
    - `YearlyDaySpec`

- `key` field added to `AssignedRscTag`
- `value` field added to `AssignedRscTag`
??? note "4 fields added to `AzureExocomputeConfigValidationInfo`"

    - `isAzureSqlPrivateDnsZoneDoesNotExist`
    - `isAzureSqlPrivateDnsZoneInDifferentSubscription`
    - `isAzureSqlPrivateDnsZoneInvalid`
    - `isAzureSqlPrivateDnsZoneNotLinkedToVnet`

- `azureSqlPrivateDnsZoneId` field added to `AzureExocomputeOptionalConfigInRegion`
- `diskEncryptionSetId` field added to `AzureExocomputeOptionalConfigInRegion`
- `isDynamicScalingEnabled` field added to `CcWithCloudInfo`
- `isRuSupported` field added to `CdmUpgradeInfo`
- `ruUnsupportabilityReason` field added to `CdmUpgradeInfo`
- `isCustomRetentionApplied` field added to `CloudDirectSnapshot`
- `configuredSchedule` field added to `MissedSnapshotTimeUnitConfig`
??? note "9 fields added to `Mutation`"

    - `addMysqlInstance`
    - `createAutomatedRestoreMysqldbInstance`
    - `createOnDemandMysqldbInstanceSnapshot`
    - `deleteMysqlInstance`
    - `deleteMysqldbInstanceLiveMount`
    - `patchMysqlInstance`
    - `pitRestoreMysqlInstance`
    - `refreshMysqlInstance`
    - `setSelfServeRollingUpgrade`

- `backupType` field added to `PolarisSnapshot`
- `hostLogRetention` field added to `PostgresDbClusterSlaConfig`
- `hostLogRetention` input field added to `PostgresDbClusterSlaConfigInput`
??? note "8 fields added to `Query`"

    - `checkClusterRuSupport`
    - `mysqlDatabase`
    - `mysqlDatabases`
    - `mysqlInstance`
    - `mysqlInstanceLiveMounts`
    - `mysqlInstances`
    - `selfServeRollingUpgrade`
    - `validateRoleName`

- `actorDisplayName` field added to `SigninLogSummary`
- Input field `azureSqlPrivateDnsZoneId` of type `String` with default value "" was added to input object type `AzureExocomputeOptionalConfigInRegionInput`
- Input field `diskEncryptionSetId` of type `String` with default value "" was added to input object type `AzureExocomputeOptionalConfigInRegionInput`
- Input field `aggregationScope` of type `BrowseAggregationScope` with default value BROWSE_AGGREGATION_SCOPE_UNSPECIFIED was added to input object type `BrowseDirectoryFiltersInput`
- Input field `displayNames` of type [String!] was added to input object type `SigninLogsFilters`
- Input field `locations` of type [String!] was added to input object type `SigninLogsFilters`

## February 16, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `M365Metadata`.parentObjectType changed type from `UUID`! to `String`!
- Input field `M365MetadataInput.parentObjectType` changed type from `UUID` to `String`
- Input field `account` was removed from input object type `SupportPortalLoginInput`
- Input field `WebhookTemplateInfoInput.templateId` changed type from `Int` to `Long`
- Deprecation reason was removed from enum value AuditObjectType.UPGRADE
- Directive deprecated was removed from enum value AuditObjectType.UPGRADE
- Field `ContentNode`.index changed type from `Int` to `Int`!
- Field `ContentNode`.parentIndex changed type from `Int` to `Int`!

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `MANAGE_CDM_ADMIN` enum value added to enum `AuthorizedOperation`
- `VIEW_CDM_ADMIN` enum value added to enum `AuthorizedOperation`
??? note "4 enum values added to enum `AzureAdObjectType`"

    - `DEVICE_COMPLIANCE_POLICY`
    - `DEVICE_COMPLIANCE_SCRIPT`
    - `DEVICE_MANAGEMENT_COMPLIANCE_POLICY`
    - `REUSABLE_POLICY_SETTING`

- `SUCCESS_BAK` enum value added to enum `AzureSqlDbBackupSetupStatus`
- `MANAGE_CDM_ADMIN` enum value added to enum `Operation`
- `VIEW_CDM_ADMIN` enum value added to enum `Operation`
- `POINT_ARCHIVAL_GATEWAY` enum value added to enum `S3CompatibleSubType`
- `ACTIVE_DIRECTORY` enum value added to enum `SnapshotFileDownloadSnappableType`
- `macAddresses` field added to `ActiveDirectoryDomainController`
??? note "25 types added"

    - `ActiveDirectoryDownloadFilesJobConfigInput`
    - `ArchivalMigrationTargetInput`
    - `ArchivalMigrationTargetType`
    - `AzureManagementGroupInput`
    - `AzureSqlLtrConfigType`
    - `AzureSqlLtrRetentionType`
    - `AzureSqlYearlyLtrRetentionType`
    - `CloudDirectCloudProvider`
    - `CloudDirectSnapshotSummary`
    - `CreateActiveDirectoryDownloadFilesJobInput`
    - `GetSqlServerSetupScriptsReplyBulk`
    - `GetSqlServerSetupScriptsReqBulk`
    - `IbmCosDetailsInput`
    - `ProvisionCloudDirectCloudVmInput`
    - `ProvisionCloudDirectCloudVmReply`
    - `RegisterArchivalMigrationInput`
    - `RegisterArchivalMigrationReply`
    - `S3CompatibleArchivalMigrationTargetInput`
    - `SigninLogFilterType`
    - `SigninLogFilterValue`
    - `SigninLogFilterValuesResponse`
    - `SqlServerSetupScriptDetails`
    - `TargetOneof`
    - `UpdateSlasForMigrationToRcvTargetInput`
    - `UpdateSlasForMigrationToRcvTargetReply`

- `managementGroup` input field added to `AddAzureCloudAccountInput`
- `taskchainUuid` field added to `AddAzureCloudAccountReply`
- `excludeFieldNamePattern` field added to `Analyzer`
- `excludePathPattern` field added to `Analyzer`
- `managementGroup` field added to `AzureCloudAccountSubscriptionDetail`
- `ltrConfig` field added to `AzureSqlDatabaseDbConfig`
- `ltrConfig` field added to `AzureSqlManagedInstanceDbConfig`
- `summary` field added to `CloudDirectSnapshot`
- `serviceAccountName` field added to `GoogleSecOpsIntegrationConfig`
??? note "4 fields added to `Mutation`"

    - `createActiveDirectoryDownloadFilesJob`
    - `provisionCloudDirectCloudVm`
    - `registerArchivalMigration`
    - `updateSlasForMigrationToRcvTarget`

- `o365QuarantineInfo` field added to `O365FullSpDescendant`
- `logRatePerRmanChannelInMb` field added to `OracleDbDetail`
- `ratePerRmanChannelInMb` field added to `OracleDbDetail`
- `signinLogFilterValues` field added to `Query`
- `sqlServerSetupScriptsBulk` field added to `Query`
- `orgNetworkId` input field added to `RegisterAgentNutanixVmInput`
- `snapshotFrequency` field added to `RscSnapshotLocationRetentionInfo`
- `immutabilitySetting` field added to `RubrikManagedNfsTarget`
- `downloadedSnapshotsCount` field added to `UnmanagedObjectDetail`
- `hasDownloadedSnapshots` input field added to `UnmanagedObjectsInput`
- Input field `aggregateAtPath` of type `Boolean` with default value false was added to input object type `BrowseDirectoryFiltersInput`
- Input field `excludeFieldNamePattern` of type `String` with default value "" was added to input object type `CreateCustomAnalyzerInput`
- Input field `excludePathPattern` of type `String` with default value "" was added to input object type `CreateCustomAnalyzerInput`
- Enum value AuditObjectType.ENCRYPTION_MANAGEMENT deprecation reason changed from `Use` <T_O_D_O> instead. to `Use` UNIFIED_ENCRYPTION_MANAGEMENT instead.
- Enum value EventObjectType.ENCRYPTION_MANAGEMENT deprecation reason changed from `Use` <T_O_D_O> instead. to `Use` UNIFIED_ENCRYPTION_MANAGEMENT instead.
- Field `SelfServicePermission`.inventoryRoot is deprecated

## February 09, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `AVAILABILITY_TYPE_UNSPECIFIED` enum value removed from enum `GcpCloudSqlAvailabilityType`
- `CLOUD_SQL_ENGINE_UNSPECIFIED` enum value removed from enum `GcpCloudSqlEngineType`
- `storageSizeGb` field removed from `GcpCloudSqlInstance`
- Field `GcpCloudSqlInstance`.edition changed type from `String`! to `GcpCloudSqlEdition`!
- Field `GcpCloudSqlInstance`.kmsKey changed type from `String`! to `String`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument disableAnalyzer: Boolean (with default value) added to field `Mutation.deactivateCustomAnalyzer`
- Argument sortBy: SigninLogSortBy added to field `Query.signinLogs`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "3 enum values added to enum `AzureAdObjectSearchType`"

    - `COMPLIANCE_POLICY_ASSIGNMENT_GROUP_NAME`
    - `COMPLIANCE_POLICY_ASSIGNMENT_POLICY_NAME`
    - `COMPLIANCE_POLICY_ASSIGNMENT_TYPE`

- `POLICY_SCRIPT` enum value added to enum `AzureAdRelationshipEnumType`
- `CLOUD_NATIVE_CONFIG_PROTECTION` enum value added to enum `CloudAccountFeature`
- `VSPHERE_VM_EXCLUDED_DISKS` enum value added to enum `DataViewTypeEnum`
??? note "7 enum values added to enum `FailoverStatusEnum`"

    - `CLEANUP_FAILED`
    - `CLEANUP_STARTED`
    - `CLEANUP_SUCCEEDED`
    - `COMPLETED`
    - `DONE`
    - `LOCKED`
    - `QUEUED`

??? note "3 enum values added to enum `GcpCloudSqlInstanceSortFields`"

    - `GCP_CLOUD_SQL_INSTANCE_ENGINE_TYPE`
    - `GCP_CLOUD_SQL_INSTANCE_NATIVE_ID`
    - `GCP_CLOUD_SQL_INSTANCE_PROJECT_NAME`

??? note "5 enum values added to enum `HierarchyFilterField`"

    - `GCP_CLOUD_SQL_ENGINE_TYPE`
    - `GCP_CLOUD_SQL_INSTANCE_NAME_OR_NATIVE_ID`
    - `MANAGED_VOLUME_HAS_LAST_RESET_REASON`
    - `NUTANIX_CLUSTER_AND_PC_BY_CONNECTION_STATUS`
    - `NUTANIX_VM_BY_LOCATION_STATUS`

??? note "4 enum values added to enum `HierarchySortByField`"

    - `GCP_CLOUD_SQL_INSTANCE_ENGINE_TYPE`
    - `GCP_CLOUD_SQL_INSTANCE_NATIVE_ID`
    - `GCP_CLOUD_SQL_INSTANCE_PROJECT_NAME`
    - `MANAGED_VOLUME_LAST_RESET_REASON`

- `INTUNE_COMPLIANCE_POLICY_TYPE_ANDROID_DEVICE_OWNER` enum value added to enum `IntuneCompliancePolicyType`
- `ACTIVE_DIRECTORY_FOREST` enum value added to enum `ObjectTypeEnum`
- `VSPHERE_VM_EXCLUDED_DISKS_REPORT` enum value added to enum `PolarisReportViewType`
- `EXCLUDE_DISK` enum value added to enum `TprRule`
- `cdmVersion` field added to `ActiveDirectoryAppMetadata`
- `isUmdCreatedOpt` field added to `ActiveDirectoryAppMetadata`
- `newestCleanSnapshot` field added to `ActiveDirectoryDomainController`
??? note "6 fields added to `AzureAdDirectory`"

    - `exoHostType`
    - `isIntuneEnabled`
    - `latestAssignmentFilterCount`
    - `latestCompliancePolicyCount`
    - `latestComplianceScriptCount`
    - `latestNotificationTemplateCount`

??? note "11 types added"

    - `AzureAdExocomputeHostType`
    - `FilterOperator`
    - `GcpCloudSqlEdition`
    - `GcpCloudSqlEngineTypeFilter`
    - `GcpNativeCloudSqlSpecificSnapshot`
    - `RbsClusterRelation`
    - `RcvConversionEnumType`
    - `RelationshipConflictResolutionState`
    - `SigninLogSortBy`
    - `SigninLogSortField`
    - `SlaBackupType`

- `isThreatAnalysisCompleted` field added to `CdmSnapshot`
- `isThreatDetected` field added to `CdmSnapshot`
- `backupTriggerType` field added to `Db2Database`
- `permissionsGroupVersions` field added to `FeatureDetail`
- `isFileVersionQuarantined` field added to `FileMatch`
- `instanceTier` field added to `GcpCloudSqlInstance`
- `storageSize` field added to `GcpCloudSqlInstance`
??? note "3 input fields added to `GcpCloudSqlInstanceFilters`"

    - `engineTypeFilter`
    - `labelFilter`
    - `regionFilter`

- `backupType` field added to `GlobalSlaReply`
- `logRatePerRmanChannelInMb` input field added to `OracleUpdateCommonInput`
- `agentPrimaryClusterUuid` field added to `PhysicalHost`
- `clusterRelation` field added to `PhysicalHost`
- `agentPrimaryClusterUuid` field added to `PhysicalHostMetadata`
- `clusterRelation` field added to `PhysicalHostMetadata`
??? note "3 fields added to `RcvConversionType`"

    - `conversionType`
    - `destinationTier`
    - `sourceTier`

- `operator` input field added to `ReportFilterInput`
- `rcvConversion` field added to `RubrikManagedRcsTarget`
- `rcvConversion` field added to `RubrikManagedRcvAwsTarget`
- `additionalData` field added to `SigninLogDetails`
- `deviceName` field added to `SigninLogSummary`
- `state` field added to `SigninLogSummary`
- `includeIntune` input field added to `StartAzureAdAppSetupInput`
- `includeIntune` input field added to `StartAzureAdAppUpdateInput`
- `shouldRecoverFullStorageAccount` input field added to `StartRecoverAzureNativeStorageAccountJobInput`
- `fileMetadata` field added to `ThreatHuntFileVersionMatchDetails`
- `isFileVersionQuarantined` field added to `ThreatMonitoringFileMatchDetailsV2`
- `orgName` field added to `TriggeredTprPolicy`
- `downloadedSnapshotsBytes` field added to `UnmanagedObjectDetail`
- `snapshotManagementType` input field added to `UnmanagedObjectsInput`
- Input field `cdmProduct` of type `String` with default value "" was added to input object type `GcpVmConfigInput`
- Input field `relationshipConflictResolutionMode` of type `RelationshipConflictResolutionState` with default value RELATIONSHIP_CONFLICT_RESOLUTION_STATE_UNKNOWN was added to input object type `RestoreAzureAdObjectsWithPasswordsInput`
- Input field `externalArtifactMap` of type [ExternalArtifacts!] was added to input object type `AddAwsAuthenticationServerBasedCloudAccountInput`
- Enum value AuditObjectType.ENCRYPTION_MANAGEMENT was deprecated with reason Use <T_O_D_O> instead.
- Enum value AuditObjectType.UPGRADE was deprecated with reason Use <T_O_D_O> instead.
- Enum value CloudAccountFeature.AWS_CONFIG_PROTECTION was deprecated with reason Use `CLOUD_NATIVE_CONFIG_PROTECTION` instead.
- Enum value EventObjectType.ENCRYPTION_MANAGEMENT was deprecated with reason Use <T_O_D_O> instead.
- Enum value GcpStorageClass.DURABLE_REDUCED_AVAILABILITY_GCP deprecation reason changed from `Deprecated`. Use STANDARD instead. to `Use` STANDARD_GCP instead.
- Enum value HierarchyFilterField.CLOUDDIRECT_NAS_SHARE_HIDDEN was deprecated with reason Not implemented - no longer used.
- Enum value HierarchyFilterField.EBS_VOLUME_ID was deprecated with reason Use EBS_VOLUME_NAME_OR_VOLUME_ID instead.
- Enum value HierarchyFilterField.EBS_VOLUME_NAME was deprecated with reason Use EBS_VOLUME_NAME_OR_VOLUME_ID instead.
- Enum value HierarchyFilterField.EC2_INSTANCE_ID was deprecated with reason Use EC2_INSTANCE_NAME_OR_INSTANCE_ID instead.
- Enum value HierarchyFilterField.EC2_INSTANCE_NAME was deprecated with reason Use EC2_INSTANCE_NAME_OR_INSTANCE_ID instead.
- Enum value HierarchyFilterField.IS_HOST_PROTECTED was deprecated with reason Not implemented - no longer used.
- Enum value HierarchyFilterField.UDF_DATABASE_TYPE was deprecated with reason Not implemented - no longer used.
- Input field `externalArtifactMap` of type [ExternalArtifacts!] was added to input object type `PatchAwsAuthenticationServerBasedCloudAccountInput`
- Enum value RcvRedundancy.AZURE_GRS deprecation reason changed from `Deprecated`. Use MULTI_REGION instead. to `Use` MULTI_REGION instead.
- Enum value RcvRedundancy.AZURE_LRS deprecation reason changed from `Deprecated`. Use SINGLE_ZONE instead. to `Use` SINGLE_ZONE instead.
- Enum value RcvRedundancy.AZURE_ZRS deprecation reason changed from `Deprecated`. Use MULTI_ZONE instead. to `Use` MULTI_ZONE instead.
- Enum value RcvRedundancy.UNKNOWN_AZURE_REDUNDANCY deprecation reason changed from `Deprecated`. Use UNKNOWN_REDUNDANCY instead. to `Use` REDUNDANCY_UNKNOWN instead.
- Enum value SlaMigrationIneligibilityReason.COMPLIANCE_RETENTION_LOCK_CONFIGURED was deprecated with reason This reason is no longer used.
- Input field `regexPatterns` of type [String!] was added to input object type `StartRecoverAzureNativeStorageAccountJobInput`
- Input field `regexPatterns` of type [String!] was added to input object type `StartRecoverS3SnapshotJobInput`
- Enum value TargetEncryptionTypeEnum.UNIFIED_ENCRYPTION_KEY_MGMT_BASED was deprecated with reason Use UEKM_RSA_BASED or UEKM_AWS_KMS_BASED.

## February 02, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "4 types removed"

    - `AirPolicyViolationStatus`
    - `SetAirPolicyAlertStatusInput`
    - `SetAirPolicyAlertStatusReply`
    - `SetAirPolicyAlertStatusResult`

- `setAirPolicyAlertStatus` field removed from `Mutation`
- Input field `features` was removed from input object type `GcpCloudAccountAddManualAuthProjectInput`
- Input field `GcpCloudAccountAddManualAuthProjectInput.featuresWithPermissionGroups` changed type from [FeatureWithPermissionsGroups!] to [FeatureWithPermissionsGroups!]!
- Input field `cloudAccountsProjectIds` was removed from input object type `GcpCloudAccountAddProjectsInput`
- Input field `GcpCloudAccountAddProjectsInput.featuresWithPermissionGroups` changed type from [FeatureWithPermissionsGroups!] to [FeatureWithPermissionsGroups!]!
- Input field `nativeProtectionProjectIds` was removed from input object type `GcpCloudAccountAddProjectsInput`
- Input field `GcpCloudAccountAddProjectsInput.projectIds` changed type from [String!] to [String!]!
- Input field `sharedVpcHostProjectIds` was removed from input object type `GcpCloudAccountAddProjectsInput`
- Input field `feature` was removed from input object type `GcpCloudAccountUpgradeProjectsInput`
- Input field `GcpCloudAccountUpgradeProjectsInput.featuresWithPermissionGroups` changed type from [FeatureWithPermissionsGroups!] to [FeatureWithPermissionsGroups!]!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument disableDataCategory: Boolean (with default value) added to field `Mutation.deactivatePolicy`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `UPLOAD_SNAPSHOT_ON_DEMAND` enum value added to enum `AuthorizedOperation`
- `OBJECT_CAPACITY_OVER_TIME_HOURLY` enum value added to enum `DataViewTypeEnum`
- `UPLOAD_SNAPSHOT_ON_DEMAND` enum value added to enum `Operation`
??? note "36 types added"

    - `AzureListManagementGroupsReply`
    - `AzureListManagementGroupsReq`
    - `AzureSqlLtrConfig`
    - `AzureSqlLtrRetention`
    - `AzureSqlLtrRetentionUnit`
    - `AzureSqlYearlyLtrRetention`
    - `BackupWindowSpec`
    - `BackupWindowSpecInput`
    - `BackupWindowType`
    - `DeleteCephSettingInput`
    - `FileMetadata`
    - `FileMetadataContent`
    - `FileMetadataContentInput`
    - `FileMetadataInput`
    - `GcpNativeGceInstanceSpecificSnapshot`
    - `M365Metadata`
    - `M365MetadataInput`
    - `O365QuarantineInfo`
    - `OpenstackCephSetting`
    - `OpenstackCephSettingInput`
    - `OpenstackCephSettingsInput`
    - `OpenstackMonHost`
    - `OpenstackMonHostInput`
    - `ReportObject`
    - `ReportObjectClusterInfo`
    - `ReportObjectConnection`
    - `ReportObjectEdge`
    - `ReportObjectFilterField`
    - `ReportObjectFilterInput`
    - `ReportObjectPathNode`
    - `ReportObjectSortByField`
    - `SetCephSettingsInput`
    - `SetCephSettingsReply`
    - `UploadSnapshotOnDemandInput`
    - `UploadSnapshotOnDemandPriority`
    - `UploadSnapshotOnDemandReply`

- `ltrConfig` input field added to `AzureSqlDatabaseDbConfigInput`
- `ltrConfig` input field added to `AzureSqlManagedInstanceDbConfigInput`
- `backupWindowType` field added to `BackupWindow`
- `backupWindowSpec` field added to `ClusterSlaDomain`
- `backupWindowSpec` input field added to `CreateGlobalSlaInput`
- `fileMetadata` field added to `FileMatch`
- `serviceAccountId` input field added to `GcpNativeExportGceInstanceInput`
- `backupWindowSpec` field added to `GlobalSlaReply`
??? note "3 fields added to `Mutation`"

    - `deleteCephSetting`
    - `setCephSettings`
    - `uploadSnapshotOnDemand`

- `resultsExpiryTime` field added to `O365MvbAnalysisJob`
- `o365QuarantineInfo` field added to `O365OnedriveFile`
- `o365QuarantineInfo` field added to `O365OnedriveFolder`
- `fileMetadata` input field added to `OperationQuarantineSpec`
- `hasAuthenticatedMgmtApp` field added to `OrgSegregatedConsumption`
- `azureListManagementGroups` field added to `Query`
- `reportObjects` field added to `Query`
- `orgId` field added to `TprPolicyDetail`
- `backupWindowSpec` input field added to `UpdateGlobalSlaInput`
- Input field `backupWindowType` of type `BackupWindowType` with default value BACKUP_WINDOW_TYPE_REGULAR was added to input object type `BackupWindowInput`

## January 26, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `ClusterLocationEdit` type removed

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `updateClusterLocation` (deprecated) was removed from object type `Mutation`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Default value for argument sortBy on field `Query.ldapAuthorizedPrincipalConnection` changed from `Name` to undefined
- Default value for argument sortBy on field `Query.ldapIntegrationConnection` changed from `Name` to undefined
- Default value for argument sortBy on field `Query.ldapPrincipalConnection` changed from `Name` to undefined

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `HIGH_AVAILABILITY_POLICY` enum value added to enum `ActivityObjectTypeEnum`
- `RSC_CHILD_ACCOUNT` enum value added to enum `ActivityObjectTypeEnum`
??? note "3 enum values added to enum `ActivityTypeEnum`"

    - `CLOUD_DIRECT_ARCHIVE`
    - `COPY`
    - `DISCOVER`

??? note "3 enum values added to enum `AuthorizedOperation`"

    - `MANAGE_GOOGLE_SECOPS_INTEGRATION`
    - `VIEW_CDM_REPORT`
    - `VIEW_GOOGLE_SECOPS_INTEGRATION`

??? note "8 enum values added to enum `AwsInstanceType`"

    - `M7A_2XLARGE`
    - `M7A_4XLARGE`
    - `M7A_8XLARGE`
    - `M7I_2XLARGE`
    - `M7I_4XLARGE`
    - `M7I_8XLARGE`
    - `R7A_4XLARGE`
    - `R7I_4XLARGE`

- `CONFIG` enum value added to enum `AwsNativeProtectionFeature`
??? note "4 enum values added to enum `AzureAdObjectSearchType`"

    - `ASSIGNMENT_FILTER_NAME`
    - `COMPLIANCE_POLICY_NAME`
    - `COMPLIANCE_SCRIPT_NAME`
    - `NOTIFICATION_TEMPLATE_NAME`

??? note "6 enum values added to enum `AzureAdObjectType`"

    - `ASSIGNMENT_FILTER`
    - `COMPLIANCE_POLICY`
    - `COMPLIANCE_POLICY_ACTION`
    - `COMPLIANCE_POLICY_ASSIGNMENT`
    - `COMPLIANCE_SCRIPT`
    - `NOTIFICATION_TEMPLATE`

??? note "6 enum values added to enum `AzureAdRelationshipEnumType`"

    - `FILTER_POLICY_ASSIGNMENT`
    - `GROUP_POLICY_ACTION`
    - `GROUP_POLICY_ASSIGNMENT`
    - `NOTIFICATION_POLICY_ACTION`
    - `POLICY_ACTION`
    - `POLICY_ASSIGNMENT`

- `CLOUD_AUTH_SERVER` enum value added to enum `CertificateUsage`
- `AWS_CONFIG_PROTECTION` enum value added to enum `CloudAccountFeature`
- `GCP_CLOUD_SQL_INSTANCE` enum value added to enum `CloudNativeLabelObjectType`
- `AZURE_SQL_MANAGED_INSTANCE_DB` enum value added to enum `CloudNativeObjectType`
- `GCP_CLOUD_SQL_INSTANCE` enum value added to enum `CloudNativeObjectType`
- `AVAILABLE_SPACE_PERCENT` enum value added to enum `ClusterSortByEnum`
- `OBJECT_CAPACITY_OVER_TIME_DAILY` enum value added to enum `DataViewTypeEnum`
- `OBJECT_CAPACITY_OVER_TIME_MONTHLY` enum value added to enum `DataViewTypeEnum`
??? note "3 enum values added to enum `EventType`"

    - `CLOUD_DIRECT_ARCHIVE`
    - `COPY`
    - `DISCOVER`

- `USER_DETAILS_CSV` enum value added to enum `FileTypeEnumType`
- `HOST_CREDENTIALS_FOR_SDD_NOT_CONFIGURED` enum value added to enum `FlowErrorCode`
- `ASIA_SOUTHEAST3` enum value added to enum `GcpCloudAccountRegion`
- `EUROPE_NORTH2` enum value added to enum `GcpCloudAccountRegion`
??? note "5 enum values added to enum `GcpRegion`"

    - `ASIA_SOUTHEAST3`
    - `EUR5`
    - `EUR7`
    - `EUR8`
    - `EUROPE_NORTH2`

- `GOOGLE_SECOPS` enum value added to enum `IntegrationType`
??? note "3 enum values added to enum `Operation`"

    - `MANAGE_GOOGLE_SECOPS_INTEGRATION`
    - `VIEW_CDM_REPORT`
    - `VIEW_GOOGLE_SECOPS_INTEGRATION`

- `NAT_GATEWAY` enum value added to enum `PermissionsGroup`
- `GOOGLE_WORKSPACE` enum value added to enum `ProductName`
- `RUBRIK_AGENT_CLOUD` enum value added to enum `ProductName`
- `GOOGLE_SECOPS` enum value added to enum `ProviderTypeV2`
- `AVAILABLE_SPACE_PERCENT` enum value added to enum `SortByFieldEnum`
- `macAddress` field added to `ActiveDirectoryDomainController`
??? note "6 fields added to `AzureAdObjects`"

    - `intuneAssignmentFilter`
    - `intuneCompliancePolicy`
    - `intuneCompliancePolicyAction`
    - `intuneCompliancePolicyAssignment`
    - `intuneComplianceScript`
    - `intuneNotificationTemplate`

??? note "47 types added"

    - `AzureListManagementGroupHierarchyReply`
    - `AzureListManagementGroupHierarchyReq`
    - `AzureManagementGroup`
    - `AzureManagementGroupEntity`
    - `AzureSqlEncryptionType`
    - `CloudDirectGlobalSearchEntry`
    - `CloudDirectGlobalSearchReq`
    - `CloudDirectGlobalSearchResult`
    - `CloudNativeGatewayKmsKeyMap`
    - `CloudNativeGatewayKmsKeyMapEntry`
    - `EntityType`
    - `EventProvider`
    - `ExpiredSnapshot`
    - `GatewayKmsKeyMapEntry`
    - `GatewayKmsKeyMapInput`
    - `GcpCloudSqlInstanceConnection`
    - `GcpCloudSqlInstanceEdge`
    - `GcpCloudSqlInstanceFilters`
    - `GcpCloudSqlInstanceNameOrIdSubstringFilter`
    - `GcpCloudSqlInstanceProjectFilter`
    - `GcpCloudSqlInstanceSortFields`
    - `GetCloudNativeGatewayKmsKeysReply`
    - `GoogleSecOpsIntegrationConfig`
    - `GoogleSecOpsIntegrationConfigInput`
    - `GoogleSecOpsIntegrationConfigType`
    - `IntuneAssignmentFilter`
    - `IntuneAssignmentFilterManagementType`
    - `IntuneComplianceActionType`
    - `IntuneCompliancePolicy`
    - `IntuneCompliancePolicyAction`
    - `IntuneCompliancePolicyAssignment`
    - `IntuneCompliancePolicyAssignmentType`
    - `IntuneCompliancePolicyPlatform`
    - `IntuneCompliancePolicyType`
    - `IntuneComplianceScript`
    - `IntuneComplianceScriptType`
    - `IntuneDeviceAndAppManagementAssignmentFilterType`
    - `IntuneDevicePlatformType`
    - `IntuneNotificationTemplate`
    - `SetCloudNativeGatewayKmsKeysInput`
    - `SigninLogDetails`
    - `SigninLogResult`
    - `SigninLogRiskLevel`
    - `SigninLogSummary`
    - `SigninLogSummaryConnection`
    - `SigninLogSummaryEdge`
    - `SigninLogsFilters`

- `encryptionType` field added to `AzureSqlManagedInstanceServer`
- `protectedSharesCount` field added to `CloudDirectNasNamespace`
- `protectedSharesCount` field added to `CloudDirectNasSystem`
- `sqlInstanceCount` field added to `GcpNativeProject`
- `threatMonitoringExtensions` field added to `GetLambdaConfigReply`
- `googleSecops` field added to `IntegrationConfig`
- `googleSecops` input field added to `IntegrationConfigInput`
- `setCloudNativeGatewayKmsKeys` field added to `Mutation`
??? note "4 fields added to `ObjectTypeUsage`"

    - `resourceMailboxCount`
    - `sharedMailboxCount`
    - `totalProtectedUsers`
    - `userMailboxCount`

??? note "6 fields added to `Query`"

    - `azureListManagementGroupHierarchy`
    - `cloudDirectGlobalSearch`
    - `cloudNativeGatewayKmsKeys`
    - `gcpCloudSqlInstances`
    - `signinLogDetails`
    - `signinLogs`

- Input field `featuresWithPermissionsGroups` of type [FeatureWithPermissionsGroups!] was added to input object type `AwsAccountFeatureArtifact`
- Field `CascadingArchivalSpec`.archivalLocation is deprecated

## January 19, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `ObjectTypeConsumption` type removed
- `PREMIUM` enum value removed from enum `RcsTierEnumType`
- `PREMIUM` enum value removed from enum `RcvTier`
- `id` field removed from `TprFilesetTemplatePatch`
- Field `OrgSegregatedConsumption`.objectTypeUsage changed type from [ObjectTypeConsumption!]! to [ObjectTypeUsage!]!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument analyzerStatusFilter: AnalyzerStatusFilter added to field `Query.analyzerUsages`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `CLI` enum value added to enum `AuditObjectType`
- `RSC_CHILD_ACCOUNT` enum value added to enum `AuditObjectType`
- `EXOCOMPUTE_FLUENTD_ROLE_ARN` enum value added to enum `AwsCloudExternalArtifact`
??? note "8 enum values added to enum `AwsNativeRdsDbEngine`"

    - `CUSTOM_ORACLE_EE`
    - `CUSTOM_ORACLE_EE_CDB`
    - `CUSTOM_ORACLE_SE2`
    - `CUSTOM_ORACLE_SE2_CDB`
    - `DB2_AE`
    - `DB2_SE`
    - `ORACLE_EE_CDB`
    - `ORACLE_SE2_CDB`

- `DISK_REPORT` enum value added to enum `DataViewTypeEnum`
- `RSC_CHILD_ACCOUNT` enum value added to enum `EventObjectType`
- `WORKLOADS` enum value added to enum `HierarchyFilterField`
- `TARGET_INSTANCE_ID` enum value added to enum `MssqlDatabaseLiveMountFilterField`
- `DISK_STATUS_REPORT` enum value added to enum `PolarisReportViewType`
- `RECOVERY` enum value added to enum `RcsTierEnumType`
- `RECOVERY` enum value added to enum `RcvTier`
- `CLI` enum value added to enum `UserAuditObjectTypeEnum`
- `RSC_CHILD_ACCOUNT` enum value added to enum `UserAuditObjectTypeEnum`
??? note "15 types added"

    - `AirPolicyViolationStatus`
    - `AnalyzerStatusFilter`
    - `CloudDirectExclusionInput`
    - `CloudDirectSystemManagementInfo`
    - `ClusterRefs`
    - `ClusterRefsConnection`
    - `ClusterRefsEdge`
    - `ExocomputeBundleStatus`
    - `FailoverHaPolicyInput`
    - `FlexmotionFailoverType`
    - `O365SnappableType`
    - `ObjectTypeUsage`
    - `SetAirPolicyAlertStatusInput`
    - `SetAirPolicyAlertStatusReply`
    - `SetAirPolicyAlertStatusResult`

- `isInactive` field added to `Analyzer`
- `pcrImagePullEksVersion` field added to `AwsCustomerManagedExocomputeConfig`
??? note "4 fields added to `AwsExocomputeConfig`"

    - `bundleStatus`
    - `latestApprovedBundleVersion`
    - `latestBundleVersion`
    - `supportedEksVersions`

- `pcrImagePullEksVersion` field added to `AwsRscManagedExocomputeConfig`
- `managementInfo` field added to `CloudDirectNasSystem`
- `dataViewType` field added to `Column`
- `templateDisplayName` field added to `FilesetTemplateChangeEntry`
- `failoverHaPolicy` field added to `Mutation`
- `setAirPolicyAlertStatus` field added to `Mutation`
- `clusterRefs` field added to `Query`
- `excessivePermissions` field added to `StartAzureAdAppSetupReply`
- `excessivePermissions` field added to `StartAzureAdAppUpdateReply`
- `missingPermissions` field added to `StartAzureAdAppUpdateReply`
- `useWindowsVss` field added to `TprFilesetOptions`
- `backupScriptTimeout` field added to `TprFilesetTemplatePatch`
- Input field `isInactive` of type `Boolean` with default value false was added to input object type `CreateCustomAnalyzerInput`
- Field `pcrImagePullEksVersion` was added to interface AwsExocomputeGetConfigurationResponse
- Field `Column`.type is deprecated
- Field `Mutation`.listCidrsForComputeSetting is deprecated
- Input field `exclusions` of type [CloudDirectExclusionInput!] was added to input object type `TakeCloudDirectSnapshotInput`

## January 12, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "3 types removed"

    - `MonthlyDaySpecDayOfWeekPatternInput`
    - `MonthlyDaySpecSpecInput`
    - `MonthlyDaySpecSpecificDateInput`

- Input field `spec` was removed from input object type `MonthlyDaySpecInput`
- Field `StartAzureAdAppSetupReply`.tenantCloudType changed type from `O365AzureCloudType`! to `AzureCloudType`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Input field `MonthlySnapshotScheduleInput.daysOfMonth` default value changed from [] to undefined
- Argument snapshotManagementType: SnapshotManagementType added to field `Query.allUnmanagedObjectsSupportedTypes`
- Argument includeInactiveDataCategories: Boolean (with default value) added to field `Query.policyDetails`
- Argument shouldShowCdmSnapshotLocationInfoArg: Boolean added to field `Query.snapshotOfASnappableConnection`
- Argument shouldShowCdmSnapshotLocationInfoArg: Boolean added to field `Query.snapshotOfSnappablesConnection`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `PROXMOX_ENVIRONMENT` enum value added to enum `AuditObjectType`
- `PROXMOX_VIRTUAL_MACHINE` enum value added to enum `AuditObjectType`
- `MANAGE_TICKETING_PLATFORM` enum value added to enum `AuthorizedOperation`
- `UNHEALTHY` enum value added to enum `AzureAdProvisioningState`
- `AUSTRIAEAST` enum value added to enum `AzureCloudAccountRegion`
- `BELGIUMCENTRAL` enum value added to enum `AzureCloudAccountRegion`
- `AUSTRIA_EAST` enum value added to enum `AzureNativeRegion`
- `BELGIUM_CENTRAL` enum value added to enum `AzureNativeRegion`
- `AUSTRIA_EAST` enum value added to enum `AzureNativeRegionForReplication`
- `BELGIUM_CENTRAL` enum value added to enum `AzureNativeRegionForReplication`
- `AUSTRIA_EAST` enum value added to enum `AzureRegion`
- `BELGIUM_CENTRAL` enum value added to enum `AzureRegion`
- `CLOUD_DIRECT_TASK_REPORT` enum value added to enum `FileTypeEnumType`
- `EXCLUDE_RUBRIK_DATASTORE` enum value added to enum `HierarchyFilterField`
??? note "3 enum values added to enum `O365MvbAnalysisJobStatus`"

    - `CANCELLED`
    - `FAILED`
    - `SUCCEEDED`

- `MANAGE_TICKETING_PLATFORM` enum value added to enum `Operation`
??? note "4 enum values added to enum `PermissionsGroup`"

    - `DOWNLOAD_FILE`
    - `EXPORT_POWER_OFF`
    - `EXPORT_POWER_ON`
    - `RESTORE`

??? note "3 enum values added to enum `RcsRegionEnumType`"

    - `AUSTRIA_EAST`
    - `BELGIUM_CENTRAL`
    - `CHILE_CENTRAL`

- `ntdsDatabaseConsistencyOpt` field added to `ActiveDirectoryAppMetadata`
- `autoQuarantineMetadata` input field added to `AddCustomIntelFeedInput`
??? note "16 types added"

    - `AggregateSnapshotLocationDetail`
    - `AutoQuarantineMetadataInput`
    - `AutoQuarantineMetadataType`
    - `AwsRegionDetails`
    - `AwsRegionDetailsReply`
    - `AwsRegionDetailsReq`
    - `AzureSqlAuthenticationType`
    - `ConfidenceScoreInput`
    - `ConfidenceScoreType`
    - `GenerateCloudDirectTaskReportReply`
    - `GenerateCloudDirectTaskReportReq`
    - `NtdsDatabaseConsistency`
    - `ObjectTypeConsumption`
    - `SnapshotLocationDetail`
    - `SnapshotManagementType`
    - `UpdateFeedInput`

- `proximityDistance` field added to `Analyzer`
- `proximityKeywordsRegex` field added to `Analyzer`
- `continuousBackupRetentionInDays` field added to `AwsNativeDynamoDbSlaConfig`
- `continuousBackupsEnabled` field added to `AwsNativeDynamoDbSlaConfig`
- `permissionBoundaryName` input field added to `AwsRoleCustomization`
- `permissionBoundaryPath` input field added to `AwsRoleCustomization`
- `permissionBoundaryName` field added to `AwsRoleCustomizationResponseType`
- `permissionBoundaryPath` field added to `AwsRoleCustomizationResponseType`
- `authType` field added to `AzureSqlManagedInstanceServer`
- `aggregateSnapshotLocationDetail` field added to `CdmSnapshot`
- `isInactive` field added to `ClassificationPolicyDetail`
- `autoQuarantineMetadata` field added to `FeedInfo`
- `dayOfWeekPattern` input field added to `MonthlyDaySpecInput`
- `specificDate` input field added to `MonthlyDaySpecInput`
- `updateFeed` field added to `Mutation`
- `objectTypeUsage` field added to `OrgSegregatedConsumption`
- `isPasswordless` field added to `Passkey`
- `isActive` field added to `PolicyDetail`
- `awsRegionDetails` field added to `Query`
- `generateCloudDirectTaskReport` field added to `Query`
??? note "3 fields added to `RecoveryAnalysisMetadata`"

    - `shouldExcludeArchivedMailbox`
    - `snapshotTime`
    - `workloads`

- `projectId` field added to `RegionalExocomputeConfig`
- `projectId` input field added to `RegionalExocomputeConfigInput`
- `oldWorkloadIds` field added to `WorkloadRecoveryInfo`
- Input field `continuousBackupRetentionInDays` of type `Int` with default value 0 was added to input object type `AwsNativeDynamoDbSlaConfigInput`
- Input field `continuousBackupsEnabled` of type `Boolean` with default value false was added to input object type `AwsNativeDynamoDbSlaConfigInput`
- Input field `proximityDistance` of type `Int` with default value 0 was added to input object type `CreateCustomAnalyzerInput`
- Input field `proximityKeywordsRegex` of type `String` with default value "" was added to input object type `CreateCustomAnalyzerInput`

## January 05, 2026

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "3 types removed"

    - `VsphereVmRefreshAgentInput`
    - `VsphereVmUnregisterAgentInput`
    - `VsphereVmUpdateAgentCertificateInput`

- Input field `EntraIdCrossTenantRecoveryConfig.defaultTargetDomainName` changed type from `String` to `String`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Default value DESC was added to argument sortOrder on field `Query.getCdmReleaseDetailsForClusterFromSupportPortal`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `FAILED_CREATION` enum value added to enum `AccountState`
- `CROWDSTRIKE_INTEGRATION` enum value added to enum `ActivityObjectTypeEnum`
- `PRINCIPAL_NAMED_LOCATION` enum value added to enum `ActivityObjectTypeEnum`
- `MANAGE_AUTO_QUARANTINE` enum value added to enum `AuthorizedOperation`
- `AWS_NATIVE_DYNAMODB_TABLE` enum value added to enum `DataGovObjectType`
- `OBJECT_COMPLIANCE` enum value added to enum `DataViewTypeEnum`
- `CROWDSTRIKE_INTEGRATION` enum value added to enum `EventObjectType`
- `PRINCIPAL_NAMED_LOCATION` enum value added to enum `EventObjectType`
- `GCP_CLOUD_SQL` enum value added to enum `InventoryCard`
- `GITHUB` enum value added to enum `InventoryCard`
- `MANAGE_AUTO_QUARANTINE` enum value added to enum `Operation`
- `OBJECT_PAUSE` enum value added to enum `PendingActionGroupTypeEnum`
- `TOGGLE_OBJECT_PAUSE` enum value added to enum `PendingActionSubGroupTypeEnum`
- `NAMED_LOCATION` enum value added to enum `PrincipalRiskySummaryPrincipalType`
- `DELETE_BACKUP_OBJECT` enum value added to enum `TprRule`
- `EDIT_BACKUP_OBJECT` enum value added to enum `TprRule`
- `syslogExportRuleV96` input field added to `AddSyslogExportRuleInput`
- `userNote` input field added to `BulkRecoverSapHanaDatabasesInput`
??? note "20 types added"

    - `BulkUpdateSapHanaSystemConfigInput`
    - `BulkUpdateSystemConfigInput`
    - `CloudDirectSnapshotLocationRetentionInfo`
    - `CloudDirectSnapshotRetentionInfo`
    - `DiskToStorageInput`
    - `EditFilesetTemplateTprReqChangesTemplate`
    - `ExportProxmoxVmSnapshotInput`
    - `FilesetTemplateChangeEntry`
    - `O365MvbAnalysisJob`
    - `O365MvbAnalysisJobStatus`
    - `ProxmoxEnvironmentSummary`
    - `ProxmoxEnvironmentUpdateConfigInput`
    - `ProxmoxVmExportSnapshotJobConfigInput`
    - `TprFilesetOptions`
    - `TprFilesetTemplatePatch`
    - `UpdateProxmoxEnvironmentInput`
    - `UpdateProxmoxEnvironmentReply`
    - `VmRefreshAgentInput`
    - `VmUnregisterAgentInput`
    - `VmUpdateAgentCertificateInput`

- `isCustomRetentionApplied` field added to `CdmSnapshot`
- `snapshotRetentionInfo` field added to `CloudDirectSnapshot`
- `target` field added to `CloudDirectSnapshot`
- `userNote` input field added to `ConfigureSapHanaRestoreInput`
- `userNote` input field added to `CreateOnDemandSapHanaBackupInput`
- `userNote` input field added to `CreateOnDemandSapHanaDataBackupInput`
- `userNote` input field added to `CreateOnDemandSapHanaStorageSnapshotInput`
- `orgName` field added to `CustomTprPolicy`
- `userNote` input field added to `DeleteSapHanaSystemInput`
- `userNote` input field added to `DownloadSapHanaSnapshotFromLocationInput`
- `userNote` input field added to `DownloadSapHanaSnapshotInput`
- `userNote` input field added to `DownloadSapHanaSnapshotsForPointInTimeRecoveryInput`
- `isVirtualDiskMount` input field added to `K8sVmMountParametersInput`
- `targetVmName` input field added to `K8sVmMountParametersInput`
??? note "3 fields added to `MssqlDbDetail`"

    - `latestRecoveryPointV96`
    - `oldestRecoveryPointV96`
    - `protectionDateV96`

- `unprotectableReasonsV96` field added to `MssqlDbSummary`
- `protectionDateV96` field added to `MssqlInstanceSummary`
- `unprotectableReasonsV96` field added to `MssqlInstanceSummary`
??? note "3 fields added to `Mutation`"

    - `bulkUpdateSystemConfig`
    - `exportProxmoxVmSnapshot`
    - `updateProxmoxEnvironment`

- `mvbAnalysisJob` field added to `O365Group`
- `orgId` field added to `O365Group`
- `latestRecoveryPointV96` field added to `OracleDbDetail`
- `oldestRecoveryPointV96` field added to `OracleDbDetail`
- `userNote` input field added to `PatchSapHanaSystemInput`
- `eksVersion` field added to `PcrAwsImagePullDetails`
- `listDiffFilesForSnapshot` field added to `Query`
- `retrieveConsumptionHistory` input field added to `RcsConsumptionStatsInput`
- `metadata` field added to `RdsInstanceExportDefaults`
- `userNote` input field added to `RecoverSapHanaDatabaseToFullBackupInput`
- `userNote` input field added to `RecoverSapHanaDatabaseToPointInTimeInput`
- `userNote` input field added to `RestoreSapHanaSystemStorageInput`
- `isForceFullOnMasterChangeEnabled` field added to `SapHanaSystem`
- `missingPermissions` field added to `StartAzureAdAppSetupReply`
- `tenantCloudType` field added to `StartAzureAdAppSetupReply`
- `syslogExportRuleV96` input field added to `TestSyslogExportRuleInput`
- `userNote` input field added to `UnconfigureSapHanaRestoreInput`
- `userNote` input field added to `UpdateBackupTriggerForWorkloadsInput`
- `snmpConfigV96` input field added to `UpdateSnmpConfigInput`
- `syslogSettingsV96` input field added to `UpdateSyslogExportRuleInput`
- `updatePropertiesV96` input field added to `UpdateVcenterInput`
- `specificFeatureInput` input field added to `UpgradeAzureCloudAccountFeatureInput`
- Type for argument input on field `Mutation.vsphereVmRefreshAgent` changed from `VsphereVmRefreshAgentInput`! to `VmRefreshAgentInput`!
- Type for argument input on field `Mutation.vsphereVmUnregisterAgent` changed from `VsphereVmUnregisterAgentInput`! to `VmUnregisterAgentInput`!
- Type for argument input on field `Mutation.vsphereVmUpdateAgentCertificate` changed from `VsphereVmUpdateAgentCertificateInput`! to `VmUpdateAgentCertificateInput`!
- Input field `isObjectLevelAnalysis` of type `Boolean` with default value false was added to input object type `BrowseDirectoryFiltersInput`
- Input field `pvcsToMount` of type [String!] with default value [] was added to input object type `K8sVmMountParametersInput`
- Enum value ClusterSubStatus.INITIALIZING_REPORTS was deprecated with reason INITIALIZING_REPORTS is deprecated.
- Input field `orgs` of type [String!] was added to input object type `TprPolicyFilterInput`

## December 15, 2025

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument shouldExcludeCdmSnapshotRetentionInfo: Boolean added to field `Query.snapshotOfASnappableConnection`
- Argument shouldExcludeCdmSnapshotRetentionInfo: Boolean added to field `Query.snapshotOfSnappablesConnection`
- Argument severityFilter: [MatchSeverity!] added to field `Query.threatMonitoringMatchedObjects`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `SANDBOX` enum value added to enum `AccountType`
- `HIGH_AVAILABILITY_POLICY` enum value added to enum `EventObjectType`
- `REMEDIATION_ACTIONS_LOG_CSV` enum value added to enum `FileTypeEnumType`
- `REMEDIATION_PERMISSIONS_CSV` enum value added to enum `FileTypeEnumType`
- `PROXMOX` enum value added to enum `InventoryCard`
- `GITHUB_OBJECT_TYPE` enum value added to enum `SlaObjectType`
??? note "68 types added"

    - `AcknowledgeClusterNotificationInput`
    - `AcknowledgeClusterNotificationReply`
    - `AnalyzeO365MvbInput`
    - `AnalyzeO365MvbReply`
    - `ApiTypeUsage`
    - `ApiUsageInfo`
    - `AtlassianSite`
    - `ClusterEncryptionInfo`
    - `ClusterEncryptionInfoConnection`
    - `ClusterEncryptionInfoEdge`
    - `ClusterEncryptionStatusFilter`
    - `ClusterEncryptionType`
    - `ClusterKeyProtection`
    - `ClusterKeyRotation`
    - `ClusterKeyRotationState`
    - `ClusterNotificationType`
    - `ConnectionStatus`
    - `CreateK8sVMExportJobInput`
    - `DomainMapping`
    - `DomainMappingEntry`
    - `Dynamics365Organization`
    - `EntraIdCrossTenantRecoveryConfig`
    - `ExchangeAnalysisResult`
    - `GetRecoveryAnalysisResultReq`
    - `GetRecoveryAnalysisResultResp`
    - `GoogleWorkspaceOrg`
    - `K8sVMExportParametersInput`
    - `MatchSeverity`
    - `O365MvbWorkloadType`
    - `OnedriveAnalysisResult`
    - `PvcStorageClassMappingEntry`
    - `PvcStorageClassMappingInput`
    - `RdsInstanceClassBatchResult`
    - `RdsInstanceClassRequest`
    - `RecoveryAnalysisMetadata`
    - `RecoveryAnalysisSummary`
    - `RecoveryTargetFilter`
    - `RscKeyRotationRequest`
    - `SMBTrustedDomainToUsersMapInput`
    - `SaasAppApiType`
    - `SaasAppType`
    - `SaasAppsOrgInfo`
    - `SaasAppsOrgSizeInfo`
    - `SaasAppsOrgStorageLocations`
    - `SaasAppsOrganization`
    - `SaasAppsOrganizationConnection`
    - `SaasAppsOrganizationEdge`
    - `SaasAppsStorageLocation`
    - `SaasConnectionStatus`
    - `SaasEnvironmentType`
    - `SaasOrgType`
    - `SaasOrganizationStatus`
    - `SaasRbacHierarchyNode`
    - `SalesforceObject`
    - `SalesforceObjectConnection`
    - `SalesforceObjectEdge`
    - `SalesforceOrganization`
    - `SalesforceOrganizationApiLimits`
    - `SharepointAnalysisResult`
    - `StorageClassMappingEntry`
    - `StorageClassMappingInput`
    - `StorageMappingInput`
    - `SubnetAzConfigInput`
    - `TakeSaasOnDemandSnapshotInput`
    - `UserRecoveryAnalysis`
    - `VsphereVmRefreshAgentInput`
    - `VsphereVmUnregisterAgentInput`
    - `VsphereVmUpdateAgentCertificateInput`

- `userNote` input field added to `AssignSlaToMongoDbCollectionInput`
- `userNote` input field added to `CreateOnDemandMongoDatabaseSnapshotInput`
- `userNote` input field added to `CreateOpsManagerManagedSourceOnDemandSnapshotInput`
- `userNote` input field added to `DeleteMongoSourceInput`
- `isRubrikManaged` input field added to `GlobalCertificatesQueryInput`
- `objectCount` field added to `HaPolicy`
- `storageMapping` input field added to `K8sExportParametersInput`
- `storageMapping` input field added to `K8sRestoreParametersInput`
- `lastResetReason` field added to `ManagedVolume`
??? note "7 fields added to `Mutation`"

    - `acknowledgeClusterNotification`
    - `analyzeO365Mvb`
    - `exportK8sVirtualMachineSnapshot`
    - `takeSaasOnDemandSnapshot`
    - `vsphereVmRefreshAgent`
    - `vsphereVmUnregisterAgent`
    - `vsphereVmUpdateAgentCertificate`

- `shouldAllowDuplicateSystemsWithSameIp` input field added to `NasSystemRegisterInput`
- `path` field added to `O365OnedriveFile`
- `path` field added to `O365OnedriveFolder`
- `userNote` input field added to `PatchMongoSourceInput`
- `userNote` input field added to `PatchOpsManagerManagedMongoSourceInput`
??? note "5 fields added to `Query`"

    - `batchSupportedAwsRdsDatabaseInstanceClasses`
    - `clusterEncryptionInfo`
    - `queryO365RecoveryAnalysisResult`
    - `saasAppOrganizations`
    - `salesforceObjects`

- `userNote` input field added to `RecoverMongoSourceInput`
- `userNote` input field added to `RecoverOpsManagerManagedMongoSourceInput`
- `ctrConfig` input field added to `RestoreAzureAdObjectsWithPasswordsInput`
- `allowTrustedDomain` field added to `SmbDomainDetail`
- `severity` field added to `ThreatMonitoringMatchedObject`
- `anomalyAnalysisLocationId` field added to `WorkloadAnomaly`
- `anomalyAnalysisLocationName` field added to `WorkloadAnomaly`
- Input field `subnetAzConfigs` of type [SubnetAzConfigInput!] with default value [] was added to input object type `AwsVmConfig`
- Input field `subnetAzConfigs` of type [SubnetAzConfigInput!] with default value [] was added to input object type `AzureVmConfig`
- Input field `isAzResilient` of type `Boolean` with default value false was added to input object type `CreateAwsClusterInput`
- Input field `isAzResilient` of type `Boolean` with default value false was added to input object type `CreateAzureClusterInput`
- Input field `subnetAzConfigs` of type [SubnetAzConfigInput!] with default value [] was added to input object type `GcpVmConfigInput`
- Input field `smbTrustedDomainsToUsers` of type [SMBTrustedDomainToUsersMapInput!] with default value [] was added to input object type `ManagedVolumeExportRequestInput`
- Input field `smbTrustedDomainsToUsers` of type [SMBTrustedDomainToUsersMapInput!] with default value [] was added to input object type `ManagedVolumeSlaExportRequestInput`
- Field `path` was added to interface O365OnedriveObject
- Type backupJobsStats was added

## December 08, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `userNote` input field added to `DeleteDb2DatabaseInput`
- `userNote` input field added to `DeleteDb2InstanceInput`
- Input field `account` was removed from input object type `ConfirmPartUploadInput`
- Input field `account` was removed from input object type `GeneratePresignedUrlForDownloadInput`
- Input field `account` was removed from input object type `GeneratePresignedUrlForPartUploadInput`
- Input field `account` was removed from input object type `InitializeUploadSessionInput`
- Input field `account` was removed from input object type `ListAllUploadRecordsInput`
- Argument organizationId: String! was removed from field `Query.isSfdcReachable`
- Input field `account` was removed from input object type `RemoveUploadRecordInput`
- Input field `UpgradeAzureCloudAccountInput.azureSubscriptionRubrikIds` changed type from [UUID!]! to [UUID!]

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument archivalLocationId: String added to field `Query.allSnapshotsClosestToPointInTime`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "21 enum values added to enum `ActivityObjectTypeEnum`"

    - `GITHUB_ORGANIZATION`
    - `GITHUB_REPOSITORY`
    - `PRINCIPAL_DOMAIN_DNS`
    - `PRINCIPAL_INFRASTRUCTURE_UPDATE`
    - `PRINCIPAL_INTER_SITE_TRANSPORT`
    - `PRINCIPAL_INTER_SITE_TRANSPORT_CONTAINER`
    - `PRINCIPAL_LICENSING_SITE_SETTINGS`
    - `PRINCIPAL_MSDS_QUOTA_CONTAINER`
    - `PRINCIPAL_MSDS_QUOTA_CONTROL`
    - `PRINCIPAL_NTDS_SITE_SETTINGS`
    - `PRINCIPAL_PASSWORD_SETTINGS`
    - `PRINCIPAL_PASSWORD_SETTINGS_CONTAINER`
    - `PRINCIPAL_RID_MANAGER`
    - `PRINCIPAL_SERVER`
    - `PRINCIPAL_SERVERS_CONTAINER`
    - `PRINCIPAL_SITE`
    - `PRINCIPAL_SITE_LINK`
    - `PRINCIPAL_SITE_LINK_BRIDGE`
    - `PRINCIPAL_SUBNET`
    - `PRINCIPAL_SUBNET_CONTAINER`
    - `PRINCIPAL_TRUSTED_DOMAIN`

- `IDENTITY_ACTIVITY` enum value added to enum `ActivityTypeEnum`
??? note "3 enum values added to enum `AuditObjectType`"

    - `AGENT_OPERATIONS_MODEL_ROUTER`
    - `GITHUB_ORGANIZATION`
    - `GITHUB_REPOSITORY`

- `IDENTITY_ACTIVITY` enum value added to enum `AuditType`
- `THREAT_MONITORING_MATCHES` enum value added to enum `DataViewTypeEnum`
??? note "21 enum values added to enum `EventObjectType`"

    - `GITHUB_ORGANIZATION`
    - `GITHUB_REPOSITORY`
    - `PRINCIPAL_DOMAIN_DNS`
    - `PRINCIPAL_INFRASTRUCTURE_UPDATE`
    - `PRINCIPAL_INTER_SITE_TRANSPORT`
    - `PRINCIPAL_INTER_SITE_TRANSPORT_CONTAINER`
    - `PRINCIPAL_LICENSING_SITE_SETTINGS`
    - `PRINCIPAL_MSDS_QUOTA_CONTAINER`
    - `PRINCIPAL_MSDS_QUOTA_CONTROL`
    - `PRINCIPAL_NTDS_SITE_SETTINGS`
    - `PRINCIPAL_PASSWORD_SETTINGS`
    - `PRINCIPAL_PASSWORD_SETTINGS_CONTAINER`
    - `PRINCIPAL_RID_MANAGER`
    - `PRINCIPAL_SERVER`
    - `PRINCIPAL_SERVERS_CONTAINER`
    - `PRINCIPAL_SITE`
    - `PRINCIPAL_SITE_LINK`
    - `PRINCIPAL_SITE_LINK_BRIDGE`
    - `PRINCIPAL_SUBNET`
    - `PRINCIPAL_SUBNET_CONTAINER`
    - `PRINCIPAL_TRUSTED_DOMAIN`

- `IDENTITY_ACTIVITY` enum value added to enum `EventType`
- `EXCHANGE_SERVER_BY_HOST_NAME` enum value added to enum `HierarchyFilterField`
- `JSON_STRING_ARRAY` enum value added to enum `MetadataKey`
- `THREAT_MONITORING_THREAT_DETECTION_REPORT` enum value added to enum `PolarisReportViewType`
??? note "19 enum values added to enum `PrincipalRiskySummaryPrincipalType`"

    - `DOMAIN_DNS`
    - `INFRASTRUCTURE_UPDATE`
    - `INTER_SITE_TRANSPORT`
    - `INTER_SITE_TRANSPORT_CONTAINER`
    - `LICENSING_SITE_SETTINGS`
    - `MSDS_QUOTA_CONTAINER`
    - `MSDS_QUOTA_CONTROL`
    - `NTDS_SITE_SETTINGS`
    - `PASSWORD_SETTINGS`
    - `PASSWORD_SETTINGS_CONTAINER`
    - `RID_MANAGER`
    - `SERVER`
    - `SERVERS_CONTAINER`
    - `SITE`
    - `SITE_LINK`
    - `SITE_LINK_BRIDGE`
    - `SUBNET`
    - `SUBNET_CONTAINER`
    - `TRUSTED_DOMAIN`

- `AGENT_OPERATIONS_MODEL_ROUTER` enum value added to enum `UserAuditObjectTypeEnum`
- `IDENTITY_ACTIVITY` enum value added to enum `UserAuditTypeEnum`
??? note "3 fields added to `ActiveDirectoryAppMetadata`"

    - `diskLayoutDetailsOpt`
    - `osDetailsOpt`
    - `rubrikBackupServiceDataDirPath`

??? note "11 types added"

    - `AddGcpCloudAccountManualAuthProjectInput`
    - `AddGcpCloudAccountManualAuthProjectReply`
    - `HotFixDetail`
    - `LockCyberRecoveryInput`
    - `OsDetails`
    - `SubscriptionIdWithFeaturesToUpgradeInput`
    - `ValidateRdsExportExocomputePortReply`
    - `ValidateRdsExportExocomputePortReq`
    - `WindowsDiskInfo`
    - `WindowsDiskLayoutDetails`
    - `WindowsVolumeInfo`

- `authorizedOperations` field added to `AuthorizedOps`
- `exocomputeEligibleAuthServerRegions` field added to `AwsExocomputeConfig`
- `retentionLockModeAcrossLocations` field added to `CdmSnapshot`
- `subnetId` input field added to `CheckAwsMarketplaceSubscriptionReq`
- `userNote` input field added to `ConfigureDb2RestoreInput`
- `userNote` input field added to `CreateOnDemandDb2BackupInput`
- `userNote` input field added to `DownloadDb2SnapshotInput`
- `userNote` input field added to `DownloadDb2SnapshotV2Input`
- `userNote` input field added to `DownloadDb2SnapshotsForPointInTimeRecoveryInput`
- `shouldOverrideClusterWideBlocklistedFilesystemPaths` field added to `FilesetTemplate`
- `templateBlocklistedFilesystemPaths` field added to `FilesetTemplate`
- `credentialsManagedBy` field added to `GcpCloudAccountProject`
- `credentialsManagedBy` field added to `GcpCloudAccountProjectForOauth`
- `isExocomputeConfigured` field added to `GcpCloudSqlInstance`
- `isExocomputeConfigured` field added to `GcpNativeDisk`
- `isExocomputeConfigured` field added to `GcpNativeGceInstance`
- `credentialsManagedBy` field added to `GcpProject`
- `anomalyAnalysisLocationId` field added to `GetAnomalyDetailsReply`
- `anomalyAnalysisLocationName` field added to `GetAnomalyDetailsReply`
- `addGcpCloudAccountManualAuthProject` field added to `Mutation`
- `lockCyberRecovery` field added to `Mutation`
- `userNote` input field added to `PatchDb2DatabaseInput`
- `userNote` input field added to `PatchDb2InstanceInput`
- `isRansomwareInvestigatedSnapshot` field added to `PolarisSnapshot`
- `retentionLockModeAcrossLocations` field added to `PolarisSnapshot`
- `allSnapshotsByIds` field added to `Query`
- `validateRdsExportExocomputePort` field added to `Query`
- `isSensitiveDataDiscoverySupported` field added to `WorkloadAnomaly`
- Input field `archivalLocationId` of type [String!] was added to input object type `AnomalyResultFilterInput`
- Field `AuthorizedOps`.operations is deprecated
- Input field `ids` of type [UUID!] was added to input object type `HaPolicyFilter`
- Field `Mutation`.gcpCloudAccountAddManualAuthProject is deprecated
- Input field `subscriptionIdsWithFeaturesToUpgrade` of type [SubscriptionIdWithFeaturesToUpgradeInput!] was added to input object type `UpgradeAzureCloudAccountInput`

## December 01, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `DeleteSnapshotsInput` type removed
- `DeleteSnapshotsOfObjectsInput` type removed
- `deleteSnapshots` field removed from `Mutation`
- `deleteSnapshotsOfObjects` field removed from `Mutation`
- Input field `account` was removed from input object type `CompleteUploadSessionInput`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- CloudDirectNasBucket object implements HierarchySnappable interface
- CloudDirectNasShare object implements HierarchySnappable interface
- Argument sortBy: RcvBliMigrationDetailsSortByField added to field `Query.rcvAzureBliMigrationDetails`
- Argument sortOrder: SortOrder added to field `Query.rcvAzureBliMigrationDetails`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "6 enum values added to enum `ActivityObjectTypeEnum`"

    - `AWS_NATIVE_REGION`
    - `PRINCIPAL_ATTRIBUTE_SCHEMA`
    - `PRINCIPAL_CLASS_SCHEMA`
    - `PRINCIPAL_FOREIGN_SECURITY_PRINCIPAL`
    - `PRINCIPAL_PRINT_QUEUE`
    - `PRINCIPAL_VOLUME`

??? note "4 enum values added to enum `AuthorizedOperation`"

    - `DEACTIVATE_OTHERS_PERSONAL_ACCESS_TOKEN`
    - `MANAGE_OWN_PERSONAL_ACCESS_TOKEN`
    - `RENEW_CERTIFICATE`
    - `VIEW_PERSONAL_ACCESS_TOKENS`

- `OBJECT_CAPACITY` enum value added to enum `DataViewTypeEnum`
??? note "6 enum values added to enum `EventObjectType`"

    - `AWS_NATIVE_REGION`
    - `PRINCIPAL_ATTRIBUTE_SCHEMA`
    - `PRINCIPAL_CLASS_SCHEMA`
    - `PRINCIPAL_FOREIGN_SECURITY_PRINCIPAL`
    - `PRINCIPAL_PRINT_QUEUE`
    - `PRINCIPAL_VOLUME`

- `GCP_ARTIFACT_REGISTRY_CONNECTIVITY` enum value added to enum `ExoHealthCheckType`
- `ENTRA_ID_RESTORE_SUMMARY` enum value added to enum `FileTypeEnumType`
- `HA_POLICY_ID` enum value added to enum `GlobalSlaQueryFilterInputField`
- `GITHUB_ORGANIZATION` enum value added to enum `HierarchyObjectTypeEnum`
- `GITHUB_REPOSITORY` enum value added to enum `HierarchyObjectTypeEnum`
- `GITHUB_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `GITHUB_ORGANIZATION` enum value added to enum `ManagedObjectType`
- `GITHUB_REPOSITORY` enum value added to enum `ManagedObjectType`
- `GITHUB_REPOSITORY` enum value added to enum `ObjectTypeEnum`
- `PROXMOX_VIRTUAL_MACHINE` enum value added to enum `ObjectTypeEnum`
??? note "4 enum values added to enum `Operation`"

    - `DEACTIVATE_OTHERS_PERSONAL_ACCESS_TOKEN`
    - `MANAGE_OWN_PERSONAL_ACCESS_TOKEN`
    - `RENEW_CERTIFICATE`
    - `VIEW_PERSONAL_ACCESS_TOKENS`

??? note "5 enum values added to enum `PrincipalRiskySummaryPrincipalType`"

    - `ATTRIBUTE_SCHEMA`
    - `CLASS_SCHEMA`
    - `FOREIGN_SECURITY_PRINCIPAL`
    - `PRINT_QUEUE`
    - `VOLUME`

- `CODEBASE_RECOVERY` enum value added to enum `ProductName`
- `OKTA` enum value added to enum `ProductName`
- `PAT` enum value added to enum `UserDomain`
- `PAT` enum value added to enum `UserDomainEnum`
- `authServerRegion` field added to `AwsCustomerManagedExocomputeConfig`
- `awsRegionSelector` input field added to `AwsExocomputeConfigInput`
- `optionalConfig` input field added to `AwsExocomputeConfigInput`
- `authServerRegion` field added to `AwsExocomputeGetConfigResponse`
??? note "42 types added"

    - `AwsExocomputeOptionalConfigInRegion`
    - `AwsExocomputeOptionalConfigInRegionInput`
    - `AwsRegionSelectorInput`
    - `BulkGenerateFilesetBackupReportInput`
    - `BulkGenerateFilesetBackupReportReply`
    - `CrowdStrikeIngestionStatus`
    - `DayOfWeekPatternInput`
    - `DayOfWeekPatternSpec`
    - `EksClusterAccessType`
    - `EncryptionType`
    - `IdentityDataLocationEncryptionInfo`
    - `IdentityDataLocationEncryptionInfoConnection`
    - `IdentityDataLocationEncryptionInfoEdge`
    - `IdentityDataLocationSortByField`
    - `IdentityDataLocationSortField`
    - `IdentityDataLocationsFilter`
    - `IdentityWorkloadType`
    - `KubernetesStorageClass`
    - `MonthlyDaySpec`
    - `MonthlyDaySpecDayOfWeek`
    - `MonthlyDaySpecDayOfWeekPatternInput`
    - `MonthlyDaySpecInput`
    - `MonthlyDaySpecSpecInput`
    - `MonthlyDaySpecSpecificDate`
    - `MonthlyDaySpecSpecificDateInput`
    - `MonthlyDaySpecification`
    - `OrgSegregatedConsumption`
    - `RcvBliMigrationDetailsSortByField`
    - `SegregatedFETBConsumption`
    - `SensitiveDataDiscoveryScope`
    - `SnapshotProperties`
    - `SpecificDateInput`
    - `SpecificDateSpec`
    - `StartRecoverAzureNativeStorageAccountJobInput`
    - `ThreatHuntCloudDirectCluster`
    - `ThreatHuntCloudDirectClusterConnection`
    - `ThreatHuntCloudDirectClusterEdge`
    - `ValidateScriptOutputForManualPermissionValidationReply`
    - `ValidateScriptOutputForManualPermissionValidationReq`
    - `WeekOrdinal`
    - `WeeklyDaySpec`
    - `WeeklyDaySpecInput`

- `hasCloudDiscovery` field added to `AwsFeatureConfig`
- `authServerRegion` field added to `AwsRscManagedExocomputeConfig`
- `optionalConfig` field added to `AwsRscManagedExocomputeConfig`
- `exocomputeMappableRegions` field added to `AzureApplicationCloudAccountToExocomputeConfig`
- `hasCloudDiscovery` field added to `CloudAccountWithExocomputeMapping`
- `gcpProjectDetails` field added to `GcpCloudSqlInstance`
- `gcpProjectDetails` field added to `GcpNativeDisk`
- `gcpProjectDetails` field added to `GcpNativeGceInstance`
- `storageClasses` field added to `KubernetesCluster`
- `daysOfMonth` field added to `MonthlySnapshotSchedule`
??? note "3 fields added to `Mutation`"

    - `bulkGenerateFilesetBackupReport`
    - `createOnDemandMongoDatabaseBackupV2`
    - `startRecoverAzureNativeStorageAccountJob`

- `orgSegregatedConsumption` field added to `O365Consumption`
??? note "4 fields added to `Query`"

    - `cloudDirectClusterLambdaConfig`
    - `crowdStrikeIngestionStatus`
    - `identityDataLocationsEncryptionInfo`
    - `validateScriptOutputForManualPermissionValidation`

- `searchByLocationName` input field added to `RcvBliMigrationFilter`
- `nonPolicySnapshotsCount` field added to `UnmanagedObjectDetail`
- `zipPassword` input field added to `VolumeGroupDownloadFilesJobConfigInput`
- `snapshotProperties` field added to `VsphereVmRecoveryRangeStatusResp`
- `daysOfWeek` field added to `WeeklySnapshotSchedule`
- Input field `sensitiveDataDiscoveryScope` of type `SensitiveDataDiscoveryScope` with default value SENSITIVE_DATA_DISCOVERY_SCOPE_ALL_FILES was added to input object type `BrowseDirectoryFiltersInput`
- Input field `daysOfMonth` of type [MonthlyDaySpecInput!] with default value [] was added to input object type `MonthlySnapshotScheduleInput`
- Input field `version` of type `String` with default value "" was added to input object type `NodeRegistrationConfigsInput`
- Input field `daysOfWeek` of type [WeeklyDaySpecInput!] with default value [] was added to input object type `WeeklySnapshotScheduleInput`
- Field `authServerRegion` was added to interface AwsExocomputeGetConfigurationResponse
- Field `GcpCloudSqlInstance`.gcpNativeProjectDetails is deprecated
- Field `GcpNativeDisk`.gcpNativeProjectDetails is deprecated
- Field `GcpNativeGceInstance`.gcpNativeProjectDetails is deprecated
- Enum value InventorySubHierarchyRootEnum.PHYSICAL_HOST_ROOT deprecation reason changed from `No` longer in use. to `This` root is no longer in use.
- Field `Mutation`.createOnDemandMongoDatabaseBackup is deprecated
- Field `Query`.azureExocomputeNetworkSetupTemplate is deprecated
- Field `TprRulesMap`.dataManagementByObjectWorkloads is deprecated

## November 17, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "8 types removed"

    - `AwsCloudComputeSettingFilterField`
    - `AwsCloudComputeSettingFilterInput`
    - `AwsCloudComputeSettingQuerySortByField`
    - `ClusterInfCidrsInput`
    - `CreateAwsComputeSettingInput`
    - `DeleteAwsComputeSettingInput`
    - `InterfaceCidrInput`
    - `UpdateAwsComputeSettingInput`

??? note "3 enum values removed from enum `FailoverGroupStatus`"

    - `FAILOVER_GROUP_STATUS_ERROR`
    - `FAILOVER_GROUP_STATUS_OK`
    - `FAILOVER_GROUP_STATUS_WARNING`


### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `createAwsComputeSetting` (deprecated) was removed from object type `Mutation`
- Field `deleteAwsComputeSetting` (deprecated) was removed from object type `Mutation`
- Field `updateAwsComputeSetting` (deprecated) was removed from object type `Mutation`
- Field `allAwsComputeSettings` (deprecated) was removed from object type `Query`
- Field `allTargets` (deprecated) was removed from object type `Query`
- Field `awsComputeSettings` (deprecated) was removed from object type `Query`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument sensitiveDataDiscoveryFilters: SensitiveDataDiscoveryFiltersInput added to field `Query.snapshotFilesDeltaV2`
- Argument sort: FileResultSortInput added to field `Query.snapshotFilesDeltaV2`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "4 enum values added to enum `ActivityObjectTypeEnum`"

    - `PROXMOX_CLUSTER`
    - `PROXMOX_ENVIRONMENT`
    - `PROXMOX_NODE`
    - `PROXMOX_VIRTUAL_MACHINE`

- `FLASHARRAY` enum value added to enum `CloudDirectNasVendorType`
- `SCHEDULED_REPORTS_COUNT` enum value added to enum `CustomReportSortByField`
- `IDENTITY_ACTIVITY` enum value added to enum `DataViewTypeEnum`
??? note "4 enum values added to enum `EventObjectType`"

    - `PROXMOX_CLUSTER`
    - `PROXMOX_ENVIRONMENT`
    - `PROXMOX_NODE`
    - `PROXMOX_VIRTUAL_MACHINE`

??? note "7 enum values added to enum `FailoverGroupStatus`"

    - `FAILOVER_GROUP_STATUS_FAILBACK_COMPLETED`
    - `FAILOVER_GROUP_STATUS_FAILBACK_IN_PROGRESS`
    - `FAILOVER_GROUP_STATUS_FAILOVER_COMPLETED`
    - `FAILOVER_GROUP_STATUS_FAILOVER_FAILED`
    - `FAILOVER_GROUP_STATUS_NO_SLA_DOMAIN_ASSIGNED`
    - `FAILOVER_GROUP_STATUS_PARTIAL_FAILOVER`
    - `FAILOVER_GROUP_STATUS_READY_TO_FAILOVER`

- `SNAPSHOT_RESULTS_CSV` enum value added to enum `FileTypeEnumType`
??? note "4 enum values added to enum `HierarchyObjectTypeEnum`"

    - `PROXMOX_CLUSTER`
    - `PROXMOX_ENVIRONMENT`
    - `PROXMOX_NODE`
    - `PROXMOX_VIRTUAL_MACHINE`

- `PROXMOX_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `K8S_VM_MOUNT` enum value added to enum `JobType`
- `K8S_VM_UNMOUNT` enum value added to enum `JobType`
??? note "4 enum values added to enum `ManagedObjectType`"

    - `PROXMOX_CLUSTER`
    - `PROXMOX_ENVIRONMENT`
    - `PROXMOX_NODE`
    - `PROXMOX_VIRTUAL_MACHINE`

- `IDENTITY_ACTIVITY_REPORT` enum value added to enum `PolarisReportViewType`
- `PROXMOX_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `NO_ERROR` enum value added to enum `UpgradePackageUploadErrorCode`
??? note "24 types added"

    - `ArchivalEntity`
    - `ArchivalEntityConnection`
    - `ArchivalEntityEdge`
    - `ArchivalEntityFilterInput`
    - `ArchivalEntityQueryFilterField`
    - `ArchivalEntityQuerySortByField`
    - `ArchivalEntityTarget`
    - `ArchivalEntityTargetMapping`
    - `ArchivalEntityUseCaseType`
    - `FailoverGroupArchivalLocation`
    - `FailoverGroupArchivalLocationConnection`
    - `FailoverGroupArchivalLocationEdge`
    - `FailoverGroupArchivalLocationFilter`
    - `FailoverGroupHost`
    - `FailoverGroupHostConnection`
    - `FailoverGroupHostEdge`
    - `FailoverGroupHostFilter`
    - `FailoverGroupObjectStatus`
    - `FailoverGroupWorkload`
    - `FailoverGroupWorkloadConnection`
    - `FailoverGroupWorkloadEdge`
    - `FailoverGroupWorkloadFilter`
    - `FlexmotionWorkloadType`
    - `SensitiveDataDiscoveryFiltersInput`

- `exocomputeMappableRegions` field added to `AwsFeatureConfig`
- `deviceId` field added to `AzureAdBitLockerKey`
- `deviceId` field added to `AzureAdDevice`
- `deviceId` field added to `AzureAdLocalAdminPassword`
- `exocomputeMappableRegions` field added to `AzureSubscriptionWithExoConfigs`
- `exocomputeMappableRegions` field added to `CloudAccountWithExocomputeMapping`
- `onDemandSnapshots` field added to `CloudDirectNasBucket`
- `onDemandSnapshots` field added to `CloudDirectNasShare`
- `rsaKey` input field added to `CreateCloudNativeRcvAzureStorageSettingInput`
- `crowdstrikeTenantUrl` field added to `CrowdStrikeIntegrationConfig`
- `crowdstrikeTenantUrl` input field added to `CrowdStrikeIntegrationConfigInput`
- `scheduledReportsCount` field added to `CustomReportInfo`
- `allTags` field added to `DuplicatedVm`
- `nadName` field added to `KubernetesCluster`
- `nadNamespace` field added to `KubernetesCluster`
??? note "4 fields added to `Query`"

    - `archivalEntities`
    - `failoverGroupArchivalLocations`
    - `failoverGroupHosts`
    - `failoverGroupWorkloads`

- `analyzerGroupResults` field added to `SnapshotFileDelta`
- `sensitiveHits` field added to `SnapshotFileDelta`
- `analyzerGroupResults` field added to `SnapshotFileDeltaV2`
- `sensitiveHits` field added to `SnapshotFileDeltaV2`
- `isSensitiveDataDiscoverySupported` field added to `SnapshotFileDeltaV2Connection`
- `onDemandSnapshots` field added to `TotalSnapshotsForCloudDirectObjectReply`
- Enum value DataViewTypeEnum.BACKUP_COMPLIANCE was deprecated with reason Use LATEST_GLOBAL_OBJECTS instead.
- Enum value DataViewTypeEnum.INDEXING was deprecated with reason Use LATEST_GLOBAL_OBJECTS instead.
- Enum value DataViewTypeEnum.OBJECT_AUDIT_DETAIL was deprecated with reason Use OBJECT_PROTECTION_AUDIT_DETAIL instead.
- Enum value DataViewTypeEnum.OBJECT_AUDIT_LIST was deprecated with reason Use OBJECT_PROTECTION_AUDIT_LIST instead.
- Enum value DataViewTypeEnum.SLA_AUDIT_DETAIL was deprecated with reason Use SLA_AUDIT_DETAIL_NG instead.
- Enum value DataViewTypeEnum.SLA_AUDIT_LIST was deprecated with reason Use SLA_AUDIT_LIST_NG instead.
- Enum value DataViewTypeEnum.SLA_COMPLIANCE was deprecated with reason Use LATEST_GLOBAL_OBJECTS instead.

## November 10, 2025

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument workloadLevelHierarchy: WorkloadLevelHierarchy added to field `AwsNativeAccount.awsRegions`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `GITHUB_REPOSITORY_PROTECTION` enum value added to enum `CloudAccountFeature`
- `IS_HA_SLA` enum value added to enum `GlobalSlaQueryFilterInputField`
- `GOOGLE_WORKSPACE_USER_MAILBOX_ORG_UNIT` enum value added to enum `HierarchyFilterField`
- `VMWARE_VM_RBS_AGENT_STATUS` enum value added to enum `HierarchyFilterField`
- `networkInterfaceSetting` input field added to `ActiveDirectoryRestoreConfigInput`
??? note "19 types added"

    - `AddIpWhitelistEntriesInput`
    - `ClusterDiskMode`
    - `ClusterRaidStatus`
    - `ClusterRaidType`
    - `DeleteIpWhitelistEntriesInput`
    - `IpEntrySource`
    - `IpInfoConnection`
    - `IpInfoEdge`
    - `IpInfoInput`
    - `IpWhitelistEntryFilterInput`
    - `IpWhitelistSettings`
    - `MongoNodeType`
    - `NetworkInterfaceSetting`
    - `RcvMigrationUpdateStatus`
    - `SetIpWhitelistSettingInput`
    - `UemKmsSpecInput`
    - `UpdateDestinationRoleForRcvMigrationInput`
    - `UpdateDestinationRoleForRcvMigrationReply`
    - `UpdateIpWhitelistEntryInput`

- `nodeType` field added to `CdmMongoNode`
- `pendingSla` field added to `CloudDirectNasBucket`
- `pendingSla` field added to `CloudDirectNasExport`
- `pendingSla` field added to `CloudDirectNasNamespace`
- `pendingSla` field added to `CloudDirectNasShare`
- `pendingSla` field added to `CloudDirectNasSystem`
??? note "8 fields added to `ClusterDisk`"

    - `diskMode`
    - `hasIndicatorLed`
    - `manufacturer`
    - `model`
    - `raidError`
    - `raidRebuildingPercentage`
    - `raidStatus`
    - `raidType`

- `uemKmsSpec` input field added to `CompleteAzureAdAppSetupInput`
- `edition` field added to `GcpCloudSqlInstance`
- `haPolicy` field added to `GlobalSlaReply`
??? note "7 fields added to `Mutation`"

    - `addIpWhitelistEntries`
    - `deleteIpWhitelistEntries`
    - `recoverDb2DatabaseToEndOfBackup`
    - `recoverDb2DatabaseToPointInTime`
    - `setIpWhitelistSetting`
    - `updateDestinationRoleForRcvMigration`
    - `updateIpWhitelistEntry`

- `ipWhitelistEntries` field added to `Query`
- `ipWhitelistSettings` field added to `Query`
- `rcvTierOpt` input field added to `UpdateCloudNativeRcvAzureStorageSettingInput`
- Input field `includeInternalFeatures` of type `Boolean` with default value false was added to input object type `AwsCloudAccountWithFeaturesInput`
- Input field `includeInternalFeatures` of type `Boolean` with default value false was added to input object type `AwsCloudAccountsWithFeaturesInput`
- Field `pendingSla` was added to interface CloudDirectHierarchyObject
- Field `pendingSla` was added to interface CloudDirectNasNamespaceDescendantType
- Field `pendingSla` was added to interface CloudDirectNasNamespaceLogicalChildType
- Field `pendingSla` was added to interface CloudDirectNasSystemDescendantType
- Field `pendingSla` was added to interface CloudDirectNasSystemLogicalChildType
- Field `Column`.aggregate is deprecated
- Field `Column`.dimensional is deprecated
- Field `Column`.nullable is deprecated
- Field `Mutation`.setIpWhitelistEnabled is deprecated
- Field `Mutation`.updateIpWhitelist is deprecated
- Field `Query`.ipWhitelist is deprecated
- Field `Query`.recoverDb2DatabaseToEndOfBackup is deprecated
- Field `Query`.recoverDb2DatabaseToPointInTime is deprecated

## November 03, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "4 types removed"

    - `CertificateInfoInput`
    - `CloudNativeCertificateInfo`
    - `ListCertificateCloudAccountMappingsResp`
    - `UpdateCertificateCloudAccountMappingsInput`

- `updateCertificateCloudAccountMappings` field removed from `Mutation`
- `listCertificateCloudAccountMappings` field removed from `Query`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `MANAGE_CLASSIFICATION_SETTINGS` enum value added to enum `AuthorizedOperation`
- `MANAGE_RUBY` enum value added to enum `AuthorizedOperation`
- `DB2_DATABASE_HOST_LIST` enum value added to enum `HierarchySortByField`
- `CROWD_STRIKE` enum value added to enum `IntegrationType`
- `BYOK_GOV` enum value added to enum `O365AppType`
- `MANAGE_CLASSIFICATION_SETTINGS` enum value added to enum `Operation`
- `MANAGE_RUBY` enum value added to enum `Operation`
- `IS_MAINTAINED_OR_ON_DEMAND_WITH_SLA` enum value added to enum `SnapshotQueryFilterField`
- `MANAGE_SECURITY_SETTINGS` enum value added to enum `TprRule`
- `isComplianceImmutabilitySupported` field added to `CdmManagedAwsTarget`
- `isComplianceImmutabilitySupported` field added to `CdmManagedAzureTarget`
- `isComplianceImmutabilitySupported` field added to `CdmManagedDcaTarget`
- `isComplianceImmutabilitySupported` field added to `CdmManagedGcpTarget`
- `isComplianceImmutabilitySupported` field added to `CdmManagedGlacierTarget`
- `isComplianceImmutabilitySupported` field added to `CdmManagedLckTarget`
- `isComplianceImmutabilitySupported` field added to `CdmManagedNfsTarget`
- `isComplianceImmutabilitySupported` field added to `CdmManagedS3CompatibleTarget`
- `isComplianceImmutabilitySupported` field added to `CdmManagedTapeTarget`
- `isComplianceImmutabilitySupported` field added to `CdmTarget`
- `rcvTier` input field added to `CreateCloudNativeRcvAzureStorageSettingInput`
??? note "18 types added"

    - `CrowdStrikeIntegrationConfig`
    - `CrowdStrikeIntegrationConfigInput`
    - `DataMigratorSpecificInfoOneof`
    - `DatasyncMigrationInfo`
    - `FailoverGroupStatus`
    - `GetOrCreateByokAzureAppReply`
    - `HaPolicy`
    - `HaPolicyConnection`
    - `HaPolicyEdge`
    - `HaPolicyFilter`
    - `PerLocationMigrationInfo`
    - `RecoveryRangeStatus`
    - `TakeOnDemandSnapshotSyncInput`
    - `TakeOnDemandSnapshotSyncReply`
    - `VsphereVmRecoveryRangeStatus`
    - `VsphereVmRecoveryRangeStatusReq`
    - `VsphereVmRecoveryRangeStatusResp`
    - `WorkloadSnapshotDetails`

- `hasIndicatorLed` field added to `DiskStatus`
- `raidRebuildingPercentage` field added to `DiskStatus`
- `osInstallationTypeOpt` field added to `HostDetail`
- `crowdStrike` field added to `IntegrationConfig`
- `crowdStrike` input field added to `IntegrationConfigInput`
- `getOrCreateByokAzureApp` field added to `Mutation`
- `takeOnDemandSnapshotSync` field added to `Mutation`
- `ratePerRmanChannelInMb` input field added to `OracleUpdateCommonInput`
??? note "3 fields added to `Query`"

    - `allRcvMigrationInfo`
    - `haPolicies`
    - `vsphereVmRecoveryRangeStatuses`

- `aclOnly` input field added to `RecoverCloudDirectMultiPathsInput`
- `aclOnly` input field added to `RecoverCloudDirectNasShareInput`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedAwsTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedAzureTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedDcaTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedGcpTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedGlacierTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedLckTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedNfsTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedRcsTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedRcvAwsTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedRcvGcpTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedS3CompatibleTarget`
- `isComplianceImmutabilitySupported` field added to `RubrikManagedTapeTargetType`
- `numSnapshotsWithPolicy` field added to `UnmanagedObjectDetail`
- Input field `failoverGroupId` of type `String` with default value "" was added to input object type `CreateGlobalSlaInput`
- Input field `mongoClientHosts` of type [MongoClientHostInput!] with default value [] was added to input object type `MongoSourcePatchRequestConfigInput`
- Input field `failoverGroupId` of type `String` with default value "" was added to input object type `UpdateGlobalSlaInput`
- Enum value CloudNativeTagRuleFilterFields.AWS_ACCOUNT was deprecated with reason USE CLOUD_NATIVE_ACCOUNT filter instead.
- Field `isComplianceImmutabilitySupported` was added to interface Target

## October 27, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `ArchivalParameters` type removed
- `OptionalHealthChecks` type removed
- `globalConfig` field removed from `AzureSubscriptionWithExoConfigs`
- Input field `SetGcpExocomputeConfigsInput.optionalHealthChecks` changed type from `OptionalHealthChecks` to `OptionalHealthChecksInput`
- Input field `AddAwsAuthenticationServerBasedCloudAccountInput.features` changed type from [CloudAccountFeature!]! to [CloudAccountFeature!]
- Input field `ArchivalHealthCheckParamsInput.name` changed type from `String`! to `String`
- Input field `CreateCloudNativeLabelRuleInput.label` changed type from `LabelType`! to `LabelType`
- Input field `CreateCloudNativeTagRuleInput.tag` changed type from `TagType`! to `TagType`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `THREAT_MONITORING_COMPLIANCE` enum value added to enum `DataViewTypeEnum`
- `SLA_WITH_REPLICATION` enum value added to enum `FileTypeEnumType`
- `VMWARE_HOST_SSH_ENABLED` enum value added to enum `HierarchyFilterField`
- `OBJECT_TYPE` enum value added to enum `HierarchySortByField`
- `THREAT_MONITORING_COMPLIANCE_REPORT` enum value added to enum `PolarisReportViewType`
- `PREMIUM` enum value added to enum `RcsTierEnumType`
- `PREMIUM` enum value added to enum `RcvTier`
- `roleChainingDetails` field added to `AwsNativeAccount`
- `globalRegionConfigs` field added to `AzureExocomputeConfigsInAccount`
- `globalRegionExocomputeConfigs` field added to `AzureSubscriptionWithExoConfigs`
??? note "14 types added"

    - `CloudNativeTagCondition`
    - `CloudNativeTagConditionOutput`
    - `CloudNativeTagPair`
    - `CloudNativeTagPairOutput`
    - `DeleteK8sVmMountInput`
    - `K8sVmMountParametersInput`
    - `Pagination`
    - `RecoverDb2DatabaseToEndOfBackupInput`
    - `RecoverDb2DatabaseToPointInTimeInput`
    - `RecoverToEndOfBackupDb2DbConfigInput`
    - `RecoverToPointInTimeDb2DbConfigInput`
    - `StartK8sVmMountJobInput`
    - `TotalSnapshotsForCloudDirectObjectReply`
    - `TotalSnapshotsForCloudDirectObjectReq`

- `tagConditions` field added to `CloudNativeTagRule`
- `labelConditions` input field added to `CreateCloudNativeLabelRuleInput`
- `tagConditions` input field added to `CreateCloudNativeTagRuleInput`
- `enabledPermissionGroups` field added to `GcpCloudAccountFeatureDetail`
- `projectManagedObjectId` field added to `GcpCloudAccountProject`
- `healthCheckStatus` field added to `GcpExocomputeConfig`
- `enabledPermissionGroups` field added to `GcpFeatureDetail`
- `projectManagedObjectId` field added to `GcpProject`
- `pagination` input field added to `GetPossibleSnapshotLocationsForObjectsInput`
- `hasNext` field added to `GetPossibleSnapshotLocationsForObjectsResp`
- `labelConditions` field added to `LabelRule`
- `deleteK8sVmMount` field added to `Mutation`
- `startK8sVmMountJob` field added to `Mutation`
??? note "4 fields added to `NasNamespace`"

    - `nfsDataAddresses`
    - `smbDataAddresses`
    - `userSelectedNfsInterfaces`
    - `userSelectedSmbInterfaces`

- `userSelectedInterfaces` field added to `NasShare`
- `userSelectedNfsInterfaces` field added to `NasSystem`
- `userSelectedSmbInterfaces` field added to `NasSystem`
??? note "3 fields added to `Query`"

    - `recoverDb2DatabaseToEndOfBackup`
    - `recoverDb2DatabaseToPointInTime`
    - `totalSnapshotsForCloudDirectObject`

- `dbName` field added to `RdsInstanceDetailsFromAws`
- `bliMigrationStatusType` field added to `RubrikManagedRcsTarget`
- `sshEnabled` field added to `VsphereHost`
- Input field `skipCloudNativeResourceDeletion` of type `Boolean` with default value false was added to input object type `DeleteTargetMappingInput`
- Input field `showHealthCheckStatus` of type `Boolean` with default value false was added to input object type `GcpGetExocomputeConfigsReq`
- Input field `featuresWithPermissionsGroups` of type [FeatureWithPermissionsGroups!] was added to input object type `AddAwsAuthenticationServerBasedCloudAccountInput`

## October 13, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `ClusterNode`.role changed type from `String`! to `ClusterNodeRole`!
- Field `ClusterNode`.subStatus changed type from `String` to `ClusterNodeSubStatus`
- Input field `AddAwsIamUserBasedCloudAccountInput.features` changed type from [CloudAccountFeature!]! to [CloudAccountFeature!]
- Field `AnalyzerGroup`.documentTypeIds changed type from [String!] to [String!]!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument awsNativeProtectionFeatures: [AwsNativeProtectionFeature!] added to field `AwsNativeAccount.isProtectable`
- Argument awsNativeProtectionFeatures: [AwsNativeProtectionFeature!] added to field `Query.awsNativeAccounts`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `GOOGLE_WORKSPACE_USER_MAILBOX` enum value added to enum `ActivityObjectTypeEnum`
- `GOOGLE_WORKSPACE_USER_MAILBOX` enum value added to enum `AuditObjectType`
- `SEND_LICENSE_NOTIFICATION` enum value added to enum `AuthorizedOperation`
??? note "3 enum values added to enum `AzureCloudAccountRegion`"

    - `CHILECENTRAL`
    - `INDONESIACENTRAL`
    - `MALAYSIAWEST`

??? note "3 enum values added to enum `AzureNativeRegion`"

    - `CHILE_CENTRAL`
    - `INDONESIA_CENTRAL`
    - `MALAYSIA_WEST`

??? note "3 enum values added to enum `AzureNativeRegionForReplication`"

    - `CHILE_CENTRAL`
    - `INDONESIA_CENTRAL`
    - `MALAYSIA_WEST`

- `CHILE_CENTRAL` enum value added to enum `AzureRegion`
- `GOOGLE_WORKSPACE_USER_MAILBOX` enum value added to enum `EventObjectType`
- `GOOGLE_WORKSPACE_USER_MAILBOX` enum value added to enum `HierarchyObjectTypeEnum`
- `GOOGLE_WORKSPACE_USER_MAILBOX` enum value added to enum `ManagedObjectType`
- `GOOGLE_WORKSPACE_USER_MAILBOX` enum value added to enum `ObjectTypeEnum`
- `SEND_LICENSE_NOTIFICATION` enum value added to enum `Operation`
- `GOOGLE_WORKSPACE_USER_MAILBOX` enum value added to enum `UserAuditObjectTypeEnum`
- `GOOGLE_WORKSPACE_USER_MAILBOX` enum value added to enum `WorkloadLevelHierarchy`
??? note "23 types added"

    - `AddCloudDirectSystemInput`
    - `AddCloudDirectSystemReply`
    - `ArchivalParameters`
    - `AzureRubrikAppUseCase`
    - `CloudDirectCertificateType`
    - `ClusterNodeRole`
    - `ClusterNodeSubStatus`
    - `DownloadAnomalyDetailsCsvInput`
    - `DownloadAnomalyDetailsCsvReply`
    - `GcpCloudAccountRegion`
    - `GcpExocomputeConfig`
    - `GcpGetExocomputeConfigsReply`
    - `GcpGetExocomputeConfigsReq`
    - `GetScriptsForManualPermissionValidationReply`
    - `GetScriptsForManualPermissionValidationReq`
    - `LacpPresenceCheck`
    - `LacpPresenceCheckConnection`
    - `LacpPresenceCheckEdge`
    - `NcdManagementInfo`
    - `OptionalHealthChecks`
    - `RegionalExocomputeConfig`
    - `RegionalExocomputeConfigInput`
    - `SetGcpExocomputeConfigsInput`

- `onPremSyncStatus` field added to `AzureAdDevice`
- `isJitEnabled` field added to `AzureAdDirectory`
- `quarantineInfo` field added to `CloudNativeFileVersion`
- `isQuarantineProcessing` field added to `CloudNativeSnapshotInfo`
- `isQuarantined` field added to `CloudNativeSnapshotInfo`
??? note "4 fields added to `DiskStatus`"

    - `diskMode`
    - `manufacturer`
    - `modelNumber`
    - `serialNumber`

??? note "3 fields added to `Mutation`"

    - `addCloudDirectSystem`
    - `downloadAnomalyDetailsCsv`
    - `setGcpExocomputeConfigs`

- `networkThrottle` field added to `PhysicalHost`
- `networkThrottle` field added to `PhysicalHostMetadata`
??? note "3 fields added to `Query`"

    - `gcpExocomputeConfigs`
    - `lacpConfigurations`
    - `scriptsForManualPermissionValidation`

- `isReplaced` field added to `RcvEntitlement`
- `isReplaced` field added to `RcvEntitlementWithExpirationDate`
- `azureRubrikAppUseCase` input field added to `StartAzureCloudAccountOauthInput`
- Input field `featuresWithPermissionsGroups` of type [FeatureWithPermissionsGroups!] was added to input object type `AddAwsIamUserBasedCloudAccountInput`
- Input field `missingObjectTypes` of type [AzureAdObjectType!] was added to input object type `StartAzureAdAppUpdateInput`

## October 06, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "50 types removed"

    - `ActivityChart`
    - `ActivitySeriesGroupByEnum`
    - `ActivitySeriesSortByEnum`
    - `ActivityTable`
    - `ActivityTableColumnEnum`
    - `AddKerberosCredentialInput`
    - `AddKerberosCredentialReply`
    - `AddSharesToSystemInput`
    - `AddSharesToSystemReply`
    - `AnomalyChart`
    - `AnomalyTable`
    - `AnomalyTableColumnEnum`
    - `CreateCustomReportInput`
    - `CreateCustomReportReply`
    - `CustomReportFilters`
    - `DeleteKerberosCredentialInput`
    - `DeleteKerberosCredentialReply`
    - `FailoverChart`
    - `FailoverGroupByEnum`
    - `FailoverSortByEnum`
    - `FailoverTable`
    - `FailoverTableColumnEnum`
    - `GenericTimeRange`
    - `InfrastructureChart`
    - `InfrastructureTable`
    - `InfrastructureTableColumnEnum`
    - `RelativeTimeRange`
    - `ReportChartType`
    - `ReportTableType`
    - `SetShareExclusionsInput`
    - `SnappableChart`
    - `SnappableTable`
    - `SnappableTableColumnEnum`
    - `SonarContentReportChart`
    - `SonarContentReportTable`
    - `SonarContentReportTableColumnEnum`
    - `SonarReportChart`
    - `SonarReportTable`
    - `SonarReportTableColumnEnum`
    - `TaskDetailChart`
    - `TimeRange`
    - `UpdateCustomReportInput`
    - `UpdateCustomReportReply`
    - `UpdateKerberosCredentialInput`
    - `UpdateKerberosCredentialReply`
    - `UserAuditChart`
    - `UserAuditGroupByEnum`
    - `UserAuditSortByEnum`
    - `UserAuditTable`
    - `UserAuditTableColumnEnum`

??? note "7 fields removed from `Mutation`"

    - `addKerberosCredential`
    - `addSharesToSystem`
    - `createCustomReport`
    - `deleteKerberosCredential`
    - `setShareExclusions`
    - `updateCustomReport`
    - `updateKerberosCredential`

- Field `TaskDetail`.archivalTarget changed type from `String` to `String`!
- Field `TaskDetail`.dataReduction changed type from `Float` to `Float`!
- Field `TaskDetail`.dataTransferred changed type from `Long` to `Long`!
- Field `TaskDetail`.dedupRatio changed type from `Float` to `Float`!
- Field `TaskDetail`.directArchive changed type from `String` to `String`!
- Field `TaskDetail`.failureReason changed type from `String` to `String`!
- Field `TaskDetail`.logicalBytes changed type from `Long` to `Long`!
- Field `TaskDetail`.logicalDataReduction changed type from `Float` to `Float`!
- Field `TaskDetail`.logicalDedupRatio changed type from `Float` to `Float`!
- Field `TaskDetail`.orgId changed type from `String` to `String`!
- Field `TaskDetail`.orgName changed type from `String` to `String`!
- Field `TaskDetail`.physicalBytes changed type from `Long` to `Long`!
- Field `TaskDetail`.protectedVolume changed type from `String` to `String`!
- Field `TaskDetail`.recoveryPoint changed type from `String` to `String`!
- Field `TaskDetail`.recoveryPointType changed type from `String` to `String`!
- Field `TaskDetail`.replicationSource changed type from `String` to `String`!
- Field `TaskDetail`.replicationTarget changed type from `String` to `String`!
- Field `TaskDetail`.snapshotConsistency changed type from `String` to `String`!
- Field `TaskDetail`.totalFilesTransferred changed type from `Long` to `Long`!
- Field `TaskDetail`.userName changed type from `String` to `String`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument filter: CustomReportsFilter added to field `Query.customReports`
- Argument sortBy: CustomReportSortByField added to field `Query.customReports`
- Argument sortOrder: SortOrder added to field `Query.customReports`
- Argument accessGrantingIdFilter: String added to field `Query.policyObjs`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `BIT_LOCKER_KEY_DEVICE_NAME` enum value added to enum `AzureAdObjectSearchType`
- `LOCAL_ADMIN_PASSWORD_DEVICE_NAME` enum value added to enum `AzureAdObjectSearchType`
- `MONGO_SOURCE` enum value added to enum `CdmCertificateUsage`
??? note "7 enum values added to enum `CloudDirectNasVendorType`"

    - `AZURE_NETAPP`
    - `GENERIC_NFS`
    - `GENERIC_NFS4`
    - `GENERIC_SMB`
    - `GPFS`
    - `NETAPP_7_MODE`
    - `NETAPP_CLUSTER_MODE`

- `ENTRA_ID_DOWNLOAD_SNAPSHOT` enum value added to enum `FileTypeEnumType`
- `CLOUD_DIRECT_CLUSTER` enum value added to enum `ThreatHuntRootObjectType`
- `CLOUD_DIRECT_CLUSTER` enum value added to enum `ThreatMonitoringEnablementEntity`
??? note "26 types added"

    - `AddCloudDirectKerberosCredentialInput`
    - `AddCloudDirectKerberosCredentialReply`
    - `AddCloudDirectSharesToSystemInput`
    - `AddCloudDirectSharesToSystemReply`
    - `BatchQuarantineOperationsInput`
    - `CloudDirectClusterThreatAnalyticsEnablement`
    - `CloudDirectValidateSharePathReq`
    - `CloudDirectValidateSharePathResp`
    - `CustomReportSortByField`
    - `CustomReportsFilter`
    - `DeleteCloudDirectKerberosCredentialInput`
    - `GcpCloudAccountGetProjectReq`
    - `GcpCloudAccountGetProjectResponse`
    - `GcpFeatureDetail`
    - `GcpProject`
    - `GetValidRegionsForDynamoDbRecoveryReply`
    - `GetValidRegionsForDynamoDbRecoveryReq`
    - `MetadataOneof`
    - `OlvmVmSubObject`
    - `OperationQuarantineSpec`
    - `QuarantineOperationType`
    - `QuarantineThreatHuntMatchesInput`
    - `QuarantineThreatHuntMatchesReply`
    - `SetCloudDirectShareExclusionsInput`
    - `UpdateCloudDirectKerberosCredentialInput`
    - `UpdateCloudDirectKerberosCredentialReply`

??? note "4 fields added to `AzureAdDirectory`"

    - `firstDeviceSnapshotTime`
    - `latestBitLockerKeyCount`
    - `latestDeviceCount`
    - `latestLocalAdminPasswordCount`

- `role` field added to `ClusterNode`
- `subStatus` field added to `ClusterNode`
??? note "7 fields added to `Mutation`"

    - `addCloudDirectKerberosCredential`
    - `addCloudDirectSharesToSystem`
    - `batchQuarantineOperations`
    - `deleteCloudDirectKerberosCredential`
    - `quarantineThreatHuntMatches`
    - `setCloudDirectShareExclusions`
    - `updateCloudDirectKerberosCredential`

- `nasNamespace` field added to `NasShare`
??? note "3 fields added to `Query`"

    - `allValidRegionsForDynamoDbRecovery`
    - `gcpCloudAccountGetProject`
    - `isCloudDirectSharePathValid`

- `sourceRedundancy` field added to `RcvConversionType`
- `updatedAt` field added to `RcvConversionType`
- `olvmVmSubObj` field added to `SnapshotSubObj`
- `cloudDirectClusters` field added to `ThreatAnalyticsEnablement`
- `hashCatalogLimitExceeded` field added to `ThreatHuntDetails`
- `hashCatalogLimitExceeded` field added to `ThreatHuntDetailsV2`
- Enum value CloudDirectNasVendorType.GENERIC was deprecated with reason Use specific vendor types instead of GENERIC
- Enum value CloudDirectNasVendorType.NETAPP was deprecated with reason Use FSXN (AWS FSx for NetApp ONTAP) or other specific vendor types instead of NETAPP.
- Enum value OpenAccessType.UNKNOWN_ACCESS was deprecated with reason enum value is deprecated.

## September 29, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `set` field removed from `GlobalSmbAuthSettings`
- Field `CloudSpecificRegionOneof`.awsRegion changed type from `AwsRegion`! to `AwsRegion`
- Field `CloudSpecificRegionOneof`.azureRegion changed type from `AzureRegion`! to `AzureRegion`
- Field `CloudSpecificRegionOneof`.gcpRegion changed type from `GcpRegion`! to `GcpRegion`
- Input field `valuesV2` was removed from input object type `ReportFilterInput`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument azureNativeProtectionFeatures: [AzureNativeProtectionFeature!] added to field `AzureNativeSubscription.isProtectable`
- GcpNativeDisk object implements GcpNativeHierarchyObject interface
- GcpNativeGceInstance object implements GcpNativeHierarchyObject interface
- GcpNativeProject object implements GcpNativeHierarchyObject interface
- Argument azureNativeProtectionFeatures: [AzureNativeProtectionFeature!] added to field `Query.azureNativeSubscriptions`
- Argument BliMigrationDetailsFilter: RcvBliMigrationFilter added to field `Query.rcvAzureBliMigrationDetails`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `AZURE_NATIVE_REGION` enum value added to enum `ActivityObjectTypeEnum`
- `AZURE_NATIVE_RESOURCE_GROUP` enum value added to enum `ActivityObjectTypeEnum`
- `SALESFORCE_ORGANIZATION` enum value added to enum `DataGovObjectType`
- `SALESFORCE_ROOT` enum value added to enum `DataGovObjectType`
- `AZURE_NATIVE_REGION` enum value added to enum `EventObjectType`
- `AZURE_NATIVE_RESOURCE_GROUP` enum value added to enum `EventObjectType`
??? note "16 enum values added to enum `RcsRegionEnumType`"

    - `ASIA_EAST_2`
    - `EUROPE_WEST_12`
    - `EUROPE_WEST_4`
    - `INDIA_SOUTH_2`
    - `ME_CENTRAL_2`
    - `NORTHAMERICA_NORTHEAST_1`
    - `NORTHAMERICA_SOUTH_1`
    - `SOUTHAMERICA_WEST_1`
    - `US_EAST_1`
    - `US_EAST_5`
    - `US_EAST_7`
    - `US_SOUTH_1`
    - `US_WEST_1`
    - `US_WEST_3`
    - `US_WEST_4`
    - `US_WEST_8`

- `GCP_CLOUD_SQL_OBJECT_TYPE` enum value added to enum `SlaObjectType`
??? note "31 types added"

    - `AKSClusterAccessType`
    - `AwsAccountCredentials`
    - `AwsNativeDynamoDbSlaConfig`
    - `AwsNativeDynamoDbSlaConfigInput`
    - `AzureCloudAccountAddWithCustomerAppInitiateInput`
    - `AzureCloudAccountAddWithCustomerAppInitiateReply`
    - `BliMigrationStatus`
    - `CheckAwsMarketplaceSubscriptionReply`
    - `CheckAwsMarketplaceSubscriptionReq`
    - `CheckAzureMarketplaceTermsReply`
    - `CheckAzureMarketplaceTermsReq`
    - `CloudAccountsAzureSubscription`
    - `CloudSpecificRegionOneofInput`
    - `CustomReportInfoConnection`
    - `CustomReportInfoEdge`
    - `DataAndManagementVlans`
    - `GcpCloudSqlAvailabilityType`
    - `GcpCloudSqlConfig`
    - `GcpCloudSqlConfigInput`
    - `GcpCloudSqlEngineType`
    - `GcpCloudSqlInstance`
    - `GcpNativeHierarchyObject`
    - `GcpNativeHierarchyObjectConnection`
    - `GcpNativeHierarchyObjectEdge`
    - `GcpNativeRoot`
    - `GcpTestImage`
    - `ManagedVolumeFilesystemType`
    - `MigrationUnavailabilityReason`
    - `PermissionAccessMode`
    - `RcvBliMigrationFilter`
    - `RcvRegionInput`

- `gcpTestImage` input field added to `AddNodesToCloudClusterInput`
- `aksClusterAccessType` field added to `AzureExocomputeOptionalConfigInRegion`
- `aksClusterAccessType` input field added to `AzureExocomputeOptionalConfigInRegionInput`
- `dataAndManagementVlans` field added to `CdmNodeDetail`
??? note "4 fields added to `CustomReportInfo`"

    - `createdAt`
    - `createdBy`
    - `updatedAt`
    - `updatedBy`

??? note "3 fields added to `DiskStatus`"

    - `raidError`
    - `raidStatus`
    - `raidType`

- `testImage` input field added to `GcpVmConfigInput`
- `hasCredentials` field added to `GlobalSmbAuthSettings`
- `nadName` input field added to `K8sClusterAddInput`
- `nadNamespace` input field added to `K8sClusterAddInput`
- `nadName` input field added to `K8sClusterUpdateConfigInput`
- `nadNamespace` input field added to `K8sClusterUpdateConfigInput`
- `nadName` input field added to `K8sManifestConfigInput`
- `nadNamespace` input field added to `K8sManifestConfigInput`
- `filesystemType` input field added to `ManagedVolumeConfigInput`
- `caCertificateId` field added to `MongoSource`
- `azureCloudAccountAddWithCustomerAppInitiate` field added to `Mutation`
- `role` field added to `NodeStatus`
- `awsNativeDynamoDbSlaConfig` field added to `ObjectSpecificConfigs`
- `gcpCloudSqlConfig` field added to `ObjectSpecificConfigs`
- `awsNativeDynamoDbSlaConfigInput` input field added to `ObjectSpecificConfigsInput`
- `gcpCloudSqlConfigInput` input field added to `ObjectSpecificConfigsInput`
??? note "5 fields added to `Query`"

    - `awsMarketplaceSubscriptionInfo`
    - `azureMarketplaceTermsInfo`
    - `customReports`
    - `gcpCloudSqlInstance`
    - `gcpNativeRoot`

- `bliMigrationStatus` field added to `RcvBliMigrationDetails`
- `bliMigrationUnavailabilityReason` field added to `RcvBliMigrationDetails`
- `permissionAccessMode` input field added to `StartAzureAdAppSetupInput`
- `permissionAccessMode` input field added to `StartAzureAdAppUpdateInput`
- `mtime` field added to `ThreatMonitoringFileMatchDetailsV2`
- Input field `persistRoleChainingMapping` of type `Boolean` with default value false was added to input object type `AwsTrustPolicyInput`
- Field `RcvBliMigrationDetails`.migrationStatus is deprecated
- Field `RcvBliMigrationDetails`.migrationUnavailabilityReason is deprecated

## September 22, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "4 types removed"

    - `Map`
    - `RcvRedundancyConversionStatus`
    - `RcvRedundancyConversionType`
    - `RelatedObjectIdsType`

- Field `RubrikManagedRcsTarget`.conversionOpt changed type from `RcvRedundancyConversionType` to `RcvConversionType`

### 🗑️ Removed Deprecated Items

*These items were previously marked `@deprecated` and have now been removed.*

- Field `relationships` (deprecated) was removed from object type `AzureAdObject`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `DOWNLOAD_ENTRA_ID_SECRETS` enum value added to enum `AuthorizedOperation`
- `MANAGE_SERVICE_ACCOUNT_CREDENTIALS` enum value added to enum `AuthorizedOperation`
- `DOWNLOAD_ENTRA_ID_SECRETS` enum value added to enum `Operation`
- `MANAGE_SERVICE_ACCOUNT_CREDENTIALS` enum value added to enum `Operation`
- `PLATFORM_SALESFORCE` enum value added to enum `Platform`
- `OKTA_TENANT` enum value added to enum `WorkloadLevelHierarchy`
??? note "11 types added"

    - `BulkRegisterSecondaryHostsInput`
    - `BulkRegisterSecondaryHostsReply`
    - `DownloadOpenstackSnapshotFromLocationInput`
    - `EncryptionKeyUpdateStatus`
    - `HostSecondaryRegistrationResult`
    - `OpenstackVmSnapshotDownloadConfigInput`
    - `RcvConversionStatus`
    - `RcvConversionType`
    - `SecondaryRegisterHostInput`
    - `UpdateEncryptionKeyForRcvMigrationInput`
    - `UpdateEncryptionKeyForRcvMigrationReply`

- `shouldSddViaRba` field added to `MssqlSddDetail`
??? note "3 fields added to `Mutation`"

    - `bulkRegisterSecondaryHosts`
    - `downloadOpenstackSnapshotFromLocation`
    - `updateEncryptionKeyForRcvMigration`

- `shouldSddViaRba` field added to `OracleSddDetail`
- `newestSnapshotForCloudDirectObject` field added to `Query`
- `oldestSnapshotForCloudDirectObject` field added to `Query`
- Input field `accessVia` of type `AccessVia` with default value ACCESS_TYPE_UNSPECIFIED was added to input object type `ListFileResultFiltersInput`
- Input field `shouldResurrectSnapshot` of type `Boolean` with default value false was added to input object type `StartEc2InstanceSnapshotExportJobInput`
- Input field `shouldResurrectSnapshot` of type `Boolean` with default value false was added to input object type `StartExportRdsInstanceJobInput`
- Field `AzureAdReverseRelationship`.relatedObjectIds is deprecated
- Field `GetSkippedTeamsSiteReportResp`.totalSkippedSiteCount is deprecated
- Field `Mutation`.downloadAuditLogCsvAsync is deprecated
- Field `Mutation`.downloadReportCsvAsync is deprecated
- Field `Mutation`.downloadReportPdfAsync is deprecated
- Field `Query`.taskDetailGroupByConnection is deprecated

## September 15, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `TaskDetailTable` type removed
- `TaskDetailTableColumnEnum` type removed
- Member TaskDetailTable was removed from `Union` type ReportTableType
- Enum value EndTime was removed from enum `SortByFieldEnum`
- Input field `ReportFilterInput.values` changed type from [String]! to [String]

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "5 enum values added to enum `ActivityObjectTypeEnum`"

    - `OKTA_TENANT`
    - `PRINCIPAL_ACCESS_POLICY`
    - `PRINCIPAL_CONTACT`
    - `PRINCIPAL_CONTAINER`
    - `PRINCIPAL_OU`

- `OKTA_TENANT` enum value added to enum `AuditObjectType`
- `MANAGE_CHILD_ACCOUNTS` enum value added to enum `AuthorizedOperation`
- `VIEW_CHILD_ACCOUNTS` enum value added to enum `AuthorizedOperation`
- `AZURE_DEVOPS_PROTECTION` enum value added to enum `CloudAccountFeature`
- `AZURE_DEVOPS_REPOSITORY_PROTECTION` enum value added to enum `CloudAccountFeature`
- `ON_DEMAND_SNAPSHOT` enum value added to enum `CloudDirectSnapshotType`
- `K8S_PROTECTION_SET` enum value added to enum `DataGovObjectType`
??? note "5 enum values added to enum `EventObjectType`"

    - `OKTA_TENANT`
    - `PRINCIPAL_ACCESS_POLICY`
    - `PRINCIPAL_CONTACT`
    - `PRINCIPAL_CONTAINER`
    - `PRINCIPAL_OU`

- `EXCLUDE_USAGES_MONGO_SOURCE` enum value added to enum `ExcludeUsages`
- `TABLE_EXPORT_CSV` enum value added to enum `FileTypeEnumType`
- `GOOGLE_WORKSPACE_USER_DRIVE_ORG_UNIT` enum value added to enum `HierarchyFilterField`
- `INFORMIX_HOST_CONNECTION_STATUS` enum value added to enum `HierarchyFilterField`
- `OKTA` enum value added to enum `InventoryCard`
- `DISCOVERY_FAILED` enum value added to enum `MongoSourceStatus`
??? note "3 enum values added to enum `Operation`"

    - `MANAGE_CHILD_ACCOUNTS`
    - `UNKNOWN_OPERATION`
    - `VIEW_CHILD_ACCOUNTS`

- `ACCESS_POLICY` enum value added to enum `PrincipalRiskySummaryPrincipalType`
??? note "7 types added"

    - `AzureAdAuthenticationMethod`
    - `OpenstackRestoreFileConfigInput`
    - `OpenstackRestoreFilesConfigInput`
    - `RbsUpgradeStatus`
    - `RestoreOpenstackVmSnapshotFilesInput`
    - `UpdateRcvPrivateEndpointInput`
    - `UpdateRcvPrivateEndpointReply`

- `authenticationMethods` field added to `AzureAdAuthenticationStrength`
- `hyperVGeneration` field added to `AzureNativeAttachedDiskSpecificSnapshot`
- `description` input field added to `CreateRcvPrivateEndpointApprovalRequestInput`
- `name` input field added to `CreateRcvPrivateEndpointApprovalRequestInput`
- `description` field added to `DetailedPrivateEndpointConnection`
- `name` field added to `DetailedPrivateEndpointConnection`
- `restoreOpenstackVmSnapshotFiles` field added to `Mutation`
- `updateRcvPrivateEndpoint` field added to `Mutation`
- `rbsUpgradeStatus` field added to `PhysicalHost`
- `rbsUpgradeStatus` field added to `PhysicalHostMetadata`
- `storageConsumedBytes` field added to `RcvBliMigrationDetails`
- `privateEndpointConnections` field added to `RubrikManagedRcsTarget`
- `cloudAccountName` field added to `ValidatePermissionsForAccountReply`
- `cloudAccountNativeId` field added to `ValidatePermissionsForAccountReply`
- Input field `valuesV2` of type [String!] was added to input object type `ReportFilterInput`
- Field `RubrikManagedRcsTarget`.privateEndpointConnection is deprecated

## September 08, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `UNSPECIFIED` enum value removed from enum `BackupCopyType`
- Field `PhysicalHostMetadata`.connectionStatus changed type from `HostConnectionStatus` to `HostConnectionStatus`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument includeOnlySourceSnapshots: Boolean added to field `Query.snapshotOfASnappableConnection`
- Argument includeOnlySourceSnapshots: Boolean added to field `Query.snapshotOfSnappablesConnection`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `STAGED_UPGRADE` enum value added to enum `AuditType`
- `PREVIEW_DATA_CLASSIFICATION_SAMPLES` enum value added to enum `AuthorizedOperation`
- `BACKUP_COPY_TYPE_UNSPECIFIED` enum value added to enum `BackupCopyType`
- `VAST_DATA` enum value added to enum `CloudDirectNasVendorType`
- `OKTA_TENANT` enum value added to enum `HierarchyObjectTypeEnum`
- `OKTA_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
- `OKTA_TENANT` enum value added to enum `ManagedObjectType`
- `OKTA_TENANT` enum value added to enum `ObjectTypeEnum`
- `PREVIEW_DATA_CLASSIFICATION_SAMPLES` enum value added to enum `Operation`
- `UNRECOGNIZED` enum value added to enum `Operation`
- `OKTA_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `STAGED_UPGRADE` enum value added to enum `UserAuditTypeEnum`
- `GOOGLE_WORKSPACE_SHARED_DRIVE` enum value added to enum `WorkloadLevelHierarchy`
- `GOOGLE_WORKSPACE_USER_DRIVE` enum value added to enum `WorkloadLevelHierarchy`
- `isProtectable` field added to `AwsNativeAccount`
??? note "16 types added"

    - `AwsValidatePermissionsReply`
    - `AwsValidatePermissionsReq`
    - `GcpCloudAccountDeleteProjectsV2FeatureInput`
    - `GcpCloudAccountDeleteProjectsV2Input`
    - `GetCloudNativeTagRulesObjectTypeReply`
    - `GetCloudNativeTagRulesObjectTypeReq`
    - `RoleType`
    - `SimulationResult`
    - `SuccessStatus`
    - `ValidatePermissionsForAccountReply`
    - `ValidatePermissionsForAccountReq`
    - `ValidatePermissionsForActionReq`
    - `ValidatePermissionsForFeatureReply`
    - `ValidatePermissionsForFeatureReq`
    - `ValidatePermissionsForRoleReply`
    - `ValidatePermissionsForRoleReq`

- `adDomain` field added to `HostSummary`
- `gcpCloudAccountDeleteProjectsV2` field added to `Mutation`
- `naturalId` field added to `O365Onedrive`
- `awsValidatePermissions` field added to `Query`
- `cloudNativeTagRulesObjectType` field added to `Query`
- `isK8SError` field added to `ServiceAccountInfo`
- `backupCopyType` field added to `UnmanagedObjectDetail`
- Input field `clusterId` of type `UUID`! was added to input object type `CloudDirectCheckSharePathReq`
- Input field `shouldResurrectSnapshot` of type `Boolean` with default value false was added to input object type `StartExportAwsNativeEbsVolumeSnapshotJobInput`
- Enum value CloudAccountFeature.AZURE_LAMINAR_OUTPOST_APPLICATION deprecation reason changed from `Use` LAMINAR_OUTPOST_APPLICATION instead.) to `Use` `LAMINAR_OUTPOST_APPLICATION` instead.
- Enum value CloudAccountFeature.AZURE_LAMINAR_OUTPOST_MANAGED_IDENTITY deprecation reason changed from `Use` LAMINAR_OUTPOST_MANAGED_IDENTITY instead.) to `Use` `LAMINAR_OUTPOST_MANAGED_IDENTITY` instead.
- Enum value CloudAccountFeature.AZURE_LAMINAR_TARGET_APPLICATION deprecation reason changed from `Use` LAMINAR_TARGET_APPLICATION instead.) to `Use` `LAMINAR_TARGET_APPLICATION` instead.
- Enum value CloudAccountFeature.AZURE_LAMINAR_TARGET_MANAGED_IDENTITY deprecation reason changed from `Use` LAMINAR_TARGET_MANAGED_IDENTITY instead.) to `Use` `LAMINAR_TARGET_MANAGED_IDENTITY` instead.
- Field `Mutation`.gcpCloudAccountDeleteProjects is deprecated
- Field `Mutation`.gcpNativeDisableProject is deprecated

## September 01, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Input field `AddNodesToCloudClusterInput.cloudAccountId` changed type from `UUID`! to `UUID`
- Input field `UpdateCertificateUsagesForCloudAccountInput.cloudNativeAccountId` changed type from `String`! to `String`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument workloadHierarchy: WorkloadLevelHierarchy added to field `Query.azureNativeRegions`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "3 enum values added to enum `AzureRegion`"

    - `INDONESIA_CENTRAL`
    - `MALAYSIA_WEST`
    - `NEW_ZEALAND_NORTH`

- `LOG_TASKS` enum value added to enum `DataViewTypeEnum`
- `ADDITIONAL_CONNECTIVITY` enum value added to enum `ExoHealthCheckType`
- `AZURE_DEVOPS` enum value added to enum `InventoryCard`
- `LOG_TASKS_REPORT` enum value added to enum `PolarisReportViewType`
??? note "3 enum values added to enum `PrincipalRiskySummaryPrincipalType`"

    - `CONTACT`
    - `CONTAINER`
    - `OU`

??? note "3 enum values added to enum `RcsRegionEnumType`"

    - `INDONESIA_CENTRAL`
    - `MALAYSIA_WEST`
    - `NEW_ZEALAND_NORTH`

- `DATA_THREAT_ANALYTICS` enum value added to enum `ReportRoomType`
- `cloudAccountIdV2` input field added to `AddNodesToCloudClusterInput`
- `reportRoom` input field added to `AllReportTemplatesByCategoriesInput`
- `relatedItemType` field added to `AzureAdRelatedItemCount`
- `isProtectable` field added to `AzureNativeResourceGroup`
- `isProtectable` field added to `AzureNativeSubscription`
??? note "16 types added"

    - `CloudDirectSetKerberosEnforceConfigInput`
    - `CloudDirectSetKerberosEnforceConfigReply`
    - `GcpNativeDiskAttachmentSpec`
    - `GcpNativeProjectDetails`
    - `GetSkippedTeamsSiteReportReq`
    - `GetSkippedTeamsSiteReportResp`
    - `HasAccessToO365ObjectsResp`
    - `K8sDiagnosticsParametersInput`
    - `KerberosEnforceType`
    - `KerberosProtocolType`
    - `ListCertificateUsagesForCloudAccountInput`
    - `ListCertificateUsagesForCloudAccountResp`
    - `NutanixVmSubObject`
    - `StartK8sDiagnosticsJobInput`
    - `TriggerBliMigrationInput`
    - `TriggerBliMigrationReply`

- `userNote` input field added to `DeleteManagedVolumeInput`
- `userNote` input field added to `DownloadManagedVolumeFromLocationInput`
??? note "3 fields added to `GcpNativeDisk`"

    - `attachmentSpecs`
    - `gcpNativeProjectDetails`
    - `gcpProject`

??? note "3 fields added to `GcpNativeGceInstance`"

    - `attachmentSpecs`
    - `gcpNativeProjectDetails`
    - `gcpProject`

- `snapshotFid` input field added to `GetDataPreviewRequest`
- `id` field added to `KdcCredential`
??? note "3 fields added to `Mutation`"

    - `cloudDirectSetKerberosEnforceConfig`
    - `startK8sDiagnosticsJob`
    - `triggerBliMigration`

- `isUserSuppliedSmbCredentials` field added to `NasSystem`
- `adDomain` field added to `PhysicalHost`
??? note "3 fields added to `Query`"

    - `hasAccessToO365Objects`
    - `listCertificateUsagesForCloudAccount`
    - `skippedTeamsSiteReport`

- `cloudAccountIdV2` input field added to `RemoveClusterNodesInput`
- `kerberosEnforceNfs4` field added to `SiteSettings`
- `nutanixVmSubObj` field added to `SnapshotSubObj`
- `cloudAccountId` input field added to `UpdateCertificateUsagesForCloudAccountInput`
- `userNote` input field added to `UpdateManagedVolumeInput`
- Input field `endpointSuffix` of type `String` with default value "" was added to input object type `AzureEsConfigInput`
- Input field `dynamicScalingEnabled` of type `Boolean` with default value false was added to input object type `ClusterConfigInput`
- Enum value UpgradeType was added to enum `UpgradeInfoSortByEnum`
- Field `AzureAdRelatedItemCount`.relationshipType is deprecated
- Input field `upgradeStatusCategory` of type [String!] was added to input object type `CdmUpgradeInfoFilterInput`
- Field `GcpNativeDisk`.gcpNativeProject is deprecated
- Field `GcpNativeGceInstance`.gcpNativeProject is deprecated

## August 25, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `DataHosts`.protocol changed type from `String`! to `CloudDirectNasProtocolType`!
- Input field `dataTypeIds` was removed from input object type `GetDataPreviewRequest`
- Input field `requestedFields` was removed from input object type `GetDataPreviewRequest`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Input field `SendScheduledReportAsyncInput.showChartsInEmailBody` default value changed from undefined to true

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `DEVICE_NAME` enum value added to enum `AzureAdObjectSearchType`
??? note "3 enum values added to enum `AzureAdObjectType`"

    - `BIT_LOCKER_KEY`
    - `DEVICE`
    - `LOCAL_ADMIN_PASSWORD`

??? note "3 enum values added to enum `HierarchyFilterField`"

    - `AWS_NATIVE_IS_ELIGIBLE_FOR_DYNAMODB_PROTECTION`
    - `AWS_NATIVE_IS_ELIGIBLE_FOR_EBS_PROTECTION`
    - `GOOGLE_WORKSPACE_SHARED_DRIVE_ORG_UNIT`

- `OLVM` enum value added to enum `InventoryCard`
- `slaDomainName` field added to `ActivitySeries`
- `awsNativeIsEligibleForEbsProtectionFilter` input field added to `AwsNativeEbsVolumeFilters`
- `isEligibleForProtection` input field added to `AwsNativeEbsVolumeFilters`
- `isEligibleForProtection` input field added to `AwsNativeEc2InstanceFilters`
??? note "10 types added"

    - `AwsNativeIsEligibleForEbsProtectionFilter`
    - `AzureAdBitLockerKey`
    - `AzureAdBitLockerVolumeType`
    - `AzureAdDevice`
    - `AzureAdDeviceTrustType`
    - `AzureAdLocalAdminPassword`
    - `DataTypePreviewRequest`
    - `FieldPreviewRequest`
    - `FieldWithDataType`
    - `Preview_requestOneof`

- `isEligibleForProtection` input field added to `AwsNativeRdsInstanceFilters`
??? note "3 fields added to `AzureAdObjects`"

    - `azureAdBitLockerKey`
    - `azureAdDevice`
    - `azureAdLocalAdminPassword`

- `isAksCustomPrivateDnsZoneNotLinkedToVnet` field added to `AzureExocomputeConfigValidationInfo`
- `isAksCustomPrivateDnsZonePermissionsGroupNotEnabled` field added to `AzureExocomputeConfigValidationInfo`
- `isEligibleForProtection` input field added to `AzureNativeDiskFilters`
- `isEligibleForProtection` input field added to `AzureNativeVirtualMachineFilters`
- `isEligibleForProtection` input field added to `AzureSqlDatabaseFilters`
- `isEligibleForProtection` input field added to `AzureSqlDatabaseServerFilters`
- `isEligibleForProtection` input field added to `AzureSqlManagedInstanceDatabaseFilters`
- `isEligibleForProtection` input field added to `AzureSqlManagedInstanceServerFilters`
- `previewRequest` input field added to `GetDataPreviewRequest`
- `smbShareOpt` field added to `ManagedVolumeMount`
- `expectedUsedCapacity` field added to `RcvEntitlementsUsageDetails`
- `awsKmsKeyId` field added to `RubrikManagedAwsTarget`
- `awsKmsKeyManager` field added to `RubrikManagedAwsTarget`
- Enum value GcpNativeDisk was added to enum `WorkloadLevelHierarchy`
- Enum value DataViewTypeEnum.ACTIVITY_SERIES was deprecated with reason Use EVENT_SERIES instead.
- Enum value DataViewTypeEnum.BACKUP_STRIKES was deprecated with reason Use BACKUP_STRIKES_V2 instead.
- Enum value DataViewTypeEnum.PROTECTION_TASK_DETAILS was deprecated with reason Use TASK_DETAILS instead.
- Type for argument status on field `Query.clusterReportMigrationCount` changed from [CdmReportMigrationStatus!]! to [CdmReportMigrationStatus!]

## August 18, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "3 types removed"

    - `CloudDirectCheckShareProtocolType`
    - `CloudDirectNetworkOverrideProtocol`
    - `ReportRoom`

- `AWS_NATIVE_IS_ELIGIBLE_FOR_DYNAMODB_PROTECTION` enum value removed from enum `HierarchyFilterField`
- `AWS_NATIVE_IS_ELIGIBLE_FOR_EBS_PROTECTION` enum value removed from enum `HierarchyFilterField`
- `shouldSddThroughRba` field removed from `HostDetail`
- Input field `AllCustomReportsInput.reportRoom` changed type from `ReportRoom` to `ReportRoomType`
- Input field `isEligibleForProtection` was removed from input object type `AwsNativeEbsVolumeFilters`
- Input field `isEligibleForProtection` was removed from input object type `AwsNativeEc2InstanceFilters`
- Input field `isEligibleForProtection` was removed from input object type `AwsNativeRdsInstanceFilters`
- Input field `isEligibleForProtection` was removed from input object type `AzureNativeDiskFilters`
- Input field `isEligibleForProtection` was removed from input object type `AzureNativeVirtualMachineFilters`
- Input field `isEligibleForProtection` was removed from input object type `AzureSqlDatabaseFilters`
- Input field `isEligibleForProtection` was removed from input object type `AzureSqlDatabaseServerFilters`
- Input field `isEligibleForProtection` was removed from input object type `AzureSqlManagedInstanceDatabaseFilters`
- Input field `isEligibleForProtection` was removed from input object type `AzureSqlManagedInstanceServerFilters`
- Input field `CloudDirectCheckSharePathReq.protocol` changed type from `CloudDirectCheckShareProtocolType`! to `CloudDirectNasProtocolType`!
- Input field `CloudDirectProtocolNetworkConfig.protocol` changed type from `CloudDirectNetworkOverrideProtocol`! to `CloudDirectNasProtocolType`!
- Field `CustomReportInfo`.room changed type from `ReportRoom`! to `ReportRoomType`!
- Input field `shouldSddThroughRba` was removed from input object type `HostRegisterInput`
- Input field `shouldSddThroughRba` was removed from input object type `HostUpdateInput`
- Field `MssqlDatabaseVirtualGroup`.activeDbFid changed type from `UUID`! to `UUID`
- Field `SampledColumn`.preview changed type from `ClassificationPreview` to [ClassificationPreview!]!
- Field `SiteSettings`.offlineFilesBehaviour changed type from `String`! to `CloudDirectOfflineFilesBehaviour`!

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument documentTypeIds: [UUID!] added to field `Query.policyDetails`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "7 enum values added to enum `ActivityObjectTypeEnum`"

    - `CLOUD_DIRECT_NAS_BUCKET`
    - `CLOUD_DIRECT_NAS_NAMESPACE`
    - `OLVM_COMPUTE_CLUSTER`
    - `OLVM_DATACENTER`
    - `OLVM_HOST`
    - `OLVM_MANAGER`
    - `OLVM_VIRTUAL_MACHINE`

??? note "8 enum values added to enum `AuditObjectType`"

    - `CLOUD_DIRECT_NAS_BUCKET`
    - `CLOUD_DIRECT_NAS_NAMESPACE`
    - `CLOUD_DIRECT_NAS_SYSTEM`
    - `OLVM_COMPUTE_CLUSTER`
    - `OLVM_DATACENTER`
    - `OLVM_HOST`
    - `OLVM_MANAGER`
    - `OLVM_VIRTUAL_MACHINE`

- `MANUAL_ADD_NODES` enum value added to enum `CcpJobType`
??? note "7 enum values added to enum `EventObjectType`"

    - `CLOUD_DIRECT_NAS_BUCKET`
    - `CLOUD_DIRECT_NAS_NAMESPACE`
    - `OLVM_COMPUTE_CLUSTER`
    - `OLVM_DATACENTER`
    - `OLVM_HOST`
    - `OLVM_MANAGER`
    - `OLVM_VIRTUAL_MACHINE`

- `DEVOPS_NATIVE_ID` enum value added to enum `HierarchyFilterField`
- `K8S_CLUSTER_ID_ON_LABEL` enum value added to enum `HierarchyFilterField`
??? note "5 enum values added to enum `HierarchyObjectTypeEnum`"

    - `OLVM_COMPUTE_CLUSTER`
    - `OLVM_DATACENTER`
    - `OLVM_HOST`
    - `OLVM_MANAGER`
    - `OLVM_VIRTUAL_MACHINE`

- `OLVM_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
??? note "5 enum values added to enum `ManagedObjectType`"

    - `OLVM_COMPUTE_CLUSTER`
    - `OLVM_DATACENTER`
    - `OLVM_HOST`
    - `OLVM_MANAGER`
    - `OLVM_VIRTUAL_MACHINE`

- `OLVM_VIRTUAL_MACHINE` enum value added to enum `ObjectTypeEnum`
- `EXPORT_AND_RESTORE_POWER_OFF_VM` enum value added to enum `PermissionsGroup`
- `OLVM_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `UEKM_AWS_KMS_BASED` enum value added to enum `TargetEncryptionTypeEnum`
- `UEKM_RSA_BASED` enum value added to enum `TargetEncryptionTypeEnum`
??? note "5 enum values added to enum `UserAuditObjectTypeEnum`"

    - `OLVM_COMPUTE_CLUSTER`
    - `OLVM_DATACENTER`
    - `OLVM_HOST`
    - `OLVM_MANAGER`
    - `OLVM_VIRTUAL_MACHINE`

- `documentTypeIds` field added to `AnalyzerGroup`
- `isPrivateExocompute` input field added to `AwsExocomputeGetClusterConnectionInput`
- `isProtectable` field added to `AwsNativeDynamoDbTable`
- `isProtectable` field added to `AwsNativeEbsVolume`
- `isProtectable` field added to `AwsNativeEc2Instance`
- `awsNativeIsEligibleForEc2ProtectionFilter` input field added to `AwsNativeEc2InstanceFilters`
??? note "21 types added"

    - `AwsNativeIsEligibleForEc2ProtectionFilter`
    - `AwsNativeIsEligibleForRdsProtectionFilter`
    - `AzureNativeIsEligibleForManagedDiskProtectionFilter`
    - `AzureNativeIsEligibleForSqlDatabaseDbProtectionFilter`
    - `AzureNativeIsEligibleForSqlDatabaseServerProtectionFilter`
    - `AzureNativeIsEligibleForSqlMiDbProtectionFilter`
    - `AzureNativeIsEligibleForSqlMiServerProtectionFilter`
    - `AzureNativeIsEligibleForVmProtectionFilter`
    - `BackupCopyType`
    - `CloudSpecificRegionOneof`
    - `GcpInstanceType`
    - `GcpServiceAccountInput`
    - `GcpSubnetInput`
    - `GcpVmConfigInput`
    - `HypervMigrateVmDataStoreConfigInput`
    - `MigrateVmDataStoreInput`
    - `RcvBliMigrationDetails`
    - `RcvBliMigrationDetailsConnection`
    - `RcvBliMigrationDetailsEdge`
    - `RcvRegion`
    - `ReportRoomType`

- `isProtectable` field added to `AwsNativeRdsInstance`
- `awsNativeIsEligibleForRdsProtectionFilter` input field added to `AwsNativeRdsInstanceFilters`
- `isProtectable` field added to `AwsNativeS3Bucket`
- `migratedFromColossus` field added to `AzureAdDirectory`
- `sequenceNumber` field added to `AzureAdSnapshotDetails`
- `azureNativeIsEligibleForManagedDiskProtectionFilter` input field added to `AzureNativeDiskFilters`
- `isProtectable` field added to `AzureNativeManagedDisk`
- `isProtectable` field added to `AzureNativeVirtualMachine`
- `azureNativeIsEligibleForVmProtectionFilter` input field added to `AzureNativeVirtualMachineFilters`
- `azureNativeIsEligibleForSqlDatabaseDbProtectionFilter` input field added to `AzureSqlDatabaseFilters`
- `isProtectable` field added to `AzureSqlDatabaseServer`
- `azureNativeIsEligibleForSqlDatabaseServerProtectionFilter` input field added to `AzureSqlDatabaseServerFilters`
- `azureNativeIsEligibleForSqlMiDbProtectionFilter` input field added to `AzureSqlManagedInstanceDatabaseFilters`
- `isProtectable` field added to `AzureSqlManagedInstanceServer`
- `azureNativeIsEligibleForSqlMiServerProtectionFilter` input field added to `AzureSqlManagedInstanceServerFilters`
- `isProtectable` field added to `AzureStorageAccount`
- `immutabilityOverhead` field added to `ClusterMetric`
- `immutabilityOverhead` field added to `ClusterStatsData`
- `activeOwnerLocationIds` field added to `GetArchivalReaderInfoResp`
- `activeReaderLocationIds` field added to `GetArchivalReaderInfoResp`
- `shouldMssqlSddThroughRba` field added to `HostDetail`
- `shouldOracleSddThroughRba` field added to `HostDetail`
- `shouldMssqlSddThroughRba` input field added to `HostRegisterInput`
- `shouldOracleSddThroughRba` input field added to `HostRegisterInput`
- `shouldMssqlSddThroughRba` input field added to `HostUpdateInput`
- `shouldOracleSddThroughRba` input field added to `HostUpdateInput`
- `caCertificateId` input field added to `MongoOpsManagerSourceAddRequestConfigInput`
- `caCertificateId` input field added to `MongoOpsManagerSourcePatchRequestConfigInput`
- `isRestoreFromCdm` input field added to `MongoRecoveryRequestConfigInput`
- `migrateVmDataStore` field added to `Mutation`
- `rcvAzureBliMigrationDetails` field added to `Query`
- `redundancy` field added to `RcvAwsTargetTemplate`
- `gcpVmConfig` input field added to `RecoverCloudClusterInput`
- `gcpZone` input field added to `RecoverCloudClusterInput`
- `redundancy` field added to `RubrikManagedRcvAwsTarget`
??? note "7 fields added to `UiStatusAttributes`"

    - `errorMsg`
    - `firstRecommendation`
    - `ruCurrentNodeIndex`
    - `secondRecommendation`
    - `stateName`
    - `taskName`
    - `upgradeMode`

- `backupCopyType` input field added to `UnmanagedObjectsInput`
- Input field `documentTypeIds` of type [String!] with default value [] was added to input object type `AnalyzerGroupInput`
- Input field `dynamicNumNodes` of type `Int` with default value 0 was added to input object type `ClusterConfigInput`
- Field `IdpClaimAttributeType`.type is deprecated

## August 11, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

??? note "13 types removed"

    - `AwsNativeIsEligibleForEc2ProtectionFilter`
    - `AwsNativeIsEligibleForRdsProtectionFilter`
    - `AzureNativeIsEligibleForManagedDiskProtectionFilter`
    - `AzureNativeIsEligibleForSqlDatabaseDbProtectionFilter`
    - `AzureNativeIsEligibleForSqlDatabaseServerProtectionFilter`
    - `AzureNativeIsEligibleForSqlMiDbProtectionFilter`
    - `AzureNativeIsEligibleForSqlMiServerProtectionFilter`
    - `AzureNativeIsEligibleForVmProtectionFilter`
    - `TaskReportTableColumnEnum`
    - `TaskSummaryChart`
    - `TaskSummaryGroupByEnum`
    - `TaskSummarySortByEnum`
    - `TaskSummaryTable`

- `serviceAccountName` field removed from `RubrikManagedRcvGcpTarget`
- `matchedSnapshots` field removed from `ThreatHuntFileVersionMatchDetails`
- Input field `awsNativeIsEligibleForEbsProtectionFilter` was removed from input object type `AwsNativeEbsVolumeFilters`
- Input field `awsNativeIsEligibleForEc2ProtectionFilter` was removed from input object type `AwsNativeEc2InstanceFilters`
- Input field `awsNativeIsEligibleForRdsProtectionFilter` was removed from input object type `AwsNativeRdsInstanceFilters`
- Input field `azureNativeIsEligibleForManagedDiskProtectionFilter` was removed from input object type `AzureNativeDiskFilters`
- Input field `azureNativeIsEligibleForVmProtectionFilter` was removed from input object type `AzureNativeVirtualMachineFilters`
- Input field `azureNativeIsEligibleForSqlDatabaseDbProtectionFilter` was removed from input object type `AzureSqlDatabaseFilters`
- Input field `azureNativeIsEligibleForSqlDatabaseServerProtectionFilter` was removed from input object type `AzureSqlDatabaseServerFilters`
- Input field `azureNativeIsEligibleForSqlMiDbProtectionFilter` was removed from input object type `AzureSqlManagedInstanceDatabaseFilters`
- Input field `azureNativeIsEligibleForSqlMiServerProtectionFilter` was removed from input object type `AzureSqlManagedInstanceServerFilters`
- Enum value Object was removed from enum `GroupByFieldEnum`
- Member TaskSummaryChart was removed from `Union` type ReportChartType
- Enum value EndDate was removed from enum `ReportTableColumnEnum`
- Enum value NumOfCanceled was removed from enum `ReportTableColumnEnum`
- Enum value NumOfExpected was removed from enum `ReportTableColumnEnum`
- Enum value NumOfFailed was removed from enum `ReportTableColumnEnum`
- Enum value NumOfSucceeded was removed from enum `ReportTableColumnEnum`
- Enum value StartDate was removed from enum `ReportTableColumnEnum`
- Member TaskSummaryTable was removed from `Union` type ReportTableType
- Enum value Date was removed from enum `SortByFieldEnum`
- Enum value NumCanceled was removed from enum `SortByFieldEnum`
- Enum value NumExpected was removed from enum `SortByFieldEnum`
- Enum value NumFailed was removed from enum `SortByFieldEnum`
- Enum value NumSucceeded was removed from enum `SortByFieldEnum`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- KubernetesNamespaceType object implements KubernetesLabelDescendant interface
- Argument objectTypeFilterParams: [ManagedObjectType!] added to field `Query.globalSearchResults`
- Argument sortBy: PoliciesDetailSortByField added to field `Query.policyDetails`
- Argument sortOrder: SortOrder added to field `Query.policyDetails`
- Member AwsWorkloadLocation was added to `Union` type SnappableLocationType

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "6 enum values added to enum `ActivityObjectTypeEnum`"

    - `AZURE_DEVOPS_ORGANIZATION`
    - `AZURE_DEVOPS_PROJECT`
    - `AZURE_DEVOPS_REPOSITORY`
    - `CLOUD_ACCOUNT`
    - `CLOUD_DIRECT_NAS_SHARE`
    - `CLOUD_DIRECT_NAS_SYSTEM`

- `PERMISSION_ASSESSMENT` enum value added to enum `ActivityTypeEnum`
- `QUARANTINE` enum value added to enum `ActivityTypeEnum`
??? note "3 enum values added to enum `AuditObjectType`"

    - `AZURE_DEVOPS_ORGANIZATION`
    - `AZURE_DEVOPS_PROJECT`
    - `AZURE_DEVOPS_REPOSITORY`

- `IDENTITY_ALERT` enum value added to enum `AuditType`
- `IDENTITY_VIOLATION` enum value added to enum `AuditType`
- `MANAGE_MODEL_ROUTER` enum value added to enum `AuthorizedOperation`
- `VIEW_MODEL_ROUTER` enum value added to enum `AuthorizedOperation`
??? note "6 enum values added to enum `EventObjectType`"

    - `AZURE_DEVOPS_ORGANIZATION`
    - `AZURE_DEVOPS_PROJECT`
    - `AZURE_DEVOPS_REPOSITORY`
    - `CLOUD_ACCOUNT`
    - `CLOUD_DIRECT_NAS_SHARE`
    - `CLOUD_DIRECT_NAS_SYSTEM`

- `PERMISSION_ASSESSMENT` enum value added to enum `EventType`
- `QUARANTINE` enum value added to enum `EventType`
??? note "4 enum values added to enum `HierarchyFilterField`"

    - `AWS_NATIVE_IS_ELIGIBLE_FOR_DYNAMODB_PROTECTION`
    - `AWS_NATIVE_IS_ELIGIBLE_FOR_EBS_PROTECTION`
    - `GOOGLE_WORKSPACE_ORG_UNIT`
    - `GOOGLE_WORKSPACE_USER_NAME_OR_EMAIL_ADDRESS`

- `GWS_USER_EMAIL_ADDRESS` enum value added to enum `HierarchySortByField`
- `GWS_USER_ORG_UNIT` enum value added to enum `HierarchySortByField`
- `PURVIEW` enum value added to enum `O365AppType`
- `MANAGE_MODEL_ROUTER` enum value added to enum `Operation`
- `VIEW_MODEL_ROUTER` enum value added to enum `Operation`
- `AKS_CUSTOM_PRIVATE_DNS_ZONE` enum value added to enum `PermissionsGroup`
- `SERVICE_ENDPOINT_AUTOMATION` enum value added to enum `PermissionsGroup`
- `CNP_OBJECT_CAPACITY_REPORT` enum value added to enum `PolarisReportViewType`
??? note "43 enum values added to enum `S3CompatibleSubType`"

    - `BACKBLAZE`
    - `CLOUDIAN`
    - `CYNNY_SPACE`
    - `DATACORE`
    - `DELL_POWERSCALE`
    - `DEUTSCHE_TELEKOM`
    - `DIMENSION_DATA`
    - `EXOSCALE`
    - `FASTWEB`
    - `HITACHI_ACCESS`
    - `HITACHI_HCP`
    - `HITACHI_HCP_OVA`
    - `HITACHI_HCS`
    - `HUAWEI_FUSIONSTORAGE`
    - `HUAWEI_OBS`
    - `HUAWEI_OCEANSTOR`
    - `IBM_SPECTRUM`
    - `IIJ_GIO`
    - `ILAND_CLOUD`
    - `MINIO`
    - `NETAPP_ONTAP`
    - `NUTANIX_OBJECTS`
    - `OPENIO`
    - `ORACLE_OCI`
    - `ORANGE_BUSINESS`
    - `OVHCLOUD`
    - `QSTAR_KALEIDOS`
    - `RED_HAT_CEPH`
    - `RSTOR`
    - `SCALITY_ARTESCA`
    - `SEAGATE_LYVE`
    - `SPC_CLOUD`
    - `STONEFLY`
    - `STORDATA`
    - `SWIFTSTACK`
    - `SWISSCOM`
    - `TELEFONICA`
    - `UGLOO`
    - `VAST_DATA`
    - `VIRTUSTREAM`
    - `VIVO_OPEN_CLOUD`
    - `WESTERN_DIGITAL`
    - `ZADARA`

- `AZURE_DEVOPS_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `INFORMIX_INSTANCE_OBJECT_TYPE` enum value added to enum `SlaObjectType`
- `IDENTITY_ALERT` enum value added to enum `UserAuditTypeEnum`
- `IDENTITY_VIOLATION` enum value added to enum `UserAuditTypeEnum`
??? note "30 types added"

    - `AddSharesToSystemInput`
    - `AddSharesToSystemReply`
    - `AssignCloudAccountToClusterInput`
    - `AssignCloudAccountToClusterReply`
    - `AwsWorkloadLocation`
    - `ClassificationPreview`
    - `DeleteKerberosCredentialInput`
    - `DeleteKerberosCredentialReply`
    - `DocumentAttribute`
    - `DocumentAttributeType`
    - `GetArchivalReaderInfoReq`
    - `GetArchivalReaderInfoResp`
    - `GetDataPreviewReply`
    - `GetDataPreviewRequest`
    - `GlobalSmbAuthSettings`
    - `KdcConfig`
    - `KdcCredential`
    - `ListCloudDirectSiteSettingsReq`
    - `ListCloudDirectSiteSettingsResp`
    - `PoliciesDetailSortByField`
    - `ReaderLocationRefreshState`
    - `ReaderRefreshStatus`
    - `SampleOutput`
    - `SampledColumn`
    - `SiteSettings`
    - `ThreatHuntSnapshotDetails`
    - `UpdateCertificateUsagesForCloudAccountInput`
    - `UpdateKerberosCredentialInput`
    - `UpdateKerberosCredentialReply`
    - `WanThrottleSettings`

- `isArchived` field added to `AssignedRscTag`
- `isEligibleForProtection` input field added to `AwsNativeEbsVolumeFilters`
- `isEligibleForProtection` input field added to `AwsNativeEc2InstanceFilters`
- `isEligibleForProtection` input field added to `AwsNativeRdsInstanceFilters`
- `createdDateTime` field added to `AzureAdNamedLocation`
- `modifiedDateTime` field added to `AzureAdNamedLocation`
??? note "3 fields added to `AzureExocomputeConfigValidationInfo`"

    - `isAksCustomPrivateDnsZoneDoesNotExist`
    - `isAksCustomPrivateDnsZoneInDifferentSubscription`
    - `isAksCustomPrivateDnsZoneInvalid`

- `aksCustomPrivateDnsZoneId` field added to `AzureExocomputeOptionalConfigInRegion`
- `isEligibleForProtection` input field added to `AzureNativeDiskFilters`
- `isEligibleForProtection` input field added to `AzureNativeVirtualMachineFilters`
- `isEligibleForProtection` input field added to `AzureSqlDatabaseFilters`
- `isEligibleForProtection` input field added to `AzureSqlDatabaseServerFilters`
- `isEligibleForProtection` input field added to `AzureSqlManagedInstanceDatabaseFilters`
- `isEligibleForProtection` input field added to `AzureSqlManagedInstanceServerFilters`
- `globalConfig` field added to `AzureSubscriptionWithExoConfigs`
- `isInternal` input field added to `CertificateImportRequestInput`
- `documentTypes` field added to `ClassificationPolicyDetail`
- `orionYaraRemoteProcessingEnabled` field added to `GetLambdaConfigReply`
- `agentPrimaryClusterUuid` field added to `HostSummary`
- `currentLockMethod` field added to `LockoutState`
- `activeDbFid` field added to `MssqlDatabaseVirtualGroup`
??? note "5 fields added to `Mutation`"

    - `addSharesToSystem`
    - `assignCloudAccountToCluster`
    - `deleteKerberosCredential`
    - `updateCertificateUsagesForCloudAccount`
    - `updateKerberosCredential`

??? note "3 fields added to `Query`"

    - `archivalReaderInfo`
    - `cloudDirectSiteSettings`
    - `dataPreview`

- `networkZoneName` input field added to `RouteDeletionConfigInput`
- `serviceAccountNativeId` field added to `RubrikManagedRcvGcpTarget`
- `isParent` field added to `SaasWorkloadField`
- `dedicatedHostId` input field added to `StartEc2InstanceSnapshotExportJobInput`
- `isPathQuarantined` field added to `ThreatHuntFileVersionMatchDetails`
- `snapshotDetail` field added to `ThreatHuntFileVersionMatchDetails`
- Input field `clusterUuid` of type `UUID`! was added to input object type `SetShareExclusionsInput`
- Input field `aksCustomPrivateDnsZoneId` of type `String` with default value "" was added to input object type `AzureExocomputeOptionalConfigInRegionInput`
- Input field `documentTypeIds` of type [UUID!] with default value [] was added to input object type `CreatePolicyInput`
- Input field `documentTypeIds` of type [UUID!] with default value [] was added to input object type `UpdatePolicyInput`
- Field `Query`.tableFilters is deprecated

## August 04, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `GlobalSlaReply`.backupLocationSpecs changed type from [BackupLocationSpec!]! to [BackupLocationSpec!]

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument backupLocationId: String added to field `AwsNativeDynamoDbTable.newestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeDynamoDbTable.oldestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeDynamoDbTable.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AwsNativeEbsVolume.newestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeEbsVolume.oldestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeEbsVolume.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AwsNativeEc2Instance.newestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeEc2Instance.oldestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeEc2Instance.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AwsNativeRdsInstance.newestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeRdsInstance.oldestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeRdsInstance.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AwsNativeS3Bucket.newestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeS3Bucket.oldestSnapshot`
- Argument backupLocationId: String added to field `AwsNativeS3Bucket.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AzureAdDirectory.newestSnapshot`
- Argument backupLocationId: String added to field `AzureAdDirectory.oldestSnapshot`
- Argument backupLocationId: String added to field `AzureAdDirectory.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AzureNativeManagedDisk.newestSnapshot`
- Argument backupLocationId: String added to field `AzureNativeManagedDisk.oldestSnapshot`
- Argument backupLocationId: String added to field `AzureNativeManagedDisk.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AzureNativeVirtualMachine.newestSnapshot`
- Argument backupLocationId: String added to field `AzureNativeVirtualMachine.oldestSnapshot`
- Argument backupLocationId: String added to field `AzureNativeVirtualMachine.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AzureSqlDatabaseDb.newestSnapshot`
- Argument backupLocationId: String added to field `AzureSqlDatabaseDb.oldestSnapshot`
- Argument backupLocationId: String added to field `AzureSqlDatabaseDb.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AzureSqlManagedInstanceDatabase.newestSnapshot`
- Argument backupLocationId: String added to field `AzureSqlManagedInstanceDatabase.oldestSnapshot`
- Argument backupLocationId: String added to field `AzureSqlManagedInstanceDatabase.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `AzureStorageAccount.newestSnapshot`
- Argument backupLocationId: String added to field `AzureStorageAccount.oldestSnapshot`
- Argument backupLocationId: String added to field `AzureStorageAccount.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `GcpNativeDisk.newestSnapshot`
- Argument backupLocationId: String added to field `GcpNativeDisk.oldestSnapshot`
- Argument backupLocationId: String added to field `GcpNativeDisk.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `GcpNativeGceInstance.newestSnapshot`
- Argument backupLocationId: String added to field `GcpNativeGceInstance.oldestSnapshot`
- Argument backupLocationId: String added to field `GcpNativeGceInstance.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `K8sNamespace.newestSnapshot`
- Argument backupLocationId: String added to field `K8sNamespace.oldestSnapshot`
- Argument backupLocationId: String added to field `K8sNamespace.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `M365BackupStorageGroup.newestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageGroup.oldestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageGroup.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `M365BackupStorageMailbox.newestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageMailbox.oldestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageMailbox.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `M365BackupStorageOnedrive.newestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageOnedrive.oldestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageOnedrive.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `M365BackupStorageOrg.newestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageOrg.oldestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageOrg.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `M365BackupStorageSite.newestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageSite.oldestSnapshot`
- Argument backupLocationId: String added to field `M365BackupStorageSite.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `MicrosoftGroup.newestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftGroup.oldestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftGroup.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `MicrosoftMailbox.newestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftMailbox.oldestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftMailbox.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `MicrosoftOnedrive.newestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftOnedrive.oldestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftOnedrive.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `MicrosoftOrg.newestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftOrg.oldestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftOrg.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `MicrosoftSite.newestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftSite.oldestSnapshot`
- Argument backupLocationId: String added to field `MicrosoftSite.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365Calendar.newestSnapshot`
- Argument backupLocationId: String added to field `O365Calendar.oldestSnapshot`
- Argument backupLocationId: String added to field `O365Calendar.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365Group.newestSnapshot`
- Argument backupLocationId: String added to field `O365Group.oldestSnapshot`
- Argument backupLocationId: String added to field `O365Group.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365Mailbox.newestSnapshot`
- Argument backupLocationId: String added to field `O365Mailbox.oldestSnapshot`
- Argument backupLocationId: String added to field `O365Mailbox.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365Onedrive.newestSnapshot`
- Argument backupLocationId: String added to field `O365Onedrive.oldestSnapshot`
- Argument backupLocationId: String added to field `O365Onedrive.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365Org.newestSnapshot`
- Argument backupLocationId: String added to field `O365Org.oldestSnapshot`
- Argument backupLocationId: String added to field `O365Org.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365SharepointDrive.newestSnapshot`
- Argument backupLocationId: String added to field `O365SharepointDrive.oldestSnapshot`
- Argument backupLocationId: String added to field `O365SharepointDrive.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365SharepointList.newestSnapshot`
- Argument backupLocationId: String added to field `O365SharepointList.oldestSnapshot`
- Argument backupLocationId: String added to field `O365SharepointList.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365Site.newestSnapshot`
- Argument backupLocationId: String added to field `O365Site.oldestSnapshot`
- Argument backupLocationId: String added to field `O365Site.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `O365Teams.newestSnapshot`
- Argument backupLocationId: String added to field `O365Teams.oldestSnapshot`
- Argument backupLocationId: String added to field `O365Teams.onDemandSnapshotCount`
- Argument backupLocationId: String added to field `PolarisHierarchySnappable.newestSnapshot`
- Argument backupLocationId: String added to field `PolarisHierarchySnappable.oldestSnapshot`
- Argument backupLocationId: String added to field `PolarisHierarchySnappable.onDemandSnapshotCount`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

??? note "3 enum values added to enum `AuthorizedOperation`"

    - `ADD_AWS_ROLE_CHAINING_CLOUD_ACCOUNT`
    - `DELETE_AWS_ROLE_CHAINING_CLOUD_ACCOUNT`
    - `EDIT_AWS_ROLE_CHAINING_CLOUD_ACCOUNT`

- `CLOUD_SSL_INSPECTION` enum value added to enum `CertificateUsage`
- `GCP_CLUSTER_NAME_LENGTH_CHECK` enum value added to enum `ClusterCreateValidations`
- `SALESFORCE_OBJECT` enum value added to enum `DataGovObjectType`
- `ECR_CONNECTIVITY` enum value added to enum `ExoHealthCheckType`
- `EKS_CONNECTIVITY` enum value added to enum `ExoHealthCheckType`
??? note "3 enum values added to enum `FlowErrorCode`"

    - `AZURE_SQL_ELASTIC_POOL_UNSUPPORTED`
    - `RDS_DB_PERSISTENT_OR_PERMANENT`
    - `RDS_DB_UNSUPPORTED_ENGINE`

??? note "8 enum values added to enum `HierarchyFilterField`"

    - `AZURE_NATIVE_IS_ELIGIBLE_FOR_BLOB_PROTECTION`
    - `AZURE_NATIVE_IS_ELIGIBLE_FOR_MANAGED_DISK_PROTECTION`
    - `AZURE_NATIVE_IS_ELIGIBLE_FOR_SQL_DATABASE_DB_PROTECTION`
    - `AZURE_NATIVE_IS_ELIGIBLE_FOR_SQL_DATABASE_SERVER_PROTECTION`
    - `AZURE_NATIVE_IS_ELIGIBLE_FOR_SQL_MI_DB_PROTECTION`
    - `AZURE_NATIVE_IS_ELIGIBLE_FOR_SQL_MI_SERVER_PROTECTION`
    - `AZURE_NATIVE_IS_ELIGIBLE_FOR_VM_PROTECTION`
    - `DOMAIN_CONTROLLER_BY_GUID`

??? note "3 enum values added to enum `Operation`"

    - `ADD_AWS_ROLE_CHAINING_CLOUD_ACCOUNT`
    - `DELETE_AWS_ROLE_CHAINING_CLOUD_ACCOUNT`
    - `EDIT_AWS_ROLE_CHAINING_CLOUD_ACCOUNT`

- `UNKNOWN_GCP_REGION` enum value added to enum `RcsRegionEnumType`
- `username` field added to `ActivitySeries`
- `isInternal` field added to `AddClusterCertificateReply`
??? note "19 types added"

    - `AttributeRecoveryConfig`
    - `AttributeRecoveryMode`
    - `AttributeRecoveryOptions`
    - `AzureNativeIsEligibleForManagedDiskProtectionFilter`
    - `AzureNativeIsEligibleForSqlDatabaseDbProtectionFilter`
    - `AzureNativeIsEligibleForSqlDatabaseServerProtectionFilter`
    - `AzureNativeIsEligibleForSqlMiDbProtectionFilter`
    - `AzureNativeIsEligibleForSqlMiServerProtectionFilter`
    - `AzureNativeIsEligibleForVmProtectionFilter`
    - `CloudAccountsCertificateInfo`
    - `CloudDirectCheckSharePathReq`
    - `CloudDirectCheckSharePathResp`
    - `CloudDirectCheckShareProtocolType`
    - `RcvGcpTargetTemplate`
    - `RcvRedundancyConversionStatus`
    - `RcvRedundancyConversionType`
    - `RubrikManagedRcvGcpTarget`
    - `ThreatHuntFileVersionMatchDetails`
    - `UserMfaStatus`

- `roleChainingAccountId` input field added to `AwsCloudAccountsMigrateInitiateInput`
- `sslInspectionCertificates` field added to `AwsExocomputeConfig`
- `azureNativeIsEligibleForManagedDiskProtectionFilter` input field added to `AzureNativeDiskFilters`
- `azureNativeIsEligibleForVmProtectionFilter` input field added to `AzureNativeVirtualMachineFilters`
- `azureNativeIsEligibleForSqlDatabaseDbProtectionFilter` input field added to `AzureSqlDatabaseFilters`
- `azureNativeIsEligibleForSqlDatabaseServerProtectionFilter` input field added to `AzureSqlDatabaseServerFilters`
- `azureNativeIsEligibleForSqlMiDbProtectionFilter` input field added to `AzureSqlManagedInstanceDatabaseFilters`
- `azureNativeIsEligibleForSqlMiServerProtectionFilter` input field added to `AzureSqlManagedInstanceServerFilters`
- `forceDelete` input field added to `DeleteK8sClusterInput`
- `mtime` field added to `FileMatch`
- `shouldOverrideClusterWideBlocklistedFilesystemPaths` field added to `FilesetTemplateCreate`
- `templateBlocklistedFilesystemPaths` field added to `FilesetTemplateCreate`
- `shouldOverrideClusterWideBlocklistedFilesystemPaths` input field added to `FilesetTemplateCreateInput`
- `templateBlocklistedFilesystemPaths` input field added to `FilesetTemplateCreateInput`
- `shouldOverrideClusterWideBlocklistedFilesystemPaths` input field added to `FilesetTemplatePatchInput`
- `templateBlocklistedFilesystemPaths` input field added to `FilesetTemplatePatchInput`
- `k8sProtectionLabelFid` field added to `KubernetesVirtualMachine`
- `k8sProtectionLabelName` field added to `KubernetesVirtualMachine`
- `skippedItemCount` field added to `O365SiteSpecificSnapshot`
- `cloudDirectCheckSharePath` field added to `Query`
- `isInternal` input field added to `QueryCertificatesInput`
- `pemFile` input field added to `QueryCertificatesInput`
- `attributeRecoveryMode` input field added to `RestoreAzureAdObjectsWithPasswordsInput`
- `attributeRecoveryOptions` input field added to `RestoreAzureAdObjectsWithPasswordsInput`
- `networkZoneName` field added to `RouteConfig`
- `networkZoneName` input field added to `RouteConfigInput`
- `conversionOpt` field added to `RubrikManagedRcsTarget`
- `fileVersionMatchDetails` field added to `ThreatHuntingObjectFileMatch`
- `mfaStatus` field added to `TotpStatus`
- `redundancyOpt` input field added to `UpdateCloudNativeRcvAzureStorageSettingInput`
- `updateChildVaultsOpt` input field added to `UpdateCloudNativeRcvAzureStorageSettingInput`
- `redundancy` input field added to `UpdateRcvTargetInput`
??? note "3 fields added to `User`"

    - `directlyAssignedRoles`
    - `inheritedRoles`
    - `isEmailEnabled`

- Input field `gcpImageId` of type `String` with default value "" was added to input object type `AddNodesToCloudClusterInput`
- Input field `userSelectedNfsInterfaces` of type [String!] with default value [] was added to input object type `NasSystemUpdateInput`
- Input field `userSelectedSmbInterfaces` of type [String!] with default value [] was added to input object type `NasSystemUpdateInput`
- Input field `decommissionedNutanixClusters` of type [NutanixClustersListElementInput!] with default value [] was added to input object type `NutanixPrismCentralPatchInput`
- Input field `userSelectedNfsInterfaces` of type [String!] with default value [] was added to input object type `UpdateNasNamespaceInputInput`
- Input field `userSelectedSmbInterfaces` of type [String!] with default value [] was added to input object type `UpdateNasNamespaceInputInput`
- Input field `userSelectedInterfaces` of type [String!] with default value [] was added to input object type `UpdateNasShareInput`
- Enum value AwsCloudExternalArtifact.EXOCOMPUTE_EKS_MASTERNODE_INSTANCE_PROFILE was deprecated with reason Instance profile corresponds to worker node in an EKS cluster, please use EXOCOMPUTE_EKS_WORKERNODE_INSTANCE_PROFILE instead.
- Input field `archivalLocationId` of type [String!] was added to input object type `PolarisSnapshotFilterInput`

## July 28, 2025

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument aggregationType: NodeStatsAggregationType added to field `Cluster.clusterNodeStats`
- Input field `GcpCloudAccountAddManualAuthProjectInput.featuresWithPermissionGroups` default value changed from [] to undefined
- Argument scanResultCategoriesFilter: [ScanResultCategory!] added to field `Query.policyObjs`
- Argument scanResultErrorCodesFilter: [FlowErrorCode!] added to field `Query.policyObjs`
- Enum value SnapshotQueryFilterField.IS_ARCHIVED was deprecated with reason A snapshot can potentially be uploaded to multiple archival locations. This field does not give the archival status of the snapshot - whether it is uploaded to all the archival locations or partially uploaded to a few locations. Hence, this filter field is deprecated and would be removed subsequently. Please use a combination of ARCHIVAL_LOCATION_IDS and SOURCE_SNAPSHOT_IDS fields instead.
- Enum value SnapshotQueryFilterField.SLA_ID was deprecated with reason There is no concept of SLA ID on a snapshot. SLA is assigned to an object and snapshots are taken based on the configuration of the SLA Domain at that point of time. However, SLA configurations may change at a later point in time, without reflecting the change on the snapshot, if not retroactively assigned. Hence, this filter field is deprecated and would be removed subsequently.

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `ENTRAID_SERVICE_PRINCIPAL_API_PERMISSION` enum value added to enum `AccessMethod`
- `CLOUD_DIRECT_NAS_SHARE` enum value added to enum `AuditObjectType`
- `DISABLING` enum value added to enum `CloudAccountStatus`
??? note "5 enum values added to enum `ExoHealthCheckType`"

    - `AUTOSCALER_CONNECTIVITY`
    - `EC2_CONNECTIVITY`
    - `HOST_CONNECTIVITY`
    - `KMS_CONNECTIVITY`
    - `STS_CONNECTIVITY`

- `SENSITIVE_DATA_MONITORING_CLOUD_UNSTRUCTURED` enum value added to enum `ProductName`
- `CLOUD_DIRECT_NAS_SHARE` enum value added to enum `UserAuditObjectTypeEnum`
- `s3BackupBucket` field added to `AwsNativeDynamoDbTable`
- `recoveryPlansInfo` field added to `AwsNativeEc2Instance`
- `snapshotStartTime` field added to `AwsNativeS3SpecificSnapshot`
- `firstZeusSnapshotTime` field added to `AzureAdDirectory`
- `entraIdGroupId` field added to `AzureCloudAccountTenantWithExoConfigs`
- `isQuarantineProcessing` field added to `CdmSnapshot`
- `isQuarantineProcessing` field added to `ClosestSnapshotDetail`
- `isQuarantineProcessing` field added to `CloudDirectSnapshot`
- `NodeStatsAggregationType` type added
- `isQuarantineProcessing` field added to `PolarisSnapshot`
- `totalDocumentTypes` field added to `PolicyDetail`
- `cloudAccountId` input field added to `SetCustomerTagsInput`
- `hasFileVersionInfo` field added to `ThreatHuntDetailsV2`
- Input field `ociImageId` of type `String` with default value "" was added to input object type `AddNodesToCloudClusterInput`
- Input field `archivalDataSourceIds` of type [String!] was added to input object type `CreateAwsReaderTargetInput`
- Input field `archivalDataSourceIds` of type [String!] was added to input object type `CreateAzureReaderTargetInput`
- Input field `archivalDataSourceIds` of type [String!] was added to input object type `CreateGcpReaderTargetInput`
- Input field `archivalDataSourceIds` of type [String!] was added to input object type `CreateGlacierReaderTargetInput`
- Input field `archivalDataSourceIds` of type [String!] was added to input object type `CreateNfsReaderTargetInput`
- Input field `archivalDataSourceIds` of type [String!] was added to input object type `CreateRcsReaderTargetInput`
- Input field `archivalDataSourceIds` of type [String!] was added to input object type `CreateS3CompatibleReaderTargetInput`
- Input field `archivalDataSourceIds` of type [String!] was added to input object type `CreateTapeReaderTargetInput`
- Field `isQuarantineProcessing` was added to interface GenericSnapshot

## July 21, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `PHYSICAL_HOSTS` enum value removed from enum `DataViewTypeEnum`
- Input field `GcpCloudAccountAddManualAuthProjectInput.features` changed type from [CloudAccountFeature!]! to [CloudAccountFeature!]

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `CROWDSTRIKE` enum value added to enum `FeedType`
- `KNOWN_ISSUES` enum value added to enum `HelpContentSource`
- `AWS_NATIVE_REGION_NON_EMPTY` enum value added to enum `HierarchyFilterField`
- `AZURE_NATIVE_REGION_NON_EMPTY` enum value added to enum `HierarchyFilterField`
??? note "3 enum values added to enum `HierarchyObjectTypeEnum`"

    - `AZURE_DEVOPS_ORGANIZATION`
    - `AZURE_DEVOPS_PROJECT`
    - `AZURE_DEVOPS_REPOSITORY`

- `AZURE_DEVOPS_ROOT` enum value added to enum `InventorySubHierarchyRootEnum`
??? note "3 enum values added to enum `ManagedObjectType`"

    - `AZURE_DEVOPS_ORGANIZATION`
    - `AZURE_DEVOPS_PROJECT`
    - `AZURE_DEVOPS_REPOSITORY`

- `AZURE_DEVOPS_REPOSITORY` enum value added to enum `ObjectTypeEnum`
- `DSPM_CLOUD` enum value added to enum `ProductName`
- `DSPM_O365` enum value added to enum `ProductName`
??? note "13 types added"

    - `AddKerberosCredentialInput`
    - `AddKerberosCredentialReply`
    - `AwsNativeAccountEnabledFeature`
    - `AwsNativeRegionNonEmptyFilter`
    - `AzureNativeRegionNonEmptyFilter`
    - `DeleteSnapshotsInput`
    - `DeleteSnapshotsOfObjectsInput`
    - `GcpGetResourceSetupTemplateReply`
    - `GcpGetResourceSetupTemplateReq`
    - `KdcConfigInput`
    - `ProjectIdToServiceAccount`
    - `ProjectIdToServiceAccountEntry`
    - `ProjectWithFeatures`

- `isComplianceImmutabilityEnabled` field added to `ArchivalSpec`
- `enabledFeatures` field added to `AwsNativeAccount`
- `enabledFeatures` field added to `AwsNativeAccountDetails`
- `effectiveSlaFilter` input field added to `AwsNativeRegionFilters`
- `nonEmptyFilter` input field added to `AwsNativeRegionFilters`
- `nonEmptyFilter` input field added to `AzureNativeRegionFilters`
- `isComplianceImmutabilityEnabled` field added to `BackupLocationSpec`
- `optionalHealthChecks` input field added to `CreateAwsExocomputeConfigsInput`
- `effectiveServiceAccount` field added to `GcpCloudAccountProject`
- `subdomain` field added to `LookupAccountReply`
- `isFullSnapshot` field added to `MongoSourceAppMetadata`
??? note "3 fields added to `Mutation`"

    - `addKerberosCredential`
    - `deleteSnapshots`
    - `deleteSnapshotsOfObjects`

- `resourceInfo` field added to `PhysicalHost`
- `resourceInfo` field added to `PhysicalHostMetadata`
- `archivalLocationName` field added to `PolarisSnapshot`
- `gcpGetResourceSetupTemplate` field added to `Query`
- `optionalHealthChecks` input field added to `UpdateAwsExocomputeConfigsInput`
- Input field `isComplianceImmutabilityEnabled` of type `Boolean` with default value false was added to input object type `ArchivalSpecInput`
- Input field `vpc` of type `String` with default value "" was added to input object type `AwsVmConfig`
- Input field `vpc` of type `String` with default value "" was added to input object type `AwsVmNetworkConfig`
- Input field `isComplianceImmutabilityEnabled` of type `Boolean` with default value false was added to input object type `BackupLocationSpecInput`
- Input field `featuresWithPermissionGroups` of type [FeatureWithPermissionsGroups!] with default value [] was added to input object type `GcpCloudAccountAddManualAuthProjectInput`

## July 14, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- Field `DlpConfig`.policies changed type from [String!] to [String!]!
- Field `DlpConfig`.serviceAccountId changed type from `String` to `String`!
- Field `DlpConfig`.serviceAccountName changed type from `String` to `String`!

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `ISRAELCENTRAL` enum value added to enum `AzureAdRegion`
- `GCP_NATIVE_DISK` enum value added to enum `DataGovObjectType`
- `GCP_NATIVE_GCE_INSTANCE` enum value added to enum `DataGovObjectType`
??? note "5 enum values added to enum `HierarchySortByField`"

    - `AWS_NATIVE_REGION_DYNAMODB_TABLE_COUNT`
    - `AWS_NATIVE_REGION_EBS_VOLUME_COUNT`
    - `AWS_NATIVE_REGION_EC2_INSTANCE_COUNT`
    - `AWS_NATIVE_REGION_RDS_INSTANCE_COUNT`
    - `AWS_NATIVE_REGION_S3_BUCKET_COUNT`

- `INFORMIX` enum value added to enum `InventoryCard`
- `ROW_ACTION_BUTTON` enum value added to enum `MetadataKey`
- `SPECIFIC_OBJECT_LIST_AND_DETAILS` enum value added to enum `ReaderRetrievalMethod`
- `PURE_FB` enum value added to enum `S3CompatibleSubType`
- `WASABI` enum value added to enum `S3CompatibleSubType`
- `awsRegions` field added to `AwsNativeAccount`
??? note "29 types added"

    - `AwsNativeHierarchyObjectCommon`
    - `AwsNativeRegionFilters`
    - `AwsNativeRegionHierarchyObject`
    - `AwsNativeRegionHierarchyObjectConnection`
    - `AwsNativeRegionHierarchyObjectEdge`
    - `AwsNativeRegionNameSubstringFilter`
    - `AwsNativeRegionSortFields`
    - `BackupLocationSpec`
    - `CcProvisionMetadataReply`
    - `CcProvisionMetadataReq`
    - `CertificateInfoInput`
    - `CloudDirectLatencyThresholdConfig`
    - `CloudDirectNetworkOverrideConfig`
    - `CloudDirectNetworkOverrideProtocol`
    - `CloudDirectProtocolNetworkConfig`
    - `CloudDirectSystemRescanInput`
    - `CloudDirectSystemRescanReply`
    - `CloudNativeCertificateInfo`
    - `DataHosts`
    - `Exclusion`
    - `GetAzureExocomputeNetworkSetupTemplateReply`
    - `GetAzureExocomputeNetworkSetupTemplateReq`
    - `ListCertificateCloudAccountMappingsResp`
    - `NamespaceOverrides`
    - `SetCloudDirectNamespaceOverrideInput`
    - `SetCloudDirectSystemOverrideInput`
    - `SetShareExclusionsInput`
    - `SystemOverrides`
    - `UpdateCertificateCloudAccountMappingsInput`

- `lambdaRoleName` input field added to `AwsRoleCustomization`
- `lambdaRolePath` input field added to `AwsRoleCustomization`
- `lambdaRoleName` field added to `AwsRoleCustomizationResponseType`
- `lambdaRolePath` field added to `AwsRoleCustomizationResponseType`
??? note "5 fields added to `CloudDirectNasNamespace`"

    - `nfs4Hosts`
    - `nfsHosts`
    - `overrides`
    - `s3Hosts`
    - `smbHosts`

??? note "5 fields added to `CloudDirectNasSystem`"

    - `nfs4Hosts`
    - `nfsHosts`
    - `overrides`
    - `s3Hosts`
    - `smbHosts`

- `backupLocationSpecs` field added to `GlobalSlaReply`
- `shouldSddThroughRba` field added to `HostDetail`
- `shouldSddThroughRba` input field added to `HostRegisterInput`
- `shouldSddThroughRba` input field added to `HostUpdateInput`
??? note "5 fields added to `Mutation`"

    - `cloudDirectSystemRescan`
    - `setCloudDirectNamespaceOverride`
    - `setCloudDirectSystemOverride`
    - `setShareExclusions`
    - `updateCertificateCloudAccountMappings`

??? note "3 fields added to `Query`"

    - `azureExocomputeNetworkSetupTemplate`
    - `ccProvisionMetadata`
    - `listCertificateCloudAccountMappings`

- `hierarchyObject` field added to `VmRecoveryJobInfo`
- Enum value HierarchyFilterField.SAASAPPS_IS_RECOVERY_TARGET_ONLY was deprecated with reason use `SAASAPPS_ORGANIZATION_SCOPE` instead.
- Enum value HierarchySortByField.AZURE_DISK_ATTACHED_VM was deprecated with reason This field is deprecated and no longer used.

## July 07, 2025

### ⚠️ Breaking Changes

*Requests that worked before may now fail. RSC updates automatically, so check whether your integrations use anything listed here.*

- `dummyFieldWithAdminOnlyTag` field removed from `Query`

### ⚡ May Require Changes

*Your requests still work. Deprecations and shifted defaults to plan around.*

- Argument workloadHierarchy: WorkloadLevelHierarchy added to field `Query.azureNativeSubscription`

### ✨ Additions

*Purely additive. Nothing you send today stops working. If you switch exhaustively on an enum, add a default case for newly added values.*

- `CLOUD_ACCOUNT_OCI` enum value added to enum `CloudAccountType`
??? note "7 enum values added to enum `HierarchyFilterField`"

    - `DATA_TYPES`
    - `IS_MICROSOFT_TEAMS_SITE`
    - `K8S_PS_CREATION_TYPE`
    - `K8S_PS_SCOPE_TYPE`
    - `RECOVERY_PLAN_AWS_REGION`
    - `RECOVERY_PLAN_AWS_SOURCE_ACCOUNT`
    - `RECOVERY_PLAN_AWS_TARGET_ACCOUNT`

- `AUTOMATED_NETWORKING_SETUP` enum value added to enum `PermissionsGroup`
- `REDUNDANCY_CONVERSION_STATUS` enum value added to enum `TargetQueryFilterField`
??? note "72 types added"

    - `ActionTypes`
    - `AddOpsManagerManagedMongoSourceInput`
    - `AddOpsManagerMongoSourceResponse`
    - `AppCredsState`
    - `ArchivalHealthCheckParamsInput`
    - `AzureNativeRegionFilters`
    - `AzureNativeRegionManagedObject`
    - `AzureNativeRegionManagedObjectConnection`
    - `AzureNativeRegionManagedObjectEdge`
    - `AzureNativeRegionSortFields`
    - `BasicOracleSnapshotSummary`
    - `CloudDirectAddSubdirBackupInput`
    - `CloudDirectAddSubdirBackupReply`
    - `CloudDirectDeleteGlobalSmbUserInput`
    - `CloudDirectExclusion`
    - `CloudDirectExclusionWarnings`
    - `CloudDirectOfflineFilesBehaviour`
    - `CloudDirectSetGlobalSmbAuthInput`
    - `CloudDirectSetGlobalSmbAuthReply`
    - `CloudDirectSetWanThrottleSettingsInput`
    - `CloudDirectSetWanThrottleSettingsReply`
    - `CloudDirectSystemDeleteInput`
    - `CloudDirectValidateSubdirInput`
    - `CloudDirectValidateSubdirReply`
    - `CreateOnDemandMongoDatabaseSnapshotInput`
    - `CreateOpsManagerManagedSourceOnDemandSnapshotInput`
    - `ExoHealthCheckCategory`
    - `ExoHealthCheckStatus`
    - `ExoHealthCheckType`
    - `ExocomputeCloudType`
    - `ExocomputeGetSupportedHealthChecksReply`
    - `ExocomputeGetSupportedHealthChecksReq`
    - `ExocomputeHealthChecksReply`
    - `ExocomputeHealthChecksReq`
    - `FeatureFlagAttributeInput`
    - `FlagAttribute`
    - `FlowErrorCode`
    - `GcpProjectThreatAnalyticsEnablement`
    - `GeneralAction`
    - `GeneralActionName`
    - `GetHealthCheckErrorReportReply`
    - `GetHealthCheckErrorReportReq`
    - `GetPossibleSnapshotLocationsForObjectsInput`
    - `GetPossibleSnapshotLocationsForObjectsResp`
    - `GetValidOpsManagerManagedRestoreTargetsForSnapshotInput`
    - `HealthCheckResult`
    - `HealthCheckResultDetails`
    - `KeyValuePair`
    - `LinkAction`
    - `MongoOnDemandDatabaseSnapshotConfigInput`
    - `MongoOpsManagerManagedSourceRecoveryRequestConfigInput`
    - `MongoOpsManagerRestoreTargetsForSnapshot`
    - `MongoOpsManagerRestoreTargetsForSnapshotListResponse`
    - `MongoOpsManagerSourceAddRequestConfigInput`
    - `MongoOpsManagerSourceOnDemandSnapshotConfigInput`
    - `MongoOpsManagerSourcePatchRequestConfigInput`
    - `OptionalHealthChecksInput`
    - `OracleRecoverableRangeMinimal`
    - `OracleRecoverableRangeMinimalResponse`
    - `OracleRecoverableRangesMinimalInput`
    - `PatchOpsManagerManagedMongoSourceInput`
    - `PutOpsManagerManagedMongoSourceInput`
    - `RecoverOpsManagerManagedMongoSourceInput`
    - `ScanErrorInfo`
    - `ScanResultCategory`
    - `ScanResultDetails`
    - `SetCloudDirectGlobalSmbSettingsInput`
    - `SetCloudDirectGlobalSmbSettingsReply`
    - `ShoppingCartAction`
    - `SnapshotLocation`
    - `TextAction`
    - `TextWithActions`

- `optionalHealthChecks` input field added to `AddAzureCloudAccountExocomputeConfigurationsInput`
- `podSubnetId` input field added to `AwsExocomputeSubnetInputType`
- `podSubnetId` field added to `AwsExocomputeSubnetType`
- `appCertificateExpiry` input field added to `InsertCustomerO365AppInput`
- `appSecretExpiry` input field added to `InsertCustomerO365AppInput`
??? note "13 fields added to `Mutation`"

    - `addOpsManagerManagedMongoSource`
    - `cloudDirectAddSubdirBackup`
    - `cloudDirectDeleteGlobalSmbUser`
    - `cloudDirectSetGlobalSmbAuth`
    - `cloudDirectSetWanThrottleSettings`
    - `cloudDirectSystemDelete`
    - `cloudDirectValidateSubdir`
    - `createOnDemandMongoDatabaseBackup`
    - `createOpsManagerManagedMongoSourceOnDemandSnapshot`
    - `patchOpsManagerManagedMongoSource`
    - `recoverOpsManagerManagedMongoSource`
    - `retryAddOpsManagerManagedMongoSource`
    - `setCloudDirectGlobalSmbSettings`

- `credsState` field added to `O365App`
- `scanErrorInfo` field added to `PolicyObj`
??? note "8 fields added to `Query`"

    - `azureNativeRegions`
    - `azureNativeResourceGroupForSql`
    - `exocomputeGetSupportedHealthChecks`
    - `exocomputeHealthChecks`
    - `healthCheckErrorReport`
    - `mongoRestoreTargetsForSnapshot`
    - `oracleRecoverableRangesMinimal`
    - `possibleSnapshotLocationsForObjects`

- `backupTriggerType` field added to `SapHanaDatabase`
- `backupTriggerType` field added to `SapHanaSystem`
- `gcpProjects` field added to `ThreatAnalyticsEnablement`
- `optionalHealthChecks` input field added to `TriggerExocomputeHealthCheckInput`
- Enum value CloudAccountFeature.AZURE_LAMINAR_OUTPOST_APPLICATION was deprecated with reason Use LAMINAR_OUTPOST_APPLICATION instead.)
- Enum value CloudAccountFeature.AZURE_LAMINAR_OUTPOST_MANAGED_IDENTITY was deprecated with reason Use LAMINAR_OUTPOST_MANAGED_IDENTITY instead.)
- Enum value CloudAccountFeature.AZURE_LAMINAR_TARGET_APPLICATION was deprecated with reason Use LAMINAR_TARGET_APPLICATION instead.)
- Enum value CloudAccountFeature.AZURE_LAMINAR_TARGET_MANAGED_IDENTITY was deprecated with reason Use LAMINAR_TARGET_MANAGED_IDENTITY instead.)
