# OktaDeviceAssurancePolicy

Device assurance policy information.

## Fields

| Field         | Type    | Description                                                                                             |
| ------------- | ------- | ------------------------------------------------------------------------------------------------------- |
| id            | String! | The device assurance policy's ID.                                                                       |
| name          | String! | The device assurance policy's name.                                                                     |
| platform      | String! | The platform the device assurance policy applies to.                                                    |
| policiesCount | Int!    | The number of policies that reference this device assurance policy through at least one of their rules. |

## Used By

**Queries**

- [query: oktaDeviceAssurancePolicies](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaDeviceAssurancePolicies/index.md) *(via connection)*
