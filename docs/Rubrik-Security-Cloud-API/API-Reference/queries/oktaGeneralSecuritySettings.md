# oktaGeneralSecuritySettings

OktaGeneralSecuritySettings returns the backed-up org-wide security settings, such as ThreatInsight, in a snapshot, for browsing before recovery. Bounded result, at most one entry per setting type.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| snapshotId *(required)* | [UUID](../types/scalars/UUID.md)! | ID of the snapshot. |
| settingTypes | [[OktaGeneralSecuritySettingType](../types/enums/OktaGeneralSecuritySettingType.md)!] | Setting types to return. Empty returns all of them. |

## Returns

[OktaGeneralSecuritySettingsResp](../types/objects/OktaGeneralSecuritySettingsResp.md)!

## Sample

=== "Query"

    ```graphql
    query OktaGeneralSecuritySettings($snapshotId: UUID!) {
      oktaGeneralSecuritySettings(snapshotId: $snapshotId)
    }
    ```

=== "Variables"

    ```json
    {
      "snapshotId": "00000000-0000-0000-0000-000000000000"
    }
    ```

=== "Example Response"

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
