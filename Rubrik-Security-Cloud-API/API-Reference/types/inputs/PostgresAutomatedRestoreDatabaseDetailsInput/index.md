# PostgresAutomatedRestoreDatabaseDetailsInput

PostgreSQL database-level restore configuration. Applies only when restoreInfo.restoreEntities names PostgreSQL databases rather than the cluster.

## Fields

| Field                       | Type    | Description                                                                                                                                                   |
| --------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| databasePrefixName          | String  | Prefix prepended to every restored database name, for example 'restored\_'.                                                                                   |
| shouldAllowInPlaceOverwrite | Boolean | Specifies whether each database is restored in place, overwriting the existing database of the same name. The database is created first if it does not exist. |
