# CrowdStrikeAlertViolationDetails

Crowdstrike alert violation details.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| actorDomainFid | String! | Rubrik's identifier for the domain or tenant the actor identity belonged to when the alert was ingested. |
| actorEndpointHost | String! | Actor endpoint information. |
| actorEndpointIp | String! | Actor endpoint IP. |
| actorIdentityId | String! | Actor identity ID (principal ID). |
| actorIdpType | [IdpType](../enums/IdpType.md)! | Identity provider of the actor identity when the alert was ingested. |
| crowdstrikeDetectionId | String! | CrowdStrike detection ID. |
| detectionDescription | String! | Detection description. |
| detectionName | String! | Detection name from CrowdStrike. |
| detectionTime | [DateTime](../scalars/DateTime.md) | Detection time. |
| endTime | [DateTime](../scalars/DateTime.md) | End time. |
| falconHostLink | String! | Link to CrowdStrike console. |
| mitreTactic | String! | MITRE ATT&CK tactic. |
| patternId | String! | CrowdStrike Falcon pattern ID (the vendor detection taxonomy ID). |
| startTime | [DateTime](../scalars/DateTime.md) | Start time. |
| targetIdentityId | String! | Target identity ID (principal ID - if applicable). |
