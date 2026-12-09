# oktaGeneralSecuritySettings

OktaGeneralSecuritySettings returns the backed-up org-wide security settings, such as ThreatInsight, in a snapshot, for browsing before recovery. Bounded result, at most one entry per setting type.

## Arguments

| Argument                | Type                                                                                                                                                            | Description                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| snapshotId *(required)* | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)!                                                       | ID of the snapshot.                                 |
| settingTypes            | \[[OktaGeneralSecuritySettingType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaGeneralSecuritySettingType/index.md)!\] | Setting types to return. Empty returns all of them. |

## Returns

[OktaGeneralSecuritySettingsResp](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaGeneralSecuritySettingsResp/index.md)!

## Sample

```graphql
query OktaGeneralSecuritySettings($snapshotId: UUID!) {
  oktaGeneralSecuritySettings(snapshotId: $snapshotId)
}
```

```json
{
  "snapshotId": "00000000-0000-0000-0000-000000000000"
}
```

```json
{
  "data": {
    "oktaGeneralSecuritySettings": {
      "settings": [
        {
          "displayName": "example-string",
          "id": "example-string",
          "settingType": "GENERAL_SECURITY_SETTING_TYPE_THREAT_INSIGHT"
        }
      ]
    }
  }
}
```
