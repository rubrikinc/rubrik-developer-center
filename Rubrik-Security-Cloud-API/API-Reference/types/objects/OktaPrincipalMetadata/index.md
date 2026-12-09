# OktaPrincipalMetadata

OktaPrincipalMetadata represents Okta-specific metadata of a policy or a policy rule.

## Fields

| Field            | Type                                                                                                                | Description                                                                        |
| ---------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| parentId         | String!                                                                                                             | ID of the principal of the object this one belongs to.                             |
| parentNativeType | [NativeType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/NativeType/index.md)! | Native type of the object this one belongs to.                                     |
| policyType       | String!                                                                                                             | Type Okta gives the policy or the rule, such as OKTA_SIGN_ON or PASSWORD.          |
| priority         | Int!                                                                                                                | Position of the object in the order Okta evaluates. The lowest is evaluated first. |
| rulesCount       | Int!                                                                                                                | Number of rules the policy has.                                                    |
