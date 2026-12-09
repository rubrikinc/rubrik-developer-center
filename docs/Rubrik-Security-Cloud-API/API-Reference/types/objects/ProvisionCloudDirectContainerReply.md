# ProvisionCloudDirectContainerReply

Response containing provisioning details for a NAS Cloud Direct container.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| awsEcrImage | [CloudDirectContainerImage](CloudDirectContainerImage.md) | The newest NAS Cloud Direct container image in Amazon ECR. |
| userData | String! | Enrollment data for the NAS Cloud Direct container encoded as JSON. |

## Used By

**Mutations**

- [mutation: provisionCloudDirectContainer](../../mutations/provisionCloudDirectContainer.md)
