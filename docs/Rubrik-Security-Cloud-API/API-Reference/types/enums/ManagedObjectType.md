# ManagedObjectType

All supported Rubrik managed objects.

## Values

| Value | Description |
|-------|-------------|
| ACTIVE_DIRECTORY_DOMAIN | On-prem Active Directory domain. |
| ACTIVE_DIRECTORY_DOMAIN_CONTROLLER | On-prem Active Directory domain controller. |
| ACTIVE_DIRECTORY_FOREST | On-prem Active Directory forest. |
| AGENT_CLOUD_POLICY | Rubrik Agent Cloud policy. |
| ANTHROPIC_CHILD_ORG | Anthropic child organization. |
| ANTHROPIC_CHILD_ORG_SETTINGS | Anthropic child organization settings (workload, leaf). |
| ANTHROPIC_CHILD_ORG_USER | Anthropic child organization user. |
| ANTHROPIC_DEVICE | Anthropic endpoint device (workload, leaf). |
| ANTHROPIC_ORG | Anthropic organization (cloud or endpoint kind). |
| ANTHROPIC_ORG_LOCAL_SESSIONS | Claude local sessions of an Anthropic organization (workload, leaf). |
| ANTHROPIC_ORG_SETTINGS | Anthropic organization settings (workload, leaf). |
| ANTHROPIC_USER_CLAUDE_CHAT | Anthropic user Claude chat (workload, leaf). |
| APP_BLUEPRINT | Orchestrated Application Recovery Blueprint. |
| ATLASSIAN_SITE | Atlassian site. |
| AUTH0_TENANT | Auth0 tenant. |
| AWS_NATIVE_ACCOUNT | AWS account. |
| AWS_NATIVE_CONFIG | Aws Native Config. |
| AWS_NATIVE_DYNAMODB_TABLE | DynamoDB table. |
| AWS_NATIVE_EBS_VOLUME | AWS Elastic Block Store volume. |
| AWS_NATIVE_EC2_INSTANCE | AWS Elastic Compute Cloud instance. |
| AWS_NATIVE_RDS_INSTANCE | AWS Relational Database Service instance. |
| AWS_NATIVE_REGION | AWS Native Region. |
| AWS_NATIVE_S3_BUCKET | AWS native S3 Bucket. |
| AZURE_AD_DIRECTORY | Azure AD Directory. |
| AZURE_COSMOS_NOSQL_ACCOUNT | Azure Cosmos NoSQL account. |
| AZURE_COSMOS_NOSQL_CONTAINER | Azure Cosmos NoSQL container. |
| AZURE_COSMOS_NOSQL_DATABASE | Azure Cosmos NoSQL database. |
| AZURE_DEVOPS_ORGANIZATION | Azure DevOps organization. |
| AZURE_DEVOPS_PROJECT | Azure DevOps project. |
| AZURE_DEVOPS_PROJECT_ARTIFACTS_FIXED_OBJECT | Azure DevOps project artifacts (feeds and packages). |
| AZURE_DEVOPS_PROJECT_FIXED_OBJECT | Azure DevOps project-scoped fixed object to represent non repo entity. |
| AZURE_DEVOPS_REPOSITORY | Azure DevOps repository. |
| AZURE_MANAGED_DISK | Azure managed disk. |
| AZURE_POSTGRES_FLEXIBLE_SERVER | Azure Postgres Flexible Server. |
| AZURE_REGION | Azure Region. |
| AZURE_RESOURCE_GROUP | Azure common resource group. |
| AZURE_RESOURCE_GROUP_FOR_DISK_HIERARCHY | Azure resource group for disk hierarchy. |
| AZURE_RESOURCE_GROUP_FOR_VM_HIERARCHY | Azure resource group for virtual machine hierarchy. |
| AZURE_SQL_DATABASE_DB | Azure SQL Database. |
| AZURE_SQL_DATABASE_SERVER | Azure SQL Database server. |
| AZURE_SQL_MANAGED_INSTANCE_DB | Azure SQL Managed Instance database. |
| AZURE_SQL_MANAGED_INSTANCE_SERVER | Azure SQL Managed Instance server. |
| AZURE_STORAGE_ACCOUNT | Azure Storage Account. |
| AZURE_SUBSCRIPTION | Azure subscription. |
| AZURE_UNMANAGED_DISK | Azure unmanaged disk. |
| AZURE_VIRTUAL_MACHINE | Azure virtual machine. |
| BLUEPRINT | Blueprint. |
| CASSANDRA_COLUMN_FAMILY | Cassandra column family. |
| CASSANDRA_KEYSPACE | Cassandra keyspace. |
| CASSANDRA_SOURCE | Cassandra source. |
| CLOUD_DIRECT_NAS_BUCKET | NAS Cloud direct bucket. |
| CLOUD_DIRECT_NAS_EXPORT | Cloud Direct NAS export. |
| CLOUD_DIRECT_NAS_NAMESPACE | NAS Cloud Direct namespace. |
| CLOUD_DIRECT_NAS_SHARE | NAS Cloud Direct share. |
| CLOUD_DIRECT_NAS_SYSTEM | NAS Cloud Direct system. |
| CLOUD_NATIVE_TAG_RULE | Cloud tag rule. |
| CONFLUENCE_SPACE | Confluence Space. |
| D365_DATAVERSE_TABLE | Dataverse Table. |
| D365_FIXED_OBJECT | Dataverse Metadata. |
| D365_ORGANIZATION | D365 Organization. |
| DB2_DATABASE | DB2 database. |
| DB2_INSTANCE | DB2 instance. |
| EXCHANGE_DAG | Exchange Database Availability Group. |
| EXCHANGE_DATABASE | Exchange Database. |
| EXCHANGE_HOST | Exchange Host. |
| EXCHANGE_SERVER | Exchange Server. |
| FAILOVER_CLUSTER_APP | Failover cluster app. |
| FAKE_OBJECT_TYPE | Fake object type, used for testing only. |
| FELDSPAR_SITE | Feldspar site. |
| FILESET_TEMPLATE | Fileset template. |
| FUSION_COMPUTE_CLUSTER | FusionCompute cluster. |
| FUSION_COMPUTE_DATASTORE | FusionCompute datastore. |
| FUSION_COMPUTE_HOST | FusionCompute host. |
| FUSION_COMPUTE_NETWORK | FusionCompute network. |
| FUSION_COMPUTE_SITE | FusionCompute site. |
| FUSION_COMPUTE_VIRTUAL_MACHINE | FusionCompute virtual machine. |
| FUSION_COMPUTE_VRM | FusionCompute VRM (Virtual Resource Manager). |
| GCP_ALLOY_DB_CLUSTER | GCP AlloyDB Cluster. |
| GCP_BIGQUERY_DATASET | GCP BigQuery Dataset. |
| GCP_CLOUD_SQL_INSTANCE | GCP Cloud SQL Instance. |
| GCP_GCS_BUCKET | GCP GCS Bucket. |
| GCP_NATIVE_DISK | GCP disk. |
| GCP_NATIVE_GCE_INSTANCE | GCP Google Compute Engine instance. |
| GCP_NATIVE_PROJECT | GCP project. |
| GITHUB_ORGANIZATION | GitHub organization. |
| GITHUB_ORG_PACKAGES_FIXED_OBJECT | GitHub organization packages. |
| GITHUB_REPOSITORY | GitHub repository. |
| GLUE_ICEBERG_CATALOG | Glue Iceberg catalog. |
| GLUE_ICEBERG_DATABASE | Glue Iceberg database. |
| GLUE_ICEBERG_TABLE | Glue Iceberg table. |
| GOOGLE_WORKSPACE_ADMIN_SETTINGS | Google Workspace admin settings container -- one per org, backed by saasapps_fixed_objects. |
| GOOGLE_WORKSPACE_GROUP | Google Workspace Group. |
| GOOGLE_WORKSPACE_GROUPS_METADATA | Google Workspace Groups metadata snappable -- one per org, backed by saasapps_fixed_objects. Stores group settings and membership data for all groups in the org. |
| GOOGLE_WORKSPACE_ORGANIZATION | Google Workspace Organisation. |
| GOOGLE_WORKSPACE_ORG_UNIT | Google Workspace Organisation units. |
| GOOGLE_WORKSPACE_SHARED_DRIVE | Google Workspace Shared Drive. |
| GOOGLE_WORKSPACE_USER | Google Workspace User. |
| GOOGLE_WORKSPACE_USER_DRIVE | Google Workspace User Drive. |
| GOOGLE_WORKSPACE_USER_MAILBOX | Google Workspace User Mailbox. |
| GROUP | Rubrik SaaS user group. |
| HOST_FAILOVER_CLUSTER | Host failover cluster. |
| HOST_SHARE | Host share. |
| HPE_VME_CLOUD | HPE Virtual Machine Essentials cloud. |
| HPE_VME_CLUSTER | HPE Virtual Machine Essentials cluster. |
| HPE_VME_GROUP | HPE Virtual Machine Essentials group. |
| HPE_VME_HOST | HPE Virtual Machine Essentials host. |
| HPE_VME_INSTANCE | HPE Virtual Machine Essentials instance. An inventory hierarchy level, not a protectable object. |
| HPE_VME_MANAGER | HPE Virtual Machine Essentials manager. |
| HPE_VME_VIRTUAL_MACHINE | HPE Virtual Machine Essentials virtual machine. The protectable object in this hierarchy. |
| HYPERV_CLUSTER | Hyper-V cluster. |
| HYPERV_SCVMM | Hyper-V System Center Virtual Machine Manager. |
| HYPERV_SERVER | Hyper-V server. |
| HYPERV_VIRTUAL_MACHINE | Hyper-V virtual machine. |
| INFORMIX_INSTANCE | Informix Instance. |
| IRISDB_DATABASE | IRIS database (Epic EpicCare database). |
| IRISDB_INSTANCE | IRIS DB instance (Epic EpicCare database host node). |
| JIRA_FIXED_OBJECT | Jira fixed object. |
| JIRA_PROJECT | Jira project. |
| K8S_CLUSTER | On-prem Kubernetes Cluster. |
| K8S_LABEL | Kubernetes label. |
| K8S_NAMESPACE_V2 | Kubernetes Namespace V2. |
| K8S_POSTGRES_DATABASE | Kubernetes Postgres database. |
| K8S_POSTGRES_DB_CLUSTER | Kubernetes Postgres database cluster. |
| K8S_PROTECTION_SET | On-prem Kubernetes Protection Set. |
| K8S_VIRTUAL_MACHINE | Kubernetes Virtual Machine. |
| KUPR_CLUSTER | Kubernetes cluster. |
| KUPR_NAMESPACE | Kubernetes namespace. |
| LINUX_FILESET | Linux fileset. |
| M365_BACKUP_STORAGE_GROUP | M365 Backup Storage Group. |
| M365_BACKUP_STORAGE_MAILBOX | M365 Backup Storage Mailbox. |
| M365_BACKUP_STORAGE_ONEDRIVE | M365 Backup Storage Onedrive. |
| M365_BACKUP_STORAGE_ORGANIZATION | M365 Backup Storage Organization. |
| M365_BACKUP_STORAGE_SHAREPOINT_SITE | M365 Backup Storage Sharepoint Site. |
| M365_BACKUP_STORAGE_USER | M365 Backup Storage User. |
| M365_CONFIGS_DEFENDER | M365 Configurations Defender for Office 365 settings. |
| M365_CONFIGS_EXCHANGE | M365 Configurations Exchange Online settings. |
| M365_CONFIGS_ONEDRIVE | M365 Configurations OneDrive settings. |
| M365_CONFIGS_ORG | M365 Configurations Organization. |
| M365_CONFIGS_PURVIEW | M365 Configurations Purview settings. |
| M365_CONFIGS_SHAREPOINT | M365 Configurations SharePoint settings. |
| M365_CONFIGS_TEAMS | M365 Configurations Teams settings. |
| MANAGED_VOLUME | Managed Volume. |
| MANAGED_VOLUME_EXPORT | Managed Volume Export. |
| MARIADB_DATABASE | MariaDB Database. |
| MARIADB_INSTANCE | MariaDB Instance. |
| MONGODB_COLLECTION | MongoDB collection. |
| MONGODB_DATABASE | MongoDB database. |
| MONGODB_SOURCE | MongoDB source. |
| MONGO_COLLECTION | MongoDB collection. |
| MONGO_COLLECTION_SET | MongoDB Collection Set. |
| MONGO_DATABASE | MongoDB Database. |
| MONGO_DB *(deprecated: MONGO_DB is deprecated and no longer used.)* | MongoDB database. |
| MONGO_SOURCE | MongoDB source. |
| MSSQL_AVAILABILITY_GROUP | MSSQL availability group. |
| MSSQL_DAG | MSSQL database availability group. |
| MSSQL_DATABASE | MSSQL database. |
| MSSQL_HOST | MSSQL Host. |
| MSSQL_INSTANCE | MSSQL instance. |
| MYSQLDB_DATABASE | MySQL Database. |
| MYSQLDB_INSTANCE | MySQL Instance. |
| NAS_FILESET | NAS fileset associated with a NAS share object. |
| NAS_NAMESPACE | NAS namespace. |
| NAS_SHARE | NAS share. |
| NAS_SYSTEM | NAS system. |
| NAS_VOLUME | NAS volume. |
| NUTANIX_CATEGORY | Nutanix Category. |
| NUTANIX_CATEGORY_VALUE | Nutanix Category Value. |
| NUTANIX_CLUSTER | Nutanix cluster. |
| NUTANIX_ERA | Nutanix Era. |
| NUTANIX_PRISM_CENTRAL | Nutanix Prism Central. |
| NUTANIX_VIRTUAL_MACHINE | Nutanix virtual machine. |
| O365_CALENDAR | O365 calendar. |
| O365_GROUP | O365 group. |
| O365_INDIVIDUAL_MAILBOX | O365 individual mailbox. |
| O365_INDIVIDUAL_USER | O365 individual user. |
| O365_MAILBOX | O365 mailbox. |
| O365_ONEDRIVE | O365 OneDrive. |
| O365_ORGANIZATION | O365 organization. |
| O365_SHARED_MAILBOX | O365 shared mailbox. |
| O365_SHARED_USER | O365 shared user. |
| O365_SHAREPOINT_DRIVE | O365 SharePoint drive. |
| O365_SHAREPOINT_LIST | O365 SharePoint list. |
| O365_SITE | O365 site. |
| O365_TEAMS | O365 Teams. |
| O365_USER | O365 user. |
| OKTA_TENANT | Okta tenant. |
| OLVM_COMPUTE_CLUSTER | OLVM Compute Cluster. |
| OLVM_DATACENTER | OLVM Datacenter. |
| OLVM_HOST | OLVM Host. |
| OLVM_MANAGER | OLVM Manager. |
| OLVM_TAG | OLVM Tag. |
| OLVM_VIRTUAL_MACHINE | OLVM Virtual Machine. |
| OPENSTACK_AVAILABILITY_ZONE | Openstack Availability Zone. |
| OPENSTACK_DOMAIN | Openstack Domain. |
| OPENSTACK_ENVIRONMENT | Openstack Environment. |
| OPENSTACK_HOST | Openstack Host. |
| OPENSTACK_IMAGE | Openstack Image. |
| OPENSTACK_PROJECT | Openstack Project. |
| OPENSTACK_REGION | Openstack Region. |
| OPENSTACK_TAG | Openstack tag, one entity per (environment, project, Nova tag string). |
| OPENSTACK_VIRTUAL_MACHINE | Openstack Virtual Machine. |
| ORACLE_DATABASE | Oracle database. |
| ORACLE_DATA_GUARD_GROUP | Oracle Data Guard Group. |
| ORACLE_FAILOVER_CLUSTER | Oracle failover cluster: a customer-asserted machine set for Oracle AIX PowerHA active-passive clusters. |
| ORACLE_FAILOVER_SERVICE | Oracle failover service: a logical HA resource group under an Oracle failover cluster. |
| ORACLE_HOST | Oracle host. |
| ORACLE_RAC | Oracle Real Application Cluster. |
| PHYSICAL_HOST | Physical host. |
| PING_FEDERATE_CLUSTER | Ping Federate cluster. |
| POSTGRES_DATABASE | Postgres Database. |
| POSTGRES_DB_CLUSTER | Postgres Database Cluster. |
| POWER_PLATFORM_AI_FLOW | Power Platform AI Flow. |
| POWER_PLATFORM_BUSINESS_PROCESS_FLOW | Power Platform Business Process Flow. |
| POWER_PLATFORM_BUSINESS_RULE | Power Platform Business Rule. |
| POWER_PLATFORM_CANVAS_APP | Power Platform Canvas App. |
| POWER_PLATFORM_CLASSIC_WORKFLOW | Power Platform Classic Workflow. |
| POWER_PLATFORM_CLOUD_FLOW | Power Platform Cloud Flow. |
| POWER_PLATFORM_CUSTOM_ACTION | Power Platform Custom Action. |
| POWER_PLATFORM_DESKTOP_FLOW | Power Platform Desktop Flow. |
| POWER_PLATFORM_DIALOG | Power Platform Dialog. |
| POWER_PLATFORM_ENVIRONMENT | Power Platform environment. |
| POWER_PLATFORM_MODEL_DRIVEN_APP | Power Platform Model-Driven App. |
| PROXMOX_CLUSTER | Proxmox cluster. |
| PROXMOX_ENVIRONMENT | Proxmox environment. |
| PROXMOX_NODE | Proxmox node. |
| PROXMOX_TAG | Proxmox tag. |
| PROXMOX_VIRTUAL_MACHINE | Proxmox virtual machine. |
| PURE_STORAGE_ARRAY | Pure Storage array. |
| PURE_STORAGE_PROTECTION_GROUP | Pure Storage protection group. |
| PURE_STORAGE_VOLUME | Pure Storage volume. |
| RECOVERY_PLAN *(deprecated: RECOVERY_PLAN is deprecated and no longer used.)* | Recovery Plan. |
| ROOT | Root Node. |
| RSC_TAG | RSC tag. Logical container used to group inventory objects for organization and policy assignment (e.g., SLA Domain inheritance via tag). |
| S3_TABLES_ICEBERG_CATALOG | S3 Tables Iceberg catalog. |
| S3_TABLES_ICEBERG_NAMESPACE | S3 Tables Iceberg namespace. |
| S3_TABLES_ICEBERG_TABLE | S3 Tables Iceberg table. |
| SALESFORCE_FIXED_OBJECT | Salesforce metadata. |
| SALESFORCE_OBJECT | Salesforce object. |
| SALESFORCE_ORGANIZATION | Salesforce organization. |
| SANGFOR_AVAILABILITY_ZONE | Sangfor availability zone (resource pool). |
| SANGFOR_CLUSTER | Sangfor cluster. |
| SANGFOR_DATASTORE | Sangfor datastore. |
| SANGFOR_HOST | Sangfor host. |
| SANGFOR_NETWORK | Sangfor network. |
| SANGFOR_SCP | Sangfor Cloud Platform (SCP) manager. |
| SANGFOR_VIRTUAL_MACHINE | Sangfor virtual machine. The protectable object in this hierarchy. |
| SAP_HANA_DATABASE | SAP HANA database. |
| SAP_HANA_SYSTEM | SAP HANA system. |
| SHARE_FILESET | Share fileset. |
| SNAPMIRROR_CLOUD | SnapMirror Cloud. |
| UNKNOWN_MANAGED_OBJECT_TYPE | Unsupported managed object type NB: ideally we should use 0, but we missed it. using 10000 to make coding and debugging easier with number in logs. |
| USER | Rubrik SaaS user. |
| VCD | VMware vCloud Director. |
| VCD_CATALOG | VMware vCloud Director catalog. |
| VCD_ORG | VMware vCloud Director organization. |
| VCD_ORG_VDC | VMware vCloud Director organization virtual datacenter. |
| VCD_VAPP | VMware vCloud Director vApp. |
| VCD_VIM_SERVER | VMware vCloud Director Virtualized Infrastructure Manager Server. |
| VCFA_APPLIANCE | VMware Cloud Foundation Automation (VCFA) appliance. |
| VCFA_ORG | VCFA organization. |
| VCFA_PROJECT | VCFA project. |
| VCFA_REGION | VCFA region. |
| VCF_FLEET | VCF fleet -- one VCF Operations appliance. An inventory hierarchy level under the vSphere root, not a protectable object. |
| VCF_INSTANCE | VCF instance -- one SDDC Manager under a fleet. An inventory hierarchy level under the vSphere root, not a protectable object. |
| VOLUME_GROUP | Volume Group. |
| VSPHERE_COMPUTE_CLUSTER | VMware vSphere compute cluster. |
| VSPHERE_CONTENT_LIBRARY | VMware vSphere content library. |
| VSPHERE_DATACENTER | VMware vSphere datacenter. |
| VSPHERE_DATACENTER_FOLDER | VMware vSphere datacenter folder. |
| VSPHERE_DATASTORE | VMware vSphere datastore. |
| VSPHERE_DATASTORE_CLUSTER | VMware vSphere database cluster. |
| VSPHERE_FOLDER | VMware vSphere folder. |
| VSPHERE_HOST | VMware vSphere host. |
| VSPHERE_NAMESPACE | VMware vSphere Namespace. |
| VSPHERE_NETWORK | VMware vSphere network. |
| VSPHERE_RESOURCE_POOL | VMware vSphere resource pool. |
| VSPHERE_SUPERVISOR | VMware vSphere Supervisor. |
| VSPHERE_TAG | VMware vSphere tag. |
| VSPHERE_TAG_CATEGORY | VMware vSphere tag category. |
| VSPHERE_VCENTER | VMware vSphere vCenter. |
| VSPHERE_VIRTUAL_DISK | VMware vSphere virtual disk. |
| VSPHERE_VIRTUAL_MACHINE | VMware vSphere virtual machine. |
| WINDOWS_CLUSTER | Windows cluster. |
| WINDOWS_FILESET | Windows fileset. |
