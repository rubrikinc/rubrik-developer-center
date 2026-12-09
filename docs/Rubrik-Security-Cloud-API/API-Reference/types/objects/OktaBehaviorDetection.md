# OktaBehaviorDetection

Behavior detection information.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| id | String! | The behavior detection's ID. When the behavior is missing from the snapshot, this holds the behavior's name instead. |
| isMissingFromSnapshot | Boolean! | Whether the behavior is referenced by name in a policy rule but does not exist in the snapshot. Such a behavior cannot be recovered. |
| name | String! | The behavior detection's display name. |
| policiesCount | Int | The number of policies that reference this behavior detection. Unset when the behavior is missing from the snapshot. |
| settings | [OktaBehaviorDetectionSettingsUnion](../unions/OktaBehaviorDetectionSettingsUnion.md) | The type-specific settings of the behavior detection. |
| status | [OktaBehaviorDetectionStatus](../enums/OktaBehaviorDetectionStatus.md) | The behavior detection's status. Unspecified when the behavior is missing from the snapshot. |
| type | [OktaBehaviorDetectionType](../enums/OktaBehaviorDetectionType.md) | The behavior detection's type. Unspecified when the behavior is missing from the snapshot. |

## Used By

**Queries**

- [query: oktaBehaviorDetections](../../queries/oktaBehaviorDetections.md) *(via connection)*
