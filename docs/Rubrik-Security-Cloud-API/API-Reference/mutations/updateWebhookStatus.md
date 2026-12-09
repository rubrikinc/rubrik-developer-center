# updateWebhookStatus

Enables or disables a webhook; AUTO_DISABLED is set only by the system and is rejected. Failures, including a provider type not available to the account, come back in errorInfo. A disabled webhook keeps delivering messages for one minute after it is disabled, so a webhook disabled because its endpoint is wrong or compromised still receives up to one minute of data; delete the webhook to stop delivery immediately. Disabling an already disabled webhook keeps the original one-minute deadline.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| input *(required)* | [UpdateWebhookStatusInput](../types/inputs/UpdateWebhookStatusInput.md)! | The webhook ID and the new status, ENABLED or DISABLED. |

## Returns

[UpdateWebhookStatusReply](../types/objects/UpdateWebhookStatusReply.md)!

## Sample

=== "Query"

    ```graphql
    mutation UpdateWebhookStatus($input: UpdateWebhookStatusInput!) {
      updateWebhookStatus(input: $input) {
        isSuccessful
      }
    }
    ```

=== "Variables"

    ```json
    {
      "input": {
        "id": 0,
        "status": "AUTO_DISABLED"
      }
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "updateWebhookStatus": {
          "isSuccessful": true,
          "errorInfo": {
            "errorMessage": "example-string",
            "statusCode": 0
          }
        }
      }
    }
    ```
