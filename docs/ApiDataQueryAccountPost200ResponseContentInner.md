

# ApiDataQueryAccountPost200ResponseContentInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | id of this record |  |
|**gatewayLink** | **String** | This link can be used to initiate payment on the corresponding payment platform |  |
|**customerIdentifier** | **String** | Can be phone number/email/openId, etc. |  [optional] |
|**transactionId** | **String** | payment transaction id |  [optional] |
|**description** | **String** | Description information for initiating payment |  [optional] |
|**amount** | **String** | Payment amount |  [optional] |
|**currency** | **String** | Currency code, following ISO-4217 standard |  [optional] |
|**paymentGateway** | [**PaymentGatewayEnum**](#PaymentGatewayEnum) | If payment is completed, returns the earliest successfully paid gateway |  [optional] |
|**datetime** | **String** | Creation time |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**refundedAmount** | **String** | Refund amount |  [optional] |



## Enum: PaymentGatewayEnum

| Name | Value |
|---- | -----|
| STRIPE_CONNECT | &quot;stripe-connect&quot; |
| ALIPAY_PAGE | &quot;alipay-page&quot; |
| WECHAT_PAY_NATIVE | &quot;wechat-pay-native&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |
| PROCESSING | &quot;processing&quot; |
| SUCCEEDED | &quot;succeeded&quot; |
| FAILED | &quot;failed&quot; |
| EXPIRED | &quot;expired&quot; |
| CLOSED | &quot;closed&quot; |
| REFUNDED | &quot;refunded&quot; |



