# ActiveDirectoryForestRestoreInfo

Data a host promotion job reports about what it restored. Intended for use by Rubrik; not meant for direct use. Each field is set only when the job has the value.

## Fields

| Field                 | Type                                                                                                                                           | Description                                                                                                                                                                                                                                                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| dnsRegistrationStatus | [ForestRecoveryStepStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/ForestRecoveryStepStatus/index.md) | Status of registering and verifying the promoted domain controller's DNS records (A, CNAME and SRV) after host promotion. InProgress while the records are being registered and verified. Completed when the records are registered. Failed when they are not registered within the timeout. Absent until registration starts. |
| promotedDcFqdn        | String                                                                                                                                         | FQDN of the domain controller the host became after host promotion.                                                                                                                                                                                                                                                            |

## Used By

**Referenced by**

- [ActiveDirectoryForestRestoreStatus.restoreInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectoryForestRestoreStatus/index.md)
