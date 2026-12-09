# allActiveDirectoryDcObjectTypes

Returns the distinct Active Directory object types observed in a snapshot comparison session. sessionId is required. dcId is not supported yet and must be empty.

## Arguments

| Argument               | Type                                                                                                      | Description                                                 |
| ---------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| sessionId *(required)* | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | Comparison session whose observed object classes to return. |
| dcId                   | String                                                                                                    | Domain controller whose object classes to return.           |

## Returns

[String!]!

## Sample

```graphql
query AllActiveDirectoryDcObjectTypes($sessionId: Long!) {
  allActiveDirectoryDcObjectTypes(sessionId: $sessionId)
}
```

```json
{
  "sessionId": 0
}
```

```json
{
  "data": {
    "allActiveDirectoryDcObjectTypes": [
      "example-string"
    ]
  }
}
```
