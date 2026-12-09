# GcpTargetTemplate

Specific info for GCP Target Template.

**Implements:** [TargetTemplate](../interfaces/TargetTemplate.md)

## Fields

| Field | Type | Description |
|-------|------|-------------|
| bucketNetworkAccess | [GcpBucketNetworkAccess](../enums/GcpBucketNetworkAccess.md)! | Network access setting for the GCP bucket. |
| bucketPrefix | String! | GCP target bucket prefix. |
| cloudAccount | [CloudAccount](../interfaces/CloudAccount.md)! | Cloud Account information of the GCP target. |
| cloudNativeLocTemplateType | [CloudNativeLocTemplateType](../enums/CloudNativeLocTemplateType.md)! | Cloud native template type. |
| cmkInfo | [[GcpCmk](GcpCmk.md)!]! | List of Customer managed key ring and key information for a region. |
| customPlacement | [GcpCustomPlacement](GcpCustomPlacement.md) | The two regions of a custom dual-region bucket. Unset otherwise. The region field holds the location the pair resolves to. |
| encryptionType | [TargetEncryptionTypeEnum](../enums/TargetEncryptionTypeEnum.md)! | Encryption type for the GCP location template. |
| labels | [[TagObject](TagObject.md)!]! | GCP target bucket labels. |
| region | [GcpRegion](../enums/GcpRegion.md)! | GCP target region. |
| sourceWorkloadCloud | [SourceWorkloadCloud](../enums/SourceWorkloadCloud.md) | Specifies the source workload cloud of this template. This field is optional. |
| storageClass | [GcpStorageClass](../enums/GcpStorageClass.md)! | GCP target storage class. |
| targetType | [TargetType](../enums/TargetType.md)! | The type of this Target. |
| templateLocationId | [UUID](../scalars/UUID.md)! | The internal ID of the template archival location. |
