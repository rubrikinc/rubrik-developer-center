# validateGitHubRepositoryName

ValidateGitHubRepositoryName validates the name of the GitHub repository.

## Arguments

| Argument                    | Type                                                                                                      | Description                             |
| --------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| orgId *(required)*          | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)! | The ID of the organization.             |
| repositoryName *(required)* | String!                                                                                                   | The name of the repository to validate. |

## Returns

[ValidateGitHubRepositoryNameReply](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ValidateGitHubRepositoryNameReply/index.md)!

## Sample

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

```json
{
  "orgId": "00000000-0000-0000-0000-000000000000",
  "repositoryName": "example-string"
}
```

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
