# DailySnapshotSchedule

Daily snapshot schedule.

## Fields

| Field                | Type                                                                                                                                       | Description                                                                                                              |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| basicSchedule        | [BasicSnapshotSchedule](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/BasicSnapshotSchedule/index.md) | Basic daily snapshot schedule.                                                                                           |
| restrictToDaysOfWeek | \[[DayOfWeek](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/DayOfWeek/index.md)!\]                      | Limits daily backups to specific days of the week. When empty, backups run without any day restriction as per frequency. |

## Used By

**Referenced by**

- [SnapshotSchedule.daily](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/SnapshotSchedule/index.md)
