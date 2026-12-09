# ConnectionStatus

Connection status details of a SaaS organization.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| expirationTime | [DateTime](../scalars/DateTime.md) | The date and time the connection expires. |
| isAppUpgradeRequired | Boolean! | Whether the organization must install the current Rubrik app and re-authorize to stay connected. |
| lastUpdated | [DateTime](../scalars/DateTime.md) | The date and time the connection status was last updated. |
| orgId | [UUID](../scalars/UUID.md)! | ID of the Saas App organization. |
| status | [SaasConnectionStatus](../enums/SaasConnectionStatus.md)! | The status of the connection. |

## Used By

**Referenced by**

- [AnthropicOrg.connectionStatus](AnthropicOrg.md)
- [AtlassianSite.connectionStatus](AtlassianSite.md)
- [Dynamics365Organization.connectionStatus](Dynamics365Organization.md)
- [GoogleWorkspaceOrg.connectionStatus](GoogleWorkspaceOrg.md)
- [M365ConfigsOrg.connectionStatus](M365ConfigsOrg.md)
- [PowerPlatformEnvironment.connectionStatus](PowerPlatformEnvironment.md)
- SaasAppsOrganization.connectionStatus
- [SalesforceOrganization.connectionStatus](SalesforceOrganization.md)
