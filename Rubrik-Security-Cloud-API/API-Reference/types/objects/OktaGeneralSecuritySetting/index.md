# OktaGeneralSecuritySetting

An org-wide Okta security setting. Okta keeps exactly one of each type per org, so the setting has no Okta ID of its own.

## Fields

| Field       | Type                                                                                                                                                                      | Description                                                                                                                                                                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| detail      | [OktaGeneralSecuritySettingDetailUnion](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/unions/OktaGeneralSecuritySettingDetailUnion/index.md) | The setting's type-specific configuration.                                                                                                                                                                                                           |
| displayName | String!                                                                                                                                                                   | The setting's English display name, used where Okta objects of every type are listed together, such as dependent objects. A client that shows the setting on its own should label it from setting_type, since this name is not localized.            |
| id          | String!                                                                                                                                                                   | Stable ID of the setting, derived from setting_type with one ID per type, such as "threat_insight". It is the same in every tenant and snapshot. Use it wherever an Okta object ID is expected, such as recovery input and dependent object filters. |
| settingType | [OktaGeneralSecuritySettingType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaGeneralSecuritySettingType/index.md)!               | The kind of setting.                                                                                                                                                                                                                                 |

## Used By

**Referenced by**

- [OktaGeneralSecuritySettingsResp.settings](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaGeneralSecuritySettingsResp/index.md)
