

# ApiTransactionsPostRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**transactionId** | **String** | The business transaction id corresponding to the payment, such as order number，the length is less than or equal to 36 bits |  |
|**description** | **String** | Description of the business transaction |  [optional] |
|**amount** | **String** |  |  |
|**currency** | **String** | ISO 4217 standard |  |
|**customerIdentifier** | **String** | Customer unique identifier, which can be phone number/email/UUID, etc. When using Stripe payment, this value must be an email |  [optional] |
|**paymentGatewayType** | [**PaymentGatewayTypeEnum**](#PaymentGatewayTypeEnum) | alipay-page (Alipay) / wechat-pay-native (WeChat Pay) / stripe-connect (Stripe) |  |
|**completePayRedirectUrl** | **String** | Both successful and failed payments are considered completed. When the payment gateway is Stripe, this field is required and must start with https |  |
|**onlineScenario** | **Boolean** | True for instant payment, false for recurring payment |  |
|**cancelPayRedirectUrl** | **String** | When the payment gateway is Stripe, this field is required and must be a URL starting with https |  |



## Enum: PaymentGatewayTypeEnum

| Name | Value |
|---- | -----|
| STRIPE_CONNECT | &quot;stripe-connect&quot; |
| ALIPAY_PAGE | &quot;alipay-page&quot; |
| WECHAT_PAY_NATIVE | &quot;wechat-pay-native&quot; |



