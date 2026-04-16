

# WebhookConfigResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  [optional] |
|**url** | **String** | Webhook URL |  [optional] |
|**notificationSentNumber** | **Integer** | Maximum number of notification send attempts |  [optional] |
|**notificationSentInterval** | **Integer** | Interval between retries |  [optional] |
|**notificationSentIntervalUnit** | [**NotificationSentIntervalUnitEnum**](#NotificationSentIntervalUnitEnum) | Interval time unit. Possible values: minute, hour |  [optional] |



## Enum: NotificationSentIntervalUnitEnum

| Name | Value |
|---- | -----|
| MINUTE | &quot;minute&quot; |
| HOUR | &quot;hour&quot; |



