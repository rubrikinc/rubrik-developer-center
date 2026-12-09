# StorageArrayV1UpdateDefinitionInput

Definition for updating a storage array.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| apiToken | String | Supported in v9.6+ API token for the storage array. Required when isVolumeProtectionEnabled is true and no API token is already stored. If omitted and an API token already exists, the existing value is kept. |
| arrayType | [StorageArrayType](../enums/StorageArrayType.md)! | Required. Supported in v9.6+ |
| caCerts | String | Supported in v9.6+ A digital certificate, or concatenated chain of digital certificates, that permits verification of the public key certificate of the storage array. Each certificate must be an X.509 certificate in Base64 encoded DER format and must start with -----BEGIN CERTIFICATE----- and end with -----END CERTIFICATE-----. |
| certificateId | String | Supported in v9.6+ The ID corresponding to the imported certificate. |
| certificateSource | [StorageArrayCertificateSource](../enums/StorageArrayCertificateSource.md) | Where the certificate to trust comes from. Supplied means an administrator provided the certificate in caCerts or certificateId, and is the default when either is given. TrustOnFirstUse re-onboards the storage array by trusting the certificate it presents now, and takes neither caCerts nor certificateId. When the request has none of caCerts, certificateId and TrustOnFirstUse, the trusted certificate is kept. |
| hostname | String! | Required. Supported in v9.6+ Resolvable hostname or IPv4 address of the storage array. |
| isIrisdbProtectionEnabled | Boolean | Whether IrisDB Protection is enabled. When true, apiToken must either be provided or already stored on the array. If omitted, the currently stored value is kept. |
| isSnapshotOffloadingEnabled | Boolean! | Required. Supported in v9.6+ Specifies whether Array Integration (Snapshot Offloading) features are enabled for this storage array. When true, username and password must either be provided in the request or already stored on the array. |
| isVolumeProtectionEnabled | Boolean! | Required. Supported in v9.6+ Specifies whether Volume Protection features are enabled for this storage array. When true, apiToken must either be provided in the request or already stored on the array. |
| password | String | Supported in v9.6+ Password for the storage array. Required when isSnapshotOffloadingEnabled is true and no password is already stored. If omitted and a password already exists, the existing value is kept. |
| username | String | Supported in v9.6+ Username for the storage array. Required when isSnapshotOffloadingEnabled is true and no username is already stored. If omitted and a username already exists, the existing value is kept. |
