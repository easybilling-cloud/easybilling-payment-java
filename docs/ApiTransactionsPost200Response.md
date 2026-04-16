

# ApiTransactionsPost200Response


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**paymentUrl** | **String** | Alipay/Stripe can directly navigate to the payment page via this URL, while WeChat requires rendering this link into a QR code, which users scan to make a payment |  |
|**paymentId** | **String** | Unique ID generated when initiating payment |  |
|**expireTime** | **Integer** | Payment timeout duration (in seconds) |  |
|**status** | [**StatusEnum**](#StatusEnum) | Payment status |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| WAITING | &quot;waiting&quot; |
| PROCESSING | &quot;processing&quot; |
| SUCCEEDED | &quot;succeeded&quot; |
| FAILED | &quot;failed&quot; |
| CLOSED | &quot;closed&quot; |



