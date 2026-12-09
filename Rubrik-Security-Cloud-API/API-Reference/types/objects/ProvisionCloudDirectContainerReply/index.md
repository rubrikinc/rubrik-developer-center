# ProvisionCloudDirectContainerReply

Response containing provisioning details for a NAS Cloud Direct container.

## Fields

| Field       | Type                                                                                                                                               | Description                                                         |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| awsEcrImage | [CloudDirectContainerImage](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/CloudDirectContainerImage/index.md) | The newest NAS Cloud Direct container image in Amazon ECR.          |
| userData    | String!                                                                                                                                            | Enrollment data for the NAS Cloud Direct container encoded as JSON. |

## Used By

**Mutations**

- [mutation: provisionCloudDirectContainer](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/mutations/provisionCloudDirectContainer/index.md)
