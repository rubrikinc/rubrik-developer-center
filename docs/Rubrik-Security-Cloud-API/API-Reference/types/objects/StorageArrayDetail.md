# StorageArrayDetail

Supported in v5.0+

## Fields

| Field | Type | Description |
|-------|------|-------------|
| arrayType | [StorageArrayType](../enums/StorageArrayType.md)! | Required. Supported in v5.0+ |
| caCerts | String | Supported in v5.0+ A digital certificate, or concatenated chain of digital certificates, that permits verification of the public key certificate of the storage array. Each certificate must be an X.509 certificate in Base64 encoded DER format and must start with -----BEGIN CERTIFICATE----- and end with -----END CERTIFICATE-----. |
| certificateRequiredDeadline | [DateTime](../scalars/DateTime.md) | Supported in v9.7 When operations on a storage array without a trusted certificate will start to fail unless an administrator re-onboards it or supplies its certificate. Absent unless Rubrik has flagged the storage array. |
| connectionStatus | [RefreshableObjectConnectionStatus](RefreshableObjectConnectionStatus.md) | Supported in v5.0+ Connection status of a Storage Array. |
| hostname | String! | Required. Supported in v5.0+ Resolvable hostname or IPv4 address of the storage array. |
| id | String! | Required. Supported in v5.0+ |
| isIrisdbProtectionEnabled | Boolean | Supported in v9.7 Whether IrisDB Protection features are enabled for this storage array. |
| isSnapshotOffloadingEnabled | Boolean | Supported in v9.6+ Whether Array Integration (Snapshot Offloading) features are enabled for this storage array. Optional for backward compatibility - older clusters omit this field. |
| isVolumeProtectionEnabled | Boolean | Supported in v9.6+ Whether Volume Protection features are enabled for this storage array. Optional for backward compatibility - older clusters omit this field. |
| username | String! | Required. Supported in v5.0+ |

## Used By

**Referenced by**

- [ClusterStorageArrays.storageArrays](ClusterStorageArrays.md)
- [UpdateStorageArrayReplyType.detail](UpdateStorageArrayReplyType.md)
- [UpdateStorageArrayV1Reply.output](UpdateStorageArrayV1Reply.md)
