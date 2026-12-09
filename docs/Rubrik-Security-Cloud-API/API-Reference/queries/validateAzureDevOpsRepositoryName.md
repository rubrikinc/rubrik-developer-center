# validateAzureDevOpsRepositoryName

ValidateAzureDevOpsRepositoryName validates the name of the repository.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| orgId *(required)* | [UUID](../types/scalars/UUID.md)! | The ID of the organization. |
| projectId *(required)* | [UUID](../types/scalars/UUID.md)! | The ID of the project. |
| repositoryName *(required)* | String! | The name of the repository to validate. |

## Returns

[ValidateAzureDevOpsRepositoryNameReply](../types/objects/ValidateAzureDevOpsRepositoryNameReply.md)!

## Sample

=== "Query"

    ```graphql
    query ValidateAzureDevOpsRepositoryName($orgId: UUID!, $projectId: UUID!, $repositoryName: String!) {
      validateAzureDevOpsRepositoryName(
        orgId: $orgId
        projectId: $projectId
        repositoryName: $repositoryName
      ) {
        errorMessage
        isValid
      }
    }
    ```

=== "Variables"

    ```json
    {
      "orgId": "00000000-0000-0000-0000-000000000000",
      "projectId": "00000000-0000-0000-0000-000000000000",
      "repositoryName": "example-string"
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "validateAzureDevOpsRepositoryName": {
          "errorMessage": "example-string",
          "isValid": true
        }
      }
    }
    ```
