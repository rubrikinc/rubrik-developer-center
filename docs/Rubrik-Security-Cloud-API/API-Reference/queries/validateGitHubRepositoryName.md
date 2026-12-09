# validateGitHubRepositoryName

ValidateGitHubRepositoryName validates the name of the GitHub repository.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| orgId *(required)* | [UUID](../types/scalars/UUID.md)! | The ID of the organization. |
| repositoryName *(required)* | String! | The name of the repository to validate. |

## Returns

[ValidateGitHubRepositoryNameReply](../types/objects/ValidateGitHubRepositoryNameReply.md)!

## Sample

=== "Query"

    ```graphql
    query ValidateGitHubRepositoryName($orgId: UUID!, $repositoryName: String!) {
      validateGitHubRepositoryName(
        orgId: $orgId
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
      "repositoryName": "example-string"
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "validateGitHubRepositoryName": {
          "errorMessage": "example-string",
          "isValid": true
        }
      }
    }
    ```
