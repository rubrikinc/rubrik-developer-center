# allActiveDirectoryDcObjectTypes

Returns the distinct Active Directory object types observed in a snapshot comparison session. sessionId is required. dcId is not supported yet and must be empty.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| sessionId *(required)* | [Long](../types/scalars/Long.md)! | Comparison session whose observed object classes to return. |
| dcId | String | Domain controller whose object classes to return. |

## Returns

[String!]!

## Sample

=== "Query"

    ```graphql
    query AllActiveDirectoryDcObjectTypes($sessionId: Long!) {
      allActiveDirectoryDcObjectTypes(sessionId: $sessionId)
    }
    ```

=== "Variables"

    ```json
    {
      "sessionId": 0
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "allActiveDirectoryDcObjectTypes": [
          "example-string"
        ]
      }
    }
    ```
