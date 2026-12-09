# provisionCloudDirectContainer

ProvisionCloudDirectContainer returns the NAS Cloud Direct container image and the enrollment data to run it with.

## Arguments

| Argument           | Type                                                                                                                                                                 | Description                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| input *(required)* | [ProvisionCloudDirectContainerInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/ProvisionCloudDirectContainerInput/index.md)! | The NAS Cloud Direct cluster to provision the container for. |

## Returns

[ProvisionCloudDirectContainerReply](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ProvisionCloudDirectContainerReply/index.md)!

## Sample

```graphql
mutation ProvisionCloudDirectContainer($input: ProvisionCloudDirectContainerInput!) {
  provisionCloudDirectContainer(input: $input) {
    userData
  }
}
```

```json
{
  "input": {
    "clusterUuid": "00000000-0000-0000-0000-000000000000"
  }
}
```

```json
{
  "data": {
    "provisionCloudDirectContainer": {
      "userData": "example-string",
      "awsEcrImage": {
        "digest": "example-string",
        "repository": "example-string"
      }
    }
  }
}
```
