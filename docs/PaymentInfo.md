

# PaymentInfo


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**paymentGatewayType** | [**PaymentGatewayTypeEnum**](#PaymentGatewayTypeEnum) |  |  |
|**paymentSuccessUrl** | **String** | requied for Stripe |  [optional] |
|**paymentCancelUrl** | **String** | requied for Stripe |  [optional] |



## Enum: PaymentGatewayTypeEnum

| Name | Value |
|---- | -----|
| STRIPE_CONNECT | &quot;stripe-connect&quot; |
| ALIPAY_PAGE | &quot;alipay-page&quot; |
| WECHAT_PAY_NATIVE | &quot;wechat-pay-native&quot; |



