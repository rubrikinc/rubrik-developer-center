# provisionCloudDirectContainer

ProvisionCloudDirectContainer returns the NAS Cloud Direct container image and the enrollment data to run it with.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| input *(required)* | [ProvisionCloudDirectContainerInput](../types/inputs/ProvisionCloudDirectContainerInput.md)! | The NAS Cloud Direct cluster to provision the container for. |

## Returns

[ProvisionCloudDirectContainerReply](../types/objects/ProvisionCloudDirectContainerReply.md)!

## Sample

=== "Query"

    ```graphql
    mutation ProvisionCloudDirectContainer($input: ProvisionCloudDirectContainerInput!) {
      provisionCloudDirectContainer(input: $input) {
        userData
      }
    }
    ```

=== "Variables"

    ```json
    {
      "input": {
        "clusterUuid": "00000000-0000-0000-0000-000000000000"
      }
    }
    ```

=== "Example Response"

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
