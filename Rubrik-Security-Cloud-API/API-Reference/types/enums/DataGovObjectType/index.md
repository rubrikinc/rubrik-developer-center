# DataGovObjectType

Represents object types.

## Values

| Value                                | Description                                                                                                                        |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| AWS_NATIVE_DYNAMODB_TABLE            | Represents the AWS DynamoDB Table.                                                                                                 |
| AWS_NATIVE_EBS_VOLUME                | Represents the AWS EBS volume.                                                                                                     |
| AWS_NATIVE_EC2_INSTANCE              | Represents the AWS EC2 Instance.                                                                                                   |
| AWS_NATIVE_RDS_INSTANCE              | Represents the AWS RDS Instance.                                                                                                   |
| AWS_NATIVE_S3_BUCKET                 | Represents the AWS S3 bucket.                                                                                                      |
| AZURE_NATIVE_MANAGED_DISK            | Represents an Azure-native managed disk.                                                                                           |
| AZURE_NATIVE_ROOT                    | Represents the Microsoft Azure native root.                                                                                        |
| AZURE_NATIVE_SQL_DATABASE_DB         | Represents an Azure SQL Database.                                                                                                  |
| AZURE_NATIVE_SQL_MANAGED_INSTANCE_DB | Represents an Azure SQL Managed Instance database.                                                                                 |
| AZURE_NATIVE_STORAGE_ACCOUNT         | Represents an Azure Native Storage Account.                                                                                        |
| AZURE_NATIVE_VIRTUAL_MACHINE         | Represents an Azure-native virtual machine.                                                                                        |
| AZURE_RESOURCE_GROUP                 | Represents the Azure common resource group.                                                                                        |
| AZURE_SUBSCRIPTION                   | Represents the Azure subscription.                                                                                                 |
| CDM                                  | Represents all the object types that belong to CDM. This is the default value and is added for maintaining backward compatability. |
| CDM_CLUSTER                          | Represents the Rubrik CDM cluster.                                                                                                 |
| CLOUD_DIRECT_NAS_BUCKET              | Represents a NAS Cloud Direct bucket.                                                                                              |
| CLOUD_DIRECT_NAS_EXPORT              | Represents the NAS Cloud Direct object.                                                                                            |
| CLOUD_DIRECT_NAS_SHARE               | Represents a NAS Cloud Direct share.                                                                                               |
| CLOUD_NATIVE_TAG_RULE                | Represents the Azure Cloud tag rule.                                                                                               |
| FUSION_COMPUTE_CLUSTER               | Represents the FusionCompute cluster.                                                                                              |
| FUSION_COMPUTE_HOST                  | Represents the FusionCompute host.                                                                                                 |
| FUSION_COMPUTE_ROOT                  | Represents the FusionCompute root.                                                                                                 |
| FUSION_COMPUTE_SITE                  | Represents the FusionCompute site.                                                                                                 |
| FUSION_COMPUTE_VIRTUAL_MACHINE       | Represents the FusionCompute virtual machine.                                                                                      |
| FUSION_COMPUTE_VRM                   | Represents the FusionCompute VRM.                                                                                                  |
| GCP_NATIVE_DISK                      | Represents the native GCP disk.                                                                                                    |
| GCP_NATIVE_GCE_INSTANCE              | Represents the GCP Native GCE Instance.                                                                                            |
| HPE_VME_CLOUD                        | Represents the HPE Virtual Machine Essentials cloud.                                                                               |
| HPE_VME_CLUSTER                      | Represents the HPE Virtual Machine Essentials cluster.                                                                             |
| HPE_VME_GROUP                        | Represents the HPE Virtual Machine Essentials group.                                                                               |
| HPE_VME_HOST                         | Represents the HPE Virtual Machine Essentials host.                                                                                |
| HPE_VME_MANAGER                      | Represents the HPE Virtual Machine Essentials manager.                                                                             |
| HPE_VME_ROOT                         | Represents the HPE Virtual Machine Essentials root.                                                                                |
| HPE_VME_VIRTUAL_MACHINE              | Represents the HPE Virtual Machine Essentials virtual machine.                                                                     |
| HYPERV_CLUSTER                       | Represents the Hyper-V cluster.                                                                                                    |
| HYPERV_ROOT                          | Represents Hyper-V root.                                                                                                           |
| HYPERV_SCVMM                         | Represents the HyperV SCVMM.                                                                                                       |
| HYPERV_SERVER                        | Represents the HyperV Server.                                                                                                      |
| HYPERV_VIRTUAL_MACHINE               | Represents the Hyper-V virtual machine object.                                                                                     |
| K8S_CLUSTER                          | Represents the Kubernetes cluster.                                                                                                 |
| K8S_NAMESPACE_V2                     | Represents the Kubernetes namespace.                                                                                               |
| K8S_PROTECTION_SET                   | Represents a Kubernetes protection set.                                                                                            |
| K8S_ROOT                             | Represents the Kubernetes root.                                                                                                    |
| K8S_VIRTUAL_MACHINE                  | Represents the Kubernetes virtual machine.                                                                                         |
| LINUX_FILESET                        | Represents the Linux Fileset object.                                                                                               |
| LINUX_HOST_ROOT                      | Represents the Linux host root.                                                                                                    |
| MSSQL_DATABASE                       | Represents the MSSQL Database.                                                                                                     |
| MSSQL_ROOT                           | Represents the MSSQL Root.                                                                                                         |
| NAS_FILESET                          | Represents the RSC NAS Fileset.                                                                                                    |
| NUTANIX_CLUSTER                      | Represents the Nutanix cluster.                                                                                                    |
| NUTANIX_ROOT                         | Represents the Nutanix root.                                                                                                       |
| NUTANIX_VIRTUAL_MACHINE              | Represents the Nutanix virtual machine object.                                                                                     |
| O365_GROUP                           | Represents the O365 group.                                                                                                         |
| O365_MAILBOX                         | Represents the O365 mailbox.                                                                                                       |
| O365_ONEDRIVE                        | Represents the O365 OneDrive object.                                                                                               |
| O365_ORGANIZATION                    | Represents the O365 organization.                                                                                                  |
| O365_ROOT                            | Represents the Microsoft Office 365 root.                                                                                          |
| O365_SHAREPOINT_DRIVE                | Represents the O365 SharePoint Drive object.                                                                                       |
| O365_SHAREPOINT_SITE                 | Represents the O365 SharePoint Site object.                                                                                        |
| OBJECT_TYPE_UNSPECIFIED              | Unknown object type.                                                                                                               |
| OLVM_COMPUTE_CLUSTER                 | Represents the OLVM compute cluster.                                                                                               |
| OLVM_DATACENTER                      | Represents the OLVM datacenter.                                                                                                    |
| OLVM_HOST                            | Represents the OLVM host.                                                                                                          |
| OLVM_MANAGER                         | Represents the OLVM manager.                                                                                                       |
| OLVM_ROOT                            | Represents the OLVM root.                                                                                                          |
| OLVM_VIRTUAL_MACHINE                 | Represents the OLVM virtual machine.                                                                                               |
| OPENSTACK_AVAILABILITY_ZONE          | Represents the OpenStack availability zone.                                                                                        |
| OPENSTACK_DOMAIN                     | Represents the OpenStack domain.                                                                                                   |
| OPENSTACK_ENVIRONMENT                | Represents the OpenStack environment.                                                                                              |
| OPENSTACK_HOST                       | Represents the OpenStack host.                                                                                                     |
| OPENSTACK_PROJECT                    | Represents the OpenStack project.                                                                                                  |
| OPENSTACK_REGION                     | Represents the OpenStack region.                                                                                                   |
| OPENSTACK_ROOT                       | Represents the OpenStack root.                                                                                                     |
| OPENSTACK_VIRTUAL_MACHINE            | Represents the OpenStack virtual machine.                                                                                          |
| ORACLE_DATABASE                      | Represents the Oracle database.                                                                                                    |
| ORACLE_DATA_GUARD_GROUP              | Represents the Oracle Data Guard Group.                                                                                            |
| ORACLE_ROOT                          | Represents the Oracle root.                                                                                                        |
| PHYSICAL_HOST                        | Represents the Physical host.                                                                                                      |
| PROXMOX_CLUSTER                      | Represents the Proxmox cluster.                                                                                                    |
| PROXMOX_ENVIRONMENT                  | Represents the Proxmox environment.                                                                                                |
| PROXMOX_NODE                         | Represents the Proxmox node.                                                                                                       |
| PROXMOX_ROOT                         | Represents the Proxmox root.                                                                                                       |
| PROXMOX_VIRTUAL_MACHINE              | Represents the Proxmox virtual machine.                                                                                            |
| SALESFORCE_OBJECT                    | Represents the Salesforce object.                                                                                                  |
| SALESFORCE_ORGANIZATION              | Represents the Salesforce organization.                                                                                            |
| SALESFORCE_ROOT                      | Represents the Salesforce root.                                                                                                    |
| SHARE_FILESET                        | Represents the Share Fileset object.                                                                                               |
| VMWARE_DATACENTER                    | Represents the VMware Data Center.                                                                                                 |
| VMWARE_HOST                          | Represents the VMware Host.                                                                                                        |
| VMWARE_RESOURCE_POOL                 | Represents the VMware resource pool.                                                                                               |
| VMWARE_TAG_CATEGORY                  | Represents the VMware Tag Category.                                                                                                |
| VOLUME_GROUP                         | Represents the Volume Group object.                                                                                                |
| VSPHERE_COMPUTE_CLUSTER              | Represents the VMware compute cluster.                                                                                             |
| VSPHERE_DATACENTER_FOLDER            | Represents the VMware vSphere Datacenter folder.                                                                                   |
| VSPHERE_FOLDER                       | Represents the VMware vSphere folder.                                                                                              |
| VSPHERE_ROOT                         | Represents the vSphere root.                                                                                                       |
| VSPHERE_TAG                          | Represents the vSphere VMware tag.                                                                                                 |
| VSPHERE_VCENTER                      | Represents the VMware vSphere Vcenter.                                                                                             |
| VSPHERE_VIRTUAL_MACHINE              | Represents the vSphere Virtual Machine object.                                                                                     |
| WINDOWS_FILESET                      | Represents the Windows Fileset object.                                                                                             |
| WINDOWS_HOST_ROOT                    | Represents the Windows host root.                                                                                                  |
