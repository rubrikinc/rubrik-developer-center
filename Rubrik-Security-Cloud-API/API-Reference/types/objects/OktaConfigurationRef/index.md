# OktaConfigurationRef

OktaConfigurationRef names another Okta configuration object.

## Fields

| Field       | Type                                                                                                                        | Description                        |
| ----------- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| name        | String!                                                                                                                     | Name of the object.                |
| nativeType  | [NativeType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/NativeType/index.md)!         | Native type of the object.         |
| principalId | String!                                                                                                                     | ID of the principal of the object. |
| status      | [IdentityStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/IdentityStatus/index.md)! | Status of the object.              |

## Used By

**Referenced by**

- [OktaConfigurationSettings.parent](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaConfigurationSettings/index.md)
- [OktaConfigurationSettings.root](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaConfigurationSettings/index.md)
