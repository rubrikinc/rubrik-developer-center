# HierarchySortByField

Fields for sorting hierarchy objects.

## Values

| Value | Description |
|-------|-------------|
| ACTIVE_DIRECTORY_DOMAIN_NAME | Sort based on Active Directory domain name. |
| ASSIGNED_SLA_DOMAIN | Sort by assigned SLA Domain. |
| AWS_NATIVE_ACCOUNT_NAME | Sort by AWS native account name. |
| AWS_NATIVE_RDS_DB_ENGINE | Sort RDS Instance DB Instance Class. |
| AWS_NATIVE_RDS_DB_INSTANCE_CLASS | Sort RDS Instance DB Engine. |
| AWS_NATIVE_REGION_DYNAMODB_TABLE_COUNT | Sort AWS Regions by DynamoDB Table Count. |
| AWS_NATIVE_REGION_EBS_VOLUME_COUNT | Sort AWS Regions by EBS Volume Count. |
| AWS_NATIVE_REGION_EC2_INSTANCE_COUNT | Sort AWS Regions by EC2 Instance Count. |
| AWS_NATIVE_REGION_RDS_INSTANCE_COUNT | Sort AWS Regions by RDS Instance Count. |
| AWS_NATIVE_REGION_S3_BUCKET_COUNT | Sort AWS Regions by S3 Bucket Count. |
| AWS_NATIVE_S3_BUCKET_OBJECT_COUNT | Sort AWS S3 buckets by number of objects. |
| AWS_NATIVE_S3_BUCKET_SIZE_BYTES | Sort AWS S3 buckets by bucket size in bytes. |
| AWS_REGION | Sort by AWS region. |
| AWS_VPC_ID *(deprecated: Use EC2_INSTANCE_VPC_ID or RDS_INSTANCE_VPC_ID instead.)* | Sort by AWS VPC ID. |
| AZURE_BLOB_STORAGE_ACCOUNT_CAPACITY_USED | Sort Azure storage accounts by capacity used. |
| AZURE_BLOB_STORAGE_ACCOUNT_CONTAINER_COUNT | Sort Azure storage accounts by number of containers. |
| AZURE_COSMOS_NOSQL_ACCOUNT_DATABASE_COUNT | Sort Azure Cosmos NoSQL accounts by their number of databases as of the last inventory refresh. An account with no stored count sorts first ascending and last descending. |
| AZURE_COSMOS_NOSQL_ACCOUNT_RESOURCE_GROUP_NAME | Sort Azure Cosmos NoSQL accounts by the name of their resource group. |
| AZURE_COSMOS_NOSQL_ACCOUNT_SUBSCRIPTION_NAME | Sort Azure Cosmos NoSQL accounts by the name of their subscription. |
| AZURE_COSMOS_NOSQL_CONTAINER_ACCOUNT_NAME | Sort Azure Cosmos NoSQL containers by the name of their ancestor account, denormalized onto the container as a property. |
| AZURE_COSMOS_NOSQL_CONTAINER_DATABASE_NAME | Sort Azure Cosmos NoSQL containers by the name of their parent database, denormalized onto the container as a property. |
| AZURE_COSMOS_NOSQL_CONTAINER_RESOURCE_GROUP_NAME | Sort Azure Cosmos NoSQL containers by the name of the resource group of the account that owns their parent database. |
| AZURE_COSMOS_NOSQL_DATABASE_ACCOUNT_NAME | Sort Azure Cosmos NoSQL databases by the name of their parent account, denormalized onto the database as a property. A database with no stored name sorts first ascending and last descending. |
| AZURE_COSMOS_NOSQL_DATABASE_CONTAINER_COUNT | Sort Azure Cosmos NoSQL databases by their number of containers as of the last inventory refresh. A database with no stored count sorts first ascending and last descending. |
| AZURE_COSMOS_NOSQL_DATABASE_RESOURCE_GROUP_NAME | Sort Azure Cosmos NoSQL databases by the name of the resource group of their parent account. |
| AZURE_COSMOS_NOSQL_DATABASE_SUBSCRIPTION_NAME | Sort Azure Cosmos NoSQL databases by the name of the subscription of their parent account. |
| AZURE_DEVOPS_REPO_SIZE | Sort Azure DevOps repositories by size. |
| AZURE_DISK_ATTACHED_VM *(deprecated: This field is deprecated and no longer used.)* | Sort Azure disks by attached virtual machine name. |
| AZURE_DISK_CRG_NAME | Sort Azure disks by common resource group name. |
| AZURE_DISK_CRG_SUBSCRIPTION_NAME | Sort Azure disks by subscription name from common resource group. |
| AZURE_DISK_SIZE | Sort Azure disks by Disk size. |
| AZURE_DISK_TYPE | Sort Azure disks by Disk type. |
| AZURE_POSTGRES_FLEXIBLE_SERVER_REGION | Sort Azure Postgres Flexible Servers by region. |
| AZURE_POSTGRES_FLEXIBLE_SERVER_RESOURCE_GROUP | Sort Azure Postgres Flexible Servers by resource group. |
| AZURE_REGION | Sort by Azure region. |
| AZURE_REGION_DISKCOUNT | Sort Azure Regions by Disk Count. |
| AZURE_REGION_SQL_DATABASE_DB_COUNT | Sort Azure Regions by SQL Database DB Count. |
| AZURE_REGION_SQL_MANAGED_INSTANCE_DB_COUNT | Sort Azure Regions by SQL Managed Instance DB Count. |
| AZURE_REGION_STORAGE_ACCOUNT_COUNT | Sort Azure Regions by Storage Account Count. |
| AZURE_REGION_VMCOUNT | Sort Azure Regions by Virtual Machine Count. |
| AZURE_RG_DISKCOUNT | Sort Azure resource groups by disk count. |
| AZURE_RG_DISK_EFFECTIVE_SLA | Sort Azure resource groups by effective SLA Domain. |
| AZURE_RG_SQL_DATABASE_DB_EFFECTIVE_SLA | Sort Azure resource groups by effective SLA for SQL Database DB. |
| AZURE_RG_SQL_MANAGED_INSTANCE_DB_EFFECTIVE_SLA | Sort Azure resource groups by effective SLA for SQL Managed Instance DB. |
| AZURE_RG_SUBSCRIPTION_NAME | Sort Azure resource groups by subscription name. |
| AZURE_RG_VMCOUNT | Sort Azure resource groups by virtual machine count. |
| AZURE_RG_VM_EFFECTIVE_SLA | Sort Azure resource groups by effective SLA Domain for virtual machine. |
| AZURE_SQL_DATABASE_DB_REGION | Sort by region for Azure SQL Database. |
| AZURE_SQL_DATABASE_SERVER_REGION | Sort by region for Azure SQL Database Server. |
| AZURE_SQL_DB_RESOURCE_GROUP | Sort by resource group for Azure SQL Database or Azure SQL Managed Instance Database. |
| AZURE_SQL_MANAGED_INSTANCE_DB_REGION | Sort by region for Azure Managed Instance Database. |
| AZURE_SQL_MANAGED_INSTANCE_SERVER_REGION | Sort by region for Azure Managed Instance Server. |
| AZURE_SQL_SERVER_RESOURCE_GROUP | Sort by resource group for Azure SQL Database Server or Azure SQL Managed Instance Server. |
| AZURE_SUBNET_NAME | Sort Azure virtual machines by Subnet name. |
| AZURE_SUBSCRIPTION_DISKCOUNT | Sort Azure subscription by disk count. |
| AZURE_SUBSCRIPTION_VMCOUNT | Sort Azure Subscription by virtual machine count. |
| AZURE_TENANT_ID | Sort by Azure Tenant ID. |
| AZURE_VM_CRG_NAME | Sort Azure virtual machines by common resource group name. |
| AZURE_VM_CRG_SUBSCRIPTION_NAME | Sort Azure virtual machines by subscription_name from common resource group. |
| AZURE_VM_SIZE | Sort Azure virtual machines by virtual machine size. |
| AZURE_VNET_NAME | Sort Azure virtual machines by VNet name. |
| CDM_CLUSTER_NAME | Sort based on Rubrik cluster name. |
| CDP_IO_FILTER_STATUS | Sort based on the IO filter status of the CDP virtual machines. |
| CDP_LATEST_SNAPSHOT_TIME | Sort based on the latest snapshot time of the CDP virtual machine. |
| CDP_LOCAL_STATUS | Sort based on the local CDP status of the CDP virtual machine. |
| CDP_REPLICATION_CLUSTER_NAME | Sort based on the replication cluster name of the CDP virtual machine. |
| CDP_REPLICATION_STATUS | Sort based on the replication CDP status of the CDP virtual machine. |
| CDP_VM_CLUSTER_NAME | Sort based on the source cluster name of the CDP virtual machine. |
| CDP_VM_EFFECTIVE_SLA_NAME | Sort based on the effective SLA Domain name of the CDP virtual machine. |
| CDP_VM_NAME | Sort based on the name of the CDP virtual machine. |
| CDP_VM_VCENTER_LOCATION | Sort based on the vCenter of the CDP virtual machine. |
| DB2_DATABASE_HOST_LIST | Sort DB2 databases based on the hosts list. |
| DB2_INSTANCE_HOST_LIST | Sort the DB2 instance based on the hosts list. |
| DB2_INSTANCE_ID | Sort DB2 Instance based on instance ID. |
| EBS_VOLUME_COUNT | Sort by EBS volume count. |
| EBS_VOLUME_ID | Sort by EBS volume native ID. |
| EBS_VOLUME_NAME | Sort by EBS volume name. |
| EBS_VOLUME_SIZE | Sort by EBS volume size. |
| EBS_VOLUME_TYPE | Sort by for EBS volume type. |
| EC2_INSTANCE_COUNT | Sort by EC2 instance count. |
| EC2_INSTANCE_ID | Sort by EC2 instance native ID. |
| EC2_INSTANCE_NAME | Sort by EC2 instance name. |
| EC2_INSTANCE_TYPE | Sort by EC2 instance type. |
| EC2_INSTANCE_VPC_ID | Sort EC2 instances by VPC ID. |
| EFFECTIVE_SLA_DOMAIN | Sort by effective SLA Domain. |
| EFFECTIVE_SLA_FREQUENCY | Sort based on the base frequency of effective SLA Domain. |
| EFFECTIVE_SLA_MAX_RETENTION | Sort based on the maximum retention of the effective SLA Domain. |
| EMAIL_ADDRESS | Sort by O365 user email address. |
| EXCHANGE_SERVER_HOST_NAME | Sort Exchange Servers by the name, IP address, or FQDN of the host they run on. |
| FAILOVER_CLUSTER_APP_CONNECTION_STATUS | Sort based on failover cluster app connection status. |
| FAILOVER_CLUSTER_CONNECTION_STATUS | Sort based on failover cluster connection status. |
| FILESET_TEMPLATE_DOES_NOT_EXCLUDE | Sort fileset templates based on the not excluded files. |
| FILESET_TEMPLATE_EXCLUDES | Sort fileset templates based on the excluded files. |
| FILESET_TEMPLATE_INCLUDES | Sort fileset templates by included files. |
| GCP_ALLOY_DB_CLUSTER_NATIVE_ID | Sort AlloyDB clusters by native ID. |
| GCP_ALLOY_DB_CLUSTER_PROJECT_NAME | Sort AlloyDB clusters by project name. |
| GCP_BIG_QUERY_DATASET_NATIVE_ID | Sort BigQuery datasets by native ID. |
| GCP_BIG_QUERY_DATASET_PROJECT_NAME | Sort BigQuery datasets by project name. |
| GCP_CLOUD_SQL_INSTANCE_ENGINE_TYPE | Sort CloudSQL instances by database engine type (MYSQL, POSTGRES, SQLSERVER). |
| GCP_CLOUD_SQL_INSTANCE_NATIVE_ID | Sort CloudSQL instances by native ID (instance name). |
| GCP_CLOUD_SQL_INSTANCE_PROJECT_NAME | Sort CloudSQL instances by project name. |
| GCP_DISK_LOCATION | Sort GCP disk by location (for regional disk: location=region, for zonal disk: location=zone). |
| GCP_DISK_NATIVE_ID | Sort GCP disks by native ID. |
| GCP_DISK_NATIVE_NAME | Sort GCP disks by native name. |
| GCP_DISK_PROJECT_NAME | Sort GCP disks by project name. |
| GCP_DISK_SIZE | Sort GCP disk by size. |
| GCP_INSTANCE_NATIVE_ID | Sort GCP Instances by Native ID. |
| GCP_INSTANCE_NATIVE_NAME | Sort GCP Instances by Native Name. |
| GCP_INSTANCE_NETWORK_NAME | Sort GCP Instances by Network Name. |
| GCP_INSTANCE_PROJECT_NAME | Sort GCP Instances by Project Name. |
| GCP_INSTANCE_REGION | Sort GCP Instances by Region. |
| GCP_INSTANCE_TYPE | Sort GCP Instances by Instance Type. |
| GCP_PROJECT_DISK_COUNT | Sort GCP Project by Disk count. |
| GCP_PROJECT_INSTANCE_COUNT | Sort GCP Projects by Instance Count. |
| GCP_PROJECT_NATIVE_ID | Sort GCP Projects by Native ID. |
| GCP_PROJECT_NUMBER | Sort GCP Projects by Project Number. |
| GCP_PROJECT_ORG_NAME | Sort GCP Projects by Organization Name. |
| GITHUB_REPO_SIZE | Sort GitHub repositories by size. |
| GLUE_ICEBERG_DATABASE_AWS_ACCOUNT_NAME | Sort Glue Iceberg Databases by ancestor AWS account name. |
| GLUE_ICEBERG_DATABASE_CATALOG_NAME | Sort Glue Iceberg Databases by parent catalog name. |
| GLUE_ICEBERG_TABLE_AWS_ACCOUNT_NAME | Sort Glue Iceberg Tables by ancestor AWS account name. |
| GLUE_ICEBERG_TABLE_CATALOG_NAME | Sort Glue Iceberg Tables by grandparent catalog name. |
| GLUE_ICEBERG_TABLE_DATABASE_NAME | Sort Glue Iceberg Tables by parent database name. |
| GWS_USER_EMAIL_ADDRESS | Sort Google Workspace users by primary email address. |
| GWS_USER_ORG_UNIT | Sort Google Workspace users by organization unit name. |
| ID | Sort by ID of managed object. |
| K8S_CLUSTER_NAME | Sort based on Kubernetes cluster name. |
| K8S_POSTGRES_DB_CLUSTER_LAST_REFRESH | Sort Kubernetes PostgreSQL database clusters by the time of their last successful metadata refresh. |
| K8S_POSTGRES_DB_CLUSTER_STATUS | Sort Kubernetes PostgreSQL database clusters by status severity: OK, UNKNOWN, WARNING, then ERROR in ascending order. |
| MANAGED_VOLUME_LAST_RESET_REASON | Sort Managed Volumes by last reset reason. MVs with last_reset_reason populated will be sorted first, followed by those without a reset reason. |
| MONGO_DATABASE_NAME_FOR_COLLECTION | Sort the MongoDB collection objects based on their database name. |
| MONGO_SOURCE_NAME_FOR_COLLECTION | Sort the MongoDB collection objects based on their source name. |
| MONGO_SOURCE_NAME_FOR_DB | Sort the MongoDB database objects based on their source name. |
| MSSQL_AVAILABILITY_GROUP_COPY_ONLY | Sort MSSQL availability groups by copy only. |
| MSSQL_DATABASE_COPY_ONLY | Sort MSSQL databases by copy only. |
| MSSQL_FAILOVER_DATABASE_COUNT | Sort MSSQL failover clusters by database count. |
| MSSQL_HOST_CONNECTION_STATUS | Sort MSSQL hosts by connection status. |
| MSSQL_HOST_DB_COUNT | Sort MSSQL hosts by number of databases. |
| MSSQL_HOST_INSTANCE_COUNT | Sort MSSQL instance count on host page. |
| MSSQL_INSTANCE_DB_COUNT | Sort MSSQL instances by number of databases. |
| NAME | Sort by name. |
| OBJECT_TYPE | Sort by object type. |
| PAUSE_SINCE | Sort objects by pause start time. This should only be used when IS_DIRECTLY_PAUSED filter is also provided as true. |
| PHYSICAL_HOST_CONNECTION_STATUS | Sort physical hosts by connection status. |
| PHYSICAL_HOST_OS_NAME | Sort physical hosts by OS name. |
| PHYSICAL_HOST_RBS_UPGRADE_STATUS | Sort physical hosts by upgrade status. |
| POWER_PLATFORM_APP_LAST_MODIFIED | Sort Power Platform apps by last modified time. |
| POWER_PLATFORM_APP_TYPE | Sort Power Platform apps by app type. |
| POWER_PLATFORM_FLOW_LAST_MODIFIED | Sort Power Platform flows by last modified time. |
| POWER_PLATFORM_FLOW_TYPE | Sort Power Platform flows by flow type. |
| RDS_INSTANCE_VPC_ID | Sort RDS instances by VPC ID. |
| RECOVERY_PLAN_LAST_RECOVERY_OUTCOME | Sort Recovery Plans by the most recent terminal recovery outcome from failover_summary. Plans with no recovery sort to the end (NULL last). Uses a correlated MAX(created_at) subquery on failover_summary because the latest-terminal-row-per-blueprint selection cannot be expressed as a simple INNER JOIN + ORDER BY without a window function (unsupported in MySQL 5.7). The composite index failover_summary_bp_outcome_idx on (blueprint_id, parent_recovery_id, outcome, created_at) added in migration m0278 enables an index-only scan for this subquery. |
| RECOVERY_PLAN_STATUS | Sort Recovery Plans by blueprint status (CONFIGURED, PARTIAL, etc.). |
| S3_TABLES_ICEBERG_NAMESPACE_AWS_ACCOUNT_NAME | Sort S3 Tables Iceberg Namespaces by ancestor AWS account name. |
| S3_TABLES_ICEBERG_NAMESPACE_CATALOG_NAME | Sort S3 Tables Iceberg Namespaces by parent catalog name. |
| S3_TABLES_ICEBERG_TABLE_AWS_ACCOUNT_NAME | Sort S3 Tables Iceberg Tables by ancestor AWS account name. |
| S3_TABLES_ICEBERG_TABLE_CATALOG_NAME | Sort S3 Tables Iceberg Tables by grandparent catalog name. |
| S3_TABLES_ICEBERG_TABLE_NAMESPACE_NAME | Sort S3 Tables Iceberg Tables by parent namespace name. |
| SALESFORCE_OBJECT_LABEL | Sort the Salesforce objects based on their label. |
| SAP_HANA_SYSTEM_SID | Sort SAP HANA systems by system SID. |
| SAP_HANA_SYSTEM_STATUS | Sort SAP HANA systems by system RBS status. |
| SENSITIVITY_HITS | Sort based on sensitivity hits. |
| SENSITIVITY_STATUS | Sort based on sensitivity status. |
| UNMANAGED_OBJECTS_ARCHIVAL_STORAGE_BYTES | Sort unmanaged objects by archival storage size. |
| UNMANAGED_OBJECTS_DOWNLOADED_SNAPSHOTS_BYTES | Sort unmanaged objects by downloaded (rehydrated) snapshot storage size. |
| UNMANAGED_OBJECTS_LOCAL_STORAGE_BYTES | Sort unmanaged objects by local storage size. |
| UNMANAGED_OBJECTS_LOCATION | Sort based on unmanaged object location. |
| UNMANAGED_OBJECTS_STATUS | Sort based on unmanaged object status. |
| UNMANAGED_OBJECTS_UNEXPIRED_SNAPSHOT_COUNT | Sort unmanaged objects by number of snapshot count. |
| VMWARE_VCENTER_NAME_AND_VM_NAME | Sort based on the combination of vCenter name and virtual machine name. |
| VMWARE_VM_AGENT_STATUS | Sort based on the VMware virtual machine agent status. |
| VMWARE_VM_HOST_NAME | Sort vSphere virtual machines by the name of the compute cluster of their ESXi host, or by the host name when the host is not in a compute cluster. |
| VSPHERE_DATASTORE_CAPACITY | Sort vSphere datastores by capacity. |
| VSPHERE_DATASTORE_FREE_SPACE | Sort vSphere datastores by free space. |
| VSPHERE_DATASTORE_TYPE | Sort vSphere datastores by datastore type. |
