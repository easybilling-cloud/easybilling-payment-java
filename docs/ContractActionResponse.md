

# ContractActionResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |
|**updatedAt** | **OffsetDateTime** |  |  [optional] |
|**createdBy** | **String** |  |  [optional] |
|**updatedBy** | **String** |  |  [optional] |
|**number** | **String** |  |  [optional] |
|**accountId** | **String** |  |  [optional] |
|**contractId** | **String** |  |  [optional] |
|**actionType** | **String** |  |  [optional] |
|**contractActionItemRequest** | [**ContractActionItemRequest**](ContractActionItemRequest.md) |  |  [optional] |
|**contractSegmentIds** | **List&lt;String&gt;** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| EXPIRED | &quot;expired&quot; |
| CANCELED | &quot;canceled&quot; |



