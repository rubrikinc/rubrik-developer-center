# OktaBehaviorDetectionLocationSettings

Settings of a location behavior detection.

## Fields

| Field                   | Type                                                                                                                                                                            | Description                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| granularity             | [OktaBehaviorDetectionLocationGranularity](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaBehaviorDetectionLocationGranularity/index.md)! | How precisely locations are compared.                                                                                 |
| numberOfAuthentications | Int!                                                                                                                                                                            | The number of recent sign-ins used as the baseline for the evaluation.                                                |
| radiusKilometers        | Float                                                                                                                                                                           | The radius, in kilometers, within which locations count as the same. Set only for the latitude-longitude granularity. |
