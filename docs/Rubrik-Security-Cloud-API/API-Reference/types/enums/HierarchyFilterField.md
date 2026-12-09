# HierarchyFilterField

Fields for filtering hierarchy objects.

## Values

| Value | Description |
|-------|-------------|
| ACTIVE_DIRECTORY_DOMAIN_NAME | Filter by name of an Active Directory domain. |
| ACTIVE_DIRECTORY_DOMAIN_SID | Filter by the SID of the Active Directory domain. |
| ACTIVE_DIRECTORY_FOREST_BY_ROOT_DOMAIN_SID | Filter by the SID of Active Directory Forest. |
| ANCESTOR_ID | Filter the managed objects based on the ancestor IDs. |
| AWS_INSTANCE_CC_OR_CNP_RBS_CONNECTION_STATUS | Filter AWS EC2 instances based on RBS connection status. |
| AWS_NATIVE_ACCOUNT_ENABLED_FEATURE | Filter AWS native accounts based on the features enabled for them. |
| AWS_NATIVE_ACCOUNT_ID | Filter by AWS account ID. |
| AWS_NATIVE_ACCOUNT_SERVICE_TYPE | Filter AWS native accounts and their child objects (EC2, EBS, RDS, S3, DynamoDB) by BaaS or non-BaaS service type. Use texts param with values "BAAS" or "NON_BAAS". |
| AWS_NATIVE_CLOUD_TYPE | Filter by the AWS Cloud Type. |
| AWS_NATIVE_EBS_OUTPOST_ARN | Filter EBS volumes by AWS Outpost ARN. |
| AWS_NATIVE_EC2_INSTANCE_ID | ID of the AWS native EC2 instance (Rubrik ID), applicable for filtering EBS volumes with their EC2 instance IDs. Applicable only if the object type is AwsNativeEbsVolume. |
| AWS_NATIVE_EC2_OUTPOST_ARN | Filter EC2 instances by AWS Outpost ARN. |
| AWS_NATIVE_FEATURE_CONNECTED_STATUS | Filter those objects for which the given AWS feature status is connected. |
| AWS_NATIVE_IS_ELIGIBLE_FOR_DYNAMODB_PROTECTION | Filter DynamoDB workloads by their eligibility for protection. Eligibility is determined by whether the AWS native account is not archived and has the protection feature enabled for DynamoDB. |
| AWS_NATIVE_IS_ELIGIBLE_FOR_EBS_PROTECTION | Filter EBS workloads by their eligibility for protection. Eligibility is determined by whether the AWS native account is not archived and has the protection feature enabled for EBS. |
| AWS_NATIVE_IS_ELIGIBLE_FOR_EC2_PROTECTION | Filter EC2 workloads by their eligibility for protection. Eligibility is determined by whether the AWS native account is not archived and has the protection feature enabled for EC2. |
| AWS_NATIVE_IS_ELIGIBLE_FOR_RDS_PROTECTION | Filter RDS workloads by their eligibility for protection. Eligibility is determined by whether the AWS native account is not archived and has the protection feature enabled for RDS. |
| AWS_NATIVE_IS_ELIGIBLE_FOR_S3_PROTECTION | Filter S3 workloads by their eligibility for protection. Eligibility is determined by whether the AWS native account is not archived and has the protection feature enabled for S3. |
| AWS_NATIVE_RDS_DB_ENGINE | Filter by RDS Instace DB Engine. |
| AWS_NATIVE_RDS_DB_INSTANCE_CLASS | Filter by RDS Instance DB Instance Class. |
| AWS_NATIVE_REGION_NON_EMPTY | Filter AWS native regions that have at least one workload. A region is considered non-empty if any of its workload counters, such as ec2_instance_count, ebs_volume_count, rds_instance_count, s3_bucket_count, dynamo_db_table_count, glue_iceberg_catalog_count, glue_iceberg_database_count, glue_iceberg_table_count, s3_tables_iceberg_catalog_count, s3_tables_iceberg_namespace_count, or s3_tables_iceberg_table_count, are greater than zero. |
| AWS_REGION | Filter by AWSAccount.aws_region_spec.region, EC2Instance.region, and EBSVolume.region. |
| AWS_TAG | Filter by aws_native_tags. |
| AWS_VPC_ID *(deprecated: Use EC2_INSTANCE_VPC_ID or RDS_INSTANCE_VPC_ID instead.)* | Filter by VPC ID. |
| AZURE_BLOB_STORAGE_ACCOUNT_ACCESS_TIER | Filter Azure storage accounts by access tier. |
| AZURE_BLOB_STORAGE_ACCOUNT_HNS_STATUS | Filter Azure storage accounts by hierarchical namespace status. |
| AZURE_BLOB_STORAGE_ACCOUNT_RG_NAME | Filter Azure storage accounts by resource group name. |
| AZURE_BLOB_STORAGE_ACCOUNT_SUBSCRIPTION_ID | Filter Azure storage accounts by subscription ID. |
| AZURE_COSMOS_NOSQL_ACCOUNT_RG_NAME | Filter Azure Cosmos NoSQL accounts by the name of their resource group. |
| AZURE_COSMOS_NOSQL_ACCOUNT_SUBSCRIPTION_ID | Filter Azure Cosmos NoSQL accounts by the Rubrik ID of their subscription. |
| AZURE_COSMOS_NOSQL_CONTAINER_ACCOUNT_NAME | Filter Azure Cosmos NoSQL containers by the name of their ancestor account, denormalized onto the container as a property. |
| AZURE_COSMOS_NOSQL_CONTAINER_CONTINUOUS_BACKUP_ENABLED | Filter Azure Cosmos NoSQL containers on whether the ancestor account uses continuous backup. Use texts param with values "true" or "false". |
| AZURE_COSMOS_NOSQL_CONTAINER_DATABASE_NAME | Filter Azure Cosmos NoSQL containers by the name of their parent database, denormalized onto the container as a property. |
| AZURE_COSMOS_NOSQL_CONTAINER_NAME_OR_NATIVE_ID | Filter Azure Cosmos NoSQL containers by native ID or name. |
| AZURE_COSMOS_NOSQL_CONTAINER_RG_NAME | Filter Azure Cosmos NoSQL containers by the name of the resource group of the account that owns their parent database. |
| AZURE_COSMOS_NOSQL_CONTAINER_SUBSCRIPTION_ID | Filter Azure Cosmos NoSQL containers by the Rubrik ID of the subscription of the account that owns their parent database. |
| AZURE_COSMOS_NOSQL_DATABASE_ACCOUNT_NAME | Filter Azure Cosmos NoSQL databases by the name of their parent account, denormalized onto the database as a property. |
| AZURE_COSMOS_NOSQL_DATABASE_RG_NAME | Filter Azure Cosmos NoSQL databases by the name of the resource group of their parent account. |
| AZURE_COSMOS_NOSQL_DATABASE_SUBSCRIPTION_ID | Filter Azure Cosmos NoSQL databases by the Rubrik ID of the subscription of their parent account. |
| AZURE_DISK_ATTACHED_VM | Filter Azure disks by ID of the attached virtual machine. |
| AZURE_DISK_CRG_NAME | Filter Azure disks by common resource group name. |
| AZURE_DISK_CRG_SUBSCRIPTION_ID | Filter Azure disks on subscription ID of common resource group. |
| AZURE_DISK_SIZE | Filter Azure disks on Disk size. |
| AZURE_DISK_SUBSCRIPTION_ID *(deprecated: Use AZURE_DISK_CRG_SUBSCRIPTION_ID instead.)* | Filter Azure disks by subscription ID. |
| AZURE_DISK_TYPE | Filter Azure disks on Disk type. |
| AZURE_NATIVE_DISK_EXOCOMPUTE_CONNECTED | Filters Azure disks whose regions have a "CONNECTED" exocompute. |
| AZURE_NATIVE_DISK_INDEXING_STATUS | Filter by the "indexing status" of Azure disks. |
| AZURE_NATIVE_IS_ELIGIBLE_FOR_BLOB_PROTECTION | Filter Blob storage workloads by their eligibility for protection. Eligibility is determined by whether the Azure native subscription is not archived and has the protection feature enabled for Blob. |
| AZURE_NATIVE_IS_ELIGIBLE_FOR_MANAGED_DISK_PROTECTION | Filter Managed Disk workloads by their eligibility for protection. Eligibility is determined by whether the Azure native subscription is not archived and has the protection feature enabled for Managed Disk. |
| AZURE_NATIVE_IS_ELIGIBLE_FOR_SQL_DATABASE_DB_PROTECTION | Filter SQL Database DB workloads by their eligibility for protection. Eligibility is determined by whether the Azure native subscription is not archived and has the protection feature enabled for SQL Database DB. |
| AZURE_NATIVE_IS_ELIGIBLE_FOR_SQL_DATABASE_SERVER_PROTECTION | Filter SQL Database server workloads by their eligibility for protection. Eligibility is determined by whether the Azure native subscription is not archived and has the protection feature enabled for SQL Database server. |
| AZURE_NATIVE_IS_ELIGIBLE_FOR_SQL_MI_DB_PROTECTION | Filter SQL MI DB workloads by their eligibility for protection. Eligibility is determined by whether the Azure native subscription is not archived and has the protection feature enabled for SQL MI DB. |
| AZURE_NATIVE_IS_ELIGIBLE_FOR_SQL_MI_SERVER_PROTECTION | Filter SQL MI server workloads by their eligibility for protection. Eligibility is determined by whether the Azure native subscription is not archived and has the protection feature enabled for SQL MI server. |
| AZURE_NATIVE_IS_ELIGIBLE_FOR_VM_PROTECTION | Filter Virtual Machine workloads by their eligibility for protection. Eligibility is determined by whether the Azure native subscription is not archived and has the protection feature enabled for Virtual Machine. |
| AZURE_NATIVE_REGION_NON_EMPTY | Filter Azure native regions that have at least one workload. A region is considered non-empty if any of its workload counters, such as vms_count, disks_count, azure_sql_database_db_count, azure_sql_managed_instance_db_count or storage_account_count are greater than zero. |
| AZURE_NATIVE_SUBSCRIPTION_ENABLED_FEATURE | Filter Azure native subscriptions based on the features enabled for them. |
| AZURE_NATIVE_VM_EXOCOMPUTE_CONNECTED | Filters Azure virtual machines whose regions have a "CONNECTED" exocompute. |
| AZURE_NATIVE_VM_INDEXING_STATUS | Filter by the "indexing status" of Azure VMs. |
| AZURE_POSTGRES_FLEXIBLE_SERVER_RG_NAME | Filter Azure Postgres Flexible Servers on resource group name. |
| AZURE_POSTGRES_FLEXIBLE_SERVER_SUBSCRIPTION_ID | Filter Azure Postgres Flexible Servers on subscription ID. |
| AZURE_REGION | Filter by AzureSubscription.region_spec.region, AzureResourceGroup.region, AzureVm.Region and AzureDisk.region. |
| AZURE_RG_DISK_OR_VM_SLA | Filter Azure resource groups by disk SLA or virtual machine SLA. |
| AZURE_RG_SUBSCRIPTION_ID | Filter Azure resource groups by subscription ID. |
| AZURE_RG_WORKLOAD_TYPES_SLA_DOMAIN | Filter Azure Resource Groups by SLAs of given workload types. SLAs need to be passed as "texts" and workload types need to be passed as "object_type_filter_params". Note: When using this filter for more than two types of workloads, test the performance for large data sizes because internally the operation performs some heavy joins to filter the results. |
| AZURE_SQL_DB_RG_NAME | Filter Azure SQL Databases on resource group name. |
| AZURE_SQL_DB_SERVER_RG_NAME | Filter Azure SQL Database Servers on resource group name. |
| AZURE_SQL_DB_SERVER_SUBSCRIPTION_ID | Filter Azure SQL Database Servers on subscription ID. |
| AZURE_SQL_DB_SUBSCRIPTION_ID | Filter Azure SQL Databases on subscription ID. |
| AZURE_SQL_MI_DB_RG_NAME | Filter Azure SQL Managed Instance Databases on resource group name. |
| AZURE_SQL_MI_DB_SUBSCRIPTION_ID | Filter Azure SQL Managed Instances Databases on subscription ID. |
| AZURE_SQL_MI_SERVER_RG_NAME | Filter Azure SQL Managed Instance Database Servers on resource group name. |
| AZURE_SQL_MI_SERVER_SUBSCRIPTION_ID | Filter Azure SQL Managed Instances Database Servers on subscription ID. |
| AZURE_TAG | Filter by azure_native_tags. |
| AZURE_VM_CC_OR_CNP_RBS_CONNECTION_STATUS | Filter Azure Virtual Machines based on RBS connection status. |
| AZURE_VM_CRG_NAME | Filter Azure virtual machines on common resource group name. |
| AZURE_VM_CRG_SUBSCRIPTION_ID | Filter Azure virtual machines on subscription ID of common resource group. |
| AZURE_VM_SIZE | Filter Azure virtual machines on virtual machine size. |
| AZURE_VM_SUBSCRIPTION_ID *(deprecated: Use AZURE_VM_CRG_SUBSCRIPTION_ID instead.)* | Filter Azure virtual machines on subscription ID. |
| AZURE_VNET_NAME | Filter Azure virtual machines on VNet name. |
| CASSANDRA_KEYSPACE_ID | Filter by ID of parent Cassandra Keyspace. |
| CASSANDRA_SOURCE_ID | Filter by ID of parent Cassandra Source. |
| CASSANDRA_SOURCE_STATUS | Filter by status of CassandraSource. |
| CDP_IO_FILTER_STATUS | Filter by IO filter installation status of CDP Virtual Machine. |
| CDP_LOCAL_STATUS | Filter by CDP state of CDP Virtual Machine. |
| CDP_REPLICATION_STATUS | Filter by CDP replication state of CDP Virtual Machine. |
| CDP_VMS | Filter by CDP Virtual Machines. |
| CDP_VM_EFFECTIVE_SLA_ID | Filter by effective SLA Domain name of CDP Virtual Machine. |
| CDP_VM_NAME | Filter by name of CDP Virtual Machine. |
| CDP_VM_SOURCE_CLUSTER_ID | Filter by source cluster of the CDP Virtual Machine. |
| CLOUDDIRECT_NAS_NAMESPACE_NAME | Filter by the name of the NAS Cloud Direct namespace. |
| CLOUDDIRECT_NAS_NAMESPACE_SYSTEM_NAME | Filter by the system name of the NAS Cloud Direct namespace. |
| CLOUDDIRECT_NAS_NAMESPACE_VENDOR_TYPE | Filter by the system vendor type of the NAS Cloud Direct namespace. |
| CLOUDDIRECT_NAS_SHARE_HIDDEN *(deprecated: Not implemented - no longer used.)* | Filter by hidden objects. |
| CLOUDDIRECT_NAS_SHARE_ID | Filter according to the NAS Cloud Direct share ID. |
| CLOUDDIRECT_NAS_SHARE_NAMESPACE_NAME | Filter by the name of the NAS Cloud Direct share namespace. |
| CLOUDDIRECT_NAS_SHARE_PARENT_ID | Filter according to the NAS Cloud Direct share parent ID. |
| CLOUDDIRECT_NAS_SHARE_PROTOCOL | Filter by the protocol of the NAS Cloud Direct workload. |
| CLOUDDIRECT_NAS_SHARE_SYSTEM_NAME | Filter by the system name of the NAS Cloud Direct share. |
| CLOUDDIRECT_NAS_SHARE_VENDOR_TYPE | Filter by the system vendor type of the NAS Cloud Direct object. |
| CLOUDDIRECT_NAS_SYSTEM_NAME | Filter by the name of the NAS Cloud Direct system. |
| CLOUDDIRECT_NAS_VENDOR_TYPE | Filter by the vendor type of the NAS Cloud Direct system. |
| CLOUD_DIRECT_NAS_SHARE_POLICY_NAME | Filter by the name of the policy assigned to the NAS Cloud Direct share. |
| CLOUD_DIRECT_NAS_SHARE_STALE | Filter the result according to the stale NAS Cloud Direct shares. |
| CLOUD_INSTANCE_CDM_APP_PROTECTION_SETUP | Filter cloud instances based on whether CDM App Protection is setup through a cloud cluster. |
| CLOUD_INSTANCE_HOST_DESCENDANT_OBJECT_TYPE | Filter cloud instance physical host by descendant object type. |
| CLOUD_NATIVE_APPLICATION_DISCOVERY_METHOD | Filter cloud native application resources by discovery method (TAG_BASED or AUTO_DISCOVERY). |
| CLOUD_NATIVE_APPLICATION_MO_ID | Filter application workload resources by cloud native application ID. |
| CLOUD_NATIVE_SERVER_NAME_FILTER | Filter cloud native databases using server name. |
| CLUSTER_ID | Filter Rubrik CDM objects by cluster ID. |
| CLUSTER_MANAGEMENT_TYPE | Filter objects by who operates the Rubrik cluster they belong to. Use the texts parameter with ClusterManagementType names stripped of their MANAGEMENT_TYPE_ prefix: "RUBRIK_MANAGED" keeps objects on Rubrik clusters that Rubrik operates on the customer's behalf, and "SELF_MANAGED" keeps objects on Rubrik clusters that the customer operates. Passing both places no restriction. An object whose Rubrik cluster has no management type is treated as self-managed. |
| CLUSTER_TYPE | Filter clusters by the ClusterTypeEnum. |
| CONFLUENCE_SPACE_TYPE | Filter by the Confluence space type. |
| D365_TABLE_LOGICAL_NAME | Filter by the D365 dataverse table logical name, the Dataverse API name of the table. Matching is case-insensitive. |
| D365_TABLE_TYPE | Filter by the D365 dataverse table type. |
| DATA_TYPES | Filter objects by data types (analyzers) for data classification. |
| DB2_CDM_DATABASE_ID | Filter the Db2 databases using the database ID generated by CDM (database_id column). |
| DB2_DB_TYPE | Filter the Db2 databases by database type. |
| DB2_HOST_ID | Filter the Db2 databases based on the host FID. |
| DB2_INSTANCE_ID | Filter based on fid of DB2 instance. |
| DB2_INSTANCE_STATUS | Filter by status of Db2Instance. |
| DEDUPE_NUTANIX_PRISM_CENTRAL_OBJECTS | Filter to select a singular object from a group of duplicated nutanix objects. |
| DEVOPS_ARCHIVAL_LOCATION_ID | Filter DevOps organizations by their archival location ID, stored in devops_organizations and share the backup_location_id column. |
| DEVOPS_EXOCOMPUTE_CLOUD_ACCOUNT_ID | Filter DevOps organizations by their exocompute cloud account ID, stored in devops_organizations. |
| DEVOPS_NATIVE_ID | Filter by the native ID field of the DevOps object. |
| DIRECTLY_PAUSED_SINCE | Filter objects whose direct object level pause started on or after the timestamp in timeParam. |
| DOES_NAS_SHARE_HAVE_RELIC_FILESETS | Filter by relic filesets of a NAS Share. |
| DOES_NAS_VOLUME_HAVE_SMC | Filter NAS volumes based on whether they are associated with a SnapMirror Cloud object. |
| DOES_PHYSICAL_HOST_HAVE_PROTECTED_FILESETS | Filter physical hosts that have protected filesets. |
| DOES_PHYSICAL_HOST_HAVE_PROTECTED_VOLUME_GROUP | Filter physical hosts that have protected volume group. |
| DOES_PHYSICAL_HOST_HAVE_RELIC_FILESETS | Filter by relic filesets of a physical host. |
| DOES_PHYSICAL_HOST_HAVE_RELIC_VOLUME_GROUP | Filter by relic volume group of a physical host. |
| DOES_SHAREPOINT_HAVE_RELIC_OBJECTS | Filter whether the sharepoint is relic or contains relic object. |
| DOMAIN_CONTROLLER_BY_GUID | Filters Active Directory domain controllers by their GUID. |
| DOMAIN_CONTROLLER_CONNECTION_STATUS | Filter by the Active Directory domain controller connection status. |
| DOMAIN_CONTROLLER_DOMAIN_SID | Filter domain controller by domain SID. |
| DOMAIN_CONTROLLER_FSMO_ROLE | Filter by FSMO role of a domain controller. |
| DOMAIN_CONTROLLER_HAS_AGENT | Filter Active Directory domain controllers by whether an RBS agent is registered for the domain controller. Pass texts = ["true"] to keep only domain controllers with an agent; ["false"] to return only domain controllers without an agent. |
| DOMAIN_HAS_FOREST | Filter domains by forest. |
| EBS_VOLUME_ID *(deprecated: Use EBS_VOLUME_NAME_OR_VOLUME_ID instead.)* | Filter by EBSVolume native ID. |
| EBS_VOLUME_INDEXING_STATUS | Filter EBS Volumes by status of indexing. |
| EBS_VOLUME_NAME *(deprecated: Use EBS_VOLUME_NAME_OR_VOLUME_ID instead.)* | Filter by EBSVolume.name. |
| EBS_VOLUME_NAME_OR_VOLUME_ID | Filter by EBS volume name or volume ID. |
| EBS_VOLUME_TYPE | Filter by EbsVolume.type. |
| EC2_INSTANCE_ID *(deprecated: Use EC2_INSTANCE_NAME_OR_INSTANCE_ID instead.)* | Filter by EC2Instance native ID. |
| EC2_INSTANCE_INDEXING_STATUS | Filter EC2 Instances by status of indexing. Possible values for filter are generated strings from AwsIndexingStatusFilter enum. |
| EC2_INSTANCE_NAME *(deprecated: Use EC2_INSTANCE_NAME_OR_INSTANCE_ID instead.)* | Filter by EC2Instance.name. |
| EC2_INSTANCE_NAME_OR_INSTANCE_ID | Filter by EC2 instance name or instance ID. |
| EC2_INSTANCE_TYPE | Filter by Ec2Instance.type. |
| EC2_INSTANCE_VPC_ID | Filter EC2 instances by VPC ID. |
| EFFECTIVE_RETENTION_SLA | Filter managed objects by the SLA Domain ID. Objects returned are either retained or protected by the SLA Domain. |
| EFFECTIVE_SLA | Filter by effective SLA Domain. |
| EFFECTIVE_SLA_SOURCE_OBJECT | Filter to include or exclude objects with a specific effective SLA source object. |
| EFFECTIVE_SLA_TYPE | Filter by the SLA type of the effective SLA. |
| EFFECTIVE_SLA_WITH_RETENTION_SLA | The behavior of this filter is similar to the EFFECTIVE_SLA filter, except, the behavior when it returns objects that have a retention SLA Domain assigned along with the DoNotProtect SLA Domain. |
| EXCHANGE_DATABASE_BY_DAG_ID | Filter Exchange Databases by the ID of the Exchange Dag. |
| EXCHANGE_DATABASE_BY_HOST_ID | Filter Exchange Databases by the ID of the Exchange Host. |
| EXCHANGE_DATABASE_BY_SERVER_ID | Filter Exchange Databases by the ID of the Exchange Server. |
| EXCHANGE_SERVER_BY_DAG_ID | Filter Exchange Server by the ID of the Exchange Dag. |
| EXCHANGE_SERVER_BY_HOST_NAME | Filter Exchange Servers by the host name. |
| EXCLUDED_ROOT_RESOURCE_POOL_TYPE | Filter to exclude root resource pool. |
| EXCLUDED_SHAREPOINT_LIBRARY_TYPE | Filter SharePoint Libraries by excluding list template types. |
| EXCLUDE_RUBRIK_DATASTORE | Filter to exclude internal Rubrik-created datastores. Excludes datastores with type NFS and name matching regex ^rubrik_[a-f0-9]{32}$. |
| FAILOVER_CLUSTERS_BY_MSSQL_EFFECTIVE_SLA | Filter by SLA domain of the Microsoft SQL (MSSQL) Failover Clusters. |
| FAILOVER_CLUSTER_APP_CONNECTION_STATUS | Filter by failover cluster app connection status. |
| FAILOVER_CLUSTER_APP_ID | Filter by the ID of Failover cluster app. |
| FAILOVER_CLUSTER_CONNECTION_STATUS | Filter by failover cluster connection status. |
| FAILOVER_CLUSTER_ID | Filter by ID of parent of Failover Cluster. |
| FILESET_MIGRATION_STATUS | Filter according to the migration status of the filesets. |
| FILESET_SLA | Filter physical hosts by SLAs attached to their filesets. |
| FILESET_TEMPLATE_ID | Filter physical hosts by which fileset templates are attached to them. |
| FILESET_TEMPLATE_OS_TYPE | Filter fileset templates by OS Type. |
| FUSION_COMPUTE_NETWORK_TYPE | Filter FusionCompute network objects by their network type. Pass texts = ["PortGroup"] to keep only port groups (the only network kind valid as a NIC attachment target on export / live mount); ["DVSwitch"] to keep only distributed virtual switches. The CDM-side refresh ingests both kinds into the same cdm_fusion_compute_network table, so this filter is what callers use to scope the list to the right kind for their use case. |
| GCP_ALLOY_DB_CLUSTER_NAME_OR_NATIVE_ID | Filter GCP AlloyDB clusters by native ID or name. |
| GCP_BIG_QUERY_DATASET_NAME_OR_NATIVE_ID | Filter GCP BigQuery datasets by native ID or name. |
| GCP_CLOUD_SQL_ENGINE_TYPE | Filter GCP Cloud SQL instances by database engine type (MYSQL, POSTGRES, SQLSERVER). |
| GCP_CLOUD_SQL_INSTANCE_NAME_OR_NATIVE_ID | Filter GCP Cloud SQL instances by native ID or native name. |
| GCP_LABEL | Filter by gcp_native_labels. |
| GCP_NATIVE_DISK_INDEXING_STATUS | Filter by the "indexing status" of GCP disks. |
| GCP_NATIVE_DISK_LOCATION | Filter by GCP Disk location (for regional disk: location=region, for zonal disk: location=zone). |
| GCP_NATIVE_DISK_NAME_OR_NATIVE_ID | Filter by GCP Disk name or native ID. |
| GCP_NATIVE_DISK_PROJECT | Filter by GCP Disk project name. |
| GCP_NATIVE_DISK_TYPE | Filter by GCP Disk type. Text of the GCP_DISK_TYPE can have one of the following values: regional-pd-ssd regional-pd-standard regional-pd-balanced zonal-pd-ssd zonal-pd-standard zonal-pd-balanced. |
| GCP_NATIVE_INSTANCE_NAME_OR_NATIVE_ID | Filter by GCP instance native ID or name. |
| GCP_NATIVE_INSTANCE_NETWORK_NAME | Filter by GCP Instance Network Name. |
| GCP_NATIVE_INSTANCE_TYPE | Filter by GCP instance type. |
| GCP_NATIVE_PROJECT_ENABLED_FEATURE | Filter GCP native projects based on the features enabled for them. |
| GCP_NATIVE_PROJECT_ID | Filter by GCP project ID. |
| GCP_NATIVE_PROJECT_NAME_OR_PROJECT_NUMBER | Filter by GCP project name or project number. |
| GCP_NATIVE_PROJECT_NATIVE_ID | Filter GCP projects by their native ID. |
| GCP_NATIVE_REGION | Filter by GCP region. |
| GCP_NATIVE_VM_INDEXING_STATUS | Filter by the "indexing status" of GCP VMs. |
| GCP_REGION | Filter by the regions for GCP workloads. |
| GOOGLE_WORKSPACE_ORG_UNIT | Filter Google Workspace users by organization unit ID. |
| GOOGLE_WORKSPACE_SHARED_DRIVE_ORG_UNIT | Filter Google Workspace shared drives by organization unit ID. |
| GOOGLE_WORKSPACE_USER_DRIVE_ORG_UNIT | Filter Google Workspace user drives by organization unit ID. |
| GOOGLE_WORKSPACE_USER_MAILBOX_ORG_UNIT | Filter Google Workspace user mailboxes by organization unit ID. |
| GOOGLE_WORKSPACE_USER_NAME_OR_EMAIL_ADDRESS | Filter Google Workspace users by name or primary email address. |
| GUEST_OS_TYPE_FOR_FILE_RESTORE | Filter VSphere and Hyper-V virtual machines by guest OS type for file export. |
| HAS_EXPIRED_INDEXED_SNAPSHOTS | Filter objects if they have snapshots that are expired and indexed. |
| HAS_EXPIRED_NON_GCED_SNAPSHOTS | Filter objects with snapshots that have expired but not been garbage-collected. |
| HAS_EXPIRED_NON_GCED_SNAPSHOT_COUNT_UNSET | Filter objects for which the expired_non_gced_snapshot_count field is not set. |
| HAS_OBJECT_BACKUP_WINDOW_OVERRIDE | Filter managed objects by whether they have an object-level backup window override configured. true = only objects with overrides configured; false = only objects without overrides; absent = no filter (all objects). |
| HAS_PARENT_SNAPPABLE | Filter if a workload has parent workload. |
| HAS_UNEXPIRED_SNAPSHOTS | Filter objects with unexpired snapshots. |
| HOST_BY_AGENT_ID | Filter Host by Agent ID. |
| HOST_CBT_STATUS | Filter hosts based on CBT status. |
| HOST_DOMAIN_CONTROLLER_FID | Filter hosts based on the domain controller FID. |
| HOST_MIGRATION_STATUS | Filter according to the migration status of the physical hosts. |
| HOST_OPERATING_SYSTEM | Filter the hosts by their Operating System. |
| HOST_SHARE_MIGRATION_STATUS | Filter according to the migration status of the host shares. |
| HOST_VENDOR_TYPE | Filter by the vendor type of the NAS Host. |
| HYPERV_HOST_OR_SERVER_NAME | Filter Hyperv servers by Windows Host name or Hyperv Server name. |
| HYPERV_VM_BY_AGENT_STATUS | Filter Hyper-V virtual machines by the agent's connection status. |
| HYPERV_VM_BY_LINKED_NATIVE_TAG | Filter Hyper-V VMs by raw native tags from the source system (e.g. SCVMM). The accompanying nativeTagFilterParams on Filter carries the (source, nativeTagIds) pair. Source-agnostic so future native tag sources work without API churn. |
| HYPERV_VM_BY_SUBTYPE | Filter Hyper-V VMs by subtype (Hyper-V vs Azure Local). Pass HypervVmSubtype enum names in texts. |
| HYPERV_VM_MAC_ADDRESS | Filter Hyper-V virtual machine using a MAC Address. |
| INCLUDE_DIRECT_ASSIGN_OBJECT | Filter will retrieve all objects with SLA Domains assigned directly. |
| INCLUDE_INDEPENDENT_REPLICA | Filter independent replica objects on which you can assign an SLA Domain independently, without depending on source objects. |
| INFORMIX_HOST_CONNECTION_STATUS | Filters Informix instances by their host connection status. |
| INFRASTRUCTURE_MONITORING_STATUS | Filters S3 buckets, RDS instances and DynamoDB tables by their Infrastructure Monitoring status. Texts are one or more CrpMonitoringStatus value names, ORed. The filter adds nothing when the account lacks the Critical Resource Protection entitlement. |
| IRISDB_CONNECTION_STATUS | Filter IRIS DB instances by the Rubrik Backup Service (RBS) connection status of their host. |
| IRISDB_HOST_ID | Filter IRIS DB instances by host ID. |
| IRISDB_STORAGE_ARRAY_ID | Filter IRIS DB instances by the IDs of the storage arrays backing the instance's volumes (up to 100 IDs), resolved via the array id on the instance's storage spec. |
| IS_ACTIVE | Return only the workloads that are active. An active workload is a workload that is without a workload group or workload with the highest primary sequence number in the workload group. |
| IS_ACTIVE_AMONG_DUPLICATED_OBJECTS | Filters active object from a group of duplicated objects. |
| IS_ARCHIVED | Filters archived workloads. |
| IS_DELETED_IN_CDM | Filter workloads deleted from the Rubrik cluster. |
| IS_DIRECTLY_PAUSED | Filter objects where direct object level pause was applied. |
| IS_DOMAIN_CONTROLLER | Filter hosts that are domain controllers. |
| IS_GHOST | Filter archived and non-relic managed-objects. |
| IS_HOST_PROTECTED *(deprecated: Not implemented - no longer used.)* | Filter physical hosts that have protected filesets. |
| IS_INFRASTRUCTURE_ALERTS_ENABLED | Filters S3 buckets by whether infrastructure deletion alerts are enabled. |
| IS_KUPR_HOST | Filter the kooper hosts from the host list. |
| IS_LOG_SHIPPING_SECONDARY | Filter MSSQL databases that are log shipping secondaries. |
| IS_MAIN_MOUNT | Filter Live Mounts from Managed Volume Exports. |
| IS_MANAGED_VOLUME_ARCHIVED | Filter child objects by Managed Volume archival status. |
| IS_MICROSOFT_TEAMS_SITE | Filter Teams' sites in o365 sharepoint sites by presence of team_id. |
| IS_MOUNT | Filter MSSQL databases that are Live Mounts. |
| IS_MYSQLDB_SYSTEM_DATABASE | Filter MySQL databases by whether they are system databases (sys, mysql, information_schema, performance_schema, etc.). |
| IS_NAS_SHARE_PROTECTED | Filter by the protection status of a NAS share. |
| IS_NOT_BLUEPRINT_CHILD | Workload must not be a member of any active Blueprint. |
| IS_PROTECTED | Filter by whether object is protected by an SLA Domain. |
| IS_PURE_STORAGE_VOLUME | Filter Pure Storage protection groups by type. Set to true to return volume-level entries; set to false to return real protection groups. |
| IS_RBA_ROLE_SECONDARY | Filter objects by RBA role secondary status. |
| IS_RECOVERY_PLAN_VISIBLE | Filter by recovery plan visibility. |
| IS_RELIC | Filters workloads that are relics. |
| IS_REPLICATED | Filters replicated workloads. |
| IS_RSC_CLUSTER | Companion to the CLUSTER_ID filter. When set, results also include workloads on Rubrik-native clusters (workloads that are not associated with a CDM cluster). |
| IS_SAP_HANA_SYSTEMDB | Filter SYSTEMDB SAP HANA databases. |
| IS_UNACCESSED | Filter objects that have not been accessed for over 90 days. |
| IS_UNMANAGED_OBJECT | Filter unmanaged objects. |
| JIRA_PROJECT_KEY_OR_NAME | Filter by the Jira project key or name. |
| JIRA_PROJECT_LEAD | Filter by the Jira project lead. |
| JIRA_PROJECT_TYPE | Filter by the Jira project type. |
| K8S_CLUSTER_ID | Filter based on the Kubernetes cluster IDs. |
| K8S_CLUSTER_ID_ON_LABEL | Filter according to the ID of the Kubernetes cluster on the Kubernetes labels. |
| K8S_CLUSTER_ID_ON_NAMESPACE | Filter according to the ID of the Kubernetes cluster on the Kubernetes namespace. |
| K8S_CLUSTER_NAME | Filter based on Kubernetes cluster name. |
| K8S_CLUSTER_STATUS | Filter by the status of the K8s cluster. |
| K8S_NAMESPACE_ID | Filter according to the Kubernetes namespace IDs. |
| K8S_POSTGRES_DB_CLUSTER_DEPLOYMENT_MODEL | Filter Kubernetes PostgreSQL database clusters by deployment model. Pass one or more of STANDALONE and CNPG. |
| K8S_POSTGRES_DB_CLUSTER_STATUS | Filter Kubernetes PostgreSQL database clusters by status. Pass one or more of OK, WARNING, ERROR and UNKNOWN. A cluster with no reported status matches OK, and one with an unrecognized status matches UNKNOWN. |
| K8S_PS_CREATION_TYPE | Filter ProtectionSet objects based on the creation type. |
| K8S_PS_SCOPE_TYPE | Filter ProtectionSet objects based on the scope type. |
| KUPR_CDM_CLUSTER_ID | Filter Kubernetes clusters based on associated Rubrik cluster. Since the Kubernetes cluster is natively managed by Rubrik SaaS, a separate filter is used. |
| KUPR_CLUSTER_STATUS | Filter Kubernetes clusters based on connection status. |
| KUPR_NAMESPACE_CDM_CLUSTER_ID | Filter Kubernetes namespaces based on the associated Rubrik cluster of the parent Kubernetes cluster. Since Kubernetes namespace is natively managed by Rubrik SaaS, a separate filter is used. |
| KUPR_NAMESPACE_CLUSTER_STATUS | Filter Kubernetes namespace based on the connection status of the parent. |
| LINUX_OS_TYPE | Filter objects based on the Linux operating system type. |
| LIST_APPLICATION_FILTER | Filter for listing cloud native applications. Encodes filters specific to the cloud_native_application table. texts format: "cloud_type:<VALUE>" or "protection_status:<VALUE>". Multiple entries of the same key are OR-combined; different keys are AND-combined. |
| LOCATION | Filter by location or path of an object. |
| M365_BACKUP_STORAGE_PROTECTION_STATUS_MISMATCH | Filter objects with mismatched SLA Domain and backup storage protection status. |
| M365_OBJECT_STATUS | Filter M365 objects by their derived object status. Texts accepts one or more of "PROTECTED", "UNPROTECTED", "RELIC", "UNLICENSED"; an object matches when its status is any of them. Status is a single value per object, resolved in precedence order RELIC > UNPROTECTED > UNLICENSED > PROTECTED, so the statuses partition the result set rather than overlapping. Only Mailbox and OneDrive carry licensing, so Sites and Teams are never UNLICENSED. |
| M365_PREFERRED_DATA_LOCATION | Filter by preferred data location. Applicable for M365 workloads. |
| MANAGED_VOLUME_EXPORT_ID | Filter by Managed Volume Export ID. |
| MANAGED_VOLUME_EXPORT_MOUNT_TYPE | Filter according to the Managed Volume export mount type. |
| MANAGED_VOLUME_HAS_LAST_RESET_REASON | Filter Managed Volumes by whether they have a last reset reason. |
| MANAGED_VOLUME_HOST_CONNECTION_STATUS | Filter the Managed Volume based on the RBS status of its host. |
| MANAGED_VOLUME_HOST_ID | Filter the Managed Volume based on its host ID. |
| MANAGED_VOLUME_ID | Filter Managed Volume Exports for a given Managed Volume ID. |
| MANAGED_VOLUME_TYPE | Filter Managed Volume Type. |
| MARIADB_DATABASE_CDM_ID | Filter MariaDB databases by their CDM-assigned identifier. |
| MARIADB_HOST_CONNECTION_STATUS | Filter MariaDB instances by their host connection status. |
| MARIADB_INSTANCE_CLUSTER_MODE | Filter MariaDB instances by cluster mode. Pass texts = ["HA"] to keep only high-availability instances, or ["STANDALONE"] to keep only single-instance ones. Any instance that is not high-availability is treated as STANDALONE. |
| MARIADB_INSTANCE_ID | Filter the MariaDB Databases based on its Instance Id. |
| MIGRATED_HOSTS_WITH_GHOST_OBJECTS | Filter to show all migrated hosts, including ghost objects. |
| MIGRATED_HOST_SHARES_WITH_GHOST_OBJECTS | Filter to show all migrated host shares, including ghost objects. |
| MONGODB_DATABASE_ID | Filter by ID of parent MongoDB Keyspace. |
| MONGODB_SOURCE_ID | Filter by ID of parent MongoDB Source. |
| MONGODB_SOURCE_STATUS | Filter by status of MongoDB Source. |
| MONGO_COLLECTION_PROTECTED | Filter protected MongoDB collections. |
| MONGO_DATABASE_ID | Filter by ID of parent Mongo Database. |
| MONGO_MANAGEMENT_TYPE | Filter the MongoDB source by the management type. NATIVE for Native management type and OPSMANAGER for OpsManager management type. |
| MONGO_SOURCE_ID | Filter by ID of parent Mongo Source. |
| MSSQL_HOST_BY_MSSQL_EFFECTIVE_SLA | Filter by the SLA Domain of the Microsoft SQL (MSSQL) hosts. |
| MSSQL_HOST_CBT_STATUS | Filter MSSQL hosts by CBT status. |
| MSSQL_HOST_CONNECTION_STATUS | Filter by the RBS status of the MSSQL host. |
| MSSQL_IS_FAILOVER_CLUSTER_PROTECTED | Filter Microsoft SQL Server failover clusters that are protected by an SLA Domain. |
| MSSQL_IS_FAILOVER_CLUSTER_UNPROTECTABLE | Filter Microsoft SQL Server failover clusters that are unprotectable. |
| MSSQL_IS_HOST_PROTECTED | Filter Microsoft SQL Server hosts that are protected by an SLA Domain. |
| MYSQLDB_DATABASE_CDM_ID | Filter MySQL Databases by their CDM internal ID. Joins on cdm_mysqldb_database.fid = managed_object.id, then filters on cdm_mysqldb_database.id (the CDM-assigned identifier). |
| MYSQLDB_HOST_CONNECTION_STATUS | Filter the MySQL Instance based on its host. connection status. |
| MYSQLDB_INSTANCE_CLUSTER_MODE | Filter MySQL instances by cluster mode. Pass texts = ["HA"] to keep only high-availability instances, or ["STANDALONE"] to keep only single-instance ones. Any instance that is not high-availability is treated as STANDALONE. |
| MYSQLDB_INSTANCE_ID | Filter the MySQL Databases based on its Instance Id. |
| NAME | Filter by name. For an exact match, use NAME_EXACT_MATCH. |
| NAME_EXACT_MATCH | Filter by exact name match. |
| NAME_OR_EMAIL_ADDRESS | Filter by name or email-address of O365 user. |
| NAME_OR_EMAIL_ADDRESS_PREFIX | Filter by name or email address of a Microsoft 365 user, matching values that start with the specified prefix. Prefix counterpart of NAME_OR_EMAIL_ADDRESS. |
| NAME_PREFIX | Filter objects whose name starts with the specified prefix. |
| NAS_NAMESPACE_ID | Filter by the ID of the NAS namespace. |
| NAS_NAMESPACE_SYSTEM_NAME | Filter according to the system name of the NAS Namespace. |
| NAS_NAMESPACE_VENDOR_TYPE | Filter according to the NAS namespace vendor. |
| NAS_SHARE_HIDDEN | Filter by hidden shares. |
| NAS_SHARE_NAMESPACE_ID | Filter by the Namespace ID of the NAS Share. |
| NAS_SHARE_SLA | Filter by the effective SLA Domain ID of the NAS Share. |
| NAS_SHARE_STALE | Filter by stale shares. |
| NAS_SHARE_SYSTEM_NAME | Filter according to the system name of the NAS Share. |
| NAS_SHARE_TYPE | Filter by the type of the NAS Share. |
| NAS_SHARE_VENDOR_TYPE | Filter according to the NAS share vendor. |
| NAS_SYSTEM_FOR_NAS_MIGRATION | Filter by NAS System. |
| NAS_VENDOR_TYPE | Filter by the vendor type of the NAS System. |
| NAS_VOLUME_EFFECTIVE_SLA | Filter by the SLA Domain of the SnapMirror Cloud objects under the NAS volume. |
| NUTANIX_BY_SLA_ASSIGNMENT_TYPE | Filter Nutanix objects by SLA assignment type. Supports values: Direct, Derived, Unassigned. This is a multi-select filter. |
| NUTANIX_CLUSTER_AND_PC_BY_CONNECTION_STATUS | Filter both Nutanix clusters and Prism Central objects by their connection status. This filter works on queries that return mixed NutanixCluster and NutanixPrismCentral objects. Supports values: "CONNECTED", "DISCONNECTED". |
| NUTANIX_PRISM_CENTRAL_ID | Filter Nutanix clusters by Nutanix Prism Central ID(s). |
| NUTANIX_SHOW_ONLY_STANDALONE_CLUSTERS | Filter out the standalone Nutanix cluster objects that are not associated with any Prism Central object. |
| NUTANIX_VM_BY_AGENT_STATUS | Filter Nutanix virtual machines by the agent's connection status. |
| NUTANIX_VM_BY_CAT_VAL_ID | Filter Nutanix virtual machines by Nutanix Category Value ID(s). |
| NUTANIX_VM_BY_LOCATION_STATUS | Filter Nutanix virtual machines by the location status (connection status) of their parent Nutanix cluster. This filter allows filtering VMs based on whether their cluster is connected or disconnected. |
| NUTANIX_VM_BY_NUTANIX_CLUSTER_CDMID | Filter Nutanix virtual machines by the Nutanix cluster CDMID. |
| O365_GROUP_TYPE | Filter by group type. Applicable to Microsoft 365 group workloads. |
| O365_ORGANIZATION_ID | Filter objects by Microsoft Office 365 organization ID. |
| O365_SITE_NAME_OR_URL | Filter by the name or URL of the SharePoint site in Microsoft 365. |
| O365_SITE_NAME_PREFIX | Filter top-level SharePoint sites in Microsoft 365 whose name starts with the specified prefix. Prefix counterpart of O365_SITE_NAME_OR_URL; does not match the site URL. |
| O365_SPECIFIC_TYPE | O365 specific type: O365_SHARED_USER, O365_SHARED_MAILBOX...This filter is introduced to support api-server since it is not convenient to add object-specific subtype knowledge there. To query for shared users, we can either: 1. Specify O365_USER in object type AND this filter with value O365_SHARED_USER (api-server way) 2. Specify O365_SHARED_USER in object type, ignore this filter (others should do this). |
| OBJECT_ID | Filter managed objects by their ID (FID). |
| ON_OR_ABOVE_CLUSTER_VERSION | Filter by software version of the cluster. |
| OPENSTACK_IMAGE_PROJECT_ID | Filter OpenStack images by the ID of the parent OpenStack project. Can be combined with OPENSTACK_IMAGE_REGION_ID to filter by both. |
| OPENSTACK_IMAGE_REGION_ID | Filter OpenStack images by the ID of the parent OpenStack region. Can be combined with OPENSTACK_IMAGE_PROJECT_ID to filter by both. |
| OPENSTACK_PROJECT_NATIVE_ID | Filter OpenStack projects by their native OpenStack project ID. |
| ORACLE_DATA_GUARD_TYPE | Filter Oracle databases by Data Guard type. Texts takes one or both of the CdmOracleDatabase.DataGuardType names NON_DATA_GUARD and DATA_GUARD_MEMBER; any other value is rejected. A database with no Data Guard type counts as NON_DATA_GUARD. Objects with no Oracle database record are dropped from the result. Data Guard groups have one, so restrict the object type to ORACLE_DATABASE to exclude them. |
| ORACLE_DB_NAME_OR_UNIQUE_NAME | Filter Oracle databases by a case-insensitive substring match on the database name or the database unique name. Takes exactly one text of at most 255 bytes. Objects with no Oracle database record are dropped from the result. Data Guard groups have one, so restrict the object type to ORACLE_DATABASE to exclude them. |
| ORACLE_HOST_PHYSICAL_HOST_ID | Filter Oracle hosts by the CDM ID of their physical host. Texts takes one to 100 physical host CDM IDs, matched against cdm_oracle_host.host_id. |
| ORACLE_OS_TYPE | Filter Oracle host and RAC objects by OS type. |
| ORGANIZATION_ID | Filter by organization ID. |
| OS_NAME | Filter physical hosts by OS name. |
| OS_TYPE | Filter physical hosts by OS type. |
| PHYSICAL_HOST_BY_CLOUD_INSTANCE_ID | Filter physical host by cloud instance id. |
| PHYSICAL_HOST_BY_MSSQL_EFFECTIVE_SLA | Filter by SLA domain of the Microsoft SQL (MSSQL) hosts. |
| PHYSICAL_HOST_BY_VOLUME_GROUP_EFFECTIVE_SLA | Filter by the SLA Domain of the volume group of the physical host. |
| PHYSICAL_HOST_CONNECTION_STATUS | Filter by the RBS status of the physical host. |
| PHYSICAL_HOST_EFFECTIVE_SLA | Filter by the SLA Domain of the host filesets. |
| PHYSICAL_HOST_EXCLUDE_IDS | Filter physical host objects by excluding hosts from the output that that have IDs specified by the caller. |
| PHYSICAL_HOST_ID | Filter by the ID of a Physical Host. |
| PHYSICAL_HOST_RBS_UPGRADE_STATUS | Filter by the RBS upgrade of the physical host. |
| POSTGRES_DB_CLUSTER_HOST_CONNECTION_STATUS | Filter the Postgres Database Cluster based on its host connection status. |
| POSTGRES_DB_CLUSTER_ID | Filter the Postgres Databases based on its Database Cluster Id. |
| POSTGRES_DB_CLUSTER_MODE | Filter PostgreSQL database clusters by cluster mode. Pass texts = ["HA"] to keep only high-availability clusters, or ["STANDALONE"] to keep only single-instance clusters. Any cluster that is not high-availability is treated as STANDALONE. |
| POWER_PLATFORM_APP_DISPLAY_NAME | Filter Power Platform apps by a case-insensitive prefix match on the display name. |
| POWER_PLATFORM_APP_ID | Filter Power Platform apps by natural ID (the app's Power Platform GUID). |
| POWER_PLATFORM_APP_LAST_MODIFIED_AFTER | Filter Power Platform apps modified on or after the given timestamp. |
| POWER_PLATFORM_APP_OWNER | Filter Power Platform apps by a case-insensitive prefix match on the owner email. The value is empty or null for model-driven apps, which have no owner. |
| POWER_PLATFORM_APP_PUBLISHER | Filter Power Platform apps by publisher (GUID). |
| POWER_PLATFORM_APP_STATUS | Filter Power Platform apps by status. |
| POWER_PLATFORM_APP_TYPE | Filter Power Platform apps by app type. |
| POWER_PLATFORM_FLOW_DISPLAY_NAME | Filter Power Platform flows by a case-insensitive prefix match on the display name. |
| POWER_PLATFORM_FLOW_ID | Filter Power Platform flows by natural ID (the flow's workflow GUID). |
| POWER_PLATFORM_FLOW_LAST_MODIFIED_AFTER | Filter Power Platform flows modified on or after the given timestamp. |
| POWER_PLATFORM_FLOW_OWNER | Filter Power Platform flows by a case-insensitive prefix match on the owner email. |
| POWER_PLATFORM_FLOW_PUBLISHER | Filter Power Platform flows by publisher (GUID). |
| POWER_PLATFORM_FLOW_STATUS | Filter Power Platform flows by status. |
| POWER_PLATFORM_FLOW_TYPE | Filter Power Platform flows by flow type. |
| PROTECTION_STATUS | Filter by the protection status of the object. |
| PROXMOX_NODE_RBS_CONFIGURED | Filter Proxmox nodes by Rubrik Backup Service configuration status. No index on `rbs_configured` is required: `cdm_pve_node` is small (bounded by per-cluster node count, typically a few hundred rows), and the filter is always combined with the unique-keyed JOIN on `managed_object.id = cdm_pve_node.fid`, so the filter scan is already bounded by the JOIN's index lookup. |
| PROXMOX_TAG_IS_REGISTERED | Filter Proxmox tags by whether they are registered on Rubrik CDM. Passing both "true" and "false" applies no filter. |
| RDS_INSTANCE_VPC_ID | Filter RDS instances by VPC ID. |
| RECOVERY_PLAN_AWS_REGION | Filter the recovery plan by the AWS region. |
| RECOVERY_PLAN_AWS_SOURCE_ACCOUNT | Filter the recovery plan by the AWS source account. |
| RECOVERY_PLAN_AWS_TARGET_ACCOUNT | Filter the recovery plan by the AWS target account. |
| RECOVERY_PLAN_AZURE_REGION | Filter by recovery plan azure region. |
| RECOVERY_PLAN_AZURE_SOURCE_SUBSCRIPTION | Filter by recovery plan azure source subscription. |
| RECOVERY_PLAN_AZURE_TARGET_SUBSCRIPTION | Filter by recovery plan azure target subscription. |
| RECOVERY_PLAN_LAST_RECOVERY_OUTCOME | Filter Recovery Plans by the most recent terminal recovery outcome. Only blueprint-level rows are considered (parent_recovery_id IS NULL). Plans with no recovery have no matching failover_summary row and are excluded by the INNER JOIN -- NOT_EXIST is intentionally not a filterable value; users filtering by outcome see only plans that have had at least one completed recovery. Uses a correlated MAX(created_at) subquery to select the latest terminal (non-IN_PROGRESS) row per blueprint; this pattern is necessary because a simple WHERE outcome IN (...) would match any row, not just the latest. The composite index failover_summary_bp_outcome_idx on (blueprint_id, parent_recovery_id, outcome, created_at) added in migration m0278 enables an index-only scan for this subquery. |
| RECOVERY_PLAN_NAME | Filter by recovery plan name. |
| RECOVERY_PLAN_ROOT_DOMAIN_SID | Filter recovery plans by forest root domain SID. Given a forest root domain SID, this filter finds the forest from cdm_active_directory_forest table, then finds domains belonging to that forest, then finds the corresponding domain controller IDs from cdm_active_directory_domain_controller, and returns recovery plans that contain those domain controllers. |
| RECOVERY_PLAN_SOURCE_LOCATION | Filter by recovery plan source location. |
| RECOVERY_PLAN_STATUS | Filter by recovery plan status. |
| RECOVERY_PLAN_TARGET_LOCATION | Filter by recovery plan target location. |
| RECOVERY_PLAN_TYPE | Filter by recovery plan type. |
| RECOVERY_PLAN_WORKLOAD_TYPE | Filter by Recovery Plan workload type. |
| RECOVERY_STATUS | Filter by recovery status. |
| REGEX | Filter by the name by a given regex expression. |
| RSC_TAG_ID | Filter by RSC tag ID. |
| RUBRIK_NATIVE_HAS_AT_LEAST_ONE_SNAPSHOT | Filter by objects with at least one snapshot. |
| RUBRIK_NATIVE_HAS_UNINDEXED_OR_EXPIRED_SNAPSHOT | Filter by whether Rubrik SaaS native workload object has an unindexed snapshot or it has a snapshot that is expired and has an unmerged index. |
| SAASAPPS_IS_HIDDEN | Filter SaaS org objects by their is_hidden metadata flag. Hidden orgs remain fully functional for backup, restore, refresh, and delete; only UI visibility is affected. Stored in the saasapps_organizations.metadata JSON column at path $.isHidden. |
| SAASAPPS_IS_RECOVERY_TARGET_ONLY *(deprecated: use `SAASAPPS_ORGANIZATION_SCOPE` instead.)* | Filter SaaS Apps organizations based on whether they only support recovery. |
| SAASAPPS_NATURAL_ID | Filter according to the natural ID field of the SaaS app resource. |
| SAASAPPS_ORGANIZATION_SCOPE | Filter the SaaS Apps organizations by their scopes. |
| SAASAPPS_RTP_ENABLED | Filter SaaS workloads by whether real-time protection (RTP) is enabled for them. Texts[0] is a boolean: "true" keeps only workloads with an enabled RTP policy, "false" applies no filtering. The filter is ignored unless the LIC_ENABLE_SALESFORCE_REAL_TIME_PROTECTION feature flag is enabled for the account. The policy is joined on workload ID through the leading column of the index; is_enabled is a residual predicate on the matched row. |
| SALESFORCE_NAME_OR_LABEL | Filter by Salesforce name or label. |
| SALESFORCE_OBJECT_BACKUP_TYPE | Filter by Salesforce object backup type (RECOMMENDED or NOT_RECOMMENDED). This filter computes the backup type dynamically by pattern matching on the object name. |
| SALESFORCE_OBJECT_TYPE | Filter by Salesforce object type. |
| SAP_HANA_DATABASE_CDM_ID | Filter by the Rubrik CDM ID of the SAP HANA database. |
| SAP_HANA_ENABLE_COMPRESSION | Filter SAP HANA databases by whether native backup compression is enabled. |
| SAP_HANA_SYSTEM_ID | Filter by the ID of parent SAP HANA system. |
| SAP_HANA_SYSTEM_SID | Filter by SID of SapHanaSystem. |
| SAP_HANA_SYSTEM_STATUS | Filter by status of SapHanaSystem. |
| SECURITY_NOTIFICATION_MUTE_STATUS | Filter by whether the object is muted for either Threat Monitoring or Anomaly Detection security notifications. Combine with `texts`: texts = ["MUTED"] for the Muted bucket, texts = ["ACTIVE"] for the Active bucket. Omit the filter entirely for "All". Gated on the REL_ENABLE_DTA_OBJECT_MUTE feature flag; passing this filter for an account where the flag is off is rejected. |
| SENSITIVITY_STATUS | Filter by sensitivity status. |
| SNAPSHOT_TIME_RANGE | Filter M365 objects having at least one unexpired snapshot taken within a time window. Texts[0] is the RFC3339 start and Texts[1] the RFC3339 end, both inclusive. |
| SNAPSHOT_TYPE | Filter M365 objects having at least one unexpired snapshot of the given type. Texts accepts one or more of "ON_DEMAND", "POLICY_BASED". |
| TOP_LEVEL_SITES_OF_O365_ORG | Filter objects that are top level sites of all the O365 Orgs. Note that an org ID is not passed as a filter here so the top level sites under all the O365 orgs are returned. |
| UDF_DATABASE_TYPE *(deprecated: Not implemented - no longer used.)* | Filter based on type of database in UDF schema. |
| VCD_VAPP_TYPE | Filter vCD vApps by type. |
| VMWARE_DATASTORE_DEVICE_NAME | Filter VMware datastore connections by their device names. |
| VMWARE_DATASTORE_ID | Filter VMware virtual machines by their datastore IDs. |
| VMWARE_HOST_SSH_ENABLED | Filter VMware ESXi hosts by SSH enabled status. |
| VMWARE_IS_STANDALONE_HOST | Filter VMware standalone hosts from vCenters and standalone hosts. |
| VMWARE_SNAPSHOT_CONSISTENCY | Filter VMware objects according to the snapshot consistency mandate. |
| VMWARE_VCD_HOSTNAME | Filter by vCD hostname. |
| VMWARE_VM_IS_VM_SERVICE_VM | Filter VMware virtual machines by whether a vSphere Supervisor runs them through its virtual machine service. |
| VMWARE_VM_MAC_ADDRESS | Filter VMWare virtual machine using a MAC Address. |
| VMWARE_VM_MOID | Filter by moid of VMware virtual machines. |
| VMWARE_VM_RBS_AGENT_STATUS | Filter VMware virtual machines by RBS agent status. |
| VMWARE_VM_TEMPLATE_TYPE | Filter template type of VMware virtual machines. |
| VSPHERE_DATASTORE_IS_LOCAL | Filter isLocal of virtualhost.descendant. |
| VSPHERE_GET_ROOT_RESTORE_HIERARCHY | Filter for the the root level of compute resources for the restore hierarchy, which includes compute clusters and standalone hosts. |
| VSPHERE_VCENTER_CONNECTION_STATUS | Filter VMware vCenters by their connection status Supports values: "Disconnected", "Connected", "Refreshing", "BadlyConfigured", "Deleting", "Remote". |
| WORKLOADS | Filter workloads by object name or host details. |
