# OktaGeneralSecuritySettingsResp

Response for the Okta General Security Settings browse API.

## Fields

| Field    | Type                                                                                                                                                       | Description                                                                                                       |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| settings | \[[OktaGeneralSecuritySetting](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaGeneralSecuritySetting/index.md)!\]! | The backed-up settings, at most one per setting type. Empty when the snapshot has none of the requested settings. |

## Used By

**Queries**

- [query: oktaGeneralSecuritySettings](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaGeneralSecuritySettings/index.md)
