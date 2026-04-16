

# ApiRefundRefundRequestIdStatusPost200Response


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**refundRequestId** | **String** | Refund request id |  |
|**transactionId** | **String** | Payment transaction id |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**amount** | **String** |  |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| CREATED | &quot;created&quot; |
| SUCCEEDED | &quot;succeeded&quot; |
| FAILED | &quot;failed&quot; |
| CANCELED | &quot;canceled&quot; |
| CLOSED | &quot;closed&quot; |
| REFUNDING | &quot;refunding&quot; |



