# DailySnapshotScheduleInput

Daily snapshot schedule.

## Fields

| Field                | Type                                                                                                                                                | Description                                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| basicSchedule        | [BasicSnapshotScheduleInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/BasicSnapshotScheduleInput/index.md) | Basic daily snapshot schedule.                                                                                           |
| restrictToDaysOfWeek | \[[DayOfWeek](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/DayOfWeek/index.md)!\]                               | Limits daily backups to specific days of the week. When empty, backups run without any day restriction as per frequency. |
