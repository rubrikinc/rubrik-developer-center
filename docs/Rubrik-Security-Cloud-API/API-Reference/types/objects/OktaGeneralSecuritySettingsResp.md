# OktaGeneralSecuritySettingsResp

Response for the Okta General Security Settings browse API.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| settings | [[OktaGeneralSecuritySetting](OktaGeneralSecuritySetting.md)!]! | The backed-up settings, at most one per setting type. Empty when the snapshot has none of the requested settings. |

## Used By

**Queries**

- [query: oktaGeneralSecuritySettings](../../queries/oktaGeneralSecuritySettings.md)
