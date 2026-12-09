# OktaBehaviorDetectionLocationSettings

Settings of a location behavior detection.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| granularity | [OktaBehaviorDetectionLocationGranularity](../enums/OktaBehaviorDetectionLocationGranularity.md)! | How precisely locations are compared. |
| numberOfAuthentications | Int! | The number of recent sign-ins used as the baseline for the evaluation. |
| radiusKilometers | Float | The radius, in kilometers, within which locations count as the same. Set only for the latitude-longitude granularity. |
