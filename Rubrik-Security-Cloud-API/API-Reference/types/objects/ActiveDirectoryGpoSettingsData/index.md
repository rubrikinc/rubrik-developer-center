# ActiveDirectoryGpoSettingsData

Supported in v9.4+

## Fields

| Field      | Type    | Description                                                                                                                                                                                                    |
| ---------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| data       | String! | Required. Supported in v9.4+ v9.4-v9.6: GPO settings data in html or xml format. v9.7: GPO settings data in html or xml format. This may be a partial chunk of the full settings data, starting at the offset. |
| domainSid  | String! | Required. Supported in v9.4+ SID of the Active Directory domain.                                                                                                                                               |
| gpoId      | String! | Required. Supported in v9.4+ ID of the GPO for which settings needs to be retrieved.                                                                                                                           |
| hasMore    | Boolean | Specifies whether more GPO settings data is available after the returned chunk. When true, request the next chunk with offset set to the sum of the returned offset and the length of the returned data.       |
| offset     | Int     | Character offset within the full GPO settings data at which the returned data starts.                                                                                                                          |
| snapshotId | String! | Required. Supported in v9.4+ Snapshot ID of the GPO from which settings are retrieved.                                                                                                                         |

## Used By

**Referenced by**

- [GetLatestGpoSettingsRes.gpoSettings](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/GetLatestGpoSettingsRes/index.md)
- [GpoSettingsChangeDataRes.currGpoSettings](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/GpoSettingsChangeDataRes/index.md)
- [GpoSettingsChangeDataRes.prevGpoSettings](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/GpoSettingsChangeDataRes/index.md)
