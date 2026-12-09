# ValidateGitHubRepositoryNameReply

Reply message for the API returning validation result for GitHub repository name.

## Fields

| Field        | Type     | Description                                          |
| ------------ | -------- | ---------------------------------------------------- |
| errorMessage | String!  | The error message if the repository name is invalid. |
| isValid      | Boolean! | Whether the repository name is valid.                |

## Used By

**Queries**

- [query: validateGitHubRepositoryName](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/validateGitHubRepositoryName/index.md)
