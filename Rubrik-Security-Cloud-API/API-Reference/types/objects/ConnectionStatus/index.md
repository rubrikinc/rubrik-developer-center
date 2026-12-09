# ConnectionStatus

Connection status details of a SaaS organization.

## Fields

| Field                | Type                                                                                                                                    | Description                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| expirationTime       | [DateTime](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/DateTime/index.md)                        | The date and time the connection expires.                                                        |
| isAppUpgradeRequired | Boolean!                                                                                                                                | Whether the organization must install the current Rubrik app and re-authorize to stay connected. |
| lastUpdated          | [DateTime](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/DateTime/index.md)                        | The date and time the connection status was last updated.                                        |
| orgId                | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)!                               | ID of the Saas App organization.                                                                 |
| status               | [SaasConnectionStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/SaasConnectionStatus/index.md)! | The status of the connection.                                                                    |

## Used By

**Referenced by**

- [AnthropicOrg.connectionStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/AnthropicOrg/index.md)
- [AtlassianSite.connectionStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/AtlassianSite/index.md)
- [Dynamics365Organization.connectionStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/Dynamics365Organization/index.md)
- [GoogleWorkspaceOrg.connectionStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/GoogleWorkspaceOrg/index.md)
- [M365ConfigsOrg.connectionStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/M365ConfigsOrg/index.md)
- [PowerPlatformEnvironment.connectionStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PowerPlatformEnvironment/index.md)
- SaasAppsOrganization.connectionStatus
- [SalesforceOrganization.connectionStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/SalesforceOrganization/index.md)
