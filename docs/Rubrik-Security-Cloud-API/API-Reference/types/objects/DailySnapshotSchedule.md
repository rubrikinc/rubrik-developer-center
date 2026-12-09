# DailySnapshotSchedule

Daily snapshot schedule.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| basicSchedule | [BasicSnapshotSchedule](BasicSnapshotSchedule.md) | Basic daily snapshot schedule. |
| restrictToDaysOfWeek | [[DayOfWeek](../enums/DayOfWeek.md)!] | Limits daily backups to specific days of the week. When empty, backups run without any day restriction as per frequency. |

## Used By

**Referenced by**

- [SnapshotSchedule.daily](SnapshotSchedule.md)
