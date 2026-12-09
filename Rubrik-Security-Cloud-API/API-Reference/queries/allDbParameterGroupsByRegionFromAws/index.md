# allDbParameterGroupsByRegionFromAws

Lists the Amazon RDS DB parameter groups in a region of an AWS account, for the given engine and version.

## Arguments

| Argument                        | Type                                                                                                                                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| awsAccountRubrikId *(required)* | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)!                               | Rubrik ID for AWS account.                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| region *(required)*             | [AwsNativeRegion](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/AwsNativeRegion/index.md)!           | Region in AWS.                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| dbEngine *(required)*           | [AwsNativeRdsDbEngine](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/AwsNativeRdsDbEngine/index.md)! | Database engine of the RDS instance.                                                                                                                                                                                                                                                                                                                                                                                                                              |
| dbEngineVersion *(required)*    | String!                                                                                                                                 | Database engine version of the RDS instance.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| rdsType                         | [AwsNativeRdsType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/AwsNativeRdsType/index.md)          | Type of the RDS instance. Defaults to a regular RDS instance.                                                                                                                                                                                                                                                                                                                                                                                                     |
| snapshotId                      | String                                                                                                                                  | Optional snapshot to compare each parameter group with. When set, and the caller can export the snapshot, each group carries a diff status, and, when the target account has the describe parameters permissions, its differences from the parameter values captured in the snapshot. A diff that cannot be computed does not fail the query: the groups are still listed, with a status that says why. A snapshot id that names no RDS snapshot fails the query. |

## Returns

\[[DbParameterGroup](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/DbParameterGroup/index.md)!\]!

## Sample

```graphql
query AllDbParameterGroupsByRegionFromAws($awsAccountRubrikId: UUID!, $region: AwsNativeRegion!, $dbEngine: AwsNativeRdsDbEngine!, $dbEngineVersion: String!) {
  allDbParameterGroupsByRegionFromAws(
    awsAccountRubrikId: $awsAccountRubrikId
    region: $region
    dbEngine: $dbEngine
    dbEngineVersion: $dbEngineVersion
  ) {
    arn
    family
    name
    rdsType
  }
}
```

```json
{
  "awsAccountRubrikId": "00000000-0000-0000-0000-000000000000",
  "region": "AF_SOUTH_1",
  "dbEngine": "AURORA",
  "dbEngineVersion": "example-string"
}
```

```json
{
  "data": {
    "allDbParameterGroupsByRegionFromAws": [
      {
        "arn": "example-string",
        "family": "example-string",
        "name": "example-string",
        "rdsType": "AURORA"
      }
    ]
  }
}
```
