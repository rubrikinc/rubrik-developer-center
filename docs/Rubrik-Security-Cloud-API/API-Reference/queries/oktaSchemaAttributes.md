# oktaSchemaAttributes

Retrieves a paginated list of the attributes of a user, group, application or identity provider schema in an Okta tenant snapshot.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| first | Int | Returns the first n elements from the list. |
| after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| last | Int | Returns the last n elements from the list. |
| before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](../types/scalars/UUID.md)! | ID of the snapshot to retrieve schema attributes from. |
| schemaId *(required)* | String! | ID of the schema whose attributes to return. |
| schemaType *(required)* | [OktaObjectType](../types/enums/OktaObjectType.md)! | Type of the schema. |
| sortBy | [OktaSchemaAttributeSortByField](../types/enums/OktaSchemaAttributeSortByField.md) | Sort options. |
| sortOrder | [SortOrder](../types/enums/SortOrder.md) | Sort order options. |

## Returns

[OktaSchemaAttributeConnection](../types/objects/OktaSchemaAttributeConnection.md)!

## Sample

=== "Query"

    ```graphql
    query OktaSchemaAttributes($snapshotId: UUID!, $schemaId: String!, $schemaType: OktaObjectType!) {
      oktaSchemaAttributes(
        snapshotId: $snapshotId
        schemaId: $schemaId
        schemaType: $schemaType
        first: 10
      ) {
        nodes {
          attributeType
          dataType
          id
          label
          profileSourceConfiguration
          variableName
        }
        pageInfo {
          hasNextPage
          endCursor
        }
      }
    }
    ```

=== "Variables"

    ```json
    {
      "snapshotId": "00000000-0000-0000-0000-000000000000",
      "schemaId": "example-string",
      "schemaType": "APPLICATION"
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "oktaSchemaAttributes": {
          "nodes": [
            [
              {
                "attributeType": "SCHEMA_ATTRIBUTE_TYPE_BASE",
                "dataType": "example-string",
                "id": "example-string",
                "label": "example-string",
                "profileSourceConfiguration": "SCHEMA_ATTRIBUTE_PROFILE_SOURCE_CONFIGURATION_INHERIT_FROM_OKTA",
                "variableName": "example-string"
              }
            ]
          ],
          "pageInfo": {
            "endCursor": "example-string",
            "hasNextPage": true,
            "hasPreviousPage": true,
            "startCursor": "example-string"
          }
        }
      }
    }
    ```
