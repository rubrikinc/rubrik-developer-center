# validateAzureDevOpsRepositoryName

ValidateAzureDevOpsRepositoryName validates the name of the repository.

## Arguments

| Argument                    | Type                                                                                                      | Description                             |
| --------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| orgId *(required)*          | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)! | The ID of the organization.             |
| projectId *(required)*      | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)! | The ID of the project.                  |
| repositoryName *(required)* | String!                                                                                                   | The name of the repository to validate. |

## Returns

[ValidateAzureDevOpsRepositoryNameReply](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ValidateAzureDevOpsRepositoryNameReply/index.md)!

## Sample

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

```json
{
  "orgId": "00000000-0000-0000-0000-000000000000",
  "projectId": "00000000-0000-0000-0000-000000000000",
  "repositoryName": "example-string"
}
```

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
